# Bootstrap 5.3 Cheat Sheet for React Developers

This document covers Bootstrap 5.3 class by class, with React JSX examples. Every example uses `className`, `htmlFor`, `onClick` and other JSX syntax.

## Table of Contents

1. [Bootstrap Introduction](#1-bootstrap-introduction)
2. [Bootstrap Installation in React](#2-bootstrap-installation-in-react)
3. [Understanding Bootstrap Classes](#3-understanding-bootstrap-classes)
4. [Container and Grid System](#4-container-and-grid-system)
5. [Spacing Utilities](#5-spacing-utilities)
6. [Colors and Backgrounds](#6-colors-and-backgrounds)
7. [Buttons](#7-buttons)
8. [Typography](#8-typography)
9. [Cards](#9-cards)
10. [Forms](#10-forms)
11. [Tables](#11-tables)
12. [Navbar](#12-navbar)
13. [Flexbox Utilities](#13-flexbox-utilities)
14. [Display Utilities](#14-display-utilities)
15. [Borders, Rounded Corners and Shadows](#15-borders-rounded-corners-and-shadows)
16. [Alerts and Badges](#16-alerts-and-badges)
17. [Modal and Dropdown](#17-modal-and-dropdown)
18. [React and Bootstrap Differences](#18-react-and-bootstrap-differences)
19. [Complete React Student Management Dashboard](#19-complete-react-student-management-dashboard)
20. [Quick Reference Tables](#20-quick-reference-tables)
21. [Official Documentation](#21-official-documentation)

---

## 1. Bootstrap Introduction

### What is Bootstrap?

Bootstrap is a free, open-source CSS and JavaScript library. It gives you a large set of ready-made CSS classes. You add these classes to your HTML (or JSX) elements, and the browser applies styles such as colors, spacing, layout and fonts. You do not write the CSS yourself.

Bootstrap also includes JavaScript for interactive parts such as modals, dropdowns and collapsible menus.

### Why it is used

- It saves time. A styled button needs only `className="btn btn-primary"`.
- It makes pages look consistent across Chrome, Firefox, Safari and Edge.
- It makes layouts responsive. A page can rearrange itself on phones, tablets and desktops.

### Advantages

| Advantage | Explanation |
|---|---|
| Fast development | Ready-made classes replace many lines of custom CSS. |
| Responsive grid | A 12-column grid adapts layouts to different screen widths. |
| Consistent design | All components share one visual style. |
| Large component set | Navbars, cards, forms, modals, alerts and more are included. |
| Customizable | Colors and sizes can be changed with Sass variables or CSS variables. |
| Well documented | Every class has examples in the official docs. |
| Browser support | Works in all current major browsers. |

### Bootstrap vs plain CSS

| Task | Plain CSS | Bootstrap |
|---|---|---|
| Blue button | Write a `.my-btn` rule with background, color, padding, border, radius and hover state | `className="btn btn-primary"` |
| Add space above an element | Write `margin-top: 3rem;` | `className="mt-5"` |
| Two equal columns | Write flexbox or grid CSS and media queries | `className="row"` with two `className="col"` children |
| Hide on small screens | Write a media query | `className="d-none d-md-block"` |
| Rounded corners | Write `border-radius: 0.375rem;` | `className="rounded"` |

Plain CSS gives full control but takes more code. Bootstrap gives speed and consistency. Most projects use Bootstrap classes for common needs and add a small custom CSS file for anything unique.

### Official website and documentation

- Website: https://getbootstrap.com/
- Documentation (5.3): https://getbootstrap.com/docs/5.3/getting-started/introduction/

---

## 2. Bootstrap Installation in React

### What it is

Installing Bootstrap means adding the Bootstrap package to your React project and importing its CSS and JavaScript files so the classes work.

### Why it is needed

React does not include Bootstrap. Without the import, classes such as `btn btn-primary` have no effect.

### Step 1: Create a React project with Vite

Run these commands in a terminal:

```bash
npm create vite@latest my-bootstrap-app -- --template react
cd my-bootstrap-app
npm install
```

| Command | What it does |
|---|---|
| `npm create vite@latest my-bootstrap-app -- --template react` | Creates a new folder named `my-bootstrap-app` with a React project |
| `cd my-bootstrap-app` | Moves into the project folder |
| `npm install` | Downloads the packages listed in `package.json` |

### Step 2: Install Bootstrap using npm

```bash
npm install bootstrap
```

This adds Bootstrap 5 to `node_modules` and to the `dependencies` section of `package.json`.

### Step 3: Import Bootstrap CSS and JavaScript in `main.jsx`

Open `src/main.jsx` and replace its contents:

```jsx
// src/main.jsx
import React from "react";
import ReactDOM from "react-dom/client";

// 1. Bootstrap CSS: all the classes (btn, card, row, col, ...)
import "bootstrap/dist/css/bootstrap.min.css";

// 2. Bootstrap JavaScript bundle: modal, dropdown, collapse, etc.
//    The bundle already includes Popper, which dropdowns need.
import "bootstrap/dist/js/bootstrap.bundle.min.js";

import App from "./App.jsx";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

| Import | Purpose |
|---|---|
| `bootstrap/dist/css/bootstrap.min.css` | Loads all Bootstrap styles |
| `bootstrap/dist/js/bootstrap.bundle.min.js` | Loads Bootstrap JavaScript, including Popper for dropdown positioning |

Import the Bootstrap CSS before your own CSS files so your custom rules can override Bootstrap when needed.

### Step 4: Test with `App.jsx`

```jsx
// src/App.jsx
function App() {
  return (
    <div className="container mt-5">
      <h1 className="text-primary">Bootstrap is working</h1>
      <button className="btn btn-success">Click me</button>
    </div>
  );
}

export default App;
```

### Step 5: Run the application

```bash
npm run dev
```

Open the address printed in the terminal (usually `http://localhost:5173`).

**Expected output:** A page with a blue heading "Bootstrap is working" and a green button below it, inside a centered container.

---

## 3. Understanding Bootstrap Classes

### What it is

A Bootstrap class is a name you put in the `className` attribute. Each class applies one or more CSS rules. You combine several classes, separated by spaces, to style one element.

### Syntax

```jsx
<element className="class1 class2 class3">...</element>
```

### The complete example

```jsx
function DarkSection() {
  return (
    <div className="container mt-5 bg-dark text-white p-4 rounded shadow">
      <h1>Welcome to Bootstrap 5</h1>
      <p>This is a stylish dark section.</p>
    </div>
  );
}

export default DarkSection;
```

### Class-by-class explanation

| Class | What it does | CSS it applies (approximate) |
|---|---|---|
| `container` | Centers the content horizontally and limits its width. The maximum width grows at each screen breakpoint. It also adds left and right padding. | `width: 100%; max-width: (varies by screen); margin-left: auto; margin-right: auto; padding-left/right: 0.75rem` |
| `mt-5` | `m` = margin, `t` = top, `5` = size level 5 (3rem). Adds space above the element. | `margin-top: 3rem` |
| `bg-dark` | Sets a dark background color. | `background-color: #212529` |
| `text-white` | Sets the text color to white so it is readable on the dark background. | `color: #fff` |
| `p-4` | `p` = padding, `4` = size level 4 (1.5rem). Adds space inside the element on all four sides. | `padding: 1.5rem` |
| `rounded` | Rounds the corners of the element. | `border-radius: 0.375rem` |
| `shadow` | Adds a medium shadow below the element so it looks raised. | `box-shadow: 0 0.5rem 1rem rgba(0,0,0,0.15)` |

**Expected output:** A dark gray box, centered on the page, 3rem below the top. White text appears inside with comfortable padding, rounded corners and a soft shadow.

---

## 4. Container and Grid System

### What it is

The grid system is a layout tool built on flexbox. A page is divided into rows, and each row is divided into 12 equal-width columns. You choose how many of the 12 columns each element occupies.

### Why it is used

It lets you build multi-column layouts that change automatically on different screen sizes. For example, three columns side by side on a desktop can stack vertically on a phone.

### Structure

```
container
  └── row
        ├── col
        ├── col
        └── col
```

Always place `col` elements inside a `row`, and a `row` inside a `container`.

### Important classes

| Class | Explanation |
|---|---|
| `container` | A centered block with a fixed maximum width at each breakpoint. |
| `container-fluid` | A block that always takes 100% of the screen width. |
| `row` | A horizontal group of columns. Uses flexbox and wraps columns onto a new line when they exceed 12. |
| `col` | An equal-width column. Three `col` elements in a row each take one third of the width. |
| `col-6` | Takes 6 of 12 columns (50%) at all screen sizes. |
| `col-md-6` | Takes 6 of 12 columns (50%) on medium screens (768px) and wider. On smaller screens it takes the full width. |
| `col-lg-4` | Takes 4 of 12 columns (33.33%) on large screens (992px) and wider. On smaller screens it takes the full width. |

### The 12-column grid

| Class | Columns used | Width |
|---|---|---|
| `col-1` | 1 | 8.33% |
| `col-2` | 2 | 16.67% |
| `col-3` | 3 | 25% |
| `col-4` | 4 | 33.33% |
| `col-6` | 6 | 50% |
| `col-8` | 8 | 66.67% |
| `col-12` | 12 | 100% |

Columns in one row should add up to 12. If they add up to more than 12, the extra column moves to the next line.

### Responsive breakpoints

| Breakpoint | Class infix | Screen width starts at | Typical device |
|---|---|---|---|
| Extra small | (none), e.g. `col-6` | 0 | Small phones |
| Small | `sm`, e.g. `col-sm-6` | 576px | Large phones |
| Medium | `md`, e.g. `col-md-6` | 768px | Tablets |
| Large | `lg`, e.g. `col-lg-6` | 992px | Laptops |
| Extra large | `xl`, e.g. `col-xl-6` | 1200px | Desktops |
| Extra extra large | `xxl`, e.g. `col-xxl-6` | 1400px | Large desktops |

A class with a breakpoint applies from that width upward. `col-md-6` means "50% width at 768px and above".

### Container sizes

| Class | Below 576px | 576px+ | 768px+ | 992px+ | 1200px+ | 1400px+ |
|---|---|---|---|---|---|---|
| `container` | 100% | 540px | 720px | 960px | 1140px | 1320px |
| `container-fluid` | 100% | 100% | 100% | 100% | 100% | 100% |
| `container-md` | 100% | 100% | 720px | 960px | 1140px | 1320px |

### Syntax

```jsx
<div className="container">
  <div className="row">
    <div className="col-md-6">Left</div>
    <div className="col-md-6">Right</div>
  </div>
</div>
```

### Example 1: container and container-fluid

```jsx
function ContainerDemo() {
  return (
    <>
      <div className="container bg-light border mb-3 p-3">
        This is a container: centered with a maximum width.
      </div>
      <div className="container-fluid bg-light border p-3">
        This is container-fluid: full screen width.
      </div>
    </>
  );
}

export default ContainerDemo;
```

**Expected output:** The first box is centered with empty space on both sides on wide screens. The second box stretches edge to edge.

### Example 2: Two-column layout

```jsx
function TwoColumnLayout() {
  return (
    <div className="container mt-4">
      <div className="row">
        <div className="col-md-6">
          <div className="p-3 bg-primary text-white">Column 1</div>
        </div>
        <div className="col-md-6">
          <div className="p-3 bg-success text-white">Column 2</div>
        </div>
      </div>
    </div>
  );
}

export default TwoColumnLayout;
```

**Expected output:** On screens 768px and wider, two equal columns sit side by side. On narrower screens, they stack with Column 1 above Column 2.

### Example 3: Three-column layout

```jsx
function ThreeColumnLayout() {
  return (
    <div className="container mt-4">
      <div className="row">
        <div className="col-12 col-md-6 col-lg-4 mb-3">
          <div className="p-3 bg-info">Box 1</div>
        </div>
        <div className="col-12 col-md-6 col-lg-4 mb-3">
          <div className="p-3 bg-warning">Box 2</div>
        </div>
        <div className="col-12 col-md-12 col-lg-4 mb-3">
          <div className="p-3 bg-danger text-white">Box 3</div>
        </div>
      </div>
    </div>
  );
}

export default ThreeColumnLayout;
```

**Expected output:**
- Phone (under 768px): three boxes stacked, each full width.
- Tablet (768px to 991px): Box 1 and Box 2 side by side, Box 3 full width below.
- Laptop and larger (992px+): three boxes in one row, each one third wide.

### Example 4: Unequal columns

```jsx
function SidebarLayout() {
  return (
    <div className="container mt-4">
      <div className="row">
        <div className="col-md-3 bg-light p-3">Sidebar (3 of 12)</div>
        <div className="col-md-9 bg-white border p-3">Main content (9 of 12)</div>
      </div>
    </div>
  );
}

export default SidebarLayout;
```

---

## 5. Spacing Utilities

### What it is

Spacing utilities add margin (space outside an element) or padding (space inside an element) using short class names.

### Why it is used

You can control spacing without writing CSS. The same short pattern works for every element.

### Class format

```
{property}{sides}-{size}
{property}{sides}-{breakpoint}-{size}
```

### Property

| Letter | Meaning |
|---|---|
| `m` | margin (space outside the border) |
| `p` | padding (space between the border and the content) |

### Sides

| Letter | Meaning | CSS side |
|---|---|---|
| `t` | top | `margin-top` / `padding-top` |
| `b` | bottom | `margin-bottom` / `padding-bottom` |
| `s` | start (left in left-to-right languages) | `margin-left` / `padding-left` |
| `e` | end (right in left-to-right languages) | `margin-right` / `padding-right` |
| `x` | horizontal (start and end) | left and right |
| `y` | vertical (top and bottom) | top and bottom |
| (blank) | all four sides | all sides |

### Size values

| Value | Size | Pixels (default 16px root) |
|---|---|---|
| `0` | 0 | 0px |
| `1` | 0.25rem | 4px |
| `2` | 0.5rem | 8px |
| `3` | 1rem | 16px |
| `4` | 1.5rem | 24px |
| `5` | 3rem | 48px |
| `auto` | auto (margin only) | Used to center blocks or push elements aside |

### Margin classes

| Class | Meaning |
|---|---|
| `m-3` | Margin on all sides, size 3 |
| `mt-3` | Margin top |
| `mb-3` | Margin bottom |
| `ms-3` | Margin start (left) |
| `me-3` | Margin end (right) |
| `mx-3` | Margin left and right |
| `my-3` | Margin top and bottom |
| `mx-auto` | Automatic left and right margin (centers a block element with a set width) |

### Padding classes

| Class | Meaning |
|---|---|
| `p-3` | Padding on all sides, size 3 |
| `pt-3` | Padding top |
| `pb-3` | Padding bottom |
| `ps-3` | Padding start (left) |
| `pe-3` | Padding end (right) |
| `px-3` | Padding left and right |
| `py-3` | Padding top and bottom |

### Responsive spacing

Add a breakpoint between the sides and the size. The spacing applies from that breakpoint upward.

| Class | Meaning |
|---|---|
| `p-2 p-md-5` | Padding size 2 on small screens, size 5 from 768px upward |
| `mt-3 mt-lg-0` | Top margin size 3 on small screens, removed from 992px upward |
| `px-2 px-sm-4 px-xl-5` | Horizontal padding grows at 576px and 1200px |

### Syntax

```jsx
<div className="mt-3 mb-2 px-4 py-2">Content</div>
```

### Example 1: All values 0 to 5

```jsx
function SpacingScale() {
  const sizes = [0, 1, 2, 3, 4, 5];

  return (
    <div className="container mt-4">
      {sizes.map((size) => (
        <div key={size} className="bg-light border mb-2">
          <div className={`bg-primary text-white p-${size}`}>
            p-{size}
          </div>
        </div>
      ))}
    </div>
  );
}

export default SpacingScale;
```

**Expected output:** Six blue bars. The first has no padding, and each following bar has more padding, so the text sits in a taller, wider box.

> Note: Bootstrap generates its classes at build time. A template literal such as `` `p-${size}` `` works because Bootstrap CSS already contains every class from `p-0` to `p-5`.

### Example 2: Margin and padding directions

```jsx
function SpacingDirections() {
  return (
    <div className="container">
      <div className="bg-light border">
        <div className="bg-warning mt-4 mb-2 ms-5 me-1 p-2">
          mt-4 mb-2 ms-5 me-1 p-2
        </div>
      </div>

      <div className="bg-light border mt-3">
        <div className="bg-info mx-auto my-3 px-5 py-2" style={{ width: "60%" }}>
          mx-auto my-3 px-5 py-2
        </div>
      </div>
    </div>
  );
}

export default SpacingDirections;
```

**Expected output:** The first yellow box has large space on its left, small space on its right, and more space above than below. The second blue box is centered horizontally because of `mx-auto`.

### Example 3: Responsive spacing

```jsx
function ResponsiveSpacing() {
  return (
    <div className="container mt-4">
      <div className="bg-success text-white p-2 p-md-4 p-lg-5">
        Padding grows as the screen gets wider.
      </div>
    </div>
  );
}

export default ResponsiveSpacing;
```

**Expected output:** Small padding on phones, medium padding on tablets (768px+), large padding on laptops (992px+).

---

## 6. Colors and Backgrounds

### What it is

Color utilities change the text color (`text-*`) or the background color (`bg-*`) of an element.

### Why it is used

They apply the Bootstrap color palette consistently. The same names carry meaning across the framework: `success` is green, `danger` is red, `warning` is yellow.

### Text color classes

| Class | Color | Typical meaning |
|---|---|---|
| `text-primary` | Blue | Main brand color, links, key actions |
| `text-success` | Green | Success, confirmation |
| `text-danger` | Red | Errors, deletion, danger |
| `text-warning` | Yellow | Caution |
| `text-info` | Light blue/cyan | Neutral information |
| `text-secondary` | Gray | Less important text |
| `text-dark` | Near black | Text on light backgrounds |
| `text-white` | White | Text on dark backgrounds |

### Background color classes

| Class | Color | Pair with text class |
|---|---|---|
| `bg-primary` | Blue | `text-white` |
| `bg-success` | Green | `text-white` |
| `bg-danger` | Red | `text-white` |
| `bg-warning` | Yellow | `text-dark` |
| `bg-info` | Cyan | `text-dark` |
| `bg-dark` | Near black | `text-white` |
| `bg-light` | Very light gray | `text-dark` |

Pick a text color with enough contrast against the background so the text stays readable. Yellow and cyan backgrounds look best with dark text.

### Syntax

```jsx
<p className="text-success">Green text</p>
<div className="bg-danger text-white p-3">Red box with white text</div>
```

### Example: Text colors

```jsx
function TextColors() {
  return (
    <div className="container mt-4 bg-dark p-3">
      <p className="text-primary">text-primary</p>
      <p className="text-success">text-success</p>
      <p className="text-danger">text-danger</p>
      <p className="text-warning">text-warning</p>
      <p className="text-info">text-info</p>
      <p className="text-secondary">text-secondary</p>
      <p className="text-white">text-white</p>
      <p className="text-dark bg-white p-1">text-dark (on a white strip)</p>
    </div>
  );
}

export default TextColors;
```

**Expected output:** Eight lines of text, each in its named color, on a dark panel.

### Example: Background colors

```jsx
function BackgroundColors() {
  const colors = [
    { bg: "bg-primary", text: "text-white" },
    { bg: "bg-success", text: "text-white" },
    { bg: "bg-danger", text: "text-white" },
    { bg: "bg-warning", text: "text-dark" },
    { bg: "bg-info", text: "text-dark" },
    { bg: "bg-dark", text: "text-white" },
    { bg: "bg-light", text: "text-dark" },
  ];

  return (
    <div className="container mt-4">
      {colors.map((c) => (
        <div key={c.bg} className={`${c.bg} ${c.text} p-3 mb-2`}>
          {c.bg} {c.text}
        </div>
      ))}
    </div>
  );
}

export default BackgroundColors;
```

**Expected output:** Seven colored bars, each labelled with its class names.

---

## 7. Buttons

### What it is

Bootstrap button classes turn a `<button>`, `<a>` or `<input>` into a styled button with padding, color, rounded corners and hover effects.

### Why it is used

A button looks the same in every browser, and its color signals its purpose (save, delete, cancel).

### Important classes

| Class | Explanation |
|---|---|
| `btn` | Required base class. Adds padding, border, font size, rounded corners and hover behavior. Always used together with a color class. |
| `btn-primary` | Solid blue button. Main action. |
| `btn-success` | Solid green button. Save, confirm. |
| `btn-danger` | Solid red button. Delete, remove. |
| `btn-warning` | Solid yellow button. Caution. |
| `btn-secondary` | Solid gray button. Secondary action such as Cancel. |
| `btn-outline-primary` | Blue border and blue text with a transparent background. Fills blue on hover. |
| `btn-outline-info` | Cyan border and text with a transparent background. Fills cyan on hover. |
| `btn-lg` | Larger button (bigger padding and font). |
| `btn-sm` | Smaller button. |
| `w-100` | Width 100%. The button stretches to fill its parent. |

### Syntax

```jsx
<button className="btn btn-primary">Label</button>
<button className="btn btn-outline-primary btn-lg">Large outline</button>
```

### Example 1: Solid colors

```jsx
function SolidButtons() {
  return (
    <div className="container mt-4">
      <button className="btn btn-primary me-2">Primary</button>
      <button className="btn btn-success me-2">Success</button>
      <button className="btn btn-danger me-2">Danger</button>
      <button className="btn btn-warning me-2">Warning</button>
      <button className="btn btn-secondary">Secondary</button>
    </div>
  );
}

export default SolidButtons;
```

**Expected output:** Five buttons in a row: blue, green, red, yellow, gray. `me-2` adds a small gap to the right of each.

### Example 2: Outline buttons

```jsx
function OutlineButtons() {
  return (
    <div className="container mt-4">
      <button className="btn btn-outline-primary me-2">Outline Primary</button>
      <button className="btn btn-outline-info">Outline Info</button>
    </div>
  );
}

export default OutlineButtons;
```

**Expected output:** Two buttons with colored borders and no fill. On mouse hover they fill with their color.

### Example 3: Sizes and full width

```jsx
function ButtonSizes() {
  return (
    <div className="container mt-4">
      <button className="btn btn-primary btn-lg mb-2">Large</button>
      <br />
      <button className="btn btn-primary mb-2">Default</button>
      <br />
      <button className="btn btn-primary btn-sm mb-3">Small</button>

      <button className="btn btn-success w-100">Full width button</button>
    </div>
  );
}

export default ButtonSizes;
```

**Expected output:** Three blue buttons of decreasing size, then a green button spanning the whole container width.

### Example 4: React onClick

```jsx
import { useState } from "react";

function ClickCounter() {
  const [count, setCount] = useState(0);

  return (
    <div className="container mt-4">
      <p className="lead">Clicked {count} times</p>

      <button className="btn btn-primary me-2" onClick={() => setCount(count + 1)}>
        Increase
      </button>
      <button className="btn btn-outline-secondary me-2" onClick={() => setCount(0)}>
        Reset
      </button>
      <button
        className="btn btn-danger"
        onClick={() => setCount(count - 1)}
        disabled={count === 0}
      >
        Decrease
      </button>
    </div>
  );
}

export default ClickCounter;
```

**Expected output:** A counter. "Increase" adds 1, "Reset" returns to 0, and "Decrease" subtracts 1 but is disabled (grayed out) when the count is 0.

---

## 8. Typography

### What it is

Typography classes control the size, weight, style, case and alignment of text.

### Why it is used

You can format text without writing CSS rules, and the sizes stay consistent across the whole page.

### Important classes

| Class | Explanation |
|---|---|
| `h1` to `h6` | Style any element (for example a `<p>` or `<span>`) with the look of a heading. The `<h1>` to `<h6>` HTML tags already have this look. |
| `display-1` to `display-6` | Very large, light headings for hero sections. `display-1` is largest, `display-6` smallest. |
| `lead` | Slightly larger paragraph text for an introduction. |
| `small` | Smaller text (about 87.5% of the normal size). |
| `fw-bold` | Bold font weight. |
| `fw-normal` | Normal font weight. Removes bold. |
| `fst-italic` | Italic text. |
| `text-uppercase` | Converts text to UPPERCASE. |
| `text-lowercase` | Converts text to lowercase. |
| `text-capitalize` | Capitalizes The First Letter Of Each Word. |
| `text-center` | Centers the text horizontally. |
| `text-muted` | Gray text for less important information. In Bootstrap 5.3 `text-body-secondary` is the preferred name, and `text-muted` still works. |

Related alignment classes: `text-start` (left) and `text-end` (right).

### Syntax

```jsx
<h1 className="display-4 fw-bold text-center">Title</h1>
<p className="lead">Introduction text.</p>
```

### Example 1: Headings

```jsx
function Headings() {
  return (
    <div className="container mt-4">
      <h1>Heading 1</h1>
      <h2>Heading 2</h2>
      <h3>Heading 3</h3>
      <h4>Heading 4</h4>
      <h5>Heading 5</h5>
      <h6>Heading 6</h6>
      <p className="h2">A paragraph styled like an h2</p>
    </div>
  );
}

export default Headings;
```

**Expected output:** Six headings from largest to smallest, then a normal `<p>` tag that looks like an `h2` heading.

### Example 2: Display headings

```jsx
function DisplayHeadings() {
  return (
    <div className="container mt-4">
      <h1 className="display-1">Display 1</h1>
      <h1 className="display-2">Display 2</h1>
      <h1 className="display-3">Display 3</h1>
      <h1 className="display-4">Display 4</h1>
      <h1 className="display-5">Display 5</h1>
      <h1 className="display-6">Display 6</h1>
    </div>
  );
}

export default DisplayHeadings;
```

**Expected output:** Six very large, light-weight headings shrinking in size from top to bottom.

### Example 3: Text styles

```jsx
function TextStyles() {
  return (
    <div className="container mt-4">
      <p className="lead">This is a lead paragraph.</p>
      <p>Normal paragraph with <small>small text</small> inside.</p>
      <p className="fw-bold">fw-bold: bold text</p>
      <p className="fw-normal">fw-normal: normal weight</p>
      <p className="fst-italic">fst-italic: italic text</p>
      <p className="text-uppercase">text-uppercase: converts to capitals</p>
      <p className="text-lowercase">TEXT-LOWERCASE: CONVERTS TO SMALL LETTERS</p>
      <p className="text-capitalize">text-capitalize: first letters become capitals</p>
      <p className="text-center">text-center: centered text</p>
      <p className="text-muted">text-muted: gray, less important text</p>
    </div>
  );
}

export default TextStyles;
```

**Expected output:** Ten paragraphs, each showing its effect: bigger lead text, bold, italic, case changes, centered alignment and gray muted text.

---

## 9. Cards

### What it is

A card is a flexible box with a border and padding. It can hold an image, a header, a body, text, buttons and a footer.

### Why it is used

Cards present grouped information such as products, users, articles or statistics.

### Card structure

```
card
  ├── card-header      (optional)
  ├── card-img-top     (optional image)
  ├── card-body
  │     ├── card-title
  │     └── card-text
  └── card-footer      (optional)
```

### Important classes

| Class | Explanation |
|---|---|
| `card` | The outer box. Adds border, rounded corners and a flexible column layout. |
| `card-body` | The padded content area inside the card. |
| `card-title` | Heading inside the body. Adds correct spacing. |
| `card-text` | Paragraph text inside the body. Removes extra bottom margin from the last paragraph. |
| `card-header` | A strip at the top of the card with a slightly different background. |
| `card-footer` | A strip at the bottom of the card. |
| `card-img-top` | An image at the top of the card. Stretches to the card width and rounds the top corners. |

### Syntax

```jsx
<div className="card" style={{ width: "18rem" }}>
  <div className="card-header">Header</div>
  <div className="card-body">
    <h5 className="card-title">Title</h5>
    <p className="card-text">Text</p>
  </div>
  <div className="card-footer">Footer</div>
</div>
```

### Example 1: Basic card

```jsx
function BasicCard() {
  return (
    <div className="container mt-4">
      <div className="card" style={{ width: "18rem" }}>
        <div className="card-header">Featured</div>
        <div className="card-body">
          <h5 className="card-title">Card title</h5>
          <p className="card-text">Short text that describes this card.</p>
          <button className="btn btn-primary">Go somewhere</button>
        </div>
        <div className="card-footer text-muted">Updated 2 days ago</div>
      </div>
    </div>
  );
}

export default BasicCard;
```

**Expected output:** A card 18rem wide with a header strip, a title, text, a blue button, and a gray footer line.

### Example 2: Complete product card

```jsx
import { useState } from "react";

function ProductCard({ product }) {
  const [added, setAdded] = useState(false);

  return (
    <div className="card h-100 shadow-sm">
      <img
        src={product.image}
        className="card-img-top"
        alt={product.name}
        style={{ height: "200px", objectFit: "cover" }}
      />

      <div className="card-body">
        <h5 className="card-title">{product.name}</h5>
        <p className="card-text text-muted">{product.description}</p>
        <p className="fw-bold fs-5 text-success mb-0">${product.price}</p>
      </div>

      <div className="card-footer bg-white border-0 pb-3">
        <button
          className={`btn w-100 ${added ? "btn-success" : "btn-primary"}`}
          onClick={() => setAdded(!added)}
        >
          {added ? "Added to cart" : "Add to cart"}
        </button>
      </div>
    </div>
  );
}

function ProductList() {
  const products = [
    {
      id: 1,
      name: "Wireless Headphones",
      description: "Comfortable over-ear headphones with long battery life.",
      price: 59.99,
      image: "https://picsum.photos/seed/headphones/400/300",
    },
    {
      id: 2,
      name: "Smart Watch",
      description: "Track steps, sleep and notifications on your wrist.",
      price: 89.5,
      image: "https://picsum.photos/seed/watch/400/300",
    },
    {
      id: 3,
      name: "Portable Speaker",
      description: "Compact speaker with clear sound and water resistance.",
      price: 39.0,
      image: "https://picsum.photos/seed/speaker/400/300",
    },
  ];

  return (
    <div className="container mt-4">
      <div className="row g-4">
        {products.map((product) => (
          <div key={product.id} className="col-12 col-md-6 col-lg-4">
            <ProductCard product={product} />
          </div>
        ))}
      </div>
    </div>
  );
}

export default ProductList;
```

**Expected output:** A responsive grid of three product cards, each with an image, name, gray description, green price and a full-width button. Clicking the button toggles it between blue "Add to cart" and green "Added to cart". `h-100` makes all cards the same height, `g-4` adds gaps between columns, and `shadow-sm` adds a light shadow.

---

## 10. Forms

### What it is

Bootstrap form classes style labels, text inputs, dropdown selects, checkboxes and input groups.

### Why it is used

Browser default form controls look different in each browser. Bootstrap makes them consistent, full width, and easy to use on touch screens.

### Important classes

| Class | Explanation |
|---|---|
| `form-label` | Styles a `<label>` and adds space below it. |
| `form-control` | Styles `<input>`, `<textarea>` and similar fields: full width, padding, border, rounded corners and a blue focus glow. |
| `form-select` | Styles a `<select>` dropdown. |
| `form-check` | Wrapper `<div>` for a checkbox or radio button and its label. |
| `form-check-input` | The checkbox or radio `<input>` itself. |
| `form-check-label` | The label text beside a checkbox or radio. |
| `input-group` | Wrapper that joins an input with text, icons or buttons on the same line. |
| `input-group-text` | The attached text or icon box inside an input group. |
| `mb-3` | Spacing utility commonly used on each form row to separate fields. |

### Syntax

```jsx
<div className="mb-3">
  <label htmlFor="email" className="form-label">Email</label>
  <input type="email" className="form-control" id="email" />
</div>
```

In React the label attribute is `htmlFor`, and it must match the `id` of the input.

### Example 1: Text input, select and checkbox

```jsx
function BasicForm() {
  return (
    <div className="container mt-4" style={{ maxWidth: "480px" }}>
      <div className="mb-3">
        <label htmlFor="fullName" className="form-label">Full name</label>
        <input type="text" className="form-control" id="fullName" placeholder="Jane Doe" />
      </div>

      <div className="mb-3">
        <label htmlFor="country" className="form-label">Country</label>
        <select className="form-select" id="country" defaultValue="">
          <option value="" disabled>Choose a country</option>
          <option value="in">India</option>
          <option value="us">United States</option>
          <option value="uk">United Kingdom</option>
        </select>
      </div>

      <div className="form-check mb-3">
        <input className="form-check-input" type="checkbox" id="agree" />
        <label className="form-check-label" htmlFor="agree">
          I agree to the terms
        </label>
      </div>

      <button className="btn btn-primary">Submit</button>
    </div>
  );
}

export default BasicForm;
```

**Expected output:** A form with a full-width text box, a dropdown, a checkbox with a label, and a blue Submit button.

### Example 2: Input group

```jsx
function InputGroupDemo() {
  return (
    <div className="container mt-4" style={{ maxWidth: "480px" }}>
      <div className="input-group mb-3">
        <span className="input-group-text">@</span>
        <input type="text" className="form-control" placeholder="Username" />
      </div>

      <div className="input-group mb-3">
        <span className="input-group-text">$</span>
        <input type="number" className="form-control" placeholder="Amount" />
        <span className="input-group-text">.00</span>
      </div>

      <div className="input-group">
        <input type="text" className="form-control" placeholder="Search..." />
        <button className="btn btn-outline-secondary" type="button">Go</button>
      </div>
    </div>
  );
}

export default InputGroupDemo;
```

**Expected output:** Three joined inputs: one with a "@" box on the left, one with "$" on the left and ".00" on the right, and one search box with a "Go" button on the right.

### Example 3: Controlled inputs with useState

A controlled input stores its value in React state. The input shows `value={state}` and updates the state in `onChange`.

```jsx
import { useState } from "react";

function ControlledForm() {
  const [formData, setFormData] = useState({
    name: "",
    email: "",
    course: "",
    newsletter: false,
  });
  const [submitted, setSubmitted] = useState(null);

  const handleChange = (event) => {
    const { name, value, type, checked } = event.target;
    setFormData({
      ...formData,
      [name]: type === "checkbox" ? checked : value,
    });
  };

  const handleSubmit = (event) => {
    event.preventDefault(); // stop the page from reloading
    setSubmitted(formData);
  };

  return (
    <div className="container mt-4" style={{ maxWidth: "520px" }}>
      <form onSubmit={handleSubmit}>
        <div className="mb-3">
          <label htmlFor="name" className="form-label">Name</label>
          <input
            type="text"
            className="form-control"
            id="name"
            name="name"
            value={formData.name}
            onChange={handleChange}
            required
          />
        </div>

        <div className="mb-3">
          <label htmlFor="email" className="form-label">Email</label>
          <input
            type="email"
            className="form-control"
            id="email"
            name="email"
            value={formData.email}
            onChange={handleChange}
            required
          />
        </div>

        <div className="mb-3">
          <label htmlFor="course" className="form-label">Course</label>
          <select
            className="form-select"
            id="course"
            name="course"
            value={formData.course}
            onChange={handleChange}
            required
          >
            <option value="">Select a course</option>
            <option value="React">React</option>
            <option value="Node">Node.js</option>
            <option value="Python">Python</option>
          </select>
        </div>

        <div className="form-check mb-3">
          <input
            className="form-check-input"
            type="checkbox"
            id="newsletter"
            name="newsletter"
            checked={formData.newsletter}
            onChange={handleChange}
          />
          <label className="form-check-label" htmlFor="newsletter">
            Send me the newsletter
          </label>
        </div>

        <button type="submit" className="btn btn-primary w-100">Register</button>
      </form>

      {submitted && (
        <div className="alert alert-success mt-3">
          Registered {submitted.name} ({submitted.email}) for {submitted.course}.
          Newsletter: {submitted.newsletter ? "Yes" : "No"}.
        </div>
      )}
    </div>
  );
}

export default ControlledForm;
```

**Expected output:** A form with name, email, course and newsletter fields. Typing updates React state on every keystroke. Pressing Register shows a green alert summarizing the submitted values.

---

## 11. Tables

### What it is

Table classes style the HTML `<table>` element with spacing, borders, row colors and hover effects.

### Why it is used

A plain HTML table looks cramped and has no borders. Bootstrap tables are readable and can scroll on small screens.

### Important classes

| Class | Explanation |
|---|---|
| `table` | Required base class. Adds padding and horizontal lines between rows. |
| `table-striped` | Alternates row background colors (zebra stripes). |
| `table-bordered` | Adds borders on all sides of every cell. |
| `table-hover` | Highlights a row when the mouse is over it. |
| `table-sm` | Reduces cell padding to make the table compact. |
| `table-dark` | Dark background with light text. |
| `table-responsive` | Placed on a wrapper `<div>`. Adds a horizontal scroll bar on small screens when the table is too wide. |

### Syntax

```jsx
<div className="table-responsive">
  <table className="table table-striped table-hover">
    <thead>...</thead>
    <tbody>...</tbody>
  </table>
</div>
```

### Example: Student records table

```jsx
const students = [
  { id: 1, name: "Aarav Kumar", course: "React", marks: 88 },
  { id: 2, name: "Meera Nair", course: "Node.js", marks: 92 },
  { id: 3, name: "Rohan Das", course: "Python", marks: 75 },
  { id: 4, name: "Sana Khan", course: "React", marks: 81 },
];

function StudentTable() {
  return (
    <div className="container mt-4">
      <h3 className="mb-3">Student records</h3>

      <div className="table-responsive">
        <table className="table table-striped table-bordered table-hover table-sm">
          <thead className="table-dark">
            <tr>
              <th scope="col">ID</th>
              <th scope="col">Name</th>
              <th scope="col">Course</th>
              <th scope="col">Marks</th>
            </tr>
          </thead>
          <tbody>
            {students.map((student) => (
              <tr key={student.id}>
                <th scope="row">{student.id}</th>
                <td>{student.name}</td>
                <td>{student.course}</td>
                <td>{student.marks}</td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>
    </div>
  );
}

export default StudentTable;
```

**Expected output:** A compact striped table with borders and a dark header row. Rows highlight on hover. On narrow screens it scrolls sideways instead of overflowing the page.

To make the whole table dark, use `className="table table-dark table-striped"` on the `<table>` tag. In the example above, `table-dark` on `<thead>` darkens only the header.

---

## 12. Navbar

### What it is

A navbar is a navigation bar at the top of a page. It holds a brand name or logo and navigation links. On small screens it collapses into a toggle button (a "hamburger" menu).

### Why it is used

Every multi-page or multi-section site needs navigation. The Bootstrap navbar handles the layout and the mobile collapse behavior for you.

### Important classes

| Class | Explanation |
|---|---|
| `navbar` | Base class on the `<nav>` element. Sets up flex layout and padding. |
| `navbar-expand-lg` | The navbar shows all links horizontally from the large breakpoint (992px) upward. Below that, links collapse behind the toggle button. Other options: `navbar-expand-sm`, `-md`, `-xl`. |
| `navbar-dark` | For dark backgrounds. Makes text and the toggler icon light colored. Use it with `bg-dark` or `bg-primary`. In 5.3 the preferred form is `data-bs-theme="dark"` on the navbar, and `navbar-dark` still works. |
| `navbar-light` | For light backgrounds. Makes text dark. Use it with `bg-light`. |
| `navbar-brand` | Styles the site name or logo. |
| `navbar-nav` | The `<ul>` that holds the links. Lays items out in a row (or column when collapsed). |
| `nav-item` | A `<li>` inside `navbar-nav`. |
| `nav-link` | The clickable link inside a nav item. |
| `active` | Added to a `nav-link` to highlight the current page. |
| `navbar-toggler` | The button shown on small screens to open and close the menu. |
| `navbar-toggler-icon` | The hamburger icon inside the toggler. |
| `navbar-collapse` | The wrapper that collapses on small screens. Holds the nav links. |
| `collapse` | Hides the element until it is toggled open. Used together with `navbar-collapse`. |
| `ms-auto` | Pushes the nav list to the right side of the bar. |

### Collapse attributes

| Attribute (JSX) | Explanation |
|---|---|
| `data-bs-toggle="collapse"` | Tells Bootstrap JavaScript this button opens and closes something. |
| `data-bs-target="#navbarContent"` | The CSS selector of the element to toggle. Must match the `id` of the collapse area. |
| `aria-controls`, `aria-expanded`, `aria-label` | Accessibility attributes for screen readers. |

The collapse button needs the Bootstrap JavaScript bundle imported in `main.jsx` (see section 2).

### Syntax

```jsx
<nav className="navbar navbar-expand-lg navbar-dark bg-dark">
  <div className="container">
    <a className="navbar-brand" href="#">Brand</a>
    <button className="navbar-toggler" type="button"
      data-bs-toggle="collapse" data-bs-target="#navbarContent">
      <span className="navbar-toggler-icon"></span>
    </button>
    <div className="collapse navbar-collapse" id="navbarContent">
      <ul className="navbar-nav ms-auto">
        <li className="nav-item"><a className="nav-link" href="#">Home</a></li>
      </ul>
    </div>
  </div>
</nav>
```

### Example: Responsive navigation

```jsx
import { useState } from "react";

function ResponsiveNavbar() {
  const [activePage, setActivePage] = useState("Home");
  const pages = ["Home", "About", "Services", "Contact"];

  return (
    <nav className="navbar navbar-expand-lg navbar-dark bg-dark">
      <div className="container">
        <a className="navbar-brand fw-bold" href="#">
          MySite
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
          <ul className="navbar-nav ms-auto mb-2 mb-lg-0">
            {pages.map((page) => (
              <li className="nav-item" key={page}>
                <a
                  className={`nav-link ${activePage === page ? "active" : ""}`}
                  href="#"
                  onClick={(e) => {
                    e.preventDefault();
                    setActivePage(page);
                  }}
                >
                  {page}
                </a>
              </li>
            ))}
          </ul>
        </div>
      </div>
    </nav>
  );
}

export default ResponsiveNavbar;
```

**Expected output:**
- Wide screen (992px+): a dark bar with "MySite" on the left and four links on the right. The clicked link looks brighter (active).
- Narrow screen: only "MySite" and a hamburger button appear. Clicking the button slides the links down in a vertical list.

For a light navbar, use `className="navbar navbar-expand-lg navbar-light bg-light"`.

---

## 13. Flexbox Utilities

### What it is

Flexbox utilities apply CSS flexbox to an element with short class names, so you can align and distribute child elements in a row or column.

### Why it is used

Flexbox is the standard way to center content, build toolbars, and space items evenly, without writing CSS.

### Important classes

| Class | Explanation |
|---|---|
| `d-flex` | Turns the element into a flex container. Its direct children become flex items, placed in a row by default. |
| `flex-row` | Places items in a horizontal row (left to right). This is the default direction. |
| `flex-column` | Places items in a vertical column (top to bottom). |
| `flex-wrap` | Allows items to move to the next line when there is not enough room. |
| `justify-content-start` | Packs items at the start of the main axis (left in a row). |
| `justify-content-center` | Centers items along the main axis. |
| `justify-content-between` | Spreads items out. The first is at the start, the last is at the end, with equal space between. |
| `justify-content-end` | Packs items at the end of the main axis (right in a row). |
| `align-items-start` | Aligns items to the top of the cross axis (in a row). |
| `align-items-center` | Centers items on the cross axis (vertical centering in a row). |
| `align-items-end` | Aligns items to the bottom of the cross axis (in a row). |
| `ms-auto` | Auto left margin on one item. Pushes that item (and all after it) to the far right. |

Main axis is the direction of the flex layout (horizontal in a row). Cross axis is perpendicular to it.

### Syntax

```jsx
<div className="d-flex justify-content-between align-items-center">
  <span>Left</span>
  <span>Right</span>
</div>
```

### Example 1: Row, column and wrap

```jsx
function FlexDirection() {
  const box = "bg-primary text-white p-2 m-1";

  return (
    <div className="container mt-4">
      <p className="fw-bold">flex-row</p>
      <div className="d-flex flex-row bg-light border">
        <div className={box}>1</div>
        <div className={box}>2</div>
        <div className={box}>3</div>
      </div>

      <p className="fw-bold mt-3">flex-column</p>
      <div className="d-flex flex-column bg-light border">
        <div className={box}>1</div>
        <div className={box}>2</div>
        <div className={box}>3</div>
      </div>

      <p className="fw-bold mt-3">flex-wrap (narrow container)</p>
      <div className="d-flex flex-wrap bg-light border" style={{ width: "200px" }}>
        <div className={box}>Item 1</div>
        <div className={box}>Item 2</div>
        <div className={box}>Item 3</div>
        <div className={box}>Item 4</div>
      </div>
    </div>
  );
}

export default FlexDirection;
```

**Expected output:** The first group shows three boxes side by side. The second shows them stacked. The third shows boxes wrapping onto a second line inside a narrow container.

### Example 2: Justify content

```jsx
function JustifyDemo() {
  const options = [
    "justify-content-start",
    "justify-content-center",
    "justify-content-between",
    "justify-content-end",
  ];

  return (
    <div className="container mt-4">
      {options.map((opt) => (
        <div key={opt} className="mb-3">
          <small className="text-muted">{opt}</small>
          <div className={`d-flex ${opt} bg-light border p-2`}>
            <span className="badge bg-primary">A</span>
            <span className="badge bg-success">B</span>
            <span className="badge bg-danger">C</span>
          </div>
        </div>
      ))}
    </div>
  );
}

export default JustifyDemo;
```

**Expected output:** Four rows with the same three badges: at the left, centered, spread across the full width, and at the right.

### Example 3: Align items

```jsx
function AlignDemo() {
  const options = ["align-items-start", "align-items-center", "align-items-end"];

  return (
    <div className="container mt-4">
      {options.map((opt) => (
        <div key={opt} className="mb-3">
          <small className="text-muted">{opt}</small>
          <div className={`d-flex ${opt} bg-light border`} style={{ height: "100px" }}>
            <div className="bg-warning p-2 m-1">Short</div>
            <div className="bg-info p-3 m-1">Taller box</div>
          </div>
        </div>
      ))}
    </div>
  );
}

export default AlignDemo;
```

**Expected output:** Three 100px-tall containers. The boxes sit at the top, vertical center, and bottom respectively.

### Example 4: Header bar with ms-auto

```jsx
function HeaderBar() {
  return (
    <div className="container mt-4">
      <div className="d-flex align-items-center bg-dark text-white p-3 rounded">
        <h5 className="mb-0">Dashboard</h5>
        <button className="btn btn-outline-light btn-sm ms-auto me-2">Settings</button>
        <button className="btn btn-danger btn-sm">Logout</button>
      </div>
    </div>
  );
}

export default HeaderBar;
```

**Expected output:** A dark bar with "Dashboard" on the left. "Settings" and "Logout" buttons are pushed to the right edge by `ms-auto`, and all items are vertically centered.

### Example 5: Centering content on the page

```jsx
function CenteredBox() {
  return (
    <div
      className="d-flex justify-content-center align-items-center bg-light"
      style={{ height: "100vh" }}
    >
      <div className="card p-4 shadow">
        <h4 className="mb-0">Perfectly centered</h4>
      </div>
    </div>
  );
}

export default CenteredBox;
```

**Expected output:** A card centered both horizontally and vertically in the browser window.

---

## 14. Display Utilities

### What it is

Display utilities change the CSS `display` property of an element: whether it is hidden, a block, inline, flex or grid.

### Why it is used

They show or hide elements at certain screen sizes, and switch layout types without CSS.

### Important classes

| Class | CSS applied | Explanation |
|---|---|---|
| `d-none` | `display: none` | Hides the element completely. It takes no space. |
| `d-block` | `display: block` | The element takes the full width and starts on a new line. |
| `d-inline` | `display: inline` | The element flows with text. Width and height settings do not apply. |
| `d-flex` | `display: flex` | Flex container (see section 13). |
| `d-grid` | `display: grid` | Grid container. Often used with `gap-2` to stack full-width buttons with equal spacing. |

### Responsive display classes

Format: `d-{breakpoint}-{value}`. The rule applies from that breakpoint upward.

| Class | Result |
|---|---|
| `d-none d-md-block` | Hidden on phones, visible from 768px upward. |
| `d-block d-md-none` | Visible on phones, hidden from 768px upward. |
| `d-none d-lg-flex` | Hidden below 992px, a flex container from 992px upward. |
| `d-none d-sm-inline` | Hidden below 576px, inline from 576px upward. |

### Syntax

```jsx
<div className="d-none d-md-block">Visible only on tablets and larger</div>
```

### Example 1: Basic display values

```jsx
function DisplayBasics() {
  return (
    <div className="container mt-4">
      <span className="d-block bg-primary text-white p-2 mb-2">
        span with d-block (full width)
      </span>

      <div className="d-inline bg-success text-white p-2">div with d-inline</div>
      <div className="d-inline bg-danger text-white p-2 ms-2">Another d-inline div</div>

      <div className="d-none">This text is never shown.</div>

      <div className="d-flex gap-2 mt-3">
        <div className="bg-info p-2">Flex 1</div>
        <div className="bg-info p-2">Flex 2</div>
      </div>

      <div className="d-grid gap-2 mt-3">
        <button className="btn btn-primary">Grid button 1</button>
        <button className="btn btn-secondary">Grid button 2</button>
      </div>
    </div>
  );
}

export default DisplayBasics;
```

**Expected output:** A full-width blue bar, two inline boxes on one line, nothing for the hidden div, two flex boxes side by side, and two full-width buttons stacked with a gap.

### Example 2: Responsive show and hide

```jsx
function ResponsiveDisplay() {
  return (
    <div className="container mt-4">
      <div className="alert alert-primary d-block d-md-none">
        You are on a small screen (under 768px).
      </div>
      <div className="alert alert-success d-none d-md-block d-lg-none">
        You are on a medium screen (768px to 991px).
      </div>
      <div className="alert alert-warning d-none d-lg-block">
        You are on a large screen (992px and wider).
      </div>
    </div>
  );
}

export default ResponsiveDisplay;
```

**Expected output:** Only one alert is visible at a time, depending on the window width. Resize the browser to see it change.

---

## 15. Borders, Rounded Corners and Shadows

### What it is

These utilities add or remove borders, round the corners of elements, and add shadows for depth.

### Why it is used

They separate sections visually and make elements look polished (cards, avatars, badges, buttons).

### Border classes

| Class | Explanation |
|---|---|
| `border` | Adds a 1px light gray border on all sides. |
| `border-0` | Removes the border. |
| `border-primary` | Sets the border color to blue. Other colors: `border-success`, `border-danger`, `border-warning`, `border-info`, `border-dark`. Use together with `border`. |
| `border-2` | Sets the border width to 2px. Widths run from `border-1` (1px) to `border-5` (5px). |

Side-specific borders also exist: `border-top`, `border-bottom`, `border-start`, `border-end`.

### Rounded corner classes

| Class | Explanation |
|---|---|
| `rounded` | Slightly rounded corners (0.375rem). |
| `rounded-0` | Square corners. Removes rounding. |
| `rounded-3` | Medium rounding (0.5rem). Sizes run from `rounded-1` (small) to `rounded-5` (large). |
| `rounded-circle` | A full circle. Works best on an element with equal width and height. |
| `rounded-pill` | Fully rounded ends, like a capsule. Works well for badges and tags. |

### Shadow classes

| Class | Explanation |
|---|---|
| `shadow-none` | Removes the shadow. |
| `shadow-sm` | A small, subtle shadow. |
| `shadow` | A medium shadow. |
| `shadow-lg` | A large, strong shadow. |

### Syntax

```jsx
<div className="border border-primary border-2 rounded-3 shadow p-3">Content</div>
```

### Example 1: Borders

```jsx
function BorderDemo() {
  return (
    <div className="container mt-4">
      <div className="border p-3 mb-3">border</div>
      <div className="border border-0 p-3 mb-3 bg-light">border-0 (no border)</div>
      <div className="border border-primary p-3 mb-3">border border-primary</div>
      <div className="border border-danger border-2 p-3 mb-3">border-danger border-2</div>
      <div className="border border-success border-5 p-3">border-success border-5</div>
    </div>
  );
}

export default BorderDemo;
```

**Expected output:** Five boxes with different border colors and thicknesses. The second has no border.

### Example 2: Rounded corners

```jsx
function RoundedDemo() {
  return (
    <div className="container mt-4 d-flex flex-wrap gap-3 align-items-center">
      <div className="bg-primary text-white p-3 rounded">rounded</div>
      <div className="bg-primary text-white p-3 rounded-0">rounded-0</div>
      <div className="bg-primary text-white p-3 rounded-3">rounded-3</div>
      <div
        className="bg-primary text-white rounded-circle d-flex justify-content-center align-items-center"
        style={{ width: "80px", height: "80px" }}
      >
        circle
      </div>
      <div className="bg-primary text-white px-4 py-2 rounded-pill">rounded-pill</div>
    </div>
  );
}

export default RoundedDemo;
```

**Expected output:** Five blue shapes: slightly rounded, square, more rounded, a perfect circle, and a capsule.

### Example 3: Shadows

```jsx
function ShadowDemo() {
  return (
    <div className="container mt-4">
      <div className="row g-4">
        <div className="col-6 col-md-3">
          <div className="p-4 bg-white shadow-none border text-center">shadow-none</div>
        </div>
        <div className="col-6 col-md-3">
          <div className="p-4 bg-white shadow-sm text-center">shadow-sm</div>
        </div>
        <div className="col-6 col-md-3">
          <div className="p-4 bg-white shadow text-center">shadow</div>
        </div>
        <div className="col-6 col-md-3">
          <div className="p-4 bg-white shadow-lg text-center">shadow-lg</div>
        </div>
      </div>
    </div>
  );
}

export default ShadowDemo;
```

**Expected output:** Four white boxes with increasing shadow depth. The first has a border instead of a shadow.

---

## 16. Alerts and Badges

### What it is

- An **alert** is a colored message box that gives feedback to the user.
- A **badge** is a small label used for counts, status or tags.

### Why it is used

Alerts report results such as "Saved successfully" or "Something went wrong". Badges show short information such as "New", "3 messages" or a status.

### Alert classes

| Class | Explanation |
|---|---|
| `alert` | Required base class. Adds padding, border and rounded corners. |
| `alert-success` | Green. Operation succeeded. |
| `alert-danger` | Red. Error or failure. |
| `alert-warning` | Yellow. Warning. |
| `alert-dismissible` | Makes room for a close button on the right side. |
| `btn-close` | The close (X) button. |

Alerts should include `role="alert"` so screen readers announce them.

### Badge classes

| Class | Explanation |
|---|---|
| `badge` | Required base class. Makes small, bold text with padding and rounded corners. |
| `bg-primary` | Blue badge background. |
| `bg-success` | Green badge background. |
| `bg-danger` | Red badge background. |
| `rounded-pill` | Optional. Fully rounded badge. |

### Syntax

```jsx
<div className="alert alert-success" role="alert">Saved!</div>
<span className="badge bg-primary">New</span>
```

### Example 1: Alerts

```jsx
function AlertsDemo() {
  return (
    <div className="container mt-4">
      <div className="alert alert-success" role="alert">
        Success: your profile was saved.
      </div>
      <div className="alert alert-danger" role="alert">
        Error: the password is incorrect.
      </div>
      <div className="alert alert-warning" role="alert">
        Warning: your session will expire soon.
      </div>
    </div>
  );
}

export default AlertsDemo;
```

**Expected output:** Three alert boxes: green, red and yellow, each with a message.

### Example 2: Dismissible alert controlled by React

Use React state to close an alert. This avoids relying on Bootstrap JavaScript to remove elements that React owns.

```jsx
import { useState } from "react";

function DismissibleAlert() {
  const [visible, setVisible] = useState(true);

  return (
    <div className="container mt-4">
      {visible ? (
        <div className="alert alert-warning alert-dismissible" role="alert">
          Your trial ends in 3 days.
          <button
            type="button"
            className="btn-close"
            aria-label="Close"
            onClick={() => setVisible(false)}
          ></button>
        </div>
      ) : (
        <button className="btn btn-outline-primary" onClick={() => setVisible(true)}>
          Show alert again
        </button>
      )}
    </div>
  );
}

export default DismissibleAlert;
```

**Expected output:** A yellow alert with an X button. Clicking X removes the alert and shows a button that brings it back.

### Example 3: Badges

```jsx
function BadgesDemo() {
  return (
    <div className="container mt-4">
      <h5>
        Inbox <span className="badge bg-danger rounded-pill">5</span>
      </h5>

      <span className="badge bg-primary me-2">Primary</span>
      <span className="badge bg-success me-2">Active</span>
      <span className="badge bg-danger me-2">Inactive</span>

      <button className="btn btn-primary mt-3">
        Messages <span className="badge bg-light text-dark">3</span>
      </button>
    </div>
  );
}

export default BadgesDemo;
```

**Expected output:** A heading with a red round "5" badge, three colored labels, and a blue button with a small white badge showing "3".

---

## 17. Modal and Dropdown

### What it is

- A **modal** is a dialog box that appears over the page and blocks interaction with the page behind it until it is closed.
- A **dropdown** is a button that opens a small menu of links or actions.

### Why they are used

Modals confirm actions (for example, "Delete this record?") or collect short input. Dropdowns save space by hiding a list of options until needed.

### Bootstrap JavaScript bundle

Modals and dropdowns need Bootstrap JavaScript. It is imported once in `main.jsx`:

```jsx
import "bootstrap/dist/js/bootstrap.bundle.min.js";
```

The bundle includes Popper, which positions dropdown menus. Without this import, the modal and dropdown will not open.

### Modal classes and attributes

| Name | Explanation |
|---|---|
| `modal` | The outer overlay element. Hidden until opened. |
| `fade` | Adds a fade-in and fade-out animation. |
| `modal-dialog` | Positions and sizes the dialog box. Add `modal-dialog-centered` to center it vertically. |
| `modal-content` | The white box with border and rounded corners. |
| `modal-header` | Top area with the title and close button. |
| `modal-title` | The title text. |
| `modal-body` | The main content area. |
| `modal-footer` | Bottom area for action buttons. |
| `btn-close` | The X button in the header. |
| `tabIndex="-1"` | JSX form of `tabindex="-1"`. Lets Bootstrap manage keyboard focus. |
| `data-bs-toggle="modal"` | On a button: opens a modal. |
| `data-bs-target="#myModal"` | On a button: the `id` of the modal to open. |
| `data-bs-dismiss="modal"` | On a button: closes the modal it is inside. |

### Example 1: Modal with data attributes (open and close)

```jsx
function SimpleModal() {
  return (
    <div className="container mt-4">
      {/* Button that opens the modal */}
      <button
        type="button"
        className="btn btn-primary"
        data-bs-toggle="modal"
        data-bs-target="#exampleModal"
      >
        Open modal
      </button>

      {/* The modal */}
      <div
        className="modal fade"
        id="exampleModal"
        tabIndex="-1"
        aria-labelledby="exampleModalLabel"
        aria-hidden="true"
      >
        <div className="modal-dialog modal-dialog-centered">
          <div className="modal-content">
            <div className="modal-header">
              <h5 className="modal-title" id="exampleModalLabel">Modal title</h5>
              <button
                type="button"
                className="btn-close"
                data-bs-dismiss="modal"
                aria-label="Close"
              ></button>
            </div>

            <div className="modal-body">This is the modal content.</div>

            <div className="modal-footer">
              <button type="button" className="btn btn-secondary" data-bs-dismiss="modal">
                Close
              </button>
              <button type="button" className="btn btn-primary">Save changes</button>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
}

export default SimpleModal;
```

**Expected output:** Clicking "Open modal" darkens the page and shows a centered white dialog with a title, text and two buttons. The X button, the "Close" button, the Esc key, or a click on the dark area closes it.

### Example 2: Open and close the modal from React code

When you need to open a modal from a function (for example after a form submit), use the Bootstrap `Modal` class with a React `ref`.

```jsx
import { useRef } from "react";
import { Modal } from "bootstrap";

function ModalFromCode() {
  const modalRef = useRef(null);

  const openModal = () => {
    Modal.getOrCreateInstance(modalRef.current).show();
  };

  const closeModal = () => {
    Modal.getOrCreateInstance(modalRef.current).hide();
  };

  return (
    <div className="container mt-4">
      <button className="btn btn-danger" onClick={openModal}>
        Delete item
      </button>

      <div className="modal fade" tabIndex="-1" ref={modalRef}>
        <div className="modal-dialog modal-dialog-centered">
          <div className="modal-content">
            <div className="modal-header">
              <h5 className="modal-title">Confirm delete</h5>
              <button type="button" className="btn-close" onClick={closeModal}></button>
            </div>
            <div className="modal-body">Are you sure you want to delete this item?</div>
            <div className="modal-footer">
              <button className="btn btn-secondary" onClick={closeModal}>Cancel</button>
              <button
                className="btn btn-danger"
                onClick={() => {
                  console.log("Item deleted");
                  closeModal();
                }}
              >
                Delete
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
}

export default ModalFromCode;
```

**Expected output:** The red "Delete item" button opens the confirmation dialog through JavaScript. Both "Cancel" and "Delete" close it, and "Delete" also logs a message to the browser console.

### Dropdown classes and attributes

| Name | Explanation |
|---|---|
| `dropdown` | Wrapper `<div>` that positions the menu below the button. |
| `dropdown-toggle` | Adds a small arrow to the button. |
| `dropdown-menu` | The hidden list of items. Shown when the button is clicked. |
| `dropdown-item` | One link or button inside the menu. |
| `dropdown-divider` | A horizontal line between groups of items (use on an `<hr>` inside a `<li>`). |
| `dropdown-menu-end` | Aligns the menu to the right edge of the button. |
| `data-bs-toggle="dropdown"` | On the button: opens and closes the menu. |

### Example 3: Dropdown

```jsx
function DropdownDemo() {
  return (
    <div className="container mt-4">
      <div className="dropdown">
        <button
          className="btn btn-secondary dropdown-toggle"
          type="button"
          data-bs-toggle="dropdown"
          aria-expanded="false"
        >
          Actions
        </button>

        <ul className="dropdown-menu">
          <li><a className="dropdown-item" href="#">View profile</a></li>
          <li><a className="dropdown-item" href="#">Edit profile</a></li>
          <li><hr className="dropdown-divider" /></li>
          <li><button className="dropdown-item text-danger" type="button">Log out</button></li>
        </ul>
      </div>
    </div>
  );
}

export default DropdownDemo;
```

**Expected output:** A gray "Actions" button with a down arrow. Clicking it opens a menu with three items and a divider line above "Log out". Clicking outside closes the menu.

### Example 4: Dropdown with React state

```jsx
import { useState } from "react";

function SelectDropdown() {
  const [language, setLanguage] = useState("Choose language");
  const languages = ["JavaScript", "Python", "Java", "C#"];

  return (
    <div className="container mt-4">
      <div className="dropdown">
        <button
          className="btn btn-outline-primary dropdown-toggle"
          type="button"
          data-bs-toggle="dropdown"
          aria-expanded="false"
        >
          {language}
        </button>
        <ul className="dropdown-menu">
          {languages.map((lang) => (
            <li key={lang}>
              <button
                className="dropdown-item"
                type="button"
                onClick={() => setLanguage(lang)}
              >
                {lang}
              </button>
            </li>
          ))}
        </ul>
      </div>
    </div>
  );
}

export default SelectDropdown;
```

**Expected output:** The button text changes to the language you pick from the menu.

---

## 18. React and Bootstrap Differences

### What it is

Bootstrap documentation shows plain HTML. React uses JSX, which looks like HTML but follows JavaScript rules. Some HTML attribute names change, and Bootstrap JavaScript must be used carefully because React controls the page content.

### HTML to JSX comparison

| HTML (Bootstrap docs) | React JSX | Reason |
|---|---|---|
| `class="btn btn-primary"` | `className="btn btn-primary"` | `class` is a reserved word in JavaScript. |
| `<label for="email">` | `<label htmlFor="email">` | `for` is a reserved word in JavaScript. |
| `onclick="save()"` | `onClick={save}` | JSX uses camelCase event names and a function, not a string. |
| `onchange="update()"` | `onChange={update}` | Same rule. |
| `tabindex="-1"` | `tabIndex="-1"` | JSX attributes use camelCase. |
| `style="margin-top: 10px"` | `style={{ marginTop: "10px" }}` | `style` takes a JavaScript object with camelCase keys. |
| `<input>` | `<input />` | JSX requires every tag to be closed. |
| `<br>` | `<br />` | Same rule. |
| `data-bs-toggle="modal"` | `data-bs-toggle="modal"` | `data-*` and `aria-*` attributes stay unchanged. |
| `readonly`, `maxlength` | `readOnly`, `maxLength` | camelCase. |
| `checked` (uncontrolled) | `defaultChecked` or `checked` + `onChange` | React manages form values. |

### class vs className

```jsx
// HTML
<div class="alert alert-info">Hello</div>

// React JSX
<div className="alert alert-info">Hello</div>
```

For dynamic classes, use a template literal:

```jsx
<button className={`btn ${isActive ? "btn-success" : "btn-secondary"}`}>Toggle</button>
```

### for vs htmlFor

```jsx
<label htmlFor="username" className="form-label">Username</label>
<input id="username" className="form-control" />
```

### onclick vs onClick

```jsx
// Pass a function, do not call it
<button className="btn btn-primary" onClick={handleSave}>Save</button>

// Wrong: runs immediately on every render
<button onClick={handleSave()}>Save</button>

// With arguments, wrap in an arrow function
<button onClick={() => handleDelete(student.id)}>Delete</button>
```

### onchange vs onChange

In React, `onChange` fires on every keystroke, and the input value should be held in state:

```jsx
const [name, setName] = useState("");

<input
  className="form-control"
  value={name}
  onChange={(e) => setName(e.target.value)}
/>
```

### tabIndex

```jsx
<div className="modal fade" id="myModal" tabIndex="-1">...</div>
```

`tabIndex="-1"` removes the element from the normal Tab key order but allows it to receive focus from code. Bootstrap modals need this so that focus handling works.

### React state and Bootstrap JavaScript interaction

React keeps its own copy of the page (the virtual DOM) and updates the real page when state changes. Bootstrap JavaScript changes the real page directly (adds and removes classes such as `show`). Problems appear when both change the same element.

| Situation | Recommendation |
|---|---|
| Modal, dropdown and collapse that only need to open and close | Use `data-bs-toggle` and `data-bs-target` attributes. Bootstrap handles them. |
| Open a modal from a function (after saving, after a click on a table row) | Use `Modal.getOrCreateInstance(ref.current).show()` with a `useRef`. |
| Show or hide something based on state (alerts, messages) | Use React conditional rendering: `{visible && <div className="alert ...">...</div>}`. Do not use Bootstrap's `data-bs-dismiss="alert"` on React-rendered alerts. |
| Change a class based on state | Use ``className={`btn ${state ? "a" : "b"}`}``. Do not add or remove classes manually. |
| Pass the clicked item to a modal | Store the item in state, then show the modal. |
| Clean up | If you create a Bootstrap instance in `useEffect`, call `instance.dispose()` in the cleanup function. |

Example of a modal whose content depends on React state:

```jsx
import { useRef, useState } from "react";
import { Modal } from "bootstrap";

function UserList() {
  const modalRef = useRef(null);
  const [selected, setSelected] = useState(null);
  const users = ["Asha", "Ben", "Chitra"];

  const showUser = (name) => {
    setSelected(name);
    Modal.getOrCreateInstance(modalRef.current).show();
  };

  return (
    <div className="container mt-4">
      <ul className="list-group">
        {users.map((u) => (
          <li key={u} className="list-group-item d-flex justify-content-between align-items-center">
            {u}
            <button className="btn btn-sm btn-primary" onClick={() => showUser(u)}>
              Details
            </button>
          </li>
        ))}
      </ul>

      <div className="modal fade" tabIndex="-1" ref={modalRef}>
        <div className="modal-dialog modal-dialog-centered">
          <div className="modal-content">
            <div className="modal-header">
              <h5 className="modal-title">User details</h5>
              <button className="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
            </div>
            <div className="modal-body">Selected user: <strong>{selected}</strong></div>
          </div>
        </div>
      </div>
    </div>
  );
}

export default UserList;
```

**Expected output:** Each row has a "Details" button. Clicking it opens a modal showing the selected name.

### Alternative: React-Bootstrap

The separate package `react-bootstrap` (https://react-bootstrap.netlify.app/) provides Bootstrap components as React components (`<Button>`, `<Modal>`, `<Navbar>`). It removes the need to manage Bootstrap JavaScript yourself. This cheat sheet uses plain Bootstrap classes, which work in every React project.

---

## 19. Complete React Student Management Dashboard

### What it is

A complete small application that combines the Bootstrap features from this document: responsive navbar, dashboard heading, statistic cards, a form to add and edit students, a records table with Edit and Delete buttons, alerts, a delete confirmation modal, a responsive grid, and spacing, color and shadow utilities.

### Prerequisites

Complete section 2 first (Vite project with `bootstrap` installed and both Bootstrap imports in `main.jsx`).

### File structure

```
src/
├── main.jsx
├── App.jsx
└── components/
    ├── AppNavbar.jsx
    ├── StatCard.jsx
    ├── StudentForm.jsx
    ├── StudentTable.jsx
    └── DeleteModal.jsx
```

### How the data flows

| State (in `App.jsx`) | Purpose |
|---|---|
| `students` | The list of student objects. |
| `editingStudent` | The student currently being edited, or `null` when adding a new one. |
| `studentToDelete` | The student waiting for delete confirmation, or `null`. Setting it opens the modal. |
| `message` | The text and type of the alert shown after an action, or `null`. |

### `src/main.jsx`

```jsx
import React from "react";
import ReactDOM from "react-dom/client";
import "bootstrap/dist/css/bootstrap.min.css";
import "bootstrap/dist/js/bootstrap.bundle.min.js";
import App from "./App.jsx";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

### `src/components/AppNavbar.jsx`

```jsx
function AppNavbar() {
  return (
    <nav className="navbar navbar-expand-lg navbar-dark bg-primary shadow-sm">
      <div className="container">
        <a className="navbar-brand fw-bold" href="#">
          Student Manager
        </a>

        <button
          className="navbar-toggler"
          type="button"
          data-bs-toggle="collapse"
          data-bs-target="#dashboardNav"
          aria-controls="dashboardNav"
          aria-expanded="false"
          aria-label="Toggle navigation"
        >
          <span className="navbar-toggler-icon"></span>
        </button>

        <div className="collapse navbar-collapse" id="dashboardNav">
          <ul className="navbar-nav ms-auto mb-2 mb-lg-0">
            <li className="nav-item">
              <a className="nav-link active" href="#">Dashboard</a>
            </li>
            <li className="nav-item">
              <a className="nav-link" href="#students">Students</a>
            </li>
            <li className="nav-item dropdown">
              <a
                className="nav-link dropdown-toggle"
                href="#"
                role="button"
                data-bs-toggle="dropdown"
                aria-expanded="false"
              >
                Admin
              </a>
              <ul className="dropdown-menu dropdown-menu-end">
                <li><a className="dropdown-item" href="#">Profile</a></li>
                <li><hr className="dropdown-divider" /></li>
                <li><a className="dropdown-item" href="#">Logout</a></li>
              </ul>
            </li>
          </ul>
        </div>
      </div>
    </nav>
  );
}

export default AppNavbar;
```

### `src/components/StatCard.jsx`

```jsx
function StatCard({ title, value, colorClass }) {
  return (
    <div className={`card text-white ${colorClass} shadow h-100`}>
      <div className="card-body d-flex justify-content-between align-items-center">
        <div>
          <h6 className="text-uppercase mb-1">{title}</h6>
          <h2 className="fw-bold mb-0">{value}</h2>
        </div>
      </div>
    </div>
  );
}

export default StatCard;
```

### `src/components/StudentForm.jsx`

The form works in two modes. When `editingStudent` is `null` it adds a student. Otherwise it fills the fields with that student and saves changes.

```jsx
import { useEffect, useState } from "react";

const emptyForm = { name: "", email: "", course: "", marks: "" };

function StudentForm({ editingStudent, onSave, onCancelEdit }) {
  const [formData, setFormData] = useState(emptyForm);

  // Fill the form when a student is chosen for editing; clear it otherwise
  useEffect(() => {
    if (editingStudent) {
      setFormData({
        name: editingStudent.name,
        email: editingStudent.email,
        course: editingStudent.course,
        marks: String(editingStudent.marks),
      });
    } else {
      setFormData(emptyForm);
    }
  }, [editingStudent]);

  const handleChange = (event) => {
    const { name, value } = event.target;
    setFormData({ ...formData, [name]: value });
  };

  const handleSubmit = (event) => {
    event.preventDefault();
    onSave({ ...formData, marks: Number(formData.marks) });
    setFormData(emptyForm);
  };

  const isEditing = editingStudent !== null;

  return (
    <div className="card shadow-sm mb-4">
      <div className={`card-header fw-bold ${isEditing ? "bg-warning" : "bg-white"}`}>
        {isEditing ? "Edit Student" : "Add Student"}
      </div>

      <div className="card-body">
        <form onSubmit={handleSubmit}>
          <div className="row g-3">
            <div className="col-12 col-md-6 col-lg-3">
              <label htmlFor="name" className="form-label">Name</label>
              <input
                type="text"
                className="form-control"
                id="name"
                name="name"
                value={formData.name}
                onChange={handleChange}
                placeholder="Student name"
                required
              />
            </div>

            <div className="col-12 col-md-6 col-lg-3">
              <label htmlFor="email" className="form-label">Email</label>
              <input
                type="email"
                className="form-control"
                id="email"
                name="email"
                value={formData.email}
                onChange={handleChange}
                placeholder="name@example.com"
                required
              />
            </div>

            <div className="col-12 col-md-6 col-lg-3">
              <label htmlFor="course" className="form-label">Course</label>
              <select
                className="form-select"
                id="course"
                name="course"
                value={formData.course}
                onChange={handleChange}
                required
              >
                <option value="">Select course</option>
                <option value="React">React</option>
                <option value="Node.js">Node.js</option>
                <option value="Python">Python</option>
                <option value="Java">Java</option>
              </select>
            </div>

            <div className="col-12 col-md-6 col-lg-3">
              <label htmlFor="marks" className="form-label">Marks</label>
              <div className="input-group">
                <input
                  type="number"
                  className="form-control"
                  id="marks"
                  name="marks"
                  value={formData.marks}
                  onChange={handleChange}
                  min="0"
                  max="100"
                  required
                />
                <span className="input-group-text">/ 100</span>
              </div>
            </div>
          </div>

          <div className="d-flex gap-2 mt-4">
            <button type="submit" className={`btn ${isEditing ? "btn-warning" : "btn-primary"}`}>
              {isEditing ? "Update Student" : "Add Student"}
            </button>
            {isEditing && (
              <button type="button" className="btn btn-outline-secondary" onClick={onCancelEdit}>
                Cancel
              </button>
            )}
          </div>
        </form>
      </div>
    </div>
  );
}

export default StudentForm;
```

### `src/components/StudentTable.jsx`

```jsx
function StudentTable({ students, onEdit, onDelete }) {
  const gradeBadge = (marks) => {
    if (marks >= 80) return "bg-success";
    if (marks >= 50) return "bg-warning text-dark";
    return "bg-danger";
  };

  return (
    <div className="card shadow-sm" id="students">
      <div className="card-header bg-white fw-bold">Student Records</div>

      <div className="card-body p-0">
        {students.length === 0 ? (
          <p className="text-center text-muted p-4 mb-0">No students found. Add one above.</p>
        ) : (
          <div className="table-responsive">
            <table className="table table-striped table-hover align-middle mb-0">
              <thead className="table-dark">
                <tr>
                  <th scope="col">#</th>
                  <th scope="col">Name</th>
                  <th scope="col">Email</th>
                  <th scope="col">Course</th>
                  <th scope="col">Marks</th>
                  <th scope="col" className="text-end">Actions</th>
                </tr>
              </thead>
              <tbody>
                {students.map((student, index) => (
                  <tr key={student.id}>
                    <th scope="row">{index + 1}</th>
                    <td>{student.name}</td>
                    <td>{student.email}</td>
                    <td>{student.course}</td>
                    <td>
                      <span className={`badge rounded-pill ${gradeBadge(student.marks)}`}>
                        {student.marks}
                      </span>
                    </td>
                    <td className="text-end">
                      <button
                        className="btn btn-sm btn-outline-primary me-2"
                        onClick={() => onEdit(student)}
                      >
                        Edit
                      </button>
                      <button
                        className="btn btn-sm btn-outline-danger"
                        onClick={() => onDelete(student)}
                      >
                        Delete
                      </button>
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
        )}
      </div>
    </div>
  );
}

export default StudentTable;
```

### `src/components/DeleteModal.jsx`

The modal opens whenever `student` becomes a non-null value. The component listens for Bootstrap's `hidden.bs.modal` event so that React state is cleared however the modal is closed (button, X, Esc key, or click outside).

```jsx
import { useEffect, useRef } from "react";
import { Modal } from "bootstrap";

function DeleteModal({ student, onConfirm, onClose }) {
  const modalRef = useRef(null);
  const instanceRef = useRef(null);

  // Create the Bootstrap modal once and listen for it closing
  useEffect(() => {
    const element = modalRef.current;
    instanceRef.current = new Modal(element);
    element.addEventListener("hidden.bs.modal", onClose);

    return () => {
      element.removeEventListener("hidden.bs.modal", onClose);
      instanceRef.current.dispose();
    };
  }, [onClose]);

  // Open the modal when a student is selected
  useEffect(() => {
    if (student) {
      instanceRef.current.show();
    }
  }, [student]);

  const handleConfirm = () => {
    onConfirm(student);
    instanceRef.current.hide();
  };

  return (
    <div className="modal fade" tabIndex="-1" ref={modalRef} aria-hidden="true">
      <div className="modal-dialog modal-dialog-centered">
        <div className="modal-content">
          <div className="modal-header">
            <h5 className="modal-title">Confirm delete</h5>
            <button
              type="button"
              className="btn-close"
              data-bs-dismiss="modal"
              aria-label="Close"
            ></button>
          </div>

          <div className="modal-body">
            Are you sure you want to delete <strong>{student?.name}</strong>? This action cannot
            be undone.
          </div>

          <div className="modal-footer">
            <button type="button" className="btn btn-secondary" data-bs-dismiss="modal">
              Cancel
            </button>
            <button type="button" className="btn btn-danger" onClick={handleConfirm}>
              Delete
            </button>
          </div>
        </div>
      </div>
    </div>
  );
}

export default DeleteModal;
```

### `src/App.jsx`

```jsx
import { useCallback, useState } from "react";
import AppNavbar from "./components/AppNavbar";
import StatCard from "./components/StatCard";
import StudentForm from "./components/StudentForm";
import StudentTable from "./components/StudentTable";
import DeleteModal from "./components/DeleteModal";

const initialStudents = [
  { id: 1, name: "Aarav Kumar", email: "aarav@example.com", course: "React", marks: 88 },
  { id: 2, name: "Meera Nair", email: "meera@example.com", course: "Node.js", marks: 92 },
  { id: 3, name: "Rohan Das", email: "rohan@example.com", course: "Python", marks: 45 },
  { id: 4, name: "Sana Khan", email: "sana@example.com", course: "React", marks: 71 },
];

function App() {
  const [students, setStudents] = useState(initialStudents);
  const [editingStudent, setEditingStudent] = useState(null);
  const [studentToDelete, setStudentToDelete] = useState(null);
  const [message, setMessage] = useState(null); // { type: "success", text: "..." }

  // Statistics calculated from the list
  const totalStudents = students.length;
  const totalCourses = new Set(students.map((s) => s.course)).size;
  const average =
    totalStudents === 0
      ? 0
      : Math.round(students.reduce((sum, s) => sum + s.marks, 0) / totalStudents);

  // Add a new student or update the one being edited
  const handleSave = (data) => {
    if (editingStudent) {
      setStudents(
        students.map((s) => (s.id === editingStudent.id ? { ...s, ...data } : s))
      );
      setEditingStudent(null);
      setMessage({ type: "success", text: `${data.name} was updated.` });
    } else {
      const newStudent = { ...data, id: Date.now() };
      setStudents([...students, newStudent]);
      setMessage({ type: "success", text: `${data.name} was added.` });
    }
  };

  const handleEdit = (student) => {
    setEditingStudent(student);
    window.scrollTo({ top: 0, behavior: "smooth" });
  };

  const handleConfirmDelete = (student) => {
    setStudents(students.filter((s) => s.id !== student.id));
    if (editingStudent && editingStudent.id === student.id) {
      setEditingStudent(null);
    }
    setMessage({ type: "danger", text: `${student.name} was deleted.` });
  };

  // useCallback keeps the same function between renders so the modal's effect does not re-run
  const handleCloseModal = useCallback(() => setStudentToDelete(null), []);

  return (
    <>
      <AppNavbar />

      <main className="container py-4">
        {/* Dashboard heading */}
        <div className="d-flex flex-wrap justify-content-between align-items-center mb-4">
          <div>
            <h1 className="h3 fw-bold mb-0">Dashboard</h1>
            <p className="text-muted mb-0">Manage student records</p>
          </div>
        </div>

        {/* Alert */}
        {message && (
          <div
            className={`alert alert-${message.type} alert-dismissible`}
            role="alert"
          >
            {message.text}
            <button
              type="button"
              className="btn-close"
              aria-label="Close"
              onClick={() => setMessage(null)}
            ></button>
          </div>
        )}

        {/* Statistic cards */}
        <div className="row g-3 mb-4">
          <div className="col-12 col-md-4">
            <StatCard title="Total Students" value={totalStudents} colorClass="bg-primary" />
          </div>
          <div className="col-12 col-md-4">
            <StatCard title="Courses" value={totalCourses} colorClass="bg-success" />
          </div>
          <div className="col-12 col-md-4">
            <StatCard title="Average Marks" value={average} colorClass="bg-dark" />
          </div>
        </div>

        {/* Add / Edit form */}
        <StudentForm
          editingStudent={editingStudent}
          onSave={handleSave}
          onCancelEdit={() => setEditingStudent(null)}
        />

        {/* Records table */}
        <StudentTable
          students={students}
          onEdit={handleEdit}
          onDelete={setStudentToDelete}
        />
      </main>

      {/* Delete confirmation modal */}
      <DeleteModal
        student={studentToDelete}
        onConfirm={handleConfirmDelete}
        onClose={handleCloseModal}
      />
    </>
  );
}

export default App;
```

### What each Bootstrap feature does in this application

| Feature | Where | Classes used |
|---|---|---|
| Responsive navbar | `AppNavbar.jsx` | `navbar`, `navbar-expand-lg`, `navbar-dark`, `bg-primary`, `navbar-toggler`, `navbar-collapse`, `ms-auto` |
| Dashboard heading | `App.jsx` | `h3`, `fw-bold`, `text-muted`, `d-flex`, `justify-content-between` |
| Statistic cards | `StatCard.jsx` | `card`, `card-body`, `bg-primary`, `bg-success`, `bg-dark`, `text-white`, `shadow`, `h-100` |
| Add and edit form | `StudentForm.jsx` | `form-label`, `form-control`, `form-select`, `input-group`, `input-group-text`, `row`, `g-3`, `col-lg-3` |
| Records table | `StudentTable.jsx` | `table`, `table-striped`, `table-hover`, `table-responsive`, `table-dark`, `align-middle` |
| Edit and Delete buttons | `StudentTable.jsx` | `btn`, `btn-sm`, `btn-outline-primary`, `btn-outline-danger` |
| Grade badges | `StudentTable.jsx` | `badge`, `rounded-pill`, `bg-success`, `bg-warning`, `bg-danger` |
| Alerts | `App.jsx` | `alert`, `alert-success`, `alert-danger`, `alert-dismissible`, `btn-close` |
| Modal | `DeleteModal.jsx` | `modal`, `fade`, `modal-dialog-centered`, `modal-content`, `modal-header`, `modal-body`, `modal-footer` |
| Responsive grid | `App.jsx`, `StudentForm.jsx` | `col-12`, `col-md-4`, `col-md-6`, `col-lg-3` |
| Spacing, colors, shadows | Throughout | `py-4`, `mb-4`, `gap-2`, `shadow-sm`, `shadow`, `text-muted` |

### Expected output

- A blue navbar that collapses to a hamburger button below 992px, with an "Admin" dropdown.
- A "Dashboard" heading with three statistic cards (blue, green, dark) that sit in one row on tablets and larger, and stack on phones.
- An "Add Student" card with four fields in one row on large screens, two per row on tablets, one per row on phones.
- A striped, hoverable table of students with colored mark badges.
- "Add Student" appends a row and shows a green alert. "Edit" fills the form (the header turns yellow) and "Update Student" saves the change. "Delete" opens a confirmation modal, and confirming removes the row and shows a red alert. The statistic cards update automatically.

---

## 20. Quick Reference Tables

### Layout

| Class | Purpose | Example |
|---|---|---|
| `container` | Centered, fixed-max-width wrapper | `<div className="container">` |
| `container-fluid` | Full-width wrapper | `<div className="container-fluid">` |
| `row` | Horizontal row of columns | `<div className="row">` |
| `col` | Equal-width column | `<div className="col">` |
| `col-6` | 6 of 12 columns at all sizes | `<div className="col-6">` |
| `col-md-6` | 6 of 12 columns from 768px | `<div className="col-12 col-md-6">` |
| `col-lg-4` | 4 of 12 columns from 992px | `<div className="col-12 col-lg-4">` |
| `g-3` | Gap between columns and rows | `<div className="row g-3">` |

### Spacing

| Class | Purpose | Example |
|---|---|---|
| `m-3` | Margin, all sides | `<div className="m-3">` |
| `mt-5` | Margin top | `<h1 className="mt-5">` |
| `mb-3` | Margin bottom | `<p className="mb-3">` |
| `ms-2` | Margin start (left) | `<button className="ms-2">` |
| `me-2` | Margin end (right) | `<button className="me-2">` |
| `mx-auto` | Center a block horizontally | `<div className="mx-auto" style={{width:"50%"}}>` |
| `my-4` | Margin top and bottom | `<div className="my-4">` |
| `p-4` | Padding, all sides | `<div className="p-4">` |
| `px-3` | Padding left and right | `<div className="px-3">` |
| `py-2` | Padding top and bottom | `<div className="py-2">` |
| `p-2 p-md-5` | Responsive padding | `<div className="p-2 p-md-5">` |
| `gap-2` | Gap between flex or grid children | `<div className="d-flex gap-2">` |

### Colors

| Class | Purpose | Example |
|---|---|---|
| `text-primary` | Blue text | `<p className="text-primary">` |
| `text-success` | Green text | `<p className="text-success">` |
| `text-danger` | Red text | `<p className="text-danger">` |
| `text-warning` | Yellow text | `<p className="text-warning">` |
| `text-info` | Cyan text | `<p className="text-info">` |
| `text-secondary` | Gray text | `<p className="text-secondary">` |
| `text-dark` | Dark text | `<p className="text-dark">` |
| `text-white` | White text | `<p className="text-white">` |
| `text-muted` | Faded gray text | `<small className="text-muted">` |
| `bg-primary` | Blue background | `<div className="bg-primary text-white">` |
| `bg-success` | Green background | `<div className="bg-success text-white">` |
| `bg-danger` | Red background | `<div className="bg-danger text-white">` |
| `bg-warning` | Yellow background | `<div className="bg-warning">` |
| `bg-info` | Cyan background | `<div className="bg-info">` |
| `bg-dark` | Dark background | `<div className="bg-dark text-white">` |
| `bg-light` | Light gray background | `<div className="bg-light">` |

### Buttons

| Class | Purpose | Example |
|---|---|---|
| `btn` | Base button style | `<button className="btn btn-primary">` |
| `btn-primary` | Blue main action | `<button className="btn btn-primary">Save</button>` |
| `btn-success` | Green confirm | `<button className="btn btn-success">Confirm</button>` |
| `btn-danger` | Red delete | `<button className="btn btn-danger">Delete</button>` |
| `btn-warning` | Yellow caution | `<button className="btn btn-warning">Review</button>` |
| `btn-secondary` | Gray secondary | `<button className="btn btn-secondary">Cancel</button>` |
| `btn-outline-primary` | Blue outline | `<button className="btn btn-outline-primary">` |
| `btn-outline-info` | Cyan outline | `<button className="btn btn-outline-info">` |
| `btn-lg` | Large button | `<button className="btn btn-primary btn-lg">` |
| `btn-sm` | Small button | `<button className="btn btn-primary btn-sm">` |
| `w-100` | Full-width element | `<button className="btn btn-primary w-100">` |

### Typography

| Class | Purpose | Example |
|---|---|---|
| `h1` to `h6` | Heading look on any tag | `<p className="h3">` |
| `display-1` to `display-6` | Extra-large heading | `<h1 className="display-4">` |
| `lead` | Larger intro paragraph | `<p className="lead">` |
| `small` | Smaller text | `<span className="small">` |
| `fw-bold` | Bold | `<p className="fw-bold">` |
| `fw-normal` | Normal weight | `<p className="fw-normal">` |
| `fst-italic` | Italic | `<p className="fst-italic">` |
| `text-uppercase` | UPPERCASE | `<p className="text-uppercase">` |
| `text-lowercase` | lowercase | `<p className="text-lowercase">` |
| `text-capitalize` | Capitalize Each Word | `<p className="text-capitalize">` |
| `text-center` | Center text | `<h2 className="text-center">` |
| `text-start` / `text-end` | Left / right text | `<td className="text-end">` |

### Cards

| Class | Purpose | Example |
|---|---|---|
| `card` | Card container | `<div className="card">` |
| `card-header` | Top strip | `<div className="card-header">` |
| `card-body` | Padded content area | `<div className="card-body">` |
| `card-title` | Title in body | `<h5 className="card-title">` |
| `card-text` | Paragraph in body | `<p className="card-text">` |
| `card-footer` | Bottom strip | `<div className="card-footer">` |
| `card-img-top` | Image at top | `<img className="card-img-top" />` |

### Forms

| Class | Purpose | Example |
|---|---|---|
| `form-label` | Label style | `<label htmlFor="a" className="form-label">` |
| `form-control` | Text input / textarea | `<input className="form-control" />` |
| `form-select` | Dropdown select | `<select className="form-select">` |
| `form-check` | Checkbox / radio wrapper | `<div className="form-check">` |
| `form-check-input` | Checkbox / radio input | `<input type="checkbox" className="form-check-input" />` |
| `form-check-label` | Checkbox / radio label | `<label className="form-check-label" htmlFor="a">` |
| `input-group` | Joined input row | `<div className="input-group">` |
| `input-group-text` | Attached text box | `<span className="input-group-text">@</span>` |

### Tables

| Class | Purpose | Example |
|---|---|---|
| `table` | Base table style | `<table className="table">` |
| `table-striped` | Zebra rows | `<table className="table table-striped">` |
| `table-bordered` | Borders on all cells | `<table className="table table-bordered">` |
| `table-hover` | Highlight row on hover | `<table className="table table-hover">` |
| `table-sm` | Compact cells | `<table className="table table-sm">` |
| `table-dark` | Dark table | `<table className="table table-dark">` |
| `table-responsive` | Horizontal scroll wrapper | `<div className="table-responsive">` |

### Navbar

| Class | Purpose | Example |
|---|---|---|
| `navbar` | Navbar base | `<nav className="navbar">` |
| `navbar-expand-lg` | Expand from 992px | `<nav className="navbar navbar-expand-lg">` |
| `navbar-dark` | Light text for dark bars | `<nav className="navbar navbar-dark bg-dark">` |
| `navbar-light` | Dark text for light bars | `<nav className="navbar navbar-light bg-light">` |
| `navbar-brand` | Site name | `<a className="navbar-brand">` |
| `navbar-nav` | Link list | `<ul className="navbar-nav">` |
| `nav-item` | List item | `<li className="nav-item">` |
| `nav-link` | Link | `<a className="nav-link">` |
| `navbar-toggler` | Hamburger button | `<button className="navbar-toggler">` |
| `navbar-collapse` | Collapsing wrapper | `<div className="collapse navbar-collapse">` |

### Flexbox and display

| Class | Purpose | Example |
|---|---|---|
| `d-flex` | Flex container | `<div className="d-flex">` |
| `flex-row` | Horizontal direction | `<div className="d-flex flex-row">` |
| `flex-column` | Vertical direction | `<div className="d-flex flex-column">` |
| `flex-wrap` | Allow wrapping | `<div className="d-flex flex-wrap">` |
| `justify-content-start` | Items at start | `<div className="d-flex justify-content-start">` |
| `justify-content-center` | Items centered | `<div className="d-flex justify-content-center">` |
| `justify-content-between` | Space between items | `<div className="d-flex justify-content-between">` |
| `justify-content-end` | Items at end | `<div className="d-flex justify-content-end">` |
| `align-items-start` | Align to top | `<div className="d-flex align-items-start">` |
| `align-items-center` | Vertical center | `<div className="d-flex align-items-center">` |
| `align-items-end` | Align to bottom | `<div className="d-flex align-items-end">` |
| `ms-auto` | Push item to the right | `<button className="ms-auto">` |
| `d-none` | Hide | `<div className="d-none d-md-block">` |
| `d-block` | Block display | `<span className="d-block">` |
| `d-inline` | Inline display | `<div className="d-inline">` |
| `d-grid` | Grid display | `<div className="d-grid gap-2">` |

### Borders, rounded corners and shadows

| Class | Purpose | Example |
|---|---|---|
| `border` | Add border | `<div className="border">` |
| `border-0` | Remove border | `<div className="border-0">` |
| `border-primary` | Blue border | `<div className="border border-primary">` |
| `border-2` | 2px border | `<div className="border border-2">` |
| `rounded` | Small rounding | `<div className="rounded">` |
| `rounded-0` | No rounding | `<img className="rounded-0" />` |
| `rounded-3` | Medium rounding | `<div className="rounded-3">` |
| `rounded-circle` | Circle | `<img className="rounded-circle" />` |
| `rounded-pill` | Capsule shape | `<span className="badge rounded-pill">` |
| `shadow-none` | No shadow | `<div className="shadow-none">` |
| `shadow-sm` | Small shadow | `<div className="shadow-sm">` |
| `shadow` | Medium shadow | `<div className="shadow">` |
| `shadow-lg` | Large shadow | `<div className="shadow-lg">` |

### Alerts, badges, modal and dropdown

| Class | Purpose | Example |
|---|---|---|
| `alert` | Alert box base | `<div className="alert alert-success" role="alert">` |
| `alert-success` | Green alert | `<div className="alert alert-success">` |
| `alert-danger` | Red alert | `<div className="alert alert-danger">` |
| `alert-warning` | Yellow alert | `<div className="alert alert-warning">` |
| `badge` | Small label | `<span className="badge bg-primary">New</span>` |
| `modal` | Modal overlay | `<div className="modal fade" tabIndex="-1">` |
| `modal-dialog` | Dialog box position | `<div className="modal-dialog modal-dialog-centered">` |
| `modal-content` | Dialog box | `<div className="modal-content">` |
| `modal-header` / `modal-body` / `modal-footer` | Dialog sections | `<div className="modal-body">` |
| `dropdown` | Dropdown wrapper | `<div className="dropdown">` |
| `dropdown-toggle` | Button with arrow | `<button className="btn dropdown-toggle" data-bs-toggle="dropdown">` |
| `dropdown-menu` | Menu list | `<ul className="dropdown-menu">` |
| `dropdown-item` | Menu entry | `<a className="dropdown-item" href="#">` |

### Breakpoints

| Name | Infix | From width |
|---|---|---|
| Extra small | (none) | 0 |
| Small | `sm` | 576px |
| Medium | `md` | 768px |
| Large | `lg` | 992px |
| Extra large | `xl` | 1200px |
| Extra extra large | `xxl` | 1400px |

### HTML to JSX

| HTML | JSX |
|---|---|
| `class` | `className` |
| `for` | `htmlFor` |
| `onclick` | `onClick` |
| `onchange` | `onChange` |
| `tabindex` | `tabIndex` |
| `style="color:red"` | `style={{ color: "red" }}` |

---

## 21. Official Documentation

All links point to the Bootstrap 5.3 documentation.

| Topic | Link |
|---|---|
| Introduction and getting started | https://getbootstrap.com/docs/5.3/getting-started/introduction/ |
| Download and npm install | https://getbootstrap.com/docs/5.3/getting-started/download/ |
| Using Bootstrap with Vite | https://getbootstrap.com/docs/5.3/getting-started/vite/ |
| JavaScript (bundle, data attributes, programmatic API) | https://getbootstrap.com/docs/5.3/getting-started/javascript/ |
| Containers | https://getbootstrap.com/docs/5.3/layout/containers/ |
| Grid system | https://getbootstrap.com/docs/5.3/layout/grid/ |
| Breakpoints | https://getbootstrap.com/docs/5.3/layout/breakpoints/ |
| Columns | https://getbootstrap.com/docs/5.3/layout/columns/ |
| Gutters | https://getbootstrap.com/docs/5.3/layout/gutters/ |
| Spacing utilities | https://getbootstrap.com/docs/5.3/utilities/spacing/ |
| Colors (text colors) | https://getbootstrap.com/docs/5.3/utilities/colors/ |
| Background utilities | https://getbootstrap.com/docs/5.3/utilities/background/ |
| Buttons | https://getbootstrap.com/docs/5.3/components/buttons/ |
| Typography | https://getbootstrap.com/docs/5.3/content/typography/ |
| Text utilities (alignment, transform) | https://getbootstrap.com/docs/5.3/utilities/text/ |
| Font weight and italics | https://getbootstrap.com/docs/5.3/utilities/text/#font-weight-and-italics |
| Cards | https://getbootstrap.com/docs/5.3/components/card/ |
| Forms overview | https://getbootstrap.com/docs/5.3/forms/overview/ |
| Form controls | https://getbootstrap.com/docs/5.3/forms/form-control/ |
| Select | https://getbootstrap.com/docs/5.3/forms/select/ |
| Checks and radios | https://getbootstrap.com/docs/5.3/forms/checks-radios/ |
| Input group | https://getbootstrap.com/docs/5.3/forms/input-group/ |
| Tables | https://getbootstrap.com/docs/5.3/content/tables/ |
| Navbar | https://getbootstrap.com/docs/5.3/components/navbar/ |
| Flex utilities | https://getbootstrap.com/docs/5.3/utilities/flex/ |
| Display utilities | https://getbootstrap.com/docs/5.3/utilities/display/ |
| Borders | https://getbootstrap.com/docs/5.3/utilities/borders/ |
| Shadows | https://getbootstrap.com/docs/5.3/utilities/shadows/ |
| Alerts | https://getbootstrap.com/docs/5.3/components/alerts/ |
| Badges | https://getbootstrap.com/docs/5.3/components/badge/ |
| Modal | https://getbootstrap.com/docs/5.3/components/modal/ |
| Dropdowns | https://getbootstrap.com/docs/5.3/components/dropdowns/ |
| Collapse | https://getbootstrap.com/docs/5.3/components/collapse/ |
| Color modes (`data-bs-theme`) | https://getbootstrap.com/docs/5.3/customize/color-modes/ |
| React-Bootstrap (separate library) | https://react-bootstrap.netlify.app/ |
