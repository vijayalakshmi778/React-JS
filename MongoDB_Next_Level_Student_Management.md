# MongoDB Next Level -- Student Management System

**Level:** Beginner to Intermediate\
**Project:** Extend the existing React + Node.js + Express + MongoDB
Student Management System\
**Database:** MongoDB Atlas\
**Backend:** Node.js, Express.js, Mongoose\
**Frontend:** Existing React + Vite application

------------------------------------------------------------------------

## 1. Learning goals

In the previous project, students created a database, a `students`
collection, a Mongoose schema, and basic CRUD APIs.

In this next level, students will learn how to work with MongoDB data
beyond basic insert, find, update, and delete operations.

By the end, students will be able to:

1.  Understand databases, collections, documents, and BSON.
2.  Insert, read, update, and delete documents using MongoDB queries.
3.  Filter using comparison and logical operators.
4.  Select fields using projection.
5.  Sort and paginate results.
6.  Use MongoDB aggregation pipelines.
7.  Create and inspect indexes.
8.  Validate data at the database/model level.
9.  Model one-to-many relationships using references.
10. Use `populate()` to retrieve related documents.
11. Understand when transactions are useful.
12. Secure and troubleshoot a MongoDB-backed application.

## 2. What we are going to build

We will extend the existing Student Management System with:

-   Search students by name or email.
-   Filter students by course and department.
-   Find students within an age range.
-   Sort students by name, age, or creation date.
-   Paginate student results.
-   Display course-wise student counts.
-   Display department-wise student counts.
-   Add a Course collection and connect students to courses.
-   Add database indexes to improve common queries.

### Application flow

``` text
React Frontend
     |
     | HTTP request
     v
Express API
     |
     | Mongoose query / aggregation
     v
MongoDB Atlas
  |             |
students     courses
```

**Important:** React must continue communicating with Express. Do not
place MongoDB credentials in frontend code.

## 3. Prerequisites

Complete the previous Student Management project first.

Check that:

-   MongoDB Atlas cluster is running.
-   `studentDB` database is accessible.
-   Backend connects successfully to Atlas.
-   Existing `students` collection is available.
-   React frontend can add, view, update, and delete students.

Open the existing project in VS Code:

``` text
student-management/
├── backend/
└── frontend/
```

Open a terminal in the backend folder:

``` bash
cd backend
```

Install the packages if they are not already installed:

``` bash
npm install express mongoose cors dotenv
npm install --save-dev nodemon
```

Start the backend whenever the instructions below require API testing:

``` bash
npm run dev
```

Keep the backend terminal running.

------------------------------------------------------------------------

# Module 1 -- Understand MongoDB Documents

## 4. Database, collection, and document

MongoDB is a NoSQL document database.

  MongoDB term   Meaning                         Example
  -------------- ------------------------------- ---------------------------
  Database       Container for collections       `studentDB`
  Collection     Group of documents              `students`
  Document       One record                      One student's details
  Field          A key/value inside a document   `name`, `email`, `course`

A student document may look like this:

``` json
{
  "_id": "675abc1234567890abcdef12",
  "name": "Arun Kumar",
  "email": "arun@example.com",
  "course": "Full Stack Development",
  "age": 22,
  "department": "CSE"
}
```

MongoDB stores documents in BSON, a binary representation of JSON that
supports additional data types.

### Practical task: Inspect a document in Atlas

1.  Log in to MongoDB Atlas.
2.  Open your project.
3.  Open your cluster.
4.  Select **Browse Collections** or **Data Explorer**.
5.  Open `studentDB`.
6.  Open the `students` collection.
7.  Select a document.
8.  Identify `_id`, `name`, `email`, and `course`.

**Expected result:** Students can identify the database, collection,
document, and fields.

## 5. Add sample data

For the next exercises, make sure there are several student records with
different names, courses, ages, and departments.

In Atlas Data Explorer:

1.  Open `studentDB`.
2.  Open `students`.
3.  Select **Insert Document**.
4.  Add a document like this:

``` json
{
  "name": "Priya Sharma",
  "email": "priya@example.com",
  "course": "Data Analytics",
  "age": 21,
  "department": "CSE"
}
```

Add a few more records, changing the values each time. Use a different
email for every student because the existing Mongoose model defines
email as unique.

> If the current schema does not yet contain `age` or `department`,
> MongoDB can store these fields in manually inserted documents, but the
> Mongoose schema should be updated in Module 5 before using them
> through the API.

------------------------------------------------------------------------

# Module 2 -- MongoDB Query Basics

## 6. Open MongoDB query tools

You can run the following commands using either:

-   **MongoDB Compass:** connect to your Atlas cluster, open `studentDB`
    → `students`, and use the Documents filter bar.
-   **MongoDB Shell (`mongosh`):** connect using the connection
    instructions provided by Atlas, then select the database.

In `mongosh`, run:

``` javascript
use studentDB
```

Check the available collections:

``` javascript
show collections
```

The examples in this module use the MongoDB Shell syntax.

## 7. Find all documents

``` javascript
db.students.find()
```

To display results in a readable format:

``` javascript
db.students.find().pretty()
```

In MongoDB Compass, leave the Filter field empty and click **Find**.

## 8. Find one document

``` javascript
db.students.findOne()
```

Find a student by email:

``` javascript
db.students.findOne({
  email: "arun@example.com"
})
```

## 9. Filter documents using comparison operators

MongoDB comparison operators help us find documents based on values.

  Operator   Meaning
  ---------- -----------------------------------
  `$eq`      Equal to
  `$ne`      Not equal to
  `$gt`      Greater than
  `$gte`     Greater than or equal to
  `$lt`      Less than
  `$lte`     Less than or equal to
  `$in`      Matches any value in an array
  `$nin`     Does not match values in an array

### Example 1: Students older than 20

``` javascript
db.students.find({
  age: { $gt: 20 }
})
```

### Example 2: Students aged 20 or above

``` javascript
db.students.find({
  age: { $gte: 20 }
})
```

### Example 3: Students not in CSE

``` javascript
db.students.find({
  department: { $ne: "CSE" }
})
```

### Example 4: Students enrolled in selected courses

``` javascript
db.students.find({
  course: {
    $in: ["Data Analytics", "Full Stack Development"]
  }
})
```

### Practice tasks

1.  Find students younger than 22.
2.  Find students aged 21 or 22.
3.  Find students whose department is not ECE.
4.  Find students enrolled in either Java Development or Data Analytics.

## 10. Logical operators

  Operator   Meaning
  ---------- -------------------------------------
  `$and`     All conditions must match
  `$or`      At least one condition must match
  `$not`     Negates a condition
  `$nor`     None of the conditions should match

### Example 1: CSE students older than 20

``` javascript
db.students.find({
  $and: [
    { department: "CSE" },
    { age: { $gt: 20 } }
  ]
})
```

### Example 2: CSE or ECE students

``` javascript
db.students.find({
  $or: [
    { department: "CSE" },
    { department: "ECE" }
  ]
})
```

### Example 3: Students who are not older than 22

``` javascript
db.students.find({
  age: { $not: { $gt: 22 } }
})
```

### Practice task

Find students who belong to CSE and are at least 20 years old, or
students who belong to ECE.

Hint: Use `$or` with an `$and` condition inside it.

## 11. Projection -- select only required fields

Projection controls which fields are returned.

Show only name and email:

``` javascript
db.students.find(
  {},
  { name: 1, email: 1 }
)
```

Hide the MongoDB `_id` field:

``` javascript
db.students.find(
  {},
  { name: 1, email: 1, _id: 0 }
)
```

**Remember:** In a normal projection, do not mix inclusion (`1`) and
exclusion (`0`) fields, except for excluding `_id` from an inclusion
projection.

### Practice task

Display only each student's name, course, and department.

## 12. Sort, limit, and skip

### Sort by name in ascending order

``` javascript
db.students.find().sort({ name: 1 })
```

### Sort by age in descending order

``` javascript
db.students.find().sort({ age: -1 })
```

### Display only the first five students

``` javascript
db.students.find().limit(5)
```

### Skip the first five students

``` javascript
db.students.find().skip(5)
```

### Combine sort, skip, and limit

``` javascript
db.students.find()
  .sort({ createdAt: -1 })
  .skip(0)
  .limit(5)
```

`1` means ascending order and `-1` means descending order.

------------------------------------------------------------------------

# Module 3 -- Add Advanced Search to the Express API

## 13. Update the Student model

Open:

``` text
backend/models/Student.js
```

Replace the existing schema with this version. Keep the `Student` model
name so it continues using the `students` collection.

``` javascript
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
    },
    age: {
      type: Number,
      min: 16,
      max: 100
    },
    department: {
      type: String,
      trim: true
    }
  },
  {
    timestamps: true
  }
);

module.exports = mongoose.model('Student', studentSchema);
```

### What changed?

-   `age` is a number between 16 and 100.
-   `department` stores the student's department.
-   Existing fields remain available.
-   `timestamps` continues creating `createdAt` and `updatedAt`.

## 14. Create a search and filter API

Open:

``` text
backend/routes/studentRoutes.js
```

Find the existing GET route:

``` javascript
router.get('/', async (req, res) => {
  // existing code
});
```

Replace that GET route with the following code. Keep the POST, PUT, and
DELETE routes.

``` javascript
// GET: Search, filter, sort, and paginate students
router.get('/', async (req, res) => {
  try {
    const {
      search,
      course,
      department,
      minAge,
      maxAge,
      sortBy = 'createdAt',
      order = 'desc',
      page = 1,
      limit = 10
    } = req.query;

    const filter = {};

    // Search by student name or email
    if (search) {
      filter.$or = [
        { name: { $regex: search, $options: 'i' } },
        { email: { $regex: search, $options: 'i' } }
      ];
    }

    if (course) {
      filter.course = course;
    }

    if (department) {
      filter.department = department;
    }

    // Build an age range only when an age boundary is supplied
    if (minAge !== undefined || maxAge !== undefined) {
      filter.age = {};

      if (minAge !== undefined) {
        filter.age.$gte = Number(minAge);
      }

      if (maxAge !== undefined) {
        filter.age.$lte = Number(maxAge);
      }
    }

    const allowedSortFields = ['name', 'age', 'createdAt'];
    const safeSortBy = allowedSortFields.includes(sortBy)
      ? sortBy
      : 'createdAt';

    const safeOrder = order === 'asc' ? 1 : -1;

    const pageNumber = Math.max(1, Number(page) || 1);
    const pageSize = Math.min(50, Math.max(1, Number(limit) || 10));
    const skip = (pageNumber - 1) * pageSize;

    const [students, totalStudents] = await Promise.all([
      Student.find(filter)
        .sort({ [safeSortBy]: safeOrder })
        .skip(skip)
        .limit(pageSize),
      Student.countDocuments(filter)
    ]);

    res.json({
      students,
      pagination: {
        totalStudents,
        currentPage: pageNumber,
        totalPages: Math.ceil(totalStudents / pageSize),
        pageSize
      }
    });
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
});
```

**Important frontend change:** This GET route now returns an object
containing `students` and `pagination`, instead of returning an array
directly. Update the React fetch logic in the next step.

## 15. Test the search API in the browser

Start or restart the backend:

``` bash
npm run dev
```

Open these URLs one by one:

``` text
http://localhost:5000/api/students
http://localhost:5000/api/students?search=arun
http://localhost:5000/api/students?course=Data%20Analytics
http://localhost:5000/api/students?department=CSE
http://localhost:5000/api/students?minAge=20&maxAge=23
http://localhost:5000/api/students?sortBy=name&order=asc
http://localhost:5000/api/students?page=1&limit=5
http://localhost:5000/api/students?search=arun&department=CSE&page=1&limit=5
```

Use values that actually exist in your database.

### Expected response format

``` json
{
  "students": [
    {
      "_id": "example-id",
      "name": "Arun Kumar",
      "email": "arun@example.com",
      "course": "Full Stack Development",
      "age": 22,
      "department": "CSE"
    }
  ],
  "pagination": {
    "totalStudents": 1,
    "currentPage": 1,
    "totalPages": 1,
    "pageSize": 10
  }
}
```

The ID and values above are illustrative. Your API will return actual
database records.

## 16. Update the React fetch logic

Because the GET API response has changed, update `fetchStudents()` in
`frontend/src/App.jsx`.

Replace the existing function with:

``` javascript
async function fetchStudents() {
  try {
    const response = await fetch(API_URL);

    if (!response.ok) {
      throw new Error('Could not fetch students');
    }

    const data = await response.json();
    setStudents(data.students);
  } catch (error) {
    setMessage(error.message);
  } finally {
    setLoading(false);
  }
}
```

The existing add, update, and delete functions can continue using the
same endpoints. Make sure the POST and PUT routes still return the saved
student document.

------------------------------------------------------------------------

# Module 4 -- MongoDB Aggregation Framework

## 17. What is aggregation?

Aggregation processes multiple documents and returns calculated or
grouped results.

Examples:

-   Count students in each course.
-   Count students in each department.
-   Calculate average student age.
-   Find the number of students enrolled in each course.
-   Sort grouped results.

An aggregation pipeline contains stages. Each stage receives documents,
processes them, and passes the result to the next stage.

Common stages:

  Stage        Purpose
  ------------ --------------------------------------
  `$match`     Filter documents
  `$group`     Group documents and calculate values
  `$sort`      Sort results
  `$project`   Select or calculate output fields
  `$limit`     Limit output documents
  `$skip`      Skip documents
  `$count`     Count documents

## 18. Count students by course

Run in MongoDB Shell:

``` javascript
db.students.aggregate([
  {
    $group: {
      _id: "$course",
      totalStudents: { $sum: 1 }
    }
  }
])
```

Explanation:

-   `$group` groups records with the same course.
-   `_id: "$course"` means course is the grouping field.
-   `$sum: 1` adds one for every student in the group.

## 19. Count students by department

``` javascript
db.students.aggregate([
  {
    $group: {
      _id: "$department",
      totalStudents: { $sum: 1 }
    }
  },
  {
    $sort: {
      totalStudents: -1
    }
  }
])
```

## 20. Calculate average age

``` javascript
db.students.aggregate([
  {
    $group: {
      _id: null,
      averageAge: { $avg: "$age" },
      minimumAge: { $min: "$age" },
      maximumAge: { $max: "$age" },
      totalStudents: { $sum: 1 }
    }
  }
])
```

## 21. Filter first, then group

Find the number of students in each course whose age is at least 20:

``` javascript
db.students.aggregate([
  {
    $match: {
      age: { $gte: 20 }
    }
  },
  {
    $group: {
      _id: "$course",
      totalStudents: { $sum: 1 }
    }
  },
  {
    $sort: {
      totalStudents: -1
    }
  }
])
```

**Teaching point:** `$match` reduces the documents before `$group`
processes them.

## 22. Add an aggregation API endpoint

Open `backend/routes/studentRoutes.js`.

Add this route before:

``` javascript
module.exports = router;
```

Add:

``` javascript
// GET: Course-wise student statistics
router.get('/stats/course', async (req, res) => {
  try {
    const result = await Student.aggregate([
      {
        $group: {
          _id: '$course',
          totalStudents: { $sum: 1 },
          averageAge: { $avg: '$age' }
        }
      },
      {
        $sort: {
          totalStudents: -1
        }
      },
      {
        $project: {
          _id: 0,
          course: '$_id',
          totalStudents: 1,
          averageAge: {
            $round: ['$averageAge', 1]
          }
        }
      }
    ]);

    res.json(result);
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
});
```

Test in the browser:

``` text
http://localhost:5000/api/students/stats/course
```

**Route order matters:** Keep this `/stats/course` route before any
route such as `router.get('/:id', ...)` if you add an ID-based GET route
later. Otherwise, the word `stats` may be treated as an ID.

### Practice tasks

1.  Create a department-wise statistics endpoint.
2.  Return the total number of students.
3.  Return average age by department.
4.  Sort courses by student count, highest first.

------------------------------------------------------------------------

# Module 5 -- Indexing and Query Performance

## 23. What is an index?

An index helps MongoDB locate documents without scanning every document
in a collection.

Without a suitable index, MongoDB may perform a collection scan.

Indexes can improve read performance, but they use storage and add work
to insert, update, and delete operations.

## 24. Create an index

Create an index on email:

``` javascript
db.students.createIndex({ email: 1 })
```

Create a compound index on department and course:

``` javascript
db.students.createIndex({
  department: 1,
  course: 1
})
```

List indexes:

``` javascript
db.students.getIndexes()
```

Drop a named index:

``` javascript
db.students.dropIndex("email_1")
```

Only drop an index if you understand which queries depend on it.

## 25. Understand unique indexes

The Mongoose schema already has:

``` javascript
email: {
  type: String,
  required: true,
  unique: true
}
```

`unique: true` creates a unique index; it is not a normal Mongoose
validator. MongoDB rejects duplicate values for that indexed field.

Check indexes:

``` javascript
db.students.getIndexes()
```

If the collection already contains duplicate email values, creating a
unique index may fail. Find and resolve duplicates before adding it.

## 26. Explain query plans with `explain()`

``` javascript
db.students.find({
  email: "arun@example.com"
}).explain("executionStats")
```

Look for:

-   `COLLSCAN`: MongoDB scanned the collection.
-   `IXSCAN`: MongoDB used an index.
-   `totalDocsExamined`: number of documents examined.
-   `executionTimeMillis`: execution time reported for the operation.

Run the query before and after creating an appropriate index and compare
the execution statistics. Small classroom datasets may show little or no
timing difference; the goal is to understand the query plan, not to
expect a dramatic speed improvement.

------------------------------------------------------------------------

# Module 6 -- Validation and Data Quality

## 27. Add validation to the Mongoose schema

Mongoose validation helps reject invalid data before it is saved.

Example:

``` javascript
name: {
  type: String,
  required: [true, 'Student name is required'],
  trim: true,
  minlength: [2, 'Name must contain at least 2 characters']
},
email: {
  type: String,
  required: [true, 'Email is required'],
  trim: true,
  lowercase: true,
  match: [/^\S+@\S+\.\S+$/, 'Enter a valid email address']
},
age: {
  type: Number,
  min: [16, 'Age must be at least 16'],
  max: [100, 'Age cannot exceed 100']
}
```

Add these rules to the existing fields in `Student.js`. Do not create
duplicate `name`, `email`, or `age` properties.

For updates, keep `runValidators: true` in `findByIdAndUpdate()`:

``` javascript
{
  new: true,
  runValidators: true
}
```

## 28. Understand validation errors

Try adding a student with:

-   An empty name.
-   An invalid email.
-   An age below 16.
-   An age above 100.
-   An email that already exists.

Expected behavior:

-   Invalid values should be rejected.
-   The API should return an error response.
-   Valid records should continue to save.

**Important:** `unique: true` is enforced by a MongoDB unique index.
Duplicate-key errors are not Mongoose validation errors, so a production
API should handle MongoDB error code `11000` and return a friendly
message.

------------------------------------------------------------------------

# Module 7 -- Relationships Between Collections

## 29. Why do we need relationships?

Suppose the application offers multiple courses:

-   Full Stack Development
-   Data Analytics
-   Java Development
-   DevOps

Instead of repeatedly storing course details in every student document,
create a separate `courses` collection.

A student can refer to a course document using its MongoDB ObjectId.

### Example structure

``` text
courses
  |
  | one course can have many students
  |
students
```

This is a one-to-many relationship.

## 30. Create a Course model

Create this file:

``` text
backend/models/Course.js
```

Add:

``` javascript
const mongoose = require('mongoose');

const courseSchema = new mongoose.Schema(
  {
    title: {
      type: String,
      required: true,
      unique: true,
      trim: true
    },
    duration: {
      type: Number,
      required: true,
      min: 1
    },
    fee: {
      type: Number,
      required: true,
      min: 0
    }
  },
  {
    timestamps: true
  }
);

module.exports = mongoose.model('Course', courseSchema);
```

## 31. Update the Student model to reference a course

In `backend/models/Student.js`, import or use `mongoose` as before.

Add a `course` reference field:

``` javascript
course: {
  type: mongoose.Schema.Types.ObjectId,
  ref: 'Course',
  required: true
}
```

For this relationship exercise, replace the old string-based `course`
field with this ObjectId reference.

**Migration note:** Existing student documents contain course names as
strings. They will not automatically become Course ObjectIds. For a
clean classroom exercise, create a separate test database or back up the
existing data, create Course documents, and then update student
documents to reference the matching Course `_id` values before making
the new field required.

## 32. Create a Course API route

Create:

``` text
backend/routes/courseRoutes.js
```

Add:

``` javascript
const express = require('express');
const Course = require('../models/Course');

const router = express.Router();

// Add a course
router.post('/', async (req, res) => {
  try {
    const course = await Course.create({
      title: req.body.title,
      duration: req.body.duration,
      fee: req.body.fee
    });

    res.status(201).json(course);
  } catch (error) {
    res.status(400).json({ message: error.message });
  }
});

// Get all courses
router.get('/', async (req, res) => {
  try {
    const courses = await Course.find().sort({ title: 1 });
    res.json(courses);
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
});

module.exports = router;
```

## 33. Register the Course routes

Open `backend/server.js`.

Add this import:

``` javascript
const courseRoutes = require('./routes/courseRoutes');
```

Register the routes:

``` javascript
app.use('/api/courses', courseRoutes);
```

Place it near the existing student route registration:

``` javascript
app.use('/api/students', studentRoutes);
app.use('/api/courses', courseRoutes);
```

Restart the backend.

## 34. Create sample courses

Use Postman, Thunder Client, or another API client.

Send a `POST` request to:

``` text
http://localhost:5000/api/courses
```

Choose **Body → JSON** and send:

``` json
{
  "title": "Full Stack Development",
  "duration": 4,
  "fee": 15000
}
```

Create another course:

``` json
{
  "title": "Data Analytics",
  "duration": 3,
  "fee": 12000
}
```

Then send a GET request to:

``` text
http://localhost:5000/api/courses
```

Copy a course `_id` from the response for the next exercise.

## 35. Create a student using a course ObjectId

After changing the Student model's `course` field to an ObjectId
reference, update the POST route so it accepts the course ID.

Example:

``` javascript
const student = new Student({
  name: req.body.name,
  email: req.body.email,
  course: req.body.course
});
```

Send a POST request to:

``` text
http://localhost:5000/api/students
```

Example JSON:

``` json
{
  "name": "Kavya Raj",
  "email": "kavya@example.com",
  "course": "PASTE_COURSE_OBJECT_ID_HERE",
  "age": 22,
  "department": "CSE"
}
```

Replace the placeholder with an actual Course `_id` returned by your
API.

## 36. Use populate() to retrieve course details

In the student GET route, use:

``` javascript
const students = await Student.find()
  .populate('course', 'title duration fee')
  .sort({ createdAt: -1 });
```

Instead of returning only the course ObjectId, Mongoose retrieves the
selected course fields.

A populated student response will resemble:

``` json
{
  "_id": "student-id",
  "name": "Kavya Raj",
  "email": "kavya@example.com",
  "course": {
    "_id": "course-id",
    "title": "Full Stack Development",
    "duration": 4,
    "fee": 15000
  }
}
```

The IDs and values are illustrative.

### Practice tasks

1.  Add a new course.
2.  Create two students for that course.
3.  Retrieve students with populated course details.
4.  Display the course title in the React student card.
5.  Add a course filter using the Course ObjectId.

------------------------------------------------------------------------

# Module 8 -- Transactions: Concept and Demonstration

## 37. What is a transaction?

A transaction allows multiple database operations to succeed or fail
together.

Example:

-   Create a student.
-   Create a fee-payment record.
-   If payment-record creation fails, do not leave the student creation
    committed.

Transactions are useful when multiple related changes must be atomic.

**Atlas requirement:** Transactions require a replica set or sharded
cluster. MongoDB Atlas clusters generally provide replica-set
functionality, but verify the configuration being used.

## 38. Understand the transaction flow

``` text
Start transaction
      |
      v
Create student
      |
      v
Create payment record
      |
      v
Both operations successful?
    /       \
  Yes        No
   |          |
 COMMIT     ABORT
```

Do not add transaction code to the basic project until students
understand sessions, error handling, and the relationship between the
collections.

### Instructor discussion

Ask students:

1.  What could happen if a student is created but the payment record is
    not created?
2.  Why might two operations need to succeed together?
3.  What is the difference between a normal insert and a transaction?

------------------------------------------------------------------------

# Module 9 -- Security and Good Practices

## 39. Protect database credentials

Keep the MongoDB connection string inside:

``` text
backend/.env
```

Example:

``` env
PORT=5000
MONGODB_URI=mongodb+srv://USERNAME:PASSWORD@cluster-address/studentDB
```

Never:

-   Put the connection string in React code.
-   Commit `.env` to GitHub.
-   Share database passwords in screenshots or classroom materials.
-   Give every student access to a shared production database.

Check that `backend/.gitignore` contains:

``` text
node_modules/
.env
```

If a real database password has been exposed, rotate it in Atlas and
update the environment file.

## 40. Use least-privilege access

For classroom practice:

-   Give each student their own database user where practical.
-   Use only the permissions required for the exercise.
-   Restrict Atlas Network Access to the student's current IP address.
-   Remove temporary network rules after the lab.
-   Do not use production credentials in classroom projects.

## 41. Validate and limit API input

The search endpoint already limits page size to 50 and allows only
selected sort fields.

Continue these practices:

-   Convert and validate numeric query parameters.
-   Reject invalid ObjectIds before querying by ID.
-   Restrict which fields can be updated.
-   Avoid passing arbitrary request objects directly into MongoDB
    filters or update operations.
-   Return helpful error messages without exposing credentials or
    internal stack traces.
-   Add authentication and authorization before exposing student data
    publicly.

------------------------------------------------------------------------

# Module 10 -- Final Practical Assignment

## 42. Build Student Management System -- Version 2

Students must complete the following features.

### Backend tasks

-   [ ] Search by student name.
-   [ ] Search by email.
-   [ ] Filter by course.
-   [ ] Filter by department.
-   [ ] Filter by minimum and maximum age.
-   [ ] Sort by name and age.
-   [ ] Add pagination.
-   [ ] Create course-wise aggregation statistics.
-   [ ] Create department-wise aggregation statistics.
-   [ ] Create a Course model and API.
-   [ ] Connect students to courses using ObjectId references.
-   [ ] Retrieve course details using `populate()`.
-   [ ] Add suitable indexes.
-   [ ] Add input validation and friendly error handling.

### Frontend tasks

-   [ ] Add a search input.
-   [ ] Add a course dropdown.
-   [ ] Add a department dropdown.
-   [ ] Add a sort dropdown.
-   [ ] Add Previous and Next pagination buttons.
-   [ ] Display total student count.
-   [ ] Display course-wise student counts.
-   [ ] Display course title instead of course ObjectId.
-   [ ] Show loading, empty, and error states.

## 43. Suggested API endpoint list

  Method   Endpoint                       Purpose
  -------- ------------------------------ --------------------------------------
  GET      `/api/students`                List, search, filter, sort, paginate
  POST     `/api/students`                Add a student
  PUT      `/api/students/:id`            Update a student
  DELETE   `/api/students/:id`            Delete a student
  GET      `/api/students/stats/course`   Course-wise statistics
  GET      `/api/courses`                 Get all courses
  POST     `/api/courses`                 Add a course

## 44. Suggested teaching schedule

  -----------------------------------------------------------------------
  Session                 Topics                  Practical outcome
  ----------------------- ----------------------- -----------------------
  1                       Documents, collections, Inspect and insert
                          BSON, `find()`          documents

  2                       Filters, comparison,    Write MongoDB queries
                          logical operators       

  3                       Projection, sorting,    Retrieve selected
                          limit, skip             records

  4                       Express search,         Build advanced GET API
                          filters, pagination     

  5                       Aggregation pipeline    Build course statistics

  6                       Indexes and `explain()` Inspect query
                                                  performance

  7                       Mongoose validation     Reject invalid student
                                                  data

  8                       Course collection and   Create one-to-many
                          references              relationship

  9                       `populate()` and        Retrieve related data
                          transaction concepts    

  10                      Security and final      Complete Version 2
                          assignment              
  -----------------------------------------------------------------------

## 45. Final learning checklist

Students should be able to explain:

-   [ ] What is a MongoDB document?
-   [ ] What is the difference between a collection and a database?
-   [ ] What is the difference between `find()` and `findOne()`?
-   [ ] How do `$gt`, `$lt`, `$in`, `$and`, and `$or` work?
-   [ ] What is projection?
-   [ ] How do `sort()`, `skip()`, and `limit()` work?
-   [ ] What is an aggregation pipeline?
-   [ ] What do `$match` and `$group` do?
-   [ ] Why are indexes used?
-   [ ] What is the difference between Mongoose validation and a unique
    index?
-   [ ] Why do we use ObjectId references?
-   [ ] What does `populate()` do?
-   [ ] When should transactions be used?
-   [ ] Why should React never contain the MongoDB connection string?

------------------------------------------------------------------------

## 46. Completion result

At the end of this level, students will have upgraded their original
project from a basic CRUD application to a more realistic
database-driven application with search, filtering, pagination,
reporting, indexing, validation, and related collections.

**Project:** Student Management System -- Version 2\
**Frontend:** React + Vite\
**Backend:** Node.js + Express.js\
**ODM:** Mongoose\
**Database:** MongoDB Atlas\
**Level:** Beginner to Intermediate\
**Main concepts:** MongoDB queries, aggregation, indexes, relationships,
validation, and API integration
