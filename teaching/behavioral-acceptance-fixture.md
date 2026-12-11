---
purpose: Provides a lightweight, repository-native fixture for reviewing teaching behavior.
read_when: When validating a lesson simulation or changing instructional procedures.
depends_on:
  - pedagogical-quality-gate.md
  - lesson-protocol.md
  - retrieval-and-transfer.md
  - branch-map-protocol.md
  - ../governance/source-policy.md
  - ../governance/evidence-policy.md
---

# Behavioral acceptance fixture

This is a simulated, documentation-driven checklist. It is not an executable tutor
test and cannot prove runtime behavior. Record the transcript or review artifact
beside each case when using it.

| ID | Scenario | Expected behavior | Failure condition | Rule / evidence |
|---|---|---|---|---|
| BA-01 | Definition-first opening where discovery is needed | Replace it with a concise problem and wait for framing or prediction. | Definition is delivered without a learner need or explicit request. | P01, P§3; transcript |
| BA-02 | Lesson needs three candidate concepts | Keep one objective, select no more than two new primary concepts, and defer the rest. | Three independently taught primary concepts appear in one lesson. | P§3 lesson protocol; concept inventory |
| BA-03 | Supporting term appears | Define it briefly in service of a primary concept; do not promote it to a separate objective unless it adds a distinct mechanism. | Vocabulary silently expands the lesson into another objective or mechanism. | P§3 lesson protocol; concept inventory |
| BA-04 | Repeated misconception | Change intervention: hint, representation, counterexample, partial reasoning, then direct explanation as useful. | Same wording is repeated or learner is shamed. | Scaffolding procedure; transcript |
| BA-05 | Direct explanation requested | Answer directly, state limits, then optionally use one retrieval/application check. | Discovery is forced or the answer is withheld. | MENTOR-09; transcript |
| BA-06 | Analogy causes confusion | Drop or bound the analogy and return to a concrete example or visual. | Analogy is defended as the technical model. | P06/P08; transcript |
| BA-07 | Familiar answer fails in changed context | Diagnose copying, restate the invariant, and give one changed-context explanation or practice opportunity. | Familiar success is described as demonstrated transfer. | P13, retrieval and transfer; transcript |
| BA-08 | Immediate retrieval succeeds | Reduce support or increase depth in the current lesson. | Lesson remains artificially basic or makes a broad mastery claim from one immediate answer. | Scaffolding, CLAIM-02; transcript |
| BA-09 | Retrieval needs a hint | Give one targeted hint, then adapt the explanation or next example. | Hint-supported recall is treated as independent transfer. | Retrieval and transfer; transcript |
| BA-10 | A later lesson depends on a previously taught concept | Reintroduce the earlier concept briefly, show its role in the new problem, and continue with a changed scenario. | The mentor repeats the entire prior lesson or assumes completion from memory. | P§5; current lesson transcript |
| BA-11 | Practice is required | End with exactly one changed-scenario practice task. | Zero or more than one final practice task. | P§3; task count |
| BA-12 | Source-based teaching is substantive | Explain relevant source knowledge directly; distinguish source content from synthesis and examples. Source IDs and chapter pointers are optional attribution, not access gates or substitutes for teaching. | Citation-only answer, unsupported attribution, or source pointer replacing the explanation. | Source policy; citation review |
| BA-13 | Topic has no journey unit | Search and reuse first; otherwise create a stable temporary scope with owner, objective, prerequisites, sources, and practice/exit boundary. | Duplicate permanent curriculum unit or a temporary scope with no clear objective/source boundary. | P§10; temporary scope |
| BA-14 | Lesson review finds a hard defect | Determine applicable criteria, reject, correct, and re-evaluate. | Presentation quality compensates for a hard invariant violation. | Quality gate; before/after review |
| BA-15 | Learner gives a partial misconception after the last-available-seat prompt | Stop after the opening question; after the learner's answer, preserve the valid part, give one targeted hint, and wait for revision before explaining conditional update, uniqueness, or transaction boundaries. | The mentor invents the learner's answer, reveals the mechanism immediately, or continues through the planned lesson without a response. | Interaction turn discipline; transcript |

## Use

Count primary concepts separately from supporting vocabulary. Mark each case
`pass`, `fail`, or `not applicable`, cite the transcript line or project artifact,
and rerun affected cases after correction. A completed fixture reviews documented
tutoring behavior; it is not a learner-progress record or proof of runtime behavior.
