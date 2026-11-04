# syntax=docker/dockerfile:1
FROM linuxserver/firefox:latest

LABEL org.opencontainers.image.title="Firefox-Docker" \
      org.opencontainers.image.description="Firefox streamed over the web behind a custom login gateway" \
      org.opencontainers.image.licenses="MIT"

ENV PUID=1000 \
    PGID=1000 \
    TZ=Etc/UTC \
    TITLE="Firefox"

RUN apt-get update \
    && apt-get install -y --no-install-recommends nodejs \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /opt/gateway
COPY gateway/package*.json ./
RUN npm install --omit=dev --no-audit --no-fund && npm cache clean --force

COPY gateway/server.js gateway/login.html ./
COPY rootfs/ /
RUN chmod +x /custom-services.d/gateway

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=5s --start-period=60s --retries=3 \
    CMD curl -fsS "http://127.0.0.1:${PORT:-8080}/healthz" || exit 1
