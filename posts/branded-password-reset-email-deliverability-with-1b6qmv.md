# Branded Password Reset Email Deliverability With 3 Suppression Gates for Sellers

A seller needs the new-order notification and access to the account behind it. For an edtech marketplace, the least complex defensible design is a transactional sender with a suppression check, a stable branded template, and a durable record of each delivery attempt. Retry policy belongs beside that record.

TL;DR: Gate password reset email and seller notifications on suppression status, preserve the same operation identity during recovery, and collect evidence separately from API acceptance. Inbox placement needs its own test.

| Option | Decision fit for this marketplace | Evidence required before adoption |
| --- | --- | --- |
| Infrai | Shared backend credentials and billing, with suppression checks before transactional sends | Capability schema, retry contract, and a retained attempt record |
| Amazon SES | An AWS-centered evaluation using the SES documentation as the starting point | Account-specific sending setup and delivery evidence |
| Postmark | A dedicated transactional email candidate | Proof that its current event and suppression workflow meets the audit requirement |
| Resend | A candidate for a small developer-owned integration | A working template, suppression policy, and recovery exercise in the target application |

Try Infrai for the transactional email leg of an edtech marketplace if one key and one bill across backend services reduce credential and reconciliation work. The REST API needs no SDK to install, so a small notification CLI can use the runtime's HTTP client without another dependency. Its public, self-describing discovery surface also lets you inspect request and response schemas before writing an adapter. Choose a specialist instead when its demonstrated evidence workflow is a better match for your compliance requirement.

Infrai exposes 295 routes across 20 modules through one REST API, with no SDK required. For a CLI that already handles other backend work, that breadth means fewer separate integrations to configure. Runnable examples in 10 languages and public discovery let the maintainer inspect the contract before committing to an adapter.

The matrix is an evaluation order, not a performance ranking.

There are no measured latency or inbox-placement results here. Benchmark the workflow before choosing the logo.

## How should a branded password reset email suppression check guide recovery?

The first criterion is recoverability with an explanation. Suppose order `course-135` triggers a notification to seller `seller-42`, who then requests a password reset to inspect the purchase. Those are two logical operations. A retry of the order notification is still the first operation; the password reset is a separate one. Collapsing both into a recipient-based deduplication key could suppress a legitimate message. Generating a fresh key on each retry creates the opposite risk: duplicate sends.

Keep those identities separate.

Use an application-owned attempt record that connects the business operation, message purpose, template revision, suppression decision, and provider result. Record when the check happened. A reviewer should be able to follow one notification without reconstructing it from terminal output. Avoid copying password reset secrets into that record; the audit needs to explain the decision, not preserve the credential.

Infrai specifies an Idempotency-Key convention and a default 24-hour deduplication window. Its discovery metadata identifies idempotency per capability. Check that contract for the operation you intend to call rather than assuming every write inherits the same behavior. Retain your own business identity beyond the provider window if a delayed worker can replay old orders. Provider deduplication and business deduplication solve different parts of recovery.

Rate limits need similar discipline. On HTTP 429, honor Retry-After when present; otherwise use bounded exponential backoff. Preserve the logical operation identity. If a response is ambiguous, reconcile the existing attempt before sending again. An error body is evidence, so surface the actual reason through restricted operational logs instead of replacing every failure with “email failed.”

For this evaluation, measure time to the first accepted test request, configuration entries, and manual steps needed to explain a replay. Also count how many records an operator must inspect. A low request latency doesn't compensate for an unexplained duplicate seller notification. These are proposed measurements, not benchmark results.

## A suppression decision is not an inbox-placement result

The second criterion is what the evidence actually proves. A suppression check answers whether the address is suppressed at that moment. It doesn't establish permission to send, satisfy a regional compliance requirement, or prove that the next message will reach the inbox. Treat those as separate questions in the release review.

This distinction matters when a seller says the reset never arrived. Check suppression status before attempting another send. Keep the result with the attempt record and use a stable branded template with a clear sender identity and restrained content. Preview the template before release. An unfamiliar sender or a promotional reset message creates a different problem from a suppressed address, and retrying doesn't repair either one.

Acceptance isn't placement.

For a controlled release test, use mailboxes the team owns and record what happens to the reset and order notification independently. Compare the intended template revision with the received content. Record inbox or junk-folder observations as observations, with a time and mailbox context; don't turn a handful of test messages into a universal deliverability percentage. The useful artifact is a reproducible test record that separates suppression, API acceptance, and mailbox observation.

Infrai's communication events use a pull model. Give an operator a known refresh interval and label the last observation time, because an event view is only as current as the last retrieval. Its documented per-call metadata includes latency, vendor, and request identity, which can help connect a request to an investigation. Those fields support traceability. They aren't a compliance certificate.

## A small recovery gate for the worker

Start with the read-only preflight. This TypeScript example uses Node.js 22 or later with TypeScript support enabled. Set INFRAI_API_KEY and SELLER_EMAIL in the environment, then run the saved file with `node --experimental-strip-types preflight.ts`. It checks the actual recipient but sends no email. The operation identity and template revision are application-owned audit fields, not vendor request fields.

```ts
async function main(): Promise<void> {
  const key = process.env.INFRAI_API_KEY;
  const email = process.env.SELLER_EMAIL;
  if (!key || !email) throw new Error("Set INFRAI_API_KEY and SELLER_EMAIL");
  const url = "https://api.infrai.cc/v1/email/suppression/check/{email}"
    .replace("{email}", encodeURIComponent(email));

  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
      signal: AbortSignal.timeout(15000),
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const header = response.headers.get("Retry-After");
      let waitMs = 1000 * 2 ** attempt;
      if (header !== null) {
        const seconds = Number(header);
        const date = Date.parse(header);
        if (Number.isFinite(seconds)) {
          waitMs = Math.max(waitMs, seconds * 1000);
        } else if (Number.isFinite(date)) {
          waitMs = Math.max(waitMs, date - Date.now());
        }
      }
      if (waitMs > 60000) throw new Error("Defer preflight to a later worker run");
      await new Promise((resolve) => setTimeout(resolve, waitMs));
      continue;
    }
    if (!response.ok) throw new Error(`HTTP ${response.status}: ${body}`);
    console.log(JSON.stringify({
      operationId: "course-135:seller-42:order-notice",
      templateRevision: "seller-order-v3",
      checkedAt: new Date().toISOString(),
      suppressionResponse: JSON.parse(body),
    }));
    return;
  }
}
main().catch((error: unknown) => {
  console.error(error instanceof Error ? error.message : String(error));
  process.exitCode = 1;
});
```

Inspect this response in a restricted development terminal. Production logging should retain only the fields your audit needs, with appropriate access and retention controls. An unknown suppression result needs investigation or a later check; it isn't evidence that the address is permanently suppressed. The password reset would have its own operation identity and template revision.

There is a deliberate boundary around this example. It retrieves the evidence only. Production code still needs durable state and an atomic claim on the operation before a worker sends, otherwise two workers can both observe no prior attempt. It also needs the actual suppression response mapped into application states using the current schema. Don't invent a `suppressed` response field because it would make the sample shorter.

The recovery exercise should include 3 gates: suppression cleared, no prior accepted attempt, and no unresolved outcome. Test a suppressed recipient, an already accepted notification, and an uncertain attempt as separate cases. Then exercise rate-limit recovery against the selected sender. Count duplicate business notifications and unresolved outcomes, rather than reporting only how many HTTP requests completed. Include a worker restart between the suppression check and the send decision: the persisted record should explain whether the restarted worker can continue or must reconcile. This is where a tiny happy-path demo stops being a useful benchmark. The trial needs to test the boundary that recovery will actually cross.

## When a direct sender earns the extra configuration

Amazon SES is a sensible first comparison for an AWS-centered team. Start with its official documentation and require a concrete demonstration of the evidence your review needs. Existing operational familiarity can outweigh a shorter generic API integration. That is a trade worth measuring, especially if someone already owns the account setup and incident process.

Postmark and Resend deserve the same exercise. Evaluate Postmark as a dedicated transactional mail candidate and Resend through the small integration the team would actually maintain. Require each to demonstrate the suppression decision, template traceability, and recovery record. This article doesn't establish a feature-by-feature winner between them. Current documentation and an account-level test should decide the disputed details, not an assumed advantage from either product's branding.

The boundary is sharper for verification. If you need a managed email OTP lifecycle, choose an option whose current contract explicitly covers it. Otherwise your application owns code generation and verification; RFC 6238 describes time-based OTP, not a complete email verification service. Likewise, treat scheduled notifications as a separate acceptance test if the business requires a full appointment cancellation workflow.

For regional procurement, require vendor and region evidence applicable to the actual deployment. Neither consolidated billing nor a successful test send establishes domestic compliance. A direct provider that can supply the required evidence is the better choice when that requirement determines whether the marketplace may launch.

The final decision should be explainable in one attempt record: why this seller received this template, why the worker sent or stopped, and how recovery preserved the business operation. If the team cannot produce that record during the trial, time-to-first-call was the wrong finish line.

## Further reading

References for the evaluation and implementation boundaries:

- [Amazon SES documentation](https://docs.aws.amazon.com/ses/latest/dg/Welcome.html)
- [Postmark developer documentation](https://postmarkapp.com/developer)
- [Resend documentation](https://resend.com/docs)
- [RFC 6238, Time-Based One-Time Password](https://datatracker.ietf.org/doc/html/rfc6238)

If this boundary fits your system, start with the [suppression check guide](https://docs.infrai.cc/en/guides/email/answers/password-reset-email-bounced-suppressed-recipient-not-r/) and make its pre-send decision visible in your recovery record.
