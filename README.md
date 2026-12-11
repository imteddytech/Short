# TEDDY X SHORT

Responsive URL shortener with custom aliases and click counting.

## Run
`npm install` then `npm start`.

## Environment
Set `BASE_URL=https://short.teddytech.store`. Set `DATABASE_URL` to a MongoDB URI (`mongodb://` or `mongodb+srv://`) or PostgreSQL URI (`postgres://` or `postgresql://`). The app detects the provider automatically. PostgreSQL table is created automatically. Without a database, it uses temporary in-memory storage and links disappear on restart.

Set `ADMIN_KEY` to protect `GET /api/links` (send it in `x-admin-key` header).

## API
`POST /api/shorten` JSON: `{"url":"https://example.com/long","customAlias":"optional"}`.
`GET /:code` redirects and increments click count.
`GET /api/health` reports status.
`GET /api/links` returns recent links and requires admin key.

Deploy as a persistent Node.js web service. Configure `BASE_URL`, `DATABASE_URL`, and `ADMIN_KEY`; point `short.teddytech.store` DNS to the host. Vercel serverless hosting requires platform-specific adaptation; this package is a standard persistent Express server.