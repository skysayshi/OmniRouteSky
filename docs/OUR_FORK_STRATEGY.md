# OmniRouteSky Fork Strategy

Status: research / cold mirror / not production-trusted.

## Purpose

This fork exists to preserve, study, and selectively extract architecture patterns from OmniRoute without turning the upstream project into an immediate production dependency.

OmniRouteSky is not currently treated as our own product. It is a controlled research fork, a backup mirror, and a possible donor of routing, compression, quota, fallback, provider-registry, and agent-control-plane ideas.

## Current stance

- Keep `main` close to upstream.
- Do not use `main` for our research edits.
- Put our analysis and governance notes in research branches.
- Treat runtime deployment as untrusted until we complete a safe-core audit.
- Prefer extraction of patterns over adopting the full monolith.
- Do not expose OmniRouteSky publicly without explicit hardening.

## Branch policy

| Branch | Purpose |
| --- | --- |
| `main` | Upstream-aligned mirror. Keep clean. |
| `research/architecture-map` | Architecture notes, module maps, decisions, audit notes. |
| future lab branch | Optional hardened local-core experiments after the first architecture map is complete. |

## Candidate extraction areas

1. Combo routing and fallback strategies.
2. Auto-routing, LKGP, headroom, cost-aware, and task-aware routing.
3. RTK-style compression for terminal, logs, diffs, grep output, JSON, and tool-heavy agent sessions.
4. Quota, cooldown, circuit breaker, model lockout, and session affinity logic.
5. Provider registry, executors, translators, and OpenAI-compatible surface.
6. MCP scopes, audit trail, and agent-operable control plane.
7. Documentation accuracy discipline and anti-fabrication checks.

## High-risk zones

Do not import or enable these blindly:

- MITM / certificate / trust-store mutation logic.
- TLS fingerprint stealth and anti-detection layers.
- Browser-backed provider automation.
- OAuth token import flows.
- No-auth and free-tier providers where ToS is unclear.
- Plugin marketplace and remote install surfaces.
- Process-spawning routes.
- Public deployment defaults.
- Any route that can mutate local machine state.

## Safe-core target

A future safe-core experiment should aim for:

- loopback-only by default;
- `REQUIRE_API_KEY=true`;
- strong dashboard password;
- required `JWT_SECRET`, `API_KEY_SECRET`, and `STORAGE_ENCRYPTION_KEY`;
- no MITM;
- no browser-backed providers;
- no plugin marketplace;
- no process-spawning routes;
- only explicit allowlisted providers;
- scoped MCP access;
- audit logging enabled;
- reproducible build and test evidence.

## First audit backlog

1. Verify clean install and build reality.
2. Map the request path from `/v1/chat/completions` to executor dispatch.
3. Map combo routing and fallback internals.
4. Map compression pipeline and identify extractable RTK components.
5. Map security/auth defaults and hardening switches.
6. Build a provider risk matrix: safe API-key, local/self-hosted, OAuth-risk, ToS-risk, browser-risk, MITM-risk.
7. Decide whether to keep OmniRouteSky as reference only, maintain a hardened fork, or extract selected modules into a separate project.

## Operating rule

OmniRouteSky should remain useful even if we never ship it. The minimum win is architecture knowledge, reusable patterns, and a clear map of what not to import.

The fork is a lab bench, not a throne.
