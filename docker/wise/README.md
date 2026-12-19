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

## What `wise` adds on top of upstream (as of 2026-11-30, upstream `1c25230`)

| Change | Why |
|---|---|
| upstream PR **#75** (nuggie) retry `put()`/`delete()` on transient network failures | A network blip no longer loses a change. |
| upstream PR **#65** (danieldebuhr), idle-timeout part only: abort stalled `_changes` feeds (`PeerCouchDB._fetchWithIdleTimeout`) | A silently dead TCP connection otherwise stalls the live feed forever while health still reports "watching". |

Superseded by upstream and dropped on 2026-11-30 (merge of upstream `1c25230`):

* PR #65's checkpoint logic: upstream now persists only Commonlib's acknowledged,
  contiguous `_changes` position (`advanceSince`), scoped per peer and remote.
* `ChunkFetch.ts` (fetch missing chunks directly): Commonlib >= 0.3 ships its own
  direct chunk source (`createDirectChunkFetchSource`) for `DirectFileManipulator`.

### Path identity (Unicode NFC)

Upstream PR #92 added `pathNormalizationVersion` (Commonlib 0.3.1). WISE runs with
`pathNormalizationVersion: 1` on **both** peers, matching the LiveSync plugin's
"File Identity = Unicode NFC path identity". The bridge does NOT adopt this from remote
tweaks: it must be set in `config.json`, and a mismatch against the database's declared
identity stops the peer instead of syncing with the wrong document IDs. See
`config.example.json` and upstream `readme.md` "Path identity compatibility".

Both PRs were read in full before merging (no network calls, `eval` or process
execution; pure retry/checkpoint logic). Not merged: #72, #74 (not needed), #45, #31
(conflict with the above).

## Image

* Built from `docker/wise/Dockerfile` with the repository root as context:
  `docker build -f docker/wise/Dockerfile -t livesync-bridge:wise .`
  (CI fails if the two `FROM` lines differ, or if their digest is not the one the tag
  points to.)
* The image is exactly the checked-out commit: no `git clone`, no patch files.
* Tags: `:wise` (floating, moved by every push to `wise`) and `:<commit sha>` (pin the
  SHA tag/digest in production). There is deliberately no `:latest`: this is a fork's
  build, so an untagged `docker pull` must not silently get it.
* **Pinned**: Deno base image (2.9.7) by content digest, written out on both `FROM` lines so
  Dependabot (`.github/dependabot.yml` on `main`) can bump it; dependencies by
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
2. Merge to `wise` => CI publishes `:wise` and `:<sha>`.
3. Production pulls by digest/SHA and swaps the container; rollback = previous SHA tag.

Publishing needs either a `GHCR_PAT` repository secret or the package granting this
repository Write access (GitHub -> Packages -> livesync-bridge -> Package settings ->
Manage Actions access).

The package is **private**: pulling needs `docker login ghcr.io` with a token that has
`read:packages`.

**Retiring a tag** (how `:latest` was removed): GHCR cannot delete a tag on its own, only a
whole package version, and that removes *every* tag on it, including SHA tags you may
want for rollback. So first push a tiny placeholder image to the tag you are retiring,
which moves the tag onto a version of its own. Then check that version carries only that
tag and delete it (Packages -> livesync-bridge -> versions, or
`gh api -X DELETE users/IronAlloy/packages/container/livesync-bridge/versions/<id>`,
which needs the `delete:packages` scope).

## Updating from upstream

```bash
git fetch upstream            # upstream = vrtmrz/livesync-bridge
git checkout main && git merge --ff-only upstream/main && git push origin main
git checkout wise && git merge main   # re-run: deno task check lint test
```

(Remote names vary per clone: in some clones `origin` is upstream and `fork` is this
repository. Check with `git remote -v`.)

Drop a PR from `wise` once upstream has merged it (the merge will report it as already
applied). Re-test the missing-chunk behaviour (document replicated before its chunks) and the
NFC path identity after every upstream library bump. Keep the Deno version on the `FROM`
lines of `docker/wise/Dockerfile` in step with upstream's `Dockerfile`.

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
