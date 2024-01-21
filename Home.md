# hindsITe
Welcome to the hindsite wiki!

<img width="200" alt="hindsite" src="https://github.com/Bilgecrank/hindsite/assets/8432868/9c6450da-295c-4004-a015-d1c8886e275d">

## Project Overview 

hindsITe is a collaborative sprint retrospective tool designed for Scrum Masters and Developers to work together to reflect on the scrum process, identify areas the team is strong in, and areas that could benefit from process improvement. It empowers the Product Owner to represent the customer and stakeholder needs and enables them to make decisions regarding the product backlog. Users of hindsITe can conduct more efficient, data-driven retrospectives and get back to what’s important to their end-users, developing new features and fixing bugs. It empowers the developers to be more flexible in their approach and enables them to take advantage of process improvements many times during the software development lifecycle with the following features: 

* Organizes all aspects of the retrospective piece of the scrum process. It has a user-friendly, customizable interface that allows teams to join, and manage retrospective boards with different templates and formats.
* Collects and organizes feedback from each team member securely, using cards, comments, votes and emojis.
* Has a participant mode and facilitator mode that helps teams run effectively and efficiently with agendas, guided discussions, and a timer. 
* Allows facilitators to create and assign action items to team members, monitor progress and completion. 
* Provides a means to export and archive retrospective data and reports, as well as access previous retrospectives for reference and analysis. 
* Integrates with Jira and GitHub to better manage workflows and provides a more seamless experience. 

### Technical Requirements 

hindsITe will be using the following technical stack for the development of the sprint retrospective application: 

* Languages: HTML, CSS, SCSS, JavaScript, Python 
* Frameworks/Libraries: Bootstrap 5, Flask, Flask-Login 
* Database: MySQL 
* Code Repository: GitHub 
* Documentation: Microsoft Word 
* Communication: Discord 
* Collaboration: Jira, FIGMA 

### User Requirements 

* Modern web browser that supports HTML5, CSS3, and JavaScript 
* High speed internet connection 
* Email address for logging in 
* Keyboard and Mouse, or Touch Input for mobile. 

## User Personas 
<img width="390" alt="scrum" src="https://github.com/Bilgecrank/hindsite/assets/8432868/227d7719-1462-4a5b-8f2e-bbd43a0bc3c7">

<img width="389" alt="owner" src="https://github.com/Bilgecrank/hindsite/assets/8432868/8d04f034-568e-4a8d-aec7-c4cebcf25964">

<img width="389" alt="developer" src="https://github.com/Bilgecrank/hindsite/assets/8432868/b0a3df38-6367-45fc-8bf7-aa914cde86f3">

## Features and Functionalities 

The hindsITE sprint retrospective app will have the following features and functionalities: 

### User Interface 

User-friendly, customizable interface: The app will have a simple and intuitive user interface that allows users to easily create, join, and manage retrospective sessions. The app will also allow users to customize the interface according to their preferences, such as choosing different themes, layouts, and formats for the retrospective board. 

* Task: Design and implement the user interface for the retrospective board 
  * Subtask: Create wireframes and mockups for the board layout and elements 
  * Subtask: Develop the front-end code for the board using HTML, CSS, and JavaScript 

* Task: Allow users to join and manage retrospective boards 
  * Subtask: Implement user authentication and authorization with Flask-Login 
  * Subtask: Create a database schema and API for storing and retrieving board data using MySQL 
  * Subtask: Develop the back-end logic for creating, updating, deleting, and joining boards using Python and Flask. 

### Facilitator Mode 

The app will have a facilitator mode that helps users run effective and efficient retrospectives, with features such as agendas, timers, guided discussions, and questions. The app will also allow users to switch between facilitator and participant modes, depending on their role and permissions. 

* Task: Enable user to switch to facilitator mode and access additional features 
  * Subtask: Design and implement facilitator mode toggle and UI elements 
  * Subtask: Develop the front-end and back-end logic for enabling and disabling facilitator mode and checking user permissions 
  * Subtask: Test and debug functionality and security 

* Task: enable facilitators to set agendas, guide discussions, and use a timer 
  * Subtask: design and implement the agenda, discussion, and timer components for the board 
  * Subtask: develop the front-end and back-end logic for creating, updating, deleting, and displaying agendas, discussions, and timers on the board 
  * Subtask: Test and debug the agenda, discussion, and timer functionality and synchronization

### Participant Mode 

The app will have a participant mode that allows users the basic functionalities like joining retrospective sessions, creating and editing cards, follow the guidance of the facilitator, contribute to action items, and provide feedback on cards and action items in the form of votes, emojis, and comments. 

* Task: Join the retrospective session using a link, code, or invitation from the facilitator 
  * Subtask: Design and implement the user interface for the join session screen 
  * Subtask: Enable users to join the session using a link, code, or invitation 

* Task: Create and edit cards on the board, which are the units of feedback and ideas 
  * Subtask: Enable users to add, edit, move, and delete cards on the board 

* Task: Follow the facilitator’s guidance and instructions throughout the retrospective 
  * Subtask: Enable users to view the facilitator’s agenda, timer, discussion topic, or question 

* Task: Contribute to the action items, which are the tasks or steps that the team agrees to take in the next sprint to improve their performance and collaboration 
  * Subtask: Enable users to create and assign action items to themselves or others 
  * Subtask: Enable users to view the progress and completion of action items 

### Feedback Collection and Organization 

Feedback collection and organization: The app will enable users to collect and organize feedback from each team member securely, using cards, comments, votes, and emojis. The app will also allow users to sort, filter, group, and move the cards on the board to facilitate the analysis and action planning. 

* Task: Enable users to create and edit cards on the board 
  * Subtask: Design and implement the card component with fields for title, description, category, and status 
  * Subtask: Develop the front-end and back-end logic for adding, editing, moving, and deleting cards on the board 
  * Subtask: Test and debug the card functionality and synchronization 

* Task: Enable users to comment, vote, and react on cards 
  * Subtask: Design and implement the comment, vote, and emoji components for the card 
  * Subtask: Develop the front-end and back-end logic for posting, editing, deleting, and displaying comments, votes, and emojis on cards 
  * Subtask: Test and debug the comment, vote, and emoji functionality and synchronization 

### Action Items 

The app will enable users to create and assign action items to team members, monitor progress and completion, and integrate with other tools, such as Jira and GitHub. The app will also allow users to export and download the action items for future reference and follow-up. 

* Task: Enable facilitators to create and assign action items to team members 
  * Subtask: Design and implement the action item component with fields for title, description, assignee, and status 
  * Subtask: Develop the front and back-end logic for adding, editing, deleting, adn assigning action items on the board 
  * Subtask: Test and debug the action item functionality and synchronization 

* Task: Enable facilitators and team members to monitor progress and completion of action items 
  * Subtask: Design and implement the progress and completion indicators for the action items 
  * Subtask: Develop the front and back-end logic for updating and displaying progress and completion of action items on the board 
  * Subtask: Test and debug progress and completion functionality and synchronization 

### Data Export and Archive 

The app will enable users to export and download the retrospective data and report in various formats, such as PDF, CSV, or JSON. The app will also allow users to access previous retrospectives for reference and analysis. 

* Task: Enable users to export and download retrospective data and reports 
  * Subtask: Design and implement the export and download buttons and UI elements 
  * Subtask: Develop the front and back-end logic for generating data and reports in various formats (CSV, JSON) 
  * Subtask: Test and debug the export and download functionality and performance 

* Task: Enable users to access previous retrospectives for reference and analysis 
  * Subtask: Design and implement the archive and access buttons and UI elements 
  * Subtask: Develop the front and back-end logic for storing and retrieving previous retrospective data and reports from the database 
  * Subtask: Test and debug the archive and access functionality and performance 

### Prioritization of Features 

The features and functionalities are prioritized as follows: 

* Required: User-friendly, customizable interface; Feedback collection and organization; Facilitator mode; Participant mode; Action Items; Secure authentication; group invites 
* Desired: Data export and archive 
* Optional: Integration with Jira and GitHub 

## Use Cases 

### 1. Facilitator Use Case 

* Objective: Streamline the organization and execution of retrospective meetings. 
* Essential Features:  
  * Comprehensive control for session setup and management. 
  * Efficient tools for gathering and organizing real-time feedback. 
  * Capabilities to create, allocate, and monitor actionable tasks. 

### 2. Product Owner Use Case 

* Objective: Align product development with customer and stakeholder feedback. 
* Essential Features:  
  * Advanced tools for analyzing retrospective data and generating reports. 
  * Seamless integration with existing project management platforms to aid in backlog management. 
  * Insightful feedback analysis features aid in strategic planning and decision-making. 

### 3. Participant Use Case 

* Objective: Facilitate active involvement in retrospectives and task follow-ups. 
* Essential Features:  
  * User-friendly interface for interactive feedback during meetings. 
  * Features to view, update, and track personal and team action items. 
  * Easy access to meeting summaries and relevant materials for ongoing reference. 

### Integrating use cases into the project plan 
* Feature Development: Prioritize the inclusion of these role-specific features in the app's design and development stages. 
* Quality Assurance: Customize test scenarios for each use case, ensuring the app effectively serves facilitators, product owners, and participants. 
* Risk Management: Identify and address potential role-specific challenges, devising appropriate strategies to mitigate these risks.  

## Schedule
<img width="588" alt="gantt chart" src="https://github.com/Bilgecrank/hindsite/assets/8432868/da015420-382e-4e95-9001-c7becd143ebb">

## Risk Assessment

ID | Risk | Likelihood | Impact | Owner | Preventative | Damage Control 
-- | -- | -- | -- | -- | -- | -- 
1 | Project is not well defined | Medium | High | Product Owner | Well-defined specifications will be drafted to give a clear project vision. | Sprint meetings will be held every two days to ensure that members stay on track.
2 | A developer is unable to work due to illness/ loss of hardware | Low | High | Project Manager | Project expectations will be defined ahead of time to know where responsibilities lie in case of an emergency. | Reassign issues to other members while sick collaborators indisposed.
3 | Lack of communication | Medium | Low | Project Manager | Sprint meetings will be conducted regularly (every other day to a week). Issues will be posted to GitHub and cards will be set in Jira. | Ensure that methods/tools of communication are in line with Project’s needs and people’s preferences.
4 | Scope Creep | Medium | Medium | Project Manager | Commit to the agreed specification and user guide when draft is approved. | Reinforce use of specification as a guide when conducting code reviews
5 | Delay in Assignment Completion | Low | High | Project Manager | Create clear deadlines for all actions. Implement a Gantt chart to give clear goals. | Restructure deadlines; workflow; or expectations.
6 | Delay in Pull Request (PR) Approval | Low | Medium | Repo Manager | Have notifications in place for new pull requests. Have no PR sit longer than a day. | Communicate with repo manager; consider reassignment if continuous
7 | Loss of code/ repository | Low | High | Repo Manager | Local copies of code will be maintained on individual machines. | Push repos to new provider (Bitbucket) until the new repository can be restored.
8 | Scheduling issues/ conflicts | Medium | Medium | Project Manager | Times for availability are made known to the Project Manager, and meetings are scheduled during collaborator availability. Ensure notifications go out and are seen by all collaborators. | Reassess collaborator availability; ensure that collaborators are being clear with their time commitments.
9 | Absent Collaborator (Lack of Effort) | Low | High | Project Manager | Declare clear expectations of collaborators’ work and deadlines. Ensure all expectations are communicated clearly prior to execution. | Counsel collaborator on missed expectations; reassess expectations; refer collaborator to instructor. If the issue is planning, reassess forms of communication to ensure all goals are clear.
10 | Unexpected Security Vulnerability | Low | Medium | Product Owner | Maintain awareness of any issues with non-core libraries used in project. Keep an eye on any potential vulnerabilities that emerge in core libraries. | Review vulnerability posting; patch vulnerability in code as soon as possible and push to development.
11 | Lack of communication from stakeholder  (instructor) | Low | High | Product Owner | Ensure that project phases are being completed in line with the rubric. Any deviations are communicated to the instructor. | Hold back any potential commits/edits/ updates that do not comply with published rubric and expectations until stakeholder communicates otherwise.

## Communication Plan 

### Communication Channels 

Discord: 
* General Channel: Used for day-to-day communication and general discussions.
* Meetings Channel: Specifically designed for organizing and conducting meetings.
* Announcements Channel: Reserved for important updates and announcements.

Jira: 
Scrum Meetings: Jira is used for scheduling and documenting scrum meetings and discussions. 

### Meeting Schedule 
* Daily Scrum Meetings:
  * Frequency: Daily 
  * Platform: General Channel on Discord 
  * Time: Specify the designated time for the daily scrum meetings. 
* Sprint Retrospectives 
  * Frequency: At the end of each sprint 
  * Platform: Meetings Channel on Discord or Jira 
  * Time: Specify the designated time for sprint retrospectives. 
* Bi-Weekly Progress Meetings
  * Frequency: Every two weeks 
  * Platform: Meetings Channel on Discord 
  * Time: Specify the designated time for bi-weekly progress meetings. 
* Reporting Structure: Updates and Announcements
  * Platform: Discord Announcements Channel 
  * Frequency: As needed for major updates 

### Issue Tracking 

* Platform: Jira 
* Responsibility: Assigned team members are responsible for regularly updating and tracking issues. 

### Escalation Procedure 

In case of urgent matters or issues requiring immediate attention: 
* Designated Person or Team: Specify who team members should escalate concerns to. 
* Communication Channel: Specify the preferred communication channel for escalations. 

### Guidelines for Effective Communication 

* Be Clear and Concise: Clearly express ideas and provide necessary details. 
* Timely Responses: Respond to messages and notifications promptly. 
* Document Decisions: Important decisions and discussions should be documented in Jira or the relevant communication channel. 
* Use Appropriate Channels: Designated channels should be used for specific types of communication to maintain organization and clarity. 

### Respectful Communication 

* Maintain a professional and respectful tone in all communications. 

### Revision and Updates 

* This Communication Plan will be reviewed and updated weekly to accommodate any changes in project requirements or team dynamics. 
* This detailed plan ensures that communication is organized, efficient, and aligns with the needs and dynamics of the project team. Regular reviews and updates will help adapt the plan to any changes that may arise during the project.

## Quality Assurance Plan 

The project will use a [repository](https://github.com/Bilgecrank/hindsite) on GitHub to manage quality assurance and give stakeholders the ability to submit issues and request features. Issues will be used to guide development. The following plans and tools are in place to enforce quality: 

* **Trunk-based Development:** The hub will maintain a main branch and a development branch which tertiary branches will be created to submit commits to. When the development branch is ready for release, its commits are merged into the main branch. 
* **Pylint:** Code will be linted when submitted as a pull-request to ensure it is complying with PEP-8 standards. 
* **Code Reviews:** Pull requests to development will require review of another collaborator.   
* **GitHub Rulesets and Branch Protection:** The main branch is read-only and can only be committed to by the Repo Manager. The development branch can only be updated with pull requests. Neither branch can be forced commits or deleted.

## Threat Model
A threat model is essential to any application that seeks to enforce security by design. 

### Application Information 
General information about the Threat Model. 

Title | Description
-- | --
Application Name | hindsITe
Application Version | 0.1
Description | hindsITe is a tool to organize all aspects of the retrospective piece of the scrum process. It allows teams to join and manage retrospective boards with different templates and formats.
User 1 | Users, who will use the application to organize and manage teams
User 2 | Host, who will act as the provider for the application
Document Owner | Dakota W. Owen
Participants | The hindsITe Collaborators
Reviewer | --

### External Dependencies 
Elements that post a threat to the application outside the source code. 

ID | Description
-- | --
1 | The application will be centralized on a server, either privately owned or as part of a PaaS.
  |  

### Entry Points 
Open points in which an attack may interact with the system. This is typically areas where information is entered, fields/buttons, the like.

ID | Name | Description | Trust Levels
-- | -- | -- | --
1 | HTTPS Port | Primary access by Users is through a web-based front-end. | Anonymous User User with Valid Credentials User with Invalid Credentials
1.1 | Login Page | Login page for users to gain access to their teams and information. | User with Valid Credentials User with Invalid Credentials Facilitator Database Access Function
  |   |   |  

### Assets 
Assets relate to anything that an attack would find worthwhile to justify gaining access to this application 

ID | Name | Description | Trust levels
-- | -- | -- | --
1 | User Assets | Assets that relato to users and processes of a system. |  
1.1 | User Credentials | Username and password information for specific users. | User with Valid Credentials Database Access Function
1.2 | Privileged Organizational Information | Information that users may want to keep private within their organization. | User with Valid Credentials Database Access Function
2 | System | Assets relating to the application. |  
2.1 | Valid Login Session | A session with valid login credentials of a user. | User with Valid Credentials Database Access Function
2.2 | Access to Database Service | The ability to access the Database and functions related to it | Database Access Function
  |   |   |  

### Trust Levels 
Trust levels account represent the access rights that the application grants to users and systems outside itself. 
ID | Name | Description
-- | -- | --
1 | Anonymous User | A user who has accessed the application, but not provided credentials.
2 | User with Valid Credentials | A user who has accessed the application and has successfully logged in with valid credentials.
3 | User with Invalid Credentials | A user who has accessed the application, but has attempted to log in with invalid credentials.
4 | Facilitator | TODO: Define Facilitator role; does it have elevated access? Or is it a type of user?
5 | Database Access Function | The function used to reach back to the database and read/write data from it.
  |   |  

### Threat Categorization and Enumeration 

Threats are presented and categorized using the STRIDE framework. 
TODO: Enumerator further on threats

Threat Type | Threats
-- | --
Spoofing | Illegitimate user tries to guess user credentials. Illegitimate user has access to user credentials.
Tampering | Attempts to access information with illegitimate access.
Repudiation | No repudiation threats currently
Information Disclosure | Threat Actor attempts to inject SQL requests into fields to gain read access to database entries they do not have legitimate access to.
Denial of Service | No denial-of-service threats currently
Elevation of Privilege | No elevation of privilege threats currently

Threat Mitigations
Mitigations in place for listed threats.

ID | Threat | Threat Type | Mitigations
-- | -- | -- | --
1 | Illegitimate user tries to guess user credentials. | Spoofing | Impose rate-limiting to cut down on brute-force attacks Lock out users after a certain number of login attempts(TODO: determine number) Log all login attempts
2 | Illegitimate user has access to user credentials. | Spoofing | (TODO: Determine LoE for multi-factor authentication and preventing access due to compromised credentials)
3 | Threat Actor attempts to inject SQL requests into fields to gain read access to database entries they do not have legitimate access to. | Information Disclosure | Implement input validation on all user fields. Use a library that implements functions to prevent SQL Injection; or use parameterized queries
  |   |   |  
