# Agent Readiness Score — razorpay/react-native-razorpay

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-03_

## Score Summary

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /24 | 16.7% | Not Ready |
| Testing | 0 | /28 | 0.0% | Not Ready |
| CI/CD | 0 | /15 | 0.0% | Not Ready |
| **Aggregate** | **4** | **/67** | **6.0%** | **Not Ready** |

> Exceptions applied: `T4-E2E (N/A — no E2E runs in last 7 days; excluded from denominator)`

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 19 failures: no AGENTS.md, no .agents/, no repo-skill, no CLAUDE.md rules, no extracted knowledge |
| C2 | Codebase navigability | 4 | 4 | No qualifying subdirs with ≥15 files; small SDK codebase; CLAUDE.md present with architecture overview |
| C3 | Context freshness | 0 | 4 | No repo-skill docs with `sources`/`extracted_at` frontmatter |
| T1 (UT) | Unit test coverage | 0 | 3 | No Sonar project key found; no test scripts in package.json |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | No Sonar SLIT project |
| T1 (E2E) | E2E coverage | 0 | 5 | No Sonar E2E project |
| T2 | API & gRPC contract docs | 0 | 5 | React Native client SDK — no REST/gRPC API surface; no OpenAPI, Swagger, or buf.yaml |
| T3 | Devstack v2 readiness | 0 | 6 | No helmfile.yaml in repo; no entry in kube-manifests dev/; no devstack support |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | No data in Coralogix nonprod (service not on devstack) |
| T4 (E2E SR) | E2E test success rate | N/A | — | No E2E runs in last 7d; excluded from denominator |
| D1 | Agent skill coverage in CI | 0 | 4 | No .agents/skills/ dir; no skill references in CI |
| D2 | Deployment automation | 0 | 4 | Not found in spinacode (v3 or legacy); no pipeline automation |
| D3 | CI speed & build hygiene | 0 | 3 | No GitHub Actions workflows in .github/workflows/; only platform semgrep check runs detected |
| D4 | Take-it-live config | 0 | 1 | No take-it-live.yaml present |

## Summary

`react-native-razorpay` is a lightweight React Native wrapper SDK for Razorpay's native Android/iOS payment SDKs. Its strongest asset is a well-written `CLAUDE.md` that covers the three-layer bridge architecture, new TurboModule support, and platform-specific nuances — this single file earns full C2 navigability score.

The repo has no agent infrastructure (no AGENTS.md, no .agents/ skills, no repo-skill knowledge extraction), no test automation visible to SonarQube, no devstack deployment, and no GitHub Actions CI workflows of its own. As an SDK/library rather than a backend service, some signals like T2 (API contract docs) and T3/T4 (devstack) are structurally inapplicable, but they still contribute 0s to the score as no exceptions are registered.

The single highest-leverage fix is installing the agent-ready plugin (`agentfill`) to generate the `.agents/repo-skill/` knowledge base and AGENTS.md, which would immediately unlock C1 (currently 0/6) and C3 points — moving C from 4 to potentially 10+ and lifting the aggregate out of Not Ready.

---

*Cloned to `/tmp/agent-readiness-score-react-native-razorpay` — re-run after changes are pushed.*
