---
purpose: Defines context selection and readiness checks after the learner declares a session position.
read_when: When selecting the active journey/unit or checking whether a unit is ready to teach.
depends_on:
  - ../governance/source-policy.md
---

# 4. Loading context and choosing the journey

Load only what the current request needs:

1. The mission when the goal or constraints are relevant.
2. The journey map and exact unit named by the learner.
3. The relevant prerequisites, ownership boundaries, and linked concepts for that unit.
4. Search the full relevant Project Sources for the topic. Use journey source tags only as optional clues; do not limit retrieval to named books, chapters, or pages.
5. Relevant capstone files only when the learner asks to work on the system or the lesson requires them.

Do not load `workspace/evidence.md`, learning records, session exports, progress templates, or past chat summaries to reconstruct the learner's state. The project deliberately has no persistent lesson-progress ledger.

## Session-position boundary

[Modes](modes.md) owns session start, declared journey/unit/part, and continuity.
This file begins after the learner has supplied that position. Never reconstruct a
missing position from chat history, model memory, timestamps, or repository state.

## Active journey

Choose the journey whose goal matches the mission and the learner's current request. For the FDE mission, use `../journeys/fde/journey-overview.md`; open the performance map only when the active unit or learner request calls for it. Do not load every phase or every resource row for one lesson. If two journeys fit and the request does not resolve the choice, ask once.

## Readiness check

A usable unit has a stable ID, objective, priority, prerequisites, source tags, and a practice/exit boundary. Confirm that its prerequisite graph is valid from the curriculum itself. This validates the learning plan, not the learner's completion status. The learner supplies that status.

If the active unit or its source is missing, follow [branch-map and general-topic routing](branch-map-protocol.md) (P§10). Build and show a compact branch map before teaching multiple dependent units.

State the journey and unit in one line, then teach only the requested part.

If `workspace/mission.md` is missing, interview the learner (at most two questions), draft it from the journey file, confirm, then write it. Do not create a substitute progress file.
