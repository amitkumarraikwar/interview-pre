# 05 — HTML, CSS & Git

> JD me explicitly likha hai: *"Understanding of HTML, CSS, JavaScript, and Git"*.
> Log ise "aasan" samajh ke skip kar dete hain aur **yahi pe fail hote hain**. Ye file chhoti hai — 30 min me poori ho jayegi.

---

# PART 1 — HTML

## A. Semantic HTML 🔥
**Samajh:** Tags jo apna **matlab** batate hain, sirf dikhawa nahi.

```html
<!-- ❌ Non-semantic -->
<div class="header"><div class="nav"></div></div>

<!-- ✅ Semantic -->
<header>
  <nav>...</nav>
</header>
<main>
  <article>
    <section>...</section>
  </article>
  <aside>sidebar</aside>
</main>
<footer>...</footer>
```

**Fayda (ye 3 bolo):** SEO better (Google ko structure samajh aata hai), accessibility (screen readers navigate kar paate hain), code readable.

Common semantic tags: `header, nav, main, article, section, aside, footer, figure, figcaption, time, mark`.

## B. `<div>` vs `<span>`
`div` = block-level (poori width leta hai, nayi line). `span` = inline (sirf content ki width).

## C. Block vs Inline vs Inline-block
| | Nayi line? | Width/Height set ho? | Example |
|---|---|---|---|
| `block` | ✅ | ✅ | `div, p, h1, section` |
| `inline` | ❌ | ❌ (ignore hoti hai) | `span, a, strong, img*` |
| `inline-block` | ❌ | ✅ | button jaisa behaviour |

## D. Chhote HTML sawal
- **`<!DOCTYPE html>` kyun?** — Browser ko batata hai HTML5 hai, standards mode me render karo (quirks mode nahi).
- **`id` vs `class`?** — `id` unique (ek page pe ek), `class` reusable (multiple elements).
- **`alt` attribute kyun?** — Image load na ho to text dikhe + screen reader padhe + SEO. **Accessibility ke liye zaroori.**
- **Meta viewport?** — `<meta name="viewport" content="width=device-width, initial-scale=1">` — mobile responsive ke liye **zaroori**.
- **`localStorage` vs cookie?** — [01-javascript.md](01-javascript.md#o-chhote-but-frequently-asked) me table hai.
- **Form ka `label` kyun?** — `<label for="email">` click karne pe input focus hota hai + accessibility.
- **`<script>` kahan lagayein?** — `</body>` se pehle, ya `<head>` me `defer` ke saath. `async` = download parallel, execute jab ready. `defer` = download parallel, execute HTML parse hone ke baad, order me.

---

# PART 2 — CSS

## A. Box Model 🔥🔥 (ye 90% aata hai)

**Samajh:** Har element ek dabba hai, andar se bahar 4 layers:

```
┌─────────── margin (bahar ki jagah) ───────────┐
│  ┌───────── border ─────────┐                 │
│  │  ┌─── padding ───┐       │                 │
│  │  │   CONTENT     │       │                 │
│  │  └───────────────┘       │                 │
│  └──────────────────────────┘                 │
└───────────────────────────────────────────────┘
```

**`content-box` vs `border-box` (ye asli sawal hai):**
```css
/* Default: content-box */
.box { width: 200px; padding: 20px; border: 5px solid; }
/* Total width = 200 + 20+20 + 5+5 = 250px  😖 */

/* border-box */
* { box-sizing: border-box; }
.box { width: 200px; padding: 20px; border: 5px solid; }
/* Total width = 200px  ✅  padding aur border andar aa gaye */
```

**Answer:**
> "The box model describes how an element's size is calculated — content, then padding, then border, then margin. By default `box-sizing` is `content-box`, so padding and border get *added* to the width you set. I always set `box-sizing: border-box` globally, which makes the declared width include padding and border — much more predictable for layouts."

**`margin` vs `padding`?** — margin = border ke **bahar** ki space (elements ke beech), padding = border ke **andar** ki space (content aur border ke beech). Margin transparent hota hai, padding pe background colour lagta hai.

## B. Flexbox 🔥🔥 (ye pooch ke hi dam lenge)

**Samajh:** Ek **direction** (row ya column) me items ko arrange karne ke liye. 1-dimensional.

```css
.container {
  display: flex;
  flex-direction: row;         /* row | row-reverse | column | column-reverse */
  justify-content: center;     /* MAIN axis pe — horizontal (row me) */
  align-items: center;         /* CROSS axis pe — vertical (row me) */
  flex-wrap: wrap;             /* jagah kam ho to next line */
  gap: 16px;                   /* items ke beech space */
}

.item {
  flex: 1;                     /* = flex-grow:1 flex-shrink:1 flex-basis:0 — barabar baant do */
  flex-grow: 1;                /* extra space le lo */
  flex-shrink: 0;              /* sikudo mat */
  flex-basis: 200px;           /* starting size */
  align-self: flex-end;        /* sirf is item ka alignment */
  order: 2;                    /* order badalna */
}
```

**`justify-content` values:** `flex-start`, `flex-end`, `center`, `space-between` (kinaron pe chipke, beech me space), `space-around` (har item ke around equal), `space-evenly` (sab gaps barabar).

**`align-items` values:** `flex-start`, `flex-end`, `center`, `stretch` (default), `baseline`.

> 🎯 **Perfect centering (ye pooch sakte hain):**
> ```css
> .parent { display: flex; justify-content: center; align-items: center; height: 100vh; }
> ```

> ⚠️ **Yaad rakhne ka trick:** `justify-content` = **main axis**, `align-items` = **cross axis**. `flex-direction: column` kar do, to dono ULAT jaate hain (justify vertical ho jaata hai).

## C. Grid (Flexbox ke baad poochenge)

**Samajh:** 2-dimensional — rows aur columns dono ek saath.

```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);              /* 3 barabar columns */
  grid-template-columns: 200px 1fr auto;              /* mixed */
  grid-template-rows: 100px auto;
  gap: 20px;
  /* Responsive without media query — bahut impressive lagta hai: */
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
}
.item { grid-column: span 2; grid-row: 1 / 3; }
```

**Flexbox vs Grid?**
> "Flexbox is one-dimensional — you lay items out along a single axis, so it's ideal for navbars, button groups, and centering. Grid is two-dimensional — you control rows and columns together, so it's better for page layouts and card grids. In practice I use Grid for the overall page structure and Flexbox for the components inside it."

## D. `position` 🔥
| Value | Kaam |
|---|---|
| `static` | Default. `top/left` ka koi asar nahi. |
| `relative` | Apni normal jagah se shift, jagah reserve rehti hai. **Absolute children ka reference banta hai.** |
| `absolute` | Document flow se **nikal** jaata hai, nearest positioned (non-static) parent ke hisaab se position. |
| `fixed` | Viewport ke hisaab se, scroll pe nahi hilta (sticky header, chat button). |
| `sticky` | Scroll pe ek point tak relative, phir fixed ho jaata hai. |

```css
.parent { position: relative; }
.badge  { position: absolute; top: -8px; right: -8px; }   /* notification dot */
```

## E. Specificity (kaunsa CSS jeetega) 🔥
```
inline style (1000) > #id (100) > .class / [attr] / :hover (10) > element / ::before (1)
```
```css
p { color: red; }              /* 1  */
.text { color: blue; }         /* 10 → jeeta */
#main { color: green; }        /* 100 → ye jeeta */
<p style="color: pink">        /* 1000 → ye sabse upar */
```
`!important` sabse upar hai — **lekin ise avoid karo**, debugging nightmare ban jaata hai.

## F. Responsive design 🔥 (JD me "responsive user interfaces" likha hai!)
```css
/* Mobile-first approach — chhote se bade ki taraf */
.container { width: 100%; padding: 16px; }

@media (min-width: 640px)  { .container { max-width: 640px; } }   /* sm  */
@media (min-width: 768px)  { .container { max-width: 768px; } }   /* md  */
@media (min-width: 1024px) { .container { max-width: 1024px; } }  /* lg  */
```

**Units:**
| Unit | Matlab |
|---|---|
`px` | fixed pixel
`%` | parent ke % me
`em` | **parent** ke font-size ka multiple
`rem` | **root** (`html`) ke font-size ka multiple ✅ preferred
`vw` / `vh` | viewport width/height ka % (`100vh` = poori screen height)
`min()`, `max()`, `clamp()` | `font-size: clamp(1rem, 2vw, 2rem)` — fluid typography

**Answer:**
> "Responsive design means the layout adapts to the screen size. I take a mobile-first approach — base styles for mobile, then `min-width` media queries to add complexity for larger screens. I use relative units like `rem` and `%` instead of fixed pixels, flexbox and grid for fluid layouts, `max-width` on images, and the viewport meta tag. In my projects I use Tailwind CSS, where this is done with prefixes like `md:` and `lg:`."

## G. Tailwind CSS (aapke resume me hai — poochenge)
**Kya hai?** — Utility-first CSS framework. Pre-built classes se directly HTML me styling.

```html
<div class="flex items-center justify-between p-4 bg-white rounded-lg shadow-md
            hover:shadow-lg md:p-6 dark:bg-gray-800">
```

**Fayde:** custom CSS file nahi likhni padti, naming ka jhanjhat khatam, consistent design tokens, unused CSS build me purge ho jaata hai (chhota bundle), responsive/dark mode variants inline.
**Nuksaan:** HTML lamba dikhta hai, learning curve, class strings repeat hoti hain (`@apply` ya component se solve karo).

## H. Chhote CSS sawal
- **`display: none` vs `visibility: hidden`?** — `none` = element gayab, jagah bhi nahi leta. `hidden` = invisible, par jagah leta hai.
- **Pseudo-class vs pseudo-element?** — class = state (`:hover`, `:focus`, `:nth-child(2)`). element = virtual element (`::before`, `::after`, `::placeholder`) — **double colon**.
- **`z-index`?** — Stacking order. Kaam karne ke liye element `position` (static ke alawa) hona chahiye.
- **CSS kaise include karte hain?** — inline, internal (`<style>`), external (`<link rel="stylesheet">`) — external best hai (cacheable, reusable).
- **Animation:**
  ```css
  .btn { transition: all 0.3s ease; }
  @keyframes spin { from { transform: rotate(0) } to { transform: rotate(360deg) } }
  .loader { animation: spin 1s linear infinite; }
  ```
- **`transition` vs `animation`?** — transition ko trigger chahiye (hover/class change), A→B. animation khud chalti hai, multiple keyframes, loop ho sakti hai.
- **CSS variables:**
  ```css
  :root { --primary: #3b82f6; }
  .btn { background: var(--primary); }
  ```
- **Margin collapse?** — Do vertical margins mil ke bade wala ban jaate hain (30px + 20px = 30px, 50px nahi).
- **Center a div (3 tarike):** flexbox (`justify-content+align-items`), grid (`place-items: center`), absolute + `transform: translate(-50%, -50%)`.

---

# PART 3 — Git 🔥

> JD me Git likha hai + responsibility me **"code reviews"** hai → basic commands + PR flow aana chahiye.

## A. Roz ke commands
```bash
git init                        # naya repo
git clone <url>                 # copy karo
git status                      # kya badla
git add .                       # sab stage karo
git add file.js                 # ek file
git commit -m "feat: add login"
git push origin main
git pull origin main            # = fetch + merge
git log --oneline               # history (chhoti)
git diff                        # unstaged changes
git diff --staged               # staged changes
```

## B. Branching
```bash
git branch                       # list
git branch feature/login         # banao
git checkout feature/login       # switch
git checkout -b feature/login    # banao + switch (ek command)
git switch feature/login         # modern tarika
git merge feature/login          # main pe aa kar merge
git branch -d feature/login      # delete
git push origin feature/login    # remote pe bhejo
```

## C. Merge conflict resolve karna 🔥 (ye poochenge)
```
<<<<<<< HEAD
const port = 5000;          ← aapka code
=======
const port = 3000;          ← unka code
>>>>>>> feature/login
```
**Steps bolo:**
1. `git status` se conflicted files dekho
2. File kholo, `<<<<<<<`, `=======`, `>>>>>>>` markers dhoondho
3. Decide karo kaunsa code rakhna hai (ya dono mila do), markers **hata do**
4. `git add <file>` → `git commit`
5. Test karo ki app chal raha hai

> **Ye bhi bol dena:** *"To avoid conflicts in the first place, I pull from main frequently, keep branches short-lived, and keep commits small and focused."*

## D. Merge vs Rebase 🔥
| `git merge` | `git rebase` |
|---|---|
| Ek merge commit banata hai | Commits ko naye base pe **dobara likhta** hai |
| History branchy dikhti hai | History **linear** (straight) dikhti hai |
| Safe — history nahi badalti | History rewrite karta hai |
| Shared branch pe ✅ | Shared/pushed branch pe ❌ (khatarnaak) |

> **Golden rule:** *"Never rebase a branch that others are working on."*

## E. Undo karna (bachao commands)
```bash
git restore file.js              # file ke changes hatao (unstaged)
git restore --staged file.js     # unstage karo, changes rahenge
git reset --soft HEAD~1          # last commit undo, changes staged rahenge
git reset --hard HEAD~1          # ⚠️ last commit + changes DELETE
git revert <commit>              # ✅ ulta commit banao (shared branch pe safe)
git stash                        # changes side me rakh do
git stash pop                    # wapas lao
```
**`reset` vs `revert`?** — `reset` history badal deta hai (local pe theek). `revert` naya commit banata hai jo purana undo karta hai (**pushed code pe ye use karo**).

## F. PR / Code review flow (JD me hai — ye bolo)
```
1. git checkout main && git pull origin main
2. git checkout -b feature/product-filter
3. code likho → git add . → git commit -m "feat: add product filter"
4. git push origin feature/product-filter
5. GitHub pe "Compare & Pull Request" → description likho, reviewer tag karo
6. Review comments aaye → fix karo → commit → push (PR auto update)
7. Approve ke baad merge → local branch delete
```

**Answer:**
> "I work on a feature branch off main, keep commits small with clear messages, then raise a pull request with a short description of what changed and why. Reviewers leave comments, I push fixes to the same branch, and once it's approved it gets merged. I pull main regularly so my branch doesn't drift and conflicts stay small."

## G. Chhote Git sawal
- **Git vs GitHub?** — Git ek distributed version control **tool** hai (local, CLI). GitHub ek **cloud platform** hai jo Git repos host karta hai + PR, issues, CI/CD, collaboration deta hai. GitLab/Bitbucket alternatives hain.
- **`fetch` vs `pull`?** — `fetch` sirf remote changes download karta hai (merge nahi). `pull` = `fetch` + `merge`.
- **`.gitignore`?** — Jo files git track na kare: `node_modules/`, `.env`, `dist/`, `.DS_Store`, `*.log`
- **`HEAD`?** — Current checked-out commit ka pointer.
- **`git cherry-pick <commit>`?** — Kisi doosri branch ka ek specific commit apni branch pe le aana.
- **Commit message convention?** — `feat:`, `fix:`, `refactor:`, `docs:`, `chore:`, `test:` (Conventional Commits). Present tense, imperative: "add login" not "added login".
- **Accidentally `.env` commit ho gaya to?** — Turant `.gitignore` me daalo, `git rm --cached .env`, commit karo, aur **secrets rotate karo** (kyunki history me wo abhi bhi hai).

---

## ✅ Ye 8 pakke karo

1. **Box model** + `box-sizing: border-box` kyun
2. **Flexbox** — `justify-content` vs `align-items`, centering
3. **Grid** vs Flexbox ka difference
4. **`position`** ki 5 values
5. **Responsive** — mobile-first + media query + `rem` vs `px`
6. **Semantic HTML** + 3 fayde
7. **Git** — daily commands + branch + **merge conflict resolve**
8. **merge vs rebase** + **reset vs revert**

➡️ Next: **[06-machine-round.md](06-machine-round.md)**
