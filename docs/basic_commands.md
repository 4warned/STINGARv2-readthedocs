Basic Container Commands
===============

Use `./scripts/compose.sh` from your quickstart directory — it runs **`docker compose`** on Ubuntu/Debian or **`podman compose`** on RHEL-family hosts.

See [Container Runtime](requirements/container_runtime.md) for the full matrix.

#### Start STINGAR
```
./scripts/compose.sh up -d
```

#### Verify STINGAR Containers Are Running
```
./scripts/compose.sh ps
```

#### Stop STINGAR
```
./scripts/compose.sh stop
```

#### Monitor STINGAR Logs
```
./scripts/compose.sh logs -f
```

#### Check Event Delivery (v2.5 and later)
Fluentd reports buffer size, retry count and error count for each output (Elasticsearch, CIF, Mellis, file, syslog). The endpoint is only reachable from inside the Fluentd container:
```
./scripts/compose.sh exec fluentd curl -s localhost:24220/api/plugins.json
```

#### Simulate Honeypot Events (for Testing)
```
ssh localhost -p 22
ssh localhost -p 23
```
