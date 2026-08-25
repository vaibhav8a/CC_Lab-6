# Jenkins → Docker → nginx load-balancing lab

A Jenkins pipeline that builds a small C++ service, runs two containers of it,
and puts an nginx reverse proxy in front to balance between them.

## What the service does

`backend/app.cpp` is a minimal TCP server: it reads the container's hostname
and returns it on each connection, listening on port 8080. Returning the
hostname is the whole trick — it makes the load balancing *visible*, because
repeated requests come back with different container names.

## The pipeline

`Jenkinsfile` runs four stages:

1. **Build Backend Image** — `docker build` the C++ service.
2. **Deploy Backend Containers** — start `backend1` and `backend2` on a shared
   `app-network` bridge.
3. **Deploy NGINX Load Balancer** — start `nginx-lb` in front of them.
4. Teardown of prior containers happens inline (`docker rm -f … || true`) so
   the pipeline is re-runnable without manual cleanup.

`nginx/default.conf` declares the upstream pool:

```nginx
upstream backend_servers {
    server backend1:8080;
    server backend2:8080;
}
```

`Dockerfile.jenkins` builds a Jenkins image with a Docker client available, so
the pipeline can drive the host's Docker daemon.

## Seeing it work

With the pipeline green, repeated requests through the proxy should alternate
between the two container hostnames:

```bash
for i in $(seq 1 6); do curl -s http://localhost; done
```

Two distinct hostnames in the output means nginx is balancing across both
backends; one repeated hostname means only a single backend is reachable.
