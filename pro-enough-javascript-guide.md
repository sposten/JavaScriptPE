# The "Pro Enough" Guide to JavaScript

**By Sam Posten, ProEnough LLC** · [proenough.com](https://proenough.com) · Edition 1.0 (December 2026) · Free under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

Welcome! If you're a student or a new engineer, JavaScript has probably already found you. It's in the browser tab you're reading this in, the chat app on your phone, the build script in your team's repo, and quite possibly the API your first job asks you to fix. It's the one language that runs nearly everywhere, and it has a reputation to match: half "the easiest language to start with," half "the language with the weirdest jokes about `[] + {}`."

Both halves are true, and neither should scare you. You don't need to memorize the spec, win arguments about `this`, or try every framework that trended last month. You need to be **Pro Enough**: comfortable enough to read modern JavaScript, write it cleanly, understand why it behaves the way it does when it surprises you, and ship a small full-stack app without copy-pasting code you can't explain.

Here's how the guide is laid out. **Part 1** covers why JavaScript exists and where it runs. **Part 2** is the language itself, from values and types to classes and modules, with the famous gotchas explained instead of mocked. **Part 3** is asynchronous JavaScript and the browser: the event loop, promises, `fetch`, the DOM and events. **Part 4** is the everyday toolbelt: npm, Vite, ESLint, tests, TypeScript and Node backends. **Part 5** puts it all together: you'll build **Quest Log**, a small full-stack to-do app with XP and levels, from an empty folder to a tested, deployable build. **Part 6** covers security, the honest framework landscape, and a "Something broke, now what?" playbook.

Every code sample in this guide was run on Node.js 26 and current browsers in December 2026. Type them out rather than pasting when you can; your fingers learn things your eyes skip.

*Last updated: December 2026. JavaScript tooling moves fast (framework majors, bundler versions, and which runtime features are "stable" all change yearly), so double-check version numbers and flags against the official docs.*

---

## Part 1: The Foundations

### 1. Why JavaScript Runs the World (and the 90-Second History)

#### Why You'll Actually Want to Learn It
JavaScript is the only programming language every web browser runs natively. That single fact made it unavoidable, and over the last fifteen years it spread from the browser to almost everywhere else:

- **The browser:** every interactive website, from dropdown menus to full design tools, runs JavaScript.
- **Servers:** Node.js, Deno and Bun run JavaScript outside the browser, powering APIs, build tools and command-line programs.
- **Desktop apps:** Electron and Tauri apps (VS Code, Slack, Discord and many more) use web technology for their interface.
- **Mobile:** React Native and similar tools let one JavaScript codebase drive native iPhone and Android interfaces.
- **The edge:** platforms like Cloudflare Workers run small JavaScript functions in data centers close to users.

As an engineer, that means one language gets you from "I have an idea" to "here's a link" without switching tools. It also means that even if your main language is Python, Go or Rust, you'll read and debug JavaScript sooner or later.

#### Why It's a Little Weird
JavaScript was designed in a hurry, shipped to millions of people immediately, and then could never break old code, because breaking old code means breaking old websites. So the language grows by **adding** better features (`let`, `===`, classes, modules) while the old rough edges stay in for compatibility. Much of being pro enough in JavaScript is simply knowing which half of the language is the modern half. This guide only teaches the modern half, and points out the old traps so you recognize them in other people's code.

#### The 90-Second Origin Story
1. **1995: Ten days at Netscape.** Netscape wanted a scripting language for its Navigator browser that non-programmers could use to make pages interactive. Brendan Eich built the first version in about ten days. It was called Mocha, then LiveScript, then **JavaScript**, a marketing name chosen to ride Java's popularity. The two languages are related about as much as "car" and "carpet."
2. **1996–1997: Standardization.** Microsoft shipped its own compatible version (JScript) in Internet Explorer. To keep the language from splintering, Netscape handed it to the standards body Ecma International, and the official spec became **ECMAScript** (ES). "JavaScript" is the everyday name; "ECMAScript" is the spec's name.
3. **Late 1990s–2000s: The browser wars.** Browsers competed by adding incompatible features, and developers spent years writing code twice. Libraries like **jQuery** (2006) became famous mostly for hiding those differences. A big planned upgrade (ES4) collapsed in 2008 over disagreements.
4. **2008–2009: Speed and servers.** Google's Chrome arrived with the **V8** engine, which compiled JavaScript to fast machine code and set off a performance race. In 2009 Ryan Dahl took V8 out of the browser and built **Node.js**, letting JavaScript run servers. **ES5** (2009) also landed, adding strict mode, JSON support and array helpers.
5. **2010: npm.** The Node package manager gave JavaScript a shared library ecosystem, which grew into the largest package registry in the world.
6. **2015: ES2015 (a.k.a. ES6), the big one.** `let`/`const`, arrow functions, classes, modules, promises, template literals, destructuring, `Map`/`Set` and more, all at once. "Modern JavaScript" usually means "ES2015 and later."
7. **2016–today: Yearly releases.** The committee that evolves the language, **TC39**, now publishes a new edition every year (ES2016, ES2017 … ES2026). Features move through numbered **stages** (0 to 4), and only Stage 4 features land in the spec. Small, steady upgrades replaced big-bang releases.

```mermaid
flowchart TD
  A["1995: Eich builds JS in 10 days"] --> B["1997: ECMAScript standard"]
  B --> C["2000s: browser wars, jQuery"]
  C --> D["2008: V8 engine"]
  D --> E["2009: Node.js and ES5"]
  E --> F["2010: npm"]
  F --> G["2015: ES2015 / ES6"]
  G --> H["2016+: yearly editions"]
```

> [!NOTE]
> **"ES6" vs "ES2015":** same thing. After 2015 the editions were named by year, but "ES6" stuck as shorthand for "the big modern upgrade." If a tutorial says "ES6+," it means "modern JavaScript."

> **Try It Yourself (2 mins):** Open any web page, press `F12` (or `Cmd+Option+J` on a Mac in Chrome, `Cmd+Option+C` in Safari after enabling the Develop menu), click the **Console** tab, and type `navigator.userAgent`. You just ran JavaScript inside the page. Now try `document.title = "I did this"` and look at the tab name.

---

### 2. Runtimes: Browsers, Node.js, Deno and Bun

#### Engine vs. Runtime (the Car Analogy)
Two words get mixed up constantly, so let's pin them down:

- The **engine** reads and runs JavaScript itself: variables, functions, objects. Chrome and Node use **V8**, Firefox uses **SpiderMonkey**, Safari and Bun use **JavaScriptCore**.
- The **runtime** is the engine plus everything around it: the APIs that let JavaScript actually *do* things. In a browser, that's the DOM, `fetch`, timers and `localStorage`. In Node, it's the file system, network sockets, processes and environment variables.

Think of the engine as a car engine and the runtime as the whole vehicle. The same engine can go in a sedan (browser) or a pickup truck (server); what you can do with it depends on what's bolted around it. That's why `document` exists in the browser but not in Node, and `fs.readFile` exists in Node but not in the browser. The *language* is the same; the *runtime APIs* differ.

```mermaid
flowchart TD
  JS["Your JavaScript code"] --> ENG["Engine: V8, SpiderMonkey, JavaScriptCore"]
  ENG --> BR["Browser runtime: DOM, fetch, timers, storage"]
  ENG --> SR["Server runtime: files, network, processes, env vars"]
  BR --> U["Pages and web apps"]
  SR --> S["APIs, CLIs, build tools"]
```

#### The Four Runtimes You'll Meet

| Runtime | Engine | What it's best at | Honest take |
|---|---|---|---|
| **Browsers** (Chrome, Firefox, Safari, Edge) | V8 / SpiderMonkey / JavaScriptCore | User interfaces | Where JavaScript was born; you can't avoid it, and you shouldn't want to. |
| **Node.js** | V8 | Servers, tooling, CLIs | The default. Most jobs, tutorials, and packages assume Node. Learn it first. |
| **Deno** | V8 | Secure-by-default scripts and servers, built-in TypeScript and tooling | Made by Node's creator to fix Node's early mistakes. Asks permission before touching files or the network. Great for scripts; runs most npm packages now. |
| **Bun** | JavaScriptCore | Speed and an all-in-one toolkit (runtime, package manager, test runner, bundler) | Very fast installs and startup. Popular for tooling and side projects; check compatibility before betting production on it. |

**Which one should you use?** Node.js, for now and for this guide. It's the one employers expect, it has the longest track record, and every concept here transfers directly to Deno and Bun. Once you're comfortable, try the others; they're genuinely good, and competition between them is why Node gained built-in TypeScript support, a test runner and `.env` loading in recent years.

#### Installing Node the Pro Enough Way
Use a **version manager** instead of a system package, so you can switch Node versions per project without `sudo`:

```bash
# macOS or Linux: install fnm (Fast Node Manager)
curl -fsSL https://fnm.vercel.app/install | bash   # or: brew install fnm

# Hook fnm into your shell (the curl installer adds this to ~/.zshrc or ~/.bashrc;
# Homebrew users must add it manually), then reload your shell or run it once now:
eval "$(fnm env --use-on-cd)"

# Install and activate the latest Long-Term Support release
fnm install --lts
fnm use --lts
node --version
npm --version
```

On Windows, `winget install Schniz.fnm` installs the same tool, or use the official installer from `nodejs.org`. Other good managers are `nvm` (the classic) and `mise` (handles many languages).

> [!IMPORTANT]
> **Use an LTS (Long-Term Support) release for real work.** Node's even-numbered majors become LTS each October and get security fixes for about two and a half years. As of December 2026 the newest is **Node 26** (LTS since October 2026), with Node 24 and Node 22 still receiving maintenance fixes. Node has also announced a move to **one major release per year starting with Node 27** in April 2027, with every release becoming LTS. Check `nodejs.org/en/about/previous-releases` before you pick.

> [!CAUTION]
> **About `curl ... | bash`:** it runs a script from the internet on your machine. That's normal for well-known installers like this one, but make it a habit to open the URL in a browser first and read what it does. (The Pro Enough Guide to Bash Scripting covers this habit in depth.)

> **Try It Yourself (3 mins):** Make a file and run it with Node.
> ```bash
> mkdir -p /tmp/js-sandbox && cd /tmp/js-sandbox
> echo 'console.log("Hello from", process.version, "on", process.platform)' > hello.js
> node hello.js
> ```
> Now paste the same line into your browser console. Why does it fail there? (`process` is a Node runtime API, not part of the language.)

---

### 3. Your Workbench: the Console, the REPL and a Project Folder

#### Browser Dev Tools: Your Best Friend
Every modern browser ships **developer tools** (dev tools), opened with `F12` or right-click → **Inspect**. You'll live in four tabs:

| Tab | What it's for |
|---|---|
| **Console** | Run JavaScript live, see errors and `console.log` output. |
| **Elements** (Inspector in Firefox) | See and edit the live HTML and CSS of the page. |
| **Network** | Every request the page makes: URLs, status codes, timing, response bodies. The first stop when "the API isn't working." |
| **Sources** (Debugger in Firefox) | Set breakpoints and step through code line by line (Section 27). |

The console is more than `console.log`. A few you'll use weekly:

```js
console.log('plain message', { user: 'alex', score: 42 });
console.table([{ name: 'alex', xp: 10 }, { name: 'sam', xp: 25 }]); // prints a table
console.error('something failed');      // red, with a stack trace in browsers
console.time('loop');
for (let i = 0; i < 1e6; i++) {}
console.timeEnd('loop');                // "loop: 1.2ms" (your number will differ)
```

In the browser console, `$0` is the element you last selected in the Elements tab, and `copy(value)` puts any value on your clipboard.

#### The Node REPL
Type `node` with no arguments and you get a **REPL** (Read-Eval-Print Loop): a JavaScript prompt in your terminal. It's perfect for quick experiments.

```text
$ node
Welcome to Node.js v26.x.
Type ".help" for more information.
> 0.1 + 0.2
0.30000000000000004
> [1, 2, 3].map(n => n * 2)
[ 2, 4, 6 ]
> .exit
```

(That `0.30000000000000004` is not a JavaScript bug; Section 7 explains it.)

#### A Real Project Folder
Most of this guide uses **ES modules** (Section 14), which Node enables when your `package.json` says `"type": "module"`. Set one up now and reuse it for every exercise:

```bash
mkdir -p ~/code/js-playground && cd ~/code/js-playground
npm init -y                  # creates package.json
npm pkg set type=module      # opt in to modern import/export
node --watch scratch.js      # re-runs the file every time you save it
```

`node --watch` is built in: edit `scratch.js` in your editor, hit save, and the output refreshes in the terminal. Pair it with a good editor. **VS Code** is the default for JavaScript (excellent built-in JS and TypeScript support); **Zed**, **WebStorm** and **Neovim** are popular too.

ES modules also turn on **strict mode** automatically, which turns old silent mistakes (like misspelled names quietly creating globals) into errors. Everything in this guide assumes it.

> **Try It Yourself (5 mins):** In your `js-playground`, create `scratch.js` with `console.table(Object.entries({ a: 1, b: 2 }))`, run `node --watch scratch.js`, then change the object and save. Keep this window open; it's your sandbox for Part 2.

---

## Part 2: The Language Core

This part is the language itself, the same in every runtime. Run the examples in your `node --watch scratch.js` sandbox or the browser console. When an example shows output, it appears as a comment: `// → result`.

### 4. Values and Types

#### Why It Matters
Most JavaScript surprises come from not knowing what *kind* of value you're holding. Is that `"42"` a string or a number? Is that `null` or `undefined`? Get comfortable with the handful of types and the rest of the language gets much less mysterious.

#### The Two Families
JavaScript has **seven primitive types** and **one object type**:

| Type | Examples | Notes |
|---|---|---|
| `string` | `'hi'`, `"hi"`, `` `hi` `` | Text. Immutable. |
| `number` | `42`, `3.14`, `-0`, `NaN`, `Infinity` | One type for integers and decimals (64-bit floating point). |
| `bigint` | `42n`, `2n ** 64n` | Whole numbers of any size. |
| `boolean` | `true`, `false` | |
| `undefined` | `undefined` | "No value was ever assigned." |
| `null` | `null` | "Deliberately empty." You set it on purpose. |
| `symbol` | `Symbol('id')` | Unique keys; you'll rarely create them yourself. |
| `object` | `{}`, `[]`, functions, dates, maps … | Everything else. |

**Primitives** are like sticky notes with a value written on them: copying one gives you a new note, and you can't change what's written, only replace it. **Objects** are like a house: variables hold the *address*, not the house. Copy the variable and you have two addresses pointing at the same house. Repaint the kitchen through either one and both see it.

```js
let a = 'hello';
let b = a;       // copy of the value
b = 'bye';
console.log(a);  // → hello  (a is untouched)

const house = { paint: 'white' };
const sameHouse = house;      // copy of the ADDRESS
sameHouse.paint = 'blue';
console.log(house.paint);     // → blue  (same object!)
```

This explains a whole category of bugs, like a function that unexpectedly changes an array you passed in. Section 9 shows how to make real copies.

#### Asking "What Are You?" with `typeof`

```js
typeof 'hi';          // → 'string'
typeof 42;            // → 'number'
typeof 42n;           // → 'bigint'
typeof undefined;     // → 'undefined'
typeof {};            // → 'object'
typeof [];            // → 'object'   (arrays are objects)
typeof function () {}; // → 'function' (functions are callable objects)
typeof null;          // → 'object'   (a famous bug from 1995, kept for compatibility)
```

Two follow-ups you'll use constantly: `Array.isArray(x)` to check for arrays, and `x === null` to check for `null`.

#### `undefined` vs `null`
Both mean "nothing," with a difference in intent. JavaScript itself hands you `undefined` (a missing property, a function with no `return`, a variable declared but not assigned). `null` is what *you* write to say "empty on purpose," like `user.avatar = null`. In practice, check for either at once with `x == null` (the one place loose equality is idiomatic, Section 6) or use the `??` operator (Section 9).

> **Try It Yourself (3 mins):** In the console, run `typeof` on `NaN`, `[]`, `null`, `class {}` and `Symbol()`. Which answers surprise you? (Spoiler: `NaN` is a `number`. It means "the result of a math operation that failed," which is still a number-shaped thing.)

### 5. `let`, `const`, and Why Not `var`

#### Why It Matters
Every variable you write starts with one of three keywords, and picking the right one prevents a surprising number of bugs. The rule is short: **use `const` by default, `let` when you must reassign, and never `var`.**

#### `const` and `let`
```js
const name = 'alex';    // can't be reassigned
let score = 0;          // can be reassigned
score = score + 10;     // fine
// name = 'sam';        // TypeError: Assignment to constant variable.
```

`const` means the *variable* can't be pointed at something else. It does **not** freeze the value inside. A `const` object can still be changed:

```js
const player = { xp: 0 };
player.xp = 50;          // allowed: same object, new contents
// player = {};          // not allowed: that's reassignment
```

Why default to `const`? It tells readers "this name means one thing for its whole life." When they see `let`, they know to watch for changes.

#### Block Scope
`let` and `const` live inside the nearest pair of curly braces, called a **block**:

```js
if (true) {
  const secret = 42;
}
// console.log(secret);  // ReferenceError: secret is not defined
```

They also have a **temporal dead zone**: using them before the line that declares them throws an error instead of quietly giving you `undefined`. That's a feature. Loud errors are cheap to fix.

#### What Was Wrong with `var`?
`var` was the only option before ES2015, and you'll still see it in old code and Stack Overflow answers. Its problems:

1. **Function scope, not block scope.** A `var` inside an `if` or `for` leaks out to the whole function.
2. **Hoisting to `undefined`.** You can use a `var` before its declaration and silently get `undefined`.
3. **The classic loop bug:**

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log('var:', i), 0);
}
// → var: 3   var: 3   var: 3   (one shared i, already finished counting)

for (let j = 0; j < 3; j++) {
  setTimeout(() => console.log('let:', j), 0);
}
// → let: 0   let: 1   let: 2   (a fresh j for each loop pass)
```

`let` creates a new binding on every loop iteration; `var` has one for the whole function. Linters (Section 26) flag `var` for you.

> **Try It Yourself (2 mins):** Paste the two loops above into your console and confirm the output. Then change `var` to `let` in the first loop and watch the "bug" disappear.

### 6. Equality, Coercion, Truthy and Falsy

#### Why It Matters
This is the section behind most "JavaScript is broken" memes. It isn't broken; it's eager to help in ways you didn't ask for. Once you know the two rules here, the memes become trivia.

#### Coercion: JavaScript Converting Types for You
When an operator gets types it didn't expect, JavaScript **coerces** (converts) them. The `+` operator is the main troublemaker, because it means both "add numbers" and "join strings":

```js
1 + 2;        // → 3
'1' + 2;      // → '12'  (one string? then + joins text)
'5' - 2;      // → 3     (- only does math, so '5' becomes 5)
'5' * '2';    // → 10
true + 1;     // → 2     (true becomes 1)
[] + {};      // → '[object Object]' (both become strings; nobody writes this on purpose)
```

The fix is to convert **explicitly** so the reader (and future you) can see what's happening:

```js
const input = '42';                // form fields always give you strings
Number(input) + 1;                 // → 43
Number('42px');                    // → NaN (strict: the whole string must be a number)
Number.parseInt('42px', 10);       // → 42 (lenient: reads leading digits)
String(42);                        // → '42'
```

#### `===` vs `==`
- `===` (**strict equality**) is true only if both sides are the same type *and* the same value. No conversions.
- `==` (**loose equality**) converts types first, following rules few people memorize.

```js
0 == '';            // → true   (huh)
0 == '0';           // → true
'' == '0';          // → false  (so == isn't even consistent)
0 === '';           // → false  (sane)
null == undefined;  // → true
null === undefined; // → false
```

**Rule 1: always use `===` and `!==`.** The single accepted exception is `x == null`, which is a tidy way to ask "is it `null` or `undefined`?"

Two more oddballs: `NaN === NaN` is `false` (use `Number.isNaN(x)`), and comparing objects with `===` compares *addresses*, not contents, so `{} === {}` is `false`.

#### Truthy and Falsy
Anywhere JavaScript expects a boolean (`if`, `while`, `&&`, `||`, `!`), it converts the value. Exactly eight values are **falsy**:

| Falsy value | Type |
|---|---|
| `false` | boolean |
| `0`, `-0` | number |
| `0n` | bigint |
| `''` (empty string) | string |
| `null` | null |
| `undefined` | undefined |
| `NaN` | number |

**Rule 2: everything else is truthy**, including some that surprise people: `'0'`, `'false'`, `[]` (empty array), and `{}` (empty object).

```js
const items = [];
if (items) console.log('runs! an empty array is truthy');
if (items.length > 0) console.log('this is what you meant');
```

The trap bites hardest with numbers: `if (count)` is false when `count` is `0`, often a perfectly valid value. When zero or an empty string is meaningful, check explicitly or use `??` (Section 9).

> [!TIP]
> **Two-second sanity check:** `!!value` converts anything to its boolean. Type `!!'0'` or `!![]` in the console whenever you're unsure whether something is truthy.

> **Try It Yourself (3 mins):** Predict, then check: `'3' + 4 + 5`, `3 + 4 + '5'`, `'10' / '2'`, and `!!'false'`. (Operators run left to right, so the first two differ.)

### 7. Numbers, BigInt, Strings and Template Literals

#### Numbers: One Type, Floating Point
Every regular number in JavaScript is a 64-bit **floating-point** value (the IEEE 754 standard, same as a `double` in C or Java). That gives you decimals and huge ranges, with two consequences:

**1. Decimal fractions aren't exact.** Computers store numbers in binary, and `0.1` has no exact binary form, the same way 1/3 has no exact decimal form (0.333…). So:

```js
0.1 + 0.2;                       // → 0.30000000000000004
0.1 + 0.2 === 0.3;               // → false
(0.1 + 0.2).toFixed(2);          // → '0.30' (a string, for display)
Math.abs(0.1 + 0.2 - 0.3) < Number.EPSILON; // → true (compare with a tolerance)
```

For money, store whole **cents** as integers (`1999` instead of `19.99`) and format only for display. That one habit avoids a whole family of bugs.

**2. Integers are only exact up to 2^53 − 1.**

```js
Number.MAX_SAFE_INTEGER;        // → 9007199254740991
9007199254740992 === 9007199254740993; // → true (precision ran out!)
```

That matters for large IDs (some databases and APIs use 64-bit IDs), which is why many APIs send big IDs as strings.

#### BigInt: Whole Numbers of Any Size
Add an `n` to make a **BigInt**:

```js
const big = 2n ** 64n;          // → 18446744073709551616n
big + 1n;                       // fine
// big + 1;                     // TypeError: Cannot mix BigInt and other types
BigInt(42) + 1n;                // → 43n (convert explicitly)
```

BigInts are exact but slower and integer-only. Use them for big IDs, cryptography and counting things past 9 quadrillion; use regular numbers for everything else.

#### Handy Number Tools
```js
Math.floor(-2.5);               // → -3
Math.random();                  // → 0 <= n < 1 (never for passwords or tokens)
crypto.randomUUID();            // a random ID safe for real use (browsers and Node)
(1234567.891).toLocaleString('en-US'); // → '1,234,567.891'
new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' }).format(19.99);
// → '$19.99'
```

`Intl` is the built-in internationalization toolkit: currencies, percentages, plurals and dates in any locale, no library needed.

#### Strings
Strings are immutable; every "change" returns a new string:

```js
const s = 'Pro Enough';
s.length;                   // → 10
s.toUpperCase();            // → 'PRO ENOUGH'
s.includes('Enough');       // → true
s.startsWith('Pro');        // → true
s.slice(0, 3);              // → 'Pro'
s.split(' ');               // → ['Pro', 'Enough']
'  padded  '.trim();        // → 'padded'
'ab'.repeat(3);             // → 'ababab'
'7'.padStart(3, '0');       // → '007'
s.at(-1);                   // → 'h' (negative index counts from the end)
'a-b-c'.replaceAll('-', '/'); // → 'a/b/c'
```

#### Template Literals
Backtick strings (`` ` ``) are **template literals**. They let you insert values with `${...}` and span multiple lines:

```js
const user = 'alex';
const xp = 75;
const msg = `Hi ${user}, you have ${xp} XP (${100 - xp} to the next level).`;

const html = `
  <li class="quest">
    ${user}'s quest
  </li>
`;
```

Anything inside `${}` is a full JavaScript expression.

> [!WARNING]
> **Building HTML with template literals and user input is how XSS happens.** `` `<li>${userInput}</li>` `` dropped into `innerHTML` lets a user inject a `<script>` or an `onerror` handler. Section 36 shows the safe way (`textContent`).

> **Try It Yourself (3 mins):** Write a function `formatPrice(cents)` that returns `'$12.34'` for `1234`, using `Intl.NumberFormat` and dividing by 100 only at display time. Try `formatPrice(5)` and `formatPrice(100000)`.

### 8. Objects and Arrays

#### Why It Matters
Objects and arrays are the bread and butter of JavaScript. API responses, configuration, UI state and database rows all arrive as some mix of the two. JSON (Section 17) is literally "JavaScript Object Notation."

#### Objects: Named Slots
An **object** is a bag of **properties**: key–value pairs.

```js
const quest = {
  title: 'Learn closures',
  xp: 25,
  done: false,
  tags: ['js', 'core'],
  'needs-review': true,        // keys with dashes need quotes
};

quest.title;                   // → 'Learn closures'  (dot notation)
quest['needs-review'];         // → true              (bracket notation)
const key = 'xp';
quest[key];                    // → 25                (dynamic key)

quest.done = true;             // update
quest.owner = 'sam';           // add
delete quest['needs-review'];  // remove
'xp' in quest;                 // → true
quest.missing;                 // → undefined (no error)
```

Shorthands you'll see everywhere:

```js
const title = 'Ship it';
const xp = 50;
const q = { title, xp };                 // same as { title: title, xp: xp }
const field = 'priority';
const q2 = { ...q, [field]: 'high' };    // computed key → { title, xp, priority: 'high' }
Object.keys(q2);                         // → ['title', 'xp', 'priority']
```

#### Arrays: Ordered Lists
```js
const xs = [10, 25, 50];
xs.length;              // → 3
xs[0];                  // → 10
xs.at(-1);              // → 50
xs.push(100);           // add to end (changes xs)
xs.pop();               // remove from end
xs.unshift(5);          // add to start
xs.includes(25);        // → true
xs.indexOf(50);         // → 3
xs.join(', ');          // → '5, 10, 25, 50'
```

#### Mutating vs. Non-Mutating Methods
Some methods **change the array in place**; others **return a new one**. Mixing them up causes real bugs, especially in UI code:

| Changes the original | Returns a new array instead |
|---|---|
| `push`, `pop`, `shift`, `unshift` | `concat`, spread `[...a, x]` |
| `sort()` | `toSorted()` |
| `reverse()` | `toReversed()` |
| `splice()` | `toSpliced()`, `slice()` |
| `arr[i] = x` | `with(i, x)` |

```js
const scores = [30, 10, 20];
const sorted = scores.toSorted((a, b) => a - b);  // → [10, 20, 30]
console.log(scores);                               // → [30, 10, 20] (untouched)
```

> [!CAUTION]
> **`sort()` with no arguments sorts as strings.** `[10, 9, 1].sort()` gives `[1, 10, 9]`. For numbers, always pass a comparator: `(a, b) => a - b` for ascending.

> **Try It Yourself (4 mins):** Make an array of three quest objects with `title` and `xp`. Produce a new array sorted by `xp` descending with `toSorted`, then print the original to prove it didn't change.

### 9. Destructuring, Spread, Rest, `?.` and `??`

#### Why It Matters
These five pieces of syntax show up everywhere in modern code. They're all shortcuts for things you could write longhand, so once you can read them, "clever" code turns out to be plain.

#### Destructuring: Unpacking Values
```js
const quest = { title: 'Ship it', xp: 50, owner: { name: 'sam' } };

const { title, xp } = quest;              // pull out properties by name
const { xp: points } = quest;             // ...and rename: points = 50
const { priority = 'normal' } = quest;    // default when missing
const { owner: { name } } = quest;        // nested: name = 'sam'

const [first, second, ...others] = [1, 2, 3, 4]; // arrays unpack by position
// first = 1, second = 2, others = [3, 4]

let a = 1, b = 2;
[a, b] = [b, a];                          // swap without a temp variable
```

Destructuring shines in function parameters, where it doubles as documentation:

```js
function describe({ title, xp = 10, done = false }) {
  return `${done ? '[x]' : '[ ]'} ${title} (${xp} XP)`;
}
describe({ title: 'Read Section 9' });   // → '[ ] Read Section 9 (10 XP)'
```

#### Spread (`...`) Copies and Merges
```js
const base = { theme: 'dark', fontSize: 14 };
const prefs = { ...base, fontSize: 16 };   // copy, then override → { theme: 'dark', fontSize: 16 }

const a1 = [1, 2];
const a2 = [...a1, 3];                     // → [1, 2, 3]
Math.max(...[3, 9, 4]);                    // spread an array into arguments → 9
```

Spread makes a **shallow copy**: the top level is new, but nested objects are still shared. For a true deep copy, use the built-in `structuredClone(value)`.

#### Rest (`...`) Gathers
Same three dots, opposite job. In a parameter list or destructuring pattern, `...` collects "the rest":

```js
function total(...nums) {
  return nums.reduce((sum, n) => sum + n, 0);
}
total(1, 2, 3);                            // → 6

const { password, ...safeUser } = { name: 'alex', password: 'hunter2' };
// safeUser = { name: 'alex' }  (handy for stripping fields before sending a response)
```

**Rule of thumb:** `...` on the right side of `=` or in a call **spreads**; on the left side or in a parameter list it **gathers**.

#### Optional Chaining `?.` and Nullish Coalescing `??`
```js
const user = { profile: null };

// user.profile.avatar;       // TypeError: Cannot read properties of null
user.profile?.avatar;         // → undefined (stops safely at null/undefined)
user.getName?.();             // calls only if the method exists

const count = 0;
count || 10;                  // → 10  (|| replaces ANY falsy value, including 0)
count ?? 10;                  // → 0   (?? replaces only null or undefined)
```

Use `??` for defaults whenever `0`, `''` or `false` are legitimate values. The assignment forms are handy too: `options.retries ??= 3` sets it only if it's missing.

> [!TIP]
> **Don't sprinkle `?.` everywhere.** If a value should always exist, let the code fail loudly when it doesn't. `?.` is for genuinely optional things.

> **Try It Yourself (4 mins):** Write `function settings(user)` that returns `user?.prefs?.theme ?? 'light'`. Call it with `undefined`, `{}`, `{ prefs: { theme: 'dark' } }` and `{ prefs: { theme: '' } }`. Which result changes if you swap `??` for `||`?

### 10. Functions: Declarations, Expressions and Arrows

#### Why It Matters
In JavaScript, functions are values: you can store them in variables, pass them to other functions, and return them. That one idea powers event handlers, array methods, promises and most of the patterns in this guide.

#### Three Ways to Write One
```js
// 1. Function declaration: hoisted (usable before this line), has a name
function add(a, b) {
  return a + b;
}

// 2. Function expression: a function stored in a variable
const multiply = function (a, b) {
  return a * b;
};

// 3. Arrow function: short syntax, the modern default for small functions
const square = (n) => n * n;               // one expression: implicit return
const greet = (name) => {
  const msg = `Hi, ${name}`;
  return msg;                               // braces: explicit return needed
};
const makeQuest = (title) => ({ title, xp: 10 }); // returning an object? wrap in ( )
```

A sensible style: **declarations** for named, top-level functions (**hoisting** lets you call them before their line), **arrows** for callbacks and short helpers. The big *behavioral* difference is `this` (Section 12).

#### Parameters, Defaults and Returns
```js
function award(player, xp = 10, { bonus = 0 } = {}) {
  return { ...player, xp: player.xp + xp + bonus };
}
award({ name: 'alex', xp: 0 });                    // → { name: 'alex', xp: 10 }
award({ name: 'alex', xp: 0 }, 25, { bonus: 5 });  // → { name: 'alex', xp: 30 }
```

Missing arguments are `undefined` (never an error), extra arguments are ignored, and a function with no `return` returns `undefined`. When a function takes more than two or three parameters, accept one **options object** instead, as above; callers can't mix up the order.

#### Functions as Values (Higher-Order Functions)
A **higher-order function** takes or returns another function:

```js
function repeat(times, action) {
  for (let i = 0; i < times; i++) action(i);
}
repeat(3, (i) => console.log('pass', i));
```

Passing a function to be called later is called a **callback**. You'll pass callbacks to `map`, `addEventListener`, `setTimeout` and test runners all day.

#### Pure Functions
A **pure function** returns a value based only on its inputs and changes nothing outside itself. Pure functions are trivial to test. A design habit Quest Log (Part 5) follows: keep logic in small pure functions and push the messy parts (DOM, network, database) to the edges.

> **Try It Yourself (4 mins):** Write `const compose = (f, g) => (x) => f(g(x));`, then `const inc = (n) => n + 1;` and `const double = (n) => n * 2;`. What do `compose(inc, double)(5)` and `compose(double, inc)(5)` return, and why do they differ?

### 11. Scope and Closures

#### Why It Matters
"Closure" sounds like an interview trick question, but you use closures every time you write an event handler or a callback that refers to a variable from outside. Understanding them turns "why is this value stale?" bugs from mysteries into five-minute fixes.

#### Scope: Who Can See What
**Scope** is the region of code where a name is visible. JavaScript uses **lexical scope**: what a function can see is decided by *where it's written*, not where it's called. Scopes nest like Russian dolls; inner code can see outward, never inward.

```js
const app = 'Quest Log';               // module scope

function outer() {
  const level = 3;                     // outer's scope
  function inner() {
    const bonus = 5;                   // inner's scope
    return `${app}: level ${level}, bonus ${bonus}`; // sees all three
  }
  return inner();
}
// console.log(level);                 // ReferenceError: can't see inward
```

When JavaScript looks up a name, it checks the current scope, then the enclosing one, and so on outward. That chain is called the **scope chain**.

#### Closures: Functions with a Backpack
A **closure** is a function plus the variables it captured from where it was created. Picture every function carrying a **backpack** of the outer variables it uses. Even after the outer function finishes, the inner function still has its backpack.

```js
function makeCounter() {
  let count = 0;                       // lives in the backpack
  return () => {
    count += 1;
    return count;
  };
}

const next = makeCounter();
next();                                // → 1
next();                                // → 2
const other = makeCounter();           // a brand-new backpack
other();                               // → 1
```

Nothing outside can touch `count` directly. That's **private state**.

#### Where You'll Use Closures for Real
```js
// 1. Configured functions ("function factories")
const withTax = (rate) => (amount) => Math.round(amount * (1 + rate));
const nyTax = withTax(0.08875);
nyTax(1000);                           // → 1089 (cents)

// 2. Event handlers that remember context
function setupButton(button, questId) {
  button.addEventListener('click', () => {
    console.log('completing quest', questId); // questId captured
  });
}

```

#### The Stale Closure Trap
A closure captures the **variable**, not a snapshot of its value, and it captures the variable that existed *when the function was created*. Section 5's `var` loop is the classic case: every callback shared one `i`. In React and similar UI code, you'll meet a cousin: a callback created during one render keeps seeing the values from that render. When a value looks "stuck," ask: *when was this function created, and which variable did it capture?*

> **Try It Yourself (5 mins):** Build `makeBankAccount(start)` that returns `{ deposit(n), balance() }` using a closure. Try `account.money = 999` and confirm `balance()` doesn't change.

### 12. `this`, Demystified

#### Why It Matters
`this` doesn't work like it does in Java or Python. But there's a simple rule underneath, and once you have it, "`this` is undefined" errors become easy to diagnose.

#### The One Rule
For regular functions (declarations, expressions and methods), **`this` is decided at call time, by how the function is called, not where it's written.** Look at the call site, specifically at what's left of the dot:

| How it's called | What `this` is |
|---|---|
| `obj.method()` | `obj` (the thing before the dot) |
| `fn()` (plain call) | `undefined` in strict mode |
| `new Thing()` | the brand-new object being built |
| `fn.call(x)` / `fn.apply(x)` / `fn.bind(x)` | `x`, explicitly chosen |
| an **arrow function** | whatever `this` was where the arrow was **written** (arrows don't have their own) |

```js
const player = {
  name: 'alex',
  hello() {
    return `hi, I'm ${this.name}`;
  },
};

player.hello();                    // → "hi, I'm alex"  (this = player)

const detached = player.hello;     // copy the function, lose the dot
// detached();                     // TypeError: Cannot read properties of undefined (reading 'name')
```

That second call is the bug you'll hit most. The function didn't change; the **call site** lost its `player.` prefix, so `this` became `undefined` (in strict mode). The same loss of `this` happens whenever you pass a method as a callback:

```js
const greeter = {
  name: 'alex',
  sayHi() {
    console.log(`hi, I'm ${this.name}`);
  },
};

// setTimeout(greeter.sayHi, 0);               // lost the dot: `this` is window/Timeout, not greeter
setTimeout(() => greeter.sayHi(), 0);          // fix 1: wrap it so the dot is kept → "hi, I'm alex"
setTimeout(greeter.sayHi.bind(greeter), 0);    // fix 2: bind permanently sets this → "hi, I'm alex"
```

#### Arrow Functions Borrow `this`
Arrows don't get their own `this`; they use the one from the surrounding code, like any other outer variable. That makes them perfect for callbacks *inside* methods:

```js
const timer = {
  seconds: 0,
  start() {
    setInterval(() => {
      this.seconds += 1;     // arrow: this is still timer
    }, 1000);
  },
};
```

And it makes them wrong *as* methods:

```js
const broken = {
  name: 'sam',
  hello: () => `hi, I'm ${this?.name}`, // arrow: this comes from the module, not broken
};
broken.hello();                         // → "hi, I'm undefined"
```

**Practical rule:** write object and class methods with method syntax; write callbacks as arrows. Follow that and `this` almost never surprises you.

In DOM event listeners, skip `this` and read `event.currentTarget` instead; it works in arrows too (Section 22).

> **Try It Yourself (3 mins):** In your ES module playground (`scratch.js`, which runs in strict mode), create the `player` object above, run `const f = player.hello; console.log(f());`, and read the `TypeError`. (Browser consoles and the Node REPL run in non-strict mode by default, where `this` falls back to `globalThis` instead of throwing—add `'use strict';` if you test there.) Fix it three ways: `f.call(player)`, `player.hello.bind(player)()`, and `(() => player.hello())()`.

### 13. Prototypes and Classes

#### Why It Matters
Classes are how you'll see objects organized in most codebases, and prototypes are what classes are made of underneath. You don't need to hand-write prototype code, but knowing it's there explains things like "where does `.map` come from?"

#### Prototypes: Objects Asking Their Parents
Every object has a hidden link to another object, its **prototype**. When you read a property the object doesn't have, JavaScript asks the prototype, then the prototype's prototype, and so on until it reaches `null`. That's the **prototype chain**.

Like a question passed from coworker to team lead to department head. Arrays have `map` because every array's prototype is `Array.prototype`, which holds `map`, `filter` and friends.

```mermaid
flowchart TD
  A["quests: your array"] -->|"prototype"| B["Array.prototype: map, filter, push"]
  B -->|"prototype"| C["Object.prototype: toString, hasOwnProperty"]
  C -->|"prototype"| D["null: end of the chain"]
```

```js
const quests = [];
Object.getPrototypeOf(quests) === Array.prototype;   // → true
quests.hasOwnProperty('map');                          // → false (it's inherited)
Object.hasOwn(quests, 'length');                       // → true  (its own property)
```

#### Classes: The Friendly Syntax
A `class` sets up the prototype wiring for you:

```js
class Quest {
  static #nextId = 1;                // private static field
  #completedAt = null;               // private instance field: truly hidden

  constructor(title, xp = 10) {
    this.id = Quest.#nextId++;
    this.title = title;
    this.xp = xp;
  }

  complete() {
    this.#completedAt = new Date();
    return this;                     // returning this allows chaining
  }

  get done() {                       // getter: read like a property
    return this.#completedAt !== null;
  }

  toString() {
    return `${this.done ? '[x]' : '[ ]'} ${this.title}`;
  }
}

const q = new Quest('Learn classes', 25);
q.complete();
q.done;                              // → true
String(q);                           // → '[x] Learn classes'
// q.#completedAt;                   // SyntaxError: private field
```

**Private fields** (the `#` prefix) are enforced by the language: code outside the class can't read or write them, not even by accident. They replaced the old convention of prefixing "please don't touch" fields with `_`.

#### Inheritance with `extends`
```js
class BossQuest extends Quest {
  constructor(title, boss) {
    super(title, 100);               // call the parent constructor first
    this.boss = boss;
  }
  toString() {
    return `${super.toString()} vs ${this.boss}`;
  }
}
new BossQuest('Final exam', 'Professor X').toString(); // → '[ ] Final exam vs Professor X'
```

#### When to Use Classes (Honest Opinion)
Plenty of good code never writes a class; plenty uses classes heavily. A reasonable middle ground:

- Use **plain objects** for data (API responses, config, state). They serialize to JSON cleanly.
- Use **functions** (and closures) for logic.
- Use **classes** when you have data *plus* behavior *plus* private state that belong together, or when a library expects them (custom errors, Web Components).
- Keep inheritance shallow. One level of `extends` is common; three levels is a smell. Prefer composition: give objects helpers rather than parents.

> **Try It Yourself (5 mins):** Write a `class Timer` with a private `#start` field, a `start()` method, and a `get elapsedMs()` getter that uses `performance.now()`. Confirm that `timer.#start` from outside is a syntax error.

### 14. Modules: ESM `import`/`export` vs. CommonJS `require`

#### Why It Matters
Every real project is split across files, and JavaScript has two module systems. Mixing them up produces some of the most confusing errors you'll see (Section 38).

#### ES Modules (ESM): the Standard
**ES modules** are the official module system, built into the language since ES2015 and supported natively by browsers and every modern runtime. Each file is its own scope; you choose what to share with `export`:

```js
// math.js
export const XP_PER_LEVEL = 100;               // named export
export function levelFor(xp) {
  return Math.floor(xp / XP_PER_LEVEL) + 1;
}
export default function format(n) {            // one default export per file
  return `${n} XP`;
}
```

```js
// main.js
import format, { levelFor, XP_PER_LEVEL } from './math.js';
import * as math from './math.js';             // namespace import
import { readFile } from 'node:fs/promises';   // built-in Node module
// import { Hono } from 'hono';                // package from node_modules (after npm install, §25)

console.log(format(250), levelFor(250));       // → '250 XP' 3

const { default: lazy } = await import('./math.js'); // dynamic import: load on demand
```

Things to know about ESM:

- **File extensions are required** in relative imports (`'./math.js'`, not `'./math'`) in Node and browsers. Bundlers like Vite are more forgiving, which is why tutorials sometimes skip them.
- Imports are **live, read-only bindings**, and they're resolved before the code runs, so `import` statements must be at the top level.
- **Top-level `await`** works in ESM: you can `await` at the top of a module without wrapping it in a function.
- In the browser, load modules with `<script type="module" src="main.js"></script>`.
- Many teams prefer **named exports**: names stay consistent and editors auto-import them reliably.

#### CommonJS (CJS): Node's Original System
Node predates ES modules, so it invented its own system, **CommonJS**, and a huge amount of older code (and many config files) still uses it:

```js
// math.cjs
const XP_PER_LEVEL = 100;
function levelFor(xp) { return Math.floor(xp / XP_PER_LEVEL) + 1; }
module.exports = { XP_PER_LEVEL, levelFor };

// main.cjs
const { levelFor } = require('./math.cjs');
```

#### How Node Decides Which One a File Is
| File | Treated as |
|---|---|
| `.mjs` | ESM, always |
| `.cjs` | CommonJS, always |
| `.js` with `"type": "module"` in the nearest `package.json` | ESM |
| `.js` without it | CommonJS (Node also detects ESM syntax and switches automatically, but don't rely on that) |

**Interop:** ESM can `import` CommonJS packages. Current Node versions can also `require()` an ES module, as long as that module doesn't use top-level `await`, which ended years of pain for library authors.

**The Pro Enough choice:** write ESM for everything new and put `"type": "module"` in your `package.json`. Learn to *read* `require` so old code and Stack Overflow answers make sense.

> **Try It Yourself (4 mins):** In your playground, create `math.js` and `main.js` as above and run `node main.js`. Then delete the `.js` from the import path and read the error (`ERR_MODULE_NOT_FOUND`). Put it back.

### 15. Iteration: `for...of`, `map`, `filter`, `reduce` and Friends

#### Why It Matters
Transforming lists is a huge share of everyday code: show the unfinished quests, total the XP, find the user with this ID. JavaScript gives you expressive tools for it, and knowing which to reach for makes code shorter *and* clearer.

#### The Loops
```js
const quests = [
  { title: 'Read docs', xp: 10, done: true },
  { title: 'Write tests', xp: 25, done: false },
  { title: 'Ship it', xp: 50, done: false },
];

for (const q of quests) {                    // values: the one you'll use most
  console.log(q.title);
}
for (const [i, q] of quests.entries()) {     // index and value
  console.log(i, q.title);
}
```

**Use `for...of` for arrays, strings, maps and sets.** Avoid the older `for...in` on arrays (it yields string keys, including inherited ones). `for...of` also works with `break`, `continue` and `await`, which the array methods below don't.

#### The Big Three Array Methods
```js
const titles = quests.map((q) => q.title);
// → ['Read docs', 'Write tests', 'Ship it']             (transform each item)

const todo = quests.filter((q) => !q.done);
// → the two unfinished quests                            (keep some items)

const totalXp = quests.reduce((sum, q) => sum + q.xp, 0);
// → 85                                                   (boil down to one value)
```

They chain nicely, and none of them change the original array:

```js
const todoXp = quests
  .filter((q) => !q.done)
  .map((q) => q.xp)
  .reduce((sum, xp) => sum + xp, 0);         // → 75
```

**`reduce` tip:** always pass the starting value (the `0` above). Without it, `reduce` on an empty array throws. If a `reduce` is getting hard to read, a `for...of` loop with a variable is perfectly respectable.

#### The Supporting Cast
```js
quests.find((q) => q.xp > 20);              // → first match (or undefined)
quests.findIndex((q) => q.title === 'Ship it'); // → 2
quests.findLast((q) => q.done);             // search from the end
quests.some((q) => q.done);                 // → true  (at least one?)
quests.every((q) => q.xp >= 10);            // → true  (all of them?)
[[1, 2], [3]].flat();                       // → [1, 2, 3]
Object.groupBy(quests, (q) => (q.done ? 'done' : 'todo'));
// → { done: [ {...} ], todo: [ {...}, {...} ] }
Array.from({ length: 3 }, (_, i) => i * 10); // → [0, 10, 20]
```

#### Iterators and Iterator Helpers
Anything you can `for...of` over is an **iterable**. Arrays are the obvious one; `Map`, `Set`, strings, and generator functions are others. Modern JavaScript adds **iterator helpers**, so you can `map`/`filter`/`take` over *any* iterator lazily, one item at a time, without building intermediate arrays:

```js
function* naturals() {           // a generator: produces values on demand
  let n = 1;
  while (true) yield n++;
}

const firstEvenSquares = naturals()
  .filter((n) => n % 2 === 0)
  .map((n) => n * n)
  .take(3)
  .toArray();                     // → [4, 16, 36]  (from an infinite sequence!)
```

> **Try It Yourself (5 mins):** Using the `quests` array, write one chain that returns the titles of unfinished quests worth at least 25 XP, uppercased. Then rewrite it as a `for...of` loop. Which reads better to you? Both are fine answers.

### 16. `Map`, `Set`, `WeakMap` and Friends

#### Why It Matters
Plain objects make decent dictionaries, but keys are always strings, they inherit properties from `Object.prototype`, and counting entries is clumsy. ES2015 added purpose-built collections.

#### `Map`: a Real Dictionary
```js
const xpByUser = new Map();
xpByUser.set('alex', 120);
xpByUser.set('sam', 80);

xpByUser.get('alex');              // → 120
xpByUser.has('robin');             // → false
xpByUser.size;                     // → 2
xpByUser.delete('sam');

for (const [user, xp] of xpByUser) console.log(user, xp); // insertion order

const userObj = { id: 1 };
const sessions = new Map([[userObj, 'session-abc']]); // keys can be ANY value, even objects
```

Reach for `Map` when keys come from data (user IDs, URLs), when you add and remove entries a lot, or when keys aren't strings. A newer convenience, `getOrInsertComputed`, removes the "check, then set a default" dance:

```js
const groups = new Map();
for (const word of ['apple', 'avocado', 'banana']) {
  groups.getOrInsertComputed(word[0], () => []).push(word);
}
// groups → Map { 'a' => ['apple', 'avocado'], 'b' => ['banana'] }
```

(`getOrInsert` and `getOrInsertComputed` are part of ES2026. They're in current Node and evergreen browsers; check older targets.)

#### `Set`: Unique Values
```js
const tags = new Set(['js', 'core', 'js']);
tags.size;                          // → 2 (duplicates dropped)
tags.add('async');
tags.has('core');                   // → true

const unique = [...new Set([3, 1, 3, 2, 1])]; // → [3, 1, 2]  (dedupe an array)

const a = new Set(['js', 'css']);
const b = new Set(['js', 'html']);
a.union(b);                         // → Set { 'js', 'css', 'html' }
a.intersection(b);                  // → Set { 'js' }
a.difference(b);                    // → Set { 'css' }
```

#### `WeakMap` and `WeakSet`: Notes That Vanish
A **`WeakMap`** only accepts objects as keys and holds them *weakly*: if nothing else in your program references the key object, the garbage collector can remove it, and its entry disappears automatically. Think of it as sticky notes attached to objects: throw the object away and the note goes with it.

```js
const clickCounts = new WeakMap();
function trackClick(element) {
  clickCounts.set(element, (clickCounts.get(element) ?? 0) + 1);
}
// When an element is removed from the page and forgotten, its count can be freed too.
```

Use `WeakMap` to attach extra data to objects you don't own (DOM elements, library objects) without causing memory leaks. You can't loop over a `WeakMap` or check its size; that's the price of letting entries vanish.

> **Try It Yourself (3 mins):** Given `const visits = ['/home', '/about', '/home', '/blog', '/home']`, use a `Map` to count visits per page, then print the page with the most visits.

### 17. Errors, `try`/`catch`, and JSON

#### Why It Matters
Networks drop, users type nonsense, files go missing. Handling failure deliberately is the difference between "the app showed a helpful message" and "the app went white."

#### Throwing and Catching
```js
function parseXp(input) {
  const xp = Number(input);
  if (!Number.isInteger(xp) || xp < 0) {
    throw new RangeError(`XP must be a whole number >= 0, got "${input}"`);
  }
  return xp;
}

try {
  parseXp('lots');
} catch (err) {
  console.error(err.name, '-', err.message); // → RangeError - XP must be ...
} finally {
  console.log('runs either way');              // cleanup goes here
}
```

**Always throw `Error` objects** (or subclasses), never bare strings: `Error`s carry a **stack trace** that tells you which line threw. Built-in types you'll meet: `TypeError` (wrong kind of value, like calling `undefined`), `ReferenceError` (name doesn't exist), `RangeError`, and `SyntaxError`.

#### Custom Errors and `cause`
```js
class NotFoundError extends Error {
  constructor(what, options) {
    super(`${what} not found`, options);
    this.name = 'NotFoundError';
  }
}

try {
  try {
    throw new Error('row 42 missing');            // low-level failure
  } catch (err) {
    throw new NotFoundError('Quest 42', { cause: err }); // wrap it, keep the original
  }
} catch (err) {
  console.log(err instanceof NotFoundError);      // → true
  console.log(err.cause.message);                 // → 'row 42 missing'
}
```

The `cause` option lets you add context ("loading quest 42 failed") without losing the underlying reason.

#### Catch Where You Can Do Something
The most common mistake is the empty `catch {}`, which swallows the error and leaves you debugging silence. A simple policy:

- **Catch** where you can recover (retry, show a message, use a default).
- **Wrap and rethrow** where you can add useful context.
- **Let it bubble** everywhere else, up to one top-level handler that logs it.

#### JSON
**JSON** (JavaScript Object Notation) is the text format the web uses to send data. It looks like JavaScript object syntax with stricter rules: double-quoted keys and strings, no trailing commas, no comments, no functions, no `undefined`.

```js
const quest = { title: 'Ship it', xp: 50, due: new Date('2026-12-31') };

const text = JSON.stringify(quest);
// → '{"title":"Ship it","xp":50,"due":"2026-12-31T00:00:00.000Z"}'
JSON.stringify(quest, null, 2);      // pretty-printed with 2-space indent

const back = JSON.parse(text);
typeof back.due;                     // → 'string' (dates don't survive the round trip!)

try {
  JSON.parse("{ title: 'oops' }");   // not valid JSON (unquoted key, single quotes)
} catch (err) {
  console.error('Bad JSON:', err.message);
}
```

Remember: `JSON.parse` **throws** on bad input; dates become strings; `undefined` values and functions are silently dropped; and `BigInt` throws unless converted to a string first.

> **Try It Yourself (3 mins):** Run `JSON.stringify({ a: undefined, b: () => 1, c: NaN, d: [undefined] })` and explain each part of the output. (`NaN` becomes `null`, and `undefined` inside an array becomes `null` too.)

### 18. Dates, the Temporal API, and Regular Expressions

#### Dates: the Old `Date` Object
JavaScript's original `Date` (copied from Java in 1995) is famously awkward: months count from 0, objects are mutable, and time-zone handling is limited to "UTC" and "whatever the computer is set to."

```js
const d = new Date(2026, 11, 3);     // December 3, 2026 (11 = December!)
d.getMonth();                        // → 11
d.toISOString();                     // a UTC timestamp string
Date.now();                          // milliseconds since Jan 1, 1970 UTC
new Date('2026-12-03T09:00:00Z');    // parse ISO strings (the Z means UTC)
d.toLocaleDateString('en-US', { dateStyle: 'long' }); // → 'December 3, 2026'
```

**Rules that keep you out of trouble:** store and send timestamps in **UTC ISO format** (`2026-12-03T09:00:00Z`), convert to local time only for display, and use `Intl.DateTimeFormat` or `toLocaleString` for formatting.

#### Temporal: the Replacement
**Temporal** is the long-awaited modern date/time API. It reached **Stage 4** at TC39 in 2026 and is scheduled for the ES2027 edition. It already ships in Firefox (since version 139), Chrome and Edge (since 144), and Node 26; Safari support was still in progress as of this writing. Its objects are immutable, months start at 1, and it has separate types for separate ideas:

| Type | Means | Example |
|---|---|---|
| `Temporal.PlainDate` | A calendar date, no time or zone | a birthday |
| `Temporal.PlainTime` | A wall-clock time | "opens at 09:00" |
| `Temporal.ZonedDateTime` | An exact moment in a specific time zone | a meeting in `America/New_York` |
| `Temporal.Instant` | An exact moment, no zone | a log timestamp |
| `Temporal.Duration` | A length of time | "2 hours 30 minutes" |

```js
const today = Temporal.Now.plainDateISO();          // e.g. 2026-12-03
const deadline = Temporal.PlainDate.from('2026-12-31');
today.until(deadline).days;                         // days left this year
deadline.add({ months: 1 }).toString();             // → '2027-01-31'

const meeting = Temporal.ZonedDateTime.from(
  '2026-12-10T15:00[America/New_York]',
);
meeting.withTimeZone('Europe/London').toString();
// → '2026-12-10T20:00:00+00:00[Europe/London]'
```

**Pro Enough advice:** for new code on runtimes that have it (Node 26, modern Chrome, Edge and Firefox), use Temporal. For code that must also run in browsers without it, use the official polyfill (`@js-temporal/polyfill` or `temporal-polyfill`) or a small library like **date-fns**. Avoid the old **Moment.js** in new projects; its own maintainers recommend alternatives.

#### Regular Expressions in Ten Minutes
A **regular expression** (regex) is a tiny pattern language for matching text. Write it between slashes, with optional flags after:

| Pattern | Matches |
|---|---|
| `\d`, `\w`, `\s` | a digit, a word character (letter/digit/_), whitespace |
| `.` | any character (except newline) |
| `[abc]`, `[^abc]`, `[a-z]` | one of these, none of these, a range |
| `*`, `+`, `?`, `{2,4}` | 0+, 1+, 0 or 1, between 2 and 4 of the previous thing |
| `^`, `$` | start and end of the string (or line, with `m`) |
| `( )`, `(?<name> )` | capture group, named capture group |
| `a\|b` | a or b |
| flags `g`, `i`, `m`, `u`, `v` | global, case-insensitive, multiline, Unicode, Unicode sets |

```js
const zip = /^\d{5}$/;
zip.test('20850');                                  // → true
zip.test('2085');                                   // → false

const log = '2026-12-03 ERROR disk full; 2026-12-04 WARN slow';
const re = /(?<date>\d{4}-\d{2}-\d{2}) (?<level>[A-Z]+)/g;
for (const m of log.matchAll(re)) {
  console.log(m.groups.date, m.groups.level);       // → 2026-12-03 ERROR, then 2026-12-04 WARN
}

'Pro   Enough  Guide'.replace(/\s+/g, ' ');         // → 'Pro Enough Guide'
'a,b;c'.split(/[,;]/);                              // → ['a', 'b', 'c']

const userText = 'price (USD)?';
new RegExp(RegExp.escape(userText));                // safely match user input literally
```

**Pro Enough regex advice:** use regex for simple text formats, never to parse HTML. Test patterns at **regex101.com** (JavaScript flavor), and comment any regex longer than about 15 characters.

> [!CAUTION]
> **Validate emails gently.** No regex perfectly validates email addresses. Check for something like `/^[^\s@]+@[^\s@]+$/`, then confirm by actually sending an email. Overly strict patterns reject real users.

> **Try It Yourself (5 mins):** Write a regex that pulls every `#hashtag` out of `'Learning #javascript and #regex today #pro_enough'` using `matchAll`. Then use `Temporal.Now.plainDateISO()` to print how many days until next January 1.

---

## Part 3: Async JavaScript and the Browser

JavaScript runs your code on **one thread**, yet it handles thousands of network requests, timers and clicks without freezing. This part explains how, then puts that knowledge to work in the browser.

### 19. The Event Loop, Explained

#### Why It Matters
"Why did this log print in the wrong order?" and "why did the page freeze?" are both event-loop questions. You don't need the spec's details, just a clear mental model, and this section gives you one.

#### One Cook, Many Orders
Picture a restaurant with **one cook** (the JavaScript thread). The cook can only do one thing at a time. But the cook doesn't stand at the oven waiting for bread to bake. They put the bread in, set a timer, and move on to the next order. When the timer dings, a note goes on a rack, and the cook picks it up after finishing whatever they're doing *right now*.

Mapping that to JavaScript:

- **The call stack** is what the cook is doing right now. Functions run to completion; nothing interrupts them.
- **The runtime** (browser or Node) is the kitchen equipment: timers, network, disk. It does the waiting, in the background, outside your JavaScript.
- **The task queue** (also called the macrotask queue) is the rack of notes: "timer finished," "click happened," "data arrived."
- **The microtask queue** is a priority rack for promise callbacks. It gets emptied completely, every time the stack empties, before the next regular task.
- **The event loop** is the cook's habit: *finish the current job, clear every microtask, (in browsers) maybe repaint the screen, then grab the next task.*

```mermaid
flowchart TD
  S["Call stack: run current code to completion"] --> M{"Microtasks waiting?"}
  M -->|"yes"| MR["Run ALL microtasks: promise callbacks, queueMicrotask"]
  MR --> M
  M -->|"no"| R["Browser may render: style, layout, paint"]
  R --> T{"Tasks waiting?"}
  T -->|"yes"| TT["Take ONE task: timer, click, network event"]
  TT --> S
  T -->|"no"| W["Wait for the runtime to queue something"]
  W --> T
```

#### Prove It: the Ordering Puzzle
```js
console.log('1: script start');

setTimeout(() => console.log('5: timeout (task)'), 0);

Promise.resolve().then(() => console.log('3: promise (microtask)'));
queueMicrotask(() => console.log('4: queueMicrotask (microtask)'));

console.log('2: script end');
```

```text
1: script start
2: script end
3: promise (microtask)
4: queueMicrotask (microtask)
5: timeout (task)
```

Even with a delay of `0`, the timeout runs last: it's a task, and all microtasks go first. The synchronous code runs before *any* of them because the cook never interrupts the current job.

#### Why the Page Freezes
Because one job runs to completion, a slow synchronous loop blocks *everything*: clicks, rendering and timers all wait.

```js
const start = Date.now();
while (Date.now() - start < 3000) {} // busy-wait 3 seconds: the tab is frozen
```

Fixes, in order of preference: do less work (better algorithm, fewer DOM changes); break the work into chunks and yield to the **task queue** between them—for example with `await new Promise((r) => setTimeout(r, 0))` (or `await scheduler.yield()` in modern browsers, `setImmediate` in Node), **not** a bare `await Promise.resolve()`, which stays in the microtask queue and still blocks rendering; or move heavy computation to a **Web Worker** (browser) or **worker thread** (Node), which runs on a separate thread and messages results back.

#### Callbacks: the Original Async Style
Before promises, async APIs took a **callback**, a function to call when the work finished. Node's classic convention passes the error first:

```js
import { readFile } from 'node:fs';

readFile('notes.txt', 'utf8', (err, text) => {
  if (err) {
    console.error('could not read:', err.message);
    return;
  }
  console.log(text.length, 'characters');
});
console.log('this prints first');
```

Callbacks work, but chaining several dependent steps nests deeper and deeper ("**callback hell**"), and errors must be checked by hand at every level. Promises (next section) fixed both problems, and every modern API now returns promises. Events are the one place callbacks remain the right tool (`addEventListener`).

> **Try It Yourself (4 mins):** Add `setTimeout(() => console.log('6: second timeout'), 0)` and a `.then` *inside* the first `setTimeout` callback to the ordering puzzle. Predict the order, then run it. (Microtasks queued during a task run right after that task.)

### 20. Promises and `async`/`await`

#### Why It Matters
Every network request, file read and database query in modern JavaScript returns a **promise**. `async`/`await` lets you write promise code that reads top to bottom like normal code, and it's what you'll write 95% of the time.

#### Promises: an IOU for a Future Value
A **promise** is an object representing a result that isn't ready yet. Think of the buzzer a restaurant hands you: right now it's just a buzzer, but it will eventually either buzz (your food is ready) or flash red (they ran out). A promise is always in one of three states:

```mermaid
stateDiagram-v2
  [*] --> Pending
  Pending --> Fulfilled: "resolve(value)"
  Pending --> Rejected: "reject(error)"
  Fulfilled --> [*]
  Rejected --> [*]
```

Once a promise settles (fulfilled or rejected), it never changes again. You react to it with `.then` and `.catch`:

```js
fetch('https://api.github.com/repos/nodejs/node')
  .then((res) => res.json())
  .then((repo) => console.log(repo.full_name, repo.stargazers_count))
  .catch((err) => console.error('failed:', err.message))
  .finally(() => console.log('done either way'));
```

#### `async`/`await`: Promises That Read Like Normal Code
Mark a function `async` and you can `await` any promise inside it. `await` pauses *that function* (not the whole program; the cook moves on to other orders) until the promise settles, then hands you the value or throws the error.

```js
async function repoStars(name) {
  const res = await fetch(`https://api.github.com/repos/${name}`);
  if (!res.ok) throw new Error(`GitHub said ${res.status}`);
  const repo = await res.json();
  return repo.stargazers_count;
}

try {
  const stars = await repoStars('nodejs/node');   // top-level await works in ESM
  console.log(`${stars} stars`);
} catch (err) {
  console.error('could not load:', err.message);
}
```

Two facts that clear up a lot of confusion: **an `async` function always returns a promise**, even if you `return 5` (callers get a promise of 5), and **`try`/`catch` works with `await`** exactly as it does with synchronous code.

#### Run Things in Parallel, Not in Line
The most common performance mistake with `await` is waiting for independent things one at a time:

```js
const sleep = (ms, value) => new Promise((resolve) => setTimeout(() => resolve(value), ms));

// Slow: about 2 seconds, one after the other
const a = await sleep(1000, 'a');
const b = await sleep(1000, 'b');

// Fast: about 1 second, both at once
const [c, d] = await Promise.all([sleep(1000, 'c'), sleep(1000, 'd')]);
```

The promise combinators:

| Combinator | Settles when | Use it for |
|---|---|---|
| `Promise.all([...])` | all fulfill (or the first rejects) | "I need every result" |
| `Promise.allSettled([...])` | all settle, success or failure | "Try them all, report what worked" |
| `Promise.race([...])` | the first one settles | timeouts (though `AbortSignal.timeout` is nicer, Section 21) |
| `Promise.any([...])` | the first one *fulfills* | "whichever mirror answers first" |

That `sleep` helper also shows how to make your own promise: `new Promise((resolve, reject) => ...)` wraps a callback-style API. You'll rarely need it, because most APIs return promises already; Node even ships promise versions of timers (`node:timers/promises`) and the file system (`node:fs/promises`).

#### Unhandled Rejections
If a promise rejects and nobody catches it, you get an **unhandled rejection**. Browsers log it to the console; **Node crashes the process** by default. That's deliberate: a silently ignored failure is worse than a loud one. The usual cause is a missing `await`:

```js
async function save() {
  throw new Error('disk full');
}

save();          // no await, no .catch: unhandled rejection
await save();    // now the error throws here, where try/catch can see it
```

Linters can catch these "floating promises" for you (TypeScript-aware ESLint rules especially). Section 38 has the full debugging recipe.

> **Try It Yourself (5 mins):** Write `async function slowDouble(n)` that waits 500 ms (use `sleep`) and returns `n * 2`. Time `[1, 2, 3]` processed in a `for...of` loop with `await`, then with `Promise.all(nums.map(slowDouble))`, using `console.time`.

### 21. `fetch`, Timers, and `AbortController`

#### `fetch`: the Universal HTTP Client
`fetch` is built into browsers, Node, Deno and Bun, so the same code works everywhere. A full request-and-check:

```js
async function createQuest(title, xp) {
  const res = await fetch('https://api.example.com/quests', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ title, xp }),
  });

  if (!res.ok) {                                // fetch does NOT throw on 404 or 500!
    throw new Error(`HTTP ${res.status} ${res.statusText}`);
  }
  return res.json();                            // also: res.text(), res.blob()
}
```

The single most important `fetch` fact: **it only rejects on network failure** (no connection, DNS failure, CORS block). An HTTP error like `404` or `500` is a *successful* fetch of an error page, so always check `res.ok` (true for status 200–299). Every API wrapper you write should do this once, in one place, like Quest Log's `request` helper in Section 33.

Useful extras: `new URL('/quests?done=true', 'https://api.example.com')` and `URLSearchParams` build URLs with correct escaping; `res.headers.get('content-type')` reads response headers.

#### Timers
```js
const id = setTimeout(() => console.log('once, after ~1s'), 1000);
clearTimeout(id);                               // cancel before it fires

const tick = setInterval(() => console.log('every ~2s'), 2000);
clearInterval(tick);
```

Delays are a *minimum*, not a promise: a timer fires once the delay has passed *and* the thread is free (Section 19). Browsers also slow timers in background tabs to save battery. For animation, use `requestAnimationFrame(callback)`, which runs right before the browser paints the next frame.

#### `AbortController`: Cancelling Async Work
Users change their minds: they type another letter in a search box, close a dialog, navigate away. **`AbortController`** lets you cancel a `fetch` (and many other APIs) that's still in flight:

```js
const controller = new AbortController();

const request = fetch('https://api.example.com/search?q=closures', {
  signal: controller.signal,
});

controller.abort();                             // cancel it

try {
  await request;
} catch (err) {
  if (err.name === 'AbortError') console.log('cancelled, no problem');
  else throw err;
}
```

Two shortcuts you'll use often:

```js
// Give up after 5 seconds
const res = await fetch('https://api.example.com/slow', {
  signal: AbortSignal.timeout(5000),            // rejects with a TimeoutError
});

// Remove several event listeners at once
const ctrl = new AbortController();
window.addEventListener('resize', onResize, { signal: ctrl.signal });
window.addEventListener('scroll', onScroll, { signal: ctrl.signal });
ctrl.abort();                                   // both listeners removed
```

A common real-world pattern is **"cancel the previous request"** for search-as-you-type: keep the last controller in a variable, abort it whenever a new keystroke arrives, and start a fresh request. That prevents slow, outdated responses from overwriting newer ones.

> **Try It Yourself (4 mins):** In Node or the console, run `await fetch('https://httpbin.org/delay/3', { signal: AbortSignal.timeout(1000) })` and read the error name. Then change the timeout to 5000 and confirm it succeeds. (httpbin.org is a public testing service; if it's down, any slow URL works.)

### 22. The DOM and Events (and Delegation)

#### Why It Matters
The **DOM** (Document Object Model) is the browser's live, in-memory tree of your page. Every button, paragraph and input is an object you can find, read, change, create and remove from JavaScript. This is the core skill that every frontend framework is built on, so learning it directly pays off whichever framework you use later.

#### Finding Elements
```js
const list = document.querySelector('#quests');           // first match, CSS selector syntax
const items = document.querySelectorAll('#quests li');   // all matches (a NodeList)
for (const li of items) console.log(li.textContent);
const row = list.querySelector('li.done');               // search within an element
```

`querySelector` uses the same selectors as CSS (`#id`, `.class`, `tag`, `[attr="x"]`, `ul > li`), so there's nothing new to learn.

#### Changing the Page
```js
const heading = document.querySelector('h1');
heading.textContent = 'Quest Log';               // set text (safe: never parsed as HTML)
heading.classList.add('glow');                   // also: remove, toggle, contains
heading.dataset.level = '3';                      // writes the data-level="3" attribute
heading.setAttribute('aria-live', 'polite');
heading.hidden = true;                            // hide it

const li = document.createElement('li');          // build new elements
li.textContent = 'Write tests';
list.append(li);                                  // add at the end (prepend for start)
li.remove();                                      // take it out
list.replaceChildren();                           // empty the list in one call
```

**`textContent` vs. `innerHTML`:** `textContent` treats the value as plain text. `innerHTML` parses it as HTML, which is fine for strings *you* wrote but dangerous with anything a user typed (that's XSS, Section 36). Default to `textContent` and `createElement`.

#### Events
```js
const button = document.querySelector('#save');

button.addEventListener('click', (event) => {
  console.log('clicked', event.currentTarget);   // the element the listener is on
});

document.addEventListener('keydown', (event) => {
  if (event.key === 'Escape') console.log('close the dialog');
});
```

Common events: `click`, `input` (every keystroke in a field), `change` (a field's value committed), `submit` (form), `keydown`, `focus`/`blur`, and `DOMContentLoaded` (page parsed). Call `event.preventDefault()` to stop the browser's default behavior, such as following a link or reloading the page on form submit.

#### How Events Travel: Capture and Bubble
When you click a `<button>` inside an `<li>` inside a `<ul>`, the click doesn't only happen on the button. The event travels **down** from the document to the button (the **capture** phase), then **bubbles back up** through every ancestor. Listeners normally run during the bubble phase, so the `<ul>` hears about every click inside it.

```mermaid
flowchart TD
  D["document"] -->|"1. capture"| U["ul#quests"]
  U -->|"2. capture"| L["li"]
  L -->|"3. capture"| B["button: the target"]
  B -.->|"4. bubble"| L
  L -.->|"5. bubble: delegated listener on ul runs next"| U
  U -.->|"6. bubble"| D
```

#### Event Delegation: One Listener for Many Elements
Bubbling enables a powerful pattern. Instead of attaching a listener to every row (and re-attaching whenever rows are added), put **one listener on the parent** and check what was clicked:

```js
const list = document.querySelector('#quests');

list.addEventListener('click', (event) => {
  const button = event.target.closest('button.delete');  // nearest matching ancestor (or itself)
  if (!button) return;                                    // click was somewhere else
  const id = button.closest('li').dataset.id;
  console.log('delete quest', id);
});
```

`event.target` is the exact element clicked (maybe an icon inside the button), `event.currentTarget` is where the listener lives, and `closest()` walks up from the target to find the element you care about. Delegation means rows added later "just work," and one listener uses less memory than hundreds. Quest Log uses exactly this pattern.

> **Try It Yourself (5 mins):** Open any page with a list of links, then in the console run:
> ```js
> document.body.addEventListener('click', (e) => {
>   const a = e.target.closest('a');
>   if (a) { e.preventDefault(); console.log('would go to', a.href); }
> });
> ```
> Click some links. You just intercepted every link on the page with one listener. Reload to undo it.

### 23. Forms and `localStorage`

#### Forms: Let the Browser Do the Work
Beginners often rebuild what HTML forms already do. A real `<form>` gives you Enter-to-submit, built-in validation, accessibility and mobile keyboards for free:

```html
<form id="signup">
  <label for="email">Email</label>
  <input id="email" name="email" type="email" required />

  <label for="age">Age</label>
  <input id="age" name="age" type="number" min="13" max="120" />

  <button type="submit">Sign up</button>
</form>
```

```js
const form = document.querySelector('#signup');

form.addEventListener('submit', async (event) => {
  event.preventDefault();                     // stop the full-page reload
  const data = new FormData(form);            // reads every named field
  const email = data.get('email');            // always a string (or null)
  const age = Number(data.get('age'));        // convert explicitly
  const payload = Object.fromEntries(data);   // { email: '...', age: '...' }
  console.log(email, age, payload);
});
```

Notes:

- **Every field needs a `name`** to show up in `FormData`, and every input needs a `<label>` (Section 24).
- Attributes like `required`, `type="email"`, `min`, `maxlength` and `pattern` give you validation and error bubbles with zero JavaScript. `form.reportValidity()` triggers them manually.
- **Client-side validation is a convenience, not security.** Anyone can bypass it with dev tools or `curl`. Always validate again on the server (Quest Log's API does).

#### `localStorage`: a Tiny Key–Value Store
`localStorage` saves strings in the browser, per site, and keeps them across reloads and restarts:

```js
const prefs = { theme: 'dark', fontSize: 16 };
localStorage.setItem('prefs', JSON.stringify(prefs));       // strings only: serialize objects

const saved = JSON.parse(localStorage.getItem('prefs') ?? '{}'); // null if missing
localStorage.removeItem('prefs');
```

Good for: UI preferences, a draft the user is typing, "don't show this tip again." Limits: roughly 5 MB per site, strings only, and synchronous, so large reads can stutter the page. `sessionStorage` has the same API but clears when the tab closes. For bigger or structured data, browsers have **IndexedDB** (most people use it through a small wrapper library like `idb-keyval`).

> [!WARNING]
> **Never put secrets in `localStorage`.** Any JavaScript on the page can read it, including a malicious third-party script or an XSS payload. Authentication sessions belong in `HttpOnly` cookies that JavaScript can't read (Section 36).

> **Try It Yourself (5 mins):** Make a tiny HTML page with a `<textarea>`. On every `input` event, save its value to `localStorage`; on page load, restore it. Type something, reload, and watch it survive. Check the **Application** tab in Chrome dev tools (Storage in Firefox) to see the saved key.

### 24. How Browsers Render, and Accessibility Basics

#### The Rendering Pipeline
When your JavaScript changes the page, the browser has to turn that change into pixels. It works in stages, roughly:

```mermaid
flowchart TD
  H["HTML to DOM"] --> ST["Style: match CSS rules"]
  C["CSS to CSSOM"] --> ST
  ST --> LA["Layout: sizes and positions"]
  LA --> PA["Paint: fill in pixels"]
  PA --> CO["Composite: stack layers on screen"]
  JS["Your JavaScript changes"] --> ST
```

The earlier in the pipeline a change lands, the more work follows it: changing a `transform` or `opacity` can skip straight to compositing (smooth, GPU-friendly), while changing a `width`, `top` or font size forces layout for everything it affects.

Practical habits:

- **Batch DOM changes.** Build rows, then insert them in one go (`replaceChildren(...rows)` or a `DocumentFragment`), rather than touching the live page in a loop.
- **Don't read layout right after writing it in a loop.** Reading `offsetHeight` forces the browser to calculate layout *now*; alternating writes and reads ("layout thrashing") is a classic jank cause.
- **Animate `transform` and `opacity`,** not `top`/`left`/`width`.
- **Load scripts without blocking.** `<script type="module">` is deferred automatically; it runs after the HTML is parsed.
- **Measure, don't guess.** The **Performance** tab in dev tools records exactly where time goes, and **Lighthouse** (built into Chrome dev tools) audits load speed, accessibility and best practices in one click.

#### Accessibility (a11y): Building for Everyone
**Accessibility** means people can use your site with a keyboard, a screen reader, zoom, voice control or reduced motion. It's a legal requirement for many organizations, and it's also simply better engineering: accessible markup is more robust, more testable, and better for search engines. The good news is that most of it comes from using the right HTML elements.

The Pro Enough checklist:

1. **Use real elements.** A `<button>` is focusable, works with Enter and Space, and announces itself to screen readers. A `<div onclick>` does none of that. Same for `<a href>` (navigation), `<form>`, `<label>`, `<nav>`, `<main>` and headings in order (`h1`, then `h2`).
2. **Label every input.** `<label for="title">` connected to `<input id="title">`. A placeholder is not a label.
3. **Text alternatives.** Every meaningful `<img>` gets `alt="what it shows"`; decorative images get `alt=""`. Icon-only buttons get an `aria-label`.
4. **Keyboard test.** Put your mouse away and use Tab, Shift+Tab, Enter, Space and Escape. Can you reach and operate everything? Can you *see* where focus is? (Never remove focus outlines without replacing them; `:focus-visible` styles them nicely.)
5. **Announce changes.** When something updates without a page load (an error message, a score), put it in an element with `role="alert"` or `aria-live="polite"` so screen readers read it out.
6. **Color contrast.** Aim for at least 4.5:1 for body text, and never use color alone to convey meaning (add an icon or text).

**ARIA** (Accessible Rich Internet Applications) attributes add accessibility information to custom widgets. The first rule of ARIA, from its own authors, is to prefer native HTML elements when they exist. Reach for ARIA only to fill genuine gaps.

> [!TIP]
> **Free tools:** Lighthouse's accessibility audit, the **Accessibility** pane in dev tools (shows what a screen reader "sees"), and the free axe DevTools extension. Turn on VoiceOver (macOS: `Cmd+F5`) or NVDA (Windows, free) for five minutes on your own site; it's eye-opening.

> **Try It Yourself (5 mins):** Open a site you use often, unplug or ignore your mouse, and try to complete one task with only the keyboard. Then run Lighthouse's accessibility audit on it and read the top three findings.

---

## Part 4: The Everyday Toolbelt

The language is only half the job. This part covers the tools every JavaScript project uses: package managers, a dev server and bundler, a linter and formatter, tests, TypeScript, and the basics of writing a Node backend.

### 25. npm, pnpm, `package.json`, Lockfiles and Semver

#### Why It Matters
Almost no JavaScript project is written from scratch. You'll install packages for web frameworks, testing, dates and much more. Knowing how dependencies are declared, locked and updated keeps your project reproducible, and keeps you out of "works on my machine."

#### `package.json`: the Project's ID Card
```json
{
  "name": "quest-log",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "test": "node --test",
    "start": "node server/index.js"
  },
  "dependencies": {
    "hono": "^4.13.0"
  },
  "devDependencies": {
    "vite": "^8.4.0"
  }
}
```

- **`dependencies`** are needed to *run* the app; **`devDependencies`** are needed only to *build and test* it (bundlers, linters, test runners).
- **`scripts`** are named shortcuts: `npm run dev`, `npm test`, `npm start`. They run with `node_modules/.bin` on the `PATH`, so you can call installed tools by name.
- **`"private": true`** stops you from accidentally publishing an app to the public registry.

#### The Commands You'll Actually Use
```bash
npm install                 # install everything listed (alias: npm i)
npm install hono            # add a dependency
npm install -D vitest       # add a dev dependency
npm uninstall hono
npm run dev                 # run a script
npm outdated                # what has newer versions?
npm update                  # update within your allowed ranges
npx eslint .                # run a package's command (installs temporarily if missing)
npm ci                      # clean, exact install from the lockfile (use in CI and deploys)
```

#### Semver: What `^4.13.0` Means
Packages use **semantic versioning**: `MAJOR.MINOR.PATCH`.

| Bump | Example | Promise |
|---|---|---|
| PATCH | 4.13.0 → 4.13.1 | Bug fixes only |
| MINOR | 4.13.0 → 4.14.0 | New features, nothing breaks |
| MAJOR | 4.13.0 → 5.0.0 | Breaking changes; read the upgrade guide |

Version **ranges** in `package.json`:

| Range | Allows |
|---|---|
| `^4.13.0` (npm's default) | `>=4.13.0 <5.0.0`: minor and patch updates |
| `~4.13.0` | `>=4.13.0 <4.14.0`: patch updates only |
| `4.13.0` | exactly that version |

Semver is a *promise* made by humans, and humans sometimes break it. That's why lockfiles exist.

#### Lockfiles: the Exact Recipe
`package-lock.json` (npm) or `pnpm-lock.yaml` (pnpm) records the **exact** version of every package, including the dependencies of your dependencies (often hundreds). **Commit your lockfile.** It guarantees your teammate, your CI server and your production deploy install the identical tree. `npm ci` installs strictly from it and fails if it doesn't match `package.json`, which is exactly what you want on a build server.

Never commit `node_modules/` itself; put it in `.gitignore` (the Pro Enough Guide to Git & GitHub covers ignore files).

#### npm vs. pnpm vs. Yarn vs. Bun
- **npm** ships with Node. It's the safe default, and it's what this guide uses.
- **pnpm** stores each package version once on disk and links it into projects, so installs are fast and use far less space. It's strict about undeclared dependencies, which catches real bugs, and it has excellent **workspaces** (many packages in one repo). Many teams have switched to it. Install it with `npm install -g pnpm` (or pnpm's standalone installer; Node stopped bundling Corepack in Node 25, so `corepack enable pnpm` now requires `npm install -g corepack` first).
- **Yarn** was the popular alternative for years and is still common in existing codebases.
- **Bun** includes a very fast npm-compatible installer (`bun install`).

All of them read the same `package.json` and the same registry. Pick one per project and stick with it; mixing lockfiles causes confusion.

> [!IMPORTANT]
> **Install scripts are code you didn't read.** Packages can include `postinstall` scripts that run on your machine during install, which is how several large npm supply-chain attacks spread in 2025 and 2026. pnpm (since v10) and npm (since v12) no longer run dependencies' install scripts unless you approve the package. When a tool asks you to allow one, check what the package is first. Section 36 covers supply-chain safety.

> **Try It Yourself (4 mins):** In your playground, run `npm install dayjs`, open `package-lock.json` and find its entry, then run `npm ls` and `npm outdated`. Finally run `npm uninstall dayjs` and confirm it's gone from both files.

### 26. Vite, ESLint and Prettier

#### Vite: the Dev Server and Bundler
Browsers can load ES modules directly, so why use a tool at all? Because real projects want instant reload while you work, imports of npm packages by bare name (`import { x } from 'some-lib'`), CSS and asset handling, and an optimized, minified bundle for production. **Vite** (French for "fast," pronounced "veet") does all of that with almost no configuration, and it has become the default build tool across most of the ecosystem: Vue, Svelte, Solid, Astro and many React setups use it under the hood.

```bash
npm create vite@latest my-app -- --template vanilla   # also: vanilla-ts, react, vue, svelte...
cd my-app
npm install
npm run dev          # dev server at http://localhost:5173 with instant hot reload
npm run build        # optimized files in dist/
npm run preview      # serve dist/ locally to check the production build
```

In development, Vite serves your source files nearly as-is and only transforms what the browser requests, so it starts in milliseconds even on big projects. For production, it bundles, tree-shakes (removes unused code) and minifies into a few hashed files in `dist/`. Current Vite releases use **Rolldown**, a Rust-based bundler, for both, which made production builds dramatically faster.

Configuration lives in `vite.config.js`. The setting you'll use first is a **dev proxy**, which forwards API calls to your backend so the browser sees one origin and you avoid CORS headaches (Section 36):

```js
import { defineConfig } from 'vite';

export default defineConfig({
  server: {
    proxy: { '/api': 'http://localhost:3000' },
  },
});
```

**Environment variables in Vite:** only variables prefixed with `VITE_` (from `.env` files) are exposed to browser code, as `import.meta.env.VITE_SOMETHING`. Anything you put there ends up in the public bundle, so **never put secrets in `VITE_` variables**.

#### ESLint: Catching Bugs Before They Run
A **linter** reads your code and flags likely mistakes: unused variables, undefined names, unreachable code, `==` where you meant `===`, missing `await`. **ESLint** is the standard. Current versions use a single JavaScript config file, the **flat config**:

```bash
npm install -D eslint @eslint/js globals
```

```js
// eslint.config.js
import js from '@eslint/js';
import globals from 'globals';

export default [
  { ignores: ['dist/'] },
  js.configs.recommended,
  {
    files: ['src/**/*.js'],
    languageOptions: { globals: globals.browser },
  },
  {
    files: ['server/**/*.js', 'test/**/*.js', '*.config.js'],
    languageOptions: { globals: globals.node },
  },
];
```

Run it with `npx eslint .` (or `npx eslint . --fix` for auto-fixable issues), and install the ESLint extension in your editor so problems show as you type. For TypeScript projects, add `typescript-eslint`. (You'll still see old `.eslintrc` files in older projects; that format is gone from current ESLint.) A newer alternative is **Biome**, a fast Rust tool that lints *and* formats in one binary; **Oxlint** is another speedy linter. Both are worth knowing about; ESLint remains the most common.

#### Prettier: Stop Arguing About Formatting
**Prettier** reformats your code into one consistent style automatically: indentation, quotes, line breaks, trailing commas. The point isn't that its style is perfect; it's that the team never debates formatting in code review again.

```bash
npm install -D prettier
echo '{ "singleQuote": true, "printWidth": 100 }' > .prettierrc.json
npx prettier --write .      # format everything
npx prettier --check .      # CI-friendly: fail if anything is unformatted
```

Turn on **format on save** in your editor and forget about it. The division of labor: **Prettier owns formatting, ESLint owns correctness.** Don't configure ESLint formatting rules that fight Prettier.

> **Try It Yourself (6 mins):** Scaffold a vanilla Vite app, run `npm run dev`, and edit `src/main.js` while watching the browser update instantly. Then add ESLint with the config above, add `let unused = 1;` to a file, and run `npx eslint .` to see the warning.

### 27. Testing and Debugging

#### Why Test?
Tests are code that checks your code. They let you change things without fear: refactor a function, upgrade a library, and know within seconds whether you broke something. You don't need 100% coverage to be pro enough; you need tests on the logic that matters and on bugs you've already fixed once.

#### Node's Built-in Test Runner
Node ships a complete test runner, no install needed:

```js
// test/xp.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { levelFor } from '../src/xp.js';

test('level 1 at 0 XP', () => {
  assert.equal(levelFor(0), 1);
});

test('levels up every 100 XP', () => {
  assert.equal(levelFor(100), 2);
  assert.equal(levelFor(250), 3);
});

test('async code works too', async () => {
  const value = await Promise.resolve(42);
  assert.equal(value, 42);
});
```

```bash
node --test                     # finds *.test.js files (and similar patterns) and runs them
node --test --watch             # re-run on save
node --test --experimental-test-coverage   # coverage report
```

The `assert/strict` functions you'll use most: `equal`, `deepEqual` (compares object contents), `match` (regex), `throws` and `rejects` (expect an error). The built-in runner is ideal for backend code, libraries and scripts: zero dependencies, fast, always there.

#### Vitest: Tests That Speak Vite
**Vitest** is the go-to test framework for Vite-based projects. It reuses your Vite config (so imports, aliases and CSS work the same as in your app), has a Jest-compatible API that many tutorials use, and a superb watch mode:

```bash
npm install -D vitest
```

```js
// src/xp.test.js
import { describe, it, expect } from 'vitest';
import { totalXp } from './xp.js';

describe('totalXp', () => {
  it('counts only finished quests', () => {
    expect(totalXp([{ xp: 10, done: true }, { xp: 50, done: false }])).toBe(10);
  });
});
```

`npx vitest` runs in watch mode; `npx vitest run` runs once (for CI). For code that touches the DOM, Vitest can run tests in a simulated DOM (`jsdom` or `happy-dom`) or in a real browser. For full end-to-end tests that click through your actual app in real browsers, **Playwright** is the current favorite.

**Which one?** Node's runner for backend and plain logic, Vitest for anything going through Vite. Quest Log uses both, which is a realistic setup.

#### Debugging: Stop Guessing
`console.log` debugging is fine and everyone does it. But a **debugger** lets you pause code at any line and look at *every* variable, which is faster once the bug is not obvious.

- **In the browser:** open the **Sources** tab, click a line number to set a **breakpoint**, and trigger the code. Execution pauses; hover over variables, inspect the **Scope** panel and the **Call Stack**, then use Step Over / Step Into / Resume. You can also type `debugger;` in your code to pause there whenever dev tools are open.
- **In Node:** run `node --inspect-brk server/index.js`, then open `chrome://inspect` in Chrome and click **inspect**: you get the same dev tools for your server code. Even easier: VS Code's **JavaScript Debug Terminal** attaches automatically to any `node` command you run in it.
- **Network bugs:** the **Network** tab shows the exact request, headers, status and response body. Half of "my code is broken" turns out to be "the server sent something different than I expected."

> [!TIP]
> **Conditional breakpoints** (right-click a line number) pause only when an expression is true, like `quest.id === 42`. They're the cure for "the bug only happens on the 500th iteration."

> **Try It Yourself (5 mins):** Write a function with an off-by-one bug (say, `for (let i = 0; i <= arr.length; i++)` summing an array). Run it in the VS Code JavaScript Debug Terminal or with `node --inspect-brk`, set a breakpoint inside the loop, and watch `i` and `arr[i]` until you see the `undefined`.

### 28. TypeScript: Why, and How to Adopt It Gradually

#### Why It Matters
**TypeScript** is JavaScript with type annotations. A type checker reads them and catches mistakes *before* the code runs: passing a string where a number belongs, misspelling a property, forgetting that something might be `undefined`. It's now the default for most professional JavaScript work, and job listings that say "JavaScript" usually mean "and TypeScript."

The key idea: **TypeScript is a layer on top of JavaScript, not a different language.** Every JavaScript skill in this guide carries over unchanged. Types are erased before the code runs; at runtime it's plain JavaScript.

#### The Basics in One Screen
```ts
// quest.ts
type Quest = {
  id: number;
  title: string;
  xp: 10 | 25 | 50;              // a union of literal values
  done: boolean;
  tags?: string[];               // optional property
};

function totalXp(quests: Quest[]): number {
  return quests.filter((q) => q.done).reduce((sum, q) => sum + q.xp, 0);
}

const q: Quest = { id: 1, title: 'Learn types', xp: 25, done: false };
// const bad: Quest = { id: 2, title: 'Oops', xp: 30, done: false };
//   error: Type '30' is not assignable to type '10 | 25 | 50'.

function findQuest(quests: Quest[], id: number): Quest | undefined {
  return quests.find((x) => x.id === id);
}
const found = findQuest([q], 1);
// found.title;        // error: 'found' is possibly 'undefined'
found?.title;          // fine
```

Most of the time you don't write types at all: TypeScript **infers** them (`const n = 5` is a `number`). You annotate function parameters, return values when it helps readability, and the shapes of your data. Other things you'll meet early: `interface` (similar to `type` for object shapes), generics like `Array<T>` and `Promise<T>`, and `unknown` (the safe version of `any`; you must check it before using it).

#### Adopting It Incrementally
You don't have to convert a project in one weekend:

1. **Get type checking in plain JavaScript first.** Add `// @ts-check` at the top of a `.js` file and VS Code starts reporting type errors using inference and JSDoc comments like `/** @param {number} xp */`.
2. **Add a `tsconfig.json`** with `"allowJs": true` and `"checkJs": true` so `tsc` checks the JavaScript files too, then turn on `"strict": true` once the error count is manageable.
3. **Rename files to `.ts` one at a time,** starting with the leaf modules (pure helpers with no imports), then work inward.
4. **Run the checker in CI** (`npx tsc --noEmit`) so errors can't sneak back in.

For new projects, just start in TypeScript: `npm create vite@latest my-app -- --template vanilla-ts`.

#### Running TypeScript Directly in Node
Node can now run `.ts` files directly using **type stripping**: it removes the type annotations and runs what's left, without type checking. It's enabled by default (since Node 23.6 and 22.18) and was marked **stable** in Node 25.2 and 24.12.

```bash
node quest.ts                     # just works on current Node
npx tsc --noEmit                  # type checking is still a separate step
```

Limits to know: Node only strips *erasable* syntax, so TypeScript features that generate code (like `enum` and parameter properties) need the `--experimental-transform-types` flag or should be avoided; Node ignores `tsconfig.json` (no path aliases); and you must write type-only imports as `import type { Quest } from './quest.ts'`, with the `.ts` extension. In `tsconfig.json`, set `"noEmit": true`, `"allowImportingTsExtensions": true` (so `tsc` allows `.ts` extensions in imports instead of failing with TS5097), `"erasableSyntaxOnly": true`, and `"verbatimModuleSyntax": true` so the compiler keeps your code compatible with Node's type stripping. Deno and Bun also run TypeScript directly.

The TypeScript compiler itself was rewritten in Go for speed, and that native version shipped as **TypeScript 7**, so type checking even large projects is now much faster than it used to be.

> **Try It Yourself (5 mins):** Save the `quest.ts` example, run `node quest.ts` (add a `console.log(totalXp([q]))` first), then uncomment the `bad` line and run it again: Node still runs it, because it doesn't type-check. Now run `npx -p typescript tsc --noEmit --strict quest.ts` and read the error. That's the division of labor.

### 29. Node Backends: `http`, Hono and Express, Env Vars, Files and Streams

#### Why It Matters
Most JavaScript developers eventually write an API: a server that receives HTTP requests and sends back JSON. Node makes that approachable, and the concepts (routes, handlers, status codes, environment config) are the same in every backend language.

#### The Raw `http` Module
Node can serve HTTP with no packages at all:

```js
// server.js
import { createServer } from 'node:http';

const server = createServer((req, res) => {
  if (req.method === 'GET' && req.url === '/api/health') {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ ok: true }));
    return;
  }
  res.writeHead(404, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ error: 'not found' }));
});

server.listen(3000, () => console.log('http://localhost:3000'));
```

It's worth writing once so you see there's no magic. But routing URLs, parsing JSON bodies and handling errors by hand gets tedious fast, which is why frameworks exist.

#### Hono and Express
**Express** has been the classic Node web framework for over a decade; its long-awaited version 5 is now the current release, and an enormous amount of tutorials and production code use it. **Hono** is the modern, lightweight choice: tiny, fast, built on web-standard `Request`/`Response` objects, and it runs unchanged on Node, Deno, Bun and edge platforms like Cloudflare Workers. Both are good; Quest Log uses Hono.

```js
// Hono (npm install hono @hono/node-server)
import { Hono } from 'hono';
import { serve } from '@hono/node-server';

const app = new Hono();
app.get('/api/hello/:name', (c) => c.json({ hello: c.req.param('name') }));
app.post('/api/echo', async (c) => c.json(await c.req.json(), 201));

serve({ fetch: app.fetch, port: 3000 });
```

```js
// Express 5 (npm install express)
import express from 'express';

const app = express();
app.use(express.json());                       // parse JSON bodies
app.get('/api/hello/:name', (req, res) => res.json({ hello: req.params.name }));
app.post('/api/echo', (req, res) => res.status(201).json(req.body));

app.listen(3000);
```

Same ideas, slightly different spelling. Other frameworks you'll hear about: **Fastify** (fast, schema-focused), **NestJS** (structured, Angular-style, popular in enterprises), and the server parts of meta-frameworks like Next.js (Section 37).

#### Environment Variables
Configuration that changes between laptop and production (ports, database paths, API keys) belongs in **environment variables**, not in code:

```js
const port = Number(process.env.PORT ?? 3000);
const apiKey = process.env.WEATHER_API_KEY;     // undefined if not set
if (!apiKey) throw new Error('WEATHER_API_KEY is not set');
```

Node can load a `.env` file itself, no package needed:

```bash
# .env  (add it to .gitignore and never commit it!)
PORT=3000
WEATHER_API_KEY=fake-key-for-local-dev
```
```bash
node --env-file=.env server.js              # fails if the file is missing
node --env-file-if-exists=.env server.js    # optional file
```

Commit a `.env.example` with placeholder values so teammates know which variables to set.

#### The File System
```js
import { readFile, writeFile, mkdir, readdir } from 'node:fs/promises';
import path from 'node:path';

const dir = path.join(import.meta.dirname, 'data'); // folder of THIS file
await mkdir(dir, { recursive: true });
await writeFile(path.join(dir, 'notes.txt'), 'hello\n');
const text = await readFile(path.join(dir, 'notes.txt'), 'utf8');
console.log(text, await readdir(dir));
```

Use the `node:fs/promises` versions with `await`. Build paths with `path.join` rather than string gluing (it handles slashes on every OS), and use `import.meta.dirname` when you mean "relative to this file" rather than "relative to wherever someone ran the command."

#### Streams: Data in Pieces
Reading a 4 GB log file with `readFile` loads all 4 GB into memory. **Streams** process data in chunks as it flows, like drinking from a hose instead of filling a swimming pool first.

```js
import { createReadStream, createWriteStream } from 'node:fs';
import { createGzip } from 'node:zlib';
import { pipeline } from 'node:stream/promises';
import { createInterface } from 'node:readline';

// Compress a file of any size with constant memory
await pipeline(
  createReadStream('big.log'),
  createGzip(),
  createWriteStream('big.log.gz'),
);

// Count error lines without loading the whole file
let errors = 0;
for await (const line of createInterface({ input: createReadStream('big.log') })) {
  if (line.includes('ERROR')) errors++;
}
console.log(errors, 'errors');
```

`pipeline` connects streams and handles errors and cleanup for you. Streams are everywhere in Node: HTTP requests and responses, files, compression and process output are all streams. Web-standard streams (`ReadableStream`) exist too and are what `fetch` responses use.

> [!CAUTION]
> **Never trust request data.** Everything in `req.body`, URL parameters and headers came from the outside world. Validate types and lengths, use parameterized database queries (never build SQL with string templates), and don't use user input in file paths without checking it. Quest Log's API shows the habit in Section 31.

> **Try It Yourself (5 mins):** Run the Hono example, then test it from a second terminal with `curl localhost:3000/api/hello/sam` and `curl -X POST localhost:3000/api/echo -H 'Content-Type: application/json' -d '{"a":1}'`. Add a route that returns the current time from `Temporal.Now.instant().toString()`.

---

## Part 5: Hands-On: Build Quest Log, a Full-Stack App (Sections 30–35)

Time to put everything together. Over the next six sections you'll build **Quest Log**: a to-do list where every task is a quest worth XP, and finishing quests levels you up. It's small enough to type in an evening and real enough to have every layer a production app has: a vanilla JavaScript frontend built with Vite, a Node API with a database, automated tests, linting, and a deploy plan. Every file is complete and was run exactly as shown.

### 30. The Plan and the Scaffold

**The problem:** You have an idea and an empty folder. Before writing code, decide the shape of the app, because the shape decides where every later piece goes.

```mermaid
flowchart TD
  B["Browser: index.html + main.js"] -->|"fetch /api/quests"| V["Vite dev server :5173"]
  V -->|"proxy /api"| N["Node + Hono API :3000"]
  N --> D[("SQLite file: quests.db")]
  T["Tests: node --test + Vitest"] -.-> N
  T -.-> X["xp.js pure logic"]
  B --> X
```

In development, two processes run: Vite serves the frontend with hot reload on port 5173 and forwards anything under `/api` to the Node API on port 3000. In production, there's only one: Node serves the API **and** the built frontend files from `dist/`. Either way the browser talks to a single origin, so there's no CORS to configure.

The API is four routes, a small **REST** design:

| Method and path | Does | Returns |
|---|---|---|
| `GET /api/quests` | list quests | `200` and an array |
| `POST /api/quests` | create from `{ title, xp }` | `201` and the quest, or `400` |
| `PATCH /api/quests/:id` | set `{ done }` | `200` and the quest, or `400`/`404` |
| `DELETE /api/quests/:id` | delete | `204` (no body), or `404` |

Scaffold it with Vite, add the dependencies, and make the folders:

```bash
npm create vite@latest quest-log -- --template vanilla
cd quest-log
rm -rf src/* public/*                       # clear the template demo
mkdir -p server test
npm install hono @hono/node-server
npm install -D vitest eslint @eslint/js globals prettier
```

Then replace `package.json`'s `scripts` (keep the `dependencies` npm just wrote) so it looks like this:

```json
{
  "name": "quest-log",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "engines": {
    "node": ">=24"
  },
  "scripts": {
    "dev": "vite",
    "dev:api": "node --watch --env-file-if-exists=.env server/index.js",
    "test:api": "node --test \"test/**/*.test.js\"",
    "test:unit": "vitest run",
    "test": "npm run test:api && npm run test:unit",
    "lint": "eslint .",
    "format": "prettier --write .",
    "build": "vite build",
    "start": "node server/index.js"
  },
  "dependencies": {
    "@hono/node-server": "^2.1.11",
    "hono": "^4.13.23"
  },
  "devDependencies": {
    "@eslint/js": "^10.0.1",
    "eslint": "^10.16.0",
    "globals": "^17.15.0",
    "prettier": "^3.10.2",
    "vite": "^8.4.1",
    "vitest": "^5.1.2"
  }
}
```

The final layout:

```text
quest-log/
├── index.html          page markup
├── src/
│   ├── main.js         DOM + events (the messy edge)
│   ├── api.js          every fetch call, in one place
│   ├── xp.js           pure game logic
│   ├── xp.test.js      Vitest tests
│   └── style.css
├── server/
│   ├── index.js        starts the server
│   ├── app.js          routes and validation
│   └── db.js           SQLite access
├── test/api.test.js    API tests (node --test)
├── vite.config.js
├── eslint.config.js
└── package.json
```

Notice the layering: `xp.js` and `server/app.js` contain the logic and are easy to test; `main.js` and `server/index.js` are thin edges that touch the outside world. That's the pure-functions habit from Section 10, applied to a whole project.

### 31. The API: Hono and `node:sqlite`

**The problem:** The frontend needs somewhere to store quests that survives reloads and works across devices. You need a database and an HTTP API in front of it.

**The fix:** Node now includes SQLite as a built-in module, `node:sqlite`, so a real SQL database is one import away with no native packages to compile. (Its stability level is "release candidate" in Node 26, so the API could still get small changes; for a team project you might pick the well-established `better-sqlite3` package or PostgreSQL instead.)

`server/db.js` hides all SQL behind four plain functions:

```js
import { DatabaseSync } from 'node:sqlite';

export function openDb(file = process.env.DB_FILE ?? 'quests.db') {
  const db = new DatabaseSync(file);
  db.exec(`
    CREATE TABLE IF NOT EXISTS quests (
      id    INTEGER PRIMARY KEY AUTOINCREMENT,
      title TEXT    NOT NULL,
      xp    INTEGER NOT NULL,
      done  INTEGER NOT NULL DEFAULT 0
    )
  `);

  const toQuest = (row) => ({ ...row, done: row.done === 1 });

  return {
    list: () => db.prepare('SELECT * FROM quests ORDER BY id').all().map(toQuest),
    add: (title, xp) => {
      const row = db
        .prepare('INSERT INTO quests (title, xp) VALUES (?, ?) RETURNING *')
        .get(title, xp);
      return toQuest(row);
    },
    setDone: (id, done) => {
      const row = db
        .prepare('UPDATE quests SET done = ? WHERE id = ? RETURNING *')
        .get(done ? 1 : 0, id);
      return row ? toQuest(row) : null;
    },
    remove: (id) => db.prepare('DELETE FROM quests WHERE id = ?').run(id).changes > 0,
  };
}
```

The `?` placeholders are **parameterized queries**: the database receives the values separately from the SQL text, so a quest titled `'); DROP TABLE quests; --` is stored as a funny title instead of executing. Never build SQL with template literals. Also notice SQLite stores booleans as `0`/`1`, so `toQuest` converts them back to `true`/`false` before anything leaves this file.

`server/app.js` defines the routes. It receives the database as a parameter instead of opening one itself, which is what makes it easy to test with a throwaway database:

```js
import { Hono } from 'hono';

const ALLOWED_XP = new Set([10, 25, 50]);

export function createApp(db) {
  const app = new Hono();

  app.get('/api/health', (c) => c.json({ ok: true }));

  app.get('/api/quests', (c) => c.json(db.list()));

  app.post('/api/quests', async (c) => {
    const body = await c.req.json().catch(() => null);
    const title = typeof body?.title === 'string' ? body.title.trim() : '';
    const xp = Number(body?.xp);
    if (!title || title.length > 80) {
      return c.json({ error: 'title must be 1-80 characters' }, 400);
    }
    if (!ALLOWED_XP.has(xp)) {
      return c.json({ error: 'xp must be 10, 25 or 50' }, 400);
    }
    return c.json(db.add(title, xp), 201);
  });

  app.patch('/api/quests/:id', async (c) => {
    const body = await c.req.json().catch(() => null);
    if (typeof body?.done !== 'boolean') {
      return c.json({ error: 'done must be true or false' }, 400);
    }
    const quest = db.setDone(Number(c.req.param('id')), body.done);
    return quest ? c.json(quest) : c.json({ error: 'not found' }, 404);
  });

  app.delete('/api/quests/:id', (c) => {
    const removed = db.remove(Number(c.req.param('id')));
    return removed ? c.body(null, 204) : c.json({ error: 'not found' }, 404);
  });

  return app;
}
```

Every input from the outside is checked: is the body valid JSON, is the title a non-empty string of sane length, is the XP one of the allowed values, is `done` really a boolean. Bad input gets a `400` with a readable error message, which the frontend will show to the user.

Finally, `server/index.js` wires it up and starts listening:

```js
import { serve } from '@hono/node-server';
import { serveStatic } from '@hono/node-server/serve-static';
import { createApp } from './app.js';
import { openDb } from './db.js';

const port = Number(process.env.PORT ?? 3000);
const app = createApp(openDb());

// In production, the same process serves the built frontend from dist/.
app.use('/*', serveStatic({ root: './dist' }));

serve({ fetch: app.fetch, port }, (info) => {
  console.log(`Quest Log API listening on http://localhost:${info.port}`);
});
```

Run it and poke it with `curl` from a second terminal:

```bash
npm run dev:api
curl -X POST localhost:3000/api/quests -H 'Content-Type: application/json' \
  -d '{"title":"Ship it","xp":50}'
curl localhost:3000/api/quests
```
```text
{"id":1,"title":"Ship it","xp":50,"done":false}
[{"id":1,"title":"Ship it","xp":50,"done":false}]
```

`node --watch` restarts the server whenever you save a file, and `--env-file-if-exists=.env` loads a `.env` if you create one (for example `PORT=4000`).

**Works with:** `curl` for quick checks (the Pro Enough Linux guide covers it in depth) and the tests in the next section.

### 32. Testing the API

**The problem:** You'll change this API many times. Clicking through the app after every change to see if anything broke is slow and unreliable.

**The fix:** Hono apps have a built-in `app.request()` method that sends a fake request straight to your routes, with no server and no port. Combined with SQLite's `:memory:` database, each test gets a fresh, private database that vanishes when the test ends. `test/api.test.js`:

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { createApp } from '../server/app.js';
import { openDb } from '../server/db.js';

// A fresh in-memory database per test: fast, isolated, nothing to clean up.
function makeApp() {
  return createApp(openDb(':memory:'));
}

const json = (body) => ({
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(body),
});

test('starts empty', async () => {
  const res = await makeApp().request('/api/quests');
  assert.equal(res.status, 200);
  assert.deepEqual(await res.json(), []);
});

test('adds and completes a quest', async () => {
  const app = makeApp();
  const created = await app.request('/api/quests', json({ title: 'Learn closures', xp: 25 }));
  assert.equal(created.status, 201);
  const quest = await created.json();
  assert.equal(quest.done, false);

  const patched = await app.request(`/api/quests/${quest.id}`, {
    method: 'PATCH',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ done: true }),
  });
  assert.equal((await patched.json()).done, true);
});

test('rejects bad input', async () => {
  const res = await makeApp().request('/api/quests', json({ title: '', xp: 9000 }));
  assert.equal(res.status, 400);
  assert.match((await res.json()).error, /title/);
});

test('404s on a missing quest', async () => {
  const res = await makeApp().request('/api/quests/999', { method: 'DELETE' });
  assert.equal(res.status, 404);
});
```

```bash
npm run test:api
```
```text
✔ starts empty (9.8ms)
✔ adds and completes a quest (0.7ms)
✔ rejects bad input (0.3ms)
✔ 404s on a missing quest (0.2ms)
ℹ tests 4
ℹ pass 4
ℹ fail 0
```

(Run `npm run test:api` for now—`npm test` also runs Vitest, which exits with an error until `vite.config.js` and your frontend tests exist in Sections 33–34.) Four tests in under a tenth of a second, covering the happy path, validation and the "not found" case. Whenever you fix a bug, add a test that reproduces it first; it can never come back unnoticed.

### 33. The Frontend: Vanilla JavaScript

**The problem:** Users need a page to add, complete and delete quests, and see their level, without any framework.

**The fix:** Plain HTML for the structure (with real `<form>`, `<label>` and `<button>` elements for free accessibility), one module for network calls, one for pure logic, and one that connects them to the DOM.

`index.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Quest Log</title>
  </head>
  <body>
    <main>
      <h1>Quest Log</h1>
      <p id="level" aria-live="polite">Level 1 (0 XP)</p>

      <form id="new-quest">
        <label for="title">New quest</label>
        <input id="title" name="title" required maxlength="80" autocomplete="off" />
        <label for="xp">XP</label>
        <select id="xp" name="xp">
          <option value="10">10 (quick)</option>
          <option value="25">25 (solid)</option>
          <option value="50">50 (epic)</option>
        </select>
        <button type="submit">Add quest</button>
      </form>

      <p id="error" role="alert" hidden></p>
      <ul id="quests"></ul>
    </main>
    <script type="module" src="/src/main.js"></script>
  </body>
</html>
```

`src/xp.js` holds the game rules as pure functions:

```js
// Pure functions: no DOM, no network. Easy to test.
export const XP_PER_LEVEL = 100;

export function totalXp(quests) {
  return quests.filter((q) => q.done).reduce((sum, q) => sum + q.xp, 0);
}

export function levelFor(xp) {
  return Math.floor(xp / XP_PER_LEVEL) + 1;
}
```

`src/api.js` keeps every network call in one place. Its `request` helper checks `res.ok` (remember, `fetch` doesn't throw on HTTP errors), turns the API's `{ error }` message into a thrown `Error`, and handles `204 No Content`:

```js
// All network calls live here, so main.js never builds URLs by hand.
async function request(path, options = {}) {
  const res = await fetch(`/api${path}`, {
    headers: { 'Content-Type': 'application/json' },
    ...options,
  });
  if (!res.ok) {
    const body = await res.json().catch(() => ({}));
    throw new Error(body.error ?? `HTTP ${res.status}`);
  }
  return res.status === 204 ? null : res.json();
}

export const listQuests = () => request('/quests');
export const addQuest = (title, xp) =>
  request('/quests', { method: 'POST', body: JSON.stringify({ title, xp }) });
export const setDone = (id, done) =>
  request(`/quests/${id}`, { method: 'PATCH', body: JSON.stringify({ done }) });
export const deleteQuest = (id) => request(`/quests/${id}`, { method: 'DELETE' });
```

`src/main.js` connects everything to the page:

```js
import './style.css';
import { listQuests, addQuest, setDone, deleteQuest } from './api.js';
import { totalXp, levelFor } from './xp.js';

const list = document.querySelector('#quests');
const form = document.querySelector('#new-quest');
const levelEl = document.querySelector('#level');
const errorEl = document.querySelector('#error');

let quests = [];

function showError(message) {
  errorEl.textContent = message;
  errorEl.hidden = !message;
}

function render() {
  list.replaceChildren(
    ...quests.map((q) => {
      const li = document.createElement('li');
      li.dataset.id = q.id;
      li.className = q.done ? 'done' : '';

      const box = document.createElement('input');
      box.type = 'checkbox';
      box.checked = q.done;
      box.id = `quest-${q.id}`;

      const label = document.createElement('label');
      label.htmlFor = box.id;
      label.textContent = `${q.title} (+${q.xp} XP)`; // textContent: never innerHTML for user text

      const del = document.createElement('button');
      del.type = 'button';
      del.className = 'delete';
      del.textContent = 'Delete';
      del.setAttribute('aria-label', `Delete ${q.title}`);

      li.append(box, label, del);
      return li;
    }),
  );
  const xp = totalXp(quests);
  levelEl.textContent = `Level ${levelFor(xp)} (${xp} XP)`;
}

async function refresh() {
  try {
    quests = await listQuests();
    showError('');
    render();
  } catch (err) {
    showError(`Could not load quests: ${err.message}`);
  }
}

form.addEventListener('submit', async (event) => {
  event.preventDefault();
  const data = new FormData(form);
  try {
    await addQuest(data.get('title').trim(), Number(data.get('xp')));
    form.reset();
    await refresh();
  } catch (err) {
    showError(err.message);
  }
});

// One listener on the <ul> handles every row: event delegation.
list.addEventListener('change', async (event) => {
  if (!event.target.matches('input[type="checkbox"]')) return;
  const id = event.target.closest('li').dataset.id;
  try {
    await setDone(id, event.target.checked);
    await refresh();
  } catch (err) {
    render(); // revert checkbox to last known state without clearing the error
    showError(err.message);
  }
});

list.addEventListener('click', async (event) => {
  const button = event.target.closest('button.delete');
  if (!button) return;
  const id = button.closest('li').dataset.id;
  try {
    await deleteQuest(id);
    await refresh();
  } catch (err) {
    showError(err.message);
  }
});

refresh();
```

Things to notice, each from an earlier section: `render()` builds elements with `createElement` and `textContent`, so a quest titled `<img src=x onerror=alert(1)>` displays as harmless text (Section 36). It replaces the whole list in one `replaceChildren` call (Section 24). Two delegated listeners on the `<ul>` handle every checkbox and delete button, including rows added later (Section 22). Errors land in a `role="alert"` paragraph that screen readers announce, and each delete button has an `aria-label` naming its quest, so "Delete, Delete, Delete" becomes "Delete Learn closures" (Section 24).

`src/style.css` is short and includes a visible focus ring for keyboard users:

```css
:root {
  font-family: system-ui, sans-serif;
  color-scheme: light dark;
}
main {
  max-width: 36rem;
  margin: 2rem auto;
  padding: 0 1rem;
}
form {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  align-items: center;
}
ul {
  list-style: none;
  padding: 0;
}
li {
  display: flex;
  gap: 0.5rem;
  align-items: center;
  padding: 0.4rem 0;
}
li.done label {
  text-decoration: line-through;
  opacity: 0.6;
}
li .delete {
  margin-left: auto;
}
#error {
  color: #b00020;
}
:focus-visible {
  outline: 3px solid #4a6cf7;
  outline-offset: 2px;
}
```

And `vite.config.js` sets up the dev proxy plus the Vitest file pattern:

```js
import { defineConfig } from 'vite';

export default defineConfig({
  server: {
    // In dev, Vite serves the page on :5173 and forwards /api to Node on :3000.
    proxy: { '/api': 'http://localhost:3000' },
  },
  test: {
    include: ['src/**/*.test.js'],
  },
});
```

Now run both halves, each in its own terminal (or two `tmux` panes):

```bash
npm run dev:api      # terminal 1: API on :3000
npm run dev          # terminal 2: open http://localhost:5173
```

Add a few quests, tick them off and watch your level climb. Open the **Network** tab while you do it to see each `fetch` and its JSON.

> **Try It Yourself (10 mins):** Add a "Clear finished" button. You'll need a `DELETE /api/quests?done=true` route in `server/app.js` (one SQL statement in `db.js`), a test for it, a function in `api.js`, and a button wired up in `main.js`. Touching every layer once is the best way to make the architecture click.

### 34. Frontend Tests, Linting and the Production Build

**The problem:** The API has tests, but the XP rules don't, and nothing stops sloppy code or formatting drift from creeping in.

**The fix:** Vitest for the pure frontend logic, then ESLint and Prettier for everything. `src/xp.test.js`:

```js
import { describe, it, expect } from 'vitest';
import { totalXp, levelFor } from './xp.js';

describe('xp', () => {
  it('counts only finished quests', () => {
    const quests = [
      { xp: 10, done: true },
      { xp: 50, done: false },
      { xp: 25, done: true },
    ];
    expect(totalXp(quests)).toBe(35);
  });

  it('starts at level 1 and levels up every 100 XP', () => {
    expect(levelFor(0)).toBe(1);
    expect(levelFor(99)).toBe(1);
    expect(levelFor(100)).toBe(2);
    expect(levelFor(250)).toBe(3);
  });
});
```

Add `eslint.config.js` (the same file as Section 26, which already lists the `src/`, `server/` and `test/` folders) and a Prettier config with an ignore file:

```bash
echo '{ "singleQuote": true, "printWidth": 100 }' > .prettierrc.json
printf 'dist\nquests.db\npackage-lock.json\n' > .prettierignore
```

(Listing `package-lock.json` keeps Prettier from failing on or rewriting npm's machine-generated lockfile.)

Now the full check, which is exactly what a CI server should run on every push:

```bash
npm test && npm run lint && npx prettier --check . && npm run build
```
```text
 Test Files  1 passed (1)
      Tests  2 passed (2)
...
All matched files use Prettier code style!
dist/index.html                 1.00 kB │ gzip: 0.52 kB
dist/assets/index-DUcjVp6f.css  0.57 kB │ gzip: 0.34 kB
dist/assets/index-Bx84hgwx.js   2.56 kB │ gzip: 1.17 kB
✓ built in 140ms
```

The whole frontend ships as about 1.2 KB of compressed JavaScript. That's the quiet superpower of vanilla JS: no framework runtime to download before the page works. The file names contain content hashes (`index-Bx84hgwx.js`), so browsers can cache them forever and still pick up new versions immediately after a deploy.

Finally, try production mode locally, one process serving everything:

```bash
npm start            # then open http://localhost:3000
```

**Works with:** Git (commit the lockfile, ignore `node_modules/`, `dist/` and `quests.db`) and any CI service. The Pro Enough Guide to Git & GitHub shows how to run this exact command in GitHub Actions on every pull request.

### 35. Shipping It: Deploy Notes

**The problem:** Quest Log works on your laptop. Now it needs to run somewhere other people can reach, survive restarts, and keep its data.

Because production is a single Node process plus one SQLite file, deploying is simple. The steps on any server:

```bash
git clone https://github.com/<you>/quest-log.git && cd quest-log
npm ci                       # exact versions from the lockfile
npm run build                # create dist/
PORT=3000 DB_FILE=/var/lib/quest-log/quests.db npm start
```

What matters in production:

1. **Keep it running.** Use a process manager so the app restarts on crashes and reboots: a **systemd** service on a Linux server (the Pro Enough New User's Guide to Linux walks through `systemctl` and `journalctl` in its web-server scenario), or a container with a restart policy (the Pro Enough Guide to VMs, Docker & Kubernetes covers writing a `Dockerfile` for a Node app).
2. **Put HTTPS in front.** Run a reverse proxy like **Caddy** (automatic HTTPS certificates) or nginx on ports 80/443, forwarding to Node on 3000. Don't expose Node's port directly.
3. **Keep the data.** The SQLite file must live on persistent storage, outside the code folder, and be backed up. This is why `DB_FILE` is an environment variable. Platforms with throwaway file systems (many "serverless" hosts) will lose it on every deploy; for those, switch `db.js` to a hosted database such as PostgreSQL, and nothing else in the app needs to change.
4. **Pin the Node version.** Use an LTS release, and keep `"engines"` in `package.json` honest.
5. **Mind the edges.** Before real users arrive, add request logging, rate limiting on `POST` routes, and authentication if quests are personal. Hono has middleware for all three (`hono/logger`, and community packages for rate limiting and auth).

**Where to host it:** a small VPS (any provider's cheapest Linux plan runs this easily), or a platform that runs Node apps from a Git repo or container, such as Render, Railway or Fly.io; check each one's current pricing and storage options, which change often. If you'd rather host only the static frontend, `dist/` works on any static host (GitHub Pages, Cloudflare Pages, Netlify), with the API deployed separately and CORS configured (Section 36).

> **Try It Yourself (10 mins):** Write a `quest-log.service` systemd unit (or a `Dockerfile`) for the app, using `npm ci`, `npm run build` and `node server/index.js`, with `DB_FILE` pointing outside the project folder. If you have a spare Linux VM, deploy it there and reach it from your phone.

---

## Part 6: The Real World

### 36. Security Essentials: XSS, CSRF, CORS, Supply Chain, `eval` and Prototype Pollution

#### Why It Matters
JavaScript runs in your users' browsers and on your servers, and it pulls in code from thousands of strangers through npm. A few well-known mistakes cause most real-world incidents, and each has a simple habit that prevents it. (The Pro Enough Cybersecurity Primer and the Pro Enough Guide to DevSecOps go deeper; practice attacks only on apps you own.)

#### XSS (Cross-Site Scripting)
**The risk:** user-supplied text gets inserted into the page as HTML, so an attacker's script runs in other users' browsers with full access to their session.

```js
const comment = '<img src=x onerror="alert(document.cookie)">';   // attacker's input
el.innerHTML = `<p>${comment}</p>`;    // UNSAFE: the onerror handler runs
el.textContent = comment;              // SAFE: shown as plain text
```

**The habits:** use `textContent` and `createElement` for user data; treat `innerHTML`, `outerHTML`, `insertAdjacentHTML` and `document.write` as red flags in code review; if you truly must render user HTML (say, Markdown comments), sanitize it with a maintained library like **DOMPurify**. Frameworks escape text by default, but each has an escape hatch (`dangerouslySetInnerHTML` in React, `v-html` in Vue, `{@html}` in Svelte) that reopens the hole. Add a **Content Security Policy** (CSP) header as a second wall: it tells the browser which scripts are allowed to run at all.

#### CSRF (Cross-Site Request Forgery)
**The risk:** you're logged in to `bank.example` with a cookie. A malicious page you visit submits a hidden form to `bank.example/transfer`, and the browser helpfully attaches your cookie.

**The habits:** set session cookies with `SameSite=Lax` (the modern browser default) or `Strict`, plus `HttpOnly` and `Secure`; never change data on `GET` requests; and for cookie-authenticated forms, use your framework's CSRF protection (a per-session token, or checking the `Origin` header; Hono ships a `csrf` middleware that does the latter).

#### CORS (Cross-Origin Resource Sharing)
An **origin** is scheme + host + port: `http://localhost:5173` and `http://localhost:3000` are different origins. Browsers enforce the **same-origin policy**: a page can *send* requests to another origin, but it can't *read* the response unless that server opts in with CORS headers.

```mermaid
sequenceDiagram
  participant P as Page at https://app.example
  participant B as Browser
  participant A as API at https://api.example
  P->>B: fetch PUT /quests/1 with JSON
  B->>A: Preflight: OPTIONS, Origin: https://app.example
  A-->>B: Allow-Origin: https://app.example, Allow-Methods: PUT, Allow-Headers: Content-Type
  B->>A: The real PUT request
  A-->>B: 200 OK plus Access-Control-Allow-Origin
  B-->>P: Response handed to your code
```

Key facts: CORS is enforced **by the browser**, to protect users; `curl` and servers ignore it entirely, so it is *not* a way to protect your API. Fix CORS errors **on the server**, by allowing your specific frontend origin (including the scheme, like `https://app.example`; Hono has a `cors()` middleware and Express has the `cors` package), or avoid them entirely with a same-origin setup like Quest Log's proxy. Browsers already reject `Access-Control-Allow-Origin: *` on credentialed (`Access-Control-Allow-Credentials: true`) requests, so never work around that by blindly echoing back whatever `Origin` header the request sent—and avoid `*` on internal/private APIs that rely on network access rather than cookies.

#### npm Supply-Chain Risks
Every dependency is code that runs with your permissions, plus *its* dependencies. Attacks seen in the wild include **typosquatting** (`expresss`), hijacked maintainer accounts publishing malicious versions of popular packages, and self-spreading worms (the "Shai-Hulud" campaigns of 2025 and 2026) that stole tokens from developer machines and CI, then used them to publish more infected packages.

**The habits:**

- Install fewer packages. Before adding one, check it's the real name, actively maintained, and actually needed (modern JavaScript replaced many small utilities).
- Commit lockfiles and use `npm ci` in builds.
- Leave install scripts blocked (the default in current npm and pnpm) and approve only packages you've checked.
- Run `npm audit` and enable Dependabot or Renovate to get update pull requests.
- Consider a **minimum release age** (pnpm's `minimumReleaseAge` setting, for example) so brand-new versions wait a few days before you install them; most malicious versions are caught within hours.
- Turn on two-factor authentication for your npm and GitHub accounts, and publish packages from CI with **trusted publishing** instead of long-lived tokens.

#### `eval` and Friends
`eval(string)`, `new Function(string)` and `setTimeout('code string')` run text as code. With any user-influenced input, that's remote code execution. There's almost always a better tool: `JSON.parse` for data, a lookup object for "call the function named X," and a proper parser for formulas. ESLint's `no-eval` and `no-implied-eval` rules flag them, and a strict CSP blocks them in the browser.

#### Prototype Pollution
Because objects inherit from `Object.prototype` (Section 13), code that merges untrusted JSON into objects can be tricked into writing to the prototype itself:

```js
const evil = JSON.parse('{"__proto__": {"isAdmin": true}}');
function naiveMerge(target, src) {
  for (const key in src) {
    if (typeof src[key] === 'object') naiveMerge((target[key] ??= {}), src[key]);
    else target[key] = src[key];
  }
}
naiveMerge({}, evil);
({}).isAdmin;                          // → true: EVERY object is now an admin
delete Object.prototype.isAdmin;       // clean up the demo
```

**The habits:** validate input shapes with a schema library (**Zod** and **Valibot** are popular) instead of merging raw JSON; use `Map` for user-keyed data; create lookup objects with `Object.create(null)`; skip `__proto__`, `constructor` and `prototype` keys in any merge helper; and keep dependencies updated, since many advisories in older utility libraries were exactly this bug.

> **Try It Yourself (4 mins):** In Quest Log, add a quest titled `<b>bold?</b>` and confirm it shows the literal tags. Then temporarily change `label.textContent` to `label.innerHTML` in `main.js`, reload, and see the difference. Change it back.

### 37. The Framework Landscape, Honestly

#### Learn Vanilla First
Frameworks solve a real problem: keeping a complex UI in sync with changing data without hand-writing every DOM update. But every framework is JavaScript, the DOM and the event loop underneath. Developers who know vanilla JavaScript learn a framework in days and can debug it when it misbehaves; developers who skipped it often can't tell where the framework ends and the language begins. Quest Log needed no framework at all. Build one or two things like it first, and you'll feel exactly the pain frameworks remove.

#### The Main UI Frameworks
| Framework | Big idea | Honest take |
|---|---|---|
| **React** | Components as functions that return JSX; re-render when state changes | The most jobs and the biggest ecosystem by a wide margin. Learning it is never wasted. Its rules (hooks, effects) take real practice. |
| **Vue** | Templates plus reactive state; gentle learning curve | Very approachable, excellent docs, strong in Asia and Europe and with Laravel developers. |
| **Svelte** | A compiler: write mostly plain JS and HTML, get tiny, fast output | Developers love it; smaller job market. Svelte 5's "runes" made its reactivity explicit. |
| **Angular** | A full, opinionated platform with TypeScript, routing and forms built in | Common in large enterprises and governments. More to learn upfront, fewer decisions to make later. |
| **Solid** | React-like JSX with fine-grained reactivity (no virtual DOM) | Excellent performance and influential ideas; smaller community. |

Two trends worth knowing: **signals** (fine-grained reactive values) spread from Solid into Vue, Svelte, Angular and Preact, and there's an active TC39 proposal to standardize them; and **Web Components** (custom elements built into the browser) are a framework-free option for reusable widgets, especially design systems.

#### Meta-Frameworks
A **meta-framework** wraps a UI framework with routing, server rendering, data loading and a build setup, so you can build a full site or app in one project:

| Meta-framework | Built on | Good for |
|---|---|---|
| **Next.js** | React | Full-stack React apps; the most popular option, tightly integrated with Vercel's hosting but deployable elsewhere |
| **Nuxt** | Vue | The Vue equivalent of Next.js |
| **SvelteKit** | Svelte | Full-stack Svelte apps, adapters for many hosts |
| **Astro** | Any (or none) | Content sites: blogs, docs, marketing pages. Ships zero JavaScript by default and adds interactive "islands" only where needed |

Others you'll hear about include React Router (formerly Remix), TanStack Start, SolidStart and Angular's own SSR.

#### How to Choose
- **For a job:** look at listings in your area. Usually that says React and Next.js, with Angular in enterprises and Vue in some regions.
- **For a content site:** Astro, or plain HTML plus a sprinkle of JavaScript.
- **For a side project:** whatever you're curious about. They're all good now.
- **For a small interactive page:** vanilla JavaScript, like Quest Log, or a tiny library like Alpine.js or htmx.

Don't chase every new release. Framework fashions move fast; the language, the DOM, HTTP and the event loop barely change. Invest there first.

> **Try It Yourself (15 mins):** Rebuild Quest Log's frontend in one framework using `npm create vite@latest quest-log-react -- --template react` (or `vue`, `svelte`, `solid`). Reuse `api.js` and `xp.js` unchanged. Which parts got shorter, and which got harder to see?

### 38. Something Broke, Now What? The JavaScript Troubleshooting Playbook

When something fails, don't randomly change code until the error goes away. Work the loop:

1. **Read the whole error, then the stack trace.** The message names the problem; the first stack line in *your* code (not `node_modules`) tells you where.
2. **Reproduce it on purpose,** ideally in the smallest possible example or a failing test.
3. **Check what you assumed.** Log or breakpoint the actual values (`console.log({ quest })` with braces shows the name too). Check the **Network** tab for what the server really sent.
4. **Search the exact message** (minus your file names) or ask an AI assistant, then make sure you understand the fix before applying it.
5. **Fix it and add a test** so it stays fixed.

#### The Usual Suspects
| Symptom | Likely cause | Fix |
|---|---|---|
| `TypeError: x is not a function` / `undefined is not a function` | Typo in a method name; calling something that's `undefined`; wrong import (default vs. named); a method that doesn't exist on that type (e.g. `map` on an object or a NodeList method that isn't there) | Log `typeof x` and the object it came from; check the import matches the export (`import { x }` vs `import x`) |
| `Cannot read properties of undefined (reading 'name')` | Data isn't shaped like you think; async data not loaded yet; lost `this` | Log the parent value; check the API response in the Network tab; use `?.` only if the value is truly optional |
| Browser console: "blocked by CORS policy" | Frontend and API on different origins and the API doesn't allow yours | Fix on the server (`cors()` middleware with your origin) or use a dev proxy (Section 26). Never fix it in the frontend |
| `UnhandledPromiseRejection` / Node exits; "Uncaught (in promise)" in the browser | A promise rejected with no `await`/`.catch`, often a forgotten `await` | Find the call in the stack trace, add `await` inside `try/catch`, or `.catch()`; lint for floating promises |
| `this` is `undefined` inside a method | Method passed as a callback lost its object (Section 12) | Wrap it: `() => obj.method()`, or `.bind(obj)`, or use an arrow inside the method |
| `SyntaxError: Cannot use import statement outside a module` | Node treats the file as CommonJS | Add `"type": "module"` to `package.json` or rename to `.mjs` |
| `ReferenceError: require is not defined in ES module scope` | Using `require` in an ES module | Use `import` (or `createRequire` from `node:module` if you must) |
| `ERR_MODULE_NOT_FOUND` | Missing `.js` extension in a relative import, wrong path, or package not installed | Add the extension, check the path's case (Linux is case-sensitive), run `npm install` |
| `SyntaxError: Unexpected token '<'` when parsing JSON | The server returned an HTML page (often a 404 or an error page) instead of JSON | Check `res.ok` and the URL; look at the response body in the Network tab |
| Page frozen, "Page Unresponsive" | Infinite loop or huge synchronous work | Pause in the Sources tab to see the running line; chunk the work or use a Worker |
| `EADDRINUSE: address already in use :::3000` | Another process (often your last run) owns the port | Stop it, or use a different `PORT`; `lsof -i :3000` shows who has it |
| Works for you, breaks for a teammate or CI | Different Node version or dependency tree | Match Node versions (`.nvmrc` / `engines`), commit the lockfile, use `npm ci` |

#### `node_modules` Hell: the Reset Ritual
When installs misbehave, a dependency acts strangely after an upgrade, or `npm` prints peer-dependency errors you can't untangle:

```bash
node --version                       # 1. Is it the Node version you expect?
rm -rf node_modules                  # 2. Throw away the installed tree
npm ci                               # 3. Reinstall exactly what the lockfile says
npm ls some-package                  # 4. Who depends on what? Are there duplicates?
npm explain some-package             # 5. Why is this package here at all?
```

Only if the *lockfile itself* is the problem, delete `package-lock.json` too and run `npm install`, then review the diff before committing. `ERESOLVE` peer-dependency errors mean two packages want incompatible versions of a third; upgrading the older package usually fixes it, and `--legacy-peer-deps` should be a last resort you understand, not a reflex.

> [!CAUTION]
> **Never run a fix you can't explain,** especially `sudo npm install -g`, `curl ... | sh`, or disabling security checks to make an error go away. AI assistants are excellent JavaScript tutors, but they can be confidently wrong about versions and APIs. Ask "what does each part of this do?" and check the official docs when it matters.

---

## Appendix A: The "Pro Enough" JavaScript Cheat Sheet

Grouped by job. The section number tells you where the full story lives.

### Values, Variables and Equality
| Task | Syntax | Notes |
| :--- | :--- | :--- |
| Declare | `const x = 1;` / `let y = 2;` | Never `var` (§5) |
| Check a type | `typeof x`, `Array.isArray(x)`, `x === null` | `typeof null` is `'object'` (§4) |
| Compare | `a === b`, `a !== b` | `x == null` catches null and undefined (§6) |
| Convert | `Number(s)`, `String(n)`, `Boolean(v)`, `!!v` | Be explicit (§6) |
| Default a value | `a ?? b`, `x ??= 3` | Keeps `0` and `''` (§9) |
| Safe property access | `user?.profile?.name`, `fn?.()` | Only for truly optional values |
| Insert into a string | `` `Hi ${name}` `` | Never into `innerHTML` with user data |
| Big whole numbers | `123n`, `BigInt(x)` | Don't mix with numbers (§7) |

### Objects and Arrays
| Task | Syntax | Notes |
| :--- | :--- | :--- |
| Copy and override | `{ ...obj, key: v }`, `[...arr, x]` | Shallow; `structuredClone` for deep (§9) |
| Unpack | `const { a, b: renamed = 1 } = obj` | Also `const [first, ...rest] = arr` |
| Loop values | `for (const x of arr)` | Works with `break` and `await` (§15) |
| Loop an object | `for (const [k, v] of Object.entries(o))` | |
| Transform / keep / total | `map`, `filter`, `reduce((a, x) => ..., 0)` | Always give `reduce` a start value |
| Find | `find`, `findIndex`, `some`, `every`, `includes` | |
| Sort without mutating | `arr.toSorted((a, b) => a - b)` | Plain `sort()` sorts as strings (§8) |
| Group | `Object.groupBy(arr, fn)` | |
| Dedupe | `[...new Set(arr)]` | (§16) |
| Dictionary | `new Map()`, `.set`, `.get`, `.has` | Any key type |

### Functions, Classes and Modules
| Task | Syntax | Notes |
| :--- | :--- | :--- |
| Arrow function | `const f = (a, b) => a + b;` | Return an object: `() => ({ a: 1 })` |
| Defaults and options | `function f({ a = 1, b } = {})` | (§10) |
| Keep `this` in a callback | `() => obj.method()` or `obj.method.bind(obj)` | (§12) |
| Class with private field | `class A { #secret = 1; get s() { return this.#secret; } }` | (§13) |
| Export / import | `export function f()`, `import { f } from './f.js'` | Include `.js` (§14) |
| Lazy import | `const m = await import('./m.js')` | |

### Async
| Task | Syntax | Notes |
| :--- | :--- | :--- |
| Await a promise | `const v = await p;` inside `async` or ESM top level | Wrap in `try/catch` (§20) |
| Run in parallel | `await Promise.all([a(), b()])` | `allSettled` to keep partial results |
| Sleep | `await new Promise(r => setTimeout(r, ms))` | Or `node:timers/promises` |
| Fetch JSON | `const r = await fetch(url); if (!r.ok) throw ...; await r.json()` | fetch ignores HTTP errors (§21) |
| Timeout a request | `fetch(url, { signal: AbortSignal.timeout(5000) })` | |
| Cancel | `const c = new AbortController(); ...; c.abort()` | |

### DOM and Browser
| Task | Syntax | Notes |
| :--- | :--- | :--- |
| Find elements | `document.querySelector('#id')`, `querySelectorAll('li')` | CSS selectors (§22) |
| Set text safely | `el.textContent = text` | Not `innerHTML` (§36) |
| Build elements | `document.createElement('li')`, `parent.append(child)` | `replaceChildren(...)` to rebuild |
| Classes and data | `el.classList.toggle('done')`, `el.dataset.id` | |
| Listen | `el.addEventListener('click', e => ...)` | `{ signal }` to remove later |
| Delegate | `e.target.closest('button.delete')` | One listener on the parent |
| Read a form | `new FormData(form)`, `Object.fromEntries(data)` | `preventDefault()` on submit (§23) |
| Save locally | `localStorage.setItem(k, JSON.stringify(v))` | Never secrets |

### Node and Tooling
| Task | Command | Notes |
| :--- | :--- | :--- |
| Run / auto-rerun | `node app.js`, `node --watch app.js` | |
| Load `.env` | `node --env-file=.env app.js` | (§29) |
| Run TypeScript | `node app.ts` | No type checking; `tsc --noEmit` for that (§28) |
| Debug | `node --inspect-brk app.js` → `chrome://inspect` | (§27) |
| Test | `node --test`, `npx vitest` | |
| New project | `npm init -y && npm pkg set type=module` | |
| Add packages | `npm i pkg`, `npm i -D pkg` | |
| Clean install | `npm ci` | Builds and CI |
| New Vite app | `npm create vite@latest app -- --template vanilla` | |
| Lint / format | `npx eslint . --fix`, `npx prettier --write .` | (§26) |
| Why is this installed? | `npm explain pkg`, `npm ls pkg` | (§38) |

---

## Appendix B: The "Pro Enough" Glossary

Every term, acronym and tool mentioned in this guide, in plain English.

### A
- **`AbortController` / `AbortSignal`:** Built-in objects for cancelling async work like `fetch`; `AbortSignal.timeout(ms)` cancels automatically.
- **Accessibility (a11y):** Making software usable by everyone, including people using keyboards, screen readers or zoom. "a11y" = a, 11 letters, y.
- **Alpine.js:** A tiny library for adding interactivity directly in HTML attributes.
- **Angular:** Google's full, opinionated TypeScript framework for large web apps.
- **API (Application Programming Interface):** A defined way for programs to talk to each other, often HTTP endpoints that return JSON.
- **ARIA (Accessible Rich Internet Applications):** HTML attributes that describe custom widgets to assistive technology. Prefer native elements first.
- **Arrow function:** Short function syntax `(a) => a * 2` that borrows `this` from the surrounding code.
- **Astro:** A meta-framework for content sites that ships no JavaScript unless a component needs it ("islands").
- **`async` / `await`:** Syntax for writing promise-based code that reads top to bottom.

### B
- **Biome:** A fast all-in-one linter and formatter written in Rust.
- **BigInt:** A numeric type for whole numbers of any size, written with an `n` suffix.
- **Block scope:** Visibility limited to the nearest `{ }`; how `let` and `const` work.
- **Breakpoint:** A marker telling the debugger to pause at a line.
- **Bubbling:** Events traveling from the target element up through its ancestors.
- **Bun:** A fast JavaScript runtime and toolkit (installer, test runner, bundler) built on JavaScriptCore.
- **Bundler:** A tool that combines and optimizes many source files into a few files for production (Vite, Rolldown, esbuild, webpack).

### C
- **Caddy:** A web server and reverse proxy that obtains HTTPS certificates automatically.
- **Call stack:** The list of functions currently running, innermost on top; what a stack trace prints.
- **Callback:** A function passed to another function to be called later.
- **Callback hell:** Deeply nested callbacks; the problem promises solved.
- **Capture phase:** The first leg of event propagation, from the document down to the target.
- **CI (Continuous Integration):** Automatically running tests and checks on every push.
- **Class:** Syntax for creating objects with shared methods, built on prototypes.
- **Closure:** A function together with the outer variables it captured.
- **Coercion:** JavaScript automatically converting a value from one type to another.
- **CommonJS (CJS):** Node's original module system, using `require` and `module.exports`.
- **Corepack:** A tool for managing package-manager versions like pnpm and Yarn; bundled with Node 16–24, and installed separately via `npm install -g corepack` on Node 25+.
- **CORS (Cross-Origin Resource Sharing):** Headers that let a server allow pages from other origins to read its responses.
- **CSP (Content Security Policy):** A response header telling the browser which scripts and resources may load; a defense against XSS.
- **CSRF (Cross-Site Request Forgery):** Tricking a logged-in user's browser into sending an unwanted request.
- **CSS / CSSOM:** The styling language for web pages; the CSSOM is the browser's parsed model of it.

### D
- **date-fns:** A popular library of small date-utility functions.
- **Debugger:** A tool for pausing a running program and inspecting its state.
- **Delegation (event delegation):** One listener on a parent handling events for many children.
- **Deno:** A secure-by-default JavaScript and TypeScript runtime from Node's original creator.
- **Dependabot / Renovate:** Services that open pull requests to update your dependencies.
- **Destructuring:** Unpacking properties or array items into variables.
- **Dev tools:** The browser's built-in developer panels (Console, Elements, Network, Sources, Performance).
- **`devDependencies`:** Packages needed only for building and testing.
- **DOM (Document Object Model):** The browser's live tree of objects representing the page.
- **DOMPurify:** A library that strips dangerous parts from untrusted HTML.

### E
- **ECMAScript (ES):** The official name of the JavaScript language specification; ES2015 = ES6.
- **Ecma International / TC39:** The standards body and the committee (Technical Committee 39) that evolve JavaScript.
- **Edge (computing):** Running code in data centers near users, e.g. Cloudflare Workers.
- **Electron / Tauri:** Frameworks for desktop apps built with web technology.
- **Engine:** The part that executes JavaScript (V8, SpiderMonkey, JavaScriptCore).
- **Environment variable:** A setting passed to a program from outside, read via `process.env`.
- **ESLint:** The standard JavaScript linter.
- **ESM (ES modules):** The standard module system using `import` and `export`.
- **`eval`:** Runs a string as code; avoid it.
- **Event loop:** The mechanism that runs tasks and microtasks on JavaScript's single thread.
- **Express:** The long-established Node web framework.

### F
- **Falsy / truthy:** Values that act as `false` (the eight falsy values) or `true` (everything else) in conditions.
- **Fastify:** A fast, schema-focused Node web framework.
- **`fetch`:** The built-in function for HTTP requests in browsers and server runtimes.
- **Flat config:** ESLint's current single-file configuration format (`eslint.config.js`).
- **Floating point:** The binary number format behind JavaScript numbers; why `0.1 + 0.2` isn't exactly `0.3`.
- **fnm / nvm / mise:** Version managers for installing and switching Node versions.
- **`FormData`:** A built-in object that reads named fields from a form.

### G
- **Garbage collection:** Automatic freeing of memory that nothing references anymore.
- **Generator:** A `function*` that produces values one at a time with `yield`.
- **Getter:** A class or object method accessed like a property (`get done()`).

### H
- **Higher-order function:** A function that takes or returns another function.
- **Hoisting:** Declarations being processed before code runs; why function declarations work before their line.
- **Hono:** A small, fast web framework built on web-standard Request/Response that runs on many runtimes.
- **htmx:** A library for adding server-driven interactivity through HTML attributes.
- **HTTP status codes:** Numbers summarizing a response: 200 OK, 201 Created, 204 No Content, 400 Bad Request, 404 Not Found, 500 Server Error.
- **`HttpOnly` / `Secure` / `SameSite`:** Cookie flags: hidden from JavaScript, HTTPS-only, and limited on cross-site requests.

### I
- **IEEE 754:** The floating-point standard JavaScript numbers follow.
- **IndexedDB:** The browser's built-in database for larger structured data.
- **Iterable / iterator:** Anything `for...of` can loop over / the object that produces its values one by one.
- **Iterator helpers:** Lazy `map`, `filter`, `take` and friends on any iterator.
- **`Intl`:** The built-in internationalization API for formatting numbers, currencies, dates and plurals.

### J
- **JavaScriptCore:** Safari's and Bun's JavaScript engine.
- **jQuery:** A once-dominant library that smoothed over browser differences.
- **JSDoc:** Comments that document code and can carry type information.
- **JSON (JavaScript Object Notation):** The standard text format for data exchange.
- **JSX:** HTML-like syntax inside JavaScript, used by React and Solid.

### L
- **Layout thrashing:** Alternating DOM writes and layout reads, forcing repeated layout work.
- **Lexical scope:** Scope determined by where code is written.
- **Lighthouse:** Chrome's built-in auditor for performance, accessibility and best practices.
- **Linter:** A tool that flags likely bugs and bad patterns.
- **`localStorage` / `sessionStorage`:** Browser key–value string storage; persistent / per-tab.
- **Lockfile:** `package-lock.json` or `pnpm-lock.yaml`; records exact dependency versions.
- **LTS (Long-Term Support):** A release line that gets fixes for years; use it for real work.

### M
- **`Map` / `Set`:** Built-in collections for key–value pairs with any key type / unique values.
- **Meta-framework:** A full-stack framework wrapping a UI library (Next.js, Nuxt, SvelteKit, Astro).
- **Microtask / macrotask (task):** High-priority queued callbacks (promise reactions) / regular queued callbacks (timers, events).
- **Minify:** Shrinking code by removing whitespace and shortening names for production.
- **Moment.js:** A legacy date library; not recommended for new projects.

### N
- **NaN (Not a Number):** The number value produced by failed math; check with `Number.isNaN`.
- **NestJS:** A structured, Angular-inspired Node backend framework.
- **Next.js / Nuxt / SvelteKit:** Meta-frameworks for React, Vue and Svelte.
- **nginx:** A widely used web server and reverse proxy.
- **Node.js:** The most widely used server-side JavaScript runtime, built on V8.
- **`node:sqlite`:** Node's built-in SQLite database module.
- **`node:test`:** Node's built-in test runner.
- **npm / `npx`:** Node's package manager and registry / its command for running package binaries.
- **Nullish coalescing (`??`):** Uses the right side only when the left is `null` or `undefined`.

### O
- **Optional chaining (`?.`):** Stops property access safely at `null` or `undefined`.
- **Origin:** Scheme + host + port; the unit browsers use for security boundaries.
- **Oxlint:** A very fast Rust-based JavaScript linter.

### P
- **Parameterized query:** SQL with placeholders whose values are sent separately; prevents SQL injection.
- **Playwright:** A tool for automated end-to-end tests in real browsers.
- **pnpm:** A fast, disk-efficient package manager with strict dependency handling.
- **Polyfill:** Code that adds a missing feature to older runtimes.
- **Prettier:** An automatic code formatter.
- **Primitive:** An immutable basic value: string, number, bigint, boolean, undefined, null, symbol.
- **Private field:** A class field prefixed with `#`, inaccessible outside the class.
- **Promise:** An object representing a future result: pending, fulfilled or rejected.
- **Prototype / prototype chain:** The object another object inherits from / the chain of them searched for properties.
- **Prototype pollution:** An attack that writes properties onto `Object.prototype` via unsafe merges.
- **Proxy (dev proxy):** A server feature forwarding requests, like Vite sending `/api` to your backend.
- **Pure function:** A function whose output depends only on its inputs, with no side effects.

### R
- **React / React Native:** The most popular UI library / its framework for native mobile apps.
- **React Router (formerly Remix):** A routing library and full-stack framework for React.
- **Reference:** What a variable holds for an object: its address, not a copy.
- **Regular expression (regex):** A pattern language for matching text.
- **Rendering pipeline:** The browser's steps from code to pixels: style, layout, paint, composite.
- **REPL (Read-Eval-Print Loop):** An interactive prompt for running code, like `node` with no arguments.
- **Rest / spread (`...`):** Gathering remaining items / expanding items into a new array, object or call.
- **REST:** An API style built on HTTP methods (GET, POST, PATCH, DELETE) acting on resources.
- **Reverse proxy:** A server in front of your app that handles HTTPS and forwards requests.
- **Rolldown:** The Rust-based bundler used by current Vite.
- **Runtime:** An engine plus the APIs around it (browser, Node, Deno, Bun).

### S
- **Same-origin policy:** The browser rule that pages can't read responses from other origins without CORS.
- **Scope / scope chain:** Where a name is visible / the nested scopes searched to find a name.
- **Semver (semantic versioning):** `MAJOR.MINOR.PATCH` version numbers that signal breaking changes.
- **Shai-Hulud:** The name given to self-spreading malware campaigns that hit npm in 2025 and 2026.
- **Signals:** Fine-grained reactive values used by Solid, Vue, Svelte, Angular and others.
- **Solid / SolidStart:** A JSX UI library with fine-grained reactivity / its meta-framework.
- **SpiderMonkey:** Firefox's JavaScript engine.
- **SQLite:** A small, file-based SQL database.
- **Stack trace:** The list of function calls leading to an error.
- **Stage (0–4):** Steps a proposal passes through at TC39; Stage 4 means it's in the language.
- **Streams:** Processing data in chunks as it flows rather than all at once.
- **Strict mode:** A safer JavaScript mode, automatic in modules and classes.
- **`structuredClone`:** Built-in deep copy of a value.
- **Supply-chain attack:** Compromising software by tampering with its dependencies.
- **Svelte:** A compiler-based UI framework.
- **Symbol:** A primitive used as a unique property key.
- **systemd:** The Linux service manager used to keep apps running.

### T
- **Template literal:** A backtick string supporting `${}` insertion and multiple lines.
- **Temporal:** The modern built-in date/time API replacing `Date`.
- **Temporal dead zone:** The region before a `let`/`const` declaration where using it throws.
- **`textContent` / `innerHTML`:** Set an element's content as plain text / as parsed HTML.
- **`this`:** A per-call reference to the object a regular function was called on.
- **Top-level `await`:** Using `await` outside any function in an ES module.
- **Tree-shaking:** Removing unused code from a bundle.
- **Trusted publishing:** Publishing npm packages from CI using short-lived identity tokens instead of stored secrets.
- **Type stripping:** Node removing TypeScript annotations so `.ts` files run directly.
- **TypeScript:** JavaScript plus static type annotations checked by a compiler (`tsc`).
- **`typeof`:** An operator returning a value's type as a string.
- **Typosquatting:** Publishing malicious packages with names similar to popular ones.

### U
- **Unhandled rejection:** A rejected promise nobody caught; crashes Node by default.

### V
- **V8:** Google's JavaScript engine in Chrome, Edge, Node and Deno.
- **Valibot / Zod:** Libraries for validating data against a schema.
- **Vanilla JavaScript:** Plain JavaScript without a framework.
- **Version manager:** A tool for installing and switching runtime versions.
- **Vite:** The standard fast dev server and build tool.
- **Vitest:** A Vite-powered test framework.
- **Vue:** A progressive, approachable UI framework.

### W
- **Web Components:** Browser-native custom elements for reusable widgets.
- **Web Worker / worker thread:** A separate thread for heavy work in the browser / in Node.
- **`WeakMap` / `WeakSet`:** Collections that hold object keys weakly, letting them be garbage-collected.
- **Workspaces:** Package-manager support for several packages in one repository.

### X
- **XSS (Cross-Site Scripting):** Injecting a script into a page other users see.

---

## Appendix C: Where to Learn More

You're pro enough to build and ship. Here's where to go deeper.

### Books
- ***Eloquent JavaScript* (Marijn Haverbeke, No Starch Press):** A thoughtful, exercise-heavy tour of the language, free to read online at `eloquentjavascript.net`.
- ***JavaScript: The Definitive Guide* (David Flanagan, O'Reilly):** The thorough reference to keep on the shelf for "how exactly does this work?"
- ***You Don't Know JS Yet* (Kyle Simpson):** A deep dive into scope, closures and types; free on GitHub.
- ***Learning TypeScript* (Josh Goldberg, O'Reilly):** A clear, practical path from JavaScript to TypeScript.
- ***Node.js Design Patterns* (Mario Casciaro and Luciano Mammino, Packt):** Streams, async patterns and architecture for serious Node work.

### Official Docs and References
- **MDN Web Docs (`developer.mozilla.org`):** The best reference for JavaScript and every browser API. Your default search target.
- **`javascript.info`:** A modern, well-organized tutorial from basics to advanced topics.
- **Node.js docs (`nodejs.org/docs`):** Each API page shows its stability level, which matters for newer features.
- **TypeScript Handbook (`typescriptlang.org/docs`):** The official guide, with an in-browser playground.
- **Vite, Vitest, ESLint and Hono docs:** Short, current and full of examples.
- **Can I use (`caniuse.com`):** Which browsers support which features.
- **web.dev:** Google's guides on performance, accessibility and modern web practices.
- **TC39 proposals (`github.com/tc39/proposals`):** See what's coming to the language and at which stage.

### YouTube and Video
- **Fireship:** Fast, funny overviews of tools and concepts ("in 100 seconds").
- **Web Dev Simplified:** Clear beginner-friendly explanations of JavaScript and web topics.
- **Kevin Powell:** The best CSS teacher on YouTube; you'll need CSS alongside JavaScript.
- **"What the heck is the event loop anyway?" (Philip Roberts, JSConf EU 2014):** The classic event-loop talk; still the best visual explanation.

### Newsletters and Communities
- **JavaScript Weekly and Node Weekly:** One email a week with the important releases and articles.
- **Hacker News (`news.ycombinator.com`):** Where new tools and candid engineering debates surface first.
- **r/learnjavascript:** A friendly place for beginner questions.
- **The framework Discords (Vite, Svelte, Vue, Hono and others):** Helpful communities, often with maintainers present.

### Hands-On Practice
- **The Odin Project (`theodinproject.com`):** A free, project-based full-stack curriculum.
- **freeCodeCamp (`freecodecamp.org`):** Free certifications with hundreds of exercises.
- **Exercism JavaScript track (`exercism.org`):** Small exercises with free mentor feedback.
- **Frontend Mentor (`frontendmentor.io`):** Realistic designs to build, great for DOM and CSS practice.
- **JavaScript30 (`javascript30.com`):** Wes Bos's free 30-day vanilla JavaScript challenge.

### One Final Rule of Being "Pro Enough"
Build small things, often, in plain JavaScript first. Read the error message before you search it, read the docs before you install a package, and never ship code you can't explain. Do that, and every new framework becomes just another tool in a belt you already know how to wear.
