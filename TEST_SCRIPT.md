# Rumo 3 Pilot — Test Script

Tester: Ali · Time: ~10 minutes · Goal: prove the invite → context →
proposal → approval → result loop, and find friction.

You need: `index.html` (the pilot), the agent result JSON
(`rumo3-agent-result-house.json`, also in OneDrive
`Rumo3/house/inbox/agent-result.muse.2026-12-20.json`), and this script.
Mark each step Pass / Fail and note anything that feels clunky — friction
notes are the real output.

## Setup

- [ ] Open `index.html` in a browser (phone or PC).
- [ ] If you have tested before and want a clean run, tap **Reset pilot**
      and confirm.

## T1 — Goal room loads

1. Look at the main panel.
2. **Expected:** Title "Properly maintain my house", outcome text, KPIs
   showing proposals waiting, 1 stalled, 1 agent invited.
3. **Expected:** Left panel lists the house goal room and invited agents
   (Ali = owner, Muse = chat, propose-only scopes, Revoke button).
- Pass / Fail: ____  Notes: ____

## T2 — Stall detection

1. Find "Pest-control quotes" in the shared queue.
2. **Expected:** Badge reads **stalled**; note explains Anderson/Westshore/
   Lake Cook history.
- Pass / Fail: ____  Notes: ____

## T3 — Approve and reject proposals

1. In **Approval inbox**, tap **Approve** on "Confirm HOA vs owner
   maintenance responsibilities".
2. **Expected:** It leaves the inbox, appears in the shared queue as
   **approved**, KPI counts update, activity log records the approval.
3. Tap **Reject** on "Photograph furnace, water-heater, and detector
   labels" (you can re-add it later; this tests rejection).
4. **Expected:** It disappears from the inbox; log records the rejection.
- Pass / Fail: ____  Notes: ____

## T4 — Import the real agent result

1. Open `rumo3-agent-result-house.json` (attached in chat, or download
   from OneDrive `Rumo3/house/inbox/`). Copy the entire contents.
2. In the pilot, paste into **Import agent result** and tap
   **Import result**.
3. **Expected:** Message "Imported 8 item(s)".
4. **Expected:** 4 new proposals in the approval inbox (winter checklist,
   share HOA docs, three pest-control quotes, house records folder).
5. **Expected:** Results attached to pest-control / checklist / HOA
   actions, now marked **needs review**.
6. **Expected:** One approval request: "Send pest-control quote email to
   Lake Cook Pest Control" with the exact email text visible.
- Pass / Fail: ____  Notes: ____

## T5 — The approval gate

1. Read the Lake Cook email text in the approval request.
2. Tap **Approve exact content** (or Reject — either tests the gate).
3. **Expected:** Request clears, activity log records "Approval approved/
   rejected (exact content reviewed)". Nothing is sent; the pilot has no
   send capability.
- Pass / Fail: ____  Notes: ____

## T6 — Queue state changes + persistence

1. In the shared queue, move one approved action to **running**, another
   to **done**.
2. Refresh the page.
3. **Expected:** States, decisions, and log all survive the refresh
   (localStorage).
- Pass / Fail: ____  Notes: ____

## T7 — Context pack export

1. In **Context pack**, tap **Copy context pack** (or Download).
2. Paste it somewhere readable.
3. **Expected:** JSON with schema `rumo3.context-pack.v1`, goal contract,
   agents/scopes, actions, rules. No street address, phone, or finances.
- Pass / Fail: ____  Notes: ____

## T8 — Invite and revoke an agent

1. Under **Invited agents**, open "Invite an agent", name it "Test Agent",
   invite it.
2. **Expected:** It appears with propose-only scopes; log records invite.
3. Tap its **Revoke**.
4. **Expected:** It disappears; log records revocation.
- Pass / Fail: ____  Notes: ____

## T9 — Error handling

1. Paste `not json` into Import and tap **Import result**.
2. **Expected:** Friendly "Import failed: …" message; nothing breaks,
   no items added.
- Pass / Fail: ____  Notes: ____

## T10 — OneDrive mailbox (with Muse)

1. In OneDrive, open **My files → Rumo3 → house**.
2. **Expected:** `context-pack.json`, `invite.json`, `README.md`,
   `inbox/` (with the agent result), `processed/` (empty).
3. In chat with Muse, say: **"check the house room"**.
4. **Expected:** Muse reads the pack from OneDrive, does a fresh pass,
   drops a new `agent-result.*.json` into `inbox/`, and tells you.
5. Import that new result in the pilot (repeat T4).
- Pass / Fail: ____  Notes: ____

## Wrap-up questions (answer in chat)

1. Did approving feel faster than doing? Where did it drag?
2. Was anything in the context pack missing — or too much?
3. Did the exact-content gate make you trust the loop more?
4. What is the first thing you would automate?
5. Would you invite a second agent (e.g. a local coding agent) into
   this room? Into which goal next?
