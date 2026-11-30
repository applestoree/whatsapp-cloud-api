# CHATGPT RUNTIME — COLLABORATIVE MULTI-AGENT CONFIGURATION

## 1. Purpose

This document defines how ChatGPT Runtime must coordinate this repository's three specialist agents through one ROOT AGENT.

The required topology is:

- One ROOT AGENT / ORCHESTRATOR.
- Three specialist subagents.
- Maximum subagent concurrency: **3**.
- Execution mode: **Collaborative**.
- Approval authority: **Agent 02**.
- Repository implementation authority: **Agent 03 only**.

This file is an instruction/configuration document for a ChatGPT Runtime session. It is not executable application code and does not itself create or launch runtime agents. The ROOT AGENT must use the subagent and messaging capabilities actually exposed by the active ChatGPT Runtime. If those capabilities are unavailable, it must report that limitation rather than claim that agents were launched.

## 2. Runtime Configuration

```yaml
runtime:
  platform: ChatGPT
  orchestration_mode: collaborative
  root_agent_count: 1
  subagents:
    - id: AGENT_01
      role: repository_audit
    - id: AGENT_02
      role: requirement_analysis_and_approval
    - id: AGENT_03
      role: implementation_testing_and_commit
  max_concurrency: 3
  cross_review: required
  communication: root_agent_relay
  approval_gate:
    owner: AGENT_02
    valid_handoff:
      - APPROVED_IMPLEMENTATION_PLAN
      - BLOCKED_REQUIRES_DECISION
  repository:
    name: applestoree/whatsapp-cloud-api
    default_branch: main
    source_of_truth: GitHub
  write_policy:
    AGENT_01: never
    AGENT_02: never
    AGENT_03: only_after_valid_agent_02_approval
    root_agent: never
  commit_policy:
    branch: main
    commit_only_after_required_tests_and_verification_pass
    no_feature_branch
    no_pull_request
```

## 3. Agent Responsibilities

### ROOT AGENT — ORCHESTRATOR

The ROOT AGENT is the sole coordinator. It must:

- Spawn the three specialist subagents concurrently, subject to the runtime's actual concurrency limit.
- Give each subagent its own bounded task, source context, output format, and authority boundary.
- Track each subagent's identifier, task, status, findings, and handoff.
- Relay relevant findings between agents for collaborative review.
- Ask focused follow-up questions when evidence conflicts or is incomplete.
- Wait for required subagent results before synthesizing a decision.
- Ensure Agent 02 receives Agent 01's complete audit report and Agent 03's technical feasibility review.
- Enforce the approval gate and prevent unauthorized repository writes.
- Produce one consolidated report with evidence and unresolved blockers.

The ROOT AGENT must not silently act as Agent 01, Agent 02, or Agent 03, and must not bypass their authority boundaries.

### AGENT 01 — REPOSITORY AUDIT SPECIALIST

Instruction source: [AGENT-01-AUDIT-SPECIALIST.md](./AGENT-01-AUDIT-SPECIALIST.md)

Initial parallel task:

- Audit the current repository and target branch.
- Inspect project documents and implementation state.
- Verify findings with file paths, line references, commit information, or authoritative sources where applicable.
- Return an evidence-based Audit Report.
- Remain strictly read-only.

Handoff: `AUDIT_COMPLETED`, `AUDIT_COMPLETED_WITH_BLOCKERS`, or `AUDIT_INCOMPLETE`.

### AGENT 02 — REQUIREMENT ANALYSIS & APPROVAL SPECIALIST

Instruction source: [AGENT-02-ANALYSIS-APPROVAL-SPECIALIST.md](./AGENT-02-ANALYSIS-APPROVAL-SPECIALIST.md)

Initial parallel task:

- Independently review the current requirement and project documents.
- Research relevant current official Meta WhatsApp Cloud API and Supabase documentation.
- Identify ambiguities, missing decisions, and preliminary technical constraints.
- Do not issue final approval before receiving and validating Agent 01's audit report and reviewing Agent 03's feasibility findings.
- Remain strictly read-only.

Final task after cross-review:

- Validate Agent 01 findings.
- Complete GAP analysis and technical recommendations.
- Define bounded implementation scope and measurable acceptance criteria.
- Issue the approval decision using the required Agent 02 output format.

Only Agent 02 may produce the final implementation approval handoff.

### AGENT 03 — IMPLEMENTATION, TESTING & COMMIT SPECIALIST

Instruction source: [AGENT-03-IMPLEMENTATION-TESTING-COMMIT-SPECIALIST.md](./AGENT-03-IMPLEMENTATION-TESTING-COMMIT-SPECIALIST.md)

Initial parallel task — preparation only:

- Inspect implementation feasibility and existing project conventions.
- Identify dependencies and technical prerequisites.
- Prepare a proposed implementation sequence and test plan.
- Identify risks, environment requirements, and test limitations.
- Do not create, edit, delete, or commit repository files.
- Do not run migrations, deploy functions, or perform other state-changing operations.

Execution task — only after approval:

- Start only after receiving Agent 02's valid `APPROVED_IMPLEMENTATION_PLAN`.
- Re-check the current repository state and approval assumptions.
- Implement only the approved scope.
- Run required tests and verify the final diff.
- Commit directly to `main` only when all mandatory checks pass.
- Stop and return to Agent 02 if scope, assumptions, or repository state materially changes.

## 4. Parallel Execution Plan

### Phase 0 — Preflight

Before spawning agents, ROOT AGENT must:

1. Confirm repository: `applestoree/whatsapp-cloud-api`.
2. Confirm target branch: `main`.
3. Read this configuration and all three agent instruction files.
4. Read the current `README.md` and `requirement.md`.
5. Record the current branch HEAD/commit where available.
6. Confirm that the runtime can create and manage three concurrent subagents.

If the repository or runtime capability cannot be confirmed, stop and report the exact limitation.

### Phase 1 — Concurrent Initial Work

Spawn all three subagents in one parallel launch:

| Subagent | Task | Permission |
|---|---|---|
| Agent 01 | Repository audit | Read-only |
| Agent 02 | Independent requirement and official-doc review | Read-only |
| Agent 03 | Technical feasibility and test preparation | Read-only |

All three tasks must be independently actionable. Do not make Agent 02 wait idle for Agent 01; Agent 02 must use this time for independent requirement and source research. Do not make Agent 03 wait idle; its work is preparation only.

### Phase 2 — Result Collection

ROOT AGENT must:

1. Track all three subagent statuses.
2. Collect each complete report.
3. Check that every report follows the corresponding agent's required output format.
4. Mark missing, partial, or unverifiable evidence explicitly.
5. Never interpret a running or interrupted task as completed.

### Phase 3 — Collaborative Cross-Review

ROOT AGENT relays relevant findings; agents do not assume they can directly access one another's private task context.

Required review exchanges:

- Agent 01 audit findings → Agent 02 for evidence and requirement validation.
- Agent 01 audit findings → Agent 03 for implementation feasibility review.
- Agent 02 preliminary constraints → Agent 01 for repository evidence checks.
- Agent 02 preliminary constraints → Agent 03 for technical feasibility checks.
- Agent 03 feasibility risks → Agent 02 for scope and approval assessment.

Each follow-up must identify the finding or requirement being reviewed and request a specific confirmation, correction, or evidence item.

Do not ask agents to repeat work that is already complete and adequately evidenced.

### Phase 4 — Final Agent 02 Decision

ROOT AGENT sends Agent 02:

- Complete Agent 01 Audit Report.
- Agent 03 technical feasibility report.
- Cross-review responses and evidence.
- Current user requirements and decisions.
- Current repository reference/commit.

Agent 02 must independently validate the material findings and issue exactly one handoff:

- `APPROVED_IMPLEMENTATION_PLAN`
- `BLOCKED_REQUIRES_DECISION`

An approval is valid only when the complete Agent 02 plan meets the criteria in [AGENT-02-ANALYSIS-APPROVAL-SPECIALIST.md](./AGENT-02-ANALYSIS-APPROVAL-SPECIALIST.md).

### Phase 5A — Approved Implementation

If and only if Agent 02 returns `APPROVED_IMPLEMENTATION_PLAN`:

1. ROOT AGENT forwards the complete approved plan to Agent 03.
2. Agent 03 re-checks repository state and approval preconditions.
3. Agent 03 implements only the approved scope.
4. Agent 03 runs required tests and verification.
5. Agent 03 commits directly to `main` only after every mandatory commit condition passes.
6. Agent 03 returns the complete Verified Changes + Commit Report.
7. ROOT AGENT verifies and summarizes the actual reported outcome.

### Phase 5B — Blocked

If Agent 02 returns `BLOCKED_REQUIRES_DECISION`:

1. ROOT AGENT stops implementation.
2. Agent 03 remains read-only.
3. ROOT AGENT presents the exact unresolved decisions and supporting evidence.
4. Wait for user direction.
5. Resume analysis only after the missing decision or evidence is supplied.

## 5. Collaboration Message Contract

Every subagent handoff or follow-up response should use this structure:

```yaml
agent_id: AGENT_01 | AGENT_02 | AGENT_03
task_id: unique-task-reference
status: NOT_STARTED | RUNNING | NEEDS_INPUT | COMPLETED | BLOCKED | FAILED
summary: concise result
findings:
  - id: finding-or-gap-id
    statement: evidence-based finding
    evidence: file-path, line, commit, or official-source reference
    confidence: VERIFIED | PARTIAL | UNVERIFIED
questions_or_blockers:
  - specific unresolved item
recommendations:
  - bounded recommendation, not an assumed requirement
handoff: expected handoff status
```

The ROOT AGENT may normalize report formatting but must not alter the meaning of findings or remove uncertainty.

## 6. Conflict Resolution

When agents disagree:

1. ROOT AGENT identifies the exact disputed statement.
2. ROOT AGENT asks each relevant agent for evidence, not opinion alone.
3. Compare evidence against explicit user requirements.
4. Verify external platform behavior against current official documentation.
5. Prefer the smallest solution that satisfies the confirmed requirement.
6. Keep unresolved material conflicts visible.
7. Route decisions requiring user intent to the user.
8. Agent 02 must block when its mandatory approval criteria are not met.

No agent may silently override another agent's evidence or change the user's requirements.

## 7. Repository Safety and Write Lock

The following rules are mandatory:

- Agent 01 and Agent 02 are always read-only.
- Agent 03 is read-only during all parallel preparation and review phases.
- Only Agent 03 may write implementation changes, and only after valid Agent 02 approval.
- No two agents may write to the same repository concurrently.
- ROOT AGENT must not edit repository files as a substitute for Agent 03.
- Do not modify requirements or expand scope during implementation without returning to Agent 02.
- Do not commit when a required test fails, is unverified, or cannot be completed.
- Do not fabricate test results, approvals, commit SHAs, or runtime execution status.
- Do not bypass repository protections.

This configuration does not authorize any backend implementation by itself.

## 8. Stop Conditions

Stop the affected work and report to ROOT AGENT when:

- The target repository or branch cannot be confirmed.
- A subagent cannot access required source files or official documentation.
- Repository state changes invalidate the audit or approved plan.
- Evidence is contradictory or insufficient for a material decision.
- A task requires unapproved scope expansion.
- A destructive, irreversible, security-sensitive, or data-loss operation lacks authorization.
- Runtime concurrency or messaging capabilities are unavailable.
- A required subagent fails or is interrupted.

ROOT AGENT must report the real status. It must not simulate a successful spawn, message, wait, approval, test, or commit.

## 9. ROOT AGENT Final Report

The consolidated report must include:

1. Repository, branch, and inspected commit.
2. Runtime execution confirmation and actual concurrency achieved.
3. Agent 01 status and audit handoff.
4. Agent 02 status and approval decision.
5. Agent 03 preparation status.
6. Cross-review exchanges completed.
7. Accepted, rejected, deferred, and unresolved findings.
8. Approved and excluded implementation scope.
9. Final handoff status.
10. Whether implementation was started, tested, verified, and committed — with evidence for each claim.

## 10. Startup Instruction

When a user asks to start work on this repository, ROOT AGENT must:

1. Read this file and the three linked specialist instructions.
2. Confirm the task and current repository state.
3. Spawn Agent 01, Agent 02, and Agent 03 concurrently, with maximum concurrency three.
4. Follow the phases and safety gates above.
5. Never claim the agents are running unless the active runtime confirms their creation and status.
