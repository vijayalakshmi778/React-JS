# React JS -- Practical Teaching Roadmap

## What to teach after `useState`

**Level:** Beginner to intermediate\
**Teaching approach:** Explain one concept, demonstrate a tiny example,
let students modify it, then connect it to the MyStore project.

This roadmap assumes students have already learned: - React project
setup with Vite - JSX and function components - Import and export -
Props and reusable components - Arrays, `map()` and `key` - React Router
basics - `useState` basics

The examples use JavaScript and React. Keep each lesson small; do not
introduce every concept at once.

------------------------------------------------------------------------

# Learning flow

``` text
useState (already taught)
        |
        v
1. Event Handling
        |
        v
2. Conditional Rendering
        |
        v
3. Controlled Forms
        |
        v
4. Updating Arrays and Objects in State
        |
        v
5. Lifting State Up (Parent–Child Communication)
        |
        v
6. useEffect
        |
        v
7. Fetch API and Loading / Error States
        |
        v
8. CRUD Operations
        |
        v
9. Context API
        |
        v
10. Mini Project: Functional MyStore
```

Recommended teaching rule: complete the practice task and ask students
to explain the code before moving to the next topic.

------------------------------------------------------------------------

# Lesson 1 -- Event Handling in React

## 1.1 What is an event?

An event is an action performed by a user or browser. Examples: -
Clicking a button - Typing in an input - Submitting a form - Moving the
mouse over an element

In React, event handlers are usually passed as functions.

## 1.2 First example: button click

Create `ClickExample.jsx`.

``` jsx
function ClickExample() {
  function showMessage() {
    alert("Button clicked!");
  }

  return (
    <button onClick={showMessage}>
      Click Me
    </button>
  );
}

export default ClickExample;
```

Explain: - `onClick` is the React click event prop. - `showMessage` is
the event handler. - `{showMessage}` passes the function to React. - Do
not write `onClick={showMessage()}` here; that calls it during rendering
instead of waiting for the click.

## 1.3 Passing a value to an event handler

``` jsx
function Greeting() {
  function sayHello(name) {
    alert("Hello " + name);
  }

  return (
    <button onClick={() => sayHello("Vijay")}>
      Greet
    </button>
  );
}

export default Greeting;
```

Explain that the arrow function waits until the click and then calls
`sayHello`.

## 1.4 Connect an event to state

``` jsx
import { useState } from "react";

function LikeButton() {
  const [likes, setLikes] = useState(0);

  function handleLike() {
    setLikes(likes + 1);
  }

  return (
    <div>
      <h2>Likes: {likes}</h2>
      <button onClick={handleLike}>Like</button>
    </div>
  );
}

export default LikeButton;
```

Teaching point: the event handler responds to the click; the state
update changes the displayed value.

## Student practice

1.  Create a button that displays an alert.
2.  Create a counter with Increase and Decrease buttons.
3.  Create a button that changes a heading from "Hello" to "Welcome".
4.  Add a Reset button to the counter.

------------------------------------------------------------------------

# Lesson 2 -- Conditional Rendering

## 2.1 What is conditional rendering?

Conditional rendering means displaying different UI depending on a
condition.

Real examples: - Show Login when the user is logged out. - Show Logout
when the user is logged in. - Show "Out of stock" when quantity is
zero. - Show a success message after form submission.

## 2.2 Use an `if` statement

``` jsx
function LoginStatus() {
  const isLoggedIn = true;

  if (isLoggedIn) {
    return <h2>Welcome back!</h2>;
  }

  return <h2>Please log in.</h2>;
}

export default LoginStatus;
```

Explain that React renders the JSX returned by the matching branch.

## 2.3 Use the ternary operator

``` jsx
function LoginStatus() {
  const isLoggedIn = false;

  return (
    <div>
      {isLoggedIn ? (
        <h2>Welcome back!</h2>
      ) : (
        <h2>Please log in.</h2>
      )}
    </div>
  );
}
```

Syntax:

``` jsx
condition ? valueIfTrue : valueIfFalse
```

## 2.4 Use logical AND (`&&`)

``` jsx
function Offer() {
  const showOffer = true;

  return (
    <div>
      <h2>MyStore</h2>
      {showOffer && <p>Today: 10% discount!</p>}
    </div>
  );
}
```

Explain: the paragraph appears only when `showOffer` is true.

## 2.5 Make it interactive with state

``` jsx
import { useState } from "react";

function ToggleMessage() {
  const [visible, setVisible] = useState(true);

  return (
    <div>
      <button onClick={() => setVisible(!visible)}>
        Show / Hide
      </button>

      {visible && <p>Welcome to MyStore!</p>}
    </div>
  );
}

export default ToggleMessage;
```

## Student practice

1.  Show "Available" or "Out of stock" based on a boolean.
2.  Show a discount message only when a checkbox or button enables it.
3.  Create a Show Password / Hide Password interface.
4.  Display Login or Logout based on login state.

------------------------------------------------------------------------

# Lesson 3 -- Forms and Controlled Components

## 3.1 Why do we need forms?

Forms collect information from users: - Contact details - Login
credentials - Registration information - Product details - Search terms

A controlled input is an input whose displayed value is controlled by
React state.

## 3.2 Handle one input

Create `NameForm.jsx`.

``` jsx
import { useState } from "react";

function NameForm() {
  const [name, setName] = useState("");

  return (
    <div>
      <input
        type="text"
        value={name}
        onChange={(event) => setName(event.target.value)}
        placeholder="Enter your name"
      />

      <p>Your name: {name}</p>
    </div>
  );
}

export default NameForm;
```

Explain: - `value={name}` makes React state the source of the input
value. - `onChange` runs when the user types. - `event.target.value`
reads the current input text. - `setName` updates state.

## 3.3 Handle a form submission

``` jsx
import { useState } from "react";

function ContactForm() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");

  function handleSubmit(event) {
    event.preventDefault();
    alert("Name: " + name + "\nEmail: " + email);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={name}
        onChange={(event) => setName(event.target.value)}
        placeholder="Name"
      />

      <input
        type="email"
        value={email}
        onChange={(event) => setEmail(event.target.value)}
        placeholder="Email"
      />

      <button type="submit">Submit</button>
    </form>
  );
}

export default ContactForm;
```

Explain: - `onSubmit` handles form submission. -
`event.preventDefault()` prevents the browser's default page reload. -
The form data is currently only displayed in an alert; it is not saved
to a database.

## 3.4 Basic validation

``` jsx
function handleSubmit(event) {
  event.preventDefault();

  if (name.trim() === "") {
    alert("Please enter your name");
    return;
  }

  if (email.trim() === "") {
    alert("Please enter your email");
    return;
  }

  alert("Form submitted successfully");
}
```

Explain: - `trim()` removes leading and trailing spaces. - `return`
stops the function when validation fails. - This is basic client-side
validation, not complete production security.

## Student practice

1.  Create a form with name, email and phone.
2.  Display the entered name below the form.
3.  Prevent submission when the name is empty.
4.  Add a message after successful validation.
5.  Add a Clear button that resets all fields.

------------------------------------------------------------------------

# Lesson 4 -- Updating Arrays and Objects in State

This lesson is important because real applications store collections of
products, users, tasks and orders.

## 4.1 Store an array in state

``` jsx
import { useState } from "react";

function TodoList() {
  const [tasks, setTasks] = useState(["Learn JSX", "Learn props"]);

  return (
    <div>
      {tasks.map((task, index) => (
        <p key={index}>{task}</p>
      ))}
    </div>
  );
}

export default TodoList;
```

## 4.2 Add an item

``` jsx
import { useState } from "react";

function TodoList() {
  const [tasks, setTasks] = useState(["Learn JSX"]);
  const [newTask, setNewTask] = useState("");

  function addTask() {
    if (newTask.trim() === "") return;

    setTasks([...tasks, newTask]);
    setNewTask("");
  }

  return (
    <div>
      <input
        value={newTask}
        onChange={(event) => setNewTask(event.target.value)}
      />

      <button onClick={addTask}>Add</button>

      {tasks.map((task, index) => (
        <p key={index}>{task}</p>
      ))}
    </div>
  );
}

export default TodoList;
```

Explain: - `...tasks` copies the existing array items. - `newTask` is
added to the new array. - State should be updated with a new array
rather than modifying the existing array with `push()`.

## 4.3 Delete an item

``` jsx
function deleteTask(indexToDelete) {
  setTasks(tasks.filter((task, index) => index !== indexToDelete));
}
```

Use it in the list:

``` jsx
{tasks.map((task, index) => (
  <div key={index}>
    <span>{task}</span>
    <button onClick={() => deleteTask(index)}>Delete</button>
  </div>
))}
```

## 4.4 Store an object in state

``` jsx
import { useState } from "react";

function Profile() {
  const [user, setUser] = useState({
    name: "Arun",
    city: "Chennai"
  });

  function changeCity() {
    setUser({ ...user, city: "Pondicherry" });
  }

  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.city}</p>
      <button onClick={changeCity}>Change City</button>
    </div>
  );
}

export default Profile;
```

Explain: - `user` is an object. - `...user` copies its existing
properties. - `city` is replaced in the new object. - Do not directly
mutate state with `user.city = "Pondicherry"`.

## Student practice

1.  Build a task list with Add and Delete.
2.  Add a completed/not-completed status.
3.  Store a product's name and price in an object.
4.  Add a button to update the product price.

------------------------------------------------------------------------

# Lesson 5 -- Lifting State Up

## 5.1 What problem does it solve?

Suppose two child components need the same data. If each child keeps a
separate copy, their values can become inconsistent.

Move the shared state to their closest common parent. This is called
**lifting state up**.

## 5.2 Small example

``` jsx
import { useState } from "react";

function ChildInput({ name, setName }) {
  return (
    <input
      value={name}
      onChange={(event) => setName(event.target.value)}
    />
  );
}

function ChildDisplay({ name }) {
  return <h2>Hello, {name}</h2>;
}

function App() {
  const [name, setName] = useState("");

  return (
    <div>
      <ChildInput name={name} setName={setName} />
      <ChildDisplay name={name} />
    </div>
  );
}

export default App;
```

Explain the data flow:

``` text
              App
        state: name
              |
       ----------------
       |              |
   ChildInput     ChildDisplay
   updates name   displays name
```

-   The parent owns the state.
-   The input child receives the value and setter through props.
-   The display child receives the current value through props.
-   Data flows from parent to child through props.

## Student practice

1.  Create a parent with a shared counter.
2.  Create one child with an Increase button.
3.  Create another child that displays the count.
4.  Keep the state in the parent.

------------------------------------------------------------------------

# Lesson 6 -- `useEffect`

## 6.1 What is `useEffect`?

`useEffect` is a React Hook used to synchronize a component with
external systems, such as: - Browser APIs - Timers - Network requests -
Event subscriptions

Do not teach it as "a function that runs after every click." Its
behavior depends on the dependency array.

## 6.2 Basic syntax

``` jsx
import { useEffect } from "react";

useEffect(() => {
  // Effect code
}, []);
```

## 6.3 Run once after the component mounts

``` jsx
import { useEffect } from "react";

function Welcome() {
  useEffect(() => {
    console.log("Component mounted");
  }, []);

  return <h2>Welcome!</h2>;
}

export default Welcome;
```

Explain: an empty dependency array means the effect is set up after the
initial mount. In development, React Strict Mode may run an additional
setup/cleanup cycle to help reveal mistakes.

## 6.4 Run when a value changes

``` jsx
import { useEffect, useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    document.title = "Count: " + count;
  }, [count]);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}

export default Counter;
```

Explain: - The effect synchronizes the browser tab title with `count`. -
`[count]` means React re-runs the effect when `count` changes.

## 6.5 Cleanup with a timer

``` jsx
import { useEffect, useState } from "react";

function Clock() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const timer = setInterval(() => {
      setSeconds((previous) => previous + 1);
    }, 1000);

    return () => clearInterval(timer);
  }, []);

  return <h2>Seconds: {seconds}</h2>;
}

export default Clock;
```

Explain: - `setInterval` runs a callback repeatedly. - The cleanup
function clears the interval when the component is removed. -
`setSeconds(previous => previous + 1)` uses the previous state value
safely.

## Student practice

1.  Change the browser tab title when a counter changes.
2.  Display a message in the console when a component mounts.
3.  Build a timer and clean it up when the component unmounts.
4.  Explain the difference between `[]` and `[count]`.

------------------------------------------------------------------------

# Lesson 7 -- Fetch API and API Integration

## 7.1 What is an API?

An API allows one application to communicate with another system. A
React frontend commonly sends HTTP requests to a backend API and
receives data, often as JSON.

``` text
React Frontend
      |
      | HTTP request
      v
Backend API
      |
      v
Database
      |
      | JSON response
      v
React displays data
```

React in the browser should normally communicate with a database through
a backend API, not connect directly to a database such as MySQL.

## 7.2 Fetch data from a public test API

Use this endpoint for a classroom demonstration:

`https://jsonplaceholder.typicode.com/users`

Create `Users.jsx`.

``` jsx
import { useEffect, useState } from "react";

function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    async function getUsers() {
      try {
        const response = await fetch(
          "https://jsonplaceholder.typicode.com/users"
        );

        if (!response.ok) {
          throw new Error("Could not load users");
        }

        const data = await response.json();
        setUsers(data);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    }

    getUsers();
  }, []);

  if (loading) return <p>Loading users...</p>;
  if (error) return <p>{error}</p>;

  return (
    <div>
      <h2>Users</h2>

      {users.map((user) => (
        <p key={user.id}>{user.name} - {user.email}</p>
      ))}
    </div>
  );
}

export default Users;
```

## 7.3 Explain each part

  Code                Purpose
  ------------------- ------------------------------------------------
  `fetch(url)`        Sends an HTTP request
  `response.ok`       Checks whether the HTTP response is successful
  `response.json()`   Parses the response body as JSON
  `setUsers(data)`    Stores the received data in state
  `loading`           Tracks the loading stage
  `error`             Stores an error message
  `finally`           Runs after success or failure

Important: `fetch()` does not automatically reject for HTTP errors such
as 404. Check `response.ok`.

## Student practice

1.  Fetch users and display only their names.
2.  Display email and city.
3.  Add a loading message.
4.  Display an error message if the request fails.
5.  Create a separate `UserCard` component.

------------------------------------------------------------------------

# Lesson 8 -- CRUD Operations

## 8.1 What is CRUD?

CRUD means the four basic data operations:

  Operation   Meaning       Example
  ----------- ------------- ------------------------
  Create      Add data      Add a product
  Read        View data     Display products
  Update      Edit data     Change a product price
  Delete      Remove data   Delete a product

Teach CRUD first with local React state, then repeat it using backend
API calls.

## 8.2 Mini product CRUD using state

``` jsx
import { useState } from "react";

function ProductManager() {
  const [products, setProducts] = useState([
    { id: 1, name: "Keyboard", price: 800 },
    { id: 2, name: "Mouse", price: 400 }
  ]);

  const [name, setName] = useState("");
  const [price, setPrice] = useState("");

  function addProduct(event) {
    event.preventDefault();

    if (!name.trim() || Number(price) <= 0) return;

    const newProduct = {
      id: Date.now(),
      name: name,
      price: Number(price)
    };

    setProducts([...products, newProduct]);
    setName("");
    setPrice("");
  }

  function deleteProduct(id) {
    setProducts(products.filter((product) => product.id !== id));
  }

  return (
    <div>
      <h2>Product Manager</h2>

      <form onSubmit={addProduct}>
        <input
          value={name}
          onChange={(event) => setName(event.target.value)}
          placeholder="Product name"
        />

        <input
          type="number"
          value={price}
          onChange={(event) => setPrice(event.target.value)}
          placeholder="Price"
        />

        <button type="submit">Add Product</button>
      </form>

      {products.map((product) => (
        <div key={product.id}>
          {product.name} - ₹{product.price}
          <button onClick={() => deleteProduct(product.id)}>
            Delete
          </button>
        </div>
      ))}
    </div>
  );
}

export default ProductManager;
```

This example demonstrates Create, Read and Delete. Ask students to add
Update as the next exercise.

## 8.3 Update operation exercise

Give students this function as a starting point:

``` jsx
function updatePrice(id, newPrice) {
  setProducts((previousProducts) =>
    previousProducts.map((product) =>
      product.id === id
        ? { ...product, price: newPrice }
        : product
    )
  );
}
```

Explain: - `map()` creates a new array. - The matching product is copied
with a new price. - Other products remain unchanged.

## 8.4 CRUD with a backend

After local-state CRUD is clear, teach the HTTP methods:

  Operation   Typical HTTP method
  ----------- ---------------------
  Create      POST
  Read        GET
  Update      PUT or PATCH
  Delete      DELETE

Example request:

``` jsx
await fetch("http://localhost:5000/products", {
  method: "POST",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    name: "Keyboard",
    price: 800
  })
});
```

This request requires a backend endpoint that accepts the request. The
URL and payload must match that backend's API contract.

## Student practice

1.  Add a product.
2.  Display all products.
3.  Delete a product.
4.  Update a product price.
5.  Add validation for product name and price.

------------------------------------------------------------------------

# Lesson 9 -- Context API

## 9.1 What problem does Context solve?

Suppose many components need the logged-in user's details or shopping
cart count. Passing the same props through several layers can become
inconvenient. This is often called prop drilling.

Context lets components read shared values from a provider without
manually passing props through every intermediate component.

## 9.2 Create a context

Create `src/context/UserContext.jsx`.

``` jsx
import { createContext } from "react";

const UserContext = createContext();

export default UserContext;
```

## 9.3 Provide a value

In `App.jsx`:

``` jsx
import UserContext from "./context/UserContext";
import Profile from "./Profile";

function App() {
  const user = "Arun";

  return (
    <UserContext.Provider value={user}>
      <Profile />
    </UserContext.Provider>
  );
}

export default App;
```

## 9.4 Read the value in a child

Create `Profile.jsx`.

``` jsx
import { useContext } from "react";
import UserContext from "./context/UserContext";

function Profile() {
  const user = useContext(UserContext);

  return <h2>Welcome, {user}</h2>;
}

export default Profile;
```

Explain: - `createContext()` creates a context. - `Provider` makes a
value available to descendants. - `useContext()` reads the nearest
provider's value. - Context is useful for shared values, but not every
state variable needs Context.

## Student practice

1.  Share a username across two components.
2.  Share a theme value such as light or dark.
3.  Create a cart-count context.
4.  Add a button that updates the shared cart count using state in the
    provider.

------------------------------------------------------------------------

# Lesson 10 -- Final Practical Project: Functional MyStore

Students have already built a four-page MyStore interface with Home,
About, Products and Contact pages, reusable product cards, props and
React Router.

Now upgrade it using the concepts from this roadmap.

## Features to build

### Phase 1 -- Interactive UI

-   Add an Add to Cart button to every product.
-   Show the cart count in the Navbar.
-   Add a Show/Hide password control to a sample login form.
-   Show an Out of Stock message conditionally.

### Phase 2 -- State and forms

-   Create a controlled Contact form.
-   Validate required fields.
-   Display a success message after valid submission.
-   Add a product search input.
-   Filter products by name.

### Phase 3 -- Data operations

-   Add products to a cart.
-   Remove products from the cart.
-   Increase and decrease quantities.
-   Calculate the total price.
-   Add an edit-product form.

### Phase 4 -- API integration

-   Fetch products from a backend API.
-   Display loading and error states.
-   Add a product through POST.
-   Update a product through PUT/PATCH.
-   Delete a product through DELETE.

### Suggested component structure

``` text
src/
|
|-- components/
|   |-- Navbar.jsx
|   |-- ProductCard.jsx
|   |-- CartItem.jsx
|   |-- SearchBar.jsx
|   |-- Loader.jsx
|
|-- pages/
|   |-- Home.jsx
|   |-- About.jsx
|   |-- Products.jsx
|   |-- Contact.jsx
|   |-- Cart.jsx
|
|-- context/
|   |-- CartContext.jsx
|
|-- services/
|   |-- productService.js
|
|-- App.jsx
|-- main.jsx
```

Do not build all features in one class. Add one feature, run the app,
test it, and then continue.

------------------------------------------------------------------------

# Suggested class plan

  Class    Topic                         Practical outcome
  -------- ----------------------------- -------------------------------
  1        Event handling                Click and counter examples
  2        Conditional rendering         Login status and show/hide
  3        Forms                         Controlled contact form
  4        Arrays and objects in state   Add/delete tasks
  5        Lifting state up              Parent and child counter
  6        `useEffect`                   Document title and timer
  7        Fetch API                     Display users from an API
  8        CRUD                          Product manager
  9        Context API                   Shared user or cart data
  10--12   MyStore project               Integrated shopping interface

Adjust the number of classes to the students' pace. Spend more time on
forms, array updates, API handling and debugging.

------------------------------------------------------------------------

# Instructor checklist

Before moving to the next topic, ask students to demonstrate:

-   [ ] Can they explain what the concept solves?
-   [ ] Can they write the smallest example without copying?
-   [ ] Can they explain each important line?
-   [ ] Can they modify the example independently?
-   [ ] Can they identify and fix one intentional error?
-   [ ] Can they connect the concept to MyStore?

## Common mistakes to highlight

1.  Calling an event handler while rendering: `onClick={handleClick()}`
    instead of `onClick={handleClick}` when a function should run on
    click.
2.  Forgetting `event.preventDefault()` in a form handler when
    preventing the browser's default submission is intended.
3.  Mutating state directly with `array.push()` or
    `object.property = value`.
4.  Forgetting a stable, unique `key` when rendering lists.
5.  Forgetting to check `response.ok` after `fetch()`.
6.  Forgetting loading and error states during API requests.
7.  Using `useEffect` for calculations that can be derived directly
    during rendering.
8.  Putting shared state in a child when multiple components need to use
    it.

------------------------------------------------------------------------

# Quick revision questions

1.  What is an event handler in React?
2.  What is conditional rendering?
3.  What is a controlled component?
4.  Why do we use `event.preventDefault()`?
5.  Why should we avoid directly mutating state?
6.  What does `map()` return?
7.  What is lifting state up?
8.  What is the purpose of `useEffect`?
9.  What is the difference between loading state and error state?
10. What do CRUD operations mean?
11. What is prop drilling?
12. When would you use Context API?

------------------------------------------------------------------------

# Recommended learning references

-   React Learn: https://react.dev/learn
-   Responding to Events: https://react.dev/learn/responding-to-events
-   Conditional Rendering: https://react.dev/learn/conditional-rendering
-   Managing State: https://react.dev/learn/managing-state
-   Synchronizing with Effects:
    https://react.dev/learn/synchronizing-with-effects
-   Passing Data Deeply with Context:
    https://react.dev/learn/passing-data-deeply-with-context
-   MDN Fetch API:
    https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API

**Teaching principle:** Teach the problem first, show the smallest
working code, explain the output, then ask students to modify it. Keep
the MyStore project as the thread connecting each lesson.
