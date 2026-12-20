# MyReads

A book-tracking web app built with React and Vite. Search for books and organize them into three shelves: **Currently Reading**, **Want to Read** and **Read**.

Created as part of Udacity's React Nanodegree.

## Features

- View your books, grouped by shelf
- Move a book from one shelf to another
- Search for new books and add them to a shelf
- Keep your shelves after a page refresh

## Built with

- [React](https://react.dev)
- [Vite](https://vite.dev)
- [React Router](https://reactrouter.com)
- Udacity's Books API

## Getting started

You need [Node.js](https://nodejs.org) 22.12 or later.

From the project folder, run:

```bash
npm install
npm run dev
```

Then open http://localhost:5173.

## Commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the development server |
| `npm run build` | Builds the app for production in `dist` |
| `npm run preview` | Previews the production build |
| `npm run lint` | Checks the code for problems |

## Project structure

```
├── index.html
├── public/
├── src/
│   ├── icons/
│   ├── App.css
│   ├── App.jsx        # Main component
│   ├── BooksAPI.js    # Calls to the Books API
│   ├── index.css
│   └── main.jsx       # Entry point
├── package.json
└── vite.config.js
```

## Books API

`src/BooksAPI.js` provides these functions. Each one returns a promise.

| Function | What it does |
| --- | --- |
| `getAll()` | Gets the books on your shelves |
| `get(bookId)` | Gets one book |
| `update(book, shelf)` | Moves a book to `currentlyReading`, `wantToRead` or `read` |
| `search(query)` | Searches for books |

Your shelves are linked to a token saved in your browser, so another browser will show different shelves.

Search only works with a fixed list of terms, which you can find in Udacity's [SEARCH_TERMS.md](https://github.com/udacity/reactnd-project-myreads-starter/blob/master/SEARCH_TERMS.md).

## Credits

The starter code and Books API come from [Udacity](https://github.com/udacity/reactnd-project-myreads-starter).
