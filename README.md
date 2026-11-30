# Book Finder

**Find academic books for a course: search by title, author, subject or ISBN, save favourites, and get suggestions from the subjects you like.**

Book Finder is a book-search web app aimed at college students. It sits on top of the free Open Library API (no key needed). A student types a query, picks what it is (title, author, subject, ISBN or "anything"), sees cover thumbnails, authors, first publication year and subjects, and can save books to a favourites list that is kept in the browser. The app also offers one-click searches for common course subjects, a "trending" shelf and a "recommended for you" shelf built from the subjects of the favourites.

It is a small, finished portfolio project: a React single page app, a thin Express proxy to Open Library, and a Vercel deployment that runs the same routes as serverless functions. It has no accounts and no database.

Live app: https://book-finder-omega-ten.vercel.app/

## Status at a glance

Every number below comes from a real run on 2026-11-30, in this repository.

| What | Result |
|---|---|
| Client build | `npm run build` in `client` succeeds: JS 152.4 kB (48.8 kB gzipped), CSS 7.2 kB (1.95 kB gzipped) |
| Tests | none |
| Lint | no lint configured |
| Code | about 1,500 lines of JavaScript, JSX and CSS in 21 tracked files, 5 commits from 2025-09-08 |
| Client | one React 18 component (`client/src/App.jsx`, 604 lines) and one stylesheet (527 lines) |
| Server | `server/index.js` (Express, 4 routes) and the same routes as Vercel functions in `api/` |
| Data | Open Library; favourites in `localStorage`, nothing stored on a server |
| Deployed | Vercel, from `vercel.json` (static build of `client/dist` plus the `api/` functions) |

## Who it is for

A college student who needs a textbook or reference for a subject and wants a quick way to search, shortlist and come back. It is the intended user: no student has been observed using it.

## What you can do

- **Search** with a type: general, title, author, subject or ISBN. The server builds the right Open Library query and returns up to `limit` results (20 by default; the app asks for 12).
- **Get autocomplete suggestions** while typing (debounced by 300 ms, top 5).
- **Use quick searches** for common subjects such as computer science, mathematics and psychology.
- **See trending books.** The server picks one random subject from a fixed list (computer science, mathematics, psychology, history, literature, physics, biology, economics) and returns the best-rated results for it.
- **Save favourites** and remove them. The list persists in `localStorage` under `bookFavorites`.
- **Get recommendations.** From the subjects of your favourites the server picks one at random and returns the best-rated books for it, skipping books you already saved. This is a simple rule, not a learning model.
- **Export favourites** as a JSON file.
- **Use it on a phone.** The layout is responsive.

## Architecture

```
React 18 + Vite (client/)  ->  Express (server/, local)   ->  Open Library API
                           ->  Vercel functions (api/)    ->  Open Library API
```

| Path | What it holds |
|---|---|
| `client/src/App.jsx` | The whole UI: search, suggestions, results, favourites, recommendations, export |
| `client/vite.config.js` | Dev server on port 3000 with `/api` proxied to `http://localhost:5001` |
| `server/index.js` | Local API: `GET /api/health`, `GET /api/books/search?q=&type=&limit=`, `GET /api/books/trending`, `GET /api/books/recommendations?subjects=a,b` |
| `api/` | Vercel serverless copies of the same routes (`health.js`, `books/search.js`, `books/trending.js`, `books/recommendations.js`) |
| `vercel.json` | Builds `client/dist` and keeps `/api/*` for the functions |
| `package.json` (root) | `dev` runs server and client together with `concurrently`; `build` builds the client |

## Run it locally

Requires Node 18 or newer. No API keys.

```bash
npm install
cd client && npm install && cd ..
cd server && npm install && cd ..
npm run dev        # API on http://localhost:5001, app on http://localhost:3000
```

## Verify it yourself

| Command | What it does |
|---|---|
| `cd client && npm run build` | Production build (succeeds) |

There is no test or lint script. No script checks the search types, the debounce, the favourites storage or the Open Library calls, and no check here contacts Open Library.

## Honest limits

- **No tests and no linter.**
- **The `server/` code and the `api/` functions are two copies** of the same logic. A fix in one must be repeated in the other.
- **"Trending" and "recommended" are not personal or live.** One random subject is chosen per request, so the shelves change on each refresh, and recommendations use only one of your subjects at a time.
- **Favourites live in one browser.** They are not synced and are lost when site data is cleared.
- **Open CORS and no rate limit** on the Express server, and the Open Library API's own limits apply.
- **Everything is in one 600-line component,** which is hard to test or extend.
- **Cover images and data quality depend on Open Library,** and some records have no cover or no authors.

## What is left to do

1. Split `App.jsx` into components and add tests for the search-type mapping and favourites.
2. Remove the duplicated server logic by sharing one module between `server/` and `api/`.
3. Add ESLint.
4. Cache Open Library responses and add retry and error states for slow responses.
5. Add accounts, or an export and import for favourites, to move them between devices.

## How AI was used

The repository has no AI configuration files. Earlier commit trailers do not mention an assistant, so no claim is made about AI use in the original code.

## License

No license file is in the repository yet. All rights are reserved by default until one is added.
