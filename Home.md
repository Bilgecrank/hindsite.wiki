# hindsITe
Welcome to the hindsite wiki!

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

 
