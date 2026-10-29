## Quality Sentinel — react-native-razorpay — 2026-10-29

### Score Card

| Dimension | Score | Fixed detail |
|---|---|---|
| Test Coverage (TC) | 0.0% | P0: 0 covered, 0 partial, 6 total; P1: 0 covered, 0 partial, 5 total |
| Observability (OB) | 0.0% | COVERED: 0, PARTIAL_DARK: 0, DARK: 11 |
| Pipeline Config (PL) | 50.0% | 0/5 checks passing |
| Canary History (CS) | 50.0% | UNKNOWN; 0 meaningful executions; pass rate N/A |
| Rollback/Hotfix (RB) | 50.0% | UNKNOWN; 0 in 30d |
| Final Score | 20.0% | TC×0.45 + OB×0.15 + PL×0.10 + CS×0.20 + RB×0.10 |
| Verdict | 🔴 RED | deploy overlay: L0 FAIL: 2.3, 2.4, 3.2, 7.2; 6 P0 scenarios MISSING; 6 P0 scenarios DARK; final score below 50% |

DARK modules: android_activity_result_routing, checkout_open_js_to_native, external_wallet_selection_event, ios_checkout_presentation_and_event_chain, js_options_to_native_json_conversion, listener_cleanup_after_terminal_event, native_payload_to_js_conversion, new_old_arch_module_resolution, payment_error_event_delivery, payment_success_event_delivery, silent_failure_null_activity_or_exception
Instability flag: false

---

### Deploy Readiness Header

| Field | Value |
|---|---|
| Rubric | Deploy-Anytime Readiness rev 2 (71 predicates) |
| Tier | T0 |
| Repo SHA | 48f9e09eff8390d5e5523fb175a72fac68dc97ee |
| kube-manifests SHA | deb91be9bd5abb5038bad8ef92c4d2138e51df44 |
| Environments rendered | N/A |
| Charts chosen | N/A |
| Workload types | N/A |
| Access | grafana=ok, coralogix=missing, spinnaker=ok, cluster=missing |
| Telemetry window | 2026-10-22 to 2026-10-29 |
| Eligible level (all predicates) | none |
| Eligible level (AUTO predicates only) | none |
| Pending manual items for next level | 1.4, 1.5, 7.1, 8.1, 8.3 |
| PASS | 0 |
| PARTIAL | 0 |
| FAIL | 13 |
| UNVERIFIED | 58 |
| L0 FAIL | 4 |
| Colour overlay | RED — L0 FAIL: 2.3, 2.4, 3.2, 7.2 |
| Colour exemptions in effect | 2.3-advisory-sentinel (not applied this run) |
| Gate | auto-only: exit 3 — L0 UNVERIFIED (auto-only gate): 1.1, 1.2, 1.3, 1.4, 1.5, 2.1, 2.2, 2.5, 2.10, 4.2, 5.1, 5.2, 5.3, 6.1, 6.2, 6.4, 6.7, 7.3 |

States are reported as counts and a level. No percentage is computed over them: a service with known defects and one nobody has looked at must never look alike.

---

### L0 Failures

| ID | Requirement | Why | Deciding evidence |
|---|---|---|---|
| 2.3 | Automated canary analysis can fail the pipeline | no automated canary analysis stage in the pipeline | mcp__spinnaker-prod__list_service_pipelines(react-native-razorpay, mum-rspl, deploy) -> 403 Forbidden for prod-mum-rspl-react-native-razorpay/pipelineConfigs — no pipeline exists, hence no canary analysis stage of any kind; corroborated NOT_FOUND_IN_SPINACODE (spinacode tree at f2293b7: no v3/ dir matching react-native-razorpay or aliases) |
| 2.4 | Rollback is one action, with a measured time | no one-action rollback pipeline | mcp__spinnaker-prod__list_service_pipelines(react-native-razorpay, mum-rspl, operation_type='all') -> 403 application not found — no rollback pipeline exists to measure |
| 3.2 | One golden-signal dashboard, linked from registry | no golden-signal dashboard found | mcp__grafana__search_dashboards(query='react-native-razorpay') -> 200, body []; search_dashboards(cell=in, query='react-native') -> 200, body [] — no dashboard on any queried cell; no service-registry entry exists to link one (no servicetree.yaml in repo; alert-rules servicetree.yaml has no react-native entry) |
| 7.2 | Config or secret change gates | config and secret changes have no pipeline | mcp__spinnaker-prod__list_service_pipelines(react-native-razorpay, mum-rspl, all) -> 403 application not found — no config/secret pipeline exists (SDK repo has no Spinnaker application); NOT_FOUND_IN_SPINACODE |

---

### Deploy Readiness by Level


#### L0

| ID | Auto | State | Deciding evidence | Adjusted by |
|---|---|---|---|---|
| 1.1 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests | — |
| 1.2 | AUTO | UNVERIFIED | no SIGTERM handler matched; pattern may not fit this codebase — read the entrypoint | — |
| 1.3 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests | — |
| 1.4 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests | — |
| 1.5 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests | — |
| 2.1 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests | — |
| 2.2 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests | — |
| 2.3 | SEMI | FAIL | no automated canary analysis stage in the pipeline | — |
| 2.4 | SEMI | FAIL | no one-action rollback pipeline | — |
| 2.5 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests | — |
| 2.10 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests | — |
| 3.1 | SEMI | UNVERIFIED | missing observation key(s): required_metrics, alert_dashboard_metrics | — |
| 3.2 | SEMI | FAIL | no golden-signal dashboard found | — |
| 3.3 | SEMI | UNVERIFIED | missing observation key(s): thresholds | — |
| 4.1 | SEMI | UNVERIFIED | missing observation key(s): cpu_headroom_cores, mem_headroom_bytes, surge_cpu_cores, surge_mem_bytes | — |
| 4.2 | AUTO | UNVERIFIED | no migration directory found; if this service owns no schema, record that explicitly | — |
| 5.1 | AUTO | UNVERIFIED | no timeout configuration matched | — |
| 5.2 | AUTO | UNVERIFIED | no retry policy matched | — |
| 5.3 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests | — |
| 6.1 | AUTO | UNVERIFIED | no CI configuration found in the repo | — |
| 6.2 | AUTO | UNVERIFIED | no coverage configuration found | — |
| 6.4 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests | — |
| 6.7 | AUTO | UNVERIFIED | no CI configuration found in the repo | — |
| 7.1 | MANUAL | UNVERIFIED | needs a human artifact; none linked for this run | — |
| 7.2 | SEMI | FAIL | config and secret changes have no pipeline | — |
| 7.3 | AUTO | UNVERIFIED | no consumer or cron workload detected; if the service has one, pass --service or check discovery | — |
| 8.1 | MANUAL | UNVERIFIED | needs a human artifact; none linked for this run | — |
| 8.2 | SEMI | UNVERIFIED | cluster access not available (preflight recorded 'missing') | — |
| 8.3 | MANUAL | UNVERIFIED | needs a human artifact; none linked for this run | — |

#### L1

| ID | Auto | State | Deciding evidence | Adjusted by |
|---|---|---|---|---|
| 0.1 | SEMI | FAIL | base-pod deploy is triggered by 'none', not by merge | — |
| 0.2 | SEMI | FAIL | minimum soak 0h over the last 20 promotions is below 48h | — |
| 0.4 | SEMI | FAIL | soak gate sits on 'none', not on the promote-to-prod transition | — |
| 1.6 | SEMI | UNVERIFIED | missing observation key(s): startup_probe_present, startup_budget_seconds, p99_boot_seconds | — |
| 1.7 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests | — |
| 2.6 | AUTO | UNVERIFIED | no feature-flag usage matched | — |
| 3.4 | SEMI | UNVERIFIED | missing observation key(s): annotation_query_present, fields | — |
| 3.5 | SEMI | UNVERIFIED | coralogix access not available (preflight recorded 'missing') | — |
| 3.6 | SEMI | FAIL | no burn-rate alerts defined | — |
| 4.3 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests | — |
| 4.4 | SEMI | UNVERIFIED | missing observation key(s): workloads | — |
| 4.5 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests | — |
| 4.6 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests | — |
| 4.7 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests | — |
| 5.4 | AUTO | UNVERIFIED | no circuit breaker matched | — |
| 6.2b | AUTO | UNVERIFIED | E2E-to-route coverage needs the API surface and the E2E suite compared; not derivable from a pattern match | — |
| 6.3 | AUTO | UNVERIFIED | no CI configuration found in the repo | — |
| 6.5 | AUTO | UNVERIFIED | no CI configuration found in the repo | — |
| 6.6 | MANUAL | UNVERIFIED | needs a human artifact; none linked for this run | — |
| 6.8 | AUTO | FAIL | no lifecycle test found. Nothing in the unit, SLIT or E2E layers ever signals a running process, so shutdown correctness is unverified by construction. | — |
| 7.4 | MANUAL | UNVERIFIED | needs a human artifact; none linked for this run | — |
| 8.4 | MANUAL | UNVERIFIED | needs a human artifact; none linked for this run | — |
| 8.5 | MANUAL | UNVERIFIED | needs a human artifact; none linked for this run | — |
| 8.8 | SEMI | UNVERIFIED | missing observation key(s): overrides | — |
| 8.9 | SEMI | FAIL | override rate is not published | — |
| 8.10 | MANUAL | UNVERIFIED | needs a human artifact; none linked for this run | — |
| 8.12 | AUTO | UNVERIFIED | no declarative freeze control found in the repo | — |

#### L2

| ID | Auto | State | Deciding evidence | Adjusted by |
|---|---|---|---|---|
| 0.3 | SEMI | UNVERIFIED | missing observation key(s): base_env_rps_p50, prod_rps_p50 | — |
| 0.5 | MANUAL | UNVERIFIED | needs a human artifact; none linked for this run | — |
| 1.8 | MANUAL | UNVERIFIED | needs a human artifact; none linked for this run | — |
| 2.7 | SEMI | FAIL | no automated rollback trigger configured | — |
| 2.8 | AUTO | UNVERIFIED | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests | — |
| 2.9 | SEMI | UNVERIFIED | cluster access not available (preflight recorded 'missing') | — |
| 2.11 | SEMI | FAIL | canary does not start on merge | — |
| 3.7 | SEMI | UNVERIFIED | missing observation key(s): differential_alerts | — |
| 3.8 | SEMI | UNVERIFIED | live query not run; n/a access is available so this is runnable | — |
| 4.8 | AUTO | UNVERIFIED | no hot-reload found; a config change may be an unscheduled deploy | — |
| 5.5 | AUTO | UNVERIFIED | no bulkhead/pool partitioning matched | — |
| 5.6 | MANUAL | UNVERIFIED | needs a human artifact; none linked for this run | — |
| 8.6 | SEMI | FAIL | 0 deploys in 28 days | — |
| 8.11 | SEMI | UNVERIFIED | coralogix access not available (preflight recorded 'missing') | — |

#### L3

| ID | Auto | State | Deciding evidence | Adjusted by |
|---|---|---|---|---|
| 8.7 | SEMI | UNVERIFIED | cluster access not available (preflight recorded 'missing') | — |

---

### Not Verified, and Why

This section is mandatory and may not be empty unless every predicate was evaluated. 58 of 71 predicates were not evaluated against a real signal.

| ID | Auto | Reason no signal was read |
|---|---|---|
| 0.3 | SEMI | missing observation key(s): base_env_rps_p50, prod_rps_p50 |
| 0.5 | MANUAL | needs a human artifact; none linked for this run |
| 1.1 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests |
| 1.2 | AUTO | no SIGTERM handler matched; pattern may not fit this codebase — read the entrypoint |
| 1.3 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests |
| 1.4 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests |
| 1.5 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests |
| 1.6 | SEMI | missing observation key(s): startup_probe_present, startup_budget_seconds, p99_boot_seconds |
| 1.7 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests |
| 1.8 | MANUAL | needs a human artifact; none linked for this run |
| 2.1 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests |
| 2.2 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests |
| 2.5 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests |
| 2.6 | AUTO | no feature-flag usage matched |
| 2.8 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests |
| 2.9 | SEMI | cluster access not available (preflight recorded 'missing') |
| 2.10 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests |
| 3.1 | SEMI | missing observation key(s): required_metrics, alert_dashboard_metrics |
| 3.3 | SEMI | missing observation key(s): thresholds |
| 3.4 | SEMI | missing observation key(s): annotation_query_present, fields |
| 3.5 | SEMI | coralogix access not available (preflight recorded 'missing') |
| 3.7 | SEMI | missing observation key(s): differential_alerts |
| 3.8 | SEMI | live query not run; n/a access is available so this is runnable |
| 4.1 | SEMI | missing observation key(s): cpu_headroom_cores, mem_headroom_bytes, surge_cpu_cores, surge_mem_bytes |
| 4.2 | AUTO | no migration directory found; if this service owns no schema, record that explicitly |
| 4.3 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests |
| 4.4 | SEMI | missing observation key(s): workloads |
| 4.5 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests |
| 4.6 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests |
| 4.7 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests |
| 4.8 | AUTO | no hot-reload found; a config change may be an unscheduled deploy |
| 5.1 | AUTO | no timeout configuration matched |
| 5.2 | AUTO | no retry policy matched |
| 5.3 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests |
| 5.4 | AUTO | no circuit breaker matched |
| 5.5 | AUTO | no bulkhead/pool partitioning matched |
| 5.6 | MANUAL | needs a human artifact; none linked for this run |
| 6.1 | AUTO | no CI configuration found in the repo |
| 6.2 | AUTO | no coverage configuration found |
| 6.2b | AUTO | E2E-to-route coverage needs the API surface and the E2E suite compared; not derivable from a pattern match |
| 6.3 | AUTO | no CI configuration found in the repo |
| 6.4 | AUTO | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests |
| 6.5 | AUTO | no CI configuration found in the repo |
| 6.6 | MANUAL | needs a human artifact; none linked for this run |
| 6.7 | AUTO | no CI configuration found in the repo |
| 7.1 | MANUAL | needs a human artifact; none linked for this run |
| 7.3 | AUTO | no consumer or cron workload detected; if the service has one, pass --service or check discovery |
| 7.4 | MANUAL | needs a human artifact; none linked for this run |
| 8.1 | MANUAL | needs a human artifact; none linked for this run |
| 8.2 | SEMI | cluster access not available (preflight recorded 'missing') |
| 8.3 | MANUAL | needs a human artifact; none linked for this run |
| 8.4 | MANUAL | needs a human artifact; none linked for this run |
| 8.5 | MANUAL | needs a human artifact; none linked for this run |
| 8.7 | SEMI | cluster access not available (preflight recorded 'missing') |
| 8.8 | SEMI | missing observation key(s): overrides |
| 8.10 | MANUAL | needs a human artifact; none linked for this run |
| 8.11 | SEMI | coralogix access not available (preflight recorded 'missing') |
| 8.12 | AUTO | no declarative freeze control found in the repo |

---

### P0 Gap Matrix

| Scenario ID | Description | SLIT | E2E | Observability | Status | Evidence |
|---|---|---|---|---|---|---|
| android_activity_result_routing | Android activity-result routing — Checkout.handleActivityResult(RZP_REQUEST_CODE) must reach PaymentResultWithDataListener/ExternalWalletListener in both newarch and oldarch RazorpayModule | ❌ | ❌ | DARK | MISSING | gh api repos/razorpay/react-native-razorpay/git/trees/48f9e09eff8390d5e5523fb175a72fac68dc97ee?recursive=1 --jq slit_go count → {"slit_go":0,"total":312,"truncated":false}; find checkout -name "*test*"/"*Test*"/"*spec*"/"*Spec*" (excl. sampleApps) → only react-native-razorpay.podspec and ios/react-native-razorpay.podspec (CocoaPods specs, not tests) — zero JS/Java/ObjC test files in the library; gh api repos/razorpay/end-to-end-tests/git/trees/db3479a8683760578398315b1b08719099ef3da4?recursive=1 --jq react-native path count → {"n":0,"sample":[],"truncated":false}; contents/tests/react-native-razorpay?ref=db3479a8683760578398315b1b08719099ef3da4 → HTTP/2.0 404 Not Found (aliases react_native_razorpay, razorpay-react-native also 404); scanned android/src/newarch/.../RazorpayModule.java and android/src/oldarch/.../RazorpayModule.java onActivityResult → Checkout.handleActivityResult — no instrumentation test covers result routing |
| checkout_open_js_to_native | Open checkout with merchant options from JS — RazorpayCheckout.open(options) must reach the native checkout (Android CheckoutActivity via OPTIONS intent, iOS Razorpay initWithKey + open:displayController:) | ❌ | ❌ | DARK | MISSING | gh api repos/razorpay/react-native-razorpay/git/trees/48f9e09eff8390d5e5523fb175a72fac68dc97ee?recursive=1 --jq slit_go count → {"slit_go":0,"total":312,"truncated":false}; find checkout -name "*test*"/"*Test*"/"*spec*"/"*Spec*" (excl. sampleApps) → only react-native-razorpay.podspec and ios/react-native-razorpay.podspec (CocoaPods specs, not tests) — zero JS/Java/ObjC test files in the library; gh api repos/razorpay/end-to-end-tests/git/trees/db3479a8683760578398315b1b08719099ef3da4?recursive=1 --jq react-native path count → {"n":0,"sample":[],"truncated":false}; contents/tests/react-native-razorpay?ref=db3479a8683760578398315b1b08719099ef3da4 → HTTP/2.0 404 Not Found (aliases react_native_razorpay, razorpay-react-native also 404); scanned RazorpayCheckout.js (static open → RazorpayCheckoutModule.open), android/src/main/java/com/razorpay/rn/RazorpayModuleImpl.java open() (startActivityForResult with OPTIONS + FRAMEWORK=react_native), ios/RazorpayCheckout.mm RCT_EXPORT_METHOD(open) — no test exercises open/options |
| ios_checkout_presentation_and_event_chain | iOS checkout presentation and event chain — checkout must present on presentedViewController when occupied, and delegate callbacks must flow NSNotification → RCTEventEmitter → JS | ❌ | ❌ | DARK | MISSING | gh api repos/razorpay/react-native-razorpay/git/trees/48f9e09eff8390d5e5523fb175a72fac68dc97ee?recursive=1 --jq slit_go count → {"slit_go":0,"total":312,"truncated":false}; find checkout -name "*test*"/"*Test*"/"*spec*"/"*Spec*" (excl. sampleApps) → only react-native-razorpay.podspec and ios/react-native-razorpay.podspec (CocoaPods specs, not tests) — zero JS/Java/ObjC test files in the library; gh api repos/razorpay/end-to-end-tests/git/trees/db3479a8683760578398315b1b08719099ef3da4?recursive=1 --jq react-native path count → {"n":0,"sample":[],"truncated":false}; contents/tests/react-native-razorpay?ref=db3479a8683760578398315b1b08719099ef3da4 → HTTP/2.0 404 Not Found (aliases react_native_razorpay, razorpay-react-native also 404); scanned ios/RazorpayCheckout.mm (rootViewController.presentedViewController branch) and ios/RazorpayEventEmitter.mm (startObserving/stopObserving NSNotificationCenter) — no test covers the presentation or notification chain |
| new_old_arch_module_resolution | New/old architecture module resolution — isTurboModuleEnabled detection (RN>=0.74 TurboModuleRegistry/nativeFabricUIManager) with fallback to NativeModules must pick the right bridge (regression fixed in #521 fix/new-arch-detection-rn74) | ❌ | ❌ | DARK | MISSING | gh api repos/razorpay/react-native-razorpay/git/trees/48f9e09eff8390d5e5523fb175a72fac68dc97ee?recursive=1 --jq slit_go count → {"slit_go":0,"total":312,"truncated":false}; find checkout -name "*test*"/"*Test*"/"*spec*"/"*Spec*" (excl. sampleApps) → only react-native-razorpay.podspec and ios/react-native-razorpay.podspec (CocoaPods specs, not tests) — zero JS/Java/ObjC test files in the library; gh api repos/razorpay/end-to-end-tests/git/trees/db3479a8683760578398315b1b08719099ef3da4?recursive=1 --jq react-native path count → {"n":0,"sample":[],"truncated":false}; contents/tests/react-native-razorpay?ref=db3479a8683760578398315b1b08719099ef3da4 → HTTP/2.0 404 Not Found (aliases react_native_razorpay, razorpay-react-native also 404); scanned RazorpayCheckout.js isTurboModuleEnabled block and try/catch fallback to NativeModules.RNRazorpayCheckout — no test covers detection/fallback for either architecture |
| payment_error_event_delivery | Payment error delivered to JS — PAYMENT_ERROR event with code/description (and iOS details payload) must reject the promise/callback | ❌ | ❌ | DARK | MISSING | gh api repos/razorpay/react-native-razorpay/git/trees/48f9e09eff8390d5e5523fb175a72fac68dc97ee?recursive=1 --jq slit_go count → {"slit_go":0,"total":312,"truncated":false}; find checkout -name "*test*"/"*Test*"/"*spec*"/"*Spec*" (excl. sampleApps) → only react-native-razorpay.podspec and ios/react-native-razorpay.podspec (CocoaPods specs, not tests) — zero JS/Java/ObjC test files in the library; gh api repos/razorpay/end-to-end-tests/git/trees/db3479a8683760578398315b1b08719099ef3da4?recursive=1 --jq react-native path count → {"n":0,"sample":[],"truncated":false}; contents/tests/react-native-razorpay?ref=db3479a8683760578398315b1b08719099ef3da4 → HTTP/2.0 404 Not Found (aliases react_native_razorpay, razorpay-react-native also 404); scanned RazorpayModuleImpl.onPaymentError (errorParams code+description merged into payment data), ios/RazorpayEventEmitter.mm onPaymentError payload {code, description, details} — no test asserts the error payload path |
| payment_success_event_delivery | Payment success delivered to JS — PAYMENT_SUCCESS event with razorpay_payment_id must resolve the promise/callback and clean up listeners | ❌ | ❌ | DARK | MISSING | gh api repos/razorpay/react-native-razorpay/git/trees/48f9e09eff8390d5e5523fb175a72fac68dc97ee?recursive=1 --jq slit_go count → {"slit_go":0,"total":312,"truncated":false}; find checkout -name "*test*"/"*Test*"/"*spec*"/"*Spec*" (excl. sampleApps) → only react-native-razorpay.podspec and ios/react-native-razorpay.podspec (CocoaPods specs, not tests) — zero JS/Java/ObjC test files in the library; gh api repos/razorpay/end-to-end-tests/git/trees/db3479a8683760578398315b1b08719099ef3da4?recursive=1 --jq react-native path count → {"n":0,"sample":[],"truncated":false}; contents/tests/react-native-razorpay?ref=db3479a8683760578398315b1b08719099ef3da4 → HTTP/2.0 404 Not Found (aliases react_native_razorpay, razorpay-react-native also 404); scanned RazorpayCheckout.js addListener('Razorpay::PAYMENT_SUCCESS'), RazorpayModuleImpl.onPaymentSuccess → sendEvent, ios/RazorpayEventEmitter.mm onPaymentSuccess:andData: → NSNotification — no test asserts the success payload path |

---

### P1 Gap Matrix

| Scenario ID | Description | SLIT | E2E | Observability | Status | Evidence |
|---|---|---|---|---|---|---|
| external_wallet_selection_event | External wallet selection — EXTERNAL_WALLET_SELECTED event with external_wallet name must reach the onExternalWalletSelection callback | ❌ | ❌ | DARK | MISSING | gh api repos/razorpay/react-native-razorpay/git/trees/48f9e09eff8390d5e5523fb175a72fac68dc97ee?recursive=1 --jq slit_go count → {"slit_go":0,"total":312,"truncated":false}; find checkout -name "*test*"/"*Test*"/"*spec*"/"*Spec*" (excl. sampleApps) → only react-native-razorpay.podspec and ios/react-native-razorpay.podspec (CocoaPods specs, not tests) — zero JS/Java/ObjC test files in the library; gh api repos/razorpay/end-to-end-tests/git/trees/db3479a8683760578398315b1b08719099ef3da4?recursive=1 --jq react-native path count → {"n":0,"sample":[],"truncated":false}; contents/tests/react-native-razorpay?ref=db3479a8683760578398315b1b08719099ef3da4 → HTTP/2.0 404 Not Found (aliases react_native_razorpay, razorpay-react-native also 404); scanned RazorpayCheckout.js onExternalWalletSelection, RazorpayModuleImpl.onExternalWalletSelected, ios/RazorpayEventEmitter.mm external_wallet payload key — no test covers wallet selection |
| js_options_to_native_json_conversion | JS options → native JSON conversion — Utils.readableMapToJson/readableArrayToJson must preserve Null/Boolean/Number/String/Map/Array types including nested structures | ❌ | ❌ | DARK | MISSING | gh api repos/razorpay/react-native-razorpay/git/trees/48f9e09eff8390d5e5523fb175a72fac68dc97ee?recursive=1 --jq slit_go count → {"slit_go":0,"total":312,"truncated":false}; find checkout -name "*test*"/"*Test*"/"*spec*"/"*Spec*" (excl. sampleApps) → only react-native-razorpay.podspec and ios/react-native-razorpay.podspec (CocoaPods specs, not tests) — zero JS/Java/ObjC test files in the library; gh api repos/razorpay/end-to-end-tests/git/trees/db3479a8683760578398315b1b08719099ef3da4?recursive=1 --jq react-native path count → {"n":0,"sample":[],"truncated":false}; contents/tests/react-native-razorpay?ref=db3479a8683760578398315b1b08719099ef3da4 → HTTP/2.0 404 Not Found (aliases react_native_razorpay, razorpay-react-native also 404); scanned android/src/main/java/com/razorpay/rn/Utils.java readableMapToJson/readableArrayToJson — no unit/integration test covers conversion fidelity |
| listener_cleanup_after_terminal_event | Listener cleanup — removeSubscriptions() must remove all three event listeners after a terminal event so a second open() does not double-fire callbacks or leak listeners | ❌ | ❌ | DARK | MISSING | gh api repos/razorpay/react-native-razorpay/git/trees/48f9e09eff8390d5e5523fb175a72fac68dc97ee?recursive=1 --jq slit_go count → {"slit_go":0,"total":312,"truncated":false}; find checkout -name "*test*"/"*Test*"/"*spec*"/"*Spec*" (excl. sampleApps) → only react-native-razorpay.podspec and ios/react-native-razorpay.podspec (CocoaPods specs, not tests) — zero JS/Java/ObjC test files in the library; gh api repos/razorpay/end-to-end-tests/git/trees/db3479a8683760578398315b1b08719099ef3da4?recursive=1 --jq react-native path count → {"n":0,"sample":[],"truncated":false}; contents/tests/react-native-razorpay?ref=db3479a8683760578398315b1b08719099ef3da4 → HTTP/2.0 404 Not Found (aliases react_native_razorpay, razorpay-react-native also 404); scanned RazorpayCheckout.js removeSubscriptions + removeAllListeners calls in success/error/wallet handlers — no test covers repeated open() cycles |
| native_payload_to_js_conversion | Native payment data → JS conversion — Utils.jsonToWritableMap/jsonToWritableArray must map JSONObject/JSONArray/NULL back to WritableMap/Array/null | ❌ | ❌ | DARK | MISSING | gh api repos/razorpay/react-native-razorpay/git/trees/48f9e09eff8390d5e5523fb175a72fac68dc97ee?recursive=1 --jq slit_go count → {"slit_go":0,"total":312,"truncated":false}; find checkout -name "*test*"/"*Test*"/"*spec*"/"*Spec*" (excl. sampleApps) → only react-native-razorpay.podspec and ios/react-native-razorpay.podspec (CocoaPods specs, not tests) — zero JS/Java/ObjC test files in the library; gh api repos/razorpay/end-to-end-tests/git/trees/db3479a8683760578398315b1b08719099ef3da4?recursive=1 --jq react-native path count → {"n":0,"sample":[],"truncated":false}; contents/tests/react-native-razorpay?ref=db3479a8683760578398315b1b08719099ef3da4 → HTTP/2.0 404 Not Found (aliases react_native_razorpay, razorpay-react-native also 404); scanned Utils.java jsonToWritableMap/jsonToWritableArray (empty catch: 'Fail silently') — no test covers the return conversion |
| silent_failure_null_activity_or_exception | Silent failure handling — open() returns silently when currentActivity is null or options conversion throws ('Silently fail as per original implementation'); merchant apps get no signal | ❌ | ❌ | DARK | MISSING | gh api repos/razorpay/react-native-razorpay/git/trees/48f9e09eff8390d5e5523fb175a72fac68dc97ee?recursive=1 --jq slit_go count → {"slit_go":0,"total":312,"truncated":false}; find checkout -name "*test*"/"*Test*"/"*spec*"/"*Spec*" (excl. sampleApps) → only react-native-razorpay.podspec and ios/react-native-razorpay.podspec (CocoaPods specs, not tests) — zero JS/Java/ObjC test files in the library; gh api repos/razorpay/end-to-end-tests/git/trees/db3479a8683760578398315b1b08719099ef3da4?recursive=1 --jq react-native path count → {"n":0,"sample":[],"truncated":false}; contents/tests/react-native-razorpay?ref=db3479a8683760578398315b1b08719099ef3da4 → HTTP/2.0 404 Not Found (aliases react_native_razorpay, razorpay-react-native also 404); scanned RazorpayModuleImpl.open() null-activity return and empty catch blocks — no test covers the null-activity or conversion-exception path |

---

### Covered Modules

| Module | SLIT files | E2E tests | Verdict |
|---|---|---|---|
| No fully covered modules returned | N/A | N/A | N/A |

---

### Missing Metrics

| Flow | Metric evidence | Suggested PromQL | Alert threshold |
|---|---|---|---|
| android_activity_result_routing | grep -rn "NewCounterVec\|NewGaugeVec\|NewHistogramVec\|prometheus" over android/src, ios/, src/, RazorpayCheckout.js → no matches; mcp__grafana__list_metric_names(cell=in, datasource_uid=000000002, match='react_native') → {"status":"success","isPartial":false,"data":[]} (same for 'reactnative' and Victoria Metrics uid 000000026) — no metric coverage for this flow. Note: react-native-razorpay is a client SDK; any runtime telemetry would have to be emitted by the native SDKs (com.razorpay:standard-core / RazorpayCore), not this wrapper, and none is visible here. | N/A | N/A |
| checkout_open_js_to_native | grep -rn "NewCounterVec\|NewGaugeVec\|NewHistogramVec\|prometheus" over android/src, ios/, src/, RazorpayCheckout.js → no matches; mcp__grafana__list_metric_names(cell=in, datasource_uid=000000002, match='react_native') → {"status":"success","isPartial":false,"data":[]} (same for 'reactnative' and Victoria Metrics uid 000000026) — no metric coverage for this flow. Note: react-native-razorpay is a client SDK; any runtime telemetry would have to be emitted by the native SDKs (com.razorpay:standard-core / RazorpayCore), not this wrapper, and none is visible here. | N/A | N/A |
| external_wallet_selection_event | grep -rn "NewCounterVec\|NewGaugeVec\|NewHistogramVec\|prometheus" over android/src, ios/, src/, RazorpayCheckout.js → no matches; mcp__grafana__list_metric_names(cell=in, datasource_uid=000000002, match='react_native') → {"status":"success","isPartial":false,"data":[]} (same for 'reactnative' and Victoria Metrics uid 000000026) — no metric coverage for this flow. Note: react-native-razorpay is a client SDK; any runtime telemetry would have to be emitted by the native SDKs (com.razorpay:standard-core / RazorpayCore), not this wrapper, and none is visible here. | N/A | N/A |
| ios_checkout_presentation_and_event_chain | grep -rn "NewCounterVec\|NewGaugeVec\|NewHistogramVec\|prometheus" over android/src, ios/, src/, RazorpayCheckout.js → no matches; mcp__grafana__list_metric_names(cell=in, datasource_uid=000000002, match='react_native') → {"status":"success","isPartial":false,"data":[]} (same for 'reactnative' and Victoria Metrics uid 000000026) — no metric coverage for this flow. Note: react-native-razorpay is a client SDK; any runtime telemetry would have to be emitted by the native SDKs (com.razorpay:standard-core / RazorpayCore), not this wrapper, and none is visible here. | N/A | N/A |
| js_options_to_native_json_conversion | grep -rn "NewCounterVec\|NewGaugeVec\|NewHistogramVec\|prometheus" over android/src, ios/, src/, RazorpayCheckout.js → no matches; mcp__grafana__list_metric_names(cell=in, datasource_uid=000000002, match='react_native') → {"status":"success","isPartial":false,"data":[]} (same for 'reactnative' and Victoria Metrics uid 000000026) — no metric coverage for this flow. Note: react-native-razorpay is a client SDK; any runtime telemetry would have to be emitted by the native SDKs (com.razorpay:standard-core / RazorpayCore), not this wrapper, and none is visible here. | N/A | N/A |
| listener_cleanup_after_terminal_event | grep -rn "NewCounterVec\|NewGaugeVec\|NewHistogramVec\|prometheus" over android/src, ios/, src/, RazorpayCheckout.js → no matches; mcp__grafana__list_metric_names(cell=in, datasource_uid=000000002, match='react_native') → {"status":"success","isPartial":false,"data":[]} (same for 'reactnative' and Victoria Metrics uid 000000026) — no metric coverage for this flow. Note: react-native-razorpay is a client SDK; any runtime telemetry would have to be emitted by the native SDKs (com.razorpay:standard-core / RazorpayCore), not this wrapper, and none is visible here. | N/A | N/A |
| native_payload_to_js_conversion | grep -rn "NewCounterVec\|NewGaugeVec\|NewHistogramVec\|prometheus" over android/src, ios/, src/, RazorpayCheckout.js → no matches; mcp__grafana__list_metric_names(cell=in, datasource_uid=000000002, match='react_native') → {"status":"success","isPartial":false,"data":[]} (same for 'reactnative' and Victoria Metrics uid 000000026) — no metric coverage for this flow. Note: react-native-razorpay is a client SDK; any runtime telemetry would have to be emitted by the native SDKs (com.razorpay:standard-core / RazorpayCore), not this wrapper, and none is visible here. | N/A | N/A |
| new_old_arch_module_resolution | grep -rn "NewCounterVec\|NewGaugeVec\|NewHistogramVec\|prometheus" over android/src, ios/, src/, RazorpayCheckout.js → no matches; mcp__grafana__list_metric_names(cell=in, datasource_uid=000000002, match='react_native') → {"status":"success","isPartial":false,"data":[]} (same for 'reactnative' and Victoria Metrics uid 000000026) — no metric coverage for this flow. Note: react-native-razorpay is a client SDK; any runtime telemetry would have to be emitted by the native SDKs (com.razorpay:standard-core / RazorpayCore), not this wrapper, and none is visible here. | N/A | N/A |
| payment_error_event_delivery | grep -rn "NewCounterVec\|NewGaugeVec\|NewHistogramVec\|prometheus" over android/src, ios/, src/, RazorpayCheckout.js → no matches; mcp__grafana__list_metric_names(cell=in, datasource_uid=000000002, match='react_native') → {"status":"success","isPartial":false,"data":[]} (same for 'reactnative' and Victoria Metrics uid 000000026) — no metric coverage for this flow. Note: react-native-razorpay is a client SDK; any runtime telemetry would have to be emitted by the native SDKs (com.razorpay:standard-core / RazorpayCore), not this wrapper, and none is visible here. | N/A | N/A |
| payment_success_event_delivery | grep -rn "NewCounterVec\|NewGaugeVec\|NewHistogramVec\|prometheus" over android/src, ios/, src/, RazorpayCheckout.js → no matches; mcp__grafana__list_metric_names(cell=in, datasource_uid=000000002, match='react_native') → {"status":"success","isPartial":false,"data":[]} (same for 'reactnative' and Victoria Metrics uid 000000026) — no metric coverage for this flow. Note: react-native-razorpay is a client SDK; any runtime telemetry would have to be emitted by the native SDKs (com.razorpay:standard-core / RazorpayCore), not this wrapper, and none is visible here. | N/A | N/A |
| silent_failure_null_activity_or_exception | grep -rn "NewCounterVec\|NewGaugeVec\|NewHistogramVec\|prometheus" over android/src, ios/, src/, RazorpayCheckout.js → no matches; mcp__grafana__list_metric_names(cell=in, datasource_uid=000000002, match='react_native') → {"status":"success","isPartial":false,"data":[]} (same for 'reactnative' and Victoria Metrics uid 000000026) — no metric coverage for this flow. Note: react-native-razorpay is a client SDK; any runtime telemetry would have to be emitted by the native SDKs (com.razorpay:standard-core / RazorpayCore), not this wrapper, and none is visible here. | N/A | N/A |

---

### Missing Alerts

| Flow | Alert file checked | Gap |
|---|---|---|
| android_activity_result_routing | gh api repos/razorpay/alert-rules/contents/rules/prod-rules?ref=3227d66ec93ccf2bf17eb4e03f5f80a9b7189b3d --jq .[].name \| grep -ci react → 0 — no alert file for react-native-razorpay in rules/prod-rules; mcp__grafana__search_dashboards(query="react-native-razorpay") → 200, body [] — no dashboard, no alert | MISSING |
| checkout_open_js_to_native | gh api repos/razorpay/alert-rules/contents/rules/prod-rules?ref=3227d66ec93ccf2bf17eb4e03f5f80a9b7189b3d --jq .[].name \| grep -ci react → 0 — no alert file for react-native-razorpay in rules/prod-rules; mcp__grafana__search_dashboards(query="react-native-razorpay") → 200, body [] — no dashboard, no alert | MISSING |
| external_wallet_selection_event | gh api repos/razorpay/alert-rules/contents/rules/prod-rules?ref=3227d66ec93ccf2bf17eb4e03f5f80a9b7189b3d --jq .[].name \| grep -ci react → 0 — no alert file for react-native-razorpay in rules/prod-rules; mcp__grafana__search_dashboards(query="react-native-razorpay") → 200, body [] — no dashboard, no alert | MISSING |
| ios_checkout_presentation_and_event_chain | gh api repos/razorpay/alert-rules/contents/rules/prod-rules?ref=3227d66ec93ccf2bf17eb4e03f5f80a9b7189b3d --jq .[].name \| grep -ci react → 0 — no alert file for react-native-razorpay in rules/prod-rules; mcp__grafana__search_dashboards(query="react-native-razorpay") → 200, body [] — no dashboard, no alert | MISSING |
| js_options_to_native_json_conversion | gh api repos/razorpay/alert-rules/contents/rules/prod-rules?ref=3227d66ec93ccf2bf17eb4e03f5f80a9b7189b3d --jq .[].name \| grep -ci react → 0 — no alert file for react-native-razorpay in rules/prod-rules; mcp__grafana__search_dashboards(query="react-native-razorpay") → 200, body [] — no dashboard, no alert | MISSING |
| listener_cleanup_after_terminal_event | gh api repos/razorpay/alert-rules/contents/rules/prod-rules?ref=3227d66ec93ccf2bf17eb4e03f5f80a9b7189b3d --jq .[].name \| grep -ci react → 0 — no alert file for react-native-razorpay in rules/prod-rules; mcp__grafana__search_dashboards(query="react-native-razorpay") → 200, body [] — no dashboard, no alert | MISSING |
| native_payload_to_js_conversion | gh api repos/razorpay/alert-rules/contents/rules/prod-rules?ref=3227d66ec93ccf2bf17eb4e03f5f80a9b7189b3d --jq .[].name \| grep -ci react → 0 — no alert file for react-native-razorpay in rules/prod-rules; mcp__grafana__search_dashboards(query="react-native-razorpay") → 200, body [] — no dashboard, no alert | MISSING |
| new_old_arch_module_resolution | gh api repos/razorpay/alert-rules/contents/rules/prod-rules?ref=3227d66ec93ccf2bf17eb4e03f5f80a9b7189b3d --jq .[].name \| grep -ci react → 0 — no alert file for react-native-razorpay in rules/prod-rules; mcp__grafana__search_dashboards(query="react-native-razorpay") → 200, body [] — no dashboard, no alert | MISSING |
| payment_error_event_delivery | gh api repos/razorpay/alert-rules/contents/rules/prod-rules?ref=3227d66ec93ccf2bf17eb4e03f5f80a9b7189b3d --jq .[].name \| grep -ci react → 0 — no alert file for react-native-razorpay in rules/prod-rules; mcp__grafana__search_dashboards(query="react-native-razorpay") → 200, body [] — no dashboard, no alert | MISSING |
| payment_success_event_delivery | gh api repos/razorpay/alert-rules/contents/rules/prod-rules?ref=3227d66ec93ccf2bf17eb4e03f5f80a9b7189b3d --jq .[].name \| grep -ci react → 0 — no alert file for react-native-razorpay in rules/prod-rules; mcp__grafana__search_dashboards(query="react-native-razorpay") → 200, body [] — no dashboard, no alert | MISSING |
| silent_failure_null_activity_or_exception | gh api repos/razorpay/alert-rules/contents/rules/prod-rules?ref=3227d66ec93ccf2bf17eb4e03f5f80a9b7189b3d --jq .[].name \| grep -ci react → 0 — no alert file for react-native-razorpay in rules/prod-rules; mcp__grafana__search_dashboards(query="react-native-razorpay") → 200, body [] — no dashboard, no alert | MISSING |

---

### Deployment Pipeline Audit

| Check | Status | Detail | Source |
|---|---|---|---|
| Canary steps | UNKNOWN | No Spinnaker application exists for react-native-razorpay — zero pipelines of any generation to audit (NOT_FOUND_IN_SPINACODE) | spinnaker_manifest /tmp/qs-spinnaker-manifest-react-native-razorpay.json (pipeline_generation=UNKNOWN, applications=[]); mcp__spinnaker-prod__list_service_pipelines(service_name="react-native-razorpay", region="mum-rspl", operation_type="deploy") → 403 Client Error: Forbidden for url: https://deploy-api-in.razorpay.com/applications/prod-mum-rspl-react-native-razorpay/pipelineConfigs |
| Timing | UNKNOWN | No canary pipeline exists — canary lifetime/wait stages cannot be evaluated | spinnaker_manifest /tmp/qs-spinnaker-manifest-react-native-razorpay.json (pipeline_generation=UNKNOWN, applications=[]); mcp__spinnaker-prod__list_service_pipelines(service_name="react-native-razorpay", region="mum-rspl", operation_type="deploy") → 403 Client Error: Forbidden for url: https://deploy-api-in.razorpay.com/applications/prod-mum-rspl-react-native-razorpay/pipelineConfigs |
| Sentinel wired | UNKNOWN | No pipeline exists — no stage list to check for slash-run/slash-task/canary-sentinel wiring | spinnaker_manifest /tmp/qs-spinnaker-manifest-react-native-razorpay.json (pipeline_generation=UNKNOWN, applications=[]); mcp__spinnaker-prod__list_service_pipelines(service_name="react-native-razorpay", region="mum-rspl", operation_type="deploy") → 403 Client Error: Forbidden for url: https://deploy-api-in.razorpay.com/applications/prod-mum-rspl-react-native-razorpay/pipelineConfigs |
| Worker canary | NA | no worker manifests found — react-native-razorpay has no manifests in kube-manifests at all | gh api repos/razorpay/kube-manifests/contents/react-native-razorpay?ref=deb91be9bd5abb5038bad8ef92c4d2138e51df44 → HTTP/2.0 404 Not Found |
| Metric guardrails | UNKNOWN | canary-config.json absent in service repo root and no spinacode v3 directory exists for the canary-config fallback | gh api repos/razorpay/react-native-razorpay/contents/canary-config.json?ref=48f9e09eff8390d5e5523fb175a72fac68dc97ee → HTTP/2.0 404 Not Found; spinacode tree at f2293b78665490311a5c1b1f104608a8a2d0d87d has no v3/<dir> for react-native-razorpay (NOT_FOUND_IN_SPINACODE) |
| Pipeline generation | UNKNOWN | N/A | N/A |
| Pipeline verdict | LEGACY_UNSCORED | N/A | N/A |

Note: PL scores presence; predicate 2.3 scores enforcement. Where they differ on the canary sentinel, 2.3 is the deploy-anytime reading and PL records the current advisory policy. See Deploy Readiness by Level for the predicate verdicts.

---

### Canary Execution History

| Field | Value |
|---|---|
| Aggregation status | NO_MEANINGFUL_EXECUTIONS |
| Meaningful executions | 0 |
| Ignored executions | 0 |
| Cumulative CS label | UNKNOWN |
| Cumulative CS score | 0.5 |
| Recent pass rate | N/A |
| Aggregation evidence | Zero meaningful executions: no Spinnaker application exists for react-native-razorpay. mcp__spinnaker-prod__list_service_pipelines(service_name="react-native-razorpay", region="mum-rspl", operation_type="deploy") → 403 Client Error: Forbidden for url: https://deploy-api-in.razorpay.com/applications/prod-mum-rspl-react-native-razorpay/pipelineConfigs; spinacode tree at SHA f2293b78665490311a5c1b1f104608a8a2d0d87d has no v3/<dir>/prod/ entry (NOT_FOUND_IN_SPINACODE). cs_score=0.5/UNKNOWN is the neutral no-data fallback, not an observed stability score. |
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
| Evidence | No rollback/hotfix executions could be counted: no Spinnaker application exists for react-native-razorpay. mcp__spinnaker-prod__list_service_pipelines(service_name="react-native-razorpay", region="mum-rspl", operation_type="deploy") → 403 Client Error: Forbidden for url: https://deploy-api-in.razorpay.com/applications/prod-mum-rspl-react-native-razorpay/pipelineConfigs; NOT_FOUND_IN_SPINACODE at spinacode SHA f2293b78665490311a5c1b1f104608a8a2d0d87d. rb_score=0.5/UNKNOWN is the unavailable-data fallback, not an observed churn score; the SDK ships as npm/CocoaPods releases outside Spinnaker. |
| Applications checked | N/A |

---

### Prioritized Action Items

| Priority | Type | Target | Action | Source |
|---|---|---|---|---|
| P0 | TEST_GAP | android_activity_result_routing | Add SLIT for Android activity-result routing — Checkout.handleActivityResult(RZP_REQUEST_CODE) must reach PaymentResultWithDataListener/ExternalWalletListener in both newarch and oldarch RazorpayModule | Phase 3 — gap_detail |
| P0 | TEST_GAP | checkout_open_js_to_native | Add E2E for Open checkout with merchant options from JS — RazorpayCheckout.open(options) must reach the native checkout (Android CheckoutActivity via OPTIONS intent, iOS Razorpay initWithKey + open:displayController:) | Phase 3 — gap_detail |
| P0 | TEST_GAP | ios_checkout_presentation_and_event_chain | Add SLIT for iOS checkout presentation and event chain — checkout must present on presentedViewController when occupied, and delegate callbacks must flow NSNotification → RCTEventEmitter → JS | Phase 3 — gap_detail |
| P0 | TEST_GAP | new_old_arch_module_resolution | Add SLIT for New/old architecture module resolution — isTurboModuleEnabled detection (RN>=0.74 TurboModuleRegistry/nativeFabricUIManager) with fallback to NativeModules must pick the right bridge (regression fixed in #521 fix/new-arch-detection-rn74) | Phase 3 — gap_detail |
| P0 | TEST_GAP | payment_error_event_delivery | Add E2E for Payment error delivered to JS — PAYMENT_ERROR event with code/description (and iOS details payload) must reject the promise/callback | Phase 3 — gap_detail |
| P0 | DEPLOY | 2.3 | Fix 2.3 (Automated canary analysis can fail the pipeline): no automated canary analysis stage in the pipeline | Phase 4e — verdicts.2.3.why |
| P0 | DEPLOY | 2.4 | Fix 2.4 (Rollback is one action, with a measured time): no one-action rollback pipeline | Phase 4e — verdicts.2.4.why |
| P0 | DEPLOY | 3.2 | Fix 3.2 (One golden-signal dashboard, linked from registry): no golden-signal dashboard found | Phase 4e — verdicts.3.2.why |
| P0 | DEPLOY | 7.2 | Fix 7.2 (Config or secret change gates): config and secret changes have no pipeline | Phase 4e — verdicts.7.2.why |
| P1 | TEST_GAP | external_wallet_selection_event | Add E2E for External wallet selection — EXTERNAL_WALLET_SELECTED event with external_wallet name must reach the onExternalWalletSelection callback | Phase 3 — gap_detail |
| P1 | TEST_GAP | js_options_to_native_json_conversion | Add SLIT for JS options → native JSON conversion — Utils.readableMapToJson/readableArrayToJson must preserve Null/Boolean/Number/String/Map/Array types including nested structures | Phase 3 — gap_detail |
| P1 | TEST_GAP | listener_cleanup_after_terminal_event | Add SLIT for Listener cleanup — removeSubscriptions() must remove all three event listeners after a terminal event so a second open() does not double-fire callbacks or leak listeners | Phase 3 — gap_detail |
| P1 | TEST_GAP | native_payload_to_js_conversion | Add SLIT for Native payment data → JS conversion — Utils.jsonToWritableMap/jsonToWritableArray must map JSONObject/JSONArray/NULL back to WritableMap/Array/null | Phase 3 — gap_detail |
| P1 | TEST_GAP | silent_failure_null_activity_or_exception | Add SLIT for Silent failure handling — open() returns silently when currentActivity is null or options conversion throws ('Silently fail as per original implementation'); merchant apps get no signal | Phase 3 — gap_detail |
| P1 | DEPLOY | 0.1 | Fix 0.1 (Every merged commit reaches base pods without a human): base-pod deploy is triggered by 'none', not by merge | Phase 4e — verdicts.0.1.why |
| P1 | DEPLOY | 0.2 | Fix 0.2 (A commit soaks on base pods before promotion): minimum soak 0h over the last 20 promotions is below 48h | Phase 4e — verdicts.0.2.why |
| P1 | DEPLOY | 0.4 | Fix 0.4 (Soak gates promotion, not merge; hotfix can skip): soak gate sits on 'none', not on the promote-to-prod transition | Phase 4e — verdicts.0.4.why |
| P1 | DEPLOY | 3.6 | Fix 3.6 (Burn-rate alerts exist and are switched on): no burn-rate alerts defined | Phase 4e — verdicts.3.6.why |
| P1 | DEPLOY | 6.8 | Fix 6.8 (A lifecycle test exists): no lifecycle test found. Nothing in the unit, SLIT or E2E layers ever signals a running process, so shutdown correctness is unverified by construction. | Phase 4e — verdicts.6.8.why |

---

### Appendix

| Field | Value |
|---|---|
| Graphify communities | fallback: repo-skill + CLAUDE.md — AST unavailable (no graphify-out/GRAPH_REPORT.md; no .agents/skills/repo-skill) |
| Scenario source | fallback scout — CLAUDE.md three-layer bridge architecture + full-repo scan at pinned SHA 48f9e09 (quality-engineer plugin CLI unavailable) |
| Scenario IDs | android_activity_result_routing, checkout_open_js_to_native, external_wallet_selection_event, ios_checkout_presentation_and_event_chain, js_options_to_native_json_conversion, listener_cleanup_after_terminal_event, native_payload_to_js_conversion, new_old_arch_module_resolution, payment_error_event_delivery, payment_success_event_delivery, silent_failure_null_activity_or_exception |
| Data gaps | NOT_FOUND_IN_SPINACODE: no v3/<dir>/prod/ entry matches react-native-razorpay or aliases (react_native_razorpay) by exact or prefix match at spinacode SHA f2293b78665490311a5c1b1f104608a8a2d0d87d; v2/services/react-native-razorpay -> HTTP 404; root-level react-native-razorpay -> HTTP 404; no spinnaker_apps override supplied by caller. Corroborated by Spinnaker MCP: list_service_pipelines(react-native-razorpay, mum-rspl, deploy) -> 403 Forbidden for prod-mum-rspl-react-native-razorpay/pipelineConfigs (application does not exist; server itself is reachable — pg-router probe returned status=ok)., NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests, QA_TOOLS_CONFIG_NOT_FOUND: repos/razorpay/qa-tools/contents/modified-coverage/config/react-native-razorpay.yaml?ref=c55a5f90737688f4d01edcd167c5a77e6ebd9076 → HTTP/2.0 404 Not Found; alias react_native_razorpay.yaml → HTTP/2.0 404; no react* file in modified-coverage/config listing, SLIT_COVERAGE_CONFIG_NOT_FOUND: repo slit-coverage.yaml, slit-coverage.yml, .github/workflows/slit-coverage.yaml, .github/workflows/slit-coverage.yml, scripts/slit-sonar.sh → HTTP/2.0 404 Not Found at SHA 48f9e09eff8390d5e5523fb175a72fac68dc97ee — no exclusion evidence; no scenario classified NA, E2E_PATH_NOT_FOUND: gh api repos/razorpay/end-to-end-tests/contents/tests/react-native-razorpay?ref=db3479a8683760578398315b1b08719099ef3da4 → HTTP/2.0 404 Not Found; aliases react_native_razorpay and razorpay-react-native → HTTP/2.0 404; full recursive tree scan at db3479a8683760578398315b1b08719099ef3da4 (truncated=false) → 0 paths matching react.?native — no E2E service folder exists; MISSING classifications rest on the service-repo SLIT/test scan, not on this absence alone, GRAPHIFY_UNAVAILABLE: repos/razorpay/react-native-razorpay has no graphify-out/GRAPH_REPORT.md at SHA 48f9e09eff8390d5e5523fb175a72fac68dc97ee — fallback repo-skill + CLAUDE.md used, REPO_SKILL_UNAVAILABLE: no .agents/skills/repo-skill directory at SHA 48f9e09eff8390d5e5523fb175a72fac68dc97ee — CLAUDE.md used as the repo knowledge source, QUALITY_ENGINEER_PLUGIN_UNAVAILABLE: quality-engineer plugin CLI not present in this runtime — Phase 1 used the documented fallback scout (CLAUDE.md architecture + full-repo scan at the pinned SHA), BROWSERSTACK_UNAVAILABLE: no BrowserStack access in this runtime — Phase 2 automation_status mapping skipped; gap source is the Phase 3/4 file scans per skill fallback, CORALOGIX_MCP_MISSING: no Coralogix MCP tools in this runtime — Phase 4e coralogix=missing (predicates 1.3 cross-check, 3.5, 3.8, 8.11 UNVERIFIED); Phase 4 Coralogix log checks replaced by code-path scan, CLUSTER_MCP_MISSING: no k8s MCP tools in this runtime — Phase 4e cluster=missing (predicates 2.9, 4.3, 8.2, 8.7 UNVERIFIED), CLIENT_SDK_CONTEXT: react-native-razorpay is a mobile SDK library distributed via npm/CocoaPods, not a Spinnaker-deployed service — PL/CS/RB carry the 0.5/UNKNOWN NOT_FOUND_IN_SPINACODE defaults and the deploy lane records NOT_FOUND_IN_KUBE_MANIFESTS; SDK runtime telemetry would have to be emitted by the native SDKs (com.razorpay:standard-core / RazorpayCore), not this wrapper |
| Semantic validation | Gate C: no violations |
| Source revision: service_repo | razorpay/react-native-razorpay @ master = 48f9e09eff8390d5e5523fb175a72fac68dc97ee |
| Source revision: end_to_end_tests | razorpay/end-to-end-tests @ master = db3479a8683760578398315b1b08719099ef3da4 |
| Source revision: qa_tools | razorpay/qa-tools @ master = c55a5f90737688f4d01edcd167c5a77e6ebd9076 |
| Source revision: alert_rules | razorpay/alert-rules @ master = 3227d66ec93ccf2bf17eb4e03f5f80a9b7189b3d |
| Source revision: spinacode | razorpay/spinacode @ master = f2293b78665490311a5c1b1f104608a8a2d0d87d |
| Source revision: kube_manifests | razorpay/kube-manifests @ master = deb91be9bd5abb5038bad8ef92c4d2138e51df44 |
| Deploy readiness: rubric revision | 2 |
| Deploy readiness: helm version | v3.16.4+g7877b45 |
| Deploy readiness: charts chosen | N/A |
| Deploy readiness: lane budget | 1200s |
| Deploy readiness: data gaps | NOT_FOUND_IN_KUBE_MANIFESTS: discover.py found no chart or values for react-native-razorpay under /tmp/quality-sentinel/rnraz-20261029/react-native-razorpay/checkout/kube-manifests |
