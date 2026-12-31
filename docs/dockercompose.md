# Docker-compose.yml

The <code><b>docker-compose.yml</b></code> contains the docker container configuration details for the STINGARv2 system.

This is the <code>docker-compose.yml</code> file for the STINGARv2 system. The images use the <code>:latest</code> tag; pin a specific release (e.g. <code>:v2.4.5</code>) if you need a fixed version :

```
services:
  docs:
    image: 4warned/stingar-user-docs:latest
  elasticsearch:
    user: "1000"
    image: 4warned/elasticsearch:latest
    healthcheck:
      test: [ "CMD-SHELL", "curl -s http://localhost:9200/_cluster/health?wait_for_status=yellow || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 10
    volumes:
      - elastic_data:/usr/share/elasticsearch/data:z
      #- ./elasticsearch.yml:/usr/share/elasticsearch/config/elasticsearch.yml
      #- ./backup:/usr/share/elasticsearch/backup
    ports:
      - "127.0.0.1:9200:9200"
      - "127.0.0.1:9300:9300"
    environment:
      discovery.type: "single-node"
      ES_JAVA_OPTS: "-Xmx1G -Xms1G" # modify this runtime memory allocation setting as appropriate (e.g. "-Xmx1G -Xms1G")
      logger.level: WARN
      bootstrap.memory_lock: "true"
    ulimits:
      memlock:
        soft: -1
        hard: -1
    restart: unless-stopped
  
  kibana:
    user: "1000"
    image: 4warned/kibana:latest
    ports:
      - "127.0.0.1:5601:5601"
    depends_on:
      elasticsearch:
        condition: service_healthy

  redis:
    image: redis:7.0.4

  fluentd:
    image: 4warned/fluentd:latest
    ports:
      - "24224:24224"
      - "24224:24224/udp"
      - "127.0.0.1:24225:24225"
      - "127.0.0.1:24225:24225/udp"
    env_file:
      - stingar.env
    depends_on:
      elasticsearch:
        condition: service_healthy
    volumes:
      - fluentd_logs:/var/log/stingar # v2.5+: event buffers and rejected events; must persist
      #- ./fluent.conf:/fluentd/etc/fluent.conf

  mellis: # v2.5+: feed engine (Threat Feeds, honeypot IOC ingest, /feeds/ files)
    image: 4warned/mellis:latest
    env_file:
      - stingar.env
    environment:
      MELLIS_PORT: "8100"
      MELLIS_DB: "/data/mellis.db"
      MELLIS_LEGACY_PORT: "9000"
      MELLIS_LEGACY_DIR: "/data/feeds"
      ELASTICSEARCH_HOST: "elasticsearch"
      ELASTICSEARCH_PORT: "9200"
    volumes:
      - mellis_data:/data:z
    # Firewall lists without TLS or a sign-in. Limit this port to the devices that
    # read them, or delete it if they all use https://<server>/feeds/.
    ports:
      - "9000:9000"
    depends_on:
      elasticsearch:
        condition: service_healthy

  docker-socket-proxy: # v2.5+: filtered Docker API for the API server; not published
    image: tecnativa/docker-socket-proxy:0.3.0
    restart: unless-stopped
    environment:
      CONTAINERS: "1"
      IMAGES: "1"
      INFO: "0"
      NETWORKS: "0"
      VOLUMES: "0"
      SERVICES: "0"
      TASKS: "0"
      NODES: "0"
      SWARM: "0"
      SECRETS: "0"
      CONFIGS: "0"
      PLUGINS: "0"
      SYSTEM: "0"
      EXEC: "0"
      BUILD: "0"
      COMMIT: "0"
      POST: "1"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro

  stingarapi:
    image: 4warned/stingar-api:latest
    env_file:
      - stingar.env
    environment:
      DOCKER_HOST: "tcp://docker-socket-proxy:2375" # v2.5+: replaces the docker.sock mount
    # v2.5+: starts as root only to take ownership of its writable paths, then
    # runs as the unprivileged "stingar" user.
    cap_drop:
      - ALL
    cap_add:
      - CHOWN
      - DAC_READ_SEARCH
      - SETUID
      - SETGID
    security_opt:
      - no-new-privileges:true
    volumes:
      - ./storage/db:/srv/db:z
      - ./stingar.env:/app/stingar.env:rw
      - ./docker-compose.yml:/app/docker-compose.yml:rw # mount docker-compose.yml to allow auto updates of images.
      - honeypot_templates:/opt/templates # new local volume for storing hp template files from HP Store
    depends_on:
      elasticsearch:
        condition: service_healthy
      docker-socket-proxy:
        condition: service_started

  stingarui:
    image: 4warned/stingar-ui:latest
    env_file:
      - ./stingar.env
    environment:
      - API_HOST=http://stingarapi:8000
    volumes:
      - bundle:/bundle
      - node_module_cache:/stingar-ui/node_modules
    depends_on:
      - stingarapi

  web:
    image: nginx:latest
    container_name: nginx
    ports:
      - 80:80
      - 443:443
    volumes:
      - ./certs:/etc/nginx/conf.d:z
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - credentials:/credentials
    restart: on-failure

  langstroth:
    image: 4warned/langstroth:latest
    env_file:
      - stingar.env
    depends_on:
      - stingarapi

volumes:
  bundle:
  node_module_cache:
  credentials:
  elastic_data:
  honeypot_templates: 
  fluentd_logs:
  mellis_data:
```

Fluentd port `24224` stays published because remote honeypots forward events to it. It is an unauthenticated intake, so restrict it to your honeypot sensor addresses with a host firewall or cloud security group.

From v2.5, Fluentd buffers events for Elasticsearch on disk in `/var/log/stingar/buffer/` and keeps events Elasticsearch rejects in `/var/log/stingar/es-rejected/`. The `fluentd_logs` volume keeps both across container recreates. If you bind-mount a host directory there instead (for example `./stingar-logs` for local file logging), it must be owned by uid/gid `999` (`sudo chown 999:999 ./stingar-logs`), or Fluentd will not start. See [Upgrading STINGAR](upgrade.md).
