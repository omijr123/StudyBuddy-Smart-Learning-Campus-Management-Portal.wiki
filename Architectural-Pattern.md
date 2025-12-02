# Coding Architecture & Implementation 

## 1. Architectural Pattern

The **Study Buddy** platform is built using the **MVC (Model-View-Controller)** architectural pattern. This design pattern divides the application into three interconnected parts, ensuring a separation of concerns and making the codebase easier to maintain and scale.

### The MVC Components

* **Model:** Manages the data and business logic. It interacts directly with the database (e.g., fetching study groups, saving user data).
* **View:** The user interface (Frontend). It displays data provided by the Controller and sends user actions (clicks, inputs) back to the Controller.
* **Controller:** The brain of the application. It handles user requests (from Routes), processes data (using Models), and determines what response/view to send back to the user.

---

## 2. Technology Stack

| **Component** | **Technology** | **Description** | 
| :--- | :--- | :--- |
| **Frontend** | HTML5, CSS3, JavaScript | Used for building responsive Views and client-side interactions. | 
| **Backend** | Node.js | The runtime environment for executing JavaScript on the server. | 
| **Framework** | Express.js | A minimal framework for handling routing and middleware. | 
| **Database** | MongoDB (Recommended) | NoSQL database for storing User and Study Group data. | 

---

## 3. Directory Structure

We follow a strict folder hierarchy to keep frontend assets and backend logic separate.

```text
StudyBuddy/
├── public/                 # Static files (accessible by browser)
│   ├── css/                # Stylesheets
│   ├── js/                 # Client-side scripts
│   └── images/             # Static images
├── src/
│   ├── config/             # Database configuration & env variables
│   ├── controllers/        # Request logic (The "C" in MVC)
│   ├── models/             # Data schemas (The "M" in MVC)
│   ├── routes/             # API route definitions
│   └── views/              # HTML files (The "V" in MVC)
├── app.js                  # Main application entry point
├── package.json            # Dependencies and scripts
└── README.md               # Project documentation
```
## 4. Naming Conventions

### General Rules

* **File Names:** Use `camelCase` for JS files (e.g., `userController.js`) and `kebab-case` for CSS/HTML (e.g., `study-group.html`).

* **Variables:** Use `camelCase` (e.g., `isLoggedIn`, `studyGroupList`).

* **Constants:** Use `UPPER_SNAKE_CASE` (e.g., `MAX_USER_LIMIT`, `DB_CONNECTION_STRING`).

### MVC Specifics

* **Models:** PascalCase, singular (e.g., `User.js`, `StudyGroup.js`).

* **Controllers:** `camelCase`, suffixed with 'Controller' (e.g., `authController.js`, `studyController.js`).

* **Routes:** `camelCase`, suffixed with 'Routes' (e.g., `userRoutes.js`).

## 5. API Flow

1. **Request:** Client sends a request (e.g., `GET /study-groups`).

2. **Route:** `routes/studyRoutes.js` matches the URL and forwards it to the controller.

3. **Controller:** `studyController.js` asks the **Model** for data.

4. **Model:** `StudyGroup.js` fetches data from the database.

5. **Response:** The Controller sends the data back to the **View** (HTML) or as JSON.


# Code Implementation Example

Below is a simplified implementation of the MVC pattern for the "Study Group" feature.

### 1. Main Entry Point (`app.js`)

This file initializes the Express app and connects all the parts.

```javascript
const express = require('express');
const path = require('path');
const studyRoutes = require('./src/routes/studyRoutes');

const app = express();
const PORT = 3000;

// Middleware to parse JSON and serving static files
app.use(express.json());
app.use(express.urlencoded({ extended: true }));
app.use(express.static(path.join(__dirname, 'public')));

// Use Routes
app.use('/study-groups', studyRoutes);

// Default Route (Home)
app.get('/', (req, res) => {
    res.sendFile(path.join(__dirname, 'src', 'views', 'index.html'));
});

app.listen(PORT, () => {
    console.log(`Study Buddy Server running on http://localhost:${PORT}`);
});
```
2. The Model (src/models/StudyGroup.js)

In a real app, this would connect to a database. Here, we use a simple array to simulate data structure.
```
JavaScript

// Simulating a Database Model
const groupsDB = [
    { id: 1, topic: 'Calculus 101', members: 4, time: '10:00 AM' },
    { id: 2, topic: 'Intro to Node.js', members: 12, time: '2:00 PM' }
];

class StudyGroup {
    static getAll() {
        return groupsDB;
    }

    static add(topic, time) {
        const newGroup = {
            id: groupsDB.length + 1,
            topic,
            members: 1,
            time
        };
        groupsDB.push(newGroup);
        return newGroup;
    }
}
module.exports = StudyGroup;
```

3. The Controller (src/controllers/studyController.js)

Handles the logic: gets data from the Model and sends it to the client.
```
JavaScript

const StudyGroup = require('../models/StudyGroup');

// Get all groups
exports.getGroups = (req, res) => {
    const groups = StudyGroup.getAll();
    res.json(groups);
};

// Create a new group
exports.createGroup = (req, res) => {
    const { topic, time } = req.body;
    if (!topic || !time) {
        return res.status(400).json({ error: 'Please provide topic and time' });
    }
    const newGroup = StudyGroup.add(topic, time);
    res.status(201).json(newGroup);
};
```

4. The Routes (src/routes/studyRoutes.js)

Maps URLs to Controller functions.
```
JavaScript

const express = require('express');
const router = express.Router();
const studyController = require('../controllers/studyController');

// GET /study-groups/
router.get('/', studyController.getGroups);

// POST /study-groups/create
router.post('/create', studyController.createGroup);

module.exports = router;
```

5. The View (src/views/index.html)

The frontend interface that interacts with our API.
```
HTML

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Study Buddy Platform</title>
    <style>
        body { font-family: sans-serif; max-width: 800px; margin: 2rem auto; padding: 0 1rem; }
        .group-card { border: 1px solid #ddd; padding: 1rem; margin-bottom: 1rem; border-radius: 8px; }
        .btn { background-color: #007bff; color: white; padding: 0.5rem 1rem; border: none; cursor: pointer; }
    </style>
</head>
<body>
    <h1>Study Buddy Dashboard</h1>
    
    <div id="create-group">
        <h3>Create New Session</h3>
        <input type="text" id="topic" placeholder="Subject Topic">
        <input type="text" id="time" placeholder="Time">
        <button class="btn" onclick="createGroup()">Add Group</button>
    </div>

    <hr>

    <h3>Available Study Groups</h3>
    <div id="group-list">Loading...</div>

    <script>
        // Fetch and display groups
        async function loadGroups() {
            const response = await fetch('/study-groups');
            const groups = await response.json();
            
            const container = document.getElementById('group-list');
            container.innerHTML = groups.map(g => `
                <div class="group-card">
                    <h4>${g.topic}</h4>
                    <p>Time: ${g.time} | Members: ${g.members}</p>
                </div>
            `).join('');
        }

        // Create group
        async function createGroup() {
            const topic = document.getElementById('topic').value;
            const time = document.getElementById('time').value;

            await fetch('/study-groups/create', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ topic, time })
            });
            
            loadGroups(); // Refresh list
        }

        // Load on start
        loadGroups();
    </script>
</body>
</html>
```