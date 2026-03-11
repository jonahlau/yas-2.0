# Notion Project Control Dashboard Setup

Date: March 11, 2026 (HKT)  
Project: YAS Rail 2 Parametric Assurance V1 (4-day compressed sprint)

## What this gives you
- A control dashboard aligned to:
- orchestrator + specialist agent swarm model
- git worktree workflow
- 4 daily checkpoints (`11:00`, `15:00`, `19:00`, `22:30`)
- testnet go-live target (`March 14, 2026, 23:59 HKT`)

## Files to import
- [agents.csv](/Users/jonah/Documents/Codex/Yas%202.0/notion_templates/agents.csv)
- [work_items.csv](/Users/jonah/Documents/Codex/Yas%202.0/notion_templates/work_items.csv)
- [checkpoints.csv](/Users/jonah/Documents/Codex/Yas%202.0/notion_templates/checkpoints.csv)
- [decisions.csv](/Users/jonah/Documents/Codex/Yas%202.0/notion_templates/decisions.csv)
- [deployments.csv](/Users/jonah/Documents/Codex/Yas%202.0/notion_templates/deployments.csv)
- [uat_gate.csv](/Users/jonah/Documents/Codex/Yas%202.0/notion_templates/uat_gate.csv)

## Dashboard structure
Create one Notion page: `YAS Rail 2 V1 Control Center`.

Add linked databases:
1. `Agent Fleet` (from `agents.csv`)
2. `Work Items` (from `work_items.csv`)
3. `Checkpoint Log` (from `checkpoints.csv`)
4. `Decision Log` (from `decisions.csv`)
5. `Deployments` (from `deployments.csv`)
6. `UAT Gate` (from `uat_gate.csv`)

## Property type mapping
## Agent Fleet
- `Agent`: Title
- `Owner`: Text
- `Branch`: Text
- `Worktree`: Text
- `Area`: Multi-select
- `Status`: Select (`Ready`, `In Progress`, `Blocked`, `Done`)
- `Dependency`: Text
- `Notes`: Text

## Work Items
- `ID`: Text
- `Title`: Title
- `Type`: Select
- `Priority`: Select
- `Status`: Select
- `Agent`: Text (or Relation -> Agent Fleet)
- `Day`: Select
- `Due`: Date
- `DependsOn`: Text
- `Acceptance`: Text
- `Evidence`: URL/Text

## Checkpoint Log
- `Checkpoint`: Title
- `DateTime`: Date (include time)
- `Type`: Select (`Scope`, `Integration`, `Flow`, `Go/No-Go`, `Escalation`)
- `Status`: Select
- `Summary`: Text
- `DecisionsNeeded`: Text
- `Blockers`: Text
- `Owner`: Text

## Decision Log
- `DecisionID`: Title
- `Topic`: Text
- `Decision`: Text
- `Date`: Date
- `Owner`: Text
- `Impact`: Select (`Low`, `Medium`, `High`)
- `Reversible`: Select (`Yes`, `No`)
- `Status`: Select (`Accepted`, `Superseded`)

## Deployments
- `Env`: Title
- `Component`: Text
- `Version`: Text
- `DateTime`: Date
- `Status`: Select
- `Notes`: Text
- `TxOrBuildRef`: URL/Text

## UAT Gate
- `GateItem`: Title
- `Owner`: Text
- `Status`: Select (`Not Started`, `In Progress`, `Pass`, `Fail`)
- `Evidence`: URL/Text
- `Notes`: Text

## Recommended dashboard views
1. `Mission Control`
- Work Items filtered `Status != Done`, grouped by `Agent`

2. `Today Checkpoints`
- Checkpoint Log filtered by today date, sorted ascending time

3. `Blocked Now`
- Agent Fleet and Work Items filtered `Status = Blocked`

4. `Go-Live Readiness`
- UAT Gate grouped by `Status`

5. `Deploy Timeline`
- Deployments sorted by `DateTime desc`

## Suggested formulas
If you add formula properties:

`Work Items -> Health`
```text
if(prop("Status") == "Done", "Done",
if(now() > prop("Due"), "Late", "On Track"))
```

`Checkpoint Log -> Needs Escalation`
```text
if(prop("Status") == "Blocked" or prop("DecisionsNeeded") != "", "Yes", "No")
```

## Workflow rules
- Do not wait for checkpoints if a decision is needed: create a `Checkpoint Log` item with `Type=Escalation` and assign owner immediately.
- Every merged PR updates:
- `Work Items` status
- `Deployments` if released
- `Checkpoint Log` summary
- At `22:30` daily go/no-go, update UAT Gate statuses.

## Fast setup steps (10-15 min)
1. Create `YAS Rail 2 V1 Control Center` page in Notion.
2. Import each CSV as a full-page database.
3. Convert to linked databases inside the control page.
4. Apply property types per mapping above.
5. Create recommended views.
6. Pin `Mission Control`, `Today Checkpoints`, and `Go-Live Readiness` at top.

## Optional automation
If you want true auto-sync (from git/CI into Notion), share:
- Notion integration token
- Parent page/database IDs

Then I can provide a small sync script to push:
- latest commit SHAs
- deploy records
- checkpoint artifacts
