# exercise-01 — People Management Case Study (Solution)

> Reference solution for the learning exercise
> `lessons/mod-702-people-management/exercises/exercise-01-case-study.md`
> in `ai-infra-team-lead-learning`. Attempt the exercise before reading this.

## 1. Solution overview

The exercise asks the learner to pick a **documented people-management
pattern** (not a slogan, not a vendor pitch), reconstruct how it works,
and reason about where it transfers to an AI infra team and where it
breaks. The output is a short written case study.

People management, unlike most engineering work, has a thin layer of
observable behavior and a thick layer of context underneath. A good
case study resists the temptation to extract a "recipe" and instead
reconstructs the shape of the practice as a set of **conditioned
habits** — rituals that work because they interact with other rituals
and with the structural conditions of the team.

A successful case study does four things:

1. Names the pattern concretely and cites where it is documented.
2. Describes the pattern as a *system of habits* — what the manager
   actually does, how often, with what inputs and outputs — not just a
   slogan or a principle.
3. Identifies the structural conditions that made the pattern work
   in its original setting (team size, maturity, product cadence,
   incident load, hiring pipeline).
4. Assesses transfer to an AI infra context: what maps, what breaks,
   what must be added back in to meet the team's governance and
   on-call realities.

The underlying skill the exercise trains is **structural reading of
management practice**: seeing a habit not as "what good managers do"
but as a habit that depends on preconditions and that pays a cost if
those preconditions do not hold.

## 2. Implementation — worked answer

The worked example below uses Andy Grove's **1-on-1 supervision
practice** from *High Output Management* (chapter on supervision),
Doubleday, 1983; revised Vintage edition 1995. It is a widely cited
and extensively documented practice. The same shape of analysis
applies to any documented people-management pattern the learner
picks (e.g., a published feedback framework, a published performance
management rubric, a published career-conversation guide).

The worked example continues the fictional **"InferEdge" team** from
`mod-701-team-operations` solutions: a 6-person AI infra team owning
a low-latency inference gateway. It is local exercise context (not a
real team) and is labeled as such.

### 2.1 The practice as a system of habits

Grove's 1-on-1, read as a system rather than a tip:

| Element | Grove's 1-on-1 |
|---|---|
| Purpose | Mutual teaching: the manager learns what is actually happening; the report is coached. |
| Cadence | Weekly to monthly, set by the maturity of the report and the pace of the work. |
| Duration | ~60 minutes (Grove's number). The weight signals that the ritual matters. |
| Agenda ownership | The *report* drives the agenda. The manager prepares but does not dominate. |
| Preparation | Both sides prepare; the report writes an outline in advance. |
| Note-taking | Live notes, shared or reconciled, so follow-ups are not lost. |
| Content | Report's issues first; coaching, feedback, and career threads woven in; status last. |
| Follow-up | Every 1-on-1 produces action items that reappear in the next one. |

Grove is explicit that the 1-on-1 is *not* a status update. Status is
cheaper in writing. The 1-on-1 is the setting for things that email
does not carry: judgment calls, half-formed worries, feedback with
nuance, and the manager's chance to hear what a report has not yet put
into words.

### 2.2 Why the practice works at Intel (Grove's setting)

- **Co-located, high-trust, high-maturity engineering org.** Meeting
  live weekly is cheap; the norms of candor are already present.
- **Stable team composition.** A manager typically has 6–10 direct
  reports for years, so the compounding value of the ritual accrues.
- **Clear product cadence.** Fabrication and shipping cycles give
  the 1-on-1 natural rhythm checkpoints.
- **Low-interrupt incident load for Grove's own reports.** The
  ritual's 60-minute weight is sustainable because the manager is not
  being paged every third day.
- **Grove, the CEO, publicly backs the practice.** Cultural
  permission to spend an hour weekly per report comes from the top.

### 2.3 Transfer to an AI infra team

Where Grove's 1-on-1 maps directly to InferEdge:

- **Agenda ownership by the report.** This is universal. The AI
  infra team lead does not need to know the status in real time; they
  need to know what the report is worried about. Report-first agendas
  are the right default regardless of discipline.
- **Feedback integrated into the ritual.** "Feedback withheld is
  feedback denied" (see the module SOLUTION.md). Grove's practice of
  surfacing feedback in the 1-on-1 instead of saving it for a review
  cycle transfers unchanged.
- **Note discipline.** For AI infra team leads whose 1-on-1 notes
  will one day feed a performance case or an HR conversation, the
  habit of taking private notes is non-negotiable.

Where the practice breaks and must be adapted:

- **60 minutes is longer than a modern AI infra team lead can
  sustain weekly.** With 5–6 reports plus on-call, cross-team
  coordination, and governance work, a one-hour weekly 1-on-1 per
  report plus prep exceeds the reasonable manager-time budget. The
  working default in the module SOLUTION.md is 30 minutes weekly,
  with a longer monthly "career" conversation. Grove's 60 minutes is
  structurally correct for a stable org with few reports and low
  interrupt load; shorten with intent, not by default.
- **On-call interacts with the ritual.** On weeks when a report is
  primary on-call during a SEV-1 incident, a 1-on-1 scheduled at the
  wrong time is either cancelled or pollutes the agenda with
  incident triage. The adaptation is to **reschedule, not cancel**,
  and to add a short "post-incident" 1-on-1 when a report has just
  rotated off a hard on-call shift. Hogan's *Resilient Management*
  frames this as "care work" that compounds.
- **Remote or hybrid teams change the texture of the ritual.**
  Video 1-on-1s lose some of the silence and body language that
  makes Grove's practice work. The adaptation is to leave longer
  silences, write more down, and schedule one quarterly in-person
  (where feasible) specifically for career and growth conversations.
- **AI-governance context creates new 1-on-1 content.** For teams
  whose work falls under the NIST AI Risk Management Framework
  (AI RMF 1.0, 2023), the *Govern* function's workforce dimension
  (roles, accountability, training) is partly executed in the 1-on-1:
  checking whether a report understands their decision authority for
  AI-affecting work, or whether they need training on new governance
  requirements. This is *added* to Grove, not substituted for.
- **Security incident fallout.** When a MITRE ATLAS-class incident
  (e.g., prompt injection, model extraction, data poisoning) has
  just occurred, the 1-on-1 in the following week often needs a
  structured "how did you experience this" prompt. Grove's generic
  "what's on your mind" works less well right after a hard incident
  than an explicit prompt does.

### 2.4 Conclusion of the case study

Grove's 1-on-1 transfers almost entirely to an AI infra team at the
level of *principles* — report-driven agenda, mutual teaching,
feedback inside the ritual, documented follow-ups — and partially at
the level of *mechanics* — duration, frequency, and content require
adaptation to on-call load, team scale, remote or hybrid context, and
AI-governance expectations. The right adoption is not "do what
Grove said" but a hybrid: Grove's structure and norms, a 30-minute
weekly cadence with a longer monthly career slot, an explicit
reschedule policy for on-call weeks, and an added governance-and-
training thread that reflects the team's NIST AI RMF obligations.

## 3. Validation steps

A learner (or grader) can self-check a case study by answering:

1. Can I point to the **primary source** that documents this
   practice, rather than a blog summary of it? (If no, re-read the
   source.)
2. Could a new team lead **reconstruct the ritual** from my write-up
   without re-reading the source?
3. Have I named at least **three structural preconditions** that
   held in the original setting (team size, maturity, product
   cadence, incident load, leadership backing)?
4. For each precondition, have I checked whether it holds for an
   AI infra team?
5. Have I identified at least one **AI-infra-specific adaptation**
   (on-call, governance, security incident fallout, remote/hybrid
   format) that the source practice does not cover?
6. Does my recommendation end with a **concrete adoption plan**
   (what to adopt, what to modify, what to add), not a verdict?
7. Is the case study tied to at least one of the module's
   non-negotiables (1-on-1s as the highest-leverage ritual;
   feedback withheld is feedback denied; career conversations are
   separate from performance conversations; performance management
   requires documentation)?

If every answer is yes and the case study fits on 2–3 pages, it is
ready for review.

## 4. Rubric / review checklist

Graders score each row 0 / 1 / 2 (missing / present / strong). A
passing case study scores ≥ 8/12 with no zeros on rows 1–4.

| # | Criterion | 0 | 1 | 2 |
|---|---|---|---|---|
| 1 | Source identified and cited | No source or only a secondhand blog | Primary source cited | Primary source cited plus a second corroborating source |
| 2 | Practice described as a system | Slogan-level summary | Habits and cadence enumerated | Habits, cadence, inputs, outputs, and follow-up all enumerated |
| 3 | Structural preconditions named | None | 1–2 preconditions | ≥ 3 preconditions, each tied to a habit in the practice |
| 4 | Transfer analysis to AI infra | Hand-wave | At least one specific mismatch | Mismatches tied to on-call, AI governance, or remote/hybrid format |
| 5 | Concrete adoption plan | Verdict only | General recommendation | What to adopt / modify / add, each with a reason |
| 6 | Length and clarity | > 5 pages or incoherent | Readable, 3–5 pages | Tight, 2–3 pages, grader could hand to a new lead |

## 5. Common mistakes

- **Cargo-culting the most-cited practice.** "We'll do 1-on-1s like
  Google does." The published pattern is a shadow of the full
  practice; the preconditions that made it work are rarely in the
  blog post. Case studies that stop at the slogan miss the shape.
- **Treating the practice as complete.** Every management pattern
  leaves things out. Grove's 1-on-1 does not cover on-call
  rescheduling, AI-governance threads, or performance documentation
  carryover. A good case study names what the pattern omits.
- **Confusing success at the origin with transferability.** "It
  worked for Grove at Intel" is not evidence it will work for a
  6-person AI infra team on a hybrid schedule. Preconditions matter.
- **Verdicts instead of adoption plans.** "This would not work for
  us" is not actionable. Name what *would* adapt, under what
  conditions.
- **Picking a story, not a practice.** "A manager turned around a
  struggling engineer" is a story; "a performance-management rubric
  with weekly check-ins and documented milestones" is a practice.
  Case studies about stories are harder to transfer because the
  mechanism is implicit.
- **No reference to AI-infra-specific context.** For AI infra team
  leads, a people-management case study that does not touch on-call
  load, incident-driven stress, or AI-governance workforce
  expectations is incomplete. Reference the NIST AI RMF *Govern*
  function's workforce dimension where relevant.

## 6. References

- Andrew S. Grove. *High Output Management*. Vintage edition, 1995
  (originally 1983). Chapter on supervision / 1-on-1s is the
  primary source for the worked example.
- Camille Fournier. *The Manager's Path*. O'Reilly, 2017. Chapters on
  managing people and running 1-on-1s offer a practitioner
  adaptation of Grove's practice.
- Lara Hogan. *Resilient Management*. A Book Apart, 2019. Frames
  people-management work as compounding care.
- NIST. *AI Risk Management Framework (AI RMF 1.0)*. NIST AI 100-1,
  January 2023 — the *Govern* function's workforce and
  accountability dimensions are directly relevant.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- MITRE ATLAS (Adversarial Threat Landscape for Artificial-Intelligence
  Systems) — relevant to the "post-incident 1-on-1" adaptation.
  <https://atlas.mitre.org/>
- OWASP Machine Learning Security Top 10.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- Module overview: `modules/mod-702-people-management/SOLUTION.md`
  (sections "What this module is really teaching", "Case study
  (exercise 01)", and "Common mistakes graders see").
- Companion exercise: `modules/mod-701-team-operations/exercise-01`
  parallels this analysis at the operating-pattern level.
