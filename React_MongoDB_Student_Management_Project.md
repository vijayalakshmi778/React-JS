# React + MongoDB – Student Management Project

## 1. Project Overview

In this beginner-friendly project, we will build a **Student Management System**.

The user can:

- Add a student
- View all students
- Edit student details
- Delete a student

We will use the following technologies:

| Technology | Purpose |
|---|---|
| React | Frontend user interface |
| Node.js | Runs the backend JavaScript application |
| Express.js | Creates backend API routes |
| MongoDB Atlas | Stores student records in the cloud |
| Mongoose | Connects Node.js to MongoDB and works with student data |

> **Important:** React should not connect directly to MongoDB. The React application sends HTTP requests to the Node.js/Express backend. The backend connects securely to MongoDB.

## 2. Understand the Application Flow

```text
User
  |
  v
React Application (Frontend)
  |
  | HTTP requests: GET, POST, PUT, DELETE
  v
Node.js + Express (Backend API)
  |
  | Mongoose
  v
MongoDB Database
```

- **React** displays the form and student list.
- **Express** receives requests from React.
- **Mongoose** communicates with MongoDB.
- **MongoDB** stores the student records.

## 3. Install the Required Software

Install these tools before starting:

1. **Node.js and npm:** https://nodejs.org/
2. **Visual Studio Code:** https://code.visualstudio.com/
3. **MongoDB Atlas account:** https://www.mongodb.com/cloud/atlas
4. **Web browser:** Chrome, Edge, or Firefox

Check Node.js and npm installation in the VS Code terminal:

```bash
node -v
npm -v
```

If both commands display version numbers, the installation is successful.

## 4. Create a MongoDB Database Using MongoDB Atlas

We will use MongoDB Atlas so that students do not need to install MongoDB Server on their computers.

### Step 1: Create an Atlas account

1. Open https://www.mongodb.com/cloud/atlas.
2. Sign up or log in.
3. Create a new project. Name it `StudentManagement`.

### Step 2: Create a database cluster

1. Select **Build a Database** or the option to create a cluster.
2. Select the free/shared option if it is available for your account and region.
3. Choose a cloud provider and a region near your location.
4. Create the cluster and wait until it is ready.

### Step 3: Create a database user

1. Open **Database Access** in the Atlas menu.
2. Select **Add New Database User**.
3. Create a username and a strong password.
4. Give the user the permissions needed to read and write to the database (for this practice project, the built-in read/write role is sufficient).
5. Save the user details securely.

This database user is different from your MongoDB Atlas website login.

### Step 4: Configure network access

1. Open **Network Access**.
2. Select **Add IP Address**.
3. Add your current IP address.
4. Save the entry.

For a classroom where students connect from different networks, each student should add their own current IP address. Avoid allowing access from every IP address except when temporarily required for a controlled test; remove broad access afterwards.

### Step 5: Copy the MongoDB connection string

1. Open your cluster and select **Connect**.
2. Choose **Drivers**.
3. Select Node.js as the driver if prompted.
4. Copy the connection string. It will look similar to this:

```text
mongodb+srv://<db_username>:<db_password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority
```

We will place the username, password, and database name into the backend environment file in a later step.

**Note:** Replace the placeholders with your actual database username and password. If your password contains special characters, URL-encode those characters before using it in the connection string. Never share this connection string publicly.

## 5. Create the Project Folder

1. Open Visual Studio Code.
2. Select **File → Open Folder**.
3. Create and open a folder named `student-management`.
4. Open the VS Code terminal using **Terminal → New Terminal**.

The project will contain two separate applications:

- `backend` – Express API and MongoDB connection
- `frontend` – React user interface

## 6. Create the Backend Using Node.js and Express

### Step 1: Create the backend folder

In the VS Code terminal, run:

```bash
mkdir backend
cd backend
npm init -y
```

### Step 2: Install backend packages

```bash
npm install express mongoose cors dotenv
npm install --save-dev nodemon
```

What these packages do:

| Package | Purpose |
|---|---|
| express | Creates the backend server and API routes |
| mongoose | Connects to MongoDB and defines data models |
| cors | Allows the React development server to call the backend |
| dotenv | Reads environment variables from the `.env` file |
| nodemon | Restarts the backend automatically when files change |

### Step 3: Update `backend/package.json`

Open `backend/package.json`. In the `scripts` section, add the `dev` and `start` commands. Keep the dependencies created by npm.

For example, the scripts section should look like this:

```json
"scripts": {
  "dev": "nodemon server.js",
  "start": "node server.js"
}
```

### Step 4: Create the backend folders and files

Inside the `backend` folder, create this structure:

```text
backend/
│
├── models/
│   └── Student.js
│
├── routes/
│   └── studentRoutes.js
│
├── .env
├── .gitignore
└── server.js
```

### Step 5: Create the `.env` file

Open `backend/.env` and add your MongoDB connection string:

```env
PORT=5000
MONGODB_URI=mongodb+srv://YOUR_USERNAME:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/studentDB?retryWrites=true&w=majority
```

Replace the username, password, and cluster address with your actual Atlas details.

The database name in this example is `studentDB`. MongoDB will create the database and collection when the application first saves a student record.

For a local MongoDB Server installation, the connection string can instead be:

```env
MONGODB_URI=mongodb://127.0.0.1:27017/studentDB
```

Use only one `MONGODB_URI` value in your `.env` file.

### Step 6: Create `.gitignore`

Create `backend/.gitignore`:

```text
node_modules/
.env
```

This prevents dependencies and your private database connection string from being committed to Git.

### Step 7: Create the Student model

Create `backend/models/Student.js`:

```javascript
const mongoose = require('mongoose');

const studentSchema = new mongoose.Schema(
  {
    name: {
      type: String,
      required: true,
      trim: true
    },
    email: {
      type: String,
      required: true,
      unique: true,
      trim: true,
      lowercase: true
    },
    course: {
      type: String,
      required: true,
      trim: true
    }
  },
  {
    timestamps: true
  }
);

module.exports = mongoose.model('Student', studentSchema);
```

**Explanation:**

- `name` stores the student's name.
- `email` stores the student's email address and must be unique.
- `course` stores the course name.
- `timestamps: true` automatically adds `createdAt` and `updatedAt` fields.

### Step 8: Create the student API routes

Create `backend/routes/studentRoutes.js`:

```javascript
const express = require('express');
const Student = require('../models/Student');

const router = express.Router();

// GET: Fetch all students
router.get('/', async (req, res) => {
  try {
    const students = await Student.find().sort({ createdAt: -1 });
    res.json(students);
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
});

// POST: Add a new student
router.post('/', async (req, res) => {
  try {
    const student = new Student({
      name: req.body.name,
      email: req.body.email,
      course: req.body.course
    });

    const savedStudent = await student.save();
    res.status(201).json(savedStudent);
  } catch (error) {
    res.status(400).json({ message: error.message });
  }
});

// PUT: Update an existing student
router.put('/:id', async (req, res) => {
  try {
    const updatedStudent = await Student.findByIdAndUpdate(
      req.params.id,
      {
        name: req.body.name,
        email: req.body.email,
        course: req.body.course
      },
      {
        new: true,
        runValidators: true
      }
    );

    if (!updatedStudent) {
      return res.status(404).json({ message: 'Student not found' });
    }

    res.json(updatedStudent);
  } catch (error) {
    res.status(400).json({ message: error.message });
  }
});

// DELETE: Remove a student
router.delete('/:id', async (req, res) => {
  try {
    const deletedStudent = await Student.findByIdAndDelete(req.params.id);

    if (!deletedStudent) {
      return res.status(404).json({ message: 'Student not found' });
    }

    res.json({ message: 'Student deleted successfully' });
  } catch (error) {
    res.status(400).json({ message: error.message });
  }
});

module.exports = router;
```

### Step 9: Create the backend server

Create `backend/server.js`:

```javascript
require('dotenv').config();

const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');
const studentRoutes = require('./routes/studentRoutes');

const app = express();

// Middleware
app.use(cors({ origin: 'http://localhost:5173' }));
app.use(express.json());

// Test route
app.get('/', (req, res) => {
  res.send('Student Management API is running');
});

// Student API routes
app.use('/api/students', studentRoutes);

const PORT = process.env.PORT || 5000;

// Connect to MongoDB first, then start the server
mongoose
  .connect(process.env.MONGODB_URI)
  .then(() => {
    console.log('MongoDB connected successfully');

    app.listen(PORT, () => {
      console.log(`Backend running at http://localhost:${PORT}`);
    });
  })
  .catch((error) => {
    console.error('MongoDB connection failed:', error.message);
    process.exit(1);
  });
```

### Step 10: Start the backend server

Make sure the terminal is inside the `backend` folder:

```bash
npm run dev
```

Expected terminal messages:

```text
MongoDB connected successfully
Backend running at http://localhost:5000
```

Open this URL in your browser:

```text
http://localhost:5000
```

You should see:

```text
Student Management API is running
```

Keep this terminal running.

## 7. Create the Frontend Using React

Open a **second terminal** in VS Code. Make sure this terminal is in the main `student-management` folder, not inside `backend`.

### Step 1: Create a React application using Vite

```bash
npm create vite@latest frontend -- --template react
```

If Vite asks for confirmation, continue with the installation.

### Step 2: Install frontend packages

```bash
cd frontend
npm install
```

We will use the browser's built-in `fetch()` function, so no additional API package is required.

### Step 3: Check the frontend folder structure

```text
frontend/
│
├── public/
├── src/
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
│
├── index.html
└── package.json
```

### Step 4: Replace `frontend/src/App.jsx`

```jsx
import { useEffect, useState } from 'react';
import './App.css';

const API_URL = 'http://localhost:5000/api/students';

function App() {
  const [students, setStudents] = useState([]);
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    course: ''
  });
  const [editingId, setEditingId] = useState(null);
  const [message, setMessage] = useState('');
  const [loading, setLoading] = useState(true);

  // Load students when the component first appears
  useEffect(() => {
    fetchStudents();
  }, []);

  // GET: Fetch all students from the backend
  async function fetchStudents() {
    try {
      const response = await fetch(API_URL);

      if (!response.ok) {
        throw new Error('Could not fetch students');
      }

      const data = await response.json();
      setStudents(data);
    } catch (error) {
      setMessage(error.message);
    } finally {
      setLoading(false);
    }
  }

  // Update form values when the user types
  function handleChange(event) {
    const { name, value } = event.target;

    setFormData((previousData) => ({
      ...previousData,
      [name]: value
    }));
  }

  // POST: Add a student or PUT: Update a student
  async function handleSubmit(event) {
    event.preventDefault();
    setMessage('');

    const url = editingId ? `${API_URL}/${editingId}` : API_URL;
    const method = editingId ? 'PUT' : 'POST';

    try {
      const response = await fetch(url, {
        method,
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify(formData)
      });

      const result = await response.json();

      if (!response.ok) {
        throw new Error(result.message || 'Unable to save student');
      }

      setFormData({ name: '', email: '', course: '' });
      setEditingId(null);
      setMessage(editingId ? 'Student updated successfully' : 'Student added successfully');
      await fetchStudents();
    } catch (error) {
      setMessage(error.message);
    }
  }

  // Load the selected student's details into the form
  function editStudent(student) {
    setFormData({
      name: student.name,
      email: student.email,
      course: student.course
    });
    setEditingId(student._id);
    setMessage('');
  }

  // Cancel editing and clear the form
  function cancelEdit() {
    setFormData({ name: '', email: '', course: '' });
    setEditingId(null);
  }

  // DELETE: Remove a student
  async function deleteStudent(id) {
    const confirmed = window.confirm('Are you sure you want to delete this student?');

    if (!confirmed) return;

    try {
      const response = await fetch(`${API_URL}/${id}`, {
        method: 'DELETE'
      });

      const result = await response.json();

      if (!response.ok) {
        throw new Error(result.message || 'Unable to delete student');
      }

      if (editingId === id) {
        cancelEdit();
      }

      setMessage('Student deleted successfully');
      await fetchStudents();
    } catch (error) {
      setMessage(error.message);
    }
  }

  return (
    <div className="app-container">
      <header>
        <h1>Student Management System</h1>
        <p>Add, view, update, and delete student records.</p>
      </header>

      <section className="form-section">
        <h2>{editingId ? 'Update Student' : 'Add New Student'}</h2>

        <form onSubmit={handleSubmit}>
          <input
            type="text"
            name="name"
            placeholder="Student Name"
            value={formData.name}
            onChange={handleChange}
            required
          />

          <input
            type="email"
            name="email"
            placeholder="Email Address"
            value={formData.email}
            onChange={handleChange}
            required
          />

          <input
            type="text"
            name="course"
            placeholder="Course Name"
            value={formData.course}
            onChange={handleChange}
            required
          />

          <div className="form-buttons">
            <button type="submit">
              {editingId ? 'Update Student' : 'Add Student'}
            </button>

            {editingId && (
              <button type="button" className="cancel-button" onClick={cancelEdit}>
                Cancel
              </button>
            )}
          </div>
        </form>
      </section>

      {message && <p className="message">{message}</p>}

      <section className="list-section">
        <h2>Student List</h2>

        {loading ? (
          <p>Loading students...</p>
        ) : students.length === 0 ? (
          <p>No students found. Add your first student above.</p>
        ) : (
          <div className="student-list">
            {students.map((student) => (
              <article className="student-card" key={student._id}>
                <h3>{student.name}</h3>
                <p><strong>Email:</strong> {student.email}</p>
                <p><strong>Course:</strong> {student.course}</p>

                <div className="card-buttons">
                  <button type="button" onClick={() => editStudent(student)}>
                    Edit
                  </button>
                  <button
                    type="button"
                    className="delete-button"
                    onClick={() => deleteStudent(student._id)}
                  >
                    Delete
                  </button>
                </div>
              </article>
            ))}
          </div>
        )}
      </section>
    </div>
  );
}

export default App;
```

### Step 5: Replace `frontend/src/App.css`

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f4f6f8;
  color: #222;
}

.app-container {
  width: min(900px, 92%);
  margin: 40px auto;
}

header {
  text-align: center;
  margin-bottom: 30px;
}

header h1 {
  margin-bottom: 8px;
  color: #183b56;
}

header p {
  color: #666;
}

.form-section,
.list-section {
  background: #fff;
  padding: 24px;
  margin-bottom: 24px;
  border-radius: 10px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.06);
}

h2 {
  margin-top: 0;
  color: #183b56;
}

form {
  display: grid;
  gap: 12px;
}

input {
  width: 100%;
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 6px;
  font-size: 15px;
}

button {
  padding: 10px 16px;
  border: 0;
  border-radius: 6px;
  background: #176b87;
  color: white;
  cursor: pointer;
  font-size: 14px;
}

button:hover {
  opacity: 0.9;
}

.form-buttons,
.card-buttons {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.cancel-button {
  background: #687782;
}

.delete-button {
  background: #c0392b;
}

.message {
  padding: 12px;
  background: #e8f4f8;
  border-radius: 6px;
}

.student-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
  gap: 16px;
}

.student-card {
  padding: 18px;
  border: 1px solid #e1e5e8;
  border-radius: 8px;
  overflow-wrap: anywhere;
}

.student-card h3 {
  margin-top: 0;
  color: #176b87;
}

@media (max-width: 600px) {
  .app-container {
    margin: 20px auto;
  }

  .form-section,
  .list-section {
    padding: 16px;
  }
}
```

### Step 6: Optional – simplify `frontend/src/index.css`

If the default Vite styles affect your page, replace the contents of `frontend/src/index.css` with:

```css
:root {
  font-family: Arial, sans-serif;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
}

body {
  min-width: 320px;
  min-height: 100vh;
}
```

Do not delete `frontend/src/main.jsx`. Vite uses it to load the React application. It should contain the usual React entry point created by Vite.

## 8. Run the Complete Project

You need **two terminals**: one for the backend and one for the frontend.

### Terminal 1 – Start the backend

Open a terminal and run:

```bash
cd student-management/backend
npm run dev
```

Expected output:

```text
MongoDB connected successfully
Backend running at http://localhost:5000
```

### Terminal 2 – Start the frontend

Open another terminal and run:

```bash
cd student-management/frontend
npm run dev
```

Vite will show a local URL, usually:

```text
http://localhost:5173
```

Open that URL in your browser.

**Keep both terminals running while you use the application.**

## 9. Test the Application

### Test 1: Add a student

Enter the following sample details:

| Field | Sample value |
|---|---|
| Student Name | Arun Kumar |
| Email Address | arun@example.com |
| Course Name | Full Stack Development |

Click **Add Student**.

The new student should appear in the Student List.

### Test 2: View students

Refresh the browser. The student should still appear because the record is stored in MongoDB, not only in React state.

### Test 3: Update a student

1. Click **Edit** on a student card.
2. Change the course or another field.
3. Click **Update Student**.
4. Check that the updated details appear.

### Test 4: Delete a student

1. Click **Delete** on a student card.
2. Confirm the deletion.
3. Check that the student is removed from the list.

## 10. Understand the API Endpoints

The backend provides these endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `http://localhost:5000/api/students` | Get all students |
| POST | `http://localhost:5000/api/students` | Add a student |
| PUT | `http://localhost:5000/api/students/:id` | Update a student |
| DELETE | `http://localhost:5000/api/students/:id` | Delete a student |

These four operations are commonly called **CRUD**:

| CRUD operation | HTTP method | Meaning |
|---|---|---|
| Create | POST | Add a new record |
| Read | GET | View records |
| Update | PUT | Change an existing record |
| Delete | DELETE | Remove a record |

## 11. Verify the Data in MongoDB Atlas

1. Return to MongoDB Atlas.
2. Open your cluster.
3. Select **Browse Collections** (or the collections/data explorer option).
4. Open the `studentDB` database.
5. Open the `students` collection.
6. You should see the student documents created through the React application.

The collection is named `students` because Mongoose automatically pluralizes the model name `Student` by default.

## 12. Common Errors and Solutions

| Error / Problem | Possible solution |
|---|---|
| `MongoDB connection failed` | Check the connection string in `backend/.env`. |
| `Authentication failed` | Check the Atlas database username and password. They are not necessarily the same as your Atlas website login. |
| `IP address not allowed` | Add your current IP address under Atlas **Network Access**. |
| `EADDRINUSE: address already in use` | Another process is using port `5000`. Stop it or change the backend `PORT` value. |
| React says it cannot fetch students | Confirm the backend is running on port `5000`. |
| CORS error | Confirm the frontend URL is `http://localhost:5173` and the backend CORS setting matches it. If Vite uses another port, update the backend CORS origin. |
| `Failed to fetch` | Check both terminals and confirm that the backend started successfully. |
| Duplicate email error | Use a different email because the email field is unique. |
| `npm` is not recognized | Install Node.js, then close and reopen the terminal. |

After changing the backend `.env` file or `server.js`, restart the backend server.

## 13. Final Project Folder Structure

Your completed project should look like this:

```text
student-management/
│
├── backend/
│   ├── models/
│   │   └── Student.js
│   ├── routes/
│   │   └── studentRoutes.js
│   ├── .env
│   ├── .gitignore
│   ├── package.json
│   ├── package-lock.json
│   └── server.js
│
└── frontend/
    ├── public/
    ├── src/
    │   ├── App.jsx
    │   ├── App.css
    │   ├── index.css
    │   └── main.jsx
    ├── index.html
    ├── package.json
    └── package-lock.json
```

Your `node_modules` folders will also be created after installing packages. They are intentionally not listed above.

## 14. Student Practice Tasks

After completing the basic application, ask students to add these features one by one:

1. Add a phone number field.
2. Add a department field.
3. Add a search box to find students by name.
4. Add a dropdown to filter students by course.
5. Display the total number of students.
6. Add form validation for the name and email.
7. Add a confirmation message after updating a student.

## 15. What Students Will Learn

By completing this project, students will understand:

- How React communicates with a backend using `fetch()`.
- How to create a Node.js and Express server.
- How to create REST API endpoints.
- How to connect Node.js to MongoDB using Mongoose.
- How to create a MongoDB model/schema.
- How to perform CRUD operations.
- How frontend, backend, and database work together in a full-stack application.

---

**Project:** Student Management System  
**Frontend:** React + Vite  
**Backend:** Node.js + Express.js  
**Database:** MongoDB Atlas  
**Level:** Beginner  
**Main concept:** Full-stack CRUD application
