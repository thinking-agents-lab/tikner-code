# syntax=docker/dockerfile:1

# Runtime image for `tikner gateway`.
#
# This image does NOT build the binary. It expects a prebuilt native
# linux-x64 `tikner` executable in the build context — the public Tikner Code
# release binary, which includes the `gateway` subcommand. setup.sh places it
# at ./tikner (downloading it from the public release endpoint and verifying
# it against the release manifest if missing). Override TIKNER_BINARY to
# point at a different path.
#
# Build (with the binary at ./tikner; otherwise add --build-arg TIKNER_BINARY=<path>):
#   docker build --platform=linux/amd64 --provenance=false -t tikner-gateway .
#
# Run:
#   docker run --rm -p 8080:8080 \
#     -v "$PWD/gateway.yaml:/etc/tikner/gateway.yaml:ro" \
#     -e OIDC_CLIENT_SECRET -e GATEWAY_JWT_SECRET -e GATEWAY_POSTGRES_URL \
#     tikner-gateway

ARG TIKNER_BINARY=./tikner

# distroless/cc provides glibc + libstdc++ (required by the Bun-compiled
# native binary). The :nonroot tag runs as uid/gid 65532.
FROM gcr.io/distroless/cc-debian12:nonroot

ARG TIKNER_BINARY
COPY --chmod=0755 ${TIKNER_BINARY} /usr/local/bin/tikner

ENV TIKNER_CONFIG_DIR=/tmp/.tikner

EXPOSE 8080
USER nonroot

ENTRYPOINT ["/usr/local/bin/tikner", "gateway", "--config", "/etc/tikner/gateway.yaml"]