# Firefox-Docker

Firefox streamed to your web browser through KasmVNC, protected by a custom login page. It uses [`linuxserver/firefox:latest`](https://docs.linuxserver.io/images/docker-firefox/) as its browser image.

The Node.js gateway serves the login page and proxies both HTTP and WebSocket traffic to KasmVNC on the internal container network. Only the gateway is exposed.

## Requirements

- Docker 20.10+ with the Compose plugin
- 2 GB RAM recommended

## Quick start

```bash
cp .env.example .env
```

Set a strong `LOGIN_PASSWORD` in `.env`, then start Firefox:

```bash
docker compose up -d --build
```

Open **http://localhost:8080** and sign in with `admin` and the password you configured.

## Commands

```bash
docker compose logs -f   # view logs
docker compose down      # stop the container; keep the profile
docker compose down -v   # stop and delete the profile
```

You can also run `make setup` to create `.env` with a generated `SESSION_SECRET`, then use `make up`, `make logs`, or `make down`.

## Configuration

Set these values in `.env`:

| Variable | Required | Default | Description |
|---|---|---|---|
| `LOGIN_PASSWORD` | Yes | none | Password for the login page |
| `LOGIN_USER` | No | `admin` | Login username |
| `SESSION_SECRET` | Recommended | random per start | Secret used to sign session cookies |
| `SESSION_HOURS` | No | `168` | Login lifetime in hours |
| `HOST_PORT` | No | `8080` | Host port exposed by Compose |
| `PUID` / `PGID` | No | `1000` | User and group Firefox runs as |
| `TZ` | No | `Etc/UTC` | Container time zone |
| `TITLE` | No | `Firefox` | Browser tab title |
| `FIREFOX_CLI` | No | image default | Extra command-line switches for Firefox |

Do not set `PASSWORD` or `CUSTOM_USER`; those enable LinuxServer's own basic-auth prompt in addition to the gateway login.

## Security

- Use a strong password; a signed-in user controls a full browser on your server.
- Put the service behind HTTPS so session cookies are marked `Secure`.
- Never commit `.env`; it is ignored by Git.

## License

[MIT](LICENSE)
