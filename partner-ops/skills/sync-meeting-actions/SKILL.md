---
name: sync-meeting-actions
description: >
  Recaps a partner or squad meeting from Fireflies, cross-references action items
  against the squad's ClickUp Open Items board, and proposes task updates and new
  tasks for approval before writing to ClickUp. Two modes: (a) auto-triggered for
  recurring squad meetings via N8N webhook, (b) manual invocation when the user
  pastes a Fireflies link or names a meeting.
  Trigger phrases: "process meeting", "process the [partner] meeting",
  "recap and update the board", "sync meeting actions to ClickUp",
  "turn this Fireflies call into tasks", "update the squad board from this call",
  "recap this meeting and route the action items".
---

# Sync Meeting Actions

This skill turns a meeting recording into a set of approved updates on the squad's
ClickUp Open Items board. Expect: a recap of decisions + action items, a
side-by-side review against existing tasks, a proposed set of updates and new
tasks (each with owner, lane, description, and a due date if surfaced in the
call), then a single approval gate before anything is written to ClickUp.

You'll need: a Fireflies meeting (link or recent call) and ClickUp + Fireflies
connectors authorized.

---

## Workflow

### Step 1 — Identify the meeting

If invoked via webhook (auto mode for recurring squad meetings), the Fireflies
transcript ID is passed as input — proceed.

Otherwise, ask: "Which meeting? Paste a Fireflies link or describe it (e.g. 'last
Lineage internal kickoff')." Use Fireflies search to resolve. If multiple
candidates, list top 3 and ask the user to pick.

### Step 2 — Pull transcript + identify partner

Fetch the meeting summary and action items from Fireflies. Infer the partner from
the meeting title, attendees, and content. If ambiguous or missing, ask the user
which squad/partner this maps to.

### Step 3 — Pull partner context (L4)

Invoke `research-synthesis:get-content` for the identified partner to load: most
recent commercial overview, data wiki, and any prior meeting recaps in the
partner folder. If the partner folder is empty or missing, note this in the
recap and continue — context is helpful but not blocking.

### Step 4 — Locate the squad's Open Items board

Look up the partner's "Open Items [Partner]" ClickUp list. Resolution order:
1. Partner System Map "Open Items list ID" field (preferred)
2. ClickUp search by list name "Open Items [Partner]"
3. Ask the user to paste the list URL

### Step 5 — Generate the recap

Produce a structured recap covering:
- **Business context refresh** — 1 paragraph from the partner folder, if available
- **Executive summary** — 3-5 sentences capturing what the meeting was about,
  who joined, what got resolved, and where things stand now
- **Key decisions made** — bullet list, each with the decision and any
  constraints attached
- **Action items by owner** — from Fireflies + any inferred from transcript
- **Open questions / unblocks needed**

### Step 6 — Cross-reference action items against existing tasks

For each action item, fetch existing tasks on the Open Items list and classify:
- ✅ **Already covered** — reference the existing task ID
- 🔄 **Needs update** — name the task, propose the specific edit (assignee,
  lane, description, due date)
- ➕ **New task needed**

### Step 7 — Build proposed task changes

For every new task, populate:
- **Name** — short, action-oriented
- **Owner** — resolved ClickUp user ID for the action's named owner
- **Lane** — chosen from the list's "Lane" custom field options (Performance GG,
  Tracking, Strategy, Creative, PERFORMANCE, Project Management, etc.) based
  on the action's domain
- **Description** — markdown, including:
  - Context section quoting the relevant meeting moment
  - Reference benchmarks/numbers from the call if relevant
  - A link to the Fireflies recording
- **Due date** — set if the call surfaced a date; otherwise leave empty
- **Partner field** — set to the partner's label
- **Parent** — set if the item is a sub-task of another proposed/existing task

For updates, propose only the specific delta (assignees to add, description note
to append, lane change). Never overwrite existing descriptions — append.

### Step 8 — Approval gate

Present the recap + proposed changes to the user who invoked the skill. Format as:
- Recap (business context, executive summary, decisions, action items)
- Proposed updates (existing tasks)
- Proposed new tasks (with owner, lane, due date, short description)
- Items skipped (small/organic — fyi only)

Ask: "Approve, edit, or cancel?" Iterate on edits until approved.

### Step 9 — Execute on ClickUp

Once approved:
- Update existing tasks (assignees, append-only description notes)
- Create new tasks with all fields populated
- Set custom fields: Lane (dropdown) and Partner (labels)
- Create sub-tasks with the parent set
- Use comments only as a fallback if description appending fails

### Step 10 — Return summary + structured recap artifact

Output two things:
1. **Action summary** — meeting title + date, number of tasks updated, number of
   new tasks created, links to each task, and links to the Fireflies recording
   and the Open Items board.
2. **Structured recap artifact** — the full recap from Step 5 in clean markdown,
   ready to be consumed by the companion skill `share-meeting-recap` (which
   handles distribution to Slack, email, ClickUp comments, etc.). The recap is
   stored as the skill's terminal output so chaining is deterministic.

---

## Connectors used

- **Fireflies** — transcript and summary fetch
- **ClickUp** — list lookup, task fetch/create/update, custom fields, comments
- **`research-synthesis:get-content`** (chained) — for L4 partner context

## Modes

- **Manual** — user invokes via natural language with optional Fireflies link.
  Always available.
- **Auto** — N8N webhook from Fireflies on meeting end for recurring squad
  meetings (squad internal + squad external/partner). ⚠️ Pending: webhook +
  squad meeting allowlist not yet built. Tracked in Brain AI Submissions.

## Squad board mapping

The skill resolves "partner → Open Items list" from the partner's System Map.
⚠️ Pending: standardize "Open Items list ID" field across all partner System
Maps so the lookup is deterministic. Tracked in Brain AI Submissions. Until
then, the skill falls back to ClickUp list search by name.

## Companion skill

`share-meeting-recap` (planned) — takes the structured recap artifact from
Step 10 and posts it to a chosen destination (squad Slack channel, email, or
ClickUp doc). Can be chained with this skill via an L6 orchestrated workflow
so one trigger handles recap + sync + share.

## Owner

Anat Halbrecht (PM, People Ops & Partner Onboarding ownership area).
