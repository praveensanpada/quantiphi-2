# 02_JavaScript_Node_React_Master.md

# JavaScript, Node.js, Express.js, React.js, and TypeScript Master Guide

This document is designed to prepare a Software Engineer with 5+ years of experience for interviews in JavaScript, Node.js, React, TypeScript, Full Stack, Backend, Senior Software Engineer, Staff Engineer, AI Engineering, and Quantiphi-style roles.

> Goal: Use this as a comprehensive, single-source preparation guide for modern JavaScript engineering interviews and production-ready development.

---

## Table of Contents

1. JavaScript Fundamentals
2. Variables
3. Data Types
4. Operators
5. Functions
6. Objects
7. Arrays
8. Asynchronous JavaScript
9. Event Loop
10. Advanced JavaScript
11. TypeScript
12. Node.js
13. Express.js
14. React.js
15. Full Stack Integration
16. JavaScript Coding Questions
17. Interview Questions
18. Production Case Studies
19. Cheat Sheet
20. Final Revision Notes

---

## 1. JavaScript Fundamentals

### Definition
JavaScript is a high-level, interpreted, dynamically typed language primarily used for web development, but now widely used in backend, desktop, mobile, and automation ecosystems.

### Why it exists
JavaScript exists to make interactive web pages possible. It evolved into a general-purpose language because of its ubiquity in browsers and later the Node.js ecosystem.

### Why it is important
JavaScript powers frontend interactivity, modern SPA frameworks, APIs, mobile apps, desktop apps, and backend services. It is one of the most important languages in software engineering.

### Internal Working
JavaScript code is parsed into an abstract syntax tree (AST), then executed by a runtime engine such as V8 or SpiderMonkey. The engine handles parsing, optimization, memory management, and execution.

### Execution Flow
1. Source code is parsed
2. AST is created
3. Bytecode or machine code is generated
4. The engine executes the program using the call stack, heap, and event loop

### Memory Representation
```text
Variable -> Reference -> Heap Object
```

### Architecture Diagram
```mermaid
flowchart LR
    A[JavaScript Source] --> B[Parser]
    B --> C[AST]
    C --> D[Interpreter / JIT Compiler]
    D --> E[Machine Code / Bytecode]
    E --> F[Execution Context]
```

### Syntax
```javascript
console.log("Hello, JavaScript")
```

### Complete Explanation
JavaScript is a multi-paradigm language supporting procedural, functional, and object-oriented programming. It is dynamically typed and uses prototypes instead of class-based inheritance in its core model.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Form validation
- Dynamic UI updates
- REST API calls
- Server-side services in Node.js

### Production Use Cases
- Web applications
- Single-page applications
- API backends
- Build automation scripts

### Advantages
- Runs in every browser
- Huge ecosystem
- Full-stack capabilities
- Rapid development

### Disadvantages
- Can be quirky with type coercion
- Asynchronous behavior may be complex
- Performance can be inconsistent for CPU-heavy tasks

### Best Practices
- Use strict mode
- Follow consistent coding style
- Prefer modern syntax and features
- Use linting and formatting

### Common Mistakes
- Not understanding `this`
- Using global variables unnecessarily
- Forgetting async handling

### Performance Considerations
- Avoid unnecessary DOM manipulation
- Use efficient data structures
- Profile before optimizing

### Time Complexity
N/A

### Space Complexity
N/A

### Comparison Table

| Aspect | JavaScript |
|---|---|
| Runtime | Browser, Node.js |
| Paradigm | Multi-paradigm |
| Typing | Dynamic |
| Execution | Interpreted + JIT |
| Main Use | Web + Backend |

### Frequently Asked Interview Questions
- What is JavaScript?
- What is the difference between JavaScript and Java?
- What is the role of the JavaScript engine?

### Senior-Level Interview Questions
- How does JavaScript execute code at runtime?
- What are the trade-offs between interpreted and JIT-compiled execution?

### Production Scenarios
- Rendering dashboards in the browser
- Building APIs in Node.js

### Debugging Tips
- Use browser devtools and Node.js debugger
- Log execution order and values

### Edge Cases
- `NaN`
- `undefined` vs `null`
- Async timing issues

### Coding Examples
#### Example 1: Hello World
**Problem Statement:** Print a greeting message.

**Code**
```javascript
console.log("Hello, JavaScript")
```

**Step-by-step Explanation**
- `console.log` writes to the standard output stream.

**Output**
```text
Hello, JavaScript
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Explain the runtime model, event loop, and engine behavior clearly.

### Revision Notes
- JavaScript runs in runtimes like browsers and Node.js.

### Cheat Sheet
- `console.log`, `let`, `const`, `function`, `=>`

### Summary
JavaScript is the foundation of modern frontend and backend engineering.

---

## 1.1 History

### Definition
JavaScript was created in 1995 by Brendan Eich at Netscape and later standardized as ECMAScript.

### Why it exists
It was created to add interactivity to early web pages.

### Why it is important
The language’s evolution made it central to the web and modern application development.

### Internal Working
The language was initially simple but evolved with engines, specs, syntax, and runtime capabilities.

### Execution Flow
N/A

### Memory Representation
N/A

### Architecture Diagram
```text
1995 -> Netscape -> Mocha -> LiveScript -> JavaScript -> ECMAScript -> Modern JS
```

### Syntax
```javascript
// Legacy JS example
alert("Hello")
```

### Complete Explanation
JavaScript has moved from simple scripting to a full language used across the stack. Its expansion was fueled by browsers, the DOM, AJAX, SPAs, Node.js, and modern frameworks.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Web pages with form validation
- SPAs built with React
- Server-side apps using Node.js

### Production Use Cases
- Frontend apps
- Backend APIs
- CLI tools

### Advantages
- Ubiquitous and mature

### Disadvantages
- Legacy compatibility issues can survive

### Best Practices
- Avoid relying on old patterns where modern syntax exists

### Common Mistakes
- Using outdated browser APIs

### Performance Considerations
- Modern JS engines optimize heavily

### Time Complexity
N/A

### Space Complexity
N/A

### Comparison Table

| Era | Characteristic |
|---|---|
| Early | DOM scripting |
| Modern | Frameworks and Node.js |

### Frequently Asked Interview Questions
- Who created JavaScript?
- Why is ECMAScript important?

### Senior-Level Interview Questions
- How has JavaScript evolved into a full-stack language?

### Production Scenarios
- Migration from legacy scripts to modern modules and frameworks

### Debugging Tips
- Understand browser compatibility and runtime differences

### Edge Cases
- Legacy syntax support differences

### Coding Examples
#### Example 1: Legacy vs modern syntax
**Problem Statement:** Compare a simple alert with a modern console log.

**Code**
```javascript
alert("Hello")
console.log("Hello")
```

**Step-by-step Explanation**
- `alert()` is a browser API; `console.log()` is more flexible and commonly used in modern development.

**Output**
```text
Hello
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Mention historical context when discussing language evolution.

### Revision Notes
- JavaScript is standardized by ECMAScript.

### Cheat Sheet
- `alert` (legacy), `console.log` (modern)

### Summary
JavaScript’s history is essential to understanding why the ecosystem looks the way it does today.

---

## 1.2 ECMAScript

### Definition
ECMAScript is the specification that standardizes JavaScript.

### Why it exists
It ensures consistency across engines and implementations.

### Why it is important
ECMAScript ensures that JavaScript behaves consistently across browsers and runtimes.

### Internal Working
The specification defines syntax, semantics, built-ins, and behavior.

### Execution Flow
N/A

### Memory Representation
N/A

### Architecture Diagram
```text
ECMA Committee -> ECMAScript Spec -> Engines (V8, SpiderMonkey, etc.)
```

### Syntax
```javascript
const value = 42
```

### Complete Explanation
JavaScript engines implement the ECMAScript standard. New features are introduced via ECMAScript versions such as ES6, ES2015, ES2020, and beyond.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- `let` and `const`
- Arrow functions
- `Promise`

### Production Use Cases
- Cross-runtime compatibility
- Polyfills and transpilation

### Advantages
- Standardization
- Predictable language behavior

### Disadvantages
- Implementations may lag behind the spec

### Best Practices
- Use transpilers for older environments

### Common Mistakes
- Assuming all environments support the latest syntax

### Performance Considerations
- Modern engines optimize new syntax better

### Time Complexity
N/A

### Space Complexity
N/A

### Comparison Table

| Term | Description |
|---|---|
| JavaScript | The language |
| ECMAScript | The standard |

### Frequently Asked Interview Questions
- What is ECMAScript?
- Why do we need a standard for JavaScript?

### Senior-Level Interview Questions
- How do transpilers bridge spec differences between runtimes?

### Production Scenarios
- Supporting older browsers with Babel

### Debugging Tips
- Use Babel and polyfills when needed

### Edge Cases
- Syntax not supported by older browsers

### Coding Examples
#### Example 1: ES6 features
**Problem Statement:** Use `const` and arrow function syntax.

**Code**
```javascript
const greet = (name) => `Hello, ${name}`
console.log(greet("Alex"))
```

**Step-by-step Explanation**
- The arrow function is an ES6 feature that returns a string template.

**Output**
```text
Hello, Alex
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Mention that modern JavaScript relies on ECMAScript standards.

### Revision Notes
- ECMAScript defines the JavaScript standard.

### Cheat Sheet
- ES6+ features: `let`, `const`, `=>`, template literals, classes, modules

### Summary
ECMAScript provides the specification that modern JavaScript engines implement.

---

## 1.3 JavaScript Engine

### Definition
A JavaScript engine is software that executes JavaScript code.

### Why it exists
It translates JavaScript into something the machine can run.

### Why it is important
The engine determines performance, optimization, memory behavior, and compatibility.

### Internal Working
The engine parses source code, creates an AST, compiles to bytecode or machine code, and executes it with JIT optimization.

### Execution Flow
```text
Source -> Parse -> Optimize -> Execute
```

### Memory Representation
```text
Heap and call stack are used by the engine at runtime
```

### Architecture Diagram
```text
JS Source -> Parser -> AST -> Interpreter/JIT -> Native Code -> Runtime
```

### Syntax
```javascript
console.log("engine")
```

### Complete Explanation
Popular engines include V8, SpiderMonkey, JavaScriptCore, and Chakra. These engines optimize hot code paths and manage memory.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Chrome uses V8
- Firefox uses SpiderMonkey
- Safari uses JavaScriptCore

### Production Use Cases
- Browser rendering and script execution
- Node.js runtime performance

### Advantages
- Fast execution
- JIT optimizations

### Disadvantages
- Engine-specific quirks can exist

### Best Practices
- Write code that is portable and well-tested

### Common Mistakes
- Relying on engine-specific behavior

### Performance Considerations
- JIT compilation helps hot paths

### Time Complexity
N/A

### Space Complexity
N/A

### Comparison Table

| Engine | Environment |
|---|---|
| V8 | Chrome, Node.js |
| SpiderMonkey | Firefox |
| JavaScriptCore | Safari |

### Frequently Asked Interview Questions
- What does a JavaScript engine do?
- What is JIT compilation?

### Senior-Level Interview Questions
- How do engines optimize runtime performance?

### Production Scenarios
- Interpreting and optimizing scripts in browsers and Node.js

### Debugging Tips
- Use profiler tools and runtime logs

### Edge Cases
- Memory pressure and deoptimization

### Coding Examples
#### Example 1: Simple script execution
**Problem Statement:** Run a short JavaScript program.

**Code**
```javascript
console.log(1 + 2)
```

**Step-by-step Explanation**
- The engine parses the expression and outputs the result.

**Output**
```text
3
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Mention parsing, optimization, and execution when answering.

### Revision Notes
- Engines execute JavaScript and optimize performance.

### Cheat Sheet
- V8, SpiderMonkey, JavaScriptCore

### Summary
The JavaScript engine is the runtime core behind every JavaScript application.

---

## 1.4 V8 Engine

### Definition
V8 is Google’s high-performance JavaScript engine used in Chrome and Node.js.

### Why it exists
It provides fast startup, efficient execution, and improved performance for JavaScript applications.

### Why it is important
V8 is important because it powers a large portion of modern web and server-side JavaScript.

### Internal Working
V8 parses JS to an AST, generates machine code after optimization, and uses a garbage collector.

### Execution Flow
```text
Source -> Ignition Interpreter -> TurboFan Optimizer -> Machine Code
```

### Memory Representation
```text
Heap + Call Stack + Object Space
```

### Architecture Diagram
```text
JS Code -> Parser -> Ignition -> TurboFan -> Native Code
```

### Syntax
```javascript
console.log("V8")
```

### Complete Explanation
V8 uses JIT compilation and sophisticated optimization to accelerate hot code paths. It also manages object memory and garbage collection.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Chrome browser execution
- Node.js runtime execution

### Production Use Cases
- High-performance web apps
- Backend services on Node.js

### Advantages
- Excellent performance
- Mature ecosystem

### Disadvantages
- Complex internals

### Best Practices
- Write predictable code and avoid unnecessary allocations

### Common Mistakes
- Assuming all engines behave identically

### Performance Considerations
- JIT optimization improves repeated code paths

### Time Complexity
N/A

### Space Complexity
N/A

### Comparison Table

| Engine | Use |
|---|---|
| V8 | Chrome, Node.js |
| SpiderMonkey | Firefox |

### Frequently Asked Interview Questions
- What is V8?
- Why is V8 important for Node.js?

### Senior-Level Interview Questions
- How does V8 optimize code execution?

### Production Scenarios
- Performance tuning of Node.js services

### Debugging Tips
- Use profiler tools to inspect hot paths

### Edge Cases
- Performance regressions due to object churn

### Coding Examples
#### Example 1: V8-friendly code
**Problem Statement:** Write a simple loop that V8 can optimize well.

**Code**
```javascript
let sum = 0
for (let i = 0; i < 1000; i++) {
  sum += i
}
console.log(sum)
```

**Step-by-step Explanation**
- The loop uses simple numeric operations that are easy to optimize.

**Output**
```text
499500
```

**Complexity Analysis**
- Time: O(n)
- Space: O(1)

### Interview Tips
- Emphasize that modern engines optimize loops and simple operations heavily.

### Revision Notes
- V8 is a fast JIT engine used by Node.js and Chrome.

### Cheat Sheet
- V8 = fast JS engine

### Summary
V8 is one of the key reasons JavaScript can perform well in production systems.

---

## 1.5 SpiderMonkey

### Definition
SpiderMonkey is Mozilla’s JavaScript engine used in Firefox.

### Why it exists
It provides browser execution for Firefox and supports the ECMAScript standard.

### Why it is important
It is important because it enables the Firefox ecosystem and contributes to cross-browser compatibility.

### Internal Working
SpiderMonkey parses JavaScript, uses a JIT compiler, and performs garbage collection.

### Execution Flow
```text
Source -> Parse -> Compile -> Execute
```

### Memory Representation
```text
Heap + GC
```

### Architecture Diagram
```text
JS Source -> Parser -> Interpreter/JIT -> Native Code
```

### Syntax
```javascript
console.log("SpiderMonkey")
```

### Complete Explanation
SpiderMonkey is a mature engine with modern optimization support and is used by Firefox.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Firefox browser runtime

### Production Use Cases
- Cross-browser validation

### Advantages
- Standards-compliant behavior

### Disadvantages
- Browser-specific differences still exist

### Best Practices
- Test in multiple browsers

### Common Mistakes
- Ignoring browser compatibility

### Performance Considerations
- Modern versions optimize well but may vary by browser

### Time Complexity
N/A

### Space Complexity
N/A

### Comparison Table

| Engine | Browser |
|---|---|
| V8 | Chrome |
| SpiderMonkey | Firefox |

### Frequently Asked Interview Questions
- What is SpiderMonkey?
- How does it differ from V8?

### Senior-Level Interview Questions
- Why is cross-engine compatibility important in frontend engineering?

### Production Scenarios
- Testing feature availability in different browsers

### Debugging Tips
- Use browser-specific devtools and polyfills

### Edge Cases
- Feature support differences

### Coding Examples
#### Example 1: Browser-safe logging
**Problem Statement:** Print a message in a browser environment.

**Code**
```javascript
console.log("Hello from the browser")
```

**Step-by-step Explanation**
- `console.log` works in modern browsers and Node.js.

**Output**
```text
Hello from the browser
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Mention that browser engines implement the same language differently at runtime.

### Revision Notes
- SpiderMonkey is Mozilla’s JS engine.

### Cheat Sheet
- Firefox = SpiderMonkey

### Summary
SpiderMonkey is important for understanding browser compatibility and runtime diversity.

---

## 1.6 JavaScript Runtime

### Definition
A JavaScript runtime provides the environment in which JavaScript code executes.

### Why it exists
It provides APIs, event handling, memory management, and execution context.

### Why it is important
Different runtimes expose different capabilities, such as the DOM in browsers and the filesystem in Node.js.

### Internal Working
The runtime combines the engine with built-in APIs and event mechanisms.

### Execution Flow
```text
JS Code -> Engine -> Runtime APIs -> Events/Callbacks
```

### Memory Representation
```text
Runtime Objects + Engine Memory
```

### Architecture Diagram
```text
JavaScript Runtime = Engine + APIs + Event Loop + Memory
```

### Syntax
```javascript
console.log(typeof window)
```

### Complete Explanation
Browsers provide DOM, BOM, and event APIs. Node.js provides the fs, http, and stream modules. The runtime shapes what the language can do.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Browser runtime for web pages
- Node.js runtime for servers

### Production Use Cases
- Frontend apps, backend services, automation scripts

### Advantages
- Environment-specific capabilities
- Rich ecosystems

### Disadvantages
- Runtime differences can complicate development

### Best Practices
- Use abstraction layers for cross-runtime code when needed

### Common Mistakes
- Assuming browser APIs exist in Node.js

### Performance Considerations
- Runtime APIs can be a bottleneck if used improperly

### Time Complexity
N/A

### Space Complexity
N/A

### Comparison Table

| Runtime | Typical APIs |
|---|---|
| Browser | DOM, fetch, WebSocket |
| Node.js | fs, http, child_process |

### Frequently Asked Interview Questions
- What is a JavaScript runtime?
- How is the browser runtime different from Node.js?

### Senior-Level Interview Questions
- How do runtime abstractions affect architecture design?

### Production Scenarios
- Building a universal web service with SSR or edge runtime logic

### Debugging Tips
- Check the available globals in the runtime

### Edge Cases
- Missing APIs in certain environments

### Coding Examples
#### Example 1: Check runtime APIs
**Problem Statement:** Determine whether `window` exists.

**Code**
```javascript
console.log(typeof window !== 'undefined')
```

**Step-by-step Explanation**
- In a browser, `window` exists; in Node.js, it does not.

**Output**
```text
true
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Distinguish runtime capabilities from language syntax.

### Revision Notes
- Runtimes provide environment-specific APIs.

### Cheat Sheet
- Browser runtime = DOM + events
- Node runtime = filesystem + networking

### Summary
The runtime determines the practical capabilities of JavaScript in a given environment.

---

## 1.7 Browser Architecture

### Definition
The browser architecture is the structure that allows a browser to render pages, run scripts, and manage resources.

### Why it exists
Browsers need layers for networking, rendering, JavaScript execution, storage, and security.

### Why it is important
Understanding browser architecture helps frontend engineers build performant and reliable web apps.

### Internal Working
Browsers include UI, browser engine, rendering engine, networking, JavaScript engine, storage, and security layers.

### Execution Flow
```text
User Input -> Browser UI -> Rendering Engine -> JS Engine -> DOM/CSSOM -> Display
```

### Memory Representation
```text
DOM + CSSOM + JS Heap + Cache
```

### Architecture Diagram
```mermaid
flowchart TD
    A[User Interface] --> B[Browser Engine]
    B --> C[Rendering Engine]
    C --> D[JavaScript Engine]
    C --> E[Networking]
    C --> F[Storage]
```

### Syntax
```javascript
document.getElementById("app")
```

### Complete Explanation
The browser parses HTML into the DOM, CSS into the CSSOM, and runs JavaScript to update the document. The rendering pipeline updates layout, paint, and composite stages.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Form submission and DOM updates
- SPA navigation

### Production Use Cases
- Performance tuning
- SEO and hydration considerations

### Advantages
- Rich UI capabilities

### Disadvantages
- Cross-browser differences

### Best Practices
- Minimize layout thrashing
- Use efficient rendering strategies

### Common Mistakes
- Overly expensive DOM operations

### Performance Considerations
- Repaint and reflow can be expensive

### Time Complexity
N/A

### Space Complexity
N/A

### Comparison Table

| Layer | Responsibility |
|---|---|
| Rendering Engine | Build DOM/CSSOM and paint |
| JS Engine | Run JavaScript |
| Storage | Save cookies/localStorage/cache |

### Frequently Asked Interview Questions
- What is the DOM?
- What is the difference between DOM and CSSOM?

### Senior-Level Interview Questions
- How does the browser render a page and why does performance matter?

### Production Scenarios
- Optimizing rendering for large dashboards

### Debugging Tips
- Use Performance panel in browser devtools

### Edge Cases
- Layout thrashing and heavy re-renders

### Coding Examples
#### Example 1: DOM access
**Problem Statement:** Select an element by ID.

**Code**
```javascript
const el = document.getElementById("app")
console.log(el)
```

**Step-by-step Explanation**
- The DOM API finds the element in the document tree.

**Output**
```text
<html element>
```

**Complexity Analysis**
- Time: O(n) in general for document traversal
- Space: O(1)

### Interview Tips
- Explain browser rendering and JavaScript execution interplay.

### Revision Notes
- Browsers combine layout, rendering, storage, and JS execution.

### Cheat Sheet
- DOM, CSSOM, rendering pipeline

### Summary
Browser architecture matters because frontend performance and user experience depend on it.

---

## 1.8 Node.js Runtime

### Definition
Node.js is a runtime that executes JavaScript outside the browser using the V8 engine and a non-blocking I/O model.

### Why it exists
It enables JavaScript to build scalable backend applications and CLI tools.

### Why it is important
Node.js is essential for full-stack JavaScript development and highly concurrent network services.

### Internal Working
Node.js uses V8 for JS execution and the libuv library for asynchronous I/O, the event loop, and threading helpers.

### Execution Flow
```text
JS Code -> V8 -> libuv -> OS/I/O -> Event Loop
```

### Memory Representation
```text
Heap + event loop + I/O buffers
```

### Architecture Diagram
```mermaid
flowchart TD
    A[JavaScript Code] --> B[V8 Engine]
    B --> C[libuv]
    C --> D[OS APIs / I/O]
    C --> E[Event Loop]
```

### Syntax
```javascript
console.log("Hello from Node")
```

### Complete Explanation
Node.js is not a browser; it has access to filesystem, networking, and child processes. Its event-driven model is ideal for high-concurrency I/O workloads.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- REST APIs
- WebSocket servers
- CLI tools
- Streaming services

### Production Use Cases
- Backend services
- Microservices
- Real-time apps

### Advantages
- Excellent for I/O-heavy apps
- Shared language across stack
- Strong ecosystem

### Disadvantages
- CPU-bound tasks can be slower than native code
- Callback complexity can increase

### Best Practices
- Use async APIs and streaming
- Avoid blocking the event loop
- Structure large apps cleanly

### Common Mistakes
- Blocking synchronous file reads
- Using too many CPU-heavy operations on the main thread

### Performance Considerations
- Use worker threads for CPU-bound tasks
- Use streams for large data

### Time Complexity
N/A

### Space Complexity
N/A

### Comparison Table

| Runtime | Strength |
|---|---|
| Browser | DOM + UI |
| Node.js | I/O + backend |

### Frequently Asked Interview Questions
- What is Node.js?
- Why is Node.js good for I/O-heavy applications?

### Senior-Level Interview Questions
- How does Node.js handle concurrency without threads for every task?

### Production Scenarios
- API servers, queue consumers, file processors

### Debugging Tips
- Inspect event loop behavior and slow operations

### Edge Cases
- Stalled event loop due to blocking code

### Coding Examples
#### Example 1: Node.js file read
**Problem Statement:** Read a file asynchronously.

**Code**
```javascript
const fs = require('fs')
fs.readFile('example.txt', 'utf8', (err, data) => {
  if (err) throw err
  console.log(data)
})
```

**Step-by-step Explanation**
- The file read is asynchronous; the callback runs once the data is available.

**Output**
```text
<file contents>
```

**Complexity Analysis**
- Time: O(n)
- Space: O(n)

### Interview Tips
- Emphasize the event-driven, non-blocking architecture.

### Revision Notes
- Node.js uses V8 plus libuv for backend execution.

### Cheat Sheet
- `fs`, `http`, `stream`, `events`

### Summary
Node.js enables JavaScript to be used effectively in server-side software engineering.

---

## 2. Variables

### Definition
Variables are named containers for values.

### Why it exists
They allow programs to store, reference, and update data.

### Why it is important
Variables are fundamental to all programming logic.

### Internal Working
JavaScript variables are binding names that reference values stored in memory.

### Execution Flow
N/A

### Memory Representation
```text
name -> value reference
```

### Architecture Diagram
```text
Variable Name -> Memory Location / Value
```

### Syntax
```javascript
let name = "Alice"
const age = 30
var count = 1
```

### Complete Explanation
JavaScript has `var`, `let`, and `const`. `var` is function-scoped and hoisted; `let` and `const` are block-scoped and hoisted into TDZ.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Storing user input
- Tracking state in components
- Holding API response data

### Production Use Cases
- State management
- Request handling
- Configuration values

### Advantages
- Flexible and expressive

### Disadvantages
- `var` can lead to confusion due to hoisting and scope

### Best Practices
- Prefer `const` by default
- Use `let` when reassignment is needed
- Avoid `var` in modern code

### Common Mistakes
- Using `var` in modern codebases
- Accessing variables before declaration

### Performance Considerations
- Variable declarations are cheap; scope issues matter more for readability and correctness

### Time Complexity
- O(1) for access

### Space Complexity
- O(1)

### Comparison Table

| Keyword | Scope | Reassignable | Hoisting |
|---|---|---|---|
| `var` | Function | Yes | Yes |
| `let` | Block | Yes | Yes, TDZ |
| `const` | Block | No | Yes, TDZ |

### Frequently Asked Interview Questions
- What is the difference between `var`, `let`, and `const`?
- What is hoisting?
- What is the TDZ?

### Senior-Level Interview Questions
- How do scoping rules affect code maintainability and debugging?

### Production Scenarios
- Managing state inside functions and components

### Debugging Tips
- Use `console.log` and `typeof`

### Edge Cases
- Accessing variables before initialization

### Coding Examples
#### Example 1: Scope difference
**Problem Statement:** Show the difference between `var` and `let`.

**Code**
```javascript
if (true) {
  var x = 1
  let y = 2
}
console.log(x)
console.log(y)
```

**Step-by-step Explanation**
- `var` is function-scoped, so it is accessible outside the block.
- `let` is block-scoped and not accessible outside.

**Output**
```text
1
ReferenceError: y is not defined
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Be clear about scope and hoisting behavior.

### Revision Notes
- `const` is for immutable bindings; `let` for mutable bindings; `var` is legacy.

### Cheat Sheet
- `const` > `let` > `var`

### Summary
Variables are the building blocks of JavaScript programs and must be used with proper scope discipline.

---

## 3. Data Types

### Definition
Data types describe the kind of values a variable can hold.

### Why it exists
Types help the language define valid operations and memory behavior.

### Why it is important
Understanding types is fundamental for correctness and debugging.

### Internal Working
JavaScript has primitive types and reference types. Primitives are stored by value; objects and arrays are stored by reference.

### Execution Flow
N/A

### Memory Representation
```text
Primitive -> value stored directly
Object -> reference to heap object
```

### Architecture Diagram
```text
Primitive Values
  ├── Number
  ├── BigInt
  ├── Boolean
  ├── String
  ├── Null
  ├── Undefined
  └── Symbol
Reference Values
  ├── Object
  ├── Array
  ├── Map
  ├── Set
  ├── Date
  └── RegExp
```

### Syntax
```javascript
const num = 10
const obj = { name: "A" }
```

### Complete Explanation
JavaScript has primitive types and reference types. Reference types are objects that can contain properties and methods.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Numeric IDs
- User objects
- Arrays of products
- Dates and regex matching

### Production Use Cases
- API payloads
- Configuration storage
- Data transformation

### Advantages
- Flexible and expressive

### Disadvantages
- Dynamic typing can hide bugs

### Best Practices
- Use `typeof` carefully
- Use TypeScript for stronger contracts

### Common Mistakes
- Confusing `null` and `undefined`
- Assuming objects are copied by value

### Performance Considerations
- Objects and arrays have more overhead than primitives

### Time Complexity
- Primitive access: O(1)
- Object property lookup: O(1) average

### Space Complexity
- O(1) for primitives, O(n) for collections

### Comparison Table

| Type | Primitive/Reference | Mutable |
|---|---|---|
| Number | Primitive | No |
| BigInt | Primitive | No |
| Boolean | Primitive | No |
| String | Primitive | No |
| Null | Primitive | No |
| Undefined | Primitive | No |
| Symbol | Primitive | No |
| Object | Reference | Yes |
| Array | Reference | Yes |
| Map | Reference | Yes |
| Set | Reference | Yes |
| Date | Reference | Yes |
| RegExp | Reference | Yes |

### Frequently Asked Interview Questions
- What is the difference between primitive and reference types?
- What is `typeof null`?
- How does JavaScript store objects in memory?

### Senior-Level Interview Questions
- How do object references affect mutation and copying behavior?

### Production Scenarios
- Working with API payloads and state containers

### Debugging Tips
- Use `console.log` and `Object.keys`

### Edge Cases
- `NaN`, `Infinity`, object reference equality

### Coding Examples
#### Example 1: Primitive vs reference
**Problem Statement:** Show how primitives and objects are stored differently.

**Code**
```javascript
let a = 10
let b = a
b = 20
console.log(a, b)

let obj1 = { name: "A" }
let obj2 = obj1
obj2.name = "B"
console.log(obj1.name)
```

**Step-by-step Explanation**
- Primitive values are copied by value.
- Objects are copied by reference.

**Output**
```text
10 20
B
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Mention that objects share references unless copied.

### Revision Notes
- Primitives are copied by value; objects are copied by reference.

### Cheat Sheet
- `typeof`, `Object.keys`, `Array.isArray`

### Summary
Data types define how values behave and how memory is handled.

---

### 3.1 Number

### Definition
`Number` represents numeric values, including integers and floats.

### Why it exists
It supports arithmetic and comparisons.

### Why it is important
Numbers underpin calculations, counters, metrics, IDs, and finance-related logic.

### Internal Working
Numbers are stored as IEEE-754 double-precision floating-point values.

### Execution Flow
N/A

### Memory Representation
```text
64-bit floating point representation
```

### Architecture Diagram
```text
Number -> IEEE-754 bits
```

### Syntax
```javascript
const num = 42
```

### Complete Explanation
JavaScript numbers support common arithmetic operations and special values like `NaN`, `Infinity`, and `-Infinity`.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Price calculations
- Timeouts
- Counters

### Production Use Cases
- Analytics
- Billing logic
- Pagination calculations

### Advantages
- Convenient and built-in

### Disadvantages
- Precision issues for decimal values

### Best Practices
- Use `BigInt` for very large integers
- Use decimal-safe libraries for money

### Common Mistakes
- Comparing floating-point numbers directly

### Performance Considerations
- Numbers are fast and simple

### Time Complexity
- O(1)

### Space Complexity
- O(1)

### Comparison Table

| Type | Example | Notes |
|---|---|---|
| Number | `42` | Standard numeric values |
| BigInt | `42n` | Arbitrary precision integers |

### Frequently Asked Interview Questions
- What is `NaN`?
- Why can floating-point numbers be imprecise?

### Senior-Level Interview Questions
- How would you handle precision in financial calculations?

### Production Scenarios
- Financial or scientific calculations

### Debugging Tips
- Use `Number.isNaN` and libraries like `decimal.js`

### Edge Cases
- `0.1 + 0.2`
- `Infinity`

### Coding Examples
#### Example 1: Floating point issue
**Problem Statement:** Show a common numbers precision issue.

**Code**
```javascript
console.log(0.1 + 0.2)
```

**Step-by-step Explanation**
- Binary floating-point math can produce surprising results.

**Output**
```text
0.30000000000000004
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Mention IEEE-754 and decimal precision concerns.

### Revision Notes
- Number is a floating-point type.

### Cheat Sheet
- `Number`, `parseInt`, `parseFloat`

### Summary
Numbers are core to JavaScript and should be handled carefully in production.

---

### 3.2 BigInt

### Definition
`BigInt` represents arbitrarily large integers.

### Why it exists
JavaScript needs a way to represent integers beyond the `Number` range.

### Why it is important
BigInt is useful for cryptography, IDs, and large mathematical values.

### Internal Working
BigInt stores integers as arbitrary-precision values.

### Execution Flow
N/A

### Memory Representation
```text
Arbitrary precision integer storage
```

### Architecture Diagram
```text
BigInt -> arbitrary-precision digits
```

### Syntax
```javascript
const big = 123456789012345678901234567890n
```

### Complete Explanation
`BigInt` values are created with a trailing `n` and can be used for arithmetic. They are not interchangeable with `Number` without conversion.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Large database IDs
- Cryptographic values
- Mathematical calculations

### Production Use Cases
- High-precision integer math
- Security algorithms

### Advantages
- Exact integer arithmetic beyond `Number.MAX_SAFE_INTEGER`

### Disadvantages
- Not compatible with all APIs and libraries without conversion

### Best Practices
- Use when values exceed safe integer limits

### Common Mistakes
- Mixing `BigInt` and `Number` in operations

### Performance Considerations
- BigInt can be slower than Number for very large values

### Time Complexity
- O(n) relative to number size

### Space Complexity
- O(n)

### Comparison Table

| Type | Example | Notes |
|---|---|---|
| Number | `42` | Limited safe integer range |
| BigInt | `42n` | Arbitrary precision |

### Frequently Asked Interview Questions
- What is `BigInt`?
- When would you use BigInt?

### Senior-Level Interview Questions
- Why is BigInt useful in cryptographic contexts?

### Production Scenarios
- Large-scale ID math and security-related computations

### Debugging Tips
- Check for type mismatches between `Number` and `BigInt`

### Edge Cases
- Overflow in Number vs BigInt correctness

### Coding Examples
#### Example 1: BigInt arithmetic
**Problem Statement:** Add large integers exactly.

**Code**
```javascript
const a = 9007199254740991n
const b = 1n
console.log(a + b)
```

**Step-by-step Explanation**
- `BigInt` handles the integer precisely.

**Output**
```text
9007199254740992n
```

**Complexity Analysis**
- Time: O(n)
- Space: O(n)

### Interview Tips
- Mention that BigInt is for exact integer arithmetic.

### Revision Notes
- Use BigInt for large integers beyond safe numeric range.

### Cheat Sheet
- `n` suffix for BigInt

### Summary
BigInt is essential when exact large integer math matters.

---

### 3.3 Boolean

### Definition
A boolean represents logical truth values: `true` or `false`.

### Why it exists
It enables conditional logic and branching.

### Why it is important
Booleans drive control flow, validation, feature flags, and permissions.

### Internal Working
Booleans are primitive values.

### Execution Flow
N/A

### Memory Representation
```text
true/false stored as primitive values
```

### Architecture Diagram
```text
Boolean -> truth value
```

### Syntax
```javascript
const isReady = true
```

### Complete Explanation
Booleans are used in `if` conditions and logical operators. In JavaScript, values such as `0`, `""`, `null`, `undefined`, and `NaN` are falsy.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Login state
- Feature toggles
- Validation results

### Production Use Cases
- Access control
- Business rules
- Conditional rendering

### Advantages
- Clear logic

### Disadvantages
- Overuse can hide intent

### Best Practices
- Prefer descriptive names such as `isAuthenticated`

### Common Mistakes
- Confusing truthy and falsy values

### Performance Considerations
- Very fast

### Time Complexity
- O(1)

### Space Complexity
- O(1)

### Comparison Table

| Value | Meaning |
|---|---|
| `true` | Truthy |
| `false` | Falsy |

### Frequently Asked Interview Questions
- What is a boolean?
- What are falsy values?

### Senior-Level Interview Questions
- How do truthy/falsy semantics affect API validation and frontend rendering?

### Production Scenarios
- Conditional UI and request logic

### Debugging Tips
- Log boolean values and conditions

### Edge Cases
- `[]` and `{}` are truthy

### Coding Examples
#### Example 1: Boolean condition
**Problem Statement:** Check whether a number is positive.

**Code**
```javascript
const n = 5
console.log(n > 0)
```

**Step-by-step Explanation**
- The comparison returns a boolean.

**Output**
```text
true
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Mention truthy/falsy and boolean logic clearly.

### Revision Notes
- Booleans are essential for branching.

### Cheat Sheet
- `true`, `false`, `&&`, `||`, `!`

### Summary
Boolean logic is central to application behavior.

---

### 3.4 String

### Definition
A string is a sequence of characters.

### Why it exists
It represents textual data such as names, messages, and JSON payloads.

### Why it is important
Strings are everywhere in web applications and APIs.

### Internal Working
Strings are stored as a sequence of UTF-16 code units in JavaScript.

### Execution Flow
N/A

### Memory Representation
```text
String -> sequence of characters
```

### Architecture Diagram
```text
String -> Characters -> UTF-16 code units
```

### Syntax
```javascript
const text = "Hello"
```

### Complete Explanation
Strings are immutable in JavaScript. Methods return new strings instead of mutating the original. Common operations include slicing, concatenation, splitting, trimming, and replacement.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- User names
- API responses
- HTML templates

### Production Use Cases
- Text processing
- Validation
- Logging

### Advantages
- Rich built-in methods
- Easy manipulation

### Disadvantages
- Immutability can create temporary strings

### Best Practices
- Use template literals for formatting
- Use `join()` for building many parts

### Common Mistakes
- Using `+` repeatedly in loops

### Performance Considerations
- Building large strings in a loop can be costly; use arrays and `join()`

### Time Complexity
- Access: O(1)
- Concatenation: O(n)
- Search: O(n)

### Space Complexity
- O(n)

### Comparison Table

| Operation | Cost |
|---|---|
| Index access | O(1) |
| Concatenation | O(n) |
| Split | O(n) |

### Frequently Asked Interview Questions
- Are strings mutable in JavaScript?
- What is the difference between single quotes, double quotes, and template literals?

### Senior-Level Interview Questions
- How do you handle large string processing efficiently?

### Production Scenarios
- API payload formatting, localization, parsing logs

### Debugging Tips
- Log with `JSON.stringify` when necessary

### Edge Cases
- Empty string, whitespace, Unicode characters

### Coding Examples
#### Example 1: Template literal
**Problem Statement:** Format a greeting message.

**Code**
```javascript
const name = "Alice"
console.log(`Hello, ${name}`)
```

**Step-by-step Explanation**
- Template literals interpolate variables into a string.

**Output**
```text
Hello, Alice
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Mention immutability and best practices for building strings.

### Revision Notes
- Strings are immutable sequences of characters.

### Cheat Sheet
- `.trim()`, `.split()`, `.join()`, `.slice()`, `.replace()`

### Summary
Strings are ubiquitous and critical in JavaScript development.

---

### 3.5 Null and Undefined

### Definition
`null` indicates an intentional absence of a value; `undefined` indicates a variable has been declared but not assigned.

### Why it exists
They distinguish uninitialized values from intentional emptiness.

### Why it is important
They are common sources of bugs and runtime surprises.

### Internal Working
Both are primitive values with special semantics.

### Execution Flow
N/A

### Memory Representation
```text
null -> empty reference-like sentinel
undefined -> uninitialized/absent value
```

### Architecture Diagram
```text
null vs undefined
```

### Syntax
```javascript
let a = null
let b
```

### Complete Explanation
`null` is often used when a value should intentionally be absent, while `undefined` occurs when no value has been given. `typeof null` returns `object`, which is a historical quirk.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Missing user profile field
- Uninitialized option values

### Production Use Cases
- API response handling
- Optional config values

### Advantages
- Expressive sentinel values

### Disadvantages
- Confusion between null and undefined can cause bugs

### Best Practices
- Prefer `undefined` for missing variables and `null` for intentional absence where appropriate
- Use strict checks where needed

### Common Mistakes
- Treating `null` and `undefined` as the same

### Performance Considerations
- Very cheap

### Time Complexity
- O(1)

### Space Complexity
- O(1)

### Comparison Table

| Value | Meaning |
|---|---|
| `null` | Intentional absence |
| `undefined` | Not initialized / no value |

### Frequently Asked Interview Questions
- What is the difference between `null` and `undefined`?
- Why does `typeof null` return `object`?

### Senior-Level Interview Questions
- How do you design APIs to handle missing values cleanly?

### Production Scenarios
- Optional fields in APIs and forms

### Debugging Tips
- Use `=== null` or `=== undefined` as appropriate

### Edge Cases
- `null` vs empty string vs `0`

### Coding Examples
#### Example 1: Check absence
**Problem Statement:** Distinguish between `null` and `undefined`.

**Code**
```javascript
let a = null
let b
console.log(a === null)
console.log(b === undefined)
```

**Step-by-step Explanation**
- `null` and `undefined` are different values, and strict equality shows that.

**Output**
```text
true
true
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Explain that these values are semantically different even though both indicate absence.

### Revision Notes
- `null` means intentional absence; `undefined` means not assigned.

### Cheat Sheet
- `null` vs `undefined`

### Summary
Understanding null and undefined is important for robust JavaScript code.

---

### 3.6 Symbol

### Definition
A `Symbol` is a unique primitive value used as an identifier.

### Why it exists
It helps create non-colliding property names and metadata keys.

### Why it is important
Symbols are useful for library and framework internals and avoiding collisions.

### Internal Working
Symbols are unique and immutable primitives.

### Execution Flow
N/A

### Memory Representation
```text
Symbol -> unique primitive identity
```

### Architecture Diagram
```text
Symbol -> unique key
```

### Syntax
```javascript
const id = Symbol("id")
```

### Complete Explanation
Symbols are created with `Symbol()` and are not equal to any other symbol. They can be used as object property keys.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Private-like object properties
- Library metadata keys

### Production Use Cases
- Framework internals
- Custom event keys

### Advantages
- Prevents collisions

### Disadvantages
- Not visible in normal enumeration by default

### Best Practices
- Use for internal metadata or non-enumerable attributes

### Common Mistakes
- Expecting symbols to be string-like

### Performance Considerations
- Very lightweight

### Time Complexity
- O(1)

### Space Complexity
- O(1)

### Comparison Table

| Type | Use |
|---|---|
| Symbol | Unique identifier |
| String | Human-readable key |

### Frequently Asked Interview Questions
- What is a Symbol?
- How is it different from a string key?

### Senior-Level Interview Questions
- Why are symbols useful for library design?

### Production Scenarios
- Metadata and internal object properties

### Debugging Tips
- Use `Object.getOwnPropertySymbols`

### Edge Cases
- Symbol collisions are impossible by design

### Coding Examples
#### Example 1: Symbol property
**Problem Statement:** Use a symbol as an object key.

**Code**
```javascript
const id = Symbol("id")
const user = { [id]: 101 }
console.log(user[id])
```

**Step-by-step Explanation**
- The symbol creates a unique property name.

**Output**
```text
101
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Mention their uniqueness and use in avoiding collisions.

### Revision Notes
- Symbols are unique primitive identifiers.

### Cheat Sheet
- `Symbol()`

### Summary
Symbols are a specialized primitive useful for avoiding property-name collisions.

---

### 3.7 Object

### Definition
An object is a collection of key-value pairs.

### Why it exists
Objects model structured data and related behavior.

### Why it is important
Objects are central to JavaScript applications, from configuration to DOM nodes to state.

### Internal Working
Objects are reference types backed by a dynamic set of properties.

### Execution Flow
N/A

### Memory Representation
```text
Object -> heap allocation -> property entries
```

### Architecture Diagram
```text
Object
  └── Properties/Methods
```

### Syntax
```javascript
const user = { name: "Alice", age: 30 }
```

### Complete Explanation
Objects support property access, method calls, spread, destructuring, inheritance via prototypes, and dynamic updates. They are mutable and can store nested values.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- User profiles
- Configuration objects
- Request payloads

### Production Use Cases
- Application state
- API responses
- Domain models

### Advantages
- Flexible and widely used

### Disadvantages
- Can be mutated unexpectedly

### Best Practices
- Prefer immutable patterns in state management
- Use `Object.freeze` or immutability libraries when appropriate

### Common Mistakes
- Mutating shared objects accidentally

### Performance Considerations
- Property access is generally fast; large object graphs can be expensive

### Time Complexity
- Access: O(1) average
- Lookup: O(1) average

### Space Complexity
- O(n)

### Comparison Table

| Structure | Purpose |
|---|---|
| Object | Key-value data |
| Array | Ordered list |
| Map | Key-value with object-like semantics |

### Frequently Asked Interview Questions
- What is an object in JavaScript?
- What is the difference between object and array?

### Senior-Level Interview Questions
- How do object references affect state management in React and Node.js?

### Production Scenarios
- State containers, config, API responses

### Debugging Tips
- Use `console.log` and `Object.keys`

### Edge Cases
- Nested objects and reference aliasing

### Coding Examples
#### Example 1: Object property access
**Problem Statement:** Read a property from an object.

**Code**
```javascript
const user = { name: "Alice" }
console.log(user.name)
```

**Step-by-step Explanation**
- The property `name` is accessed through dot notation.

**Output**
```text
Alice
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Mention prototypes and dynamic properties.

### Revision Notes
- Objects are mutable and central to JavaScript.

### Cheat Sheet
- `{}`, `.` and `[]` access, `Object.keys`, `Object.assign`

### Summary
Objects are core data structures in JavaScript and should be treated carefully in production code.

---

### 3.8 Array

### Definition
An array is an ordered list of values.

### Why it exists
It provides a built-in structure for storing sequences.

### Why it is important
Arrays are used in almost every JavaScript application.

### Internal Working
Arrays are objects with integer-like properties and a `length` property; they are implemented as dynamic arrays or specialized structures by the engine.

### Execution Flow
N/A

### Memory Representation
```text
Array -> indexed slots -> values
```

### Architecture Diagram
```text
Array
  ├── index 0
  ├── index 1
  └── length
```

### Syntax
```javascript
const nums = [1, 2, 3]
```

### Complete Explanation
Arrays support indexing, pushing, popping, slicing, iterating, sorting, mapping, filtering, reducing, and more. They are mutable and can hold elements of different types.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Lists of products
- Form input values
- API result arrays

### Production Use Cases
- Data transformation pipelines
- UI lists
- Request batching

### Advantages
- Flexible and familiar

### Disadvantages
- Not ideal for all data-processing workloads

### Best Practices
- Use `map/filter/reduce` for clarity
- Avoid mutating arrays while iterating

### Common Mistakes
- Using `for...in` for arrays
- Mutating while iterating

### Performance Considerations
- `push`/`pop` are efficient; `shift`/`unshift` are less so

### Time Complexity
- Access: O(1)
- Push/pop: O(1) amortized
- Insert/remove middle: O(n)
- Search: O(n)

### Space Complexity
- O(n)

### Comparison Table

| Operation | Cost |
|---|---|
| Access by index | O(1) |
| Push | O(1) amortized |
| Insert at front | O(n) |
| Search | O(n) |

### Frequently Asked Interview Questions
- What is the difference between array and object?
- Why is `push` efficient?

### Senior-Level Interview Questions
- When should you use arrays vs other data structures in production systems?

### Production Scenarios
- Rendering lists, processing batches, state management

### Debugging Tips
- Use `console.table` or `console.log`

### Edge Cases
- Sparse arrays, empty array, duplicate values

### Coding Examples
#### Example 1: Map over array
**Problem Statement:** Double each number in an array.

**Code**
```javascript
const nums = [1, 2, 3]
const doubled = nums.map(n => n * 2)
console.log(doubled)
```

**Step-by-step Explanation**
- `map()` transforms each element.

**Output**
```text
[2, 4, 6]
```

**Complexity Analysis**
- Time: O(n)
- Space: O(n)

### Interview Tips
- Mention array methods like `map`, `filter`, `reduce`.

### Revision Notes
- Arrays are ordered collections with rich built-in methods.

### Cheat Sheet
- `push`, `pop`, `shift`, `unshift`, `map`, `filter`, `reduce`

### Summary
Arrays are among the most frequently used data structures in JavaScript.

---

### 3.9 Map and WeakMap

### Definition
`Map` is a collection of key-value pairs with object keys and better semantics than plain objects in some cases. `WeakMap` is a Map that does not prevent garbage collection of its keys.

### Why it exists
They provide more flexible key structures than objects for many use cases.

### Why it is important
Maps are useful for caching, metadata, and keyed data. WeakMap is useful for private or temporary associations.

### Internal Working
Maps are implemented as hash tables or optimized collections.

### Execution Flow
N/A

### Memory Representation
```text
Map -> keys and values
WeakMap -> keys are weakly referenced
```

### Architecture Diagram
```text
Map / WeakMap
  └── key-value entries
```

### Syntax
```javascript
const map = new Map()
const weakMap = new WeakMap()
```

### Complete Explanation
`Map` preserves insertion order and allows any value to be a key. `WeakMap` keys must be objects and do not prevent garbage collection.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Caching computed values
- Metadata on objects

### Production Use Cases
- Memoization, object metadata, internal caching

### Advantages
- Flexible keys
- Better semantics than plain objects

### Disadvantages
- WeakMap has limited API and only object keys

### Best Practices
- Use `Map` for ordinary key-value storage
- Use `WeakMap` for temporary metadata

### Common Mistakes
- Treating `Map` like a plain object

### Performance Considerations
- Good for frequent key-based access

### Time Complexity
- Get/set/delete: O(1) average

### Space Complexity
- O(n)

### Comparison Table

| Structure | Keys | Weak References |
|---|---|---|
| Map | Any value | No |
| WeakMap | Objects only | Yes |

### Frequently Asked Interview Questions
- What is the difference between `Map` and `Object`?
- What is a `WeakMap`?

### Senior-Level Interview Questions
- Why would you use `WeakMap` for private state in frameworks?

### Production Scenarios
- Caching and temporary metadata

### Debugging Tips
- Inspect entries with `for...of`

### Edge Cases
- Non-object keys in WeakMap

### Coding Examples
#### Example 1: Map usage
**Problem Statement:** Store a value by a key.

**Code**
```javascript
const map = new Map()
map.set("age", 30)
console.log(map.get("age"))
```

**Step-by-step Explanation**
- A Map stores a value under a specific key.

**Output**
```text
30
```

**Complexity Analysis**
- Time: O(1) average
- Space: O(1)

### Interview Tips
- Mention that Maps preserve insertion order and support flexible key types.

### Revision Notes
- Use Map for ordinary key-value pairs and WeakMap for weakly referenced metadata.

### Cheat Sheet
- `new Map()`, `set()`, `get()`

### Summary
Maps provide modern, flexible key-value storage for JavaScript applications.

---

### 3.10 Set and WeakSet

### Definition
`Set` stores unique values; `WeakSet` stores weakly referenced objects and only objects.

### Why it exists
They provide easy deduplication and membership checks.

### Why it is important
Sets are useful for uniqueness and fast membership in many algorithms.

### Internal Working
Sets use hashing-like structures to maintain unique entries.

### Execution Flow
N/A

### Memory Representation
```text
Set -> unique values
WeakSet -> weakly referenced objects
```

### Architecture Diagram
```text
Set / WeakSet
  └── entries
```

### Syntax
```javascript
const set = new Set([1, 2, 2, 3])
```

### Complete Explanation
Sets automatically remove duplicates and support `add`, `has`, `delete`, and iteration.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Unique tags
- Deduplication of user IDs

### Production Use Cases
- Caching unique IDs
- Membership checks

### Advantages
- Easy uniqueness
- Good performance for membership checks

### Disadvantages
- WeakSet has limited API and only accepts objects

### Best Practices
- Use `Set` when you need uniqueness
- Use `WeakSet` for temporary object tracking

### Common Mistakes
- Expecting sets to preserve insertion order for all operations (they do, mostly)

### Performance Considerations
- Average O(1) for add/has/delete

### Time Complexity
- O(1) average

### Space Complexity
- O(n)

### Comparison Table

| Structure | Keeps Unique Values | Accepts Objects |
|---|---|---|
| Set | Yes | Yes |
| WeakSet | Yes | Objects only |

### Frequently Asked Interview Questions
- What is a `Set`?
- What is the difference between `Set` and `Array`?

### Senior-Level Interview Questions
- When would you choose `Set` over `Array` for large-scale processing?

### Production Scenarios
- Deduplication and membership filtering

### Debugging Tips
- Log values and check `has()`

### Edge Cases
- Duplicates and object references

### Coding Examples
#### Example 1: Remove duplicates
**Problem Statement:** Remove duplicates from an array.

**Code**
```javascript
const arr = [1, 2, 2, 3]
const unique = [...new Set(arr)]
console.log(unique)
```

**Step-by-step Explanation**
- The `Set` retains only unique values.

**Output**
```text
[1, 2, 3]
```

**Complexity Analysis**
- Time: O(n)
- Space: O(n)

### Interview Tips
- Mention that sets enforce uniqueness.

### Revision Notes
- Sets are useful for deduplication and membership checks.

### Cheat Sheet
- `new Set()`, `add`, `has`, `delete`

### Summary
Sets are powerful data structures for maintaining uniqueness and checking membership efficiently.

---

### 3.11 Date

### Definition
`Date` represents dates and times.

### Why it exists
It supports working with time and scheduling.

### Why it is important
Date handling is common in logging, scheduling, analytics, and billing.

### Internal Working
Dates are stored as timestamps in milliseconds since the Unix epoch.

### Execution Flow
N/A

### Memory Representation
```text
Date -> timestamp value
```

### Architecture Diagram
```text
Date -> timestamp -> local/UTC representation
```

### Syntax
```javascript
const now = new Date()
```

### Complete Explanation
`Date` objects support parsing, formatting, comparison, and timezone operations. Handling timezones correctly is often subtle.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Timestamps in logs
- Expiration dates
- Scheduling systems

### Production Use Cases
- Billing, analytics, reminders

### Advantages
- Standard built-in support

### Disadvantages
- Timezone handling can be tricky

### Best Practices
- Use UTC internally and convert to local time only where needed

### Common Mistakes
- Mixing local and UTC values inconsistently

### Performance Considerations
- Date operations are simple and usually not a bottleneck

### Time Complexity
- O(1)

### Space Complexity
- O(1)

### Comparison Table

| Type | Use |
|---|---|
| Date | Timestamps and time operations |
| Number | Numeric time values |

### Frequently Asked Interview Questions
- What is the difference between `Date` and timestamp?
- How do you manage timezones?

### Senior-Level Interview Questions
- How would you design reliable time handling in a distributed system?

### Production Scenarios
- Scheduling and analytics pipelines

### Debugging Tips
- Inspect `toISOString()` and timezone offsets

### Edge Cases
- DST and invalid dates

### Coding Examples
#### Example 1: Current timestamp
**Problem Statement:** Print the current time.

**Code**
```javascript
const now = new Date()
console.log(now.toISOString())
```

**Step-by-step Explanation**
- `toISOString()` returns an ISO-8601 string representation.

**Output**
```text
2026-08-03T00:00:00.000Z
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Mention time zone handling and UTC best practices.

### Revision Notes
- Dates should be handled with timezone awareness.

### Cheat Sheet
- `new Date()`, `toISOString()`, `getTime()`

### Summary
Date and time handling is critical for backend systems and user-facing applications.

---

### 3.12 RegExp

### Definition
`RegExp` is a regular expression object used for pattern matching.

### Why it exists
It provides a compact way to search, validate, and transform strings.

### Why it is important
Regular expressions are powerful for validation, parsing, and data extraction.

### Internal Working
Regex engines compile patterns and apply them against strings using backtracking or optimized algorithms.

### Execution Flow
N/A

### Memory Representation
```text
RegExp -> compiled pattern + flags
```

### Architecture Diagram
```text
Pattern -> Regex Engine -> Match Result
```

### Syntax
```javascript
const re = /ab+c/
```

### Complete Explanation
Regex can be used with `test()`, `match()`, `replace()`, and `split()` methods. They are efficient for validation and parsing, but can become hard to read if overused.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Email validation
- Log parsing
- URL matching

### Production Use Cases
- Input validation
- ETL transformation
- Search tools

### Advantages
- Concise and powerful

### Disadvantages
- Hard to read and debug when complex

### Best Practices
- Keep regex simple, add comments if necessary, or use parser libraries for complex cases

### Common Mistakes
- Overusing greedy quantifiers

### Performance Considerations
- Complex regex can be expensive

### Time Complexity
- Depends on pattern and input size

### Space Complexity
- Depends on pattern and match size

### Comparison Table

| Tool | Best Use |
|---|---|
| String methods | Simple parsing |
| RegExp | Pattern matching |

### Frequently Asked Interview Questions
- What is a regular expression?
- What is the difference between `match` and `test`?

### Senior-Level Interview Questions
- How do you debug performance issues caused by regex?

### Production Scenarios
- Form validation and log parsing

### Debugging Tips
- Test patterns incrementally and use online regex testers if needed

### Edge Cases
- Greedy matching, escaped characters

### Coding Examples
#### Example 1: Regex match
**Problem Statement:** Check whether a string contains a valid email pattern.

**Code**
```javascript
const email = "user@example.com"
console.log(/\S+@\S+\.\S+/.test(email))
```

**Step-by-step Explanation**
- The regex checks for a simple email-like format.

**Output**
```text
true
```

**Complexity Analysis**
- Time: O(n)
- Space: O(1)

### Interview Tips
- Explain that regex is powerful but should be used carefully.

### Revision Notes
- Regex is used for pattern matching and validation.

### Cheat Sheet
- `.test()`, `.match()`, `.replace()`

### Summary
Regular expressions are essential for text processing and validation.

---

## 4. Operators

### Definition
Operators perform actions on values and variables.

### Why it exists
They make expressions expressive and concise.

### Why it is important
Operators are used in calculations, conditionals, assignments, and logic.

### Internal Working
Operators are built into JavaScript semantics and often use internal runtime mechanisms.

### Execution Flow
N/A

### Memory Representation
N/A

### Architecture Diagram
```text
Expression -> Operator -> Result
```

### Syntax
```javascript
const sum = 1 + 2
const isValid = a > b
```

### Complete Explanation
JavaScript includes arithmetic, comparison, logical, assignment, spread, rest, nullish coalescing, optional chaining, and bitwise operators.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Calculating totals
- Checking conditions
- Spreading props into React components

### Production Use Cases
- Business logic
- Data transformation
- Component configuration

### Advantages
- Compact and expressive

### Disadvantages
- Precedence and truthy/falsy behavior can be confusing

### Best Practices
- Use parentheses in complex expressions
- Prefer explicit checks over tricky operator chains

### Common Mistakes
- Confusing `==` and `===`
- Misusing `&&` and `||`

### Performance Considerations
- Simple operator usage is negligible; complex chains reduce readability

### Time Complexity
- O(1)

### Space Complexity
- O(1)

### Comparison Table

| Operator | Example | Purpose |
|---|---|---|
| Arithmetic | `+`, `-`, `*` | Math |
| Comparison | `===`, `!==` | Compare |
| Logical | `&&`, `||`, `!` | Logic |
| Assignment | `=`, `+=` | Assign |
| Spread | `...arr` | Expand |
| Rest | `function(...args)` | Collect |
| Nullish | `??` | Fallback on `null`/`undefined` |
| Optional chaining | `obj?.prop` | Safe access |

### Frequently Asked Interview Questions
- What is the difference between `==` and `===`?
- What is the difference between `||` and `??`?

### Senior-Level Interview Questions
- How do operator semantics affect maintainability and debugging?

### Production Scenarios
- Complex conditions in business rules and UI state

### Debugging Tips
- Parenthesize expressions and log intermediate results

### Edge Cases
- `0`, `false`, `""`, `null`, `undefined`, `NaN`

### Coding Examples
#### Example 1: Nullish coalescing
**Problem Statement:** Use `??` to provide a fallback value.

**Code**
```javascript
const value = null
console.log(value ?? "default")
```

**Step-by-step Explanation**
- `??` returns the right-hand value only when the left is `null` or `undefined`.

**Output**
```text
default
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Be precise about `==` vs `===` and `||` vs `??`.

### Revision Notes
- Use `===` and `??` for safer code.

### Cheat Sheet
- `===`, `&&`, `||`, `??`, `?.`, `...`

### Summary
Operators are central to expressions and logic in JavaScript.

---

## 5. Functions

### Definition
Functions are reusable blocks of code.

### Why it exists
They enable modularity, abstraction, and reuse.

### Why it is important
Functions are the core of structured program design.

### Internal Working
Functions are defined and later invoked; they create execution contexts when called.

### Execution Flow
```text
Function defined -> Function called -> Execution context -> Return value
```

### Memory Representation
```text
Function object -> code + scope + closure
```

### Architecture Diagram
```text
Caller -> Function -> Return
```

### Syntax
```javascript
function add(a, b) {
  return a + b
}
```

### Complete Explanation
JavaScript supports function declarations, function expressions, arrow functions, anonymous functions, IIFEs, higher-order functions, callbacks, pure functions, closures, currying, partial application, memoization, and recursion.

### Parameters
- Inputs to the function

### Return Values
- A value or `undefined`

### Real-world Examples
- Event handlers
- Utility functions
- API route handlers

### Production Use Cases
- Business logic
- Data transformation
- Middleware

### Advantages
- Reusability, composability, readability

### Disadvantages
- Too many abstractions can hurt clarity

### Best Practices
- Keep functions small and focused
- Use clear names
- Avoid hidden side effects

### Common Mistakes
- Mutating external state unintentionally
- Overusing closures

### Performance Considerations
- Function calls have some overhead; optimize hot paths only if needed

### Time Complexity
- Depends on the function body

### Space Complexity
- Depends on the function body

### Comparison Table

| Type | Example | Use |
|---|---|---|
| Function declaration | `function f(){}` | Named reusable logic |
| Function expression | `const f = function(){}` | Assigned functions |
| Arrow function | `const f = () => {}` | Concise syntax |

### Frequently Asked Interview Questions
- What is the difference between function declaration and expression?
- What is a closure?
- What is a higher-order function?

### Senior-Level Interview Questions
- How do closures affect memory and encapsulation?

### Production Scenarios
- Middleware, request handlers, transformations

### Debugging Tips
- Log input values and behavior

### Edge Cases
- Missing arguments, default parameters, recursion depth

### Coding Examples
#### Example 1: Function declaration
**Problem Statement:** Create a function that adds two numbers.

**Code**
```javascript
function add(a, b) {
  return a + b
}
console.log(add(2, 3))
```

**Step-by-step Explanation**
- The function receives two inputs and returns their sum.

**Output**
```text
5
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Explain parameters, return values, and scope clearly.

### Revision Notes
- Functions are fundamental for organization and reuse.

### Cheat Sheet
- `function`, `return`, `=>`, `default parameters`, `rest` args

### Summary
Functions are essential for modular and maintainable code.

---

## 6. Objects

### Definition
Objects are collections of key-value pairs, often used to model structured data.

### Why it exists
They allow grouping related data and functionality.

### Why it is important
Objects are everywhere in JavaScript: configs, state, DOM nodes, and APIs.

### Internal Working
Objects are reference types with dynamic properties and prototype-based inheritance.

### Execution Flow
N/A

### Memory Representation
```text
Object -> property entries in heap
```

### Architecture Diagram
```text
Object
  └── Properties + Prototype
```

### Syntax
```javascript
const obj = { name: "Alice" }
```

### Complete Explanation
Objects support direct property access, computed properties, methods, destructuring, prototypes, and object creation techniques such as `Object.create`, `Object.assign`, `Object.freeze`, and `Object.seal`.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- User records
- Config objects
- React component props

### Production Use Cases
- State objects
- API payloads
- Service configs

### Advantages
- Flexible and expressive

### Disadvantages
- Shared references can create unintended mutations

### Best Practices
- Prefer immutable state patterns where possible
- Use `Object.freeze` for constants

### Common Mistakes
- Mutating shared objects accidentally

### Performance Considerations
- Property access is fast but object graphs can be costly to traverse

### Time Complexity
- Access O(1) average

### Space Complexity
- O(n)

### Comparison Table

| Technique | Purpose |
|---|---|
| `Object.assign` | Copy properties |
| `Object.create` | Create with custom prototype |
| `Object.freeze` | Prevent mutation |
| `Object.seal` | Prevent adding/removing properties |

### Frequently Asked Interview Questions
- What is a prototype?
- What is the difference between shallow copy and deep copy?
- What is the difference between `freeze` and `seal`?

### Senior-Level Interview Questions
- How do JavaScript’s prototype semantics affect framework internals and inheritance models?

### Production Scenarios
- State management and configuration objects

### Debugging Tips
- Inspect object shape and prototypes

### Edge Cases
- Deeply nested objects, circular references

### Coding Examples
#### Example 1: Shallow copy
**Problem Statement:** Create a shallow copy of an object.

**Code**
```javascript
const user = { name: "Alice", age: 30 }
const copy = { ...user }
console.log(copy)
```

**Step-by-step Explanation**
- The spread operator creates a shallow copy of the object.

**Output**
```text
{ name: 'Alice', age: 30 }
```

**Complexity Analysis**
- Time: O(n)
- Space: O(n)

### Interview Tips
- Be prepared to explain shallow vs deep copy.

### Revision Notes
- Objects support dynamic properties and prototype-based inheritance.

### Cheat Sheet
- `Object.assign`, `Object.create`, `Object.freeze`, spread syntax

### Summary
Objects are central to JavaScript and should be understood deeply for interview readiness.

---

## 7. Arrays

### Definition
Arrays are ordered collections of values.

### Why it exists
They provide a built-in mechanism for storing sequential data.

### Why it is important
Arrays power lists, UI rendering, pipelines, and data processing.

### Internal Working
Arrays are objects with indexed properties and a `length` property.

### Execution Flow
N/A

### Memory Representation
```text
Array -> slots -> values
```

### Architecture Diagram
```text
Array
  ├── 0
  ├── 1
  └── length
```

### Syntax
```javascript
const nums = [1, 2, 3]
```

### Complete Explanation
JavaScript arrays support important iteration methods like `map`, `filter`, `reduce`, `some`, `every`, `find`, `sort`, `flat`, and `flatMap`.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Todo lists
- Product cards
- Query results

### Production Use Cases
- UI lists, APIs, transformations

### Advantages
- Rich APIs
- Easy iteration

### Disadvantages
- Can be inefficient for some workloads compared to specialized structures

### Best Practices
- Use functional methods for clarity
- Avoid mutating arrays during loops

### Common Mistakes
- Using `for...in` on arrays
- Using `sort()` in place without understanding it mutates

### Performance Considerations
- `map/filter/reduce` are often fine; use `for` loops for extreme performance-critical code

### Time Complexity
- `map`: O(n)
- `filter`: O(n)
- `reduce`: O(n)

### Space Complexity
- O(n)

### Comparison Table

| Method | Purpose |
|---|---|
| `map` | Transform |
| `filter` | Select |
| `reduce` | Aggregate |
| `find` | First match |
| `some` | Any match |
| `every` | All match |

### Frequently Asked Interview Questions
- What is the difference between `map` and `forEach`?
- What is the difference between `filter` and `find`?

### Senior-Level Interview Questions
- When is it preferable to use iteration methods versus manual loops?

### Production Scenarios
- Data transformation pipelines, UI lists, analytics

### Debugging Tips
- Log intermediate transformations

### Edge Cases
- Empty arrays, sparse arrays, nested arrays

### Coding Examples
#### Example 1: Reduce to sum
**Problem Statement:** Sum all numbers in an array.

**Code**
```javascript
const nums = [1, 2, 3, 4]
const sum = nums.reduce((acc, n) => acc + n, 0)
console.log(sum)
```

**Step-by-step Explanation**
- `reduce` accumulates values into a running result.

**Output**
```text
10
```

**Complexity Analysis**
- Time: O(n)
- Space: O(1)

### Interview Tips
- Mention that functional array methods are declarative and often easier to read.

### Revision Notes
- Arrays have rich built-in methods for transformation and aggregation.

### Cheat Sheet
- `map`, `filter`, `reduce`, `find`, `some`, `every`, `sort`

### Summary
Arrays are indispensable for data processing and UI development.

---

## 8. Asynchronous JavaScript

### Definition
Asynchronous JavaScript allows code to continue executing while waiting for operations like network requests, timers, and file I/O.

### Why it exists
Asynchronous execution prevents blocking the main thread and improves responsiveness.

### Why it is important
Modern apps depend on async behavior for networking, timers, and user interactions.

### Internal Working
Async APIs use callbacks, promises, and the event loop to schedule work later.

### Execution Flow
```text
Call -> Schedule async work -> Continue -> Resolve later -> Continue
```

### Memory Representation
```text
Task + callback + promise state
```

### Architecture Diagram
```text
Main Thread -> Async API -> Callback Queue -> Event Loop -> Execution
```

### Syntax
```javascript
setTimeout(() => console.log("later"), 1000)
```

### Complete Explanation
JavaScript uses callbacks, promises, and `async/await` to represent asynchronous operations. Promises represent eventual values; `async/await` makes them easier to read.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Fetching data from APIs
- Reading files
- Delayed operations

### Production Use Cases
- Backend services
- SPA data fetching
- Real-time systems

### Advantages
- Non-blocking I/O
- Better responsiveness

### Disadvantages
- Harder to reason about if not handled carefully

### Best Practices
- Use `async/await` for readability
- Handle errors explicitly
- Avoid nested promises when possible

### Common Mistakes
- Unhandled promise rejections
- Callback hell

### Performance Considerations
- Async operations can be efficient, but too many may increase overhead

### Time Complexity
- Depends on operation

### Space Complexity
- Depends on operation

### Comparison Table

| Pattern | Use |
|---|---|
| Callback | Legacy simple async logic |
| Promise | Structured async operations |
| `async/await` | Readable async code |

### Frequently Asked Interview Questions
- What is the difference between synchronous and asynchronous code?
- What is a Promise?
- What is `async/await`?

### Senior-Level Interview Questions
- How do you structure large async flows without callback hell?

### Production Scenarios
- API fetching, queue processing, file operations

### Debugging Tips
- Log before and after async steps; handle rejections clearly

### Edge Cases
- Race conditions, timeouts, cancellation

### Coding Examples
#### Example 1: Promise
**Problem Statement:** Simulate async work with a Promise.

**Code**
```javascript
function delayedGreeting() {
  return new Promise(resolve => {
    setTimeout(() => resolve("Hello"), 100)
  })
}

delayedGreeting().then(console.log)
```

**Step-by-step Explanation**
- A promise resolves asynchronously after the timeout.

**Output**
```text
Hello
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Emphasize promise states and error handling.

### Revision Notes
- Promises and async/await are the modern way to handle async code.

### Cheat Sheet
- `Promise`, `.then()`, `.catch()`, `async/await`

### Summary
Asynchronous patterns are essential for modern JavaScript engineering.

---

## 9. Event Loop

### Definition
The event loop is the mechanism that coordinates asynchronous work in JavaScript runtimes.

### Why it exists
It allows JavaScript to perform non-blocking operations while single-threaded work continues.

### Why it is important
The event loop directly affects responsiveness and concurrency in frontend and backend code.

### Internal Working
The event loop monitors the call stack and task queues and dispatches callbacks when the stack is empty.

### Execution Flow
```text
Call Stack -> Queue -> Event Loop -> Execution
```

### Memory Representation
```text
Call stack + task queues + microtask queue
```

### Architecture Diagram
```mermaid
flowchart TD
    A[Call Stack] --> B[Event Loop]
    B --> C[Task Queue]
    B --> D[Microtask Queue]
    C --> A
    D --> A
```

### Syntax
```javascript
setTimeout(() => console.log("timeout"), 0)
Promise.resolve().then(() => console.log("promise"))
console.log("sync")
```

### Complete Explanation
The browser and Node.js event loops differ in implementation details, but both use the same general principle: process synchronous work first, then microtasks, then macrotasks. Microtasks are processed before the next rendering cycle or next macrotask.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- UI updates
- Network requests
- Timers

### Production Use Cases
- React rendering updates
- API server requests
- Background scheduling

### Advantages
- Efficient event-driven execution

### Disadvantages
- Can be confusing without understanding timing

### Best Practices
- Avoid blocking the main thread
- Use `async/await` and promises

### Common Mistakes
- Assuming `setTimeout(...,0)` runs immediately
- Forgetting microtask ordering

### Performance Considerations
- Heavy synchronous work blocks event loop responsiveness

### Time Complexity
N/A

### Space Complexity
N/A

### Comparison Table

| Queue | Typical Content |
|---|---|
| Call Stack | Current synchronous work |
| Microtask Queue | Promise callbacks |
| Macrotask Queue | Timers, I/O callbacks |

### Frequently Asked Interview Questions
- What is the event loop?
- What is the difference between microtasks and macrotasks?
- What is `process.nextTick` in Node.js?

### Senior-Level Interview Questions
- How does the event loop affect application responsiveness and scaling?

### Production Scenarios
- Long-running tasks, network operations, background jobs

### Debugging Tips
- Trace callback ordering and inspect promise chains

### Edge Cases
- Ordering surprises with `setTimeout`, promises, and `queueMicrotask`

### Coding Examples
#### Example 1: Microtask vs macrotask
**Problem Statement:** Demonstrate event-loop ordering.

**Code**
```javascript
setTimeout(() => console.log("timeout"), 0)
Promise.resolve().then(() => console.log("promise"))
console.log("sync")
```

**Step-by-step Explanation**
- Synchronous code runs first.
- Promise callbacks (microtasks) run before timers (macrotasks).

**Output**
```text
sync
promise
timeout
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Always explain the ordering of synchronous, microtask, and macrotask work.

### Revision Notes
- The event loop orchestrates async execution.

### Cheat Sheet
- `setTimeout`, `Promise`, `queueMicrotask`, `process.nextTick`

### Summary
The event loop is one of the most important concepts for modern JavaScript interviews.

---

## 10. Advanced JavaScript

### Definition
Advanced JavaScript covers deeper runtime, language, and design concepts used in real production systems.

### Why it exists
These concepts help developers build robust, maintainable, and scalable applications.

### Why it is important
They appear frequently in senior and staff-level interviews and in production systems.

### Internal Working
Much of advanced JS is about lexical scoping, closures, execution contexts, prototypes, modules, and memory behavior.

### Execution Flow
N/A

### Memory Representation
```text
Closures -> scope chain + heap objects
```

### Architecture Diagram
```text
Scope Chain -> Closure -> Execution Context
```

### Syntax
```javascript
function outer() {
  let x = 1
  return function inner() {
    return x
  }
}
```

### Complete Explanation
Advanced JavaScript topics include closures, hoisting, scope, lexical scope, execution context, `this`, `bind`, `call`, `apply`, prototypes, prototype chains, inheritance, modules, dynamic imports, tree shaking, memory leaks, and optimization.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- React hooks using closures
- Event handlers and decorators
- Module-based architecture

### Production Use Cases
- Framework design
- Utility libraries
- Large app state management

### Advantages
- Powerful abstraction and reuse

### Disadvantages
- Can be confusing if not mastered

### Best Practices
- Be explicit about scope and lifetime
- Prefer modular structures and clear separation

### Common Mistakes
- Misunderstanding `this`
- Retaining references unintentionally

### Performance Considerations
- Avoid creating unnecessary closures or memory leaks

### Time Complexity
N/A

### Space Complexity
N/A

### Comparison Table

| Concept | Purpose |
|---|---|
| Closure | Preserve outer scope |
| Prototype | Shared inheritance |
| Module | Encapsulation |

### Frequently Asked Interview Questions
- What is a closure?
- What is lexical scope?
- How does `this` work?

### Senior-Level Interview Questions
- How do you debug memory leaks in a large frontend app?

### Production Scenarios
- React hooks, event handlers, data fetching, long-lived apps

### Debugging Tips
- Inspect scope and closure lifetime

### Edge Cases
- Lost references, stale closures, accidental globals

### Coding Examples
#### Example 1: Closure
**Problem Statement:** Create a counter using a closure.

**Code**
```javascript
function createCounter() {
  let count = 0
  return function () {
    count += 1
    return count
  }
}

const counter = createCounter()
console.log(counter())
console.log(counter())
```

**Step-by-step Explanation**
- The closure retains access to the `count` variable.

**Output**
```text
1
2
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Explain closures in terms of lexical scope and retained state.

### Revision Notes
- Closures preserve access to outer scope.

### Cheat Sheet
- `closure`, `this`, `prototype`, module

### Summary
Advanced JavaScript concepts are essential for deep technical interviews.

---

## 11. TypeScript

### Definition
TypeScript is a statically typed superset of JavaScript that compiles to JavaScript.

### Why it exists
It adds type safety, tooling, and maintainability to large codebases.

### Why it is important
TypeScript is widely used in modern frontend, backend, and full-stack applications.

### Internal Working
TypeScript is parsed and checked by the TypeScript compiler before generating JavaScript.

### Execution Flow
```text
TS Source -> Type Checker -> JavaScript Output
```

### Memory Representation
N/A

### Architecture Diagram
```text
TypeScript Code -> Compiler -> JavaScript + Declaration Files
```

### Syntax
```typescript
interface User {
  name: string
}
```

### Complete Explanation
TypeScript introduces type annotations, interfaces, enums, generics, union types, intersection types, utility types, type guards, decorators, namespaces, modules, and type inference. It improves safety and editor support while remaining compatible with JavaScript.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- React components with typed props
- Node.js APIs with request/response contracts
- Shared domain models

### Production Use Cases
- Enterprise-scale frontend and backend codebases
- SDKs and libraries

### Advantages
- Better safety
- Better IDE support
- Easier refactoring

### Disadvantages
- Added syntax and compile step
- Can be verbose in some cases

### Best Practices
- Use types for public APIs
- Prefer explicit types when needed
- Use inference where it improves readability

### Common Mistakes
- Overusing `any`
- Overcomplicating types unnecessarily

### Performance Considerations
- Build step and type checking add compile time

### Time Complexity
N/A

### Space Complexity
N/A

### Comparison Table

| Feature | TypeScript | JavaScript |
|---|---|---|
| Types | Yes | No |
| Tooling | Strong | Limited |
| Compilation | Required | None |

### Frequently Asked Interview Questions
- What is TypeScript?
- What is the difference between `interface` and `type`?
- What are generics?

### Senior-Level Interview Questions
- How do you design typed APIs for large applications?

### Production Scenarios
- Enterprise React apps, shared libraries, API clients

### Debugging Tips
- Use compiler errors to guide refactoring

### Edge Cases
- `any`, `unknown`, `never`, unions, intersections

### Coding Examples
#### Example 1: Typed function
**Problem Statement:** Create a typed function that adds two numbers.

**Code**
```typescript
function add(a: number, b: number): number {
  return a + b
}
console.log(add(2, 3))
```

**Step-by-step Explanation**
- The function signature declares parameter and return types.

**Output**
```text
5
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Highlight type safety, tooling, and maintainability.

### Revision Notes
- TypeScript adds static types to JavaScript.

### Cheat Sheet
- `interface`, `type`, `enum`, `generic`, `unknown`

### Summary
TypeScript is a major tool for scaling JavaScript-based systems.

---

## 12. Node.js

### Definition
Node.js is a runtime for executing JavaScript outside the browser.

### Why it exists
It allows JavaScript to be used for backend and systems programming.

### Why it is important
Node.js is central to modern full-stack and backend development.

### Internal Working
Node.js combines V8 with libuv and native modules to support asynchronous I/O and system access.

### Execution Flow
```text
JS -> V8 -> libuv -> OS / network / file system
```

### Memory Representation
```text
Heap + event loop + buffers
```

### Architecture Diagram
```mermaid
flowchart TD
    A[Application Code] --> B[V8]
    B --> C[libuv Event Loop]
    C --> D[Network/File System/Timers]
```

### Syntax
```javascript
const http = require("http")
http.createServer((req, res) => res.end("ok")).listen(3000)
```

### Complete Explanation
Node.js is ideal for I/O-heavy applications. It supports streams, buffers, events, child processes, HTTP servers, and module systems. Its single-threaded event loop is powerful for concurrent I/O, though CPU-heavy tasks may require worker threads or separate processes.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- REST APIs
- Chat servers
- Build tools

### Production Use Cases
- Microservices
- Web APIs
- Stream processors

### Advantages
- Great for I/O-bound workloads
- Shared language with frontend
- Large ecosystem

### Disadvantages
- CPU-bound tasks are less ideal on the main thread
- Callback complexity can grow

### Best Practices
- Use streaming for large payloads
- Avoid blocking calls
- Structure code with modular services

### Common Mistakes
- Synchronous file reads
- Overusing the event loop for heavy computation

### Performance Considerations
- Use worker threads, clustering, and connection pooling

### Time Complexity
N/A

### Space Complexity
N/A

### Comparison Table

| Feature | Node.js |
|---|---|
| Runtime | Server-side JS |
| Strength | I/O concurrency |
| Typical Use | APIs, streams, CLI |

### Frequently Asked Interview Questions
- What is Node.js?
- Why is Node.js good for I/O-heavy applications?
- What is libuv?

### Senior-Level Interview Questions
- How do you scale Node.js services at production level?

### Production Scenarios
- API backends, real-time systems, queue workers

### Debugging Tips
- Monitor event loop lag and memory use

### Edge Cases
- Event loop starvation, file descriptor limits

### Coding Examples
#### Example 1: Basic HTTP server
**Problem Statement:** Create a simple HTTP server.

**Code**
```javascript
const http = require("http")
const server = http.createServer((req, res) => {
  res.writeHead(200, { "Content-Type": "text/plain" })
  res.end("Hello")
})
server.listen(3000)
```

**Step-by-step Explanation**
- The server listens on port 3000 and responds to requests.

**Output**
```text
Hello
```

**Complexity Analysis**
- Time: O(1) per request
- Space: O(1)

### Interview Tips
- Emphasize async I/O, event loop, and non-blocking design.

### Revision Notes
- Node.js combines V8 and libuv for non-blocking backend execution.

### Cheat Sheet
- `http`, `fs`, `stream`, `events`, `process`

### Summary
Node.js is one of the most important runtimes in modern full-stack engineering.

---

## 13. Express.js

### Definition
Express.js is a minimal Node.js web framework for building HTTP servers and APIs.

### Why it exists
It simplifies route handling, middleware composition, and request/response processing.

### Why it is important
Express is widely used for building REST APIs and backend services.

### Internal Working
Express routes incoming requests through middleware and handlers, then sends responses.

### Execution Flow
```text
Request -> Middleware -> Route Handler -> Response
```

### Memory Representation
```text
App object -> routes + middleware + state
```

### Architecture Diagram
```mermaid
flowchart TD
    A[Client Request] --> B[Middleware]
    B --> C[Route Handler]
    C --> D[Response]
```

### Syntax
```javascript
const express = require("express")
const app = express()
app.get("/", (req, res) => res.send("Hello"))
app.listen(3000)
```

### Complete Explanation
Express provides routing, middleware, error handling, request parsing, and integration with databases and authentication. It is intentionally minimal, making it flexible but requiring developers to make architectural choices carefully.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- REST APIs
- Admin dashboards
- Internal services

### Production Use Cases
- Microservices
- Backend APIs
- Webhooks

### Advantages
- Lightweight and flexible
- Large ecosystem

### Disadvantages
- Minimal structure by default
- Security concerns if not configured carefully

### Best Practices
- Use middleware for cross-cutting concerns
- Validate input
- Add centralized error handling

### Common Mistakes
- Put business logic directly in route handlers
- Skip input validation

### Performance Considerations
- Keep middleware efficient and avoid blocking operations

### Time Complexity
N/A

### Space Complexity
N/A

### Comparison Table

| Framework | Strength |
|---|---|
| Express | Minimal and flexible |
| NestJS | Structured and opinionated |

### Frequently Asked Interview Questions
- What is Express.js?
- What is middleware in Express?
- What is the difference between middleware and route handler?

### Senior-Level Interview Questions
- How do you structure an Express application for scale and maintainability?

### Production Scenarios
- API services, authentication, webhooks, internal tools

### Debugging Tips
- Log requests and errors; inspect middleware sequence

### Edge Cases
- Middleware ordering and error propagation

### Coding Examples
#### Example 1: Basic Express route
**Problem Statement:** Create a route that returns a greeting.

**Code**
```javascript
const express = require("express")
const app = express()

app.get("/hello", (req, res) => {
  res.send("Hello")
})

app.listen(3000)
```

**Step-by-step Explanation**
- A route is registered and responds to `GET /hello`.

**Output**
```text
Hello
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Emphasize middleware composition and error flow.

### Revision Notes
- Express is a minimal but widely used web framework for Node.js.

### Cheat Sheet
- `app.get`, `app.post`, `app.use`, `next()`

### Summary
Express is a foundational Node.js framework for API and web server development.

---

## 14. React.js

### Definition
React is a JavaScript library for building user interfaces using components and a declarative model.

### Why it exists
It simplifies UI development by letting developers describe the UI state and letting React update the DOM efficiently.

### Why it is important
React is one of the most widely used frontend libraries in the world and is often paired with Node.js backends.

### Internal Working
React uses a virtual DOM and reconciliation algorithm to update the UI efficiently when state or props change.

### Execution Flow
```text
State/Props Change -> Render -> Diff -> DOM Update
```

### Memory Representation
```text
Virtual DOM + component state + props
```

### Architecture Diagram
```mermaid
flowchart TD
    A[Component State/Props] --> B[Render]
    B --> C[Virtual DOM]
    C --> D[Diffing]
    D --> E[DOM Update]
```

### Syntax
```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}</h1>
}
```

### Complete Explanation
React components can be functional or class-based. Hooks like `useState`, `useEffect`, and `useMemo` manage state and side effects. React has routing, context, Suspense, lazy loading, memoization, and forms support.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- Dashboards
- E-commerce UIs
- Admin panels

### Production Use Cases
- SPAs
- SSR applications
- Internal tools

### Advantages
- Component-based architecture
- Declarative UI updates
- Huge ecosystem

### Disadvantages
- Can be over-engineered if not structured well
- Requires understanding of hooks and state flow

### Best Practices
- Keep components focused
- Lift state appropriately
- Use memoization only where it helps

### Common Mistakes
- Storing derived values in state unnecessarily
- Overusing context for global state without considering scale

### Performance Considerations
- Memoization, lazy loading, code splitting, and avoiding unnecessary re-renders matter

### Time Complexity
- Rendering depends on component tree size

### Space Complexity
- O(n) for the component tree and state

### Comparison Table

| Tool | Purpose |
|---|---|
| React | UI library |
| Redux | Global state management |
| React Query | Async data state |

### Frequently Asked Interview Questions
- What is the virtual DOM?
- What is the difference between state and props?
- What are hooks?

### Senior-Level Interview Questions
- How do you optimize React apps for large-scale production use?

### Production Scenarios
- Dashboards, commerce frontends, enterprise apps

### Debugging Tips
- Use React DevTools and inspect component tree/state

### Edge Cases
- Stale closures, effect dependencies, re-render loops

### Coding Examples
#### Example 1: Functional component
**Problem Statement:** Render a greeting component.

**Code**
```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}</h1>
}

console.log(<Greeting name="Alice" />)
```

**Step-by-step Explanation**
- The component returns an element describing the UI.

**Output**
```text
<h1>Hello, Alice</h1>
```

**Complexity Analysis**
- Time: O(1)
- Space: O(1)

### Interview Tips
- Mention virtual DOM, state, props, hooks, and reconciliation.

### Revision Notes
- React uses components, props, state, and a reconciliation process.

### Cheat Sheet
- `useState`, `useEffect`, `useMemo`, `useCallback`, `Context`, `Suspense`

### Summary
React remains one of the most important frontend technologies and is commonly paired with Node.js backends.

---

## 15. Full Stack Integration

### Definition
Full-stack integration connects frontend UI, API backend, data storage, authentication, and deployment layers into a coherent system.

### Why it exists
Applications need frontend and backend to work together seamlessly.

### Why it is important
Modern products need robust end-to-end systems with security and scalability.

### Internal Working
The frontend calls APIs; the backend validates requests, processes business logic, interacts with databases, and returns data.

### Execution Flow
```text
React UI -> Express/Node API -> DB/Redis/External Services -> Response
```

### Memory Representation
```text
Client state + server memory + cache + DB
```

### Architecture Diagram
```mermaid
flowchart TD
    A[React Client] --> B[Express API]
    B --> C[MongoDB]
    B --> D[Redis]
    B --> E[Auth/JWT]
```

### Syntax
```javascript
// React client calling a backend API
fetch("/api/users")
```

### Complete Explanation
A full-stack system may include React on the frontend, Express and Node on the backend, MongoDB as the database, JWT for authentication, Redis for caching, Docker for packaging, and Kubernetes for deployment.

### Parameters
N/A

### Return Values
N/A

### Real-world Examples
- E-commerce apps
- SaaS products
- Social platforms

### Production Use Cases
- User dashboards
- Messaging systems
- Internal business platforms

### Advantages
- End-to-end ownership
- Cross-stack consistency

### Disadvantages
- More moving parts and coordination

### Best Practices
- Use clear API contracts
- Secure the backend
- Use environment-specific configs

### Common Mistakes
- Mixing frontend and backend concerns
- Insecure authentication patterns

### Performance Considerations
- Cache hot reads, use pagination, and avoid large payloads

### Time Complexity
N/A

### Space Complexity
N/A

### Comparison Table

| Layer | Common Tech |
|---|---|
| Frontend | React |
| Backend | Node.js, Express |
| Database | MongoDB |
| Cache | Redis |
| Auth | JWT |

### Frequently Asked Interview Questions
- How do React and Node.js work together in a full-stack app?
- What is JWT and why is it used?

### Senior-Level Interview Questions
- How would you design a scalable full-stack architecture under production constraints?

### Production Scenarios
- SaaS platforms, e-commerce, internal portals

### Debugging Tips
- Trace requests end-to-end across frontend and backend

### Edge Cases
- Token expiration, stale cache, failed upstream calls

### Coding Examples
#### Example 1: Fetch API data
**Problem Statement:** Request data from a backend route.

**Code**
```javascript
fetch("/api/users")
  .then(res => res.json())
  .then(data => console.log(data))
```

**Step-by-step Explanation**
- The browser sends a request to the backend and logs the JSON response.

**Output**
```json
[{"name":"Alice"}]
```

**Complexity Analysis**
- Time: O(1) for the request logic, network-dependent
- Space: O(n)

### Interview Tips
- Discuss auth, data flow, caching, and deployment.

### Revision Notes
- Full-stack systems require coordination across client, server, DB, cache, and auth.

### Cheat Sheet
- React + Node + Express + MongoDB + JWT + Redis

### Summary
Full-stack integration is about building reliable, secure, and scalable applications across the entire stack.

---

## 16. JavaScript Coding Questions

Below is a curated practice bank of 200 coding questions.

### Easy
1. Two Sum
2. Reverse a String
3. Count Vowels
4. Find Maximum in an Array
5. Check if a String is a Palindrome
6. Find Factorial
7. Sum of Array Elements
8. Remove Duplicates from an Array
9. Find the Longest Word
10. Check if a Number is Prime
11. Implement FizzBuzz
12. Reverse Words in a Sentence
13. Find the Missing Number
14. Check if Two Strings are Anagrams
15. Flatten a Nested Array
16. Count Characters in a String
17. Find the First Non-Repeating Character
18. Add Two Numbers Without `+`
19. Convert Celsius to Fahrenheit
20. Merge Two Sorted Arrays
21. Rotate Array
22. Validate Parentheses
23. Implement `map` Without Using `Array.map`
24. Implement `filter` Without Using `Array.filter`
25. Implement `reduce` Without Using `Array.reduce`
26. Find Duplicate Elements
27. Find the Smallest Element
28. Find the Largest Element
29. Reverse an Array
30. Create a Range Function
31. Implement a Queue Using Arrays
32. Implement a Stack Using Arrays
33. Count the Frequency of Characters
34. Check for Leap Year
35. Return the First N Fibonacci Numbers
36. Find the GCD of Two Numbers
37. Find the LCM of Two Numbers
38. Calculate the Average
39. Convert Decimal to Binary
40. Convert Binary to Decimal
41. Find the Mode
42. Find the Median
43. Sort an Array of Strings
44. Remove Whitespace from a String
45. Return Unique Values
46. Implement a Caesar Cipher
47. Compute the Sum of Digits
48. Check if an Array is Sorted
49. Convert an Object to an Array of Entries
50. Deep Clone an Object
51. Implement `debounce`
52. Implement `throttle`
53. Flatten an Object
54. Return the Last Element of an Array
55. Count the Number of Words in a Sentence
56. Find the Intersection of Two Arrays
57. Find the Union of Two Arrays
58. Parse a Query String
59. Create a Countdown Timer
60. Generate a Multiplication Table
61. Remove Empty Strings from an Array
62. Compare Two Dates
63. Format a Date
64. Convert a String to Title Case
65. Create a Random ID
66. Generate a Password
67. Validate an Email Address
68. Sort an Object by Key
69. Sort an Object by Value
70. Check if a Value is an Array
71. Check if a Number is Even or Odd
72. Find the Occurrence Count of an Element
73. Implement a Simple Calculator
74. Find the Second Largest Element
75. Check if an Array contains a Subarray
76. Implement a Counter
77. Convert an Array to an Object
78. Check if a Number is a Power of Two
79. Find the Longest Common Prefix
80. Reverse Only the Vowels

### Medium
81. Longest Substring Without Repeating Characters
82. Group Anagrams
83. Top K Frequent Elements
84. Product of Array Except Self
85. Valid Sudoku
86. Container With Most Water
87. Three Sum
88. Merge Intervals
89. Rotate Matrix
90. Set Matrix Zeroes
91. Word Break
92. Coin Change
93. Climbing Stairs
94. House Robber
95. Minimum Path Sum
96. Unique Paths
97. Longest Increasing Subsequence
98. Partition Equal Subset Sum
99. Edit Distance
100. Jump Game
101. Longest Palindromic Substring
102. Implement LRU Cache
103. Permutations of a String
104. Combinations of a Set
105. Implement Binary Search
106. Detect Cycle in a Linked List
107. Reverse a Linked List
108. Merge Two Sorted Linked Lists
109. Validate a Binary Search Tree
110. Level Order Traversal of a Tree
111. Diameter of a Binary Tree
112. Maximum Depth of a Binary Tree
113. Clone a Graph
114. Word Ladder
115. Decode Ways
116. Subarray Sum Equals K
117. Maximum Subarray
118. Minimum Window Substring
119. Sliding Window Maximum
120. Find All Duplicates in an Array
121. First Missing Positive
122. Daily Temperatures
123. Implement a Trie
124. Implement a Max-Heap
125. Implement a Min-Heap
126. Find the Longest Consecutive Sequence
127. Implement a Hash Map
128. Find the Majority Element
129. Maximum Product Subarray
130. Implement a Circular Queue
131. Flatten a Nested JSON Object
132. Convert Roman to Integer
133. Implement `pow(x, n)`
134. Number of Islands
135. Find the Maximum Number of K-Sum Pairs
136. Implement a Scheduler
137. Build a URL Shortener
138. Validate JSON Input
139. Process Large Files Line by Line
140. Implement a Cache with Expiration
141. Implement a Token Bucket
142. Parse a Config File
143. Best Time to Buy and Sell Stock
144. Longest Common Subsequence
145. Prefix Sum Array
146. Find the Maximum Sum Path in a Binary Tree
147. Implement a Binary Search Tree
148. Build an Inverted Index
149. Compare Two Version Strings
150. Design a Rate Limiter
151. Implement a Logging System
152. User Authentication Flow
153. Implement a Promise-based Queue
154. Implement a Debounce Utility
155. Implement a Throttle Utility
156. Implement an Event Emitter
157. Build a Simple Router
158. Implement `Promise.all`
159. Implement `Promise.race`
160. Handle Circular References in JSON
161. Implement a Custom Iterator
162. Create a Memoized Function
163. Implement a Scheduler with Priorities
164. Find the Kth Largest Element
165. Find the Kth Smallest Element
166. Implement Graph Traversal
167. Design a Job Queue
168. Build a Small HTTP Server
169. Implement a File Watcher
170. Implement a Priority Queue
171. Implement a LRU Cache
172. Flatten a Tree
173. Design a Polling Mechanism
174. Handle Error Boundaries in React
175. Create a Custom Hook
176. Build a Search Autocomplete
177. Find the Shortest Path in a Graph
178. Implement a Trie-Based Search
179. Detect Cycle in a Graph
180. Build a Simple State Manager

### Hard
181. Median of Two Sorted Arrays
182. Regular Expression Matching
183. Wildcard Matching
184. Merge k Sorted Lists
185. Largest Rectangle in Histogram
186. Trapping Rain Water
187. Word Search II
188. N-Queens
189. Sudoku Solver
190. Serialize and Deserialize a Binary Tree
191. Maximum Profit in Job Scheduling
192. Search in Rotated Sorted Array
193. Longest Valid Parentheses
194. Integer to Roman
195. Roman to Integer
196. Palindrome Partitioning
197. Distinct Subsequences
198. Best Time to Buy and Sell Stock III
199. Maximum Product of Split Binary Tree
200. Burst Balloons
201. Basic Calculator
202. Basic Calculator II
203. Count of Smaller Numbers After Self
204. Reverse Nodes in k-Group
205. Koko Eating Bananas
206. Minimum Number of Refueling Stops
207. Sum of Two Integers
208. Longest Repeating Character Replacement
209. Partition to K Equal Sum Subsets
210. Find the Shortest Path in a Weighted Graph
211. Implement a Graph Search Algorithm
212. Design a Distributed Cache
213. Design a Message Queue
214. Build a Load Balancer Simulator
215. Design an Auto-Scaling Scheduler
216. Design a Rate Limiter with Sliding Window
217. Build a Retry Framework
218. Design a Key-Value Store
219. Build a Task Scheduler with Priorities
220. Design a Content Delivery System
221. Build a Real-Time Event Processor
222. Design a Consistent Hashing System
223. Build an In-Memory Database
224. Design a Query Optimizer
225. Implement a Text Search Engine
226. Design a Cron Job Engine
227. Build a Log Aggregation System
228. Design a Caching Proxy
229. Design an API Gateway
230. Design an Authentication System
231. Build a Recommendation Engine
232. Implement a Feature Store
233. Build a Stream Processing Pipeline
234. Design a Graph Database Query Engine
235. Design a Distributed Task Scheduler

### Interview Follow-up Prompts
- Explain your brute-force approach.
- Explain why the optimized solution works.
- Discuss time and space complexity.
- Consider edge cases and invalid input.
- Compare multiple approaches.
- Explain how you would test the solution.
- Discuss what changes if the input is very large.

---

## 17. Interview Questions

### Beginner Questions
1. What is JavaScript?
2. What is the difference between `let`, `const`, and `var`?
3. What is hoisting?
4. What are primitive and reference types?
5. What is the DOM?
6. What is the difference between `==` and `===`?
7. What is a function declaration?
8. What is an arrow function?
9. What is an object in JavaScript?
10. What is an array?
11. What is the difference between `null` and `undefined`?
12. What is a Promise?
13. What is `async/await`?
14. What is the event loop?
15. What is a closure?
16. What is a callback?
17. What is the difference between `map()` and `forEach()`?
18. What is `this`?
19. What is the difference between `slice()` and `splice()`?
20. What is the difference between `setTimeout` and `setInterval`?
21. What is JSX?
22. What is a React component?
23. What is a prop?
24. What is state in React?
25. What is a hook?
26. What is `useEffect`?
27. What is the difference between a controlled and uncontrolled component?
28. What is Express.js?
29. What is middleware in Express?
30. What is Node.js?
31. What is the difference between CommonJS and ES Modules?
32. What is TypeScript?
33. What is the difference between `interface` and `type`?
34. What is a generic?
35. What is a REST API?
36. What is JSON?
37. What is `fetch`?
38. What is JWT?
39. What is `localStorage`?
40. What is `sessionStorage`?
41. What is CORS?
42. What is a memory leak?
43. What is garbage collection?
44. What is the difference between `Map` and `Object`?
45. What is a `Set`?
46. What is a `WeakMap`?
47. What is a `WeakSet`?
48. What is the purpose of `useMemo`?
49. What is the purpose of `useCallback`?
50. What are React keys?
51. What is the difference between `state` and `props`?
52. What is a controlled form input?
53. What is an uncontrolled form input?
54. What is an event emitter?
55. What is a module?
56. What is tree shaking?
57. What is `npm`?
58. What is package.json?
59. What is a dependency?
60. What is a devDependency?
61. What is `package-lock.json`?
62. What is a middleware chain?
63. What is `super()` in class components?
64. What is a constructor?
65. What is `Object.freeze()`?
66. What is `Object.seal()`?
67. What is a spread operator?
68. What is a rest parameter?
69. What is destructuring?
70. What is an IIFE?
71. What is currying?
72. What is partial application?
73. What is memoization?
74. What is recursion?
75. What is a promise chain?
76. What is `Promise.all()`?
77. What is `Promise.race()`?
78. What is the difference between `Promise.all()` and `Promise.allSettled()`?
79. What is `process.nextTick()`?
80. What is `setImmediate()`?
81. What is the difference between `process.nextTick()` and `setImmediate()`?
82. What is the difference between `microtask` and `macrotask`?
83. What is `queueMicrotask()`?
84. What is an event loop tick?
85. What is a callback queue?
86. What is the call stack?
87. What is a heap?
88. What is a stack overflow?
89. What is a memory leak?
90. What is `try/catch` used for?
91. What is `throw`?
92. What is a custom error?
93. What is a debounce function?
94. What is a throttle function?
95. What is the difference between `Array.map()` and `Array.reduce()`?
96. What is a higher-order function?
97. What is a pure function?
98. What is a side effect?
99. What is `Object.assign()`?
100. What is `JSON.stringify()`?

### Intermediate Questions
101. How does the JavaScript engine execute code?
102. What is the difference between the call stack and the task queue?
103. How does `this` behave in arrow functions?
104. How does prototypal inheritance work?
105. How do closures help in React hooks?
106. What is the difference between `let` and `const` regarding reassignment?
107. Why is `const` not immutable for objects?
108. How does `Promise.all()` behave with rejected promises?
109. What is the difference between `Promise.any()` and `Promise.all()`?
110. How does `async/await` work internally?
111. How do you prevent memory leaks in React?
112. How do you prevent memory leaks in Node.js?
113. How do you use `useEffect` correctly?
114. What is the difference between `useMemo` and `useCallback`?
115. How does context work in React?
116. How would you structure a large React component tree?
117. What are the trade-offs of using Redux?
118. What are the trade-offs of using React Query?
119. How do you handle authentication in a React app?
120. How do you handle authentication in Express?
121. How would you secure an Express API?
122. How do you validate input in Express?
123. How do you return errors from Express?
124. What is middleware order and why does it matter?
125. How do you handle file uploads in Node.js?
126. How do you stream large data in Node.js?
127. How do you handle CORS in Express?
128. How do you implement rate limiting in Express?
129. What is `express-validator`?
130. What is the difference between `req.body`, `req.params`, and `req.query`?
131. How do you perform CRUD operations with MongoDB and Node.js?
132. What is the difference between SQL and NoSQL?
133. How do you connect Redis with Node.js?
134. What is a session vs a token?
135. What is the difference between JWT and session cookies?
136. How do you manage environment variables in Node.js?
137. What is the purpose of `.env`?
138. How do you handle secrets securely?
139. What is `helmet`?
140. What is `cors`?
141. How do you implement pagination in APIs?
142. What is idempotency?
143. Why is caching important?
144. How do you handle retries and timeouts?
145. How do you monitor a Node.js service?
146. How do you profile a Node.js service?
147. What is the event loop lag?
148. How do you debug a slow React app?
149. How do you optimize rendering in React?
150. What is a virtual DOM?
151. How do you build a scalable React app?
152. How do you choose between `useState` and `useReducer`?
153. What is the difference between `useEffect` and `useLayoutEffect`?
154. How do you avoid stale closure bugs?
155. How do you implement SSR?
156. What is hydration?
157. What is server-side rendering in React?
158. What is client-side rendering?
159. What is code splitting?
160. What is lazy loading?
161. What is Suspense?
162. How do you optimize images in React?
163. What is the difference between `useMemo` and `React.memo`?
164. How do you structure a monorepo for frontend and backend teams?
165. How do you manage build pipelines?
166. What is Docker and why use it?
167. What is Kubernetes and why use it?
168. What is CI/CD?
169. How do you deploy a React frontend?
170. How do you deploy a Node.js backend?
171. What is a reverse proxy?
172. What is NGINX used for?
173. How do you handle websockets in Node.js?
174. What is a WebSocket?
175. What is long polling?
176. What is SSE?
177. What is the difference between REST and GraphQL?
178. How do you build a GraphQL API?
179. What is a schema?
180. What is a resolver?

### Advanced Questions
181. How does the JavaScript engine optimize hot code paths?
182. How do you prevent event loop starvation?
183. How do you design a high-throughput Node.js service?
184. How do you scale React applications without sacrificing maintainability?
185. How do you manage state in large frontend applications?
186. How do you design a robust API contract between frontend and backend?
187. How do you handle retries, idempotency, and timeouts in distributed systems?
188. What are the trade-offs between REST and GraphQL?
189. How do you structure a full-stack architecture for a SaaS product?
190. How do you design a caching strategy across frontend, backend, and Redis?
191. How do you secure authentication at scale?
192. How do you handle token refresh and revocation?
193. How do you implement access control and role-based permissions?
194. How do you build resilient event-driven systems with Node.js?
195. How do you debug production performance issues in React?
196. How do you debug production issues in Node.js?
197. How do you structure logging and observability for a web app?
198. How do you design for horizontal scaling?
199. How do you use Docker for development and production?
200. How do you manage secrets in Kubernetes?
201. How do you implement feature flags?
202. How do you manage versioning in APIs?
203. How do you handle queue consumers and backpressure?
204. How do you design a real-time collaborative application?
205. How do you implement a rate limiter at scale?
206. How do you optimize cold starts in serverless applications?
207. How do you design an SSR or hydration strategy for SEO and performance?
208. How do you design a multi-tenant architecture?
209. What is the difference between thread-per-request and event-driven concurrency?
210. How do you build resilient file processing pipelines in Node.js?
211. How do you ensure observability in a distributed system?
212. How do you perform load testing on a React app and Node.js backend?
213. How do you design a system with graceful degradation?
214. How do you optimize large React component trees?
215. How do you design an enterprise-grade API gateway?
216. How do you maintain type safety across frontend and backend?
217. How do you use TypeScript for shared contracts?
218. How do you structure state in a complex React app?
219. How do you implement progressive enhancement?
220. How do you secure web sockets and streaming APIs?
221. How do you design caching with stale-while-revalidate?
222. How do you manage migration from class components to hooks?
223. How do you build resilient background jobs?
224. How would you redesign a legacy JavaScript codebase?
225. How do you prevent N+1 issues in data access layers?
226. How do you choose between Redux, Zustand, and React Query?
227. How do you ensure accessibility in React apps?
228. How do you build resilient forms and validation systems?
229. How do you implement graceful shutdown in Node.js?
230. How do you design a scalable notification system?
231. How do you handle concurrency in Redis-backed systems?
232. How do you design a distributed rate limiter?
233. How do you make a React app more testable?
234. How do you structure e2e testing for full-stack apps?
235. How do you optimize bundle size?
236. How do you implement code splitting and lazy loading effectively?
237. How do you handle caching with service workers?
238. How do you design SSR for SEO-sensitive apps?
239. How do you use edge computing for frontend delivery?
240. How do you design a websocket-based chat system?
241. How do you implement retries with exponential backoff?
242. How do you monitor frontend performance metrics?
243. How do you prevent XSS and CSRF in web apps?
244. How do you design for accessibility and internationalization?
245. How do you use Web Workers in a React app?
246. How do you handle large file uploads securely?
247. How do you implement optimistic UI updates?
248. How do you isolate third-party dependencies in a frontend app?
249. How do you profile memory usage in React and Node.js?
250. How do you design for low-latency real-time systems?

### Senior Engineer Questions
251. How do you mentor engineers in JavaScript and React best practices?
252. How do you set technical direction for frontend and backend teams?
253. How do you balance speed and quality in delivery?
254. How do you make a large JavaScript codebase maintainable?
255. How do you lead architectural decisions for full-stack systems?
256. How do you identify and reduce tech debt in frontend apps?
257. How do you guide teams through platform migrations?
258. How do you design observability for distributed web systems?
259. How do you ensure reliability for high-traffic applications?
260. How do you improve team engineering standards?
261. How do you handle major frontend/backend migrations?
262. How do you make architecture decisions under uncertainty?
263. How do you evaluate trade-offs between performance and maintainability?
264. How do you design for long-term scalability and change?
265. How do you lead incident responses for web applications?
266. How do you standardize testing across services and UI?
267. How do you manage third-party dependencies at scale?
268. How do you create a high-quality developer experience for JavaScript teams?
269. How do you reduce operational toil in pipelines and deployments?
270. How do you build resilient full-stack systems over time?

### Staff Engineer Questions
271. How do you shape the technical strategy across frontend, backend, and platform teams?
272. How do you standardize architecture across many services and UIs?
273. How do you decide when to reuse or build a platform capability?
274. How do you balance innovation with stability in a large engineering organization?
275. How do you shape long-term frontend/backend architecture under rapid growth?
276. How do you ensure developer velocity without sacrificing quality?
277. How do you lead cross-team technical decision-making?
278. How do you create maintainable patterns in a large JavaScript ecosystem?
279. How do you govern performance, reliability, and security across many products?
280. How do you influence standards for TypeScript and React adoption?
281. How do you plan migration from legacy systems to modern stack architecture?
282. How do you design platform capabilities that many teams can adopt safely?
283. How do you ensure consistency in distributed systems and APIs?
284. How do you create a platform for observability, reliability, and developer enablement?
285. How do you build a resilient, scalable service platform around Node.js and React?
286. How do you design systems that survive changing business requirements?
287. How do you ensure knowledge sharing across teams and geographies?
288. How do you make trade-offs visible and transparent at the organization level?
289. How do you manage technical debt while shipping fast?
290. How do you mentor engineers toward senior and staff roles?
291. How do you design for global-scale user experiences and APIs?
292. How do you guide platform decisions around Kubernetes, Docker, and cloud services?
293. How do you preserve system simplicity while enabling growth?
294. How do you create a high-quality engineering culture around JavaScript ecosystems?
295. How do you ensure security and compliance for internet-scale products?
296. How do you make architecture decisions under uncertainty and time pressure?
297. How do you evaluate emerging frameworks and technologies for long-term fit?
298. How do you make systems easier to reason about over time?
299. How do you design the next-generation architecture for a growing product organization?
300. How do you create a JavaScript engineering strategy for a company?

---

## 18. Production Case Studies

### Case Study 1: React + Node + Express + MongoDB + Redis + JWT

#### Architecture
- React frontend renders dashboards and forms
- Node.js and Express serve REST APIs
- MongoDB stores product and user data
- Redis caches hot queries and sessions
- JWT handles stateless authentication

#### Scalability
- Use load balancing, connection pooling, and Redis caching
- Avoid N+1 database queries
- Use pagination and lazy loading in React

#### Caching
- Cache frequently requested data in Redis
- Use client-side caching in React Query

#### Monitoring and Logging
- Use structured logs, metrics, and traces
- Monitor API latency, DB latency, and error rates

#### Deployment
- Containerize services with Docker
- Deploy with Kubernetes
- Use health checks and auto-scaling

#### Security
- Use HTTPS, secure cookies, CORS policies, JWT rotation, and input validation

### Case Study 2: Real-Time Chat Application

#### Architecture
- React frontend for chat UI
- Node.js/Express WebSocket server
- Redis for pub/sub
- MongoDB for message storage

#### Scalability
- Use horizontal scaling of socket servers
- Use Redis pub/sub for fan-out
- Persist messages asynchronously

#### Monitoring
- Track socket connection counts and message throughput

#### Security
- Validate tokens and sanitize messages

### Case Study 3: E-commerce Platform

#### Architecture
- React storefront
- Node.js/Express backend
- MongoDB database
- Redis for cart/session caching
- JWT for sessions

#### Scalability
- Cache product lists and search results
- Use queue-based background order processing

#### Security
- Secure payment flows and protect credentials

---

## 19. Cheat Sheet

### Core Syntax
```javascript
// Variables
const name = "Alice"
let count = 0

// Functions
function add(a, b) {
  return a + b
}

// Arrow function
const greet = (name) => `Hello, ${name}`

// Promises
fetchData().then(console.log).catch(console.error)

// Async / await
async function load() {
  const data = await fetchData()
  console.log(data)
}
```

### Common Data Structures
- `Array`, `Object`, `Map`, `Set`, `Date`, `RegExp`

### Common Methods
- `Array`: `map`, `filter`, `reduce`, `find`, `some`, `every`
- `Object`: `Object.keys`, `Object.values`, `Object.assign`
- `String`: `split`, `join`, `trim`, `replace`

### Important Concepts
- Closure
- Prototype
- Event loop
- Promise
- Async/await
- JWT
- Middleware
- Hooks
- Virtual DOM
- TypeScript typing

### Full Stack Essentials
- React + Node + Express + MongoDB + Redis + JWT + Docker + Kubernetes

---

## 20. Final Revision Notes

### Interview-ready Summary
- JavaScript is the core language of web and modern full-stack development.
- Understand execution context, scope, closures, prototypes, and the event loop.
- Know the differences between `var`, `let`, `const`, and how hoisting and TDZ work.
- Master data structures: arrays, objects, sets, maps, dates, regex.
- Learn async JavaScript deeply: callbacks, promises, async/await, microtasks, and macrotasks.
- Be comfortable with TypeScript, Node.js, Express, React, and full-stack architecture.
- For senior and staff interviews, explain trade-offs, production constraints, performance, reliability, security, and maintainability.

### Senior/Staff Interview Mindset
- Explain trade-offs clearly.
- Show how you build systems that are maintainable and testable.
- Discuss performance, observability, caching, scaling, security, and deployment.
- Tie your answers to production realities, not just syntax.

### Final Advice
- Practice coding daily.
- Explain solutions clearly and with complexity analysis.
- Prepare stories about real-world bugs, refactors, and production scale.
- Review the full JavaScript ecosystem thoroughly.

---

## Closing Note

This guide is comprehensive and can serve as the primary preparation resource for JavaScript, TypeScript, Node.js, Express.js, React.js, and full-stack interviews.
