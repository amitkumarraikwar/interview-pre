# 08 — Bonus Topics

> Ye topics JD me **nahi** hain, lekin **aapke resume me hain** — isliye interviewer pooch sakta hai.
> **Priority: pehle files 01–07 karo.** Time bache to ye padho.

---

# 1. Authentication & JWT 🔥 (resume me hai — 70% chance)

## Authentication vs Authorization
- **Authentication** = "Tum kaun ho?" (login) → fail hone pe **401**
- **Authorization** = "Tumhe ye karne ki permission hai?" (role check) → fail hone pe **403**

## Password hashing 🔥
```js
const bcrypt = require("bcryptjs");

// Register — hash karke store karo
const hashed = await bcrypt.hash(password, 10);       // 10 = salt rounds

// Login — compare karo
const isMatch = await bcrypt.compare(password, user.password);
```

**"Password kyun hash karte hain, encrypt kyun nahi?"** 🔥
> "Encryption is two-way — if someone gets the key they get every password back. Hashing is one-way; you can't reverse it. bcrypt also adds a unique random salt per password, so two users with the same password get different hashes, which defeats rainbow-table attacks. And it's deliberately slow, which makes brute-forcing expensive. To verify a login you hash the input and compare hashes — you never need the original password."

> ⚠️ **MD5 / SHA-256 se password hash mat karna** — wo fast hain, isliye password ke liye galat hain. bcrypt / argon2 use karo.

## JWT (JSON Web Token) 🔥
**Structure:** `header.payload.signature` — teen part, dot se juda, base64 encoded.
- **Header** — algorithm (`HS256`)
- **Payload** — data (`{ id, role, iat, exp }`)
- **Signature** — header+payload ko secret se sign kiya hua

```js
const jwt = require("jsonwebtoken");

// Sign
const token = jwt.sign({ id: user._id, role: user.role }, process.env.JWT_SECRET, {
  expiresIn: "15m",
});

// Verify
const decoded = jwt.verify(token, process.env.JWT_SECRET);   // throws if invalid/expired
```

> ⚠️ **JWT ka payload ENCRYPTED nahi hai — sirf base64 encoded hai.** Koi bhi jwt.io pe daal ke padh sakta hai. **Password ya card number payload me kabhi mat daalo.** Signature sirf ye guarantee karti hai ki token **modify** nahi hua.

**Session vs JWT:** 🔥
| Session (cookie + server store) | JWT (stateless) |
|---|---|
| Server memory/Redis me session store | Server kuch store nahi karta |
| Logout instant (session delete) | Logout mushkil (token expire hone tak valid) |
| Scale karne ke liye shared store chahiye | Horizontally scale karna aasan |
| Cookie automatic bhejti hai | Header me manually bhejna padta |

## Access token + Refresh token 🔥
> "The access token is short-lived, around 15 minutes, and is sent with every API request. The refresh token is long-lived, say 7 days, stored in an httpOnly cookie, and its only job is to get a new access token when the old one expires. This way if an access token leaks the damage window is small, and the user doesn't have to log in every 15 minutes. On logout I invalidate the refresh token server-side."

**Token kahan store karein?** 🔥 (ye achha sawal hai)
| Jagah | XSS safe? | CSRF safe? |
|---|---|---|
| `localStorage` | ❌ JS padh sakta hai | ✅ |
| `httpOnly` cookie | ✅ JS nahi padh sakta | ❌ (CSRF token chahiye) |

> **Best answer:** *"The safest common setup is the refresh token in an `httpOnly`, `secure`, `sameSite=strict` cookie, and the access token kept in memory. In my projects I used localStorage, which is simpler but vulnerable to XSS — I know that's the tradeoff."*

---

# 2. Web Security 🔥 (Edgvance me aapne kiya hai)

| Attack | Kya hai | Bachav |
|---|---|---|
| **XSS** | Attacker page me malicious JS inject karta hai | User input escape karo (React default karta hai), `dangerouslySetInnerHTML` avoid karo, CSP header, `httpOnly` cookies |
| **CSRF** | User ke logged-in session se unke pata bina request bhejna | CSRF token, `sameSite` cookie, `Origin` header verify |
| **SQL / NoSQL Injection** | Query me malicious input | Parameterized queries, input sanitize (`express-mongo-sanitize`), Mongoose schema types |
| **Brute force** | Password guess karte rehna | Rate limiting, account lockout, CAPTCHA, bcrypt (slow) |
| **Man-in-the-middle** | Traffic beech me padh lena | HTTPS everywhere, HSTS header |
| **Insecure secrets** | API key code me / GitHub pe | `.env` + `.gitignore`, secrets rotate karo |

**NoSQL injection ka example (ye impressive lagta hai):**
```js
// Attacker POST body bhejta hai:
{ "email": { "$gt": "" }, "password": { "$gt": "" } }

// Aapka code:
await User.findOne({ email: req.body.email, password: req.body.password });
// → $gt: "" har user se match kar jaayega! 😱

// Fix: sanitize + type check
if (typeof req.body.email !== "string") return res.status(400).json({...});
```

**Top security practices (ek breath me bol do):** HTTPS, hash passwords with bcrypt, validate every input server-side, rate limit auth routes, Helmet for headers, restrict CORS to your domain, secrets in `.env`, keep dependencies updated (`npm audit`), never log passwords or tokens, principle of least privilege for DB users.

---

# 3. Next.js (resume me hai — poochenge)

> ⚠️ Detail [02-react.md](02-react.md#-section-0--plain-react-vs-nextjs-ye-pehle-padho) me hai. Yahan sirf jo extra poochenge.

**Rendering strategies 🔥 (ye pooch sakte hain):**
| | Kab render | Use case |
|---|---|---|
| **CSR** | Browser me, JS load ke baad | Dashboard, private pages |
| **SSR** | Har request pe server pe | Personalized + SEO chahiye |
| **SSG** | Build time pe ek baar | Blog, docs, marketing pages |
| **ISR** | SSG + background me periodically regenerate | News, e-commerce listing |

> **News portal me ISR perfect hai** — *"For the news portal, article pages are statically generated but revalidate periodically, so readers get static-fast pages and new content still appears without a full rebuild."*

**Server vs Client Components (App Router):**
> "In the App Router everything is a Server Component by default — it runs on the server, can query the database directly, and ships zero JavaScript to the browser. You add `"use client"` at the top when you need state, effects or event handlers. So I keep data fetching in server components and push interactivity down into small client components."

**Next.js vs React** — [02-react.md](02-react.md) me ready answer hai.

---

# 4. Redis (Edgvance me hai)

**Kya hai?** In-memory key-value data store. RAM me hota hai isliye extremely fast (microseconds). Data structures support karta hai: strings, hashes, lists, sets, sorted sets.

**Use cases:** caching, session store, rate limiting counters, job queues (BullMQ), leaderboards (sorted sets), pub/sub.

```js
await redis.set("products:page:1", JSON.stringify(data), "EX", 300);  // 300s TTL
const cached = await redis.get("products:page:1");
if (cached) return JSON.parse(cached);       // cache hit
```

**Cache-aside pattern (ye bolo):**
> "Check Redis first. On a hit, return it. On a miss, query MongoDB, store the result in Redis with a TTL, then return it. On any write to that data I delete the key so the next read repopulates it."

**TTL kya hai?** — Time To Live. Key khud automatically expire ho jaati hai. Stale data ka simplest solution.

---

# 5. WebSockets / Socket.IO (resume me hai)

**HTTP vs WebSocket:** 🔥
> "HTTP is request-response — the client always has to ask. WebSocket is a persistent, full-duplex connection over a single TCP connection, so the **server can push** data to the client without being asked. That's what you need for chat, live notifications, or collaborative editing."

```js
// Server
const io = require("socket.io")(server, { cors: { origin: "http://localhost:5173" } });

io.on("connection", (socket) => {
  console.log("connected:", socket.id);

  socket.join("room-1");                                  // room
  socket.on("message", (msg) => io.to("room-1").emit("message", msg));

  socket.on("disconnect", () => console.log("bye"));
});

// Client
const socket = io("http://localhost:5000");
socket.emit("message", "hi");
socket.on("message", (m) => setMessages(prev => [...prev, m]));
```

**Socket.IO vs raw WebSocket?** — Socket.IO deta hai: auto-reconnect, rooms/namespaces, fallback to HTTP long-polling, acknowledgements. Raw WebSocket lighter hai lekin ye sab khud banana padta hai.

**Polling vs WebSocket?** — Polling me client baar-baar poochta hai (wasteful, laggy). WebSocket me connection khula rehta hai (efficient, instant).

---

# 6. WebRTC (resume me hai — sirf basic pata ho)

> "WebRTC is a browser API for **peer-to-peer** audio, video and data — the media flows directly between two browsers instead of through my server, which keeps latency low. You still need a signalling server, usually over WebSocket, to exchange the SDP offer/answer and ICE candidates so the peers can find each other. STUN servers help discover public IPs, and TURN relays traffic when a direct connection isn't possible behind strict NATs."

> ⚠️ Agar deep detail poochein aur na aata ho: *"Sir, I've used it at a basic level for a video call feature — the signalling and connection setup. I haven't gone deep into things like SFUs or media servers yet."* **Honest raho.**

---

# 7. Deployment (resume me Vercel, Netlify, Railway hain)

**MERN app kaise deploy karte ho?** 🔥
> "Frontend on Vercel — connect the GitHub repo, it builds on every push. Backend on Railway or Render, with environment variables set in their dashboard, not in the repo. Database on MongoDB Atlas. Then I set the frontend's API base URL to the deployed backend, and lock the backend's CORS origin to the frontend domain."

**CI/CD kya hai?** — Continuous Integration / Deployment. Push karte hi automatically build, test aur deploy ho jaata hai. GitHub Actions ya Vercel ka built-in pipeline.

**Common deployment problems (ye pooch sakte hain):**
- CORS error → backend me production frontend URL allow karo
- Env variables set nahi kiye → hosting dashboard me daalo
- MongoDB Atlas IP whitelist → `0.0.0.0/0` ya hosting ka IP
- `PORT` hardcode kiya → `process.env.PORT || 5000` use karo
- Frontend `localhost:5000` call kar raha hai → env-based base URL rakho

**Docker (agar poochein):** — App ko dependencies ke saath ek container me pack karta hai, taaki har machine pe same chale. "Mere laptop pe chal raha tha" problem solve karta hai.

---

# 8. System Design (lite) — agar poochein

## "URL shortener design karo"
> "A POST endpoint takes a long URL, generates a short unique code — base62 of an auto-incrementing counter, or a random 7-character string with a uniqueness check — and stores the mapping in a collection with `shortCode` indexed and unique. A GET on `/:code` looks it up and returns a 301 redirect. Since reads massively outnumber writes, I'd cache the hot mappings in Redis. I'd also store a click counter and an optional expiry."

## "Chat app design karo"
> "Socket.IO for the real-time layer, with a room per conversation. Messages are persisted in MongoDB with `conversationId`, `senderId`, `text` and `createdAt`, indexed on `conversationId` and `createdAt` so I can paginate history efficiently. On connect I load the last N messages; new ones come over the socket. For delivery and read receipts I store a status per message. If I needed to scale across multiple server instances I'd add the Redis adapter so sockets on different servers can reach each other."

## "Rate limiter design karo"
> "The simplest approach is a fixed window — a Redis counter keyed by IP with a TTL, incremented on each request, rejected with 429 past the limit. The problem is burst traffic at window boundaries, so a sliding window log or token bucket is better. In Express I'd just use `express-rate-limit` with a Redis store so the limit is shared across instances."

## General approach (ye framework bol dena)
> "I'd start by clarifying the requirements and scale, then define the API endpoints, then the data model and indexes, then identify the bottleneck — usually reads on the database — and add caching, pagination and background jobs where needed."

---

# 9. SQL basics (resume me MySQL hai)

```sql
SELECT name, email FROM users WHERE age >= 18 ORDER BY created_at DESC LIMIT 10;

INSERT INTO users (name, email) VALUES ('Amit', 'a@b.com');
UPDATE users SET age = 22 WHERE id = 1;
DELETE FROM users WHERE id = 1;

-- GROUP BY + aggregate
SELECT category, COUNT(*) AS total, AVG(price) AS avg_price
FROM products
GROUP BY category
HAVING COUNT(*) > 5
ORDER BY total DESC;

-- JOIN
SELECT u.name, o.total
FROM users u
INNER JOIN orders o ON u.id = o.user_id;
```

**JOIN types:** `INNER` (dono me match), `LEFT` (left ka sab + match), `RIGHT`, `FULL OUTER` (dono ka sab).

**`WHERE` vs `HAVING`?** — `WHERE` grouping se **pehle** rows filter karta hai, `HAVING` grouping ke **baad** groups filter karta hai.

**Normalization?** — Data duplication hataana. **1NF:** atomic values (ek cell me ek value). **2NF:** 1NF + koi partial dependency nahi. **3NF:** 2NF + koi transitive dependency nahi.

**Primary key vs Foreign key?** — Primary key row ko uniquely identify karti hai (unique + not null). Foreign key doosri table ki primary key ko reference karti hai — relationship banati hai.

**ACID?** — **A**tomicity (sab ya kuch nahi), **C**onsistency (valid state se valid state), **I**solation (transactions ek dusre ko disturb na karein), **D**urability (commit hone ke baad data safe, crash me bhi).

**Index kya hai?** — Ek data structure (usually B-tree) jo lookup fast banata hai, full table scan se bachata hai. Cost: write slow ho jaate hain aur extra storage lagti hai.

---

# 10. HTTP / Networking basics

**Client browser me URL type karne se page dikhne tak kya hota hai?** 🔥
> "DNS resolves the domain to an IP, then a TCP connection is established — plus a TLS handshake for HTTPS. The browser sends an HTTP GET request, the server responds with HTML, the browser parses it and builds the DOM, requests CSS, JS and images, applies styles, runs JavaScript, and paints the page."

**HTTP vs HTTPS?** — HTTPS = HTTP over TLS. Traffic encrypted hai, isliye koi beech me padh ya badal nahi sakta. SEO aur browser trust ke liye bhi zaroori.

**GET vs POST?** — GET data URL me bhejta hai (visible, cacheable, bookmarkable, length limit), POST body me (bada data, cache nahi hota, sensitive data ke liye). GET safe aur idempotent hai, POST nahi.

**Status codes** → [03-nodejs-express.md](03-nodejs-express.md#g-rest-api--rules-aur-design) me table hai.

**Stateless ka matlab?** — Server client ke baare me kuch yaad nahi rakhta. Har request me poori information honi chahiye (jaise token). Isliye REST horizontally scale kar paata hai.

**REST vs GraphQL?** — REST me fixed endpoints hote hain aur aksar over-fetching hoti hai. GraphQL me ek endpoint hota hai aur client exactly jo chahiye wo maangta hai. REST simpler hai, cacheable hai, aur 90% cases ke liye kaafi hai.

**API versioning?** — `/api/v1/products` — purane clients tootein na jab breaking change karo.

---

# 11. Chhote CS fundamentals (BCA fresher se pooch sakte hain)

**OOPs ke 4 pillars:**
- **Encapsulation** — data + methods ek class me, private members se protect
- **Inheritance** — ek class doosri ki properties le le (`class Dog extends Animal`)
- **Polymorphism** — same method naam, different behaviour (method overriding)
- **Abstraction** — implementation chhupao, sirf interface dikhao

**Time complexity (Big-O) — bas ye jaano:**
| | Complexity | Example |
|---|---|---|
| Constant | O(1) | array index access, hashmap lookup |
| Logarithmic | O(log n) | binary search |
| Linear | O(n) | ek loop, array scan |
| Linearithmic | O(n log n) | efficient sorting |
| Quadratic | O(n²) | nested loop |

> **Interview me bolo:** *"Nested loops usually mean O(n²) — I can often bring it down to O(n) with a hashmap, trading space for time."*

**Stack vs Queue?** — Stack = LIFO (last in first out) — undo, call stack, browser back. Queue = FIFO (first in first out) — task scheduling, BFS, job queues.

**Process vs Thread?** — Process ka apna memory space hota hai; threads ek process ke andar memory share karte hain, isliye lightweight hain lekin race conditions ka risk hota hai.

---

## 🎯 Priority reminder

Ye file **bonus** hai. Agar time kam hai to isme se sirf ye 3 padho:
1. **JWT + bcrypt** (auth) — 70% chance
2. **XSS / NoSQL injection / rate limiting** — Edgvance ka defence
3. **MERN deploy kaise karte ho** — 50% chance

⬅️ Wapas: **[README.md](README.md)** | 🔥 Last-minute: **[cram.html](cram.html)**
