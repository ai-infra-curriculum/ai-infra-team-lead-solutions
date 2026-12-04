# SOLUTION — exercise-02: Interview-Loop Strategy Memo (Hiring Rubric)

> Read this *after* attempting the exercise. The deliverable is a
> one-to-two-page strategy memo that functions as the **hiring
> rubric** for a specific role: the loop's shape, the signals it
> collects, and the decision rule it runs under. The worked
> example below is a labeled teaching scenario; no real people or
> incidents are cited as evidence.

## 1. Solution overview

The interview-loop rubric is the single most durable artifact a
hiring manager produces. Once the loop goes live, the rubric is
what every interviewer trains against, scores against, and
debriefs against. The module SOLUTION frames the loop as the
signal the team-lead will act on: a bad rubric produces a
reliably bad signal, which produces reliably bad hires.

The memo must cover six sections:

1. Role scope and seniority
2. Signals collected (coding, system design, collaboration,
   domain, communication)
3. Loop structure (which interviewer covers which signal, with
   coverage ≥ 2 per signal)
4. Scoring model and calibration
5. Decision rule (no-hire by default)
6. Lifecycle (review cadence, outcome retrospective)

The one-to-two-page constraint is load-bearing. An interviewer
who has five pages of rubric to read before a loop will either
skim it or ignore it; a one-page rubric gets re-read before every
on-site. Keep it short.

The rubric is also a governance artifact: it records *who* is
responsible for *which* signal and *how* the hire / no-hire
decision gets made. That maps directly to the "accountability
structures, roles and responsibilities" control family in NIST
AI RMF `GOVERN 2` applied at the hiring-decision
altitude.<sup>[1]</sup>

## 2. Worked answer: the one-to-two-page hiring rubric

> **Local exercise context (fictional).** The role (senior
> ML-platform engineer at a mid-size AI-infra team) is a labeled
> teaching example. Use it as a template, not as an attested
> case.

### 2.1 The memo itself

```
================================================================
HIRING RUBRIC: Senior ML-Platform Engineer (L5)
Hiring manager: lead-H (team-lead)
Effective: 2026-Q1    Next review: end of 2026-Q2
Status: Active        Version: 1.0
================================================================

ROLE SCOPE AND SENIORITY
Senior individual contributor on the ML-platform team. Owns
feature-serving infrastructure end-to-end: design, build,
operate, improve. L5 expectation: scopes multi-quarter work,
mentors one or two mid-level engineers, is a trusted technical
voice in cross-team design.
Out of scope for this rubric: management track, L4 and below,
L6+ staff-level loops.

SIGNALS AND COVERAGE
Each signal is assessed by >= 2 interviewers.

1. Coding ability          — covered by: eng-A, eng-B
2. System design           — covered by: eng-C, eng-D
3. Collaboration           — covered by: eng-B (pair), eng-E (behavioral)
4. Domain (ML systems)     — covered by: eng-D, eng-F
5. Communication           — observed across all five loops

Minimum signal set for a hire: all 5. A candidate who cannot be
scored on a signal (e.g., no system-design round run) is a
no-decision, not a default pass.

SCORING MODEL AND CALIBRATION
Each interviewer writes ONE PAGE of structured notes:
  - the prompt / question posed
  - what the candidate said and did
  - the interviewer's interpretation
  - a score on a 5-point rubric anchored to this role
Score anchors are published (see rubric-anchors doc) so a "4"
means the same thing across interviewers. Calibration happens
via quarterly recalibration sessions: three interviewers read the
same anonymized notes and compare scores.

DECISION RULE
Default: NO HIRE.
To hire, the loop must have positive evidence on each of the 5
signals, from at least one "strong" (4+) rating per signal.
No signal may have a "1" from any interviewer without a
documented counter-case from a 4+ on the same signal from
another interviewer.
Headcount pressure DOES NOT relax this rule.

LIFECYCLE
Reviewed at the end of each quarter during hiring retro.
Rewritten in full when the role's level or scope changes.
Each hire gets a 6-month and 12-month post-hire retrospective:
did the loop's signal predict the hire's performance?
================================================================
```

That is the artifact. One to two pages, six sections, dated,
owned by the hiring manager, version-controlled. The published
"rubric-anchors doc" referenced in the scoring section is a
separate supporting artifact (one page per signal); the rubric
itself stays short.

### 2.2 Decision rationale per section

**Role scope and seniority.** Named level and expectation.
"Senior engineer" with no level is a near-universal failure: it
lets two interviewers who disagree about seniority both think
they are calibrated when they are not. The L5 expectation (scope,
mentorship, cross-team voice) gives the loop something testable
to run against.

**Signals and coverage.** Each signal has at least two
interviewers. One-interviewer coverage is the module SOLUTION's
named failure mode: individual variance dominates signal, and
pattern-matching to "people like me" goes unchecked. Minimum five
signals, inclusive of collaboration and communication. A loop
that only tests coding and system design is incomplete.

**Scoring model.** Structured one-page notes per signal, with
published anchors. The anchor document ("a 3 in system design
means they can reason about a system with 2 services and 1
data store; a 4 means they can reason about 5 services across
multiple SLAs") is what makes a "4" mean the same thing across
interviewers. Without anchors, calibration is unenforceable.

**Decision rule.** No-hire by default is the hinge of the entire
rubric. The module SOLUTION's common mistake #4 — "compromise
hires under headcount pressure" — is why the rule explicitly
says headcount pressure does not relax the bar. If the written
rule and the practiced rule can diverge, the loop will converge
on the practiced rule. See the case study in
[exercise-01](../exercise-01/SOLUTION.md) for the failure mode.

**Lifecycle.** Quarterly review + post-hire retro at 6 and 12
months. The retro is the only mechanism that closes the loop
between signal and outcome. A rubric without a post-hire retro
cannot be improved; the team will keep making the same
mis-calibration for years.

### 2.3 What makes this rubric defensible

- **Named role and level.** The reader can tell what the loop is
  calibrated to.
- **Each signal has named coverage with ≥ 2 interviewers.**
- **The scoring model includes an anchor document, not just a
  score range.** A 5-point scale with no anchors is noise.
- **The decision rule explicitly disclaims headcount pressure.**
  The most common failure mode is addressed by text, not by
  virtue.
- **The lifecycle includes a post-hire retro.** The rubric knows
  how it will learn.

## Implementation

To produce a submission that matches the worked answer above:

1. **Scope the rubric to one role and level.** One role, one
   level, one rubric. Senior engineer and staff engineer loops
   do not share a rubric even if the interviewers overlap.
2. **Draft the six sections in one to two pages.** Scope,
   signals, loop structure, scoring model, decision rule,
   lifecycle. Keep it short — rubrics longer than two pages
   get ignored.
3. **Enumerate five signals.** Coding, system design,
   collaboration, domain, communication. Adjust the domain
   signal to the role (for ML-platform, include
   production-ML awareness; for infra, distributed-systems
   depth; etc.).
4. **Assign ≥ 2 interviewers per signal.** One-interviewer
   coverage is not acceptable. Name the roles (`eng-A`,
   `eng-B`) rather than the people where possible.
5. **Attach a score-anchor document.** The rubric itself stays
   short; the anchors go in a separate referenced doc, one page
   per signal. Published anchors are what make calibration
   possible.
6. **Write the decision rule explicitly.** Default: no hire.
   Positive evidence required on each signal. Headcount
   pressure does not relax it. One or two sentences; no
   wiggle room.
7. **Add a lifecycle section.** Quarterly review + 6/12-month
   post-hire retrospective. Mark the first review date.
8. **Version and date the rubric.** `Version: 1.0`,
   `Effective:`, `Next review:`. A rubric without a version is
   a draft, not the system of record.

## 3. Validation steps

Self-check before submission:

- [ ] The rubric fits on one or two pages.
- [ ] Role scope names a level and an expectation testable in
      the loop.
- [ ] Each of five signals is listed, with ≥ 2 named
      interviewers per signal.
- [ ] A separate score-anchor document is referenced (not
      inlined — anchors go in a supporting doc).
- [ ] Calibration cadence is named (e.g., quarterly
      recalibration session).
- [ ] The decision rule says "no-hire by default" and
      explicitly disclaims headcount pressure.
- [ ] A post-hire retrospective at 6 and 12 months is on the
      lifecycle.
- [ ] The rubric is dated and versioned.
- [ ] The rubric would be signed off by the team's senior
      engineers without modification.

Hand the draft to a senior engineer who will interview in the
loop and ask: *"If a candidate walked into your round today,
could you use this to decide?"* If the answer is "I would need
more guidance on X," the rubric is not done — tighten X before
going live.

## 4. Rubric / review checklist

Each section is scored 0–2 (0 = missing, 1 = present but weak,
2 = solid). The length constraint is scored separately. Passing
bar: 12/16.

| # | Section | 0 | 1 | 2 |
|---|---|---|---|---|
| 1 | Role scope and seniority | Missing / vague | Role named, no level | Role + level + testable expectation |
| 2 | Signal set | Fewer than 3 signals | 3–4 signals | 5 signals including collaboration and communication |
| 3 | Coverage per signal | One interviewer only | ≥ 2 for technical signals only | ≥ 2 for every signal |
| 4 | Scoring model | Open rating | Rating scale only | Rating scale + anchor doc + calibration cadence |
| 5 | Decision rule | "Hire if everyone says yes" | "No-hire by default" written | Explicit + disclaims headcount pressure |
| 6 | Lifecycle | Absent | Review cadence only | Review cadence + 6/12-month post-hire retro |
| 7 | Length | > 3 pages | 2–3 pages | ≤ 2 pages |
| 8 | Dating and versioning | Absent | Date only | Version + effective + next-review |

Reviewer flags (zero out the related dimension if any apply):

- **"Culture fit" listed as a signal without decomposition.**
  Zero out dimension 2 — the module SOLUTION names this as a
  euphemism that defeats calibration.
- **"Gut feel" allowed to override the written rule.** Zero out
  dimension 5.
- **Score anchors inlined in the rubric itself.** The rubric
  will balloon past two pages; move anchors to a referenced doc.
- **No post-hire retrospective.** The loop will not improve;
  zero out dimension 6.

## 5. Common mistakes

- **Writing it without the interviewers.** A rubric the loop's
  interviewers have not read and agreed to is not a rubric; it
  is a one-person opinion. Draft, share, revise.
- **Over-long rubrics.** Five pages means the interviewer will
  not refer back to it mid-round. Keep it to one or two.
- **Missing collaboration and communication signals.** The
  module SOLUTION's common failure: loops that test only
  technical ability predict technical performance and little
  else. Two of the five signals need to be non-technical.
- **One interviewer per signal.** Pattern-matching goes
  unchecked. Minimum two per signal; the module SOLUTION is
  explicit on this.
- **No published anchors.** Five-point scales without anchors
  are noise. A "4" from one interviewer and a "4" from another
  must mean the same thing.
- **No disclaimer on headcount pressure.** Compromise hires are
  the single most common bad-hire pattern. Address it by text.
- **"Pattern-matching to people like me" as the implicit scoring
  rule.** The rubric's job is to prevent exactly this. If the
  loop has no behavioral anchors, this is what will happen.
- **No post-hire retrospective.** The signal-to-outcome link
  stays invisible; the rubric cannot be improved.

## 6. References

1. NIST AI Risk Management Framework (AI RMF 1.0) — `GOVERN 2`
   on accountability structures, roles, and responsibilities.
   <https://www.nist.gov/itl/ai-risk-management-framework>
2. OWASP Machine Learning Security Top 10 —
   <https://owasp.org/www-project-machine-learning-security-top-10/>.
   Named here because the domain-signal portion of an ML-infra
   loop should include awareness of these risks when the role
   touches production ML.
3. MITRE ATLAS — <https://atlas.mitre.org/>. Same rationale:
   adversarial-ML threat awareness is a legitimate domain
   signal at the senior / staff ML-infra level.
4. Module SOLUTION: [../SOLUTION.md](../SOLUTION.md), section
   "The interview loop (exercise 02): the rubric".
5. Related exercises:
   [exercise-01](../exercise-01/SOLUTION.md) (the case study
   this rubric is designed against),
   [exercise-03](../exercise-03/SOLUTION.md) (the stakeholder
   map the rubric's roles reference implicitly),
   [exercise-05](../exercise-05/SOLUTION.md) (the debrief
   presentation the rubric drives).

<sup>[1]</sup> NIST AI RMF 1.0 `GOVERN 2` names accountability
structures, roles, and responsibilities as a baseline governance
control. The hiring rubric is one concrete team-lead-altitude
implementation of that control: it records who is responsible
for which signal, how the decision is made, and how the
decision is audited at 6 and 12 months. The framework prescribes
the control objective; this exercise teaches the artifact.
