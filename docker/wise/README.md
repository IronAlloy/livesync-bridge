# WISE build of livesync-bridge

This fork (`IronAlloy/livesync-bridge`) is the single source of the WISE platform's
`ghcr.io/ironalloy/livesync-bridge` image: code, Dockerfile, CI and notes live here.
Upstream is [`vrtmrz/livesync-bridge`](https://github.com/vrtmrz/livesync-bridge).

## Branches

| Branch | What it is |
|---|---|
| `main` | Mirror of upstream `main`. Never commit here; upstream PRs branch from it. |
| `fix/*`, `feat/*` | Clean, single-purpose branches based on upstream `main`, meant as upstream PRs (no WISE files). |
| **`wise`** | What we build and run: upstream + the PRs/fixes below + `docker/wise/` + `.github/workflows/wise-image.yml`. Pushing to it publishes the image. |

## What `wise` adds on top of upstream (as of 2026-12-01, upstream `1c25230`)

| Change | Why |
|---|---|
| upstream PR **#65** (danieldebuhr), **stalled-feed half only**: idle-timeout on `_changes` requests (`_fetchWithIdleTimeout`) | A silently dead TCP connection (suspend, VPN/route change) no longer stalls the live feed forever. Commonlib 0.3.1's watch reconnects on feed errors but has no idle detection. |
| upstream PR **#75** (nuggie) retry `put()`/`delete()` on transient network failures | A network blip no longer loses a storage -> CouchDB change. Upstream #91 retries only the CouchDB -> storage direction. |

Both PRs were read in full before merging (no network calls, `eval` or process
execution; pure retry/checkpoint logic). Not merged: #72, #45, #31 (conflict with the
above). Both PRs are still open upstream. On 2026-08-21 (Commonlib 0.1.17) the
maintainer called #65's stalled-feed part still relevant; on 2026-12-01 we re-checked
Commonlib 0.3.1: its `_changes` request (`openChanges`) has no idle detection.

The #75 give-up path returns `false` instead of throwing. With a CouchDB -> CouchDB
peer pair that hides the failure from upstream's throw-based delivery retry; the WISE
layout (one CouchDB peer, one storage peer) is not affected.

### Dropped when merging upstream `1c25230` (now covered upstream)

| Former WISE change | Replaced by |
|---|---|
| #65 checkpoint half (persist `since`, seed from `update_seq`) | Upstream #83/#91: Commonlib's watch acknowledges a contiguous position via `onCheckpoint` -> `PeerCouchDB.advanceSince()`, with checkpoint keys scoped per peer/remote. |
| `ChunkFetch.ts` (fetch missing chunks directly from CouchDB, issue #41) | Commonlib 0.3.1 wires `createDirectChunkFetchSource` into `DirectFileManipulator`, so the replicator fallback is never reached; a document that still fails to load is retried by the watch with backoff. Upstream's integration test `CouchDB retries delayed chunks across three peers without checkpointing past them` passes against real CouchDB without `ChunkFetch.ts` (2026-12-01). |

**First start after this merge re-reads the whole remote feed.** Upstream `readme.md`:
"Existing checkpoints without a remote identity are not reused, so the first
connection after upgrading reads remote changes from the beginning." The storage peer's
`put()` does not compare against the bytes on disk, so it rewrites every vault file
once with its current CouchDB content (mtime preserved). Expect a long first sync and
heavy logs. Not tested: whether a file edited locally while the bridge was down can be
overwritten by its CouchDB copy during this replay. Deploy with no local edits pending
to be safe.

**`useRemoteTweaks: true` and filename case.** If the remote vault advertises
`handleFilenameCaseSensitive: true`, the CouchDB peer adopts it, and upstream's group
check then refuses to connect while the storage peer stays `false`. Set the same value
on the storage peer if that happens.

## Image

* Built from `docker/wise/Dockerfile` with the repository root as context:
  `docker build -f docker/wise/Dockerfile -t livesync-bridge:wise .`
* The image is exactly the checked-out commit: no `git clone`, no patch files.
* Tags: `:latest` and `:<commit sha>` (pin the SHA tag/digest in production).
* **Pinned**: Deno base image by content digest (`ARG DENO_DIGEST`), dependencies by
  `deno.lock` (`--frozen`), source by the commit.
* Runs as uid 1000 (`bridge`). The vault bind mount **must be on a case-insensitive
  filesystem** (ext4 casefold / APFS): the storage peer runs with
  `scanOfflineChanges: true` and on case-sensitive storage a case-only rename duplicates
  directories across CouchDB. (WISE: `wise-docker-compose` `docs/CASEFOLD-VAULT.md`.)

### Health check

`HEALTHCHECK` reads the bridge's heartbeat (`/tmp/lsb-health.json`, every 10 s:
`{ts, ok, restartWorthy, peers}`): healthy = fresh (< 60 s) **and** every peer syncing
**and** not restart-worthy. Do not override `healthcheck:` in compose.

### Offline-scan state

The storage peer keeps its scan memory in Deno `localStorage` under
`/app/.deno_cache/location_data`. Mount a **named volume** there so it survives
container recreation (the directory is created owned by uid 1000).

## Releasing

1. Work on a branch; open a PR into `wise` (CI runs check, lint, unit and integration
   tests, and builds the image without publishing).
2. Merge to `wise` => CI publishes `:latest` and `:<sha>`.
3. Production pulls by digest/SHA and swaps the container; rollback = previous SHA tag.

Publishing needs either a `GHCR_PAT` repository secret or the package granting this
repository Write access (GitHub -> Packages -> livesync-bridge -> Package settings ->
Manage Actions access).

## Updating from upstream

```bash
git fetch upstream            # upstream = vrtmrz/livesync-bridge
git checkout main && git merge --ff-only upstream/main && git push origin main
git checkout wise && git merge main   # re-run: deno task check lint test
```

(Remote names vary per clone: in some clones `origin` is upstream and `fork` is this
repository. Check with `git remote -v`.)

Drop a PR from `wise` once upstream has merged it (the merge will report it as already
applied). Re-test the missing-chunk behaviour (document replicated before its chunks)
after every upstream library bump. Keep `DENO_VERSION` in `docker/wise/Dockerfile` in
step with upstream's `Dockerfile`.

On macOS (checked 2026-12-01, Deno 2.9.8), these unit tests fail identically on clean
upstream `1c25230`, so a local failure there says nothing about a WISE change. CI runs
on Linux.

* `PeerStorage.nfc.test.ts`: `checks collisions before cached repeats`, `spelling
  rename does not emit`, `startup rejects existing aliases with Chokidar`, `Legacy
  storage keeps exact spelling lookups`, `peer-relative folders which match the
  configured base directory name`; `startup rejects existing aliases with Deno`
  hangs (run the file with `--filter` to skip it).
* `PeerStorage.test.ts`: `Deno real watcher propagates recursive removal as file
  deletions`.
