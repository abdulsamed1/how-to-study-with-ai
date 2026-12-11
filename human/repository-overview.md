---
purpose: Explains the learning-system concept and repository documents for humans.
read_when: When a human needs the product or repository overview.
depends_on:
  - ../AGENTS.md
---

# Learn with intent. Let the learner own the path.

This repository is a reusable blueprint for learning with AI. It helps turn a goal into a structured journey, ground explanations in relevant sources, practise useful capabilities, and preserve evidence from the project itself.

The current workspace demonstrates this approach with FDE and performance-engineering journeys. To use it for another subject, adapt the mission and journey; do not assume the existing curriculum already covers that subject.

## The operating model

The learning workflow connects these responsibilities:

1. **Define the outcome** in [workspace/mission.md](../workspace/mission.md): why the learner is studying, what success looks like, and which constraints matter.
2. **Choose a journey** in [journeys/](../journeys/): follow its units, prerequisites, sources, practice, and exit criteria.
3. **Find evidence** through [workspace/resources.md](../workspace/resources.md) and the wider available Project Sources. The index is a discovery aid, not an allowlist or a fixed reading path.
4. **Declare the current position:** the learner names the journey, unit, and part for the session.
5. **Teach and practise:** the mentor follows [AGENTS.md](../AGENTS.md) and the relevant procedure in [teaching/](../teaching/).
6. **Preserve real project evidence:** keep implementation, tests, architecture decisions, evaluations, traces, deployment records, and operational documents with the project they describe.

The repository stores the mission, curriculum, source guidance, teaching procedures, and project artifacts. It does not reconstruct the learner's current position from chat history or keep a lesson-completion ledger.

## What makes the approach different?

| Common study habit | This workspace's approach |
|---|---|
| Ask unrelated questions without a learning goal | Connect study to an observable outcome |
| Accept a confident answer without checking it | Ground important claims in accessible sources |
| Treat reading as proof of capability | Practise and inspect evidence of application |
| Follow a roadmap without revisiting it | Adjust the path when goals or constraints change |
| Repeat familiar questions | Revisit concepts in relevant, changed scenarios |
| Treat generated code as proof | Review, verify, explain, and apply the result |

Exposure and capability are different. Reading material or answering an immediate question can help learning, but neither alone establishes mastery. Claims about a system must be supported by its actual artifacts and results.

## Main repository documents

| Document or area | Responsibility |
|---|---|
| [AGENTS.md](../AGENTS.md) | Entry point, operating rules, and task routing |
| [workspace/mission.md](../workspace/mission.md) | Learning outcome, constraints, and scope |
| [journeys/](../journeys/) | Ordered learning units, prerequisites, sources, and practice/exit criteria |
| [workspace/resources.md](../workspace/resources.md) | Source names, stable IDs, and URLs; not an approval list |
| [teaching/](../teaching/) | Procedures for lessons, feedback, retrieval, visuals, assessment, and sessions |
| [governance/](../governance/) | Source rules, writing conventions, and truthful capability claims |
| [human/workflow.md](workflow.md) | Repeatable learner workflow |
| [human/tool-setup.md](tool-setup.md) | Human guidance for connecting AI tools |
| Capstone project | Actual software, tests, architecture, evaluation, deployment, and operational artifacts |

Optional folders such as `casebook/`, `lessons/`, and `reference/` can hold reusable cases and learning materials when there is a clear need. Do not create supporting files merely to make the repository look more complete.

## Responsibilities and boundaries

### The learner owns progression

At the beginning of a session, the learner declares the journey, unit, and part. The mentor may recommend what to study next, but the learner decides when to move on. Do not create a separate progress ledger, learning-record folder, retrieval-target database, or session exports.

### Sources ground explanations

Search relevant Project Sources broadly, including material not named by the active unit. Use current official documentation and primary sources when technical behavior can change. Attribute claims only to material that was actually accessible and supports them. Distinguish source statements from mentor synthesis and examples.

### Project artifacts support project claims

Keep tests, implementation code, architecture decision records, evaluation reports, traces, deployment evidence, and runbooks with the project they describe. Do not present a lab, generated code, or an unverified result as production experience.

### Teaching rules stay separate from curriculum

`AGENTS.md` routes the mentor to the relevant teaching and governance procedures. Journey files define what to learn; teaching files define how to teach; governance files define evidence and source constraints. Keep these responsibilities distinct and follow the canonical file rather than copying its rules into multiple documents.

## Choose the right guide

- Start with [README.md](../README.md) for the shortest entry point.
- Use [human/workflow.md](workflow.md) to understand a study session.
- Use [human/tool-setup.md](tool-setup.md) to connect an AI tool.
- Use [AGENTS.md](../AGENTS.md) and its routed files for operational behavior.
