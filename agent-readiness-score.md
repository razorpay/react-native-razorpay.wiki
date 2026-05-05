# Agent Readiness Score — razorpay/react-native-razorpay

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-05_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /14 | 29% | Not Ready |
| Testing | 0 | /30 | 0% | Not Ready |
| CI/CD | 0 | /12 | 0% | Not Ready |
| **Aggregate** | **4** | **/56** | **7%** | **Not Ready** |

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 19 failures — .agents/, .claude/ missing; CLAUDE.md present |
| C2 | Codebase navigability | 4 | 4 | 100% — no qualifying subdirectories (all dirs < 15 src files) |
| C3 | Context freshness | 0 | 4 | No repo-skill docs with frontmatter |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: 0% — no Sonar project key |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% — no MCC logs found |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% — no MCC logs found |
| T2 | API & gRPC contract docs | 0 | 5 | JS SDK library; no OpenAPI/proto/swagger |
| T3 | Devstack v2 readiness | 0 | 5 | No dev/react-native-razorpay/ in kube-manifests; no helmfile |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: 0% — not on devstack |
| T4 (E2E SR) | E2E test success rate | 0 | 3 | E2E SR: 0% — no argo-workflow data |
| D1 | Agent skill coverage in CI | 0 | 4 | No .agents/skills/; no CI workflows |
| D2 | Deployment automation | 0 | 4 | spinacode: not found |
| D3 | CI speed & build hygiene | 0 | 3 | p50: N/A — no CI workflows (only dependabot.yml) |
| D4 | Take-it-live config | 0 | 1 | absent |
| D5 | Baseline-monitoring | 0 | 2 | metrics: no (worker surface false-positive from dispatch_queue iOS call in docs), dashboard: no, alert: no |

## Summary

react-native-razorpay has a well-written CLAUDE.md that documents the three-layer bridge architecture (JS → Native Bridge → Native SDKs), dual new/old arch support, and release process, giving it full navigability credit (C2=4). However, the repo has no CI workflows beyond Dependabot, no Sonar project for coverage, no devstack or spinacode integration, and no agent tooling — every Testing and CI/CD signal scores 0. The highest-leverage fix is adding a GitHub Actions CI workflow with lint/test steps and setting up a Sonar project, which would simultaneously address T1-UT and D3 gaps.

---

*Cloned to `/tmp/agent-readiness-score-react-native-razorpay` — re-run after changes are pushed.*
