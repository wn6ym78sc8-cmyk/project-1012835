# AI Usage Log

**Project Name:** Plant Watering Tracker  
**Student:** Sude Turkcan  
**Student Code:** 1012835  
**Course:** Introduction to Programming  
**AI Tool Used:** ChatGPT

---

## 1. Purpose of Using AI

During the Plant Watering Tracker project, I used ChatGPT as a support tool.

I did not use AI to create the entire project. I used explanations, guidance and small code examples to improve my understanding 

---

## 2. Areas Where AI Assistance Was Used

### 2.1. Understanding Flask and Python

I asked Chatgpt to explain how Flask works and how to create routes for different pages of a web application.

Some of the topics I studied included:

- How to create Flask routes using `@app.route()`.
- How to receive information from HTML forms using `request.form`.
- How to redirect users between different pages.
- How to display HTML pages using `render_template()`.
- How to use `url_for()` to connect application routes.

### 2.2. Debugging and Testing

During development, I sometimes received unexpected results or encountered problems.

I used ChatGPT to understand the possible causes and learn how to solve them.

Examples of the problems :

- Redirecting users to the correct page after login.
- Checking why a page displayed different content than expected.
- Making sure the dashboard displayed the plants belonging to the user who is logged in.
- Testing the logout process.
- Checking the project folder structure.

I tested the suggested changes in the application and checked the results before continuing.

### 2.3. SQLite Database

I studied:

- Creating database tables.
- Primary keys and foreign keys.
- Relationships between users, plants and watering records.
- Inserting information into a database.
- Reading information with SELECT queries.
- Updating and managing database records.
- Using parameterized SQL queries.

### 2.4. HTML Templates and Flask Integration

I asked for explanations about how HTML templates work with Flask.

The topics included:

- Using Jinja template syntax.
- Extending a common layout with `{% extends %}`.
- Creating reusable page sections with `{% block content %}`.
- Displaying database information with template variables.
- Using loops to display multiple plants.

### 2.5. User Registration and Authentication

I received explanations about how user registration and login systems work.

The assistance covered:

- Collecting username, email and password information.
- Checking whether required form fields are empty.
- Storing passwords as hashes instead of plain text.
- Using `generate_password_hash()` and `check_password_hash()`.
- Using Flask sessions to keep users logged in.
- Ending a user session during logout.

---

## 3. Examples of Questions Asked

These are some examples I asked while developing:

- How do Flask routes work?
- How can I securely store user passwords?
- How do I connect SQLite tables using foreign keys?
- How can I display database information in an HTML template?
- How can I make sure users only see their own plants?
- Why does my application redirect to the wrong page after login?
- How can I test whether logout works correctly?
- How should I organize my project files for submission?

These questions helped me understand the application step by step instead of only focusing on the final result.

### AI Usage Records

| Date | AI question / prompt | What I used from the AI response and my own changes |
|---|---|---|
| 22 December 2026 | How should I prepare my README.md file? | I used the guidance to describe the project and separate current features from planned features. I reviewed and edited the README content. |
| 25 December 2026 | How should I organize my project files for submission? | I used the explanation about separating Python files, templates, static files and database files. I reviewed my project folder structure. |
| 28 December 2026 | How do Flask routes work? | I used the explanation to understand how Flask routes connect URLs to Python functions. I reviewed the routes in my `app.py` file. |
| 28 December 2026 | Why does my application redirect to the wrong page after login? | I used the explanation about `redirect()` and `url_for()`. I checked the login route, corrected the redirect destination and tested the login process again. |
| 28 December 2026 | How can I securely store user passwords? | I learned why passwords should be stored as hashes instead of plain text. I reviewed the registration and login code. |
| 28 December 2026 | How do Flask sessions work? | I learned how sessions store information about logged-in users. I checked how the application stores the user ID and username. |
| 29 December 2026 | How do primary keys and foreign keys work in SQLite? | I used the explanation to understand relationships between database tables. I reviewed the Users, Plants and Waterings tables in `schema.sql`. |
| 29 December 2026 | How can I display database information in an HTML template? | I learned how Flask passes database records to templates using `render_template()`. I checked the dashboard route and tested the plant information display. |
| 29 December 2026 | How can I make sure users only see their own plants? | I used the explanation about filtering records with the logged-in user's ID. I reviewed the SQL query in the dashboard route. |
| 29 December 2026 | How can I add new plant information to an SQLite database? | I learned how INSERT queries save information. I tested adding a plant through the application form. |
| 29 December 2026 | How can I test whether logout works correctly? | I used the explanation about clearing session information. I tested logout and checked access to the dashboard afterwards. |
| 29 December 2026 | How can I display multiple plants using HTML templates? | I learned how Jinja loops display database records. I reviewed the loop in `dashboard.html` and tested the plant list. |



---

## 4. My Own Work and Contributions

I was responsible for developing and organizing the Plant Watering Tracker project.

My own work included:

- Choosing the Plant Watering Tracker topic.
- Planning the main purpose and features of the application.
- Organizing the project folders and files.
- Working on the Flask application structure.
- Preparing the database structure with the Users, Plants and Waterings tables.
- Working on the HTML pages for registration, login, dashboard and adding plants.
- Connecting plant information to the database.
- Testing registration and login.
- Testing the process of adding plants and displaying them on the dashboard.
- Checking and correcting problems during development.
- Preparing the project documentation.

I used AI explanations to improve my understanding and help me solve problems. I reviewed and tested the suggested changes in my application.

---

## 5. Planned Development

Some features of the Plant Watering Tracker are planned for later development.

These include:

- Automatic calculation of the next watering date.
- Watering history and schedule tracking.
- Weather information.
- Dark mode.
- Optional mini-games and a points system.
- Cosmetic rewards for plants and watering equipment.

---

## 6. Final Note

ChatGPT was used as a learning assistant during the development of this project. It helped me understand programming concepts, investigate errors and improve my knowledge of Flask, Python, SQLite and HTML.

The project development, testing and final decisions were my responsibility.
