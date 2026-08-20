# 01 — Core JavaScript (Deep & Complete Interview Guide)

> **Ye file JS Interview ki foundation hai.** Pehle concept samjho ki **JavaScript andar se kaam kaise karti hai** (Engine level pe), fir code dekho, aur akhir me **Interview me kya bolna hai** woh seekho.

---

## 0. JavaScript Engine & Execution Context (Base Concept — Sabse Pehle Ye Samjho!)

Agar tumhein ye samajh aa gaya ki **JavaScript code ko execute kaise karti hai**, toh Hoisting, Scope, Closure, aur `this` automatic samajh aa jayenge!

### Samajh (How JS Code Runs):
JavaScript ek **Single-Threaded** aur **Synchronous** language hai. Iska matlab: ek baar me sirf ek hi line code execute hoga, upar se neeche.

Jab bhi tum JS code chalate ho, JS Engine (jaise Chrome ka V8) ek **Global Execution Context (GEC)** banata hai. Execution Context 2 phases me chalta hai:

1. **Phase 1: Memory Creation Phase (Creation Phase)**
   - Engine poore code me ghoomta hai aur saare **Variables** aur **Functions** ke liye memory allocate karta hai.
   - `var` variables ko memory milti hai aur unki value **`undefined`** set hoti hai.
   - `function` declarations ko memory milti hai aur unka **poora code store** kar liya jata hai.
   - `let` aur `const` ko bhi memory milti hai, lekin unko **uninitialized** chhod diya jata hai (jisse Temporal Dead Zone banta hai).

2. **Phase 2: Code Execution Phase**
   - Ab Engine code ko line-by-line chalata hai.
   - Variables me actual values assign hoti hain (`a = 10`).
   - Jab koi function call hota hai, toh us function ke liye ek naya **Function Execution Context (FEC)** ban jata hai aur Call Stack me push ho jata hai.

---

## A. Variables — `var`, `let`, `const`

### Samajh (Deep Explanation):
Purane JS (ES5) me sirf `var` tha. ES6 (2015) me `let` aur `const` aaye kyunki `var` se bahut bugs aate the.

1. **Scope Difference:**
   - **`var` is Function-Scoped (ya Global-Scoped):** Agar `var` kisi `if`, `for`, ya `{}` block ke andar hai, toh wo bahar leak ho jata hai! Sirf `function` ke andar band rehta hai.
   - **`let` and `const` are Block-Scoped:** Ye `{}` (curly braces) ke bahar bilkul nahi nikal sakte.

2. **Redeclaration & Reassignment:**
   - `var`: Re-declare bhi kar sakte ho (`var a = 1; var a = 2;`) aur re-assign bhi.
   - `let`: Re-assign kar sakte ho (`b = 2`), lekin same scope me re-declare nahi kar sakte (`let b = 2` Error dega).
   - `const`: Na re-declare kar sakte ho, na re-assign (`const c = 1; c = 2;` TypeError dega).

3. **`const` Object / Array Mutation Trap (Interview Question!):**
   - `const` ka matlab ye nahi ki value badal nahi sakti. Iska matlab hai **reference (memory address)** badal nahi sakta.
   - Stack memory me reference store hota hai, aur Heap memory me object/array ki actual values.
   - Isliye `const arr = [1,2]` me `arr.push(3)` chalega (kyunki heap memory me array change hua, address nahi badla). Par `arr = [9]` error dega (kyunki address change ho raha hai).

### Code Examples:

```js
// 1. Block Scope vs Function Scope
if (true) {
  var x = 10;   // Block ke bahar nikal jayega!
  let y = 20;   // Block ke andar hi rahega
  const z = 30; // Block ke andar hi rahega
}
console.log(x); // 10 (Leak ho gaya)
console.log(y); // ❌ ReferenceError: y is not defined
console.log(z); // ❌ ReferenceError: z is not defined

// 2. const Mutation
const user = { name: "Amit" };
user.name = "Rahul";    // ✅ Chalega! Object ka andar ka data change kar rahe hain.
console.log(user.name); // "Rahul"

user = { name: "Pooja" }; // ❌ TypeError: Assignment to constant variable.
```

### Interview me kya bolna hai (English Response):
> "`var` is function-scoped and gets hoisted with an initial value of `undefined`. `let` and `const` are block-scoped and stay in the Temporal Dead Zone until declared. `var` allows redeclaration and reassignment, `let` allows reassignment but not redeclaration, and `const` allows neither reassignment nor redeclaration. However, `const` only prevents reassignment of the variable binding itself — if `const` holds an object or array, its properties or elements can still be mutated."

---

## B. Hoisting & Temporal Dead Zone (TDZ)

### Samajh (Deep Explanation):

#### 1. Hoisting kya hota hai?
Hoisting ka matlab ye nahi ki JS apka code physically top pe copy-paste kar deta hai!
Hoisting engine ke **Memory Creation Phase** ka result hai. Execution se pehle hi JS Engine saare variable aur function declarations ko memory me jagah de deta hai. Isliye aap declaration se pehle variables ya functions ko access kar paate ho.

#### 2. Diff between `var`, `let`, `const` hoisting:
- **`var` hoisting:** Memory Phase me `var` ko memory milti hai aur uski default value **`undefined`** set hoti hai. Agar aap declaration se pehle console.log karoge, toh error nahi aayega, `undefined` print hoga.
- **Function Declarations:** Complete function body memory me store ho jaati hai. Isliye function ko banne se pehle bhi call kar sakte ho!
- **`let` & `const` hoisting (TDZ):** `let` aur `const` bhi hoist hote hain! Lekin unhe `undefined` se initialize nahi kiya jata. Unko ek special state me rakha jata hai jisko **Temporal Dead Zone (TDZ)** bolte hain.

#### 3. Temporal Dead Zone (TDZ) kya hai?
TDZ wo time period/zone hai Jab scope start hone se lekar `let`/`const` ki line declare hone tak variable memory me exist toh karta hai lekin access nahi kiya ja sakta. Agar aap TDZ ke andar us variable ko access karne ki koshish karoge, toh JS **`ReferenceError: Cannot access 'b' before initialization`** fekega.

### Code Examples:

```js
// 1. var Hoisting
console.log(a); // Output: undefined  (Error nahi aaya kyunki var a hoist ho gaya)
var a = 5;

// 2. let / const Hoisting (TDZ Example)
// --- TDZ for 'b' starts here ---
console.log(b); // ❌ ReferenceError: Cannot access 'b' before initialization
let b = 10;     // --- TDZ for 'b' ends here ---

// 3. Function Declaration Hoisting
greet(); // Output: "Hello!" (Functions poore hoist hote hain)
function greet() {
  console.log("Hello!");
}

// 4. Function Expression / Arrow Function Hoisting Trap!
sayHi(); // ❌ TypeError: sayHi is not a function
var sayHi = function() {
  console.log("Hi!");
};
// Reason: 'var sayHi' hoist hua as undefined. 'undefined()' call karoge toh TypeError aayega!
```

### Interview me kya bolna hai:
> "Hoisting is JavaScript's default behavior of allocating memory for variable and function declarations during the Memory Creation Phase before code execution. Function declarations are hoisted completely with their definitions. `var` declarations are hoisted and initialized to `undefined`. `let` and `const` are also hoisted, but they remain uninitialized in the Temporal Dead Zone (TDZ) — the region between the start of the scope and their declaration line — accessing them during TDZ results in a `ReferenceError`."

---

## C. `==` vs `===` & Type Coercion

### Samajh:
- **`==` (Abstract / Loose Equality):** Ye comparison se pehle **Implicit Type Coercion (automatic type conversion)** karta hai. Agar dono side ka data type alag hai, toh JS dono ko same type me convert karke compare karta hai.
- **`===` (Strict Equality):** Ye **Type + Value** dono check karta hai. Koi type conversion nahi hota. Agar types alag hain, toh direct `false`.

### Important Conversion Rules (`==` ke liye):
1. String vs Number $\rightarrow$ String Number me convert hota hai (`"5" == 5` $\rightarrow$ `5 == 5` $\rightarrow$ `true`).
2. Boolean vs Any $\rightarrow$ Boolean Number me convert hota hai (`true` $\rightarrow$ `1`, `false` $\rightarrow$ `0`).
3. `null == undefined` Hamesha `true` hota hai (dono empty values mani jaati hain).
4. `NaN` (Not a Number) Special case hai: `NaN` kisi ke barabar nahi hota, **khud ke bhi nahi!** (`NaN == NaN` $\rightarrow$ `false`).

### Code Examples:

```js
5 == "5"           // true  (String "5" converted to Number 5)
5 === "5"          // false (Number !== String)

0 == false         // true  (false converted to 0)
0 === false        // false (Number !== Boolean)

null == undefined  // true  (Special rule in JS spec)
null === undefined // false (object/undefined types differ)

NaN == NaN         // false (NaN is never equal to anything)

// Array comparison traps
[] == false        // true  ([] converted to "" -> 0, false -> 0)
[] == []           // false (Dono arrays alag memory reference point karte hain!)
```

### NaN Check Kaise Karte Hain?
`NaN === NaN` false dega, isliye check karne ke liye `Number.isNaN(val)` use karte hain.

### Interview me kya bolna hai:
> "`==` checks for equality after performing implicit type coercion if the operand types differ. `===` checks for strict equality without type coercion, requiring both value and type to be identical. I always use `===` in production code to avoid unpredictable behavior caused by implicit coercion."

---

## D. Truthy vs Falsy Values

### Samajh:
JS me har value implicitly boolean `true` ya `false` ban sakti hai jab use `if()` condition ya logical check me dala jata hai.

**Sirf 6 Falsy Values hoti hain JS me (Yaad rakhna!):**
1. `false`
2. `0` (aur `-0`, `0n`)
3. `""` (empty string)
4. `null`
5. `undefined`
6. `NaN`

Baaki **SAB KUCH Truthy** hota hai! (Including Empty Array `[]`, Empty Object `{}`, `"0"`, `"false"`, negative numbers `-1`).

### Code Example:
```js
if ([]) {
  console.log("Empty Array TRUTHY hai!"); // ✅ Ye print hoga!
}
if ({}) {
  console.log("Empty Object bhi TRUTHY hai!"); // ✅ Ye bhi print hoga!
}
if ("0") {
  console.log("String '0' TRUTHY hai!"); // ✅ Print hoga
}

// Trap Check:
const items = [];
if (items.length) {
  // 0 is falsy, so this won't run if empty
}
```

---

## E. `null` vs `undefined`

### Samajh:
| Feature | `undefined` | `null` |
|---|---|---|
| **Meaning** | Value abhi tak assign nahi hui hai (JS Engine khud deta hai) | Developer ne jaan-boojh ke "Empty / No Value" assign kiya hai |
| **Type (`typeof`)** | `"undefined"` | `"object"` (⚠️ JS ka historical bug, abhi tak fixed nahi hai) |
| **Default Return** | Functions bina `return` ke `undefined` return karte hain | APIs response me data na milne par `null` bhejti hain |

### Code Example:
```js
let a;
console.log(a);        // undefined (Engine ne set kiya)
console.log(typeof a); // "undefined"

let b = null;
console.log(b);        // null (Developer ne explicitly khaali rakha)
console.log(typeof b); // "object" (Historical bug in JS)
```

---

## F. Scope & Closures 🔥 (Top Interview Topic)

### 1. Lexical Scope (Lexical Environment) kya hai?
Child function apne parent function ke saare variables ko access kar sakta hai. Isko **Lexical Scope** bolte hain. Scope static hota hai — jahan function likha gaya hai, wahan se taye hota hai.

### 2. Closure kya hai? (Deep Explanation)
Jab ek inner function apne outer function ke scope variables ko **access karta hai aur outer function execute ho ke return ho chuka hota hai**, fir bhi inner function un variables ko yaad rakhta hai. Is combo (Function + Lexical Scope Environment) ko **Closure** kehte hain.

**Mechanics:** Jab outer function return hota hai, uski local memory garbage collect honi chahiye thi. Lekin JS dekhta hai ki inner function abhi bhi outer variable ko reference kar raha hai, toh JS outer variable ko memory heap me preserve kar leta hai.

### Code Examples:

```js
// Basic Closure Example
function createCounter() {
  let count = 0; // Outer variable
  
  return function increment() {
    count++; // Inner function accessing outer variable
    console.log(count);
  };
}

const counter1 = createCounter(); // createCounter execute hoke khatam ho gaya
counter1(); // 1  (count ki value 0 se 1 ho gayi, yaad rakhi!)
counter1(); // 2  (count memory me alive hai!)

const counter2 = createCounter(); // Naya independent closure ban gaya
counter2(); // 1
```

### Closures ke Practical Use Cases:
1. **Data Privacy / Encapsulation:** Private variables banana jisse bahar se koi modify na kar sake.
2. **Currying & Higher-Order Functions.**
3. **Debounce & Throttle functions.**
4. **React Hooks:** `useState` aur `useEffect` closure ke dam par hi state maintain karte hain.

### Classic Interview Trap Question (`for` loop + `setTimeout`):

```js
// TRAP CODE:
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// Output: 3, 3, 3  ❌ (Kyunki 'var' function-scoped/global hai. Jab tak setTimeout chala, loop poora hoke i=3 ho chuka tha!)

// FIX 1 (Using 'let'):
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// Output: 0, 1, 2  ✅ ('let' block-scoped hai, har iteration me NAYA 'i' closure banta hai)

// FIX 2 (Using IIFE Closure if using 'var'):
for (var i = 0; i < 3; i++) {
  (function(currentI) {
    setTimeout(() => console.log(currentI), 100);
  })(i);
}
// Output: 0, 1, 2 ✅
```

### Interview me kya bolna hai:
> "A closure is the combination of a function bundled together with references to its surrounding lexical environment. In simple terms, a closure gives an inner function access to an outer function's scope even after the outer function has finished executing. Closures are commonly used for data privacy/encapsulation, function currying, implementation of debounce/throttle, and managing state in React hooks."

---

## G. The `this` Keyword & Binding Rules 🔥

### Samajh:
JavaScript me `this` keyword dynamic hota hai. `this` kis object ko point karega, ye **is baat par depend karta hai ki function KAISE CALL hua hai** (call site par), na ki kahan likha gaya hai.

### The 5 Rules of `this`:

1. **Implicit Binding (Method Call):**
   Agar function kisi object ke dots (`.`) se call ho raha hai (`obj.fn()`), toh `this` wo `obj` hoga.
2. **Explicit Binding (`call`, `apply`, `bind`):**
   Developer force karta hai ki `this` kya hona chahiye.
3. **`new` Keyword Binding (Constructor Call):**
   `new Person()` chalane par `this` ek naye khaali object `{}` ko point karta hai.
4. **Default Binding (Direct Function Call):**
   Bina kisi dot ke simple function call `show()` karne par normal mode me `this` = `window` (browser) / `global` (node) hota hai. **Strict mode (`"use strict"`) me `this` = `undefined` hota hai.**
5. **Arrow Functions (`() => {}`):**
   Arrow functions ka apna koi `this` nahi hota! Unka `this` **Lexical** hota hai — yaani unke parent scope se `this` inherit hota hai.

### Code Examples:

```js
const user = {
  name: "Amit",
  printName() {
    console.log(this.name);
  },
  printArrow: () => {
    console.log(this.name);
  }
};

user.printName();  // Output: "Amit" (Implicit binding: user ne call kiya)
user.printArrow(); // Output: undefined (Arrow function inherits from Global scope where name is undefined)

// Losing 'this' context trap:
const fn = user.printName;
fn(); // Output: undefined (or Error in strict mode! Kyunki direct call ho raha hai -> Default Binding)
```

### `call`, `apply`, `bind` me kya difference hai?

- **`call()`:** Function ko turant execute karta hai. Arguments **comma separated** paas kiye jaate hain.
- **`apply()`:** Function ko turant execute karta hai. Arguments **Array** ke form me paas kiye jaate hain.
- **`bind()`:** Function ko turant execute NAHI karta. Ye ek **naya bound function return** karta hai jise aap baad me kabhi bhi call kar sakte ho.

```js
function introduce(city, country) {
  console.log(`${this.name} lives in ${city}, ${country}`);
}

const person = { name: "Amit" };

// 1. call (Comma)
introduce.call(person, "Indore", "India"); // "Amit lives in Indore, India"

// 2. apply (Array)
introduce.apply(person, ["Indore", "India"]); // "Amit lives in Indore, India"

// 3. bind (Baad me call karne ke liye)
const boundFn = introduce.bind(person, "Indore", "India");
boundFn(); // "Amit lives in Indore, India"
```

### Interview me kya bolna hai:
> "`this` in JavaScript refers to the object executing the current function, determined dynamically at call-time based on how the function is invoked. There are five main binding mechanisms: implicit binding (object methods), explicit binding (`call`, `apply`, `bind`), constructor binding (`new`), default binding (`window` or `undefined` in strict mode), and lexical binding for arrow functions. Arrow functions do not bind their own `this`; instead, they retain the `this` value of the enclosing lexical scope."

---

## H. Event Loop & Asynchronous JavaScript 🔥🔥 (Senior Level Topic)

### Samajh (Deep Step-by-Step Architecture):

JS Single-Threaded hai, fir bhi timer, API calls, file read jaise async kaam ek saath kaise hote hain? **Browser environment** ki wajah se!

#### Components of JS Runtime:
1. **Call Stack:** Jahan synchronous code execute hota hai (Single thread).
2. **Web APIs (Browser C++ Background Threads):** `setTimeout`, `fetch()`, DOM events (`addEventListener`), `setInterval`. JS inka kaam Browser ko hand-off kar deta hai.
3. **Microtask Queue:** Promises (`.then`, `.catch`, `.finally`), `async/await`, `queueMicrotask`, `MutationObserver`. (⚡ **HIGHEST PRIORITY!**)
4. **Macrotask Queue (Callback Queue):** `setTimeout`, `setInterval`, `setImmediate`, I/O tasks.
5. **Event Loop:** Ek constant monitor jo check karta hai: *"Kya Call Stack khaali hai?"*
   - Agar Call Stack khaali hai $\rightarrow$ Pehle **Microtask Queue ke SAARE tasks** finish karega.
   - Uske baad **Macrotask Queue se SIRF EK task** uthayega aur Call Stack me daal dega.

### Classic Output-Based Question (Every Interview!):

```js
console.log("1: Synchronous");

setTimeout(() => {
  console.log("2: Macrotask (setTimeout)");
}, 0);

Promise.resolve().then(() => {
  console.log("3: Microtask (Promise)");
});

console.log("4: Synchronous");

// OUTPUT:
// 1: Synchronous
// 4: Synchronous
// 3: Microtask (Promise)
// 2: Macrotask (setTimeout)
```

#### Step-by-Step Tracing:
1. `console.log("1")` $\rightarrow$ Call Stack me gaya, print hua **"1"**.
2. `setTimeout` $\rightarrow$ Web API me timer start hua. Expiry par callback **Macrotask Queue** me gaya.
3. `Promise.resolve().then()` $\rightarrow$ Callback **Microtask Queue** me gaya.
4. `console.log("4")` $\rightarrow$ Call Stack me gaya, print hua **"4"**.
5. Call Stack khaali ho gaya! Event loop jagta hai.
6. Event Loop microtask queue dekhta hai $\rightarrow$ Promise callback run hota hai, print hua **"3"**.
7. Microtask queue khaali! Ab macrotask queue se `setTimeout` callback leke execute karta hai, print hua **"2"**.

### Interview me kya bolna hai:
> "JavaScript runs on a single thread with a single Call Stack. Asynchronous operations like `setTimeout` or `fetch` are handled by Web APIs provided by the browser. When async tasks complete, their callbacks are sent to either the Microtask Queue (Promises, async/await) or the Macrotask Queue (timers, DOM events). The Event Loop constantly monitors the Call Stack. Once the stack is empty, it processes all tasks in the Microtask Queue first before processing one task from the Macrotask Queue. This is why Promise callbacks always execute before `setTimeout` callbacks even with 0ms delay."

---

## I. Callbacks $\rightarrow$ Promises $\rightarrow$ `async/await`

### 1. Callback Hell (The Problem):
Jab asynchronous code ek ke andar ek nest hone lagta hai, code maintain karna namumkin ho jata hai (Pyramid of Doom). Iske do drawbacks the: Callback Hell aur **Inversion of Control** (kisi 3rd party function me apna callback de Dena bina guarantee ki wo kab/kitni baar chalega).

### 2. Promises (ES6 Solution):
Promise ek object hai jo future me kisi async operation ki completion ya failure ki value ko represent karta hai.

**3 States of Promise:**
- `Pending`: Initial state (kam chalu hai).
- `Fulfilled` (Resolved): Operation successful, data mil gaya (`.then()` chalega).
- `Rejected`: Operation failed, error aaya (`.catch()` chalega).

```js
// Creating a Promise
const fetchData = new Promise((resolve, reject) => {
  let success = true;
  if (success) resolve("Data loaded!");
  else reject("Server Error");
});

// Consuming Promise
fetchData
  .then((res) => console.log(res))
  .catch((err) => console.error(err))
  .finally(() => console.log("Cleanup completed"));
```

### 3. `async / await` (ES8 Modern Solution):
Ye Promise ke upar ek **syntactic sugar** hai jisse async code bilkul synchronous jaisa dikhta hai.
- `async` keyword function ko hamesha ek **Promise return** karwata hai.
- `await` keyword promise resolve hone tak function ki execution pause karke rakhta hai (non-blocking for main thread).

```js
async function getUserData() {
  try {
    const response = await fetch("https://api.example.com/user");
    if (!response.ok) throw new Error("User not found");
    const data = await response.json();
    return data;
  } catch (error) {
    console.error("Error fetching data:", error.message);
  }
}
```

### Promise Combinators (Tricky Interview Topic):

| Method | Behavior | Use Case |
|---|---|---|
| `Promise.all([p1, p2])` | **Sab resolve hone chahiye.** Agar Ek bhi fail hua, toh poora immediately REJECT ho jata hai. | Multiple APIs load karni ho jab saara data ek saath chahiye. |
| `Promise.allSettled([p1, p2])` | **Kabhi reject nahi hota.** Sabka status array me deta hai (`fulfilled` ya `rejected`). | Dashboards jahan ek widget fail hone pe baki stop na ho. |
| `Promise.race([p1, p2])` | Jo pehle settle ho (chahe **Resolve** ho ya **Reject**), wo return kar deta hai. | Timeout handling (API call vs Timeout Promise). |
| `Promise.any([p1, p2])` | Jo pehle **SUCCESS (Fulfilled)** ho wo return karega. All fail hone par AggregateError. | Alternate mirror servers se data fetch karna. |

### Sequential vs Parallel Execution (Performance Trick):

```js
// ❌ SEQUENTIAL (Slow — total 3 sec):
const user = await fetchUser(); // 1 sec
const posts = await fetchPosts(); // 2 sec

// ✅ PARALLEL (Fast — total 2 sec):
const [user, posts] = await Promise.all([fetchUser(), fetchPosts()]);
```

---

## J. Array Methods (Machine Test & Coding Round Must-Have)

### Quick Summary Table:

| Method | Purpose | Returns | Original Array Mutate Karta Hai? |
|---|---|---|---|
| `map()` | Har element pe transform operation chalata hai | Naya Array (same length) | ❌ No |
| `filter()` | Condition match hone wale elements leta hai | Naya Filtered Array | ❌ No |
| `reduce()` | Array ke saare elements ko 1 single value me accumulate karta hai | Single Value (Number/Object/Array) | ❌ No |
| `find()` | Condition pass karne wala **pehla element** deta hai | Single Element (ya `undefined`) | ❌ No |
| `findIndex()` | Pehle matching element ka **index** | Number (-1 if not found) | ❌ No |
| `some()` | Check karta hai kya **kam se kam 1 element** condition pass karta hai | `true` / `false` | ❌ No |
| `every()` | Check karta hai kya **SAARE elements** condition pass karte hain | `true` / `false` | ❌ No |
| `slice(start, end)` | Sub-array extract karta hai | Naya Array | ❌ No |
| `splice(start, count, items)` | Array me elements remove/insert karta hai | Removed Elements | ✅ **YES** |
| `sort()` | Elements ko sort karta hai | Sorted Array | ✅ **YES** |

### Code Examples:

```js
const numbers = [1, 2, 3, 4, 5];

// 1. map
const doubled = numbers.map(n => n * 2); // [2, 4, 6, 8, 10]

// 2. filter
const evens = numbers.filter(n => n % 2 === 0); // [2, 4]

// 3. reduce (Sum example)
const total = numbers.reduce((acc, curr) => acc + curr, 0); // 15

// 4. sort Trap!
const mixedNums = [10, 5, 2, 1, 8];
mixedNums.sort(); 
console.log(mixedNums); // Output: [1, 10, 2, 5, 8] ❌ (Default sort treats numbers as strings!)

// Fix: Always pass comparator function
mixedNums.sort((a, b) => a - b); // Ascending: [1, 2, 5, 8, 10] ✅
```

### Interview Polyfills (Coding Round me poocha ja sakta hai):

```js
// Polyfill for Array.prototype.map
Array.prototype.myMap = function (cb) {
  let result = [];
  for (let i = 0; i < this.length; i++) {
    result.push(cb(this[i], i, this));
  }
  return result;
};
```

---

## K. `slice` vs `splice` vs `split`

```js
// 1. slice(startIndex, endIndex) — Array & String dono par chalta hai, non-mutating
const arr = [10, 20, 30, 40, 50];
const sub = arr.slice(1, 4); // [20, 30, 40] (Index 4 is excluded)
console.log(arr); // [10, 20, 30, 40, 50] (Original unchanged)

// 2. splice(startIndex, deleteCount, item1, item2) — SIRF Array par, MUTATING
const fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits.splice(2, 1, "Lemon", "Kiwi"); // Index 2 se 1 item hatao ("Apple"), aur Lemon, Kiwi ghusa do
console.log(fruits); // ["Banana", "Orange", "Lemon", "Kiwi", "Mango"]

// 3. split(separator) — SIRF String par, String ko Array banata hai
const str = "JavaScript-React-Node";
const strArr = str.split("-"); // ["JavaScript", "React", "Node"]
```

---

## L. Primitive vs Reference Types & Deep Copy vs Shallow Copy

### 1. Memory Storage:
- **Primitives (`number`, `string`, `boolean`, `null`, `undefined`, `symbol`, `bigint`):**
  - **Stack Memory** me store hote hain.
  - Passed/Copied **by Value**. Changing copy does not affect original.
- **References (`object`, `array`, `function`):**
  - **Heap Memory** me data store hota hai, aur Stack memory me us Heap ka **Address (Reference)** rehta hai.
  - Passed/Copied **by Reference**. Copy modify karne par Original bhi badal jayega!

### 2. Shallow Copy vs Deep Copy:

- **Shallow Copy:** Top-level properties naye address pe copy hongi, lekin nested objects/arrays ka reference purane se hi link rahega.
  - Methods: `{ ...obj }`, `Object.assign({}, obj)`, `arr.slice()`.
- **Deep Copy:** Har level ki property recursively naye memory location par copy hogi. Completely independent.
  - Methods: `structuredClone(obj)` (Modern Native Web API), `JSON.parse(JSON.stringify(obj))` (Older workaround).

```js
const original = {
  name: "Amit",
  details: { city: "Indore" }
};

// Shallow Copy
const shallow = { ...original };
shallow.details.city = "Bhopal";
console.log(original.details.city); // "Bhopal" ⚠️ Original badal gaya!

// Deep Copy
const deep = structuredClone(original);
deep.details.city = "Delhi";
console.log(original.details.city); // "Bhopal" ✅ Original safe raha!
```

> ⚠️ **`JSON.parse(JSON.stringify(obj))` Limit:** Ye method `undefined`, `Function`, `Symbol`, `Date`, `NaN` ko drop kar deta hai ya null bana deta hai. Isliye modern apps me `structuredClone()` use karna best hai.

---

## M. Prototype & Prototypal Inheritance

### Samajh:
JavaScript Object-Oriented hai lekin traditional classes jaisa nahi. JS me **Prototypal Inheritance** chalta hai.

Har JS Object ke paas ek hidden internal link hota hai jise **`[[Prototype]]`** (ya code me `__proto__`) bolte hain. Ye apke object ko uske parent prototype object se connect karta hai.

### Prototype Chain:
Jab aap object pe koi property ya method search karte ho (`obj.toString()`):
1. JS Engine pehle check karta hai ki kya wo property khud object ke andar hai?
2. Agar nahi milti, toh JS upar uske `__proto__` (prototype) me jaata hai.
3. Agar wahan bhi nahi milti, toh `Object.prototype` me search karta hai.
4. Chain tab khatam hoti hai jab prototype **`null`** ho jata hai. Is mechanism ko **Prototype Chain** bolte hain.

```js
const animal = {
  eats: true,
  walk() {
    console.log("Animal walks");
  }
};

const dog = {
  barks: true,
  __proto__: animal // Inheritance establish kar diya
};

console.log(dog.barks); // true
console.log(dog.eats);  // true (Found via prototype chain!)
dog.walk();             // "Animal walks"
```

> **Note:** ES6 `class` syntax behind-the-scenes ishi Prototypal Chain par bas syntactic sugar hai.

---

## N. Important Miscellaneous Topics

### 1. `Map` vs Object & `Set` vs Array

- **`Map` vs Object:**
  - Object me keys sirf `String` ya `Symbol` ho sakti hain. `Map` me key koi bhi data type ho sakti hai (Object, Function, Number).
  - `Map` me entries ki insertion order preserve rehti hai. `Map.prototype.size` se direct count milta hai.
- **`Set` vs Array:**
  - `Set` sirf **Unique values** store karta hai. Duplicates allow nahi karta.
  - Array deduplication magic formula: `const unique = [...new Set(arr)]`.

### 2. Arrow Functions vs Regular Functions (Summary Table)

| Feature | Regular Function | Arrow Function |
|---|---|---|
| **`this` Binding** | Dynamic (Call-site pe depend karta hai) | Lexical (Outer scope se inherit karta hai) |
| **`arguments` Object** | Available hota hai | Available nahi hota (`...rest` parameter use karo) |
| **Constructor (`new`)** | `new` ke sath call kar sakte hain | `new` ke sath TypeError dega |
| **Hoisting** | Function declaration fully hoist hota hai | Variable hoisting rules apply hote hain (TDZ) |

### 3. Debounce vs Throttle (Closure Real-world Example)

- **Debouncing:** Event triggered hone ke baad thoda wait karta hai. Jab tak user type karna ya click karna **ROK NA DE**, tab tak main function call nahi hota. (Use case: Search Bar Autocomplete Input).
- **Throttling:** Event kitni baar bhi trigger ho, main function ek **FIXED INTERVAL** (e.g., Every 500ms) par hi execute hoga. (Use case: Window Resize, Scroll event listener).

```js
// Debounce Function Implementation
function debounce(fn, delay) {
  let timer;
  return function (...args) {
    clearTimeout(timer); // Purana timer cancel karo
    timer = setTimeout(() => {
      fn.apply(this, args);
    }, delay);
  };
}
```

### 4. Event Bubbling, Capturing & Event Delegation

- **Event Bubbling:** Jab koi element click hota hai, event sabse andar wale element (Target) se start ho ke **UPAR Parent $\rightarrow$ Body $\rightarrow$ Window** tak bubble karta hai. (Default phase).
- **Event Capturing (Trickling):** Event **Window se DOWN target element** tak aata hai (`addEventListener(fn, true)`).
- **Event Delegation:** Har child element par alag-alag event listener lagane ki jagah **Parent element par 1 single event listener** lagate hain aur `e.target` se pata karte hain kaun sa child click hua. Performance improvement hoti hai!

### 5. `localStorage` vs `sessionStorage` vs `Cookie`

| Property | `localStorage` | `sessionStorage` | `Cookie` |
|---|---|---|---|
| **Capacity** | ~5MB - 10MB | ~5MB | ~4KB |
| **Expiration** | Lifetime (Jab tak manual clear na karein) | Tab / Browser window close hone par clear | Expiry date config se set hota hai |
| **Server Transfer** | Never (Client side only) | Never (Client side only) | **Har HTTP Request ke sath server pe jaata hai** |

---

## O. Tricky Output-Based Questions (For Machine & Screening Rounds)

Try to guess the output before reading comments!

```js
// 1. Implicit Coercion
console.log(1 + "2" + 3);  // "123" (String concatenation)
console.log(1 + + "2" + 3); // 6  (Unary + converts "2" to number 2: 1 + 2 + 3 = 6)
console.log("5" - 2);       // 3  (- operator forces number conversion)
console.log("5" + 2);       // "52" (+ operator prefers string concatenation)

// 2. Floating Point Precision
console.log(0.1 + 0.2 === 0.3); // false! (0.1 + 0.2 is 0.30000000000000004 due to binary IEEE 754 precision)

// 3. Array Coercion
console.log([] + []); // "" (Empty string)
console.log([] + {}); // "[object Object]"

// 4. Comparison Chaining
console.log(1 < 2 < 3); // true  (1 < 2 is true -> true < 3 -> 1 < 3 -> true)
console.log(3 > 2 > 1); // false (3 > 2 is true -> true > 1 -> 1 > 1 -> false)

// 5. typeof Operators
console.log(typeof typeof 1); // "string" (typeof 1 is "number", typeof "number" is "string")
```

---

## ⚡ Final Revision Checklist (Before F2F Interview)

Be prepared to write code or speak for 2 minutes on each:
1. **Execution Context**: Creation Phase vs Execution Phase.
2. **`var` vs `let` vs `const`**: Scope, redeclaration, and Temporal Dead Zone (TDZ).
3. **Hoisting**: Difference between `var`, `let`/`const`, and Function declarations.
4. **Closures**: Definition, memory retention, `for` loop `setTimeout` bug fix, private variable use case.
5. **`this` Keyword**: 5 rules of `this`, Arrow vs Regular function `this`, `call`/`apply`/`bind`.
6. **Event Loop**: Call stack, Web API, Microtask queue (Promises) vs Macrotask queue (`setTimeout`), execution priority order.
7. **Promises & `async/await`**: States, error handling with `try...catch`, `Promise.all` vs `allSettled`.
8. **Array Methods**: `map`, `filter`, `reduce`, `slice` vs `splice`, `sort((a,b)=>a-b)` comparison function.
9. **Prototype Chain**: Prototypal inheritance mechanism in JS.
10. **Debounce vs Throttle**: Concepts & code implementation.

➡️ Next File: **[02-react.md](02-react.md)**
