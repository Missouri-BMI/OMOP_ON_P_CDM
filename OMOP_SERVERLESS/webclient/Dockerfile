# Combined OHDSI web client: legacy Atlas at /atlas and Atlas3 at /atlas3 ("/" redirects to /atlas3/).
# Both talk to the same WebAPI 3 instance.
#
# Build context is OMOP_SERVERLESS/ (see webclient/Dockerfile.dockerignore).
# The legacy Atlas image is built first from Atlas/Dockerfile and used as the base here;
# `make atlas` does both steps.

ARG ATLAS_IMAGE=ohdsi-atlas-legacy:build

# ---- Atlas3 (Vue 3 / Vite) ----
FROM docker.io/library/node:20-alpine AS atlas3
WORKDIR /app
COPY Atlas3/package*.json ./
RUN npm ci
COPY Atlas3/ ./
RUN npm run build

# ---- Final image: legacy Atlas (nginx) + Atlas3 static bundle ----
FROM ${ATLAS_IMAGE}

# URL the browser uses to reach WebAPI (same value for both clients)
ARG WEBAPI_URL="https://ohdsi-webapi-dev.nextgenbmi.umsystem.edu/WebAPI/"
ENV WEBAPI_URL=${WEBAPI_URL}

# Legacy Atlas: re-render config-local.js so it picks up WEBAPI_URL from this build
COPY --chown=101 Atlas/docker/config-local.js /usr/share/nginx/html/atlas/js/config-local.js
COPY --chown=101 Atlas/docker/30-atlas-env-subst.sh /tmp/30-atlas-env-subst.sh
RUN /tmp/30-atlas-env-subst.sh && rm /tmp/30-atlas-env-subst.sh

# Atlas3: static bundle (built with a relative base, so it works under /atlas3/)
COPY --from=atlas3 /app/dist /usr/share/nginx/html/atlas3
COPY --chown=101 webclient/atlas3-config-local.json /usr/share/nginx/html/atlas3/config-local.json
# Rewrite in place (no sed -i: the nginx user owns the file but not the directory)
RUN f=/usr/share/nginx/html/atlas3/config-local.json \
    && c="$(sed "s|__WEBAPI_URL__|${WEBAPI_URL%/}|" "$f")" \
    && printf '%s\n' "$c" > "$f"

COPY webclient/nginx.conf /etc/nginx/conf.d/default.conf
