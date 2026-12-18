---
sidebar_position: 4
---

# Configuration

bitjournal is configured through environment variables, which Docker Compose reads from the `.env` file next to `docker-compose.yml`. After changing `.env`, apply it with:

```bash
docker compose up -d
```

## Django

| Variable               | Default                         | Description                                                                                                                                                       |
| ---------------------- | ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SECRET_KEY`           | none, **required**              | Long random secret used to sign tokens and links. Keep it private and stable. Generate one with `python3 -c "import secrets; print(secrets.token_urlsafe(50))"`.  |
| `ALLOWED_HOSTS`        | `localhost` in the example file | Comma-separated host names the app is served under, without scheme or port, e.g. `bitjournal.example.com`. Requests with another `Host` header are rejected.      |
| `CSRF_TRUSTED_ORIGINS` | none                            | Comma-separated origins **with scheme** trusted for form posts, e.g. `https://bitjournal.example.com`. Needed for logging in to the admin behind a reverse proxy. |
| `DEBUG`                | `false`                         | Keep `false` in production. In debug mode, cookies are not marked `Secure` and detailed error pages are shown.                                                    |
| `CORS_ALLOWED_ORIGINS` | empty                           | Only used when `DEBUG=true`, for the frontend dev server. Leave empty.                                                                                            |

## Database

| Variable      | Default            | Description                                                                                               |
| ------------- | ------------------ | --------------------------------------------------------------------------------------------------------- |
| `DB_NAME`     | `bitjournal`       | Database name. Also used to create the database on first start.                                           |
| `DB_USER`     | `bitjournal`       | Database user.                                                                                            |
| `DB_PASSWORD` | none, **required** | Database password. Choose a strong one.                                                                   |
| `DB_HOST`     | `db`               | Only used when running the backend outside Compose. The compose file always connects to the `db` service. |
| `DB_PORT`     | `5432`             | As above.                                                                                                 |

:::caution
`DB_NAME`, `DB_USER` and `DB_PASSWORD` initialise the database **the first time** the volume is created. Changing them later in `.env` does not change the existing database, and the app will no longer be able to connect. To change the password afterwards, change it in PostgreSQL too (`ALTER USER`) and then update `.env`.
:::

## Instance

| Variable               | Default | Description                                                                                      |
| ---------------------- | ------- | ------------------------------------------------------------------------------------------------ |
| `REGISTRATION_ENABLED` | `true`  | Set to `false` to close sign-ups. See [Users and registration](./users.md#closing-registration). |

## Locations

Events can get a location, picked on a map or found by searching for a place. It works out of the box, using free OpenStreetMap based services. Two outside services are involved:

- **Place search and address lookup** go through your bitjournal server to a [Photon](https://github.com/komoot/photon) geocoder. The browser never contacts it, so your users' IP addresses are not shared, and the server caches results and limits requests per user. What is sent is the search text, or the coordinates being looked up, without any account details.
- **The map** is loaded by the browser directly from the map provider, which therefore sees the visitor's IP address and the area being viewed.

| Variable              | Default                                        | Description                                                                                                                                                                                                                                                                 |
| --------------------- | ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `LOCATION_ENABLED`    | `true`                                         | Set to `false` to switch locations off completely: the location button disappears and nothing is sent to the services above.                                                                                                                                                |
| `GEOCODER_URL`        | `https://photon.komoot.io`                     | Base URL of a Photon compatible geocoder. Empty turns the place search off, picking a point on the map still works.                                                                                                                                                         |
| `GEOCODER_USER_AGENT` | `bitjournal`                                   | Identifies your instance to the geocoder. Add a contact if you run a larger instance, e.g. `bitjournal (admin@example.com)`.                                                                                                                                                |
| `MAP_STYLE_URL`       | `https://tiles.openfreemap.org/styles/liberty` | URL of a [MapLibre style](https://maplibre.org/maplibre-style-spec/) (vector tiles). Empty hides the map, search and saved places still work.                                                                                                                               |
| `MAP_STYLE_URL_DARK`  | `https://tiles.openfreemap.org/styles/fiord`   | Style of the map in dark theme. If you change `MAP_STYLE_URL`, the default is empty. Empty uses `MAP_STYLE_URL` in dark theme too. If the dark style shows no stops or places, they are taken from `MAP_STYLE_URL`, as long as both styles use the same map data and icons. |

:::note
The public services are free and have no key, but they are provided as-is. The public Photon server asks for reasonable use and may throttle or block heavy traffic, and the default map provider may change or stop.
:::

## Email

Emails are sent over SMTP. Email is enabled only when **all three** of `EMAIL_HOST`, `DEFAULT_FROM_EMAIL` and `SITE_URL` are set.

| Variable              | Default | Description                                                                                            |
| --------------------- | ------- | ------------------------------------------------------------------------------------------------------ |
| `EMAIL_HOST`          | empty   | Hostname of your SMTP server, e.g. `smtp.resend.com`.                                                  |
| `EMAIL_PORT`          | `587`   | SMTP port. Use `587` with STARTTLS (default) or `465` together with `EMAIL_USE_SSL=true`.              |
| `EMAIL_HOST_USER`     | empty   | SMTP username. Leave empty if your server needs no login.                                              |
| `EMAIL_HOST_PASSWORD` | empty   | SMTP password.                                                                                         |
| `EMAIL_USE_TLS`       | `true`  | Upgrade the connection with STARTTLS. Normally used with port `587`.                                   |
| `EMAIL_USE_SSL`       | `false` | Use implicit TLS from the start. Normally used with port `465`. Takes precedence over `EMAIL_USE_TLS`. |
| `DEFAULT_FROM_EMAIL`  | empty   | Sender address. Your provider must allow it, usually an address on a domain you verified there.        |
| `SITE_URL`            | empty   | Public URL of your instance, e.g. `https://bitjournal.example.com`. Used to build links in emails.     |
| `EMAIL_CATCH_ALL`     | empty   | Development only: send every email to this address instead of the real recipient. Leave empty.         |

Send a test mail with `docker compose exec app python manage.py sendtestmail you@example.com`.

## Docker

| Variable               | Default        | Description                                                                                                                                                                                                                 |
| ---------------------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `BITJOURNAL_VERSION`   | `latest`       | Image tag the compose file pulls. Pin it, e.g. `0.1.0`.                                                                                                                                                                     |
| `APP_PORT`             | `8000`         | Port on the **server** where the app is published. It must be free (not used by another program). The port inside the container stays 8000. Write it as `127.0.0.1:8000` to accept connections from the server itself only. |
| `WEB_CONCURRENCY`      | `3`            | Number of gunicorn worker processes.                                                                                                                                                                                        |
| `DB_WAIT_TIMEOUT`      | `60`           | Seconds the app waits for the database on start before giving up.                                                                                                                                                           |
| `COMPOSE_PROJECT_NAME` | directory name | Prefix for container and volume names. Do not change it after the first start, or Compose will create a new, empty volume.                                                                                                  |
