# Developer Guide: Build your own chatbot on MCip

> A 5-minute read for developers who want their own chat GUI in front of MCip — the
> pattern this demo implements end to end. The full contract is
> [`docs/integration-guide.md`](https://github.com/Magic-Creative/mcip-chat-demo/blob/main/docs/integration-guide.md);
> the working reference app is this repository.

## How it works

Every one of your users has an MCip account and their **own** chat key. Your backend
stores that key and sends each question with it; MCip answers **as that user** — their
workspaces, documents, permissions and credits apply. Your browser never sees the key:
it talks to your backend, your backend talks to MCip.

Four calls against `https://<mcip-host>/api/v1/ext` are the whole API:

| Call | What it does |
|---|---|
| `GET /me` | Validate a key: the user, the key's expiry, the workspaces it may use. |
| `POST /chat` | One turn. `stream: true` (SSE, recommended) or `stream: false` (one JSON body). |
| `GET /conversations/{id}/messages` | Rebuild a transcript (`limit`, `before` for paging). |
| `DELETE /conversations/{id}` | Delete the conversation, in MCip too. |

## One-time setup (with the MCip admin)

1. An MCip admin registers your system as an **API client** (Admin → API clients),
   bound to its organization. Ask for the client's name, and — while **Require client
   key** is on — its client key `ss_cli_…` (shown once, at creation or rotation).
2. Each end user creates a key in MCip (User settings → API key) with
   **Use for:** `External system: <your client>` — then pastes it into your
   "Connect MCip" screen. Give it an expiry and remind the user to rotate it.

Every request then carries both credentials:

```http
Authorization: Bearer ss_pat_<user key>
X-MCip-Client-Key: ss_cli_<client key>    # while the client requires it
```

## Your first streamed turn

```python
import json
import uuid

import httpx  # pip install httpx

BASE = "https://mcip.example.com/api/v1/ext"
HEADERS = {
    "Authorization": "Bearer ss_pat_<user key>",  # server-side only!
    "X-MCip-Client-Key": "ss_cli_<client key>",
}

me = httpx.get(f"{BASE}/me", headers=HEADERS).json()
workspace_id = me["workspaces"][0]["id"]  # present the whole list to the user

body = {
    "workspace_id": workspace_id,
    "message": "What is our refund policy?",
    "conversation_id": None,  # an id from a previous turn continues the thread
    "stream": True,
    "client_request_id": str(uuid.uuid4()),  # reuse the same id on retries
}
with httpx.stream("POST", f"{BASE}/chat", headers=HEADERS, json=body, timeout=600) as response:
    if "text/event-stream" not in response.headers["content-type"]:
        print(response.json())  # idempotent replay of a finished turn (see below)
    else:
        for line in response.iter_lines():
            if not line.startswith("data:"):
                continue  # blank lines and ': keep-alive' comments
            event = json.loads(line.removeprefix("data:"))
            if event["event"] == "start":
                conversation_id = event["conversation_id"]
            elif event["event"] == "delta":
                print(event["text"], end="", flush=True)  # append markdown in your UI
            elif event["event"] == "citation":
                citations.append(event)  # the sources behind the answer's [n] footnotes
            elif event["event"] == "done":
                print("\ncost:", event["usage"]["credits_micros"], "micro-credits")

# Next turn: the same call with conversation_id set — MCip keeps the thread.
```

This demo's [`app/mcip.py`](https://github.com/Magic-Creative/mcip-chat-demo/blob/main/app/mcip.py)
is a fuller version of this client;
[`app/relay.py`](https://github.com/Magic-Creative/mcip-chat-demo/blob/main/app/relay.py)
adds the retry loop.

## The rules that bite

- **Send a `client_request_id` with every turn and reuse it on retries.** MCip
  remembers it for 10 minutes: a retry of a *finished* turn comes back as stored JSON
  instead of rerunning (and charging) — even when the retry asked for `stream: true`,
  so branch on `Content-Type`.
- **Retry only what is safe**: `429` and `409 CONVERSATION_BUSY` (wait `Retry-After`,
  or `retry_after_ms` for precision), `5xx`, network failures, and streams cut before
  `done`. Use bounded attempts with backoff + jitter (this demo makes 4). Other `4xx`:
  fix the cause, don't retry.
- **Stream through proxies.** Idle connections are cut around 100 s (Cloudflare);
  MCip sends `: keep-alive` comments to keep them warm. Use `stream: true` there and
  a read timeout of several minutes.
- **Switch on `errorCode`, not on `message`.** Unknown events and fields may appear
  within v1 — ignore them. This demo maps every code to a UI state and an advice line
  in [`app/errors.py`](https://github.com/Magic-Creative/mcip-chat-demo/blob/main/app/errors.py).
- **`conversation_id` is the thread**: `null` starts a new one; pass the integer back
  (same user, same workspace) to continue. `GET .../messages` rebuilds the GUI from
  MCip's copy after a restart.
- **Actions that need approval are auto-rejected** and the answer continues with a
  note; show it (`action_rejected.message`) and let the user switch to Full access in
  MCip if they want such actions to run.
- **Keys are passwords**: store encrypted and server-side only; never in a URL, log
  or browser response — display at most the key's prefix.

## Keep reading

- [Live OpenAPI spec (Swagger UI)](https://demo-mcintelligentplus.magiccreative.ai/api/v1/ext/docs)
  — the MCip demo deployment's interactive spec: every endpoint, request/response and SSE model.
- [`docs/integration-guide.md`](https://github.com/Magic-Creative/mcip-chat-demo/blob/main/docs/integration-guide.md)
  — every field, error code and edge case (§5 events, §6 errors, §8 retries,
  §11 key storage, §12 limits, §13 example client, §14 FAQ).
- [README](https://github.com/Magic-Creative/mcip-chat-demo#readme) — quick start,
  the 10-minute acceptance path, and the [file map](https://github.com/Magic-Creative/mcip-chat-demo#which-file-shows-what).
- [`docs/deploy-cloudflare-tunnel.md`](https://github.com/Magic-Creative/mcip-chat-demo/blob/main/docs/deploy-cloudflare-tunnel.md)
  — runbook for exposing your deployment on a hostname.
