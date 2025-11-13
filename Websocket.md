# WebSocket

The WebSocket system in Sentinel Hive provides **real-time** push from the server to connected clients (alerts, popups, dev/test signals). It lives in the **client API** and shares auth with the normal login flow.

---

## Overview

- **Endpoint:** `ws://<host>:5167/websocket?token=<JWT>`
- **Auth:** JWT token from `/auth/login` as a **query param**.
- **Format:** All frames are JSON with a top-level `type` discriminator.
- **Audience targeting:** Server can broadcast to **all** clients or **admins only**.

---

## Architecture

| File | Role |
|------|------|
| `client_api/websocket/hub.py` | Tracks active connections and sends frames. Exposes `broadcast()` and `broadcast_admins()`. |
| `client_api/websocket/routes.py` | The `/websocket` endpoint. Authenticates the token, tags the connection (admin vs user), and routes incoming messages. |
| `client_api/websocket/schema.py` | Pydantic models for client→server and server→client message shapes. |
| `client_api/alerts_schema.py` | Pydantic models for structured alerts used by HTTP→WS bridge. |
| `client_api/main.py` | Mounts routers and exposes HTTP bridges: `/notify` (popup) and `/alerts/notify` (structured alert). Both support **audience**. |

---

## Message Flow

1. Client connects with JWT: `?token=<jwt>`.
2. `routes.py` validates token; the connection is registered in `hub.py`. The hub remembers whether the connection belongs to an **admin** account.
3. The server can now push messages to:
   - **Everyone:** `hub.broadcast({...})`
   - **Admins only:** `hub.broadcast_admins({...})`
4. If a socket errors or disconnects, the hub drops it automatically.

---

## JSON Schemas

### Client to Server

| Type | Purpose | Example |
|------|---------|---------|
| `dev_popup` | Test a popup from Dev page. | `{ "type": "dev_popup", "text": "Test popup" }` |
| `dev_alert` | Inject a test alert into the alert feed. | `{ "type": "dev_alert", "title": "Test", "severity": "high", "tags": ["dev"] }` |

> These are **developer helpers**; production systems usually don’t send client→server frames.

### Server to Client

| Type | Purpose | Minimal Schema |
|------|---------|----------------|
| `popup` | Transient toast/banner. | `{ "type": "popup", "text": "System reboot scheduled" }` |
| `alert` | Structured alert (Alerts page + notifications). | `{ "type": "alert", "id": "<uuid>", "title": "Service Failure", "severity": "critical|high|medium|low", "timestamp": "<ISO-8601>", "source": "server|component", "description": "<optional>", "tags": ["<optional>"] }` |
| `error` | Validation errors for client test frames. | `{ "type": "error", "detail": "Invalid message schema" }` |

---

## Audience Targeting

Both **HTTP bridges** support an optional `audience` field:

```json
"audience": "all" | "admins"   // default: "all"
```

- `"all"` → broadcast to **every** connected client.
- `"admins"` → broadcast **only** to connections whose token is an **admin** account (hub stores this at connect time).

### Popup (HTTP to WS)

```
POST /notify
```

**Body**
```json
{
  "text": "Maintenance window",
  "audience": "admins"
}
```

**Response**
```json
{ "ok": true }
```

### Alert (HTTP to WS)

```
POST /alerts/notify
```

**Body**
```json
{
  "title": "DB migration starting",
  "severity": "high",
  "source": "ops",
  "description": "Expect elevated latency",
  "tags": ["db","migration"],
  "audience": "admins"
}
```

**Response**
```json
{ "ok": true, "id": "<uuid>", "timestamp": "<ISO-8601>" }
```

> If `SVH_NOTIFY_KEY` is set, callers must include header: `X-Notify-Key: <value>`.

---

## CLI Integration

From the **server CLI** (Typer app), you can trigger the HTTP bridges:

- **Popup to everyone**
  ```
  svh server broadcast "Hello"
  ```
- **Popup to admins only**
  ```
  svh server broadcast -a "Admin-only notice"
  ```
- **Structured alert (admins only)**
  ```
  svh server alert -a "DB migration starting" -s high --source ops --desc "Expect elevated latency"
  ```

Common flags:
- `--base-url/-b` to point at a specific client API (default `http://127.0.0.1:5167`)
- `--key` (or env `SVH_NOTIFY_KEY`) to satisfy protected endpoints

---

## Client Responsibilities

- Connect once authenticated: `ws://<host>:5167/websocket?token=<jwt>`.
- On `message`:
  - If `type === "alert"`, append to alert store (and optionally toast).
  - If `type === "popup"`, show a toast/banner.
- Optionally show a lightweight connection indicator (green/red) for debugging.

---

## Extending the System

1. **Define a new message type** (add to `schema.py`) with a unique `type`.
2. **Handle it in `routes.py`** (receive loop), and decide whether to `broadcast()` or `broadcast_admins()`.
3. **(Optional) Expose an HTTP bridge** in `client_api/main.py` if external systems will trigger it. Include `audience` if targeting is needed.
4. **Update the client** to handle the new server→client `type` and render appropriately.

**Guidelines**
- Keep payloads small and explicit (type-tagged).
- Prefer **new `type` values** over overloading existing ones.
- Use `audience: "admins"` when sending sensitive/privileged events.

---
## Shutdown Functionality

1. **Heartbeat** The server now has a heartbeat, the clients will logout if they stop receiving this message
2. **Graceful Exit** The server now messages all connected clients when it initiates shutdown forcing all clients to logout.
3. **Idle Timer** The client logs out if idle for 5 minutes.
4. **Token Management** The server forces clients to logout if Token TTL expires or token is revoked, Client request token refresh near token expiry.

## Quick Reference

- **WS endpoint:** `ws://<host>:5167/websocket?token=<jwt>`
- **HTTP popups:** `POST /notify` `{ text, audience? }`
- **HTTP alerts:** `POST /alerts/notify` `{ title, severity, source?, description?, tags?, audience? }`
- **CLI:** `svh server broadcast [-a] ...`, `svh server alert [-a] ...`
- **Targeting:** `"audience": "admins"` → only admin sockets receive it.


Note: AI was used to aid in the generation of this documentation.