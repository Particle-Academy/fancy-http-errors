# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

**Pre-1.0, breaking changes land in MINOR releases.** The version number is not
promising otherwise until 1.0.

## [Unreleased]

### Changed

- Tests: the fancy-conformance pin moved from 0.70.0 to 0.71.0 (dev-only). No runtime change; nothing to do.
- Tests: the fancy-conformance pin moved from 0.65.0 to 0.70.0 (dev-only). No runtime change; nothing to do.

## [0.3.0] - 2026-12-24

### Added

- **A route's own 413 message is shown.** A Fancy guard from 0.3.0 can send its own
  words for `body_too_large` (`bodyTooLargeMessage`), and marks them with
  `customMessage: true` in the envelope. `sentence` is then that message, as plain
  text, cleaned and cut at this client's `maxMessageLength`.
  - Only `body_too_large` reads the field, only the boolean `true` counts, and a
    5xx still never shows server text.
  - **Nothing to do.** Without the field the sentence is rebuilt from `limit`, as
    before. If you override `body_too_large` in `messages`, your override still
    wins; the function form receives the route's message as `sentence`.

### Changed

- `envelope.schema.json` is fancy-conformance 0.65.0's copy, which allows
  `customMessage: true`. If you validate responses with the schema, take this copy
  before a server sets its own message: the older one refuses members it does not
  know.
- Tests: conformance pin 0.65.0 (91 rows).
- **Docs:** the README and `AGENTS.md` say this package is on the Fancy MCP
  catalog server, which it is. Nothing to do.

## [0.2.0] - 2026-11-24

### Changed

- `envelope.schema.json` is fancy-conformance 0.64.0's copy: `message` (top
  level and in `errors` items) may now be up to 4,000 characters, was 300,
  because a Fancy guard can now send that much when its app raises
  `maxMessageLength` (CC-fancy-0063). If you validate responses with the
  schema, a long message that the old copy refused now passes; a 300-character
  message passes under both.
- **No behaviour change here: `maxMessageLength` still defaults to 300.** To read
  a longer server message whole, raise it: `normalise(input, { maxMessageLength:
  4000 })`. Documented in the README and AGENTS.md, and pinned by a test.
- Conformance fixtures 0.64.0: the pin moves to fancy-conformance 0.64.0 (was
  0.62.0), in the CI checkout ref and `PINNED_SUITE_VERSION`. The
  `http/error-envelope` table is unchanged (82 rows). Test-only.

- CI: re-pin org third-party allowlist to 2614224
- Conformance fixtures 0.62.0: the `http/error-envelope` rows are now pinned at fancy-conformance 0.62.0 (was 0.48.0), in the CI checkout ref and `PINNED_SUITE_VERSION`. Test-only; no runtime change, nothing to do.

### Fixed

- AGENTS.md no longer says the package is not published to npm yet: 0.1.0 has
  been live there since 2026-11-18.

## [0.1.0] - 2026-11-18

First release (CC-fancy-0031).

### Added

- **`normalise()`, `normaliseResponse()` and `normaliseFailure()`.** Each turns an
  error response, or no response at all, into
  `{status, code, sentence, fields, retryAfter, requestId}`.
  - It reads the Fancy error envelope, FastAPI's `detail` sentence and 422 list,
    Laravel's validation map and `message`, and an HTML or empty body.
  - **A 5xx never shows server text**, and its `fields` are empty.
  - The body is read to a 64 KiB cap and the stream is then cancelled.
- **`messages` option**, to override any code's sentence with a string or a
  function. This is the seam for translation.
- **Every limit is an option:** `maxBodyBytes`, `maxDepth`, `maxMessageLength`
  and `requestIdHeader`.
- **The shared sentence helpers:** `formatBytes`, `formatDuration`, `sanitise`,
  `formatCount`, `statusDefaults` and `workbookSentence`.
- **`envelope.schema.json`**, exported: a byte copy of the contract's schema.
- **Conformance:** passes all 82 rows of fancy-conformance `http/error-envelope`
  (0.48.0).
- Zero runtime dependencies. Test and build tooling (`vitest`, `tsup`,
  `typescript`, `@types/node`) is the estate's standard set.

### Changed

- **CI: the lab-certificate gate verifies against the lab's rotated key list.**
  The lab's first signing key is retired: certificates it already issued still
  verify, and nothing new it signs ever can. Consumers do nothing.

- **Docs:** `AGENTS.md` is now the guide to using this package (install, how to find it on the Fancy MCP catalog server once it is listed, API essentials, traps), and it ships in the package. The contributor notes it held moved to `CONTRIBUTING.md`, and `CLAUDE.md` is now a symlink to it. The README points to the MCP server and to `AGENTS.md`. No code changed; nothing to do.
