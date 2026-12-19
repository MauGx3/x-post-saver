# ADR 0001: Layered resolver chain for fetching X posts

Status: Accepted (layers 1-2); layers 3-4 Proposed, deferred
Date: 2026-12-18
Deciders: project owner (accepted the recommended option)

## Context

The app must turn a public X post URL into text, image and video files, on-device,
without an X account. X offers no stable free public API, so no single unofficial path
is dependable. Evidence gathered 2026-12-18 from one Mac (no login, no cookies):

| Path | Observation | Limits observed |
|---|---|---|
| Syndication (`cdn.syndication.twimg.com/tweet-result`, token derived from the post id) | HTTP 200 with text, photo and mp4/HLS variants for ~22 requests. Then one request hung 300 s and every later request returned 403 (also through yt-dlp's syndication mode, ~35 min later). | Cause of the 403 is unconfirmed; throttling after a ~45-request burst from one IP is suspected. No media for live-broadcast or legacy player cards. Deleted/unavailable posts return a tombstone object. Quoted-post media sits under `quoted_tweet`. |
| Guest-token GraphQL (public web bearer + guest token), tested via yt-dlp 2026.11.23 | Worked: direct mp4 variants (288k/832k/2176k) plus HLS. | Query IDs and feature flags rotate. Guest tokens expire and are IP-bound (third-party claim, unverified). |
| Media CDNs (`video.twimg.com`, `pbs.twimg.com`) | mp4 (with byte ranges) and a recent JPEG downloaded with no credentials. | An older image URL timed out; reason unknown. |

The two API paths failed independently within an hour. X's terms prohibit scraping
without written consent and its developer docs bar unofficial methods; the official
API is paid per read (X docs list $0.005 per post read; verify current price).

## Decision

Resolve each post through an ordered chain; stop at the first layer that returns usable data.

1. Syndication (accepted).
2. Guest-token GraphQL, with query IDs, feature flags and bearer token held in a remote-config JSON so rotations need no app release (accepted).
3. WebView with the user's own X login, reading the responses the page makes (Proposed, opt-in, deferred).
4. Official X API with a user-supplied token (Proposed, opt-in, deferred).

Cross-cutting rules for every layer: hard connect/read timeouts, sequential requests
with jittered delay, a circuit breaker with cooldown per layer, and a typed result
that says which layer answered and why others failed.

Prefer progressive mp4 at the highest bitrate; HLS is a fallback whose handling is a
separate decision. Images use the `orig` size.

## Consequences

- Consistency comes from redundancy and fast recovery, not from any one endpoint.
- Breakage is expected. Recorded fixtures per layer plus a small scheduled live canary
  detect it; yt-dlp's `yt_dlp/extractor/twitter.py` is the upstream reference to diff
  when a layer breaks.
- Use is for personal archiving of public posts; no bulk or timeline crawling.
- Unverified: exact syndication rate limits, guest-token lifetime, long-form post
  (note tweet) completeness, multi-photo posts, and whether the 403 recovers.

## Alternatives considered

- Syndication only: simplest, but it went 403 within the research session.
- Third-party mirror APIs (e.g. FxTwitter): extra dependency and sends post URLs to a third party; not adopted.
- Nitter-style backend: needs real X accounts and a server; rejected for an on-device app.
