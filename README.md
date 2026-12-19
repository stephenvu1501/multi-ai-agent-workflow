# Multi-AI Agent Workflow

**A human-led playbook for coordinating AI agents in product development**

An illustrative, reusable workflow inspired by my experience building [LangLAB](https://ptelanglab.com/), an AI-powered English learning platform. It shows how to use multiple AI assistants with clear responsibilities, structured handoffs and independent quality checks.

> **Scope:** This is a public demonstration, not LangLAB's production orchestration system. The example is simplified and synthetic. It contains no private source code, credentials, customer data or internal system details.

## 1. The problem

Using several AI services without coordination often leads to duplicate work, inconsistent requirements, unnecessary rework and unclear accountability. The goal is to increase delivery speed without delegating product decisions or release authority to AI.

## 2. Operating model

```mermaid
flowchart TD
    H["Human product owner"] --> P["Planning agent"]
    P --> S["Domain specialist"]
    S --> I["Implementation agent"]
    I --> R["Independent review agent"]
    R --> Q{"Acceptance criteria met?"}
    Q -->|No| I
    Q -->|Yes| T["Staging validation"]
    T --> A{"Human approval?"}
    A -->|Revise| P
    A -->|Approved| D["Authorized release"]
```

| Role | Accountability | Example tools |
| :--- | :--- | :--- |
| Human product owner | Defines outcome, constraints, priority and approval | Founder / team lead |
| Planning agent | Breaks down work, identifies dependencies and risks | ChatGPT or Claude |
| Domain specialist | Converts domain needs into measurable criteria | AI assistant + subject expert |
| Implementation agent | Builds the assigned scope and reports changes/tests | Codex or Claude |
| Independent reviewer | Challenges assumptions and checks evidence | Separate AI reviewer |
| Human QA / release owner | Validates the experience and authorizes release | Human team |

Tools are interchangeable. This is a human-coordinated workflow using shared issue records and explicit handoffs, not a claim that all agents have automatic access to each other.

## 3. Example: a guided practice feature

**Business goal:** Help beginner English learners complete a listening practice activity with less confusion.

**Illustrative requirements**

- Show clear instructions before the learner begins.
- Allow replay and practice before submission.
- Keep learner progress after refresh.
- Do not alter the assessment rules or publish learner data.

| Stage | Output |
| :--- | :--- |
| Plan | Small scoped task, acceptance criteria, dependencies |
| Education review | Learner-friendly sequence and examples |
| Build | Isolated implementation, tests and change summary |
| Independent review | Issues reproduced with evidence |
| Staging QA | Demonstrated learner journey and test result |
| Release gate | Explicit human decision: approve, revise or defer |

## 4. Copy-ready task handoff

Use a single shared issue as the source of truth. Each agent reads the latest approved task before producing a deliverable.

```yaml
task_id: DEMO-001
status: ready
owner_role: implementation_agent
goal: Add guided listening instructions to a practice demo
inputs:
  - approved learner flow
  - existing public demo component
constraints:
  - preserve scoring behavior
  - no personal data
  - no production release
acceptance_criteria:
  - instructions appear before practice
  - replay is available at the appropriate step
  - progress survives refresh
deliverables:
  - implementation summary
  - test evidence
  - unresolved risks
approval_required: human_product_owner
```

## 5. Reusable prompts

**Planning agent**

```text
Act as the product planning agent. Read the goal and constraints.
Produce a small implementation-ready task with acceptance criteria,
dependencies, explicit non-goals, and questions requiring human decisions.
Do not authorize deployment or invent facts.
```

**Implementation agent**

```text
Implement only the approved task. Preserve existing behavior outside
scope. Return the files changed, test commands and results, known risks,
and a reproducible demo. Stop for clarification on conflicting requirements.
```

**Independent reviewer**

```text
Review the implementation against each acceptance criterion. Separate
observed evidence from assumptions. Reproduce any issue where possible.
Return blockers, non-blocking suggestions, and a release recommendation.
Do not approve on behalf of the product owner.
```

## 6. Quality gates

- [ ] Requirements and acceptance criteria are explicit.
- [ ] Task ownership and a single change owner are clear.
- [ ] Implementation evidence is attached; failures are documented.
- [ ] Independent review checks actual artifacts, not just AI claims.
- [ ] Staging QA covers the intended user journey and regression cases.
- [ ] Human release owner approves any consequential production change.

## 7. Measure the workflow

Track actual comparisons rather than promising unmeasured productivity gains:

| Metric | How to measure |
| :--- | :--- |
| Cycle time | Time from approved task to accepted result |
| First-pass acceptance | Accepted on first review / reviewed tasks |
| Rework | Review corrections and reopened tasks |
| AI cost | Actual tool/API spend per accepted deliverable |

## 8. Workshop exercise

Run the example with two AI assistants: assign one as planner and one as reviewer, and have a human implement or supervise a small mock feature. Exchange the handoff record, compare the review to the original criteria, and record one improvement to the workflow.

**Expected output:** A traceable task specification, change summary, independent review, and human acceptance decision.

---

Created as a practical portfolio demonstration by **Vu Minh Canh**, Applied AI Practitioner, EdTech Founder and Educator.

[My GitHub profile](https://github.com/stephenvu1501) · [LangLAB](https://ptelanglab.com/)
