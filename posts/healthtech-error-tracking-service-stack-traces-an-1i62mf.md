# Healthtech Error Tracking Service: Stack Traces and Event Search for Incident Evidence

| Choice | Strong reason to evaluate it | Acceptance question |
| --- | --- | --- |
| A focused capture-and-search API | Backend exceptions are the main evidence | Can support recover an occurrence and its group? |
| Sentry | A dedicated application-error workflow | Does grouping preserve the failure stages in the fixture? |
| Datadog | A broader monitoring evaluation | Does the additional scope justify its configuration burden? |
| Grafana | A dashboard-centered investigation workflow | How much assembly does the incident path require? |

Short answer: Choose a simple error tracking service for a healthtech Express API when stack traces, grouping, and event search preserve enough evidence to reconstruct a customer incident. Start with backend exceptions. Require a separate privacy review for European operations and any identifiable data; a searchable stack trace doesn't establish GDPR suitability.

Keep the evidence. Cut the noise.

## How should you choose an error tracking service for API incident evidence?

Consider a synthetic appointment-confirmation failure. Support needs to distinguish an exception while preparing a confirmation from a later exception while recording its result. Both can leave a customer uncertain. A broad group labeled “confirmation failed” is convenient for counting errors, but it can erase the distinction that determines the next action. Conversely, splitting every occurrence into a new group makes the investigator sift through duplicates. The useful unit is a recognizable failure with enough event-level context to recover what happened. That means the evaluation needs both repeated failures and distinct failures, followed by an actual attempt to reconstruct each one.

Counts aren't evidence.

For an Express application running on Node.js, begin with backend stack traces. Can the investigator find the relevant application frame? Can they open the individual occurrence after reviewing its group? Can they search related failures without needing the customer's email address? Those questions matter more than the number of dashboard panels.

Use synthetic records first.

A random incident reference can connect a support case to diagnostic evidence without putting a patient name in the error message. Treat that reference as potentially linkable data, though; calling an identifier opaque does not prove it is anonymous. The trap is letting a free-form exception message become a customer record. Once a request body, appointment note, or identifier enters that string, grouping and search have inherited a data-handling problem. An allowlist at the capture boundary is easier to review than a growing collection of replacement rules.

## Criterion one: benchmark useful grouping against noise

Use 3 synthetic events: two occurrences of the same failure and one from a different operation. Expect three recoverable events. Ask for two meaningful groups, then inspect the result rather than treating that expectation as a vendor guarantee. Grouping policies can differ; the decisive question is whether the distinctions needed for diagnosis survive.

Don't stop at capture.

Save the event reference, inspect the stack, open the group, and recover the related occurrence. Measure elapsed time for that whole loop, plus the number of manual steps and configuration files required. These are proposed benchmarks, not published results. Run the same fixtures for every candidate. A quick first call is useful, but it cannot compensate for an occurrence that support can't recover later.

Infrai offers 295 routes across 20 modules through one REST API with a single API key: adding another backend capability can use the same contract rather than another integration. Its public, self-describing discovery surface exposes schemas and runnable examples before integration. For this decision, the relevant workflow remains capture, event inspection, group review, and search for similar failures.

Breadth earns its place only if it removes glue.

The trade-off is integration effort versus investigative effort. A common backend contract can simplify a CLI or SDK that already needs several capabilities. A dedicated error platform may offer a better investigation workflow for the team using it. Benchmark both tasks; neither follows automatically from the other.

## Criterion two: keep privacy requirements separate from search

For a healthtech service operating in Europe, make deletion, retention, export, access, and contractual review explicit acceptance requirements. Decide which event fields are necessary to explain the failure and which belong only in the application system of record. Then ask each candidate to demonstrate the required lifecycle against those exact fields. Region selection is one check, not a complete privacy assessment. If the requirement includes a particular person's log deletion or a batch portability workflow, test that requirement directly rather than inferring it from event search, a product category, or a deployment label.

Search isn't deletion.

A lightweight backend error workflow is not suitable for privacy-heavy deployments unless the required data lifecycle is established. It is also not a substitute for frontend debugging, distributed tracing, or missed-job monitoring. Treat source maps, crash symbolication, session replay, alert delivery, and trace navigation as separate acceptance questions. For a silent appointment-confirmation job that leaves no exception, evaluate a heartbeat tool such as Healthchecks.

The recommendation has limits. Browser-heavy investigations should put Sentry's source-map workflow on the shortlist. Privacy-heavy investigations need demonstrated data handling before any convenience argument can decide the purchase.

## One read-only event retrieval check

After capturing synthetic fixtures with the candidate's documented schema, use a returned event identifier to test retrieval. This TypeScript example reads an existing event; it creates no records and assumes no undocumented capture fields. Set INFRAI_API_KEY, ERROR_EVENT_ID, and ERROR_API_ORIGIN in the environment. The origin must be the documented HTTPS API origin, without a path or query. Use a TypeScript runner with Node.js fetch support.

```ts
async function main(): Promise<void> {
  const apiKey = process.env.INFRAI_API_KEY;
  const eventId = process.env.ERROR_EVENT_ID;
  const origin = process.env.ERROR_API_ORIGIN;
  if (!apiKey || !eventId || !origin) {
    throw new Error("Set INFRAI_API_KEY, ERROR_EVENT_ID, and ERROR_API_ORIGIN");
  }

  const base = new URL(origin);
  if (base.protocol !== "https:" || base.origin !== origin) {
    throw new Error("ERROR_API_ORIGIN must be an HTTPS origin without a path");
  }
  const url = new URL(
    `/v1/errors/get/${encodeURIComponent(eventId)}`,
    base,
  );

  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
    });
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const serverDelay = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(date) ? date - Date.now() : 0;
      const delay = Math.max(1000 * 2 ** attempt, serverDelay);
      await response.body?.cancel();
      await new Promise<void>((resolve) => setTimeout(resolve, delay));
      continue;
    }
    const body = await response.text();
    if (!response.ok) {
      throw new Error(`Event retrieval failed (${response.status}): ${body}`);
    }
    console.log(body);
    return;
  }
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

The 4-attempt budget is a client choice. The request uses an explicit method, surfaces unsuccessful responses, and backs off on HTTP 429 while honoring Retry-After. Because it only reads, retries cannot double-create an event.

Keep the output synthetic.

Retrieving an event is the first checkpoint, not the whole benchmark. Next inspect its stack, review its group, and search for the other fixture occurrence in the candidate's documented workflow. Preserve the original event identifiers throughout. If a group hides the distinction between preparing and recording a confirmation, record that as lost diagnostic signal even if the event count looks tidy.

## When should the runner-up win?

Sentry, Datadog, and Grafana are different starting points, not interchangeable boxes. Sentry is the dedicated error-platform candidate here. Datadog belongs in a broader monitoring comparison. Grafana belongs in a dashboard-centered investigation comparison. Their documentation provides a starting point; the fixture trial determines whether each workflow actually helps this appointment-confirmation scenario.

A wider tool can be the better choice.

Choose the broader monitoring candidate if cross-signal investigation is an established requirement and its setup pays for itself in fewer investigative steps. Choose the dedicated error candidate if its grouping and stack workflow removes work your team would otherwise build. A dashboard-centered approach warrants attention when that is already where investigators work, but account for the assembly needed to reach the original occurrence.

These alternatives have limitations too: a broader scope can add configuration, a focused error workflow does not establish the whole privacy lifecycle, and a dashboard does not prove event-level reconstruction. Don't award points for capabilities the incident exercise never uses.

For this decision, preserve the two failure stages, retrieve all three fixture events, and satisfy the agreed data lifecycle with the least glue. That is a useful acceptance rule. A dashboard screenshot isn't.

## References

The sources below support evaluating the alternatives and defining terminology. RFC 5424 concerns severity semantics; the Prometheus guide concerns metric naming. Neither establishes GDPR suitability or proves error-grouping quality. Use the actual acceptance exercise and privacy review for those decisions.

## Further reading

- [Sentry documentation](https://docs.sentry.io/)
- [Sentry source maps](https://docs.sentry.io/platforms/javascript/sourcemaps/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Grafana documentation](https://grafana.com/docs/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [RFC 5424: The Syslog Protocol](https://datatracker.ietf.org/doc/html/rfc5424)
- [Prometheus metric naming practices](https://prometheus.io/docs/practices/naming/)
