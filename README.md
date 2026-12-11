---
purpose: Explains the repository for human readers.
read_when: When a human needs the repository overview.
depends_on:
  - AGENTS.md
---

# How to study with AI

A portable, learner-led workspace for building durable capability with AI. The repository provides a learning mission, structured journeys, source guidance, teaching procedures, and a place to keep real project artifacts.

The current example includes a **Frontier Deployed Engineer (FDE) journey** and a **performance-engineering journey**. The workspace can be adapted to another goal by changing the mission and selecting or creating an appropriate journey.

## Start here

1. Read [AGENTS.md](AGENTS.md). It is the entry point for the repository's operating rules and task routing.
2. Read the [learning mission](workspace/mission.md) to understand the target outcome and boundaries.
3. Choose a journey: [FDE](journeys/fde/journey-overview.md) or [performance](journeys/performance/study-overview.md).
4. At the start of a session, declare the journey, unit, and part you want to study.
5. Follow the relevant procedure routed by [AGENTS.md](AGENTS.md).

## How the workspace works

- **Mission:** defines why the learner is studying and what success means.
- **Journey:** organizes the learning path, prerequisites, sources, practice, and exit criteria.
- **Sources:** provide evidence for explanations. The source index helps discovery; it is not an allowlist or a fixed reading path.
- **Mentor rules:** guide research, explanation, feedback, and assessment.
- **Practice and project artifacts:** test application and preserve evidence about the actual system being built.

The mentor teaches one unit at a time and introduces no more than two new primary concepts at once. The learner declares their current position and decides when to move on.

## Important boundaries

- The repository does not maintain a learner-progress ledger or infer completed lessons from chat history.
- Reading, an immediate correct answer, or AI-generated output alone does not prove mastery.
- Capstone code, tests, architecture decisions, evaluations, traces, deployment records, and runbooks are project evidence—not personal progress records.
- The [behavioral acceptance fixture](teaching/behavioral-acceptance-fixture.md) is a documentation review aid. It does not prove runtime behavior or empirically validate learning outcomes.

## Guides

- [Repository overview](human/repository-overview.md) — explains the system and the responsibility of its files.
- [Learner workflow](human/workflow.md) — explains the repeatable study loop.
- [Tool setup](human/tool-setup.md) — explains ways to connect AI tools to the repository.

For operational rules, `AGENTS.md` and the files it routes to remain authoritative.
