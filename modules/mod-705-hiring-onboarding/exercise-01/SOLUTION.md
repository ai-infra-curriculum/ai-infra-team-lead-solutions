# SOLUTION — exercise-01: Hiring and Onboarding Case Study

> Read this *after* attempting the exercise. The deliverable is a
> case study analysis of a hiring or onboarding practice, not a
> code artifact. The worked example below is deliberately
> fictional and labeled as local exercise context so no uncited
> incidents are claimed as real.

## 1. Solution overview

The learner analyzes a real or representative hiring-or-onboarding
episode and extracts the mechanisms that made it work (or fail).
A strong submission names four things explicitly:

1. **The stage flow** (source → screen → loop → offer → onboard).
2. **The decision rule** (how the hire / no-hire call was made,
   and what evidence was required).
3. **The signal collection** (which questions, scored how,
   calibrated across interviewers).
4. **The outcome data** (did the hire work out at 6 / 12 months —
   or, for onboarding, did the new hire reach productive ownership
   on time).

Those four dimensions map directly to the module SOLUTION's
framing of hiring as an operational function and map further to
the kind of documented roles, responsibilities, and lifecycle
oversight NIST AI RMF `GOVERN 2` prescribes for AI-system
accountability — team composition is an upstream input to that
accountability.<sup>[1]</sup>

For onboarding episodes, substitute the equivalent dimensions:
pre-start preparation, first-week scaffolding (buddy, mentor,
first project), 30/60/90-day milestones, and the retrospective
data on time-to-productivity.

## 2. Worked answer

> **Local exercise context (fictional).** The following is a
> labeled teaching scenario. It is not based on any specific real
> organization, incident, or person, and is not cited as evidence
> of any real event.

### 2.1 Scenario

A mid-size AI infrastructure team runs a six-interviewer loop
for a senior ML-platform engineer role. The pipeline looks
healthy on paper: four candidates per week in screen, a 25%
screen-to-loop rate, a target of one hire per quarter.

Over three quarters, the team makes four hires. Twelve months
later:

- Two are performing at or above level.
- One is performing below level and is in a performance
  conversation.
- One has quietly left after seven months.

The two underperforming hires both came through loops where the
debrief notes read "borderline, let's take a chance — headcount
expires at quarter-end." The two strong hires both came through
loops where the debrief notes read "strong signal on coding and
system design; collaboration clear from the pair-coding round."

### 2.2 Analysis along the four dimensions

**Stage flow.** Source → recruiter screen → hiring-manager
screen → four-interview on-site (coding, system design,
collaboration, domain) → debrief → offer. The flow is complete
and standard; no stage is missing. The failure is not in which
stages exist — it is in what the loop's output is allowed to
mean.

**Decision rule.** Nominal: "no-hire by default, positive
evidence required to hire." Actual: "hire if no interviewer
blocked, downgrade to hire if headcount pressure." The written
rule and the practiced rule diverged under quarter-end pressure.
The two bad hires both followed the practiced rule; the two good
hires followed the written one.

**Signal collection.** Structured notes on coding and system
design, where each interviewer wrote a one-page account of what
was asked and how the candidate responded. Unstructured notes
on collaboration ("seemed fine," "good vibes") — generic rating
without reproducible evidence. Calibration happened for the
technical signals but not for collaboration, which is exactly
where the two underperforming hires failed first.

**Outcome data.** Tracked, but only informally. The team lead
remembered which loops felt confident; there was no post-hire
retro at 6 or 12 months. The link between "borderline debrief"
and "underperformance at 12 months" was visible only because the
team lead reconstructed it after the fact. Without the
retrospective loop, the team would have carried the same
compromise-hiring pattern into the next headcount cycle.

### 2.3 What would have prevented it

Three changes, in order of leverage:

1. **A written "no-hire by default" rule that cannot be
   overridden by headcount pressure.** The module SOLUTION
   names "compromise hires under headcount pressure" as a
   near-universal failure mode. The fix is procedural: the
   rule is a rule, not a guideline, and quarter-end does not
   relax it. Covered further in [exercise-02](../exercise-02/SOLUTION.md).
2. **Structured notes on every signal, including collaboration.**
   Generic ratings on collaboration are indistinguishable from
   pattern-matching. One page of reproducible evidence per
   interviewer per signal.
3. **A 6-month and 12-month post-hire retrospective** as a
   standing team ritual. Without it, the loop cannot be
   improved — the signal-to-outcome link is invisible. This
   retrospective should live inside the same review cadence as
   the onboarding plan in [exercise-04](../exercise-04/SOLUTION.md).

### 2.4 Decision rationale

A submitter may propose a different fix set (e.g., adding more
interviewers, raising the technical bar, changing sourcing). All
of those help, but none of them replace the structural fixes:

- **More interviewers** reduces individual variance but does not
  fix an unenforced decision rule — six interviewers rubber-
  stamping a borderline candidate is still a borderline hire.
- **Raising the technical bar** on coding and system design does
  not fix the collaboration signal, which is where both bad
  hires failed first.
- **Changing sourcing** affects who enters the pipeline, not how
  the hire / no-hire decision is made inside it.

The structural fixes (rule enforcement, structured notes on
every signal, post-hire retro) are the root causes. Technical
and sourcing improvements are complementary but insufficient on
their own. This matches the module SOLUTION's truth #1: "the
interview loop is the signal you'll act on — bad loops produce
bad hires." The quality of the loop's decision-making matters
more than the quality of its individual questions.

## Implementation

To produce a submission that matches the worked answer above:

1. **Pick the case.** Choose a real or representative hiring or
   onboarding episode you can describe in two paragraphs. If it
   is composite or fictional, label it that way at the top. If
   it draws from a published source (an engineering blog, a
   company case study, a post-hire retro you lived through),
   cite it.
2. **Name the stage flow.** Source → screen → loop → offer →
   onboard. If a stage is missing, name it. Do not skip the
   onboarding tail even if the case study is nominally about
   hiring.
3. **Walk the four dimensions in order.** Stage flow → decision
   rule → signal collection → outcome data. One short paragraph
   per dimension. Each paragraph must name a concrete artifact
   or absence (e.g., "structured notes existed for coding but
   not for collaboration").
4. **Separate the written rule from the practiced rule.** If
   they diverge, say so. The divergence is almost always where
   the failure sits.
5. **Separate the structural fixes from the tooling fixes.**
   Write a short "what would have prevented it" section whose
   top entry is a structural fix (rule, note template,
   retrospective), not a tool.
6. **Add decision rationale.** For each proposed fix, state why
   the structural fix is the root cause and other fixes are
   complementary.
7. **Self-grade against section 4.** If any dimension scores 0,
   rewrite that paragraph before submitting.

## 3. Validation steps

To self-grade the submission, the learner should be able to
answer **yes** to all of the following:

- [ ] Does the case study name the role, team, and (approximate)
      time horizon?
- [ ] Is the stage flow described concretely (what happened at
      each step)?
- [ ] Is the decision rule named explicitly — both the written
      rule and the practiced rule?
- [ ] Is the signal collection method specified for each major
      signal (coding, system design, collaboration, domain,
      communication)?
- [ ] Is the outcome data named, even if the answer is "we did
      not track this"?
- [ ] Are the proposed fixes separated into *structural* fixes
      and *tooling / sourcing* fixes?
- [ ] Do the lessons generalize beyond this one case — would
      they apply to a different role or team?

If the submission is based on a real public case study or a real
past loop the learner lived through, the submission should cite
it. If it is a composite or illustrative example, it should say
so explicitly ("Scenario is a composite; not drawn from a single
organization or individual").

## 4. Rubric / review checklist

Grade on five dimensions. Each is scored 0–3 (0 = missing,
1 = sketch, 2 = solid, 3 = exemplary). Passing bar: 10/15 with
no dimension at 0.

| # | Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|---|
| 1 | Stage flow clarity | Not described | Named but not detailed | Each stage described concretely | Each stage has a named owner and artifact |
| 2 | Decision rule analysis | Absent | Nominal rule only | Written and practiced rule both named | Named + mechanism for the divergence between them |
| 3 | Signal collection description | Absent | Generic ratings only | Structured notes on technical signals | Structured notes across all signals, including collaboration |
| 4 | Outcome / retrospective data | Absent | "We thought it worked" | 6/12-month tracked data | Tracked + linked back to the loop's debrief |
| 5 | Transferable lessons | None | Generic | Specific and generalizable | Specific, generalizable, and separated structural-vs-tooling |

Reviewer should also flag three anti-patterns if present:

- **Hero narrative** ("X heroically raised the bar"). Zero
  points for item 5 if the lesson is hero-dependent.
- **Blame narrative** ("the candidate was wrong for us"). Rewrite
  as a system failure — the question is what the loop did, not
  who the candidate was. Zero points for item 2 if the only
  decision analysis is about the candidate, not the rule.
- **"Culture fit" as a signal.** The module SOLUTION names this
  as a near-universal euphemism. Zero points for item 3 if
  "culture fit" is cited as a reproducible signal without a
  decomposition into concrete behaviors.

## 5. Common mistakes

- **Treating the case as a biography of one candidate.** The
  exercise is about the *loop*, not the person. "They were a
  bad fit" is not a loop-level lesson; "the loop allowed a
  borderline debrief to convert to a hire" is.
- **Single-dimension analysis.** Describes only the coding
  signal or only the on-site day. Hiring is a pipeline; the
  case study needs the whole pipeline.
- **Confounding the loop with the brand.** Companies with
  strong brands hire strong people partly because of the
  brand, not the loop. If the case study is "big-name company
  X has good hires," factor the brand out before attributing
  the outcome to the process.
- **No post-hire outcome data.** A case study without outcome
  data cannot say whether the loop worked. If the outcome data
  does not exist, say so — it is itself a finding.
- **"Culture fit" or "gut feel" treated as valid signals.** The
  module SOLUTION flags these explicitly. Decompose into
  testable behaviors (collaboration style, feedback handling,
  disagreement style) or score the signal as absent.
- **Compromise-hire blind spot.** The most common pattern in
  failed loops is "we needed someone, they were close enough."
  A case study that does not look for this pattern is unlikely
  to find it.
- **Confusing hiring with onboarding.** The exercise can be
  either; it should not be both at once. Name which it is in
  the first paragraph.

## 6. References

1. NIST AI Risk Management Framework (AI RMF 1.0) — `GOVERN 2`
   on accountability structures, roles, and responsibilities.
   Team composition and hiring decisions are the upstream input
   to those structures. See
   <https://www.nist.gov/itl/ai-risk-management-framework>.
2. OWASP Machine Learning Security Top 10 —
   <https://owasp.org/www-project-machine-learning-security-top-10/>.
   Named here because the signal set for an AI-infra or ML
   engineer loop should include awareness of these risks when
   the role touches production ML.
3. MITRE ATLAS — <https://atlas.mitre.org/>. Same rationale:
   adversarial-ML threat awareness is a legitimate domain
   signal for senior ML-infra hiring.
4. Module SOLUTION: [../SOLUTION.md](../SOLUTION.md), section
   "Case study (exercise 01)".
5. Related exercises:
   [exercise-02](../exercise-02/SOLUTION.md) (the interview-loop
   rubric this case study motivates),
   [exercise-04](../exercise-04/SOLUTION.md) (the onboarding
   plan that catches hires the loop was uncertain about).

<sup>[1]</sup> NIST AI RMF 1.0 defines the `GOVERN` function as
including "accountability structures" and "roles and
responsibilities" across the AI system lifecycle. A hiring loop
is one upstream determinant of who holds those roles; a
structural analysis of the loop (rather than a narrative about
individual candidates) is what connects the case study to that
governance control.
