# Task Manager

> A simple to-do list app with dark mode support and persistent storage via localStorage.

![demo](docs/screenshots/demo.png)

---

## 🧩 Problem / Context

This was a practice project built during Platzi's JavaScript courses to reinforce DOM manipulation, event handling, and browser storage APIs without relying on any framework.

---

## 🛠️ Stack

| Layer            | Technology            |
|-------------------|------------------------|
| Frontend          | HTML, CSS, Vanilla JavaScript |
| Persistence       | Browser localStorage  |
| Deploy / Infra    | Static hosting (no build step) |

---

## 🏗️ Architecture

- Single-page app, no framework or bundler — plain DOM APIs (`createElement`, event delegation on the task list).
- State lives in `localStorage` as a JSON array of task strings; the UI is re-rendered from it on load.
- Theme preference (light/dark) is persisted separately in `localStorage` and re-applied on page load.

---

## 🧠 Technical challenges and decisions

- **Problem:** Editing or deleting a task needed to know which DOM element triggered the action. → **Solution:** used event delegation on the parent `<ul>`, checking `event.target.classList` for `delete-btn` / `edit-btn`. → **Why:** avoids attaching a listener to every task item and works automatically for tasks added dynamically.
- **Problem:** Keeping localStorage in sync with the DOM after edits. → **Solution:** `updateLocalStorage()` rebuilds the full tasks array from the current `<li>` elements instead of patching a single entry. → **Why:** simpler and less error-prone than tracking indexes, given tasks are identified by their text content.

---

## 🚀 How to run it

No build step required — just open the file or serve it statically.

```bash
git clone https://github.com/Carlou134/Task-Manager.git
cd Task-Manager
# open index.html directly in your browser,
# or serve it with any static server, e.g.:
npx serve .
```
