## Quality Sentinel — react-native-razorpay — 2026-11-02

### Score Card

| Dimension | Score | Fixed detail |
|---|---|---|
| Test Coverage (TC) | 0.0% | P0: 0 covered, 0 partial, 6 total; P1: 0 covered, 0 partial, 5 total |
| Observability (OB) | 0.0% | COVERED: 0, PARTIAL_DARK: 0, DARK: 11 |
| Pipeline Config (PL) | 50.0% | 0/5 checks passing |
| Canary History (CS) | 50.0% | UNKNOWN; 0 meaningful executions; pass rate N/A |
| Rollback/Hotfix (RB) | 50.0% | UNKNOWN; 0 in 30d |
| Final Score | 20.0% | TC×0.45 + OB×0.15 + PL×0.10 + CS×0.20 + RB×0.10 |
| Verdict | 🔴 RED | deploy overlay: L0 FAIL: 3.2; 6 P0 scenarios MISSING; 6 P0 scenarios DARK; final score below 50% |

DARK modules: android_activity_result_routing, checkout_open_js_to_native, external_wallet_selection_event, ios_checkout_presentation_and_event_chain, js_options_to_native_json_conversion, listener_cleanup_after_terminal_event, native_payload_to_js_conversion, new_old_arch_module_resolution, payment_error_event_delivery, payment_success_event_delivery, silent_failure_null_activity_or_exception
Instability flag: false

---

### Delta (vs previous run)

| Dimension | Previous | Current | Change |
|---|---|---|---|
| Test Coverage (TC) | 0.0% | 0.0% | = +0.0 pp |
| Observability (OB) | 0.0% | 0.0% | = +0.0 pp |
| Pipeline Config (PL) | 50.0% | 50.0% | = +0.0 pp |
| Canary History (CS) | 50.0% | 50.0% | = +0.0 pp |
| Rollback/Hotfix (RB) | 50.0% | 50.0% | = +0.0 pp |
| Final Score | 20.0% | 20.0% | = +0.0 pp |

**Deploy delta**

| Field | Previous | Current | Change |
|---|---|---|---|
| L0 FAIL | 4 | 1 | ▼ -3 |
| FAIL | 13 | 4 | ▼ -9 |
| UNVERIFIED | 58 | 67 | ▲ +9 |
| Eligible level (all predicates) | none | none | = |

---

### Deploy Readiness Header

| Field | Value |
|---|---|
| Rubric | Deploy-Anytime Readiness rev 2 (71 predicates) |
| Tier | T0 |
| Repo SHA | 48f9e09eff8390d5e5523fb175a72fac68dc97ee |
| kube-manifests SHA | e0359a91f82dd0681766564bf4b0dc94ef03d016 |
| Environments rendered | N/A |
| Charts chosen | N/A |
| Workload types | N/A |
| Access | grafana=ok, coralogix=missing, spinnaker=missing, cluster=missing |
| Telemetry window | 2026-10-26 to 2026-11-02 |
| Eligible level (all predicates) | none |
| Eligible level (AUTO predicates only) | none |
| Pending manual items for next level | 1.4, 1.5, 7.1, 8.1, 8.3 |
| PASS | 0 |
| PARTIAL | 0 |
| FAIL | 4 |
| UNVERIFIED | 67 |
| L0 FAIL | 1 |
| Colour overlay | RED — L0 FAIL: 3.2 |
| Colour exemptions in effect | 2.3-advisory-sentinel (not applied this run) |
| Gate | auto-only: exit 3 — L0 UNVERIFIED (auto-only gate): 1.1, 1.2, 1.3, 1.4, 1.5, 2.1, 2.2, 2.5, 2.10, 4.2, 5.1, 5.2, 5.3, 6.1, 6.2, 6.4, 6.7, 7.3 |

States are reported as counts and a level. No percentage is computed over them: a service with known defects and one nobody has looked at must never look alike.

---

### L0 Failures

| ID | Requirement | Why | Deciding evidence |
|---|---|---|---|
| 3.2 | One golden-signal dashboard, linked from registry | no golden-signal dashboard found | mcp__grafana__search_dashboards(query='react-native-razorpay', limit=10, cell=in) → 200 body [], mcp__grafana__search_dashboards(query='react-native', limit=25, cell=in) → 200 body []; cell=sg → 200 body []; cell=us → 200 body []; query='razorpay mobile', cell=in → 200 body [], gh api repos/razorpay/alert-rules/contents/servicetree.yaml?ref=60fba55c231f0ce5326644ecef2fc58824f26ac3 → decoded, grep -i react → 0 matches — no service-registry entry to link a dashboard from, gh api repos/razorpay/react-native-razorpay/contents/servicetree.yaml?ref=48f9e09eff8390d5e5523fb175a72fac68dc97ee → 404 Not Found |

---

### Deploy Readiness by Level


#### L0

| ID | Auto | State | Deciding evidence | Adjusted by |
|---|---|---|---|---|
| 1.1 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests | — |
| 1.2 | AUTO | UNVERIFIED | no SIGTERM handler matched; pattern may not fit this codebase — read the entrypoint | — |
| 1.3 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests | — |
| 1.4 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests | — |
| 1.5 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests | — |
| 2.1 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests | — |
| 2.2 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests | — |
| 2.3 | SEMI | UNVERIFIED | spinnaker access not available (preflight recorded 'missing') | — |
| 2.4 | SEMI | UNVERIFIED | spinnaker access not available (preflight recorded 'missing') | — |
| 2.5 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests | — |
| 2.10 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests | — |
| 3.1 | SEMI | UNVERIFIED | missing observation key(s): required_metrics | — |
| 3.2 | SEMI | FAIL | no golden-signal dashboard found | — |
| 3.3 | SEMI | UNVERIFIED | live query not run; grafana access is available so this is runnable | — |
| 4.1 | SEMI | UNVERIFIED | live query not run; grafana access is available so this is runnable | — |
| 4.2 | AUTO | UNVERIFIED | no migration directory found; if this service owns no schema, record that explicitly | — |
| 5.1 | AUTO | UNVERIFIED | no timeout configuration matched | — |
| 5.2 | AUTO | UNVERIFIED | no retry policy matched | — |
| 5.3 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests | — |
| 6.1 | AUTO | UNVERIFIED | no CI configuration found in the repo | — |
| 6.2 | AUTO | UNVERIFIED | no coverage configuration found | — |
| 6.4 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests | — |
| 6.7 | AUTO | UNVERIFIED | no CI configuration found in the repo | — |
| 7.1 | MANUAL | UNVERIFIED | needs a human artifact; none linked for this run | — |
| 7.2 | SEMI | UNVERIFIED | spinnaker access not available (preflight recorded 'missing') | — |
| 7.3 | AUTO | UNVERIFIED | no consumer or cron workload detected; if the service has one, pass --service or check discovery | — |
| 8.1 | MANUAL | UNVERIFIED | needs a human artifact; none linked for this run | — |
| 8.2 | SEMI | UNVERIFIED | cluster access not available (preflight recorded 'missing') | — |
| 8.3 | MANUAL | UNVERIFIED | needs a human artifact; none linked for this run | — |

#### L1

| ID | Auto | State | Deciding evidence | Adjusted by |
|---|---|---|---|---|
| 0.1 | SEMI | UNVERIFIED | spinnaker access not available (preflight recorded 'missing') | — |
| 0.2 | SEMI | UNVERIFIED | spinnaker access not available (preflight recorded 'missing') | — |
| 0.4 | SEMI | UNVERIFIED | spinnaker access not available (preflight recorded 'missing') | — |
| 1.6 | SEMI | UNVERIFIED | live query not run; grafana access is available so this is runnable | — |
| 1.7 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests | — |
| 2.6 | AUTO | UNVERIFIED | no feature-flag usage matched | — |
| 3.4 | SEMI | UNVERIFIED | live query not run; grafana access is available so this is runnable | — |
| 3.5 | SEMI | UNVERIFIED | coralogix access not available (preflight recorded 'missing') | — |
| 3.6 | SEMI | FAIL | no burn-rate alerts defined | — |
| 4.3 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests | — |
| 4.4 | SEMI | UNVERIFIED | no workload usage series supplied | — |
| 4.5 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests | — |
| 4.6 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests | — |
| 4.7 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests | — |
| 5.4 | AUTO | UNVERIFIED | no circuit breaker matched | — |
| 6.2b | AUTO | UNVERIFIED | E2E-to-route coverage needs the API surface and the E2E suite compared; not derivable from a pattern match | — |
| 6.3 | AUTO | UNVERIFIED | no CI configuration found in the repo | — |
| 6.5 | AUTO | UNVERIFIED | no CI configuration found in the repo | — |
| 6.6 | MANUAL | UNVERIFIED | needs a human artifact; none linked for this run | — |
| 6.8 | AUTO | FAIL | no lifecycle test found. Nothing in the unit, SLIT or E2E layers ever signals a running process, so shutdown correctness is unverified by construction. | — |
| 7.4 | MANUAL | UNVERIFIED | needs a human artifact; none linked for this run | — |
| 8.4 | MANUAL | UNVERIFIED | needs a human artifact; none linked for this run | — |
| 8.5 | MANUAL | UNVERIFIED | needs a human artifact; none linked for this run | — |
| 8.8 | SEMI | UNVERIFIED | spinnaker access not available (preflight recorded 'missing') | — |
| 8.9 | SEMI | UNVERIFIED | spinnaker access not available (preflight recorded 'missing') | — |
| 8.10 | MANUAL | UNVERIFIED | needs a human artifact; none linked for this run | — |
| 8.12 | AUTO | UNVERIFIED | no declarative freeze control found in the repo | — |

#### L2

| ID | Auto | State | Deciding evidence | Adjusted by |
|---|---|---|---|---|
| 0.3 | SEMI | UNVERIFIED | live query not run; grafana access is available so this is runnable | — |
| 0.5 | MANUAL | UNVERIFIED | needs a human artifact; none linked for this run | — |
| 1.8 | MANUAL | UNVERIFIED | needs a human artifact; none linked for this run | — |
| 2.7 | SEMI | UNVERIFIED | spinnaker access not available (preflight recorded 'missing') | — |
| 2.8 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests | — |
| 2.9 | SEMI | UNVERIFIED | cluster access not available (preflight recorded 'missing') | — |
| 2.11 | SEMI | UNVERIFIED | spinnaker access not available (preflight recorded 'missing') | — |
| 3.7 | SEMI | FAIL | no alert compares canary against baseline | — |
| 3.8 | SEMI | UNVERIFIED | live query not run; n/a access is available so this is runnable | — |
| 4.8 | AUTO | UNVERIFIED | no hot-reload found; a config change may be an unscheduled deploy | — |
| 5.5 | AUTO | UNVERIFIED | no bulkhead/pool partitioning matched | — |
| 5.6 | MANUAL | UNVERIFIED | needs a human artifact; none linked for this run | — |
| 8.6 | SEMI | UNVERIFIED | spinnaker access not available (preflight recorded 'missing') | — |
| 8.11 | SEMI | UNVERIFIED | coralogix access not available (preflight recorded 'missing') | — |

#### L3

| ID | Auto | State | Deciding evidence | Adjusted by |
|---|---|---|---|---|
| 8.7 | SEMI | UNVERIFIED | cluster access not available (preflight recorded 'missing') | — |

---

### Not Verified, and Why

This section is mandatory and may not be empty unless every predicate was evaluated. 67 of 71 predicates were not evaluated against a real signal.

| ID | Auto | Reason no signal was read |
|---|---|---|
| 0.1 | SEMI | spinnaker access not available (preflight recorded 'missing') |
| 0.2 | SEMI | spinnaker access not available (preflight recorded 'missing') |
| 0.3 | SEMI | live query not run; grafana access is available so this is runnable |
| 0.4 | SEMI | spinnaker access not available (preflight recorded 'missing') |
| 0.5 | MANUAL | needs a human artifact; none linked for this run |
| 1.1 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests |
| 1.2 | AUTO | no SIGTERM handler matched; pattern may not fit this codebase — read the entrypoint |
| 1.3 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests |
| 1.4 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests |
| 1.5 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests |
| 1.6 | SEMI | live query not run; grafana access is available so this is runnable |
| 1.7 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests |
| 1.8 | MANUAL | needs a human artifact; none linked for this run |
| 2.1 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests |
| 2.2 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests |
| 2.3 | SEMI | spinnaker access not available (preflight recorded 'missing') |
| 2.4 | SEMI | spinnaker access not available (preflight recorded 'missing') |
| 2.5 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests |
| 2.6 | AUTO | no feature-flag usage matched |
| 2.7 | SEMI | spinnaker access not available (preflight recorded 'missing') |
| 2.8 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests |
| 2.9 | SEMI | cluster access not available (preflight recorded 'missing') |
| 2.10 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests |
| 2.11 | SEMI | spinnaker access not available (preflight recorded 'missing') |
| 3.1 | SEMI | missing observation key(s): required_metrics |
| 3.3 | SEMI | live query not run; grafana access is available so this is runnable |
| 3.4 | SEMI | live query not run; grafana access is available so this is runnable |
| 3.5 | SEMI | coralogix access not available (preflight recorded 'missing') |
| 3.8 | SEMI | live query not run; n/a access is available so this is runnable |
| 4.1 | SEMI | live query not run; grafana access is available so this is runnable |
| 4.2 | AUTO | no migration directory found; if this service owns no schema, record that explicitly |
| 4.3 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests |
| 4.4 | SEMI | no workload usage series supplied |
| 4.5 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests |
| 4.6 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests |
| 4.7 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests |
| 4.8 | AUTO | no hot-reload found; a config change may be an unscheduled deploy |
| 5.1 | AUTO | no timeout configuration matched |
| 5.2 | AUTO | no retry policy matched |
| 5.3 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests |
| 5.4 | AUTO | no circuit breaker matched |
| 5.5 | AUTO | no bulkhead/pool partitioning matched |
| 5.6 | MANUAL | needs a human artifact; none linked for this run |
| 6.1 | AUTO | no CI configuration found in the repo |
| 6.2 | AUTO | no coverage configuration found |
| 6.2b | AUTO | E2E-to-route coverage needs the API surface and the E2E suite compared; not derivable from a pattern match |
| 6.3 | AUTO | no CI configuration found in the repo |
| 6.4 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests |
| 6.5 | AUTO | no CI configuration found in the repo |
| 6.6 | MANUAL | needs a human artifact; none linked for this run |
| 6.7 | AUTO | no CI configuration found in the repo |
| 7.1 | MANUAL | needs a human artifact; none linked for this run |
| 7.2 | SEMI | spinnaker access not available (preflight recorded 'missing') |
| 7.3 | AUTO | no consumer or cron workload detected; if the service has one, pass --service or check discovery |
| 7.4 | MANUAL | needs a human artifact; none linked for this run |
| 8.1 | MANUAL | needs a human artifact; none linked for this run |
| 8.2 | SEMI | cluster access not available (preflight recorded 'missing') |
| 8.3 | MANUAL | needs a human artifact; none linked for this run |
| 8.4 | MANUAL | needs a human artifact; none linked for this run |
| 8.5 | MANUAL | needs a human artifact; none linked for this run |
| 8.6 | SEMI | spinnaker access not available (preflight recorded 'missing') |
| 8.7 | SEMI | cluster access not available (preflight recorded 'missing') |
| 8.8 | SEMI | spinnaker access not available (preflight recorded 'missing') |
| 8.9 | SEMI | spinnaker access not available (preflight recorded 'missing') |
| 8.10 | MANUAL | needs a human artifact; none linked for this run |
| 8.11 | SEMI | coralogix access not available (preflight recorded 'missing') |
| 8.12 | AUTO | no declarative freeze control found in the repo |

---

### P0 Gap Matrix

| Scenario ID | Description | SLIT | E2E | Observability | Status | Evidence |
|---|---|---|---|---|---|---|
| android_activity_result_routing | Android activity-result routing — Checkout.handleActivityResult(RZP_REQUEST_CODE) must reach PaymentResultWithDataListener/ExternalWalletListener in both newarch and oldarch RazorpayModule | ❌ | ❌ | DARK | MISSING | gh api repos/razorpay/react-native-razorpay/git/trees/48f9e09eff8390d5e5523fb175a72fac68dc97ee?recursive=1 → {"truncated": false, "total": 312}; slit Go test paths (test("slit.*\.go$")) → 0; test-like files in tree → sampleApps/NewArchSample/__tests__, sampleApps/NewArchSample/__tests__/App.test.tsx, sampleApps/OldArchSample/__tests__, sampleApps/OldArchSample/__tests__/App-test.js (sample-app render smoke tests of the example App component, not library tests); podspec files (ios/react-native-razorpay.podspec, react-native-razorpay.podspec) are CocoaPods specs, not tests — zero JS/Java/ObjC test files cover the library; gh api repos/razorpay/end-to-end-tests/git/trees/57de336bcdf36a31dd8ed8bf918974b32f40b6f6?recursive=1 --jq react.?native path count → {"n":0,"sample":[],"truncated":false}; gh api repos/razorpay/end-to-end-tests/contents/tests/react-native-razorpay?ref=57de336bcdf36a31dd8ed8bf918974b32f40b6f6 → HTTP 404 Not Found (aliases react_native_razorpay and razorpay-react-native → HTTP 404); scanned android/src/newarch/java/com/razorpay/rn/RazorpayModule.java and android/src/oldarch/java/com/razorpay/rn/RazorpayModule.java onActivityResult → Checkout.handleActivityResult — no instrumentation test covers result routing |
| checkout_open_js_to_native | Open checkout with merchant options from JS — RazorpayCheckout.open(options) must reach the native checkout (Android CheckoutActivity via OPTIONS intent, iOS Razorpay initWithKey + open:displayController:) | ❌ | ❌ | DARK | MISSING | gh api repos/razorpay/react-native-razorpay/git/trees/48f9e09eff8390d5e5523fb175a72fac68dc97ee?recursive=1 → {"truncated": false, "total": 312}; slit Go test paths (test("slit.*\.go$")) → 0; test-like files in tree → sampleApps/NewArchSample/__tests__, sampleApps/NewArchSample/__tests__/App.test.tsx, sampleApps/OldArchSample/__tests__, sampleApps/OldArchSample/__tests__/App-test.js (sample-app render smoke tests of the example App component, not library tests); podspec files (ios/react-native-razorpay.podspec, react-native-razorpay.podspec) are CocoaPods specs, not tests — zero JS/Java/ObjC test files cover the library; gh api repos/razorpay/end-to-end-tests/git/trees/57de336bcdf36a31dd8ed8bf918974b32f40b6f6?recursive=1 --jq react.?native path count → {"n":0,"sample":[],"truncated":false}; gh api repos/razorpay/end-to-end-tests/contents/tests/react-native-razorpay?ref=57de336bcdf36a31dd8ed8bf918974b32f40b6f6 → HTTP 404 Not Found (aliases react_native_razorpay and razorpay-react-native → HTTP 404); scanned RazorpayCheckout.js (static open → RazorpayCheckoutModule.open), android/src/main/java/com/razorpay/rn/RazorpayModuleImpl.java open() (startActivityForResult with OPTIONS + FRAMEWORK=react_native), ios/RazorpayCheckout.mm RCT_EXPORT_METHOD(open) — no test exercises open/options |
| ios_checkout_presentation_and_event_chain | iOS checkout presentation and event chain — checkout must present on presentedViewController when occupied, and delegate callbacks must flow NSNotification → RCTEventEmitter → JS | ❌ | ❌ | DARK | MISSING | gh api repos/razorpay/react-native-razorpay/git/trees/48f9e09eff8390d5e5523fb175a72fac68dc97ee?recursive=1 → {"truncated": false, "total": 312}; slit Go test paths (test("slit.*\.go$")) → 0; test-like files in tree → sampleApps/NewArchSample/__tests__, sampleApps/NewArchSample/__tests__/App.test.tsx, sampleApps/OldArchSample/__tests__, sampleApps/OldArchSample/__tests__/App-test.js (sample-app render smoke tests of the example App component, not library tests); podspec files (ios/react-native-razorpay.podspec, react-native-razorpay.podspec) are CocoaPods specs, not tests — zero JS/Java/ObjC test files cover the library; gh api repos/razorpay/end-to-end-tests/git/trees/57de336bcdf36a31dd8ed8bf918974b32f40b6f6?recursive=1 --jq react.?native path count → {"n":0,"sample":[],"truncated":false}; gh api repos/razorpay/end-to-end-tests/contents/tests/react-native-razorpay?ref=57de336bcdf36a31dd8ed8bf918974b32f40b6f6 → HTTP 404 Not Found (aliases react_native_razorpay and razorpay-react-native → HTTP 404); scanned ios/RazorpayCheckout.mm (rootViewController.presentedViewController branch) and ios/RazorpayEventEmitter.mm (startObserving/stopObserving NSNotificationCenter) — no test covers the presentation or notification chain |
| new_old_arch_module_resolution | New/old architecture module resolution — isTurboModuleEnabled detection (RN>=0.74 TurboModuleRegistry/nativeFabricUIManager) with fallback to NativeModules must pick the right bridge (regression fixed in #521 fix/new-arch-detection-rn74) | ❌ | ❌ | DARK | MISSING | gh api repos/razorpay/react-native-razorpay/git/trees/48f9e09eff8390d5e5523fb175a72fac68dc97ee?recursive=1 → {"truncated": false, "total": 312}; slit Go test paths (test("slit.*\.go$")) → 0; test-like files in tree → sampleApps/NewArchSample/__tests__, sampleApps/NewArchSample/__tests__/App.test.tsx, sampleApps/OldArchSample/__tests__, sampleApps/OldArchSample/__tests__/App-test.js (sample-app render smoke tests of the example App component, not library tests); podspec files (ios/react-native-razorpay.podspec, react-native-razorpay.podspec) are CocoaPods specs, not tests — zero JS/Java/ObjC test files cover the library; gh api repos/razorpay/end-to-end-tests/git/trees/57de336bcdf36a31dd8ed8bf918974b32f40b6f6?recursive=1 --jq react.?native path count → {"n":0,"sample":[],"truncated":false}; gh api repos/razorpay/end-to-end-tests/contents/tests/react-native-razorpay?ref=57de336bcdf36a31dd8ed8bf918974b32f40b6f6 → HTTP 404 Not Found (aliases react_native_razorpay and razorpay-react-native → HTTP 404); scanned RazorpayCheckout.js isTurboModuleEnabled block and try/catch fallback to NativeModules.RNRazorpayCheckout — no test covers detection/fallback for either architecture |
| payment_error_event_delivery | Payment error delivered to JS — PAYMENT_ERROR event with code/description (and iOS details payload) must reject the promise/callback | ❌ | ❌ | DARK | MISSING | gh api repos/razorpay/react-native-razorpay/git/trees/48f9e09eff8390d5e5523fb175a72fac68dc97ee?recursive=1 → {"truncated": false, "total": 312}; slit Go test paths (test("slit.*\.go$")) → 0; test-like files in tree → sampleApps/NewArchSample/__tests__, sampleApps/NewArchSample/__tests__/App.test.tsx, sampleApps/OldArchSample/__tests__, sampleApps/OldArchSample/__tests__/App-test.js (sample-app render smoke tests of the example App component, not library tests); podspec files (ios/react-native-razorpay.podspec, react-native-razorpay.podspec) are CocoaPods specs, not tests — zero JS/Java/ObjC test files cover the library; gh api repos/razorpay/end-to-end-tests/git/trees/57de336bcdf36a31dd8ed8bf918974b32f40b6f6?recursive=1 --jq react.?native path count → {"n":0,"sample":[],"truncated":false}; gh api repos/razorpay/end-to-end-tests/contents/tests/react-native-razorpay?ref=57de336bcdf36a31dd8ed8bf918974b32f40b6f6 → HTTP 404 Not Found (aliases react_native_razorpay and razorpay-react-native → HTTP 404); scanned RazorpayModuleImpl.onPaymentError (errorParams code+description merged into payment data), ios/RazorpayEventEmitter.mm onPaymentError payload {code, description, details} — no test asserts the error payload path |
| payment_success_event_delivery | Payment success delivered to JS — PAYMENT_SUCCESS event with razorpay_payment_id must resolve the promise/callback and clean up listeners | ❌ | ❌ | DARK | MISSING | gh api repos/razorpay/react-native-razorpay/git/trees/48f9e09eff8390d5e5523fb175a72fac68dc97ee?recursive=1 → {"truncated": false, "total": 312}; slit Go test paths (test("slit.*\.go$")) → 0; test-like files in tree → sampleApps/NewArchSample/__tests__, sampleApps/NewArchSample/__tests__/App.test.tsx, sampleApps/OldArchSample/__tests__, sampleApps/OldArchSample/__tests__/App-test.js (sample-app render smoke tests of the example App component, not library tests); podspec files (ios/react-native-razorpay.podspec, react-native-razorpay.podspec) are CocoaPods specs, not tests — zero JS/Java/ObjC test files cover the library; gh api repos/razorpay/end-to-end-tests/git/trees/57de336bcdf36a31dd8ed8bf918974b32f40b6f6?recursive=1 --jq react.?native path count → {"n":0,"sample":[],"truncated":false}; gh api repos/razorpay/end-to-end-tests/contents/tests/react-native-razorpay?ref=57de336bcdf36a31dd8ed8bf918974b32f40b6f6 → HTTP 404 Not Found (aliases react_native_razorpay and razorpay-react-native → HTTP 404); scanned RazorpayCheckout.js addListener('Razorpay::PAYMENT_SUCCESS'), RazorpayModuleImpl.onPaymentSuccess → sendEvent, ios/RazorpayEventEmitter.mm onPaymentSuccess:andData: → NSNotification — no test asserts the success payload path |

---

### P1 Gap Matrix

| Scenario ID | Description | SLIT | E2E | Observability | Status | Evidence |
|---|---|---|---|---|---|---|
| external_wallet_selection_event | External wallet selection — EXTERNAL_WALLET_SELECTED event with external_wallet name must reach the onExternalWalletSelection callback | ❌ | ❌ | DARK | MISSING | gh api repos/razorpay/react-native-razorpay/git/trees/48f9e09eff8390d5e5523fb175a72fac68dc97ee?recursive=1 → {"truncated": false, "total": 312}; slit Go test paths (test("slit.*\.go$")) → 0; test-like files in tree → sampleApps/NewArchSample/__tests__, sampleApps/NewArchSample/__tests__/App.test.tsx, sampleApps/OldArchSample/__tests__, sampleApps/OldArchSample/__tests__/App-test.js (sample-app render smoke tests of the example App component, not library tests); podspec files (ios/react-native-razorpay.podspec, react-native-razorpay.podspec) are CocoaPods specs, not tests — zero JS/Java/ObjC test files cover the library; gh api repos/razorpay/end-to-end-tests/git/trees/57de336bcdf36a31dd8ed8bf918974b32f40b6f6?recursive=1 --jq react.?native path count → {"n":0,"sample":[],"truncated":false}; gh api repos/razorpay/end-to-end-tests/contents/tests/react-native-razorpay?ref=57de336bcdf36a31dd8ed8bf918974b32f40b6f6 → HTTP 404 Not Found (aliases react_native_razorpay and razorpay-react-native → HTTP 404); scanned RazorpayCheckout.js onExternalWalletSelection, RazorpayModuleImpl.onExternalWalletSelected, ios/RazorpayEventEmitter.mm external_wallet payload key — no test covers wallet selection |
| js_options_to_native_json_conversion | JS options → native JSON conversion — Utils.readableMapToJson/readableArrayToJson must preserve Null/Boolean/Number/String/Map/Array types including nested structures | ❌ | ❌ | DARK | MISSING | gh api repos/razorpay/react-native-razorpay/git/trees/48f9e09eff8390d5e5523fb175a72fac68dc97ee?recursive=1 → {"truncated": false, "total": 312}; slit Go test paths (test("slit.*\.go$")) → 0; test-like files in tree → sampleApps/NewArchSample/__tests__, sampleApps/NewArchSample/__tests__/App.test.tsx, sampleApps/OldArchSample/__tests__, sampleApps/OldArchSample/__tests__/App-test.js (sample-app render smoke tests of the example App component, not library tests); podspec files (ios/react-native-razorpay.podspec, react-native-razorpay.podspec) are CocoaPods specs, not tests — zero JS/Java/ObjC test files cover the library; gh api repos/razorpay/end-to-end-tests/git/trees/57de336bcdf36a31dd8ed8bf918974b32f40b6f6?recursive=1 --jq react.?native path count → {"n":0,"sample":[],"truncated":false}; gh api repos/razorpay/end-to-end-tests/contents/tests/react-native-razorpay?ref=57de336bcdf36a31dd8ed8bf918974b32f40b6f6 → HTTP 404 Not Found (aliases react_native_razorpay and razorpay-react-native → HTTP 404); scanned android/src/main/java/com/razorpay/rn/Utils.java readableMapToJson/readableArrayToJson — no unit/integration test covers conversion fidelity |
| listener_cleanup_after_terminal_event | Listener cleanup — removeSubscriptions() must remove all three event listeners after a terminal event so a second open() does not double-fire callbacks or leak listeners | ❌ | ❌ | DARK | MISSING | gh api repos/razorpay/react-native-razorpay/git/trees/48f9e09eff8390d5e5523fb175a72fac68dc97ee?recursive=1 → {"truncated": false, "total": 312}; slit Go test paths (test("slit.*\.go$")) → 0; test-like files in tree → sampleApps/NewArchSample/__tests__, sampleApps/NewArchSample/__tests__/App.test.tsx, sampleApps/OldArchSample/__tests__, sampleApps/OldArchSample/__tests__/App-test.js (sample-app render smoke tests of the example App component, not library tests); podspec files (ios/react-native-razorpay.podspec, react-native-razorpay.podspec) are CocoaPods specs, not tests — zero JS/Java/ObjC test files cover the library; gh api repos/razorpay/end-to-end-tests/git/trees/57de336bcdf36a31dd8ed8bf918974b32f40b6f6?recursive=1 --jq react.?native path count → {"n":0,"sample":[],"truncated":false}; gh api repos/razorpay/end-to-end-tests/contents/tests/react-native-razorpay?ref=57de336bcdf36a31dd8ed8bf918974b32f40b6f6 → HTTP 404 Not Found (aliases react_native_razorpay and razorpay-react-native → HTTP 404); scanned RazorpayCheckout.js removeSubscriptions + removeAllListeners calls in success/error/wallet handlers — no test covers repeated open() cycles |
| native_payload_to_js_conversion | Native payment data → JS conversion — Utils.jsonToWritableMap/jsonToWritableArray must map JSONObject/JSONArray/NULL back to WritableMap/Array/null | ❌ | ❌ | DARK | MISSING | gh api repos/razorpay/react-native-razorpay/git/trees/48f9e09eff8390d5e5523fb175a72fac68dc97ee?recursive=1 → {"truncated": false, "total": 312}; slit Go test paths (test("slit.*\.go$")) → 0; test-like files in tree → sampleApps/NewArchSample/__tests__, sampleApps/NewArchSample/__tests__/App.test.tsx, sampleApps/OldArchSample/__tests__, sampleApps/OldArchSample/__tests__/App-test.js (sample-app render smoke tests of the example App component, not library tests); podspec files (ios/react-native-razorpay.podspec, react-native-razorpay.podspec) are CocoaPods specs, not tests — zero JS/Java/ObjC test files cover the library; gh api repos/razorpay/end-to-end-tests/git/trees/57de336bcdf36a31dd8ed8bf918974b32f40b6f6?recursive=1 --jq react.?native path count → {"n":0,"sample":[],"truncated":false}; gh api repos/razorpay/end-to-end-tests/contents/tests/react-native-razorpay?ref=57de336bcdf36a31dd8ed8bf918974b32f40b6f6 → HTTP 404 Not Found (aliases react_native_razorpay and razorpay-react-native → HTTP 404); scanned Utils.java jsonToWritableMap/jsonToWritableArray (empty catch: 'Fail silently') — no test covers the return conversion |
| silent_failure_null_activity_or_exception | Silent failure handling — open() returns silently when currentActivity is null or options conversion throws ('Silently fail as per original implementation'); merchant apps get no signal | ❌ | ❌ | DARK | MISSING | gh api repos/razorpay/react-native-razorpay/git/trees/48f9e09eff8390d5e5523fb175a72fac68dc97ee?recursive=1 → {"truncated": false, "total": 312}; slit Go test paths (test("slit.*\.go$")) → 0; test-like files in tree → sampleApps/NewArchSample/__tests__, sampleApps/NewArchSample/__tests__/App.test.tsx, sampleApps/OldArchSample/__tests__, sampleApps/OldArchSample/__tests__/App-test.js (sample-app render smoke tests of the example App component, not library tests); podspec files (ios/react-native-razorpay.podspec, react-native-razorpay.podspec) are CocoaPods specs, not tests — zero JS/Java/ObjC test files cover the library; gh api repos/razorpay/end-to-end-tests/git/trees/57de336bcdf36a31dd8ed8bf918974b32f40b6f6?recursive=1 --jq react.?native path count → {"n":0,"sample":[],"truncated":false}; gh api repos/razorpay/end-to-end-tests/contents/tests/react-native-razorpay?ref=57de336bcdf36a31dd8ed8bf918974b32f40b6f6 → HTTP 404 Not Found (aliases react_native_razorpay and razorpay-react-native → HTTP 404); scanned RazorpayModuleImpl.open() null-activity return and empty catch blocks — no test covers the null-activity or conversion-exception path |

---

### Covered Modules

| Module | SLIT files | E2E tests | Verdict |
|---|---|---|---|
| No fully covered modules returned | N/A | N/A | N/A |

---

### Missing Metrics

| Flow | Metric evidence | Suggested PromQL | Alert threshold |
|---|---|---|---|
| android_activity_result_routing | scanned RazorpayCheckout.js, src/*.ts, android/src/main/java/com/razorpay/rn/{RazorpayModuleImpl,Utils}.java, ios/RazorpayCheckout.mm, ios/RazorpayEventEmitter.mm — grep -rE "NewCounterVec\|NewGaugeVec\|NewHistogramVec\|prometheus" → 0 files; no telemetry/analytics emission in the wrapper; mcp__grafana__list_metric_names(datasource_uid=000000002, cell=in, match='{__name__=~"react_native_razorpay.*"}') → 200 {"status":"success","isPartial":false,"data":[]} (same on datasource_uid=000000004, Tj7QyiOVk) — no metric series exist | N/A | N/A |
| checkout_open_js_to_native | scanned RazorpayCheckout.js, src/*.ts, android/src/main/java/com/razorpay/rn/{RazorpayModuleImpl,Utils}.java, ios/RazorpayCheckout.mm, ios/RazorpayEventEmitter.mm — grep -rE "NewCounterVec\|NewGaugeVec\|NewHistogramVec\|prometheus" → 0 files; no telemetry/analytics emission in the wrapper; mcp__grafana__list_metric_names(datasource_uid=000000002, cell=in, match='{__name__=~"react_native_razorpay.*"}') → 200 {"status":"success","isPartial":false,"data":[]} (same on datasource_uid=000000004, Tj7QyiOVk) — no metric series exist | N/A | N/A |
| external_wallet_selection_event | scanned RazorpayCheckout.js, src/*.ts, android/src/main/java/com/razorpay/rn/{RazorpayModuleImpl,Utils}.java, ios/RazorpayCheckout.mm, ios/RazorpayEventEmitter.mm — grep -rE "NewCounterVec\|NewGaugeVec\|NewHistogramVec\|prometheus" → 0 files; no telemetry/analytics emission in the wrapper; mcp__grafana__list_metric_names(datasource_uid=000000002, cell=in, match='{__name__=~"react_native_razorpay.*"}') → 200 {"status":"success","isPartial":false,"data":[]} (same on datasource_uid=000000004, Tj7QyiOVk) — no metric series exist | N/A | N/A |
| ios_checkout_presentation_and_event_chain | scanned RazorpayCheckout.js, src/*.ts, android/src/main/java/com/razorpay/rn/{RazorpayModuleImpl,Utils}.java, ios/RazorpayCheckout.mm, ios/RazorpayEventEmitter.mm — grep -rE "NewCounterVec\|NewGaugeVec\|NewHistogramVec\|prometheus" → 0 files; no telemetry/analytics emission in the wrapper; mcp__grafana__list_metric_names(datasource_uid=000000002, cell=in, match='{__name__=~"react_native_razorpay.*"}') → 200 {"status":"success","isPartial":false,"data":[]} (same on datasource_uid=000000004, Tj7QyiOVk) — no metric series exist | N/A | N/A |
| js_options_to_native_json_conversion | scanned RazorpayCheckout.js, src/*.ts, android/src/main/java/com/razorpay/rn/{RazorpayModuleImpl,Utils}.java, ios/RazorpayCheckout.mm, ios/RazorpayEventEmitter.mm — grep -rE "NewCounterVec\|NewGaugeVec\|NewHistogramVec\|prometheus" → 0 files; no telemetry/analytics emission in the wrapper; mcp__grafana__list_metric_names(datasource_uid=000000002, cell=in, match='{__name__=~"react_native_razorpay.*"}') → 200 {"status":"success","isPartial":false,"data":[]} (same on datasource_uid=000000004, Tj7QyiOVk) — no metric series exist | N/A | N/A |
| listener_cleanup_after_terminal_event | scanned RazorpayCheckout.js, src/*.ts, android/src/main/java/com/razorpay/rn/{RazorpayModuleImpl,Utils}.java, ios/RazorpayCheckout.mm, ios/RazorpayEventEmitter.mm — grep -rE "NewCounterVec\|NewGaugeVec\|NewHistogramVec\|prometheus" → 0 files; no telemetry/analytics emission in the wrapper; mcp__grafana__list_metric_names(datasource_uid=000000002, cell=in, match='{__name__=~"react_native_razorpay.*"}') → 200 {"status":"success","isPartial":false,"data":[]} (same on datasource_uid=000000004, Tj7QyiOVk) — no metric series exist | N/A | N/A |
| native_payload_to_js_conversion | scanned RazorpayCheckout.js, src/*.ts, android/src/main/java/com/razorpay/rn/{RazorpayModuleImpl,Utils}.java, ios/RazorpayCheckout.mm, ios/RazorpayEventEmitter.mm — grep -rE "NewCounterVec\|NewGaugeVec\|NewHistogramVec\|prometheus" → 0 files; no telemetry/analytics emission in the wrapper; mcp__grafana__list_metric_names(datasource_uid=000000002, cell=in, match='{__name__=~"react_native_razorpay.*"}') → 200 {"status":"success","isPartial":false,"data":[]} (same on datasource_uid=000000004, Tj7QyiOVk) — no metric series exist | N/A | N/A |
| new_old_arch_module_resolution | scanned RazorpayCheckout.js, src/*.ts, android/src/main/java/com/razorpay/rn/{RazorpayModuleImpl,Utils}.java, ios/RazorpayCheckout.mm, ios/RazorpayEventEmitter.mm — grep -rE "NewCounterVec\|NewGaugeVec\|NewHistogramVec\|prometheus" → 0 files; no telemetry/analytics emission in the wrapper; mcp__grafana__list_metric_names(datasource_uid=000000002, cell=in, match='{__name__=~"react_native_razorpay.*"}') → 200 {"status":"success","isPartial":false,"data":[]} (same on datasource_uid=000000004, Tj7QyiOVk) — no metric series exist | N/A | N/A |
| payment_error_event_delivery | scanned RazorpayCheckout.js, src/*.ts, android/src/main/java/com/razorpay/rn/{RazorpayModuleImpl,Utils}.java, ios/RazorpayCheckout.mm, ios/RazorpayEventEmitter.mm — grep -rE "NewCounterVec\|NewGaugeVec\|NewHistogramVec\|prometheus" → 0 files; no telemetry/analytics emission in the wrapper; mcp__grafana__list_metric_names(datasource_uid=000000002, cell=in, match='{__name__=~"react_native_razorpay.*"}') → 200 {"status":"success","isPartial":false,"data":[]} (same on datasource_uid=000000004, Tj7QyiOVk) — no metric series exist | N/A | N/A |
| payment_success_event_delivery | scanned RazorpayCheckout.js, src/*.ts, android/src/main/java/com/razorpay/rn/{RazorpayModuleImpl,Utils}.java, ios/RazorpayCheckout.mm, ios/RazorpayEventEmitter.mm — grep -rE "NewCounterVec\|NewGaugeVec\|NewHistogramVec\|prometheus" → 0 files; no telemetry/analytics emission in the wrapper; mcp__grafana__list_metric_names(datasource_uid=000000002, cell=in, match='{__name__=~"react_native_razorpay.*"}') → 200 {"status":"success","isPartial":false,"data":[]} (same on datasource_uid=000000004, Tj7QyiOVk) — no metric series exist | N/A | N/A |
| silent_failure_null_activity_or_exception | scanned RazorpayCheckout.js, src/*.ts, android/src/main/java/com/razorpay/rn/{RazorpayModuleImpl,Utils}.java, ios/RazorpayCheckout.mm, ios/RazorpayEventEmitter.mm — grep -rE "NewCounterVec\|NewGaugeVec\|NewHistogramVec\|prometheus" → 0 files; no telemetry/analytics emission in the wrapper; mcp__grafana__list_metric_names(datasource_uid=000000002, cell=in, match='{__name__=~"react_native_razorpay.*"}') → 200 {"status":"success","isPartial":false,"data":[]} (same on datasource_uid=000000004, Tj7QyiOVk) — no metric series exist | N/A | N/A |

---

### Missing Alerts

| Flow | Alert file checked | Gap |
|---|---|---|
| android_activity_result_routing | gh api repos/razorpay/alert-rules/contents/rules/prod-rules?ref=60fba55c231f0ce5326644ecef2fc58824f26ac3 --jq '[.[].name \| select(test("react";"i"))]' → [] — no alert rule file for this service; service metric not found in any expr: field | NO_ALERT |
| checkout_open_js_to_native | gh api repos/razorpay/alert-rules/contents/rules/prod-rules?ref=60fba55c231f0ce5326644ecef2fc58824f26ac3 --jq '[.[].name \| select(test("react";"i"))]' → [] — no alert rule file for this service; service metric not found in any expr: field | NO_ALERT |
| external_wallet_selection_event | gh api repos/razorpay/alert-rules/contents/rules/prod-rules?ref=60fba55c231f0ce5326644ecef2fc58824f26ac3 --jq '[.[].name \| select(test("react";"i"))]' → [] — no alert rule file for this service; service metric not found in any expr: field | NO_ALERT |
| ios_checkout_presentation_and_event_chain | gh api repos/razorpay/alert-rules/contents/rules/prod-rules?ref=60fba55c231f0ce5326644ecef2fc58824f26ac3 --jq '[.[].name \| select(test("react";"i"))]' → [] — no alert rule file for this service; service metric not found in any expr: field | NO_ALERT |
| js_options_to_native_json_conversion | gh api repos/razorpay/alert-rules/contents/rules/prod-rules?ref=60fba55c231f0ce5326644ecef2fc58824f26ac3 --jq '[.[].name \| select(test("react";"i"))]' → [] — no alert rule file for this service; service metric not found in any expr: field | NO_ALERT |
| listener_cleanup_after_terminal_event | gh api repos/razorpay/alert-rules/contents/rules/prod-rules?ref=60fba55c231f0ce5326644ecef2fc58824f26ac3 --jq '[.[].name \| select(test("react";"i"))]' → [] — no alert rule file for this service; service metric not found in any expr: field | NO_ALERT |
| native_payload_to_js_conversion | gh api repos/razorpay/alert-rules/contents/rules/prod-rules?ref=60fba55c231f0ce5326644ecef2fc58824f26ac3 --jq '[.[].name \| select(test("react";"i"))]' → [] — no alert rule file for this service; service metric not found in any expr: field | NO_ALERT |
| new_old_arch_module_resolution | gh api repos/razorpay/alert-rules/contents/rules/prod-rules?ref=60fba55c231f0ce5326644ecef2fc58824f26ac3 --jq '[.[].name \| select(test("react";"i"))]' → [] — no alert rule file for this service; service metric not found in any expr: field | NO_ALERT |
| payment_error_event_delivery | gh api repos/razorpay/alert-rules/contents/rules/prod-rules?ref=60fba55c231f0ce5326644ecef2fc58824f26ac3 --jq '[.[].name \| select(test("react";"i"))]' → [] — no alert rule file for this service; service metric not found in any expr: field | NO_ALERT |
| payment_success_event_delivery | gh api repos/razorpay/alert-rules/contents/rules/prod-rules?ref=60fba55c231f0ce5326644ecef2fc58824f26ac3 --jq '[.[].name \| select(test("react";"i"))]' → [] — no alert rule file for this service; service metric not found in any expr: field | NO_ALERT |
| silent_failure_null_activity_or_exception | gh api repos/razorpay/alert-rules/contents/rules/prod-rules?ref=60fba55c231f0ce5326644ecef2fc58824f26ac3 --jq '[.[].name \| select(test("react";"i"))]' → [] — no alert rule file for this service; service metric not found in any expr: field | NO_ALERT |

---

### Deployment Pipeline Audit

| Check | Status | Detail | Source |
|---|---|---|---|
| Canary steps | UNKNOWN | no Spinnaker application exists for this service and the Spinnaker MCP is not connected this session — check unscored (0.5/UNKNOWN default) | spinnaker_manifest.applications=[] (NOT_FOUND_IN_SPINACODE at spinacode SHA d1a05a20da5e845a376f317be9d4b7141e57aa9b: 377 v3/ dirs, zero matching react-native-razorpay or aliases; v2/services/react-native-razorpay → HTTP 404; root-level → HTTP 404); mcp__spinnaker-prod__list_service_pipelines not callable — spinnaker-prod MCP server not connected this session (MCP_AUTH_UNAVAILABLE) |
| Timing | UNKNOWN | no pipeline to inspect — canary lifetime/wait stages unverifiable | spinnaker_manifest.applications=[] (NOT_FOUND_IN_SPINACODE at spinacode SHA d1a05a20da5e845a376f317be9d4b7141e57aa9b: 377 v3/ dirs, zero matching react-native-razorpay or aliases; v2/services/react-native-razorpay → HTTP 404; root-level → HTTP 404); mcp__spinnaker-prod__list_service_pipelines not callable — spinnaker-prod MCP server not connected this session (MCP_AUTH_UNAVAILABLE) |
| Sentinel wired | UNKNOWN | no pipeline to inspect — no resolved pipeline.stages[] to search for slash-run/slash-task/canary-sentinel | spinnaker_manifest.applications=[] (NOT_FOUND_IN_SPINACODE at spinacode SHA d1a05a20da5e845a376f317be9d4b7141e57aa9b: 377 v3/ dirs, zero matching react-native-razorpay or aliases; v2/services/react-native-razorpay → HTTP 404; root-level → HTTP 404); mcp__spinnaker-prod__list_service_pipelines not callable — spinnaker-prod MCP server not connected this session (MCP_AUTH_UNAVAILABLE) |
| Worker canary | UNKNOWN | kube-manifests at e0359a91f82dd0681766564bf4b0dc94ef03d016 has no react-native-razorpay directory (find -maxdepth 2 -iname '*react-native*' → no match) and no pipeline exists — worker canary unverifiable | spinnaker_manifest.applications=[] (NOT_FOUND_IN_SPINACODE at spinacode SHA d1a05a20da5e845a376f317be9d4b7141e57aa9b: 377 v3/ dirs, zero matching react-native-razorpay or aliases; v2/services/react-native-razorpay → HTTP 404; root-level → HTTP 404); mcp__spinnaker-prod__list_service_pipelines not callable — spinnaker-prod MCP server not connected this session (MCP_AUTH_UNAVAILABLE); gh api repos/razorpay/kube-manifests checkout find → no react-native-razorpay dir |
| Metric guardrails | UNKNOWN | no canary-config.json in service repo root (HTTP 404 at SHA 48f9e09eff8390d5e5523fb175a72fac68dc97ee) and no spinacode v3 directory to fall back to — no metric guardrails to evaluate; check unscored with pipeline_generation=UNKNOWN | gh api repos/razorpay/react-native-razorpay/contents/canary-config.json?ref=48f9e09eff8390d5e5523fb175a72fac68dc97ee → HTTP 404; spinnaker_manifest.applications=[] (NOT_FOUND_IN_SPINACODE at spinacode SHA d1a05a20da5e845a376f317be9d4b7141e57aa9b: 377 v3/ dirs, zero matching react-native-razorpay or aliases; v2/services/react-native-razorpay → HTTP 404; root-level → HTTP 404); mcp__spinnaker-prod__list_service_pipelines not callable — spinnaker-prod MCP server not connected this session (MCP_AUTH_UNAVAILABLE) |
| Pipeline generation | UNKNOWN | N/A | N/A |
| Pipeline verdict | LEGACY_UNSCORED | N/A | N/A |

Note: PL scores presence; predicate 2.3 scores enforcement. Where they differ on the canary sentinel, 2.3 is the deploy-anytime reading and PL records the current advisory policy. See Deploy Readiness by Level for the predicate verdicts.

---

### Canary Execution History

| Field | Value |
|---|---|
| Aggregation status | MCP_UNAVAILABLE |
| Meaningful executions | 0 |
| Ignored executions | 0 |
| Cumulative CS label | UNKNOWN |
| Cumulative CS score | 0.5 |
| Recent pass rate | N/A |
| Aggregation evidence | mcp__spinnaker-prod__list_service_pipelines / get_execution_status not callable — spinnaker-prod MCP server not connected this session (MCP_AUTH_UNAVAILABLE); no Spinnaker application exists to query regardless: spinnaker_manifest.applications=[] with NOT_FOUND_IN_SPINACODE at spinacode SHA d1a05a20da5e845a376f317be9d4b7141e57aa9b (377 v3/ dirs, zero matching react-native-razorpay or aliases; v2/services/react-native-razorpay → HTTP 404; root-level → HTTP 404). No execution history scored; 0.5/UNKNOWN is the data-gap default, not an observed result. |
| Applications checked | N/A |

| Execution ID | Status | Score | Label | Failed stage | Failure reason | Previous milestone | Next milestone | Evidence |
|---|---|---|---|---|---|---|---|---|
| No meaningful executions after filters | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |

---

### Rollback/Hotfix History

| Field | Value |
|---|---|
| RB label | UNKNOWN |
| RB score | 0.5 |
| Hotfix count | 0 |
| Time window | 30d |
| Evidence | mcp__spinnaker-prod__list_service_pipelines / get_execution_status not callable — spinnaker-prod MCP server not connected this session (MCP_AUTH_UNAVAILABLE); no Spinnaker application exists: spinnaker_manifest.applications=[] with NOT_FOUND_IN_SPINACODE at spinacode SHA d1a05a20da5e845a376f317be9d4b7141e57aa9b. hotfix_count=0 means zero verified hotfix/rollback executions; no executions could be checked — 0.5/UNKNOWN is the data-gap default, not an observed churn count. |
| Applications checked | N/A |

---

### Prioritized Action Items

| Priority | Type | Target | Action | Source |
|---|---|---|---|---|
| P0 | TEST_GAP | android_activity_result_routing | Add slit for Android activity-result routing — Checkout.handleActivityResult(RZP_REQUEST_CODE) must reach PaymentResultWithDataListener/ExternalWalletListener in both newarch and oldarch RazorpayModule | Phase 3 — gap_detail |
| P0 | TEST_GAP | checkout_open_js_to_native | Add slit for Open checkout with merchant options from JS — RazorpayCheckout.open(options) must reach the native checkout (Android CheckoutActivity via OPTIONS intent, iOS Razorpay initWithKey + open:displayController:) | Phase 3 — gap_detail |
| P0 | TEST_GAP | ios_checkout_presentation_and_event_chain | Add slit for iOS checkout presentation and event chain — checkout must present on presentedViewController when occupied, and delegate callbacks must flow NSNotification → RCTEventEmitter → JS | Phase 3 — gap_detail |
| P0 | TEST_GAP | new_old_arch_module_resolution | Add slit for New/old architecture module resolution — isTurboModuleEnabled detection (RN>=0.74 TurboModuleRegistry/nativeFabricUIManager) with fallback to NativeModules must pick the right bridge (regression fixed in #521 fix/new-arch-detection-rn74) | Phase 3 — gap_detail |
| P0 | TEST_GAP | payment_error_event_delivery | Add slit for Payment error delivered to JS — PAYMENT_ERROR event with code/description (and iOS details payload) must reject the promise/callback | Phase 3 — gap_detail |
| P0 | DEPLOY | 3.2 | Fix 3.2 (One golden-signal dashboard, linked from registry): no golden-signal dashboard found | Phase 4e — verdicts.3.2.why |
| P1 | TEST_GAP | external_wallet_selection_event | Add slit for External wallet selection — EXTERNAL_WALLET_SELECTED event with external_wallet name must reach the onExternalWalletSelection callback | Phase 3 — gap_detail |
| P1 | TEST_GAP | js_options_to_native_json_conversion | Add slit for JS options → native JSON conversion — Utils.readableMapToJson/readableArrayToJson must preserve Null/Boolean/Number/String/Map/Array types including nested structures | Phase 3 — gap_detail |
| P1 | TEST_GAP | listener_cleanup_after_terminal_event | Add slit for Listener cleanup — removeSubscriptions() must remove all three event listeners after a terminal event so a second open() does not double-fire callbacks or leak listeners | Phase 3 — gap_detail |
| P1 | TEST_GAP | native_payload_to_js_conversion | Add slit for Native payment data → JS conversion — Utils.jsonToWritableMap/jsonToWritableArray must map JSONObject/JSONArray/NULL back to WritableMap/Array/null | Phase 3 — gap_detail |
| P1 | TEST_GAP | silent_failure_null_activity_or_exception | Add slit for Silent failure handling — open() returns silently when currentActivity is null or options conversion throws ('Silently fail as per original implementation'); merchant apps get no signal | Phase 3 — gap_detail |
| P1 | DEPLOY | 3.6 | Fix 3.6 (Burn-rate alerts exist and are switched on): no burn-rate alerts defined | Phase 4e — verdicts.3.6.why |
| P1 | DEPLOY | 6.8 | Fix 6.8 (A lifecycle test exists): no lifecycle test found. Nothing in the unit, SLIT or E2E layers ever signals a running process, so shutdown correctness is unverified by construction. | Phase 4e — verdicts.6.8.why |

---

### Appendix

| Field | Value |
|---|---|
| Graphify communities | N/A — GRAPHIFY_UNAVAILABLE (no graphify-out/GRAPH_REPORT.md in repo at pinned SHA) |
| Scenario source | fallback scout — CLAUDE.md architecture + full-repo scan at pinned SHA (QUALITY_ENGINEER_PLUGIN_UNAVAILABLE) |
| Scenario IDs | android_activity_result_routing, checkout_open_js_to_native, external_wallet_selection_event, ios_checkout_presentation_and_event_chain, js_options_to_native_json_conversion, listener_cleanup_after_terminal_event, native_payload_to_js_conversion, new_old_arch_module_resolution, payment_error_event_delivery, payment_success_event_delivery, silent_failure_null_activity_or_exception |
| Data gaps | MCP_AUTH_UNAVAILABLE: spinnaker-prod MCP server not connected in this session (needs reconnection) — Phase 4b/4c/4d unscored, PL/CS/RB carry the 0.5/UNKNOWN data-gap default; Phase 4e spinnaker=missing (predicates 0.1, 0.2, 0.4, 2.3, 2.4, 2.7, 2.11, 7.2, 8.6, 8.8, 8.9 UNVERIFIED), NOT_FOUND_IN_SPINACODE: no v3/<dir>/prod/ entry matches react-native-razorpay or aliases (react_native_razorpay) by exact or prefix match at spinacode SHA d1a05a20da5e845a376f317be9d4b7141e57aa9b (377 v3/ directories scanned); v2/services/react-native-razorpay → HTTP 404; root-level react-native-razorpay → HTTP 404; no spinnaker_apps override supplied by caller, NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests, QA_TOOLS_CONFIG_NOT_FOUND: repos/razorpay/qa-tools/contents/modified-coverage/config/react-native-razorpay.yaml?ref=c87bf0edcb0c039fb0e008355e311ec26ba34282 → HTTP 404 Not Found; alias react_native_razorpay.yaml → HTTP 404; no react* file in modified-coverage/config listing, SLIT_COVERAGE_CONFIG_NOT_FOUND: repo slit-coverage.yaml, slit-coverage.yml, .github/workflows/slit-coverage.yaml, .github/workflows/slit-coverage.yml, scripts/slit-sonar.sh → HTTP 404 Not Found at SHA 48f9e09eff8390d5e5523fb175a72fac68dc97ee — no exclusion evidence; no scenario classified NA, E2E_PATH_NOT_FOUND: gh api repos/razorpay/end-to-end-tests/git/trees/57de336bcdf36a31dd8ed8bf918974b32f40b6f6?recursive=1 --jq react.?native path count → {"n":0,"sample":[],"truncated":false}; contents/tests/react-native-razorpay?ref=57de336bcdf36a31dd8ed8bf918974b32f40b6f6 → HTTP 404 Not Found; aliases react_native_razorpay and razorpay-react-native → HTTP 404; no E2E service folder exists — MISSING classifications rest on the service-repo SLIT/test scan, not on this absence alone, GRAPHIFY_UNAVAILABLE: repos/razorpay/react-native-razorpay has no graphify-out/GRAPH_REPORT.md at SHA 48f9e09eff8390d5e5523fb175a72fac68dc97ee → HTTP 404 — fallback scout (CLAUDE.md architecture + full-repo scan at the pinned SHA) used, REPO_SKILL_UNAVAILABLE: no .agents/skills/repo-skill directory at SHA 48f9e09eff8390d5e5523fb175a72fac68dc97ee → HTTP 404 — CLAUDE.md used as the repo knowledge source, QUALITY_ENGINEER_PLUGIN_UNAVAILABLE: quality-engineer plugin not callable in this runtime — Phase 1 used the documented fallback scout (CLAUDE.md architecture + full-repo scan at the pinned SHA), BROWSERSTACK_UNAVAILABLE: no BrowserStack access in this runtime — Phase 2 automation_status mapping skipped; gap source is the Phase 3/4 file scans per skill fallback, CORALOGIX_MCP_MISSING: no Coralogix MCP tools in this runtime — Phase 4 Coralogix log checks replaced by code-path scan (0 error-log statements in library code); Phase 4e coralogix=missing (predicates 1.3 cross-check, 3.5, 8.11 UNVERIFIED), CLUSTER_MCP_MISSING: no k8s MCP tools in this runtime — Phase 4e cluster=missing (predicates 2.9, 4.3, 8.2, 8.7 UNVERIFIED), CLIENT_SDK_CONTEXT: react-native-razorpay is a mobile SDK library distributed via npm/CocoaPods, not a Spinnaker-deployed service — PL/CS/RB carry the 0.5/UNKNOWN NOT_FOUND_IN_SPINACODE defaults and the deploy lane records NOT_FOUND_IN_KUBE_MANIFESTS; SDK runtime telemetry would have to be emitted by the native SDKs (com.razorpay:standard-core / RazorpayCore), not this wrapper |
| Semantic validation | Gate C: no violations |
| Source revision: service_repo | razorpay/react-native-razorpay @ master = 48f9e09eff8390d5e5523fb175a72fac68dc97ee |
| Source revision: end_to_end_tests | razorpay/end-to-end-tests @ master = 57de336bcdf36a31dd8ed8bf918974b32f40b6f6 |
| Source revision: qa_tools | razorpay/qa-tools @ master = c87bf0edcb0c039fb0e008355e311ec26ba34282 |
| Source revision: alert_rules | razorpay/alert-rules @ master = 60fba55c231f0ce5326644ecef2fc58824f26ac3 |
| Source revision: spinacode | razorpay/spinacode @ master = d1a05a20da5e845a376f317be9d4b7141e57aa9b |
| Source revision: kube_manifests | razorpay/kube-manifests @ master = e0359a91f82dd0681766564bf4b0dc94ef03d016 |
| Deploy readiness: rubric revision | 2 |
| Deploy readiness: helm version | v3.16.4+g7877b45 |
| Deploy readiness: charts chosen | N/A |
| Deploy readiness: lane budget | 1200s |
| Deploy readiness: data gaps | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/qs-20261102/react-native-razorpay/checkout/kube-manifests |
