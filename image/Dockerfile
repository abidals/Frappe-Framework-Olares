# syntax=docker/dockerfile:1

ARG FRAPPE_VERSION=v16.63.1

# Build the architecture-independent Frappe JS/CSS assets natively on the
# build host. This avoids running the bundlers under QEMU when the target
# differs from the build platform.
FROM --platform=$BUILDPLATFORM frappe/build:${FRAPPE_VERSION} AS assets

ARG FRAPPE_VERSION

USER frappe
ENV PATH=/home/frappe/.nvm/current/bin:${PATH} \
  BENCH_DISABLE_UV=1

RUN bench init \
  --frappe-branch=${FRAPPE_VERSION} \
  --no-procfile \
  --no-backups \
  --skip-redis-config-generation \
  /home/frappe/frappe-bench

# Recreate the bench (including the Python environment) on the target
# platform so every wheel matches, reusing the prebuilt assets. On amd64
# CI runners this stage is native; only cross-builds pay the QEMU cost of
# pip, which mostly downloads prebuilt manylinux wheels.
FROM frappe/build:${FRAPPE_VERSION} AS runtime

ARG FRAPPE_VERSION

USER frappe
ENV PATH=/home/frappe/.nvm/current/bin:${PATH} \
  BENCH_DISABLE_UV=1

RUN bench init \
  --frappe-branch=${FRAPPE_VERSION} \
  --no-procfile \
  --no-backups \
  --skip-redis-config-generation \
  --skip-assets \
  /home/frappe/frappe-bench \
  && find apps -mindepth 1 -path "*/.git" | xargs rm -fr

# Graft the natively built assets over the skip-assets bench: the shared
# bundles under sites/assets, and the built dist inside the app's public
# directory (bench build writes there; --skip-assets leaves it empty).
COPY --from=assets --chown=frappe:0 /home/frappe/frappe-bench/sites/assets /home/frappe/frappe-bench/sites/assets
COPY --from=assets --chown=frappe:0 /home/frappe/frappe-bench/apps/frappe/frappe/public/dist /home/frappe/frappe-bench/apps/frappe/frappe/public/dist

# The stock template hardcodes the Origin header to the internal site name,
# which the realtime service rejects when the app is served from a public
# Olares hostname. Use the incoming forwarded scheme and Host instead.
USER root
RUN sed -i 's|proxy_set_header Origin .*|proxy_set_header Origin $proxy_x_forwarded_proto://$host;|' /templates/nginx/frappe.conf.template

COPY entrypoint.sh /usr/local/bin/entrypoint.sh
COPY start.sh /usr/local/bin/start.sh
RUN chmod 755 /usr/local/bin/entrypoint.sh /usr/local/bin/start.sh

USER frappe

# Keep the COPY destination group-writable and move assets to image-layer
# storage; the entrypoint links them back into the mounted sites volume.
RUN chmod g=u /home/frappe/frappe-bench \
  && cp -r /home/frappe/frappe-bench/sites/assets /home/frappe/frappe-bench/assets \
  && rm -rf /home/frappe/frappe-bench/sites/assets

# Default cwd for every bench CLI invocation (workers, scheduler).
WORKDIR /home/frappe/frappe-bench

VOLUME [ \
  "/home/frappe/frappe-bench/sites", \
  "/home/frappe/frappe-bench/logs" \
]

ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]

CMD ["start.sh"]
