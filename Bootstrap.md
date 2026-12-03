# Bootstrap 5 with React -- Step-by-Step Practical Guide

**Frontend:** React + Vite\
**UI Framework:** Bootstrap 5.3\
**Project:** Student Management System\
**Objective:** Build responsive React interfaces using Bootstrap
components and utility classes.

------------------------------------------------------------------------

# 1. Introduction to Bootstrap

Bootstrap is a frontend CSS framework used to build responsive websites
and user interfaces.

It provides ready-to-use:

-   Grid system
-   Buttons
-   Forms
-   Cards
-   Tables
-   Navigation bars
-   Modals
-   Alerts
-   Dropdowns
-   Responsive utilities

Bootstrap provides CSS classes that can be added directly to React JSX
elements.

Example:

``` jsx
<button className="btn btn-primary">
  Submit
</button>
```

In React, use `className` instead of HTML's `class` attribute.

## 1.1 Bootstrap website

Open:

https://getbootstrap.com/

Documentation:

https://getbootstrap.com/docs/5.3/

------------------------------------------------------------------------

# 2. Create a React Project Using Vite

If you already have the Student Management React project, you can use
that project and continue from Section 3.

Otherwise, create a new project.

## Step 1: Open the terminal

``` bash
npm create vite@latest bootstrap-react-app -- --template react
```

## Step 2: Open the project folder

``` bash
cd bootstrap-react-app
```

## Step 3: Install React dependencies

``` bash
npm install
```

## Step 4: Start the application

``` bash
npm run dev
```

Open the URL displayed in the terminal, usually:

``` text
http://localhost:5173
```

Stop the development server using `Ctrl + C` before continuing if you
need to install packages.

------------------------------------------------------------------------

# 3. Install Bootstrap in React

We will install Bootstrap using npm.

## Step 1: Open the React project terminal

Make sure the terminal is inside the project folder.

## Step 2: Install Bootstrap

``` bash
npm install bootstrap
```

## Step 3: Open `src/main.jsx`

Import the Bootstrap CSS file.

``` jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App.jsx';

import 'bootstrap/dist/css/bootstrap.min.css';

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

## Step 4: Test Bootstrap

Replace the contents of `src/App.jsx`:

``` jsx
function App() {
  return (
    <div className="container mt-5">
      <h1 className="text-primary">
        Welcome to Bootstrap with React
      </h1>

      <button className="btn btn-success">
        Click Me
      </button>
    </div>
  );
}

export default App;
```

Run:

``` bash
npm run dev
```

Expected result:

-   A blue heading appears.
-   A green button appears.
-   The content has spacing around it.

------------------------------------------------------------------------

# 4. Understand Bootstrap Class Names in React

Bootstrap styling is applied by adding class names to JSX elements.

  Bootstrap class            Purpose
  -------------------------- --------------------------------------------
  `container`                Creates a responsive fixed-width container
  `container-fluid`          Uses the full available width
  `text-primary`             Applies primary text color
  `bg-dark`                  Applies a dark background
  `text-white`               Makes text white
  `mt-3`                     Adds top margin
  `mb-3`                     Adds bottom margin
  `p-3`                      Adds padding
  `rounded`                  Adds rounded corners
  `shadow`                   Adds a box shadow
  `d-flex`                   Enables flexbox
  `justify-content-center`   Centers content horizontally
  `align-items-center`       Aligns items vertically

## Practical exercise

Replace `App.jsx` with:

``` jsx
function App() {
  return (
    <div className="container mt-5">
      <div className="bg-dark text-white p-4 rounded shadow">
        <h2>React Application</h2>
        <p className="mb-0">
          Learning Bootstrap styling in React.
        </p>
      </div>
    </div>
  );
}

export default App;
```

Observe the background, text color, spacing, rounded corners, and
shadow.

------------------------------------------------------------------------

# 5. Bootstrap Containers

Containers provide a responsive area for page content.

Bootstrap has two commonly used container classes.

## 5.1 `.container`

``` jsx
function App() {
  return (
    <div className="container mt-4">
      <h2>Container Example</h2>
      <p>This content is inside a responsive container.</p>
    </div>
  );
}

export default App;
```

The container width changes at Bootstrap's responsive breakpoints.

## 5.2 `.container-fluid`

``` jsx
function App() {
  return (
    <div className="container-fluid bg-light p-4">
      <h2>Fluid Container</h2>
      <p>This container uses the full available width.</p>
    </div>
  );
}

export default App;
```

## Difference

  Class               Description
  ------------------- -------------------------------
  `container`         Responsive maximum widths
  `container-fluid`   100% width at all breakpoints

### Practice

Create two sections:

1.  A normal container with a heading.
2.  A fluid container with a paragraph and background color.

------------------------------------------------------------------------

# 6. Bootstrap Grid System

Bootstrap uses a 12-column grid system.

A row can contain up to 12 column units across its width.

``` text
|---------- 12 columns ----------|

|---- 6 ----|---- 6 ----|

|--- 4 ---|--- 4 ---|--- 4 ---|

|-- 3 --|-- 3 --|-- 3 --|-- 3 --|
```

The grid uses:

-   `container`
-   `row`
-   `col`

## 6.1 Create two equal columns

``` jsx
function App() {
  return (
    <div className="container mt-4">
      <div className="row">
        <div className="col-6 bg-primary text-white p-4">
          Column 1
        </div>

        <div className="col-6 bg-success text-white p-4">
          Column 2
        </div>
      </div>
    </div>
  );
}

export default App;
```

## 6.2 Create three equal columns

``` jsx
function App() {
  return (
    <div className="container mt-4">
      <div className="row">
        <div className="col-4 bg-primary text-white p-3">
          Column 1
        </div>

        <div className="col-4 bg-success text-white p-3">
          Column 2
        </div>

        <div className="col-4 bg-danger text-white p-3">
          Column 3
        </div>
      </div>
    </div>
  );
}

export default App;
```

## 6.3 Create different column widths

``` jsx
function App() {
  return (
    <div className="container mt-4">
      <div className="row">
        <div className="col-8 bg-primary text-white p-3">
          Main Content – 8 Columns
        </div>

        <div className="col-4 bg-secondary text-white p-3">
          Sidebar – 4 Columns
        </div>
      </div>
    </div>
  );
}

export default App;
```

## 6.4 Add spacing between columns

Use Bootstrap's `g-*` classes.

``` jsx
function App() {
  return (
    <div className="container mt-4">
      <div className="row g-3">
        <div className="col-4">
          <div className="bg-primary text-white p-3">
            First
          </div>
        </div>

        <div className="col-4">
          <div className="bg-success text-white p-3">
            Second
          </div>
        </div>

        <div className="col-4">
          <div className="bg-danger text-white p-3">
            Third
          </div>
        </div>
      </div>
    </div>
  );
}

export default App;
```

------------------------------------------------------------------------

# 7. Responsive Grid System

Bootstrap supports responsive breakpoints.

  Breakpoint          Class prefix     Minimum screen width
  ------------------- -------------- ----------------------
  Extra small         None                      Below 576px
  Small               `sm`                            576px
  Medium              `md`                            768px
  Large               `lg`                            992px
  Extra large         `xl`                           1200px
  Extra extra large   `xxl`                          1400px

## 7.1 Create a responsive layout

``` jsx
function App() {
  return (
    <div className="container mt-4">
      <div className="row g-3">
        <div className="col-12 col-md-6 col-lg-4">
          <div className="bg-primary text-white p-4">
            Box 1
          </div>
        </div>

        <div className="col-12 col-md-6 col-lg-4">
          <div className="bg-success text-white p-4">
            Box 2
          </div>
        </div>

        <div className="col-12 col-md-6 col-lg-4">
          <div className="bg-danger text-white p-4">
            Box 3
          </div>
        </div>
      </div>
    </div>
  );
}

export default App;
```

### Understand the classes

-   `col-12`: Full width on extra-small screens.
-   `col-md-6`: Half width from medium screens.
-   `col-lg-4`: One-third width from large screens.

Resize the browser to observe the layout.

### Practice

Create four product boxes:

-   Mobile: one box per row.
-   Tablet: two boxes per row.
-   Desktop: four boxes per row.

------------------------------------------------------------------------

# 8. Bootstrap Typography and Colors

Bootstrap provides classes for text formatting and colors.

## 8.1 Headings

``` jsx
function App() {
  return (
    <div className="container mt-4">
      <h1>Heading 1</h1>
      <h2>Heading 2</h2>
      <h3>Heading 3</h3>
      <h4>Heading 4</h4>
      <p className="lead">This is a lead paragraph.</p>
    </div>
  );
}

export default App;
```

## 8.2 Text colors

``` jsx
function App() {
  return (
    <div className="container mt-4">
      <p className="text-primary">Primary Text</p>
      <p className="text-success">Success Text</p>
      <p className="text-danger">Danger Text</p>
      <p className="text-warning">Warning Text</p>
      <p className="text-info">Information Text</p>
      <p className="text-secondary">Secondary Text</p>
      <p className="text-muted">Muted Text</p>
      <p className="text-dark">Dark Text</p>
    </div>
  );
}

export default App;
```

## 8.3 Background colors

``` jsx
function App() {
  return (
    <div className="container mt-4">
      <div className="bg-primary text-white p-3 mb-2">
        Primary Background
      </div>

      <div className="bg-success text-white p-3 mb-2">
        Success Background
      </div>

      <div className="bg-danger text-white p-3 mb-2">
        Danger Background
      </div>

      <div className="bg-warning text-dark p-3 mb-2">
        Warning Background
      </div>

      <div className="bg-light text-dark p-3 mb-2">
        Light Background
      </div>

      <div className="bg-dark text-white p-3">
        Dark Background
      </div>
    </div>
  );
}

export default App;
```

## 8.4 Text alignment and weight

``` jsx
function App() {
  return (
    <div className="container mt-4">
      <p className="text-start">Left aligned text</p>
      <p className="text-center">Center aligned text</p>
      <p className="text-end">Right aligned text</p>

      <p className="fw-bold">Bold text</p>
      <p className="fw-normal">Normal text</p>
      <p className="fst-italic">Italic text</p>
    </div>
  );
}

export default App;
```

------------------------------------------------------------------------

# 9. Bootstrap Spacing Utilities

Bootstrap spacing utilities use margin and padding classes.

Format:

``` text
{property}{sides}-{size}
```

Properties:

-   `m` -- Margin
-   `p` -- Padding

Sides:

-   `t` -- Top
-   `b` -- Bottom
-   `s` -- Start
-   `e` -- End
-   `x` -- Left and right
-   `y` -- Top and bottom
-   No side letter -- All sides

Spacing sizes:

  Size     Description
  -------- ----------------------------------
  `0`      No spacing
  `1`      Small
  `2`      Medium-small
  `3`      Medium
  `4`      Large
  `5`      Extra large
  `auto`   Automatic margin where supported

Examples:

``` jsx
function App() {
  return (
    <div className="container mt-4">
      <div className="bg-primary text-white p-3 mb-3">
        Padding 3 and margin bottom 3
      </div>

      <div className="bg-success text-white px-5 py-3">
        Horizontal and vertical padding
      </div>

      <div className="bg-warning text-dark m-4 p-4">
        Margin 4 and padding 4
      </div>
    </div>
  );
}

export default App;
```

## Practice

Create three boxes with different margin and padding values.

------------------------------------------------------------------------

# 10. Bootstrap Buttons

Bootstrap provides different button styles.

``` jsx
function App() {
  return (
    <div className="container mt-4">
      <button className="btn btn-primary me-2">
        Primary
      </button>

      <button className="btn btn-success me-2">
        Success
      </button>

      <button className="btn btn-danger me-2">
        Delete
      </button>

      <button className="btn btn-warning me-2">
        Warning
      </button>

      <button className="btn btn-secondary">
        Secondary
      </button>
    </div>
  );
}

export default App;
```

## 10.1 Button sizes

``` jsx
function App() {
  return (
    <div className="container mt-4">
      <button className="btn btn-primary btn-lg me-2">
        Large Button
      </button>

      <button className="btn btn-primary me-2">
        Normal Button
      </button>

      <button className="btn btn-primary btn-sm">
        Small Button
      </button>
    </div>
  );
}

export default App;
```

## 10.2 Outline buttons

``` jsx
function App() {
  return (
    <div className="container mt-4">
      <button className="btn btn-outline-primary me-2">
        Primary
      </button>

      <button className="btn btn-outline-success me-2">
        Success
      </button>

      <button className="btn btn-outline-danger">
        Danger
      </button>
    </div>
  );
}

export default App;
```

## 10.3 Disabled button

``` jsx
<button className="btn btn-primary" disabled>
  Disabled
</button>
```

------------------------------------------------------------------------

# 11. Bootstrap Cards

Cards display information in a structured layout.

## 11.1 Create a basic card

``` jsx
function App() {
  return (
    <div className="container mt-4">
      <div className="card" style={{ width: '18rem' }}>
        <div className="card-body">
          <h5 className="card-title">React Development</h5>

          <p className="card-text">
            Learn React components, props, state and hooks.
          </p>

          <button className="btn btn-primary">
            View Course
          </button>
        </div>
      </div>
    </div>
  );
}

export default App;
```

## 11.2 Card with an image

``` jsx
function App() {
  return (
    <div className="container mt-4">
      <div className="card" style={{ width: '18rem' }}>
        <img
          src="https://placehold.co/400x200"
          className="card-img-top"
          alt="Course"
        />

        <div className="card-body">
          <h5 className="card-title">Full Stack Development</h5>

          <p className="card-text">
            Learn frontend and backend development.
          </p>

          <button className="btn btn-primary">
            Explore
          </button>
        </div>
      </div>
    </div>
  );
}

export default App;
```

## 11.3 Display multiple cards using React map()

``` jsx
const courses = [
  {
    id: 1,
    title: 'React Development',
    duration: '2 Months'
  },
  {
    id: 2,
    title: 'Data Analytics',
    duration: '3 Months'
  },
  {
    id: 3,
    title: 'DevOps',
    duration: '3 Months'
  }
];

function App() {
  return (
    <div className="container mt-4">
      <div className="row g-3">
        {courses.map((course) => (
          <div className="col-12 col-md-6 col-lg-4" key={course.id}>
            <div className="card h-100">
              <div className="card-body">
                <h5 className="card-title">{course.title}</h5>

                <p className="card-text">
                  Duration: {course.duration}
                </p>

                <button className="btn btn-primary">
                  View Details
                </button>
              </div>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}

export default App;
```

**Concepts used:**

-   React array
-   `map()`
-   JSX
-   `key`
-   Bootstrap card
-   Bootstrap responsive grid

------------------------------------------------------------------------

# 12. Bootstrap Tables

Tables display structured data.

## 12.1 Create a basic table

``` jsx
function App() {
  return (
    <div className="container mt-4">
      <h2>Student Details</h2>

      <table className="table">
        <thead>
          <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Course</th>
          </tr>
        </thead>

        <tbody>
          <tr>
            <td>1</td>
            <td>Arun Kumar</td>
            <td>React</td>
          </tr>

          <tr>
            <td>2</td>
            <td>Priya Sharma</td>
            <td>Python</td>
          </tr>
        </tbody>
      </table>
    </div>
  );
}

export default App;
```

## 12.2 Table styles

``` jsx
<table className="table table-striped">
  {/* Table content */}
</table>
```

Other classes:

  Class                Purpose
  -------------------- -------------------------------------------------
  `table`              Basic table
  `table-striped`      Alternating row backgrounds
  `table-bordered`     Adds borders
  `table-hover`        Highlights hovered rows
  `table-dark`         Dark table
  `table-sm`           Compact table
  `table-responsive`   Enables horizontal scrolling on smaller screens

## 12.3 Responsive table

``` jsx
function App() {
  return (
    <div className="container mt-4">
      <div className="table-responsive">
        <table className="table table-bordered table-hover">
          <thead className="table-dark">
            <tr>
              <th>ID</th>
              <th>Name</th>
              <th>Email</th>
              <th>Course</th>
            </tr>
          </thead>

          <tbody>
            <tr>
              <td>1</td>
              <td>Arun</td>
              <td>arun@example.com</td>
              <td>React</td>
            </tr>

            <tr>
              <td>2</td>
              <td>Priya</td>
              <td>priya@example.com</td>
              <td>Python</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  );
}

export default App;
```

------------------------------------------------------------------------

# 13. Bootstrap Forms

Bootstrap provides form styling for input fields, labels, selects,
checkboxes, and buttons.

## 13.1 Create a registration form

``` jsx
function App() {
  return (
    <div className="container mt-5">
      <div className="card shadow">
        <div className="card-body">
          <h3 className="mb-4">Student Registration</h3>

          <form>
            <div className="mb-3">
              <label className="form-label">Student Name</label>

              <input
                type="text"
                className="form-control"
                placeholder="Enter student name"
              />
            </div>

            <div className="mb-3">
              <label className="form-label">Email Address</label>

              <input
                type="email"
                className="form-control"
                placeholder="Enter email"
              />
            </div>

            <div className="mb-3">
              <label className="form-label">Course</label>

              <select className="form-select">
                <option value="">Select Course</option>
                <option value="react">React</option>
                <option value="python">Python</option>
                <option value="devops">DevOps</option>
              </select>
            </div>

            <button type="submit" className="btn btn-primary">
              Register
            </button>
          </form>
        </div>
      </div>
    </div>
  );
}

export default App;
```

## 13.2 Form control classes

  Class                Purpose
  -------------------- ------------------------------
  `form-label`         Styles labels
  `form-control`       Styles text inputs
  `form-select`        Styles dropdowns
  `form-check`         Checkbox and radio container
  `form-check-input`   Checkbox or radio input
  `form-check-label`   Checkbox or radio label
  `form-text`          Supporting text

## 13.3 Checkbox

``` jsx
<div className="form-check">
  <input
    className="form-check-input"
    type="checkbox"
    id="agree"
  />

  <label className="form-check-label" htmlFor="agree">
    I agree to the terms and conditions
  </label>
</div>
```

In React JSX, use `htmlFor` instead of `for`.

------------------------------------------------------------------------

# 14. React State with Bootstrap Forms

Bootstrap styles the form. React state manages its values.

## Step 1: Import useState

``` jsx
import { useState } from 'react';
```

## Step 2: Create state

``` jsx
const [name, setName] = useState('');
const [email, setEmail] = useState('');
```

## Step 3: Connect input fields

``` jsx
import { useState } from 'react';

function App() {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');

  function handleSubmit(event) {
    event.preventDefault();

    alert(`Name: ${name}\nEmail: ${email}`);
  }

  return (
    <div className="container mt-5">
      <div className="card shadow">
        <div className="card-body">
          <h3>Student Registration</h3>

          <form onSubmit={handleSubmit}>
            <div className="mb-3">
              <label className="form-label">Name</label>

              <input
                type="text"
                className="form-control"
                value={name}
                onChange={(event) => setName(event.target.value)}
                required
              />
            </div>

            <div className="mb-3">
              <label className="form-label">Email</label>

              <input
                type="email"
                className="form-control"
                value={email}
                onChange={(event) => setEmail(event.target.value)}
                required
              />
            </div>

            <button className="btn btn-success" type="submit">
              Submit
            </button>
          </form>
        </div>
      </div>
    </div>
  );
}

export default App;
```

### Concepts used

-   `useState()`
-   Controlled input
-   `onChange`
-   `onSubmit`
-   `event.preventDefault()`
-   Bootstrap form classes

------------------------------------------------------------------------

# 15. Bootstrap Navigation Bar

A navbar provides navigation links.

## 15.1 Create a navbar

``` jsx
function App() {
  return (
    <nav className="navbar navbar-expand-lg navbar-dark bg-dark">
      <div className="container">
        <a className="navbar-brand" href="/">
          My Website
        </a>

        <div className="navbar-nav">
          <a className="nav-link active" href="/">
            Home
          </a>

          <a className="nav-link" href="/about">
            About
          </a>

          <a className="nav-link" href="/contact">
            Contact
          </a>
        </div>
      </div>
    </nav>
  );
}

export default App;
```

## 15.2 Add a responsive navbar toggle

Bootstrap's interactive components require Bootstrap JavaScript.

Install it using npm if it is not already installed:

``` bash
npm install bootstrap
```

Import the JavaScript bundle once in `src/main.jsx`:

``` jsx
import 'bootstrap/dist/js/bootstrap.bundle.min.js';
```

Use this responsive navbar:

``` jsx
function App() {
  return (
    <nav className="navbar navbar-expand-lg navbar-dark bg-dark">
      <div className="container">
        <a className="navbar-brand" href="/">
          Student Portal
        </a>

        <button
          className="navbar-toggler"
          type="button"
          data-bs-toggle="collapse"
          data-bs-target="#mainNavbar"
          aria-controls="mainNavbar"
          aria-expanded="false"
          aria-label="Toggle navigation"
        >
          <span className="navbar-toggler-icon"></span>
        </button>

        <div className="collapse navbar-collapse" id="mainNavbar">
          <div className="navbar-nav ms-auto">
            <a className="nav-link active" href="/">
              Home
            </a>

            <a className="nav-link" href="/students">
              Students
            </a>

            <a className="nav-link" href="/courses">
              Courses
            </a>
          </div>
        </div>
      </div>
    </nav>
  );
}

export default App;
```

`ms-auto` pushes the navigation links to the end of the available
horizontal space.

------------------------------------------------------------------------

# 16. Bootstrap Alerts and Badges

## 16.1 Alerts

Alerts display status messages.

``` jsx
function App() {
  return (
    <div className="container mt-4">
      <div className="alert alert-success">
        Student added successfully.
      </div>

      <div className="alert alert-danger">
        Unable to save student.
      </div>

      <div className="alert alert-warning">
        Please check the entered details.
      </div>

      <div className="alert alert-info">
        Welcome to the student portal.
      </div>
    </div>
  );
}

export default App;
```

## 16.2 Badges

``` jsx
function App() {
  return (
    <div className="container mt-4">
      <h3>
        Student Status
        <span className="badge text-bg-success ms-2">
          Active
        </span>
      </h3>

      <span className="badge text-bg-warning">
        Pending
      </span>
    </div>
  );
}

export default App;
```

------------------------------------------------------------------------

# 17. Bootstrap Modal in React

A modal displays content in a popup window.

Import Bootstrap JavaScript in `src/main.jsx`:

``` jsx
import 'bootstrap/dist/js/bootstrap.bundle.min.js';
```

Create `App.jsx`:

``` jsx
function App() {
  return (
    <div className="container mt-5">
      <button
        className="btn btn-primary"
        data-bs-toggle="modal"
        data-bs-target="#studentModal"
      >
        Add Student
      </button>

      <div
        className="modal fade"
        id="studentModal"
        tabIndex="-1"
        aria-labelledby="studentModalLabel"
        aria-hidden="true"
      >
        <div className="modal-dialog">
          <div className="modal-content">
            <div className="modal-header">
              <h5 className="modal-title" id="studentModalLabel">
                Add New Student
              </h5>

              <button
                type="button"
                className="btn-close"
                data-bs-dismiss="modal"
                aria-label="Close"
              ></button>
            </div>

            <div className="modal-body">
              <input
                type="text"
                className="form-control mb-3"
                placeholder="Student Name"
              />

              <input
                type="email"
                className="form-control"
                placeholder="Email Address"
              />
            </div>

            <div className="modal-footer">
              <button
                type="button"
                className="btn btn-secondary"
                data-bs-dismiss="modal"
              >
                Close
              </button>

              <button type="button" className="btn btn-primary">
                Save Student
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
}

export default App;
```

------------------------------------------------------------------------

# 18. Bootstrap Accordion

An accordion displays expandable sections.

``` jsx
function App() {
  return (
    <div className="container mt-5">
      <div className="accordion" id="courseAccordion">
        <div className="accordion-item">
          <h2 className="accordion-header">
            <button
              className="accordion-button"
              type="button"
              data-bs-toggle="collapse"
              data-bs-target="#courseOne"
              aria-expanded="true"
              aria-controls="courseOne"
            >
              React Development
            </button>
          </h2>

          <div
            id="courseOne"
            className="accordion-collapse collapse show"
            data-bs-parent="#courseAccordion"
          >
            <div className="accordion-body">
              Learn components, props, state and hooks.
            </div>
          </div>
        </div>

        <div className="accordion-item">
          <h2 className="accordion-header">
            <button
              className="accordion-button collapsed"
              type="button"
              data-bs-toggle="collapse"
              data-bs-target="#courseTwo"
              aria-expanded="false"
              aria-controls="courseTwo"
            >
              MongoDB
            </button>
          </h2>

          <div
            id="courseTwo"
            className="accordion-collapse collapse"
            data-bs-parent="#courseAccordion"
          >
            <div className="accordion-body">
              Learn collections, documents, queries and aggregation.
            </div>
          </div>
        </div>
      </div>
    </div>
  );
}

export default App;
```

------------------------------------------------------------------------

# 19. Bootstrap Dropdown

``` jsx
function App() {
  return (
    <div className="container mt-5">
      <div className="dropdown">
        <button
          className="btn btn-primary dropdown-toggle"
          type="button"
          data-bs-toggle="dropdown"
          aria-expanded="false"
        >
          Select Course
        </button>

        <ul className="dropdown-menu">
          <li>
            <button className="dropdown-item" type="button">
              React
            </button>
          </li>

          <li>
            <button className="dropdown-item" type="button">
              Python
            </button>
          </li>

          <li>
            <button className="dropdown-item" type="button">
              DevOps
            </button>
          </li>
        </ul>
      </div>
    </div>
  );
}

export default App;
```

------------------------------------------------------------------------

# 20. Bootstrap Toast

A toast displays a temporary status message.

Bootstrap JavaScript must be imported in `main.jsx`.

``` jsx
import { useRef } from 'react';
import { Toast } from 'bootstrap';

function App() {
  const toastRef = useRef(null);

  function showToast() {
    const toastElement = toastRef.current;
    const toast = Toast.getOrCreateInstance(toastElement);
    toast.show();
  }

  return (
    <div className="container mt-5">
      <button className="btn btn-success" onClick={showToast}>
        Save Student
      </button>

      <div
        className="toast-container position-fixed bottom-0 end-0 p-3"
      >
        <div
          className="toast"
          ref={toastRef}
          role="status"
          aria-live="polite"
          aria-atomic="true"
        >
          <div className="toast-header">
            <strong className="me-auto">Student Management</strong>

            <button
              type="button"
              className="btn-close"
              data-bs-dismiss="toast"
              aria-label="Close"
            ></button>
          </div>

          <div className="toast-body">
            Student saved successfully.
          </div>
        </div>
      </div>
    </div>
  );
}

export default App;
```

This example uses React's `useRef()` to access the toast element and
Bootstrap's JavaScript API to display it.

------------------------------------------------------------------------

# 21. Bootstrap Icons

Bootstrap Icons are a separate icon library.

## Step 1: Install Bootstrap Icons

``` bash
npm install bootstrap-icons
```

## Step 2: Import the icon stylesheet in `src/main.jsx`

``` jsx
import 'bootstrap-icons/font/bootstrap-icons.css';
```

## Step 3: Display icons

``` jsx
function App() {
  return (
    <div className="container mt-4">
      <button className="btn btn-primary me-2">
        <i className="bi bi-person-plus me-2"></i>
        Add Student
      </button>

      <button className="btn btn-warning me-2">
        <i className="bi bi-pencil-square me-2"></i>
        Edit
      </button>

      <button className="btn btn-danger">
        <i className="bi bi-trash me-2"></i>
        Delete
      </button>
    </div>
  );
}

export default App;
```

Icon reference:

https://icons.getbootstrap.com/

------------------------------------------------------------------------

# 22. Build a Student Management Dashboard with Bootstrap and React

In this project, we will create a responsive dashboard UI.

The dashboard contains:

-   Navigation bar
-   Dashboard heading
-   Statistics cards
-   Add Student form
-   Student table
-   Edit and Delete actions
-   Responsive layout

This section focuses on the frontend interface. The existing MongoDB
APIs can be connected after the UI is completed.

## Step 1: Update `src/main.jsx`

``` jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App.jsx';

import 'bootstrap/dist/css/bootstrap.min.css';
import 'bootstrap/dist/js/bootstrap.bundle.min.js';
import 'bootstrap-icons/font/bootstrap-icons.css';

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

## Step 2: Create `src/App.jsx`

``` jsx
import { useState } from 'react';
import './App.css';

function App() {
  const [students, setStudents] = useState([
    {
      id: 1,
      name: 'Arun Kumar',
      email: 'arun@example.com',
      course: 'React'
    },
    {
      id: 2,
      name: 'Priya Sharma',
      email: 'priya@example.com',
      course: 'Python'
    },
    {
      id: 3,
      name: 'Kavya Raj',
      email: 'kavya@example.com',
      course: 'MongoDB'
    }
  ]);

  const [formData, setFormData] = useState({
    name: '',
    email: '',
    course: ''
  });

  const [editingId, setEditingId] = useState(null);

  function handleChange(event) {
    const { name, value } = event.target;

    setFormData({
      ...formData,
      [name]: value
    });
  }

  function handleSubmit(event) {
    event.preventDefault();

    if (editingId) {
      setStudents(
        students.map((student) =>
          student.id === editingId
            ? { ...student, ...formData }
            : student
        )
      );

      setEditingId(null);
    } else {
      const newStudent = {
        id: Date.now(),
        ...formData
      };

      setStudents([...students, newStudent]);
    }

    setFormData({
      name: '',
      email: '',
      course: ''
    });
  }

  function editStudent(student) {
    setFormData({
      name: student.name,
      email: student.email,
      course: student.course
    });

    setEditingId(student.id);
  }

  function deleteStudent(id) {
    const confirmed = window.confirm('Delete this student?');

    if (confirmed) {
      setStudents(students.filter((student) => student.id !== id));
    }
  }

  function cancelEdit() {
    setFormData({
      name: '',
      email: '',
      course: ''
    });

    setEditingId(null);
  }

  return (
    <>
      <nav className="navbar navbar-expand-lg navbar-dark bg-dark">
        <div className="container">
          <a className="navbar-brand" href="/">
            Student Management
          </a>

          <span className="navbar-text text-white">
            Admin Dashboard
          </span>
        </div>
      </nav>

      <div className="container py-4">
        <div className="d-flex justify-content-between align-items-center mb-4">
          <div>
            <h2>Dashboard</h2>
            <p className="text-secondary mb-0">
              Manage student records
            </p>
          </div>
        </div>

        <div className="row g-3 mb-4">
          <div className="col-12 col-md-4">
            <div className="card dashboard-card border-primary">
              <div className="card-body">
                <p className="text-secondary">Total Students</p>
                <h2>{students.length}</h2>
              </div>
            </div>
          </div>

          <div className="col-12 col-md-4">
            <div className="card dashboard-card border-success">
              <div className="card-body">
                <p className="text-secondary">React Students</p>
                <h2>
                  {students.filter((s) => s.course === 'React').length}
                </h2>
              </div>
            </div>
          </div>

          <div className="col-12 col-md-4">
            <div className="card dashboard-card border-warning">
              <div className="card-body">
                <p className="text-secondary">Other Courses</p>
                <h2>
                  {students.filter((s) => s.course !== 'React').length}
                </h2>
              </div>
            </div>
          </div>
        </div>

        <div className="row g-4">
          <div className="col-12 col-lg-4">
            <div className="card shadow-sm">
              <div className="card-body">
                <h5 className="mb-3">
                  {editingId ? 'Update Student' : 'Add Student'}
                </h5>

                <form onSubmit={handleSubmit}>
                  <div className="mb-3">
                    <label className="form-label">Student Name</label>

                    <input
                      type="text"
                      name="name"
                      className="form-control"
                      value={formData.name}
                      onChange={handleChange}
                      required
                    />
                  </div>

                  <div className="mb-3">
                    <label className="form-label">Email Address</label>

                    <input
                      type="email"
                      name="email"
                      className="form-control"
                      value={formData.email}
                      onChange={handleChange}
                      required
                    />
                  </div>

                  <div className="mb-3">
                    <label className="form-label">Course</label>

                    <select
                      name="course"
                      className="form-select"
                      value={formData.course}
                      onChange={handleChange}
                      required
                    >
                      <option value="">Select Course</option>
                      <option value="React">React</option>
                      <option value="Python">Python</option>
                      <option value="MongoDB">MongoDB</option>
                    </select>
                  </div>

                  <button className="btn btn-primary w-100" type="submit">
                    {editingId ? 'Update Student' : 'Add Student'}
                  </button>

                  {editingId && (
                    <button
                      type="button"
                      className="btn btn-secondary w-100 mt-2"
                      onClick={cancelEdit}
                    >
                      Cancel
                    </button>
                  )}
                </form>
              </div>
            </div>
          </div>

          <div className="col-12 col-lg-8">
            <div className="card shadow-sm">
              <div className="card-body">
                <h5 className="mb-3">Student List</h5>

                <div className="table-responsive">
                  <table className="table table-hover align-middle">
                    <thead className="table-light">
                      <tr>
                        <th>Name</th>
                        <th>Email</th>
                        <th>Course</th>
                        <th>Actions</th>
                      </tr>
                    </thead>

                    <tbody>
                      {students.map((student) => (
                        <tr key={student.id}>
                          <td>{student.name}</td>
                          <td>{student.email}</td>
                          <td>
                            <span className="badge text-bg-primary">
                              {student.course}
                            </span>
                          </td>

                          <td>
                            <button
                              className="btn btn-sm btn-warning me-2"
                              onClick={() => editStudent(student)}
                            >
                              <i className="bi bi-pencil"></i>
                            </button>

                            <button
                              className="btn btn-sm btn-danger"
                              onClick={() => deleteStudent(student.id)}
                            >
                              <i className="bi bi-trash"></i>
                            </button>
                          </td>
                        </tr>
                      ))}

                      {students.length === 0 && (
                        <tr>
                          <td colSpan="4" className="text-center text-secondary">
                            No students found.
                          </td>
                        </tr>
                      )}
                    </tbody>
                  </table>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </>
  );
}

export default App;
```

## Step 3: Create `src/App.css`

``` css
body {
  background-color: #f5f7fa;
  font-family: Arial, sans-serif;
}

.dashboard-card {
  border-left-width: 4px;
}

.card {
  border-radius: 10px;
}

.table th {
  white-space: nowrap;
}

.table td {
  vertical-align: middle;
}
```

## Step 4: Run the project

``` bash
npm run dev
```

The dashboard should display:

-   Navigation bar
-   Three statistics cards
-   Student registration form
-   Student details table
-   Edit and Delete buttons

The data in this section is held in React state. It resets when the page
reloads. The MongoDB connection is added in the next section.

------------------------------------------------------------------------

# 23. Connect the Bootstrap Dashboard to the Existing MongoDB API

We will replace the local sample data with records from the existing
Express API.

Backend URL:

``` text
http://localhost:5000/api/students
```

## Step 1: Add API URL in `App.jsx`

``` jsx
const API_URL = 'http://localhost:5000/api/students';
```

## Step 2: Import useEffect

``` jsx
import { useEffect, useState } from 'react';
```

## Step 3: Load students from MongoDB

Inside the `App()` component:

``` jsx
useEffect(() => {
  fetchStudents();
}, []);

async function fetchStudents() {
  try {
    const response = await fetch(API_URL);

    if (!response.ok) {
      throw new Error('Unable to fetch students');
    }

    const data = await response.json();
    setStudents(data.students);
  } catch (error) {
    console.error(error);
  }
}
```

This expects the paginated GET API response from the previous MongoDB
project, where student records are inside `data.students`.

## Step 4: Add a student through the API

Replace the local `handleSubmit()` function with:

``` jsx
async function handleSubmit(event) {
  event.preventDefault();

  const url = editingId
    ? `${API_URL}/${editingId}`
    : API_URL;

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

    setFormData({
      name: '',
      email: '',
      course: ''
    });

    setEditingId(null);

    await fetchStudents();
  } catch (error) {
    alert(error.message);
  }
}
```

## Step 5: Update the edit function

``` jsx
function editStudent(student) {
  setFormData({
    name: student.name,
    email: student.email,
    course: student.course
  });

  setEditingId(student._id);
}
```

## Step 6: Delete a student through the API

Replace the local delete function:

``` jsx
async function deleteStudent(id) {
  const confirmed = window.confirm('Delete this student?');

  if (!confirmed) return;

  try {
    const response = await fetch(`${API_URL}/${id}`, {
      method: 'DELETE'
    });

    const result = await response.json();

    if (!response.ok) {
      throw new Error(result.message || 'Unable to delete student');
    }

    await fetchStudents();
  } catch (error) {
    alert(error.message);
  }
}
```

## Step 7: Update the React list key and actions

Use MongoDB's `_id` field:

``` jsx
{students.map((student) => (
  <tr key={student._id}>
    <td>{student.name}</td>
    <td>{student.email}</td>
    <td>{student.course}</td>
    <td>
      <button
        className="btn btn-warning btn-sm me-2"
        onClick={() => editStudent(student)}
      >
        Edit
      </button>

      <button
        className="btn btn-danger btn-sm"
        onClick={() => deleteStudent(student._id)}
      >
        Delete
      </button>
    </td>
  </tr>
))}
```

**Course field note:** These examples use a string-based course field.
If the project has already changed the Student model to reference a
Course ObjectId, send the Course ObjectId in the form and display the
populated course title in the table.

## Step 8: Run both applications

Backend terminal:

``` bash
cd backend
npm run dev
```

Frontend terminal:

``` bash
cd frontend
npm run dev
```

Test:

1.  Add a student.
2.  Confirm the student appears in the table.
3.  Refresh the browser.
4.  Confirm the student is still displayed.
5.  Edit the student's details.
6.  Delete the student.
7.  Open MongoDB Atlas and verify the database records.

------------------------------------------------------------------------

# 24. Bootstrap Classes Reference

## Layout

  Class               Purpose
  ------------------- --------------------------------------
  `container`         Responsive container
  `container-fluid`   Full-width container
  `row`               Grid row
  `col`               Automatic column
  `col-6`             Six-column width
  `col-md-6`          Six-column width from medium screens
  `col-lg-4`          Four-column width from large screens

## Spacing

  Class    Purpose
  -------- --------------------
  `mt-3`   Margin top
  `mb-3`   Margin bottom
  `ms-3`   Margin start
  `me-3`   Margin end
  `p-3`    Padding
  `px-3`   Horizontal padding
  `py-3`   Vertical padding

## Flexbox

  Class                       Purpose
  --------------------------- ------------------------
  `d-flex`                    Flex container
  `flex-column`               Vertical direction
  `flex-row`                  Horizontal direction
  `justify-content-center`    Horizontal centering
  `justify-content-between`   Space between items
  `align-items-center`        Vertical alignment
  `ms-auto`                   Automatic start margin

## Components

  Class            Purpose
  ---------------- ----------------
  `btn`            Button
  `card`           Card
  `table`          Table
  `form-control`   Input
  `form-select`    Select
  `navbar`         Navigation bar
  `alert`          Alert
  `badge`          Badge
  `modal`          Modal
  `dropdown`       Dropdown
  `accordion`      Accordion

## Display and appearance

  Class         Purpose
  ------------- ----------------------------------
  `d-none`      Hide element
  `d-block`     Block display
  `d-inline`    Inline display
  `d-md-flex`   Flex display from medium screens
  `w-100`       Full width
  `h-100`       Full height
  `shadow`      Box shadow
  `rounded`     Rounded corners
  `border`      Border

------------------------------------------------------------------------

# 25. Practice Exercises

## Exercise 1 -- Personal Profile

Create a profile page containing:

-   Profile image
-   Student name
-   Email address
-   Department
-   Course
-   Edit Profile button

Use Bootstrap containers, cards, images, buttons, and spacing utilities.

## Exercise 2 -- Course Listing

Create a course listing page with:

-   React Development
-   Python Programming
-   Data Analytics
-   DevOps
-   Course duration
-   Course description
-   View Details button

Use React arrays, `map()`, Bootstrap cards, and the grid system.

## Exercise 3 -- Registration Form

Create a student registration form with:

-   Name
-   Email
-   Phone
-   Department
-   Course
-   Gender
-   Submit button

Use Bootstrap forms and React state.

## Exercise 4 -- Student Table

Create a responsive student table with:

-   Student ID
-   Name
-   Email
-   Course
-   Department
-   Status
-   Edit button
-   Delete button

Use Bootstrap tables and badges.

## Exercise 5 -- Responsive Dashboard

Create an admin dashboard with:

-   Navbar
-   Sidebar
-   Total students
-   Total courses
-   Active students
-   Student table
-   Add Student button

Use Bootstrap grid, cards, tables, buttons, and responsive utilities.

------------------------------------------------------------------------

# 26. Final Project -- Student Management Dashboard

## Project requirements

Build a complete responsive Student Management Dashboard using React,
Bootstrap, Express, and MongoDB.

### Dashboard

-   Display total students.
-   Display course-wise student count.
-   Display department-wise student count.

### Student management

-   Add a student.
-   View all students.
-   Edit student details.
-   Delete a student.
-   Search by name or email.
-   Filter by course.
-   Filter by department.

### Bootstrap UI requirements

-   Responsive navbar.
-   Responsive sidebar.
-   Statistics cards.
-   Bootstrap registration form.
-   Responsive student table.
-   Modal for adding or editing a student.
-   Toast notification after successful operations.
-   Loading and empty states.

### Technology stack

  Technology        Purpose
  ----------------- ---------------------------
  React             Frontend
  Vite              Development environment
  Bootstrap 5.3     UI styling and components
  Bootstrap Icons   Icons
  Node.js           Backend runtime
  Express.js        REST API
  MongoDB           Database
  Mongoose          Database operations

------------------------------------------------------------------------

# 27. Project Folder Structure

``` text
student-management/
│
├── backend/
│   ├── models/
│   ├── routes/
│   ├── .env
│   ├── .gitignore
│   └── server.js
│
└── frontend/
    ├── public/
    ├── src/
    │   ├── components/
    │   │   ├── Navbar.jsx
    │   │   ├── Sidebar.jsx
    │   │   ├── StudentForm.jsx
    │   │   ├── StudentTable.jsx
    │   │   └── DashboardCards.jsx
    │   │
    │   ├── App.jsx
    │   ├── App.css
    │   ├── index.css
    │   └── main.jsx
    │
    ├── index.html
    └── package.json
```

------------------------------------------------------------------------

# 28. Learning Checklist

-   [ ] Install Bootstrap in React.
-   [ ] Import Bootstrap CSS.
-   [ ] Understand Bootstrap class names in JSX.
-   [ ] Create containers.
-   [ ] Create rows and columns.
-   [ ] Build responsive layouts.
-   [ ] Apply typography and colors.
-   [ ] Use margin and padding utilities.
-   [ ] Create buttons and cards.
-   [ ] Display data using tables.
-   [ ] Build forms using Bootstrap.
-   [ ] Connect forms to React state.
-   [ ] Create a responsive navbar.
-   [ ] Use alerts and badges.
-   [ ] Create modals and dropdowns.
-   [ ] Display toast notifications.
-   [ ] Use Bootstrap Icons.
-   [ ] Build a React dashboard.
-   [ ] Connect the dashboard to MongoDB APIs.
-   [ ] Test the application on mobile and desktop.

------------------------------------------------------------------------

# 29. Official References

-   Bootstrap documentation: https://getbootstrap.com/docs/5.3/
-   Bootstrap installation:
    https://getbootstrap.com/docs/5.3/getting-started/download/
-   Bootstrap grid: https://getbootstrap.com/docs/5.3/layout/grid/
-   Bootstrap forms: https://getbootstrap.com/docs/5.3/forms/overview/
-   Bootstrap cards: https://getbootstrap.com/docs/5.3/components/card/
-   Bootstrap tables: https://getbootstrap.com/docs/5.3/content/tables/
-   Bootstrap navbar:
    https://getbootstrap.com/docs/5.3/components/navbar/
-   Bootstrap modal: https://getbootstrap.com/docs/5.3/components/modal/
-   Bootstrap JavaScript:
    https://getbootstrap.com/docs/5.3/getting-started/javascript/
-   Bootstrap Icons: https://icons.getbootstrap.com/

------------------------------------------------------------------------

**Course:** Bootstrap 5 with React\
**Frontend:** React + Vite\
**UI Framework:** Bootstrap 5.3\
**Backend Integration:** Node.js + Express.js\
**Database Integration:** MongoDB\
**Final Project:** Student Management Dashboard
