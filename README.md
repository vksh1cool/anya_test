# anya_test

An experiment with a chat web app that uses Gemini: a Next.js front end and a Hono worker.

## What is inside

| Folder or file | What it holds |
|---|---|
| frontend/ | Next.js app |
| worker/ | Cloudflare Worker (Hono, Drizzle, Neon) |
| python-service/ | Small Python service |
| architecture.md, features.md | Design notes |

## How to run it

```sh
cd worker && npm install && npm run dev
cd frontend && npm install && npm run dev
```

## How to test it

```sh
cd frontend && npm run lint
```

## How it deploys

Manual only. The worker has `npm run deploy` (wrangler). There is no workflow file and no build check, so a push deploys nothing.

## Where the notes are

- architecture.md
- features.md
- frontend/README.md
- worker/README.md
