# 01 — Core JavaScript

> **Ye file sabse important hai.** Machine test aur F2F dono me JS aayega. Har sawal ka format: **Hinglish samajh** + **interview me kya bolna hai**.

---

## A. Variables — `var`, `let`, `const`

**Samajh:**
- `var` — purana. Function-scoped. Redeclare + update dono ho sakta hai. Hoist hota hai `undefined` ke saath.
- `let` — block-scoped (`{ }` ke andar). Update ho sakta, redeclare nahi.
- `const` — block-scoped. Na update, na redeclare. **Lekin object/array ke andar ka data badal sakta hai.**

```js
var a = 1; var a = 2;      // ✅ chalega
let b = 1; let b = 2;      // ❌ SyntaxError
const c = 1; c = 2;        // ❌ TypeError

const arr = [1, 2];
arr.push(3);               // ✅ chalega! [1,2,3]
arr = [9];                 // ❌ TypeError — reference badla, wo nahi ho sakta
```

```js
if (true) { var x = 10; let y = 20; }
console.log(x); // 10   (var function-scoped, block se leak ho gaya)
console.log(y); // ❌ ReferenceError (let block ke andar hi hai)
```

**Interview answer:**
> "`var` is function-scoped and gets hoisted with the value `undefined`. `let` and `const` are block-scoped and stay in the Temporal Dead Zone until initialized, so accessing them before declaration throws a ReferenceError. `const` can't be reassigned, but if it holds an object or array, the contents can still be mutated. In practice I use `const` by default and `let` only when I need to reassign."

**Follow-up: "TDZ kya hai?"**
> "Temporal Dead Zone — the period between entering the scope and the actual `let`/`const` declaration line. The variable exists but is uninitialized, so reading it throws a ReferenceError instead of giving `undefined`."

---

## B. Hoisting

**Samajh:** JS code chalane se pehle **declarations ko memory me uthaa leta hai**. Isliye function ko declare karne se pehle bhi call kar sakte ho.

```js
console.log(a);   // undefined  ← var hoist hua, value nahi
var a = 5;

console.log(b);   // ❌ ReferenceError (TDZ)
let b = 5;

greet();          // ✅ "hi"  ← function declaration poora hoist hota hai
function greet() { console.log("hi"); }

sayHi();          // ❌ TypeError: sayHi is not a function
var sayHi = function () {};   // ← ye var hai, undefined hoist hua
```

**Answer:**
> "Hoisting means during the compilation phase, JavaScript moves declarations to the top of their scope. `var` is hoisted and initialized to `undefined`, function declarations are hoisted entirely so you can call them before their definition, and `let`/`const` are hoisted but stay uninitialized in the TDZ."

---

## C. `==` vs `===` (bahut poocha jaata hai)

- `==` → **type conversion karta hai** (loose equality)
- `===` → **type bhi match karta hai** (strict equality)

```js
5 == "5"        // true   (string ko number bana diya)
5 === "5"       // false  (number !== string)
null == undefined   // true
null === undefined  // false
NaN == NaN      // false  ← NaN kisi ke barabar nahi, khud ke bhi nahi
0 == false      // true
0 === false     // false
[] == false     // true   (dono "" me convert hue)
```

**Answer:** *"`===` compares value and type, `==` coerces types before comparing. I always use `===` to avoid unexpected coercion bugs."*

**NaN check kaise karein?** → `Number.isNaN(x)` (ya `x !== x`)

---

## D. Falsy values (yaad rakho — 6 hain)

`false`, `0`, `""` (empty string), `null`, `undefined`, `NaN`

Baaki **sab truthy** hai — including `[]`, `{}`, `"0"`, `"false"`, `-1`.

```js
if ([])  console.log("chalega");   // ✅ empty array truthy hai!
if ({})  console.log("ye bhi");    // ✅
```

---

## E. `null` vs `undefined`

| `undefined` | `null` |
|---|---|
| JS khud deta hai jab value assign nahi ki | Programmer khud "khaali" batane ke liye deta hai |
| `typeof` → `"undefined"` | `typeof` → `"object"` (JS ka purana bug) |

```js
let x;              console.log(x);         // undefined
let y = null;       console.log(typeof y);  // "object"
```

---

## F. Closure 🔥 (top 3 sawal me aata hai)

**Samajh:** Jab ek function apne bahar ke variables ko **yaad rakhta hai**, chahe bahar wala function khatam ho gaya ho — usko closure kehte hain.

```js
function counter() {
  let count = 0;                 // ye variable "band" ho gaya andar wale function me
  return function () {
    count++;
    return count;
  };
}

const c1 = counter();
console.log(c1()); // 1
console.log(c1()); // 2   ← count yaad raha!
const c2 = counter();
console.log(c2()); // 1   ← naya alag closure
```

**Kahan kaam aata hai:** private variables banana, `once()` function, debounce/throttle, React ke hooks ke andar bhi closure hi chalta hai.

**Answer:**
> "A closure is when an inner function retains access to variables from its outer function's scope even after that outer function has finished executing. The inner function keeps a reference to that scope. I use it for data privacy — like a counter whose `count` can't be touched from outside — and it's also what makes patterns like debounce and throttle work."

**Classic trap sawal:**
```js
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i), 100);
// Output: 3 3 3   ← var ek hi variable hai, loop khatam hone tak i=3

for (let i = 0; i < 3; i++) setTimeout(() => console.log(i), 100);
// Output: 0 1 2   ← let har iteration me naya block scope banata hai
```

---

## G. `this` keyword 🔥

**Rule (yaad karo):** `this` ka value depend karta hai **function kaise call hua**, kahan likha hai us pe nahi.

```js
const obj = {
  name: "Amit",
  regular() { console.log(this.name); },       // "Amit"  ← obj ne call kiya
  arrow: () => { console.log(this.name); },    // undefined ← arrow ka apna this nahi hota
};
obj.regular();  // Amit
obj.arrow();    // undefined

function show() { console.log(this); }
show();         // browser: window (strict mode me undefined)
```

| Situation | `this` kya hoga |
|---|---|
| `obj.method()` | `obj` |
| Normal function call | `window` / `undefined` (strict) |
| Arrow function | Bahar wale scope ka `this` (lexical) |
| `new Person()` | Naya bana object |
| Event handler `onclick` | Wo DOM element |
| `call/apply/bind` | Jo aap do |

**Answer:** *"`this` refers to the object that is currently calling the function — it's decided at call time, not at definition time. Arrow functions are the exception: they don't have their own `this`, they lexically inherit it from the enclosing scope, which is why they're handy inside callbacks."*

**`call` / `apply` / `bind`:**
```js
function greet(city) { console.log(this.name + " from " + city); }
const p = { name: "Amit" };

greet.call(p, "Indore");        // arguments alag alag
greet.apply(p, ["Indore"]);     // arguments array me
const g = greet.bind(p);        // naya function return karta hai
g("Indore");
```
Yaad rakhne ka trick: **c**all = **c**omma, **a**pply = **a**rray, **b**ind = **b**aad me call.

---

## H. Event Loop 🔥🔥 (senior log bhi poochte hain)

**Samajh:** JavaScript **single-threaded** hai — ek time pe ek kaam. Phir bhi async kaise? Kyunki:

1. **Call Stack** — code yahan chalta hai
2. **Web APIs** — `setTimeout`, `fetch` browser handle karta hai
3. **Microtask Queue** — Promise ke `.then`, `async/await` (⚡ **priority zyada**)
4. **Macrotask/Callback Queue** — `setTimeout`, `setInterval`
5. **Event Loop** — stack khaali hote hi pehle **saara microtask** khatam karta hai, phir ek macrotask uthata hai

**Classic output question:**
```js
console.log("1");
setTimeout(() => console.log("2"), 0);
Promise.resolve().then(() => console.log("3"));
console.log("4");

// Output: 1 4 3 2
```
Kyun? `1` aur `4` sync hai → pehle. Phir microtask (`3`). Phir macrotask (`2`).

**Answer:**
> "JavaScript is single-threaded with one call stack. Async work like timers and network calls is handed off to the browser's Web APIs. When they finish, their callbacks go into queues. The event loop waits for the call stack to empty, then drains the entire microtask queue — promise callbacks — before picking up one macrotask like a `setTimeout`. That's why a resolved promise's `.then` always runs before a `setTimeout(..., 0)`."

---

## I. Callback → Promise → async/await

**Callback hell:**
```js
getUser(1, (user) => {
  getPosts(user.id, (posts) => {
    getComments(posts[0].id, (comments) => { /* nested nightmare */ });
  });
});
```

**Promise:** ek object jo future ki value represent karta hai. 3 states: `pending` → `fulfilled` / `rejected`.
```js
getUser(1)
  .then(user => getPosts(user.id))
  .then(posts => console.log(posts))
  .catch(err => console.error(err))
  .finally(() => console.log("done"));
```

**async/await:** promise ka clean syntax. `await` promise ke resolve hone tak rukta hai.
```js
async function load() {
  try {
    const res = await fetch("/api/users");
    if (!res.ok) throw new Error("Request failed: " + res.status);
    const data = await res.json();
    return data;
  } catch (err) {
    console.error(err.message);
  }
}
```

> ⚠️ `async` function **always** ek Promise return karta hai.

**Promise combinators (poocha jaata hai):**
```js
await Promise.all([p1, p2, p3]);        // sab resolve → array. Ek fail = poora fail
await Promise.allSettled([p1, p2]);     // sabka result deta hai (fulfilled/rejected)
await Promise.race([p1, p2]);           // jo pehle settle ho (fail bhi)
await Promise.any([p1, p2]);            // jo pehle SUCCESS ho
```

**Sequential vs parallel (bahut accha follow-up):**
```js
// ❌ slow — ek ke baad ek (3 sec)
const a = await getA();  const b = await getB();  const c = await getC();

// ✅ fast — saath saath (1 sec)
const [a, b, c] = await Promise.all([getA(), getB(), getC()]);
```

---

## J. Array methods (machine test me pakka)

```js
const nums = [1, 2, 3, 4, 5];

nums.map(n => n * 2);            // [2,4,6,8,10]   naya array, same length
nums.filter(n => n % 2 === 0);   // [2,4]          condition pass wale
nums.reduce((acc, n) => acc + n, 0);  // 15        ek single value
nums.find(n => n > 3);           // 4              pehla match (value)
nums.findIndex(n => n > 3);      // 3              pehla match (index)
nums.some(n => n > 4);           // true           koi ek bhi?
nums.every(n => n > 0);          // true           sab?
nums.includes(3);                // true
nums.slice(1, 3);                // [2,3]          ✅ copy banata hai
nums.splice(1, 2);               // [2,3]          ❌ original badal deta hai
nums.sort((a, b) => a - b);      // ascending — comparator do warna string sort hoga!
nums.flat();                     // nested ko flat
[[1,2],[3]].flatMap(x => x);     // [1,2,3]
```

> ⚠️ **`sort()` ka trap:** `[10, 9, 1].sort()` → `[1, 10, 9]` (string compare!). Always `sort((a,b) => a-b)`.

**`forEach` vs `map`:** `forEach` kuch return nahi karta (`undefined`), `map` naya array deta hai. Chain karna ho to `map`.

---

## K. `slice` vs `splice` vs `split`
| Method | Kaam | Original badalta? |
|---|---|---|
| `slice(start, end)` | array/string ka part nikalta | ❌ Nahi |
| `splice(start, count, ...items)` | remove/insert karta | ✅ Haan |
| `split(sep)` | **string** ko array banata | ❌ (string immutable) |

---

## L. Shallow vs Deep copy

```js
const obj = { name: "Amit", addr: { city: "Indore" } };

// Shallow — nested reference same rehta hai
const s1 = { ...obj };
const s2 = Object.assign({}, obj);
s1.addr.city = "Bhopal";
console.log(obj.addr.city);  // "Bhopal" ← original bhi badal gaya! ⚠️

// Deep copy
const d1 = structuredClone(obj);            // ✅ modern, best
const d2 = JSON.parse(JSON.stringify(obj)); // ✅ chalega, lekin Date/function/undefined kho dega
```

**Answer:** *"A shallow copy only copies the top level — nested objects are still shared by reference. `structuredClone` gives a true deep copy. `JSON.parse(JSON.stringify(x))` also works but loses Dates, functions, and `undefined` values."*

---

## M. Spread, rest, destructuring

```js
// Spread — todna/phailana
const arr2 = [...arr1, 4];
const obj2 = { ...obj1, age: 21 };

// Rest — batorna
function sum(...nums) { return nums.reduce((a, b) => a + b, 0); }

// Destructuring
const { name, age = 18 } = user;                    // default value
const { addr: { city } } = user;                    // nested
const [first, , third] = arr;                       // skip
const { name: userName } = user;                    // rename
```

**Swap without temp:** `[a, b] = [b, a];`

---

## N. Prototype & Inheritance

**Samajh:** Har JS object ke andar ek chhupa hua link hota hai (`__proto__`) apne "parent" object se. Property na mile to JS parent me dhoondhta hai — isko **prototype chain** kehte hain.

```js
class Animal {
  constructor(name) { this.name = name; }
  speak() { console.log(this.name + " makes a sound"); }
}
class Dog extends Animal {
  speak() { console.log(this.name + " barks"); }   // override
}
new Dog("Tommy").speak();   // "Tommy barks"
```

**Answer:** *"JavaScript uses prototypal inheritance. Every object has an internal link to a prototype object; when you access a property that doesn't exist on the object, the engine walks up the prototype chain until it finds it or hits `null`. ES6 `class` is just cleaner syntax over this same mechanism."*

---

## O. Chhote but frequently asked

**`map` vs `Map`?** — `map()` array method hai. `Map` ek data structure hai jisme key koi bhi type ho sakti hai, aur order maintain hota hai.

**`Set`?** — unique values ka collection. Duplicate hatane ka best trick:
```js
const unique = [...new Set([1, 2, 2, 3])];  // [1,2,3]
```

**`typeof` results:**
```js
typeof 1          // "number"
typeof "a"        // "string"
typeof true       // "boolean"
typeof undefined  // "undefined"
typeof null       // "object"   ⚠️ bug
typeof {}         // "object"
typeof []         // "object"   ⚠️ (Array.isArray([]) use karo)
typeof function(){} // "function"
typeof Symbol()   // "symbol"
typeof 10n        // "bigint"
```

**Primitive vs Reference:**
- Primitive (`number, string, boolean, null, undefined, symbol, bigint`) → **value copy** hoti hai, stack me
- Reference (`object, array, function`) → **address copy** hota hai, heap me

**Optional chaining & nullish:**
```js
user?.address?.city          // undefined, crash nahi
user.getName?.()             // function ho tabhi call
const port = input ?? 3000;  // null/undefined pe hi default (0 pe nahi!)
const p2 = input || 3000;    // 0 aur "" pe bhi default de dega ⚠️
```

**Arrow vs normal function:**
| Arrow | Normal |
|---|---|
| `this` nahi hota (lexical) | apna `this` hota hai |
| `arguments` nahi | `arguments` milta hai |
| `new` nahi lag sakta | constructor ban sakta hai |
| hoist nahi hota (var/let jaisa) | poora hoist hota hai |

**Debounce & Throttle** (closure ka real use — 40% chance):
```js
// Debounce — rukne ke baad chalao (search box)
function debounce(fn, delay) {
  let timer;
  return function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  };
}

// Throttle — fix interval pe hi chalao (scroll, resize)
function throttle(fn, limit) {
  let last = 0;
  return function (...args) {
    const now = Date.now();
    if (now - last >= limit) { last = now; fn.apply(this, args); }
  };
}
```

**Event delegation:** parent pe ek listener lagao, `e.target` se pata karo kaunsa child click hua. Fayda: dynamic elements bhi cover ho jaate hain, aur listeners kam lagte hain.

**Event bubbling vs capturing:** bubbling = child → parent (default). Capturing = parent → child (`addEventListener(fn, true)`). `e.stopPropagation()` se roko.

**`localStorage` vs `sessionStorage` vs cookie:**
| | Size | Kab tak | Server ko jaata? |
|---|---|---|---|
| localStorage | ~5MB | manually delete tak | ❌ |
| sessionStorage | ~5MB | tab band hone tak | ❌ |
| cookie | ~4KB | expiry tak | ✅ har request me |

---

## P. Output-based questions (ye pooch sakte hain — jawab yaad rakho)

```js
console.log(1 + "2");        // "12"    (number → string)
console.log("5" - 2);        // 3       (string → number)
console.log("5" + 2);        // "52"
console.log(0.1 + 0.2);      // 0.30000000000000004  (floating point)
console.log(0.1 + 0.2 === 0.3); // false
console.log([] + []);        // ""
console.log([] + {});        // "[object Object]"
console.log(typeof NaN);     // "number"
console.log(3 > 2 > 1);      // false   (3>2 → true → true>1 → 1>1 → false)
console.log(null + 1);       // 1
console.log(undefined + 1);  // NaN
```

---

## ✅ Ye 8 cheez pakki karo (agar time khatam)

1. `var` / `let` / `const` + hoisting + TDZ
2. **Closure** + example
3. **`this`** + arrow function ka difference
4. **Event loop** + `1 4 3 2` wala output
5. Promise vs async/await + `Promise.all`
6. `map` / `filter` / `reduce` — code likh ke dikha sakein
7. Shallow vs deep copy
8. `==` vs `===` + falsy values

➡️ Next: **[02-react.md](02-react.md)**
