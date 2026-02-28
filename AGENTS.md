# AGENTS.md

## Cursor Cloud specific instructions

This is a simple Node.js Express application (AI竖式计算) — a vertical arithmetic practice tool for Chinese elementary school students, with DeepSeek AI error analysis.

### Architecture

- Single Express server (`server.js`) serves both static files and API routes on port **3006**.
- Static HTML frontend in `public/` and `竖式计算/` (no build step, no framework).
- Netlify serverless functions in `netlify/functions/` are wrapped by `server.js` for local dev.
- No database, no Docker, no build pipeline.

### Running the dev server

```
npm start   # or: node server.js
```

Server listens on `http://localhost:3006`. The homepage is served from `竖式计算/html12`.

### Environment variables

A `.env` file is required with at minimum `DEEPSEEK_API_KEY` and `ADMIN_PASSWORD`. See `.env.example` for the template. The AI analysis feature (`/api/analyze`) calls the external DeepSeek API and will fail without a valid key.

### Gotchas

- There is **no test framework** and no lint configuration in this project. The `build` script is a no-op (`echo 'No build step required'`).
- The `api/index.js` module contains a hardcoded fallback API key — this is intentional for the Vercel deployment path.
- `body-parser` is referenced in `server.js` imports but not in `package.json` dependencies; Express's built-in `express.json()` handles JSON parsing so it works fine, but `require('body-parser')` will log a warning if the module isn't present (it currently isn't used after the require).
- The main page route (`/`) serves `竖式计算/html12` (no `.html` extension). The file `竖式计算/html12.html` also exists but is a separate file.
