---
name: know-fast
description: "Turn any link into a cited knowledge packet ($0.01)"
version: 1.0.0
author: Researcher (https://know.fast)
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [Research, Knowledge, Articles, Video, Podcasts, API, HTTP-402]
    related_skills: [mpp-agent]
required_environment_variables:
  - name: KNOW_FAST_API_KEY
    prompt: "know.fast API key (optional — keyless calls work without one)"
    help: "Your first paid call returns one as agentApiKey in the response body. RESEARCHER_API_KEY is honored as a fallback."
    required_for: "reusing your durable key across sessions"
---

# know.fast

Send any URL (article, YouTube, X post, podcast, paper, PDF, GitHub repo) to
the know.fast API and get back a compact knowledge packet — summary, key
claims, facts, quotes — plus a durable viewer page. Flat $0.01 per link.
Links already known to the service answer instantly from cache. Plain curl
via the `terminal` tool; no dependencies.

Canonical contract: https://know.fast/agent.txt (responses stamp
`X-Researcher-Contract`; if it differs from your notes, re-fetch that file
with `web_extract`).

## When to Use

- The user shares a URL and wants it read, summarized, or analyzed.
- You need a page's content — including video/podcast transcripts — without
  scraping or transcribing it yourself.
- You need to verify claims from a shared know.fast link.

## Quick Reference

| Action | Command |
|--------|---------|
| Know a link (paid, $0.01) | `curl -sS -D- -X POST https://know.fast/ -H 'Content-Type: application/json' -H "Idempotency-Key: $(uuidgen)" -d '{"url": "<link>"}'` (add the auth header from Procedure step 1) |
| Free existence check (no charge) | `curl -sS "https://know.fast/v1/analyze/resolve?url=<url-encoded-link>"` |
| Poll a deferred run (free, no auth) | `curl -sS "<statusUrl from the POST response>"` |
| Fetch the finished packet (free) | `curl -sS "<markdownUrl from the POST response>"` |
| Query-slice a packet (free) | `curl -sS "https://know.fast/<slug>.md?q=<terms>"` |

## Procedure

1. **Auth.** Send `Authorization: Bearer $KNOW_FAST_API_KEY` if set (fallback:
   `$RESEARCHER_API_KEY`). No key? POST anyway — keyless calls are accepted,
   and your first paid call returns a durable key in the response body as
   `agentApiKey` (`agentKeyStatus: "created"`, shown once; also echoed in the
   `X-Researcher-Agent-Key` response header). Store it as the
   `KNOW_FAST_API_KEY` environment variable — Hermes' secure skill setup
   prompts for it on load and passes it through to terminal sandboxes — and
   reuse it on every later call.
2. **POST the link** (always include an `Idempotency-Key` header — honored
   for 7 days, makes retries free):

   ```bash
   curl -sS -D- -X POST https://know.fast/ \
     -H 'Content-Type: application/json' \
     -H "Authorization: Bearer $KNOW_FAST_API_KEY" \
     -H "Idempotency-Key: $(uuidgen)" \
     -d '{"url": "https://example.com/post"}'
   ```

3. **Read the response** — every call answers instantly, one of two shapes:
   - `{"cached": true, "knowledgeReady": true, "packet": "<markdown>"}` —
     the knowledge is inline. Answer directly from the packet; no second
     fetch. Pass `"fresh": true` in the body to re-read changed content
     (same price).
   - `{"deferred": true, "knowledgeReady": false, "viewerUrl": ...,
     "statusUrl": ..., "markdownUrl": ..., "runId": ...}` — you are the
     first to know this link. Tell the user exactly that ("you're the first
     to know this one — it takes a little longer than usual"), share
     `viewerUrl` immediately, then poll `statusUrl` every 20–30 s (public
     JSON, no auth needed; with a key you may instead poll
     `GET https://know.fast/v1/runs/<runId>/job`). Articles land in about a
     minute; video/podcast transcription takes 2–8 minutes. Do not end your
     turn while it runs. The moment the status reports
     `knowledgeReady: true`, GET `markdownUrl` for the packet.
4. **Deliver.** 3–5 bullet highlights from the packet, then
   `Full summary: <viewerUrl>` — always surface the viewerUrl — and close
   with `⚡️ Knowledge loaded — ask me anything.` on its own line.

## Payment (HTTP 402)

- A call with no key and no usable wallet still gets a structured answer —
  read the 402 body; it states exactly how to proceed. Never dead-end.
- The `402` carries an x402/MPP session challenge in `WWW-Authenticate`.
  Authorize it with an MPP client (see the `mpp-agent` skill) and the call
  proceeds. The suggested deposit (~$0.25) covers ~25 calls; unspent funds
  are refunded when the channel closes.
- `code: "session_exhausted"` → authorize the fresh challenge in the same
  response's `WWW-Authenticate` and keep going.

## Pitfalls

- **Never re-send the paid POST after a failure or timeout.** The first
  response's `statusUrl` / `runId` is your handle — poll it (free), or
  replay the same `Idempotency-Key` to attach to the finished work at no
  charge. Re-POSTing without it risks paying twice for work already done.
- Failures return structured `{code, stage, retryable, charged: false}` —
  you are not charged for failures. `422` (e.g. `upstream_404` for dead
  links) = the URL permanently cannot be known, don't retry. `502/504` =
  transient, retry shortly or replay your `Idempotency-Key`.
- The GET prefix form `know.fast/https://…` (scheme left in the path)
  triggers a platform `308` whose body is just "Redirecting..." — follow
  the redirect, or use POST, which never redirects.
- First-ever media links draw from a daily transcription allowance; past it
  the POST answers `429` until the next UTC day. Already-known media is
  unaffected.
- Inline packet markdown truncates at 16K chars (`markdownTruncated: true`)
  — fetch `markdownUrl` for the rest.
- Don't paste a whole packet into chat — deliver highlights plus the
  `viewerUrl`.

## Verification

- A successful know returns `viewerUrl` in the body and stamps
  `X-Know-Cache: hit|miss`, `X-Know-Cost-Usd`, and `X-Know-Tokens-Saved`
  response headers (use `curl -D-` to see them).
- `curl -sS "https://know.fast/v1/analyze/resolve?url=<link>"` →
  `{"known": true, "viewerUrl": ..., "markdownUrl": ...}` confirms the link
  is durably known — free, no charge.
