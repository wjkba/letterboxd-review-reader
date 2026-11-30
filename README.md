# Letterboxd Review Reader

A self-hosted reader for long Letterboxd reviews, made for e-ink screens. Add a film, the app scrapes its reviews in the background, and you read them on a grayscale, paper-like page on an Onyx Boox or any e-reader with a browser.

<p>
  <img src="assets/films.png" width="49%" alt="Film list with the inbox and already-read films">
  <img src="assets/reader.png" width="49%" alt="Reading view of a film's reviews">
</p>

## Features

### Background scraping

Search for a film (with a TMDB token) or paste its Letterboxd slug. The app collects up to 20 long-form reviews per film by default and shows progress while it works. In Settings you can switch between popular and newest reviews and change the number per film (1 to 100). Only English and Polish reviews are kept.

### Reading on e-ink

The reader is grayscale and serif, with nothing animated, so it stays readable on a slow e-ink refresh. It remembers how far you got in each film and marks the film as read when you reach the end.

### Liking reviews

With your Letterboxd session cookie set, you can like a review on Letterboxd straight from the reader. The cookie stays on the server and is never sent to the browser.

### Managing films

Rescrape a film, mark it read or unread, or delete it.

## Running it

### Docker

```bash
docker compose up -d --build
```

The app runs on http://localhost:3000. The SQLite database is kept in the `letterboxd-data` volume at `/data`, so it survives rebuilds. To set the TMDB token or the Letterboxd cookie, put them in a `.env` file next to `docker-compose.yml` and uncomment the matching lines.

### Without Docker

Requires Node.js 20+ and pnpm 11.

```bash
pnpm install
pnpm run db:migrate
pnpm run dev
```

For production, `pnpm run build` creates a standalone server in `.output/` that needs no `node_modules`. Start it with `node .output/server/index.mjs`. It listens on `$PORT` (3000 by default) and applies pending database migrations on start.

### Configuration

All variables are optional.

| Variable | Default | What it does |
| --- | --- | --- |
| `DATABASE_PATH` | `./data/letterboxd.db` | Where the SQLite database is stored |
| `TMDB_READ_ACCESS_TOKEN` | | Turns on film search by title |
| `LETTERBOXD_COOKIE` | | Your Letterboxd session cookie, for liking reviews |
| `LETTERBOXD_USER_AGENT` | | The user agent of the browser you copied the cookie from. Cloudflare ties the cookie to it, so the two must match |

## Reading it on your e-reader

The easiest way to reach the app from an e-reader is Tailscale. It serves the app over HTTPS inside your tailnet and exposes nothing publicly:

```bash
sudo tailscale serve --bg 3000
```

The app is then at `https://<machine-name>.<tailnet>.ts.net`. `--bg` keeps the config across reboots; `tailscale serve reset` removes it. If you'd rather not open a port on the host at all, change the compose port mapping to `"127.0.0.1:3000:3000"`, or use the Tailscale sidecar example in `docker-compose.yml`.

## Development

Built with TanStack Start, Tailwind CSS, Drizzle ORM with SQLite, and Cheerio for parsing Letterboxd pages. Routes live in `src/routes`.

To change the database schema, edit `src/db/schema.ts`, then:

```bash
pnpm run db:generate
pnpm run db:migrate
```

## PRs and issues are welcome

Open an [issue](https://github.com/wjkba/letterboxd-review-reader/issues) to report a bug or suggest something, or send a [pull request](https://github.com/wjkba/letterboxd-review-reader/pulls).

## License

[AGPL-3.0](LICENSE). If you run a modified version as a network service, you have to make its source available to the people using it.
