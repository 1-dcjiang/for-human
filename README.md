# FH-1.0 (Draft) — For Human

**Proposed draft v0.5. Unfinished, unreviewed, no badge, no registry, no certification. This is not legal advice. Do not rely on this draft as the basis for legal, safety, or business decisions.**

> For Human asks when the demands of human progress might justify special treatment within the Open Source Definition. Its starting commitments are human welfare, dignity, agency, and broadly shared public benefit. Advance exclusions and use restrictions are possible exceptions to evaluate under strict conditions, not the goal.

## Status

FH is an early-stage reform proposal and design framework, and a request for criticism. It is not a license, a legal standard, an ethical certification, or a finished definition.

Draft v0.4 deliberately reframes the project. Earlier drafts focused too heavily on exclusion procedures. Those procedures may be useful in some circumstances, but procedural compliance does not establish that a work benefits people.

Draft v0.5 names the party this draft excludes — Anthropic, PBC — and puts it under a **special condition**: excluded now, with an end date shown as **TBD** and the termination clause **not triggered**. The exclusion may change in future by published amendment. It is not called permanent, and it is not called recognized.

No author can make a work beneficial to humanity merely by attaching the FH name to it. An FH-related claim should remain open to evidence, disagreement, and revision.

## Why this exists

Publicly available source can support learning, inspection, reuse, and accountability. Public availability alone, however, does not show who benefits, who bears the risks, or whether foreseeable harms have been addressed.

Authors sometimes add restrictions to publicly available works. Some restrictions target particular people or organizations; others limit fields of use. Calling a restriction “behavior-based” does not change its practical effect. FH aims to make these choices more explicit and open to challenge, rather than hiding them behind a new label.

FH was prompted partly by discussions about identity-based exclusion, including `MITNC-1.0`, but its purpose is broader than responding to any one license, organization, or technology. FH does not judge the legitimacy of `MITNC-1.0` itself. Its focus is the broader problem that public availability and human benefit are often conflated, and whether a demonstrated human-benefit purpose should ever receive special treatment within the Open Source Definition (OSD).

FH explicitly seeks such special treatment, including a narrowly bounded ability to exclude specific individuals or organizations in advance when the requirements in H3 are met. This is a reform proposal: it is not a claim that the current OSD already contains a human-benefit or human-progress exception, nor that an author's declaration of good intent or a public accusation should be sufficient to obtain one.

## What “For Human” means

“For Human” means **for the benefit of people and in support of human progress**. It does not mean “humans-only,” and it is not inherently anti-AI. Human progress is not equated with greater technical capability or commercial growth; it must be assessed through human welfare, dignity, agency, and public benefit.

The people affected by a work may include those who never choose to use it. Benefits and harms may also be distributed unevenly. A statement that a work is “good for humanity” is therefore the beginning of an argument, not evidence that the argument has been won.

Good intentions, public source code, a TDM reservation, and an appeal procedure are not, by themselves, proof of human benefit.

## What FH is

FH currently consists of:

- a proposal for narrowly defined human-benefit exceptions within the OSD, including limited advance exclusions under H3;
- three exclusion tracks — recognized (H3), declared (H3b), and special condition (H3c) — and one exclusion of its own on the third track;
- a purpose-centered vocabulary for discussing source-available works;
- a set of design commitments;
- a Human Impact Statement for making claims and uncertainties visible;
- optional implementation patterns that authors may adapt when appropriate; and
- a list of unresolved problems that should not be hidden by a badge or checklist.

## What FH is not

FH is not:

- a claim that the current Open Source Definition already provides special treatment for human-benefit claims;
- a license that grants or removes legal rights by itself;
- a certification that a work is ethical, safe, or beneficial;
- a finding by any institution, and no determination it states should be cited as one;
- permission to exclude people based on nationality, ethnicity, religion, political views, gender, or similar group characteristics;
- a substitute for technical safeguards, institutional governance, democratic decision-making, or professional legal advice; or
- a claim that one author can decide what is good for everyone.

## Design commitments

These commitments are a basis for criticism and iteration, not a scoring system for moral worth.

### H1 — Purpose before mechanism

State the intended human benefit before choosing restrictions or enforcement tools. Identify the people and communities expected to benefit, including people who may be affected without using the work directly.

Every substantial restriction should have a stated relationship to that purpose. “Because the rules say so” is not a sufficient explanation.

### H2 — Public inspectability

Publish the complete materials needed to inspect and modify the work, without fees, mandatory registration, or discretionary approval. If only part of a work is available, describe that limitation plainly.

Public inspectability supports scrutiny, but it does not guarantee accountability, safety, or shared benefit.

### H3 — Equal treatment by default; narrowly recognized advance exclusions

Every person and organization should receive the same initial access and license offer unless a specific advance exclusion satisfies every requirement in this commitment. FH may permit an advance exclusion only of specifically identified individuals or organizations. It must never be used to exclude people based on nationality, ethnicity, religion, political views, gender, or similar group characteristics.

An advance exclusion must satisfy all of the following:

- **Human-progress ground.** The reason is concrete conduct that seriously undermines human welfare, dignity, agency, public benefit, or progress—not identity, belief, lawful competition, criticism, or the author's commercial interest.
- **Publicly recognized grounds.** The grounds are supported by broad and documented agreement among multiple independent, credible, and publicly accessible sources or institutions. The relevant findings and reasoning must be available for inspection. “Publicly recognized” does not mean social-media popularity, a vote, an author's assertion, or repeated but unverified allegations.
- **Named and bounded target.** The exclusion names the specific individual or organization and defines its scope. It does not automatically extend to employees, users, customers, affiliates, or unrelated third parties unless the actual license separately and explicitly justifies such coverage.
- **Necessity and proportionality.** The exclusion is directly connected to the stated human-progress purpose, and no narrower measure would adequately address the harm.
- **Review and correction.** The exclusion has a stated review date, is withdrawn when its grounds no longer hold, and provides a realistic way to submit corrections or appeal where feasible and safe.

No person or organization is inherently or permanently “recognized” as an exclusion target. Recognition attaches to a named party only in relation to specific public grounds and evidence, remains contestable, and must be reassessed. FH itself does not confer public recognition, and nothing FH states about a party may be cited as recognition by anyone else.

An advance exclusion remains an identity-based exclusion even when its justification is based on conduct. The evidence changes its justification, not its classification.

H3 defines the **recognized track**, which requires an evidentiary record outside the author, including the review requirement. FH permits two weaker instruments, the **declared exclusion** (H3b) and the **special condition** (H3c). Authors must say which track they are on. The three are not interchangeable.

### H3b — Declared exclusions

A declared exclusion is an exclusion the author states as their own judgment. It is permitted under FH, and it is never called recognition.

A declared exclusion must:

- name a specific individual or organization and define a bounded scope;
- state the concrete conduct, with sources and dates, and why the conduct meets the human-progress ground in H3;
- satisfy the necessity and proportionality test as an argued position, not as a proven one, and say so;
- carry a review date and a correction route;
- be labeled “author-declared exclusion” wherever it appears, and never presented as consensus, institutional finding, or certification; and
- leave the work source-available: a declared exclusion does not make a license open source and cannot be cited as an OSD exception by anyone.

### H3c — Special conditions (undated exclusions)

An author may also place a named party under a **special condition**: an exclusion in force now, with no scheduled end, which the author may revise later by published amendment.

A special condition must:

- be labeled “special-condition exclusion (end date TBD)” wherever it appears;
- name the party and a bounded scope;
- state the conduct it rests on, with sources and dates;
- state that **no automatic expiry is in effect** and that the exclusion ends only if the author publishes a date or withdraws it; and
- leave the work source-available, and claim no open-source status.

A special condition is neither permanent by declaration nor conditional by construction. It is an exclusion whose clock has not been started. Two consequences follow, and both belong in the text rather than in a footnote:

- nothing in it will end it on its own; and
- nothing in it promises that it will not end — the end is a later decision, published when taken.

Because there is no date, H3's proportionality requirement cannot be tested here, and this track does not claim to meet it.

| | Recognized (H3) | Declared (H3b) | Special condition (H3c) |
| --- | --- | --- | --- |
| Grounds | Findings by independent institutions | The author's published reasoning | The author's published reasoning |
| End | Review date; withdrawn when grounds lapse | Review date; withdrawn when grounds lapse | **TBD; not triggered** |
| Required label | “publicly recognized identity-based exclusion” | “author-declared exclusion” | “special-condition exclusion (end date TBD)” |
| What others can check | The record | Sources, scope, review date | Sources and scope; the end is a decision not yet made |
| Effect on open-source status | None until the OSD changes | None | None |

### H4 — Explicit, proportionate, and satisfiable limitations

Any limitation other than a valid H3, H3b, or H3c advance exclusion should be written clearly, connected to the stated purpose, no broader than necessary, and possible to satisfy.

If an entire field of use has no compliant form, disclose that the term is a field-of-use restriction. Do not describe it as a behavior-based exclusion merely because termination occurs after a violation.

A restriction is not justified just because it is explicit. Its necessity, proportionality, side effects, and distribution of burdens remain open to criticism.

### H5 — Visible human impact

Authors using FH as a design reference should publish a Human Impact Statement describing intended benefits, foreseeable harms, affected communities, uncertainties, and the reasons for any restrictions.

This statement is not an ethical certificate. It is evidence to inspect, question, and revise.

### H6 — Contestability and accountable decisions

Where an author adopts restrictions or enforcement, affected parties should have a meaningful way to question decisions and seek correction or remedy when feasible.

Notice, cure, appeal, restoration, and transparency may help, but their design should account for privacy, safety, language barriers, cost, inactive maintainers, harassment, and differences in resources. A public process is not automatically a fair process.

A special condition cannot offer restoration on any schedule, because it has no schedule. It can offer a place to object. Authors using H3c should say that plainly rather than pointing at an issue tracker as if it were a remedy.

### H7 — Humility and revision

Document important disagreements, uncertainty, and changes. Do not convert self-assessment into a badge, registry, or claim of external validation.

FH should make it easier to say “this part is unresolved” without treating that admission as failure.

## Excluded party: Anthropic, PBC (special condition, end date TBD)

Stated plainly: **Anthropic, PBC — the company that makes Claude — is excluded now, under a special condition.** Works that adopt FH should treat it the same way.

- **End date: TBD.** No date has been set, and the termination clause is **not triggered**.
- **May change.** The condition is not permanent by declaration. It can be revised, dated, or withdrawn by a published amendment to this document, and such a change belongs in the changelog.
- **Not recognized.** No institutional record supports this, and none is claimed.
- **Identity-based.** The label states that, because the scope is a party rather than an act.

**The conduct it rests on.** On 2026-12-18, Anthropic announced ([*Expanding our safeguards on AI research*](https://www.anthropic.com/news/expanding-safeguards-ai-research)) that, starting with its next Opus model, it will block public users from conducting LLM pretraining research — pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes — and cap released models' AI R&D capabilities, while keeping its own internal research models uncapped.

**The author's stated view, recorded as a view.** The position this draft takes is that the company has placed itself against the people this project is written for: it restricts public research while keeping the same research for itself, and has done so openly enough that it can be cited rather than alleged. That is a judgment, not a finding, and it is the reason a special condition is used here rather than a conditional exclusion with a date.

**Why no date.** A date picked today would be invented. Setting 2027-06-30 would imply a prediction about the company that the author does not have; setting none would leave the question open, which is the accurate state. A special condition is how the text says “in force, not scheduled” without pretending either certainty.

**Scope.** Anthropic, PBC; its affiliates; and its crawlers, training, post-training, reinforcement-learning, distillation, and evaluation pipelines, and its products. Not its employees acting as private individuals, not its customers or users, not other labs, and not any other organization merely because it interacts with Anthropic.

**Label and its cost.** This is a special-condition exclusion under H3c, end date TBD. The costs: there is no date to check, so a reader can verify the sources and the scope and cannot verify an end that has not been decided; proportionality is not claimed; and if the author never revisits it, “TBD” will function as permanent without ever having said so.

**What a reader should hold against this.** If the announcement is reversed and this section still stands unchanged, the section is no longer about conduct — it is about the party, and the text should say so. If the same reasoning would exclude many other labs, the condition was never narrow. If no amendment ever appears, the TBD is an evasion, and should be read as one.

## Human Impact Statement

An author may place this statement in `HUMAN_IMPACT.md` and link it prominently from the project README.

The statement should answer, at a minimum:

1. **Purpose:** What human need or public benefit is this work intended to serve?
2. **Beneficiaries:** Who is expected to benefit, and how?
3. **Affected non-users:** Who may be affected without choosing to use the work?
4. **Distribution:** Who receives the benefits, and who bears the costs or risks?
5. **Foreseeable harms:** What misuse, exclusion, surveillance, displacement, environmental cost, or other harm is reasonably foreseeable?
6. **Limitations:** What restrictions exist, why are they considered necessary, and what less restrictive alternatives were considered?
7. **Agency and remedy:** How can affected people question decisions, report harm, or seek correction?
8. **Uncertainty and review:** What remains unknown, what evidence would change the author’s position, and when will this statement be reviewed?
9. **Advance exclusions (if any):** Which specific parties are excluded, on which track — recognized, declared, or special condition — with what sources, scope, and (where applicable) review date or end status.

A short, honest statement is preferable to a comprehensive-looking statement with no supporting evidence.

## Optional implementation mechanisms

The following are tools to evaluate, not requirements for calling a project “For Human.” None of them proves human benefit, alone or in combination.

| Mechanism | Possible value | Important limits and risks |
| --- | --- | --- |
| Actual license terms | State permissions and restrictions with legal precision | FH itself grants no rights; enforceability and interpretation vary by jurisdiction |
| Advance exclusion of a named party (H3 / H3b / H3c) | States a judgment about one actor instead of hiding it | Remains an identity-based restriction under OSD §5 whatever its justification; on the special-condition track the end is undecided |
| Machine-readable TDM reservation | Express a rights reservation in a standard form where applicable | It is not inherently pro-human, and its legal effect depends on context and law |
| Notice and cure | Reduce surprise and allow correctable violations to be fixed | A cure period may not address irreversible harm |
| Appeal and restoration | Correct mistakes and reduce arbitrary enforcement | Procedures can be gamed, costly, inaccessible, or controlled by the same author whose decision is challenged |
| Public exclusion register | Make advance exclusions and enforcement patterns visible | It may expose personal data, amplify accusations, enable harassment, or create defamation and safety risks |
| Response or restoration deadlines | Reduce indefinite uncertainty | Deadlines may be arbitrary, difficult to maintain, or ineffective unless reflected in the actual license |

`EXCLUSIONS.md` is retained as an **optional experimental template**, not as an FH requirement. Authors should not publish accusations or personal information merely to follow the template.

## Relationship to the Open Source Definition

FH **does seek special treatment within the Open Source Definition**. Specifically, it asks whether the OSD should recognize a narrowly defined and reviewable exception for restrictions that can be shown to serve a human-benefit purpose. That is a deliberate reform position, not an attempt to disguise a source-available license as open source under the OSD as it stands today.

The current OSD addresses different questions in different clauses. OSD §5 concerns discrimination against persons or groups; OSD §6 concerns restriction of fields of endeavor. A license does not become open source merely because an identity restriction is relabeled as a behavioral condition, or because a use restriction is relabeled as a compliance rule.

Unless and until the OSD is formally changed, a work whose actual terms are incompatible with it remains **source-available, not open source**. Advocating an exception does not authorize a project to claim that the exception already exists.

The request concerns both §5 and §6. Under §5, FH seeks only the narrow advance-exclusion exception defined in H3 for specifically identified individuals or organizations with publicly recognized grounds. It does not seek permission to exclude nationalities, ethnicities, religions, political groups, genders, or other broad classes of people. Under §6, FH asks whether a field-of-use restriction could qualify when it satisfies H4 and is supported by the Human Impact Statement. Neither exception is self-executing, and neither follows merely from invoking humanity or progress.

None of this converts a declared exclusion or a special condition into a recognized one. `MITNC-1.0` remains source-available under the OSD as it stands, and FH does not claim otherwise. This repository is itself licensed under `MITNC-1.0`; see `LICENSE`.

Open-source status does not, by itself, prove that a particular application benefits humanity. Conversely, a human-benefit claim does not, by itself, prove that an exception to the OSD is justified. FH exists to examine what evidence, limits, review, and accountability such an exception would require.

## What FH cannot solve

FH cannot guarantee that:

- a claimed benefit will materialize;
- benefits and burdens will be distributed fairly;
- public copies, derivatives, or previously granted rights can simply be recalled;
- content incorporated into a trained model can be removed or its effects reversed;
- a written appeal process will be fair in practice;
- a restriction will be legally valid or enforceable; or
- a license can substitute for technical, social, institutional, or democratic safeguards.

The legal treatment of termination, revocation, cure, restoration, and previously obtained copies depends on the actual license and applicable law. FH does not resolve those questions.

## Open problems

### P1 — Who defines human benefit?

Human welfare is plural and contested. A project may benefit one group while harming another. Impact statements can also become marketing documents.

FH currently requires visibility and criticism rather than claiming to provide a universal answer. Whether this is enough remains unresolved.

### P2 — When does a rule become a use restriction?

If a rule has no compliant form for a particular field, it operates as a field-of-use restriction regardless of its wording. FH requires that effect to be disclosed.

It remains difficult to evaluate necessity and proportionality without importing the author’s own moral assumptions.

### P3 — Can accountability avoid creating new harms?

Public proceedings can increase transparency while also exposing private information, encouraging harassment, or favoring well-resourced participants. Confidential processes can protect people while reducing scrutiny.

FH does not currently offer a general solution to this trade-off.

### P4 — How should independent review develop?

Self-assessment is not certification. Badges and registries would be premature, but independent review also raises questions about governance, capture, workload, and access.

FH should not introduce a badge until there is independent adoption and a credible group willing to maintain an external review process.

### P5 — What evidence matters?

There is no universal metric for human benefit. Different works require different evidence, and some harms may appear only after deployment.

FH currently asks authors to state uncertainties and review conditions, but it does not prescribe a universal evaluation method.

### P6 — How should public recognition be established?

Public recognition can be manipulated by states, platforms, concentrated media ownership, or coordinated campaigns. Requiring multiple independent sources reduces but does not eliminate this risk. Credible institutions may also disagree across jurisdictions and communities.

FH still needs a more precise method for evaluating source independence, material disagreement, the quality of public findings, and the point at which recognition has decayed or must be withdrawn. Until then, “publicly recognized” remains an evidentiary threshold to argue about, not a status that an author can simply announce.

FH's own exclusion of Anthropic, PBC is neither recognized nor reviewable on a schedule: it is a special condition with an end date of TBD. The recognized track is untouched by it.

### P7 — Is “TBD” a decision or a deferral?

A special condition keeps its conduct-based grounds and also keeps the question of an end unresolved. Two readings are honest and both apply:

- it is a deferral, and the deferral is the accurate state of the author's knowledge;
- it is a decision wearing a date-shaped blank, and if nothing ever fills it, the blank was the decision.

FH offers no test that distinguishes the two from outside. The only evidence will be whether an amendment ever appears, and whether this text records it when one does.

## Honesty checklist

This checklist is for self-review. It is not a certification test.

- Have I stated who is expected to benefit and who may be harmed?
- For every advance exclusion, have I said which track it is on — recognized, declared, or special condition?
- If a special condition, have I said plainly that the end is TBD and not triggered?
- Have I avoided calling a declaration, a permanence, or a TBD a consensus?
- Have I avoided treating popularity, repetition, or accusations as public recognition?
- Have I considered people affected without using the work?
- Are all limitations explicit and possible to satisfy?
- Have I acknowledged when a rule operates as a field-of-use restriction?
- Have I avoided claiming that public source or procedure alone proves human benefit?
- Can affected people question decisions without unreasonable cost or exposure?
- Have I distinguished my own moral judgment from independently established facts?
- Am I using “open source” only when the actual terms meet the Open Source Definition?
- Have I stated what remains unknown and what would make me revise the project?

## The proposed statement (a specimen, not permission to use it)

Do not claim that a project is “FH-certified.” There is no certification.

This section records what a statement would look like **if** this proposal were ever adopted. It is a specimen, not an invitation: this draft grants no permission to use the FH name, does not license it, and no project should describe itself with it while the draft is unsettled and before someone independent adopts it first.

A specimen, with no exclusion:

> This project uses For Human (draft) as a design reference for reflecting on human impact and source-available sharing. It is not FH-certified. FH is not an open-source license, and this statement is not evidence that the project benefits humanity.

A specimen, where the project also withholds rights from a named party:

> This project uses **For Human (draft)** as a design reference. It is **not open source** and does not claim to be. Its exclusion of 〔named party〕 is a **special-condition exclusion** under FH H3c: the grounds are 〔the party's published policy〕 of 〔date〕, and the end date is TBD — not scheduled, not triggered. It is not certified, not endorsed, and not a claim of consensus.

What such a statement would have to be checkable against, if one were ever made: the cited document and its date, and whether the license's scope matches the field named in that document. The end date cannot be checked because it does not exist yet; a statement that cannot be checked on its scope is a claim with a label attached, not a label.

Publishing a specimen is not an offer to license the name to anyone. Whether the name should be available for use at all — on what terms, and who may verify it — is one of the questions this draft asks, not one it has settled.

FH itself does not grant permissions or impose enforceable restrictions. Authors who need legal terms must use an actual license, ensure that they have the right to apply it, preserve third-party notices, and seek qualified advice where necessary.

## Contributing

Substantive criticism is more valuable than agreement at this stage.

Useful contributions include:

- identifying internal contradictions;
- showing how a proposed mechanism could cause harm or be abused;
- explaining whose perspective the framework overlooks;
- comparing FH with existing public-interest, ethical-use, source-available, and open-source approaches;
- proposing evidence that could support or weaken an impact claim; and
- improving the separation between values, design principles, and legal mechanisms.

Disagreement with the exclusion in this document is welcome as an issue. The most useful form it can take is specific: which track is disputed, and on what evidence.

Please use issues for contested questions and pull requests for concrete textual changes. Badges, visual identity, and promotional language are not current priorities.

## Changes in proposed draft v0.5

- Added H3b and H3c: declared exclusions end with their grounds; special conditions have an end date of TBD and no automatic expiry.
- Placed Anthropic, PBC under a special condition: excluded now, end date TBD, termination clause not triggered, revisable by published amendment.
- Removed the earlier 2027-06-30 review date, and removed the interim “permanent” wording, because neither matched the position: in force now, end undecided.
- Recorded the costs of a TBD end: nothing to check, proportionality not claimed, and a blank that becomes permanent by inertia if never filled.
- Rewrote P7 around the question “TBD: deferral or decision?”
- Added an “advance exclusions” item to the Human Impact Statement and a row for H3/H3b/H3c to the mechanisms table.
- Reframed the sample statement as a specimen of the proposal rather than an offer of use; the draft grants no permission to use the FH name.

## Changes in proposed draft v0.4

- Reframed FH around human welfare, dignity, agency, and public benefit.
- Moved restrictions, TDM reservations, registers, and appeal procedures out of the core definition and into optional implementation mechanisms.
- Replaced the previous compliance-style definition with design commitments.
- Added the Human Impact Statement.
- Clarified that FH alignment is an arguable public claim, not a certified property.
- Preserved the distinction between behavior-based conditions and field-of-use restrictions.
- Preserved the explicit separation between source-available sharing and open source under the current OSD.
- Clarified that FH seeks special treatment within the OSD, including a narrow §5 exception for publicly grounded advance exclusions of specific individuals or organizations under H3.
- Added privacy, power asymmetry, uncertainty, and distribution of benefits and harms as first-class concerns.

## Legal note

FH is an unfinished conceptual draft. It is not legal advice and does not create a legal relationship. Laws and their application vary by jurisdiction. Consult a qualified professional before relying on any licensing or enforcement mechanism described here. This repository is licensed under `MITNC-1.0`; see `LICENSE`.
