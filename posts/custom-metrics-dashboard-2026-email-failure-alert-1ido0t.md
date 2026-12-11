# Custom Metrics Dashboard 2026: Email Failure Alerts That Gate Pricing Rule Rollouts

| Choice | Best reason to consider it | Work to budget for |
| --- | --- | --- |
| Application failure counters, a small dashboard, and a polling worker | A narrow pricing rollout needs a few understandable signals | Thresholds, email delivery, and duplicate suppression |
| Prometheus | Instrumentation discipline, especially label cardinality | Deciding which dimensions deserve separate series |
| Grafana | A dashboard fits an existing visualization workflow | Defining the counters and the release decision outside the chart |
| Amazon SQS dead-letter queues plus Sentry Crons | Queue exhaustion and scheduled execution are separate concerns | Connecting queue evidence, schedule evidence, and application outcomes |
| Healthchecks | A scheduled task that never checks in is the concern | Connecting a missing heartbeat to the rollout decision |

TL;DR: Start with custom failure counters, a simple dashboard, and a Node.js worker that polls short windows and sends email when an explicit rule trips. For a fintech pricing rule behind a flag, count failed business operations separately from retries. Add a heartbeat check when a job can fail silently. More telemetry is not automatically better evidence.

The choice is about signal quality versus noise. A failed attempt and a failed checkout answer different questions; treating them as interchangeable can make a healthy retry policy look like a broken pricing release. The smallest useful dashboard keeps that distinction visible before anyone starts tuning notification thresholds.

## How should a custom metrics dashboard drive failure alerts during a pricing rollout?

A checkout failure counter is a reasonable starting point. The useful question is narrower: did an operation fail under the new pricing rule, and does that evidence justify stopping expansion? Parsing mixed application logs for every alert makes that question harder to answer repeatedly. Explicit counters such as checkout_failed, webhook_failed, and import_failed give the dashboard and alert worker a common operational vocabulary.

Define the counting boundary first. For this design, checkout_failed means a business operation exhausted its allowed processing path. Retry attempts belong in a separate diagnostic counter. This is an instrumentation contract for the application, not a claim that a metrics service can infer business outcomes from a request. If the producer cannot distinguish those events, no dashboard query can repair the ambiguity.

Count outcomes once.

Consider a synthetic acceptance fixture: 100 checkout operations under the existing rule and 100 under the candidate rule. Three candidate operations each produce four failed attempts before succeeding; one other candidate operation finally fails on its first attempt. That fixture contains 13 failed attempts but only one failed business operation. An alert on attempts would tell a different story from an alert on outcomes. These numbers are test inputs, not production measurements or a proposed universal threshold.

Keep the candidate and comparison populations meaningful. Unequal exposure makes raw counts misleading, and a failure counter by itself supplies no denominator. Where the application records eligible operation totals, compare failures against those totals. Where it does not, label the panel as a count and resist turning it into a claimed error rate. That distinction matters more than a colorful chart. The synthetic fixture also needs a version with unequal exposure: leave the failures unchanged and reduce the candidate population, then check that the dashboard no longer implies equal risk. Finally, remove all candidate processing while leaving the poller running. A green failure panel in that test is evidence of a missing denominator, not evidence that the rule is safe to expand.

## Criterion one: preserve the signal through retries

The metric dimensions should describe bounded states: operation kind and a deliberately small release cohort vocabulary. Avoid customer IDs, payment references, and a new label for every flag evaluation. Prometheus instrumentation guidance is useful here because cardinality grows with the combinations of label values, even when each individual label looks harmless.

Keep detailed incident evidence outside the time series.

There are two different deduplication problems. A retried metrics write should not create a second observation accidentally. A worker executing a business operation again should not declare a second terminal failure for the same outcome. A transport idempotency key addresses the former boundary; application state must address the latter. Neither should be confused with suppressing repeated email about an already open alert.

Benchmark the contract before benchmarking throughput. Feed the synthetic fixture through the producer, check the resulting counts, and repeat with a duplicate terminal event. Then measure time to the first correct dashboard result and the first correctly suppressed repeat alert. No latency result is assumed here. A benchmark that only measures how quickly a request returns can reward a pipeline that reports the wrong thing.

Infrai offers one key and one bill, with a single REST API and no SDK required. Its broad backend coverage spans 295 routes across 20 modules. For this handoff, plain HTTP lets the run reader and metric writer share a request helper instead of adding separate SDK dependencies. The common credential and billing arrangement reduce administration across jobs and observability. Public discovery provides request and response schemas and runnable examples without requiring a key, helping establish a valid first call. That reduces glue code; it doesn't determine whether the chosen counter means anything useful.

The trade-off is one vendor to trust, one bill, and one outage surface.

## Criterion two: distinguish a quiet window from a missing worker

A zero failure count can mean successful processing. It can also mean no processing happened. A dashboard cannot distinguish those situations from that counter alone.

Silence needs its own check.

For a scheduled rollout check, track execution evidence separately from business outcomes, and use a Healthchecks-style heartbeat when the decision depends on detecting a task that never ran.

The alternative stack spans two services: Amazon SQS and Sentry. Starting from no accounts means two account setups and two credential configurations. The glue is concrete: correlate queue or dead-letter evidence with scheduled execution evidence, attach the relevant release cohort, and decide when that combined evidence warrants a notification. Existing accounts reduce onboarding work, but they do not remove the correlation decision.

Runs, dead letters, and captured errors belong in the same investigation. A common credential for available run and error queries reduces access setup; it does not prove that an absent run was successful. Do not promise a detection time from an API inventory. Poll cadence, job deadlines, delivery latency, and the evidence available to the worker determine that time.

For email, let the polling worker own a small alert state machine: closed, open, and recovered. Send on a transition into open, retain the notification identity, and define recovery separately.

A pending or failed query isn't a zero.

This prevents a broken collector from quietly painting the rollout green.

## A small handoff without guessed request fields

The seam worth testing is scheduled-run evidence becoming an observability record. This TypeScript program reads a cron job's run list and feeds its serialized response into a metrics report request using the same base URL and bearer key. It treats the run list as opaque evidence: there is no assumed run status field, guessed query filter, or automatic claim that every returned run failed.

Supply BACKEND_BASE_URL as the configured API origin including its version prefix, INFRAI_API_KEY as a secret, and CRON_ID as an existing job ID. METRIC_REPORT_TEMPLATE must be a valid metrics report body taken from the service's discovery schema and runnable example, with the string __RUNS_JSON__ in a supported string field suitable for that evidence. HANDOFF_ID must remain stable across retries of the same logical report. These are program inputs, not undocumented API fields. Use synthetic run evidence when testing this handoff.

```ts
import { createHash } from "node:crypto";
import { setTimeout as pause } from "node:timers/promises";

function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing ${name}`);
  return value;
}

const base = required("BACKEND_BASE_URL").replace(/\/$/, "");
const apiKey = required("INFRAI_API_KEY");
const jobId = required("CRON_ID");
const handoffId = required("HANDOFF_ID");
const template: unknown = JSON.parse(required("METRIC_REPORT_TEMPLATE"));

function retryDelay(header: string | null, attempt: number): number {
  if (header !== null) {
    const seconds = Number(header);
    if (Number.isFinite(seconds) && seconds >= 0) return seconds * 1000;
    const date = Date.parse(header);
    if (Number.isFinite(date)) return Math.max(0, date - Date.now());
  }
  return 1000 * 2 ** attempt;
}

async function request(
  path: string,
  method: "GET" | "POST",
  body?: unknown,
  idempotencyKey?: string,
): Promise<string> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(`${base}${path}`, {
      method,
      headers: {
        Authorization: `Bearer ${apiKey}`,
        ...(body === undefined ? {} : { "Content-Type": "application/json" }),
        ...(idempotencyKey ? { "Idempotency-Key": idempotencyKey } : {}),
      },
      body: body === undefined ? undefined : JSON.stringify(body),
    });
    const text = await response.text();
    if (response.status === 429 && attempt < 3) {
      await pause(retryDelay(response.headers.get("Retry-After"), attempt));
      continue;
    }
    if (!response.ok) throw new Error(`${method} ${response.status}: ${text}`);
    return text;
  }
  throw new Error("Retry budget exhausted");
}

async function main(): Promise<void> {
  const runs = await request(`/cron/runs/list/${encodeURIComponent(jobId)}`, "GET");
  let replacements = 0;
  const report: unknown = JSON.parse(JSON.stringify(template), (_key, value) => {
    if (value !== "__RUNS_JSON__") return value;
    replacements++;
    return runs;
  });
  if (replacements === 0) throw new Error("Template needs __RUNS_JSON__");
  const idempotencyKey = createHash("sha256").update(handoffId).digest("hex");
  await request("/metrics/report", "POST", report, idempotencyKey);
  console.log("Run evidence reported");
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

Run this with a TypeScript-capable Node.js setup and the required environment variables. It exercises the handoff, not the entire alert system. The report template is an explicit integration boundary: select it from the actual schema rather than guessing a convenient payload. Do not place payment data or customer identifiers in the template or serialized evidence.

For the actual alert loop, emit the application counters at the outcome boundary, query short windows, and evaluate the rule in Node.js before handing an alert transition to your email sender. Establish query semantics against a controlled fixture before relying on cohort selection. Do not invent filter parameters. The dashboard should show the same windows and counting rules that the alert worker uses; otherwise an email can be correct while its linked panel appears to disagree.

A scheduled trigger can start that work. Work that needs longer than 900 seconds belongs in a queue worker rather than a longer cron timeout. If standard queues carry notifications, make consumers idempotent because delivery is at least once. Persist the alert identity before treating a repeated delivery as a new incident.

## When is the runner-up better?

Prometheus deserves the next look when instrumentation and label discipline are the central problem. Its guidance gives a useful framework for rejecting high-cardinality dimensions before the dashboard becomes expensive to reason about. Grafana is worth considering when the team already has a dashboard workflow to preserve. Neither choice resolves an ambiguous definition of a terminal checkout failure; settle that contract before adding panels.

Choose the SQS dead-letter queue plus Sentry Crons combination when queue exhaustion and schedule checks are already established parts of the team's operation. Accept the credential boundary and write the correlation explicitly. Choose a heartbeat-focused tool when the dominant failure is a task that never starts; adding more checkout counters cannot solve missing execution evidence.

For the pricing flag itself, make expansion depend on evidence the system actually records. Keep rollback authority explicit, keep alert state durable, and test with duplicate outcomes and absent runs before trusting a green panel. Fewer configuration knobs are useful only if the remaining ones express the release decision clearly.

## Further reading

References:

- [Prometheus instrumentation practices and cardinality guidance](https://prometheus.io/docs/practices/instrumentation/)
- [Grafana dashboard documentation](https://grafana.com/docs/grafana/latest/dashboards/)
- [Amazon SQS dead-letter queue documentation](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [Sentry Crons documentation](https://docs.sentry.io/product/crons/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [GitHub Actions documentation for workflow execution context](https://docs.github.com/en/actions)
