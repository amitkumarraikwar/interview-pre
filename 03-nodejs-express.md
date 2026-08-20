# 03 — Node.js + Express.js + REST API

> JD: *"Develop RESTful APIs using Node.js and Express.js"* → **ye 95% aayega.** Ek pura CRUD API haath se likhne layak ready raho.

---

## A. Node.js kya hai?

**Answer:**
> "Node.js is a JavaScript runtime built on Chrome's V8 engine that lets you run JavaScript outside the browser, on the server. It's single-threaded, event-driven and non-blocking, which makes it very efficient for I/O-heavy work like APIs and real-time apps. The big practical advantage is that I can use one language, JavaScript, for both frontend and backend."

**Node kis kaam ke liye achha nahi?** — CPU-heavy kaam (video encoding, bhaari image processing, complex ML) — kyunki single thread block ho jaata hai. Uske liye worker threads ya alag service use karte hain.

**Blocking vs non-blocking:**
```js
const fs = require("fs");
const data = fs.readFileSync("file.txt");        // ❌ blocking — thread ruk gaya
fs.readFile("file.txt", (err, data) => {});      // ✅ non-blocking
```

---

## B. Node ka event loop (6 phases — bas naam yaad rakho)

`timers` → `pending callbacks` → `idle/prepare` → **`poll`** (I/O) → `check` (`setImmediate`) → `close callbacks`

Plus har phase ke **beech me** microtasks chalte hain: `process.nextTick()` (sabse pehle) → Promise callbacks.

```js
console.log("1");
setTimeout(() => console.log("2"), 0);
setImmediate(() => console.log("3"));
process.nextTick(() => console.log("4"));
Promise.resolve().then(() => console.log("5"));
console.log("6");
// Output: 1 6 4 5 2 3
```

> Agar itna detail na yaad rahe to bas itna bolo: *"Node's event loop has multiple phases; `process.nextTick` and promise microtasks run between phases, timers run in the timers phase, and `setImmediate` runs in the check phase right after I/O."*

---

## C. CommonJS vs ES Modules
```js
// CommonJS (default in Node)
const express = require("express");
module.exports = router;

// ES Modules (package.json me "type": "module" daalna padta hai)
import express from "express";
export default router;
```

---

## D. npm basics
```bash
npm init -y
npm install express                 # dependencies
npm install -D nodemon              # devDependencies (sirf development me)
npm install                         # package.json se sab install
npm uninstall express
npx create-vite                     # install kiye bina chalao
```
**`package.json` vs `package-lock.json`:** `package.json` me version **range** hoti hai (`^4.18.0`), lock file me **exact** version — isse har machine pe same install hota hai. Lock file git me commit karni chahiye.

**`^` vs `~`:** `^4.18.0` → minor+patch update allowed (4.x.x). `~4.18.0` → sirf patch (4.18.x).

**`node_modules` git me?** — Nahi, `.gitignore` me daalte hain.

---

## E. Express.js — Basic server

```js
const express = require("express");
const app = express();

app.use(express.json());                 // ← JSON body parse karne ke liye (ZAROORI)
app.use(express.urlencoded({ extended: true }));

app.get("/", (req, res) => res.send("Hello"));

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => console.log(`Server on ${PORT}`));
```

> ⚠️ **Classic bug:** `express.json()` nahi lagaya to `req.body` `undefined` aayega. Ye interview me pooch sakte hain — "POST me body nahi aa rahi, kya problem hai?"

**Express kya hai?** — Node ke liye ek minimal web framework jo routing, middleware, request/response handling ka boilerplate hata deta hai.

---

## F. Middleware 🔥🔥 (sabse zyada poocha jaane wala Express sawal)

**Samajh:** Middleware ek function hai jo request aur response ke **beech** me chalta hai. Uske paas 3 cheez hoti hai: `(req, res, next)`. `next()` call karo to agla middleware chalega; na karo to request wahi atak jayegi.

```js
function logger(req, res, next) {
  console.log(`${req.method} ${req.url}`);
  next();                                 // ← ye bhoolna = request hang ho jayegi
}
app.use(logger);                          // sab routes pe
app.use("/api/admin", authMiddleware);    // sirf is path pe
app.get("/profile", authMiddleware, handler);  // sirf is route pe
```

**Types:** application-level (`app.use`), router-level, route-specific, built-in (`express.json`, `express.static`), third-party (`cors`, `helmet`, `morgan`), **error-handling (4 arguments)**.

**Error handling middleware — sabse aakhir me lagao:**
```js
// 404 — koi route match nahi hua
app.use((req, res) => res.status(404).json({ message: "Route not found" }));

// Global error handler — 4 params hone se Express ise error handler maanta hai
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(err.statusCode || 500).json({
    success: false,
    message: err.message || "Internal Server Error",
  });
});
```

**Async error kaise pakdein?** — `try/catch` lagao, ya ek wrapper banao:
```js
const asyncHandler = (fn) => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next);

app.get("/users", asyncHandler(async (req, res) => {
  const users = await User.find();
  res.json(users);
}));
```

**Answer bolne ke liye:**
> "Middleware are functions that sit between the incoming request and the final response. They receive `req`, `res`, and `next`, can read or modify the request and response, and either end the cycle or call `next()` to pass control on. I use them for logging, JSON body parsing, CORS, authentication — for example a JWT middleware that verifies the token and attaches `req.user` — and a global error handler at the end, which Express recognises because it takes four arguments."

---

## G. REST API — Rules aur design 🔥

**REST kya hai?** — Representational State Transfer. HTTP methods + resource-based URLs use kar ke client-server communication ka ek architectural style. **Stateless** hota hai — server client ki koi memory nahi rakhta, har request self-contained hoti hai.

**HTTP methods:**
| Method | Kaam | Idempotent? |
|---|---|---|
| GET | data padho | ✅ |
| POST | naya banao | ❌ |
| PUT | poora replace karo | ✅ |
| PATCH | thoda update karo | ❌ |
| DELETE | hatao | ✅ |

> **Idempotent** = same request 10 baar bhejo, result same rahega. `POST` nahi hai kyunki 10 baar bhejne se 10 records banenge.

**URL naming (best practice — ye pooch sakte hain):**
```
✅ GET    /api/products           (plural noun)
✅ GET    /api/products/:id
✅ POST   /api/products
✅ PUT    /api/products/:id
✅ DELETE /api/products/:id
✅ GET    /api/products/:id/reviews    (nested resource)
✅ GET    /api/products?page=2&limit=10&sort=price&category=shoes

❌ GET /api/getAllProducts     (verb URL me nahi, method already verb hai)
❌ POST /api/deleteProduct
```

**Status codes (rat lo):**
| Code | Meaning |
|---|---|
| **200** OK | success |
| **201** Created | POST ke baad naya bana |
| 204 No Content | success, body nahi (DELETE) |
| **400** Bad Request | client ne galat data bheja / validation fail |
| **401** Unauthorized | login nahi hai / token invalid |
| **403** Forbidden | login hai, par permission nahi |
| **404** Not Found | resource nahi mila |
| 409 Conflict | duplicate (email already exists) |
| 422 Unprocessable | validation fail |
| 429 Too Many Requests | rate limit |
| **500** Internal Server Error | server crash |

> **401 vs 403 ka difference pooch sakte hain:** 401 = "tum kaun ho, pata nahi" (authentication). 403 = "tum kaun ho pata hai, par ye tumhe allowed nahi" (authorization).

**`req` se data nikalne ke 4 jagah:**
```js
req.params    // /users/:id       →  { id: "123" }
req.query     // /users?page=2    →  { page: "2" }
req.body      // POST ka JSON body
req.headers   // { authorization: "Bearer ..." }
```

---

## H. Poora CRUD API — ye code likhna aana chahiye 🔥

**Folder structure (poochenge "aap project kaise structure karte ho?"):**
```
server/
├── config/db.js            # MongoDB connection
├── models/Product.js       # Mongoose schema
├── controllers/            # business logic
│   └── productController.js
├── routes/                 # URL → controller mapping
│   └── productRoutes.js
├── middleware/             # auth, errorHandler
├── .env                    # secrets (git me NAHI)
├── .gitignore
└── server.js               # entry point
```
> Ise **MVC pattern** kehte hain — Model (data), Controller (logic), Routes. Fayda: code alag-alag rehta hai, testing aur maintain karna aasan.

**`server.js`**
```js
require("dotenv").config();
const express = require("express");
const cors    = require("cors");
const connectDB = require("./config/db");

const app = express();
connectDB();

app.use(cors({ origin: "http://localhost:5173", credentials: true }));
app.use(express.json());

app.use("/api/products", require("./routes/productRoutes"));

app.use((err, req, res, next) => {
  res.status(500).json({ success: false, message: err.message });
});

app.listen(process.env.PORT || 5000, () => console.log("Server running"));
```

**`config/db.js`**
```js
const mongoose = require("mongoose");

const connectDB = async () => {
  try {
    await mongoose.connect(process.env.MONGO_URI);
    console.log("MongoDB connected");
  } catch (err) {
    console.error("DB error:", err.message);
    process.exit(1);
  }
};
module.exports = connectDB;
```

**`models/Product.js`**
```js
const mongoose = require("mongoose");

const productSchema = new mongoose.Schema({
  name:  { type: String, required: [true, "Name is required"], trim: true },
  price: { type: Number, required: true, min: 0 },
  category: { type: String, enum: ["shoes", "shirts", "bags"] },
  inStock: { type: Boolean, default: true },
  createdBy: { type: mongoose.Schema.Types.ObjectId, ref: "User" },
}, { timestamps: true });        // createdAt, updatedAt automatic

module.exports = mongoose.model("Product", productSchema);
```

**`controllers/productController.js`**
```js
const Product = require("../models/Product");

// GET /api/products?page=1&limit=10
exports.getProducts = async (req, res) => {
  try {
    const page  = Number(req.query.page)  || 1;
    const limit = Number(req.query.limit) || 10;

    const filter = {};
    if (req.query.category) filter.category = req.query.category;
    if (req.query.search)   filter.name = { $regex: req.query.search, $options: "i" };

    const products = await Product.find(filter)
      .sort({ createdAt: -1 })
      .skip((page - 1) * limit)
      .limit(limit);

    const total = await Product.countDocuments(filter);

    res.status(200).json({ success: true, count: products.length, total, page, data: products });
  } catch (err) {
    res.status(500).json({ success: false, message: err.message });
  }
};

// GET /api/products/:id
exports.getProduct = async (req, res) => {
  try {
    const product = await Product.findById(req.params.id);
    if (!product) return res.status(404).json({ success: false, message: "Product not found" });
    res.status(200).json({ success: true, data: product });
  } catch (err) {
    res.status(500).json({ success: false, message: err.message });
  }
};

// POST /api/products
exports.createProduct = async (req, res) => {
  try {
    const { name, price } = req.body;
    if (!name || price == null)
      return res.status(400).json({ success: false, message: "Name and price are required" });

    const product = await Product.create(req.body);
    res.status(201).json({ success: true, data: product });
  } catch (err) {
    res.status(400).json({ success: false, message: err.message });
  }
};

// PUT /api/products/:id
exports.updateProduct = async (req, res) => {
  try {
    const product = await Product.findByIdAndUpdate(req.params.id, req.body, {
      new: true,              // ← updated doc return karo, purana nahi
      runValidators: true,    // ← schema validation bhi chalao
    });
    if (!product) return res.status(404).json({ success: false, message: "Not found" });
    res.status(200).json({ success: true, data: product });
  } catch (err) {
    res.status(400).json({ success: false, message: err.message });
  }
};

// DELETE /api/products/:id
exports.deleteProduct = async (req, res) => {
  try {
    const product = await Product.findByIdAndDelete(req.params.id);
    if (!product) return res.status(404).json({ success: false, message: "Not found" });
    res.status(200).json({ success: true, message: "Deleted" });
  } catch (err) {
    res.status(500).json({ success: false, message: err.message });
  }
};
```

**`routes/productRoutes.js`**
```js
const router = require("express").Router();
const c = require("../controllers/productController");
const protect = require("../middleware/auth");

router.route("/").get(c.getProducts).post(protect, c.createProduct);
router.route("/:id").get(c.getProduct).put(protect, c.updateProduct).delete(protect, c.deleteProduct);

module.exports = router;
```

---

## I. CORS 🔥 (100% aayega — har MERN dev isse ladta hai)

**Samajh:** Browser ka security rule (**Same-Origin Policy**) kehta hai: `localhost:5173` se `localhost:5000` pe request nahi bhej sakte, kyunki port different hai → **different origin**. Server ko permission ke headers bhejne padte hain.

```js
const cors = require("cors");
app.use(cors());                                    // sabko allow (dev me theek)
app.use(cors({                                      // production me specific
  origin: "https://myapp.com",
  credentials: true,                                // cookies bhejne ke liye
  methods: ["GET", "POST", "PUT", "DELETE"],
}));
```

**Answer:**
> "CORS — Cross-Origin Resource Sharing. Browsers block requests from one origin to another by default under the same-origin policy. Since a React app on port 5173 and an Express server on port 5000 are different origins, the browser blocks it unless the server responds with `Access-Control-Allow-Origin`. In Express I just add the `cors` middleware, and in production I restrict it to my actual frontend domain instead of `*`. Also, if you're sending cookies you need `credentials: true` on both sides, and then the origin can't be a wildcard."

---

## J. `.env` and environment variables
```js
// .env  (gitignore me daalo!)
PORT=5000
MONGO_URI=mongodb+srv://user:pass@cluster.mongodb.net/mydb
JWT_SECRET=some_long_random_string

// use
require("dotenv").config();
process.env.MONGO_URI
```
**Kyun?** Secrets code me hardcode nahi karte, aur dev/production me different values chahiye hoti hain.

---

## K. Chhote sawal (ready answers)

**`process.env` / `process.argv`?** — `process` global object hai jo current Node process ka info deta hai. `env` = environment variables, `argv` = command line arguments.

**Streams?** — Bade data ko chhote chunks me process karna, poora memory me load kiye bina. 4 types: Readable, Writable, Duplex, Transform. Example: 2GB file copy karna `fs.createReadStream().pipe(fs.createWriteStream())` se.

**Buffer?** — Binary data ka fixed-size chunk rakhne wala object. File aur network data me use hota hai.

**`fs` module?** — File system operations. `readFile`, `writeFile`, `appendFile`, `unlink` — har ek ka sync aur async version hota hai.

**Node me multi-core kaise use karein?** — `cluster` module ya PM2 se multiple process chalao, ya CPU-heavy kaam ke liye `worker_threads`.

**`nodemon`?** — Dev tool jo file save karne pe server automatically restart kar deta hai. `npm i -D nodemon`, phir `"dev": "nodemon server.js"`.

**Express me static files?** — `app.use(express.static("public"))`

**File upload kaise?** — `multer` middleware (multipart/form-data handle karta hai), phir file ko Cloudinary/S3 pe bhej dete hain.

**API testing?** — Postman ya Bruno se. *(Dono aapke resume me hain — bol dena.)*

**`app.use()` vs `app.get()`?** — `app.use()` sab HTTP methods pe chalta hai aur mainly middleware ke liye hai; `app.get()` sirf GET request pe, exact path pe.

**Request-response cycle samjhao:**
> Client request bhejta hai → Express middleware chain chalti hai (`cors` → `express.json` → auth) → route matcher controller dhoondhta hai → controller DB se baat karta hai → response bhejta hai. Agar kahin error hua to `next(err)` se global error handler pe chala jaata hai.

**Rate limiting?** — `express-rate-limit` — ek IP se ek window me limited requests. Brute-force aur abuse rokta hai. *(Edgvance me aapne kiya hai!)*

**Monolith vs Microservices (agar poochein)?** — Monolith = ek hi codebase/deployment, shuru me simple. Microservices = chhote independent services, alag scale hote hain, par complexity zyada. Intern project ke liye monolith hi sahi hai.

---

## ✅ Ye 6 pakke karo

1. **Middleware** kya hai + `next()` + error handler (4 params)
2. **Poora CRUD API** — code likh sako (model → controller → route → server)
3. **CORS** kya hai, kyun aata hai, kaise fix karte ho
4. **Status codes** — 200/201/400/401/403/404/500
5. `req.params` vs `req.query` vs `req.body`
6. Folder structure (MVC) + `.env`

➡️ Next: **[04-mongodb.md](04-mongodb.md)**
