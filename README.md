# Wishlist Docker Compose

A Docker Compose deployment for [Wishlist](https://github.com/cmintey/wishlist), a self-hosted wishlist application for friends and family.

Users can create and share lists, claim gifts, mark claimed items as purchased, fetch product details from URLs, and organize multiple groups. Wishlist also supports suggestions, registry mode, progressive web app installation, email invitations, and OpenID Connect authentication.

On the homelab: public URL **https://wishlist.miikonet.net** (Caddy → `192.168.1.50:3280`), deployed as a Dockhand git stack on the Docker host (container `wishlist`). `ORIGIN` and `TOKEN_TIME` are hardcoded in `compose.yaml` (no `.env` interpolation), so there is no `.env.example` — edit the compose file directly.

## Stack

| Service | Image | Notes |
| --- | --- | --- |
| `wishlist` | `ghcr.io/cmintey/wishlist:latest` | single container; SQLite + uploads in one named volume; port `3280` |

## Architecture

```
Caddy (wishlist.miikonet.net) ──> 192.168.1.50:3280 ──> wishlist:3280
                                                          ├── wishlist_volume:/usr/src/app/data    (SQLite DB)
                                                          └── wishlist_volume:/usr/src/app/uploads (images)
```

One service, one named volume mounted at both data paths, no database container — Wishlist
embeds SQLite. The container publishes `3280` on all host interfaces; firewall it so only the
Caddy machine can reach it.

## Prerequisites

- Linux with Docker Engine and Docker Compose v2
- Network access to TCP port `3280` on the Wishlist host
- Caddy or another reverse proxy for HTTPS access

## Deployment

### 1. Clone the repository

```bash
git clone https://gitea.miikonet.net/miikonet/wishlist.git
cd wishlist
```

### 2. Configure the application

Review `compose.yaml` before starting the container. The most important setting is `ORIGIN`:

```yaml
environment:
  ORIGIN: https://wishlist.example.com
  TOKEN_TIME: 72
```

Set `ORIGIN` to the exact public URL used in the browser. If users connect through an IP address rather than a hostname, include the port, such as `http://192.168.1.54:3280`. An incorrect `ORIGIN` can prevent the application from working correctly.

Wishlist does not support installation beneath a subpath such as `https://example.com/wishlist`; use a dedicated hostname instead.

The committed compose file (matches the repo exactly):

```yaml
services:
  wishlist:
    container_name: wishlist
    image: ghcr.io/cmintey/wishlist:latest
    ports:
      - 3280:3280
    volumes:
      - wishlist_volume:/usr/src/app/uploads  # This is where user image uploads will be stored
      - wishlist_volume:/usr/src/app/data        # This is where the sqlite database will be stored
    environment:
      # ORIGIN: https://wishlist.example.com
      ORIGIN: https://wishlist.miikonet.net/ # The URL your users will be connecting to
      TOKEN_TIME: 72 # hours until signup and password reset tokens expire
    healthcheck:
      interval: 30s
      timeout: 5s
      start_period: 10s
      retries: 3
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

volumes:
  wishlist_volume:
```

### 3. Start Wishlist

```bash
docker compose pull
docker compose up -d --wait
docker compose ps
```

For direct access without a reverse proxy, open `http://DOCKER_HOST_IP:3280`. For a production deployment, configure Caddy as described below and use the public HTTPS URL.

Complete the setup wizard on first launch. Public signup is enabled by default; it can be disabled in the administration settings to make the instance invite-only.

## Caddy on a separate machine

The Compose file publishes port `3280` on the Docker host. Add the following site to the Caddy machine's `Caddyfile`:

```caddyfile
wishlist.example.com {
	reverse_proxy 192.168.1.54:3280
}
```

Replace the hostname with the value configured in `ORIGIN`, and replace `192.168.1.54` with the Wishlist host's LAN address. Reload Caddy after changing the configuration.

Only the Caddy machine needs direct network access to port `3280`. Use host firewall rules to prevent untrusted clients from bypassing the reverse proxy.

## Configuration

| Variable | Default in this stack | Purpose |
| --- | --- | --- |
| `ORIGIN` | `https://wishlist.miikonet.net/` | Public URL users open in their browsers |
| `TOKEN_TIME` | `72` | Number of hours signup and password-reset tokens remain valid |
| `DEFAULT_CURRENCY` | Unset; Wishlist defaults to `USD` | Global default ISO currency code |
| `MAX_IMAGE_SIZE` | Unset; Wishlist defaults to `5000000` | Maximum uploaded image size in bytes |

Add optional variables beneath the existing `environment` block in `compose.yaml`. SMTP is optional: without it, administrators can still copy invitation and password-reset links manually. With SMTP configured, Wishlist can send those links by email.

OpenID Connect and other application settings are available in the administration interface. See the upstream documentation for the supported environment variables and identity-provider configuration.

## Persistent data

The named `wishlist_volume` volume is mounted at both application data paths:

| Container path | Contents |
| --- | --- |
| `/usr/src/app/data` | SQLite database and application data |
| `/usr/src/app/uploads` | User-uploaded images |

Back up `wishlist_volume` regularly. Stop Wishlist before taking a filesystem-level backup of the live SQLite database.

`docker compose down` preserves the volume. Do not use `docker compose down -v` unless you intend to delete the database and uploads.

## Updates

The Compose file uses the `latest` image tag. Review the upstream release notes and back up the data volume before updating.

```bash
docker compose pull
docker compose up -d --wait
docker compose ps
docker compose logs --tail=100 wishlist
```

Exercise the application after updating. Database migrations may not be reversible, so restoring an older image may also require restoring a compatible backup.

## Routine operations

```bash
# Show container and health status
docker compose ps

# Follow recent logs
docker compose logs -f --tail=100 wishlist

# Restart Wishlist
docker compose restart wishlist

# Stop while preserving the container and data
docker compose stop

# Remove the container and managed network while preserving data
docker compose down
```

## Troubleshooting

- **Signup / password-reset emails never arrive**: without SMTP configured, Wishlist doesn't send
  email at all — copy the invitation/reset link from the admin interface instead, or set the SMTP
  variables in `compose.yaml`.
- **Links in emails point at the wrong host**: `ORIGIN` must be the exact public URL users open
  (`https://wishlist.miikonet.net/`, trailing slash included) — tokens and callbacks are built from
  it.
- **Container shows `starting` forever**: the committed healthcheck block defines timing only (no
  `test` command), so Docker never gets a probe to run. Add one if you want real health status,
  e.g. `test: ["CMD-SHELL", "wget -qO- http://127.0.0.1:3280/ || exit 1"]`.
- **Port 3280 already in use**: change the host side of the mapping and update the Caddy route.
- **Uploads fail**: `/usr/src/app/uploads` lives inside `wishlist_volume` — check the volume has
  space and that the container isn't running read-only.

## Upstream resources

- [Wishlist repository and documentation](https://github.com/cmintey/wishlist)
- [Wishlist releases](https://github.com/cmintey/wishlist/releases)
- [Wishlist issues](https://github.com/cmintey/wishlist/issues)

## License

This repository includes the GNU General Public License v3. See [LICENSE](LICENSE).
