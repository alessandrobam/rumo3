# Rumo — The System Builder for Individuals

Motto: **Empower the individual.**
Promise: **Build your system. Scale yourself.**

## Thesis

Agents make execution cheap. The bottleneck becomes human judgment:
how fast and how wisely a person decides, and how smartly they
automate those decisions. A system is a decision made once and encoded
so it never has to be made again.

Rumo is not primarily an orchestration platform, an agent inbox, or an
approval queue. Those are surfaces. The product is a **composable
system builder** that learns how a person works, suggests what their
system should look like, proposes which decisions can be safely
automated and where the boundaries belong, and gradually lowers more
work to agents — so only exceptions reach the human.

The growth loop: delegate work to agents → free up time → take on more
work → incorporate that work into the system → lower it to agents →
repeat. An individual organically scales toward the output of a small
team (10–15 people) without hiring one.

## Core loop

1. **Work** — user and agents do real work in goal rooms; every
   proposal, approval, rejection, edit, and outcome is recorded.
2. **Observe** — Rumo mines the decision ledger for patterns: repeated
   approvals, recurring edits, consistent thresholds, recurring tasks,
   stalls, exception types.
3. **Suggest** — Rumo proposes system improvements as cards: "You
   approved 9 of 10 vendor-quote requests unchanged. Automate requests
   under $500 with text/email-only rule?" Suggestions include evidence,
   expected time saved, risk, and blast radius.
4. **Bound** — user sets boundaries: budget caps, exact-content gates,
   allowed contacts/channels, expiry, undo window. Boundaries are
   first-class objects, not settings buried in menus.
5. **Automate gradually** — promotion up the autonomy ladder only with
   evidence and consent; demotion is instant.
6. **Exceptions only** — the inbox becomes an exception report. The
   user's job shifts from operator to manager/designer of the system.

## Autonomy ladder

- **L0 Manual** — user does it; Rumo records.
- **L1 Draft** — agent prepares; user edits/sends.
- **L2 Approve** — agent prepares exact action; user swipes yes/no.
- **L3 Auto + notify** — agent acts inside boundaries; user gets a
  receipt and an undo window.
- **L4 Auto + report** — agent acts silently; weekly digest, audit log.
- **Never** — irreversible/high-stakes classes (signing, large spend,
  sharing sensitive data) stay gated regardless of track record.

Promotion requires: enough samples, high approval rate, low edit rate,
bounded cost/risk, reversibility. Every rule has an owner, evidence,
expiry/review date, and one-tap revoke. Rules decay: if outcomes worsen
or context changes, Rumo suggests demotion.

## Composable primitives

Systems are assembled from blocks, like an org chart made of Lego:

- **Goal** — outcome, constraints, non-goals, done criteria.
- **Role** — an agent (or human) with a job description and scopes.
- **Playbook** — steps, templates, checklists, quality bar.
- **Trigger** — schedule, event, message, stall, threshold.
- **Boundary** — budget, channel, contact, content, time limits.
- **Decision** — a recorded choice with context and outcome.
- **Exception** — anything the system was not designed to decide.
- **Rule** — a promoted pattern: when X, do Y, within Z, until review.
- **Outcome** — did it work? cost, time, quality, regret/override.

Blocks compose across goals: the same "get three quotes by email/text,
never calls" playbook serves house, car, and business. Users can start
from templates (household ops, job search, solo business back office,
content pipeline) and reshape them; later, share/sell systems.

## What pattern learning looks like

- Repeated unchanged approvals → suggest L3 automation with boundaries.
- Repeated edits of the same kind → suggest a template/playbook update
  ("you always add 'text or email only' — make it a standing rule?").
- Consistent rejection reasons → suggest a threshold ("quotes over
  $400 always rejected; auto-decline with polite template?").
- Recurring manual tasks → suggest a trigger + role assignment.
- Frequent stalls → suggest a follow-up cadence and escalation rule.
- Exception clusters → suggest a new playbook branch or a new role.
- Backtesting: before a rule goes live, replay it against past
  decisions and show where it would have acted differently.

## Why this beats chat and orchestration

- Chat helps with today's task; Rumo compounds judgment into a system.
- Orchestration is plumbing; the decision ledger + system graph is the
  asset. It is personal, portable, and gets more valuable over time —
  switching costs come from accumulated trust, not lock-in tricks.
- Governance becomes invisible: boundaries and audit are how the system
  works, not the pitch. The pitch is time back and capacity gained.

## Risks (adversarial)

- **Cold start:** pattern learning needs history; templates and
  agent-proposed starter systems must deliver value in week one.
- **False patterns / autonomy creep:** small samples, changed context,
  agents optimizing for approval. Mitigate with evidence thresholds,
  backtests, shadow mode, expiry, instant demotion.
- **Privacy:** learning from work means seeing work. Local-first/plain
  files, scoped context, user-owned ledger are features, not footnotes.
- **Complexity:** "build your system" can sound like homework. The
  system must mostly build itself; user approves suggestions by swipe.
- **Platform absorption:** agent platforms will add memory/rules. The
  defense is neutrality across agents plus the personal system graph.
- **Safety:** one bad automated action can kill trust. Reversibility,
  caps, receipts, undo, and Never-classes are non-negotiable.

## MVP slice (house pilot)

1. Decision ledger view: every proposal/approval/edit/outcome.
2. Suggestion cards generated from the ledger (start rule-based, then
   agent-assisted): pattern, evidence, proposed boundary, expected
   saving, risk.
3. Rule promotion/demotion with expiry and audit.
4. Exception inbox (swipe: do / don't / do better / later).
5. System map: visual graph of goals, roles, playbooks, rules — the
   user sees their "company of one" growing.

Metrics: decisions automated safely per week; minutes of user attention
per outcome; exception rate; override/regret rate; time from task to
done; number of active rules and their survival rate. North star:
**outcomes per hour of user attention**, rising over time without
regret rising with it.

## Positioning lines

- "Build your system. Scale yourself."
- "Delegate like a manager. Decide by exception."
- "Your judgment, compounded."
- "A company of one, with a workforce that never sleeps."
