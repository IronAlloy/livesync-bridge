# syntax=docker/dockerfile:1.7
#
# WISE production image of this fork. Build context = the repository root:
#   docker build -f docker/wise/Dockerfile -t livesync-bridge:wise .
# The image contains EXACTLY the commit that is checked out (no `git clone`, no patch
# files): upstream + the PRs/fixes merged on the `wise` branch. See docker/wise/README.md.
# Published by CI (.github/workflows/wise-image.yml) on every push to the `wise` branch.
#
# Reproducibility: the Deno base image is pinned by CONTENT DIGEST (a tag can be
# re-pushed, a digest cannot) and dependencies by deno.lock (`--frozen`).
#
# Deno 2.9.7 matches upstream's Dockerfile: 2.6.9's watchFs delivered one watcher's
# remove events to every other watcher in the process (fixed in Deno 2.7.12), and the
# NFC path-identity storage peer is tested upstream on 2.9.x.
#
# The pin is written out literally on BOTH FROM lines (multi-arch index digest of
# denoland/deno:2.9.7, resolved by CI on 2026-11-30), not through ARGs, so Dependabot
# can read and bump it. tag@digest pulls the DIGEST, so tag and digest move together:
# the image workflow fails if they disagree or the two FROM lines differ, and prints
# the digest for a new tag.

# ----------------------------------------------------------------------------
# Stage 1 - resolve dependencies from the checked-out sources.
# ----------------------------------------------------------------------------
FROM denoland/deno:2.9.7@sha256:fa335acdf6b72106eda2cb6a8cb5f4187e7630e357467489db4b2e7352d5e432 AS builder
WORKDIR /app
# Pin the deno cache inside /app so stage 2's COPY carries JSR/npm metadata forward;
# otherwise the runtime image would fetch jsr.io at startup (fails without egress).
ENV DENO_DIR=/app/.deno_cache
COPY . /app
RUN deno install --allow-import --frozen \
    && deno cache main.ts
# /app/dat is a bind-mount target in production - ship it empty.
RUN find /app/dat -mindepth 1 -delete

# ----------------------------------------------------------------------------
# Stage 2 - runtime.
# ----------------------------------------------------------------------------
FROM denoland/deno:2.9.7@sha256:fa335acdf6b72106eda2cb6a8cb5f4187e7630e357467489db4b2e7352d5e432

LABEL org.opencontainers.image.source="https://github.com/IronAlloy/livesync-bridge" \
      org.opencontainers.image.description="Obsidian Self-hosted LiveSync bridge (CouchDB <-> filesystem), WISE build" \
      org.opencontainers.image.licenses="MIT"

ENV DENO_DIR=/app/.deno_cache \
    DENO_NO_UPDATE_CHECK=1
WORKDIR /app

# The base image's bundled "deno" user is uid 1993; we run as uid 1000 so host
# bind-mounts (the casefold vault volume) are owned by an ordinary user. Give it a real
# passwd/group entry, otherwise the process is an anonymous "I have no name!" uid.
RUN groupadd --gid 1000 bridge \
    && useradd --uid 1000 --gid 1000 --create-home --shell /bin/sh bridge

# CASE-INSENSITIVITY REQUIRED: the storage peer (scanOfflineChanges=true) resolves its
# baseDir under /app/data. That bind MUST be on a case-INSENSITIVE filesystem (ext4
# casefold / APFS): on case-sensitive storage a case-only rename resurrects the
# old-case directory and the offline scan duplicates it across CouchDB.
COPY --from=builder --chown=bridge:bridge /app /app

# Offline-scan memory: the storage peer records which files its startup scan already
# handled in Deno localStorage under $DENO_DIR/location_data. The directory must exist,
# owned by the bridge user, so a named volume mounted here is writable and the state
# survives container RECREATION (e.g. an image update).
RUN mkdir -p /app/.deno_cache/location_data \
    && chown bridge:bridge /app/.deno_cache/location_data

USER bridge:bridge

# The bridge exposes no HTTP port. It writes a heartbeat to $LSB_HEALTH_FILE (default
# /tmp/lsb-health.json) every 10 s: {ts, ok, restartWorthy, peers}. Healthy = file fresh
# (a wedged event loop stops updating it) AND every peer syncing AND not restart-worthy.
# (A bare `deno eval 'Deno.exit(0)'` only proves Deno can start and stays "healthy"
# through a crash loop.) Compose must not override this healthcheck.
HEALTHCHECK --interval=30s --timeout=10s --start-period=30s --retries=3 \
    CMD ["deno", "eval", "const f=Deno.env.get('LSB_HEALTH_FILE')??'/tmp/lsb-health.json';try{const h=JSON.parse(Deno.readTextFileSync(f));Deno.exit(h.ok&&!h.restartWorthy&&Date.now()-h.ts<60000?0:1)}catch{Deno.exit(1)}"]

CMD ["task", "run"]
