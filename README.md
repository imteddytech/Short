# TEDDY X SHORT V2

Public URL shortener and link manager. No registration, sign-in, admin dashboard, admin password, session secret, or API key is required.

## Features
- Public URL shortening and custom aliases.
- Public link manager at `/dashboard.html` to view, create, edit and delete links.
- QR code PNG downloads.
- Click counting.
- Automatic MongoDB or PostgreSQL detection from `DATABASE_URL`.
- Backward-compatible `POST /api/shorten` endpoint for TEDDY-XMD bot integration.

## Run
`npm install` then `npm start`.

## Environment
Set `BASE_URL=https://short.teddytech.store` and `DATABASE_URL` to a MongoDB URI (`mongodb://` or `mongodb+srv://`) or PostgreSQL URI (`postgres://` or `postgresql://`). The app detects the provider automatically. The PostgreSQL table is created automatically. Without `DATABASE_URL`, it uses temporary in-memory storage and links disappear on restart.

## API
- `POST /api/shorten` JSON: `{"url":"https://example.com/long","customAlias":"optional"}`. This remains public and compatible with the bot.
- `GET /:code` redirects and increments clicks.
- `GET /api/health` reports database and base URL.
- `GET /api/dashboard/links` returns the public link list.
- `POST /api/dashboard/shorten` creates a link.
- `PATCH /api/dashboard/links/:code` updates a destination.
- `DELETE /api/dashboard/links/:code` deletes a link.
- `GET /api/qr/:code.png` generates a QR image.

## Important public-access notice
The link manager and its management API are intentionally open as requested. Anyone who visits the manager can view all links and edit or delete any link. Do not store private or sensitive destinations in this public service.

Deploy as a persistent Node.js web service. Configure `BASE_URL` and `DATABASE_URL`, then point `short.teddytech.store` DNS to the host.
