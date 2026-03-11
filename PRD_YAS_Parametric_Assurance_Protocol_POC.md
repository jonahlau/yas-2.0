# Product Requirements Document (PRD)
## YAS Parametric Assurance Protocol (POC)

Version: 0.1  
Date: March 10, 2026  
Owner: YAS Product + Protocol Team  
Status: Draft for build specification

## 1. Executive Summary
YAS will build a Proof of Concept (POC) for a **parametric assurance protocol** that extends its current insurer-backed model (Rail 1) with a telemetry-triggered, smart-contract-powered assurance layer (Rail 2).  

The POC demonstrates that fleet telemetry can trigger deterministic reserve and payout workflows with full auditability, while preserving legal separation from regulated insurance products.
For this POC, Rail 2 is pre-funded by fleet-operator token deposits treated as assurance premium at cohort level.
Risk scoring is applied at machine and cohort levels, where higher risk monotonically reduces payout via a transparent multiplier.

## 2. Background and Context
YAS positioning:
- Protection infrastructure for machine fleets (robotics, EV, AV).
- Two-rail model:
1. Rail 1: Traditional insurer-backed coverage (regulated insurance).
2. Rail 2: Pool-backed assurance with telemetry/risk-score/trigger logic.

This PRD defines the next-stage POC for Rail 2 as a protocol that can:
- Ingest telemetry events.
- Evaluate pre-defined parametric triggers.
- Execute reserve and payout logic through smart contracts.
- Produce evidence packs for counterparties (fleet operators, underwriters, investors, partners).

Rail 2 economic model for this POC:
- Fleet operators deposit accepted tokens into their assigned cohort pool as assurance premium.
- Capital providers (underwriters/LPs) supply risk capital into cohort pools and earn premium plus underwriting yield.
- Day 1 capital provider is YAS itself; external LP participation is post-POC.
- Parametric payouts are debited from that cohort pool when qualified triggers are attested.
- Cohort-level funding adequacy gates activation and continued payout eligibility.
- Payout amount is adjusted by a monotonic risk multiplier derived from machine and cohort risk scores.

## 3. Problem Statement
Fleet operators in robotics, EV, and AV segments face operational losses (downtime, incidents, response delays) that are hard to settle quickly with traditional claims flows alone.  

YAS needs a scalable mechanism to:
- Convert telemetry into objective trigger decisions.
- Deliver faster, transparent payouts for predefined conditions.
- Create machine-verifiable evidence for all participants.

## 4. Goals and Non-Goals
### 4.1 Goals (POC)
- Validate end-to-end parametric flow from telemetry event to on-chain payout decision.
- Prove viability of hybrid model: off-chain risk analytics + on-chain execution/audit trail.
- Demonstrate legal boundary between assurance protocol and regulated insurance issuance.
- Run at least 2 pilot trigger types across 1-2 fleet cohorts.
- Provide dashboards and logs for operational and partner review.
- Validate monotonic risk-based payout adjustment (higher risk score => equal or lower payout multiplier).

### 4.2 Non-Goals (POC)
- Full production-grade multi-chain deployment.
- Open public/permissionless pool participation.
- Replacement of Rail 1 insurance products.
- Full regional legal rollout in Hong Kong, Malaysia, Vietnam at POC stage.

## 5. Target Users and Counterparties
- Fleet Operators: enroll fleets, view score/trigger state, receive payouts.
- Coverage Buyers (end users): farmers, travelers, merchants, and DeFi users who want fast, transparent protection against specific events and can verify terms on-chain.
- YAS Operations/Risk Team: configure trigger templates, monitor incidents, manage exceptions.
- Carriers/Underwriters (Rail 1 adjacency): consume evidence packs for underwriting/claims support.
- Distribution Partners: access policy/assurance status APIs.
- Capital Providers (underwriters/LPs): DAO treasuries, funds, and yield-seeking users who supply risk capital to pools and earn premium plus underwriting yield. Day 1 provider is YAS itself.
- Data and Settlement Actors: fleet operators push data, data providers publish trigger outcomes, and protocol smart contracts escrow funds, price risk, and execute automatic payouts.

## 6. Product Principles
- Deterministic: Trigger conditions must be explicit and machine-evaluable.
- Auditable: Every decision point must emit immutable records/events.
- Legally Segregated: Assurance output must not be represented as regulated insurance.
- Operationally Practical: Human override only where predefined governance allows it.
- Data-Minimizing: Store sensitive telemetry off-chain; anchor proofs/hashes on-chain.

## 7. Scope of POC
### 7.1 Included
- Permissioned EVM smart contracts (testnet for POC).
- Off-chain telemetry ingestion + normalization service.
- Trigger evaluation engine with signed oracle attestations.
- Reserve pool contract with parametric payout execution.
- Evidence pack generator (JSON/PDF artifacts + on-chain hash anchoring).
- Operator and admin dashboard (basic).
- Coverage buyer and capital provider frontend portal (web) for cohort registration, deposits, yield visibility, and withdrawals.

### 7.2 Excluded
- Fully automated fiat settlement rails.
- Consumer-facing mobile apps.
- Decentralized governance tokenomics.
- Cross-jurisdiction production licensing workflows.

## 8. End-to-End User Journey (POC)
1. Coverage buyer registers a cohort via frontend and selects terms (trigger catalog, payout schedule, caps, accepted token, funding threshold, risk model parameters).
2. Coverage buyer deposits premium to cohort pool via frontend; policy moves to active state when minimum funding threshold is met.
3. Capital provider deposits risk capital to the cohort pool via frontend and receives position accounting for yield.
4. Telemetry stream ingested and mapped to canonical schema.
5. Ingested and derived events are visible in real time in the observability event stream with filterable dimensions.
6. Risk scoring service computes machine and cohort risk snapshots; event processing binds to deterministic score snapshot timestamp.
7. Trigger engine evaluates events in near-real time.
8. Qualified trigger computes base payout, applies risk multiplier, and produces oracle attestation (signed payload).
9. Smart contract verifies attestation, policy state, cohort reserve sufficiency, and payout bounds.
10. Contract either:
- auto-approves payout (within threshold), or
- routes to manual review queue (if anomaly/risk rule hit).
11. Payout recorded on-chain; settlement status updated in dashboard and buyer portal.
12. Current yield is updated and visible for capital providers in frontend.
13. Coverage buyers and capital providers can withdraw claimable balances (payout proceeds or emitted yield) via frontend.
14. Ops/admin can rewind timeline to any prior timestamp and replay filtered event windows for investigation.
15. Evidence pack generated and shared with relevant counterparties.

## 9. Functional Requirements
### FR-1 Policy and Cohort Setup
- Create assurance cohorts linked to fleet/operator IDs.
- Configure trigger template, payout function, coverage cap, cooldown, duration, accepted token, and minimum funding threshold.
- Version policy terms; immutable historical versions.
- Configure risk model parameters per cohort:
- score range and scale (POC default `0-100`, higher = riskier)
- machine/cohort blend weights by trigger type
- payout multiplier bounds (`multiplier_min`, `multiplier_max`)
- monotonic payout function parameters (`slope`, optional breakpoints)
- Bind premium funding rules per cohort:
- deposit asset allowlist
- activation threshold
- top-up thresholds
- surplus withdrawal rules
- Cohort registration can be initiated via frontend by authorized coverage buyers with policy-template constraints.

Acceptance:
- Admin can create/update templates.
- Existing enrolled cohorts keep prior terms unless migrated explicitly.
- Cohort cannot move to active state until minimum token premium threshold is funded.
- Every policy version stores immutable risk model version and payout multiplier parameters.
- Unauthorized frontend users cannot register or modify cohorts.

### FR-2 Telemetry Ingestion and Canonicalization
- Accept telemetry via API/webhook (vehicle/robot status, incident events, geotime data).
- Normalize to canonical event format.
- Reject malformed or unverifiable events.

Acceptance:
- 99% valid event parse success in test dataset.
- Invalid events logged with reason code.

### FR-3 Trigger Evaluation Engine
- Support at least 2 trigger types in POC:
1. Service Downtime Trigger (device unavailable beyond threshold).
2. Incident Severity Trigger (sensor/event severity above threshold).
- Apply anti-gaming checks before trigger qualification:
- Event deduplication using deterministic `event_id` + content hash.
- Sequence and timestamp monotonicity checks per device/source, with bounded clock-skew tolerance.
- Cooldown enforcement by `fleet_unit_id + trigger_type` to prevent repeat-claim bursts from same condition.
- Minimum corroboration rules for sensitive triggers (for example, primary telemetry + secondary signal).
- Geo/kinematic plausibility checks (impossible jumps, speed spikes, stale location drift).
- Backfill and late-arrival limits; historical resubmissions outside policy window require manual review.
- Rate-limit and burst anomaly controls by source and operator.
- Source reputation and key health scoring (frequent signature failures lower trust and force review).
- Canonical anti-fragmentation rules so one incident cannot be split into multiple payable events.

Payload integrity verification requirements:
- Each telemetry payload MUST include source identity metadata (device key ID or gateway credential).
- Gateway verifies transport auth (mTLS/API credential) and message signature/HMAC before acceptance.
- Accepted payload is normalized into canonical schema and deterministically serialized.
- System computes `payload_hash` and appends to tamper-evident ingestion log (hash-chain or Merkle batch root).
- Trigger engine evaluates only canonicalized, integrity-verified events.
- Trigger decision includes `telemetry_root_hash` commitment to exact evaluated dataset.
- Oracle attestation signs the `telemetry_root_hash`; on-chain contract verifies signature/nonce/domain.
- Evidence pack must allow offline recomputation of the same root hash from stored canonical records.
- Trigger evaluation must bind to deterministic risk score snapshots (machine + cohort) at event evaluation time.

Acceptance:
- Replay tests produce deterministic decisions.
- Trigger decisions include explanation metadata.
- Duplicate and replayed telemetry events cannot increase payout count in simulation.
- Payload with invalid signature, broken hash-chain membership, or failed canonical validation is rejected or forced to manual review.
- End-to-end integrity test: recomputed telemetry root hash equals attested hash for 100% sampled payout cases.
- Replay with same telemetry, rule version, and score snapshot must reproduce the same payout multiplier.

### FR-4 Oracle Attestation
- Trigger decisions converted to signed attestations by authorized oracle keys.
- Smart contracts verify signer allowlist and payload nonce.
- Attestation MUST represent deterministic computation output, not a subjective claim.
- Signing standard: EIP-712 typed structured data.
- Attested payload MUST include:
- policy/cohort identity
- trigger type + rule version hash
- risk model version hash
- machine risk score + cohort risk score + blended score
- payout multiplier used by computation
- score snapshot timestamp
- evaluation time window
- trigger result (`met` or `not met`)
- base payout amount
- computed final payout amount (or zero when not met)
- telemetry dataset root hash
- evidence pack hash
- integrity/review flags
- nonce + expiry metadata

Acceptance:
- Invalid signer, stale nonce, or tampered payload always rejected on-chain.
- Attestation with expired timestamp, wrong chain domain, or wrong contract domain always rejected.
- Replayed nonce cannot execute twice for same signer domain.
- Attestation with multiplier outside configured bounds is rejected.

### FR-5 Reserve and Payout Contract Logic
- `Per cohort` means reserve and exposure are isolated by a unique `cohort_id` (risk/accounting bucket), not pooled globally by default.
- A cohort represents a bounded fleet segment sharing the same commercial terms and risk logic (for example: operator, asset class, region, trigger template/version, policy term).
- Primary reserve funding source for this POC is fleet-operator token premium deposited into that cohort.
- Cohort reserve can be augmented by capital-provider underwriting deposits (Day 1 provider is YAS).
- Payouts for a cohort are paid from that cohort's funded premium reserve (plus explicit top-ups if configured), not from other cohorts.
- Maintain cohort-level reserve sub-ledger fields:
- `opening_balance`
- `funded_amount`
- `locked_amount` (approved but not settled)
- `paid_amount`
- `released_amount`
- `available_balance`
- Enforce cohort-level exposure controls:
- `max_payout_per_event`
- `max_payout_per_period`
- `max_open_exposure`
- `min_reserve_floor`
- Cross-cohort fund usage is disallowed in normal flow; any explicit rebalance requires privileged role + dual approval and emits `ReserveRebalanced`.
- Calculate payout in deterministic order with risk adjustment:
1. `base_payout` from trigger function (fixed amount or bounded formula)
2. compute blended risk score from attested machine/cohort scores using configured weights
3. apply monotonic payout multiplier `M(risk)` where higher risk can only decrease or keep payout constant
4. apply event cap
5. apply remaining period capacity
6. apply available reserve after floor constraints
- POC reference monotonic function:
- `risk_score` in range `0..100` (higher = riskier)
- `multiplier = clamp(1.15 - 0.006 * risk_score, 0.60, 1.15)`
- Monotonicity requirement: for any `r1 < r2`, `M(r1) >= M(r2)` MUST hold.
- `final_payout = base_payout * multiplier` (before caps in steps 4-6).
- Payout lifecycle must be stateful and idempotent per `attestation_id`: `Requested -> Approved -> Executed` (or `Rejected` / `Expired`).
- Concurrency protection: multiple payouts against same cohort in close time windows must not overdraw reserve (atomic check-and-lock semantics).
- If reserve is insufficient, system must not auto-pay beyond allowed balance; route to manual review or decline per configured rule.
- Permit premium top-up deposits during active term; each top-up must be event-emitted and reflected in `funded_amount`.
- Surplus withdrawal is only allowed by configured rules and must not violate `min_reserve_floor` or pending liability constraints.

Acceptance:
- Payout cannot exceed configured limits under any tested path.
- Reserve balance updates are event-emitted and indexable.
- No payout in cohort A can reduce reserve in cohort B unless an authorized rebalance transaction occurred.
- Replay or duplicate attestation cannot create additional payout records for same `attestation_id`.
- Parallel trigger simulations cannot produce negative `available_balance` for any cohort.
- Sum of settled payouts in policy period never exceeds `max_payout_per_period` for that cohort.
- Policy activation and payout attempts fail when cohort funding is below required threshold.
- Monotonic payout validation tests pass: increasing risk score never increases `final_payout` for same base payout and policy terms.

### FR-6 Risk Scoring (Machine + Cohort)
- Produce `machine_risk_score` and `cohort_risk_score` for all active insured entities.
- Score scale for POC: integer `0..100`, where higher score means higher risk.
- Minimum scoring inputs:
- incident frequency/severity
- downtime ratio and recovery latency
- telemetry integrity quality
- operating envelope violations
- historical payout frequency
- Blend machine and cohort scores into a trigger-specific blended score using policy-configured weights.
- For each payout decision, attach immutable score snapshot metadata:
- score values
- scoring timestamp
- score model version hash
- top contributing factors (for explainability)
- Score refresh targets:
- machine score: hourly
- cohort score: daily
- If score cannot be computed due to missing/low-quality telemetry, apply conservative fallback (higher risk score) or route to manual review per policy.

Acceptance:
- Score output exists for >= 99% of active machines/cohorts in test runs.
- Same inputs produce same score output under same model version.
- Every payout decision contains score snapshot fields and score model version.

### FR-7 Manual Review and Exception Handling
- Define review thresholds for ambiguous events/risk anomalies.
- Manual decision requires dual authorization (2-of-N role model).
- Full reason logging for overrides.

Acceptance:
- Every override includes approver IDs, timestamp, and reason.

### FR-8 Evidence Pack Workflow
- Generate evidence bundle for each trigger event:
- input telemetry summary
- trigger evaluation trace
- oracle attestation payload
- on-chain transaction references
- Store document artifact off-chain; anchor content hash on-chain.

Acceptance:
- Evidence pack hash matches stored artifact deterministically.

### FR-9 Dashboard and Reporting
- Operator view: active coverage, trigger history, payout status, risk score trends, and payout multiplier preview.
- Admin view: reserve utilization, pending reviews, cohort performance.
- Assurance Ops dashboard must include the following widgets:
- Fleet Health Header: fleet name, total units, active units, offline units, telemetry FPS/ingest rate, and localized timestamp/time zone.
- Event Queue & Severity: list of active cases with severity (`CRITICAL/HIGH/MEDIUM/LOW`), current status (`PENDING/IN_REVIEW/RESOLVED`), affected unit, and short incident label.
- Evidence Review & Confidence: per-case evidence panel with confidence score, model/AI assessment summary, manual review required flag, and current gate status.
- Reserve Utilization Gauge: current program reserve, utilization percentage, and reserve-to-capacity ratio.
- Payout Workflow & Review Gate: stage tracker (`TRIGGER -> REVIEW -> APPROVAL -> PROCESSING -> PAYOUT`) with current stage and blocker reason.
- Capital & Pool Panel: total pool, program reserve, available liquidity, and active event earmarks.
- Export CSV/JSON for audit.

Acceptance:
- Data shown in UI reconciles with indexed on-chain events.
- Dashboard supports filtering by cohort, machine/unit, severity, review status, and time range.
- Monetary values display in configured base currency (POC default HKD) with consistent formatting.
- Each widget links to underlying event/case detail with lineage and transaction references.

### FR-10 Real-Time Event Stream + Time Machine
- Provide an append-only event timeline for all ingested and system-derived events (telemetry accepted/rejected, trigger decisions, attestations, payouts, reviews).
- Timeline must update in near real time and support cursor-based pagination.
- Required filters:
- `cohort_id`
- `fleet_id`
- `machine_id` / `fleet_unit_id`
- `event_type`
- `trigger_type`
- `policy_id`
- `source_id`
- `status`
- time range (`from_ts`, `to_ts`)
- Support rewind to an arbitrary timestamp and replay forward on filtered scope without mutating production state.
- Replay mode must expose deterministic comparison between original outcomes and replay outcomes.
- UI must show event lineage links (`event_id -> score_snapshot_id -> trigger_decision_id -> attestation_id -> payout_id/tx_hash`).
- Support export of filtered timeline with integrity metadata (`first_sequence`, `last_sequence`, `root_hash`).

Acceptance:
- P95 time from ingestion acceptance to visibility in event stream <= 5 seconds in POC environment.
- Rewind query returns complete ordered sequence for requested scope and time range.
- Replay of same window with same rule version and score model version yields identical trigger decisions and payout multipliers in 100% of test scenarios.
- Any sequence gap or integrity mismatch is flagged in UI and alerting pipeline.

### FR-11 Coverage Buyer and Capital Provider Frontend
- Provide wallet-authenticated web frontend for two user types:
- coverage buyers
- capital providers
- Coverage buyer capabilities:
- register cohort (within allowed policy templates)
- deposit premium to selected cohort
- view active coverage, trigger history, payout status, and claimable payout balance
- withdraw claimable payout balance to connected wallet
- Capital provider capabilities:
- deposit risk capital into selected cohort pool
- view principal, share/position balance, and current yield (realized + accrued)
- view cohort performance (premium inflow, payout outflow, net underwriting result)
- withdraw eligible yield emissions and permitted principal based on withdrawal rules
- Frontend must show transaction state lifecycle (`pending`, `confirmed`, `failed`) and link to chain explorer.
- Yield display must clearly distinguish:
- realized yield
- accrued but unclaimed yield
- effective current yield rate (annualized approximation for UI)

Acceptance:
- Buyer can complete cohort registration and premium deposit end-to-end from frontend in POC environment.
- Capital provider can complete capital deposit and see updated position/yield within indexing SLA.
- Withdraw action only enables when claimable balance > 0 and policy/lock constraints are satisfied.
- Frontend balances reconcile with indexed on-chain events and contract state.

## 10. Non-Functional Requirements
### NFR-1 Reliability
- POC target uptime: 99.0% for ingestion + trigger services.
- Event processing retry with idempotency keys.

### NFR-2 Performance
- P95 trigger evaluation latency < 60 seconds from event receipt (POC target).
- P95 dashboard query latency < 2 seconds for last 30 days.
- P95 event stream query latency < 2 seconds for filtered 24-hour windows.
- P95 risk score refresh latency: machine <= 10 minutes after refresh boundary; cohort <= 30 minutes after refresh boundary.
- P95 dashboard widget refresh latency <= 5 seconds for queue/status/reserve/workflow panels.

### NFR-3 Security
- Role-based access control across admin/oracle/operator roles.
- HSM or managed KMS for oracle signing keys.
- Smart contract security review + basic fuzz testing before pilot.

### NFR-4 Auditability
- Immutable event logs and contract events for key state changes.
- Correlation IDs from telemetry ingest through payout transaction.
- Monotonic sequence IDs per stream partition with gap detection and tamper-evident root commitments.
- Every payout must be traceable to `score_model_version`, score snapshot timestamp, and multiplier used.
- Every review-gated case must preserve reviewer actions, decision rationale, and stage transition timestamps.

### NFR-5 Privacy
- No raw personally identifiable data stored on-chain.
- Field-level redaction in evidence packs where required.

### NFR-6 Model Governance and Fairness
- Risk model versions must be immutable once activated for a policy term.
- Monotonic payout function validation tests must pass before model activation.
- Score feature contributions must be explainable for audit and dispute handling.
- Model parameter changes require change log, approver identity, and effective timestamp.

## 11. Protocol and System Architecture (POC)
### Components
- Telemetry Gateway (off-chain): API ingestion, schema validation.
- Risk Scoring Service (off-chain): machine/cohort scoring, feature aggregation, model versioning.
- Risk/Trigger Engine (off-chain): trigger rules, base payout computation, risk multiplier application, trigger decision.
- Oracle Service (off-chain): signs approved trigger payloads.
- Event Stream Store (off-chain): append-only event ledger for ingestion, decision, and settlement events.
- Replay Service (off-chain): time-based rewind and deterministic replay against historical event slices.
- Yield Accounting Service (off-chain/indexed): computes realized/accrued yield and claimable balances for capital positions.
- Smart Contracts (on-chain):
1. `CohortRegistry`
2. `AssurancePolicyManager`
3. `ReserveVault`
4. `PayoutExecutor`
5. `EvidenceHashRegistry`
- Indexer + Data API: consolidates on-chain/off-chain events for UI and reporting.
- Web Console: operator/admin user interface.
- Buyer/LP Portal: coverage buyer and capital provider frontend for registration, deposits, yield, and withdrawals.

### Design Decision
- Use off-chain compute for telemetry-heavy evaluation and on-chain finality for financial state transitions.

## 12. Smart Contract Requirements
### Contract Roles
- `ADMIN_ROLE`: configure templates, oracle allowlist, emergency pause.
- `ORACLE_ROLE`: submit signed trigger attestations.
- `RISK_ADMIN_ROLE`: manage risk model parameters and activation windows.
- `REVIEWER_ROLE`: approve manual exception payouts.
- `TREASURY_ROLE`: fund/withdraw allowed reserves (bounded by rules).

### Core On-Chain Events
- `CohortCreated`
- `PolicyBound`
- `PremiumDeposited`
- `PremiumTopUpDeposited`
- `CapitalDeposited`
- `CapitalWithdrawn`
- `SurplusWithdrawn`
- `RiskModelUpdated`
- `TriggerAttested`
- `PayoutApproved`
- `PayoutExecuted`
- `ReviewRequired`
- `EvidenceHashAnchored`
- `ReserveRebalanced`

### Guardrails
- Reentrancy protection and checks-effects-interactions pattern.
- Pause function for incident response.
- Nonce-based replay protection for attestation execution.
- Upgradeability decision documented (proxy vs immutable contracts).
- On-chain checks enforce payout multiplier bounds for active policy configuration.

## 13. Compliance and Legal Boundaries
- All user-facing copy must clearly state assurance product is distinct from regulated insurance.
- Rail 1 issuance remains with licensed carriers/structures.
- POC deployments and contracts must include jurisdiction-appropriate disclaimers for Hong Kong, Malaysia, Vietnam pilots.
- Legal sign-off required before any live customer pilot.

## 14. Data Model (Minimum)
- `Fleet`: fleet_id, operator_id, region, asset_type.
- `CohortPolicy`: policy_id, trigger_type, payout_curve, caps, active_period, risk_model_version, machine_weight, cohort_weight, multiplier_min, multiplier_max.
- `PremiumFundingRule`: cohort_id, token_address, min_activation_funding, top_up_threshold, reserve_floor, withdrawal_rule.
- `TelemetryEvent`: event_id, source_id, timestamp, metrics, signature_status.
- `EventLedgerEntry`: sequence_id, event_id, event_type, cohort_id, fleet_id, machine_id, policy_id, source_id, status, event_ts, ingest_ts, parent_event_id, payload_hash, root_batch_id.
- `MachineRiskScoreSnapshot`: snapshot_id, machine_id, cohort_id, score, model_version, feature_vector_hash, scored_at.
- `CohortRiskScoreSnapshot`: snapshot_id, cohort_id, score, model_version, feature_vector_hash, scored_at.
- `TriggerDecision`: decision_id, policy_id, decision, confidence, rationale, nonce, base_payout, blended_risk_score, payout_multiplier, score_snapshot_id.
- `PayoutRecord`: payout_id, base_amount, multiplier, final_amount, tx_hash, status, timestamps.
- `PremiumDeposit`: deposit_id, cohort_id, operator_id, token_address, amount, tx_hash, timestamp, type (initial/topup).
- `CapitalDeposit`: deposit_id, cohort_id, provider_id, token_address, amount, tx_hash, timestamp, type (deposit/withdrawal).
- `CapitalPosition`: position_id, provider_id, cohort_id, principal, share_units, realized_yield, accrued_yield, claimable_yield, lock_expiry.
- `BuyerBalance`: buyer_id, cohort_id, claimable_payout, withdrawn_payout, last_settlement_tx.
- `YieldEmission`: emission_id, cohort_id, period_start, period_end, net_underwriting_result, yield_per_share, emitted_at.
- `WithdrawalRequest`: request_id, actor_id, cohort_id, request_type (payout/yield/principal), amount, status, requested_at, settled_tx_hash.
- `AssuranceCase`: case_id, cohort_id, fleet_id, machine_id, severity, status, confidence_score, ai_summary, manual_review_required, created_at, updated_at.
- `PayoutWorkflowState`: case_id, payout_id, current_stage, stage_timestamps, gate_reason, approver_ids, processing_tx_hash.
- `PoolSnapshot`: cohort_id, total_pool, program_reserve, available_liquidity, active_event_earmarks, reserve_utilization_pct, as_of.
- `FleetHealthSnapshot`: fleet_id, total_units, active_units, offline_units, ingest_fps, captured_at, timezone.
- `EvidencePack`: evidence_id, artifact_uri, artifact_hash, linked_tx_hashes.

## 15. Observability and Operations
- Capabilities:
- Real-time event stream view across full pipeline (ingest -> trigger -> attestation -> payout -> review).
- Rewind/time-machine investigation by timestamp with scoped filters (cohort, machine, policy, trigger, status).
- Deterministic replay mode for post-incident analysis and model/rule validation.
- Metrics:
- ingestion success/failure rate
- trigger fire rate by cohort
- risk score distribution by cohort and machine tier
- payout multiplier distribution and drift
- payout amount and reserve burn rate
- false positive/false negative review outcomes
- event stream lag (ingest to visible)
- replay determinism mismatch rate
- severity queue depth and aging by status
- review gate dwell time by stage
- payout workflow stage latency and failure rate
- reserve utilization threshold breach frequency
- Alerts:
- oracle signer failure
- payout failure/revert
- reserve below threshold
- anomalous trigger spikes
- abrupt risk score spikes by cohort/machine
- event sequence gap/integrity mismatch
- review backlog above threshold or stale critical case

## 16. POC Milestones and Timeline (Proposed: 10 weeks)
1. Week 1-2: Finalize requirements, trigger definitions, legal wording.
2. Week 3-4: Build telemetry gateway + canonical schema + risk scoring pipeline + basic dashboard scaffold.
3. Week 5-6: Implement trigger engine + monotonic multiplier logic + oracle signing + initial contracts.
4. Week 7-8: Integrate end-to-end flow, evidence pack generator, role controls.
5. Week 9: Security testing, replay tests, monotonic validation tests, pilot dry-run with synthetic data.
6. Week 10: Stakeholder demo, KPI review, production-readiness gap report.

## 17. Success Metrics (POC Exit Criteria)
- >= 95% deterministic agreement between simulated expected decisions and system outputs.
- >= 90% of qualifying events processed end-to-end without manual intervention.
- Time from trigger qualification to payout finalization median < 10 minutes (POC environment).
- 100% payout events linked to verifiable evidence hash and audit trace.
- 100% payout events include auditable score snapshot and multiplier metadata.
- 100% monotonic compliance in validation suite for configured payout multiplier functions.
- Stakeholder sign-off from Product, Engineering, Risk Ops, and Legal.

## 18. Risks and Mitigations
- Oracle trust concentration risk: use multi-signer model and rotation policy.
- Telemetry quality variance: enforce source integrity validation and fallback review flow.
- Risk model bias/instability risk: enforce versioned models, explainability traces, and pre-deployment validation thresholds.
- Regulatory interpretation drift: periodic jurisdictional legal review checkpoints.
- Smart contract vulnerability risk: pre-pilot audit + bug bounty style internal testing.
- Reserve insolvency scenario: strict caps, throttles, and emergency pause with governance policy.

## 19. V1 Launch Decisions (Resolved March 11, 2026)
- Chain environment for V1: public EVM testnet (Base Sepolia) for full-stack UAT.
- Settlement asset for V1: mock USDC (6 decimals ERC-20) used for premium deposits, risk capital deposits, payouts, and yield emissions.
- Premium treatment for V1: fully earned premium during active term; no mid-term refund path in V1.
- Default score blending for V1:
- machine-centric triggers: `70% machine + 30% cohort`
- cohort/system triggers: `30% machine + 70% cohort`
- Multiplier curve for V1: linear monotonic function only (no piecewise tiers in V1).
- Minimum telemetry contract for V1 (all asset classes):
- required: `event_id`, `fleet_id`, `machine_id`, `event_type`, `timestamp`, `signature_status`, `metric payload`, `source_id`
- required integrity controls: signature/HMAC verification, deterministic canonicalization, payload hashing, sequence checks
- Manual review target for V1: <= 20% of qualified events; any `CRITICAL` event with confidence < 85% must route to manual review.
- Commercial UX for V1: single portal with clear rail separation in UI (`Rail 1 Insurance` and `Rail 2 Assurance`) and explicit legal labeling.

## 20. Build Backlog (Initial)
1. Define canonical telemetry schema and validation library.
2. Implement risk scoring pipeline (machine hourly, cohort daily) with versioned model configs.
3. Implement trigger DSL/config model (versioned).
4. Build oracle attestation service with KMS-backed signer.
5. Implement smart contracts + tests for reserve/payout/evidence hash and multiplier bounds.
6. Build append-only event stream store + sequence/index model.
7. Build replay service (time-range + filtered deterministic replay).
8. Build indexer and reconciliation jobs.
9. Build coverage buyer + capital provider frontend (cohort registration, premium deposit, risk capital deposit, yield view, withdrawals).
10. Build admin/operator assurance dashboard views (fleet health header, severity queue, evidence confidence panel, reserve utilization, payout workflow gate, capital/pool panel) including event time machine and risk score drill-down.
11. Implement evidence pack generator and storage integration.
12. Run synthetic scenario test suite and incident drills (including monotonic multiplier tests).
13. Produce legal/commercial wording pack for pilot documents.
14. Prepare demo script and KPI dashboard for POC review gate.

### 20.1 Must-Ship Scope for First Full-Stack Testnet Deployment
- Smart contracts deployed and role-configured on Base Sepolia for cohort registry, policy manager, reserve vault, payout executor, and evidence hash registry.
- Backend live for telemetry ingestion, risk scoring, trigger evaluation, oracle attestation, indexer, and replay.
- Frontends live:
- coverage buyer and capital provider portal (register cohort, deposit premium, deposit capital, view current yield, withdraw claimable balances)
- assurance ops dashboard (severity queue, evidence confidence panel, reserve gauge, payout workflow, capital/pool panel)
- End-to-end flow proven with real testnet transactions:
- premium deposit -> capital deposit -> trigger -> payout decision -> payout/yield claim update -> withdrawal

### 20.2 Deadline and Daily Execution Plan (HKT)
- Compressed sprint window: **Wednesday, March 11, 2026 -> Saturday, March 14, 2026** (4 days).
- Target for full-stack V1 live on testnet: **Saturday, March 14, 2026, 23:59 HKT**.
- Wednesday, March 11, 2026 (Day 1): freeze V1 scope, finalize wallets/roles/environments, deploy first contract iteration, stand up core services.
- Thursday, March 12, 2026 (Day 2): complete end-to-end backend path (ingest -> scoring -> trigger -> oracle -> contract), seed cohorts/tokens, ship first integrated API.
- Friday, March 13, 2026 (Day 3): complete buyer/LP portal critical flows and assurance dashboard critical widgets; start integrated QA and reconciliation.
- Saturday, March 14, 2026 (Day 4): full regression + incident drills + P0/P1 fix burn-down + production-like testnet cutover + smoke tests + UAT handover package.
- Sunday, March 15, 2026: reserved for hypercare, stakeholder walkthrough, and fast-follow fixes only (not core build scope).

### 20.3 UAT Go-Live Gate (Must Pass)
- All must-ship user flows succeed on testnet with recorded transaction hashes.
- Reconciliation pass: frontend balances and workflow states match indexed on-chain events.
- No open P0 defects; P1 defects have accepted workaround and owner.
- Monitoring and alerting active for signer failures, payout failures, reserve threshold breaches, and stale critical review cases.
- Runbook published: deploy, rollback, pause/unpause, incident response, and support contact matrix.

### 20.4 Daily User Checkpoints (HKT)
- `11:00` Scope checkpoint: completed since last checkpoint, today must-ship items, blockers, decisions needed.
- `15:00` Integration checkpoint: merged branch demo for contracts + backend + frontend compatibility.
- `19:00` Flow checkpoint: run critical end-to-end UAT flows and share tx hashes/screenshots/log links.
- `22:30` Go/No-Go checkpoint: defects by severity, risk callouts, and next-day plan.
- Escalation rule: if user input/approval is required at any time, ping immediately and do not wait for scheduled checkpoints.
- Acceleration rule: when blockers are cleared early, pull forward next planned tasks and attempt completion ahead of schedule.

Checkpoint artifact package (shared every checkpoint):
- commit SHAs by component
- contract addresses and changed ABI notes
- test summary (pass/fail + regressions)
- blocker list with owner and ETA

## 21. Appendix: Example POC Trigger Definitions
### Trigger A: Service Downtime
- Condition: Fleet unit offline > X minutes in Y-hour window.
- Base Payout: Fixed amount per qualified incident, capped per day and policy term.
- Final Payout: `base_payout * risk_multiplier`, then capped by policy and reserve limits.
- Cooldown: No repeat payout for same unit within cooldown period.

### Trigger B: Incident Severity
- Condition: Telemetry incident score >= threshold with required corroborating signals.
- Base Payout: Tiered by severity band, bounded by event and period caps.
- Final Payout: `base_payout * risk_multiplier`, where multiplier decreases monotonically as risk score rises.
- Review Rule: Route to manual review if data integrity confidence below threshold.

## 22. Appendix: Oracle Attestation Solidity Schema (Reference)
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import {EIP712} from "@openzeppelin/contracts/utils/cryptography/EIP712.sol";
import {ECDSA} from "@openzeppelin/contracts/utils/cryptography/ECDSA.sol";

abstract contract OracleAttestationVerifier is EIP712 {
    // Example domain:
    // name    = "YASAssuranceOracle"
    // version = "1"
    constructor() EIP712("YASAssuranceOracle", "1") {}

    enum TriggerType {
        SERVICE_DOWNTIME,
        INCIDENT_SEVERITY
    }

    struct TriggerAttestation {
        bytes32 attestationId;
        bytes32 policyId;
        bytes32 cohortId;
        uint8 triggerType;
        bytes32 ruleVersionHash;
        bytes32 riskModelVersionHash;
        uint16 machineRiskScore; // 0..100
        uint16 cohortRiskScore;  // 0..100
        uint16 blendedRiskScore; // 0..100
        uint16 payoutMultiplierBps; // 10000 = 1.0x
        uint64 scoreSnapshotTs;
        uint64 windowStart;
        uint64 windowEnd;
        bool triggerMet;
        uint256 basePayoutAmount;
        uint256 payoutAmount;
        bytes32 telemetryRootHash;
        bytes32 evidencePackHash;
        uint32 integrityScore; // e.g. 0..10000 basis points
        bool reviewRequired;
        uint256 nonce;
        uint64 issuedAt;
        uint64 expiresAt;
    }

    bytes32 public constant TRIGGER_ATTESTATION_TYPEHASH =
        keccak256(
            "TriggerAttestation("
            "bytes32 attestationId,"
            "bytes32 policyId,"
            "bytes32 cohortId,"
            "uint8 triggerType,"
            "bytes32 ruleVersionHash,"
            "bytes32 riskModelVersionHash,"
            "uint16 machineRiskScore,"
            "uint16 cohortRiskScore,"
            "uint16 blendedRiskScore,"
            "uint16 payoutMultiplierBps,"
            "uint64 scoreSnapshotTs,"
            "uint64 windowStart,"
            "uint64 windowEnd,"
            "bool triggerMet,"
            "uint256 basePayoutAmount,"
            "uint256 payoutAmount,"
            "bytes32 telemetryRootHash,"
            "bytes32 evidencePackHash,"
            "uint32 integrityScore,"
            "bool reviewRequired,"
            "uint256 nonce,"
            "uint64 issuedAt,"
            "uint64 expiresAt"
            ")"
        );

    mapping(address => bool) public isOracleSigner;
    mapping(bytes32 => bool) public nonceUsed; // key = keccak256(signer, nonce)
    uint16 public constant MIN_MULTIPLIER_BPS = 6000;
    uint16 public constant MAX_MULTIPLIER_BPS = 11500;

    function _hashTriggerAttestation(
        TriggerAttestation memory a
    ) internal pure returns (bytes32) {
        return
            keccak256(
                abi.encode(
                    TRIGGER_ATTESTATION_TYPEHASH,
                    a.attestationId,
                    a.policyId,
                    a.cohortId,
                    a.triggerType,
                    a.ruleVersionHash,
                    a.riskModelVersionHash,
                    a.machineRiskScore,
                    a.cohortRiskScore,
                    a.blendedRiskScore,
                    a.payoutMultiplierBps,
                    a.scoreSnapshotTs,
                    a.windowStart,
                    a.windowEnd,
                    a.triggerMet,
                    a.basePayoutAmount,
                    a.payoutAmount,
                    a.telemetryRootHash,
                    a.evidencePackHash,
                    a.integrityScore,
                    a.reviewRequired,
                    a.nonce,
                    a.issuedAt,
                    a.expiresAt
                )
            );
    }

    function _verifyAttestation(
        TriggerAttestation memory a,
        bytes memory signature
    ) internal returns (address signer) {
        require(block.timestamp <= a.expiresAt, "ATTESTATION_EXPIRED");
        require(a.issuedAt <= a.expiresAt, "INVALID_TIME_RANGE");
        require(a.windowStart <= a.windowEnd, "INVALID_WINDOW");
        require(a.machineRiskScore <= 100, "INVALID_MACHINE_SCORE");
        require(a.cohortRiskScore <= 100, "INVALID_COHORT_SCORE");
        require(a.blendedRiskScore <= 100, "INVALID_BLENDED_SCORE");
        require(
            a.payoutMultiplierBps >= MIN_MULTIPLIER_BPS &&
                a.payoutMultiplierBps <= MAX_MULTIPLIER_BPS,
            "MULTIPLIER_OUT_OF_BOUNDS"
        );

        bytes32 digest = _hashTypedDataV4(_hashTriggerAttestation(a));
        signer = ECDSA.recover(digest, signature);
        require(isOracleSigner[signer], "INVALID_ORACLE_SIGNER");

        bytes32 nonceKey = keccak256(abi.encodePacked(signer, a.nonce));
        require(!nonceUsed[nonceKey], "NONCE_ALREADY_USED");
        nonceUsed[nonceKey] = true;
    }
}
```

Implementation notes:
- On-chain contract should additionally enforce policy active period, reserve sufficiency, and payout caps before execution.
- On-chain contract should persist both `basePayoutAmount` and final `payoutAmount` for audit.
- Monotonicity of the configured multiplier curve should be validated at model-registration time.
- `telemetryRootHash` should commit to canonicalized event set used by trigger engine.
- `evidencePackHash` should match off-chain artifact hash anchored in `EvidenceHashRegistry`.
