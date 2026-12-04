# SOLUTION — exercise-04: 90-Day Onboarding Roadmap

> Read this *after* attempting the exercise. The deliverable is a
> 90-day onboarding roadmap that makes the new hire's path to
> productive ownership visible to the hire, the team, and the
> team-lead. The worked example is a labeled teaching scenario.

## 1. Solution overview

The onboarding roadmap turns "we hired someone" into a dated,
shared artifact that the hire, their buddy, their mentor, and the
team-lead all work from. The module SOLUTION emphasizes three
properties:

- **Explicit milestones across the full 90 days** — not just
  week 1. The module names 60–90 days as the time to productive
  ownership; the roadmap must reach that horizon.
- **Named support roles** — buddy, mentor, first-project
  owner. Without named roles, the plan is an aspiration.
- **Scheduled check-ins** — above and beyond normal 1-1s —
  so struggle surfaces while it is still cheap to address.

A strong submission produces a table that the new hire could
read on day 0 and understand what the next quarter looks like.
The team-lead should be able to point to it in week 5 and say
"we are on this row."

## 2. Worked answer

> **Local exercise context (fictional).** Role, team, and dates
> are a labeled teaching example; `W1`–`W12` are abstract weeks,
> not a specific calendar.

### 2.1 The onboarding roadmap

Scope: **Team ML-Platform** hires **new-hire-N** (senior
engineer, L5). Role covers feature-serving infrastructure.

| Week | Milestones (new-hire owned) | Team / buddy / mentor owned | Checkpoint | Status |
|---|---|---|---|---|
| W1 | Accounts, laptop, access verified by EOD day 1. First trivial PR merged by EOD W1 (docs typo, dep bump, or test rename). Read: team README, roadmap, on-call doc. | Buddy introduced day 1. Mentor introduced by day 2. First-project scoping meeting by day 3. | **EOD W1: first PR merged + onboarding checklist signed off** | Planned |
| W2–W3 | Pair on real work with buddy. Read the two systems the first project touches. Draft a one-page "what I think the first project is" doc. | Buddy pairs ≥ 3 sessions / week. Mentor reviews the one-page doc. Lead confirms project scope. | **End W3: first-project scope confirmed in writing** | Planned |
| W4 | First small PR on the first project. First 1-1 retrospective: how is onboarding going so far? | Lead runs the W4 retrospective (30 min, dedicated). Mentor available for shadow of first on-call rotation (optional). | **End W4: W4 retrospective completed; onboarding plan adjusted if needed** | Planned |
| W5–W8 | Own a bounded slice of the first project end-to-end: design, build, ship to staging. Attend cross-team review as observer. Join on-call shadow rotation. | Buddy shifts to async availability (less pairing, more review). Mentor begins career-level 1-1 cadence. | **End W8: bounded slice shipped to staging; new hire presents at team demo** | Planned |
| W9–W12 | Ship the first-project slice to production. Pick up one standing team rotation (code review, on-call primary, or similar). Begin owning a workstream end-to-end. | Lead confirms rotation readiness. Buddy relationship transitions to normal team collaboration. Mentor continues. | **End W12 (day 90): first production ship + one standing rotation + 90-day retrospective completed** | Planned |

### 2.2 How to read the table

- **Each row has a named checkpoint.** The checkpoint is the
  single artifact or event the team-lead will verify that week.
  A row without a checkpoint is a wish, not a milestone.
- **Rows carry a status column.** "Planned / On track / At risk
  / Slipped" tracked in a shared doc with the new hire. "At
  risk" triggers a check-in with the lead; "Slipped" triggers
  a replan — the plan adjusts, not the hire.
- **Support roles appear on every row.** Buddy, mentor,
  first-project owner. The module SOLUTION names "no buddy"
  and "first project too large" as the two most common
  failures; the plan addresses both by assignment, not by
  hope.
- **Trivial first PR is intentional.** The W1 first-PR
  milestone is deliberately trivial (docs, dep, test). Its job
  is to confirm the toolchain works, not to produce value.

### 2.3 Decision rationale

**Why 90 days, not 30.** The module SOLUTION is explicit: new
hires take 60–90 days to reach productivity. A 30-day plan
treats onboarding as a sprint, which is the module's most-named
failure. Planning to day 90 forces explicit milestones for
weeks 5–12, which is where "integrated into team rotations"
actually happens.

**Why a trivial first PR in week 1.** The first PR exists to
prove the toolchain is working end-to-end (repo access, build,
tests, CI, code review, merge). If it slips past week 1, the
onboarding is already behind — but the cause is usually `it-ops`
or access, not the hire. Catching that early is half the point
of the W1 milestone.

**Why a bounded, recoverable first project.** The module
SOLUTION's common failure #2 for onboarding is "first project
too large." A new senior hire whose first project is "redesign
the serving tier" fails publicly. A first project scoped to a
shippable slice in 4–8 weeks succeeds publicly and builds
momentum. Aim for recoverable scope — work that can be rolled
back without blast radius.

**Why dedicated buddy and mentor, not one person.**
The buddy is the day-to-day peer; the mentor is the career-level
partner. One person wearing both hats either over-invests and
burns out or under-invests and leaves the hire underserved. The
module SOLUTION flags "underweighting the buddy / mentor
selection" as a common failure.

**Why the W4 retrospective is dedicated and separate from the
normal 1-1.** A 1-1 four weeks in is still inside the honeymoon
period; the hire has not yet accumulated the specific
frustrations that a dedicated retrospective surfaces. Scheduling
a separate 30-minute W4 retro with a clear prompt ("what has
worked, what has not, what do you need") breaks the honeymoon
frame.

**Why presenting at a team demo at W8.** The demo is a social
contract: it makes the new hire's work visible to the full team
and binds them into the team's rhythm. Without a visible
milestone at W8, the hire can slip quietly; with one, slip is
seen and supported.

**Why on-call shadow before on-call primary.** The on-call
rotation is where a new hire can do the most damage
(production incidents) and the most learning. Shadowing first
makes the primary rotation safe when it arrives at W9–W12.

**Why one standing rotation at day 90, not two.** Day 90 is
"integrated into team rotations" (plural *rotations* is the
multi-quarter target), but asking for both code-review and
on-call primary at day 90 is too much. Pick one; add the second
at day 180.

### 2.4 How this slots into the team's operational rhythm

The onboarding roadmap is not a parallel system — it plugs into
the team's existing rituals:

- The W4 and W12 retrospectives are standing team-lead rituals
  (see `mod-701-team-operations`), applied to the hire.
- The W8 demo is the normal team demo cadence; the hire joins
  it.
- The on-call shadow is the team's normal shadow process; the
  hire enters it at W5 instead of at hire-month-3 default.
- The stakeholder partners (buddy, mentor, IT, first-project
  owner) are the ones mapped in
  [exercise-03](../exercise-03/SOLUTION.md).

This avoids the single most common drift: onboarding plans that
run as a side system until the hire "graduates," at which point
they have to learn the team's actual rituals from scratch.

## Implementation

To produce a submission that matches the worked answer above:

1. **Scope the roadmap to one hire and one role.** Multi-hire
   or role-generic roadmaps belong in the team playbook, not in
   an individual onboarding plan. The plan should be re-usable
   as a template but written against a specific hire.
2. **Draft the weekly grid.** W1, W2–W3, W4, W5–W8, W9–W12.
   Each row has: new-hire milestones, team-owned support, a
   named checkpoint, a status.
3. **Name a checkpoint per row.** A checkpoint is a verifiable
   artifact or event (`"first PR merged"`, `"scope confirmed in
   writing"`), not a feeling (`"settled in"`).
4. **Name all support roles upfront.** Buddy, mentor,
   first-project owner. Named people (or named roles), one each.
   Collapsing roles onto one person is a smell.
5. **Make the first PR trivial.** Day-1 goal is to prove the
   toolchain works. Resist the urge to make it meaningful; its
   job is pass/fail of the dev environment.
6. **Scope the first project as recoverable.** 4–8 weeks of
   bounded work with limited blast radius. Shippable to
   staging, then production. "Redesign the serving tier" is not
   a first project.
7. **Add the W4 and W12 retrospectives explicitly.** Separate
   from normal 1-1s. The W4 retro is the most important
   check-in a new hire gets; do not merge it into the 1-1
   agenda.
8. **Include on-call shadow before on-call primary.** Shadow in
   the W5–W8 block; primary no earlier than W9–W12 and only
   after the lead confirms readiness.
9. **Status column is live.** `Planned / On track / At risk /
   Slipped`. Shared doc; lead and hire both edit it.
10. **Get the new hire to sign off on the plan by end of W1.**
    A plan the hire has not read is a plan the hire cannot use.

## 3. Validation steps

Self-check before submission:

- [ ] The roadmap covers the full 90 days, not just week 1.
- [ ] Each row has a named checkpoint (verifiable artifact or
      event).
- [ ] Buddy, mentor, and first-project owner are all named.
- [ ] The first PR is scheduled for W1 and is deliberately
      trivial.
- [ ] The first project is scoped to 4–8 weeks of recoverable
      work.
- [ ] W4 and W12 retrospectives are scheduled as dedicated
      sessions, not merged into 1-1s.
- [ ] On-call shadow precedes on-call primary; readiness is
      confirmed by the lead.
- [ ] Status column is live and shared with the new hire.
- [ ] The plan is reviewed with the new hire by end of W1.

Hand the plan to a peer who has onboarded into the team recently
and ask: "If you had read this on day 0, would you know what to
do each week?" A good plan makes the answer immediate. A weak
plan requires private conversation to fill in gaps.

## 4. Rubric / review checklist

Scored 0–2 per dimension. Passing bar: 10/14.

| # | Dimension | 0 | 1 | 2 |
|---|---|---|---|---|
| 1 | Coverage | Week 1 only | W1 + W2–W4 | Full 90 days with a close-out |
| 2 | Checkpoints per row | Missing | Vague ("settled in") | Named verifiable artifact or event |
| 3 | Support roles | Unassigned | Buddy only | Buddy + mentor + first-project owner |
| 4 | First project scope | Too large / unscoped | Scoped but large | 4–8 weeks, recoverable, shippable |
| 5 | Retrospectives | None | 1-1 mentions | Dedicated W4 + W12 retros |
| 6 | On-call progression | Primary immediately / none | Mentioned | Shadow before primary, lead-confirmed |
| 7 | Status tracking | None | Static plan | Live status column, hire has edit access |

Reviewer flags:

- **"First PR: implement the feature."** W1 should not be
  high-stakes. The first PR is a toolchain test.
- **No W4 retrospective.** The most important check-in a new
  hire gets; its absence is a rubric-level failure.
- **One person named as both buddy and mentor.** Possible, but
  flagged — the module SOLUTION recommends separating the
  roles, and single-point-of-support is a well-known failure
  mode.
- **No status column.** The plan is a snapshot, not an
  operational artifact; flag for revision.
- **First project is "learn the codebase."** That's a reading
  list, not a project. Projects ship.

## 5. Common mistakes

- **Planning only the first week.** Onboarding runs 90 days;
  plans that end at W1 abandon the hire exactly when they most
  need structure (W5–W8, when the "new hire" grace period
  ends and real expectations arrive).
- **No buddy.** The hire has no one to ask small questions and
  saves them up for the 1-1, where they feel heavier than
  they are. Module SOLUTION names this explicitly.
- **First project too large.** The hire is set up to fail
  publicly. Scope is a leadership responsibility, not a
  demonstration of trust.
- **Unscoped "settle in" period.** "Take a few weeks to get
  comfortable" is a plan with no checkpoints and no accountability
  on either side. Use a bounded first-PR milestone instead.
- **Written plan that isn't followed.** The plan needs
  ownership (lead) and visibility (status column). A plan no
  one references in W5 is a plan that did not exist.
- **No 90-day retrospective.** Day 90 is the single highest-
  value time for honest feedback in both directions. Missing
  the retro misses the window.
- **On-call primary in month one.** Puts the hire into
  high-stakes production work before they understand the
  system. Shadow first, primary later, lead-confirmed.
- **Plan written by the lead, never shared with the hire.** The
  hire cannot use a plan they have not read. Share by end of
  W1.
- **Treating onboarding as separate from the team's rituals.**
  The 90-day plan plugs into existing rituals (demos, 1-1s,
  retros), not a side system. See
  `mod-701-team-operations` for the rituals this plan plugs
  into.

## 6. References

1. NIST AI Risk Management Framework (AI RMF 1.0) — `GOVERN 2`
   on accountability structures, roles, and responsibilities.
   The 90-day plan assigns ownership for the new hire's path
   to productivity; those assignments operationalize the
   control at the team-lead altitude.
   <https://www.nist.gov/itl/ai-risk-management-framework>
2. OWASP Machine Learning Security Top 10 —
   <https://owasp.org/www-project-machine-learning-security-top-10/>.
   Named here because the first project for an ML-platform
   hire should surface the adversarial-ML and model-risk
   topics the hire will encounter in production.
3. MITRE ATLAS — <https://atlas.mitre.org/>. Same rationale:
   on-call readiness for an ML-infra engineer includes
   threat-awareness that this framework catalogs.
4. Module SOLUTION: [../SOLUTION.md](../SOLUTION.md), section
   "The 90-day onboarding plan (exercise 05)".
5. Related exercises:
   [exercise-02](../exercise-02/SOLUTION.md) (the rubric this
   plan catches hires against at 6 and 12 months),
   [exercise-03](../exercise-03/SOLUTION.md) (the stakeholder
   map that supplies buddy, mentor, and IT),
   [exercise-05](../exercise-05/SOLUTION.md) (the debrief
   whose uncertainty the onboarding plan is partly designed to
   catch).
