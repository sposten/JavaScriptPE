# JavaScriptPE — The "Pro Enough" Guide to JavaScript

A friendly, practical, zero-gatekeeping guide to modern JavaScript for students and new software engineers: the language, async and the browser, the everyday toolbelt, and a full-stack app you build yourself.

## Files in This Repository

- **[`pro-enough-javascript-guide.md`](pro-enough-javascript-guide.md)** — Full Markdown source (with Mermaid diagrams, tables, and exercises).
- **[`pro-enough-javascript-guide.html`](pro-enough-javascript-guide.html)** — Standalone, offline, print-ready HTML handout.
- **[`pro-enough-javascript-guide.pdf`](pro-enough-javascript-guide.pdf)** — Ready-to-share PDF version.

## What's Inside

1. **Part 1: The Foundations** — Why JavaScript runs the browser, servers, desktop, mobile and the edge; the 90-second history (Netscape 1995, ECMAScript, the browser wars, ES5, ES2015, yearly editions, Node.js, npm); engines vs. runtimes (browsers, Node.js, Deno, Bun); dev tools, the console, the Node REPL and a project folder.
2. **Part 2: The Language Core** — Values and types, `let`/`const` (and why not `var`), equality and coercion, numbers/BigInt/strings/template literals, objects and arrays, destructuring/spread/`?.`/`??`, functions, scope and closures, `this` demystified, prototypes and classes (private fields), ESM vs. CommonJS, iteration and iterator helpers, `Map`/`Set`/`WeakMap`, errors and JSON, dates and Temporal, regular expressions.
3. **Part 3: Async JavaScript and the Browser** — The event loop (tasks vs. microtasks) with diagrams, callbacks, promises and `async`/`await`, `fetch`, timers and `AbortController`, the DOM, events and delegation, forms and `localStorage`, the rendering pipeline and accessibility basics.
4. **Part 4: The Everyday Toolbelt** — npm and pnpm, `package.json`, lockfiles and semver; Vite, ESLint and Prettier; Node's test runner, Vitest and debugging; adopting TypeScript incrementally and Node's type stripping; Node backends with `http`, Hono and Express, env vars, files and streams.
5. **Part 5: Hands-On: Build Quest Log** — A complete full-stack app: vanilla JS frontend with Vite, a Hono + `node:sqlite` API, `node --test` and Vitest tests, linting, the production build and deploy notes.
6. **Part 6: The Real World** — Security (XSS, CSRF, CORS, npm supply chain, `eval`, prototype pollution), the framework landscape explained honestly (React, Vue, Svelte, Angular, Solid, Next.js, Nuxt, SvelteKit, Astro), and a "Something broke, now what?" troubleshooting playbook.
7. **Appendix A:** The "Pro Enough" JavaScript Cheat Sheet, grouped by job.
8. **Appendix B:** A–Z Glossary of every term and tool in the guide.
9. **Appendix C:** Where to Learn More (books, docs, YouTube, newsletters, communities and practice sites).

## Read It Online

The latest edition of this guide, and the rest of the series, is free at **[proenough.com/guides](https://proenough.com/guides/)**.

## Suggest a Change

Corrections and improvements are welcome. [Open an issue](../../issues/new/choose) to flag a mistake, or send a pull request that edits `pro-enough-javascript-guide.md` (the HTML and PDF are rebuilt after merging). See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the details.

## Build

```bash
~/Claude/pe-guides-kit/.venv/bin/python ~/Claude/pe-guides-kit/build_guide.py ~/Claude/JavaScriptPE/pro-enough-javascript-guide.md
```

Writes the `.html` and `.pdf` next to the `.md` (Mermaid diagrams are rendered to inline SVG at build time).

## License

© 2026 Sam Posten, ProEnough LLC. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (see [`LICENSE`](LICENSE)). You're free to read, print, share, and adapt it, including for classes and workshops, as long as you credit "Sam Posten, ProEnough LLC (proenough.com)" and share adapted versions under the same license.
