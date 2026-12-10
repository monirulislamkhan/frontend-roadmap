# Senior Frontend Developer Roadmap

> My personal 15-month roadmap: Senior UI Developer → Senior Frontend Developer.

_Started: July 2026 | Last updated: 10 December 2026 | Commitment: 25–30 minutes on most days_

> **A note on the month numbers:** "Month 1", "Month 2" and so on are roadmap months, not calendar months. They move when a topic takes longer than planned, and some of them have. The milestone tests are the real measure here, not the calendar.

---

## PROGRESS SO FAR

**Currently in: Phase 1 → Month 3, six of its seven topics done. Month 1 and Month 2 are both complete — thirteen topics in all.**

Done so far:

- Repo created, VS Code and Git ready (Phase 0)
- **Portfolio site is live** — `monirulislamkhan.github.io`, hand-written HTML + Tailwind, no JS framework
- `properties.js` created — 18 property objects with deliberate traps (`price: 0`, `price: null`, a missing `price` key, `agent: null`, empty `photos`). Every Month 1 practice task runs on this one file.
- **Week 1 warm-up: complete (09 Aug)** — type coercion, `==` vs `===`, truthy/falsy, short-circuit, `??`, loops, string methods, number methods, and the full `priceLabel` task with Cr/L formatting
- **Item 2 — variables and reference: complete (12 Aug)** — reference vs copy, what `const` actually protects, shallow copy, the spread update pattern, template literals, `typeof`
- **Item 3 — arrays: complete (13 Aug)** — `map`, `filter`, `find`, `reduce`, `sort`, `some`, `every`, `slice`, and all four practice tasks
- **Item 4 — objects: complete (26 Aug)** — destructuring with rename and defaults, nested destructuring and where it crashes, `Object.entries`, computed keys, rest
- **Item 5 — functions: complete (26 Aug)** — arrow syntax and the `({ })` trap, callbacks, `fn` vs `fn()`, `this`, and my own `myFilter` written from scratch
- **Item 6 — the DOM: complete (03 Sep)** — a working property listing page: search, city filters, dark mode, and card selection through event delegation
- **Month 2 — async JavaScript: complete (16–17 Sep)** — the event loop, Promises, `async/await`, `fetch` (GET and POST, query params, CORS), JSON, and closures. Written by hand along the way: a `wait(ms)` Promise wrapper, a fetch page with real loading and error states, and a counter that shows where a closure keeps its value.
- **Month 3 — six of seven topics complete (02 Oct – 10 Dec)** — ES6 modules, tricky array and object patterns, localStorage with auth basics, dates and timers, debounce, and error handling with try/catch. The Month 1 project now runs as three ES modules, the theme choice survives a refresh, and the search box is debounced. Regex for form validation is the one topic left before the Month 3 project and the Phase 1 milestone test.

The listing page is most of the Month 1 project already. Price and BHK filters are the two pieces left.

Two real bugs found and fixed in office React code along the way:

- A stray `0` rendering from `length && <Component />` — `&&` returns the value, not a boolean, and React prints numbers
- A `filter(item => item && item.id)` that silently dropped a valid listing with `id: 0`

Some rules that came out of the practice and now apply everywhere:

- Whether `0` is valid depends on the field, not on the code — a `price` of 0 is bad data, a `bhk` of 0 is a plot
- Write a decision once, in one place. The same condition written twice will drift apart.
- Clean bad data at the start of a chain, then the rest of the code needs no guards. An unnecessary guard makes code look unsure of itself.
- Never put a dot straight after `find()` — `?.` first, then `??`
- Give a function only what its job needs. `priceLabel(price)` works everywhere; `priceLabel(property)` only worked in one place.
- Anything the screen depends on belongs in a variable, not in the DOM. Two filters that each started from the full list kept erasing each other.
- `map` builds a new array. If nothing uses what comes back, the honest method is `forEach`.
- A `<select multiple>` read with `.value` hands back only the first selected option. No error, no warning — the rest of the answer just disappears.
- Check the right thing, not the nearby thing: `if (!response)` can never be true because an object is truthy — the real check is `if (!response.ok)`.
- `console.log` takes commas; `new Error()` takes one argument. A comma there drops everything after it, silently.
- A dot reads the name you typed; brackets read the value of what you typed. Most of my object-key bugs are this one sentence, forgotten.
- Correct output does not mean correct code. A dead comparator on an already-sorted list looks exactly like a working one.
- A check that can never be false is not a check. `if (!response)`, `if ("dark")` — read every guard and ask which case makes it true.
- Code written is not proof. Code run, with the output in front of me, is.

Still open in Phase 0: the Learning Log and the fixed calendar slots. Both are honest gaps, not finished work.

---

## GOLDEN RULES — 5 rules to stay on track

**Rule 1: The order is fixed.** JS → TypeScript → React → Next.js → Senior skills. Do not jump straight to React — that was the old mistake. React stayed weak because the JS under it was weak.

**Rule 2: One thing at a time.** A new tutorial, framework, or course will show up. Ignore it. Only the current phase matters. Shiny new things are the biggest enemy of this plan.

**Rule 3: Watching a video is not learning.** Spend at least 70% of the time writing code, 30% watching or reading. If you did not build it, you did not learn it.

**Rule 4: AI is a teacher, not a ghost-writer.** While learning, do not let AI write the code. Ask it to explain, review your code, or point out what is wrong. Then fix it yourself. (Using AI for speed at the office is a different thing — that is fine.)

**Rule 5: The 30-minute rule.** Stuck on a problem for more than 30 minutes? Ask AI or Google for a hint — not the full solution. Then finish it yourself. One extra rule from learning science: after AI explains something, close the chat and explain it back in your own words. If you cannot, you have not learned it yet.

**How a topic gets its tick:** a topic is done when its practice task runs AND you can explain it out loud in your own words. Not when the video ends.

---

## PHASE 0: Setup (Week 0 — this week)

**To do:**

- [x] Create the GitHub repo: `frontend-roadmap` — this roadmap lives here, and every week's practice code gets pushed here too ✅ _(12 July 2026)_
- [x] Get VS Code + Git ready ✅ _(already my daily tools)_
- [ ] Start a "Learning Log" in a notebook or notes app (kept private, not in this repo). After every session, write 2 lines in your own words: what I learned today, what I did not understand. Writing it in your own words is the test — copying a definition does not count.
- [ ] Block 3–4 fixed slots in the calendar every week (for example: Mon/Wed/Fri, 1.5 hours at night + Sunday, 2 hours)

**Why:** Without fixed time slots, "I will do it tomorrow" takes over. A calendar block is a commitment.

---

## PHASE 1: JavaScript Foundation (Months 1–3) ⭐ THE MOST IMPORTANT PHASE

**Why this comes first:** React has stayed weak because the JavaScript under it is weak. Foundation first, building later.

**How to practice in this phase:** every practice task below uses property data, because real estate is my domain. Make one file, `properties.js`, with 15–20 property objects (name, city, price, bhk, type) and reuse it everywhere.

### Month 1 — Core JavaScript

- [x] **Week 1 warm-up: values, operators, conditions, loops** ✅ _(completed 09 Aug 2026)_
  - ✅ Operators: `+ - * / %`, `+=`, `++` — and the string trap: `"5" + 1` is `"51"`, `"5" - 1` is `4`
    - The rule that made it click: `+` leans towards strings, every other maths operator leans towards numbers
    - Convert first, then do the maths: `Number(value) + 5`, never `Number(value + 5)`
  - ✅ `===` vs `==`: always triple. Learn WHY double is dangerous (it converts types silently)
    - `==` turns different types into numbers and then compares. One exception: `null` and `undefined` match each other and nothing else
    - So `value == null` is the one honest use of `==` — it asks "is this missing?" and lets `0` and `""` through
  - ✅ Truthy / falsy: the 6 falsy values (`false, 0, "", null, undefined, NaN`) — this decides how `if (value)` behaves
    - `[]` and `{}` are truthy, which is why `if (results)` never shows "no results"
    - `if (price)` asks "is this truthy?"; `if (price == null)` asks "is this missing?" — on a `0` price those two disagree
  - ✅ `if / else if / else`, ternary `condition ? a : b`, and short-circuit tricks: `value || "default"`, `value && doThing()`
    - Both operators return a value, not `true`/`false`. `||` gives the first truthy one, `&&` stops at the first falsy one
    - That stopping is the safety: `agent && agent.phone` never reaches `.phone` when agent is null
    - The React trap that follows from this: `photos.length && <Gallery />` prints a bare `0`. Use `photos.length > 0 &&`
  - [x] `??` (nullish coalescing): like `||` but only for `null/undefined` — `0 || "x"` vs `0 ?? "x"` give different answers
  - [x] Loops: `for`, `for...of` (arrays), `for...in` (object keys — and why it is rarely what you want), `while`, `break`, `continue`
  - [x] String methods you will use weekly: `includes`, `startsWith`, `toLowerCase`, `trim`, `split`, `slice`, `replace`
  - [x] Number bits: `toFixed(2)` for prices, `parseInt` / `Number()`, `Math.round / min / max`, and what `NaN` is (check with `Number.isNaN`)
  - _Practice: write `priceLabel(price)` that returns "₹75.50 L" style strings, and a loop that prints only properties above a price using `continue`._
    - ✅ Done: the final `priceLabel(property)` handles a missing price, a real `0`, and Cr/L formatting with the unit decided in one place — verified against all 18 properties. The `continue` loop task also runs.

- [x] **Variables, data types, `let/const`, template literals** ✅ _(completed 12 Aug 2026)_
  - `const` by default; `let` only when the value will change; never `var` (learn _why_: function scope vs block scope)
  - Scope: block `{}` scope vs function scope — and hoisting in one line: declarations move up, values do not
  - ✅ The basic types: string, number, boolean, `null`, `undefined` — and checking them with `typeof` (plus the famous bug: `typeof null === "object"`)
    - `typeof [] === "object"` too — an array _is_ an object underneath, with number keys and an automatic `length`. So the reference-copy rule applies to arrays as well, and spread works on both: `{...obj}` and `[...arr]`.
    - Which check to use: `typeof` for primitives, `Array.isArray()` for arrays, `== null` for "is it missing"
  - ✅ Arrays and objects are copied _by reference_, not by value — this one causes real bugs, slow down here
  - ✅ Shallow copy vs deep copy: spread `{...obj}` copies one level only; nested objects inside are still shared (`structuredClone` for a true deep copy)
  - ✅ Template literals: `` `${price}` `` instead of string + string; also multi-line strings and expressions inside `${}`
    - Anything can go inside `${}` — a variable, maths, a ternary, even a function call
    - Keep a whole decision inside one `${}`, or a stray `0` leaks out beside it
  - _Practice: write a function that takes a property object and returns a card string like "3 BHK in Noida — ₹75 L". Change one value, run again. Then copy a property with spread, change the copy's nested field, and check the original — see the shallow-copy surprise yourself._
    - ✅ Done. The card line asks `bhk > 0 ? bhk + " BHK" : type`, so plots, shops, offices and warehouses all handle themselves instead of being listed one by one. `applyDiscount` returns a new object and leaves the original untouched.

- [x] **Arrays, deeply: `map`, `filter`, `reduce`, `find`, `some`, `every`, `sort`** ✅ _(completed 13 Aug 2026)_
  - `map` = transform every item into something new (property objects → price strings)
  - `filter` = keep only the items that pass a test (only Noida, only under ₹50 L)
  - `reduce` = turn a whole array into one value (total value, average price, count per city) — learn the shape: `(accumulator, item) => ...`, plus the starting value
  - `find` = the first match (or `undefined` — handle that); `findIndex` when you need the position
  - `some` / `every` = "at least one?" / "all of them?"
  - `sort` with a compare function `(a, b) => a.price - b.price` — and the classic trap: `sort()` without one sorts numbers as strings. Also: `sort` CHANGES the original array — copy first (`[...arr].sort(...)`)
  - `includes`, `indexOf`, `slice` (copy a part) vs `splice` (cut the original — avoid), `concat`, `reverse`, `join`
  - Chaining: `properties.filter(...).map(...)` — read it left to right like a sentence
  - _Practice: from your properties array, get (1) the cheapest property, (2) the average price, (3) only 2 BHK in one city, sorted low to high, (4) total value of all listings. No loops allowed — only these methods._
    - ✅ All four done. Cheapest is a full object, so the chain ends in `[0]` rather than `slice(0, 1)`. Average filters the priceless listings out first and divides by that count, not by 18.
    - What `sort` taught me: `7500000 - null` becomes `7500000 - 0`, so a listing with no price looks like the cheapest one on the page. And `- undefined` gives `NaN`, which makes the order unreliable. Filtering those out beats patching them with `?? 0`.
    - `arr.length > 0`, never `if (arr)` — an empty array is truthy, so `every(p => p.photos)` says yes even when four listings have no photos at all.

- [x] **Objects: destructuring, spread `...`, optional chaining `?.`** ✅ _(completed 26 Aug 2026)_
  - Destructuring: `const { price, city } = property;` — also with rename (`price: cost`) and default values (`agent = "N/A"`)
  - Array destructuring too: `const [first, second] = properties;`
  - Nested destructuring for objects inside objects
  - Spread to copy and update _without_ changing the original: `{ ...property, price: newPrice }` — this exact pattern IS React state updates later
  - Rest in functions and objects: `const { name, ...others } = property;`
  - Optional chaining: `property?.agent?.phone` — no crash when something is missing; pair with `??` for a default
  - `Object.keys`, `Object.values`, `Object.entries` — turning objects into arrays so the array methods work on them
  - Computed keys: `{ [cityName]: count }` — needed later for grouping and React forms
  - _Practice: write `applyDiscount(property, percent)` that returns a NEW object with the reduced price — the original must stay untouched. Prove it by logging both._
    - ✅ Done, after three wrong attempts that were each worth having: `{ ...property, discount }` quietly added a new key instead of changing the price, and `{ ...property.price }` spread a number.
    - Nested destructuring crashes on `agent: null`, and a `= {}` default does not save it, because defaults only fire on `undefined`. Two steps and `agent?.phone ?? "Not available"` is the safe way.
    - `Object.entries(...).map(([key, value]) => ...)` needs the square brackets. Without them the second parameter is `map`'s index, and the output silently becomes `"city,Noida : 0"`.
    - Computed keys are the React form pattern: `{ ...form, [name]: value }` — one handler for every input.

- [x] **Functions: arrow functions, callbacks, how `this` behaves** ✅ _(completed 26 Aug 2026)_
  - Function declaration vs function expression vs arrow — and which are hoisted
  - Arrow syntax: one line with implicit return vs a block with `return`; returning an object needs `()` around it: `() => ({ ok: true })`
  - Default parameters: `function search(city = "Noida")`
  - Callbacks: a function passed into another function — you already use them in `map`/`filter`; now write one of your own
  - Passing a function vs calling it: `onClick(handle)` vs `onClick(handle())` — the second one runs immediately, a very common bug
  - `this`: how it differs in a normal function vs an arrow function, and why click handlers get confusing
  - _Practice: write your own `myFilter(array, testFn)` that works like the real `filter`. If you can build it, you understand callbacks._
    - ✅ Done: a `for...of` loop, `if (testFn(item))`, `result.push(item)`. Nobody uses this instead of `filter` — the point is that the loop inside `filter` stops being a mystery.
    - Why `{` after an arrow is always a body and never an object, so returning one needs `({ })`. A body with no `return` gives `undefined` eighteen times.
    - A callback has to _return_ its answer. Wrapping it in `console.log` prints the right thing and hands back nothing.
    - Parameters are positional, and JavaScript never checks what you passed. Swapping `(array, testFn)` fails at runtime with a confusing error — which is the argument for TypeScript in Phase 2.

- [x] **DOM work: querySelector, events, classList** ✅ _(completed 03 Sep 2026)_
  - `querySelector` / `querySelectorAll` — and the difference in what they return (one element vs a NodeList)
  - `addEventListener` for `click`, `input`, `submit` — and the `event` object (`event.target`, `event.preventDefault()`)
  - `input` vs `change` events — which one fires while typing
  - `classList.add / remove / toggle / contains` — you already know the CSS side; this is the JS side of it
  - Reading and writing: `textContent` (safe) vs `innerHTML` (renders HTML — know the risk), `value` for inputs, `dataset` for `data-*` attributes
  - Creating elements: `createElement` + `append`, or building card HTML with template literals
  - Event delegation: one listener on the parent instead of twenty on the children — check `event.target.closest(".card")`
  - _Practice: render your property array as cards on a page. Add one button that toggles a "dark" class on the body. You know the CSS; now drive it from JS._
    - ✅ Done, and then some: search, city filter buttons with an active state, dark mode, and card selection.
    - I wrote the naive version of the click handler first — one listener per card — and it worked until the first search. `innerHTML` replaces every card, and listeners die with the elements they were attached to. One listener on the parent plus `closest(".card")` survives every re-render.
    - A NodeList is not an array. Neither is `select.selectedOptions`, nor `input.files`. All three need `[...spread]` before `map`.
    - `dataset` values are always strings, so a filter button reads `data-city`, never its own text. Text is for people; data attributes are for code.
    - Styles stay in the stylesheet. JavaScript only adds and removes class names.

**Month 1 project:** _Filterable Property Listing_ (pure JS, no framework) — **mostly built**
— One page with 15–20 properties as an array of objects. Filter buttons (price, location, BHK). A search box. All in plain JS.
— Real estate is my own domain, so this project will also be useful in interviews.
— Done: the 18 properties, the search box, the location filter, and both of them working together. Left: the price and BHK filters, which are the same pattern again.
— The bug worth recording: search and the city filter each started from the full list, so whichever ran last wiped the other one out while the button still looked selected. The fix was to keep the current city and the current search in two variables and let one function rebuild the list from them. That is the idea behind `useState` — written by hand, months before meeting it in React.

### Month 2 — Async JavaScript (critical for React)

- [x] **How JS waits: the event loop, in simple words** ✅ _(completed 16 Sep 2026)_
  - JS runs one line at a time (single thread) — so slow things (network, timers) must not block the page
  - `setTimeout(fn, 0)` still runs AFTER all current code finishes — try it, see it, remember it
  - The picture to hold: call stack → browser does the waiting → callback queue → event loop puts it back
  - You do not need the deep theory — you need the one-line answer: "async code runs later, after the current code finishes"
  - _Practice: predict the print order of three logs (one sync, one in setTimeout 0, one in a Promise), then run it and check._
    - ✅ My first explanation was wrong, and testing it is what fixed it. I thought the timer itself was slow. So I put a one-second blocking loop between the logs: if the timer were slow, the callback would still have won. It did not. The timer finished on time and the callback waited for the call stack to empty.
    - That blocking loop was its own lesson — the page froze completely for a second. That is what "blocking" actually means.
    - Promises jump the queue. A resolved Promise always runs before `setTimeout(fn, 0)`, because the event loop empties the microtask queue before it touches the timer queue.
    - The answer I can now give out loud: the timer is handed to the browser, the callback waits in a queue, and the event loop moves it onto the stack only when the stack is empty.

- [x] **Promises: what they are, why they exist, `.then/.catch`** ✅ _(completed 16 Sep 2026)_
  - A Promise = an object that represents a value that will arrive _later_
  - Three states: pending → fulfilled or rejected — learn to say this in your own words
  - `.then()` for success, `.catch()` for failure, `.finally()` for "always run" (hide the spinner here)
  - Chaining multiple `.then()`s — each one receives what the previous one returned
  - Why they exist: what "callback hell" looked like before them
  - `Promise.all([...])` = wait for all together; if one fails, all fails (`Promise.allSettled` when you want results anyway — read-level only)
  - _Practice: wrap `setTimeout` in a Promise — a `wait(ms)` function you can call as `wait(2000).then(...)`._
    - ✅ `wait(ms)` written by hand. The mistake worth keeping: the first version built the Promise and then used it inside itself instead of returning it. Without `return`, `wait(2000)` hands back `undefined` and there is nothing for `.then` to attach to.
    - `p.then(...)` and `p.catch(...)` written as two separate statements are two separate chains. The rejection reaches the second one and the first one still reports an unhandled rejection. Joined into one chain, the warning goes away. I ran both versions to see it.
    - A `.then` that returns nothing passes `undefined` to the next one — easy to see once, hard to forget after.
    - A Promise settles once. A `reject` written after a `resolve` is a dead line that does nothing at all.
    - `.finally` is where a spinner gets hidden, because hiding it in both `.then` and `.catch` means writing the same decision twice, and missing it in one branch leaves the spinner running forever.

- [x] **`async/await` — practice this until you can write it with your eyes closed** ✅ _(completed 16 Sep 2026)_
  - `async` in front of a function means it returns a Promise; `await` pauses until the Promise settles
  - `await` only works inside an `async` function (or top-level in modules)
  - Errors are handled with `try/catch` — this is the pattern you will write hundreds of times in React
  - Sequential vs parallel: two `await`s one after another vs `Promise.all([...])` — and when each is right
  - The forgotten-await bug: calling an async function without `await` gives you a Promise, not the value — learn to spot `[object Promise]` in output
  - _Practice: rewrite your `.then()` chains from the Promises topic using `async/await`. Same result, cleaner code._
    - ✅ `await` does two things, and the second one took me two attempts to state: it pauses, and it hands back the value instead of the Promise. `const p = wait(2000)` gives a Promise; `const v = await wait(2000)` gives the string inside it.
    - Measured with `console.time`: two `await`s one after another took 4005ms, and the same two calls inside `Promise.all` took 2009ms. `Promise.all` did not speed anything up — it removed the pause that was making the second call wait its turn.
    - So the choice is about dependency, not speed: if the second call needs the first one's answer, they must be sequential. If they are independent, `Promise.all`.
    - `try/catch/finally` is `.then/.catch/.finally` written the other way round — same three jobs.
    - `async` and `await` look alike but do opposite things: one wraps a value into a Promise on the way out, the other unwraps one on the way in.

- [x] **`fetch` API: GET, POST, error handling, loading states** ✅ _(completed 17 Sep 2026)_
  - Basic GET: `fetch(url)` → check `response.ok` → `response.json()`
  - The trap: fetch does NOT reject on a 404 — you must check `response.ok` yourself; it only rejects when the network itself fails
  - `response.status` codes you must recognize: 200, 201, 400, 401, 404, 500
  - POST: method, headers (`Content-Type: application/json`), `body: JSON.stringify(data)`
  - Query params in the URL: `?city=Noida&max=50` — build them with template literals or `URLSearchParams`
  - CORS, at understanding level: the browser blocks a cross-site response unless the server sends a header allowing it. Front-end code cannot fix this — knowing that saves a wasted day.
  - Sending a token: `Authorization: Bearer <token>` as a request header, and the difference between 401 (not signed in) and 403 (signed in, not allowed). Where to keep the token comes with localStorage in Month 3.
  - The loading-state pattern: set a `loading` flag before, clear it after, show an error message on failure — this exact pattern is half of React data work
  - _Practice: fetch users from jsonplaceholder.typicode.com and render them as cards, with a "Loading..." message while waiting and an error message if the URL is wrong (break it on purpose to test)._
    - ✅ Done for GET, on a real page with a button. Breaking the URL on purpose is what taught the most: the console showed a red `404 (Not Found)` line, but that is the browser reporting a request, not JavaScript throwing. My `catch` never ran and the code walked straight on to `response.json()`. Checking `response.ok` and throwing myself is what actually stops it.
    - Two `await`s are needed because two things arrive at different times — the headers first, the body second.
    - Loading, success and error all write to the same element, and `innerHTML` replaces rather than adds, so a separate `hideLoading()` had nothing left to do. `finally` is for the things `innerHTML` cannot undo, like re-enabling a button.
    - A function can both draw the screen and return its data. Once `run()` returned the array, a second function could use it — which is exactly what `setData` does inside a React component.
    - POST needs a second argument — `method`, `headers`, and `body: JSON.stringify(data)`. The body must be a string, which is why JSON comes before this topic.
    - A successful POST returns **201, not 200**. 201 means "created". So `response.ok` is the right check, because it covers the whole 200–299 range; testing `status === 200` would make every successful POST look like a failure.
    - The server sent my object straight back with an `id` it generated. That id is the thing a real app shows the user as an enquiry number.
    - Query params: `new URLSearchParams({ userId: 1, _limit: 5 })` builds `?userId=1&_limit=5` and escapes spaces, which a hand-built template string does not.
    - A 404 comes from a wrong **path**, not a wrong query value. I put junk on the end of a param and the server quietly ignored it and answered 200.
    - Which leads to the rule that matters: an API accepts bad input silently. A misspelled field name went through without a word. **Validation is my job, not the server's** — which is exactly the Month 3 form topic.
    - `new Error()` takes only ONE argument. Writing `new Error("failed: ", status)` drops the status without warning; it needs `+` or a template literal. `console.log` accepts commas, `new Error` does not.
    - `if (!response)` is always false, because a response object is truthy. The check has to be `if (!response.ok)`. This one hid inside working code until a URL was broken on purpose.
    - **CORS, seen for real:** fetching `google.com` from a local page was blocked with "No 'Access-Control-Allow-Origin' header is present". The console showed `net::ERR_FAILED 200 (OK)` — the server answered fine; the browser refused to hand the answer to my JavaScript.
    - The tell: a server error gives a number (`404`). A CORS block gives a vague `Failed to fetch` with no status at all. No amount of editing the fetch call fixes it — the header comes from the server, so the fix is server-side or a proxy.

- [x] **JSON: parse, stringify** ✅ _(completed 16 Sep 2026)_
  - `JSON.stringify` (object → string) and `JSON.parse` (string → object)
  - Where you need them: APIs and localStorage — both only speak strings
  - What JSON cannot hold: functions, `undefined`, Dates become strings — know this before it bites
  - What breaks: parsing invalid JSON throws an error, so parse inside `try/catch`
  - _Practice: stringify a property object, look at the string, parse it back, confirm it is a real object again._
    - ✅ Done. A stringified object is text, so `text.name` returns `undefined` — no error, just a quiet wrong answer that breaks somewhere else later. Same family as `[object Promise]` and `[object Object]`: the wrapper instead of the contents.
    - Functions and `undefined` are dropped silently, while `null` and empty arrays survive. JSON does not ask whether a value is truthy — it asks whether the value can be written down. `{ price: null }` and `{ price: undefined }` reach a server as two different messages.
    - A Date becomes a string and does not come back as a Date. Calling a Date method on it afterwards throws.
    - `JSON.parse` on invalid text throws a real error, and the error even names the position of the bad character. It belongs inside `try/catch`, because the text always comes from somewhere I do not control.

- [x] **Closures — an interview favourite** ✅ _(completed 16 Sep 2026; the `var` loop trap done 05 Dec 2026)_
  - A function remembers the variables of the place where it was _created_, even after that place is gone
  - The classic example: a counter function that keeps its own private count
  - Where you already use them without knowing: every event handler that reads an outer variable
  - The loop trap: `var` in a loop with setTimeout prints the same number — `let` fixes it; explain why
  - _Practice: write `makeCounter()` that returns a function; each call returns 1, 2, 3... Then explain out loud WHERE the count lives. That explanation is the interview answer._
    - ✅ `makeCounter()` returns 1, 2, 3. The test that made it click was calling it twice: two counters, two separate counts, no interference.
    - Where the count lives: the outer function created it, but it does not die when that function finishes, because the returned function is still using it.
    - The direction only goes one way — the inner function can see outwards, nothing can see inwards. That is what makes the count private: no code outside can reach in and set it to 100.
    - I had been writing closures for weeks without the name. Every click handler in the Month 1 project reads a variable declared outside it, long after that line finished running. React's `useState` is built on the same idea.
    - The `var` loop trap, run at last: three `setTimeout`s inside a `var` loop all printed `4`, not `1 2 3`. My guess was `3 3 3`, which was wrong in an interesting way — the number they share is the one that failed the loop condition, so it is always one past the end. `var` is function-scoped, so all three callbacks read the same `i`; `let` creates a fresh one per round and prints `1 2 3`.

**Month 2 project:** _Live Data Dashboard_ — **about two-thirds built**
— Fetch data from a free public API (weather, currency, anything) and display it. Handle everything: loading spinner, error message, retry button. This exact pattern comes up in React every single day.
— Done: the fetch itself, the loading message, the `response.ok` check, and a readable error on the page rather than only in the console.
— Left: the retry button, and switching the demo API for something with more interesting data.

### Month 3 — Polish + Modules

- [x] **ES6 modules: `import/export`** ✅ _(completed 02 Oct 2026)_
  - Named exports (`export const x`) vs default export (`export default`) — and how each is imported (`{ x }` vs any name)
  - One file, one job: `data.js`, `filters.js`, `render.js` instead of one giant file
  - In the browser: `<script type="module">` — and note: modules are deferred by default
  - Circular imports: what the warning means (A imports B imports A) — avoid by moving shared stuff to a third file
  - _Practice: split your Month 1 project into 3 module files. It should work exactly the same after the split._
    - ✅ Done. The listing project is now `properties.js` (the data and `priceLabel`), `ui.js` (`renderCards`, `applyFilters`) and `app.js` (the elements, the state and the listeners). `ui.js` takes both the data and the target element as parameters, so it knows nothing about the page it is drawing on.
    - The lesson that cost two rounds of `priceLabel is not defined`: an import only works inside the file it is written in. Importing something in `app.js` does not make it available to `ui.js`.
    - Linking happens before anything runs. A single misspelled import name stops the whole module graph, and the position of the `import` line makes no difference — an imported file runs first either way.
    - `export { cities as cityList }` looks like an object but is not one. Writing `as` inside a real object literal is a SyntaxError, which is the proof.



- [x] **Tricky array/object patterns: flattening nested data, grouping** ✅ _(completed 03 Nov 2026)_
  - `flat()` and `flatMap()` for arrays inside arrays
  - Grouping with `reduce`: properties → `{ Noida: [...], Gurgaon: [...] }`
  - Removing duplicates with `Set`: `[...new Set(array)]`
  - `Map` (the data structure) at read level: like an object but any key type and keeps order
  - Sorting an array of objects by a key (price, name) — ascending and descending; strings with `localeCompare`
  - _Practice: from your properties array, build a "count per city" object and a unique list of cities. Both with reduce/Set, no loops._
    - ✅ Both done, and this topic took the longest of the three months so far. The counting line itself is small — `obj[key] = (obj[key] ?? 0) + 1` — but every piece of it had to be built separately before it made sense.
    - A dot reads the name you typed; brackets read the value of what you typed. `obj.city` looks for a key literally called "city" and quietly returns `undefined` when there isn't one. No error, which is exactly why it is dangerous.
    - The brackets around `(obj[key] ?? 0)` are not decoration. `+` binds tighter than `??`, so without them the line means `obj[key] ?? (0 + 1)` and every count comes out as 1. My formatter kept deleting brackets I had put in the wrong place — that deletion was the clue, because a formatter only removes brackets that change nothing.
    - `reduce` finally clicked by filling in a round-by-round table and then checking it against a real breakpoint in DevTools. The rule in one line: whatever you return becomes the next round's accumulator, and the starting value is used exactly once.
    - Breakpoints replaced `console.log` guessing. Sources tab, click the line number, reload, read `acc` and the current item in the Scope panel, press F8 for the next round.
    - `new Set(array)` removes duplicates, uses `.size` rather than `.length`, and is not an array — `.sort()` on it fails outright. `[...new Set(list.map(...))]` is how filter buttons get built from the data itself.
    - The most dangerous bug of the three months: `.sort((a, b) => a - b)` on strings gave the right answer. Subtracting two strings is `NaN`, `sort` leaves the order alone, and the list happened to be alphabetical already. Correct output, broken code.
    - So: numbers need `(a, b) => a - b`, plain lowercase strings are fine with `.sort()`, and anything with mixed case or accents wants `localeCompare`. Also `[10, 9, 100, 1].sort()` gives `[1, 10, 100, 9]`, because the default sort compares them as text.
    - `sort` changes the original array and returns that same array, so `[...arr].sort()` is the safe form — which matters later in React.
    - `flat()` opens one level only; `flat(2)` and `flat(Infinity)` go deeper, and `flatMap` is `map` followed by `flat(1)`.
    - The rule that decides the method: a list turning into another list is `map`; a list turning into one thing is `reduce`. Building a list with `reduce` and spread works but copies the whole array every round.
    - `push` changes the original array and hands back the new **length**, not the array. Spread builds a new one. React needs the new one, because it compares references.



- [x] **localStorage basics** ✅ _(completed 23 Nov 2026)_
  - `setItem`, `getItem`, `removeItem`, `clear` — and the rule: it only stores strings
  - So: `JSON.stringify` on the way in, `JSON.parse` on the way out
  - `getItem` on a missing key returns `null` — handle it with a default
  - Where an auth token would live, and what that costs: anything in localStorage is readable by any script running on the page
  - Write two small helpers, `save(key, data)` and `load(key, fallback)`, and reuse them everywhere
  - _Practice: add a "favourite" button to your property cards; favourites must survive a page refresh._
    - ✅ Done with the dark-mode choice rather than favourites — same save, read and default pattern, on something the page already had. Three tests passed: dark survives a reload, light survives a reload, and with the key deleted the page falls back to the system setting. The favourites button itself is still open.
    - Storage only speaks strings. Putting an object in directly saves the text `[object Object]` and the data is gone, with no error anywhere.
    - A missing key returns `null`, and `JSON.parse(null)` returns `null` without complaining. Bad text, on the other hand, throws — which is why the read belongs in `try/catch`. The text in storage can be written by old code, by another library, or by hand in DevTools.
    - Two checks I wrote that could never be false: `if ("dark")` and `if (savedTheme)`. Both are always truthy, so the condition was decoration. The real one is `savedTheme === "dark"`.
    - `sessionStorage` has the same API and lives for one tab. Opening a second tab and finding it empty is the whole explanation.
    - Tokens go in a request header: `Authorization: "Bearer " + token`. Writing `header:` instead of `headers:` sends nothing at all, and the 401 that comes back looks completely genuine.
    - 401 means the server does not know who you are — send the user to log in and clear the token. 403 means it knows and still says no — show a message, do not log anyone out.
    - Anything in localStorage can be read by any script on the page. An `httpOnly` cookie cannot be read by JavaScript at all, which is the trade-off worth being able to state out loud.



- [x] **Dates and timers — small but daily** ✅ _(completed 05 Dec 2026)_
  - `new Date()`, `getFullYear/Month/Date`, and the month-starts-at-0 trap
  - Formatting: `toLocaleDateString("en-IN")` — good enough; no date library while learning
  - `Date.now()` for timestamps; `setInterval` + `clearInterval` (and why you must clear)
  - _Practice: show "posted X days ago" on each property card from a `postedOn` date field._
    - ✅ The topic is done; the practice I actually ran was a working countdown rather than the "days ago" label, which is still open on the listing page.
    - The month really does start at zero: `new Date(2026, 1, 15)` is 15 February. Only the month. The string form, `new Date("2026-12-25")`, avoids the whole question.
    - `toLocaleDateString("en-IN", { day: "2-digit", month: "short", year: "numeric" })` is enough formatting for anything I build right now. The locale tag is language in lowercase, country in capitals.
    - The rule worth keeping: store ISO, display local. `toISOString()` converts to UTC, and from IST that can move the date back by a day.
    - `setInterval` is already the loop. Wrapping it in a `for` loop creates several timers that never stop — I wrote that version first and it would have left five of them running.
    - A timer returns a number, and that number is the only way to stop it later. The counter has to live outside the callback, or it resets on every tick.
    - An arrow function written on one line has no braces, so a second statement cannot go in it. That, not the timer, was what actually blocked the countdown.



- [x] **Debounce — for the search box** ✅ _(completed 07 Dec 2026)_
  - The problem: `input` fires on every keystroke; you do not want to filter/fetch 20 times per second
  - The pattern: wait until the user stops typing for 300ms, then run — built with `setTimeout` + `clearTimeout` (a closure in action!)
  - Write `debounce(fn, delay)` yourself once; understand it, then reuse it
  - _Practice: add debounce to your Month 1 search box and log how many times filtering runs before vs after._
    - ✅ Done on the real search box, and the counts are the proof: typing "noida" fires the listener 5 times and now runs the filter once.
    - The order matters and I had it backwards at first. Cancel the previous timer, then start a new one. Starting first and cancelling after cancels the one you just made.
    - The timer id has to live outside the listener. Declared inside, every keystroke gets its own id and there is nothing left to cancel.
    - Debounce collapses a burst; it does not reduce the total number of events. The listener still runs on every key — only the expensive work waits.
    - An hour went into a log that would not appear, and the three causes are worth writing down: the file had not actually been saved, then the browser was serving cached JavaScript until a hard reload, and then the log had been moved into the listener instead of the filter, so the number it printed proved nothing.



- [x] **Proper error handling with `try/catch`** ✅ _(completed 10 Dec 2026)_
  - `try/catch/finally` — and `throw new Error("message")` for your own errors
  - The `Error` object: `error.message` is what you show; `error.stack` is where it happened
  - Catch errors where you can _do something about them_ (show a message), not everywhere
  - The sin to avoid: an empty `catch {}` that silently eats errors
  - _Practice: in your dashboard project, make sure every failure path shows the user a readable message — never a blank screen, never only a console error._
    - ✅ The topic is done through a small `getSettings()` function run in three states — nothing saved, junk saved, and real data saved. The dashboard pass itself is still open.
    - The damage an error does is not the red line, it is that nothing below it runs. A broken value in the middle of a file kills every line after it.
    - Inside `try`, the lines above the failure do run and the lines below it do not. So a half-finished job is the normal case, which is the argument for keeping `try` small.
    - `catch` catches whatever was thrown, including a plain string — and a string has no `.message`, so the reason silently becomes `undefined`. Always `throw new Error("...")`.
    - `throw` is a stop, not a message. A function dies at that line, and without a `catch` anywhere the whole script stops with it.
    - `finally` runs on all three paths — success, failure, and an early `return` — which is why the spinner and the disabled button belong there and nowhere else.
    - One `catch` handles both kinds of error without caring where they came from: the one I threw myself for missing data, and the one `JSON.parse` threw for junk data.
    - The sin, stated plainly: an empty `catch {}` eats the reason and leaves you with a blank screen and a clean console.



- [ ] **Regex — only enough for validation (do not go deep)**
  - Read level: `/^\d{10}$/` = exactly 10 digits (phone); a simple email pattern
  - `.test(value)` returns true/false — that is 90% of what forms need
  - Rule: copy a well-known validation pattern, understand its parts, move on. Regex mastery is NOT on this roadmap.
  - _Practice: validate a 10-digit phone and a simple email in your Month 3 form project._

**Month 3 project:** _Form + Validation + Storage_ — **not started**
— A property-enquiry form: validation (email, phone), showing errors, saving to localStorage on submit, and rendering the list of saved entries.
— The form from Month 1 is the starting point, and it has two known bugs to fix first: an empty area field becomes `NaN`, and the result message never hides once it has been shown.

### ✋ PHASE 1 MILESTONE TEST (pass this before moving on):

1. Without Google or AI: can you fetch data from an API and render it as cards on a page?
2. Can you explain the difference between `map` and `forEach`, and give one real use of `reduce`?
3. Can you write error handling with `async/await`?
4. Can you explain a closure with your own counter example, out loud?

The test is simple: explain it out loud, then do it, without help. **All four "yes" = start Phase 2. Any "no" = two more weeks. No rushing.**

---

## PHASE 2: TypeScript (Months 3–4)

**Why:** In 2026, TypeScript is the baseline — it is in every Senior Frontend job post. And once JS is strong, TS is easy. It is just JS with types.

- [ ] **Setup + tsconfig, the minimum you need**
  - Install TypeScript, run `tsc file.ts`, see the `.js` output — know that browsers never run TS directly
  - `tsconfig.json`: `"strict": true` from day one (learning with strict off builds bad habits)
  - Red lines in VS Code = the compiler talking to you; hover to read the message before asking anyone
  - _Practice: set up one folder with tsconfig strict, compile one file, run the output._

- [ ] **Basic types: string, number, boolean, arrays, and how to avoid `any`**
  - Annotations: `const price: number = 75` — and _inference_: TS often knows the type by itself, so do not annotate what it already knows
  - Array types: `string[]`, `Property[]`; tuples at read level: `[number, number]`
  - `any` turns TypeScript off — that is why it is banned; `unknown` is the honest version when you really do not know the type
  - `null` and `undefined` in strict mode: TS forces you to handle "maybe missing" — this is the whole point
  - _Practice: take one Phase 1 file, rename it `.ts`, and fix every red line without using `any` once._

- [ ] **Interfaces and type aliases — typing objects**
  - `interface Property { name: string; price: number; }` — the shape of your data, written down
  - Optional properties (`agent?: string`) and `readonly`
  - Extending: `interface Flat extends Property`
  - Interface vs type alias: for objects either works — pick `interface` and stay consistent
  - _Practice: write the `Property` interface for your own property data. Add a wrong field to an object on purpose and read the error TS gives you._

- [ ] **Typing functions: parameters, return types**
  - Parameter types and return types: `function total(list: Property[]): number`
  - `void` for functions that return nothing
  - Typing callbacks: `(p: Property) => boolean` — this is what `filter` expects
  - Typing DOM and events: `HTMLInputElement`, `MouseEvent` — and why `event.target` sometimes needs a type assertion (`as HTMLInputElement`), used sparingly
  - _Practice: type your own `myFilter` from Phase 1, fully. If you can type a callback, you understand both topics._

- [ ] **Union types (`string | number`), optional properties (`?`), narrowing**
  - Unions: a value that can be one of a few things — `status: "sale" | "rent"` (literal unions are everywhere in real code)
  - Narrowing: inside `if (typeof x === "string")`, TS knows which side of the union you are on
  - Narrowing objects: check a field (`if ("bhk" in item)`) or a literal (`if (item.status === "rent")`)
  - _Practice: give Property a `status: "sale" | "rent"` field and write a function that behaves differently for each — with TS forcing you to handle both._

- [ ] **Generics at a BASIC level (not deep, just enough to read them)**
  - `Array<string>` is a generic you already use
  - Read a simple one: `function first<T>(items: T[]): T` — "T is a placeholder for whatever type comes in"
  - Goal at this stage: _read_ generics without fear. Writing complex ones comes later, in React (`useState<Property[]>`)
  - _Practice: write `first<T>` yourself and call it with a string array and a Property array. Watch T change._

- [ ] **Utility types — read level only**
  - `Partial<Property>` (all fields optional — perfect for update functions), `Pick`, `Omit`
  - You will SEE these in every codebase and job test; recognizing them is enough for now
  - _Practice: write `updateProperty(p: Property, changes: Partial<Property>)` using spread. One line of body, big lesson._

**Project:** Nothing new — **convert all three Phase 1 projects to TypeScript.** Converting your own code is the best practice there is. You understand everything while typing it.

### ✋ PHASE 2 MILESTONE TEST:

1. Can you write an interface for an API response?
2. Can you read `tsc` errors and fix them yourself, without asking AI?

**Both "yes" = Phase 3.**

---

## PHASE 3: React — From Weak to Strong (Months 4–8) ⭐ THE LONGEST PHASE

**Why 4 months:** This is the skill that changes the job title. No rushing — depth is the goal.

### Months 4–5 — Hooks, properly

- [ ] **Setup + thinking in React**
  - Create the project with Vite (`npm create vite@latest` — React + TypeScript template); know what each generated file does
  - JSX rules: one parent element (or a fragment `<>...</>`), `className` not `class`, `{}` for JS inside markup
  - A component = a function that returns JSX; props go in as the function's argument
  - `props.children` — the content between a component's tags
  - Install React DevTools in the browser NOW — you will use it every week
  - StrictMode: in development React runs things twice on purpose — know this before it confuses you
  - _Practice: build a static PropertyCard component that takes props and renders one card. No state yet — just props in, JSX out._

- [ ] **`useState` — from simple to complex state**
  - The rule: state changes → React re-renders. That one sentence is half of React.
  - Functional updates: `setCount(prev => prev + 1)` — and _when_ you need this form (when new state depends on old)
  - State updates are not instant: logging state right after `set` shows the OLD value — know why
  - State with objects and arrays: always a NEW object/array (`setList([...list, item])`) — your spread practice from Phase 1 pays off here
  - Removing and updating items: `filter` to remove, `map` to update one — never mutate
  - Lifting state up: when two components need the same data, the state moves to their parent
  - _Practice: a counter, then a favourites list (add/remove properties), then the same list shared between two components via the parent._

- [ ] **`useEffect` — dependency array, cleanup, common mistakes**
  - It runs _after_ render — for things React does not do itself: fetching, timers, listeners
  - The dependency array: `[]` = once, `[city]` = when city changes, missing = every render (almost always a bug)
  - Cleanup: return a function to remove listeners/timers — and _when_ React calls it (before the next run, and on unmount)
  - The infinite-loop mistake: setting state inside an effect that depends on that same state — learn to spot it
  - Race condition at read level: an old fetch answering after a new one — the `ignore` flag pattern in cleanup
  - `AbortController`: cancelling a fetch that is no longer needed — this is where it finally connects to something
  - The bigger rule: if it can be calculated from props/state during render, it does NOT need an effect
  - _Practice: fetch properties inside useEffect with loading/error state. Then break it on purpose (remove the deps array), watch the loop, fix it, and explain why it happened._

- [ ] **`useRef` — the other basic hook**
  - Two jobs: (1) grab a DOM element (`ref={inputRef}` → `inputRef.current.focus()`), (2) store a value that survives re-renders WITHOUT causing them
  - The difference from state in one line: change state → re-render; change ref → nothing re-renders
  - _Practice: auto-focus the search input on page load; store the previous filter value in a ref and log old vs new._

- [ ] **Conditional rendering, lists + keys**
  - `&&` for "show or nothing" (and the `0 &&` trap that prints a 0), ternary for "this or that", early `return` for whole-component cases
  - Rendering lists with `map` — and why every item needs a stable `key`
  - Why `key={index}` is a trap when the list can reorder or filter
  - _Practice: render your property list with proper keys; show "No results" when a filter matches nothing._

- [ ] **Forms in React (controlled components)**
  - Controlled input: `value` from state + `onChange` updating state — the input's truth lives in React
  - Several inputs, one handler, using `name` on each field + computed keys (`{ ...form, [name]: value }`) — your Phase 1 practice again
  - `select`, `checkbox` (`checked`, not `value`), `radio` — each has its own small wiring
  - Submit: `event.preventDefault()`, then validate, then act
  - Showing validation errors from state — your Phase 1 form project, the React way
  - _Practice: rebuild the property-enquiry form as a controlled React form._

- [ ] **Splitting components: when one component should become two**
  - One component, one job — if you cannot name its job in a few words, it is two components
  - Signals to split: JSX getting long, the same block repeated, one part re-rendering for no reason
  - Data flows down through props; events flow up through callback props (`onSelect={...}`)
  - Typing props in TS: an interface per component (`interface CardProps { property: Property; onSelect: (id: number) => void }`)
  - _Practice: take your listing page and split it into List → Card → FilterBar. Pass data down, pass clicks up._

- [ ] **Props vs state — which one, when**
  - Props: given by the parent, read-only. State: the component's own changing data.
  - The one question that decides it: "_who changes this value?_" Parent changes it → prop. This component changes it → state.
  - Deriving instead of duplicating: if it can be _calculated_ from existing props/state, do not store it in state (filtered list = derived, not state)
  - _Practice: in your split components, point at every piece of data and say out loud: prop or state, and why._

**Project:** Rebuild the Phase 1 _Property Listing_ in React + TypeScript. Same features, the React way.

### Month 6 — State Management + Custom Hooks

- [ ] **Context API: global state like theme or user**
  - The problem it solves: passing the same prop through five levels ("prop drilling")
  - `createContext` → `<Provider value={...}>` → `useContext` in any child
  - When context is right (theme, logged-in user, language) and when plain props are still better (almost everything else)
  - The cost: everything under a Provider re-renders when its value changes — this is why context is not a full state manager
  - _Practice: add a dark/light theme to your app with Context — one toggle, every component follows._

- [ ] **Writing custom hooks: build `useFetch` and `useLocalStorage` yourself**
  - A custom hook = a normal function that uses hooks — that is all it is; the name must start with `use`
  - Rules of hooks: only at the top level, only in components/hooks (and _why_ those rules exist — React tracks hooks by call order)
  - Extract `useFetch(url)` returning `{ data, loading, error }` from your repeated fetch code
  - Then `useLocalStorage(key, initial)` — state that survives refresh
  - Typing them: `useFetch<Property[]>(url)` — your first self-written generic, and it will feel natural now
  - _Practice: replace every copy-pasted fetch block in your app with your own useFetch. Feel the difference._

- [ ] **`useMemo` and `useCallback` — when you need them, and when you do NOT**
  - `useMemo` caches a calculated _value_; `useCallback` caches a _function_
  - Why: so children that compare references do not re-render for nothing (`React.memo` on the child is the other half)
  - The honest rule: do NOT sprinkle them everywhere — measure first, memoize second
  - _Practice: memoize one genuinely heavy calculation (filtering + sorting a big list) and confirm in DevTools that it stopped recalculating._

- [ ] **Zustand (or Redux Toolkit) basics — pick whichever shows up more in target job posts**
  - What a store is: state that lives outside the component tree
  - Zustand: `create()` a store, read with a selector, update with actions — small and clean
  - When a store beats Context: many components, frequent updates, less boilerplate
  - _Practice: move the favourites list into a store; add/remove it from any component._

### Month 7 — Data Fetching (the 2026 standard)

- [ ] **TanStack Query (React Query): queries, mutations, caching, loading/error states**
  - `useQuery({ queryKey, queryFn })` — and what the query key really does (it IS the cache address)
  - Loading, error, and refetching handled _for_ you — compare with your hand-written useFetch and see what you no longer write
  - `staleTime` and caching: why the second visit is instant
  - `useMutation` for POST/PUT/DELETE + invalidating queries so lists refresh automatically
  - DevTools: install TanStack Query devtools and watch the cache live
  - _Practice: swap your useFetch for useQuery in the listing app. Then add an enquiry form with useMutation that refreshes the list on success._

- [ ] **Implement pagination or infinite scroll at least once**
  - Page-based first: a page number in the query key, Next/Previous buttons
  - Then "Load more": `useInfiniteQuery` or a simple page counter
  - Optional upgrade: trigger loading with IntersectionObserver instead of a button
  - _Practice: paginate your property list, 6 cards per page._

### Month 8 — Start the FLAGSHIP PROJECT

**Project:** _Real-Estate Web App_ — my proof of skill:

- React + TypeScript + TanStack Query
- Property list, detail page, filters, favourites (localStorage)
- Build order: list → filters → detail page → favourites. One feature fully done before the next.
- This is where the CSS mastery shines — pixel-perfect, responsive, accessible
- Push to GitHub with clean commits

**This project goes on the resume and in the portfolio.**

### ✋ PHASE 3 MILESTONE TEST:

1. When does `useEffect` need a cleanup function? Explain with an example.
2. Can you write a custom hook from scratch, without looking one up?
3. "Why is this component re-rendering?" — can you debug that?
4. Can you explain every line of the flagship project?

**All four "yes" = Phase 4.**

---

## PHASE 4: Next.js Depth (Months 8–11)

**Why:** Frontend in 2026 is server-first. I already have Next.js exposure — now I need understanding. Bonus: my SEO knowledge applies here directly.

- [ ] **App Router: file-based routing, layouts, nested routes**
  - A folder in `app/` = a route; `page.tsx` = the page; `layout.tsx` = the shared frame around it
  - Nested folders = nested routes and nested layouts
  - Dynamic routes: `app/properties/[id]/page.tsx` — the detail-page pattern; read `params` for the id
  - Route groups `(marketing)` at read level: organizing folders without changing URLs
  - `<Link>` for navigation; `useRouter` / `redirect` for code-driven navigation
  - `loading.tsx`, `error.tsx`, `not-found.tsx` — loading/error/404 UI for free
  - _Practice: rebuild your app's routes as folders — list page, detail page with [id], shared layout with the header._

- [ ] **Server Components vs Client Components — which one, when, and WHY**
  - Default = Server Component: renders on the server, ships less JS to the browser
  - `"use client"` only where there is interactivity: state, effects, event handlers
  - The mental model: pages are server; buttons, forms, and toggles are small client islands
  - The boundary rule: a server component can render a client component, and passes it plain (serializable) props
  - _Practice: go through your app and mark every component S or C — then justify each one out loud._

- [ ] **SSR vs SSG vs ISR — explain the difference in one line each**
  - SSG: built once at build time — fastest, for pages that rarely change
  - SSR: built on every request — for truly per-request data
  - ISR: built once, then rebuilt in the background every N seconds — the middle path, perfect for property listings
  - _Practice: say all three lines from memory, then decide: which one for a property detail page, and why? (This is an interview question, word for word.)_

- [ ] **Data fetching in the App Router (fetching on the server)**
  - Server components can be `async` — `await fetch(...)` directly in the component, no useEffect needed
  - Caching controls: `cache: "no-store"` (always fresh) vs `next: { revalidate: 60 }` (ISR)
  - `generateStaticParams` — pre-building the detail pages at build time
  - Route Handlers (`app/api/.../route.ts`) at read level: your own small API endpoints inside Next
  - Where TanStack Query still fits: client-side interactivity after the first server render
  - _Practice: make the property list fetch on the server; keep favourites client-side._

- [ ] **Metadata API — SEO through Next.js (my strong area)**
  - Static: `export const metadata = { title, description }`
  - Dynamic: `generateMetadata()` — a title built from the property's own data
  - Open Graph and Twitter Card tags through the same API — the exact markup I already write by hand at work, now the Next.js way
  - `sitemap.ts` and `robots.ts` — Next generates them; my SEO knowledge, automated
  - _Practice: give every property detail page its own title, description, and OG image. Test with a link-preview checker._

- [ ] **Image + font optimization — connects straight to my 40% load-time story**
  - `next/image`: automatic resizing, lazy loading, and modern formats — what I did manually for years, built in
  - `fill` vs fixed `width/height`, and the `sizes` attribute for responsive images
  - `priority` for the above-the-fold image (the LCP image)
  - `next/font`: self-hosted fonts, no layout shift — the CLS fix built in
  - _Practice: replace every `<img>` in the app with `next/image`, run Lighthouse before and after, write the numbers down._

- [ ] **Deploy on Vercel**
  - Connect the GitHub repo → every push deploys; every PR gets a preview URL
  - Environment variables go in the Vercel dashboard — API keys never go in the repo; `NEXT_PUBLIC_` prefix = visible in the browser, know the difference
  - Check the live URL with Lighthouse — production numbers, not localhost numbers
  - _Practice: deploy, then break the build on purpose with a TS error, read Vercel's log, fix it. Now you know the full loop._

**Project:** Migrate the flagship real-estate app to **Next.js and deploy it on Vercel.** A live URL is proof worth putting on a resume.

**🎨 After Phase 4 — Portfolio v2:** Rebuild the current portfolio (HTML + Tailwind) in **React + Next.js + Tailwind + Framer Motion**. Same design, same content — only the tech stack gets the upgrade. The rebuild itself becomes a real React/Next project. One condition: Lighthouse must stay at 95+ after the rebuild.

### ✋ PHASE 4 MILESTONE TEST:

1. Server Component vs Client Component — what is the difference, and when do you use which?
2. Is the app deployed on a live URL with Lighthouse 90+? (Performance is my specialty — if it is not 90+ here, something is wrong.)

**Both "yes" = Phase 5.**

---

## PHASE 5: Senior-Level Gaps (Months 11–15)

**These are the things that turn a "developer" into a "Senior":**

### Testing (Months 11–12)

- [ ] **Vitest + React Testing Library basics**
  - `render()` a component, then find things the way a _user_ would: `getByRole`, `getByText`, `getByLabelText`
  - `getBy` (must exist) vs `queryBy` (may not exist) vs `findBy` (async) — pick the right one
  - Simulate the user: `userEvent.click`, `userEvent.type`
  - The golden rule: test what the user sees and does, not the component's internals
  - `renderHook` for testing your custom hooks directly
  - Mocking a fetch/API call at read level — enough to test the error state
  - _Practice: one test that renders a Card and checks the price is visible; one test that clicks "favourite" and checks the change shows up._

- [ ] **Write 8–10 tests for the flagship app (components, hooks)**
  - Cover: Card renders correctly, filters actually filter, the form validates, useFetch/useQuery handles the error state
  - Watch a test _fail first_, then pass — a test that cannot fail proves nothing
  - _Practice: break one component on purpose and confirm the right test catches it._

### Git — from weak to confident (Month 12, 2 focused weeks)

- [ ] **Daily-driver commands, cleanly**
  - `status`, `add -p` (stage in pieces — review your own diff as you stage), `commit`, `log --oneline`, `diff`
  - `.gitignore`: what never enters the repo (node_modules, .env, build output)
  - Good commit messages: one line, present tense, says WHY when the WHAT is not obvious
  - Undo without fear: `git restore file` (throw away local changes), `git restore --staged` (unstage), `git revert` (undo a pushed commit safely)
  - `git stash` — park half-done work, switch branches, come back
  - _Practice: one evening of deliberate drills — stage in pieces, stash, restore, revert a dummy commit._

- [ ] **Branching, merging, resolving merge conflicts yourself**
  - `git switch -c feature/x` → work → commit → merge back
  - Create a conflict ON PURPOSE (edit the same line on two branches), then resolve it by hand — twice
  - Read the conflict markers (`<<<<<<<`) until they stop being scary
  - _Practice: the two-branch conflict drill, start to finish, without AI._

- [ ] **The Pull Request workflow (open PRs in your own repo, on purpose)**
  - Branch → push → open a PR on GitHub → read your own diff line by line → merge
  - Write a real PR description: what changed and why
  - This is exactly how teams work — practicing it solo removes the fear before the first team PR
  - _Practice: from Month 12 onward, every feature in every project goes through a PR. No exceptions._

- [ ] **A basic understanding of `rebase`**
  - What it does: replays your commits on top of the latest main — a straight line instead of merge bubbles
  - When it is used (updating a feature branch) and the one safety rule: never rebase a branch others are using
  - Goal: _understand_ it and follow along when a team uses it — daily rebasing can come later
  - _Practice: rebase one of your own feature branches onto main, once, slowly._

**Practice trick:** make feature-branch → PR → merge the routine in every project. No more committing straight to main.

### Build tooling — the 10% that matters (Month 13)

- [ ] **What a bundler actually does, and reading a config someone else wrote**
  - The job in one line: turn many source files into a few files a browser can load, and drop the code nothing uses
  - `npm run dev` versus `npm run build` — a dev server that reloads as you type, against an optimised set of files for production
  - Why production filenames carry a hash (`main.a3f9c2.js`): the name changes when the contents change, so browsers can cache the file forever and still pick up the new one
  - Importing one module instead of a whole library — the difference shows up directly in the bundle size
  - The goal is reading and changing an existing config, not writing one from scratch. Vite comes earlier anyway, in Phase 3.
  - _Practice: on one real site, import only the components actually used instead of the whole framework, then record the CSS and JS size before and after._

### React Performance (Month 13)

- [ ] **Watch re-renders with the React DevTools Profiler**
  - Record an interaction, read the flame graph: which components rendered, and _why_
  - Find one component that re-renders without needing to — that is the skill
  - _Practice: profile your flagship app's filter interaction and list every component that renders on one keystroke._

- [ ] **Code splitting, `lazy` + `Suspense`**
  - `React.lazy()` + `<Suspense fallback>`: load heavy parts only when needed
  - In Next.js, routes are already split — apply lazy to heavy below-the-fold components
  - _Practice: lazy-load one heavy component and watch the network tab prove it loads later._

- [ ] **Bundle size analysis**
  - Run the bundle analyzer, find the biggest packages, ask of each: do we need all of this?
  - Classic wins: a lighter date library, importing one function instead of a whole library
  - _Practice: find and shrink (or remove) one oversized dependency; record the before/after bundle size._

- [ ] **Long lists — know the fix exists**
  - Read level: rendering 2,000 cards is slow; "virtualization" (react-window / TanStack Virtual) renders only what is on screen
  - You do not have to build it now — you have to be able to NAME the fix in an interview
  - _Practice: one sentence, out loud: when would you reach for virtualization, and what does it do?_

**Ten years of performance instinct transfers here directly — this is home ground.**

### Architecture Thinking (Months 14–15)

- [ ] **Folder structure patterns (feature-based)**
  - Group by feature (`features/properties/`, `features/favourites/`), not by file type
  - Shared building blocks live in `components/ui/`; shared logic in `lib/` or `hooks/`
  - Absolute imports (`@/components/...`) instead of `../../../` — one tsconfig line, much cleaner
  - Naming conventions: components `PascalCase`, hooks `useCamelCase`, one component per file
  - _Practice: restructure the flagship app feature-based. If a file is hard to place, its component probably has two jobs._

- [ ] **Component boundaries: reusable vs page-specific**
  - Reusable = knows nothing about your data ("Button", "Modal"); page-specific = knows the domain ("PropertyCard")
  - Keep reusable components dumb: props in, events out, no fetching inside
  - _Practice: pick 5 components and label each one reusable or page-specific — then check the imports agree with you._

- [ ] **Environment variables and config**
  - `.env.local` for secrets, never committed; an `.env.example` committed so others know what is needed
  - One `config.ts` that reads env vars in one place — the rest of the app imports from there
  - _Practice: move your API base URL into an env var; confirm the app still runs after a fresh clone + copy of .env.example._

- [ ] **Write a README for the flagship project explaining the architecture decisions**
  - For each big choice, one honest paragraph: "I did this because..." — including one thing you would do differently now
  - Cover: folder structure, state choices (what is in the store vs local), data fetching approach, styling approach
  - That is the real question in senior interviews — this README is the rehearsal.
  - _Practice: give the README to someone (or Claude) and ask: "could you find your way around my codebase from this alone?"_

---

## PARALLEL TRACK (all 15 months, alongside everything)

- [x] **Portfolio site** — ✅ built and **live** at `monirulislamkhan.github.io` (August 2026, hand-written HTML + Tailwind). Optional later: project screenshots. After Phase 4, the v2 rebuild in React/Next.
- [ ] **Ask for React/Next work at the office** — real work is the strongest resume proof there is
- [ ] **Use AI tools daily** (Claude Code / Copilot / Cursor) — for speed at work, for explanations while learning
- [ ] **Last Sunday of every month:** open this file, tick the boxes, read next month's plan

---

## WHEN TO CHANGE THE TITLE — Final Checklist

Write **"Senior Frontend Developer"** on the resume only when ALL of this is true:

- [ ] You write new TypeScript code comfortably
- [ ] The flagship Next.js app is live, and you can explain every decision in it
- [ ] Interview questions about hooks, state, and re-renders do not scare you
- [ ] You branch, PR, and merge on Git with confidence

Until that day: earn as **"Senior UI Developer"**, with pride. A hybrid title also works during the transition: _"Senior UI Developer | React & Next.js"_.

---

## IF YOU GET STUCK (troubleshooting)

**"I have done nothing for 2 weeks"** → No guilt. Start again from where you stopped. Direction matters, not streaks.

**"This topic makes no sense"** → Apply the 30-minute rule → ask AI to "explain this like I am a beginner" → build a small example yourself → still stuck? Give that topic a 2-day break and learn it by using it inside a project.

**"A new framework/course showed up, maybe I should do that instead"** → Read Rule 2. No.

**"I feel like I am going too slow"** → This is a 15-month plan. You will not feel senior in month 5 — that is normal. The milestone tests are the real speedometer, not feelings.

**"A job interview came up in the middle"** → Pause the roadmap, spend 1–2 weeks on focused revision of that job post's topics, then come back.

---

_After every phase — or whenever confused — go to Claude: code review, mock interview questions, or a role-fit analysis of any job post. Any time._
