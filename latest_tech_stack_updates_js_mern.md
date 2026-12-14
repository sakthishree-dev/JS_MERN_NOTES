# Latest Tech Stack Updates 

## JavaScript, React, Node.js, Express, MongoDB & Mongoose

This version explains each update using the same simple pattern:

1. **The problem:** What was difficult before?
2. **The idea:** What does the new feature do?
3. **Example:** A small, realistic piece of code.
4. **What happens:** What the code returns or changes.
5. **When useful:** When you might use it in a real project.



---

# 1. JavaScript (ECMAScript)

**Version :** ECMAScript 2026 (ES2026).

JavaScript updates often add built-in methods so that we do not need to write as much helper code ourselves.

## 1.1 `Array.fromAsync()`

### The problem

Imagine an API gives you data page by page. Each page arrives asynchronously. You want to collect all the results into one normal array.

Without `Array.fromAsync()`, you can use `for await...of` and push each result into an array:

```javascript
async function* fetchPages() {
  yield "Page 1";
  yield "Page 2";
}

const pages = [];

for await (const page of fetchPages()) {
  pages.push(page);
}

console.log(pages); // ["Page 1", "Page 2"]
```

### The simpler way

`Array.fromAsync()` does that collection for you:

```javascript
async function* fetchPages() {
  yield "Page 1";
  yield "Page 2";
}

const pages = await Array.fromAsync(fetchPages());

console.log(pages); // ["Page 1", "Page 2"]
```

### Understand the important parts

- `async function*` creates an **async generator**. It can produce values over time.
- `yield` sends out one value at a time.
- `Array.fromAsync()` collects those values into an array.
- `await` waits until the collection is finished.

**Real-world example:** You are reading several pages of API results and want one array containing all the records.

**Remember:** `Array.fromAsync()` is useful when the input is asynchronous. For an ordinary array, use `Array.from()` or the array directly.

---

## 1.2 `Map` and `WeakMap`: `getOrInsert()` and `getOrInsertComputed()`

First, understand the problem these methods solve.

A `Map` stores data as **key-value pairs**:

```javascript
const userRoles = new Map();

userRoles.set("alex", "admin");

console.log(userRoles.get("alex")); // "admin"
```

Suppose Alex's role is not already stored. You want to use `"guest"` as the default role.

### The old way

```javascript
const userRoles = new Map();

if (!userRoles.has("alex")) {
  userRoles.set("alex", "guest");
}

const role = userRoles.get("alex");

console.log(role); // "guest"
```

This works, but it needs multiple lines.

### New method: `getOrInsert()`

```javascript
const userRoles = new Map();

const role = userRoles.getOrInsert("alex", "guest");

console.log(role); // "guest"
```

**What happened?**

- JavaScript checks whether `"alex"` exists in the Map.
- If it exists, its existing value is returned.
- If it does not exist, `"guest"` is stored and returned.

If you call it again, the existing value is returned instead of replacing it:

```javascript
userRoles.set("alex", "admin");

const role = userRoles.getOrInsert("alex", "guest");

console.log(role); // "admin"
```

The default value is used only when the key is missing.

### New method: `getOrInsertComputed()`

Use this when creating the default value requires running a function.

```javascript
function loadHeavyConfig() {
  console.log("Loading configuration...");
  return { theme: "dark", language: "en" };
}

const userRoles = new Map();

const config = userRoles.getOrInsertComputed(
  "admin",
  () => loadHeavyConfig()
);

console.log(config);
// { theme: "dark", language: "en" }
```

**Why is there a function `() => loadHeavyConfig()`?**

It tells JavaScript: "Run `loadHeavyConfig()` only if the key is missing."

The function is called a **callback**. We pass the function itself instead of calling it immediately.

Compare:

```javascript
// Pass a function. JavaScript can call it only when needed.
userRoles.getOrInsertComputed("admin", () => loadHeavyConfig());

// Call the function immediately, before getOrInsert receives the result.
userRoles.getOrInsert("admin", loadHeavyConfig());
```

The second example runs `loadHeavyConfig()` immediately, even if the key already exists. That is why `getOrInsertComputed()` is useful for expensive work.

### What about `WeakMap`?

A `WeakMap` is similar to a `Map`, but its keys must be objects (or non-registered symbols where supported), and it does not keep those objects alive just because they are keys.

A common use is storing extra information about an object:

```javascript
const objectMeta = new WeakMap();

const userObj = { id: 1 };

const meta = objectMeta.getOrInsertComputed(
  userObj,
  () => ({ visited: true })
);

console.log(meta); // { visited: true }
```

**Remember:**
- `getOrInsert(key, value)`: use a ready-made default value.
- `getOrInsertComputed(key, callback)`: create the default value only if needed.
- The same idea is available for `Map` and `WeakMap`.

---

## 1.3 `Math.sumPrecise()`

### The problem: floating-point precision

Computers do not store every decimal number exactly. Because of this, some calculations can produce surprising results.

For example:

```javascript
console.log(0.1 + 0.2);
// 0.30000000000000004
```

This is called a **floating-point precision issue**.

It can also affect adding a list of numbers:

```javascript
const numbers = [1e16, 1, -1e16];

const total = numbers.reduce((sum, number) => sum + number, 0);

console.log(total); // 0
```

Mathematically, the answer should be `1`. But normal floating-point addition loses the small `1` during the calculation.

### The new method

```javascript
const numbers = [1e16, 1, -1e16];

console.log(Math.sumPrecise(numbers)); // 1
```

`Math.sumPrecise()` is designed to reduce precision loss when adding many numbers.

**Real-world example:** Adding a large collection of values where small rounding differences matter.

**Remember:** It improves summation accuracy. It does not make every JavaScript decimal calculation perfectly exact.

---

## 1.4 `Error.isError()`

### The problem

When something goes wrong, JavaScript may give you an `Error` object. You may want to check whether a caught value is really an error.

The familiar approach is:

```javascript
try {
  JSON.parse("{ invalid json");
} catch (err) {
  if (err instanceof Error) {
    console.log("This is an error:", err.message);
  }
}
```

However, `instanceof Error` can fail in some situations, such as when the error comes from another iframe or JavaScript environment.

### The new method

```javascript
try {
  JSON.parse("{ invalid json");
} catch (err) {
  if (Error.isError(err)) {
    console.log("Confirmed Error:", err.message);
  }
}
```

`Error.isError(value)` checks whether the value is an actual Error object.

**Remember:** It is a more reliable error check across different JavaScript environments.

---

## 1.5 Native Base64 and Hex support for `Uint8Array`

### First, understand the problem

Computers store files and other binary data as bytes. Sometimes we need to represent those bytes as text so that they can be sent or stored in a text-based format.

Two common text representations are:

- **Base64:** represents binary data using a set of text characters.
- **Hexadecimal (Hex):** represents each byte using two hexadecimal characters.

For example, the text `"Hi"` is represented by these two byte values:

```javascript
const bytes = new Uint8Array([72, 105]);
```

### Convert bytes into text

```javascript
const bytes = new Uint8Array([72, 105]);

const base64 = bytes.toBase64();
const hex = bytes.toHex();

console.log(base64); // "SGk="
console.log(hex);    // "4869"
```

### Convert the text back into bytes

```javascript
const decoded = Uint8Array.fromBase64("SGk=");

console.log(decoded); // Uint8Array [72, 105]
```

**What is `Uint8Array`?**

It is an array-like structure that stores numbers from `0` to `255`. Each number represents one byte.

**Remember:** These methods provide built-in conversion. They do not encrypt the data; Base64 and Hex are encodings, not security features.

---

## 1.6 `Iterator.concat()`

### The problem

You have two groups of users. You want to process them one after another.

One option is to combine both arrays first:

```javascript
const localUsers = ["Alice", "Bob"];
const remoteUsers = ["Charlie", "Dana"];

const allUsers = [...localUsers, ...remoteUsers];

for (const user of allUsers) {
  console.log(user);
}
```

This creates a new array containing all the values.

### The new method

```javascript
const localUsers = ["Alice", "Bob"].values();
const remoteUsers = ["Charlie", "Dana"].values();

const allUsers = Iterator.concat(localUsers, remoteUsers);

for (const user of allUsers) {
  console.log(user);
}
```

Output:

```text
Alice
Bob
Charlie
Dana
```

### What does "lazy" mean here?

`Iterator.concat()` does not need to create one large combined array first. It gives you values as you iterate through the combined sequence.

**Remember:** Use it when you want to process multiple iterators one after another without first building a combined array.

---

## 1.7 `JSON.parse()` source text access and `JSON.rawJSON()`

This feature is easier to understand if we first look at a problem involving very large numbers.

### The problem: JavaScript can lose precision with very large JSON numbers

JavaScript's normal `Number` type cannot safely represent every very large integer.

```javascript
const json = '{"id": 900719925474099312345}';

const data = JSON.parse(json);

console.log(data.id); // The exact original integer may be lost.
```

After parsing, the original number may already have lost precision.

### Part A: Read the original number text with `context.source`

```javascript
const json = '{"id": 900719925474099312345}';

const data = JSON.parse(json, (key, value, context) => {
  if (key === "id") {
    return BigInt(context.source);
  }

  return value;
});

console.log(data.id); // 900719925474099312345n
```

Understand the parts:

- `JSON.parse()` converts JSON text into JavaScript values.
- The second argument is a **reviver function**. It lets you inspect or change parsed values.
- `context.source` gives the original text for the value being processed.
- `BigInt()` converts that text into a BigInt, which can represent very large integers.
- The `n` at the end of the output indicates a BigInt value.

### Part B: Use `JSON.rawJSON()` when creating JSON

Normally, `JSON.stringify()` converts JavaScript values into JSON text. `JSON.rawJSON()` lets you insert a valid raw JSON value directly.

```javascript
const raw = JSON.rawJSON("900719925474099312345");

const result = JSON.stringify({ id: raw });

console.log(result);
// {"id":900719925474099312345}
```

Without raw JSON handling, you could accidentally serialize a large number as a quoted string or lose precision before serialization.

**Remember:**
- `context.source`: access the original JSON text while parsing.
- `JSON.rawJSON()`: insert valid raw JSON text while stringifying.
- `BigInt` is useful for integers larger than JavaScript's safe integer range.

---

# 2. React

**Version:** React 19.3.0.

React updates often make UI transitions, browser interactions, and server/client integration easier.

## 2.1 `<ViewTransition>` and `addTransitionType()`

### The problem

Imagine a slideshow with three slides. When the user clicks **Next**, the text changes immediately. You want the old slide to move out and the new slide to appear with a smooth animation.

### The idea

- `<ViewTransition>` marks the UI that should participate in a view transition.
- `startTransition()` marks a state update as a transition.
- `addTransitionType()` labels the reason or direction of the transition, such as `"next"` or `"prev"`.

### Example

```jsx
import {
  ViewTransition,
  addTransitionType,
  useState,
  startTransition
} from "react";

const slides = [
  "Welcome to React",
  "Smooth View Transitions",
  "No extra animation library"
];

function SlideShow() {
  const [index, setIndex] = useState(0);

  function goToSlide(nextIndex, direction) {
    startTransition(() => {
      addTransitionType(direction);
      setIndex(nextIndex);
    });
  }

  return (
    <div>
      <ViewTransition key={index}>
        <div className="slide-card">{slides[index]}</div>
      </ViewTransition>

      <button
        onClick={() =>
          goToSlide((index + 1) % slides.length, "next")
        }
      >
        Next Slide
      </button>
    </div>
  );
}
```

### What happens when the user clicks Next?

1. `index` stores the currently selected slide number.
2. The button calculates the next slide number.
3. `startTransition()` marks the update as a transition.
4. `addTransitionType("next")` labels it as a forward movement.
5. `setIndex()` updates the state.
6. React can coordinate the view transition for the changed content.

**Remember:** This is for making UI changes feel smoother. It does not replace normal state management.

---

## 2.2 Fragment Refs (`FragmentInstance` API)

### First, understand a Fragment

A React component sometimes needs to return multiple sibling elements.

Without a Fragment, you might add an extra `<div>`:

```jsx
function UserInfo() {
  return (
    <div>
      <h2>Alex</h2>
      <p>Admin</p>
    </div>
  );
}
```

But that `<div>` exists only to wrap the two elements. A Fragment lets you group them without adding an extra DOM element:

```jsx
function UserInfo() {
  return (
    <>
      <h2>Alex</h2>
      <p>Admin</p>
    </>
  );
}
```

### What was difficult before?

Suppose you want to observe or scroll a group of sibling elements. A normal `ref` is usually attached to one DOM element. A Fragment does not create one wrapper DOM element to attach that ref to.

### The newer idea

The Fragment Refs API lets you attach a ref to an explicit `<Fragment>` and work with its children through a `FragmentInstance`.

The  list methods such as:

- `focus()` and `focusLast()` — manage focus.
- `observeUsing()` and `unobserveUsing()` — start or stop observing the Fragment's child elements.
- `scrollIntoView()` — scroll the Fragment's content into view.
- `getClientRects()` — read layout rectangles.
- `addEventListener()` and `removeEventListener()` — manage events.

### Example

```jsx
import { Fragment, useRef, useEffect } from "react";

function ObservedList({ items }) {
  const fragmentRef = useRef(null);

  useEffect(() => {
    const fragmentInstance = fragmentRef.current;

    if (!fragmentInstance) return;

    const observer = new IntersectionObserver((entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          console.log("Visible item:", entry.target.textContent);
        }
      });
    });

    fragmentInstance.observeUsing(observer);

    return () => {
      fragmentInstance.unobserveUsing(observer);
    };
  }, []);

  return (
    <>
      <button onClick={() => fragmentRef.current?.scrollIntoView()}>
        Scroll to List
      </button>

      <Fragment ref={fragmentRef}>
        {items.map((item) => (
          <p key={item.id}>{item.title}</p>
        ))}
      </Fragment>
    </>
  );
}
```

### Understand the flow

1. `useRef(null)` creates a place to store the Fragment reference.
2. `<Fragment ref={fragmentRef}>` attaches the ref to the Fragment.
3. `fragmentRef.current` gives access to the Fragment instance after rendering.
4. `observeUsing(observer)` observes its child elements.
5. The observer callback runs when an item becomes visible.
6. The cleanup function stops observing when the component is removed.

**Important:** This example uses `<Fragment ref={...}>`, not the shorthand `<>...</>` because the ref is attached to the explicit Fragment.

---

## 2.3 Trusted Types support

### The problem: unsafe HTML

Imagine your app displays HTML received from an external source or user input.

If you insert untrusted HTML directly into a page, an attacker may inject harmful JavaScript. This is a type of **Cross-Site Scripting (XSS)** attack.

For example, blindly inserting user-provided HTML is dangerous:

```jsx
<div dangerouslySetInnerHTML={{ __html: rawHtml }} />
```

The name `dangerouslySetInnerHTML` is a warning: you must be careful about what HTML you insert.

### The idea

The browser's Trusted Types API helps enforce a policy for values that are inserted into sensitive DOM locations.

React DOM supports Trusted Types values. You still need to create a policy that sanitizes the input.

### Example

```jsx
const escapePolicy = window.trustedTypes.createPolicy(
  "my-escape-policy",
  {
    createHTML: (input) => sanitizeHtml(input)
  }
);

function SafeBanner({ rawHtml }) {
  const trustedHtml = escapePolicy.createHTML(rawHtml);

  return (
    <div dangerouslySetInnerHTML={{ __html: trustedHtml }} />
  );
}
```

### Understand the flow

1. `rawHtml` is the HTML string you received.
2. `sanitizeHtml()` must clean unsafe content. In a real project, use a trusted sanitizer such as DOMPurify.
3. `createHTML()` creates a TrustedHTML value according to your policy.
4. React passes that TrustedHTML value to the browser.

**Important:** Trusted Types support does not automatically sanitize HTML. Your policy and sanitizer are still your responsibility.

---

## 2.4 `use(browser())` — browser-only rendering

### The problem

Some code can run only in a browser because it uses browser objects such as:

- `window`
- `document`
- `localStorage`

But React applications may also render components on a server. The server does not have browser objects such as `window`.

For example:

```jsx
function BrowserOnlyWidget() {
  return <p>Window width: {window.innerWidth}px</p>;
}
```

This can fail if it runs during server-side rendering.

### The idea

 `use(browser())` as a way to suspend the component during server rendering and allow it to render in the browser.

### Example

```jsx
"use client";

import { use, Suspense } from "react";
import { browser } from "react-dom";

function BrowserOnlyWidget() {
  use(browser());

  return <p>Window width: {window.innerWidth}px</p>;
}

export default function App() {
  return (
    <Suspense fallback={<p>Loading widget...</p>}>
      <BrowserOnlyWidget />
    </Suspense>
  );
}
```

### What happens?

1. The component calls `use(browser())`.
2. During server rendering, it suspends instead of trying to read `window`.
3. The nearest `<Suspense>` displays `Loading widget...`.
4. In the browser, the component can render and read `window.innerWidth`.

**Remember:** This is for code that genuinely needs the browser. It is not a general replacement for understanding server-side rendering or client components.

---

## 2.5 Direct `<Context>` rendering in Server Components

### First, understand Context

React Context lets you share a value with many components without passing the same prop through every level.

For example, an app may need to share the logged-in user's information with the dashboard, profile, and navigation components.

### Traditional setup

You create a Context:

```jsx
// user-context.js
"use client";

import { createContext } from "react";

export const UserContext = createContext(null);
```

Create a separate Provider component:

```jsx
// UserProvider.jsx
"use client";

import { UserContext } from "./user-context";

export default function UserProvider({ user, children }) {
  return (
    <UserContext.Provider value={user}>
      {children}
    </UserContext.Provider>
  );
}
```
Traditionally, you might also create a separate Client Component to act as the Context Provider.

Create a separate Provider component:

```jsx
// ServerComponent.jsx

import UserProvider from "./UserProvider";

export default function Page({ user }) {
  return (
    <UserProvider user={user}>
      <Dashboard />
    </UserProvider>
  );
}
```

### The newer idea 

A Server Component can import the Client Context and render it directly:

```jsx
// user-context.js
"use client";

import { createContext } from "react";

export const UserContext = createContext(null);
```

```jsx
// ServerComponent.jsx
import { UserContext } from "./user-context";

export default function Page({ user }) {
  return (
    <UserContext value={user}>
      <Dashboard />
    </UserContext>
  );
}
```

### Understand the example

- `UserContext` is the shared Context object.
- `value={user}` provides the current user's information.
- Components inside the Context can read the value with `useContext(UserContext)` in an appropriate Client Component.

**Remember:** The update removes the need for a separate wrapper Provider component in the described setup. It does not mean that every component using Context automatically becomes a Server Component.

---

## React Compiler and other React 19 concepts

### React Compiler

React Compiler is a separate build-time tool. It analyzes your React code and can automatically memoize components and hooks.

Memoization means reusing a previous result when the relevant inputs have not changed.

Without automatic memoization, developers sometimes use:

- `useMemo()`
- `useCallback()`
- `React.memo()`

React Compiler can reduce the need to write these manually. It is not simply a feature that becomes active because you installed React 19.3; it must be installed and configured in the build setup.

### Other React 19 concepts 

- **Actions and `useActionState`:** Help manage form actions and their pending or error states.
- **`use()` Hook:** Can read a Promise or Context during rendering, subject to React's rules.

---

# 3. Node.js

**Versions:**
- Node.js 26.15.0 — Active LTS.
- Node.js 24.24.0 and 22.24.0 — Maintenance LTS.
- Node.js 27 alpha — preview/alpha line.

Node.js lets JavaScript run outside the browser. These updates add more capabilities directly to the Node.js runtime.

## 3.1 Temporal API

### The problem with the old `Date` object

Working with dates and time zones using the traditional `Date` API can be confusing.

For example, adding days, comparing dates, or handling different time zones often requires extra care.

### The idea

The Temporal API provides more specific date and time types. it as immutable and time-zone-aware.

**Immutable** means an existing date/time value is not changed. An operation creates a new value.

### Example: find the date one week later

```javascript
const today = Temporal.PlainDate.from("2026-12-14");

const nextWeek = today.add({ days: 7 });

console.log(nextWeek.toString()); // "2026-12-21"
```

### Understand the code

- `Temporal.PlainDate.from(...)` creates a date without a time or time zone.
- `.add({ days: 7 })` calculates a new date seven days later.
- `today` remains unchanged.
- `nextWeek` stores the new date.

### Example: a meeting in India

```javascript
const meeting = Temporal.ZonedDateTime.from(
  "2026-12-14T14:00:00[Asia/Kolkata]"
);

console.log(meeting.toInstant().toString());
```

This creates a date and time with the `Asia/Kolkata` time zone, then converts it to a universal instant.

**Remember:** Use the Temporal types that match what you are representing: a date, a time, a date-time, or a date-time in a particular time zone.

---

## 3.2 Native TypeScript execution

### The problem

Suppose you have a TypeScript file named `app.ts`. Traditionally, you may need tools such as `ts-node` or `tsx`, or you may compile TypeScript before running the resulting JavaScript.

### The idea

 Node.js running TypeScript files directly by stripping type annotations.

### Example

```typescript
interface User {
  name: string;
  role: "admin" | "member";
}

function greet(user: User): string {
  return `Welcome, ${user.name} (${user.role})`;
}

console.log(greet({ name: "Alex", role: "admin" }));
```

Run it as:

```bash
node greet.ts
```
- Stripping does not mean deleting code from your file. It means removing TypeScript-only syntax internally so Node.js can execute the JavaScript logic.

Output:

```text
Welcome, Alex (admin)
```

### Important difference

Node.js stripping TypeScript types does not mean it performs full TypeScript type-checking.

For example, a type error may not be caught just by running the file. Use the TypeScript compiler (`tsc`) when you need static type-checking.

**Remember:** Direct execution can remove the extra runtime setup for simple TypeScript files, but it does not replace type-checking.

---

## 3.3 Built-in `node:sqlite` module

### The problem

You want a small local database for a prototype or command-line tool. Earlier, you might install a separate SQLite package.

### The idea

a built-in Node.js module called `node:sqlite`.

### Example

```javascript
import { DatabaseSync } from "node:sqlite";

// Create an in-memory database
const db = new DatabaseSync(":memory:");

// Create a table
db.exec(`
  CREATE TABLE tasks (
    id INTEGER PRIMARY KEY,
    title TEXT
  )
`);

// Insert one task
const insert = db.prepare(
  "INSERT INTO tasks (title) VALUES (?)"
);

insert.run("Learn Node.js");

// Read tasks
const query = db.prepare("SELECT * FROM tasks");

console.log(query.all());
// [{ id: 1, title: "Learn Node.js" }]
```

### Understand the flow

1. `new DatabaseSync(":memory:")` creates a database stored in memory.
2. `CREATE TABLE` creates a table named `tasks`.
3. `prepare()` prepares an SQL statement.
4. `run()` executes the insert.
5. `all()` returns all matching rows.

**Remember:** `:memory:` means the database is temporary and stored in memory. It is not a permanent database file.

---

## 3.4 Node.js Permission Model

### The problem

Imagine a Node.js app only needs to read one configuration file. But if the process has broad operating-system permissions, a bug or malicious code might access other files too.

### The idea

The Permission Model lets you restrict what a Node.js process is allowed to access.

T permissions for areas such as file-system access, network access, child processes, and worker threads.

### Example

Run Node.js with restricted file access:

```bash
node --permission --allow-fs-read=/app/config.json server.js
```

This allows the process to read the specified configuration file.

 `process.permission.drop()` as an API in active development:

```javascript
import fs from "node:fs";

const config = fs.readFileSync("/app/config.json", "utf8");

// Drop file-system read permission after loading the config
process.permission.drop("fs.read");

console.log(process.permission.has("fs.read")); // false
```

### Why drop a permission?

The app needed file access during startup to read its configuration. After that, it may no longer need file access.

Dropping the permission reduces what the process can do later.

**Remember:** The Permission Model follows the security idea of giving a process only the access it needs.

---

## 3.5 Runtime upgrades: V8 and Undici

These are improvements inside Node.js rather than methods you normally call directly.

### V8 engine

V8 is the JavaScript engine that executes JavaScript. Node.js uses V8.

When V8 is upgraded, Node.js can receive:
- New JavaScript language features.
- Performance improvements.
- Improvements to arrays and iterators.

### Undici

Undici is the HTTP client engine used by Node.js's built-in `fetch()` implementation.

An upgrade can improve HTTP performance and standards compliance.

### Legacy API removal

When Node.js removes old internal APIs, applications that depend on those APIs may need updates.

**Remember:** You usually benefit from runtime upgrades by using a supported Node.js version. You do not need to manually use V8 or Undici for ordinary application code.

---

# 4. Express.js

**Version:** Express 5.3.0.

Express is a Node.js web framework. It helps you create API routes and middleware.

For example:

```javascript
app.get("/users", (req, res) => {
  res.json([{ name: "Alex" }]);
});
```

The updates below focus on error handling, route patterns, monitoring, and HTTP behavior.

## 4.1 Automatic async error handling

### The problem in Express 4

Imagine an API route gets a user from a database. The database operation is asynchronous and may fail.

In Express 4, developers commonly had to catch the error and pass it to `next(err)`:

```javascript
app.get("/users/:id", async (req, res, next) => {
  try {
    const user = await getUserFromDb(req.params.id);
    res.json(user);
  } catch (err) {
    next(err);
  }
});
```

If you forgot to forward the error, your error-handling middleware might not receive it correctly.

### The simpler behavior in Express 5

Express 5 automatically forwards a rejected Promise or thrown error from an async route handler to error-handling middleware.

```javascript
app.get("/users/:id", async (req, res) => {
  const user = await getUserFromDb(req.params.id);

  res.json(user);
});

app.use((err, req, res, next) => {
  res.status(500).json({ error: err.message });
});
```

### What happens if the database call fails?

1. `getUserFromDb()` rejects or throws an error.
2. Express 5 catches the async failure.
3. Express forwards the error to the error-handling middleware.
4. The middleware sends a `500` response.

**Remember:** Express 5 handles rejected Promises from async route handlers automatically. You should still write useful error-handling middleware and return appropriate status codes.

---

## 4.2 Safer path route matching syntax

### First, understand routes

A route tells Express which code should run for a particular URL.

```javascript
app.get("/users", (req, res) => {
  res.send("Users page");
});
```

A route can also contain parameters:

```javascript
app.get("/users/:id", (req, res) => {
  res.send(`User ID: ${req.params.id}`);
});
```

For `/users/25`, `req.params.id` is `"25"`.

### What changed?

 Express 5's updated route syntax:

- Wildcards need names -> A wildcard matches multiple path segments.
- Optional segments use braces.
- Inline regular-expression patterns in route strings are removed.

### Example A: named wildcard

```javascript
app.get("/files/*splat", (req, res) => {
  res.json({ pathSegments: req.params.splat });
});
```

A request such as `/files/a/b/c.pdf` matches the route. The wildcard captures the remaining path segments.

### Example B: optional file extension

```javascript
app.get("/report{.:format}", (req, res) => {
  res.send(`Format: ${req.params.format || "html"}`);
});
```

This route can match:
- `/report`
- `/report.csv`

The extension is optional because it is inside `{...}`.

**Remember:** Follow Express 5's route syntax when upgrading from Express 4. Validate user input separately rather than relying on complex patterns inside route strings.

---

## 4.3 Tracing with `diagnostics_channel`

### The problem

In a real backend, a request may pass through multiple middleware functions and route handlers.

When a request is slow or fails, you want to know:
- Which route was called?
- Which handler started?
- Did an error occur?

### The idea

Express's router publishing tracing information through Node.js's `diagnostics_channel`.

Monitoring tools can subscribe to that information instead of changing or patching Express internals.

### Example

```javascript
import diagnosticsChannel from "node:diagnostics_channel";

diagnosticsChannel
  .tracingChannel("express.router.request")
  .subscribe({
    start({ req, route, handler }) {
      console.log(
        `[START] ${req.method} ${route || req.url} -> ${handler.name || "anonymous"}`
      );
    },

    error({ req, handler, error }) {
      console.error(
        `[ERROR] ${req.method} ${req.url} failed in ${handler.name || "anonymous"}:`,
        error
      );
    }
  });
```

### Understand the example

- `tracingChannel(...)` gets the named tracing channel.
- `subscribe(...)` registers callbacks to receive tracing events.
- `start(...)` runs when the traced operation starts.
- `error(...)` runs when the traced operation reports an error.

**Real-world use:** Monitoring and debugging a busy API.

**Remember:** This is observability. It helps you see what your application is doing; it does not itself fix slow routes.

---

## 4.4 HTTP `QUERY` method and `req.fresh`

### First, understand the usual HTTP methods

- `GET`: request data.
- `POST`: submit data or create something.
- `PUT` / `PATCH`: update something.
- `DELETE`: remove something.

TExpress 5 support for the HTTP `QUERY` method. It is intended for safe, idempotent, cacheable queries that send query information in a request body.

### Example

```javascript
app.use(express.json());

app.query("/reports", (req, res) => {
  res.set("ETag", '"report-v1"');

  if (req.fresh) {
    return res.sendStatus(304);
  }

  res.json({
    filter: req.body,
    rows: [1, 2, 3]
  });
});
```

### Understand the code

- `express.json()` reads a JSON request body and makes it available as `req.body`.
- `app.query()` defines a route for the `QUERY` method.
- `ETag` is a response header used to identify a version of a resource.
- `req.fresh` checks whether the request's cache validators indicate that the client's copy is still fresh.
- `304 Not Modified` tells the client that it can reuse its cached copy.

**Remember:** This is a more specialized HTTP feature. Most everyday CRUD APIs will still mainly use GET, POST, PUT/PATCH, and DELETE.

---

## 4.5 Other Express 5 improvements

### `Uint8Array` support

`res.send()` can send a `Uint8Array` directly. This is useful when working with binary data.

### Clearer status responses

Use:

```javascript
res.sendStatus(404);
```

This clearly means "send an HTTP 404 status response."

The ambiguous old form `res.send(status)` is removed.

### Safer static-file behavior

`express.static()` ignores dotfiles by default. Dotfiles are files whose names begin with a dot, such as `.env`.

This helps avoid accidentally exposing hidden files.

### Better error-cause logging

The default error handler logs more complete error information, including nested `Error.cause` details.

**Remember:** These are mostly compatibility, safety, and debugging improvements.

---

# 5. MongoDB

**Version:** MongoDB 9.0.

MongoDB is a document database. It stores records as BSON documents, which look similar to JSON.

Example document:

```javascript
{
  name: "Alex",
  role: "admin",
  active: true
}
```

The updates below cover performance, encryption, validation, monitoring, and query limits.

## 5.1 Intelligent Workload Management (Atlas)

### The problem

Imagine your online store receives normal customer requests while a background report is scanning millions of records.

The heavy report could consume resources and make customer-facing requests slower.

### The idea

 Intelligent Workload Management (IWM) in MongoDB Atlas.

Think of it as traffic control:
- Important customer-facing operations can receive priority.
- Work can be queued.
- The system can control how much work is admitted at once.

**Real-world example:** An e-commerce site wants customers to browse products smoothly even while an administrator runs a large report.

**Remember:** This is an Atlas capability, not a normal MongoDB query method that you add to every application.

---

## 5.2 Queryable Encryption: prefix, suffix, and substring search

### First, understand encryption

Encryption changes readable data into protected data so that someone who does not have the right key cannot simply read it.

For example, an encrypted email field should not be readable as ordinary email text on the database server.

### The problem

Suppose employee job titles are encrypted. You still want to search for records whose job title contains `"eng"`.

A normal search such as `$regex` cannot simply be applied to encrypted text in the usual way.

### The idea

 encrypted string query expressions:

- `$encStrStartsWith` — value begins with the given text.
- `$encStrEndsWith` — value ends with the given text.
- `$encStrContains` — value contains the given text.
- `$encStrNormalizedEq` — normalized equality comparison.

### Example: search for a job title containing "eng"

```javascript
db.employees.aggregate([
  {
    $match: {
      $expr: {
        $encStrContains: {
          input: "$jobTitle",
          substring: "eng"
        }
      }
    }
  }
]);
```

### Understand the code

- `aggregate()` runs an aggregation pipeline.
- `$match` filters documents.
- `$expr` allows an expression to be used in the filter.
- `$encStrContains` checks whether the encrypted string contains the requested substring, using Queryable Encryption support.

**Remember:** This is a specialized encryption feature. It requires the appropriate Queryable Encryption setup; it is not a drop-in replacement for ordinary `$regex` on any field.

---

## 5.3 `constraint` schema validation level

### First, understand schema validation

Schema validation lets MongoDB check whether documents follow rules.

For example, an order should have:
- an `item`
- a `price`
- a price that is a number and is not negative

### The problem

A collection may already contain old documents that do not follow the rules.

 a new `constraint` validation level intended to enforce collection-wide schema compliance, including existing documents.

### Example rules

```javascript
{
  $jsonSchema: {
    required: ["item", "price"],
    properties: {
      price: {
        bsonType: "number",
        minimum: 0
      }
    }
  }
}
```

This says:
- `item` must exist.
- `price` must exist.
- `price` must be a number.
- `price` must be at least `0`.

### The three-step upgrade 
**Step 1: Set the validator**

```javascript
db.runCommand({
  collMod: "orders",
  validator: {
    $jsonSchema: {
      required: ["item", "price"],
      properties: {
        price: {
          bsonType: "number",
          minimum: 0
        }
      }
    }
  }
});
```

This configures the validation rules for the `orders` collection.

**Step 2: Prepare the collection**

```javascript
db.runCommand({
  collMod: "orders",
  prepareConstraintValidationLevel: true
});
```

This prepares the collection and validates existing documents first.

**Step 3: Enable constraint validation**

```javascript
db.runCommand({
  collMod: "orders",
  validationLevel: "constraint",
  validationAction: "error"
});
```

This enables the constraint validation level and tells MongoDB to reject writes that violate the rules.

**Remember:** The important idea is that you cannot assume old data is valid just because you add a validator. Existing documents need to be checked as part of the upgrade process.

---

## 5.4 Observability: OpenTelemetry and `$queryStats`

### The problem

Your database is working, but some queries are slow. You want to understand:
- Which query patterns are being used?
- How much work do they consume?
- What is happening across the database cluster?

### OpenTelemetry in Atlas

native OpenTelemetry metrics export in MongoDB Atlas.

OpenTelemetry is a common standard for collecting and exporting monitoring information. Monitoring platforms can use this information to display database health and performance.

### `$queryStats`

MongoDB's `$queryStats` aggregation stage provides information about query shapes and execution statistics.

Example:

```javascript
db.adminCommand({
  aggregate: 1,
  pipeline: [
    { $queryStats: {} }
  ],
  cursor: {}
});
```

**Understand "query shape":** Queries that have the same general structure but different values can belong to the same query shape.

For example:

```javascript
db.orders.find({ status: "pending" });
db.orders.find({ status: "completed" });
```

These queries have the same general structure; only the value of `status` changes.

**Remember:** Observability helps you understand database behavior and find performance problems.

---

## 5.5 Per-operation memory limit

### The problem

Imagine one badly designed query needs a huge amount of memory. It could consume resources that other database operations need.

### The idea
 a per-operation memory cap. The stated default is 1 GB or 20% of available RAM, whichever is greater.

### Example configuration

```javascript
db.adminCommand({
  setParameter: 1,
  internalQueryMaxMemoryUsageBytesPerOperation: 1073741824
});
```

`1073741824` bytes is 1 GB.

**Remember:** This is a database-server configuration setting, not something you normally put inside each application's `find()` call.

---

## 5.6 Per-query-shape timeouts and query settings

### The problem

Some queries take too long. You want MongoDB to stop a particular kind of query after a time limit.

### The idea

 setting query settings for a query shape, including `maxTimeMS`.

### Example

```javascript
db.adminCommand({
  setQuerySettings: {
    find: "orders",
    filter: { status: "pending" }
  },
  settings: {
    maxTimeMS: 2000
  }
});
```

### Understand the example

- The target operation is a `find` on the `orders` collection.
- The filter identifies the query shape: orders with a `status` field equal to a value.
- `maxTimeMS: 2000` sets a time limit of 2,000 milliseconds (2 seconds).

**Remember:** A query timeout protects the database from spending too long on matching operations. It does not automatically make the query faster.

---

## 5.7 Other MongoDB 9 updates

### Rename time-series collections

Now  being able to rename a time-series collection directly instead of copying its data into a new collection.

A time-series collection is designed for records associated with time, such as sensor readings or temperature measurements.
A collection that stores data based on time.

### Server-side JavaScript using WebAssembly

It certain server-side JavaScript operators running in a sandboxed WebAssembly engine.

WebAssembly (WASM) provides a controlled execution environment.

MongoDB provides a more isolated environment for running certain JavaScript operations on the database server.

### Multi-document transaction limit

Cap = Maximum allowed limit.

 a default cap of 10,000 concurrent open multi-document transactions. This helps protect server stability when too many transactions are open at once.

MongoDB limits how many transactions can remain open at the same time to protect database resources and stability

**Remember:** These are database-level capabilities and limits. Most application developers will encounter them through database behavior, configuration, or operational work.

---

# 6. Mongoose

**Versions:** Mongoose 9.13.4.

Mongoose is an ODM (Object Document Mapper) for MongoDB in Node.js.

It lets you define schemas and interact with MongoDB using JavaScript models.

Example:

```javascript
const userSchema = new mongoose.Schema({
  name: String,
  email: String,
  role: String
});

const User = mongoose.model("User", userSchema);
```

The `User` model gives your Node.js code methods for creating, finding, and updating user documents.

## 6.1 Async-only `pre` middleware

### First, understand middleware hooks

A Mongoose `pre` hook runs before a particular operation.

For example, a `pre("save")` hook runs before a document is saved.

### The old callback style

```javascript
userSchema.pre("save", function(next) {
  this.updatedAt = new Date();
  next();
});
```

Here:
- `next()` tells Mongoose that the hook has finished.
- If you forget to call `next()`, the operation may remain waiting.

### The newer style in Mongoose 9

 callback-based `pre` middleware has been removed. Use an async function or return a Promise instead.

```javascript
userSchema.pre("save", async function() {
  this.updatedAt = new Date();
});
```

### What happens?

1. Mongoose is about to save the document.
2. The `pre("save")` hook runs first.
3. The hook updates `updatedAt`.
4. The async function finishes.
5. Mongoose continues with the save operation.

**Remember:** In the new style, you do not call `next()` in the `pre` hook. Mongoose waits for the returned Promise.

---

## 6.2 `Model.findAndCount()` for pagination

### First, understand pagination

Imagine your application has 100 users. Showing all 100 users on one page is not ideal.

Instead, you show 10 users per page.

Pagination usually needs two pieces of information:

1. The users for the current page.
2. The total number of matching users, so you can calculate how many pages exist.

### The old way

```javascript
const users = await User.find({ active: true })
  .sort({ createdAt: -1 })
  .skip(0)
  .limit(10);

const totalCount = await User.countDocuments({ active: true });

console.log(users.length); // Number of users on this page
console.log(totalCount);   // Total matching users
```

### The newer convenience method

 `Model.findAndCount()` as a method that runs the document query and count query together for convenience.

```javascript
const [users, totalCount] = await User.findAndCount(
  { active: true },
  null,
  {
    sort: { createdAt: -1 },
    limit: 10,
    skip: 0
  }
);

console.log(`Showing ${users.length} of ${totalCount} users`);
```

### Understand the result

- `users` contains the records for the current page.
- `totalCount` contains the total number of matching records.
- `limit: 10` asks for at most 10 records.
- `skip: 0` starts from the first matching record.
- `sort` controls the order.

**Remember:** Pagination is the problem being solved. `findAndCount()` is a convenience method for getting the page data and total count.

---

## 6.3 `returnDocument: "after"` replaces `new: true`

### The problem

Suppose you update Alex's role from `"member"` to `"admin"`.

You may want the updated document returned by the query, not the old document.

### Older option

```javascript
const updatedUser = await User.findOneAndUpdate(
  { email: "alex@example.com" },
  { role: "admin" },
  { new: true }
);
```

### New option 

```javascript
const updatedUser = await User.findOneAndUpdate(
  { email: "alex@example.com" },
  { role: "admin" },
  { returnDocument: "after" }
);
```

### What does `"after"` mean?

It means return the document after the update has been applied.

**Remember:**
- `"after"` returns the updated document.
- The old `new: true` option is replaced by the clearer `returnDocument: "after"` option in the described migration.

---

## 6.4 Native `bson.UUID` support

### First, what is a UUID?

A UUID (Universally Unique Identifier) is an identifier designed to be unique, such as:

```text
550e8400-e29b-41d4-a716-446655440000
```

It is useful when you want an identifier that is not simply an incrementing number.

### The update

 Mongoose UUID fields now return native MongoDB `bson.UUID` objects rather than raw Buffers converted to strings.

### Example

```javascript
const itemSchema = new mongoose.Schema({
  uuid: "UUID"
});

const Item = mongoose.model("Item", itemSchema);

const item = await Item.create({
  uuid: new mongoose.mongo.BSON.UUID()
});

console.log(item.uuid); // Instance of bson.UUID
```

**Remember:** This improves alignment between Mongoose and the MongoDB Node.js driver's native UUID type.

---

## 6.5 Update pipelines are disallowed by default

### First, understand a normal update

A normal update changes a field:

```javascript
await User.updateOne(
  { email: "alex@example.com" },
  { $set: { status: "active" } }
);
```

### What is an update pipeline?

An update pipeline uses an array of aggregation stages to calculate an update.

Example:

```javascript
[
  { $set: { status: "active" } }
]
```

### Why does Mongoose restrict it?

Mongoose cannot validate or cast aggregation-style update pipelines in the same way as ordinary updates.

To reduce the chance of unsafe or unintended writes, Mongoose 9 blocks update pipelines by default in the listed update methods.

### Explicitly allow one when you need it

```javascript
await User.updateOne(
  { email: "alex@example.com" },
  [
    { $set: { status: "active" } }
  ],
  { updatePipeline: true }
);
```

**Remember:** Use `updatePipeline: true` only when you intentionally want an aggregation-style update and understand its validation implications.

---

## 6.6 Stricter `isValidObjectId()` and Promise-based validation

### Part A: stricter ObjectId checking

MongoDB ObjectIds are identifiers used for documents.

 in Mongoose 9, a plain number is no longer treated as a valid ObjectId:

```javascript
console.log(mongoose.isValidObjectId(123)); // false
```

This makes the check stricter and avoids accepting values that should not be treated as ObjectIds.

### Part B: Promise-based schema validation

 `Schema.prototype.doValidate()` as returning a Promise.

Example:

```javascript
try {
  await userSchema.doValidate({
    email: "alex@example.com"
  });
} catch (err) {
  console.log("Validation failed:", err.message);
}
```

### Understand the example

- `doValidate()` checks the provided value against the schema's validation rules.
- `await` waits for validation to finish.
- If validation fails, the Promise rejects and execution enters `catch`.

**Remember:** A Promise-based API works naturally with `async`/`await`.

---

## 6.7 Other Mongoose 9 migration changes

### Driver and Node.js requirement

Mongoose 9 is built on MongoDB Node.js Driver 7 and requires Node.js 20.19.0 or higher.

When upgrading Mongoose, check that your Node.js version also meets the requirement.

### Stricter TypeScript types

Mongoose 9 improves TypeScript types for filters and projections. This can help TypeScript detect incorrect query fields during development.

**Remember:** These changes mainly matter when upgrading an existing application or using Mongoose with TypeScript.

---

# 7. Quick Revision Table

| Technology | Main update | Simple meaning |
|---|---|---|
| JavaScript | `Array.fromAsync()` | Collect asynchronous values into an array. |
| JavaScript | `getOrInsert()` | Get a Map value, or store a default if missing. |
| JavaScript | `getOrInsertComputed()` | Create the default value only when the key is missing. |
| JavaScript | `Math.sumPrecise()` | Add numbers while reducing floating-point precision loss. |
| JavaScript | `Error.isError()` | Reliably check whether a value is an Error object. |
| JavaScript | `Uint8Array` Base64/Hex | Convert bytes to Base64 or Hex text and back. |
| JavaScript | `Iterator.concat()` | Process multiple iterators as one sequence. |
| JavaScript | JSON source access / raw JSON | Preserve and work with the original text of large JSON numbers. |
| React | `<ViewTransition>` | Coordinate visual transitions when UI changes. |
| React | Fragment Refs | Work with a group of sibling elements without adding a wrapper element. |
| React | Trusted Types | Support browser-enforced trusted values for sensitive DOM operations. |
| React | `use(browser())` | Suspend a component during server rendering when it needs browser-only APIs. |
| React | Direct Context rendering | Render a Client Context directly from a Server Component in the described setup. |
| Node.js | Temporal API | Work with dates, times, and time zones more clearly. |
| Node.js | Native TypeScript execution | Run supported TypeScript files without a separate TypeScript runtime tool. |
| Node.js | `node:sqlite` | Use SQLite through a built-in Node.js module. |
| Node.js | Permission Model | Restrict what a Node.js process can access. |
| Express | Automatic async error handling | Forward rejected async route handlers to error middleware automatically. |
| Express | Updated route syntax | Use named wildcards and brace-based optional segments. |
| Express | TracingChannel | Observe route and middleware execution for monitoring. |
| Express | HTTP `QUERY` | Handle the HTTP QUERY method. |
| MongoDB | Intelligent Workload Management | Help prioritize and manage database workloads in Atlas. |
| MongoDB | Queryable Encryption | Search supported patterns in encrypted string fields. |
| MongoDB | `constraint` validation | Enforce schema rules across the collection. |
| MongoDB | OpenTelemetry / `$queryStats` | Monitor database activity and query performance. |
| MongoDB | Per-operation memory limit | Limit memory used by an individual query operation. |
| MongoDB | Query settings and timeouts | Set execution limits for matching query shapes. |
| Mongoose | Async-only `pre` hooks | Use async/Promise hooks instead of callback-based `next()`. |
| Mongoose | `findAndCount()` | Get page records and their total count conveniently. |
| Mongoose | `returnDocument: "after"` | Return the updated document after an update. |
| Mongoose | Native UUID | Use MongoDB's native BSON UUID type. |
| Mongoose | Update pipeline safety | Explicitly opt in to aggregation-style update pipelines. |
| Mongoose | Stricter ObjectId validation | Avoid treating plain numbers as valid ObjectIds. |
| Mongoose | Promise-based `doValidate()` | Use `await` and `catch` for schema validation. |

---

