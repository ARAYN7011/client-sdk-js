# livekit/client-sdk-js #2304 (late TrackPublishedResponse) - WIP (2026-12-13 pm)
Branch: ARAYN7011/client-sdk-js wip/2304-late-publish-response (3d58018e). pnpm install done; single vitest file runs.

## Gate / policy
- CONTRIBUTING: PR must link an issue labelled `accepted` (#2304 and #2302 are; #2363, #2350 are NOT -> do not start). CLA bot (user signed LiveKit CLA via python-sdks#990). AI assistance must be disclosed; description should be in user's own words. No AI ban.
- #2304: accepted, no assignee, no PR. rahulsjha claimed 2026-11-29 with "configurable timeout" plan; lukasIO (12-03) said a timeout option only moves the problem and wants server state reconciled: (a) queue an unpublish on timeout, or (b) follow a late response with an unpublish. rahulsjha silent 10 days, no PR -> stale but not formally released. Courteous next step: comment asking if still working / offering the design below before coding.
- #2302 has competing PR #2357 (open). #2363/#2350 not accepted (kiwijuicer / aamikus offered PRs).

## Repro (done, scaffold only)
RTCEngine.test.ts "late TrackPublishedResponse (#2304)": fake timers; addTrack rejects at 10s with ConnectionError.timeout; response at 11s hits SignalClientEvent.LocalTrackPublished -> only logs "missing track resolver" (RTCEngine.ts ~1040). No assertion on reconciliation yet.

## Root cause
RTCEngine.waitForTrackPublished (RTCEngine.ts ~810) hardcodes 10_000ms and deletes the resolver on timeout. LocalParticipant.publishTrack catch (~1362) removes the sender + renegotiates. The client has no way to tell the server the AddTrackRequest was abandoned: SignalRequest has NO media-track unpublish request (only unpublishDataTrackRequest). Server learns only via SDP renegotiation (sender removed/inactive), which may reach it before/after its pending AddTrack entry -> unknown.

## Open design question (blocker: needs server semantics)
Cannot choose between lukasIO's (a)/(b) without knowing what the server does with an AddTrack whose mid never appears / later disappears. Need: livekit server pkg/rtc (participant.go AddTrack, pending tracks, handling of inactive transceivers) or a local `livekit-server --dev` + Playwright run. Ask maintainers if a signal-level unpublish exists/planned. Candidate client-side design: keep a tombstone map cid->expiry on timeout; on late response, treat as abandoned: emit debug + ensure sender removal negotiated (already done) and, if protocol supports, send unpublish; tests: late response after timeout, response after cancelPendingTrack, response after cleanupClient, duplicate cid republish while tombstoned, fake timers. Optionally also expose publishTimeout (rahulsjha's idea) as secondary.

## Next steps
1. Install livekit-server (go) or read livekit/livekit pkg/rtc/mediatrack + participant AddTrack to learn semantics; 2. comment on #2304 with findings + proposal, wait for ack/assignment; 3. implement + tests; run pnpm test, lint, build (tsc).
