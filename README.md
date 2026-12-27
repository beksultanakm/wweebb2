# Assignment 2: Expenses API with Express

- **Full name:** Akmakhan Beksultan
- **Group:** SE-2530
- **Last digit of student ID:** 9
- **Variant:** 9, Expenses (`/api/expenses`), filter by `category`

## Install and run

```bash
npm install
npm start        # start the server
npm run dev      # restart automatically on changes
```

The server listens on `process.env.PORT`, or on 3000 if it is not set. Requires Node.js 22 or newer.

## Endpoints

| Method | Path | Action | Success | Errors |
|---|---|---|---|---|
| GET | `/` | API info | 200 | |
| GET | `/api/expenses?category=food` | List, optional filter | 200 | |
| GET | `/api/expenses/:id` | Get one | 200 | 404 |
| POST | `/api/expenses` | Create | 201 + `Location` | 400 |
| PUT | `/api/expenses/:id` | Replace | 200 | 400, 404 |
| PATCH | `/api/expenses/:id` | Update sent fields | 200 | 400, 404 |
| DELETE | `/api/expenses/:id` | Delete | 204 | 404 |

An unsupported method on a known path returns 405 with an `Allow` header. Any other path returns 404.

Fields: `description` (required), `amount` (required, number > 0), `category` (required), `date` (optional, `YYYY-MM-DD`).

## Architecture

Every request first gets an ID from the request ID middleware, is registered by the logger and has its JSON body parsed by `express.json()`. The router mounted at `/api/expenses` then matches the method and path, and for POST, PUT and PATCH runs the validation middleware with the rules from the model. The controller reads `req`, calls the model, chooses the status code and sends the JSON response. The model is the only layer that reads and writes `data/expenses.json`. Unknown paths reach the not-found middleware, and every error ends in one error handler registered last.

## What Express replaced

In Assignment 1 these were written by hand:

1. Parsing `req.url` with `new URL(...)` and matching the method and path: `express.Router()` and `router.route()`.
2. Extracting `:id` from the path: `req.params.id`.
3. Reading query parameters from the URL object: `req.query`.
4. Reading the body from the request stream and calling `JSON.parse`: `express.json()` and `req.body`.
5. Setting `Content-Type` and calling `JSON.stringify` for each response: `res.json()`.
6. Wrapping handlers in `try/catch`: Express 5 passes errors from async functions to the error handler.

## AI usage statement

I used Claude (Anthropic) to generate the project code, the sample data, the Postman collection and this README.
# wweebb2
