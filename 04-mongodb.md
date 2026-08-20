# 04 — MongoDB + Mongoose

> JD: *"Work with MongoDB for database management"* → 90% chance. CRUD + schema + queries + ek-do aggregation pipeline.

---

## A. MongoDB kya hai?

**Answer:**
> "MongoDB is a NoSQL document database that stores data in flexible JSON-like documents called BSON. Instead of tables and rows like SQL, you have collections and documents. Each document can have a different structure, which makes it great for evolving schemas. It's horizontally scalable — you can shard data across servers — and it's the standard choice for Node.js apps in the MERN stack."

**SQL vs NoSQL (poochenge 80%):**

| SQL (PostgreSQL, MySQL) | NoSQL (MongoDB) |
|---|---|
| **Tables**, rows, columns — fixed schema | **Collections**, documents — flexible schema |
| Relations via foreign keys, JOINs | References ya embedded documents |
| ACID (strict transactions) | Eventually consistent (BASE), lekin transactions support bhi hai |
| Vertical scaling | Horizontal scaling (sharding) |
| Complex queries, aggregations strong | Aggregation pipeline, but JOINs (via `$lookup`) slower |

**MongoDB kab use karein?**
- Schema fix nahi hai, evolve hoti rahegi (product variants)
- Rapid development chahiye
- Bade scale pe horizontal scaling chahiye
- Nested/hierarchical data (comments, threads, nested arrays)

**Kab SQL better?**
- Banking, finance (strict ACID transactions)
- Complex multi-table joins
- Fixed schema, strict validation

---

## B. Mongoose kya hai?

**Answer:**
> "Mongoose is an ODM — Object Data Modeling library for MongoDB and Node.js. It gives you schema-based validation, middleware hooks like `pre` and `post`, virtuals, population for references, and a cleaner API over the raw MongoDB driver. I use it in every MERN project because it enforces structure and catches validation errors before they hit the database."

---

## C. MongoDB basics — bina Mongoose ke (jaanna chahiye)

```js
const { MongoClient } = require("mongodb");
const client = new MongoClient("mongodb://localhost:27017");   // 27017 = MongoDB ka default port

await client.connect();
const db = client.db("mydb");
const users = db.collection("users");

await users.insertOne({ name: "Amit", age: 21 });
await users.insertMany([{ name: "A" }, { name: "B" }]);

await users.findOne({ name: "Amit" });
await users.find({ age: { $gte: 18 } }).toArray();

await users.updateOne({ name: "Amit" }, { $set: { age: 22 } });
await users.deleteOne({ name: "Amit" });
```

Lekin MERN me **Mongoose** hi standard hai, raw driver kam use hota hai.

---

## D. Mongoose — Schema aur Model 🔥

```js
const mongoose = require("mongoose");

const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, "Name is required"],
    trim: true,
    minlength: 2,
    maxlength: 50,
  },
  email: {
    type: String,
    required: true,
    unique: true,                          // ⚠️ index banta hai, validation nahi
    lowercase: true,
    match: [/\S+@\S+\.\S+/, "Invalid email"],
  },
  age: {
    type: Number,
    min: [18, "Must be 18+"],
    validate: {                            // custom validator
      validator: (v) => v >= 18 && v <= 100,
      message: "Age must be 18-100",
    },
  },
  role: {
    type: String,
    enum: ["user", "admin"],
    default: "user",
  },
  avatar: String,
  isActive: { type: Boolean, default: true },
  createdAt: { type: Date, default: Date.now },
}, { timestamps: true });                  // ← auto createdAt, updatedAt

const User = mongoose.model("User", userSchema);
module.exports = User;
```

> ⚠️ **`unique: true` validation nahi hai** — ye sirf index banata hai DB me. Duplicate insert pe error MongoDB se aata hai, Mongoose se nahi. Check karne ke liye pehle `findOne` karo.

**Data types:** `String`, `Number`, `Boolean`, `Date`, `Array`, `ObjectId`, `Buffer`, `Mixed` (kuch bhi), `Map`, `Schema.Types.ObjectId` (reference).

---

## E. CRUD operations 🔥

```js
const User = require("./models/User");

// CREATE
const user = await User.create({ name: "Amit", email: "amit@test.com", age: 21 });
// ya
const user = new User({ ... });
await user.save();

// READ
const all = await User.find();                           // sab
const one = await User.findById("64a1b2c3d4e5f6789abc");
const match = await User.findOne({ email: "amit@test.com" });
const filtered = await User.find({ age: { $gte: 18 } })
  .select("name email")                                  // sirf ye fields
  .sort({ createdAt: -1 })                               // descending
  .limit(10)
  .skip(20);                                             // pagination

// UPDATE
const updated = await User.findByIdAndUpdate(
  id,
  { age: 22 },
  { new: true, runValidators: true }                    // ⚠️ ye do zaroori
);
// ya
user.age = 22;
await user.save();                                      // ← ye validators auto chalata hai

// DELETE
await User.findByIdAndDelete(id);
await User.deleteMany({ isActive: false });
```

> ⚠️ **`findByIdAndUpdate` me `runValidators: true` nahi diya to schema validation skip ho jayega.** Ye common bug hai.

**`new: true` ka matlab?** — Updated document return karo. By default purana document milta hai.

---

## F. Query operators (yaad rakho)

| Operator | Matlab | Example |
|---|---|---|
| `$eq` | equal | `{ age: { $eq: 21 } }` ya `{ age: 21 }` |
| `$ne` | not equal | `{ age: { $ne: 21 } }` |
| `$gt`, `$gte` | greater | `{ age: { $gte: 18 } }` |
| `$lt`, `$lte` | less | `{ price: { $lt: 100 } }` |
| `$in` | array me hai | `{ role: { $in: ["admin", "mod"] } }` |
| `$nin` | not in | `{ status: { $nin: ["banned"] } }` |
| `$and` | sab true | `{ $and: [{ age: {$gte:18} }, { verified: true }] }` |
| `$or` | koi ek true | `{ $or: [{ role: "admin" }, { isPremium: true }] }` |
| `$exists` | field hai ya nahi | `{ phone: { $exists: true } }` |
| `$regex` | pattern match | `{ name: { $regex: "^A", $options: "i" } }` (i=case insensitive) |

**Update operators:**
| Operator | Kaam |
|---|---|
| `$set` | field ki value set karo |
| `$unset` | field hatao |
| `$inc` | number badhao | `{ $inc: { views: 1 } }` |
| `$push` | array me add | `{ $push: { tags: "js" } }` |
| `$pull` | array se remove | `{ $pull: { tags: "old" } }` |
| `$addToSet` | array me add, agar duplicate nahi | |

---

## G. References (populate) 🔥

**1-to-Many relationship:**
```js
const postSchema = new mongoose.Schema({
  title: String,
  author: { type: mongoose.Schema.Types.ObjectId, ref: "User" },   // ← reference
  comments: [{ type: mongoose.Schema.Types.ObjectId, ref: "Comment" }],
});

// Fetch with author details
const post = await Post.findById(id).populate("author", "name email");
// nested populate
const post = await Post.findById(id)
  .populate({ path: "author", select: "name" })
  .populate({ path: "comments", populate: { path: "user" } });
```

**Embedded vs Referenced:**
| Embedded (nested document) | Referenced (separate collection) |
|---|---|
| `{ user: { name: "A", email: "..." } }` | `{ userId: ObjectId("...") }` |
| Ek hi query me mil jata | `populate()` se join karna padta |
| Fast read | Slow (extra query) |
| Data duplicate ho sakta | Normalized, ek jagah |
| Kab? 1-to-few, data update rare | Kab? 1-to-many, data reuse |

---

## H. Indexing 🔥 (performance sawal — 60% chance)

**Samajh:** Index ek data structure hai jo queries ko fast banata hai. Bina index ke MongoDB ko **collection scan** (har document check) karna padta hai → slow.

```js
userSchema.index({ email: 1 });              // single field (1=ascending)
userSchema.index({ name: 1, age: -1 });      // compound
userSchema.index({ location: "2dsphere" });  // geospatial
```

**`unique: true` index banata hai:**
```js
email: { type: String, unique: true }   // email pe index + unique constraint
```

**Kab index lagayein?**
- Jis field pe frequently filter/sort karte ho (`email`, `userId`, `createdAt`)
- `unique` fields (prevent duplicates)
- Foreign keys jo `populate` me use hote hain

**Drawback:** Insert/update slow ho jata hai (index update karna padta hai). Isliye har field pe mat lagao.

**Explain query:**
```js
User.find({ email: "a@b.com" }).explain("executionStats");
```
Output me `COLLSCAN` (slow) ya `IXSCAN` (fast) dikhega.

---

## I. Aggregation Pipeline 🔥🔥 (ye poochte hain kyunki isse dar lagta hai)

**Samajh:** Aggregation = data ko transform karte-karte final result tak pahunchna. Ek **pipeline** hoti hai jisme har stage input leti hai aur output next stage ko deti hai.

**Stages (common):**
| Stage | Kaam |
|---|---|
| `$match` | filter (WHERE jaisa) |
| `$group` | group by + aggregations (SUM, AVG) |
| `$project` | select fields / compute new fields |
| `$sort` | sort |
| `$limit`, `$skip` | pagination |
| `$lookup` | JOIN (populate ka alternative) |
| `$unwind` | array ko alag-alag documents me todna |

**Example 1: Sabse zyada orders wale users**
```js
Order.aggregate([
  { $match: { status: "completed" } },           // sirf completed
  { $group: {
      _id: "$userId",                            // group by userId
      totalOrders: { $sum: 1 },                  // count
      totalSpent: { $sum: "$amount" },
  }},
  { $sort: { totalSpent: -1 } },
  { $limit: 10 },
]);
// Output: [{ _id: "userId1", totalOrders: 5, totalSpent: 5000 }, ...]
```

**Example 2: Category-wise product count**
```js
Product.aggregate([
  { $group: { _id: "$category", count: { $sum: 1 } } },
  { $sort: { count: -1 } },
]);
// Output: [{ _id: "shoes", count: 120 }, { _id: "shirts", count: 80 }]
```

**Example 3: `$lookup` (JOIN)**
```js
Order.aggregate([
  { $lookup: {
      from: "users",           // collection name (lowercase, plural)
      localField: "userId",
      foreignField: "_id",
      as: "user",              // result array me aayega
  }},
  { $unwind: "$user" },        // array se single object banao
  { $project: { _id: 1, total: 1, "user.name": 1, "user.email": 1 } },
]);
```

**Answer:**
> "Aggregation pipeline lets you process and transform data through a series of stages — like filtering with `$match`, grouping with `$group` to compute sums or averages, sorting, and joining collections with `$lookup`. Each stage takes the output of the previous one. I use it for analytics, reports, and complex queries that a simple `find()` can't handle — for example, in my Edgvance project I used it to calculate total revenue per product category and top-selling items."

---

## J. Virtuals (ek accha trick)

**Samajh:** Ek field jo DB me store nahi hota, lekin runtime pe compute hota hai.

```js
userSchema.virtual("fullName").get(function () {
  return `${this.firstName} ${this.lastName}`;
});

userSchema.set("toJSON", { virtuals: true });   // ← JSON me include karne ke liye

const user = await User.findById(id);
console.log(user.fullName);   // compute ho gaya, DB me field nahi hai
```

---

## K. Middleware (hooks)

```js
// pre — kaam se PEHLE chalta
userSchema.pre("save", async function (next) {
  if (!this.isModified("password")) return next();
  this.password = await bcrypt.hash(this.password, 10);   // hash before save
  next();
});

// post — kaam ke BAAD chalta
userSchema.post("save", function (doc, next) {
  console.log("User saved:", doc.name);
  next();
});
```

**Types:** `save`, `validate`, `remove`, `updateOne`, `find`, `findOne`.

> ⚠️ **`findByIdAndUpdate` pe `save` middleware nahi chalta!** Uske liye `findOneAndUpdate` middleware use karo, ya `save()` manually call karo.

---

## L. Transactions (advanced — bonus)

Multiple operations ko ek saath atomically karna (sab success ya sab fail).

```js
const session = await mongoose.startSession();
session.startTransaction();
try {
  await User.create([{ name: "A" }], { session });
  await Order.create([{ userId: "...", amount: 100 }], { session });
  await session.commitTransaction();
} catch (err) {
  await session.abortTransaction();
  throw err;
} finally {
  session.endSession();
}
```

> Replica set ya sharded cluster chahiye. Single MongoDB instance me transactions nahi chalte.

---

## M. Chhote sawal (ready answers)

**`_id` kya hai?** — MongoDB har document ko auto ek unique `_id` deta hai (type `ObjectId`, 12 bytes). Usme timestamp bhi encoded hota hai.

**`ObjectId` se timestamp kaise nikalen?** — `objectId.getTimestamp()`

**`lean()` kya hai?**
```js
const users = await User.find().lean();   // plain JS object, Mongoose methods nahi (fast)
```
Fayda: memory kam, speed fast. Kab? Sirf read karna hai, `save()` ya virtuals nahi chahiye.

**Schema me default function:**
```js
createdAt: { type: Date, default: () => Date.now() }
```

**Connection kaise samjhe?**
```js
mongoose.connection.on("connected", () => console.log("DB connected"));
mongoose.connection.on("error", (err) => console.error(err));
```

**Multiple databases?**
```js
const conn1 = mongoose.createConnection("mongodb://localhost/db1");
const User = conn1.model("User", userSchema);
```

**Soft delete kaise?** — Document ko delete nahi karte, `isDeleted: true` mark kar dete hain, phir queries me `{ isDeleted: false }` filter lagaate hain.

**Pagination best practice:**
```js
const page = Number(req.query.page) || 1;
const limit = Number(req.query.limit) || 10;
const skip = (page - 1) * limit;

const users = await User.find().skip(skip).limit(limit);
const total = await User.countDocuments();

res.json({ data: users, page, totalPages: Math.ceil(total / limit), total });
```

**Text search?**
```js
productSchema.index({ name: "text", description: "text" });
Product.find({ $text: { $search: "shoes" } });
```

**Mongoose vs raw MongoDB driver?** — Mongoose deta hai: schema, validation, middleware, populate, virtuals. Driver deta hai: speed, flexibility. MERN me Mongoose standard hai.

---

## ✅ Ye 6 pakke karo

1. **Schema + Model** define karna + common options (`required`, `unique`, `enum`, `default`)
2. **CRUD** — `create`, `find`, `findById`, `findByIdAndUpdate` (+ `new: true, runValidators: true`), `findByIdAndDelete`
3. **Query operators** — `$gte`, `$in`, `$regex`
4. **Populate** — references kaise fetch karte hain
5. **Indexing** kya hai, kyun chahiye
6. **Aggregation** — `$match`, `$group`, `$sort` ka ek example (category-wise count)

➡️ Next: **[05-html-css-git.md](05-html-css-git.md)**
