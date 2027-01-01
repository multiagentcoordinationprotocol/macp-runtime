# Changelog

All notable changes to `macp-runtime` are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/); versions follow the shared
workspace version in the root `Cargo.toml`.

## [Unreleased]

## [0.14.2](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.14.1...macp-runtime-v0.14.2) - 2027-01-01

### Added

- MACP_* env-var registry and kb-facts manifest ([#317](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/317))

### Fixed

- *(deploy)* stop on failed Railway reads; keep the token out of argv ([#313](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/313))

### Other

- *(deps)* bump rust ([#329](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/329))
- *(deps)* bump the minor-and-patch group with 9 updates ([#324](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/324))
- pin macp-runtime 0.14.1 in conformance CI, self-host compose and docs ([#314](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/314))

## [0.14.1](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.14.0...macp-runtime-v0.14.1) - 2026-11-08

### Fixed

- *(server)* read evicted sessions from storage in WhatIfReplay and GetSession ([#311](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/311)).
  Since 0.10.0, `WhatIfReplay` and `GetSession` answered `SESSION_NOT_FOUND` for a
  finished session once it had been evicted from memory (older than
  `MACP_SESSION_RETENTION_SECS`), although its log was still on disk. Both RPCs now
  load an evicted session back from storage. No wire or proto change.
- *(deploy)* set the playground and token-issuer keys in the self-host compose ([#306](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/306))

### Other

- *(deploy)* pin auth-service 2.0.0 and playground 0.3.0 ([#310](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/310))
- *(deploy)* pin control-plane 0.8.0 and ui-console 0.3.0 ([#309](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/309))
- read secrets from Doppler ([#307](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/307))
- *(integration)* cover 0.14.0 Handoff readiness, FORBIDDEN annotations, 0.13.2 task reassignment code; bump stale 0.10.0 image pins ([#304](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/304))
- *(deploy)* Doppler as the source of truth for secrets and config ([#305](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/305))
- pin macp-conform GHCR image to 0.14.0 ([#303](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/303))

## [0.14.0](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.13.2...macp-runtime-v0.14.0) - 2026-11-07

### Fixed

- *(handoff)* [**breaking**] positive Commitment needs an accepted offer; annotations via Send are FORBIDDEN in every mode ([#300](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/300))

## [0.13.2](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.13.0...macp-runtime-v0.13.2) - 2026-11-07

### Fixed

- *(task)* INVALID_ENVELOPE for denied reassignment; vendor RFC-promotion conformance fixtures ([#299](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/299))

## [0.13.1](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.13.0...macp-runtime-v0.13.1) - 2026-11-07

### Fixed

- *(test)* build macp CLI in integration image ([#295](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/295))

### Other

- *(http)* vendored schema $id to multiagentcoordinationprotocol.io ([#297](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/297))
- *(auto-merge)* use macp-ci v1.1 and pass secrets to the reusable workflow ([#292](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/292))
- *(release-plz)* open release PRs only for feat/fix/perf commits; stop shipping .github in the crate ([#291](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/291))
- bump conformance-oracle SPEC_REV to spec b142b06 ([#288](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/288))

## [0.13.0](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.12.1...macp-runtime-v0.13.0) - 2026-11-01

### Other

- *(release-plz)* allow a manual dispatch on main ([#283](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/283))
- *(deps)* [**breaking**] upgrade opentelemetry 0.33, tower-http 0.7, rcgen 0.14 ([#273](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/273))
- *(release)* re-enable semver_check for macp-runtime and macp-cli ([#282](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/282))

## [0.12.1](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.12.0...macp-runtime-v0.12.1) - 2026-11-01

### Other

- *(contributing)* point org members at the macp-kb MCP server ([#280](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/280))
- *(deps)* bump the actions group across 1 directory with 7 updates ([#272](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/272))
- *(deploy)* 15s stop grace for the compose runtime ([#277](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/277))

## [0.12.0](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.11.0...macp-runtime-v0.12.0) - 2026-11-01

### Added

- *(http)* HTTP/JSON binding (RFC-MACP-0006 §4) — PR B ([#275](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/275))
- *(otel)* OpenTelemetry spans, semconv metrics and durable session anchor (R2) ([#268](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/268))

### Fixed

- *(stream)* [**breaking**] R4 PR A — spec re-pin, gRPC HISTORY_UNAVAILABLE on compacted resume, SIGTERM drain, shared server seams ([#269](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/269))

### Other

- *(deps)* bump rust ([#270](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/270))

## [0.11.0](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.10.1...macp-runtime-v0.11.0) - 2026-10-30

### Added

- *(receipts)* issue and serve decision receipts (RFC-MACP-0013 §13) ([#264](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/264))

### Fixed

- *(release)* skip release-plz semver baseline for macp-cli ([#265](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/265))

### Other

- *(deployment)* [**breaking**] upgrading to 0.11.0 for operators ([#266](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/266))

## [0.10.1](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.10.0...macp-runtime-v0.10.1) - 2026-10-26

### Fixed

- *(deploy)* pin control-plane 0.7.1 ([#260](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/260))
- *(docker)* hand a root-owned data dir to `macp`, never run as root ([#259](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/259))
- *(deploy)* pin control-plane 0.7.0 and ui-console 0.2.1 ([#257](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/257))
- *(cli)* `macp up` runs this release's runtime; name empty gRPC errors ([#255](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/255))

## [0.10.0](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.9.0...macp-runtime-v0.10.0) - 2026-10-26

### Added

- *(cli)* `macp replay` — what-if replay from a data dir, a log file or a runtime (W4.4) ([#250](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/250))
- *(cli)* `macp session tail` (W4.4) ([#249](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/249))
- *(server)* WhatIfReplay RPC (RFC-MACP-0012 §8.1) ([#248](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/248))
- *(cli)* `macp` command line — verify, up/down/status, conform (W4.4) ([#246](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/246))
- *(modes)* what-if replay of a recorded session under a candidate policy (W4.1) ([#245](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/245))
- *(deploy)* one-command self-host stack with a Verified acceptance test (W3.7) ([#243](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/243))
- *(conform)* count Server-profile hash vectors in-process and excuse clock skips ([#241](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/241))
- *(conform)* macp-conform conformance runner crate, CLI and CI (E2) ([#239](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/239))

### Fixed

- *(deps)* zstd-sys 2.1.2 for RUSTSEC-2026-0410 ([#254](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/254))
- *(release)* skip release-plz semver baseline for macp-runtime ([#252](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/252))
- *(deps)* bump webpki crates for RUSTSEC-2026-0381/0382/0383 ([#237](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/237))

### Other

- *(deploy)* pin macp-control-plane 0.6.1; health-check /readyz by status ([#244](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/244))
- *(parity)* re-vendor contract 1.4.1; bump SPEC_REV to 22976d8 ([#242](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/242))
- *(conformance)* vendor the W2.7 policy-pack fixtures; bump SPEC_REV ([#240](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/240))
- runnable first session, real image tags, SECURITY.md scope, CODEOWNERS ([#238](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/238))
- *(embedding)* PR-time semver gate, MIGRATING.md, stability and semantics-revision docs ([#236](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/236))
- *(spec)* pin SPEC_REV to 60262b8 (spec #196); parity contract 1.4.0 ([#232](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/232))

## [0.9.0](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.8.8...macp-runtime-v0.9.0) - 2026-10-17

### Added

- [**breaking**] Seam upstream 0.9.0 — library acceptance/step/replay, S1/S4/S5/S6/S7/S12/S13 ([#229](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/229))

### Fixed

- fix(policy)+feat(core): Seam upstream 0.8.9 slice — value-domain admission, schema_version, RFC-0013 verify ([#228](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/228))

### Other

- *(deps)* bump the actions group across 1 directory with 7 updates ([#214](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/214))

## [0.8.8](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.8.7...macp-runtime-v0.8.8) - 2026-10-04

### Other

- document the second resume force-expire trigger (semantics_rev 2) ([#222](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/222))
- bring living docs current for 0.7.3 → 0.8.7 ([#221](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/221))
- reconcile 5 remaining UNCONFIRMED assumptions entries ([#219](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/219))

## [0.8.7](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.8.6...macp-runtime-v0.8.7) - 2026-10-03

### Other

- *(parity)* re-vendor contract 1.3.0, wire up proposal_disposition ([#215](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/215)) ([#217](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/217))

## [0.8.6](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.8.5...macp-runtime-v0.8.6) - 2026-09-30

### Other

- *(parity)* re-vendor contract.json at 1.2.0, bump SPEC_REV to 18f2332 ([#210](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/210))

## [0.8.5](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.8.4...macp-runtime-v0.8.5) - 2026-09-29

### Fixed

- *(runtime)* correct SessionResumePayload.banked_ms to the normative quantity ([#208](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/208))

### Other

- reconcile session-lifecycle-entries-9-10 assumptions ([#209](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/209))
- *(runtime)* pin RFC-MACP-0006 §3.2 session-lifecycle ordinal/delivery invariant ([#206](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/206))

## [0.8.4](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.8.3...macp-runtime-v0.8.4) - 2026-09-28

### Fixed

- *(server)* correct stale x-macp-agent-id capabilities claim ([#198](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/198)); ci: widen clippy to --workspace ([#201](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/201)) ([#203](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/203))

### Other

- *(parity)* re-vendor contract.json 1.1.1, bump SPEC_REV to 2f7557c ([#200](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/200))

## [0.8.3](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.8.2...macp-runtime-v0.8.3) - 2026-09-25

### Fixed

- *(multi_round)* tie-break canonical-proto/JSON Contribute collision ([#192](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/192)) ([#196](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/196))

### Other

- record Phase 5 observation for docker-tag-trigger-184 (issue #184) ([#194](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/194))

## [0.8.2](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.8.1...macp-runtime-v0.8.2) - 2026-09-25

### Added

- *(ci)* wire release-plz to publish a versioned Docker image (#184 Phases 2-4) ([#191](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/191))
- *(ci)* add docker-compose for running the integration test suite ([#189](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/189))

### Fixed

- *(ci)* teach docker.yml to build a real release image (#184 Phase 1) ([#190](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/190))
- *(docs,server)* correct JWT algorithm docs and add opt-in gRPC reflection ([#188](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/188))

### Other

- reconcile docker-tag-trigger-184's 3 UNCONFIRMED assumptions ([#193](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/193))
- reconcile plans/backlog-closeout-2026-09.md's 39 ASSUMPTIONS entries ([#183](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/183))

## [0.8.1](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.8.0...macp-runtime-v0.8.1) - 2026-09-22

### Added

- feat/parity-contract-176 — proof-of-concept parity-contract consumer (issue #176) ([#179](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/179))

### Other

- use tempfile::TempDir for scratch dirs in policy/storage tests ([#177](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/177))

## [0.8.0](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.7.6...macp-runtime-v0.8.0) - 2026-09-20

### Added

- *(handoff)* [**breaking**] record the implicit accept at semantics_rev 2; mode-state records no longer exhaustively constructible ([#171](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/171))

### Fixed

- *(deps)* bump rustls to 0.23.45 to resolve RUSTSEC-2026-0285 ([#174](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/174))

### Other

- *(deps)* bump macp-proto to 0.1.10 ([#175](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/175))
- catch up spec pin ([#170](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/170)), harden drift watcher, pin quorum-floor equivalence ([#169](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/169))

## [0.7.6](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.7.5...macp-runtime-v0.7.6) - 2026-09-12

### Fixed

- *(policy)* align with spec #126 decline-guard waiver, and pin the conformance-oracle spec revision ([#168](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/168))
- *(policy)* align with spec #99 schema_version 3 and the #109-#113 follow-ups ([#165](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/165))

### Other

- *(server)* bound the WatchSessions initial sync ([#161](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/161))

## [0.7.5](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.7.4...macp-runtime-v0.7.5) - 2026-09-11

### Fixed

- *(policy)* close five fail-open defects in policy evaluation ([#159](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/159))

### Other

- *(deps)* bump criterion from 0.5.1 to 0.8.2 in the major-updates group across 1 directory ([#153](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/153))

## [0.7.4](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.7.3...macp-runtime-v0.7.4) - 2026-09-06

### Fixed

- *(dependabot)* remove versioning-strategy, invalid for cargo ([#151](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/151))
- *(ci)* stop dependabot shipping a Cargo.lock the manifest forbids ([#150](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/150))

### Other

- record the two-lockfile rule and the release-PR approval trap ([#157](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/157))
- guard integration_tests/Cargo.lock against its manifest ([#156](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/156))
- *(deps)* bump the actions group across 1 directory with 3 updates ([#154](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/154))
- *(release-plz)* sync integration_tests/Cargo.lock on the release PR ([#155](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/155))
- *(deps)* bump serde in the minor-and-patch group ([#152](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/152))

## [0.7.3](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.7.2...macp-runtime-v0.7.3) - 2026-09-01

### Other

- run the workspace's tests, not just the root package's ([#141](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/141))

## [0.7.2](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.7.1...macp-runtime-v0.7.2) - 2026-09-01

### Fixed

- *(server)* reject Progress envelopes with exactly one of session_id/mode empty ([#137](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/137))

### Other

- *(deps)* bump criterion in the major-updates group ([#129](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/129))
- *(deps)* bump tonic-health in the minor-and-patch group ([#128](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/128))
- *(deps)* bump the actions group with 3 updates ([#130](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/130))
- *(conformance)* vendor spec PR #89's fixtures, fix TaskUpdate harness gap ([#135](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/135))
- *(deps)* bump rust in the docker group ([#127](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/127))

## [0.7.1](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.7.0...macp-runtime-v0.7.1) - 2026-08-31

### Other

- *(changelog)* record the 0.7.0 release ([#122](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/122))

## [0.7.0](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.6.0...macp-runtime-v0.7.0) - 2026-08-31

### Added

- paginate ListSessions (page_size, opaque page_token, next_page_token) ([#116](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/116))
- implement RFC-MACP-0013 canonical commitment hash and tighten the §7.3.1 supersedes check ([#108](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/108))

### Fixed

- *(ci)* call publish.yml from release-plz instead of relying on the tag trigger ([#119](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/119))
- remove the stray .drive.lock committed in #117 ([#118](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/118))

### Other

- *(release)* bump the workspace to 0.7.0 ([#121](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/121))
- *(deps)* bump macp-proto to 0.1.9 ([#120](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/120))
- re-export macp-core, clear RUSTSEC advisories, audit the second lockfile ([#117](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/117))
- close the one-way gap in the conformance-oracle drift guard ([#115](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/115))
- *(deps)* bump the minor-and-patch group across 1 directory with 16 updates ([#113](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/113))
- *(deps)* bump the actions group across 1 directory with 11 updates ([#112](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/112))
- *(deps)* bump the major-updates group across 1 directory with 5 updates ([#110](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/110))
- release v0.6.1 ([#100](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/100))
- split release into release-plz (version+git) and publish.yml (crates.io) ([#99](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/99))

## [0.6.1](https://github.com/multiagentcoordinationprotocol/macp-runtime/compare/macp-runtime-v0.6.0...macp-runtime-v0.6.1) - 2026-07-11

### Other

- split release into release-plz (version+git) and publish.yml (crates.io) ([#99](https://github.com/multiagentcoordinationprotocol/macp-runtime/pull/99))

_Nothing yet._

## [0.6.0] — 2026-07-10

Maintenance release; realigns the runtime with the SDK version line (the
TypeScript SDK advanced to 0.6.0). No changes to the wire protocol, gRPC
surface, or mode semantics — a `Send`/`StreamSession` client built against
0.5.0 interoperates unchanged.

### Added
- Negative-outcome conformance fixtures for the proposal, task, handoff, and
  quorum modes (`task.failed`, `proposal.rejected`, `handoff.declined`,
  `quorum.rejected`), exercising the `TaskFail`, quorum `Reject`/`Abstain`, and
  `HandoffDecline` message types end-to-end.

### Changed
- Releases are now automated with release-plz; all seven crates are pinned to a
  single lockstep version via `version_group`, enforced by a CI guard.

### Fixed
- Green the new CI gates (otel build, rustdoc, coverage) and de-flake the test
  harness; corrected the release tooling's handling of the tracked `plans/`
  docs.

## [0.5.0] — 2026-07-05

### Security
- **Dev-mode auth is now opt-in**: with no authentication configured
  (`MACP_AUTH_TOKENS_*` / `MACP_AUTH_ISSUER` unset) the runtime refuses to
  start unless `MACP_ALLOW_INSECURE=1`. Previously it silently ran an
  any-bearer-token-is-admin fallback. The published Docker image no longer
  bakes in `MACP_ALLOW_INSECURE=1`; pass it explicitly for local development.
- **HS256 removed from the default JWT algorithm allowlist** (now
  RS256/ES256). Shared-secret deployments must opt in via
  `MACP_AUTH_JWT_ALGS=HS256`.
- `WatchSignals` now requires authentication.
- Handoff implicit-accept timeouts are measured against the runtime's
  acceptance clock on new sessions — a forged (post-dated) envelope timestamp
  can no longer finalize an offer the target never accepted. Existing session
  histories keep their original semantics on replay.
- JWKS fetches have connect/total timeouts, a stale-cache grace window
  (endpoint outages no longer disable all JWT auth at TTL expiry), and
  `kid`-based key selection.

### Fixed
- Passive-subscribe sequence contract (RFC-MACP-0006 §3.2): `after_sequence`
  is now the 1-based accepted-envelope ordinal, exclusive (`0` = from start).
  Previously it was compared inclusively against a raw log index that shifted
  with internal entries. Envelopes accepted during the subscribe window are
  no longer delivered twice; ordinals stay stable across log compaction and
  restart, and resuming below a compacted range returns `FAILED_PRECONDITION`
  instead of silently skipping history.
- `WatchSignals`/`WatchSessions` surface consumer lag as `RESOURCE_EXHAUSTED`
  instead of silently closing; `WatchSessions` no longer duplicates `Created`
  events for sessions present in the initial sync.
- RocksDB log appends are fsynced before acknowledgement (acked implies
  durable, matching the file backend); Redis `replace_log` is atomic; a
  corrupt log entry no longer fails a whole session load on RocksDB/Redis
  (skip + warn, matching the file backend); file snapshot writes fsync before
  rename.
- Quorum policy evaluation conforms to RFC-MACP-0012 §4.2: `threshold` is an
  approval-count bar (as the mode reads it), no longer reinterpreted as a
  participation quorum. Legitimate negative (decline) commitments are no
  longer denied by outcome-blind checks in Quorum/Task/Proposal policy rules.
- A commitment with empty `policy_version` matches the session's bound policy
  (clients that started with an empty policy_version no longer have to echo
  `policy.default`).
- Extension-mode hardening: `PromoteMode` can no longer re-key a mode into
  the reserved `macp.mode.*` namespace; descriptors must declare `Commitment`
  as a terminal type; an ext session started without `mode_version` binds the
  registered descriptor's version (commitments no longer match `""`
  vacuously).
- 36-character base64url session IDs containing `-` are accepted (previously
  mis-routed to UUID validation and rejected).
- Rate-limiter stale-sender cleanup is amortized (full sweep every 128
  requests) instead of scanning all senders on every request.
- Task mode accepts an external orchestrator: `SessionStart` no longer
  requires the initiator in `participants` (RFC-MACP-0009 authorizes
  `TaskRequest` by initiator role, not membership). The pool must still
  contain at least one eligible assignee other than the initiator. Handoff
  keeps requiring initiator membership — intrinsic to the delegated model
  (RFC-MACP-0010 §2), now documented at the check.

### Added
- The maximum-suspension cap is session-bound: `SessionStartPayload.max_suspend_ms`
  (macp-proto ≥ 0.1.5) binds a per-session cap at start; `0`/absent selects the
  runtime default (7 days). The **resolved** cap is recorded on the session and
  its SessionStart log entry, and replay uses the recorded value — never live
  configuration (RFC-MACP-0001 §7.5, RFC-MACP-0003 §2). Legacy histories carry
  no recorded cap and keep default-cap semantics. Negative values are rejected
  at SessionStart.

### Changed
- `ext.multi_round.v1` `Contribute` payloads use the canonical protobuf
  encoding (`macp.modes.multi_round.v1.ContributePayload`) — the last
  advertised mode off the canonical wire format. Legacy JSON
  (`{"value":"..."}`) payloads remain accepted (tried first, permanently, so
  pre-proto histories replay byte-identically). Requires `macp-proto` ≥ 0.1.4.
- `PolicyEvaluator` is now a single-method trait:
  `evaluate_commitment(&CommitmentContext)`. The per-mode methods remain as
  deprecated shims for one release. All five standard modes pass
  `outcome_positive` (previously only Decision did).
- `Session` and other public core types are `#[non_exhaustive]`; construct
  sessions via `Session::builder`.
- CI: main jobs run on stable (1.89 retained as the MSRV check); the
  feature-gated RocksDB/Redis backends are built, linted, and tested (Redis
  against a live service container); the tier-1 gRPC integration suite gates
  pull requests; `cargo audit` is advisory rather than a required gate.

## [0.4.0] — baseline

Workspace split (7 crates), suspend/resume + cancelled lifecycle, policy
registry with schema v2 negative-outcome support, passive subscribe, JWT
bearer auth, RocksDB/Redis backends, checkpoint/compaction replay.
