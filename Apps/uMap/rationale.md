# uMap — Rationale

## What exception is requested

- The whole app sits behind an AppShield gate **and** keeps uMap's own login (two sign-ins).
- The database image is `imresamu/postgis`, not the official `postgis/postgis`.
- `umap-router` (nginx) and `umap-db` (PostGIS) have no `user:` and start as root, as their
  images do.

## Why it is necessary

**Gate plus uMap login:** uMap's login only guards *writing*. Its home page, search, user pages,
the map viewer (for any map an owner sets to "Everyone" or "Anyone with link"; new maps start as
drafts) and its `/ajax-proxy/` (which fetches any URL server-side) all answer anonymous visitors by
design, and no setting turns that off. So uMap's login alone cannot make a fresh session land on
a login (`auth-gate`). The gate closes everything; uMap's login, with anonymous map creation off
(`UMAP_ALLOW_ANONYMOUS=False`), still decides who can create and edit maps, and owns them.

**PostGIS image:** uMap needs PostGIS. The official `postgis/postgis` tags are published for
amd64 only (checked on Docker Hub and the registry: `17-3.6`, `17-3.6-alpine`, `16-3.6` list
`amd64` only), which would drop arm64 boxes. `imresamu/postgis` is built from the same
`docker-postgis` Dockerfiles by Imre Samu, one of that project's maintainers, as its multi-arch
build; `17-3.6.1-alpine3.23` is a manifest list for `linux/amd64` and `linux/arm64`. It is pinned
by digest as well as tag, because the tag follows PostgreSQL 17 minor releases.

**Root containers:** the nginx master writes its pid and cache paths, which only root can in that
image; the PostGIS entrypoint chowns `PGDATA` and then drops to `postgres`.

## Mitigations

- Nothing but the gate is on the shared network or routed; the router, uMap and the database are
  on the app's own network. No published port.
- uMap itself runs as `$PUID:$PGID`. The router mounts `static/` and `uploads/` read-only and
  serves straight from disk only static files and `uploads/pictogram/`; layer data goes through
  uMap, which checks map permissions.
- All mounts are inside `/DATA/AppData/umap/`. No user folder, Docker socket, capability or host
  network.
- Memory limits on every service (gate 128M, router 64M, uMap 512M, database 512M).

## Alternatives considered

- **uMap's login alone:** fails `auth-gate` (anonymous read, open ajax proxy), see above.
- **Gate with anonymous creation on, no uMap account:** maps would belong to no one and be
  editable only through a secret link kept in one browser's cookie.
- **Official `postgis/postgis`:** amd64 only. **Plain `postgres` + installing PostGIS at runtime:**
  needs a custom image or package installs on every start; building our own image is not allowed.

## Data protection

All state lives under `/DATA/AppData/umap/`: the database (`db/`: maps, users, sessions,
settings), the map layers and their versions (`uploads/`) and the gate's sessions (`gate/`).
`static/` is rebuilt on every start and excluded from backups. The `admin-account` step only
creates the administrator when no `admin` user is in the database, so a reinstall over restored
data keeps its own accounts and passwords. uMap has no sign-up page; further accounts are added
by an administrator.
