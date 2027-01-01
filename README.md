# Todo List

A to-do list with folders, due dates and priorities. Your tasks are saved in your browser, so they're still there when you come back.

**[Try it here](https://zhyar-ali.github.io/Todo-List/)**

![The Todo List with Work and Home folders and three tasks](docs/screenshot.png)

## How to use it

- Press the **+** under the folders to add a folder, such as Work or Home.
- Press the **+** at the bottom to add a task. Give it a due date and a priority, and choose a folder if you like.
- Click a task to see its details and the **edit** button.
- Click a folder to see only its tasks, or **All ToDos** to see everything.

## For developers

JavaScript, bundled with webpack, with [date-fns](https://date-fns.org) for the dates. You need [Node.js](https://nodejs.org).

```
npm install
npm run dev
```

`npm run build` makes the finished version in `dist/`.

The code is in `src/`. Start with `dom.js`, which builds the page, and `localStorageFunctions.js`, which saves and loads everything.
