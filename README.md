# byms-release

Encrypted BeyondMS web-game assets. Complete active library: approximately 6.94 GB,
with 66,798 BMPK files no larger than 4 MiB and two encrypted catalog files.

Current asset build:
`93e900c4b65534674fcc6b29f468810d36d7e57c49a6ed458317067cabd88d78`.

Use the versioned `catalog.<build>.bmc` and retain the relative hashed filenames.
Publish every payload before its catalog. Pin delivery URLs to a complete commit
when serving a release. Keep older payloads while existing clients need them.
Decryption keys and private deployment settings are deliberately excluded.

Gcore provides browser-readable HTTP 206 byte ranges, `Content-Range`, and CORS.
With API fallback configured, the loader can also verify whole content-addressed
parts up to 4 MiB before slicing them. A repository upload alone does not switch
live delivery. GitHub Pages' 1 GB published-site limit does not fit this library.

Initial import is pushed in separate payload batches below GitHub's 2 GB per-push
limit, followed by the catalogs once all payloads are present.

## Required steps for future releases

Player delivery uses Gcore at `https://beyondms-assets-tmsvq78y.gcorecdn.com/`,
which pulls files from `https://api.beyond-ms.com/web-assets/`. This repository
retains release copies. **Pushing files here alone does not update Gcore or select
the new game content for players.**

1. Back up the active catalog, delivery settings and previous release.
2. Build and verify the new encrypted files, retaining the 4 MiB transport limit.
3. Publish all new BMPK payloads to the API/backend asset origin as well as this
   repository. Verify their hashes; publish catalogs last. Keep older files.
4. Refresh CDN delivery: verify the new hash URLs and new versioned catalog through
   Gcore, then update backend, CDN and API-fallback catalog settings together.
5. If a reused mutable URL or a cached publication error needs refreshing, purge
   that exact URL in Gcore resource `1812541` after the origin is correct, then
   verify it again. New hashed files/versioned catalogs use new cache entries and
   normally need no purge. Do not overwrite hashed filenames or routinely purge
   the entire CDN.
6. Verify matching catalog/file bytes, byte ranges, browser CORS, a warm cache hit,
   API fallback and saved-file reuse before/after promotion. Record rollback steps.

Full operator checklist in the web-client repository:
`docs/asset-cdn-release-runbook.md`. Code-only web releases keep the current asset
build and do not require purging Gcore's game-asset cache.
