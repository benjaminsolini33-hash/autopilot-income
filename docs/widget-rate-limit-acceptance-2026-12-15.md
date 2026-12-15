# Widget rate-limit acceptance plan — 2026-12-15

Status: review-ready test plan. This document does not implement rate limiting, approve thresholds, or authorize deployment.

## Scope

Public widget routes:
- `endpoints/widget/session_POST.ts`
- `endpoints/widget/chat/send_POST.ts`
- `endpoints/widget/chat/upload_POST.ts`

The current source still contains explicit TODO comments stating that rate limiting is not shipped. In particular, `chat/send_POST` can call `agentCore.enqueueUserMessage`, which may trigger billable model work.

## Required implementation properties

1. Use a persistent, atomic PostgreSQL counter. Do not use process-local memory.
2. Trust only the platform-provided `x-floot-client-ip` header. Ignore caller-controlled forwarding headers.
3. Normalize IPv6 client addresses to /64 for IP buckets.
4. Derive bucket identifiers with HMAC and domain separation. Never persist raw IPs, JWTs, or external user IDs.
5. Apply controls before expensive work:
   - session creation: before minting a widget JWT;
   - chat send: before conversation creation and before agent enqueue;
   - upload presign: before minting an upload URL.
6. Reject oversized request bodies before fully buffering/parsing them; retain schema-level limits as a second layer.
7. Return HTTP 429 with a bounded `Retry-After` value when a bucket is exhausted.
8. Fail closed with HTTP 503 if the limiter cannot be consulted; do not enqueue model work.
9. Keep logs and metrics free of raw identifiers and secrets.
10. Add bounded retention/cleanup for expired buckets and document how cleanup is operated on the Free plan.

## Acceptance test matrix

| ID | Scenario | Expected result |
|---|---|---|
| RL-01 | Requests below configured threshold | Accepted; counter increments atomically |
| RL-02 | Request exceeds threshold | 429 with Retry-After; no session/chat/upload side effect |
| RL-03 | Two simultaneous requests race for final slot | At most one is accepted |
| RL-04 | Client spoofs X-Forwarded-For / X-Real-IP | Spoofed values are ignored |
| RL-05 | Trusted x-floot-client-ip absent | Strict shared fallback bucket; never unlimited |
| RL-06 | IPv6 addresses in same /64 | Same IP bucket |
| RL-07 | Anonymous visitor rotates client token | IP-level limit still applies |
| RL-08 | Identified principal changes display name/email | Principal bucket remains stable |
| RL-09 | PostgreSQL counter unavailable | 503; no agent enqueue or presign |
| RL-10 | Oversized raw body | Rejected before full parse/buffer |
| RL-11 | Chat request is limited | No conversation creation and no enqueue |
| RL-12 | Upload request is limited | No presigned URL minted |
| RL-13 | Bucket expiry/cleanup | Expired rows removed in bounded batches |
| RL-14 | Logs/metrics inspected | No raw IP, JWT, externalUserId, or secret |

## Operational gates

- Thresholds in the existing design note are provisional; review them against expected legitimate shared-IP traffic before adoption.
- Add explicit per-principal, per-IP, concurrency, and budget ceilings.
- Add an operator-visible kill switch that disables public widget ingress without disabling authenticated internal chat.
- Test in preview with mocked agent enqueue and storage. Do not use paid model generation for these tests.
- Verify the deployed release contains the limiter before directing public traffic to the widget.

## Current verified baseline (2026-12-15)

- Floot workspace source: all three widget endpoint files still contain TODO comments indicating no shipped limiter.
- Floot typecheck: clean.
- Specs explicitly run: themeMode, useDebounce, useMediaQuery — 3 passed, 0 failed.
- GitHub production-gate document exists on branch `docs/content-pilots-09-11`.
- This plan is documentation only. No SQL, endpoint changes, publish, or campaign activation performed.

## Manual approval required

1. Review the proposed limits and fallback behavior.
2. Approve DDL and retention strategy.
3. Implement and test the limiter in preview.
4. Compare workspace source with production and authorize a separate deployment.
