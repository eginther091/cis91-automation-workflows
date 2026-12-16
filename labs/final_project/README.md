# EG Reel Factory — n8n video reel creation workflows

An automated short-video pipeline for Instagram Reels: a brief submitted through
`https://reels.ginther.dev` (or posted straight to a webhook) becomes a researched
script, sourced licence-free imagery, a voiced 9:16 MP4, an emailed approval request,
and — when I approve it myself — an Instagram post on `pastforwardbuff`. It runs as
four n8n workflows on **ginther.dev** plus a local render service that the workflows
call over a fixed Cloudflare tunnel, with a fifth workflow (`EG - Video Production
Error Handler`) catching failures from all of them.

---

## 1. The workflows

| Workflow | ID | Trigger | Role |
| --- | --- | --- | --- |
| `EG - Script Writer` | `Laubsz7SL6tskE63` | Webhook `POST /webhook/bca8dde2-47ad-430d-9de6-d47df7e54e1f` | Validates the brief, researches with Tavily, drafts + quality-gates the script with an OpenRouter LLM, logs the draft, queues Assembly |
| `EG - Video Reel Assembly` | `7JteM3uhoTLkLdwh` | Called by Script Writer (Execute Workflow) | Plans image queries, resolves plate images (Wikimedia/Openverse), POSTs the job to the renderer, marks the row `rendering` |
| `EG - Video Approval` | `hQU5T5SDX6vE6tlU` | Webhook `POST /webhook/eg-video-approval` (called by the renderer) | Emails the finished reel + script, waits on approve/reject, logs the decision, publishes to Instagram for owner requests, re-queues a fresh attempt on reject (max 3) |
| `EG - Video Production Error Handler` | `fA6xZ54WdSa9fCdD` | Error Trigger (set as `errorWorkflow` on all three above) | Formats the error, logs it to `EG Error Logs`, emails the alert |

Three inactive diagnostics sit alongside them and are not part of the pipeline:
`EG - Alert Email Test`, `EG - Credential Check`, `EG - Selfhost Smoke Test`.

**Webhook URLs (live instance):**

- Content Brief — `https://n8n.ginther.dev/webhook/bca8dde2-47ad-430d-9de6-d47df7e54e1f`
- Reel Ready — `https://n8n.ginther.dev/webhook/eg-video-approval`
- Plates Probe — `https://n8n.ginther.dev/webhook/eg-plates-probe-a8875065` (internal; the renderer asks for plate images)

**Data tables (one instance sharing both):**

- `EG Video Script Log` (`BWYxTE0qVnxyDp6y`) — one row per reel. Written by the workflows
  (`status` → `pending_review` → `rendering` → `awaiting_approval` → `approved` /
  `rejected` / `delivered`) and by the renderer (`video_path`, `rendered_seconds`,
  `render_error`).
- `EG Error Logs` (`3FHJcWPWYqAksKe0`) — rows written by the error handler and by
  in-workflow failure branches.

---

## 2. Setup

### 2.1 Accounts and credentials

Create these as n8n credentials **before** importing workflows, using the exact names
below — the workflows reference credentials by name, and the node-level ids differ per
instance.

| Credential name | Type | Where the secret comes from | Used by |
| --- | --- | --- | --- |
| `EG Brief Webhook` | Header Auth (`X-Webhook-Secret`) | vault entry `brief_webhook` | Webhook nodes in Script Writer + Video Approval; the re-queue call |
| `Tavily` | Header Auth | vault entry `tavily` | `Research Topic (Tavily)` |
| `OpenRouter account` | OpenRouter API | vault entry `openrouter` | `Draft Script`, `Self-Correct Draft`, `Plan Plate Queries` |
| `Resend` | Header Auth | vault entry `resend` | All email nodes in Video Approval + Error Handler |
| `Render Service` | Header Auth (`X-Render-Secret`) | vault entry `reel_render` | `Send To Renderer`, `Publish To Instagram`, `Check Publish` |

Extras that no n8n credential holds:

- **Instagram / Meta** — a system-user token, vault entry `instagram`. It is deliberately
  never stored in n8n; only the local render service's `/publish` route uses it
  (on `graph.facebook.com`).
- **n8n API key** — only needed to run these workflows from the command line; keep it in
  `.env` (`N8N_BASE`, `N8N_API_KEY`) and never echo it.
- **Vault** — Windows Credential Manager, via `./secret.ps1 get <name>` / `set <name>`.
  Read a value with `./secret.ps1 get brief_webhook` rather than hunting for it in a file.

### 2.2 The render service (required for Assembly + Approval)

`Video Reel Assembly` does not render anything itself — it POSTs to
`https://reels.ginther.dev/render` and `Video Approval` waits for the renderer to call
back. Without this service running, dispatch fails (`Render Endpoint` is unreachable).

On the machine that renders (`C:\Users\ginth\reels`):

```powershell
# starts the local service on 127.0.0.1:8765 and the named tunnel
powershell -NoProfile -ExecutionPolicy Bypass -File C:\Users\ginth\reels\start-render.ps1
```

- Needs Python with `kokoro-onnx`, `soundfile`, `python-docx` etc., FFmpeg on PATH (the
  script adds it), and the Kokoro model files in `models\`.
- Health check: `GET https://reels.ginther.dev/health` → `{"ok": true, ...}`.
- The tunnel hostname is fixed and must never be recreated — a new tunnel id means new DNS
  and a stale `Render Endpoint`.
- `pipeline/watchdog.py` (scheduled task `EG render watchdog`) restarts a dead service or
  tunnel every 2 minutes without changing the hostname.

### 2.3 Importing the workflows

**From the n8n UI** (simplest):

1. Export each workflow from the live instance — Workflow menu → **Download** (or
   `GET /workflows/{id}` from the public API).
2. On the target instance: **Workflows → Create Workflow → ⋯ → Import from File**.
3. Open every node with a credential and re-select the credential by name. n8n keeps the
   old instance's credential id otherwise, and the node fails with
   "credential not found" even though the name looks right.
4. Re-point instance-specific URLs where they appear as plain text rather than credentials:
   - `Queue Fresh Attempt` in Video Approval → the Content Brief webhook URL of the target instance
   - `Render Endpoint` (`render_url`) in Video Reel Assembly → the renderer URL
     (`https://reels.ginther.dev/render` unless you moved the tunnel)
5. Set `settings.errorWorkflow` on Script Writer, Assembly and Video Approval to the
   imported error handler's id, and mark that handler as an error workflow.
6. **Do not activate anything** (activation state does not travel with an import) and keep
   the workflow names prefixed `EG - `.

**From the API:** the public API has no `/import`; do `POST /workflows` with a payload of
`{ name, nodes, connections, settings }`. `PUT /workflows/{id}` replaces a workflow, so
re-send the existing nodes, connections and settings unchanged alongside an edit
(`PATCH` returns 405 on this server).

**Second instance (cis091):** `EG - Script Writer`, `EG - Video Approval`,
`EG - Content Production` and `EG - CP copy` also exist there with their own copies of
`EG Brief Webhook` (same value, different credential id), and `./cis091-api.sh` reads the
`n8n-cis091` vault entry for it. Keep both instances working, but treat ginther.dev as the
live one.

---

## 3. Triggering a test run

You need the render service up (§2.2) and the `EG Video Script Log` table present.

### Option A — through the site (the normal path)

Open `https://reels.ginther.dev`, enter the shared form password (vault entry
`reel_site_password`), fill in the topic, audience, length and keywords, submit. The site
POSTs to `render_service.py`'s `/brief` route, which adds the webhook secret server-side
and forwards the brief to the Content Brief webhook, so no secret ever touches the browser.
Public requests are capped at 3 per address per 10 minutes plus a global cap, and the
requester has to confirm their email address before anything is sent.

### Option B — straight at the webhook

```bash
SECRET="$(cd /c/Users/ginth/n8n-pi && ./secret.ps1 get brief_webhook | tr -d '\r\n')"

curl -sS -X POST 'https://n8n.ginther.dev/webhook/bca8dde2-47ad-430d-9de6-d47df7e54e1f' \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Secret: ${SECRET}" \
  --data-binary '{
    "topic": "how the Pony Express actually worked",
    "audience": "college students who like quick history",
    "format": "Reel (9:16)",
    "target_seconds": 30,
    "keywords": ["pony express", "mail", "1860"],
    "revision_count": 0,
    "owner_request": true,
    "requester_email": "eginther091@gmail.com"
  }'
```

Set `owner_request: true` to behave like an owner request (the review email goes to EG and
**Approve publishes to Instagram**). Leave it out, or set `false`, to test the public path:
that requires a valid `requester_email`, sends a confirmation link first, and Approve only
marks the row `delivered`.

### What a good run looks like

1. `202 Accepted` from the webhook (`{"accepted": true, ...}`), or a `400` JSON with
   `validation_errors` when the brief is incomplete.
2. New row in `EG Video Script Log`; Script Writer execution shows `Quality Passed?` true.
3. Assembly execution: `Send To Renderer` returns `{"accepted": true, "script_id": ...}`,
   row flips to `rendering`.
4. Renderer writes the MP4 under `Documents\Pi_cis091\Reels\`, then POSTs
   `/webhook/eg-video-approval`; Video Approval execution parks on `Await Decision`.
5. The review email arrives with the MP4 and the script attached plus approve/reject links.
   Approve and watch the row land on `approved` (or `delivered` for a public request);
   reject re-queues the same brief and stops after three retries.

### Negative tests worth running

| Test | How | Expect |
| --- | --- | --- |
| Missing topic | same POST with `"topic": ""` | `400` JSON listing `body.topic is required`; no spend |
| Wrong/absent secret | drop the `X-Webhook-Secret` header | `403` from n8n before the workflow runs |
| Bad render secret | `POST /render` with a wrong `X-Render-Secret` | `403` from the renderer, nothing rendered |
| Workflow crash | break a node on purpose, run once | row in `EG Error Logs` + alert email from the error handler |

Real executions behind these cases (ids, bodies, verdicts) are recorded in
[`reel-workflow-test-cases.md`](reel-workflow-test-cases.md); the docs copy of the same work
is [`documentation.md`](documentation.md).

### Where to look when it fails

- n8n: **Executions** on ginther.dev (filter by workflow), then `GET /executions/{id}?includeData=true`.
- Renderer: `C:\Users\ginth\reels\logs\service.log` (renders), `tunnel-named.log`,
  `start-render.log`, `watchdog.log`; published posts in `logs\published.jsonl`.
- If dispatch errors with `getaddrinfo ENOTFOUND`, the tunnel is down — run
  `start-render.ps1`, never recreate the tunnel.
- If the script writes but no reel appears, check the row's `render_error` column and
  `/health` before touching the workflow.

---

## 4. Documentation

Full project write-up (system overview, technical details, data flow, error handling,
AI governance assessment and test results): [`documentation.md`](documentation.md).

Related: [`reel-workflow-test-cases.md`](reel-workflow-test-cases.md) — every real execution
used as a test case, and `C:\Users\ginth\reels\README.md` for the renderer/watchdog internals.
