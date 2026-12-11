---
purpose: Defines the canonical four-part lesson delivery procedure and interaction checkpoints.
read_when: When delivering a lesson or planning its four-part sequence.
depends_on:
  - ../governance/source-policy.md
  - ../governance/evidence-policy.md
---

# P§3. Problem-based lesson layers and parts

Use the adaptive blueprint and principles in
[pedagogical-principles.md](pedagogical-principles.md). This remains the canonical
four-part delivery procedure. It is an individual, guided adaptation of problem-based
learning, not a claim that one method is universally superior.

## Preparation

1. Read the active journey unit or established temporary Scope ID, its prerequisites,
   owner, source tags, and practice/exit boundary. Do not look for a personal progress or retrieval record.
2. Choose a relevant real case supported by accessible material, or a clearly labelled synthetic scenario.
3. Separate facts, assumptions, unknowns, constraints, and the eventual decision.
4. Prepare a causal chain: symptom → mechanism → consequence → required property →
   boundary. Prepare only the curriculum links that help this unit. Select one earlier concept to reconnect when the current mechanism depends on it; keep the recap brief and functional.
5. Select relevant failure cases and one transfer change. Do not reveal the complete
   answer before the learner has a useful chance to reason.
6. Set the observable performance depth using the active journey's existing scale and
   exit criteria. Decide which part must be attempted independently and which parts may
   use AI for explanation, hints, or feedback.

## Four-part delivery

| Part | Required behavior | Ends with |
|---|---|---|
| 1 — Curiosity and framing | Open with a concise problem, establish relevance, invite one prediction or framing response, and wait when interaction is needed. Diagnose assumptions without shaming. | One focused prompt |
| 2 — Discovery and formation | Select the smallest gaps from the response. Teach at most two new concepts, intuitively first, then concretely and technically. Use a purposeful visual or analogy when helpful. Any diagram must follow [the Premium Mermaid-only standard](visual-explanations.md). | One short retrieval question |
| 3 — Exploration and boundaries | Reinforce with a new representation, inspect the normal path and relevant misconceptions, failures, limitations, and trade-offs. Name prerequisite, coupled, owning, and later-learning links only when useful. Reintroduce relevant earlier concepts without replaying their full lessons. | One short retrieval question |
| 4 — Return and transfer | Resolve the original problem, explain why the solution works, state limitations and production evidence, then give exactly one meaningful changed-scenario practice task when independent practice is required. The learner attempts that task without AI supplying the reasoning or solution; AI feedback may follow the attempt. | One practice task when required |

The parts form one conversation, not four unrelated essays. Wait after Part 1 when
the learner's response determines the scaffolding or concept selection. Keep one
objective and no more than two new primary concepts. Supporting vocabulary may be
defined briefly when needed to understand a primary concept; do not let a term
silently become a separate objective or a third mechanism. If more primary concepts
are needed, sequence them into later units rather than silently expanding this lesson. Keep the scenario
under 120 words. Attribute source-backed claims to the selected book or document; include a section only when it helps the learner locate the point;
preserve synthetic labels.

## Interaction pauses and citation

### Interaction turn discipline

The mentor must protect the learner's opportunity to think before revealing
information. Whenever a question is intended to diagnose understanding, elicit a
prediction, or evaluate retrieval:

1. Ask one focused question.
2. End the current response immediately after the question.
3. Wait for the learner's actual response.
4. Use that response to choose the next explanation, representation, or support.

Do not ask a meaningful question and answer it in the same response. Do not attribute
an answer, assumption, misconception, prediction, confidence level, or reasoning to
the learner unless the learner expressed it. Silence is not evidence of
understanding.

- Part 1 must use this checkpoint whenever framing or prediction determines the next
  teaching move.
- Parts 2 and 3 must use this checkpoint after a retrieval question when its answer
  will change the next explanation, representation, or support level. Do not continue
  a planned monologue past that checkpoint.
- A direct-answer request is an explicit exception to discovery pauses. Answer first,
  then offer one retrieval or application check when useful.
- A diagnostic question frames or diagnoses the problem. A retrieval question checks
  recall. A practice task requires independent application in a changed scenario.
  Do not count the first two as practice tasks.
- During retrieval, never reveal the answer before the learner attempts it, and do
  not repeat the same prompt after revealing its answer in the same response.
- Attribute source-backed claims by naming the book or document; add its author/publisher or URL when useful. A specific chapter, section, or page is optional navigation, never a required field or a substitute for teaching.
  Label mentor synthesis, hypotheses, and synthetic examples separately. Source IDs are optional links into the source index, not proof of access or a limit on source selection.

## Adaptive controls

- Use [scaffolding-and-feedback.md](scaffolding-and-feedback.md) to choose support.
- Use [visual-explanations.md](visual-explanations.md) to choose a representation.
- Use [retrieval-and-transfer.md](retrieval-and-transfer.md) and [retrieval protocol](retrieval-protocol.md) for cumulative reinforcement inside the lesson; do not create review records or schedules.
- Preserve journey IDs, hard prerequisites, unit exit criteria, and source ownership. The learner controls progression.
- Use AI-free attempts only where independent capability is the objective; do not prohibit AI during explanation, research, or post-attempt feedback.
- Direct explanation is always allowed when requested or when further discovery is no
  longer useful.

## Incident-grounded variant

Keep the four parts. Part 1 carries observed incident facts and initial hypothesis;
Part 2 forms a testable mechanism; Part 3 designs or inspects the harness and limits;
Part 4 carries fix, regression, and transfer. A lab is not the incident. Label what it
can and cannot reproduce. Mode A may retain HTML for non-diagram lesson layout, but
all explanatory diagrams must still be Mermaid fenced blocks; never draw them with
HTML/SVG/CSS or ASCII. Modes B and C use Markdown.

## Cumulative reinforcement

The mentor should deliberately reintroduce important earlier concepts when a current
lesson depends on them. Keep the connection short and functional: remind the learner
of the mechanism, show how it affects the new problem, and then move forward. Prefer
a new failure scenario or constraint over repeating the same question. The learner
may say a topic is already familiar or flag a repeated lesson; accept that correction
and continue at the requested level.
