FROM docker.io/library/caddy:2.11.9-builder AS builder

ENV GOTOOLCHAIN=go1.26.12

RUN xcaddy build \
    --with github.com/caddy-dns/cloudflare \
    --with github.com/mholt/caddy-l4 \
    --with github.com/caddyserver/transform-encoder \
    --with github.com/hslatman/caddy-crowdsec-bouncer/http@v0.7.1 \
    --with github.com/hslatman/caddy-crowdsec-bouncer/appsec@v0.7.1 \
    --with github.com/hslatman/caddy-crowdsec-bouncer/layer4@v0.7.1 \
    --replace golang.org/x/net=golang.org/x/net@v0.64.0 \
    --replace github.com/klauspost/compress=github.com/klauspost/compress@v1.20.3 \
    --replace go.opentelemetry.io/otel=go.opentelemetry.io/otel@v1.47.0 \
    --replace go.opentelemetry.io/otel/sdk=go.opentelemetry.io/otel/sdk@v1.47.0 \
    --replace go.opentelemetry.io/otel/sdk/log=go.opentelemetry.io/otel/sdk/log@v1.47.0 \
    --replace go.opentelemetry.io/otel/trace=go.opentelemetry.io/otel/trace@v1.47.0

FROM docker.io/library/caddy:2.11.9

RUN apk update --no-cache && apk upgrade --no-cache

LABEL org.opencontainers.image.source=https://github.com/trly/container-images

COPY --from=builder /usr/bin/caddy /usr/bin/caddy

