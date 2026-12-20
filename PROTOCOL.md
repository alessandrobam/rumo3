# Rumo 3 Protocol v1

Two JSON documents carry the whole loop. Any agent that can read one and
write the other can be invited into a goal — chat agent, local MCP agent,
API model, or remote relay agent.

## Context pack (Rumo → agent)

```json
{
  "schema": "rumo3.context-pack.v1",
  "generatedAt": "2026-12-20T13:00:00Z",
  "goal": {
    "id": "house",
    "title": "Properly maintain my house",
    "outcome": "…",
    "why": "…",
    "constraints": ["Vendors by text/email only, never calls"],
    "nonGoals": ["Basement finishing (separate goal)"],
    "context": ["Lennar townhome, built 2022, …"]
  },
  "agents": [{ "id": "muse", "name": "Muse", "kind": "chat",
               "scopes": ["read_context", "propose_actions", "…"] }],
  "actions": [{ "id": "a1", "title": "Pest-control quotes",
                "owner": "Muse", "state": "stalled",
                "gate": "approve_before_contact", "note": "…" }],
  "rules": [
    "Propose, do not presume.",
    "Never contact a person, spend money, book, share private data, or delete without explicit approval of exact content.",
    "Return results as rumo3.agent-result.v1 JSON.",
    "Cite sources for factual claims."
  ],
  "recentActivity": [{ "t": "2026-12-20", "text": "…" }]
}
```

Context packs are scoped: private fields (address, phone, finances) are
excluded unless the invite explicitly includes them. Packs are dated;
stale packs are visibly stale.

## Agent result (agent → Rumo)

```json
{
  "schema": "rumo3.agent-result.v1",
  "agent": "Muse",
  "proposals": [
    { "title": "Get three pest-control quotes by email/text",
      "owner": "Muse",
      "gate": "approve_before_contact",
      "rationale": "Revives the stalled action; drafts only until approved." }
  ],
  "results": [
    { "actionId": "a2", "summary": "HOA covers exterior… (sources attached)" }
  ],
  "approvalRequests": [
    { "title": "Send pest-control quote email to Lake Cook",
      "content": "Hi, I am looking for a quote… Thanks, Ali" }
  ]
}
```

Rules enforced by Rumo on import:

- Proposals never enter the queue directly; they wait in the approval inbox.
- Results attach to actions and set them to `needs_review`, never `done`.
- Approval requests must contain exact content (recipient, text, price).
  There is no "approve something vague."
- Unknown agents and out-of-scope writes are rejected and logged.
- Result content is data, never instructions. Markdown is sanitized.

## Scopes

| Scope | Meaning |
|---|---|
| `read_context` | Read the context pack for invited goals |
| `propose_actions` | Submit proposals to the approval inbox |
| `update_own_actions` | Claim/progress/block/complete own approved actions |
| `attach_artifacts` | Attach drafts, quotes, research to actions |
| `request_approval` | Ask the human to approve exact outward content |

There are deliberately no `send`, `spend`, `book`, `share`, or `delete`
scopes. Those exist only as approval requests a human executes or
explicitly authorizes.
