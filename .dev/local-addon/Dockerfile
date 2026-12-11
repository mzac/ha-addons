# Test build of the exporter straight from a git branch (Home Assistant builds this on the device).
# No `image:` in config.yaml, so the Supervisor builds this Dockerfile; it adds the io.hass labels.
ARG BUILD_FROM=python:3.13-slim
FROM ${BUILD_FROM}
ARG BRANCH=ha-addon
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
RUN apt-get update && apt-get install -y --no-install-recommends git ca-certificates \
 && pip install --no-cache-dir "git+https://github.com/mzac/rdkb-modem-exporter@${BRANCH}" \
 && apt-get purge -y git && apt-get autoremove -y && rm -rf /var/lib/apt/lists/*
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 CMD ["rdkb-modem-exporter", "healthcheck"]
# like the release image: starts as root (/data belongs to root), then drops to uid 10001
ENTRYPOINT ["rdkb-modem-exporter"]
CMD ["serve"]
