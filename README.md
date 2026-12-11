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
## V2 additions
- Optional user accounts and personal dashboard at `/dashboard.html`.
- Link creation, edit destination, delete, click totals, and QR PNG download.
- Developer API key generation from the dashboard.
- `POST /api/v1/shorten` accepts optional `x-api-key`; API keys are validated when supplied.
- Legacy `POST /api/shorten` remains public and unchanged for existing WhatsApp bot integrations.
- Set `SESSION_SECRET` to a long random secret in production.

### Bot compatibility
The TEDDY-XMD-ULTRA `.short` command calls `POST https://short.teddytech.store/api/shorten` with `{url, customAlias}`. No API key is required for this backward-compatible endpoint.
