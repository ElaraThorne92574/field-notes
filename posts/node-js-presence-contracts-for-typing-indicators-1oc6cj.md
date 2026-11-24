# Node.js Presence Contracts for Typing Indicators and Read Receipts (Marketplace Tabs)

TL;DR: For marketplace chat, define typing as a short server-timed lease and read receipts as an explicit, monotonic acknowledgement of visible messages. A connected buyer is not necessarily reading a seller's thread. Choose the API approach by testing that distinction before counting chatter.

The constraint that changes the design is an ordinary shopping flow: a buyer opens a listing conversation, switches tabs to compare another item, and leaves the original connection alive. A green connection indicator cannot establish that the buyer saw the seller's latest message. Nor should a lost stop-typing event leave a seller watching an indefinite animation. Presence accuracy starts with the meaning of the signal.

This note proposes an application contract for a Node.js service. The example thresholds are design inputs, not measured results or protocol guarantees. The public transport reference is WebRTC 1.0; its delivery controls help explain where application semantics still need work.

## What should an API promise for typing indicators and read receipts?

A typing indicator should mean that the other participant recently reported composing in this conversation. A read receipt should mean that an authorized participant acknowledged a particular point in the conversation after the client satisfied a defined visibility rule. Neither claim proves attention, comprehension, or intent to buy. Keep those limits in the UI wording.

Define the visibility rule before writing a handler. For this example, the conversation must be selected, the document visible, and the acknowledged message rendered in the viewport. These are proposed client requirements. The server can validate membership and message identity; it cannot independently prove what a human looked at. An automatic acknowledgement on socket delivery would silently change the meaning of read. Consider a proposed acceptance fixture with two listing conversations open: bicycle-17 is selected, while desk-23 receives a seller message in the background. Delivery may update the unread count for desk-23, but it must not advance that conversation's read cursor. Selecting desk-23 is still insufficient if the new message remains below the viewport. Only after the visibility rule holds should the client submit the acknowledgement. This fixture distinguishes transport delivery, conversation selection, and message exposure without claiming to detect human attention.

That distinction matters.

Use separate state for connection availability, recent composition, and acknowledged reading. A buyer can have an open connection and no active conversation. A seller can stop typing without disconnecting. A buyer who closes the tab after reading should keep the recorded acknowledgement. Treating all three as one online flag makes the implementation shorter and the marketplace signal less defensible.

## The constraint that changes the API contract

Start with authenticated conversation membership. Derive participant identity from the session, and scope every accepted event to a conversation the session may access. A client-supplied account ID is example data, not authentication. The code below deliberately receives an already authorized scope rather than accepting an identity field from an incoming event.

For typing, use a proposed 4,000 ms lease, renewed at most once per 1,000 ms per active device. Measure both values under the intended interaction pattern before shipping. The lease bounds how long an abandoned signal can survive without another accepted renewal; the renewal interval bounds application chatter while someone continues composing. Network delay and rendering delay still affect what the other participant sees. Expiration does not establish an exact human departure time.

For read receipts, assign a server-controlled sequence within each conversation and retain the greatest acknowledged sequence for each participant. Validate that the sequence names a message that the participant may read. Under this proposed contract, acknowledging sequence 42 means the conversation has been read through that point. A UI that jumps to isolated search results needs a different contract, such as per-message acknowledgements. Don't pretend a contiguous cursor describes sparse reading.

There is a trade-off: the contiguous cursor keeps storage and synchronization small, but it requires the client to be honest about which earlier messages were exposed. That is a product decision worth recording beside the event schema.

Extra configuration flags won't settle it.

## The smallest working state reducer

Keep the state transition small enough to test without a transport SDK. This TypeScript reducer handles one authorized conversation participant on one device. All timestamps come from the server caller. Message validation and persistence belong at the boundary, as the types make explicit.

```ts
type Scope = {
  conversationId: string;
  participantId: string;
  deviceId: string;
};

type State = {
  typingUntil: number;
  nextRenewalAt: number;
  readThrough: number;
};

type SignalEvent =
  | { kind: 'typing'; active: boolean }
  | { kind: 'read'; validatedSequence: number };

const leaseMs = 4_000;
const renewalGapMs = 1_000;

function applyEvent(state: State, event: SignalEvent, now: number): State {
  if (event.kind === 'read') {
    const seq = event.validatedSequence;
    if (!Number.isSafeInteger(seq) || seq < 0) {
      throw new RangeError('Invalid message sequence');
    }
    return { ...state, readThrough: Math.max(state.readThrough, seq) };
  }

  if (!event.active) {
    return { ...state, typingUntil: 0, nextRenewalAt: 0 };
  }
  if (now < state.nextRenewalAt) return state;
  return {
    ...state,
    typingUntil: now + leaseMs,
    nextRenewalAt: now + renewalGapMs,
  };
}

function snapshot(scope: Scope, state: State, now: number) {
  return {
    ...scope,
    typing: state.typingUntil > now,
    readThrough: state.readThrough,
  };
}

const scope: Scope = {
  conversationId: 'listing-bicycle-17',
  participantId: 'buyer-8',
  deviceId: 'browser-a',
};
const initial: State = {
  typingUntil: 0, nextRenewalAt: 0, readThrough: 0,
};
const composing = applyEvent(initial, { kind: 'typing', active: true }, 0);
const expired = snapshot(scope, composing, leaseMs);
```

Here, expired.typing is false. Nothing needs to receive a final stop event for that calculation to work. A production subscriber still needs an expiration update or a scheduled local display expiry; a reducer does not deliver UI changes by itself. Send remaining lease duration in snapshots, and measure the effect of transport delay on display expiry. Comparing a server timestamp directly with a buyer's wall clock would introduce a separate clock assumption.

The reducer also preserves readThrough when typing stops.

That is intentional.

Before acknowledging a read event to the sender, durably commit the participant cursor using an atomic maximum or an equivalent transaction. This pure function alone cannot prevent concurrent writers from overwriting a newer cursor. Keep that limitation visible in the implementation note instead of burying it in an SDK wrapper.

## Benchmark accuracy before counting chatter

A useful acceptance test starts with a visible listing conversation and then hides it while the connection stays alive. No new read acknowledgement should be generated. Next, drop the stop-typing event and advance the test clock through 4,000 ms after the last accepted renewal. The server snapshot should report false. Reordered read acknowledgements for sequences 42 and 41 should leave the stored cursor at 42. These are expected test outcomes, not reported benchmark results.

Add a two-device case. Closing the buyer's laptop must not clear a valid typing lease from their phone. Aggregate active device leases for display, while retaining the read cursor at the participant level. Bound device state with expiration and cleanup. This costs more state than one boolean per account, but it gives the displayed claim a precise interpretation.

Record time to the first authorized event, accepted renewals per active composition second, outbound deliveries per conversation, stale-indicator duration, and durable receipt commit latency.

Separate client attempts from accepted events.

A throttle at the server does not remove traffic already sent by the client. Measure application payload bytes and transport overhead separately rather than inventing a cost estimate from event counts alone.

The WebRTC specification exposes ordered delivery, retransmission limits, and bufferedAmount for data channels. These describe transport behavior and queued data; they do not define marketplace visibility or read semantics. If data channels carry the signals, test the selected delivery settings against the same acceptance cases. A successful send is insufficient evidence for a read receipt.

## What I would change at scale

Move ephemeral leases into shared state when participants can land on different service instances. Specify atomic renewal and expiration behavior. Retain durable participant cursors independently, and recover them when a client rejoins. Rejoining should obtain a current snapshot instead of replaying old typing events.

Deployment deserves one explicit rule: old and new clients must agree on the meaning of readThrough. Version a semantic change rather than silently reusing the field. During a rollout, inspect rejected events and cursor regressions alongside delivery latency. A low-latency graph can look healthy while a hidden conversation is being marked read.

The extra work is in authorization, device aggregation, durable cursor updates, and tests that exercise visibility transitions. Keep the public interface small. The decision criterion is whether the system can defend what its typing and read signals claim under tab changes, reconnects, and concurrent devices; chatter is a budget to measure after that contract holds.

## References

The transport claims above refer to WebRTC 1.0, particularly RTCDataChannel and RTCDataChannelInit. The lease, visibility rule, and cursor are application design proposals, not guarantees supplied by that specification.

- W3C WebRTC 1.0: https://www.w3.org/TR/webrtc/

## Further reading

- W3C WebRTC 1.0, RTCDataChannel and RTCDataChannelInit: https://www.w3.org/TR/webrtc/
