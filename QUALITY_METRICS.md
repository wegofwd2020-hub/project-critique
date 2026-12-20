# Application quality metrics — reference

A generic reference for how the four-lens critiques quantify quality. It defines the
metrics, says which lens each one belongs to, and says which of them the portfolio can
measure today. It contains no product numbers; those live in the per-product docs.

Source: a general checklist of application quality metrics (Gemini chat export,
2026-12-19, kept outside the repo). The definitions below are restated in our own words
and tightened where the checklist was vague. The checklist gives no thresholds and no
measurement method, so those are added here where the portfolio needs them.

## Principle

Do not report all metrics. Pick one or two **North Star** metrics per category, and
enforce them as gates (CI or deploy checks) or as SLOs (production dashboards). A metric
nobody gates on is a report, not a quality control.

A metric is only comparable across products if its definition is fixed. Each entry
below states the definition we use.

## The five categories and their metrics

### 1. Reliability and availability — lens: *critique*, *practices*

| Metric | Definition we use | Applies when |
|---|---|---|
| Availability | % of time the service answers its health check, measured from outside. 99.9% ≈ 8.76 h downtime/yr. | Deployed service |
| Error rate | % of requests returning 5xx or unhandled exceptions, over a window. | Deployed service with logs |
| MTTR (recovery) | Mean time from incident start to service restored. | Has an incident history |
| MTBF | Mean operating time between failures. Low data volume makes it unreliable. | Long production history only |
| Crash-free sessions | % of client sessions without a crash. | Mobile or desktop client shipped |

### 2. Performance and efficiency — lens: *critique*, *cost* (private)

| Metric | Definition we use | Applies when |
|---|---|---|
| Latency p50 / p95 / p99 | Response-time percentiles. Averages hide tail latency, so report p95 and p99. | Request-serving service |
| Throughput | Requests or transactions per second under a stated load. | Load-tested only |
| Apdex | Score 0–1: share of requests under T (satisfied), under 4T (tolerating), over 4T (frustrated). T must be stated. | Interactive service |
| Unit cost | Infrastructure cost per 1,000 requests or per active user. The figure belongs in the private `-cost.md`, never here. | Billed infrastructure |

### 3. Code and engineering quality — lens: *development-pattern*

| Metric | Definition we use | Applies when |
|---|---|---|
| Defect escape rate | Bugs found in production ÷ all bugs found (production + pre-release). | Bug tracker in use |
| Defect density | Confirmed bugs per KLOC. Compare only within one product. | Bug tracker in use |
| Test coverage + flakiness | Line/branch coverage, plus the % of CI runs failing on a test that later passes unchanged. | CI exists |
| Complexity + churn | Cyclomatic complexity of changed modules, and how often each file changes. High churn in complex files predicts defects. | Git history |
| DORA (delivery) | Deployment frequency, lead time for changes, change-failure rate (deployments that cause a production incident or rollback). | Deploy pipeline |

### 4. Security and compliance — lens: *critique*, *practices*

| Metric | Definition we use | Applies when |
|---|---|---|
| Open critical/high vulnerabilities | Unresolved CVEs at critical/high severity, in first-party code and dependencies. | Dependency scanner in CI |
| Security MTTR | Time from disclosure or finding to a patched production deploy. | Has findings history |
| Gate pass rate | % of CI builds passing SAST, secret scan and dependency scan with no suppressions. | Those scanners in CI |

### 5. User experience and outcomes — lens: *critique* (web and client products only)

| Metric | Definition we use | Applies when |
|---|---|---|
| Core Web Vitals | LCP, INP, CLS at the 75th percentile of real users. | Web frontend |
| Task completion rate | % of users who finish a core workflow without abandoning or contacting support. | Users exist |
| Defect-driven tickets | Bug-related support tickets per active user, per month. | Support channel + users |
| CSAT / NPS / retention | Direct sentiment, and % of users returning after the first session. | Users exist |

## What the portfolio can measure today

Most products are pre-launch, so most rows above have no data yet. Status as of this
reference's date, from the per-product docs:

- **Gates already in place (partial):** lint and type gates in several products (ruff,
  `mypy --strict`); CI test runs in most products. Kathai Chithiram has no CI, and
  Pramana's migrations never run in CI. Where a product lacks a gate, its critique says so.
- **Not measured anywhere in the portfolio:** DORA numbers, change-failure rate, Apdex,
  Core Web Vitals, task completion, and support-ticket rates. None of the products has the
  instrumentation or the user volume for these.
- **Measurable from git alone, today:** churn and test-to-code ratios per product. These
  are the cheapest metrics to add to the development-pattern lens.
- **Measurable only for deployed products:** availability, error rate, latency. The
  deployed set is small (see each product's *Last deployed* field).

## Gaps to close, in priority order

1. Add a CI gate for dependency vulnerabilities and secret scanning where missing. This
   is the cheapest way to make the security North Star real.
2. Add change-churn and test-flakiness numbers to the development-pattern docs, measured
   from git history, not estimated.
3. Pick one reliability North Star (availability or p99 latency) for each product once it
   deploys. Set no target before there is a baseline.
4. UX metrics only for products with real users. Do not invent targets for pre-launch
   products.

## How to use this in a critique

- State which metrics a product *could* report, which it *does* report, and which North
  Star it is judged against.
- Cite the measurement. "Coverage is high" is not a finding; a number from a named command
  at a named commit is.
- Do not transfer a threshold from one product to another. Thresholds depend on the
  product's risk, load and users.
