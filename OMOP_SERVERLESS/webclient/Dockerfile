# OHDSI web client: Atlas3 served at /atlas ("/" redirects to /atlas/).
#
# Build context is OMOP_SERVERLESS/ (see webclient/Dockerfile.dockerignore).

# ---- Build Atlas3 (Vue 3 / Vite) ----
FROM docker.io/library/node:20-alpine AS build
WORKDIR /app
COPY Atlas3/package*.json ./
RUN npm ci
COPY Atlas3/ ./
RUN npm run build

# ---- Final image: nginx serving the static bundle ----
FROM docker.io/nginxinc/nginx-unprivileged:stable-alpine

# URL the browser uses to reach WebAPI
ARG WEBAPI_URL="https://ohdsi-webapi-dev.nextgenbmi.umsystem.edu/WebAPI/"
ENV WEBAPI_URL=${WEBAPI_URL}

# Static bundle (built with a relative base, so it works under /atlas/)
COPY --from=build /app/dist /usr/share/nginx/html/atlas
COPY --chown=101 webclient/config-local.json /usr/share/nginx/html/atlas/config-local.json
# Rewrite in place (no sed -i: the nginx user owns the file but not the directory)
RUN f=/usr/share/nginx/html/atlas/config-local.json \
    && c="$(sed "s|__WEBAPI_URL__|${WEBAPI_URL%/}|" "$f")" \
    && printf '%s\n' "$c" > "$f"

COPY webclient/nginx.conf /etc/nginx/conf.d/default.conf

# Writable paths when the container runs with a read-only root filesystem
VOLUME [ "/var/cache/nginx/", "/var/run/", "/tmp" ]
