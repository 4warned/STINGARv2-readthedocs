Upgrading STINGAR v2 Platform
=============================

## STINGARv2 Updates

Forewarned provides updates as minor release versions (e.g. 2.3, 2.4, ...). See the User Guide on your STINGAR server (`https://<your-server>/docs/upgrading/`) for in-app automated updates on Docker admin servers.

### Podman admin servers (RHEL)

In-app auto-update is not available on Podman installs in v2.4. From your quickstart directory:

```
./scripts/compose.sh pull
./scripts/compose.sh up -d
```

### Manual upgrade (all platforms)

<br>1) Backup your STINGAR honeypot data
<br>2) Stop your currently running STINGAR system
<br>```./scripts/compose.sh down```
<br>3) Backup your current STINGAR files
<br>```cp docker-compose.yml docker-compose_ORIG.yml```
<br>```cp stingar.env stingar_ORIG.env```
<br>4) Optionally remove cached images so new images are downloaded
<br>```docker image prune -a``` or ```podman image prune -a```
<br>5) Replace or update image tags in `docker-compose.yml` for the target release
<br>6) Start the new version
<br>```./scripts/compose.sh up -d```

### Update the nginx.conf security settings (v2.4.5 and later)

If your deployment bind-mounts its own `nginx.conf` (the `web` service mounts a
local `nginx.conf` into the stock nginx image), that file is not updated when
you pull new images. Refresh it when upgrading to v2.4.5 or later so the edge
applies the current TLS and HTTP security-header hardening.

In the `http` block, enable TLS 1.3 alongside TLS 1.2:

```
ssl_protocols TLSv1.2 TLSv1.3;
```

In the `server` block that terminates TLS (after the `ssl_certificate` lines),
add the security response headers so they apply to every location:

```
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "SAMEORIGIN" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
```

The `always` flag ensures the headers are sent on error responses too. After
editing the mounted file, reload nginx without a full restart:

```
docker compose exec web nginx -s reload
```

Quickstart installs already ship this hardened `nginx.conf.template`; only
deployments using a customized `nginx.conf` need this manual step.

### Persist the Fluentd log directory (v2.5 and later)

From v2.5, Fluentd buffers events for Elasticsearch on disk in
`/var/log/stingar/buffer/` (retried for up to 24 hours during an Elasticsearch
outage) and keeps events Elasticsearch rejects in
`/var/log/stingar/es-rejected/`. That directory must be on a persistent volume,
or buffered events are lost when the Fluentd container is recreated. Pulling new
images does not change `docker-compose.yml`, so add the volume to the `fluentd`
service yourself:

```
  fluentd:
    volumes:
      - fluentd_logs:/var/log/stingar

volumes:
  fluentd_logs:
```

If you already bind-mount a host directory to `/var/log/stingar` (for example
`./stingar-logs` for local file logging), keep it but make it writable by the
Fluentd container user (uid/gid `999`) before starting v2.5. Fluentd will not
start if it cannot create its buffer there:

```
sudo chown -R 999:999 ./stingar-logs
```

On Podman admin servers, add the `U` mount option instead (for example
`./stingar-logs:/var/log/stingar:z,U`).

Then recreate Fluentd:

```
./scripts/compose.sh up -d --force-recreate fluentd
```

v2.5 also updates the Elasticsearch index template so free-form text that looks
like a date is no longer mapped as a date field. It applies to each new daily
`stingar-YYYY-MM-DD` index, so it takes effect from the day after the upgrade.

### Add the Docker socket proxy and API hardening (v2.5 and later)

The v2.5 API server no longer mounts the host Docker socket. It reaches a
filtered `docker-socket-proxy` service instead, which allows only the
operations needed for version checks and updates. In `docker-compose.yml`, add
the `docker-socket-proxy` service and update `stingarapi` as shown in the
[docker-compose.yml reference](dockercompose.md):

- remove the `/var/run/docker.sock:/var/run/docker.sock` volume line
- add `DOCKER_HOST: "tcp://docker-socket-proxy:2375"` under `environment`
- add the `cap_drop`, `cap_add` and `security_opt` settings

The API now runs as an unprivileged `stingar` user. At startup it takes
ownership of `storage/db`, `stingar.env` and `docker-compose.yml`, so after the
upgrade those host files belong to the container's `stingar` user; edit them
with `sudo`. Keep the `cap_add` list: without `CHOWN` the API cannot write a
data directory created by an earlier, root-based version and exits with a
"/srv/db is not writable" error.

### Add the mellis feed engine (v2.5 and later)

Add the `mellis` service and the `mellis_data` volume from the
[docker-compose.yml reference](dockercompose.md), then add these lines to
`stingar.env`:

```
MELLIS_HOST=http://mellis:8100
THREAT_FEEDS_ENABLED=true
MELLIS_INGEST_ENABLED=true
HONEYPOT_ES_EXTRACT_ENABLED=false
FLUENTD_CIF_ENABLED=false
```

If you use the STINGAR shared feed, keep `CIF_TOKEN` and `CIF_HOST`, and delete
`CIF_ENABLED`, `CIF_PROVIDER`, `CIF_CONFIDENCE`, `CIF_TAGS`, `CIF_GROUP`, and any
setting that starts with `STINGAR_CIF_`. While `CIF_ENABLED=false` is present,
uploads stay paused. mellis now does the sharing, and `FLUENTD_CIF_ENABLED=false`
keeps the older Fluentd output from sending everything a second time.

In `nginx.conf`, add the mellis routes after the
`location /api/v2` block:

```
location ~ ^/api/v2/(feeds|indicators|safelist|never-share|overlap|output-feeds|stats) {
    proxy_pass http://mellis:8100;
}
location = /api/v2/indicators {
    # Scripts written for v2.4 send an api-key header
    if ($http_api_key) {
        proxy_pass http://stingarapi:8000;
    }
    proxy_pass http://mellis:8100;
}
location /feeds/ {
    proxy_pass http://mellis:9000/;
}
```

The `location = /api/v2/indicators` block keeps scripts written for v2.4 working.
Without it, they fail with a 401 error.

mellis also publishes the feed files on port 9000, so firewalls that read
`http://<your-server>:9000/<filename>` from the older `chn-intel-feeds` container
keep working. Only one container can use the port: remove `chn-intel-feeds` from
`docker-compose.yml` and run `./scripts/compose.sh up -d --remove-orphans`, or
mellis will not start. The new lists start empty and fill as honeypot events and
feeds arrive. Port 9000 has no TLS or sign-in, so allow it only from the
devices that need it. If they all use `https://<your-server>/feeds/`, delete the
`ports` lines from the `mellis` service.

Scripts that call the mellis API with `?api_key=` must send the key in the
`Authorization: STINGAR-TOKEN <key>` header for create, update and delete
requests from v2.5. Read-only feed downloads (GET) can still use `?api_key=`.

### Add the STIX/TAXII server (v2.5 and later)

mellis includes a STIX/TAXII 2.1 server that is on by default. To let SIEM and
threat intelligence tools reach it, add this line to `nginx.conf` inside the
`http` block, before the first `server` block:

```
limit_req_zone $binary_remote_addr zone=taxii_poll:10m rate=5r/s;
```

Then add this route after the `location /feeds/` block:

```
location /taxii/taxii2/ {
    limit_req zone=taxii_poll burst=100 nodelay;
    limit_req_status 429;
    proxy_pass http://mellis:8090/taxii2/;
    proxy_set_header Host              $host;
    proxy_set_header X-Forwarded-Host  $http_host;
    proxy_set_header X-Forwarded-For   $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

Do not publish port 8090 or add a route to `/internal/` on mellis. Restart nginx,
then create a poll key for each client under TAXII Feeds, API Keys. Clients
connect to `https://<your-server>/taxii/taxii2/`.

If clients reach the server under a different name than the one nginx sees, set
`STINGAR_TAXII_PUBLIC_URL=https://<public-name>/taxii` in `stingar.env`. To turn
the server off, set `STINGAR_TAXII_ENABLED=false`.

### First-run setup token (new installs, v2.5 and later)

On a new install, setting the initial admin password requires a one-time setup
token, which the API writes to its data directory. Read it on the server and
enter it on the first-run setup page:

```
./scripts/compose.sh exec stingarapi cat /srv/db/setup_token
```

The token is removed once the admin password is set. Upgrades with an existing
admin password do not need it. Existing users are given the `admin` role.

See [docker-compose.yml reference](dockercompose.md) for the latest example.
