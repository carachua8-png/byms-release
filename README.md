# byms-release

Encrypted BeyondMS web-game assets. Complete active library: approximately 6.94 GB,
with 66,798 BMPK files no larger than 4 MiB and two encrypted catalog files.

Current asset build:
`93e900c4b65534674fcc6b29f468810d36d7e57c49a6ed458317067cabd88d78`.

Use the versioned `catalog.<build>.bmc` and retain the relative hashed filenames.
Publish every payload before its catalog. Pin delivery URLs to a complete commit
when serving a release. Keep older payloads while existing clients need them.
Decryption keys and private deployment settings are deliberately excluded.

The current game loader requires browser-readable HTTP 206 byte ranges,
`Content-Range`, and CORS. GitHub raw URLs must pass these checks before they can
replace the current asset origin; a repository upload alone does not switch live
delivery. GitHub Pages' 1 GB published-site limit does not fit this library.

Initial import is pushed in separate payload batches below GitHub's 2 GB per-push
limit, followed by the catalogs once all payloads are present.
