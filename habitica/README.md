# Habitica

Self-hosted [Habitica](https://habitica.com) habit tracker with RPG mechanics.

This uses the images published by the [awinterstein/habitica](https://github.com/awinterstein/habitica)
self-hosting fork. No Dockerfile is needed: each upstream release publishes
multi-arch `habitica-server` images, and the compose file pins one of them.

OpenID Connect single sign-on is not part of that fork. If you want it, see
[Single Sign-On](#single-sign-on-optional), which switches the same compose file
to the [zeedif/habitica](https://github.com/zeedif/habitica) fork.

For common setup instructions, see [docs/INSTRUCTIONS.md](../docs/INSTRUCTIONS.md).

## Quick Start

1. Create the database directory:
   ```bash
   sudo mkdir -p /srv/docker/data/habitica/mongo/{db,configdb}
   ```

2. Copy `.env.example` to `.env` and configure:
   ```bash
   cp .env.example .env
   ```
   Generate the two required secrets:
   ```bash
   openssl rand -hex 32   # SESSION_SECRET
   openssl rand -hex 32   # SESSION_SECRET_KEY
   ```
   Set `BASE_URL` to the URL users will open. For this server:
   `https://habitica.server.netbird.cloud`

3. Start: `docker compose up -d`

4. Register the first account. It automatically receives admin rights.

5. Set `INVITE_ONLY=true` in `.env`, then recreate the server:
   `docker compose up -d`

## Access

- Web UI: https://habitica.server.netbird.cloud
- Local: http://localhost:3005

Caddy proxies `habitica.server.netbird.cloud` to `127.0.0.1:3005`.

### Mobile

No extra container is needed. The `habitica-server` image already contains the
built web client and serves it from the same port. The separate
`habitica-client` image is only a Caddy container with the static files, meant
for setups that serve the client from another host.

On a phone:

- Open https://habitica.server.netbird.cloud in the browser. The web client is
  responsive and works without installing anything.
- Or use the official Habitica app with a custom server. Both apps hide the
  setting on the login screen: tap the logo 7 times on Android (server dialog
  appears) or tap the gryphon logo 8 times on iOS, then select `Custom` and
  enter `https://habitica.server.netbird.cloud`.

The Caddyfile uses `tls internal`, so the phone has to trust Caddy's root CA,
the same as for the other `*.server.netbird.cloud` services.

Push notifications do not work on a self-hosted instance: the server needs
Firebase/APN credentials and logs
`Will not send push notification, because Firebase is not configured.`
Notifications still show up in the app after it syncs.

## Service-Specific Configuration

### Components

- **server** - Node.js application that serves both the API and the web client
- **mongo** - MongoDB 7.0 configured as a single-node replica set (`rs`)

Habitica requires a replica set, so MongoDB is started with `--replSet rs`.
The healthcheck initializes the set on first start; no manual `rs.initiate()` is
needed.

### Environment Variables

Required:

| Variable | Purpose |
|----------|---------|
| `BASE_URL` | Public URL, used in links and emails |
| `SESSION_SECRET` | Cookie signing secret |
| `SESSION_SECRET_KEY` | 64-character hex key used for encryption |

Generate both secrets with `openssl rand -hex 32` and keep them safe. Changing
them after first start logs everyone out and can make existing encrypted data
unreadable.

Optional:

| Variable | Purpose |
|----------|---------|
| `HABITICA_IMAGE` | Container image, see [Versions](#versions) |
| `INVITE_ONLY` | Set to `true` to require invitations for new local registrations |
| `EMAIL_SERVER_URL` | SMTP host; leave empty to disable email |
| `EMAIL_SERVER_PORT` | SMTP port (default `587`) |
| `EMAIL_SERVER_AUTH_USER` | SMTP username |
| `EMAIL_SERVER_AUTH_PASSWORD` | SMTP password |
| `ADMIN_EMAIL` | Sender address for outgoing mail |
| `NODE_DB_URI` | Override the MongoDB connection string |
| `OIDC_*` | SSO settings, only read by the zeedif fork image |

If `EMAIL_SERVER_URL` is empty, Habitica logs that email is disabled and skips
sending. Password-reset emails will not work until SMTP is configured.

#### Without an email server

Running without SMTP is supported and does not block registration or login;
Habitica does not require email verification. The server logs
`Will not send email, because there is no mail server configured.` and moves on.

What you give up:

- Password reset by email. Keep the password in a password manager: a forgotten
  password can only be recovered by replacing the stored hash in MongoDB.
- Notification emails for party and guild invites, private messages, and quest
  starts. The same items still appear in the app.

You can add SMTP later by filling in the `EMAIL_SERVER_*` variables and running
`docker compose up -d`; no other change is needed.

### Ports

| Port | Service |
|------|---------|
| 3005 | Habitica HTTP on the host (bound to `127.0.0.1`, proxied by Caddy) |
| 3000 | Habitica HTTP inside the container |
| 27017 | MongoDB, internal to the compose network only |

### Volumes

Hardcoded to my server setup:

- `/srv/docker/data/habitica/mongo/db` - MongoDB data
- `/srv/docker/data/habitica/mongo/configdb` - MongoDB configuration

**To make portable:** change these to relative paths such as
`./data/mongo/db` in `docker-compose.yml`.

Back up the MongoDB data directory (or use `mongodump`) together with the
session secrets from `.env`.

### Versions

The images are pinned in `.env`:

- `HABITICA_IMAGE` - currently `docker.io/awinterstein/habitica-server:5.53.1`
- `MONGO_VERSION` - currently `7.0` (the version used by upstream's own
  compose files)

Update `HABITICA_IMAGE` to a new release, then run
`docker compose pull && docker compose up -d`. Check the
[upstream releases](https://github.com/awinterstein/habitica/releases) before
upgrading.

## Single Sign-On (optional)

awinterstein's fork does not add SSO, and its
[README](https://github.com/awinterstein/habitica#improvements-for-self-hosting)
points to the [zeedif fork](https://github.com/zeedif/habitica) for this.
zeedif's `self-host` branch is rebased onto awinterstein's branch nightly, so it
contains the same self-hosting changes plus an OIDC login path in the server.

Switch the image in `.env`:

```bash
HABITICA_IMAGE=ghcr.io/zeedif/habitica-server:latest
```

Then run `docker compose pull && docker compose up -d`. The web client is still
included, so no extra client container is needed, and the same Mongo data
directory keeps working.

### Caveats

- Only the tag `latest` is published, and the image is built by a nightly sync
  job. There are no release tags to pin by version.
- The image is `linux/amd64` only (awinterstein's images are multi-arch). On an
  arm64 host this image will not run.
- Logins through the provider do not get the basic subscription that the fork
  grants to locally registered users, and they never get the first-user admin
  flag. Bootstrap with a local account first (see below).
- `INVITE_ONLY` only affects local registration. Anyone your identity provider
  authenticates can create an account, so restrict the application there.

To pin the exact image, resolve its digest once and use it in `.env`:

```bash
docker buildx imagetools inspect ghcr.io/zeedif/habitica-server:latest
# HABITICA_IMAGE=ghcr.io/zeedif/habitica-server@sha256:...
```

### Authentik setup

Habitica's callback URL is fixed and must match `BASE_URL` exactly:

```
https://habitica.server.netbird.cloud/api/v4/user/auth/oidc/callback
```

1. In Authentik, create an OAuth2/OpenID provider (confidential client) with
   that redirect URI and scopes `openid`, `email`, and `profile`.
2. Create an application for the provider and note its slug. The issuer is
   `https://auth.server.netbird.cloud/application/o/<slug>/`.
3. Fill in `.env`:
   ```bash
   OIDC_ISSUER=https://auth.server.netbird.cloud/application/o/habitica/
   OIDC_CLIENT_ID=<client id>
   OIDC_CLIENT_SECRET=<client secret>
   OIDC_NAME=Authentik
   ```
4. Restart the server: `docker compose up -d`.

A login button labelled with `OIDC_NAME` appears on the login and registration
pages. The provider must expose a `preferred_username` claim for the Habitica
username; otherwise a random one is generated.

### Accounts and admins

- Register the first account with Habitica's own username and password form, not
  with SSO. Only the first local registration receives the admin flag; SSO
  logins never do. If the first account was created through SSO, you have to set
  `permissions.fullAccess` on a user document in MongoDB to get an admin.
- To link SSO to an existing account, sign in locally first, then open
  `/api/v4/user/auth/oidc`. Habitica links the provider to the signed-in account
  instead of creating a new one.
- The redirect URI is derived from `BASE_URL`, so changing `BASE_URL` also
  requires updating the provider's redirect URI.

## Raspberry Pi

Upstream notes that `mongo:latest` may not work on a Raspberry Pi 4. With this
file, set `MONGO_VERSION` to a compatible tag (for example `bionic`) if needed.
The zeedif SSO image is amd64 only.
