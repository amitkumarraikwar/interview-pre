# 06 — Machine Round (Coding Test)

> Intern machine test me aksar 3 me se ek hota hai:
> **(A)** 2–5 JavaScript/DSA problems · **(B)** ek chhota React component · **(C)** ek chhota CRUD API
> Sab teeno cover hain. **Sirf JavaScript me likho.**

---

## 🕐 Test shuru hone ke pehle 3 minute (ye karo)

1. Total questions + total time dekho → **per question time baant lo**. (4 Q, 60 min → 15 min each)
2. Saare questions ek baar **skim** karo → sabse aasan wala **pehle** solve karo. Order me atakna mat.
3. Pooch lo: **Internet allowed hai? IDE kaunsa? Node version?**
4. Output format note karo — array chahiye ya string? `return` karna hai ya `console.log`?

**Agar 5 min se atke ho:** approach comment me likh do, agle question pe jao, time bache to wapas aao.

```js
// Approach: use a hashmap to count frequency, then find the max.
// Time: O(n), Space: O(n)
```

---

# PART A — JavaScript / DSA problems

## A1. Reverse a string
```js
function reverseString(str) {
  return [...str].reverse().join("");
}
// Without built-in (agar poochein "reverse() use na karo")
function reverseString2(str) {
  let out = "";
  for (let i = str.length - 1; i >= 0; i--) out += str[i];
  return out;
}
console.log(reverseString("hello"));   // "olleh"
```

## A2. Palindrome check
```js
function isPalindrome(str) {
  const s = str.toLowerCase().replace(/[^a-z0-9]/g, "");   // space+punctuation hatao
  return s === [...s].reverse().join("");
}
console.log(isPalindrome("A man, a plan, a canal: Panama"));  // true
```
**Two-pointer version (better — O(1) space):**
```js
function isPalindrome2(str) {
  const s = str.toLowerCase().replace(/[^a-z0-9]/g, "");
  let i = 0, j = s.length - 1;
  while (i < j) {
    if (s[i] !== s[j]) return false;
    i++; j--;
  }
  return true;
}
```

## A3. Count vowels
```js
function countVowels(str) {
  return (str.match(/[aeiou]/gi) || []).length;
}
console.log(countVowels("Programming"));   // 3
```

## A4. Largest / second largest
```js
function secondLargest(arr) {
  const unique = [...new Set(arr)].sort((a, b) => b - a);   // duplicate hatao + desc sort
  return unique.length < 2 ? null : unique[1];
}
console.log(secondLargest([10, 5, 10, 8, 3]));   // 8

// O(n) single pass version
function secondLargest2(arr) {
  let first = -Infinity, second = -Infinity;
  for (const n of arr) {
    if (n > first) { second = first; first = n; }
    else if (n > second && n !== first) second = n;
  }
  return second === -Infinity ? null : second;
}
```

## A5. Remove duplicates
```js
const unique  = [...new Set([1, 2, 2, 3, 3])];              // [1,2,3]
const unique2 = arr.filter((v, i) => arr.indexOf(v) === i);  // bina Set ke

// Array of objects — id ke basis pe
const uniqueObjs = [...new Map(arr.map(o => [o.id, o])).values()];
```

## A6. FizzBuzz
```js
for (let i = 1; i <= 100; i++) {
  if (i % 15 === 0) console.log("FizzBuzz");
  else if (i % 3 === 0) console.log("Fizz");
  else if (i % 5 === 0) console.log("Buzz");
  else console.log(i);
}
```
> ⚠️ `% 15` ka check **sabse pehle** hona chahiye, warna 15 pe "Fizz" print hoga.

## A7. Factorial + Fibonacci
```js
// Factorial — iterative (recursion se safe)
function factorial(n) {
  let r = 1;
  for (let i = 2; i <= n; i++) r *= i;
  return r;
}
// Recursive
const fact = (n) => (n <= 1 ? 1 : n * fact(n - 1));

// Fibonacci series — first n numbers
function fib(n) {
  let a = 0, b = 1;
  const out = [];
  for (let i = 0; i < n; i++) { out.push(a); [a, b] = [b, a + b]; }
  return out;
}
console.log(fib(7));   // [0,1,1,2,3,5,8]
```

## A8. Prime check + primes till n
```js
function isPrime(n) {
  if (n < 2) return false;
  for (let i = 2; i * i <= n; i++) if (n % i === 0) return false;   // sqrt tak hi check
  return true;
}
```
> `i * i <= n` bolna important hai — interviewer isse optimization samajhta hai.

## A9. Two Sum 🔥 (sabse popular)
```js
// Brute force O(n²) — pehle ye bolo
function twoSumBrute(nums, target) {
  for (let i = 0; i < nums.length; i++)
    for (let j = i + 1; j < nums.length; j++)
      if (nums[i] + nums[j] === target) return [i, j];
  return [];
}

// Optimized O(n) — hashmap
function twoSum(nums, target) {
  const seen = new Map();                  // value → index
  for (let i = 0; i < nums.length; i++) {
    const need = target - nums[i];
    if (seen.has(need)) return [seen.get(need), i];
    seen.set(nums[i], i);
  }
  return [];
}
console.log(twoSum([2, 7, 11, 15], 9));   // [0, 1]
```
> **Interview me bolo:** *"Brute force is O(n²). I can do it in a single pass with a hashmap storing value-to-index, which brings it to O(n) time and O(n) space."*

## A10. Character frequency / most frequent
```js
function charFrequency(str) {
  const freq = {};
  for (const ch of str) freq[ch] = (freq[ch] || 0) + 1;
  return freq;
}
console.log(charFrequency("hello"));   // { h:1, e:1, l:2, o:1 }

function mostFrequent(arr) {
  const map = new Map();
  let best = null, max = 0;
  for (const x of arr) {
    const c = (map.get(x) || 0) + 1;
    map.set(x, c);
    if (c > max) { max = c; best = x; }
  }
  return best;
}
```

## A11. First non-repeating character
```js
function firstNonRepeating(str) {
  const freq = {};
  for (const ch of str) freq[ch] = (freq[ch] || 0) + 1;
  for (const ch of str) if (freq[ch] === 1) return ch;    // ⚠️ dubara str pe loop (order chahiye)
  return null;
}
console.log(firstNonRepeating("swiss"));   // "w"
```

## A12. Anagram check
```js
function isAnagram(a, b) {
  const norm = (s) => s.toLowerCase().replace(/[^a-z0-9]/g, "").split("").sort().join("");
  return norm(a) === norm(b);
}
console.log(isAnagram("listen", "silent"));   // true
```

## A13. Reverse words
```js
"I love JavaScript".split(" ").reverse().join(" ");
// "JavaScript love I"

// Har word ko reverse, order same
"I love JS".split(" ").map(w => [...w].reverse().join("")).join(" ");
// "I evol SJ"
```

## A14. Capitalize each word (title case)
```js
function titleCase(str) {
  return str
    .toLowerCase()
    .split(" ")
    .map(w => w.charAt(0).toUpperCase() + w.slice(1))
    .join(" ");
}
console.log(titleCase("amit kumar raikwar"));   // "Amit Kumar Raikwar"
```

## A15. Longest word
```js
const longest = (str) => str.split(" ").reduce((a, b) => (b.length > a.length ? b : a), "");
```

## A16. Missing number (1 to n)
```js
function missingNumber(arr, n) {
  const expected = (n * (n + 1)) / 2;                     // sum formula
  const actual = arr.reduce((a, b) => a + b, 0);
  return expected - actual;
}
console.log(missingNumber([1, 2, 4, 5], 5));   // 3
```

## A17. Move all zeros to end
```js
function moveZeros(arr) {
  let j = 0;
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] !== 0) { [arr[i], arr[j]] = [arr[j], arr[i]]; j++; }
  }
  return arr;
}
console.log(moveZeros([0, 1, 0, 3, 12]));   // [1,3,12,0,0]
```

## A18. Rotate array by k
```js
function rotate(arr, k) {
  k = k % arr.length;
  return [...arr.slice(-k), ...arr.slice(0, -k)];
}
console.log(rotate([1, 2, 3, 4, 5], 2));   // [4,5,1,2,3]
```

## A19. Merge two sorted arrays
```js
function mergeSorted(a, b) {
  const out = [];
  let i = 0, j = 0;
  while (i < a.length && j < b.length) out.push(a[i] <= b[j] ? a[i++] : b[j++]);
  return [...out, ...a.slice(i), ...b.slice(j)];    // bacha hua add karo
}
console.log(mergeSorted([1, 3, 5], [2, 4, 6]));   // [1,2,3,4,5,6]
```

## A20. Flatten nested array
```js
function flatten(arr) {
  return arr.reduce((acc, v) => acc.concat(Array.isArray(v) ? flatten(v) : v), []);
}
console.log(flatten([1, [2, [3, [4]]]]));   // [1,2,3,4]
console.log([1, [2, [3, [4]]]].flat(Infinity));   // built-in
```

## A21. Sum of digits
```js
const sumDigits = (n) => String(n).split("").reduce((a, d) => a + Number(d), 0);
console.log(sumDigits(1234));   // 10
```

## A22. Sort array of objects
```js
const users = [{ name: "B", age: 30 }, { name: "A", age: 25 }];

users.sort((a, b) => a.age - b.age);                        // number
users.sort((a, b) => a.name.localeCompare(b.name));         // string
users.sort((a, b) => new Date(b.date) - new Date(a.date));  // date (newest first)
```

## A23. Group by key
```js
function groupBy(arr, key) {
  return arr.reduce((acc, item) => {
    const k = item[key];
    if (!acc[k]) acc[k] = [];
    acc[k].push(item);
    return acc;
  }, {});
}
console.log(groupBy([{ dept: "IT", n: "A" }, { dept: "HR", n: "B" }, { dept: "IT", n: "C" }], "dept"));
// { IT: [{...A}, {...C}], HR: [{...B}] }
```

## A24. Chunk array
```js
function chunk(arr, size) {
  const out = [];
  for (let i = 0; i < arr.length; i += size) out.push(arr.slice(i, i + size));
  return out;
}
console.log(chunk([1, 2, 3, 4, 5], 2));   // [[1,2],[3,4],[5]]
```

## A25. Star patterns (freshers se poochte hain)
```js
// Right triangle
for (let i = 1; i <= 5; i++) console.log("*".repeat(i));
// *
// **
// ***

// Pyramid
for (let i = 1; i <= 5; i++) console.log(" ".repeat(5 - i) + "*".repeat(2 * i - 1));
//     *
//    ***
//   *****
```

## A26. Polyfills (agar poochein "khud banao")
```js
Array.prototype.myMap = function (cb) {
  const out = [];
  for (let i = 0; i < this.length; i++) out.push(cb(this[i], i, this));
  return out;
};

Array.prototype.myFilter = function (cb) {
  const out = [];
  for (let i = 0; i < this.length; i++) if (cb(this[i], i, this)) out.push(this[i]);
  return out;
};

Array.prototype.myReduce = function (cb, init) {
  let acc = init, start = 0;
  if (acc === undefined) { acc = this[0]; start = 1; }
  for (let i = start; i < this.length; i++) acc = cb(acc, this[i], i, this);
  return acc;
};
```

## A27. Deep clone
```js
function deepClone(obj) {
  if (obj === null || typeof obj !== "object") return obj;
  if (obj instanceof Date) return new Date(obj);
  if (Array.isArray(obj)) return obj.map(deepClone);
  return Object.fromEntries(Object.entries(obj).map(([k, v]) => [k, deepClone(v)]));
}
```

## A28. Debounce (real-world favourite)
```js
function debounce(fn, delay = 300) {
  let timer;
  return function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  };
}
const onSearch = debounce((q) => console.log("Searching:", q), 500);
```

## A29. Remove falsy values
```js
[0, 1, false, 2, "", 3, null].filter(Boolean);   // [1,2,3]
```

## A30. Sum / max / min
```js
arr.reduce((a, b) => a + b, 0);   // sum
Math.max(...arr);                 // max
Math.min(...arr);                 // min
```

---

# PART B — React component tasks

> Machine test me React task mile to **simple rakho.** `useState` + `.map()` + `key` + controlled input. Bas.

## B1. Counter
```jsx
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);
  return (
    <div>
      <h2>{count}</h2>
      <button onClick={() => setCount(c => c - 1)}>-</button>
      <button onClick={() => setCount(0)}>Reset</button>
      <button onClick={() => setCount(c => c + 1)}>+</button>
    </div>
  );
}
```

## B2. Todo list (add / delete / toggle) 🔥 sabse common task
```jsx
import { useState } from "react";

export default function TodoApp() {
  const [todos, setTodos] = useState([]);
  const [text, setText]   = useState("");

  const addTodo = (e) => {
    e.preventDefault();
    if (!text.trim()) return;                                  // empty check
    setTodos([...todos, { id: Date.now(), text, done: false }]);
    setText("");
  };

  const toggle = (id) =>
    setTodos(todos.map(t => (t.id === id ? { ...t, done: !t.done } : t)));

  const remove = (id) => setTodos(todos.filter(t => t.id !== id));

  return (
    <div>
      <form onSubmit={addTodo}>
        <input value={text} onChange={e => setText(e.target.value)} placeholder="Add todo" />
        <button type="submit">Add</button>
      </form>

      <ul>
        {todos.map(t => (
          <li key={t.id}>
            <input type="checkbox" checked={t.done} onChange={() => toggle(t.id)} />
            <span style={{ textDecoration: t.done ? "line-through" : "none" }}>{t.text}</span>
            <button onClick={() => remove(t.id)}>X</button>
          </li>
        ))}
      </ul>
      <p>{todos.filter(t => !t.done).length} remaining</p>
    </div>
  );
}
```

## B3. Search / filter list 🔥
```jsx
function SearchList({ items }) {
  const [query, setQuery] = useState("");

  const filtered = items.filter(i =>
    i.name.toLowerCase().includes(query.toLowerCase())
  );

  return (
    <>
      <input value={query} onChange={e => setQuery(e.target.value)} placeholder="Search..." />
      {filtered.length === 0 ? <p>No results</p>
        : <ul>{filtered.map(i => <li key={i.id}>{i.name}</li>)}</ul>}
    </>
  );
}
```

## B4. Fetch API + loading + error 🔥
```jsx
function Users() {
  const [users, setUsers]     = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError]     = useState("");

  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/users")
      .then(res => {
        if (!res.ok) throw new Error("Failed to fetch");
        return res.json();
      })
      .then(setUsers)
      .catch(err => setError(err.message))
      .finally(() => setLoading(false));
  }, []);

  if (loading) return <p>Loading...</p>;
  if (error)   return <p style={{ color: "red" }}>{error}</p>;

  return <ul>{users.map(u => <li key={u.id}>{u.name} — {u.email}</li>)}</ul>;
}
```

## B5. Timer / stopwatch (cleanup dikhane ka mauka)
```jsx
function Timer() {
  const [sec, setSec]       = useState(0);
  const [running, setRunning] = useState(false);

  useEffect(() => {
    if (!running) return;
    const id = setInterval(() => setSec(s => s + 1), 1000);
    return () => clearInterval(id);          // ← cleanup, interviewer ye dekhta hai
  }, [running]);

  return (
    <div>
      <h2>{sec}s</h2>
      <button onClick={() => setRunning(r => !r)}>{running ? "Pause" : "Start"}</button>
      <button onClick={() => { setRunning(false); setSec(0); }}>Reset</button>
    </div>
  );
}
```

## B6. Star rating
```jsx
function StarRating({ total = 5 }) {
  const [rating, setRating] = useState(0);
  const [hover, setHover]   = useState(0);

  return (
    <div>
      {[...Array(total)].map((_, i) => {
        const value = i + 1;
        return (
          <span
            key={value}
            onClick={() => setRating(value)}
            onMouseEnter={() => setHover(value)}
            onMouseLeave={() => setHover(0)}
            style={{ cursor: "pointer", fontSize: 28,
                     color: value <= (hover || rating) ? "gold" : "#ccc" }}
          >★</span>
        );
      })}
      <p>{rating} / {total}</p>
    </div>
  );
}
```

## B7. Pagination
```jsx
function Paginated({ items, perPage = 5 }) {
  const [page, setPage] = useState(1);
  const totalPages = Math.ceil(items.length / perPage);
  const visible = items.slice((page - 1) * perPage, page * perPage);

  return (
    <>
      <ul>{visible.map(i => <li key={i.id}>{i.name}</li>)}</ul>
      <button disabled={page === 1} onClick={() => setPage(p => p - 1)}>Prev</button>
      <span> {page} / {totalPages} </span>
      <button disabled={page === totalPages} onClick={() => setPage(p => p + 1)}>Next</button>
    </>
  );
}
```

---

# PART C — Backend task (Express + MongoDB)

Full CRUD code **[03-nodejs-express.md](03-nodejs-express.md#h-poora-crud-api--ye-code-likhna-aana-chahiye)** me hai — wahi likh dena.

**Agar "ek API banao" mila to ye order follow karo:**
```
1. npm init -y && npm i express mongoose dotenv cors && npm i -D nodemon
2. server.js — express + express.json() + cors + connect DB + app.listen
3. models/Item.js — Mongoose schema
4. routes + controller — 5 endpoints (GET all, GET one, POST, PUT, DELETE)
5. Postman/Bruno se test karo
6. try/catch har controller me + proper status codes (200/201/400/404/500)
```

**Minimum viable API (5 min me likh sakte ho — yaad rakho):**
```js
const express = require("express");
const mongoose = require("mongoose");
const app = express();
app.use(express.json());

mongoose.connect("mongodb://localhost:27017/testdb");

const Item = mongoose.model("Item", new mongoose.Schema({
  name: { type: String, required: true },
  price: Number,
}, { timestamps: true }));

app.get("/api/items", async (req, res) => {
  try { res.json(await Item.find()); }
  catch (e) { res.status(500).json({ message: e.message }); }
});

app.get("/api/items/:id", async (req, res) => {
  try {
    const item = await Item.findById(req.params.id);
    if (!item) return res.status(404).json({ message: "Not found" });
    res.json(item);
  } catch (e) { res.status(500).json({ message: e.message }); }
});

app.post("/api/items", async (req, res) => {
  try {
    if (!req.body.name) return res.status(400).json({ message: "Name required" });
    res.status(201).json(await Item.create(req.body));
  } catch (e) { res.status(400).json({ message: e.message }); }
});

app.put("/api/items/:id", async (req, res) => {
  try {
    const item = await Item.findByIdAndUpdate(req.params.id, req.body, { new: true, runValidators: true });
    if (!item) return res.status(404).json({ message: "Not found" });
    res.json(item);
  } catch (e) { res.status(400).json({ message: e.message }); }
});

app.delete("/api/items/:id", async (req, res) => {
  try {
    const item = await Item.findByIdAndDelete(req.params.id);
    if (!item) return res.status(404).json({ message: "Not found" });
    res.json({ message: "Deleted" });
  } catch (e) { res.status(500).json({ message: e.message }); }
});

app.listen(5000, () => console.log("Server on 5000"));
```

---

# PART D — Output-based / tricky questions

Ye [01-javascript.md](01-javascript.md#p-output-based-questions--ye-pooch-sakte-hain) me hain. Sabse zyada aane wale 5:

```js
// 1
console.log(1 + "2" - 1);   // 11   ("12" - 1 = 11)

// 2
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i));  // 3 3 3
for (let i = 0; i < 3; i++) setTimeout(() => console.log(i));  // 0 1 2

// 3
console.log("1"); setTimeout(() => console.log("2"), 0);
Promise.resolve().then(() => console.log("3")); console.log("4");
// 1 4 3 2

// 4
const obj = { a: 1 }; const copy = { ...obj };
copy.a = 2; console.log(obj.a);   // 1  (shallow copy top level pe kaam karta hai)

// 5
console.log([1, 2, 3] + [4, 5]);   // "1,2,34,5"  (dono string bane)
```

---

## 🎯 Machine round checklist (submit karne se pehle)

- [ ] Function ka naam aur signature question ke hisaab se hai?
- [ ] `return` lagaya hai (`console.log` ke bharose nahi baithe)?
- [ ] Empty input (`[]`, `""`) pe crash nahi hota?
- [ ] Ek element wale input pe sahi jawab?
- [ ] Negative numbers / duplicates handle hue?
- [ ] Ek baar code padha — typo, missing `;`, `=` vs `===`?
- [ ] Chalaya hai code, ya sirf likha hai? **Chalao.**

➡️ Next: **[07-projects-and-hr.md](07-projects-and-hr.md)** ← ye sabse important hai
