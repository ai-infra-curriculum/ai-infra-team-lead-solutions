# SOLUTION — exercise-03: Hiring and Onboarding Stakeholder Mapping

> Read this *after* attempting the exercise. The deliverable is a
> stakeholder map and a routing table showing *who to talk to
> about what* across the hiring and onboarding pipeline. The
> worked example is a labeled teaching scenario.

## 1. Solution overview

At the team-lead altitude, a hiring stakeholder map is not a
political org chart — it's a **routing table** for a pipeline
that touches many partners. For each stakeholder, the map
answers one question: when I need X, who do I talk to?

The module SOLUTION lays out four core stakeholder roles for the
hiring pipeline:

- **The recruiter** — the operational partner driving the pipeline.
- **The interviewers** — the team members running the loops.
- **HR / People ops** — legal compliance, comp, offer mechanics.
- **The manager chain** — budget and level approval.

Each gets a different relationship cadence and a different kind
of ask. The failure modes the module calls out drive the design
of the deliverable:

- Treating the recruiter as a vendor → transactional service,
  not a partnership.
- Going to HR for sourcing questions → wrong partner, slow.
- Going to the manager chain for every candidate → burns
  political capital, slows the pipeline.
- No interviewer training → the loop's quality degrades.

A strong submission produces (a) a named graph of hiring
stakeholders and the role each plays across hire and onboard,
and (b) a routing table mapping request types to the right first
contact.

This mapping implements the "roles and responsibilities"
clarity NIST AI RMF `GOVERN 2` names as a baseline for AI-system
accountability, applied upstream to the hiring process that
determines who holds those roles.<sup>[1]</sup>

## 2. Worked answer

> **Local exercise context (fictional).** Teams and names are
> labeled teaching placeholders.

### 2.1 The home team

**Team ML-Platform (home).**
Mission: production ML-platform infrastructure.
Lead: me (`lead-H`).
Open headcount this quarter: 2 (one senior, one mid).
Current team: 6 engineers.

### 2.2 Hiring stakeholders (the map)

**Recruiter (operational partner).**
- Primary: `recruiter-R` (dedicated to the ML-platform pillar).
- Backup: `recruiter-R2` (pillar-wide coverage).
- Owns: sourcing cadence, candidate experience, scheduling, offer
  negotiation mechanics, pipeline-health metrics.

**Interviewers (loop staff).**
- Trained: `eng-A`, `eng-B`, `eng-C`, `eng-D`, `eng-E`
  (team engineers trained on the rubric in
  [exercise-02](../exercise-02/SOLUTION.md)).
- Specialty: `eng-D` (ML-systems depth),
  `eng-E` (behavioral / collaboration).
- Shadow trainees: one engineer per quarter shadows before
  running a round solo.

**HR / People ops (compliance and mechanics).**
- Primary HRBP: `hrbp-H` (team-aligned).
- Comp partner: `comp-C`.
- Legal / employment: `legal-E` (per-offer, not per-candidate).

**Manager chain (budget and level).**
- My manager: `manager-M` (headcount approval, level approval
  for offer).
- Skip-level: `director-D` (budget envelope, cross-team
  reallocations).

**Onboarding partners (post-hire).**
- Buddy: assigned per hire from the team (mid-level peer).
- Mentor: assigned per hire (senior, often the buddy's L+1).
- IT / access: `it-ops` (laptop, accounts, access).
- First-project owner: whoever owns the roadmap slice the
  new hire joins.

The "onboarding partners" row is important: onboarding is a
stakeholder-dense activity even though no one in it is
transactional. Day-0 failures ("the laptop wasn't ready") are
near-universal when `it-ops` is not on the map.

### 2.3 The routing table

| I need... | First contact | Fallback | Notes |
|---|---|---|---|
| Open the role / post the req | `recruiter-R` | `hrbp-H` | Recruiter drives; HRBP only if recruiter unavailable |
| Sourcing adjustment (pipeline thin) | `recruiter-R` | `recruiter-R2` | Never through the manager chain |
| Candidate screen scheduling | `recruiter-R` | — | Scheduling is always recruiter-owned |
| Loop trainer assignment | me (hiring manager) | `eng-D` or `eng-E` | Training is a team-lead responsibility |
| Rubric calibration question | me (hiring manager) | senior interviewers in that signal | Not the recruiter |
| Comp range / offer letter | `comp-C` + `recruiter-R` | `hrbp-H` | Comp is always joint; never recruiter alone |
| Level escalation for an offer | `manager-M` | `director-D` only if `manager-M` blocked > 2 business days | Peer-manager first; escalate on budget, not emotion |
| Headcount increase mid-quarter | `manager-M` → `director-D` | — | Budget is explicit; never implicit |
| Candidate experience concern | `recruiter-R` | `hrbp-H` | Recruiter owns the experience |
| Legal question (visa, background, employment) | `legal-E` via `hrbp-H` | — | Never go direct to legal; route through HRBP |
| Day-0 setup (laptop, accounts, access) | `it-ops` | buddy escalates if blocked | Pre-start artifact, not day-of |
| First-project scoping for new hire | me + first-project owner | mentor | Covered in [exercise-04](../exercise-04/SOLUTION.md) |
| 30/60/90-day check-in cadence | me (1-1 owner) | mentor | Lead owns the ritual; mentor supports |
| Underperformance concern at 30 days | me | `hrbp-H` for a path conversation | Talk to the hire first; HR partner is support |

The table is what makes the map useful. The graph alone tells
you who exists; the table tells you who to talk to.

### 2.4 Decision rationale

**Why a routing table and not just a graph.**
The map's value is operational, not visual. A pretty org chart
on a slide doesn't answer "the pipeline is thin, who do I ping
right now?" The routing table does.

**Why the recruiter is the primary partner, not HR.**
The module SOLUTION is explicit: the recruiter is the operational
partner and HR is the compliance partner. Confusing the two
produces slow pipelines and legal surprises. Sourcing adjustments,
scheduling, candidate experience, and pipeline health all route
to the recruiter first.

**Why "first contact" and "fallback" separately.**
A hiring pipeline has partner-dependent latency. `recruiter-R`
being on PTO cannot stall the pipeline for a week; the fallback
column is what survives absence. Separating the two makes the
absence plan explicit.

**Why the manager chain is explicit about budget vs level.**
`manager-M` approves levels on offers; `director-D` approves the
headcount envelope. Going to the director for an individual
offer-level question wastes political capital; going to the
manager for a headcount increase without pre-aligning with the
director leaves them blindsided. Naming which goes where
prevents both.

**Why IT / access is on the map.**
Day-0 setup is the most common failure mode in onboarding. A
new hire who arrives to a locked laptop loses two days of
momentum on week one — the exact week when early momentum is
most load-bearing. `it-ops` is a stakeholder even when the
relationship is bureaucratic.

**Why buddy and mentor are listed separately.**
The buddy is the hire's peer for day-to-day questions; the
mentor is the career-level partner. Collapsing them onto one
person overloads that person and gives the new hire no backup if
the relationship doesn't click. The module SOLUTION flags
"underweighting the buddy / mentor selection" as a common
failure.

**Why 30/60/90-day check-ins route to the team-lead, not the
mentor.** The check-in is a management ritual, not a mentorship
activity. A mentor can observe; only the lead can act on what
the check-in surfaces (pace change, scope adjustment, support
increase).

## Implementation

To produce a submission that matches the worked answer above:

1. **List your home team.** Lead, headcount this quarter, team
   size. This anchors the rest of the map.
2. **Enumerate the four hiring-stakeholder rows.** Recruiter,
   interviewers, HR / people ops, manager chain. One line per
   role, with named primary and (where applicable) backup.
3. **Add an onboarding-partners row.** Buddy, mentor, IT /
   access, first-project owner. These are often missing from
   maps that only cover the hiring pipeline.
4. **Build the routing table.** At minimum ten rows covering:
   open role, sourcing, scheduling, rubric calibration, comp,
   level escalation, headcount increase, candidate experience,
   legal, day-0 setup, first project, check-in cadence.
5. **Fill first-contact and fallback separately.** The columns
   must be distinct. If first-contact and fallback are the
   same, the row has no fallback plan.
6. **Validate the split.** No row routes sourcing through HR;
   no row routes compliance through the recruiter; no row
   escalates skip-level without going through the peer-manager
   first; no row routes day-0 setup to the hiring manager.
7. **Reality-check against three recent hires.** Pick three
   loops you ran last quarter. If the table does not match where
   you routed the asks, fix the table (or the habit — but write
   down which).

## 3. Validation steps

Self-check before submission:

- [ ] Every hiring stakeholder row has a named primary and (where
      applicable) backup.
- [ ] The map includes onboarding partners (buddy, mentor, IT,
      first-project owner) — not just hiring partners.
- [ ] The routing table has at least 10 rows covering: role open,
      sourcing, scheduling, rubric calibration, comp, level
      escalation, headcount increase, candidate experience, legal,
      day-0 setup, first project, check-in cadence.
- [ ] For each row, the first contact is distinct from the
      fallback.
- [ ] Sourcing / scheduling / candidate experience route to the
      recruiter, not HR.
- [ ] Compliance / employment questions route through the HRBP,
      not direct to legal.
- [ ] Level escalation uses the peer-manager layer before the
      director.
- [ ] Day-0 setup is routed to IT / access, not the hiring
      manager.

Then validate the map against reality: pick three real hires
you've recently run; does the routing table match where you
actually routed the asks? Where it doesn't match, one of the two
is wrong — either your routing habit, or the table.

## 4. Rubric / review checklist

Scored 0–2 per dimension. Passing bar: 10/14.

| # | Dimension | 0 | 1 | 2 |
|---|---|---|---|---|
| 1 | Completeness of hiring stakeholders | Missing a core row | 3 of 4 core rows | 4 of 4 core rows (recruiter, interviewers, HR, manager chain) |
| 2 | Onboarding partners included | Absent | Buddy or mentor only | Buddy + mentor + IT + first-project owner |
| 3 | Routing table coverage | < 6 rows | 6–9 rows | ≥ 10 rows covering key categories |
| 4 | First-contact / fallback split | Not present | Present but inconsistent | Consistent with named fallbacks |
| 5 | Recruiter-vs-HR split | Confused | Partial | Consistent: ops to recruiter, compliance to HR |
| 6 | Escalation through peer-manager | Missing | Implicit | Explicit in table |
| 7 | Day-0 setup routed to IT | Missing | Mentioned | Named owner with pre-start timing |

Additional reviewer flags:

- **Map omits IT / access.** Flag for revision — the module
  SOLUTION's "no buddy, no first project" family of failures
  starts here.
- **Routing table treats the recruiter as a scheduler only.**
  Signals the recruiter has been positioned as a vendor; the
  module SOLUTION calls this out explicitly.
- **Routing table that always routes to the hiring manager.**
  Burns the lead and slows the pipeline; the recruiter is the
  operational partner for ~70% of the rows.
- **No routing table at all, just a graph.** The graph is
  decoration without the table.

## 5. Common mistakes

- **Treating the map as an org chart.** It is a routing table.
  Org charts are for HR; routing tables are for the pipeline.
- **Omitting onboarding partners.** Hiring without onboarding
  partners mapped is the setup for day-0 failures. IT, buddy,
  mentor, and first-project owner all belong on the map.
- **Routing everything to the recruiter or everything to HR.**
  The recruiter is operational; HR is compliance and
  mechanics. Collapse the two and the pipeline either stalls
  on compliance or gets non-compliant.
- **Vendor framing of the recruiter.** "I file tickets and
  they get them done" is not a partnership. The recruiter is a
  peer in the pipeline; invest in the relationship.
- **Escalating straight to directors on offer-level questions.**
  Peer-managers approve levels; directors approve envelopes.
  Pre-aligned manager-level conversations get offers approved;
  director-first conversations burn capital.
- **No interviewer training plan.** Loops degrade. The map
  should name trained interviewers and shadow trainees.
- **No day-0 pre-start plan.** Setup is a pre-start activity,
  not day-of. The routing table should name the pre-start
  timing explicitly.
- **One-time mapping.** The map needs the same review cadence
  as the rubric (see [exercise-02](../exercise-02/SOLUTION.md)).
  People change teams; recruiters change pillars.

## 6. References

1. NIST AI Risk Management Framework (AI RMF 1.0) — `GOVERN 1`
   (integration of legal/compliance/oversight) and `GOVERN 2`
   (roles and responsibilities). The hiring stakeholder map
   operationalizes both: who the hiring pipeline accountable
   to, and how compliance partners integrate.
   <https://www.nist.gov/itl/ai-risk-management-framework>
2. OWASP Machine Learning Security Top 10 —
   <https://owasp.org/www-project-machine-learning-security-top-10/>.
   Named here because the compliance partner on an ML-platform
   hire routes questions about adversarial-ML risks and
   responsible-ML practices through HRBP → legal.
3. MITRE ATLAS — <https://atlas.mitre.org/>. Same rationale:
   adversarial-ML threats shape the role scope the recruiter
   sources against.
4. Module SOLUTION: [../SOLUTION.md](../SOLUTION.md), section
   "Stakeholder mapping (exercise 04): the hiring partners".
5. Related exercises:
   [exercise-02](../exercise-02/SOLUTION.md) (the rubric whose
   interviewers appear on this map),
   [exercise-04](../exercise-04/SOLUTION.md) (the 90-day
   onboarding plan the onboarding partners execute),
   [exercise-05](../exercise-05/SOLUTION.md) (the debrief
   where interviewers converge on a decision).

<sup>[1]</sup> The hiring stakeholder map is a team-lead-altitude
concretization of the governance roles and oversight
integration NIST AI RMF `GOVERN 1`/`GOVERN 2` describe applied
upstream: the pipeline that produces the roles the governance
framework names. The framework prescribes the control
objective; this exercise teaches one practical artifact that
meets it.
