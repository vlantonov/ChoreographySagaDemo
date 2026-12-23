# Live Post-Release Regression Report

## Choreography Saga Demo

| Field | Value |
| --- | --- |
| Project | ChoreographySagaDemo |
| Document type | Live Regression Test Report |
| Author | QA Engineer |
| Date | 2026-12-17 |
| Environment | Docker Compose stack (already running; not rebuilt or torn down) |
| Method | Black-box live drive via Order REST gateway + direct observability API queries |
| Verdict | **CONDITIONAL-PASS** (initial) → **PASS** after the D2/D3/D4 fixes were applied and re-verified live (see §8) |

> Tools used: `curl`, `jq`, `docker compose logs`, `psql` (grpcurl unavailable — REST only).
> One cheap, clearly-correct observability fix was applied and re-verified live (Defect D1);
> all other findings are recorded for the PM to route. No source/business code was changed.

---

## 1. Environment Health (pre-test)

All 13 containers `running`; databases `healthy`:

```
order, payment, inventory, kafka(healthy), orders-db(healthy), payments-db(healthy),
inventory-db(healthy), otel-collector, prometheus, loki, tempo, grafana, promtail
```

Endpoint readiness: Order REST `:8080` up, Prometheus `200`, Grafana `/api/health` ok
(v11.2.0), OTel Collector `/metrics` `200`. Tempo/Loki `/ready` returned `503` during warm-up
but their query APIs served requests correctly throughout the run.

---

## 2. Scenario Results

| # | Scenario | Input | orderId (sagaId) | Final status | trace_id |
| --- | --- | --- | --- | --- | --- |
| 1 | Happy path | SKU-1, qty 1, amount 10.0 | `0f1c3d9e-3bf4-4277-9be4-8293281590f5` | **CONFIRMED** | `b9aecc0581ad3067a551ca4a0325ca9e` |
| 2 | Forced payment failure | SKU-1, qty 1, amount **66.06** | `09ff9c1c-e3d7-469e-b5a3-b6d01b6e2632` | **CANCELLED** | `aa4f10f27156fb1b334103c87a79fd3c` |
| 3 | Forced inventory failure | **SKU-DEADBEEF**, qty 1, amount 10.0 | `c4d28a01-d4ef-4ff5-8deb-fcbf2c0ce69e` | **CANCELLED** | `ae0b0c057a502c46be41d130791f4d9f` |

A second confirmation burst (2× happy, 1× payment-fail, 1× inventory-fail incl.
`a7a1b349-0b0e-4503-b96d-a3701350ea09`) was run to refresh SLI rate windows and re-verify the
alert fix; results were identical.

### 2.1 Happy path (AC-1, AC-2, AC-3)

- Order submitted `PENDING` → polled → **CONFIRMED** on first poll (~1s).
- Payment DB: saga `0f1c…` status `PROCESSED`, amount 10.
- Inventory DB: reservation row for saga `0f1c…` `sku=SKU-1 qty=1 status=RESERVED`.
- Metrics: `saga_terminal_total{outcome="confirmed"}` and `payment_result_total{result="processed"}`
  and `inventory_reserve_total{result="RESERVED"}` all incremented.

### 2.2 Forced payment failure — short compensation (AC-4, AC-5)

Order reached terminal **CANCELLED**. Payment DB: saga `09ff…` status **FAILED** (amount 66.06).
Inventory DB: **no reservation row** for the saga — payment failed before the inventory leg, so
no stock was ever reserved (correct short-circuit compensation). `payment_result_total{result="failed"}`
incremented; `saga_terminal_total{outcome="cancelled"}` incremented.

### 2.3 Forced inventory failure — full reverse chain (AC-4, AC-5, AC-7)

Observed ordered sequence on one trace (`ae0b0c05…`), confirmed in logs across all three services:

```
order created (PENDING)
  -> payment.processed            (payment PROCESSED)
  -> ReserveStock = INSUFFICIENT_STOCK  (inventory C++: "poison SKU forced failure")
  -> inventory.reservation_failed (order -> COMPENSATING)
  -> payment refunded             (payment.refunded; payment -> REFUNDED)
  -> order.cancelled              (order -> CANCELLED; inventory "order.cancelled handled, released=false")
```

Post-compensation state (fully consistent, NFR-1):
- Order: **CANCELLED**
- Payment DB: saga `c4d2…` status **REFUNDED**, outbox rows `PaymentProcessed` + `PaymentRefunded`
  both `PUBLISHED`.
- Inventory DB: **no active reservation** for the saga (reserve never succeeded; nothing to hold).

Timing note (see Defect D5): the **first** inventory-failure saga after a cold stack start took
~2m06s for the refund (one-time Kafka `UNKNOWN_TOPIC_OR_PART` on `inventory.reservation_failed`
at startup → metadata-refresh backoff). The **second** inventory-failure saga compensated in
**~0.3s** (`19:15:36.530` → `19:15:36.828`), confirming steady-state compensation is sub-second
and the saga is functionally correct.

---

## 3. Three-Signal Observability Evidence

### 3.1 Metrics — Prometheus (AC-2, AC-3, AC-7)

SLI series (instant values after the two bursts):

```
saga_terminal_total{outcome="confirmed"}  = 4
saga_terminal_total{outcome="cancelled"}  = 4
payment_result_total{result="processed"}  = 6
payment_result_total{result="failed"}     = 2
payment_result_total{result="refunded"}   = 2
inventory_reserve_total{result="RESERVED"}            = 4
inventory_reserve_total{result="INSUFFICIENT_STOCK"}  = 2
saga_duration_seconds_count                = 4 (confirmed) / 4 (cancelled)
outbox_pending{service_name="order"|"payment"}        = 0
outbox_publish_lag_seconds_count{order}=…, {payment}=…  (present)
reserve_stock_server_duration_seconds_*    = ABSENT  (Defect D2)
```

Note: `outbox_pending` / `outbox_publish_lag_seconds` are emitted by **order** and **payment**
only — **inventory emits neither** (Defect D3).

Alert rules loaded (`GET /api/v1/rules`) — states after load/burst:

| Rule | State | Note |
| --- | --- | --- |
| LowSagaSuccessRate | pending | success 50% < 95% (forced-failure mix) — expected |
| HighCompensationRate | pending | comp rate 50% > 20% — expected (AC-7) |
| HighPaymentFailureRate | pending | ~20% — expected under 66.06 demo |
| HighInventoryReservationFailureRate | **pending (after D1 fix)** | was permanently `inactive` before fix |
| HighSagaLatencyP95 | pending | p95 4.75s, inflated by one cold-start outlier (D5) |
| HighOutboxPublishLagP95 | inactive | lag within 10s threshold |
| HighOutboxBacklog | inactive | backlog 0 |
| HighReserveStockLatencyP95 | **inactive (no data)** | metric absent (D2) |
| OtelCollectorScrapeDown | inactive | collector up |

Firing/pending on the failure/compensation rules is the expected AC-7 signal.

### 3.2 Traces — Tempo (AC-2, AC-6)

`GET /api/traces/{traceId}` for each scenario confirmed a single distributed trace spanning
**all three services**:

```
happy b9aecc05… -> services = inventory, order, payment (5 spans)
pay   aa4f10f2… -> services = inventory, order, payment (4 spans)
inv   ae0b0c05… -> services = inventory, order, payment (8 spans)
```

### 3.3 Logs — Loki, trace↔log correlation (AC-6)

Loki labels include `service` and `service_name`. Querying by a specific trace_id
(`{service=~"order|payment|inventory"} |= "ae0b0c05…"`) returned structured JSON log lines from
**order, payment, and inventory**, each carrying `trace_id` **and** `span_id` — e.g.:

```
[payment]  "payment refunded saga_id=c4d2…"        trace_id=ae0b0c05… span_id=1ba7cc39…
[order]    "event applied" topic=payment.refunded  trace_id=ae0b0c05… span_id=46536bea…
[inventory]"order.cancelled handled" released=false trace_id=ae0b0c05… span_id=2822096b…
```

This is the substrate for one-click trace→log navigation.

### 3.4 Grafana & Dashboards (explicit verification target)

- `GET /api/health` → `{"database":"ok","version":"11.2.0"}`.
- `GET /api/datasources` → **Prometheus**, **Loki**, **Tempo** all provisioned.
- Trace↔log correlation wiring confirmed:
  - Tempo `tracesToLogsV2` → `datasourceUid=loki`, `filterByTraceID=true`.
  - Loki `derivedFields` → `datasourceUid=tempo`, `matcherRegex="\"trace_id\":\"(\\w+)\""`,
    name `TraceID`.
- `GET /api/search?type=dash-db` → **Saga SLO Overview** (`saga-slo`) and
  **Trace & Log Correlation** (`saga-trace-logs`) present.

Dashboard data-path exercised through the Grafana datasource proxy (`/api/datasources/proxy/uid/...`):

| Panel (query) | Result |
| --- | --- |
| Saga success rate | data — 0.5 |
| Compensation rate | data — 0.5 |
| Payment failure rate | data — 0.20 |
| Terminal sagas / payment outcomes / inventory reserve by result | data (non-empty series) |
| Saga end-to-end p95 latency | data — 4.75s |
| Outbox publish-lag p95 (order, payment) | data — 2 series |
| Span request rate (`traces_spanmetrics_calls_total`) | data — 3 series |
| **ReserveStock p95 latency** | **EMPTY — 0 series** (Defect D2) |
| Outbox pending backlog | data — order/payment only (inventory missing, D3) |
| Logs panel `{service="order"}` (Loki proxy) | data — stream returned |

All panels render non-empty **except** ReserveStock p95 (missing metric) and the inventory
series on the two outbox panels (missing inventory outbox metrics).

---

## 4. Acceptance-Criteria Coverage

| AC | Description | Status | Evidence |
| --- | --- | --- | --- |
| AC-1 | Happy path → CONFIRMED | **covered-live** | §2.1 |
| AC-2 | Single trace Order→Payment→Inventory | **covered-live** | §3.2 |
| AC-3 | Metrics reflect success | **covered-live** | §3.1 |
| AC-4 | Forced failure → reverse-order compensation | **covered-live** | §2.2, §2.3 |
| AC-5 | Terminal CANCELLED, no stock, no captured payment | **covered-live** | DB checks §2.2–2.3 |
| AC-6 | Compensation observable in logs + single trace, trace↔log correlation | **covered-live** | §3.2–3.4 |
| AC-7 | Alert/SLO signal reflects elevated compensation/failure | **covered-live** | §3.1 (rules pending), §3.4 |
| AC-8 | Outbox survives crash-before-publish | **covered-by-inspection** | Not killed live; outbox rows `PUBLISHED`, `SKIP LOCKED` relay design, relay unit tests (`relay_test.cpp`, `test_relay.py`) |
| AC-9 | Idempotent redelivery, no duplicate side effects | **covered-by-inspection** | Not replayed live; `processed_messages` tables present, dedup unit tests |
| AC-10 | `docker compose up` full happy + failure run | **covered-live** | Entire regression ran against the Compose stack |
| AC-11 | Helm/K8s deploy | **not-exercised** | No cluster in scope; manifests/chart present by inspection |
| AC-12 | Multi-stage Dockerfile per service | **covered-by-inspection** | Stack runs from built images; Dockerfiles present (not rebuilt this run) |
| AC-13 | Sequence diagram (both paths) | **covered-by-inspection** | `docs/design/sequence-diagram.md` |

Summary: **7 covered-live, 4 covered-by-inspection, 1 not-exercised (AC-11), 1 by-inspection
(AC-12)**. No AC failed.

---

## 5. Defect List

| ID | Severity | Summary | Owning stage | Status |
| --- | --- | --- | --- | --- |
| D1 | Medium | `HighInventoryReservationFailureRate` alert filtered `result="insufficient_stock"` (lowercase) but the Inventory service emits `result="INSUFFICIENT_STOCK"` (uppercase). The alert could **never** fire, leaving the inventory-failure SLO (AC-7) blind. | Observability (QA) | **Fixed by QA & re-verified** — expr now `0.33`, rule moved `inactive`→`pending`. |
| D2 | Medium | `reserve_stock_server_duration_seconds` histogram is **not emitted** by the Inventory (C++) service. SLO dashboard panel "ReserveStock p95 latency" renders empty and alert `HighReserveStockLatencyP95` is permanently `inactive` (no data). Breaks the §9.3 gRPC ReserveStock-latency SLO. | Developer (Inventory) | **Fixed & re-verified live** (§8) — histogram now recorded around the ReserveStock handler; 32 buckets emitted. |
| D3 | Low–Medium | Inventory service emits neither `outbox_pending` nor `outbox_publish_lag_seconds`. Outbox dashboard/alerts cover only order + payment; inventory's relay health is unobserved. | Developer (Inventory) | **Fixed & re-verified live** (§8) — observable gauge wired from the relay; lag histogram now emits for inventory (fetch_pending now selects `created_at`). |
| D4 | Low | Metric label-value **casing inconsistency**: `inventory_reserve_total` uses UPPERCASE `result` values while `payment_result_total`/`saga_terminal_total` use lowercase. D1's fix matched current emission; if casing is standardized, re-sync the alert expr. | Developer/Architect | **Fixed & re-verified live** (§8) — Inventory now emits lowercase `reserved`/`insufficient_stock`; alert reverted to lowercase (supersedes D1's interim uppercase patch). |
| D5 | Low | **First** compensation after a cold stack start is slow (~2m): payment consumer subscribes to `inventory.reservation_failed` before the topic exists (one `UNKNOWN_TOPIC_OR_PART` at startup) → librdkafka metadata-refresh backoff. Steady-state compensation is sub-second (~0.3s). Inflates `saga_duration` p95 and transiently trips `HighSagaLatencyP95`. Eventual consistency is not violated. | Developer/Release | Open (pre-create compensation topics in `kafka-init`, or lower metadata-refresh backoff) |

Non-defect note: `HighPaymentFailureRate` sits right at the 20% boundary under the demo mix —
expected behaviour, not a defect.

---

## 8. Re-verification addendum (post-fix)

After the initial CONDITIONAL-PASS, the Developer fixes for D2/D3/D4 (plus the `db.cpp`
`fetch_pending` `created_at` fix for the inventory publish-lag) were built into the Inventory
image and redeployed, and the stack was re-driven (happy + poison orders). Confirmed live via
Prometheus:

- **D2** — `count(reserve_stock_server_duration_seconds_bucket)` = **32** (was absent).
- **D3** — `outbox_pending{service_name="inventory"}` present; `outbox_publish_lag_seconds_count`
  now reports for **all three** services incl. `inventory` (was order/payment only).
- **D4** — `inventory_reserve_total` now emits `result="reserved"` / `result="insufficient_stock"`
  (lowercase); the `HighInventoryReservationFailureRate` alert was reverted to the lowercase
  value to match (superseding D1's interim uppercase patch).

**Updated verdict: PASS.** All metric-instrumentation defects (D1–D4) are resolved and
confirmed emitting; the SLO dashboard panels and alerts that were blind now have data. D5
(cold-start first-compensation latency) remains an accepted Low startup artifact — correctness is
unaffected; optional future tuning is `kafka-init` topic pre-creation.

### QA change applied (for PM review, not yet committed)

- `observability/prometheus/rules/alerts.yml` — `HighInventoryReservationFailureRate` expr label
  value `insufficient_stock` → `INSUFFICIENT_STOCK` (+ one clarifying comment). Prometheus was
  restarted (single container; stack not torn down) because the `/-/reload` lifecycle endpoint is
  disabled (`403`). Post-fix the rule computes `0.333` and is `pending`.

---

## 6. Verdict — CONDITIONAL-PASS

The core system is **functionally correct and fully observable live**: happy path confirms,
both forced-failure paths (payment-stage short compensation and inventory-stage full reverse
chain) compensate to a consistent terminal state with no residual stock or captured payment, and
all three observability signals (metrics, logs, traces) plus trace↔log correlation are
demonstrable end to end for a single saga. 7 ACs verified live, the rest by inspection; none
failed.

**Conditional** on the open observability-instrumentation defects: the ReserveStock latency SLO
(D2) and inventory outbox metrics (D3) have no data, so those specific SLO panels/alerts are
blind; the metric-casing inconsistency (D4) is the latent cause of the alert bug QA already
fixed (D1); and cold-start compensation latency (D5) is a startup artifact, not a correctness
issue. None of these block the happy/compensation demos.

---

## 7. Handoff → Project Manager

**Verdict: CONDITIONAL-PASS.**

Verified **live**: AC-1..AC-7 and AC-10 — happy path, both compensation paths, DB-level
consistency, and the full three-signal + trace↔log observability stack (Prometheus metrics,
Tempo traces spanning all three services, Loki logs keyed by trace_id, Grafana datasources +
correlation wiring + both dashboards, SLO alert rules loaded and correctly pending/firing on the
forced-failure load).

Verified **by inspection**: AC-8, AC-9, AC-12, AC-13. **Not exercised:** AC-11 (no Kubernetes
cluster in scope).

**Defects to route:**
- D2 (Medium) and D3 (Low–Medium) → **Developer**: add missing Inventory metrics
  (`reserve_stock_server_duration_seconds`, `outbox_pending`, `outbox_publish_lag_seconds`).
- D4 (Low) → **Developer/Architect**: decide canonical metric-label casing; if changed to
  lowercase, re-sync the D1 alert expr.
- D5 (Low) → **Developer/Release**: pre-create compensation topics in `kafka-init` (or tune
  consumer metadata-refresh) to remove the first-compensation cold-start delay.
- D1 (Medium) → **already fixed by QA** in `observability/prometheus/rules/alerts.yml` and
  re-verified live; **please review and include in the next commit** (QA did not commit; the
  change is uncommitted in the working tree, and the running Prometheus container was restarted
  to load it).

The stack was **left running** (not torn down) for any follow-up verification. No commits were
made.
