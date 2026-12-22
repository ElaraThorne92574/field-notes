# Node.js Video Job Inspection: 3-State Gates for Healthtech Creator Publishing

A healthtech creator workflow changes the inspection rule: a generated video cannot move from ‘done’ to ‘published’ until moderation has a recorded result. I use three explicit states—`queued`, `running`, and `review`—then require a separate `approved` decision before release. That small distinction keeps a slow generator, a failed moderation pass, and a real rejection from collapsing into one misleading status.

**Short answer:** inspect a job as a state machine, return a stable snapshot, and make publishing consume only an approved snapshot. The creator sees progress; operations gets an audit trail; the moderation gate stays the primary decision axis.

## What should an inspector answer?

The useful question is: can this asset be published safely right now, and what evidence supports that answer? A status endpoint that returns only `complete: true` cannot answer it. A creator may have a finished file while moderation is still pending, or a moderation service may have rejected an image embedded in the video thumbnail.

I keep the snapshot boring and explicit. It contains a job identifier, the current state, timestamps, an optional error code, and moderation evidence. State transitions are monotonic for the normal path: `queued` → `running` → `review` → `approved` or `rejected`. A retry creates a new attempt record; it does not rewrite the old decision.

That history matters in healthtech. If a reviewer asks why a clip was released, the answer should point to a decision event and the exact media digest that was checked. The digest is more useful than a mutable filename, especially when creators replace an upload while a generation worker is still running.

## The smallest working implementation

Here is a deliberately small Node.js shape. It separates job progress from the moderation decision, so a finished render remains inspectable while review is pending. The in-memory map stands in for a transactional store; production code should persist the same fields atomically.

```ts
type JobState = "queued" | "running" | "review" | "approved" | "rejected" | "failed";

type JobSnapshot = {
  id: string;
  state: JobState;
  createdAt: string;
  updatedAt: string;
  mediaSha256?: string;
  moderation?: {
    decision: "pending" | "approved" | "rejected";
    checkedAt?: string;
    policyVersion?: string;
  };
  errorCode?: string;
};

const jobs = new Map<string, JobSnapshot>();

function inspectJob(id: string): JobSnapshot {
  const job = jobs.get(id);
  if (!job) {
    throw new Error("job_not_found");
  }
  return structuredClone(job);
}

function canPublish(job: JobSnapshot): boolean {
  return job.state === "approved" &&
    job.moderation?.decision === "approved" &&
    Boolean(job.mediaSha256);
}
```

The important line is `canPublish`. It does not infer approval from elapsed time, a worker heartbeat, or a file appearing in object storage. A caller gets a false result until the moderation event and media digest are both present.

That is the gate.

For HTTP, expose one inspection resource and one publish command. Keep the response stable enough for polling and webhooks to share it. Return `202` while work is active, `200` for a terminal snapshot, and a machine-readable error body for a failed job. The exact transport matters less than preserving the state semantics across retries.

## How do asynchronous states fail in creator workflows?

The common failure is a race: the render worker marks a job complete, the UI enables Publish, and moderation finishes milliseconds later. The fix is a server-side gate, not a disabled button. Another failure is an orphaned `running` job after a worker disappears. Give each attempt a lease and emit a timeout event; do not let clients guess that silence means success.

A third trap is idempotency. A webhook can arrive twice, and a creator can press Publish twice. Store an event key with the transition and make the publish command conditional on the current version. If the version changed, return the fresh snapshot and ask the caller to re-evaluate. This costs a little database work and removes a class of duplicate releases.

I also record moderation coverage as data, not prose: which frame sample was checked, which policy version ran, and whether the check covered the final encoded file. Sampling a poster frame alone is a weaker control than checking the actual upload, but the system can at least expose that boundary to an operator. At higher volume, split the state log from the read model. An append-only transition table gives you an audit trail; a compact projection serves polling cheaply. Add correlation IDs to worker logs and metrics for time spent in each state. Alert on age in `running` and `review`, not just on process crashes. Those queues hide the user-visible delay. Keep retention rules explicit because video bytes and moderation evidence have different lifetimes. Encrypt stored media, restrict the inspection response to fields the creator needs, and keep reviewer notes behind an access check. A status API should not become an accidental patient-data export. The trade-off is configuration: more states and events improve diagnosis, but every new transition becomes a contract for clients and operators. I would start with the five states above, one versioned transition schema, and a test matrix for duplicate events, stale versions, worker timeouts, and moderation rejection. Expand only when a real incident needs a new distinction.

Publishing is then a consequence of evidence, not a guess about whether a background task probably finished.

## Sources

- https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types
- https://nodejs.org/api/
