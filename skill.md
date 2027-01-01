---
name: warmr
description: "Use when working with Warmr (docs.warmr.so): warming up and
  posting TikTok, Instagram and Facebook accounts on the user's own connected
  iPhones; calling the Warmr Cloud API (/v1 runs, uploads, schedules, accounts,
  webhooks); connecting or operating Warmr through its MCP server and CLI; or
  helping with phones, warm-ups and posts that did not go as expected."
metadata:
  mintlify-proj: warmr
  version: "1.0"
---

## Product summary

Warmr warms up and posts for TikTok, Instagram and Facebook accounts. Your own Mac runs the Warmr app, and it does the work in the real apps on your connected iPhones. Agents interact with Warmr in three ways: (1) the **Cloud API** (`/v1`, Pro/Ultimate) to enqueue and read runs, uploads, schedules and webhooks; (2) the **Warmr MCP** and the public **`@warmr/cli`** (`npx -y @warmr/cli mcp`) for local control; (3) the dashboard for one-time setup. Primary docs: https://docs.warmr.so (page index: https://docs.warmr.so/llms.txt). Key API paths: `POST /v1/runs`, `POST /v1/runs/batch`, `POST /v1/content/uploads` (+`/confirm`), `POST /v1/schedules`, `POST /v1/webhooks`. Connect an agent: https://docs.warmr.so/agents/connect.

## When to use

- User asks to enqueue a warm-up or post for an account, or to stage many clips for one account.
- User wants to write code against the Warmr Cloud API: exchanging keys, uploading clips, creating schedules, subscribing to webhooks.
- User wants an AI agent to check Warmr setup, see what is running, or find out why a run failed, through the Warmr MCP or CLI.
- User reports a stuck phone, a warm-up that won't start, or a post that didn't go out.
- Do not use for: platforms other than TikTok, Instagram and Facebook, or anything requiring the API to drive a device (it cannot).

## Quick reference

**Cloud API auth**

| Step | Detail |
|---|---|
| Key | `wk_live_…`, minted on the Developers tab (owner/operator only, shown once) |
| Exchange | `POST <supabase>/functions/v1/exchange-api-key-for-session` with header `apikey: <publishable key>` and body `{"api_key": "wk_live_…"}` |
| Call | `Authorization: Bearer <access_token>` on `<baseUrl>/v1/...` |
| Expiry | `expires_at` is UNIX seconds; re-exchange near expiry or on `401` |

Three deployment values are required: `baseUrl`, `exchangeUrl`, `publishableKey`. `app.warmr.so` in docs is a placeholder.

**Core endpoints and scopes**

| Task | Endpoint | Scope |
|---|---|---|
| Enqueue run | `POST /v1/runs` (`type`: `warm_up`/`post`, `account_username`, `input.upload_id` for post) | `runs:write` |
| Batch posts (1–200 items, one account) | `POST /v1/runs/batch` | `runs:write` |
| Read / cancel / retry | `GET /v1/runs/{id}`, `POST .../cancel`, `POST .../retry` | `runs:read` / `runs:write` |
| Upload clip | `POST /v1/content/uploads` → PUT bytes to signed URL → `POST /v1/content/uploads/confirm` | `uploads:write` |
| Register handle | `POST /v1/accounts` | `accounts:write` |
| Recurring schedule | `POST /v1/schedules` | `schedules:write` |
| Webhooks | `/v1/webhooks…` | `webhooks:read`/`write` (opt-in) |

**Limits:** enqueue 120 runs/min/org (429 + `Retry-After`); batch 1–200 items; exchange 1000/key/day; schedule per-day cap 1–12.

**Agent (MCP/CLI) start:** connect with the prompt for your agent at https://docs.warmr.so/agents/connect#setup-prompts, then check `warmr.setup.status` for what is left. Show every change first and wait for the user's yes. CLI check: `npx -y @warmr/cli accounts list`.

## Decision guidance

| Situation | Use |
|---|---|
| Your own code needs to enqueue work | Cloud API (`/v1`) |
| An AI agent on the user's Mac should operate Warmr | Warmr MCP via `npx -y @warmr/cli mcp` |
| One clip, one account, now or later | `POST /v1/runs` with `post` |
| Many clips, one account, spread over time | `POST /v1/runs/batch` with `cadence` |
| Repeating cadence forever | `POST /v1/schedules` (not individual runs) |
| Account is brand new | Add with age "Brand new" in Incubator; it cannot post until warm-up graduates |
| Account is already active | Add as "Aged, active" to skip warm-up |
| Need to know if one phone is ready | Ask the Warmr MCP about that phone |
| Agent needs read-only access | Connect with `npx -y @warmr/cli mcp --readonly` |

## Workflow

1. **Identify the surface.** API call from code, or agent/CLI operation on the Mac. Read the matching page (see Resources).
2. **Check setup state.** For the API: confirm the org is Pro/Ultimate and the key has the required scopes (`GET /v1/keys` needs `keys:read`). For Mac: `warmr.setup.status` over the Warmr MCP.
3. **Check existing state before writing.** `GET /v1/accounts` (is the handle registered?), `GET /v1/devices` (valid `device_udid`s), `GET /v1/runs?status=queued` (avoid duplicates).
4. **Make the change.** For posts: upload (3 steps) → `POST /v1/runs` with `input.upload_id` and an `Idempotency-Key` UUID. For MCP config changes: dry run first, then real call after the user's yes.
5. **Verify.** Fetch the run by ID and check `status`; for posts, confirm `uploadsCount > 0` in the run result. If it failed, ask the Warmr MCP why before retrying.
6. **Report** the run ID, status and any next action to the user.

## Common gotchas

- **Raw key won't work on `/v1`.** You must exchange `wk_live_` for a Bearer session first.
- **Missing `apikey` header** on the exchange fails the request; exchange errors use a flat `{"error": "..."}` body, not the `/v1` envelope.
- **Downgrading off Pro/Ultimate** removes API access, including for existing keys.
- **Keys minted with no scopes** only get runs/accounts/usage read/write basics. Webhooks, keys and health are opt-in and must be requested at mint time; keys never gain scopes retroactively.
- **Idempotency-Key must be a UUID**, otherwise `422`. Always send one for posts.
- **Cancel only works on `queued` runs.** Claimed/running returns `409`. Retry only works on `failed`/`canceled`; a post whose clip already went out returns `409 source_consumed`.
- **`upload_object_missing` (422) on confirm** means the PUT never landed. Re-upload to the signed URL, then confirm again; re-issue the URL if the token expired.
- **Don't expect `carousel_post`**; it returns `422`.
- **API cannot set the platform or target app**, provide credentials or proxies, or drive devices. Don't try.
- **Brand-new TikTok/Instagram accounts** cannot post until their warm-up graduates; posts queued for incubating accounts are skipped.
- **The SDK (`@warmr/sdk`) is not on npm yet.** Use raw HTTP.
- **Starting a run isn't proof it worked.** Check the run's terminal status.
- **Quitting Warmr stops warm-ups.** Wait until none are running before quitting.
- **Bluetooth is the default control.** Warm-ups with Bluetooth need no Xcode. XCTest is optional; with a free Apple ID it needs a fresh install every 7 days.
- **Agent safety gates:** MCP writes need the user's explicit yes. The user can turn agent changes off in Warmr at any time. Don't try to bypass a refusal.

## Verification checklist

- [ ] Key exchanged for a session; requests carry a valid, unexpired Bearer token.
- [ ] Required scope present on the key for every endpoint called.
- [ ] `account_username` is registered in the org; `device_udid` (if set) is a known org device.
- [ ] Post runs include `input.upload_id` from a `confirmed` upload and an `Idempotency-Key` UUID.
- [ ] Batch size is 1–200 and all items belong to one account.
- [ ] Rate limits respected (`RateLimit-Remaining`, `Retry-After`).
- [ ] MCP/CLI config changes: dry run succeeded before the real call, and the user approved.
- [ ] Run status re-fetched after enqueue; failures diagnosed before retrying.
- [ ] Only TikTok, Instagram and Facebook accounts are used.

## Resources

- Full page index: https://docs.warmr.so/llms.txt
- Getting started (API): https://docs.warmr.so/developers/getting-started
- Authentication and key exchange: https://docs.warmr.so/developers/authentication
- Connect your agent (MCP): https://docs.warmr.so/agents/connect
