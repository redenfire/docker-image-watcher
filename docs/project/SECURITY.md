# Security

## Docker Socket Access

Image Watch requires access to Docker Engine API. In container deployments that normally means:

```text
-v /var/run/docker.sock:/var/run/docker.sock
```

That access is effectively root-equivalent on Docker host because application can:

- inspect running containers
- pull arbitrary images
- stop/remove/recreate containers
- create new containers with host-mounted resources

Treat deployment as privileged and only run it in trusted environments.

## Network Exposure

By default service listens on all interfaces inside container. If only local host access is needed, bind published port to loopback:

```text
127.0.0.1:8099:8080
```

For multi-user environments, prefer reverse proxy with authentication in front of Image Watch.

## Login and Cross-Site Requests

Login is disabled unless both `AUTH_USER` and `AUTH_PASS` are set. With login disabled, anyone who can reach the port can update containers and prune images. Image Watch logs a warning at startup and shows a dismissible banner in the UI in that case.

All requests pass through Go's `http.CrossOriginProtection`: state-changing requests (POST etc.) that a browser marks as cross-site (`Sec-Fetch-Site`, or an `Origin` that doesn't match `Host`) are rejected with `403`. This stops another web page from triggering updates or prune through a visitor's browser, with or without login. Requests from the Image Watch UI itself and from non-browser clients (curl, scripts) are not affected, and reverse proxies work as long as the browser sees the UI and API on the same origin.

## Hardening Ideas

Where compatible with deployment model:

- restrict access to trusted hosts and internal networks
- run behind nginx, Caddy, or Traefik with auth
- use read-only root filesystem (Image Watch writes no files; auto-update state lives in Docker labels)
- drop unnecessary Linux capabilities at container runtime

Example approach:

- `--read-only`
- loopback-only bind or reverse-proxy exposure

## Registry Credentials

Pulls are executed through Docker Engine. Credentials can come from the daemon/host auth state, or from `DOCKER_REGISTRY_AUTH`, which Image Watch uses both for registry digest checks and for pulls.

`DOCKER_REGISTRY_AUTH` is stored in the container's environment in plain text and is visible to anyone who can run `docker inspect` on the host. Use read-only access tokens rather than account passwords, and rotate them if the host or its configuration may have been exposed.

## Operational Guidance

- avoid exposing service directly to public internet
- assume anyone with UI/API access can trigger container recreation
- review container set on host before enabling auto-update broadly
