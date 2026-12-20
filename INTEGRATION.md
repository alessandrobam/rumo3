# Inviting a non-local agent (like Muse) into Rumo 3

Muse is not local to the user's computer and Rumo cannot call Muse as an
API today. So the invite is not a network connection to the agent. It is a
**mailbox**: Rumo and the agent exchange two kinds of files through a
transport both can reach.

```
Rumo (your PC)                         Muse (cloud personal agent)
--------------                         -----------------------------
Goal room
  └─ invite record (scopes, expiry)
  └─ context-pack.json  ──transport──▶  reads pack, does work
  ◀──transport──  agent-result.json     proposals / results / approvals
Approval inbox
  └─ you approve exact content
  └─ activity log
```

## Transports, in order of practicality

### 1. Chat handoff (works today, zero setup)
Rumo exports `context-pack.json`; the user pastes/uploads it to Muse in
chat; Muse returns `agent-result.json`; the user imports it into Rumo.
The human is the courier. Perfect for proving the loop; annoying at scale.

### 2. PC folder via the Muse Windows app (works today, with permission)
Rumo keeps each goal in a folder on the PC, e.g.
`Documents\Rumo3\house\` with `context-pack.json`, `inbox\`, `outbox\`.
The user says "Muse, check the house room." With file access granted in
the Windows app, Muse reads the pack and writes a result file back
(write approvals apply). No cloud copy of the goal data.

### 3. Shared cloud folder (recommended pilot transport)
Rumo syncs a small exchange folder through OneDrive (or Dropbox):

```
OneDrive/Rumo3/house/
  context-pack.json        <- Rumo writes, agent reads
  inbox/                   <- agent writes agent-result.*.json here
  processed/               <- Rumo moves imported results here
  invite.json              <- scopes, expiry, pack version/hash
```

The user asks Muse to check the room (or authorizes a scheduled check).
Muse reads the pack from OneDrive, does the work, writes the result into
`inbox/`. Rumo imports on next open/sync. Works from phone or PC, keeps an
audit trail, and the goal's full data never leaves the PC — only the
scoped pack does.

### 4. Private Git repo (good for developer agents)
Context packs and results as commits in a private repo. Version history is
free; ergonomics are worse for non-developer agents. Best for coding
agents that already live in Git.

### 5. Relay (future, for agents with APIs)
Rumo polls an encrypted queue (e.g. a Cloudflare Worker) outbound — no
inbound ports. Remote agents with API/webhook support post results to the
queue with a per-invite token. Note: this helps API agents; a personal
agent without a public endpoint (Muse today) still arrives via
transports 1–3.

### Local agents are the easy case
Agents running on the same PC connect directly: file protocol first, then
a local MCP server (`get_context_pack`, `propose_action`,
`attach_result`, `request_approval`) with scope checks in Rumo.

## What an "invite" actually contains

```json
{
  "agent": "Muse",
  "goal": "house",
  "transport": { "kind": "onedrive_folder", "path": "Rumo3/house" },
  "scopes": ["read_context", "propose_actions", "update_own_actions",
             "attach_artifacts", "request_approval"],
  "expires": "2027-03-20",
  "packVersion": 3,
  "packHash": "sha256:…"
}
```

- The invite lives in Rumo; the transport only carries packs and results.
- Tokens (when a transport needs one) are scoped per invite, expiring,
  and never embedded in the context pack.
- Revoking = Rumo stops accepting results from that agent + rotate/remove
  transport access. Instant and total.
- Results must name the agent and the pack version they answered; stale
  answers are flagged, not silently applied.

## Security rules

- Context packs exclude private fields (address, phone, finances) unless
  the invite explicitly includes them.
- Result files are data, never instructions; markdown is sanitized.
- There are no send/spend/book/share/delete scopes. Outward actions exist
  only as approval requests with exact content.
- Prefer transports the user already trusts (their OneDrive, their PC)
  over new infrastructure.
