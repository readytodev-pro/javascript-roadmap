# JavaScript Roadmap 2026

> **A clear, opinionated path for learning JavaScript from scratch.** Covers fundamentals, ES6+, async programming, the DOM, and everything in between. Built for beginners who want structure, not a pile of random tutorials.

[![Stars](https://img.shields.io/github/stars/readytodev-pro/javascript-roadmap?style=for-the-badge&color=6366f1)](https://github.com/readytodev-pro/javascript-roadmap/stargazers)
[![Website](https://img.shields.io/badge/%F0%9F%8C%90_Interactive_Version-readytodev.pro-22c55e?style=for-the-badge)](https://readytodev.pro/roadmaps/complete-javascript)
[![License](https://img.shields.io/badge/License-MIT-f59e0b?style=for-the-badge)](./LICENSE)

---

## Who Is This For?

This roadmap is for you if:

- You're starting JavaScript for the first time and don't know where to begin
- You've done a few tutorials but still feel like you don't actually understand what's happening
- You want a checklist — a clear sequence of topics, not a 40-hour video course
- You're preparing for a frontend job and need to fill in the gaps

> **This is the text version.** For the full interactive experience with progress tracking, topic explanations, and curated resources — visit **[readytodev.pro/roadmaps/complete-javascript](https://readytodev.pro/roadmaps/complete-javascript)**

---

## Before You Start

JavaScript is the language of the web. It runs in every browser and, with Node.js, on the server too. It's the third layer of frontend development — after HTML (structure) and CSS (presentation), JavaScript adds behavior.

**You don't need prior programming experience to start.** But you do need patience. JavaScript has some genuinely confusing parts (`this`, closures, async) — that's not a personal failure, it's the language. Push through.

**One rule:** after every section, build something small that uses what you just learned. Reading without building doesn't stick.

---

## Realistic Timeline

| Your Pace | Time to Finish This Roadmap |
|---|---|
| 1 hour/day | ~6-8 months |
| 2-3 hours/day | ~3-4 months |
| Full-time (6-8h/day) | ~6-8 weeks |

These are honest numbers for actually understanding JavaScript — not just watching videos about it.

---

## The Roadmap

### PHASE 1 — Getting Started

*Duration: 1 week*
*Goal: Understand what JavaScript is and how to run it*

- [ ] What JavaScript is and what it's used for
- [ ] How browsers execute JavaScript
- [ ] Adding JavaScript to an HTML file (`<script>` tag)
- [ ] The browser console — your main debugging tool
- [ ] `console.log()` and reading error messages
- [ ] What Node.js is (you don't need it yet, just know it exists)
- [ ] Setting up VS Code with useful extensions
  - [ ] Prettier (auto-formatting)
  - [ ] ESLint (error detection)
  - [ ] Quokka or Code Runner (run JS without a browser)

**Milestone:** Write a script that logs your name and today's date to the console.

---

### PHASE 2 — Variables, Types, and Operators

*Duration: 1-2 weeks*
*Goal: Understand how JavaScript stores and manipulates data*

#### Variables

- [ ] `let`, `const`, `var` — differences and when to use each
- [ ] Variable naming conventions (camelCase, meaningful names)
- [ ] Why `const` should be your default

#### Data Types

- [ ] Primitive types: `string`, `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint`
- [ ] Reference types: objects and arrays
- [ ] `typeof` operator
- [ ] Type coercion — how JavaScript silently converts types
- [ ] The difference between `==` and `===`

#### Operators

- [ ] Arithmetic: `+`, `-`, `*`, `/`, `%`, `**`
- [ ] Comparison: `>`, `<`, `>=`, `<=`, `===`, `!==`
- [ ] Logical: `&&`, `||`, `!`
- [ ] Nullish coalescing: `??`
- [ ] Optional chaining: `?.`
- [ ] Ternary operator: `condition ? a : b`

**Milestone:** Build a temperature converter (Celsius ↔ Fahrenheit) that works in the console.

---

### PHASE 3 — Control Flow

*Duration: 1 week*
*Goal: Make your code make decisions and repeat tasks*

#### Conditionals

- [ ] `if`, `else if`, `else`
- [ ] `switch` statements — when they're cleaner than `if/else`
- [ ] Truthy and falsy values — one of JavaScript's most important concepts
- [ ] Short-circuit evaluation with `&&` and `||`

#### Loops

- [ ] `for` loop
- [ ] `while` and `do...while`
- [ ] `for...of` — iterating over arrays and strings
- [ ] `for...in` — iterating over object keys (and why to be careful)
- [ ] `break` and `continue`

**Milestone:** Write a FizzBuzz program. Then write a program that finds all prime numbers up to 100.

---

### PHASE 4 — Functions

*Duration: 1-2 weeks*
*Goal: Understand functions deeply — they're the core of JavaScript*

#### The Basics

- [ ] Function declarations vs function expressions
- [ ] Arrow functions `() => {}`
- [ ] Parameters and arguments
- [ ] Default parameters
- [ ] Return values — and what happens without `return`
- [ ] Calling functions vs referencing them

#### Going Deeper

- [ ] Scope — global, function, block
- [ ] The difference between `let`/`const` scope and `var` scope
- [ ] Hoisting — why function declarations can be called before they're defined
- [ ] Pure functions — same input, same output, no side effects
- [ ] Higher-order functions — functions that accept or return other functions
- [ ] Callbacks — passing a function as an argument

```js
// Callback example
function greet(name, formatter) {
  return formatter(name);
}

greet('Alex', name => `Hello, ${name}!`); // "Hello, Alex!"
```

**Milestone:** Build a simple calculator using functions. Each operation should be its own function.

---

### PHASE 5 — Arrays

*Duration: 1-2 weeks*
*Goal: Work with lists of data efficiently*

#### Fundamentals

- [ ] Creating arrays, accessing elements by index
- [ ] Array length
- [ ] Mutating methods: `push`, `pop`, `shift`, `unshift`, `splice`
- [ ] Non-mutating methods: `slice`, `concat`
- [ ] Finding elements: `indexOf`, `includes`, `find`, `findIndex`

#### Iteration Methods

These are the most important array tools. Learn them well.

- [ ] `forEach` — run a function on each element (no return value)
- [ ] `map` — transform each element, get a new array
- [ ] `filter` — keep elements that pass a test
- [ ] `reduce` — accumulate a single value from an array
- [ ] `some` and `every` — boolean checks across the array
- [ ] `flat` and `flatMap` — working with nested arrays
- [ ] `sort` — sorting (and why the default behavior is surprising)

#### Destructuring and Spread

- [ ] Array destructuring: `const [a, b] = arr`
- [ ] Skipping elements: `const [, second] = arr`
- [ ] Rest in destructuring: `const [first, ...rest] = arr`
- [ ] Spread operator: `[...arr1, ...arr2]`

**Milestone:** Given an array of student scores, calculate the average, find the highest and lowest, and filter out anyone who failed (below 50). Use only array methods — no manual loops.

---

### PHASE 6 — Objects

*Duration: 1-2 weeks*
*Goal: Understand the most important data structure in JavaScript*

#### Fundamentals

- [ ] Creating objects with object literals `{}`
- [ ] Accessing properties: dot notation vs bracket notation
- [ ] Adding, updating, and deleting properties
- [ ] Checking if a property exists: `in` operator, `hasOwnProperty`
- [ ] Iterating over objects: `Object.keys()`, `Object.values()`, `Object.entries()`

#### Destructuring and Spread

- [ ] Object destructuring: `const { name, age } = user`
- [ ] Renaming during destructuring: `const { name: userName } = user`
- [ ] Default values in destructuring
- [ ] Nested destructuring
- [ ] Spread operator with objects: `{ ...obj1, ...obj2 }`
- [ ] Rest in object destructuring: `const { id, ...rest } = user`

#### Methods and `this`

- [ ] Defining methods on objects
- [ ] What `this` refers to inside a method
- [ ] Why `this` behaves differently in arrow functions
- [ ] Method shorthand syntax

```js
const user = {
  name: 'Alex',
  greet() {
    return `Hi, I'm ${this.name}`;
  }
};
```

**Milestone:** Model a small library system with objects. Books have titles, authors, and availability. Write functions to check out and return books.

---

### PHASE 7 — The DOM

*Duration: 2 weeks*
*Goal: Make web pages interactive with JavaScript*

#### Selecting Elements

- [ ] `document.querySelector()` and `document.querySelectorAll()`
- [ ] `getElementById`, `getElementsByClassName` (older but common in legacy code)
- [ ] Understanding NodeList vs Array

#### Manipulating the DOM

- [ ] Reading and changing content: `textContent`, `innerHTML`
- [ ] Changing attributes: `getAttribute`, `setAttribute`
- [ ] Adding and removing CSS classes: `classList.add`, `classList.remove`, `classList.toggle`
- [ ] Changing styles: `element.style.property`
- [ ] Creating and inserting elements: `createElement`, `appendChild`, `insertBefore`, `prepend`, `append`
- [ ] Removing elements: `element.remove()`
- [ ] Cloning elements: `cloneNode`

#### Events

- [ ] `addEventListener` — the right way to attach events
- [ ] Common events: `click`, `input`, `submit`, `keydown`, `keyup`, `mouseover`, `focus`, `blur`
- [ ] The event object — `e.target`, `e.preventDefault()`, `e.stopPropagation()`
- [ ] Event bubbling and capturing
- [ ] Event delegation — attaching one listener to a parent instead of many children

```js
// Event delegation example
document.querySelector('#list').addEventListener('click', (e) => {
  if (e.target.matches('li')) {
    e.target.classList.toggle('done');
  }
});
```

**Milestone:** Build a to-do list app without any frameworks. Add items, mark them done, delete them. All interaction through DOM events.

---

### PHASE 8 — ES6+ Modern JavaScript

*Duration: 1-2 weeks*
*Goal: Write clean, modern JavaScript the way it's written in real projects*

Most of this you've already seen in earlier phases. This section ties it together and fills in what's left.

#### Syntax

- [ ] Template literals `` `Hello, ${name}!` ``
- [ ] Arrow functions (recap with edge cases)
- [ ] Short-circuit evaluation and optional chaining in practice
- [ ] Computed property names: `{ [key]: value }`
- [ ] Property shorthand: `{ name, age }` instead of `{ name: name, age: age }`

#### Modules

- [ ] `export` and `export default`
- [ ] `import` and named vs default imports
- [ ] How modules work in the browser (type="module")
- [ ] Why modules matter for code organization

#### Other ES6+ Features

- [ ] `Symbol` — unique primitive values
- [ ] `Map` and `Set` — when to prefer them over plain objects and arrays
- [ ] `WeakMap` and `WeakSet` — and when they're useful
- [ ] Generators and `function*` — the concept, not deep expertise
- [ ] Logical assignment operators: `||=`, `&&=`, `??=`

**Milestone:** Refactor your to-do app to use modules. Split it into separate files: `app.js`, `dom.js`, `storage.js`.

---

### PHASE 9 — Asynchronous JavaScript

*Duration: 2-3 weeks*
*Goal: Understand one of the most important and confusing parts of JavaScript*

This is where many beginners get stuck. Take your time. The concepts build on each other.

#### How JavaScript Handles Async

- [ ] JavaScript is single-threaded — understand what that means
- [ ] The call stack
- [ ] The event loop
- [ ] The microtask and macrotask queues
- [ ] `setTimeout` and `setInterval` — and why they're not precise timers

#### Callbacks

- [ ] Asynchronous callbacks — the original pattern
- [ ] Callback hell — why deeply nested callbacks become unreadable
- [ ] Error-first callbacks (Node.js convention)

#### Promises

- [ ] What a Promise is and its three states: `pending`, `fulfilled`, `rejected`
- [ ] Creating Promises with `new Promise(resolve, reject)`
- [ ] `.then()`, `.catch()`, `.finally()`
- [ ] Chaining Promises
- [ ] `Promise.all()` — run multiple Promises in parallel, wait for all
- [ ] `Promise.allSettled()` — same but doesn't short-circuit on rejection
- [ ] `Promise.race()` — resolves/rejects as soon as the first one settles
- [ ] `Promise.any()` — resolves on the first success

#### async/await

- [ ] `async` functions — they always return a Promise
- [ ] `await` — pause execution until a Promise settles
- [ ] `try/catch` with async/await
- [ ] Running async operations in parallel with `Promise.all` + `await`
- [ ] Common mistakes: `await` in loops, forgetting `await`, unhandled rejections

```js
// Sequential (slow) — each waits for the previous
const user = await getUser(id);
const posts = await getPosts(user.id);

// Parallel (fast) — both start at the same time
const [user, settings] = await Promise.all([getUser(id), getSettings(id)]);
```

#### The Fetch API

- [ ] Making GET requests with `fetch`
- [ ] Reading JSON responses with `.json()`
- [ ] Handling errors — `fetch` doesn't reject on HTTP errors
- [ ] Making POST, PUT, DELETE requests
- [ ] Setting headers and request options
- [ ] Cancelling requests with `AbortController`

**Milestone:** Build a small app that fetches data from a public API (e.g. [JSONPlaceholder](https://jsonplaceholder.typicode.com), [Open-Meteo](https://open-meteo.com), or [PokeAPI](https://pokeapi.co)) and renders it on the page with loading and error states.

---

### PHASE 10 — Closures and Scope (Deep Dive)

*Duration: 1 week*
*Goal: Understand the mechanism behind some of JavaScript's most powerful patterns*

You've seen scope and closures already. This phase is about genuinely understanding them, not just recognizing the syntax.

- [ ] Lexical scope — where a function is defined determines what it has access to
- [ ] Closure — a function that "remembers" its outer scope after the outer function returns
- [ ] Practical uses of closures: private state, factory functions, memoization
- [ ] The classic `var` in a loop problem — and why `let` fixes it
- [ ] IIFE (Immediately Invoked Function Expression) — what it is and why it was used before modules

```js
// Private state with closures
function makeCounter(initial = 0) {
  let count = initial;

  return {
    increment() { return ++count; },
    decrement() { return --count; },
    value() { return count; }
  };
}

const counter = makeCounter(10);
counter.increment(); // 11
counter.increment(); // 12
counter.value();     // 12
```

**Milestone:** Implement a memoization function that caches the result of expensive function calls.

---

### PHASE 11 — Prototypes and Object-Oriented JavaScript

*Duration: 1-2 weeks*
*Goal: Understand how JavaScript's inheritance model actually works*

- [ ] The prototype chain — how property lookup works
- [ ] `Object.create()` — creating objects with a specific prototype
- [ ] Constructor functions (the old way)
- [ ] `new` keyword — what it does under the hood
- [ ] `class` syntax — syntactic sugar over prototypes
- [ ] `constructor`, instance methods, and instance properties
- [ ] `extends` and `super` — inheritance with classes
- [ ] Static methods and properties
- [ ] Private class fields with `#`
- [ ] When to use classes vs plain objects vs factory functions

```js
class Animal {
  #name;

  constructor(name) {
    this.#name = name;
  }

  speak() {
    return `${this.#name} makes a sound.`;
  }
}

class Dog extends Animal {
  speak() {
    return super.speak().replace('a sound', 'a bark');
  }
}
```

**Milestone:** Model a simple game with classes: a `Character` base class with `health` and `attack`, and subclasses for different character types.

---

### PHASE 12 — Error Handling

*Duration: 3-5 days*
*Goal: Write code that fails gracefully*

- [ ] `try`, `catch`, `finally` — the full syntax
- [ ] The error object: `message`, `name`, `stack`
- [ ] Built-in error types: `TypeError`, `RangeError`, `ReferenceError`, `SyntaxError`
- [ ] Throwing custom errors: `throw new Error('...')`
- [ ] Creating custom error classes
- [ ] Error handling in async code — `try/catch` with `async/await`
- [ ] Unhandled promise rejections — why they're dangerous
- [ ] When to throw vs when to return an error state

```js
class ValidationError extends Error {
  constructor(field, message) {
    super(message);
    this.name = 'ValidationError';
    this.field = field;
  }
}

function validateAge(age) {
  if (typeof age !== 'number') throw new ValidationError('age', 'Age must be a number');
  if (age < 0 || age > 120) throw new ValidationError('age', 'Age out of valid range');
  return true;
}
```

---

### PHASE 13 — Browser Storage and APIs

*Duration: 3-5 days*
*Goal: Persist data and interact with browser features*

#### Storage

- [ ] `localStorage` — persistent across sessions
- [ ] `sessionStorage` — cleared when the tab closes
- [ ] Storing and parsing JSON in storage
- [ ] Storage limits and what happens when you exceed them
- [ ] Cookies — when the server needs the data

#### Other Browser APIs

- [ ] `URL` and `URLSearchParams` — working with query strings
- [ ] `History API` — `pushState`, `replaceState`, `popstate` event
- [ ] `Clipboard API` — reading and writing to clipboard
- [ ] `Geolocation API` — with permissions handling
- [ ] `IntersectionObserver` — detecting when elements enter the viewport
- [ ] `MutationObserver` — watching for DOM changes

**Milestone:** Add persistence to your to-do app. Items should survive a page refresh.

---

### PHASE 14 — JavaScript Patterns and Best Practices

*Duration: 1 week*
*Goal: Write code that's maintainable, readable, and professional*

#### Common Patterns

- [ ] Module pattern — encapsulating related code
- [ ] Factory functions — creating objects without `new`
- [ ] Observer pattern — pub/sub, custom event systems
- [ ] Singleton — ensuring only one instance exists
- [ ] Debounce and throttle — controlling how often functions run

#### Code Quality

- [ ] Writing readable code: naming, function length, single responsibility
- [ ] Avoiding deep nesting — early returns, guard clauses
- [ ] Pure functions and minimizing side effects
- [ ] Immutability patterns — why mutating state is dangerous
- [ ] DRY (Don't Repeat Yourself) — but not to the point of abstraction for its own sake

#### Tools

- [ ] ESLint — catching errors and enforcing style
- [ ] Prettier — automatic formatting
- [ ] Basic understanding of Babel — transpiling modern JS for older browsers
- [ ] Introduction to bundlers: what Webpack, Vite, and Rollup do

---

## What Comes After JavaScript

Once you're comfortable with this roadmap, the natural next steps depend on your direction:

| Path | What to Learn Next |
|---|---|
| **Frontend development** | React (or Vue/Angular/Svelte) |
| **Full-stack / backend** | Node.js, Express, databases |
| **TypeScript** | Types, interfaces, generics |
| **Advanced JS** | Compilers, runtime internals, performance |

> Start with React if your goal is a frontend job. It's the most in-demand skill and what most teams are hiring for.

---

## Common Mistakes That Slow Beginners Down

**1. Tutorial paralysis**
Watching video after video without writing any code. After each concept — stop, close the video, and rebuild it from memory.

**2. Moving on before understanding closures and `this`**
These two concepts appear everywhere. Blurry understanding of them will cause bugs in every project. Revisit them until they click.

**3. Skipping error handling**
Real code breaks. Code that handles errors gracefully is professional code. Don't write `try/catch` only when something already crashed.

**4. Using `var` and ignoring modern syntax**
Old tutorials still use `var`. Don't learn from them unless you understand why `let` and `const` exist.

**5. Building only to-do apps**
To-do apps teach you CRUD. They don't teach you asynchronous data, real API quirks, edge cases, or state management. After the basics — build something with a real API.

---

## Free Resources

### Official Docs

- [MDN JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide) — the most reliable reference
- [MDN JavaScript Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference) — look up any method or operator
- [javascript.info](https://javascript.info) — the best written tutorial for JavaScript, free and thorough

### Practice

- [Exercism — JavaScript track](https://exercism.org/tracks/javascript) — exercises with mentored feedback
- [Codewars](https://www.codewars.com) — problem-solving practice, sorted by difficulty
- [JavaScript30](https://javascript30.com) — 30 small projects in 30 days (free, by Wes Bos)
- [Frontend Mentor](https://www.frontendmentor.io) — real design challenges to build

### Interactive Roadmaps

- **[readytodev.pro/roadmaps/complete-javascript](https://readytodev.pro/roadmaps/complete-javascript)** — this roadmap with progress tracking, topic explanations, and curated resources

---

## Related Roadmaps

- [Frontend Developer Roadmap](https://github.com/readytodev-pro/frontend-developer-roadmap) — the full path from HTML to job-ready
- [React Developer Roadmap](https://readytodev.pro/roadmaps/react-developer) — next step after JavaScript
- [TypeScript Roadmap](https://readytodev.pro/roadmaps/typescript) — add types to your JavaScript

---

## Contributing

Found an error or a better way to explain something? Contributions are welcome.

See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines. Issues labeled `good first issue` are a good starting point.

---

## Did This Help You?

If this saved you time figuring out where to start — star the repository. It helps other beginners find it.

And for the full interactive version with progress tracking:

### [readytodev.pro/roadmaps/complete-javascript](https://readytodev.pro/roadmaps/complete-javascript)

---

**Stop looking for the perfect course. Start writing code.**

*Made with care by [ReadyToDev.Pro](https://readytodev.pro)*
