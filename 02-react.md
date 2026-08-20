# 02 — React.js

> ⚠️ **JD me Next.js nahi hai — sirf React.js hai.** Aap Next.js me comfortable ho, isliye ye file **plain React (Vite + react-router)** pe focus karti hai. Ye aapka sabse bada blind spot ho sakta hai.

---

## 🔴 SECTION 0 — Plain React vs Next.js (ye pehle padho)

Interviewer intern se plain React expect karta hai. Agar aap bologe "Next.js me `app/page.jsx` bana dete hain" to wo samjhega aapko base React nahi aata. Ye mapping yaad rakho:

| Kaam | Next.js me (aap jaante ho) | **Plain React me (ye bolna hai)** |
|---|---|---|
| Project banana | `npx create-next-app` | `npm create vite@latest my-app -- --template react` |
| Entry point | `app/layout.jsx` | `src/main.jsx` → `ReactDOM.createRoot(...).render(<App />)` |
| Routing | folder-based (`app/about/page.jsx`) | **`react-router-dom`** — `<Routes><Route path="/about" element={<About/>} /></Routes>` |
| Link | `next/link` `<Link href>` | `react-router-dom` `<Link to>` |
| Navigate in code | `useRouter().push()` | `useNavigate()` |
| Data fetching | server component / `getServerSideProps` | **`useEffect` + `fetch`/axios** |
| API backend | `app/api/route.js` | **alag Express server** (CORS lagega) |
| Env variable | `NEXT_PUBLIC_X` | `VITE_X` → `import.meta.env.VITE_X` |
| Image | `next/image` | `<img>` |
| Build | `next build` | `vite build` → `dist/` folder |
| SEO / meta | `metadata` export | `react-helmet` ya `index.html` me manually |
| Env: SSR? | Haan, server pe render | ❌ Nahi — pure **CSR** (client-side rendering) |

**Agar wo poochein "Next.js aur React me difference kya hai?"** — ye ready answer:
> "React is a UI library — it only handles rendering components on the client. Next.js is a framework built on top of React that adds routing, server-side rendering, static generation, API routes, image optimization, and bundling out of the box. For this role I'm comfortable working in plain React with Vite and react-router, and I use `useEffect` with fetch or axios to talk to an Express backend."

**Plain React project ka minimum setup (yaad rakho, poochenge):**
```bash
npm create vite@latest client -- --template react
cd client && npm install
npm install react-router-dom axios
npm run dev          # http://localhost:5173
```

---

## A. React kya hai aur kyun?

**Answer:**
> "React is a JavaScript library for building user interfaces using reusable components. Its main advantages are the component-based architecture, one-way data flow which makes state changes predictable, JSX for writing markup in JavaScript, and the virtual DOM which lets React update only the parts of the real DOM that actually changed instead of re-rendering the whole page."

**Key features (bullet me bol do):** Components, JSX, Virtual DOM, one-way data binding, hooks, huge ecosystem.

---

## B. Virtual DOM & Reconciliation 🔥

**Samajh:** Real DOM update karna slow hai. React memory me DOM ki ek **copy (virtual DOM)** rakhta hai. State badalne pe:
1. Naya virtual DOM banata hai
2. Purane se **compare** karta hai (ise **diffing** kehte hain)
3. Sirf **jo badla wahi** real DOM me update karta hai (ise **reconciliation** kehte hain)

**Answer:**
> "The virtual DOM is a lightweight JavaScript representation of the real DOM. When state changes, React builds a new virtual DOM tree, diffs it against the previous one, and then applies only the minimal set of changes to the real DOM. This is called reconciliation, and it's much faster than directly manipulating the DOM for every update."

---

## C. Props vs State 🔥

| Props | State |
|---|---|
| Parent se aate hain | Component ke apne andar |
| **Read-only** (immutable) | `setState` se badal sakte |
| Function ke parameters jaise | Function ke local variables jaise |
| Badalne pe child re-render | Badalne pe wo component re-render |

```jsx
// Props
function Welcome({ name }) { return <h1>Hello {name}</h1>; }
<Welcome name="Amit" />

// State
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

**Answer:** *"Props are data passed down from a parent component and are read-only inside the child. State is data owned and managed by the component itself, and updating it with the setter triggers a re-render. Props flow down, state stays local."*

---

## D. Hooks — poora detail 🔥🔥

> **Hooks ke 2 rules:** (1) Sirf component ke **top level** pe call karo — loop/if/nested function me nahi. (2) Sirf React component ya custom hook me. Kyun? React hooks ko **call order** se track karta hai.

### 1. `useState`
```jsx
const [count, setCount] = useState(0);

setCount(count + 1);              // direct value
setCount(prev => prev + 1);       // ✅ better — pichli value pe based
```

**Trap sawal: "Ek button pe 3 baar `setCount(count+1)` karein to?"**
```jsx
setCount(count + 1);  setCount(count + 1);  setCount(count + 1);
// count 0 se 1 hoga, 3 nahi! Kyunki teeno me count ki purani value 0 hi hai (stale)
setCount(p => p + 1); setCount(p => p + 1); setCount(p => p + 1);
// ✅ ab 3 hoga
```
> Iska naam **batching** hai — React ek event me saare state updates ko ek saath process karta hai, aur `count` us render me constant rehta hai. Isliye updater function form use karo.

**Object/array state update — copy banao, mutate mat karo:**
```jsx
setUser({ ...user, age: 22 });                    // ✅
setTodos([...todos, newTodo]);                    // ✅
setTodos(todos.filter(t => t.id !== id));         // ✅ delete
setTodos(todos.map(t => t.id === id ? {...t, done: !t.done} : t));  // ✅ update
user.age = 22; setUser(user);                     // ❌ same reference, re-render nahi hoga
```

### 2. `useEffect` 🔥
Side effects ke liye — API call, timer, subscription, DOM manipulation.

```jsx
useEffect(() => { /* code */ });            // har render pe
useEffect(() => { /* code */ }, []);        // sirf ek baar (mount pe)
useEffect(() => { /* code */ }, [id]);      // jab id badle
useEffect(() => {
  const t = setInterval(tick, 1000);
  return () => clearInterval(t);            // ← CLEANUP (unmount pe chalta hai)
}, []);
```

**API call ka standard pattern (machine test me kaam aayega):**
```jsx
function Users() {
  const [users, setUsers]     = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError]     = useState(null);

  useEffect(() => {
    const controller = new AbortController();   // cleanup ke liye

    async function load() {
      try {
        const res = await fetch("/api/users", { signal: controller.signal });
        if (!res.ok) throw new Error("Failed to fetch");
        setUsers(await res.json());
      } catch (err) {
        if (err.name !== "AbortError") setError(err.message);
      } finally {
        setLoading(false);
      }
    }
    load();
    return () => controller.abort();
  }, []);

  if (loading) return <p>Loading...</p>;
  if (error)   return <p>Error: {error}</p>;
  return <ul>{users.map(u => <li key={u.id}>{u.name}</li>)}</ul>;
}
```

**"Cleanup function kyun zaroori hai?"**
> "To prevent memory leaks and stale updates. When a component unmounts, timers, event listeners and open requests would otherwise keep running and try to set state on a component that no longer exists. The cleanup function runs on unmount and before every re-run of the effect."

**"`useEffect` me infinite loop kaise hota hai?"**
> Dependency array me object/array/function daal diya (har render pe naya reference), ya effect ke andar hi wahi state set kar di jo dependency me hai.

### 3. `useRef`
DOM element pakadne ke liye, **ya** value store karne ke liye **jo badalne pe re-render na kare**.
```jsx
const inputRef = useRef(null);
useEffect(() => inputRef.current.focus(), []);
return <input ref={inputRef} />;
```
**`useRef` vs `useState`:** state badalne pe re-render hota hai, ref badalne pe nahi.

### 4. `useMemo` — value cache
```jsx
const total = useMemo(() => items.reduce((a, i) => a + i.price, 0), [items]);
```
Bhaari calculation ko har render pe dobara na chalane ke liye.

### 5. `useCallback` — function cache
```jsx
const handleClick = useCallback(() => setCount(c => c + 1), []);
```
Child component ko function prop pass karte waqt (`React.memo` ke saath) useful.

> **`useMemo` vs `useCallback`:** `useMemo` **value** yaad rakhta hai, `useCallback` **function** yaad rakhta hai.

### 6. `useContext` — prop drilling se bachne ke liye
```jsx
const AuthContext = createContext(null);

function App() {
  const [user, setUser] = useState(null);
  return (
    <AuthContext.Provider value={{ user, setUser }}>
      <Dashboard />
    </AuthContext.Provider>
  );
}

function Profile() {
  const { user } = useContext(AuthContext);   // 5 level neeche se bhi mil gaya
  return <p>{user?.name}</p>;
}
```
**Prop drilling kya hai?** — data ko 4-5 components ke through neeche pass karte rehna jinko uski zaroorat bhi nahi. Context isse solve karta hai.

### 7. `useReducer` — complex state ke liye
```jsx
function reducer(state, action) {
  switch (action.type) {
    case "inc": return { count: state.count + 1 };
    case "dec": return { count: state.count - 1 };
    default: return state;
  }
}
const [state, dispatch] = useReducer(reducer, { count: 0 });
dispatch({ type: "inc" });
```
Kab? Jab state ke bahut fields ho aur update logic complex ho.

### 8. Custom Hook — reusable logic
```jsx
function useFetch(url) {
  const [data, setData]       = useState(null);
  const [loading, setLoading] = useState(true);
  useEffect(() => {
    fetch(url).then(r => r.json()).then(d => { setData(d); setLoading(false); });
  }, [url]);
  return { data, loading };
}
// use: const { data, loading } = useFetch("/api/users");
```
**Rule:** naam `use` se shuru hona chahiye.

---

## E. `key` prop 🔥 (bahut poocha jaata hai)

```jsx
{todos.map(t => <li key={t.id}>{t.text}</li>)}   // ✅
{todos.map((t, i) => <li key={i}>{t.text}</li>)} // ❌ index avoid karo
```

**Answer:**
> "`key` gives each element in a list a stable identity so React's diffing algorithm can tell which items were added, removed, or moved instead of re-creating the whole list. Using the array index as a key causes bugs when the list is reordered or an item is deleted — React reuses the wrong DOM node, so things like input values or checkbox states end up on the wrong row. I always use a unique ID from the data, like MongoDB's `_id`."

---

## F. Controlled vs Uncontrolled component

```jsx
// Controlled — React state hi source of truth (✅ recommended)
const [email, setEmail] = useState("");
<input value={email} onChange={e => setEmail(e.target.value)} />

// Uncontrolled — DOM khud value rakhta hai
const ref = useRef();
<input ref={ref} />   // value: ref.current.value
```

**Poora form example (machine test me aa sakta hai):**
```jsx
function LoginForm() {
  const [form, setForm]   = useState({ email: "", password: "" });
  const [errors, setErrors] = useState({});

  const handleChange = (e) =>
    setForm({ ...form, [e.target.name]: e.target.value });   // ← computed key

  const handleSubmit = (e) => {
    e.preventDefault();                                       // ← page reload rokna
    const errs = {};
    if (!form.email.includes("@")) errs.email = "Invalid email";
    if (form.password.length < 6)  errs.password = "Min 6 characters";
    setErrors(errs);
    if (Object.keys(errs).length === 0) console.log("Submit:", form);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input name="email" value={form.email} onChange={handleChange} />
      {errors.email && <span>{errors.email}</span>}
      <input name="password" type="password" value={form.password} onChange={handleChange} />
      {errors.password && <span>{errors.password}</span>}
      <button type="submit">Login</button>
    </form>
  );
}
```

---

## G. Conditional rendering (4 tarike)
```jsx
{isLoggedIn && <Dashboard />}                      // AND
{isLoggedIn ? <Dashboard /> : <Login />}           // ternary
{count > 0 && <p>{count} items</p>}
// ⚠️ trap: {count && <p>hi</p>} → count 0 hone pe screen pe "0" print ho jayega!
// Fix: {count > 0 && <p>hi</p>}
```

---

## H. Lifting state up
Do bhai-behen (sibling) components ko data share karna ho to state ko **unke common parent** me le jao, aur props se neeche bhejo.

---

## I. React.memo / performance
```jsx
const Child = React.memo(function Child({ value }) { return <div>{value}</div> });
```
Props na badle to re-render skip. `useMemo`/`useCallback` ke saath use hota hai.

**"React app slow ho to kya karoge?"** (ye poochenge — JD me "optimize performance" likha hai)
> "First I'd measure with React DevTools Profiler instead of guessing. Common fixes: memoize expensive computations with `useMemo`, wrap pure child components in `React.memo` and stable callbacks in `useCallback`, always use stable `key`s in lists, avoid creating new object or array literals inside JSX props, code-split routes with `React.lazy` and `Suspense`, virtualize very long lists, debounce search inputs, and lazy-load images."

```jsx
const About = React.lazy(() => import("./About"));
<Suspense fallback={<p>Loading...</p>}><About /></Suspense>
```

---

## J. React Router (plain React ka routing) 🔥

```jsx
import { BrowserRouter, Routes, Route, Link, useNavigate, useParams } from "react-router-dom";

function App() {
  return (
    <BrowserRouter>
      <nav><Link to="/">Home</Link> <Link to="/about">About</Link></nav>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/user/:id" element={<User />} />
        <Route path="*" element={<NotFound />} />        {/* 404 */}
      </Routes>
    </BrowserRouter>
  );
}

function User() {
  const { id } = useParams();          // URL se :id nikala
  const navigate = useNavigate();      // code se redirect
  return <button onClick={() => navigate("/")}>Go home</button>;
}
```

**Protected route:**
```jsx
function PrivateRoute({ children }) {
  const token = localStorage.getItem("token");
  return token ? children : <Navigate to="/login" />;
}
```

---

## K. Class vs Function component (purana sawal, phir bhi poochte hain)

| Class | Function |
|---|---|
| `extends React.Component`, `render()` | plain function, JSX return |
| `this.state`, `this.setState` | `useState` |
| `componentDidMount` | `useEffect(fn, [])` |
| `componentDidUpdate` | `useEffect(fn, [dep])` |
| `componentWillUnmount` | `useEffect` ka return (cleanup) |

**Answer:** *"Function components with hooks are the modern standard — less boilerplate, no `this` binding issues, and logic is reusable through custom hooks. Class components are mostly legacy now; the one thing they still uniquely do is error boundaries."*

---

## L. Chhote sawal (ready answers)

**JSX kya hai?** — JavaScript me HTML jaisa syntax. Browser ise nahi samajhta; Babel ise `React.createElement()` calls me convert karta hai.

**`className` kyun, `class` kyun nahi?** — `class` JavaScript ka reserved keyword hai.

**Fragment?** — `<>...</>` — extra `<div>` DOM me add kiye bina multiple elements return karne ke liye.

**Ek component 2 element return kar sakta?** — Nahi, ek parent hona chahiye — Fragment se wrap karo.

**State asynchronous hai?** — Haan, batched. `setCount(1)` ke turant baad `count` purana hi dikhega. Naya value chahiye to `useEffect` ya updater function use karo.

**Error Boundary?** — Ek class component jo `componentDidCatch`/`getDerivedStateFromError` use kar ke child ke errors pakadta hai aur fallback UI dikhata hai. Event handlers aur async code ke errors nahi pakadta.

**Redux kya hai / kab?** — Ek centralized state container. Jab bahut components ko same global state chahiye. Flow: **action → reducer → store → UI**. Aaj Redux Toolkit use hota hai. Chhote app me Context + useReducer kaafi hai. *(Aapke BookWorm project me Redux hai — usse example do!)*

**`React.StrictMode` me useEffect 2 baar kyun chalta hai?** — Development me React jaanbujh kar effects ko mount → unmount → mount karta hai, taaki missing cleanup pakda jaye. Production me ek hi baar chalta hai.

**Higher-Order Component (HOC)?** — Ek function jo component leta hai aur enhanced component return karta hai. Jaise `withAuth(Dashboard)`. Aaj custom hooks isse zyada use hote hain.

---

## ✅ Ye 8 pakke karo

1. Plain React setup (Vite) + react-router — **Next.js ki bhasha me jawab mat do**
2. `useState` + batching trap (`setCount(p => p+1)`)
3. `useEffect` + dependency array + **cleanup**
4. Props vs state
5. `key` prop kyun, index kyun nahi
6. Controlled input + form submit (`e.preventDefault()`)
7. Virtual DOM / reconciliation
8. Performance optimize karne ke 4 tarike

➡️ Next: **[03-nodejs-express.md](03-nodejs-express.md)**
