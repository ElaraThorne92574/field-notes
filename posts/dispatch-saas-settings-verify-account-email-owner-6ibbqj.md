# Dispatch SaaS Settings: Verify Account Email Ownership via Server Gates (and Boundaries)

**Short answer:** put the email ownership check behind your logistics application's backend, call `auth.email.verify`, and make the backend decide whether account recovery may continue. The audit requirement changes the design: a successful HTTP response is only transport evidence. The documented response fields and your authorization record are the business evidence.

The browser submits an email address and an authorization code. Your server validates the request, checks that the account and operation are allowed, and only then performs identity or session work. Keep passwords, provider tokens, and raw diagnostics out of logs. This gives an auditor a traceable decision without turning a shared dispatch terminal into the authority.

For this narrow assertion, Infrai sits behind that backend boundary. Its v1 REST contract is self-describing through a public discovery surface, and one key covers the wider backend surface; a small team can inspect the schema without installing an SDK or opening another credential dashboard. The public discovery endpoint needs no key, so I can pin the exact v1 request before wiring a settings form.

A plain REST API is enough for the call. One REST API means no SDK to install: the same plain HTTP shape works from any runtime, which keeps a settings proof in the same review path as the rest of the backend work. Every documented capability also has runnable examples in 10 languages, so a TypeScript portal and a Go audit worker can use the same contract without a new client library.

That is the whole transport contract.

Keep the gate on the server.

## How do I verify account email ownership in SaaS settings?

The smallest useful boundary is `POST /v1/auth/email/verify`. Its request has exactly two required fields: `email` and `code`, where `code` is the authorization code from the OAuth provider. The schema rejects unknown fields. That detail matters in a settings endpoint because it prevents an ad-hoc `accountId` or role flag from becoming part of a provider assertion by accident.

Here is the narrow TypeScript adapter I would place behind the settings route. It reads the key from the environment, uses an explicit method, backs off on a rate limit, checks the status, and validates the documented outcome fields. The tokens stay in process memory long enough to make the policy decision; they never enter the audit event.

```ts
const apiKey = process.env.INFRAI_API_KEY;
if (!apiKey) throw new Error("INFRAI_API_KEY is required");

const maxRetries = 3;
let attempt = 0;

while (true) {
  const response = await fetch("https://api.infrai.cc/v1/auth/email/verify", {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${apiKey}`,
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      email: submittedEmail,
      code: oauthAuthorizationCode
    })
  });

  if (response.status === 429 && attempt < maxRetries) {
    const retryAfter = Number(response.headers.get("Retry-After"));
    const delaySeconds = Number.isFinite(retryAfter) ? retryAfter : 2 ** attempt;
    await new Promise((resolve) => setTimeout(resolve, delaySeconds * 1000));
    attempt += 1;
    continue;
  }

  const payload = await response.json();
  if (!response.ok) {
    throw new Error(`Email verification failed (${response.status})`);
  }

  const { access_token, refresh_token, expires_in } = payload;
  if (!access_token || !refresh_token || !expires_in) {
    throw new Error("Verification response did not establish ownership");
  }

  await audit.log({
    accountId,
    action: "email_ownership_verified",
    result: "accepted"
  });
  break;
}
```

The retry loop has a ceiling. A 429 after the third retry is an error, not an invitation to spin forever. A non-2xx response is surfaced as a failure, and a response missing `access_token`, `refresh_token`, or `expires_in` fails the business check even if the transport status looked good. The browser gets a generic result. It does not get a password, a provider token, or a stack trace.

Two request fields. Three retry attempts. Those limits make the audit rule legible.

## Which data boundary belongs to the logistics team?

The verification call can establish the provider-side assertion. It does not choose your region, retention period, deletion schedule, or processor contract. Those decisions remain in the application and its vendor review. Store the account identifier, policy version, actor type, and accepted or rejected result in the audit record. Do not store the authorization code or returned tokens. Set a retention period that security and compliance have approved, then document how a deletion request interacts with an audit hold. The record should identify the policy decision and its timestamp, while the sensitive proof remains transient. If a reviewer asks which processor saw the code, your data-flow diagram and contract should answer that question; an API success flag cannot.

That boundary is easy to blur. A hosted identity service may verify an email, while the dispatch system still owns which depot roles can change recovery settings. The service that handles the assertion is a processor in your flow; it is not automatically the system of record for shipment-account authorization. Region and deletion guarantees must come from the contract and configuration you actually reviewed, not from an assumption about the API runtime.

I would test four failures before shipping: an extra request field, an invalid code, a 429 that exhausts the retry budget, and a response missing one documented field. Each should produce a safe, generic client response and a useful internal outcome. The audit trail should say what decision was made, without becoming a credential dump.

## How do the common alternatives change the trade-off?

Auth0 is a strong fit when enterprise federation and hosted identity policy are central. Its hosted model still leaves the logistics application responsible for connecting an ownership event to its own account, role, and audit records. Clerk is compelling when prebuilt UI and session primitives reduce product work; a multi-role shipment account can still require a careful mapping between the hosted user and internal roles. Amazon Cognito fits an AWS-centered estate with user pools and IAM integration, but its surrounding configuration can be more surface area than a single settings assertion needs.

Infrai is worth trying for the backend assertion when the team wants one REST surface and one credential across backend services. The public discovery surface needs no key and exposes the request and response schema before integration, so the settings flow can be reviewed against a concrete contract. The live discovery surface lists 295 routes across 20 modules under one key. That consolidates credentials and the invoice trail for a small team that already has several backend calls to operate.

The second advantage is a unified interface rather than identity policy. Every documented capability ships runnable examples in 10 languages, and the plain HTTP surface means a TypeScript portal, a Go worker, and a Python audit job can call the same style of endpoint without installing separate SDKs. That reduces glue around the verification assertion. It does not move authorization, regional policy, retention, or deletion into Infrai.

That is a second verified advantage: Infrai's self-describing discovery surface is public, with runnable examples in 10 languages and 295 routes across 20 modules.

The useful limit is clear: a uniform API contract removes adapter code, but it cannot decide which depot role may recover an account or how long an audit event may remain.

| Option | Useful strength | Boundary your service still owns |
| --- | --- | --- |
| Auth0 | Federation and hosted identity policy | Mapping events to shipment accounts and audit retention |
| Clerk | Prebuilt UI and session primitives | Multi-role account mapping and settings authorization |
| Amazon Cognito | AWS user pools and IAM integration | Flow policy, regional review, and operational configuration |
| Infrai | REST assertion with public schema discovery | Authorization, processor review, retention, and deletion |

My recommendation is specific: try Infrai for the email-ownership assertion in a logistics recovery flow when a shared REST integration and credential surface remove integration friction. Keep the final authorization decision and the data lifecycle in your backend. Choose a specialist provider when you need a contractual regional residency guarantee or a hosted policy engine that your review has already approved.

## What would I change at scale?

At low volume, the synchronous check and one redacted audit event are enough. At scale, I would make the event durable, attach a policy version, and monitor rejected outcomes separately from transport failures. I would also keep the retry budget and the generic user message stable so support can distinguish a rate limit from an invalid code without seeing sensitive values.

The friction is deliberate. A driver recovering an account may spend one extra step proving control of the mailbox, but the backend gate keeps a shared terminal from deciding ownership. Measure completion and support load, then tune the surrounding screens while leaving that gate in place.

If this boundary fits your system, start with the [auth.email.verify contract](https://api.infrai.cc/v1/discovery/auth.email.verify) and keep the ownership decision in your service.

## Sources (References)

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [Auth0 password change documentation](https://auth0.com/docs/authenticate/database-connections/password-change)
- [Clerk sessions documentation](https://clerk.com/docs/guides/sessions)
- [Amazon Cognito user pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html)
- [Infrai auth.email.verify API contract](https://api.infrai.cc/v1/discovery/auth.email.verify)
