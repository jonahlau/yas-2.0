# YAS Agent Swarm + Git Worktree Playbook

Date: March 11, 2026 (HKT)  
Scope: 4-day compressed sprint for full-stack testnet delivery

## 1. Objective
Run an orchestrator-led specialist-agent swarm in parallel, using isolated git worktrees, to ship V1 full-stack testnet deployment by **Saturday, March 14, 2026, 23:59 HKT**.

## 2. Operating Model
- `Orchestrator` owns sequencing, dependencies, merge control, and risk calls.
- `Specialist agents` own verticals and ship independently in parallel.
- `Interface contracts` (ABI/API/schema) are frozen early to reduce merge conflicts.
- `Immediate escalation` rule: if user input is needed, ping immediately; do not wait for checkpoints.
- `Acceleration` rule: if a blocker clears, pull forward next tasks immediately.

## 3. Agent Topology
1. `Orchestrator Agent`
- Tracks sprint board, dependency graph, release gates.
- Runs checkpoint updates and go/no-go decisions.

2. `Smart Contract Agent`
- Contracts, roles, events, invariants, deployment scripts.

3. `Backend Core Agent`
- Ingestion, scoring, trigger evaluation, oracle service, payout orchestration.

4. `Indexer + Replay Agent`
- Event ledger, indexer, reconciliation, rewind/replay APIs.

5. `Buyer/LP Frontend Agent`
- Cohort registration, premium deposit, capital deposit, yield view, withdrawals.

6. `Assurance Dashboard Agent`
- Severity queue, evidence confidence, reserve utilization, workflow gate, pool panel.

7. `QA/Automation Agent`
- E2E flows, synthetic scenarios, monotonic multiplier tests, regression suites.

8. `DevOps/SRE Agent`
- CI/CD, environment setup, monitoring/alerting, runbooks, rollback controls.

## 4. Git Worktree Strategy
Use one branch + one worktree per specialist to avoid file locking/conflicts.

## 4.1 Branch Naming Convention
- Prefix all branches with `codex/`
- Examples:
- `codex/orchestrator`
- `codex/contracts`
- `codex/backend-core`
- `codex/indexer-replay`
- `codex/frontend-buyer-lp`
- `codex/frontend-assurance-dashboard`
- `codex/qa-automation`
- `codex/devops`

## 4.2 Worktree Layout
Recommended sibling layout:
- `../yas-orchestrator`
- `../yas-contracts`
- `../yas-backend`
- `../yas-indexer`
- `../yas-buyer-lp`
- `../yas-dashboard`
- `../yas-qa`
- `../yas-devops`

## 4.3 Bootstrap Commands
Run from repo root:

```bash
git fetch origin

git worktree add ../yas-orchestrator -b codex/orchestrator HEAD
git worktree add ../yas-contracts -b codex/contracts HEAD
git worktree add ../yas-backend -b codex/backend-core HEAD
git worktree add ../yas-indexer -b codex/indexer-replay HEAD
git worktree add ../yas-buyer-lp -b codex/frontend-buyer-lp HEAD
git worktree add ../yas-dashboard -b codex/frontend-assurance-dashboard HEAD
git worktree add ../yas-qa -b codex/qa-automation HEAD
git worktree add ../yas-devops -b codex/devops HEAD
```

List active worktrees:

```bash
git worktree list
```

Remove a finished worktree:

```bash
git worktree remove ../yas-contracts
git branch -d codex/contracts
```

## 5. Interface Freeze (Day 1)
By end of Day 1, lock:
- Contract ABIs and core events
- Backend API payload contracts
- Canonical telemetry schema
- Event ledger/index fields

Any change after freeze requires orchestrator approval and impact callout.

## 6. Integration Workflow
1. Specialists commit into their own branch/worktree.
2. Open PR to integration branch `codex/orchestrator`.
3. Orchestrator runs compatibility checks before merge.
4. Merge windows:
- Midday merge window: before `15:00` checkpoint
- Evening merge window: before `22:30` checkpoint
5. Nightly tagged integration snapshot:
- `uat-day1`, `uat-day2`, `uat-day3`, `uat-day4`

## 7. Daily Checkpoint Cadence (HKT)
1. `11:00` Scope checkpoint
- What shipped, what is blocked, decisions needed.

2. `15:00` Integration checkpoint
- Demo merged stack; validate ABI/API/frontends are aligned.

3. `19:00` Flow checkpoint
- Execute critical end-to-end flows and publish tx hashes.

4. `22:30` Go/No-Go checkpoint
- P0/P1 status, risks, next-day cut/swap decisions.

Required artifact package at each checkpoint:
- Component commit SHAs
- Deployed contract addresses + ABI changes
- Test pass/fail summary
- Blockers with owner + ETA

## 8. Critical Path for 4-Day Compression
## Day 1 (Mar 11)
- Stand up environments
- First contract deploy
- API skeletons live
- Interface freeze

## Day 2 (Mar 12)
- Backend E2E path live (`ingest -> score -> trigger -> attest -> execute`)
- Indexer + replay baseline live

## Day 3 (Mar 13)
- Buyer/LP portal critical flows done
- Assurance dashboard critical widgets done
- Integrated QA starts

## Day 4 (Mar 14)
- Regression + incident drills
- P0/P1 burn-down
- Full-stack testnet cutover and UAT package

## 9. Definition of Done by Vertical
## Contracts
- Roles configured
- Replay protection, multiplier bounds, reserve checks passing
- Deployment manifest committed

## Backend
- Deterministic scoring and trigger decisions
- Oracle signing stable
- API docs updated

## Indexer/Replay
- Reconciliation against on-chain events passing
- Rewind/replay deterministic on fixed fixtures

## Frontends
- Wallet auth + tx lifecycle states implemented
- Data reconciles with indexed chain state

## QA
- End-to-end test flow green:
- register cohort -> deposit premium -> deposit capital -> trigger -> payout/yield update -> withdraw

## DevOps
- Monitoring alerts active
- Runbook complete (`deploy`, `rollback`, `pause`, `incident response`)

## 10. Escalation Rules
- Escalate immediately for:
- ABI or schema breaking changes
- Security-critical findings
- Any blocker > 60 minutes on critical path
- If user decision is needed, ping immediately with:
- decision needed
- impact if delayed
- recommended default
- deadline for decision

## 11. Risk Controls for Compressed Timeline
- Keep V1 strictly to must-ship scope.
- Defer non-critical UX polish and non-essential analytics.
- Reject late scope additions unless they replace equal effort.
- Use feature flags for risky/non-critical paths.

## 12. Suggested Execution Commands (Orchestrator)
Quick status across branches:

```bash
git worktree list
for d in ../yas-*; do
  echo "=== $d ==="
  git -C "$d" status -sb
done
```

Quick integration pull:

```bash
git checkout codex/orchestrator
git merge --no-ff codex/contracts codex/backend-core codex/indexer-replay \
  codex/frontend-buyer-lp codex/frontend-assurance-dashboard codex/qa-automation codex/devops
```

## 13. Success Criteria
- Full-stack testnet live by **March 14, 2026, 23:59 HKT**
- All must-ship flows complete with transaction proofs
- No open P0 issues at go-live
- Reconciliation and monitoring gates pass
