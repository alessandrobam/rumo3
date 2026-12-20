# Rumo 3 — Agent Orchestration Pilot

Rumo 3 is a clean-sheet take on Rumo: not a task app with AI features, but an
orchestration layer where a human invites agents into a goal, shares context,
approves proposals, and gets work done. The human owns the goal. Agents are
guests: scoped, expiring, revocable, and unable to contact, spend, book,
share, or delete without explicit approval of exact content.

## Pilot scope (this build)

A single-file web pilot (`index.html`, no build step, state in localStorage):

- **Goal rooms** — goal contract (outcome, why, constraints, non-goals, context)
- **Invited agents** — propose-only default scopes, one-click revoke
- **Approval inbox** — proposals enter the queue only after the human's yes
- **Shared queue** — owners, states (proposed → approved → running → blocked →
  needs review → done), approval gates, stall flagging
- **Context pack export** — `rumo3.context-pack.v1` JSON an agent reads first
- **Agent result import** — `rumo3.agent-result.v1` JSON: proposals, results,
  approval requests with exact content
- **Activity log** — provenance for every decision

Seeded with the first real pilot goal: **Properly maintain my house**
(Mundelein townhome), including the genuinely stalled pest-control action.

## Run it

Open `index.html` in a browser. That's it. Reset/export from the header.

## The loop

1. Invite an agent into a goal (propose-only scopes by default).
2. Export/copy the context pack; give it to the agent (chat, local MCP agent,
   API model, relay — transport is interchangeable).
3. Agent returns a result JSON (see `PROTOCOL.md`).
4. Import it. Proposals wait in the approval inbox; approval requests show
   exact content; results attach to actions as "needs review."
5. Approve/reject in seconds. Rumo logs everything and flags stalls —
   including agent stalls and vendor no-replies.

## What this pilot deliberately is not

- Not an update to Rumo-at-home (Tauri app). Rumo 3 starts from the
  orchestration model; proven pieces (Speed Run, capture, local-first files)
  get re-earned here.
- No server, accounts, or cloud. Local-first; sync/relay/MCP are transports
  added only after the loop proves itself.
- No agent execution inside the pilot. Agents work outside and return
  results; execution surfaces (browser, email) stay behind approval gates.

## Next steps after the pilot proves the loop

1. File protocol: goal folder with `context-pack.json` / `result.json`
   watched automatically.
2. Local MCP server exposing propose/claim/update/attach/request-approval
   tools with scope checks.
3. Resident API-model agent under the same invite rules.
4. Recurrence + stall rules engine; approval-load metrics.
5. Optional encrypted relay for cloud agents (outbound polling, no inbound
   ports).

## Automation (v0.2)

Manual import is a fallback, not the product. The pilot now has a
**Connect OneDrive mailbox** button (Microsoft Graph, MSAL):

- Signs in with the user's Microsoft account (existing app registration).
- Polls `Rumo3/house/inbox/` every 30 seconds.
- Auto-imports new `agent-result.*.json` files into the approval inbox.
- Moves imported files to `processed/` so the inbox stays clean.
- Pushes a fresh `context-pack.json` after each sync so agents always
  read current context.

Setup required once: host the pilot at a stable URL, register that URL
as an SPA redirect URI in the Azure app registration, and grant
delegated `Files.ReadWrite` consent. Until then, manual import works.
