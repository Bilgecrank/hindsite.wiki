# Back-End Structure

The back-end as of 11FEB24 runs off of [SQLAlchemy](https://www.sqlalchemy.org), modeling tables dynamically in to pass data to the front end. A review of the [SQLAlchemy Quickstart](https://docs.sqlalchemy.org/en/20/orm/quickstart.html) is highly recommended before diving into the back-end.

This is the current structure, not including the contents of tables and templates:

```bash
.
├── hindsite
│   ├── authenticate.py
│   ├── db_setup.py
│   ├── db_test_templates
│   │   ├── base.html
│   │   └── index.html
│   ├── __init__.py
│   ├── main.py
│   ├── routes.py
│   ├── sql_query.py
│   ├── sql_update.py
│   ├── static
│   │   ├── bootstrap.min.css
│   │   ├── htmx.min.js
│   │   ├── img
│   │   │   └── hindsite.png
│   │   └── styles
│   │       └── style.css
│   ├── tables
│   └── templates
├── LICENSE
├── Procfile
├── README.md
└── requirements.txt
```

## The Hierarchical Imports

The important thing about understanding the back-end is that it *all* inherits for `db_setup.py`. All settings, configuration and variables that must be used through the program start from here. This is to prevent [cyclical imports](https://stackoverflow.com/questions/744373/what-happens-when-using-mutual-or-circular-cyclic-imports) when we import the individual variables. Refer to the follow graph:

![backend-inheritance drawio2](https://github.com/Bilgecrank/hindsite/assets/8432868/fa667f6b-e4c9-4f33-87ad-f773c37085f7)

The connecting lines show the direction of imports. Anything that doesn't say `import` is importing that specific variable(such as `db`, `app`, or `User`) to that module. Anything that says `import` is bringing in that module wholesale for functions.

### `main.py`
By the end of this project, except imports, `main.py` should only contain:
```python
from hindsite.db_setup import app

if __name__ == '__main__':
    app.run(debug=True, port=os.getenv("PORT", default="80"))
```

For now it also contains some test-data to help run the application.

### `db_setup.py`
Information used by the rest of the backend and stored in master variables such as `db`, `app`, or `routes` is created and stored here and then fired away to inheriting modules. Putting configuration here makes it save to distribute a Flask/SQLAlchemy in several modules like we have. So far we instantiate the following here:
- Environment variables
- Template and static directories
- The `app` variable
- The `db` variable
- The `login_manager` variable
- Associative tables that handle weak-relationships between tables such as `user_membership`
- ANY configuration variables or configuration variables for the variables listed above.

### `/tables`

The `tables` package contains all of our table models, every model is defined here and inherits from `db`, and some inherit `intpk` which is a pre-defined type used to map primary keys. Our tables are all [mapped in a declarative fashion](https://docs.sqlalchemy.org/en/20/orm/mapping_styles.html), meaning that we use [data classes](https://docs.python.org/3/tutorial/classes.html#odds-and-ends) to define what types should be input into the fields. SQLAlchemy will try to define the appropriate database variable to fit what is defined(e.g: `VARCHAR` to `Mapped[str]`). So far, MySQL only really needs to have `str` attributes more granularly defined by a `mapped_column()` method, other data types seem to *just work.*

In general, a table model looks like the following:

```python
class User(db.Model):  # pylint: disable=too-few-public-methods
    __tablename__ = 'user'

    id: Mapped[intpk] = mapped_column(init=False)
    first_name: Mapped[Optional[str]] = mapped_column(String(50), init=False)
    last_name: Mapped[Optional[str]] = mapped_column(String(50), init=False)
    display_name: Mapped[Optional[str]] = mapped_column(String(50))
    email: Mapped[str] = mapped_column(String(50), unique=True)
    last_login: Mapped[datetime.datetime] = mapped_column(
        DateTime(timezone=True), default=datetime.datetime.now())
    verified: Mapped[bool] = mapped_column(default=False)
    password = relationship("Password", back_populates='user')
    groups = relationship('Group', secondary=user_membership, back_populates='users')
```

A quick break down is that the `User` class inherits from `db.Model`. We manually define the table's name with `__tablename__` and define futher attributes as needed. In this case `id` uses `intpk` from `db_setup.py` to define a primary_key and the mapping is more specifically defined with `mapped_column` with an `init=False` to tell SQLAlchemy that this value does not need to be defined manually at initialization(PKs are automatically defined). Types can be further annotated by using `Optional[]` to define whether or not the attribute can be null. For example `Optional[str]` is supplied to the `first_name` attribute, which signals to SQLAlchemy that it isn't necessary and *could* be null.

Towards the bottom is `password` and `groups`. These two attributes are important because they are defined as relationships. [Relationships](https://docs.sqlalchemy.org/en/20/orm/basic_relationships.html) are ways of SQLAlchemy allowing a developer to call tables related to this one by calling the attribute. For example:
```python
    fabius = User(display_name='FabulousB',
                  email='fabulousbile@chaos.org')
    fabius.password = [Password(user_id=fabius,
                           password='Fabulous')]  #Note that the entry must enclosed as a list/list-like structure.
    db.session.add(fabius)
    db.session.commit()
```
This will commit not just the `User` entry, but the `Password` entry associated with it. In the case of the `User` model, it has one password, but its `groups` entry will return all groups associated with it.

### SQL Function Modules
The SQL Function modules, such as 

* `sql_query.py` and 
* `sql_update.py` 

are meant to query and update the database ONLY. When creating functions for this section, keeping the [Session](https://docs.sqlalchemy.org/en/20/orm/session.html) guide open will help in writing out functions.

#### `sql_update.py`

This module will handle all the CREATE, UPDATE, and (rarely) DELETE functions in the database. Functions written here should be designed to take data *directly*, not manipulate it before entry. For example:

```python
def add_user(user_info: dict):
    new_user = User(display_name=user_info['display_name'],
                    email=user_info['email'])
    new_user_pass = Password(user_id=new_user,
                             password=user_info['password'])
    new_user.password = [new_user_pass]
    db.session.add(new_user)
    db.session.commit()
    return new_user
```

The function `add_user()` takes information and puts straight into the database. Things like password hashing or confirmation of legal passwords would happen in `authenticate.py`. 

#### `sql_query.py`

This module contains every function designed to READ in the database. It will also contain checks to confirm whether or not records exist or have been changed. For example:

```python
def get_user(email: str):
    stmt = select(User).filter_by(email=email)
    user = db.session.execute(stmt).first()
    if user is not None:
        return db.session.execute(stmt).first()[0]
    return None

def is_user(email: str):
    return get_user(email) is not None
```

The function `get_user` returns a `User` object containing a user record which can be used elsewhere in the back-end, such as `is_user` in confirming that a supplied email has an associated record. These are simple, straightforward transactions that are made to simplify python functions. Ideally, these modules will be the only ones that import table models.

### `authenticate.py`

Everything in this module is designed to handle the logic flow of logging in users, confirming passwords, registering users and defining session functions. An important distinction between this module and the SQL Functions modules is that `authenticate.py` does the checking, and the SQL Functions fetch or emit the information. For example:

```python
def valid_secret(secret: str):
    return re.fullmatch(r"(?=.*\d)(?=.*[a-z])(?=.*[A-Z])(?=.*[!\"#$%&'()*+,-./:;<=>?@\[\]^"
                        r"_`{|}~]).{12,}", secret)

def register_user(email: str, password: str):
    if query.is_user(email):
        raise RegistrationError('ERROR: An account already exists with this email.')
    if not valid_secret(password):
        raise RegistrationError(
            'Passwords must at least 12 characters long, include 1 uppercase letter, 1 lowercase '
            'letter, 1 number, and 1 special character (!"#$%&\'()*+,-./:;<=>?@[\\]^_`{|}~).')
    hashword = bcrypt.hashpw(password.encode('utf-8'), bcrypt.gensalt())
    update.add_user({'display_name': '', 'email': email, 'password': hashword})
    return True
```

In `register_user`, SQL Functions are used to fetch information or confirm the existence of information, but the authenticate functions themselves confirm passwords, and hash passwords before passing that information to an update function.

Additionally, this is where functions for [flask-login](https://flask-login.readthedocs.io/en/latest/) are made. The default functions like session class(defined as `UserSession()`), `user_loader()` and `request_loader()` are defined, but the login function also initiates a session.

```python
def login(email: str, password: str):
    if not query.is_user(email):
        raise LoginError('This email is not attached to an account.')
    user_id = query.get_user(email).id
    if bcrypt.checkpw(password.encode('utf-8'), query.get_hashword(user_id)):
        flask_login.login_user(UserSession(email))  #flask_login specific function that will start the session.
        return True
    return False
```

### routes.py
Here is where we talk with the front-end. It should import `routes` from the set up variable in `db_setup.py`. It should also only need to import `authenticate.py` in order to get the functions working. This is an example of untested registration page:

```python
@routes.route('/sign-up', methods=['GET', 'POST'])  # REGISTRATION PAGE
def sign_up():
    error = ''
    if request.method == 'POST':  # Triggers if a user hits submit on a registration form.
        try:
            register_user(request.form['email'],request.form['password'])
        except RegistrationError as e:
            error = e
        return redirect(url_for('routes.index'))
    title = 'Sign up!'
    return render_template('sign-up.html', title=title, error=error)
```

The template waits for the route to return a POST request with information from the form and then will forward that as a registration request. All of the work will get handled by `authenticate.py` through the SQL Functions, which inherit from the tables.