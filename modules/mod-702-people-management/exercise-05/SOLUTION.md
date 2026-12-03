# exercise-05 — People-Management Leadership Presentation (Solution)

> Reference solution for the learning exercise
> `lessons/mod-702-people-management/exercises/exercise-05-presentation.md`
> in `ai-infra-team-lead-learning`. Attempt the exercise before reading this.

## 1. Solution overview

The exercise asks the learner to prepare a **10-slide deck** on their
team's people-management practice for a leadership audience
(director + VP, or equivalent). The exercise prompt is explicit about
the structure:

- Slide 1: TL;DR
- Slides 2–7: situation, choices, recommendation
- Slide 8: investment ask
- Slide 9: risks
- Slide 10: discussion / next-step ask

The structure is borrowed from the senior-architect leadership
exercise set; at team-lead altitude it is adapted downward — the
audience is the director rather than a board, and the content is
the lead's own people practice rather than an enterprise
transformation. The "so what?" peer-review test applies at every
slide: a slide a VP cannot act on in 10 seconds has failed.

A people-management presentation is *not* a performance update. It
is the lead's account of how they are building a durable team
practice, what is working, what is at risk, and what the audience is
being asked to do. The lead's job is to make the ask the loudest
line in the deck.

The worked example continues the fictional **"InferEdge" team** from
exercises 01–04 and is labeled as local exercise context. It is
presented as a written pre-read whose slide beats are called out in
headings; the pre-read is what circulates 24 hours in advance of the
meeting.

## 2. Implementation — InferEdge people-practice leadership review

> *Fictional team used as worked-example context.*
> **Audience:** Director + VP (sitting in).
> **Horizon:** Year 1 end-of-cycle (month 12).
> **Format:** 10-slide deck, delivered as a 2-page written pre-read
> 24 hours ahead; meeting is 25 minutes.

### Slide 1 — TL;DR (one slide the audience could stop reading at)

- **Foundation is in.** Weekly 1-on-1s, timely feedback, separated
  career conversations, and documented performance management are
  running across all 8 reports after Year 1.
- **Phase 2 scale-out is on track.** 2 hires onboarded with 30/60/90
  plans; 1 promotion decision landed with external-visible evidence;
  peer feedback cadence installed.
- **One risk, one ask.** Risk: the lead's calendar at 8 reports is
  at the ceiling; the next hire without tech-lead promotion will
  degrade the practice. Ask: approve tech-lead promotion for E2 in
  Q1 of Year 2.

### Slide 2 — Situation at Year 0

- Team of 6; weekly 1-on-1s present but feedback withheld.
- Career conversations conflated with perf review.
- No documented performance plan for the one drifting report.
- Director / skip-level signal weak; reports read skip-levels as
  only-for-good-news.

(Cites the strategy memo from exercise-02 as the baseline document.)

### Slide 3 — Choices made at the start of Year 1

- Treat **habits**, not policy, as the deliverable. The non-
  negotiables (weekly 1-on-1s, timely feedback, career separate
  from performance, documentation) are the thing; everything else
  is in service.
- Run the one active performance plan (E5) **in-band**, co-created
  and HR-partnered, rather than escalating directly.
- Instrument the practice with **externally verifiable metrics**:
  cancellation rates, feedback-event counts, career-direction
  statements, improvement-plan outcomes.
- Explicitly **not do**: a company-wide people-ops rework, a full
  career-ladder rewrite, a competency rubric overhaul. Out of
  altitude for a team lead.

### Slide 4 — What shipped (12 months)

| Area | Outcome | Metric |
|---|---|---|
| 1-on-1s | 8 reports, 30 min weekly, cancellation ≤ 8 % | Calendar + notes |
| Feedback | SBI framework adopted; every report has had ≥ 1 corrective + ≥ 1 positive piece this year | Feedback log |
| Career | 45-min career conversation every 4–6 weeks per report; every report can state next direction | Career-doc |
| Performance management | E5 improvement plan run to closeout (pass); documented; HR-reviewed | Signed plan |
| Hiring & onboarding | 2 hires; both at 90-day productive state; onboarding buddy pairing in place | 30/60/90 checkpoints |
| Promotion | 1 promotion case (E2 → senior) in review; external-visible evidence present | Promo packet |
| Skip-level | Quarterly 30-min skip-level with every report; stigma around skip-levels dissolved | Director's calendar |

### Slide 5 — What worked (and is cheap to keep)

- **Feedback within 7 days** of the triggering event. Cheap once
  the habit is in; earlier the conversation, less weight it carries.
- **Career conversation as a separate slot.** Reports articulate
  direction more clearly when it is not sharing time with status.
- **Documentation habit for all reports, not just those at risk.**
  Eliminates the "we only document when there's a problem" signal.
- **In-band E5 improvement plan.** Avoided HR escalation; E5
  ended the year meeting bar with a documented turnaround path.

### Slide 6 — What's harder than expected

- **Lead's calendar at 8 reports is at the ceiling.** 7 h / week on
  direct people practice is sustainable; any additional load
  (cross-team, incident spike) comes out of 1-on-1 quality.
- **Peer feedback cadence is slower to install** than planned.
  Written peer feedback happens; the lead still produces 65 % of
  the feedback events. Target was 50 %. Year 2 will push this
  harder with named mentorship pairings.
- **AI-security incident fallout.** Two SEV-2 incidents (both
  within OWASP ML Top 10 scope: prompt injection shadow-test; a
  model abuse false positive) produced real stress on reports.
  Post-incident 1-on-1s worked; the generic weekly 1-on-1 did not
  carry the weight by itself.

### Slide 7 — Recommendation for Year 2

Take the practice to Phase 2 → Year 2 of the roadmap (see
exercise-04):

- **Promote E2 to tech lead** in Q1 of Year 2. Unblocks the lead's
  calendar; gives E2 the stretch they have earned; creates a
  second pole for technical decisions and peer feedback.
- **Install mentorship pairings** (3 senior ↔ mid pairs by month 15).
- **Treat every SEV-1 / SEV-2 post-mortem as a growth event** —
  include a named growth insight per postmortem, feeding career
  conversations. Aligns to NIST AI RMF *Manage* function.
- **Hold the line on non-negotiables.** No Year 2 initiative
  justifies cancelling a 1-on-1.

### Slide 8 — Investment ask

- **Approve E2 tech-lead promotion in Q1 of Year 2** — the single
  biggest ask. External-visible evidence is in the promo packet;
  requires director signoff per the company's promotion process.
- **Director time** continues at quarterly skip-level cadence
  (rotated), ~6 h / quarter across the team. No increase.
- **HR partner** continues at ~1 h / month during active plans.
- **Optional:** $3k / quarter management coach for the lead. Not
  required; declined if budget pressure elsewhere.
- **Not asked:** headcount (Year 2 plan absorbs natural growth to
  10 only after the tech-lead promotion lands).

### Slide 9 — Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Tech-lead promotion not approved by Q1 of Year 2 | Low → Medium | Year-2 roadmap slips; lead's calendar degrades 1-on-1 quality | This ask, explicit, with evidence; alternative: hold hiring at 8 until approved |
| Peer feedback cadence does not reach 50 % by mid-Year 2 | Medium | Lead remains the single source of feedback → fragility | Mentorship pairings start Q1; lead publicly writes a peer feedback piece quarterly to model the habit |
| AI-security incident load spikes (ATLAS AML.T0043 class) | Medium | Reports' stress load spikes; career conversations slip | Post-incident 1-on-1 ritual already in place; add explicit "did you need backup last week" prompt |
| E5 plateaus post-improvement-plan | Low → Medium | Next-step career conversation needs to be honest about lateral vs. upward | Career conversation scheduled month 13 with a specific "where does this go next" prompt |

### Slide 10 — Discussion / next-step ask

Specifically asked of the director and VP in the meeting:

1. **Decision on E2 tech-lead promotion by end of Q1 Year 2.**
2. **Sign off on the Year 2 roadmap** (shared as exercise-04
   artifact in the appendix).
3. **Agree on an escalation signal**: at what point does the lead's
   calendar being over-committed trigger a conversation with the
   director, rather than the lead silently degrading practice
   quality?

Not asked (explicit):
- Headcount increase beyond the already-approved hiring plan.
- Policy change in the company-wide promotion or performance
  process.

### Appendix (linked in the pre-read, not spoken)

- Year 1 metrics dashboard (actual values for every metric on
  slide 4).
- Exercise-04 roadmap artifact.
- Exercise-03 stakeholder map (how the audience is being engaged).
- Last two postmortems with growth-insight sections.
- E2 promotion packet.

> End of deck. Target: 10 slides, delivered as a 2-page written
> pre-read circulated ≥ 24 hours ahead.

## 3. Validation steps

Before presenting, the learner should verify:

1. **TL;DR is a thesis, not a summary.** A reader who stops at
   slide 1 should know the ask.
2. **Shipped section has numbers, not adjectives.** Every item has
   a metric or a dashboard link. "Significant progress" is not a
   result.
3. **"Harder than expected" is honest.** At least one named thing
   that did not go as planned. All-green decks produce the wrong
   signal.
4. **Recommendation is bounded.** It names what to do and what
   explicitly to *not* do. An unbounded recommendation is a
   wish list.
5. **Ask is specific and actionable.** A named decision with a
   named deadline. "More support" is not an ask.
6. **AI-specific framing is load-bearing, not decorative.** Risks
   and shipped items that touch model behavior, data, or AI
   security reference NIST AI RMF functions, OWASP ML Top 10
   items, or MITRE ATLAS tactics where they actually bear on the
   recommendation. Decorative references do not count.
7. **Alignment with the roadmap (exercise-04).** Every shipped
   item maps to a Phase 1 or Phase 2 deliverable; every ask maps
   to a Year 2 or Year 3 phase.
8. **Alignment with the stakeholder map (exercise-03).** The
   director and VP are the sponsors; the deck is calibrated to
   their motivations.
9. **Pre-read discipline.** 2-page written pre-read circulated at
   least 24 hours ahead; the meeting is for discussion, not for
   first exposure.
10. **"So what?" at every slide.** The peer-review test: for each
    slide, the reader should know what to do with the information
    on it. Slides that fail the test are cut or merged.

## 4. Rubric / review checklist

Score each row 0 / 1 / 2 (missing / partial / strong). Passing
deck: ≥ 14/20 with no zeros on rows 1, 2, 4, 5.

| # | Criterion | 0 | 1 | 2 |
|---|---|---|---|---|
| 1 | TL;DR carries a thesis | Status summary | One assertion | 3 bullets, each a defensible assertion including the ask |
| 2 | Shipped section with metrics | Narrative | Mix | Every item has a metric or dashboard link |
| 3 | What's harder than expected | Missing or all-green | Mentioned | ≥ 2 specific items with evidence |
| 4 | Recommendation bounded | Unbounded | Partial | Named to-do's *and* explicit not-do's |
| 5 | Ask specific and actionable | "More support" | Named ask | Named ask + deadline + decision maker |
| 6 | AI-specific framing | Missing | Mentioned | NIST AI RMF / OWASP ML / MITRE ATLAS tags where load-bearing |
| 7 | Alignment with roadmap (exercise-04) | Disconnected | Mostly | Every item maps to a phase; mismatches explained |
| 8 | Alignment with stakeholder map (exercise-03) | Disconnected | Mostly | Deck is tailored to the sponsors' motivations |
| 9 | Length & format | > 15 slides | ~12 slides | 10 slides, 2-page pre-read |
| 10 | Pre-read discipline | Introduced in meeting | < 24 h ahead | Circulated ≥ 24 h ahead with linked appendix |

## 5. Common mistakes

- **Status update disguised as a deck.** 10 slides of what the lead
  did; no ask. Leadership's time is for unblocking; if nothing is
  asked, the meeting should not have happened.
- **Metrics-free "shipped" section.** "People practice is going
  well" is a vibe, not a result. Cancellation rate, feedback
  events, promotion decisions — numbers.
- **All-green risks.** The risk slide is where the lead's
  credibility is built. "No risks" reads as "the lead has not
  looked."
- **Over-ask.** Promotion, headcount, budget, and policy change in
  the same deck. Pick the one ask that unblocks the thesis.
- **Decorative AI-governance references.** A single bullet point
  "aligned to NIST AI RMF" that does not change any recommendation
  is theater. Reference frameworks where they actually bear.
- **Unaligned with the roadmap and stakeholder map.** The deck
  reads as a one-off; audience wonders what the lead has been
  planning the rest of the year.
- **Dense, lead-optimized slides.** Internal acronyms and charts
  the VP cannot parse in 10 seconds. If slide 1 does not tell a
  skim reader the state of the team and the ask, the deck has
  failed.
- **Private performance context on the slides.** Named performance
  plans or individual-level negative content do not belong in a
  leadership deck. Aggregate or anonymize.
- **Deck without a pre-read.** Leadership meets the material for
  the first time in the room. That wastes 25 minutes on explanation
  the pre-read would have absorbed.

## 6. References

- Andrew S. Grove. *High Output Management*. Vintage edition, 1995.
  Framing for the lead's role in building compounding management
  rituals.
- Camille Fournier. *The Manager's Path*. O'Reilly, 2017. Framing
  for promotion cases, performance plans, and the lead-director
  relationship.
- Lara Hogan. *Resilient Management*. A Book Apart, 2019. Framing
  for sustainable practice and leadership communication.
- NIST. *AI Risk Management Framework (AI RMF 1.0)*. NIST AI 100-1,
  January 2023. *Govern*, *Manage*, and *Measure* functions
  underwrite the AI-specific reporting dimensions of a team-lead
  people-practice review.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- MITRE ATLAS. <https://atlas.mitre.org/>
- OWASP Machine Learning Security Top 10.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- Module overview: `modules/mod-702-people-management/SOLUTION.md`
  (sections "What this module is really teaching", "Performance
  management (exercise 04)", "The career conversation (exercise
  05)", and "Common mistakes graders see").
- Companion exercises in this module: exercise-02 (strategy memo,
  which supplies the Year-0 situation), exercise-03 (stakeholder
  map, which calibrates the audience), exercise-04 (roadmap, which
  this deck reports against).
- Related companion: `modules/mod-701-team-operations/exercise-05`
  (the team-operations review, same deck shape, different content).
