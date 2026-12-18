# Notes App

A note-taking web app that organises notes into categories. Create a category, add notes to it, search across your notes, and everything is saved in your browser so it is still there when you come back.

## Features

- Create and edit categories
- Create and edit notes with a title and content, each belonging to a category
- Filter the note list by category, or show all notes
- Live search across notes
- Notes and categories persist in `localStorage` — no account or server needed

## Built with

- HTML and CSS
- Vanilla JavaScript, split into small modules loaded as plain scripts

## Project structure

```text
Notes/
├── index.html                  Layout: toolbox, category list, note list and editor
├── styles/
│   └── styles.css
└── scripts/
    ├── note.js                 Note/category data and localStorage saving
    ├── note-dom-helper.js      Building the category and note elements
    └── index.js                Event handling: add, edit, search and filter
```

## Run it

Open `index.html` in a browser, or serve the folder locally:

```bash
python3 -m http.server
```

Then visit `http://localhost:8000`.

Your notes are stored in that browser's `localStorage`, so they will not follow you to another browser or device.

## Author

Priyansh Liya — [Priyansh-0-1](https://github.com/Priyansh-0-1)
