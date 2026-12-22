# FreshRSS on your own server, with Capy Reader as the Android client

Goal: a self-hosted feed backend so read/unread state and stars follow you between phone, desktop and other devices, instead of living inside one reader app.

Two files do the work: `docker-compose.yml` (FreshRSS bound to localhost) and `Caddyfile.example` (reverse proxy in front). `examples/danish-news.opml` is a starter subscription list.

## Deploy

Prerequisite: Docker and Docker Compose on the host.

```bash
mkdir -p ~/freshrss && cd ~/freshrss
# copy docker-compose.yml here
docker compose up -d
docker compose logs -f --tail=50
```

The container listens on `127.0.0.1:8082` only. Put a reverse proxy in front, for example Caddy (`Caddyfile.example`), so TLS and access control are handled there and not by FreshRSS itself.

## Configure FreshRSS

1. Open the web UI, pick your language, create the admin user.
2. `Administration > Authentication`: enable **Allow API access** and set a fixed API password. Client apps need the API password, not just the login.
3. `Subscription management > Import / export`: import an OPML file.
4. `Administration > System configuration`: keep `CRON_MIN` as in the compose file (twice an hour, server-side).
5. Turn browser auto-refresh off. With it on, feeds are only refreshed while a tab is open, which defeats the point of a shared backend.
6. Optional: the **Article Full Text** extension (`Niehztog/freshrss-af-readability`) pulls full article text for the real publisher feeds.

## Capy Reader against FreshRSS

In Capy Reader: `Settings > Accounts > Add account > FreshRSS`, then the base URL (`https://rss.example.com`), username and the API password. Local feeds in the app can stay next to the FreshRSS account so you can migrate gradually.

## Google News feeds: what works and what does not

`examples/danish-news.opml` mixes Google News topic feeds with real publisher feeds. That combination has a sharp edge worth knowing before you rely on it.

**IP geolocation overrides the URL parameters.** The Google News RSS endpoint geolocates on the request IP and overwrites `hl`, `gl` and `ceid`. A request from a Norwegian IP came back redirected to `hl=no&gl=NO&ceid=NO:no` with `<language>no</language>`. From a Danish IP the `hl=da&gl=DK&ceid=DK:da` parameters hold. If your server sits outside the country you are reading for, the topic feeds arrive in the wrong edition and language.

**The links are opaque tokens, not publisher URLs.** Google News RSS `link` values look like `AU_yqL...` and are not resolvable by base64 anymore (that stopped working in July 2024). Resolving one requires a GET on the token page, pulling `data-n-a-sg` and `data-n-a-ts`, then a POST to `news.google.com/_/DotsSplashUi/data/batchexecute` with `rpcids=Fbv4je` and a `garturlreq` payload. Consequences:

- Full-content mode and readability passes fail on Google News items, in FreshRSS too.
- Opening an item in a real browser works, because the browser resolves the token in JavaScript.
- Treat the Google News feeds as a discovery layer and read from the publisher feeds.

## Feed list notes

`examples/danish-news.opml` was checked feed by feed when it was assembled. These endpoints did not work and were left out:

- `nyheder.tv2.dk/rss`: 404
- `flatpanels.dk/rss.php`: 404
- `home-assistant.io/feed.xml`: 404, use `https://www.home-assistant.io/atom.xml`
- `reddit.com/r/homey/.rss`: 429 or 404 depending on the day

Topic feeds return 30 to 70 items each, so they are useful for breadth but not for depth.

## Alternative without a server

Capy Reader with its local database and the OPML imported directly. Nothing to run, but no sync between devices.

## What is not in this repo

No hostnames, IPs, access rules or credentials. The compose file binds to localhost and the Caddy example is a template; the deployment-specific part belongs in your own config.

## License

MIT, see `LICENSE`.
