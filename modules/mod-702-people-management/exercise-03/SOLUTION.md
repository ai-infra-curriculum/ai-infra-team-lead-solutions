# exercise-03 — Stakeholder Mapping & Influence Plan (Solution)

> Reference solution for the learning exercise
> `lessons/mod-702-people-management/exercises/exercise-03-stakeholder-mapping.md`
> in `ai-infra-team-lead-learning`. Attempt the exercise before reading this.

## 1. Solution overview

The exercise asks the learner to produce a **stakeholder map plus a
90-day influence plan** for a real or hypothetical people-management
initiative. The deliverable is a table or diagram (the map) and a
short engagement plan (the influence moves over 90 days).

In this module, "stakeholder mapping" is not about product consumers
or dependency teams (that is the shape in `mod-701-team-operations
exercise-03`). Here it is about the **people network around a
people-management initiative** — sponsors, supporters, neutrals,
blockers — and the discipline of naming what each of them wants, what
they need from the lead, and what the lead's next concrete influence
move is.

The module-level discussion (see
`modules/mod-702-people-management/SOLUTION.md` — "Performance
management (exercise 04)" and "The career conversation (exercise 05)")
flags that people-management work almost always has multiple
stakeholders: the report themselves, the lead, the lead's manager, HR,
sometimes peer managers, sometimes a skip-level sponsor. A stakeholder
map is how the lead avoids being surprised by any of them.

A successful map + plan does four things:

1. Names every stakeholder as a **person or named role**, not an
   abstraction.
2. Classifies each stakeholder by **posture** (sponsor / supporter /
   neutral / blocker) and by **what they need** from the lead.
3. Translates each row into a **concrete next influence move** with
   a channel and a cadence.
4. Converts the above into a **90-day engagement plan** with named
   milestones.

The worked example continues the fictional **"InferEdge" team** from
exercises 01 and 02. The initiative is specific: **initiating a
documented, co-created performance improvement plan for E5**, whose
performance has been drifting since early Q3. It is local exercise
context (not a real person) and is labeled as such.

## 2. Implementation — InferEdge E5 improvement-plan stakeholder map

> *Fictional initiative used as worked-example context.*
> **Initiative:** Co-create and manage a documented 90-day
> performance improvement plan for E5.
> **Lead:** InferEdge team lead.
> **Horizon:** 90 days from kickoff.

### 2.1 Axes

Stakeholders are classified on two axes:

- **Posture** — sponsor (actively wants this to succeed), supporter
  (will help if asked), neutral (indifferent, but can be swung),
  blocker (currently opposed or doubtful).
- **Role** — report (subject of the plan), inward (my team),
  upward (management chain), lateral (peer managers,
  tech leads), outward (HR, legal/compliance, skip-level).

### 2.2 The map

| Stakeholder | Role | Posture | Motivation | What they need from me | My next influence move | Cadence |
|---|---|---|---|---|---|---|
| E5 | Report | Neutral → Supporter | Keep the job; grow; be treated fairly | A fair, specific, co-created plan; weekly follow-through; no surprises | Schedule the kickoff 1-on-1 with a written draft they can edit; plan v1 co-signed by end of week 2 | Weekly 1-on-1 + biweekly dedicated plan check |
| Director (lead's manager) | Upward | Sponsor | Team stability; no HR surprises; fair process | Honest early flag; evidence of documented process; a specific ask | Share memo (see exercise-02) at this week's 1-on-1; agree on escalation trigger | Weekly 1-on-1 |
| HR partner | Outward | Supporter | Legally defensible process; documentation; equity | Draft plan + documentation sample; monthly touchpoint | Email with a 1-pager and a 30-min review on the calendar | 1 h / month during the plan |
| Tech lead (InferEdge) | Inward | Neutral → Supporter | Team velocity; project delivery | Explicit guidance on what to delegate to E5 vs reassign; honesty about the plan existing | Private 1-on-1 this week: explain the frame (plan exists, is confidential, work reassignment will happen) | Biweekly during the plan |
| Peer engineers (E2, E3, E4, E6) | Inward | Neutral | Fair treatment; not being asked to cover unlimited slack | A credible frame (no gossip, no stigma) and rebalanced workload they can see | Rebalance assignments at next sprint planning; do not share the plan's existence; model equanimity | Observed through sprint rituals |
| Skip-level (VP engineering) | Upward | Neutral | No surprises; fair process | A heads-up before any escalation step | Written note once plan is signed; update if posture changes | At quarter boundary, or on escalation |
| Legal / Compliance (AI governance) | Outward | Neutral | Nothing specifically; alerts only if the plan interacts with AI-regulated work | A proactive flag if E5's responsibilities shift in a way that affects AI RMF *Govern* accountabilities | Note in the plan: if role scope changes, loop in before the next regulated launch | On-demand only |
| Previous manager (if E5 is a transfer) | Lateral | Neutral | Not appear to have missed signals | A respectful early conversation; permission to share prior 1-on-1 notes | 30-min private conversation this week; verify history | Once, during setup |

### 2.3 Posture map (summary)

- **Sponsors (1):** Director. The relationship is the lead's safety
  net; feed it early and often.
- **Supporters (1 established, 2 possible):** HR partner now;
  tech lead and E5 can move from neutral to supporter if the plan
  is run with care.
- **Neutrals (3):** Peer engineers, skip-level, legal/compliance.
  Keep them informed to the extent they need; do not overshare.
- **Blockers (0 identified).** If a blocker emerges, most likely it
  will be E5 themselves losing trust in the process; the biweekly
  dedicated plan check is designed to catch that drift early.

### 2.4 90-day engagement plan

| Day | Milestone | Owner | What good looks like |
|---|---|---|---|
| D-3 | Share current-state memo with director (exercise-02); align on escalation trigger | Lead | Director signs off on approach; no new scope added |
| D0 | Private conversation with tech lead; private conversation with previous manager (if applicable) | Lead | Both have context; no surprise handoffs mid-plan |
| D1 | Kickoff 1-on-1 with E5: share draft plan; co-edit for specifics | Lead + E5 | E5 leaves with v0 and homework to redline before D5 |
| D5 | Plan v1 co-signed; 30-min HR partner review completed | Lead + E5 + HR | Plan is specific, has objective milestones, has weekly checks |
| D7 | Written note to skip-level with 3 lines of context | Lead | Skip-level is not surprised later |
| D7–D30 | Weekly 1-on-1 (report-driven) + biweekly dedicated plan check | Lead + E5 | Visible progress or visible lack; no silent weeks |
| D30 | 30-day plan review: progress, re-scope if needed, re-commit | Lead + E5 | Documented update; HR partner notified |
| D30 | Rebalance team workload — publicly, via sprint planning, not as a sidebar | Lead + Tech lead | Peer engineers see the rebalance as normal planning |
| D45 | HR partner mid-plan touchpoint | Lead + HR | Documentation quality verified; mid-plan signal shared |
| D60 | 60-day plan review | Lead + E5 | Decision: on track, course-correct, or begin pre-escalation conversation |
| D75 | Director update (written, 3–5 lines) | Lead | Director has the real signal before the quarter close |
| D90 | Plan closeout: pass, extend, or escalate; documented decision; career-path next step named either way | Lead + E5 + HR | Outcome decided with evidence, not vibes |

### 2.5 Influence moves — notes

- **Report (E5).** The strongest influence move is *showing* up:
  not cancelling the 1-on-1, not pulling feedback at the review,
  not surprising at the 60-day mark. Grove's dictum — the manager
  is there to learn, then coach — is the default stance.
- **Director.** Warm them up before the ask. By the time the plan
  is written, they should already know the shape.
- **HR partner.** Treat them as a design partner, not a gatekeeper.
  Share the plan draft, not the signed version.
- **Tech lead.** Hardest to get right. They need enough context to
  rebalance work without inheriting the plan's substance. Short
  private conversation; "the plan exists; here's what changes for
  you" is the entire script.
- **Peer engineers.** Do not share the plan. Do share the workload
  rebalance. Model equanimity; team rumors are more corrosive than
  the underlying issue.
- **Skip-level and legal.** Minimal-viable touchpoint. Overreach
  here looks political.

## 3. Validation steps

Before submitting, the learner should verify:

1. **Named stakeholders.** Every row names a role or a person. "The
   org" is not a stakeholder.
2. **Posture classified.** Every row has sponsor / supporter /
   neutral / blocker. "Neutral" is used when it is actually
   neutral, not as a cop-out.
3. **Motivation stated.** Every row has a one-line read on what the
   stakeholder actually wants. If the lead cannot name it, they are
   guessing.
4. **Bidirectional needs.** Every row names *what they need from me*
   and implicitly *what I need from them*. One-way rows are a smell.
5. **Concrete next move.** Every row has a next influence move with
   a channel, not "engage them more."
6. **90-day plan has milestones, not activities.** Each milestone is
   observable: a signed plan, a review completed, a workload
   rebalance landed.
7. **Confidentiality boundaries honored.** The plan explicitly does
   not share the performance plan with peer engineers.
   Stakeholder maps that leak private performance context to the
   whole team are a serious failure mode.
8. **AI-governance touchpoint present.** If the subject's role
   affects AI-regulated work, legal/compliance is on the map with
   an on-demand channel aligned to the NIST AI RMF *Govern*
   function. Not every people-management initiative needs this row,
   but if it is absent for a role that governs AI launches, the
   map is incomplete.
9. **Blockers acknowledged.** Either a named blocker, or an
   explicit "none identified; most likely future blocker is X" note.
10. **Map fits on a page** and plan fits on a second page.

## 4. Rubric / review checklist

Score each row 0 / 1 / 2 (missing / partial / strong). Passing
map + plan: ≥ 12/18 with no zeros on rows 1, 2, 5, 7.

| # | Criterion | 0 | 1 | 2 |
|---|---|---|---|---|
| 1 | Named stakeholders | Abstract groups only | Mostly named | Named role or person for every row |
| 2 | Posture classified | Missing | Posture set | Posture + a one-line motivation |
| 3 | Bidirectional needs | One-way | Partial | Every row names needs both directions |
| 4 | Next influence move | "Engage" | Direction set | Specific move with channel and cadence |
| 5 | 90-day plan milestones | Activities only | Mix | Observable milestones at D0, D30, D60, D90 at minimum |
| 6 | Confidentiality respected | Plan shared broadly | Partial | Private performance info kept private; workload rebalance surfaced |
| 7 | AI-governance row (if applicable) | Missing | Mentioned | Legal/compliance row with on-demand channel tied to NIST AI RMF |
| 8 | Blockers named or explicitly absent | Unstated | Partial | Named blocker or named most-likely-future blocker |
| 9 | Format discipline | Narrative only | Partial table | Full stakeholder map + 90-day plan on 2 pages |

## 5. Common mistakes

- **"Peer engineers want to know what's happening."** They do not
  need the performance plan's substance. They need the lead to
  rebalance workload and model equanimity. Oversharing is a
  management failure.
- **No HR partner on the map.** The lead decides to run the
  improvement plan solo; later, HR is asked to validate the
  documentation and finds gaps. Add HR as a design partner from
  day 1.
- **Director surprised at the 60-day mark.** The director should
  have been warm on this from week 1. Weekly 1-on-1s with the
  manager are the channel.
- **Treating the report as a passive subject.** The map must name
  what the report wants (growth, fairness, not being surprised).
  Plans delivered to passive reports fail to get buy-in; see the
  module SOLUTION.md's note on co-creation.
- **Overreach to the skip-level.** Weekly VP notes read as
  political. Minimal-viable touchpoint — written note at signing,
  update on escalation.
- **Legal/compliance ignored for AI-infra roles.** When the report
  is accountable for an AI launch (NIST AI RMF *Govern* function),
  a role-scope change that affects regulated work requires a
  proactive loop-in. Silent plans here create audit risk.
- **Posture frozen in time.** Postures move. The map is a snapshot
  and needs a monthly re-check. A blocker today may be a supporter
  by day 60.
- **Plan reads as activities, not outcomes.** "Have a conversation
  with HR" is not a milestone. "HR partner signs off on plan v1"
  is.

## 6. References

- Andrew S. Grove. *High Output Management*. Vintage edition, 1995.
  Framing for the manager-report relationship and for weekly
  check-ins.
- Camille Fournier. *The Manager's Path*. O'Reilly, 2017. Framing
  for performance plans, HR partnership, and skip-level signals.
- Lara Hogan. *Resilient Management*. A Book Apart, 2019. Framing
  for stakeholder care-work.
- NIST. *AI Risk Management Framework (AI RMF 1.0)*. NIST AI 100-1,
  January 2023. The *Govern* function's workforce dimension
  underwrites the legal/compliance row for AI-accountable roles.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- MITRE ATLAS. <https://atlas.mitre.org/>
- OWASP Machine Learning Security Top 10.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- Module overview: `modules/mod-702-people-management/SOLUTION.md`
  (sections "Performance management (exercise 04)", "The career
  conversation (exercise 05)", and "Common mistakes graders see").
- Companion exercises: `modules/mod-701-team-operations/exercise-03`
  (stakeholder mapping at the team-operations level), this
  module's exercise-02 (the memo that informs the director as a
  sponsor on this map), this module's exercise-04 (the roadmap into
  which the 90-day plan feeds).
