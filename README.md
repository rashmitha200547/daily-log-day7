# JavaScript Notes — Functions

## What is a function?

A function is a **reusable block of code** that does a specific job. Instead of writing the same code multiple times, you write it once inside a function and "call" it whenever needed.

**Analogy:** A function is like a coffee machine. You don't rebuild the machine every time you want coffee — you put in water + beans (inputs), press a button (call it), and get coffee out (output).

---

## 1. Function Declaration

```javascript
function greet(name) {
  return "Hello, " + name;
}

console.log(greet("Rashmitha")); // Hello, Rashmitha
```
- `function` keyword + name + `()` for parameters + `{}` for the code block
- **Hoisted** — you can call it before it appears in the file

## 2. Parameters vs Arguments

```javascript
function add(a, b) {   // a, b = PARAMETERS (placeholders)
  return a + b;
}
add(5, 10);             // 5, 10 = ARGUMENTS (actual values passed in)
```
Parameters are the *names* in the function definition, arguments are the *real values* sent when calling it.

## 3. Default Parameters

```javascript
function greet(name = "Guest") {
  return "Hello, " + name;
}
console.log(greet());        // Hello, Guest
console.log(greet("Priya")); // Hello, Priya
```
If no argument is passed, it falls back to the default.

## 4. Return Statement

```javascript
function square(n) {
  return n * n;   // sends value back to wherever the function was called
  console.log("this never runs"); // anything after return is dead code
}
```
A function without `return` gives back `undefined` by default.

```javascript
function greet(name) {
  console.log("Hello, " + name); // just logs, no return
}
let result = greet("Rashmitha");
console.log(result); // undefined — console.log doesn't hand anything back
```

## 5. Function Expression

```javascript
const greet = function(name) {
  return "Hi " + name;
};
```
A function stored in a variable. **NOT hoisted** — must be defined before it's called.

## 6. Anonymous Functions

A function with no name, usually used inline:
```javascript
setTimeout(function() {
  console.log("runs after 2 sec");
}, 2000);
```

## 7. Arrow Functions (modern, shorter syntax)

```javascript
// Old way
function add(a, b) { return a + b; }

// Arrow way
const add = (a, b) => a + b;
```
Rules: drop `function` keyword, add `=>` after parameters, and if it's a single `return` line, you can drop `{}` and `return` entirely.

## 8. Rest Parameters (`...`)

```javascript
function sum(...nums) {
  return nums.reduce((total, n) => total + n, 0);
}
sum(1, 2, 3); // 6
```
Collects any number of arguments into a real array.

## 9. Callback Functions

A function passed **as an argument** into another function (full deep-dive in separate notes file):
```javascript
function processUser(name, callback) {
  console.log("Processing " + name);
  callback();
}
processUser("Rashmitha", function() {
  console.log("Done!");
});
```

## 10. Higher-Order Functions

A function that **takes a function as input, or returns a function as output**.
```javascript
function multiplier(factor) {
  return function(num) {
    return num * factor;
  };
}
const double = multiplier(2);
console.log(double(5)); // 10
```

## 11. Closures

A closure = a function that **remembers** the variables from where it was created, even after the outer function has finished running.

```javascript
function outer() {
  let count = 0;
  return function() {
    count++;
    return count;
  };
}
const counter = outer();
console.log(counter()); // 1
console.log(counter()); // 2
```
**Analogy:** the inner function packs the outer variables into a backpack when it's created, and carries them around forever — even after `outer()` is done running.

## 12. IIFE (Immediately Invoked Function Expression)

A function that runs **immediately** after being defined, never called again:
```javascript
(function() {
  console.log("Runs once, right now");
})();
```
Used to create a private scope, avoid polluting global variables.

# JavaScript Notes — Callback Functions

## What is a callback function?

A callback is simply **a function passed into another function as an argument**, to be run later — either immediately after, or after some delay/event.

**Analogy:** Imagine ordering food for delivery. You don't sit by the door waiting — you give the delivery person your phone number (the callback) and say "call me when you arrive." You keep doing other things, and they "call back" when their job is done.

---

## 1. The Basic Pattern

```javascript
function processUser(name, callback) {
  console.log("Processing " + name);
  callback(); // the function passed in gets run HERE
}

processUser("Rashmitha", function() {
  console.log("Done!");
});

// Output:
// Processing Rashmitha
// Done!
```
`processUser` doesn't know or care what the callback actually does — it just knows: "call it when my job is finished."

## 2. Why callbacks exist — the real reason

JavaScript often needs to **wait** for something (a timer, a click, data loading) without freezing the whole page. Callbacks are how you say: *"don't block everything — just run this code later, once that thing happens."*

```javascript
console.log("1");
setTimeout(function() {
  console.log("2 (delayed)");
}, 1000);
console.log("3");

// Output order: 1, 3, 2 (delayed)
```
Notice "3" prints *before* "2" — JavaScript didn't pause and wait for the timer. It moved on, and ran the callback later when the timer finished. This is the foundation of **asynchronous** JavaScript.

## 3. Callbacks with Events (already used this!)

```javascript
document.getElementById('new').addEventListener('click', function() {
  console.log("Button was clicked!");
});
```
The function passed into `addEventListener` is a callback — the browser holds onto it and runs it **only when** the click actually happens. Could be 2 seconds from now, could be never.

## 4. Callbacks with Array Methods

Already being used without the formal name attached:

```javascript
let nums = [1, 2, 3, 4];

nums.map(function(n) {        // callback runs once per item
  return n * 2;
});

nums.filter(n => n % 2 === 0); // arrow function callback

nums.forEach(num => console.log(num)); // callback runs for each item
```
Every time a function is passed *into* `.map()`, `.filter()`, `.forEach()`, `.reduce()` — that's a callback.

## 5. Named function as a callback (not just anonymous)

Callbacks don't have to be written inline — a function defined elsewhere can be passed:

```javascript
function sayDone() {
  console.log("Done!");
}

processUser("Rashmitha", sayDone); // pass the function itself, no ()
```
**Important:** notice `sayDone` is passed **without** `()`. Writing `sayDone()` would call it immediately and pass its *result* — not the function itself.

## 6. A common beginner mistake

```javascript
// WRONG — runs immediately, doesn't wait for click
button.addEventListener('click', myFunction());

// RIGHT — passes the function itself, runs only on click
button.addEventListener('click', myFunction);
```

## 7. Callback Hell (just to recognize it — not to worry about yet)

When callbacks are nested inside callbacks inside callbacks, code gets hard to read:
```javascript
step1(function() {
  step2(function() {
    step3(function() {
      console.log("Finally done");
    });
  });
});
```
This is exactly the problem `Promises` and `async/await` were created to solve — a topic for later, once callbacks feel solid.

---

# JavaScript Notes — DOM (Document Object Model)

## What is the DOM?

When a browser loads HTML, it doesn't just "display text" — it builds a tree of objects in memory, one object per tag. That tree is the **DOM**. JavaScript can't touch the HTML file directly, but it CAN read and change this tree — and the browser instantly redraws the page to match.

**Analogy:** HTML is the blueprint of a house. The DOM is the actual house built from it, sitting in memory. JavaScript is the person inside the house who can open doors, repaint walls, or add new furniture — all without needing to redraw the blueprint.

---

## 1. Selecting Elements — "find the thing first"

```javascript
document.getElementById('newTaskInput');     // finds ONE element by id
document.querySelector('.tab');               // finds the FIRST match (any CSS selector)
document.querySelectorAll('.tab');             // finds ALL matches → returns a list (NodeList)
```

```javascript
const newTaskInputEl = document.getElementById('newTaskInput');
```
This says: "go find `<input id="newTaskInput">` in the real page and give me a reference to it." The variable IS that element — not a copy, the actual live thing.

`querySelectorAll` returns a NodeList — looks like an array, and you can `.forEach()` it:
```javascript
document.querySelectorAll('.tab').forEach(tab => {
  console.log(tab);
});
```

## 2. Reading & Changing Content

```javascript
element.textContent = "Hello";   // sets plain text (safe, no HTML parsing)
element.innerHTML = "<b>Hi</b>"; // sets HTML — can inject tags, but risky with user input
element.value;                    // for inputs — reads/sets what's typed inside
```

**Why `textContent` is safer than `innerHTML`:** if a user types `<script>` into an input and it's shoved into `innerHTML` directly, that's a security hole.
```javascript
function escapeHTML(str) {
  const div = document.createElement('div');
  div.textContent = str;   // forces it to be treated as plain text
  return div.innerHTML;    // now safe to insert
}
```

## 3. Changing Styles & Classes

```javascript
element.style.color = "red";          // inline style, one property at a time
element.classList.add('active');      // add a CSS class
element.classList.remove('active');   // remove a class
element.classList.toggle('active');   // add if missing, remove if present
```
`classList` is almost always better than `.style` — the design lives in CSS, and JS just flips classes on/off:
```javascript
document.body.classList.toggle('dark'); // dark mode toggle
```

## 4. Creating New Elements

```javascript
const li = document.createElement('li');  // 1. create — exists only in memory
li.textContent = "Buy milk";                // 2. fill it with content
taskListEl.appendChild(li);                 // 3. attach — NOW it's visible on the page
```
Three-step pattern, always in this order. Skip step 3 and nothing shows up — the element exists, but it's floating in memory, not attached to the visible page.

## 5. Removing Elements

```javascript
element.remove();              // removes itself directly
parent.removeChild(element);   // older way — removes a specific child
```

## 6. Events — "when something happens, do something"

```javascript
element.addEventListener('click', function() {
  console.log("Clicked!");
});
```
Two styles:
```html
<button onclick="addTask()">+ Add</button>  <!-- inline, in HTML -->
```
```javascript
document.getElementById('new').addEventListener('click', focusAddInput); // in JS
```
`addEventListener` keeps HTML clean and allows multiple listeners on the same element (inline `onclick` only allows one).

**Common events:** `'click'`, `'input'` (fires every keystroke), `'keypress'`/`'keydown'`, `'submit'`, `'change'` (fires when a checkbox/dropdown changes and loses focus).

## 7. The Event Object

```javascript
input.addEventListener('keypress', function(event) {
  if (event.key === 'Enter') {
    addTask();
  }
});
```
The browser automatically hands the function an `event` object. `event.key` tells you exactly which key was pressed.

## 8. Traversing the Tree

```javascript
element.parentElement;          // the element's container
element.children;                // its direct child elements
element.nextElementSibling;      // the element right after it
element.previousElementSibling;  // the element right before it
```
Example — finding text without giving it an `id`:
```javascript
const panelTitleEl = document.querySelector('.h22');
const taskCountEl = panelTitleEl.nextElementSibling; // the <p> right after it
```

## 9. Attributes

```javascript
element.getAttribute('data-status');         // read a custom attribute
element.setAttribute('data-status', 'done'); // set it
element.hasAttribute('disabled');            // check if it exists
```

---



