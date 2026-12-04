# exercise-02 — People-Management Strategy Memo (Solution)

> Reference solution for the learning exercise
> `lessons/mod-702-people-management/exercises/exercise-02-strategy-memo.md`
> in `ai-infra-team-lead-learning`. Attempt the exercise before reading this.

## 1. Solution overview

The exercise asks the learner to write a **one-page strategy memo**
to their director (or CTO, for a small company) on the state of their
team's people-management practice and what they are proposing to
change. The deliverable is deliberately short — a one-pager — so it
forces the lead to make a thesis, not a status dump.

The memo shape (from the exercise):

- **TL;DR** (3 bullets).
- **Current state** — what's working, what's broken.
- **Recommended direction** (1–2 paragraphs).
- **Investment ask** (time, headcount, dollars, timeline).
- **Risks + mitigations** (3 bullets).

A strategy memo is not a to-do list. It names the thesis the lead is
willing to defend, shows that the lead has looked at the current
state honestly, and asks for a specific investment. The module-level
discussion (see `modules/mod-702-people-management/SOLUTION.md` —
"What this module is really teaching") lists the five non-negotiables
of people management; a good memo ties its ask to one or more of
them.

The worked example continues the fictional **"InferEdge" team** from
`mod-701-team-operations` solutions and from exercise-01: a 6-person
AI infra team owning a low-latency inference gateway. It is local
exercise context (not a real team) and is labeled as such.

## 2. Implementation — "InferEdge" people-management memo

> *Fictional team used as worked-example context.*
> **From:** InferEdge team lead
> **To:** Director of AI Platform
> **Date:** 2026-10-01 (quarter boundary)
> **Subject:** InferEdge people practice — current state and ask

### TL;DR

- **Weekly 1-on-1s are in place for all 6 reports, but feedback is
  being withheld**: no report has received substantive corrective
  feedback in the past quarter, despite two incidents that produced
  it. This is the biggest risk to team health.
- **Career conversations have slipped** to perf-review cadence
  (twice a year). We will fix this by moving to a 4–6-week dedicated
  slot, separated from weekly 1-on-1s.
- **Asking for 4 hours of my calendar per week** (reallocated from
  cross-team meetings I will push back on) and **one HR partner hour
  per month** for performance-documentation review. No headcount ask
  this cycle.

### Current state

**Working:**

- Weekly 30-minute 1-on-1s with all 6 reports; cancellation rate
  below 10 %; agendas report-driven.
- 1-on-1 notes kept in a private per-report doc; follow-ups reviewed
  at the start of each meeting.
- The team operating doc (exercise-02 of mod-701) names the 1-on-1
  cadence as a team ritual, so new hires know what to expect.

**Broken (ordered by severity):**

1. **Feedback is being withheld.** Two incidents in the last quarter
   — a near-miss deployment that bypassed the design-review gate,
   and a disrespectful code-review exchange — produced no
   corrective feedback in the 1-on-1 that followed. The reports in
   both cases have not had the conversation they need. I know this
   because I checked my own notes.
2. **Career conversations have compressed into perf review.**
   Reports are being told "here's the feedback for the cycle" rather
   than "here's where you want to go and what the next step looks
   like." Two reports (E2 and E4) are visibly growth-stalled.
3. **Performance documentation is thin.** For the one report whose
   performance has drifted (E5, visible since early Q3), I have
   notes but have not written a documented, co-created improvement
   plan. If this escalates to HR, I do not have a record that would
   support a fair process.
4. **Skip-level signal is weak.** You have met my reports twice this
   year, both times at celebrations. The signal reports read is
   that skip-levels only happen for good news.

### Recommended direction

Treat the next quarter as a **people-practice reset** anchored to
the module's non-negotiables (see
`modules/mod-702-people-management/SOLUTION.md`): 1-on-1s do the
weekly work, feedback is delivered in the 1-on-1 following the event
(not at perf review), career conversations are a separate,
4–6-weekly ritual, and performance management is documented in real
time rather than reconstructed under pressure.

Concretely, I will (a) resume on-the-event feedback starting with the
two overdue conversations this week, (b) schedule a 45-minute
dedicated career slot every 4 weeks per report in addition to the
weekly 1-on-1, (c) begin a documented, co-created performance plan
with E5 by end of month, with HR partner review, and (d) propose a
quarterly skip-level cadence for you with all 6 reports, not tied to
celebrations.

### Investment ask

- **My calendar:** ~4 hours/week shifted from cross-team coordination
  meetings I will attend asynchronously instead, into career
  conversations and feedback preparation. Net-zero to total hours.
- **HR partner:** 1 hour / month to review the E5 performance plan
  and documentation quality.
- **Director time:** 1 hour / quarter skip-level with each of 6
  reports (6 hours total; rotate across the quarter so it does not
  land as one burdensome day).
- **No headcount, no budget.** This is habits and calendar, not
  dollars.

### Risks + mitigations

- **E5 performance plan may not land as fair.** *Mitigation:*
  co-create the plan with E5; HR partner reviews before delivery;
  milestones have objective acceptance criteria; weekly check-ins
  keep the plan live, not surprise-unveiled.
- **Feedback may land harder than intended on reports who have not
  had corrective feedback in months.** *Mitigation:* use a documented
  framework (SBI or similar) — specific moment, observable
  behavior, impact, ask — in writing in the 1-on-1 agenda the day
  before. No surprise feedback.
- **Skip-levels reinforced as "meetings with the director,"
  overloading your calendar.** *Mitigation:* 30 min each,
  director-driven agenda, time-boxed; if the signal dilutes we move
  to twice a year.

> End of memo. Target length: one page when rendered.

## 3. Validation steps

Before submitting, the learner should verify:

1. **Thesis.** The TL;DR carries a defensible thesis, not a status
   summary. A reader can tell what the lead believes and is willing
   to act on.
2. **Honest current state.** "Broken" is non-empty and specific. If
   the lead's team is actually new, surface specific transition
   risks instead.
3. **Non-negotiables covered.** At least three of the module's
   non-negotiables (weekly 1-on-1s, feedback in the 1-on-1,
   career-separate-from-performance, documented performance
   management, feedback-withheld-is-feedback-denied) are explicitly
   named.
4. **Ask is specific and bounded.** Not "more support" but hours,
   HR partner time, skip-level cadence, or headcount — with
   numbers.
5. **Each broken item has a concrete first step.** No item is left
   as "we should think about this."
6. **Risks are honest.** At least one risk that is uncomfortable to
   write down. All-green memos signal that the lead has not
   stress-tested the plan.
7. **Length.** One page when rendered (≤ ~500 words of body). If it
   does not fit, the thesis is probably wrong.
8. **AI-infra context.** The memo references at least one AI-infra
   people-management specific — on-call cadence, incident fallout
   on reports, NIST AI RMF *Govern* function workforce dimension,
   or hiring-pipeline considerations from `mod-705`.

## 4. Rubric / review checklist

Score each row 0 / 1 / 2 (missing / partial / strong). Passing
memo: ≥ 10/16 with no zeros on rows 1, 2, 4.

| # | Criterion | 0 | 1 | 2 |
|---|---|---|---|---|
| 1 | TL;DR carries a thesis | Status summary | One assertion | 3 bullets, each a defensible assertion |
| 2 | Current state honest | All-green | Mix | Specific "broken" items with evidence |
| 3 | Non-negotiables named | None | 1–2 | 3+ of the module's non-negotiables cited |
| 4 | Ask specific and bounded | "More support" | General direction | Hours/HR/skip-level with numbers and no scope creep |
| 5 | Each broken item has a first step | Missing | Vague | Concrete first action per item with named owner |
| 6 | Risks + mitigations | ≤ 1 | 2 | 3, each with a mitigation |
| 7 | AI-infra context | Missing | Mentioned | Tied to a specific AI-infra people-management reality |
| 8 | One-page discipline | > 2 pages | ~1.5 pages | One page, scannable, no filler |

## 5. Common mistakes

- **Memo as status update.** Three paragraphs on what the team
  shipped, no thesis. The director already has this from the
  roadmap review (see `exercise-05`). The memo exists to make an
  ask.
- **Over-ask.** Headcount, budget, and schedule changes in the same
  memo. Pick the smallest ask that unblocks the thesis.
- **No "broken" column.** Every people-management memo has a
  broken column. If it is empty, the lead has not looked hard
  enough; see the module's "Common mistakes graders see".
- **Vague risks.** "We may not have time." Vague risks are
  non-mitigable. Be specific.
- **Career conversations buried in weekly 1-on-1s.** The module
  SOLUTION.md specifically separates them: a strategy memo that
  silently conflates them replicates the problem.
- **No documentation discipline for performance management.** A
  memo that commits to an improvement plan without a documentation
  mechanism is proposing a conversation, not a plan.
- **Ignoring AI-infra specifics.** For AI infra team leads, the
  people-management memo that silently treats on-call load, AI
  governance workforce requirements, or model-security incident
  fallout as absent is leaving the team's real stressors out of the
  strategy.

## 6. References

- Andrew S. Grove. *High Output Management*. Vintage edition, 1995.
  Chapter on supervision — basis for the weekly 1-on-1 design.
- Camille Fournier. *The Manager's Path*. O'Reilly, 2017. Framework
  for performance conversations, career ladders, and
  documentation discipline.
- Lara Hogan. *Resilient Management*. A Book Apart, 2019. Basis for
  separating care-work from status-work.
- NIST. *AI Risk Management Framework (AI RMF 1.0)*. NIST AI 100-1,
  January 2023. The *Govern* function's workforce and
  accountability dimensions underwrite why a people-practice reset
  is on the critical path for an AI-infra team.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- MITRE ATLAS. <https://atlas.mitre.org/>
- OWASP Machine Learning Security Top 10.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- Module overview: `modules/mod-702-people-management/SOLUTION.md`
  (sections "What this module is really teaching", "The 1-1
  (exercise 02): the foundational ritual", and "Common mistakes
  graders see").
- Companion exercises in this module: exercise-03 (stakeholder map
  — the "director" and "HR partner" in the ask are rows on that
  map), exercise-04 (roadmap for the people-practice reset as a
  3-year arc), exercise-05 (presentation of this strategy to a
  broader audience).
