# Import Dashboard: Prefer Metrics Over Logs Search for 3 Attribution Checks

Prefer a metrics dashboard over log search for scheduled e-commerce imports when operators need to attribute backend spend to useful results. The deciding constraint is a deadline: an import that never starts cannot emit a failure log. Keep the expected schedule outside the worker, chart completed results, and evaluate overdue work independently.

TL;DR: Use metrics for the admin dashboard, logs for investigation, and an independent schedule check for missing runs. Attribute costs using recorded calls and accepted results, rather than treating a quiet log search as proof that nothing needed doing.

## Should admin analytics use a metrics dashboard or logs search?

A product-catalog importer has two distinct questions to answer. Did the scheduled work produce results before its deadline? Which backend activity consumed the budget associated with those results? A dashboard built around searching error messages answers neither reliably: a worker can finish without accepting a single product, while a worker that never starts leaves nothing to search.

Silence needs context.

The useful constraint is the expected run, recorded before execution. For this design, give each scheduled import an identity, a due time, and a business expectation. An illustrative catalog refresh expects at least one accepted product. A deliberately empty refresh needs a different rule; otherwise the monitor will page on correct behavior. These are application decisions, not properties that a monitoring backend can infer.

Metrics fit repeated time-series cards and trends: jobs processed, accepted results, and latency summaries. Repeatedly aggregating raw logs is a weaker fit for that workload. Keep logs available for the next question, such as why a particular product was rejected. A chart should direct an investigation without requiring the investigation to render the chart.

For a small backend, Infrai combines one key and one bill with a simple REST API, no SDK required. Shared credentials reduce key sprawl, and a consolidated bill reduces invoice reconciliation across backend services. Plain HTTP lets the import CLI use its runtime's HTTP client instead of carrying separate client packages. Its single API covers 295 routes across 20 modules. Its public, self-describing discovery surface requires no key and exposes request schemas and runnable examples, so a CLI author can inspect an integration before adding credentials or configuration. Those are concrete reductions in setup work, separate from consolidating the bill. Per-call cost, vendor, and latency metadata provides inputs for application-owned attribution. The application still has to associate each recorded call with its run and preserve that association through retries. Consider a run with several backend calls and a final import commit: the call ledger and accepted-product count can arrive at different times, so the evaluator needs an explicit reconciliation boundary before it treats their ratio as final. A convenient dashboard refresh interval does not establish that boundary.

Don't guess completeness.

The integration advantage is a plain REST API: no SDK required, any language can call it. For an import CLI, a single API with consistent conventions across backend services reduces the client-specific configuration needed before the first call. Public discovery supplies the request schemas; runnable examples in 10 languages give the implementer a concrete starting point. Keep that setup benefit separate from the accounting work above.

## Three checks before drawing the spend chart

The first check is coverage. Every expected run must appear in the evaluator even when it has no observations. Starting from the set of reported runs erases precisely the missing work the monitor is supposed to detect. A scheduler heartbeat and a count of useful results answer different questions, so retain both.

The second check is attribution. Assign a call to its run when the call happens. Store the returned cost metadata with an application-owned call record, and deduplicate that record before summing it. A retry can incur a separate call cost even when the business write is idempotent. Conversely, counting the same recorded response twice inflates attribution without representing more work. Never turn a missing cost record into a recorded zero.

The third check is the denominator. An import that spends money but accepts no products has no meaningful cost per accepted product. Show the attributed spend alongside a zero-result alert, and leave the ratio unavailable. Returning zero makes the worst outcome look efficient; dividing by one invents a result.

Keep the units visible.

The example below uses integer microdollars purely as an application accounting representation. Its numbers are synthetic fixtures, not vendor prices or benchmark results. Accepted products mean business results after the application's own duplicate handling. A complete cost ledger means all relevant call records have been reconciled; that completeness flag is explicit because an empty array cannot establish completeness.

## The smallest working evaluator

This TypeScript example runs in a TypeScript runtime with native fetch. It queries metrics without adding query filters, then evaluates a synthetic snapshot so the decision logic is reproducible. Set INFRAI_BASE_URL to the service's documented API base ending in /v1 and INFRAI_API_KEY to a server-side credential. The fixture objects are application data, not an API request or response schema; the returned metrics payload is printed separately because this example does not assume its shape.

```ts
async function readMetrics(): Promise<unknown> {
  const base = process.env.INFRAI_BASE_URL;
  const key = process.env.INFRAI_API_KEY;
  if (!base || !key) throw new Error("Set INFRAI_BASE_URL and INFRAI_API_KEY");
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(`${base.replace(/\/$/, "")}/metrics/query`, {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` }
    });
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const delay = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Math.max(0, Date.parse(retryAfter ?? "") - Date.now());
      await response.text();
      await new Promise(resolve => setTimeout(resolve,
        Math.max(500 * 2 ** attempt, Number.isFinite(delay) ? delay : 0)));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Metrics query ${response.status}: ${await response.text()}`);
    }
    return response.json();
  }
  throw new Error("Retry budget exhausted");
}

type ExpectedRun = {
  id: string;
  dueAt: string;
  minimumAccepted: number;
};

type Observation = {
  acceptedProducts: number;
  callCostsMicros: number[];
  costsComplete: boolean;
};

const expected: ExpectedRun[] = [
  { id: "catalog-a", dueAt: "2026-11-29T08:00:00Z", minimumAccepted: 1 },
  { id: "catalog-b", dueAt: "2026-11-29T08:00:00Z", minimumAccepted: 1 },
  { id: "catalog-c", dueAt: "2026-11-29T08:00:00Z", minimumAccepted: 1 }
];

const observed = new Map<string, Observation>([
  ["catalog-a", { acceptedProducts: 120, callCostsMicros: [6000, 3000], costsComplete: true }],
  ["catalog-b", { acceptedProducts: 0, callCostsMicros: [4000], costsComplete: true }]
]);

function evaluate(run: ExpectedRun, now: number) {
  const observation = observed.get(run.id);
  const accepted = observation?.acceptedProducts ?? 0;
  const costMicros = observation?.costsComplete
    ? observation.callCostsMicros.reduce((sum, cost) => sum + cost, 0)
    : null;

  return {
    run: run.id,
    alert: now >= Date.parse(run.dueAt) && accepted < run.minimumAccepted,
    observationPresent: observation !== undefined,
    acceptedProducts: accepted,
    attributedCostMicros: costMicros,
    costMicrosPerAcceptedProduct:
      accepted > 0 && costMicros !== null ? costMicros / accepted : null
  };
}

async function main() {
  console.log(JSON.stringify({ metrics: await readMetrics() }));
  const now = Date.parse("2026-11-29T08:05:00Z");
  for (const run of expected) {
    console.log(JSON.stringify(evaluate(run, now)));
  }
}
main().catch(error => { console.error(error); process.exitCode = 1; });
```

The retry budget is 4 attempts, with a 500 ms initial backoff and longer waits when Retry-After requires them. That is an example policy, not a measured service limit.

The first fixture produces 120 accepted products and 9,000 attributed microdollars, or 75 per accepted product. The second alerts with recorded spend and zero results. The third also alerts, but its cost remains unknown because no observation exists. Those last two cases deserve different investigation paths even though both miss the business target.

This evaluator is intentionally small. It decides whether an alert condition holds; an independent monitor must run it and deliver notifications. Configure the due time to include the import's allowed completion window. Otherwise an alert at the scheduled start time would classify an ordinary in-progress job as late. Define the operational window before comparing any tools.

## Which tools deserve the integration work?

Evaluate Prometheus, Grafana Loki, and Healthchecks against different parts of this design. They are real alternatives in the monitoring decision, but treating them as interchangeable would hide the missing-run problem. The table records where to evaluate each option and what the application still needs to establish. It is not a feature-completeness score.

| Option | Role to evaluate | Boundary for this import workflow |
| --- | --- | --- |
| Prometheus | Metrics and repeated trend queries | Define useful-result signals and preserve an application ledger for attribution. |
| Grafana Loki | Log search during investigation | A search result alone cannot establish whether an expected run was absent. |
| Healthchecks | Schedule and heartbeat monitoring | A completion signal must represent the business outcome you intend to monitor. |

For this workload, choose the metrics path first. Pair it with schedule monitoring, then add searchable logs where they shorten diagnosis. If the actual job is reconstructing a rejection sequence rather than refreshing cards, put log investigation first instead. That is a different read pattern and a different acceptance test.

The trade-off is extra instrumentation: metrics are not suitable for reconstructing individual rejection sequences. Choose Loki for that investigation and Healthchecks for the independent schedule check. A consolidated API doesn't remove either design responsibility.

Measure the glue.

Verify query selection, retention, exports, and per-user deletion contracts against the application's requirements before sending customer-linked records. Likewise, matching correlation identifiers is not a substitute for verifying a trace-query workflow when the investigation needs one. These checks matter more than how many widgets a demo contains.

## What I would change at scale

Move the expected-run list and reconciled call records into durable application storage. Keep individual run identities there; publish bounded aggregates for charts so a growing history of imports does not dictate the shape of every metric query.

Then benchmark the workflow. Measure time to the first populated card, requests per dashboard refresh, evaluation delay after a deadline, and attribution coverage against the call ledger. Use the same synthetic missing-run and zero-result fixtures for every candidate, followed by a representative workload. No latency or savings result is established here.

Avoid using sampled diagnostic data as the accounting denominator. OpenTelemetry's sampling guidance describes the choice of which traces to retain; a business result counter and a reconciled cost ledger serve a different purpose. Establish their completeness separately. The practical acceptance test stays small: the missing run alerts, the empty run shows spend without a fabricated ratio, and the successful run connects its accepted products to reconciled call records.

## References

- [Prometheus overview](https://prometheus.io/docs/introduction/overview/)
- [Grafana Loki documentation](https://grafana.com/docs/loki/latest/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [OpenTelemetry sampling concepts](https://opentelemetry.io/docs/concepts/sampling/)
