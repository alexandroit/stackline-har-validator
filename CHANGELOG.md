# Changelog

## 1.0.7 - 2026-12-18

- Development and build dependencies moved to fixed releases: `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `glob` 14.0.9 (CVE-2026-137196), `minimatch` 11.0.18 (CVE-2026-140006, CVE-2026-140008).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 7).

## 1.0.6 - 2026-11-04

- Correct the current package version and installation examples in the published README.
- Reject stale README version claims in the packed artifact before npm publication.

## 1.0.5 - 2026-11-04

- Update development dependency overrides for current security fixes.
- Use patched Node.js tooling and validate release metadata against the package manifest.

## [1.0.2] - 2026-09-28

- Harden the vendored uri-js legacy empty-port fallback with a linear scan and regenerate all browser/runtime bundles.
- Organize package documentation, preserve API and migration examples, and add Stackline community links.
- Improve package discovery keywords with precise domain terms and `stackline`.
- Pin GitHub Actions release tooling and require an explicit missing-version response before publication.


## 1.0.1 - 2026-08-30

- Remove every external production dependency while preserving the complete
  `har-validator@5.1.5` contract.
- Bundle the actively maintained Ajv 6.15 compatibility runtime and vendor the
  exact 18-file HAR 1.2 schema set with complete MIT, ISC, and BSD notices.
- Remove the deprecated upstream package from the development install and keep
  its independently captured 144-case golden compatibility corpus.
- Require warning-free packed installs, a valid empty production tree, zero
  audit findings, schema fingerprints, Node 6-24, browser, ESM, TypeScript,
  differential, license, CI, and CodeQL gates.

## 1.0.0 - 2026-08-28

- Continue the complete `har-validator@5.1.5` Promise and deep callback API.
- Pin the patched Ajv 6 line and exact HAR 1.2 schema artifact.
- Isolate `HARError` from the shared `Error.prototype`.
- Add ESM, browser bundles, TypeScript 3.9 declarations, export maps, modern
  tests, immutable artifacts, SBOM, CI, and CodeQL.
