# Roadmap

Work that is planned but deliberately not started yet. Items here are written down
so the decisions already made survive until someone picks them up. Nothing in this
file is committed to a release.

## Mobile remote (Android app + QR pairing)

**Status:** idea, not started (recorded 2026-11-30)

**Goal.** Watch and drive Qubexa IDE chat sessions from a phone, from anywhere in the
house (or outside it), without sitting at the desk. The app UI is deliberately
small: a session list and the chat panel, nothing else. Pairing happens by scanning
a QR code shown by Qubexa IDE.

**Non-goals.** Editing code on the phone, a Qubexa IDE cloud backend, and multi-user
access. The desktop app stays the only place where agents run.

### Path A — `serve-web` plus a thin Android shell (estimate: 1-3 days)

Qubexa IDE is a Code - OSS fork, so it already ships the web server:

```
qubexa serve-web --host 0.0.0.0 --port 8000 --connection-token <random hex>
```

The QR code encodes `http://<pc-lan-ip>:8000/?tkn=<connection-token>` (`tkn` is
`connectionTokenQueryName` in `src/vs/base/common/network.ts`, so the server sets
the `vscode-tkn` cookie and redirects to a clean URL). On Android
that URL opens either as a PWA (installable, zero code) or inside a ~100 line
WebView wrapper. This validates the whole idea cheaply.

Caveats:

- The whole workbench is reachable, not just chat. Mitigate by opening with the
  auxiliary bar maximized
  (`src/vs/workbench/contrib/chat/electron-browser/chat.contribution.ts` already
  does `layoutService.setAuxiliaryBarMaximized(true)`) or by rendering only the
  chat part.
- Qubexa IDE agent features under the web server are untested. Extensions do run in a
  Node extension host there, so this should work, but verify before promising it.
- `--connection-token` is a full credential: random, never logged, rotatable.

### Path B — native Compose app plus a local bridge (estimate: 2-3 weeks)

Two pieces:

1. **Bridge**, shipped inside `extensions/qubexa` rather than core (keeps the
   upstream diff at zero). It reuses the existing services (`IChatService`,
   `IChatSessionsService`, `IChatWidgetService`) instead of scripting the UI:
   - `GET /sessions` — list sessions with title, timestamp, model
   - `GET /sessions/:id` — message history
   - `POST /sessions/:id/messages` — send a prompt
   - `WS /sessions/:id/stream` — streamed tokens, tool calls, approval requests
   - `POST /pair` — exchange the one-time QR token for a session token
2. **App** (Kotlin + Compose): session list, chat thread, streaming text,
   markdown and code block rendering, QR scanner (ML Kit / ZXing), token in
   `EncryptedSharedPreferences`, reconnect after sleep or network change.

Sequencing that avoids waiting three weeks for the first usable build: ship the
bridge first (day 3-5, immediately usable from a mobile browser), then wrap it in
the Compose UI.

### Cost

| Item | Free option | Paid option |
| --- | --- | --- |
| Tooling | Android Studio, Kotlin, Compose, ZXing/ML Kit | - |
| Distribution | build APK locally, sideload | Google Play, $25 one-time |
| Remote access | Tailscale personal, Cloudflare Tunnel | fixed domain, or ngrok / VPS ~$5/mo |
| Server | none, the bridge runs on the user's PC | - |
| Models | the user's own API keys | - |

### Constraints

- The desktop must stay awake with Qubexa IDE running; there is no headless mode.
- LAN only by default. Outside the house needs Tailscale (no open ports, free) or
  a tunnel. QR codes must therefore encode the current address, not a fixed one.
- Pairing tokens must be revocable from Qubexa IDE settings, and TLS is required as
  soon as traffic leaves the LAN.
- Streaming must survive reconnect: a reconnecting client asks for the tail of the
  current response rather than restarting the turn.

### Open questions

- Is the chat view the right surface, or should the app mirror the Agents window
  (`src/vs/sessions`)?
- SSE or WebSocket for the stream? WebSocket is better for approvals and tool
  events in both directions.
- Does the phone need to start new sessions, or only continue existing ones?
