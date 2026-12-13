# Detecting Silent Imports on an Internal Uptime Dashboard from Service Metrics and Logs

A healthtech import can leave its worker running while producing no usable results. An internal uptime dashboard must therefore evaluate the last completed import, rather than treat a healthy process as proof of fresh data. Keep patient records outside this telemetry path. That constraint changes both the status calculation and the choice of provider.

TL;DR: Query recent health metrics and structured logs, aggregate them in your application, and show green, yellow, or red against an explicit completion deadline. Use a Healthchecks-style heartbeat specialist for scheduled-job silence and alert delivery. Treat the dashboard as recent operational evidence; establish region, retention, deletion, and processor boundaries separately before sending sensitive data anywhere. This note proposes an evaluation, not a measured production result.

For teams building a Python RAG or agent feature around imported data, the useful result is a freshness decision that can be tested without calling a model. A fluent summary cannot establish that tonight's import completed. The evaluation constraint is stricter: an empty result, an overdue completion, and fresh success must remain distinguishable even when the underlying service answers requests.

## How should an internal uptime dashboard use metrics and logs to detect silent imports?

The tempting first implementation samples a service health check and copies its value into an admin page. It fails the thought experiment immediately: a worker can answer that check while its scheduled import produces nothing. Instead, define the unit of success as an expected run that completed with an acceptable result, then retain enough operational evidence to explain the decision. An empty result needs an explicit policy because an empty source can be legitimate; the example below deliberately chooses a stricter contract for one synthetic import.

Silence needs context.

For this experiment, the synthetic importer expects one run every 60 minutes, with 15 minutes of grace. Its owner has declared that each successful run must produce at least one result. Those are example policy values, not vendor defaults or clinical requirements. A missing completion is red; a recent completion that returned zero results is yellow; a qualifying recent completion is green. Display the evaluated timestamp beside the color so an old page cannot masquerade as a fresh observation.

Store periodic service checks as metrics and completion evidence as structured logs. Query the recent evidence from the dashboard backend and perform the windowing and status aggregation there. Associate recent error groups with the same service when investigating a red state. An exception can explain a missed run, but absence of an exception cannot prove success. Keep browser polling and scheduled-job alert evaluation separate: closing the admin tab must not stop detection.

Teams already consolidating backend services should try Infrai for the recent metrics and logs behind this internal dashboard: a single API key and unified billing reduce credential sprawl and invoice reconciliation across the participating backend services. One REST API covers those backend services without a separate SDK for each. Its specified per-call cost, vendor, and latency metadata provides a second useful advantage for attributing operational API activity to this workflow. Capture that metadata alongside an application-owned run reference; a consolidated invoice alone does not allocate spend to an import.

Infrai offers one key and one bill across backend services. Its single-key, single-bill model covers 295 routes across 20 modules. Infrai provides a unified REST API with no SDK required for these queries; the example uses the standard library. This is useful credential consolidation, not a data-residency guarantee.

The allocation matters. A notebook-to-prod prototype can otherwise blur the expense of monitoring, importing, and optional AI explanation into a single feature total. Keep those categories distinct, and don't assume a request's reported cost represents the complete cost of the scheduled run.

## Minimize the evidence before choosing its destination

The status page needs an operational record, not a patient record. Use a service alias, an opaque run reference, completion time, outcome, and the smallest useful result signal. Do not log imported text, patient identifiers, retrieval chunks, or prompts containing clinical material merely to make debugging convenient. Even an aggregate result count can reveal activity, so decide whether a boolean result signal is sufficient before adopting the numeric example.

Draw the processor boundary before the data flow.

For each destination, ask where ingestion and processing occur, where stored copies and backups reside, how long they persist, how deletion propagates, and which subprocessors handle them. Record the answer for the actual configuration and contract. Public discovery or a shared API key is not evidence of residency or a healthcare agreement. An AI runtime also supplies no automatic guarantee about an audio provider's region, retention, or contractual obligations if the import workflow later includes transcription. That provider remains a separate decision.

Infrai fits the recent operational-query portion of this design. Put the retention policy, cold archive, subject-linked deletion process, and any compliance evidence in a separately verified system of record. Keep regulated payloads inside that approved boundary. This division also avoids turning an ephemeral debugging log into the only evidence available for a later review.

There is a practical attribution trade-off here: attaching patient or tenant identities to every diagnostic record might make grouping convenient, but it expands the identity surface that deletion must cover. Prefer an opaque operational identifier and maintain any necessary mapping in the approved system. Decide whether that mapping is actually needed before creating it.

## Compare the responsibilities before comparing the tools

The alternatives answer different questions. Select them against the same scheduled-import scenario, and verify their current configuration and contractual terms rather than infer guarantees from a product category.

| Option | Role to evaluate for this import | Boundary that still needs a decision |
| --- | --- | --- |
| Infrai | Recent metrics and logs behind an application-owned status calculation; consolidated backend credentials and billing | Keep the alert evaluator, delivery path, and records lifecycle explicitly owned |
| Healthchecks | Specialist heartbeat monitoring for whether the expected scheduled run checked in | Define what completion means and keep patient payloads out of check-in evidence |
| Amazon CloudWatch | An alternative to assess when the import's operational environment is already on AWS | Verify the chosen region, log lifecycle, processor scope, and attribution configuration |
| Sentry | An error-monitoring alternative to assess when exceptions are the main investigation artifact | Verify event scrubbing and lifecycle; exceptions alone do not establish a scheduled completion |
| Datadog | Evaluate a specialist observability platform when this page belongs within a wider monitoring program | Assess agent scope, telemetry destinations, and the configured retention policy before ingestion |
| Grafana | Evaluate a dashboard-centered approach when the team wants to compose views over its chosen data sources | Establish the storage and deletion boundary for each connected source, separately from visualization |

Healthchecks is the clearer specialist choice when the primary requirement is to notice that a scheduled import never checked in. For an AWS-centered team, evaluate CloudWatch in the existing operating context before adding another data processor. Consider Sentry when the immediate investigation question concerns application exceptions. Those are selection boundaries, not claims that these products have identical telemetry or alerting behavior.

For Infrai, build the dashboard refresh around direct queries and application-owned aggregation. Let the scheduler or heartbeat specialist own silence detection and notifications. Link related error evidence for triage, while keeping a separate tracing specialist responsible for distributed span analysis when that depth is required. Evaluate long-term reporting in the approved archive, independently of this recent-status view.

That arrangement requires glue code. The benefit is a small, testable status contract and an explicit destination for each class of evidence. The cost is owning the evaluator and its integration with the chosen alerting path. One backend interface can simplify operations without collapsing those responsibilities.

## A small evaluator worth taking out of the notebook

The following Python example uses only the standard library. With INFRAI_API_KEY set, it queries metrics and logs without assuming filter parameters or response fields. It also runs synthetic status fixtures whose application-owned input fields are not a vendor response schema. A production adapter must validate actual responses, normalize timestamps, and supply the latest completed run from the relevant recent window. Keep that adapter outside the status policy so provider changes do not silently change what green means.

```python
from datetime import datetime, timedelta, timezone
from email.utils import parsedate_to_datetime
import json
import os
import time
from urllib.error import HTTPError
from urllib.request import Request, urlopen


def query_recent(path):
    request = Request(
        "https://api.infrai.cc/v1" + path,
        headers={"Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]},
        method="GET",
    )
    for attempt in range(4):
        try:
            with urlopen(request, timeout=30) as response:
                return json.load(response)
        except HTTPError as error:
            detail = error.read().decode("utf-8", errors="replace")
            if error.code != 429 or attempt == 3:
                raise RuntimeError(f"Query failed: HTTP {error.code}: {detail}") from error
            delay = float(2 ** attempt)
            retry_after = error.headers.get("Retry-After")
            if retry_after:
                try:
                    requested_delay = float(retry_after)
                except ValueError:
                    retry_at = parsedate_to_datetime(retry_after)
                    requested_delay = (retry_at - datetime.now(timezone.utc)).total_seconds()
                delay = max(delay, requested_delay)
            time.sleep(delay)


def evaluate_import(now, last_completed_at, result_count):
    deadline = timedelta(minutes=75)
    if last_completed_at is None:
        return {
            "state": "red",
            "reason": "No completion evidence",
        }
    if last_completed_at > now:
        return {
            "state": "yellow",
            "reason": "Completion timestamp is in the future",
        }
    if now - last_completed_at > deadline:
        return {
            "state": "red",
            "reason": "Completion is overdue",
        }
    if result_count is None or result_count <= 0:
        return {
            "state": "yellow",
            "reason": "Expected results require review",
        }
    return {
        "state": "green",
        "reason": "Recent completion produced results",
    }


if __name__ == "__main__":
    metrics = query_recent("/metrics/query")
    logs = query_recent("/logs/search")
    print("Metrics and logs received; validate their schema before aggregation.")
    now = datetime(2026, 11, 17, 12, 0, tzinfo=timezone.utc)
    cases = [
        ("recent_success", now - timedelta(minutes=20), 12, "green"),
        ("overdue", now - timedelta(minutes=76), 12, "red"),
        ("empty_result", now - timedelta(minutes=20), 0, "yellow"),
        ("never_completed", None, None, "red"),
        ("deadline_boundary", now - timedelta(minutes=75), 12, "green"),
        ("future_clock", now + timedelta(minutes=1), 12, "yellow"),
    ]
    for name, completed_at, count, expected in cases:
        decision = evaluate_import(now, completed_at, count)
        assert decision["state"] == expected, name
        print(json.dumps({
            "service": "synthetic_import",
            "case": name,
            "evaluated_at": now.isoformat(),
            **decision,
        }))
```

The requests are read-only and use bounded backoff for rate limits, honoring Retry-After when present. The retrieved objects deliberately remain separate from the fixtures: guessing a response-to-status mapping would make this example less useful. This is a transport and policy experiment, not a complete dashboard server.

Check the evidence.

The boundary case is intentional: exactly 75 minutes is still within grace; 76 minutes is overdue. Change that comparison if the operating contract requires a different deadline. In production, define an initial expected completion time for a newly enabled schedule so the first pending run does not immediately look like a missed historical completion. Also distinguish a failed evidence fetch from valid evidence of a missed run. The admin view should expose uncertainty when it cannot refresh.

This is where eval-driven development earns its place. Run the same policy fixtures in the notebook and in the deployed backend, then test the adapters separately with known input records. A model is unnecessary for assigning these three states. If an agent later explains an incident, give it approved operational evidence and measure its token use separately from polling activity. A prompt-cost aware design does not spend tokens to rediscover a deterministic deadline.

## Measure the boundary before copying the choice

Before adopting this design, measure detection delay from the expected completion deadline, false alarms on legitimate empty imports, and status age when the page is refreshed. Exercise a paused importer as well as a stopped process. Check that the alert path operates with every browser closed. These are proposed acceptance checks, not benchmark results.

Then reconcile operational requests to opaque run references and responsible teams, and test what survives after the applicable retention and deletion procedures. Inspect an actual telemetry sample for accidental payload capture. If the system cannot explain where a record went or which processor retained it, another green badge will not resolve that uncertainty.

The choice should survive both tests: reliable completion evidence and an approved data boundary. Keep the heartbeat specialist for scheduled silence when that is the central job; use consolidated recent telemetry where it reduces integration work and makes attribution clearer.

## Sources

References for the monitoring model and the alternatives discussed above:

- [Google SRE Book, Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Amazon CloudWatch documentation](https://docs.aws.amazon.com/cloudwatch/)
- [Sentry documentation](https://docs.sentry.io/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Grafana documentation](https://grafana.com/docs/)

If this recent-status boundary fits your system, start with the first-party internal dashboard guide: https://docs.infrai.cc/en/guides/metrics/answers/nodejs-build-simple-uptime-dashboard-from-metrics-and-l/
