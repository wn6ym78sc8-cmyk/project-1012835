# Plant Watering Tracker

Student: Sude Turkcan

Student Code: 1012835

Course: Introduction to Programming

Department: Computer engineering

## 1. Project Overview
Plant Watering Tracker is a web application for people who want to take better care of their plants. It's for people who have plants and want to remember when to water them. The main purpose of my project is to calculate the next watering date for each plant. Users will be able to create an account, add plants, set watering intervals and update plant information. And my application will also include some additional parts to make plant care more enjoyable. (planned features)

## 2. Current Features

- User registration and login.
- Secure password hashing.
- User session management and logout.
- Adding personal plants.
- Viewing plants in the dashboard.
- Storing user and plant information in an SQLite database.

## 3. Planned Features

- Automatic next watering date for each plant.
- Watering history 
- Six different plant categories.
- Weather information to support plant care.
- Dark mode option.
- Optional mini-games and a points system.
- Cosmetic rewards such as pot skins and watering can skins.

## 3. Mini games and reward system
users will be able to play some mini games and collect points from them. Points can be used to unlock some items, such as:

- Different plant pot designs.
- Watering can skins.
- Decorative sticks for plant soil.

(The reward system will be optional. Users will be able to use the main features without playing games.)

## 4. Technologies Used
I will use Python and Flask to build the main part and handle the backend operations.
SQLite will be used to store user accounts, plant information and watering records.
HTML and CSS will be used to create the pages and design the application. I will use Javascript for mini-games. 

## 5. My Goal
My goal is to create a useful and easy-to-use application which helps people follow their plants. I also want to make plant care more interesting by adding a few mini games.

## 6. Database design
The SQLite database is used to store user information, hashed passwords, registered plants and watering history. It helps users manage their plants and track watering dates.

There is three main database tables:



**1. Users Table**
- id: Unique ID for each user.
- username: User's name.
- email: User's email address.
- password_hash: Securely hashed password.
- created_at: Account creation date.

**2. Plants Table**
- id: Unique ID for each plant.
- user_id: Connects the plant to its owner in the Users table.
- plant_name: Name of the plant.
- category: Plant category.
- watering_interval: Number of days between watering.
- last_watered: Date of the last watering.
- next_watering: Calculated next watering date.

**3. Waterings Table**
- id: Unique ID for each watering record.
- plant_id: Connects the record to a plant in the Plants table.
- watering_date: Date when the plant was watered.
- notes: Optional notes about watering.

## 7. Application Routes
- **1. `/`**: This is the main page of the application. Users can go to the login or registration page from here.

- **2. `/register`**: Users can create a new account by entering their information. Passwords will be stored securely as hashes.

- **3. `/login`**: Registered users can log in with their email and password. A session will be created after a successful login.

- **4. `/logout`**: Users can log out of their accounts. Their current session will be ended.

- **5. `/dashboard`**: Users can see their registered plants on this page. They can check the next watering dates.

- **6. `/plants/add`**: Users can add new plants by entering their names, categories and watering intervals.

- **7. `/plants/<int:plant_id>/edit`**: Users can change the information of their plants whenever they need to.

- **8. `/plants/<int:plant_id>/delete`**: Users can remove plants from their personal list.

- **9. `/plants/<int:plant_id>/water`**: Users can record when they water a plant. The application will calculate the next watering date.

## 8. main pages

- **Home Page**
This is the first page users will see when they open the application. They can go to the login or registration page from here.
- **Register Page**
Users can create a new account by entering their username, email and password.
- **Login Page**
Users can log in to their accounts using their email and password.
- **Dashboard**
Users can see their plants and check which plants need watering. The next watering dates will also be shown here.
- **Add Plant Page**
Users can add a new plant by entering its name, category and watering interval.
- **Edit Plant Page**
Users can update their plant information, such as the plant name or watering interval.
- **Mini Games Page**
Users can play small games related to plants and collect points. These points can be used to unlock decorative items.
- **Settings Page**
Users can change application settings, including the dark mode option.

## 9. special feature and algorithm

### 9.1 Next Watering Date
The main special feature of my project is calculating the next watering date for each plant. The application will use the last watering date and the watering interval to calculate the next date.

When a user waters a plant, the last watering date will be updated and a new date will be calculated.

### 9.2 Linear Search Algorithm
I plan to use a Linear Search algorithm to help users find their plants by name. The application will check the plants one by one until it finds the name entered by the user.

If the plant is found, it will be shown in the search results. If there is no match, a message will be displayed.

## 10. project structure
```text
project-1012835/
├── app.py
├── helpers.py
├── schema.sql
├── requirements.txt
├── README.md
├── AI_Log.md
├── templates/
│   ├── layout.html
│   ├── index.html
│   ├── register.html
│   ├── login.html
│   ├── dashboard.html
│   ├── add_plant.html
│   └── edit_plant.html
├── static/
│   ├── styles.css
│   └── script.js
└── instance/
    └── plants.db
```

### 10.1 File Descriptions
- **app.py:** Contains the main Flask application and application routes.
- **helpers.py:** Contains additional Python functions used in the application.
- **schema.sql:** Contains the SQL commands for creating the database tables.
- **requirements.txt:** Lists the Python packages needed to run the project.
- **templates/:** Contains the HTML pages of the application.
- **static/styles.css:** Contains the design and styling of the pages.
- **static/script.js:** Contains JavaScript code for interactive features.
- **instance/plants.db:** Stores the application data in an SQLite database.
- **README.md:** Provides information about the project and how to run it.
- **AI_Log.md:** Contains a record of how AI tools were used during development.    

## 11. How to Run
To run the application, Python must be installed on the computer.
1. Download or clone the project from GitHub.
2. Open the project folder in the terminal.
3. Install the required packages:
   `pip install -r requirements.txt`

4. Start the Flask application:
   `flask run`

5. Open the local address shown in the terminal in a web browser.



