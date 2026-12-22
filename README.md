# Bookshelf API

A REST API for a personal bookshelf. This is my final submission for the Dicoding course *Belajar Membuat Aplikasi Back-End untuk Pemula dengan Google Cloud* (Back-End Development for Beginners with Google Cloud), May 2024, taken during Bangkit Academy.

It started from [Doni Wirawan's submission for an earlier version of the course](https://github.com/doniwirawan/Belajar-Membuat-Aplikasi-Back-End-untuk-Pemula), whose commits are kept in the history. I then revised the handlers and server setup.

**Stack:** Node.js, Hapi, nanoid

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/books` | Add a book |
| `GET` | `/books` | List books (ID, name and publisher) |
| `GET` | `/books/{bookId}` | Show one book |
| `PUT` | `/books/{bookId}` | Update a book |
| `DELETE` | `/books/{bookId}` | Delete a book |

A book needs a `name`, and `readPage` cannot be greater than `pageCount`.

## Run it

```bash
npm install
npm start        # http://localhost:9000
```

Books are kept in memory and disappear when the server stops.
