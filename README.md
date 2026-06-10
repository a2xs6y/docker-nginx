# Nginx with Docker Compose

A small, reusable Docker Compose setup for running the official Nginx Alpine
image as a static web server, reverse proxy, or TLS termination point.

The default setup:

- starts without locally generated files;
- binds HTTP to `127.0.0.1:8080`;
- writes access and error logs to Docker-managed host storage;
- rotates container logs;
- validates the active Nginx configuration with a container health check;
- mounts configuration and web content read-only;
- creates a named network that backend Compose projects can join.

## Requirements

- Docker Engine with the Compose plugin
- OpenSSL only when generating a local TLS certificate

## Quick start

```bash
cp .env.example .env
docker compose config --quiet
docker compose up -d
curl http://127.0.0.1:8080/healthz
```

Open <http://127.0.0.1:8080> to see the example site.

The container health check runs `nginx -t -q` without depending on `curl` or
`wget` inside the image. The `/healthz` endpoint is available separately for
external HTTP monitoring.

Stop and remove the container:

```bash
docker compose down
```

## Configuration

Edit `.env` to change published ports, the bind address, image tag, shared
network name, temporary cache size, or log rotation limits.

| Variable | Default | Purpose |
| --- | --- | --- |
| `NGINX_IMAGE` | `nginx:1.30.2-alpine3.23` | Official Nginx image |
| `NGINX_BIND_ADDRESS` | `127.0.0.1` | Host address used for published ports |
| `NGINX_HTTP_PORT` | `8080` | Host HTTP port |
| `NGINX_HTTPS_PORT` | `8443` | Host HTTPS port used by the TLS override |
| `NGINX_NETWORK` | `nginx-proxy` | Docker network shared with backend services |
| `NGINX_CACHE_TMPFS_SIZE` | `64m` | Maximum RAM-backed space for Nginx temporary files |
| `NGINX_LOG_MAX_SIZE` | `10m` | Maximum size of one Docker log file |
| `NGINX_LOG_MAX_FILE` | `3` | Number of rotated Docker log files |

Use `0.0.0.0` as `NGINX_BIND_ADDRESS` only when the service must be reachable
from other machines. Publishing a port can bypass some host firewall rules;
verify the Docker and firewall configuration before exposing it publicly.

The read-only container uses limited RAM-backed filesystems: `1m` for
`/var/run` and `NGINX_CACHE_TMPFS_SIZE` for `/var/cache/nginx`. Increase the
cache limit when proxying large request bodies or responses. If the limit is
exhausted, affected requests can fail instead of consuming unbounded host RAM.

## Logs

Nginx writes access logs to `stdout` and errors to `stderr`. Docker's `local`
logging driver stores them on the host and rotates them according to the
limits in `.env`.

```bash
docker compose logs -f nginx
docker compose logs --since 10m nginx
```

Do not read or modify Docker's internal log files directly. Use `docker logs`,
`docker compose logs`, or configure a centralized logging driver on the host.

## Validate and reload

Validate configuration before starting or reloading Nginx:

```bash
docker compose run --rm --no-deps nginx nginx -t
docker compose exec nginx nginx -t
```

Reload a running container only after validation succeeds:

```bash
docker compose exec nginx nginx -s reload
```

## Add a virtual host

Add a `*.conf` file to `config/conf.d/`. A generic reverse proxy example is
available at `examples/reverse-proxy.conf`:

```bash
cp examples/reverse-proxy.conf config/conf.d/app.conf
```

Change `server_name`, `proxy_pass`, and timeouts for the application. Then run
`nginx -t` as shown above.

### Connect a backend Compose project

This project creates the named network from `NGINX_NETWORK`. Declare the same
network as external in the backend project's Compose file:

```yaml
services:
  app:
    image: your-application:latest
    networks:
      - nginx-proxy

networks:
  nginx-proxy:
    external: true
    name: nginx-proxy
```

Nginx can then use the Compose service name and container port, for example
`proxy_pass http://app:8080`. Do not publish a backend port unless it also
needs to be accessed directly from the host.

## TLS

TLS is optional so the default HTTP setup starts without certificates. Place
the following files in `certs/`:

```text
certs/fullchain.pem
certs/privkey.pem
```

For local testing, generate a short-lived self-signed certificate:

```bash
openssl req -x509 -nodes -newkey rsa:2048 -days 30 \
  -keyout certs/privkey.pem \
  -out certs/fullchain.pem \
  -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
chmod 600 certs/privkey.pem
```

Validate and start with the TLS override:

```bash
docker compose -f docker-compose.yml -f docker-compose.tls.yml \
  run --rm --no-deps nginx nginx -t
docker compose -f docker-compose.yml -f docker-compose.tls.yml up -d
curl -k https://127.0.0.1:8443/healthz
```

The example deliberately does not enable HSTS. Add HSTS only for a real
hostname after valid certificates and permanent HTTPS redirects are in place.

## Repository layout

```text
.
|-- .env.example
|-- .github/workflows/validate.yml
|-- certs/                       # ignored local certificates
|-- config/
|   |-- nginx.conf
|   `-- conf.d/                  # active virtual hosts
|-- docker-compose.yml           # default HTTP setup
|-- docker-compose.tls.yml       # optional TLS override
|-- examples/
|   |-- proxmox.conf
|   |-- reverse-proxy.conf
|   `-- tls/
|       `-- default.conf
`-- www/                         # static content
```

## Updating Nginx

Use a specific image tag in `.env` for reproducible deployments. To update:

```bash
docker compose pull nginx
docker compose up -d
```

Review the official image release notes and test the configuration before
changing the pinned tag.

## Security notes

- Keep private keys outside Git; `certs/*` is ignored by default.
- Mount configuration, certificates, and static content read-only.
- Do not mount the Docker socket into Nginx.
- Expose only required ports and prefer a firewall in addition to bind rules.
- Put secrets in Docker secrets or another secret store, not in Nginx config.
- Set upstream TLS verification explicitly when proxying to HTTPS backends.

## License

[MIT](LICENSE)

## References

- [Official Nginx image](https://hub.docker.com/_/nginx)
- [Nginx documentation](https://nginx.org/en/docs/)
- [Docker logging drivers](https://docs.docker.com/engine/logging/configure/)
- [Docker Compose networking](https://docs.docker.com/compose/how-tos/networking/)
