---
status: pending
title: Todo App
---

1. Set up the global stylesheet at /app/src/styles/global.css with `@import "tailwindcss";` as the first line. No other changes to this file.

2. Update /app/src/main.tsx to render the root App component and import the global stylesheet from @/styles/global.css.

3. Create a shared TypeScript type file at /app/src/types/todo.ts that defines a Todo item shape with an id (string), text (string), and createdAt (number timestamp).

4. Create a custom hook at /app/src/hooks/useTodos.ts that manages the todo list state. It should expose: the list of todos, and an addTodo function that accepts a text string, creates a new todo item, and prepends it to the list.

5. Create an AddTodoForm component at /app/src/components/AddTodoForm.tsx. It should render a single-line text input and a submit button side by side. Submitting the form (via button click or pressing Enter) calls the onAdd callback prop with the typed text, then clears the input. The input should have a placeholder like "What needs to be done?". Style it in a clean, minimal light style with a subtle border and rounded corners.

6. Create a TodoItem component at /app/src/components/TodoItem.tsx. It displays the text of a single todo. Style it as a clean card row with a light background, rounded corners, and a soft shadow, matching the minimal style.

7. Create a TodoList component at /app/src/components/TodoList.tsx. It accepts a list of todos as a prop and renders a TodoItem for each one. If the list is empty, it shows a friendly empty-state message like "No tasks yet — add one above!".

8. Create the main page at /app/src/pages/TodoPage.tsx. It uses the useTodos hook, renders a centred layout with a page heading ("My Todos"), the AddTodoForm at the top, and the TodoList below it. The overall page background should be a very light grey, with the content card centred on screen with padding.

9. Update /app/src/App.tsx to import and render TodoPage as the sole content of the app.
