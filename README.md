# Interactive To-Do List with LocalStorage

A simple task manager built with HTML, CSS and vanilla JavaScript. Tasks can be added, marked complete and deleted, and they stay saved after the page is reloaded.

![Task Manager screenshot]
<img width="1362" height="622" alt="Screenshot 2026-12-08 145035" src="https://github.com/user-attachments/assets/a8527293-0fd8-4f60-8969-3d33967d0204" />

## Features

- Add tasks with the **Add task** button or the **Enter** key
- Mark tasks as complete or incomplete with a checkbox
- Delete tasks with the **×** button
- Filter tasks by **All**, **Active** and **Done**
- Live counter showing how many tasks are left
- **Clear completed** button to remove finished tasks
- Data persists across page reloads using `localStorage`
- Automatic dark and light theme based on system settings
- Responsive layout that works on mobile and desktop

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)
- Browser `localStorage` API

## Project Structure

```
todo-list/
├── index.html      # markup, styles and script in one file
├── screenshot.png  # preview image used in this README
└── README.md
```

> Rename `todo.html` to `index.html` if you host it on GitHub Pages.

## How to Run

1. Download or clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   ```
2. Open the project folder.
3. Open `index.html` in any modern browser. No installation or build step is needed.

## How It Works

| Concept | How it is used |
| --- | --- |
| **DOM manipulation** | The list is rebuilt with `createElement`, `append` and `textContent` every time the data changes. |
| **Event listeners** | `click` handles Add, complete, delete and filters. `keydown` handles the Enter key. |
| **Event delegation** | One click listener on the `<ul>` handles every task, including ones added later. |
| **State handling** | A single `tasks` array is the source of truth, and a `render()` function draws the page from it. |
| **LocalStorage** | `JSON.stringify` saves the array and `JSON.parse` loads it again on page load, inside `try/catch` for safety. |

### Data format

Tasks are stored under the key `todo.tasks.v1`:

```json
[
  { "id": "lq3k9x2a", "text": "complete the project", "done": false }
]
```

## What I Learned

- How to update the page by changing data first and then re-rendering
- How to listen for and respond to click and keyboard events
- How to save and load data in the browser with `localStorage` and JSON
- Why user input should be inserted with `textContent` and not `innerHTML`

## Future Improvements

- [ ] Edit a task by double-clicking it
- [ ] Due dates and priority levels
- [ ] Drag and drop to reorder tasks
- [ ] Undo after deleting a task
- [ ] Export and import tasks as a JSON file

## Author

**Nethra Kumar**
3rd-year B.E. Computer Science and Engineering
V.S.B. College of Engineering Technical Campus, Krishnagiri

Created as part of the InternCircle internship tasks.

- GitHub:  https://github.com/Nethra-1806
- LinkedIn:  https://www.linkedin.com/in/nethra-kumar-b4a850377
