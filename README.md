# FreshRSS on your own server, with Capy Reader as the Android client

Goal: a self-hosted feed backend so read/unread state and stars follow you between phone, desktop and other devices, instead of living inside one reader app.

Two files do the work: `docker-compose.yml` (FreshRSS bound to localhost) and `Caddyfile.example` (reverse proxy in front). `examples/danish-news.opml` is a starter subscription list.

## Deploy

Prerequisites: Docker Engine 28.0.0 or newer with Docker Compose, Caddy on the host, and a hostname pointing at the server. The Docker version matters: before 28.0.0, other machines on the same layer 2 network [can reach ports published to localhost](https://docs.docker.com/engine/network/port-publishing/), which bypasses Caddy.

### 0. Put the access restriction in place

Do this before `docker compose up`. Until the admin user exists, anyone who can reach FreshRSS can complete the installer and become admin.

1. Add `Caddyfile.example` to `/etc/caddy/Caddyfile`. Replace the hostname, and replace `192.0.2.0/24` with your VPN range or your own public address. If your phone has neither a VPN nor a fixed address, use the password alternative in the same file.
2. Validate and reload:

   ```bash
   caddy validate --config /etc/caddy/Caddyfile
   sudo systemctl reload caddy
   ```

3. Check the restriction from a machine outside the allowed range, for example a phone on mobile data:

   ```bash
   curl -s -o /dev/null -w '%{http_code}\n' https://rss.example.com/i/
   ```

   It must print `403`, or `401` with the password alternative. From your own network it prints `502`, because FreshRSS is not running yet. Do not continue until the outside check is right.

### 1. Start FreshRSS

```bash
mkdir -p ~/freshrss && cd ~/freshrss
# copy docker-compose.yml here
docker compose up -d
docker compose logs --tail=50
```

The container listens on `127.0.0.1:8082` only. TLS and access control are handled by Caddy and not by FreshRSS itself. Repeat the check from step 0: still `403` from outside, now `200` from your own network. With the password alternative, add `-u your-user` to get `200`.

### 2. Configure FreshRSS

1. Open `https://rss.example.com` right away, pick your language and create the admin user.
2. `Administration > Authentication`: enable **Allow API access**.
3. `Account > Profile`: set an **API password**. The field only appears once API access is enabled. Client apps need this password, not the login password.
4. `Subscription management > Import / export`: import an OPML file.
5. `Configuration > Archiving`: set **Do not automatically refresh more often than** to 20 minutes. The default is 1 hour, which makes FreshRSS skip every other run of the twice-hourly cron job. The schedule itself is `CRON_MIN` in the compose file.
6. Optional: the **Article Full Text** extension ([`Niehztog/freshrss-af-readability`](https://github.com/Niehztog/freshrss-af-readability)) pulls full article text for the real publisher feeds. The folder must be named `af_readability`:

   ```bash
   cd ~/freshrss
   sudo git clone https://github.com/Niehztog/freshrss-af-readability extensions/af_readability
   ```

   Then enable it under `Configuration > Extensions`, open its settings and tick the feeds it should handle. It only processes new articles.

## Back up and upgrade

`docker compose up -d` never fetches a newer image on its own, so the server stays on the version it first pulled until you run `docker compose pull`. FreshRSS does not backport security fixes, so do this regularly. The tag `1` follows every 1.x release and leaves a move to 2.x as a deliberate edit.

Users, read state, stars and the SQLite databases are all in `data/`. Stop the container first so the databases are not written to during the copy:

```bash
cd ~/freshrss
docker compose exec freshrss grep "FRESHRSS_VERSION =" constants.php   # note the version
docker compose stop
sudo tar -czf ~/freshrss-backup-$(date +%F).tgz data extensions
docker compose pull
docker compose up -d
```

Keep a copy of the archive somewhere other than the server.

To go back, set `image:` in `docker-compose.yml` to the version you noted, for example `freshrss/freshrss:1.31.0`, and restore the archive:

```bash
cd ~/freshrss
docker compose down
sudo mv data data.broken
sudo mv extensions extensions.broken   # if it exists
sudo tar -xzf ~/freshrss-backup-YYYY-MM-DD.tgz
docker compose up -d
```

## Capy Reader against FreshRSS

In Capy Reader: `Settings > Accounts > Add account > FreshRSS`, then the server URL, username and the API password. The FreshRSS API answers on `https://rss.example.com/api/greader.php`, not on the bare hostname. The phone must be let through by the restriction from step 0. On mobile data without a VPN that requires the password alternative in `Caddyfile.example`, because only that one exempts `/api/*`; the address restriction answers `403`. Local feeds in the app can stay next to the FreshRSS account so you can migrate gradually.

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
