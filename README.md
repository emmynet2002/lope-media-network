# LOPE Media Network

A self-contained RSS/Atom news reader with a mobile-first feed, LOPE Media Network branding, and an admin studio.

## Run it

1. Install Node.js 22.13 or newer (the app uses Node's built-in SQLite support).
2. Open a terminal in this folder.
3. Run `node server.js`.
4. Visit [http://127.0.0.1:4173](http://127.0.0.1:4173).

The first launch includes BBC News, The Guardian, and Al Jazeera world feeds. Lope checks enabled sources every two minutes while the server is running. The reader loads older stories as readers approach the end of the feed, and checks for new stories automatically. Visit the private newsroom at [http://127.0.0.1:4173/newsroom-console](http://127.0.0.1:4173/newsroom-console) to manage sources; Lope looks for an advertised feed when given a website URL and assigns each source a topic from its name, URL, channel, and feed metadata.

On the first visit to `/newsroom-console`, create an admin account with an email and a password of at least 12 characters. Existing password-only installations will ask the current admin to add an email once. The first setup is allowed on the default loopback-only server. When binding the server to a network interface, set `LOPE_ADMIN_SETUP_TOKEN` before creating the first admin account. The newsroom is not linked from the public menus. Admins can add, pause, and remove sources; select which sources appear in the story strip; curate stories and topics; and change site branding and public contact details. Sign-ins are rate-limited and expire after eight hours.

Stories open inside Lope with their feed summary/content, images, comments, likes, source-follow controls, and a Read Original link. Missing articles and unknown pages show a Content Does Not Exist page. The Contact menu opens a dedicated page with `info@lopemedianetwork.org` for general inquiries and `newsfeeds@lopemedianetwork.org` for feed inclusion, currently priced at ₦300,000. These contact details and the fee can be edited in newsroom settings. Search checks imported stories. Source favicons are loaded from Google’s public favicon service. Site settings, topics, sources, articles, comments, likes, saved stories, followed sources, notification history, admin email, and admin password hashes are stored in SQLite database `lope.sqlite`; the original `scoop-data.json` is kept as a migration backup. Reader preferences are tied to the browser's reader ID and cached locally for use during startup. Set `LOPE_DB_PATH` to choose another database file. Browser notification permission is managed by the browser and notifications are checked while the reader is open.

This is a single-instance app that stores reader and editorial data in SQLite. It does not include reader accounts or hosted push notifications. Hosting notes for the `app.lopemedianetwork.org` subdomain are below. Use publishers’ RSS/Atom feeds and follow their terms when adding sources.

## Search engine visibility

Published stories have clean, shareable `/story/{id}/{headline}` URLs. The server returns each story with its headline, publisher, publication time, article text, canonical URL, Open Graph and Twitter metadata, and `NewsArticle` structured data, so crawlers can read the story without relying on client-side rendering. The home page includes crawlable links to recent stories. `/sitemap.xml` lists the home page and published articles; `/robots.txt` links to the sitemap and keeps API and admin routes out of indexing. Missing stories return HTTP 404 with `noindex`, and the private newsroom is also marked `noindex`.

Set `LOPE_PUBLIC_URL` to the public HTTPS site origin before deployment. The hosting default is `https://app.lopemedianetwork.org`; this origin is used for canonical URLs, structured data, social previews, and the sitemap. After the site is publicly reachable, submit `https://app.lopemedianetwork.org/sitemap.xml` in Google Search Console and Bing Webmaster Tools.

## Host at `app.lopemedianetwork.org`

The app is configured for a Node.js host and uses Node's built-in SQLite support. It requires Node.js 22.13 or newer and has no npm runtime dependencies. `npm start` starts `server.js`; the app reads the hosting platform's `PORT` and optional `HOST` environment variables. The default host is `0.0.0.0` for container networking. `/healthz` provides a lightweight readiness check that also confirms SQLite can be queried.

For container-based cPanel deployment, create the `app.lopemedianetwork.org` server app with Node.js 22.13 or newer, leave the application path, build command, and output directory blank when `package.json` is at the project root, and use `npm start` as the startup command. Set `NODE_ENV=production`, `HOST=0.0.0.0`, `LOPE_PUBLIC_URL=https://app.lopemedianetwork.org`, and a unique `LOPE_ADMIN_SETUP_TOKEN`. Let the platform provide `PORT`; do not set it manually. Restart or redeploy after changing environment variables.

`LOPE_DB_PATH` is optional. Leave it unset to store `lope.sqlite` beside the app files, provided that directory is writable. For persistent container storage, first mount a writable volume into the container (for example, at `/data`), then set `LOPE_DB_PATH=/data/lope.sqlite`. A path on the host such as `/home/username/...` is not automatically visible inside a container unless the platform mounts it. The app creates the database's parent directory when possible and prints a clear startup error if SQLite cannot be opened. For traditional **Setup Node.js App / Passenger** hosting, use an actual writable account path for `LOPE_DB_PATH`, set `server.js` as the startup file, and map the app to `app.lopemedianetwork.org` at `/`.

Keep the database on persistent local storage and run one app instance because SQLite and in-memory admin sessions are single-instance. To carry over local stories and settings, stop the local app cleanly, copy `lope.sqlite` and any matching `lope.sqlite-wal` file to the configured database path, then start the hosted app. If starting with a fresh database, complete the first admin setup at `/newsroom-console` using the setup token, then remove the token from the host environment and restart. Allow outbound HTTPS requests so the source feeds and YouTube feeds can refresh.

After startup, check `/healthz`, `/api/bootstrap`, `/robots.txt`, and `/sitemap.xml`. `/healthz` should return `{"status":"ok"}` and `/api/bootstrap` should return JSON. If the homepage loads but `/api/bootstrap` returns an Apache HTML 404, the domain is still serving static files instead of routing requests to the Node app; fix the cPanel app URL/routing and restart or redeploy. Keep the app process and database directory outside the public document root; only the app's HTTP listener should be exposed through the hosting proxy.
