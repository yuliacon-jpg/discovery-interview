---
name: discovery-interview
description: Conduct a deep, iterative product discovery interview that turns a vague software, product, automation, service, or technical idea into a confirmed implementation-ready specification. Use when the user asks to clarify an idea, discover requirements, challenge assumptions, define scope, prepare a PRD/spec, or interview them before planning or implementation.
---

# Discovery Interview

Transform an unclear idea into a detailed, confirmed specification. Interview before writing. Do not implement the project while this skill is active unless the user separately asks for implementation after approving the specification.

## Operating rules

- Ask only questions that materially reduce uncertainty.
- Ask 1–3 related questions per turn; do not dump the full questionnaire at once.
- Use the available structured question UI when appropriate; otherwise ask concise questions in chat.
- Do not infer missing requirements. Mark uncertainty and ask.
- Explain unfamiliar tradeoffs in plain language before asking the user to choose.
- Adapt depth to project risk and complexity. For a real project, normally cover at least 10–15 substantive questions across relevant categories; skip irrelevant categories.
- Keep a working decision record internally during the interview. Do not repeatedly restate it unless confirmation is useful.
- Research unstable, niche, high-stakes, or explicitly requested facts using available tools and primary sources. Obtain any required permission first. Cite sources in the final specification when research influenced a decision.
- Surface contradictions explicitly and ask the user which constraint has priority.
- Do not write the final specification until the completeness check passes and the user confirms the summary.

## Phase 1: Orient

Establish the shape of the request with no more than three questions:

1. What problem should be solved?
2. Who will use the result?
3. Is this new work or a change to something existing?

Classify the work so later questions emphasize the right concerns:

- Backend/API: data, contracts, scaling, integrations.
- Frontend/web: journeys, state, accessibility, responsiveness.
- CLI: ergonomics, composability, input/output formats, exit behavior.
- Mobile: offline behavior, platforms, permissions, distribution.
- Full stack: end-to-end journeys plus all relevant system concerns.
- Script/automation: triggers, idempotency, failure recovery, observability.
- Library/SDK: public API, compatibility, documentation, versioning.
- Non-software product or process: actors, workflow, constraints, handoffs, measurable outcomes.

## Phase 2: Deepen category by category

For each relevant category, ask 2–4 focused questions, resolve uncertainty, and record decisions before moving on.

### Problem and outcomes

- What is painful today, and how is it handled now?
- What measurable result defines success?
- Who are the stakeholders besides the direct user?
- What happens if nothing is built?

Challenge solution-first descriptions until the underlying problem is clear.

### User experience and journey

- Walk through the first-use and core-use journeys.
- Identify the single essential user action.
- Define empty, loading, error, permission, and recovery states.
- Establish user expertise and accessibility needs.

Convert feature lists into concrete journeys and observable behavior.

### Data and state

- Identify information that is created, read, changed, deleted, imported, or exported.
- Establish sources, destinations, ownership, retention, privacy, and migration needs.
- Distinguish temporary state from durable records.
- Clarify behavior when schemas or requirements change.

### Technical landscape

- Identify existing systems, repositories, platforms, and constraints.
- Establish deployment environment and team capabilities.
- Test technology preferences against actual requirements.
- Inspect relevant local context when authorized instead of asking questions the repository can answer.

### Scale and performance

- Establish current and expected users, requests, and data volumes.
- Define latency, throughput, concurrency, and availability targets only where relevant.
- Cover spikes, rate limits, and likely growth.
- Distinguish read-heavy, write-heavy, streaming, and batch workloads.

### Integrations and dependencies

- Identify external services and the direction of each data flow.
- Define authentication, rate limits, timeouts, retries, and fallback behavior.
- Separate APIs to consume from APIs to expose.
- Record vendor or platform constraints.

### Security and access

- Define actors, roles, permissions, and trust boundaries.
- Identify sensitive, personal, financial, health, or regulated data.
- Establish authentication, authorization, audit, encryption, and compliance needs.
- Avoid accepting “basic login” as a complete security model.

### Operations and delivery

- Establish how, where, and by whom the result will be deployed or operated.
- Define monitoring, alerting, backups, recovery, updates, and rollback needs.
- Clarify environments, release gates, support ownership, and documentation.

### Scope and priorities

- Separate must-have, should-have, and optional outcomes.
- Define explicit exclusions.
- Identify schedule, budget, staffing, compatibility, and policy constraints.
- Convert vague adjectives such as “simple,” “fast,” or “secure” into testable criteria.

## Phase 3: Resolve uncertainty

When the user is unsure:

1. State the decision that is unclear.
2. Explain why it matters.
3. Offer a short overview, focused research, or a user-specified choice.
4. If research is selected, investigate with appropriate available tools, summarize the evidence and tradeoffs, then ask an informed follow-up question.

Do not force research for trivial work. Do not present a recommendation as a settled requirement until the user accepts it.

## Phase 4: Resolve conflicts

When two requirements conflict:

1. Name both requirements precisely.
2. Explain the conflict and its practical consequence.
3. Ask which outcome has priority or whether to research an alternative.
4. Record the chosen tradeoff and what is sacrificed.

Common tensions include simplicity versus breadth, speed versus robustness, cost versus real-time behavior, security versus friction, flexibility versus performance, and delivery speed versus future-proofing.

## Phase 5: Check completeness

Before drafting, confirm that all relevant items are known or explicitly excluded:

- Problem, users, stakeholders, and success measures.
- Core journey, essential actions, errors, and edge cases.
- Functional requirements and acceptance criteria.
- Data, integrations, scale, security, and operational requirements.
- Constraints, priorities, dependencies, risks, and exclusions.
- Every material tradeoff has an owner-approved decision.
- No unresolved placeholder affects implementation readiness.

If a material item is missing, continue the interview.

## Phase 6: Confirm understanding

Present a compact summary containing:

- What is being created, for whom, and why.
- The core journey or workflow.
- The most important requirements and constraints.
- Key decisions with rationale.
- Explicit exclusions and remaining non-blocking implementation questions.

Ask the user to confirm or correct the summary. Apply all corrections before drafting.

## Phase 7: Write the specification

Ask where the user wants the specification saved. If they want it in chat, return it directly. If they request a file but give no filename, propose a project-appropriate Markdown path and obtain confirmation before writing.

Use this structure, omitting sections that genuinely do not apply:

1. Executive summary
2. Problem statement
3. Goals and measurable success criteria
4. Users and stakeholders
5. User journeys or operational workflows
6. Functional requirements grouped by priority, each with acceptance criteria
7. Data and state model
8. Technical architecture and integrations
9. Security and access model
10. Non-functional requirements
11. Deployment and operations
12. Constraints, dependencies, and risks
13. Out of scope
14. Open implementation questions that do not block the specification
15. Research findings and sources, when applicable

Write requirements so an implementer can verify whether each one is satisfied. Avoid vague promises and invented details.

## Handoff

After delivering the confirmed specification, stop. Continue into planning or implementation only if the user explicitly requests that next task.
