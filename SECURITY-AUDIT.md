# Security review — 2026-12-10

This updates the existing security PR. These changes have not been merged into the default branch. OSV advisory ranges were matched locally against lockfiles; no dependency inventory was uploaded to npm. Counts are advisory matches per package path, including development dependencies, not unique CVEs. High/moderate/low findings remain.

## lab-mongoose-movies/starter-code

Critical matches: 1 → 0. Remaining counts: {"MODERATE": 1}.
Updates: mongoose.

- Resolved `mongodb` match: https://github.com/advisories/GHSA-qmhq-mh7j-xr7c

Application startup/HTTP/MongoDB check: PASS.

Runtime: Node >=20.19.0. Mongoose 9 uses the corrected MongoDB driver; removed connection options and callback/removal APIs have been migrated. Test against a development database before deployment.

Validation uses npm installs with --ignore-scripts --legacy-peer-deps --no-audit. Legacy web builds use Node.js 24 and NODE_OPTIONS=--openssl-legacy-provider. Private applications are tested without publishing inventory data. Browser E2E, signed native releases and real external email/API delivery are not certified.
