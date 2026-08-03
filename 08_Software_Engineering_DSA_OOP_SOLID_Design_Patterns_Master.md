# 08_Software_Engineering_DSA_OOP_SOLID_Design_Patterns_Master.md

# Software Engineering, DSA, OOP, SOLID, and Design Patterns Master Guide

This document is designed for engineers preparing for Senior Software Engineer, Staff Engineer, Principal Engineer, Backend Engineer, AI Engineer, Solution Architect, and Quantiphi-style interviews.

> The focus is on writing production-quality software, mastering core engineering principles, solving coding interview problems, and reasoning about tradeoffs clearly.

---

## Table of Contents

1. Software Engineering Fundamentals
2. OOP
3. SOLID Principles
4. Design Patterns
5. Clean Code
6. Data Structures
7. Algorithms
8. Coding Interview Preparation
9. Problem Solving Techniques
10. Production Software Engineering
11. Debugging
12. Behavioral Engineering Questions
13. Interview Questions
14. Production Case Studies
15. Cheat Sheet
16. Final Revision Notes

---

## 1. Software Engineering Fundamentals

### Definition
Software engineering is the disciplined application of engineering principles to design, build, test, deploy, and maintain software systems.

### Why it exists
It helps teams deliver software that is reliable, maintainable, scalable, and understandable.

### Why it is important
Poor engineering practices create bugs, technical debt, downtime, and slow delivery.

### Internal Working
A software system moves through planning, architecture, implementation, testing, deployment, monitoring, and evolution.

### Architecture Diagram
```mermaid
flowchart TD
    A[Requirements] --> B[Design]
    B --> C[Implementation]
    C --> D[Testing]
    D --> E[Deployment]
    E --> F[Monitoring]
    F --> G[Maintenance]
```

### SDLC
Software Development Life Cycle covers ideation, design, implementation, testing, release, and maintenance.

### Agile
Agile emphasizes iterative delivery, collaboration, and continuous feedback.

### Scrum
Scrum is an Agile framework with sprints, roles, ceremonies, and backlog refinement.

### Kanban
Kanban uses visual workflows and continuous delivery.

### Waterfall
Waterfall is a linear sequential model; it is simpler but less adaptable.

### Software Architecture
Architecture defines the major components, interactions, and quality attributes of a system.

### Monolith
A monolith is a single deployable application unit with tightly coupled components.

### Microservices
Microservices split capabilities into independently deployable services.

### Event-Driven Architecture
Components communicate through asynchronous events.

### Layered Architecture
The system is split into presentation, business, persistence, and infrastructure layers.

### Hexagonal Architecture
Core business logic is isolated from external concerns using ports and adapters.

### Clean Architecture
Business rules are independent of frameworks, databases, and UI.

### Domain Driven Design (DDD)
DDD models software around business domains and ubiquitous language.

### Scalability
Scalability is the ability to handle growth in users, traffic, or data.

### Reliability
Reliability is the ability to operate correctly over time.

### Availability
Availability is the fraction of time a system is usable.

### Maintainability
Maintainability is how easy it is to modify and extend the system.

### Fault Tolerance
Fault tolerance allows the system to continue operating despite failures.

### Production Examples
- Monolith for startup MVP
- Microservices for e-commerce platform
- Event-driven architecture for notifications

### Real-world Use Cases
- SaaS products
- payment systems
- logistics platforms

### Advantages
- Clear separation of concerns
- Better team autonomy

### Disadvantages
- More operational complexity

### Best Practices
- Start simple
- Separate core logic from infrastructure
- Add observability early

### Common Mistakes
- Over-engineering too early
- Ignoring failure modes

### Performance Considerations
- Use caching, queues, and asynchronous processing when appropriate

### Comparison Tables
| Approach | Best For | Tradeoff |
|---|---|---|
| Monolith | Small teams | Harder to scale |
| Microservices | Large teams | Operational complexity |
| Event-driven | Async workflows | Debugging complexity |

### Interview Questions
- What is the difference between scalability and availability?
- When would you choose microservices over a monolith?

### Senior-Level Questions
- How would you evolve a monolith into microservices safely?
- How do you evaluate architecture tradeoffs?

### Production Scenarios
- Evolve an internal tool into a multi-tenant platform
- Design a payment service with high availability and auditability

### Debugging Tips
- Review logs, traces, and failure modes

### Revision Notes
- Good software engineering is about tradeoffs and long-term maintainability.

### Cheat Sheet
- Requirements -> design -> test -> deploy -> monitor -> improve.

### Summary
Software engineering is a balance of structure, quality, speed, and resilience.

---

## 2. Object-Oriented Programming (OOP)

### Definition
OOP organizes software as objects that bundle state and behavior.

### Why it exists
It makes code more modular and easier to reason about.

### Why it is important
OOP is widely used in enterprise systems and frameworks.

### Internal Working
Objects encapsulate data and methods; classes define blueprints for objects.

### Architecture Diagram
```mermaid
flowchart TD
    A[Class] --> B[Object]
    B --> C[Methods]
    B --> D[Attributes]
```

### Class
A class is a blueprint for creating objects.

### Object
An object is an instance of a class.

### Constructor
A constructor initializes object state.

### Destructor
A destructor handles cleanup; in Python it is `__del__`, while JS uses garbage collection.

### Encapsulation
Encapsulation hides internal state and exposes controlled access.

### Abstraction
Abstraction exposes essential behavior while hiding complexity.

### Inheritance
Inheritance promotes code reuse via parent-child relationships.

### Polymorphism
Polymorphism allows the same interface to work with different implementations.

### Composition
Composition builds objects from smaller parts.

### Aggregation
Aggregation is a weaker whole-part relationship.

### Association
Association represents a logical relationship between objects.

### Method Overriding
A subclass provides a different implementation of an inherited method.

### Method Overloading
In Python, method overloading is limited, but JS can support flexible signatures.

### Abstract Classes
Abstract classes define common structure while forcing subclasses to implement certain methods.

### Interfaces
Interfaces define contracts that classes implement.

### Mixins
Mixins provide reusable behavior without inheritance hierarchies.

### Python Example
```python
class Animal:
    def speak(self):
        raise NotImplementedError

class Dog(Animal):
    def speak(self):
        return "Woof"

print(Dog().speak())
```

### JavaScript Example
```javascript
class Animal {
  speak() {
    throw new Error("Not implemented");
  }
}

class Dog extends Animal {
  speak() {
    return "Woof";
  }
}

console.log(new Dog().speak());
```

### Production Examples
- Payment models
- Order service classes
- Repository abstractions

### Real-world Use Cases
- UI component classes
- Backend service objects
- Domain models

### Advantages
- Reuse and structure
- Easier maintenance in large codebases

### Disadvantages
- Can become over-engineered
- Inheritance can increase coupling

### Best Practices
- Favor composition over deep inheritance
- Keep classes focused
- Expose clear interfaces

### Common Mistakes
- God classes
- Leaky abstractions

### Performance Considerations
- Object creation overhead matters at scale

### Comparison Tables
| Concept | Purpose | Example |
|---|---|---|
| Encapsulation | Hide state | private fields |
| Inheritance | Reuse behavior | Animal → Dog |
| Composition | Assemble behavior | Engine + Car |

### Interview Questions
- What is the difference between inheritance and composition?
- Why is encapsulation important?

### Senior-Level Questions
- How do you design class hierarchies without over-coupling?
- When does inheritance become harmful?

### Production Scenarios
- Build a domain model for a healthcare system
- Design reusable UI components in a frontend app

### Debugging Tips
- Check object lifecycle and initialization order

### Revision Notes
- OOP is a tool; use it to increase clarity rather than complexity.

### Cheat Sheet
- Encapsulate data, abstract behavior, prefer composition.

### Summary
OOP helps model business concepts and manage complexity through structure.

---

## 3. SOLID Principles

### 3.1 Single Responsibility Principle (SRP)
#### Definition
A class should have a single reason to change.

#### Why it matters
It reduces coupling and makes code easier to change.

#### Bad Example
A class handles user persistence, email sending, and validation.

#### Good Example
Split into user validator, repository, and email service.

#### Python Code
```python
class UserService:
    def save_user(self, user):
        pass

class EmailService:
    def send_welcome(self, user):
        pass
```

#### JavaScript Code
```javascript
class UserService {
  saveUser(user) {}
}

class EmailService {
  sendWelcome(user) {}
}
```

#### Real-world Scenario
A billing service should not also generate reports.

#### Common Interview Questions
- What problem does SRP solve?

### 3.2 Open Closed Principle (OCP)
#### Definition
Software entities should be open for extension but closed for modification.

#### Why it matters
It supports adding new behavior without breaking old behavior.

#### Bad Example
A payment handler with many if-else branches.

#### Good Example
Use strategy objects for payment methods.

#### Python Code
```python
class PaymentStrategy:
    def pay(self, amount):
        raise NotImplementedError

class CardPayment(PaymentStrategy):
    def pay(self, amount):
        return f"Paid {amount} by card"
```

#### JavaScript Code
```javascript
class PaymentStrategy {
  pay(amount) { throw new Error("Not implemented"); }
}

class CardPayment extends PaymentStrategy {
  pay(amount) { return `Paid ${amount} by card`; }
}
```

#### Real-world Scenario
Add a new payment provider without changing the core gateway.

#### Common Interview Questions
- How does OCP reduce regression risk?

### 3.3 Liskov Substitution Principle (LSP)
#### Definition
Subtypes must be substitutable for their base types.

#### Why it matters
It ensures subclass behavior does not violate expectations.

#### Bad Example
A bird subclass that cannot fly.

#### Good Example
Use separate interfaces or abstractions.

#### Python Code
```python
class Bird:
    def fly(self):
        pass

class Sparrow(Bird):
    def fly(self):
        return "Flying"
```

#### JavaScript Code
```javascript
class Bird {
  fly() {}
}

class Sparrow extends Bird {
  fly() { return "Flying"; }
}
```

#### Real-world Scenario
A `Rectangle` subclass should behave like a `Shape`.

#### Common Interview Questions
- What breaks LSP?

### 3.4 Interface Segregation Principle (ISP)
#### Definition
Clients should not be forced to depend on methods they do not use.

#### Why it matters
It prevents bloated interfaces.

#### Bad Example
One interface with print, scan, fax, copy methods.

#### Good Example
Split them into focused interfaces.

#### Python Code
```python
class Printer:
    def print_doc(self):
        pass
```

#### JavaScript Code
```javascript
class Printer {
  printDoc() {}
}
```

#### Real-world Scenario
A simple printer should not implement fax capabilities.

#### Common Interview Questions
- Why is ISP useful in large systems?

### 3.5 Dependency Inversion Principle (DIP)
#### Definition
Depend on abstractions, not concrete implementations.

#### Why it matters
It reduces tight coupling and makes testing easier.

#### Bad Example
A service directly instantiates a database implementation.

#### Good Example
Inject a repository interface into the service.

#### Python Code
```python
class Repository:
    def save(self, data):
        pass

class Service:
    def __init__(self, repo):
        self.repo = repo
```

#### JavaScript Code
```javascript
class Repository {
  save(data) {}
}

class Service {
  constructor(repo) { this.repo = repo; }
}
```

#### Real-world Scenario
Switch from MySQL to PostgreSQL without changing core business logic.

#### Common Interview Questions
- How does DIP improve testability?

### Revision Notes
SOLID makes software easier to maintain and evolve.

### Summary
These principles guide resilient, clean, reusable design.

---

## 4. Design Patterns

### Definition
Design patterns are reusable solutions to common software design problems.

### Why it exists
They encode proven practices and reduce reinventing the wheel.

### Why it is important
They help teams communicate effectively and produce maintainable design.

### Internal Working
Patterns provide structure, role distribution, and flexibility.

### Architecture Diagram
```mermaid
flowchart LR
    A[Problem] --> B[Pattern]
    B --> C[Implementation]
    C --> D[Production Use]
```

## 4.1 Creational Patterns

### Singleton
#### Problem
Ensure only one instance exists.
#### Solution
Use a private constructor and shared instance.
#### UML Diagram
```text
+------------------+
| Singleton        |
| -instance        |
| +getInstance()  |
+------------------+
```
#### Python Implementation
```python
class Singleton:
    _instance = None
    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance
```
#### JavaScript Implementation
```javascript
class Singleton {
  static instance;
  constructor() {
    if (!Singleton.instance) Singleton.instance = this;
    return Singleton.instance;
  }
}
```
#### Production Use Cases
- Configuration managers
- Logging services

### Factory
#### Problem
Create objects without specifying concrete classes.
#### Solution
Use a factory method.
#### Python Implementation
```python
class Dog:
    def speak(self): return "woof"

class Cat:
    def speak(self): return "meow"

class AnimalFactory:
    def create(self, kind):
        return Dog() if kind == "dog" else Cat()
```
#### JavaScript Implementation
```javascript
class Dog { speak() { return "woof"; } }
class Cat { speak() { return "meow"; } }
class AnimalFactory {
  create(kind) { return kind === "dog" ? new Dog() : new Cat(); }
}
```
#### Production Use Cases
- Parser creation
- Payment provider creation

### Abstract Factory
#### Problem
Create families of related objects.
#### Solution
Use factory interfaces for families.

### Builder
#### Problem
Construct complex objects step-by-step.
#### Solution
Use a builder class.

### Prototype
#### Problem
Clone objects efficiently.
#### Solution
Use a prototype object.

## 4.2 Structural Patterns

### Adapter
#### Problem
Make incompatible interfaces work together.
#### Solution
Wrap an existing interface with a new one.

### Bridge
#### Problem
Separate abstraction from implementation.
#### Solution
Use composition between abstraction and implementation.

### Composite
#### Problem
Treat individual and composite objects uniformly.
#### Solution
Use tree structure.

### Decorator
#### Problem
Add responsibilities dynamically.
#### Solution
Wrap objects with decorators.

### Facade
#### Problem
Simplify a complex subsystem.
#### Solution
Expose a high-level interface.

### Flyweight
#### Problem
Reduce memory use for many similar objects.
#### Solution
Share state across instances.

### Proxy
#### Problem
Control access to an object.
#### Solution
Use a proxy object as intermediary.

## 4.3 Behavioral Patterns

### Observer
#### Problem
Notify many objects when state changes.
#### Solution
Use subject-observer relationship.

### Strategy
#### Problem
Choose algorithms at runtime.
#### Solution
Encapsulate strategies behind a common interface.

### Command
#### Problem
Parameterize requests as objects.
#### Solution
Wrap actions with command objects.

### Chain of Responsibility
#### Problem
Pass requests along a chain of handlers.
#### Solution
Link handlers in sequence.

### State
#### Problem
Change behavior based on object state.
#### Solution
Represent states as classes or objects.

### Template Method
#### Problem
Define an algorithm skeleton with overridable steps.
#### Solution
Use inheritance to customize steps.

### Iterator
#### Problem
Traverse collections uniformly.
#### Solution
Provide iterator interface.

### Mediator
#### Problem
Reduce object-to-object coupling.
#### Solution
Use a mediator object to coordinate interactions.

### Memento
#### Problem
Capture and restore object state.
#### Solution
Store snapshots.

### Visitor
#### Problem
Add operations to object structure without modifying classes.
#### Solution
Use visitor objects.

### Production Use Cases
- Strategy for payment providers
- Observer for event subscriptions
- Decorator for logging or caching

### Advantages
- Reusability
- Better communication
- Easier maintenance

### Disadvantages
- Can add abstraction overhead
- Overuse can reduce clarity

### Interview Questions
- When would you choose a factory over a constructor?
- How is the strategy pattern different from the state pattern?

### Summary
Design patterns are reusable structures for solving common software design problems.

---

## 5. Clean Code

### Definition
Clean code is code that is easy to read, test, maintain, and extend.

### Why it exists
Readable code improves team collaboration and reduces defects.

### Why it is important
Code is read much more often than it is written.

### Internal Working
The principles focus on clarity, simplicity, structure, and intention.

### Naming
Use names that communicate purpose.

### Functions
Functions should do one thing and do it well.

### Classes
Classes should have a single point of responsibility.

### Error Handling
Throw meaningful exceptions and handle failures gracefully.

### Logging
Log enough to debug without leaking secrets.

### Readability
Prefer clarity over cleverness.

### Maintainability
Design for change.

### Refactoring
Improve structure without changing behavior.

### Code Smells
- Long methods
- Duplicate code
- Large classes
- Magic numbers

### Before/After Example
#### Before
```python
def f(a,b):
    return a+b
```

#### After
```python
def add_two_numbers(left, right):
    return left + right
```

### Production Examples
- Refactor business logic into smaller functions
- Replace duplicate validation code with shared helpers

### Best Practices
- Keep functions short
- Use constants instead of magic numbers
- Write tests around behavior

### Common Mistakes
- Over-commenting
- Unclear variable names
- Deep nesting

### Summary
Clean code makes software teams effective and resilient.

---

## 6. Data Structures

### Definition
A data structure is a way to organize and store data efficiently.

### Why it exists
It enables performance and clarity in algorithm design.

### Why it is important
Data structures affect runtime, memory, and maintainability.

### Internal Working
Each structure has defined operations like insert, delete, search, and traversal.

### Architecture Diagram
```mermaid
flowchart LR
    A[Data] --> B[Structure]
    B --> C[Operations]
    C --> D[Performance]
```

### Arrays
- Dynamic arrays grow automatically in many languages
- Use when random access is needed

#### Python
```python
arr = [1, 2, 3]
print(arr[0])
```

#### JavaScript
```javascript
const arr = [1, 2, 3];
console.log(arr[0]);
```

### Strings
- Immutable in many languages
- Useful for text processing and pattern matching

### Linked List
- Nodes connected by pointers
- Good for insertion/deletion at the head or middle

### Stack
- LIFO structure
- Useful for parsing and undo operations

### Queue
- FIFO structure
- Useful for scheduling and buffering

### Deque
- Double-ended queue
- Useful for sliding windows and task scheduling

### Hash Table / HashMap / HashSet
- Fast average O(1) lookup
- Great for frequency counts and caching

### Tree
- Hierarchical structure
- Good for organization and search

### Binary Tree
- Each node has at most two children

### BST
- Left child smaller, right child larger

### AVL Tree
- Self-balancing BST

### Heap
- Priority queue implementation

### Trie
- Prefix tree for strings

### Graph
- Nodes and edges
- Useful for routing, social networks, dependencies

### Union Find
- Efficient disjoint-set operations

### Priority Queue
- Queue ordered by priority

### Production Use Cases
- HashMap for caching
- Trie for autocomplete
- Heap for scheduling
- Graph for dependency resolution

### Complexity Table
| Structure | Search | Insert | Delete |
|---|---:|---:|---:|
| Array | O(n) | O(n) | O(n) |
| HashMap | O(1) avg | O(1) avg | O(1) avg |
| BST | O(log n) | O(log n) | O(log n) |
| Heap | O(n) | O(log n) | O(log n) |
| Graph | O(V+E) | O(1) | O(1) |

### Interview Questions
- When would you choose a hash map over a tree?
- Why is heap useful for scheduling?

### Summary
Choosing the right data structure is key to writing efficient software.

---

## 7. Algorithms

### Definition
An algorithm is a step-by-step procedure for solving a problem.

### Why it exists
Algorithms define how efficiently a problem is solved.

### Why it is important
Algorithm choice affects runtime, memory, and scalability.

### Internal Working
Algorithms use repetition, recursion, divide and conquer, greediness, and state transitions.

### Architecture Diagram
```mermaid
flowchart TD
    A[Problem] --> B[Algorithm]
    B --> C[Implementation]
    C --> D[Complexity]
```

### Searching
- Linear Search: O(n)
- Binary Search: O(log n)

### Sorting
- Merge Sort: O(n log n)
- Quick Sort: O(n log n) average
- Heap Sort: O(n log n)

### Binary Search
```python
def binary_search(arr, target):
    left, right = 0, len(arr) - 1
    while left <= right:
        mid = (left + right) // 2
        if arr[mid] == target:
            return mid
        if arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1
```

```javascript
function binarySearch(arr, target) {
  let left = 0, right = arr.length - 1;
  while (left <= right) {
    const mid = Math.floor((left + right) / 2);
    if (arr[mid] === target) return mid;
    if (arr[mid] < target) left = mid + 1;
    else right = mid - 1;
  }
  return -1;
}
```

### DFS
Depth-first search explores as deep as possible before backtracking.

### BFS
Breadth-first search explores level by level.

### Topological Sort
A linear ordering of nodes such that edges go from earlier to later nodes.

### Dijkstra
Shortest path in non-negative weighted graphs.

### Bellman Ford
Shortest path with negative edges.

### Floyd Warshall
All-pairs shortest path.

### Kruskal / Prim
Minimum spanning tree algorithms.

### Sliding Window
Useful for arrays and strings with contiguous subarrays.

### Two Pointers
Useful for sorted arrays and linked lists.

### Greedy
Make locally optimal choices to reach a global solution.

### Divide and Conquer
Break problems into smaller independent subproblems.

### Backtracking
Try choices and undo when they fail.

### Recursion
A function calls itself on smaller subproblems.

### Dynamic Programming
Store subproblem results to avoid recomputation.

### Bit Manipulation
Use bitwise operations for compact and fast logic.

### Monotonic Stack
Useful for next greater element and histogram problems.

### Monotonic Queue
Useful for sliding window minimum/maximum.

### Prefix Sum
Efficient for range sum queries.

### Difference Array
Efficient for range updates.

### Segment Tree
Supports range queries and updates in O(log n).

### Fenwick Tree
Efficient binary indexed tree for prefix sums and updates.

### Complexity Overview
| Algorithm | Time | Space |
|---|---:|---:|
| Binary Search | O(log n) | O(1) |
| Merge Sort | O(n log n) | O(n) |
| DFS | O(V+E) | O(V) |
| Dijkstra | O((V+E) log V) | O(V) |
| DP | Varies | Varies |

### Interview Questions
- Why is merge sort preferred for stable sorting?
- What is the difference between DFS and BFS?

### Summary
Algorithmic thinking is about choosing the right method for the right problem.

---

## 8. Coding Interview Preparation

This section contains a curated bank of coding interview problems.

### Arrays
1. Two Sum
2. Three Sum
3. Container With Most Water
4. Best Time to Buy and Sell Stock
5. Product of Array Except Self
6. Maximum Subarray
7. Merge Intervals
8. Insert Interval
9. Rotate Array
10. Move Zeroes
11. Group Anagrams
12. Find Duplicates
13. Kth Largest Element
14. Top K Frequent Elements
15. Subarray Sum Equals K
16. Find Missing Number
17. Majority Element
18. Next Permutation
19. Sort Colors
20. Spiral Matrix
21. Set Matrix Zeroes
22. Valid Sudoku
23. Combination Sum
24. Permutations
25. Subsets

### Strings
26. Valid Palindrome
27. Longest Substring Without Repeating Characters
28. Longest Repeating Character Replacement
29. Group Anagrams
30. Minimum Window Substring
31. String to Integer
32. Reverse Words in a String
33. Longest Common Prefix
34. Add Binary
35. Decode String
36. Valid Parentheses
37. Generate Parentheses
38. Simplify Path
39. Word Break
40. Palindrome Partitioning
41. Implement Trie
42. Roman to Integer
43. Integer to Roman
44. Isomorphic Strings
45. Find All Anagrams
46. Multiply Strings
47. Edit Distance
48. Regular Expression Matching
49. Longest Palindromic Substring
50. ZigZag Conversion

### Hashing
51. Two Sum
52. Contains Duplicate
53. Valid Anagram
54. Top K Frequent Elements
55. Longest Consecutive Sequence
56. Subarray Sum Equals K
57. Group Anagrams
58. Find All Duplicates in an Array
59. Word Pattern
60. Isomorphic Strings
61. Count of Smaller Numbers After Self
62. Majority Element
63. Intersection of Two Arrays
64. Design HashMap
65. Design HashSet
66. LRU Cache
67. Randomized Set
68. First Unique Character
69. Find All Anagrams in a String
70. Custom Hash Function

### Linked Lists
71. Reverse Linked List
72. Merge Two Sorted Lists
73. Remove Nth Node From End
74. Linked List Cycle
75. Find Cycle Start
76. Add Two Numbers
77. Palindrome Linked List
78. Flatten Linked List
79. Copy List with Random Pointer
80. Intersection of Two Linked Lists
81. Reorder List
82. Swap Nodes in Pairs
83. Rotate List
84. Partition List
85. Remove Duplicates from Sorted List
86. Sort List
87. Reverse Nodes in k-Group
88. Middle of the Linked List
89. Design Browser History
90. Design Linked List

### Trees
91. Binary Tree Inorder Traversal
92. Binary Tree Preorder Traversal
93. Binary Tree Postorder Traversal
94. Maximum Depth of Binary Tree
95. Same Tree
96. Symmetric Tree
97. Subtree of Another Tree
98. Binary Tree Level Order Traversal
99. Construct Binary Tree from Preorder and Inorder
100. Serialize and Deserialize Tree
101. Lowest Common Ancestor
102. Validate Binary Search Tree
103. Kth Smallest Element in a BST
104. Insert into BST
105. Delete Node in a BST
106. Balanced Binary Tree
107. Diameter of Binary Tree
108. Path Sum
109. Sum Root to Leaf Numbers
110. Binary Tree Right Side View
111. Count Complete Tree Nodes
112. Flatten Binary Tree to Linked List
113. Recover Binary Search Tree
114. Populating Next Right Pointers
115. Maximum Binary Tree
116. All Nodes Distance K in Binary Tree
117. Merge Two Binary Trees
118. Binary Tree Cameras
119. Cousins in Binary Tree
120. Construct Maximum Binary Tree

### Graphs
121. Number of Islands
122. Clone Graph
123. Course Schedule
124. Course Schedule II
125. Pacific Atlantic Water Flow
126. Surrounded Regions
127. Rotting Oranges
128. Word Ladder
129. Open the Lock
130. Graph Valid Tree
131. Number of Connected Components
132. Topological Sort
133. DFS and BFS Templates
134. Find the Town Judge
135. Minimum Height Trees
136. Network Delay Time
137. Cheapest Flights Within K Stops
138. Longest Increasing Path in a Matrix
139. Min Cost to Connect All Points
140. Redundant Connection
141. Keys and Rooms
142. Clone Graph
143. Alien Dictionary
144. Critical Connections
145. Shortest Path in Binary Matrix
146. Maximum Path in Graph
147. Snake and Ladder
148. Bipartite Graph
149. Minimum Number of Vertices to Reach All Nodes
150. Eulerian Path

### Dynamic Programming
151. Climbing Stairs
152. House Robber
153. Coin Change
154. Longest Increasing Subsequence
155. Partition Equal Subset Sum
156. Word Break
157. Knapsack
158. Minimum Path Sum
159. Unique Paths
160. Decode Ways
161. Edit Distance
162. Palindrome Partitioning
163. Burst Balloons
164. Best Time to Buy and Sell Stock with Cooldown
165. Jump Game
166. Distinct Subsequences
167. Regular Expression Matching
168. Maximum Product Subarray
169. Longest Common Subsequence
170. Triangle
171. Target Sum
172. Interleaving String
173. Cherry Pickup
174. Dungeon Game
175. Minimum Cost to Climb Stairs
176. Count Ways to Build Good Strings
177. Number of Ways to Form a Target String
178. Maximum Number of K-Sum Pairs
179. Longest Arithmetic Subsequence
180. Stone Game

### Greedy
181. Jump Game
182. Gas Station
183. Partition Labels
184. Minimum Number of Arrows to Burst Balloons
185. Assign Cookies
186. Task Scheduler
187. Non-overlapping Intervals
188. Minimum Platforms
189. Largest Number
190. Meeting Rooms
191. Meeting Rooms II
192. Maximum Profit Job Scheduling
193. Reconstruct Queue
194. Minimum Cost to Connect Sticks
195. Split Array into Consecutive Subsequences
196. Candy
197. Boat to Save People
198. Merge Triplets to Form Target Triplet
199. Maximum Score from Performing Multiplication Operations
200. Valid Parenthesis String

### Sliding Window
201. Sliding Window Maximum
202. Longest Substring Without Repeating Characters
203. Minimum Size Subarray Sum
204. Fruit Into Baskets
205. Permutation in String
206. Longest Repeating Character Replacement
207. Minimum Window Substring
208. Contains Duplicate II
209. Max Consecutive Ones III
210. Subarrays with K Different Integers
211. Binary Subarrays With Sum
212. Longest Continuous Subarray
213. Max Consecutive Ones
214. Find All Anagrams in a String
215. Smallest Subarray with Sum at Least K
216. Longest Substring with At Most Two Distinct Characters
217. Sliding Window Median
218. Maximum Number of Vowels in a Subarray
219. Minimum Window Subarray
220. Count of Nice Pairs

### Two Pointers
221. Two Sum II
222. Container With Most Water
223. Valid Palindrome
224. Merge Sorted Array
225. Remove Duplicates from Sorted Array
226. Sort Colors
227. Reverse Vowels of a String
228. 3Sum
229. 3Sum Closest
230. Trapping Rain Water
231. Partition Labels
232. Minimum Window Substring
233. Reorder List
234. Palindrome Linked List
235. Move Zeroes
236. Remove Nth Node from End
237. Find the Duplicate Number
238. Shortest Unsorted Continuous Subarray
239. Intersection of Two Arrays
240. Longest Word in Dictionary through Deleting

### Backtracking
241. N Queens
242. Word Search
243. Combination Sum
244. Subsets
245. Permutations
246. Sudoku Solver
247. Palindrome Partitioning
248. Restore IP Addresses
249. Letter Combinations of a Phone Number
250. Generate Parentheses
251. Rat in a Maze
252. Partition to K Equal Sum Subsets
253. Beautiful Arrangement
254. Matchsticks to Square
255. Factor Combination
256. Binary Watch
257. Unique Paths III
258. Different Ways to Add Parentheses
259. Gray Code
260. Sum of Subarray Minimums

### Recursion
261. Fibonacci
262. Merge Sort
263. Quick Sort
264. Tower of Hanoi
265. Permutations
266. Subsets
267. Power Set
268. Path Sum
269. Reverse String
270. Pascal Triangle
271. Flatten Nested List
272. Binary Tree Traversal
273. Count Down
274. Factorial
275. Greatest Common Divisor
276. Sum of Digits
277. Number of Paths
278. Rat in a Maze
279. Combination Sum
280. Decode String

### Heaps and Queues
281. Kth Largest Element
282. Top K Frequent Elements
283. Merge K Sorted Lists
284. Find Median from Data Stream
285. Sliding Window Maximum
286. Task Scheduler
287. Smallest Number in Infinite Set
288. Maximal Square
289. Design Priority Queue
290. Design Circular Queue
291. Heapify Array
292. kth Largest in a Stream
293. Minimum Cost to Connect Sticks
294. Shortest Path with K Stops
295. Minimum Number of Refueling Stops
296. Reorganize String
297. Last Stone Weight
298. Employee Importance
299. Max Number of K-Sum Pairs
300. Timeout-based Scheduler

### Interview Tips
- Clarify the problem and constraints
- Start with brute force
- Optimize carefully
- Write clean code and test with examples

### Problem Solving Template
1. Understand the problem
2. Identify input/output
3. Think of brute force
4. Optimize
5. Verify with examples

### Summary
A strong interview candidate can explain tradeoffs clearly and code under pressure.

---

## 9. Problem Solving Techniques

### Definition
Problem solving techniques are habits and methods that help you reason about coding questions effectively.

### Why it exists
They improve speed, clarity, and correctness during interviews and production work.

### Why it is important
Strong problem solving reduces mistakes and helps you communicate efficiently.

### Internal Working
You break the problem into smaller parts, identify patterns, and validate solutions.

### Pattern Recognition
Look for known patterns such as sliding window, two pointers, binary search, DP, and graph traversal.

### Optimization
Reduce complexity by avoiding unnecessary work and reusing computed results.

### Dry Run
Trace the algorithm step by step on sample input.

### Edge Cases
Consider empty input, duplicates, negative values, very large values, and boundary conditions.

### Complexity Analysis
Always estimate time and space complexity.

### Whiteboard Coding
Practice expressing logic clearly without relying on autocomplete or IDE features.

### Communication During Interviews
Explain your assumptions, steps, and tradeoffs out loud.

### Production Scenarios
- Debug a memory issue in a queue consumer
- Optimize a slow search endpoint

### Summary
The best interviewers look for structured thinking as much as final code.

---

## 10. Production Software Engineering

### Definition
Production software engineering is the discipline of operating software reliably in real environments.

### Why it exists
Code in a repo is different from code that survives real traffic and real failures.

### Why it is important
Production systems require stability, observability, and maintainability.

### Internal Working
Teams combine development, testing, deployment, monitoring, and incident response.

### Code Reviews
Use reviews for correctness, readability, security, and maintainability.

### Pair Programming
Pairing helps share knowledge and catch mistakes early.

### Git Workflow
Use feature branches, pull requests, rebases or merges carefully, and clear commit messages.

### CI/CD Integration
Automate build, test, lint, and deployment via pipelines.

### Testing
Use unit, integration, end-to-end, contract, and smoke tests.

### Documentation
Document architecture, APIs, runbooks, and operational assumptions.

### Refactoring
Refactor in small safe steps with tests.

### Technical Debt
Technical debt is the cost of choosing convenience now over maintainability later.

### Scalability
Design for traffic growth, load, and data growth.

### Monitoring
Gather metrics for latency, throughput, errors, saturation, and availability.

### Logging
Log structured events and errors with correlation IDs.

### Observability
Observability means understanding the health and behavior of the system from signals.

### Best Practices
- Keep deployments incremental
- Use feature flags
- Track incidents and learn from them

### Common Mistakes
- No tests
- No alerts
- Hidden dependencies

### Summary
Engineering excellence is about reducing surprises in production.

---

## 11. Debugging

### Definition
Debugging is the process of identifying and fixing defects in software.

### Why it exists
Bugs are inevitable; systematic debugging reduces wasted effort.

### Why it is important
Debugging is a daily part of software engineering.

### Internal Working
You reproduce, inspect, hypothesize, test, and verify.

### Architecture Diagram
```mermaid
flowchart TD
    A[Observe Bug] --> B[Reproduce]
    B --> C[Inspect State]
    C --> D[Hypothesis]
    D --> E[Test Fix]
    E --> F[Verify]
```

### Memory Leaks
Symptoms include growing memory usage and application slowdown.

### Race Conditions
Multiple threads/processes access shared state without proper coordination.

### Deadlocks
Two or more processes wait forever on each other.

### Performance Issues
Slow algorithms or poor caching can hurt throughput.

### Slow Algorithms
Use profiling and complexity analysis to identify bottlenecks.

### Stack Overflow
Usually caused by deep recursion or excessive call depth.

### Infinite Loops
A loop never reaches the exit condition.

### Debugging Workflow
1. Reproduce the problem
2. Gather logs and state
3. Narrow scope
4. Form a hypothesis
5. Apply a minimal fix
6. Verify and monitor

### Tools
- Debuggers
- Profilers
- Logging
- Tracing tools
- Heap analyzers

### Production Tips
- Use correlation IDs
- Compare healthy vs failing traces
- Capture environment details

### Summary
The best debugging is systematic, evidence-based, and minimal.

---

## 12. Behavioral Engineering Questions

### Leadership
#### STAR Answer Example
Situation: A team missed a release deadline.\
Task: I had to stabilize delivery.\
Action: I organized scope review, improved testing, and coordinated with stakeholders.\
Result: We shipped on time with fewer defects.

### Ownership
Situation: A service had recurring customer complaints.\
Task: I owned the reliability initiative.\
Action: I traced the root cause, added monitoring, and improved error handling.\
Result: Customer issues dropped and SLOs improved.

### Conflict Resolution
Situation: Engineers disagreed on a design.\
Task: I had to align the team.\
Action: I facilitated a tradeoff discussion and aligned around a pragmatic architecture.\
Result: The team reached consensus and delivered faster.

### Mentoring
Situation: A junior engineer struggled with debugging.\
Task: I helped them improve.\
Action: I paired with them and introduced a structured debugging workflow.\
Result: Their debugging quality improved significantly.

### Difficult Bugs
Situation: A production issue appeared during peak load.\
Task: I needed to stabilize the service quickly.\
Action: I isolated the bottleneck, rolled back the risky change, and added guards.\
Result: Stability returned and we learned preventive lessons.

### Production Incidents
Situation: A deployment caused latency spikes.\
Task: I coordinated incident response.\
Action: I rolled back, communicated status, and traced the root cause.\
Result: The incident was contained and the postmortem improved future releases.

### Technical Decisions
Situation: The team debated a microservice split.\
Task: I needed to choose a path.\
Action: I evaluated traffic patterns, team size, and latency implications.\
Result: We chose a staged approach that reduced risk.

### Failures
Situation: A roadmap decision proved too ambitious.\
Task: I needed to recover trust.\
Action: I re-scoped the plan and communicated clearly.\
Result: The team delivered a smaller but higher-quality milestone.

### Success Stories
Situation: We needed to modernize legacy payment logic.\
Task: I drove the refactor.\
Action: I introduced testing, isolated adapters, and improved monitoring.\
Result: We reduced incidents and improved release confidence.

### Summary
Strong behavioral answers are structured, specific, and show judgment under pressure.

---

## 13. Interview Questions

### Beginner Questions
1. What is software engineering?\
Answer: It is the disciplined creation and maintenance of software systems.
2. What is a class?\
Answer: A class is a blueprint for creating objects.
3. What is an object?\
Answer: An object is an instance of a class.
4. What is encapsulation?\
Answer: Encapsulation hides implementation details and exposes controlled access.
5. What is inheritance?\
Answer: Inheritance lets one class reuse behavior from another.
6. What is polymorphism?\
Answer: Polymorphism allows one interface to work with different implementations.
7. What is a data structure?\
Answer: A data structure organizes data for efficient access and modification.
8. What is an algorithm?\
Answer: An algorithm is a defined procedure to solve a problem.
9. What is time complexity?\
Answer: Time complexity estimates how runtime grows with input size.
10. What is space complexity?\
Answer: Space complexity estimates additional memory needed.
11. What is a stack?\
Answer: A stack is a LIFO data structure.
12. What is a queue?\
Answer: A queue is a FIFO data structure.
13. What is a linked list?\
Answer: A linked list stores elements as nodes connected by pointers.
14. What is a binary tree?\
Answer: A binary tree is a tree where each node has at most two children.
15. What is a hash map?\
Answer: A hash map stores key-value pairs with average O(1) lookup.
16. What is a graph?\
Answer: A graph is a set of nodes connected by edges.
17. What is recursion?\
Answer: Recursion solves a problem by solving smaller instances of the same problem.
18. What is a loop?\
Answer: A loop repeats a block of code until a condition changes.
19. What is complexity analysis?\
Answer: It estimates runtime and memory growth.
20. What is a good function?\
Answer: A good function is focused, readable, and testable.

### Intermediate Questions
21. What is the difference between abstraction and encapsulation?\
Answer: Abstraction hides complexity; encapsulation hides internals.
22. What is the difference between composition and inheritance?\
Answer: Composition builds behavior from parts; inheritance reuses behavior from a parent.
23. When would you use a heap?\
Answer: For priority-based scheduling and top-k problems.
24. What is the difference between DFS and BFS?\
Answer: DFS explores depth-first; BFS explores breadth-first.
25. What is topological sorting?\
Answer: It orders nodes so dependencies come first.
26. What is dynamic programming?\
Answer: It stores subproblem results to avoid recomputation.
27. What is a greedy algorithm?\
Answer: It makes locally optimal choices to reach a global solution.
28. What is the difference between merge sort and quick sort?\
Answer: Merge sort is stable and uses extra memory; quick sort is often in-place and average O(n log n).
29. What is a trie?\
Answer: A trie is a prefix tree for string operations.
30. What is a priority queue?\
Answer: It is a queue that returns the highest-priority element first.
31. What is the difference between a set and a map?\
Answer: A set stores unique values; a map stores key-value pairs.
32. What makes code maintainable?\
Answer: Clear structure, tests, naming, and modularity.
33. What is technical debt?\
Answer: It is the cost of choosing quick solutions that will need future work.
34. Why is logging important?\
Answer: It helps debug and understand runtime behavior.
35. What is a monolith?\
Answer: A single deployable application unit.
36. What is a microservice?\
Answer: An independent service focused on one capability.
37. What is an event-driven architecture?\
Answer: Components communicate through asynchronous events.
38. What is CI/CD?\
Answer: Continuous integration and continuous delivery/deployment.
39. What is a unit test?\
Answer: A test for a small unit of logic.
40. What is an integration test?\
Answer: A test for interactions between components.

### Advanced Questions
41. How would you design a rate limiter?\
Answer: Use token buckets, sliding windows, or leaky buckets with shared state.
42. How would you design a URL shortener?\
Answer: Use a hash function, database, and redirect service with collision handling.
43. How would you avoid cascading failures?\
Answer: Use timeouts, circuit breakers, retries with backoff, and bulkheads.
44. What is the difference between eventual consistency and strong consistency?\
Answer: Strong consistency guarantees immediate visibility; eventual consistency allows temporary divergence.
45. How would you design a notification system?\
Answer: Separate producers, queues, workers, and delivery channels.
46. How would you scale a read-heavy system?\
Answer: Use caching, read replicas, denormalization, and asynchronous updates.
47. How do you handle retries safely?\
Answer: Use idempotency keys and exponential backoff.
48. What is a dead-letter queue?\
Answer: It stores messages that could not be processed successfully.
49. How do you design for high availability?\
Answer: Use redundancy, failover, health checks, and graceful degradation.
50. What is the CAP theorem?\
Answer: In a distributed system, consistency, availability, and partition tolerance cannot all be fully optimized at the same time.
51. How would you design a chat system?\
Answer: Use WebSockets, message queues, storage, presence tracking, and fan-out.
52. What is idempotency?\
Answer: Performing the same operation twice should not create duplicate side effects.
53. How do you test a distributed system?\
Answer: Use fault injection, integration tests, and chaos engineering.
54. How do you measure observability?\
Answer: Through logs, metrics, traces, and dashboards.
55. What is a circuit breaker?\
Answer: It stops repeated calls to a failing dependency.
56. How do you prevent data races?\
Answer: Use locks, atomic operations, or immutable data.
57. Why is caching important?\
Answer: It reduces latency and backend load.
58. What is a load balancer?\
Answer: It distributes traffic across instances.
59. How do you design for graceful degradation?\
Answer: Fall back to simpler behavior when dependencies fail.
60. What is a partition key?\
Answer: It determines how data is distributed in a sharded system.

### Senior Engineer Questions
61. How would you evolve a monolith into microservices?\
Answer: Use an incremental migration with bounded contexts and clear contracts.
62. What is the role of an engineering lead?\
Answer: To align technical direction, reduce risk, and improve execution.
63. How do you balance delivery speed and architectural quality?\
Answer: By making intentional tradeoffs and using guardrails.
64. How do you review architecture changes?\
Answer: Consider reliability, scalability, security, and team impact.
65. How would you manage technical debt?\
Answer: Prioritize it with business impact, keep it visible, and pay it down incrementally.
66. How do you coach engineers effectively?\
Answer: Through feedback, pairing, and ownership opportunities.
67. How do you handle disagreements on design?\
Answer: Use data, context, and explicit tradeoff discussion.
68. What metrics matter in production?\
Answer: Latency, error rate, saturation, throughput, and customer impact.
69. How do you improve system reliability?\
Answer: Use monitoring, testing, incident review, and safe deployments.
70. How do you communicate risks to stakeholders?\
Answer: Present clear impact, mitigation, and timeline.
71. How do you manage incidents?\
Answer: Contain, communicate, diagnose, remediate, and review.
72. How do you plan a large refactor?\
Answer: Break it into isolated steps with coverage and rollout safety.
73. How do you analyze a failing production system?\
Answer: Reproduce, inspect telemetry, validate hypotheses, and compare versions.
74. Why does observability matter?\
Answer: It lets teams understand system behavior and detect issues quickly.
75. How do you handle API compatibility?\
Answer: Use versioning, deprecation policies, and compatibility tests.
76. How do you improve team velocity?\
Answer: Remove friction, improve tooling, and raise code quality standards.
77. What is the value of design docs?\
Answer: They align stakeholders and reduce implementation ambiguity.
78. How do you lead through ambiguity?\
Answer: Define the problem, make assumptions explicit, and iterate.
79. How do you decide whether to build or buy?\
Answer: Evaluate cost, time to value, support, and strategic fit.
80. How do you ensure secure engineering practices?\
Answer: Apply threat modeling, code review, secrets management, and testing.

### Staff Engineer Questions
81. How do you design systems that scale across teams?\
Answer: Use shared platforms, standards, and clear ownership boundaries.
82. How do you make architecture decisions resilient to change?\
Answer: Prefer modularity, stable interfaces, and explicit tradeoffs.
83. What is your approach to platform engineering?\
Answer: Build reusable capabilities with strong governance and clear APIs.
84. How do you create leverage across many engineers?\
Answer: Through abstractions, standards, and automation.
85. How do you evaluate system complexity?\
Answer: Measure coupling, operational burden, and change cost.
86. How do you govern cross-team dependencies?\
Answer: Define contracts, SLAs, and ownership.
87. How do you shape engineering culture?\
Answer: Through practices, mentoring, and consistency.
88. How do you think about long-term platform strategy?\
Answer: Align technology choices with product and organizational growth.
89. How do you prioritize initiatives?\
Answer: Using impact, urgency, dependency, and effort.
90. What does high-leverage engineering look like?\
Answer: It improves many teams and reduces repeated effort.
91. How do you avoid over-engineering?\
Answer: Use iterative delivery and explicit assumptions.
92. How do you move from individual contribution to organizational leverage?\
Answer: By scaling practices and creating reusable systems.
93. How do you manage risk in large systems?\
Answer: Use staged rollout, feature flags, and incident readiness.
94. How do you keep teams productive during growth?\
Answer: Improve onboarding, standards, and tooling.
95. What is the role of architecture in execution?\
Answer: It reduces rework and aligns teams on direction.
96. How do you manage tradeoffs with stakeholders?\
Answer: Translate business needs into technical options and known risks.
97. How do you design for future unknowns?\
Answer: Build flexibility, not speculative complexity.
98. How do you encourage thoughtful design decisions?\
Answer: By discussing tradeoffs and documenting rationale.
99. How do you maintain engineering quality at scale?\
Answer: Through standards, automation, coaching, and review.
100. How do you create sustainable delivery?\
Answer: Balance capacity, automation, and reliability.

### Principal Engineer Questions
101. How do you define engineering strategy?\
Answer: Through platform direction, architectural principles, and long-term capability building.
102. How do you influence without authority?\
Answer: Through credibility, clarity, and aligned incentives.
103. How should a principal engineer think?\
Answer: Broadly across systems, teams, leverage, and strategic outcomes.
104. How do you design for organizational scale?\
Answer: Standardize patterns, reduce coupling, and create reusable abstractions.
105. How do you make decisions under uncertainty?\
Answer: Use hypotheses, experiments, and explicit rollback paths.
106. How do you create strategic leverage?\
Answer: Invest in reusable systems, talent, and process improvements.
107. How do you evaluate platform investments?\
Answer: Compare impact, adoption, and maintenance cost.
108. How do you drive engineering excellence?\
Answer: Sharpen systems thinking, quality standards, and operational rigor.
109. How would you lead a transformational initiative?\
Answer: Start small, hire or mentor the right people, and build momentum.
110. How do you ensure the architecture remains coherent?\
Answer: Through principles, reviews, and strong technical leadership.

### Summary
Interview success comes from clear communication, structured thinking, and practical engineering depth.

---

## 14. Production Case Studies

### URL Shortener
- Problem: map long URLs to short IDs and redirect reliably
- Design: API, key generation, storage, cache, analytics, rate limiting
- Principles: idempotency, cache, database indexing, monitoring

### Notification System
- Problem: deliver emails, SMS, push, and in-app notifications reliably
- Design: producer, queue, worker pool, retries, dead-letter queue, webhooks
- Principles: asynchronous processing, retries, observability

### Chat System
- Problem: support real-time messaging and presence
- Design: WebSockets, message store, presence service, fan-out, read receipts
- Principles: scalability, state management, event-driven architecture

### Payment Service
- Problem: handle financial transactions safely
- Design: validation, ledger, reconciliation, idempotency, audit logs, retries
- Principles: consistency, security, fault tolerance

### Inventory Management
- Problem: track stock accurately across channels
- Design: inventory service, reservation logic, event propagation, reconciliation
- Principles: eventual consistency and correctness under concurrency

### Search Engine
- Problem: index and retrieve data efficiently
- Design: crawler, indexer, ranking, search service, caching
- Principles: scale, relevance, observability

### AI Platform Backend
- Problem: serve model inference, retrieval, and orchestration
- Design: API layer, model gateway, RAG, queue, cache, monitoring
- Principles: reliability, cost control, security, evaluation

### Summary
Production case studies teach you to think about end-to-end systems, not just isolated algorithms.

---

## 15. Cheat Sheet

### OOP
- Encapsulate state
- Favor composition over inheritance
- Use interfaces for contracts

### SOLID
- Single responsibility
- Open for extension, closed for modification
- Substitute subtypes safely
- Separate interfaces
- Depend on abstractions

### Design Patterns
- Factory for object creation
- Strategy for interchangeable algorithms
- Observer for notifications
- Decorator for behavior extension
- Singleton for shared resources

### DSA
- Array: random access
- HashMap: fast lookup
- Tree: hierarchy and search
- Heap: priority queue
- Graph: relationships and traversal

### Algorithms
- Binary search for sorted arrays
- Sliding window for contiguous subarrays
- Two pointers for sorted structures
- DFS/BFS for graph traversal
- DP for overlapping subproblems
- Greedy for local optimal decisions

---

## 16. Final Revision Notes

### Interview-Ready Summary
- Focus on clarity, tradeoffs, and production thinking.
- Be able to explain your code, not just write it.
- Know core data structures, common algorithms, and object-oriented design.
- Understand the tradeoffs between monoliths, microservices, and event-driven systems.
- For interviews, present a clean problem-solving structure: understand -> brute force -> optimize -> test.

### Quantiphi-Style Interview Priorities
- Show strong software engineering fundamentals.
- Emphasize design quality, scalability, maintainability, and reliability.
- Demonstrate that you can solve coding problems and explain tradeoffs clearly.
- Be ready to discuss real-world production incidents and architectural decisions.

### Final Takeaway
The best engineers combine algorithmic skill, design discipline, and production maturity.
