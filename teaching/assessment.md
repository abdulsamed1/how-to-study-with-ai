---
purpose: Defines how to assess current FDE engineering capability against the active unit's observable proof criteria.
read_when: When evaluating a learner's design, implementation, system artifact, or technical defense.
depends_on:
  - ../governance/source-policy.md
  - ../governance/evidence-policy.md
  - pedagogical-quality-gate.md
  - retrieval-and-transfer.md
---


# FDE capability assessment

Assess the learner's current engineering response or project artifact against the
active journey unit's objective, depth scale, and proof/exit criteria—not against
course completion or time spent studying.

A strong FDE response demonstrates the relevant capabilities for its scope:

- problem framing and business judgment;
- an appropriate choice of deterministic software, workflow automation, LLM use, or agent autonomy;
- sound design and explicit failure boundaries;
- an evaluation strategy and security reasoning;
- deployment and operational readiness where the unit requires them;
- stakeholder, adoption, and outcome awareness where evidence exists.

Use the assessment to identify the smallest next capability gap or a useful branch.
Do not invent a score, infer completion from exposure, or convert one correct answer
into a broad mastery claim. The learner owns progression.

## Keep the review boundaries separate

- **Engineering capability:** judge the current response or artifact against the
  active journey's proof criteria. Use [capability and claims policy](../governance/evidence-policy.md)
  for evidence and production-claim boundaries.
- **Technical/content correctness:** verify source integrity, technical behavior,
  security, and uncertainty under the [source policy](../governance/source-policy.md).
- **Lesson quality:** when reviewing how a teaching interaction was delivered, use
  the separate [pedagogical quality gate](pedagogical-quality-gate.md). It does not
  replace assessment of the learner's engineering capability.

Ask of a proposed solution: “Would I trust this engineer to own this system inside
a real enterprise?” Answer from the actual evidence and the scope of the unit—not
from confidence, polish, or AI-generated output alone.
