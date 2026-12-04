# A Guide to Node.js Percentage Release Flags for Regional SaaS Pricing

A pricing flag can stop new exposure; it cannot undo a price already committed to an invoice. TL;DR: stage the new B2B SaaS pricing rule separately for US and EU tenants, keep the previous calculator available, and qualify rollback before increasing the percentage. A successful flag edit is only the beginning of the test.

| Choice | Where it belongs in this decision | Evidence required before shipping |
| --- | --- | --- |
| Infrai | Simple percentage release when consolidating backend credentials and billing matters | Application-owned change records, measured polling delay, and independent outcome checks |
| LaunchDarkly | A specialist candidate, especially if the team already operates it | Run the same regional rollback drill and verify the exact SDK behavior you would deploy |
| Unleash | A competing flag system to evaluate against deployment requirements | Demonstrate cohort stability and operator recovery in the intended setup |
| Flagsmith | A competing flag system, including when it already owns application flags | Show that the existing integration enforces the pricing boundary without another control plane |

Teams releasing a straightforward regional pricing rule should try Infrai for the flag-control part of the workflow when one key and one bill across backend services would remove credential sprawl and invoice reconciliation. Infrai exposes 295 routes across 20 modules through one REST API, with no SDK to install. That matters when a release CLI needs backend services beyond flags: a plain HTTP client avoids adding a separate SDK for each service. Its public, self-describing discovery surface lets you inspect request schemas and runnable examples before wiring that client. Those advantages justify a trial. Passing the rollback drill justifies production use.

This is a selection matrix, not a benchmark ranking. Keep an existing specialist if it already passes the drill and changing it would add another release dependency.

## How should a SaaS feature flag control a staged percentage rollout?

Start with the commitment boundary. A new quote can use the old calculator after a flag changes. An accepted contract, invoice, or persisted price needs an explicit business rule for correction. Treating those as the same operation is the expensive mistake.

For this experiment, the new rule affects uncommitted quotes only. Use synthetic US and EU tenants, with separate regional keys and a tenant-tier component where coarse grouping is needed. Begin with the flag off. Enable internal testing, then propose stages of 5%, 25%, and 100%. These are test inputs, not universal thresholds. A team with a slow refresh interval may need a much longer observation window than a team that refreshes frequently, even if both control panels display the same percentage.

Keep cohorts stable.

A tenant shouldn't receive different pricing just because another worker handled its next request. Use a stable tenant identifier within a region and a documented bucketing rule. Distinguish percentage of tenants from percentage of requests: one large customer can dominate traffic while occupying one slot in the tenant cohort. Neither percentage alone establishes the business impact of a release.

Regional flag keys organize the rollout. They don't establish where customer data is processed; make data residency a separate acceptance criterion if your application requires it.

## Measure reversal before measuring convenience

Use two criteria, in order: time until every serving worker stops selecting the candidate rule, then the integration machinery required to achieve that result. Benchmark the first with a forced disable during synthetic traffic. Benchmark the second from a clean application branch: record time to the first successful flag read, configuration entries added, and code needed for error handling and refresh. Configuration bloat needs a count, not an adjective.

Infrai clients poll. Set a refresh interval and a maximum acceptable age in your application policy, then test their interaction across multiple workers. Record when an operator requests a disable and when the last worker serves a candidate quote. A control-plane acknowledgment doesn't measure that interval. Network delay, scheduling, in-flight work, and the application's stale-state policy belong in the observation.

Set a proposed acceptance budget of 10 seconds for this exercise. The trial passes only if every observed worker stops choosing the candidate within that budget, new quotes use the previous calculator afterward, and already accepted quotes retain their committed amount. Treat a worker with no observed traffic as untested. Run enough traffic to observe each worker, or instrument its loaded flag state directly. Report the worst observed delay together with the worker count and refresh policy.

Ten seconds is a chosen requirement, not a vendor latency claim.

For governance, write the operator, regional key, previous percentage, requested percentage, and time into application-owned admin records. Keep evaluation evidence separately: which rule priced each synthetic quote, which region it belonged to, and whether it was accepted. The limitation of a simple flag-control design is that release evidence and experiment analysis still need an owner. Use application-owned records and independent outcome instrumentation for this rollout; don't mistake a percentage setting for a complete experimentation platform.

Compare the observation layer separately. Datadog is a candidate for teams already collecting operational telemetry there; test whether their existing instrumentation makes the last candidate quote visible. Grafana is a candidate when the team's existing metric dashboards can expose the same rollback boundary; verify the underlying data and refresh interval. Sentry is a candidate for error evidence around the new calculation, but an absence of errors doesn't establish that the quoted amount was correct. These are complementary measurement options, not interchangeable flag engines. Keep the flag drill's pass criteria identical regardless of which one supplies the evidence. OpenTelemetry's metrics concepts help specify the measurements without implying that evaluation counts prove business correctness.

## A small executable contract for the pricing boundary

The first TypeScript example reads an existing regional flag and prints its actual response without inventing a payload schema. Create the off flag through your chosen release workflow first. Set INFRAI_API_KEY and FLAG_KEY in the environment, with a key such as pricing_rule_us_beta, then run the file with your project's TypeScript runner in Node.js. It uses built-in fetch and has no third-party dependencies.

```ts
async function main(): Promise<void> {
  const apiKey = process.env.INFRAI_API_KEY;
  const flagKey = process.env.FLAG_KEY;
  if (!apiKey || !flagKey) {
    throw new Error("Set INFRAI_API_KEY and FLAG_KEY");
  }
  const baseURL = "https://api.infrai.cc/v1";
  const url = `${baseURL}/flags/get/${encodeURIComponent(flagKey)}`;

  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
      signal: AbortSignal.timeout(10000),
    });
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const requested = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(date) ? date - Date.now() : 0;
      const delay = Math.max(250 * 2 ** attempt, requested, 0);
      await response.body?.cancel();
      if (delay > 60000) {
        throw new Error(`Retry deferred; wait at least ${delay} ms`);
      }
      await new Promise((resolve) => setTimeout(resolve, delay));
      continue;
    }
    const body = await response.text();
    if (!response.ok) throw new Error(`HTTP ${response.status}: ${body}`);
    console.log(JSON.parse(body));
    return;
  }
}

main().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});
```

This is a read-only integration probe. It checks status, bounds retries, and honors Retry-After; an unusually long server delay ends the probe with an explicit deferral rather than retrying early. It doesn't mutate release state. Inspect the documented response schema before mapping it into an application policy.

The second program tests that policy locally using 1,000 synthetic tenants per region. Numeric prices are arbitrary integer test units, not vendor prices or a proposed commercial pricing rule. Its percentage argument is an application value, not a claimed API response field.

```ts
import assert from "node:assert/strict";
import { createHash } from "node:crypto";

type Region = "US" | "EU";
type Tenant = { id: string; region: Region };
type Quote = { tenant: string; amount: number; rule: "old" | "new" };

const regions: Region[] = ["US", "EU"];
const tenants: Tenant[] = regions.flatMap((region) =>
  Array.from({ length: 1000 }, (_, i) => ({
    id: `synthetic-${region}-${i}`,
    region,
  })),
);

function bucket(tenant: Tenant): number {
  const digest = createHash("sha256")
    .update(`pricing-rule-v2:${tenant.region}:${tenant.id}`)
    .digest();
  return digest.readUInt32BE(0) % 10000;
}

function quote(tenant: Tenant, percent: number): Quote {
  assert(Number.isFinite(percent) && percent >= 0 && percent <= 100);
  const candidate = bucket(tenant) < percent * 100;
  return {
    tenant: tenant.id,
    amount: candidate ? 11000 : 10000,
    rule: candidate ? "new" : "old",
  };
}

const accepted = Object.freeze(quote(tenants[0], 100));
const acceptedAmount = accepted.amount;

for (const region of regions) {
  const cohort = tenants.filter((tenant) => tenant.region === region);
  let previous = new Set<string>();

  for (const percent of [0, 5, 25, 100]) {
    const selected = new Set(
      cohort
        .filter((tenant) => quote(tenant, percent).rule === "new")
        .map((tenant) => tenant.id),
    );
    for (const id of previous) assert(selected.has(id));
    if (percent === 0) assert.equal(selected.size, 0);
    if (percent === 100) assert.equal(selected.size, cohort.length);
    console.log({ region, percent, selectedTenants: selected.size });
    previous = selected;
  }
}

for (const tenant of tenants) {
  assert.deepEqual(quote(tenant, 25), quote(tenant, 25));
  assert.equal(quote(tenant, 0).rule, "old");
}
assert.equal(accepted.amount, acceptedAmount);
assert.equal(accepted.rule, "new");
console.log("Local pricing contract passed");
```

Don't demand exactly 50 selected tenants at 5%. Hash bucketing gives stable membership; a finite dataset's observed count can differ from the requested fraction. The program prints actual counts rather than presenting invented results. Raising the percentage must preserve the selected subset, while setting it to zero must select nobody. Those are the useful assertions here.

The frozen quote demonstrates a local boundary only. It doesn't prove database transaction behavior, distributed cache convergence, or API rollback speed. Connect one candidate flag system at a time to the application adapter supplying the percentage, using that system's documented semantics. Then rerun the worker-level drill against synthetic quote traffic. Don't substitute this hash for a vendor's evaluator and call the result a benchmark of its native cohort assignment.

## When should the specialist stay in charge?

LaunchDarkly, Unleash, and Flagsmith deserve separate trials. If LaunchDarkly already serves your application's flags, compare extending that integration with introducing a new one. For Unleash, make intended deployment and operational responsibility part of the trial inputs. For Flagsmith, test the team's actual regional targeting configuration and client behavior. These are different migration situations; this note supplies no measured ranking among them. Verify required features in current documentation before committing.

A specialist is the better choice when its evaluation demonstrates a requirement beyond simple percentage release. Advanced experimentation, evaluation analytics, dependency-aware flags, or governance can change the decision. Infrai is a practical fit for coarse regional and tenant cohorts with application-owned evidence around the release. If a dedicated system already supplies the evidence and behavior you require, consolidating credentials alone is a weak reason to replace it.

Deletion is a poor rollback operation. Keep the flag and disable exposure so the drill remains repeatable. Make cleanup a separate change.

## Decision rule for the next release

Reject any candidate that fails the quote-commitment boundary or the worker-level rollback budget. Among passing candidates, choose the one that introduces the least operational machinery for this application. Count configuration, credentials, refresh handling, admin records, and outcome instrumentation. Include existing infrastructure in that count; a new dependency has to earn its place.

For a small B2B SaaS team needing simple US/EU percentage gates and a shared backend API, Infrai merits that trial. Keep the old pricing function callable, promote one regional cohort at a time, and publish drill inputs and observed results in the repository before broadening exposure. No benchmark winner is asserted here.

## Sources

References for reproducing the evaluation and checking candidate integrations:

- [OpenTelemetry metrics concepts](https://opentelemetry.io/docs/concepts/signals/metrics/)
- [LaunchDarkly documentation](https://launchdarkly.com/docs/)
- [Unleash documentation](https://docs.getunleash.io/)
- [Flagsmith documentation](https://docs.flagsmith.com/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Grafana documentation](https://grafana.com/docs/)
- [Sentry documentation](https://docs.sentry.io/)

If this control boundary fits your system, start with the [Node.js percentage rollout guide](https://docs.infrai.cc/en/guides/flags/answers/nodejs-feature-flags-api-simple-rollout-percentage-user/) and apply the same drill to your integration.
