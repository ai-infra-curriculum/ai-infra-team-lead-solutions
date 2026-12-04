# SOLUTION — exercise-05: Hiring Debrief Presentation

> Read this *after* attempting the exercise. The deliverable is a
> facilitator-ready presentation / agenda for a hiring debrief
> meeting — the room where the interview loop's signal is turned
> into a hire / no-hire decision. The worked example is a labeled
> teaching scenario.

## 1. Solution overview

The debrief is where a hiring loop succeeds or fails. The module
SOLUTION lists four principles that drive the shape of the room:

1. Each interviewer states their conclusion first, before
   discussion. (Prevents anchoring.)
2. Discussion follows, focused on specific evidence from
   structured notes.
3. The hiring manager decides, but with explicit weighting of
   the loop's signal.
4. No-hire is the default.

The presentation's job is to make a 30–45 minute meeting
reliably produce **a documented hire / no-hire decision**, not a
discussion. If the submission produces a deck that reads like a
free-form debate, it has failed the exercise.

The debrief is also a governance artifact: it records who was
responsible for assessing which signal, what evidence they
collected, and how the decision was made. That maps directly to
the "accountability structures and documented
decision-making" controls in NIST AI RMF `GOVERN 2` applied at
the hiring-decision altitude.<sup>[1]</sup>

## 2. Worked answer: the facilitator-ready agenda

> **Local exercise context (fictional).** Role, candidate
> designation, and prior-loop references are labeled teaching
> examples. No real candidate or loop is cited.

### 2.1 Metadata (slide 1)

```
Hiring Debrief: Senior ML-Platform Engineer (L5)
Candidate:   Candidate-A (anonymized; real name in doc)
Date:        2026-Q1, within 24 h of final on-site round
Duration:    45 min hard-stop
Facilitator: lead-H (hiring manager)
Required:    All loop interviewers (eng-A, eng-B, eng-C, eng-D, eng-E)
Recruiter:   recruiter-R (optional; attends for context on comp / timing)
Doc:         link to debrief doc (one per candidate)
Rubric:      link to role rubric (see exercise-02)
Next:        hire / no-hire decision + rationale captured in doc
```

The metadata is load-bearing: it names the facilitator
(hiring manager, always), required attendees (all interviewers),
duration (45 min, not open-ended), and the two linked artifacts
(the per-candidate debrief doc and the role rubric). A debrief
without a persistent per-candidate doc is a debrief no one can
refer back to at the 6-month retro.

### 2.2 Agenda (slide 2)

```
1. Independent scores read-out            (10 min)
   — Each interviewer, in turn, states:
       signal covered,
       score (1-5, anchored),
       one-sentence summary of the evidence.
   — No discussion yet. No reactions. No "I agree."
   — Facilitator captures scores in the debrief doc live.

2. Signal-by-signal evidence review       (20 min)
   — For each of the 5 signals, interviewers covering it
     walk through the structured notes evidence.
   — Hiring manager asks: "What did they do, specifically?"
   — Generic reactions ("I liked them") are ruled out of
     evidence; facilitator redirects to notes.

3. Decision                               (10 min)
   — Facilitator applies the decision rule from the rubric:
       Default: NO HIRE.
       Positive evidence required on each of 5 signals.
       A "1" from any interviewer on any signal is
         disqualifying without a documented counter-case
         from a 4+ on the same signal.
       Headcount pressure DOES NOT relax the rule.
   — Hiring manager states decision and rationale, live.
   — Recruiter speaks last (if present) on comp / timing
     feasibility.

4. Decision capture + follow-ups          (last 5 min)
   — Facilitator reads back: decision, rationale, any
     documented dissent, follow-ups ([FU-...]) with owner
     and due date.
   — Confirm doc is complete before anyone leaves the room.
```

The time budget is strict. If item 2 runs long, item 3 is still
protected — the decision must land in the room, not "offline."
This rule is what keeps the debrief from decaying into
discussion-with-no-decision.

### 2.3 Score read-out template (slide 3)

```
Independent scores — Candidate-A

┌──────────┬─────────────────┬───────┬──────────────────────┐
│ Interv.  │ Signal          │ Score │ One-line evidence    │
├──────────┼─────────────────┼───────┼──────────────────────┤
│ eng-A    │ Coding          │   4   │ Solved variant of    │
│          │                 │       │ feature-store cache  │
│          │                 │       │ with correct O()     │
│ eng-C    │ System design   │   3   │ Designed single-     │
│          │                 │       │ region OK; scaling   │
│          │                 │       │ story thin           │
│ eng-D    │ Domain (ML)     │   4   │ Good instincts on    │
│          │                 │       │ feature freshness    │
│          │                 │       │ trade-offs           │
│ eng-B    │ Collaboration   │   4   │ Asked clarifying Qs; │
│          │                 │       │ absorbed feedback    │
│ eng-E    │ Communication   │   3   │ Clear but not        │
│          │                 │       │ structured           │
└──────────┴─────────────────┴───────┴──────────────────────┘

Each row read aloud by its interviewer. No reactions yet.
```

Scores are single integers anchored to the rubric; one-line
evidence is a pointer to the full structured notes, not a
re-summary of them. Read aloud, in order, with no cross-talk.

### 2.4 Decision capture template (slide 4)

```
Decision record — Candidate-A

Decision:    [HIRE / NO-HIRE / HOLD-FOR-INFO]
Decided by:  lead-H (hiring manager)
Dissent:     [none | documented dissent from eng-X with reason]
Rationale:
  — Positive evidence: list the signals with 4+ ratings.
  — Signal risks: list any 3s with context.
  — Compensating evidence: cross-references between signals.
Rubric citation:
  — Which decision-rule clause applied and why.

Follow-ups
[FU-2026-Q1-C001] lead-H: communicate decision to Candidate-A
                 within 24 h — due 2026-Q1 wk N+1
[FU-2026-Q1-C002] recruiter-R: draft offer letter at L5 band —
                 due 2026-Q1 wk N+2
[FU-2026-Q1-C003] lead-H: file 6-month post-hire retro reminder
                 — due 2026-Q3

Post-hire tie-back
  — At 6-month retro, this decision + rationale will be read
    aloud alongside the hire's actual performance.
```

The IDs (`FU-YYYY-Qn-Cnnn`) are not optional. They make
follow-ups re-citable at the 6-month retro, which is how the
loop gets calibrated over time. The "Post-hire tie-back" line is
the explicit bridge to the retrospective that
[exercise-02](../exercise-02/SOLUTION.md) and
[exercise-04](../exercise-04/SOLUTION.md) both require.

### 2.5 Facilitation notes (slide 5, speaker notes only)

- Start on time. End early when possible; never late.
- **Facilitator is the hiring manager.** Do not delegate.
- Facilitator talks ≤ 20% of the time during the score
  read-out and evidence review; 100% of the time during the
  decision read-back.
- **Enforce the "scores first, discussion second" rule.** If
  an interviewer tries to editorialize during the score
  read-out ("I gave them a 4 but I want to say..."), redirect:
  "Hold that for item 2."
- **Watch for the halo effect.** If one strong interview is
  dominating the room, call on the interviewer who gave the
  lowest score and ask them to re-state their evidence.
- **Watch for the anti-halo.** Symmetric: one weak round should
  not disqualify a candidate with 4+ evidence elsewhere;
  apply the rubric clause, not the vibe.
- **Enforce "evidence, not feelings."** "I liked them" is not
  evidence. "They solved the variant in 20 minutes with the
  correct complexity" is evidence.
- **No compromise hires.** If the rubric says no-hire and the
  room is tempted by headcount pressure, say so out loud:
  "The rubric says no-hire. Headcount pressure does not
  relax this." The module SOLUTION's common failure #4 is
  addressed by facilitation, not by vague hope.
- **Capture live.** Decisions, rationale, follow-ups — all
  captured in the debrief doc during the meeting, not after.
- **Rotate who presents the score read-out order.** The
  default (presentation order = loop order) is fine; the
  anti-pattern is "senior-most interviewer speaks first,"
  which anchors the room.

### 2.6 Decision rationale

**Why a presentation and not just a running doc.** The deck is
scaffolding for the facilitator; the per-candidate debrief doc
is the system of record. In the debrief, the deck drives the
flow; the doc captures the output. Both exist. A deck-only
debrief has nothing to refer back to at the 6-month retro; a
doc-only debrief has no structure and either runs long or
anchors on whoever speaks first.

**Why 45 minutes hard-stop.** The debrief must happen within
24 hours of the final round and must fit under the cost of
attendance. Five interviewers at 45 minutes is 3h45m of team
time per candidate; at 90 minutes it doubles and the practice
decays. Short cadence → long survival.

**Why independent scores first, no discussion.** The module
SOLUTION's principle #1: "each interviewer states their
conclusion first, before discussion." Anchoring is the single
most-studied bias in group decisions. The read-out format is
the fix.

**Why the hiring manager is always facilitator.** Facilitation
and decision authority are the same seat in a hiring debrief.
Delegating facilitation to a recruiter or a staff engineer
splits responsibility for the decision rule, which is where the
module's failure modes (halo, compromise, drift) creep in.

**Why the recruiter speaks last.** Comp and timing feasibility
are inputs to the decision but not the decision. A recruiter
who speaks first biases the room toward "let's figure out how
to make this work" before the room has decided whether it
should.

**Why documented dissent, explicitly.** An interviewer who
disagreed with the decision needs a place to record that
disagreement for the 6-month retro. Disagreement that cannot be
documented will not be surfaced; disagreement that is surfaced
without a venue goes to Slack and corrodes team trust.

**Why decision capture before anyone leaves the room.** The
single most common failure of a debrief is that participants
leave with different memories of what was decided. Reading the
decision and follow-ups back closes that gap before anyone
leaves.

**Why the post-hire tie-back line.** The debrief doc is the
primary input to the 6-month and 12-month post-hire
retrospectives. A doc without a tie-back line usually gets
filed and forgotten; a doc that explicitly names "this will be
read at the 6-month retro" gets written with more care.

## Implementation

To produce a submission that matches the worked answer above:

1. **Draft five slides and no more.** Metadata, agenda, score
   read-out template, decision capture template, facilitation
   notes. A debrief deck longer than five slides will not
   survive the first quarter.
2. **Fill the metadata slide.** Facilitator (always the hiring
   manager), required attendees (all interviewers), duration
   (45 min hard-stop), link to persistent per-candidate doc,
   link to the role rubric from
   [exercise-02](../exercise-02/SOLUTION.md).
3. **Lay out the agenda with time budgets.** Four items (score
   read-out, evidence review, decision, capture + follow-ups).
   Time budgets must sum to the meeting duration. Decision
   item must be protected — if evidence review runs long, cut
   evidence review, not the decision.
4. **Define the score model as the rubric's anchored 1–5
   scale.** Scores align to the rubric from
   [exercise-02](../exercise-02/SOLUTION.md); do not redefine
   them in the debrief deck.
5. **Write the decision rule verbatim from the rubric.** No
   paraphrasing. The debrief is the room where the rule is
   applied; if the deck restates it loosely, the room will
   apply it loosely.
6. **Prepare the decision capture template.** Decision,
   decided-by, dissent, rationale, follow-ups with IDs,
   post-hire tie-back line.
7. **Write the facilitation notes as speaker notes.** Score-
   read-out order, halo / anti-halo watch, evidence-vs-
   feelings rule, no-compromise rule, live-capture rule.
8. **Dry-run with a peer who did not interview.** If they
   cannot follow the score read-out slide cold, the slide is
   not doing its job — tighten it before the first real
   debrief.

## 3. Validation steps

Self-check before submission:

- [ ] Metadata slide present with facilitator, required
      attendees, duration, link to persistent per-candidate doc,
      link to role rubric.
- [ ] Agenda slide has time budgets that sum to the meeting
      duration (45 min).
- [ ] Score read-out item precedes evidence discussion.
- [ ] Decision item is protected (will not be cut if other
      items run long).
- [ ] Score model matches the rubric from exercise-02; no
      redefinition.
- [ ] Decision rule is stated verbatim from the rubric,
      including the "no-hire by default" and "headcount pressure
      does not relax" clauses.
- [ ] Decision capture template includes decision, decided-by,
      dissent, rationale, follow-ups with IDs, and a post-hire
      tie-back line.
- [ ] Facilitation notes include halo-watch, anti-halo-watch,
      evidence-vs-feelings, no-compromise, and live-capture
      rules.
- [ ] A persistent per-candidate debrief doc is referenced as
      the system of record.
- [ ] The deck fits ≤ 5 slides.

Dry-run the deck with a peer who did not interview the
candidate. Ask: "If you dropped into this debrief cold, could
you follow it?" If the answer is "I'd need the backstory," the
score read-out slide is not doing its job.

## 4. Rubric / review checklist

Scored 0–2 per dimension. Passing bar: 10/14.

| # | Dimension | 0 | 1 | 2 |
|---|---|---|---|---|
| 1 | Agenda structure | Missing / discussion-only | Covers scores + decision | Score read-out → evidence → decision → capture, with budgets |
| 2 | Independent-score rule | Not enforced | Mentioned | Enforced by format (no cross-talk during read-out) |
| 3 | Decision rule | Loose or absent | Paraphrased | Stated verbatim from rubric, including no-compromise clause |
| 4 | Decision capture | No mechanism | Captured, no IDs | Decision + dissent + rationale + follow-ups with IDs |
| 5 | Facilitation rules | Absent | Generic | Halo + anti-halo + evidence + no-compromise + live-capture |
| 6 | Persistent doc link | Not referenced | Referenced | Named as system of record, with post-hire tie-back |
| 7 | Attendance plan | "Whoever can" | Required listed | Required (all interviewers) + optional (recruiter) + facilitator explicit |

Reviewer flags:

- **Deck ends with "questions?"** Replace with the decision
  capture recap. A debrief without decision capture is a
  debrief without an output.
- **Facilitator is not the hiring manager.** Flag for revision
  — the decision authority and facilitation authority are the
  same seat.
- **Score read-out happens after discussion.** Reorder.
  Independent scores first.
- **Owners missing from follow-up template.** Follow-ups
  without owners are not follow-ups.
- **No post-hire tie-back line.** The doc will not feed the
  6/12-month retro; zero out dimension 6.
- **"Culture fit" appears anywhere in the score read-out.** Flag
  — the module SOLUTION names this as a euphemism; it should
  be decomposed into testable collaboration behaviors by the
  rubric.

## 5. Common mistakes

- **Discussion-first, scores-later.** The single most common
  failure. Discussion before independent scoring produces
  anchored decisions. Scores first, no cross-talk, every time.
- **Running long.** Every long debrief erodes interviewers'
  willingness to participate in the next loop. 45 min
  hard-stop.
- **One interviewer dominates.** Usually the senior-most, or
  the most assertive. Facilitator calls on the quieter
  interviewers, especially the one with the lowest score.
- **Follow-ups without IDs.** Follow-ups that can't be
  referenced at the 6-month retro will not be followed up.
- **Compromise under headcount pressure.** The module SOLUTION's
  common failure #4; the deck must state the no-compromise
  rule explicitly and the facilitator must enforce it.
- **"I liked them" treated as evidence.** Redirect to
  structured notes.
- **No documented dissent slot.** An interviewer who
  disagreed has no venue; the disagreement goes underground
  and surfaces when the hire struggles.
- **No post-hire retrospective bridge.** The debrief doc gets
  filed; the signal-to-outcome link is never closed; the
  rubric never improves.
- **Recruiter speaks first.** Biases the room toward making
  the offer work before the decision is made. Recruiter speaks
  last, if at all.
- **Facilitation delegated to a non-hiring-manager.** The
  decision authority sits elsewhere; the rule gets applied
  inconsistently.

## 6. References

1. NIST AI Risk Management Framework (AI RMF 1.0) — `GOVERN 2`
   on accountability structures, roles, and responsibilities,
   and `MANAGE` on ongoing review of decisions. The debrief
   doc, kept under version control and read back at the
   6/12-month retro, is the artifact that implements this
   control at the hiring-decision altitude.
   <https://www.nist.gov/itl/ai-risk-management-framework>
2. OWASP Machine Learning Security Top 10 —
   <https://owasp.org/www-project-machine-learning-security-top-10/>.
   Named here because the domain-signal portion of the debrief
   for an ML-infra hire covers evidence on these risks.
3. MITRE ATLAS — <https://atlas.mitre.org/>. Same rationale:
   adversarial-ML threat awareness is a domain signal the
   debrief weighs.
4. Module SOLUTION: [../SOLUTION.md](../SOLUTION.md), section
   "The debrief (exercise 03)".
5. Related exercises:
   [exercise-02](../exercise-02/SOLUTION.md) (the rubric the
   debrief applies),
   [exercise-03](../exercise-03/SOLUTION.md) (the stakeholder
   map from which debrief attendees are drawn),
   [exercise-04](../exercise-04/SOLUTION.md) (the 90-day
   onboarding plan whose retrospectives close the loop back
   to this decision).

<sup>[1]</sup> NIST AI RMF 1.0's `GOVERN` and `MANAGE`
functions describe documented decision-making and ongoing
oversight across the AI system lifecycle. The hiring debrief is
a lightweight mechanism that implements those controls at the
hiring-decision altitude: the decision is documented, the
rationale is cited against a published rubric, dissent is
captured, and a post-hire retrospective closes the signal-to-
outcome loop.
