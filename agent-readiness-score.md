# Agent Readiness Score — razorpay/react-native-razorpay

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-06_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /14 | 28.6% | Not Ready |
| Testing | 0 | /30 | 0.0% | Not Ready |
| CI/CD | 0 | /14 | 0.0% | Not Ready |
| **Aggregate** | **4** | **/58** | **6.9%** | **Not Ready** |

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 19 failures (>12 threshold): .agents/ absent, .claude/ absent, AGENTS.md absent; CLAUDE.md present but no agent-ready plugin installed |
| C2 | Codebase navigability | 4 | 4 | 100% — no qualifying subdirs (android: 5 Java files, ios: 4 native files, src: 4 JS/TS files — all < 15) |
| C3 | Context freshness | 0 | 4 | Freshness Score: 0/4 — no repo-skill docs with sources/extracted_at frontmatter |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: 0% — no SonarQube project key found |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% — no MCC logs in Coralogix (not onboarded) |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% — no MCC logs in Coralogix (not onboarded) |
| T2 | API & gRPC contract docs | 0 | 5 | React Native mobile SDK library; no REST API, gRPC, swagger, or openapi |
| T3 | Devstack v2 readiness | 0 | 5 | No dev/react-native-razorpay/ in kube-manifests; no helmfile.yaml — mobile SDK, devstack N/A |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: 0% — no kube deployment data in coralogix-nonprod (7d) |
| T4 (E2E SR) | E2E test success rate | 0 | 3 | E2E SR: 0% — no argo_workflows_e2e_status_total data (7d) |
| D1 | Agent skill coverage in CI | 0 | 4 | No .agents/skills/; no GitHub Actions workflows in repo |
| D2 | Deployment automation | 0 | 4 | spinacode: not found — mobile SDK library, not a deployable service |
| D3 | CI speed & build hygiene | 0 | 3 | p50: N/A — no repo-owned CI workflows; only platform-level semgrep scan observed in last 5 PRs |
| D4 | Take-it-live config | 0 | 1 | absent — no take-it-live.yaml found |
| D5 | Baseline-monitoring | 0 | 2 | metrics: no (worker surface false-positive from CLAUDE.md docs reference to NSNotificationCenter queue, not real instrumentation), dashboard: no, alert: no |

## Summary

react-native-razorpay has a well-written CLAUDE.md that clearly documents the three-layer bridge architecture (JS → Native Bridge → Native SDKs), dual new/old arch support pattern, and the release process — giving it full C2 navigability credit. However, as a mobile SDK library, it has no CI workflows, no Sonar coverage integration, no devstack or spinacode deployment, and no agent tooling, so every Testing and CI/CD signal scores zero. The highest-leverage fix is installing the agent-ready plugin (adding AGENTS.md, .agents/skills/, and .claude/) to improve C1 from 0 to at least 3, followed by adding a GitHub Actions CI workflow with type-check and lint steps to move D3 off zero.

---

*Cloned to `/tmp/agent-readiness-score-react-native-razorpay` — re-run after changes are pushed.*
