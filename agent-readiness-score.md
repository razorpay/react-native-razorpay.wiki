# Agent Readiness Score — razorpay/react-native-razorpay

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-04_

## Summary Table

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /14 | 28.6% | Not Ready |
| Testing | 0 | /28 | 0.0% | Not Ready |
| CI/CD | 0 | /12 | 0.0% | Not Ready |
| **Aggregate** | **4** | **/54** | **7.4%** | **Not Ready** |

> Exceptions applied: `T4-E2E (N/A — no E2E workflow runs in last 7 days; excluded from denominator)`

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 19 failures — CLAUDE.md present (naming convention passes), but no AGENTS.md, no .agents/, no .claude/, no repo-skill |
| C2 | Codebase navigability | 4 | 4 | No qualifying subdirs with ≥15 source files — SDK is small and flat |
| C3 | Context freshness | 0 | 4 | No repo-skill docs with source/extracted_at frontmatter |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: 0% — no SonarQube project found |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% — not onboarded to MCC (SDK, no service endpoints) |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% — not onboarded to MCC |
| T2 | API & gRPC contract docs | 0 | 5 | No OpenAPI/gRPC contracts — JS SDK surface; no machine-readable contract spec |
| T3 | Devstack v2 readiness | 0 | 6 | No dev/react-native-razorpay/ in kube-manifests; no helmfile — mobile SDK, not a deployable service |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: no data — not on devstack |
| T4 (E2E SR) | E2E test success rate | N/A | — | No E2E workflow runs in last 7d — excluded from denominator |
| D1 | Agent skill coverage in CI | 0 | 4 | No .agents/skills/ directory; no CI workflows in .github/workflows/ |
| D2 | Deployment automation | 0 | 4 | Not found in spinacode — SDK published to npm, not deployed as a service |
| D3 | CI speed & build hygiene | 0 | 3 | No repo-owned CI workflows; only platform-level semgrep scans observed across last 5 merged PRs |
| D4 | Take-it-live config | 0 | 1 | No take-it-live.yaml found |

## Summary

react-native-razorpay is a React Native bridge SDK (currently v3.0.0) that wraps Razorpay's native iOS and Android payment SDKs, published to npm rather than deployed as a service. The context pillar scores partially thanks to an existing `CLAUDE.md` that documents the three-layer bridge architecture (JS → Native Bridge → Native SDK) and event flow — a meaningful head start. The Testing and CI/CD pillars are zero because the repo has no CI workflow definitions, no SonarQube project, and no devstack presence, as is typical for an SDK, but without these there is no automated safety net for agent-driven changes. The highest-leverage fix is adding a CI workflow with automated tests (even basic Jest unit tests for the JS layer and lint gates) — this would lift D3 and enable test coverage tracking. Following that, expanding the existing `CLAUDE.md` with build/release instructions and converting it into a full agent-ready setup (`.agents/skills/`, AGENTS.md) would give agents the context they need to safely make cross-platform changes in this iOS/Android bridge.

---

*Cloned to `/tmp/agent-readiness-score-react-native-razorpay` — re-run after changes are pushed.*
