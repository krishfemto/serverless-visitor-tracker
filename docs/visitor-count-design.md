# Visitor counter design notes

The repository documents an S3 frontend, API Gateway, Lambda and DynamoDB, but does not include the deployed application source. This document distinguishes the documented architecture from suggested improvements.

## Counting semantics

A cumulative visit counter counts requests or page loads; an active-visitor counter estimates distinct visitors within a recent window. An atomic increment alone does not measure currently active visitors. To confirm which metric the demo displays, inspect the deployed Lambda handler and table schema. Do not infer the count type from the screenshots alone.

## Suggested active-visitor implementation

If active visitors are required:
- Assign each browser session a random opaque ID without collecting names, email addresses or IP-based identities.
- Send a periodic heartbeat with the session ID and server-derived expiry.
- Store a last-seen timestamp per session; count only sessions within the chosen window.
- Treat DynamoDB TTL as eventual housekeeping, not as the source of real-time expiry.
- Use backoff when the API fails; stop background polling when the page is hidden.

For a cumulative count, use an atomic DynamoDB update instead of read-modify-write, and define whether repeat visits should count.

## Verification plan

| Scenario | Active-visitor expectation |
| --- | --- |
| Two distinct browser sessions | Count reflects two active sessions |
| Refresh one session | No extra active session |
| Session stops sending heartbeats | Excluded after the active window |
| API becomes unavailable | Frontend reports unavailable data rather than zero |
| Concurrent heartbeats | Independent session records remain consistent |

Only use a development or authorized test environment when checking these cases. Do not load-test the public demo.

## Operations

Check API Gateway error rates, Lambda errors and throttling, DynamoDB capacity/requests and unexpected billing. Grant the Lambda execution role access only to the specific table and actions needed. Never place long-lived AWS credentials in frontend code.
