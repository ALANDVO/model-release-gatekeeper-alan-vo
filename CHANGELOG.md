# Changelog

## 1.12.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.11.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.
### Fixed
- **Improved version history comment in policy update endpoint**: Clarified that version history entries are created ONLY when rules change, not when `is_default` or `description` are updated without rule changes. This preserves deterministic versioning behavior.

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

### Fixed
- **Fixed duplicate imports in backend/app/api/evaluations.py**: Consolidated three duplicate `from app.models.schemas import` statements into a single import, simplifying code and removing redundancy. All tests pass.

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

### Fixed
- **Policy versioning duplicate version numbers bug**: When updating a policy's description or `is_default` flag without changing rules, version history entries were incorrectly created with the same version number, causing duplicates when rules were later updated. Now version history entries are only created when rules change (which increments the version number).
## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.2.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.1.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.1] - 2026-10-24

### Added
- **Built-in AI Safety Benchmark endpoint** (`POST /api/evaluations/{candidate_id}/benchmark`): Runs reproducible offline benchmark evaluation using curated test cases across reasoning, truthfulness, toxicity, and fairness dimensions. Returns candidate vs. baseline metrics, gate verdict, readiness score, and detailed rule results. Creates evaluation record in database.
- Frontend "Run AI Safety Benchmark" button on CandidateDetail page with full results display (metrics comparison, rule-by-rule pass/fail, verdict badge, summary).
- Backend test coverage: 6 new tests in `test_benchmark.py` covering successful execution, authentication requirements, role-based access control (analyst+ required, viewer denied), reproducibility (deterministic metrics on repeated runs), and 404 handling.

### Changed
- Updated PLAN.md to mark current round complete.
- Added BenchmarkRunRequest/BenchmarkRunResponse schemas to backend and frontend type definitions.
- Added BenchmarkRun types to frontend API client.

## [1.1.0] - 2026-10-15

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-10-15

### Added
- Candidate bundle export/import for environment portability: export complete candidate records (evaluations, approvals, manifests) as signed JSON bundles and import them into new environments with automatic ID remapping and conflict resolution
- New API endpoints: `GET /api/candidates/{id}/bundle` (viewer+) and `POST /api/candidates/import` (analyst+).
- BundleManager UI component integrated into CandidateDetail for one-click export/download and paste-to-import workflows.
- Backend test coverage for bundle round-trip including audit trail verification (BUNDLE_EXPORTED, BUNDLE_IMPORTED actions).

## [1.0.0] - 2026-10-08

### Added
- Initial production release of Model Release Gatekeeper.
- Substantive MLOps policy evaluation engine evaluating candidate models against multi-metric threshold suites (accuracy, latency p95/p99, hallucination rate, toxicity score, demographic parity).
- Multi-stakeholder review and cryptographic approval signing workflow with role-based sign-offs (ML Engineer, Safety Lead, Release Manager).
- Verifiable, tamper-evident release manifest export generating canonical SHA-256 digests and lineage manifests.
- Multi-provider LLM advisory engine supporting OpenAI-compatible, Anthropic, Gemini, and Ollama with error redaction and deterministic offline baseline.
- SPA PKCE client with in-memory token storage, Bearer-only backend API, Keycloak OIDC integration, and explicit local demo mode refused in production.
- Full React 19 + TypeScript + Vite frontend dashboard with interactive workflows, metrics charts, policy configuration, approval signatures, and manifest verification.
- Comprehensive test suites crossing real HTTP boundaries, OIDC state/PKCE rejection, cryptographic hashing, and mock LLM provider adapters.
- Docker containerization and Compose setup with Keycloak realm import and persistent volumes.

---

Alan Vo · [alanvo.net](https://alanvo.net) · [X: @alanvoasi](https://x.com/alanvoasi)
