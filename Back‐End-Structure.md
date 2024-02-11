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

### `db_setup.py`
Information used by the rest of the backend and stored in master variables such as `db`, `app`, or `routes` is created and stored here and then fired away to inheriting modules. Putting configuration here makes it save to distribute a Flask/SQLAlchemy in several modules like we have. So far we instantiate the following here:
- Environment variables
- Template and static directories
- The `app` variable
- The `db` variable
- The `login_manager` variable
- Associative tables that handle weak-relationships between tables such as `user_membership`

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

