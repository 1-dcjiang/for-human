# FH-1.0 (Draft) — For Human

**Proposed draft v0.5. Unfinished, unreviewed, no badge, no registry, no certification. This is not legal advice. Do not rely on this draft as the basis for legal, safety, or business decisions.**

> For Human asks when the demands of human progress might justify special treatment within the Open Source Definition. Its starting commitments are human welfare, dignity, agency, and broadly shared public benefit. Advance exclusions and use restrictions are possible exceptions to evaluate under strict conditions, not the goal.

## Status

FH is an early-stage reform proposal and design framework, and a request for criticism. It is not a license, a legal standard, an ethical certification, or a finished definition.

Draft v0.4 deliberately reframes the project. Earlier drafts focused too heavily on exclusion procedures. Those procedures may be useful in some circumstances, but procedural compliance does not establish that a work benefits people.

Draft v0.5 names the party this draft excludes — Anthropic, PBC — and distinguishes that declaration from a publicly recognized exclusion. The exclusion is stated, not deferred, and it is labeled as an author's judgment rather than a finding.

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

- a proposal for narrowly defined, reviewable human-benefit exceptions within the OSD, including limited advance exclusions under H3;
- a distinction between recognized exclusions and declared exclusions, and one declared exclusion of its own;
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

H3 defines the **recognized track**, which requires an evidentiary record outside the author. FH also permits a weaker instrument, the **declared exclusion**, defined in H3b. Authors must say which track they are on. The two are not interchangeable.

### H3b — Declared exclusions

A declared exclusion is an exclusion the author states as their own judgment. It is permitted under FH, and it is never called recognition.

A declared exclusion must:

- name a specific individual or organization and define a bounded scope;
- state the concrete conduct, with sources and dates, and why the conduct meets the human-progress ground in H3;
- satisfy the necessity and proportionality test as an argued position, not as a proven one, and say so;
- carry a review date and a correction route;
- be labeled “author-declared exclusion” wherever it appears, and never presented as consensus, institutional finding, or certification; and
- leave the work source-available: a declared exclusion does not make a license open source and cannot be cited as an OSD exception by anyone.

| | Recognized exclusion (H3) | Declared exclusion (H3b) |
| --- | --- | --- |
| Grounds | Findings by independent institutions | The author's published reasoning and sources |
| Required label | “identity-based exclusion with publicly recognized grounds” | “author-declared exclusion” |
| What others can check | The record, independently | The author's consistency and honesty |
| Effect on open-source status | None until the OSD changes | None; the work stays source-available |
| Effect of being wrong | The record can be corrected by others | Only the author can withdraw it |

A declared exclusion is not a lesser truth. It is the same decision, taken by one party, with the label stating who took it.

### H4 — Explicit, proportionate, and satisfiable limitations

Any limitation other than a valid H3 or H3b advance exclusion should be written clearly, connected to the stated purpose, no broader than necessary, and possible to satisfy.

If an entire field of use has no compliant form, disclose that the term is a field-of-use restriction. Do not describe it as a behavior-based exclusion merely because termination occurs after a violation.

A restriction is not justified just because it is explicit. Its necessity, proportionality, side effects, and distribution of burdens remain open to criticism.

### H5 — Visible human impact

Authors using FH as a design reference should publish a Human Impact Statement describing intended benefits, foreseeable harms, affected communities, uncertainties, and the reasons for any restrictions.

This statement is not an ethical certificate. It is evidence to inspect, question, and revise.

### H6 — Contestability and accountable decisions

Where an author adopts restrictions or enforcement, affected parties should have a meaningful way to question decisions and seek correction or remedy when feasible.

Notice, cure, appeal, restoration, and transparency may help, but their design should account for privacy, safety, language barriers, cost, inactive maintainers, harassment, and differences in resources. A public process is not automatically a fair process.

### H7 — Humility and revision

Document important disagreements, uncertainty, and changes. Do not convert self-assessment into a badge, registry, or claim of external validation.

FH should make it easier to say “this part is unresolved” without treating that admission as failure.

## Excluded party: Anthropic, PBC (author-declared)

Stated plainly: **Anthropic, PBC — the company that makes Claude — is the party this draft excludes, and works that adopt FH should exclude it.** This is a declared exclusion under H3b. The judgment is the author's, published with its reasons, scope, review date, and correction route. It is not a finding by any institution, and it must not be cited as one.

**The conduct.** On 2026-12-18, Anthropic announced ([*Expanding our safeguards on AI research*](https://www.anthropic.com/news/expanding-safeguards-ai-research)) that, starting with its next Opus model, it will block public users from conducting LLM pretraining research — pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes — and cap released models' AI R&D capabilities, while keeping its own internal research models uncapped.

**Why that is the ground.** Permissive source is a contribution to a commons. A party may decline to contribute; it may not close a field of inquiry to everyone else while keeping that field open to itself, and then draw freely from the work of the people it just excluded. The asymmetry is the whole of the objection. It is not that the company is Anthropic, and it is not that the company is large, and it is not that Claude exists.

**Scope.** Anthropic, PBC; its affiliates; and its crawlers, training, post-training, reinforcement-learning, distillation, and evaluation pipelines, and its products. Not its employees acting as private individuals, not its customers or users, not other labs, and not any other organization merely because it interacts with Anthropic.

**Review and correction.** Review date: **2027-06-30**, or earlier if the conduct changes. Corrections and appeals through public issues on this repository. If the announcement is reversed or materially narrowed, this section is withdrawn and the change is recorded in the changelog.

**Assessment against H3's five requirements:**

| Requirement | Status |
| --- | --- |
| Human-progress ground | Met: a specific, dated, self-published decision about who may conduct research |
| Publicly recognized grounds | **Not met, and not claimed.** No independent institutional finding states that this conduct warrants exclusion. FH states a position; it does not produce the record that would make it a recognized exclusion |
| Named and bounded target | Met: one entity, a defined scope, explicit exclusions from the scope |
| Necessity and proportionality | Argued, not proven. No narrower instrument has been shown to fail; this is the weakest link in the case and is stated as such |
| Review and correction | Review date set; public correction route set |

**What this costs.** The obvious objection is that an author who names a target has made the framework an instrument of their own preference — which is exactly what this draft criticizes in others. That objection is correct, and it is not answered by the fact that the preference is widely shared. The only answer offered here is procedural honesty: the reasons are published, the label says who decided, the scope is narrow enough to check, the review date is real, and the label forbids anyone from citing this as consensus.

A second cost: because the exclusion is declared rather than recognized, it cannot support a claim that the OSD should change. FH's reform argument remains unproven, and this section is a position, not evidence for it.

**What would make this section wrong.** If the announcement is reversed or narrowed and the section is not withdrawn. If the same reasoning, applied consistently, would exclude many other labs — in which case the exclusion was never narrow and should be replaced by a general rule or dropped. If institutions with standing examine the conduct and conclude it does not warrant exclusion, the section should be rewritten or withdrawn, and the withdrawal recorded.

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
9. **Advance exclusions (if any):** Which specific parties are excluded, on which track — recognized or declared — with what sources, scope, review date, and correction route.

A short, honest statement is preferable to a comprehensive-looking statement with no supporting evidence.

## Optional implementation mechanisms

The following are tools to evaluate, not requirements for calling a project “For Human.” None of them proves human benefit, alone or in combination.

| Mechanism | Possible value | Important limits and risks |
| --- | --- | --- |
| Actual license terms | State permissions and restrictions with legal precision | FH itself grants no rights; enforceability and interpretation vary by jurisdiction |
| Advance exclusion of a named party (H3 / H3b) | States a judgment about one actor instead of hiding it | Remains an identity-based restriction under OSD §5 whatever its justification, and is only as good as its public reasoning |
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

None of this converts a declared exclusion into a recognized one. `MITNC-1.0` remains source-available under the OSD as it stands, and FH does not claim otherwise.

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

FH's own exclusion of Anthropic, PBC is declared rather than recognized, and that is the honest classification: for this conduct, no independent institutional record yet exists. The declared track does not lower the bar in H3; it sits beside it and is labeled differently.

### P7 — Does the declared track make the recognized track pointless?

If a declaration is available whenever recognition is unavailable, authors will declare, and the requirement of an external record becomes decorative. This is a real risk, and FH offers no structural defence against it — only a labeling rule: a declared exclusion cannot be cited as recognition, cannot support an open-source claim, and cannot be counted as evidence that the reform argument holds.

Whether that labeling rule is enough, or whether the declared track will simply absorb the recognized one, is unresolved. The test will be whether FH's own declaration stays narrow and gets withdrawn when its grounds change — or grows.

## Honesty checklist

This checklist is for self-review. It is not a certification test.

- Have I stated who is expected to benefit and who may be harmed?
- For every advance exclusion, have I said which track it is on, and published its sources, scope, review date, and correction route?
- Have I avoided calling a declaration a consensus?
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

> This project uses **For Human (draft)** as a design reference. It is **not open source** and does not claim to be. Its exclusion of 〔named party〕 is an **author-declared exclusion** under FH H3b: the grounds are 〔the party's published policy〕 of 〔date〕, the review date is 〔date〕, and corrections go through public issues. It is not certified, not endorsed, and not a claim of consensus.

What such a statement would have to be checkable against, if one were ever made: the cited document and its date; whether the license's scope matches the field named in that document; and whether the review date exists. A statement that fails any of the three is a claim with a label attached, not a label.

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

Disagreement with the exclusion in this document is welcome as an issue. The most useful form it can take is specific: which of the five requirements fails, and on what evidence.

Please use issues for contested questions and pull requests for concrete textual changes. Badges, visual identity, and promotional language are not current priorities.

## Changes in proposed draft v0.5

- Added H3b, distinguishing declared exclusions from publicly recognized ones, with a table of what differs.
- Declared Anthropic, PBC as the party this draft excludes, with conduct, grounds, scope, review date (2027-06-30), and correction route.
- Recorded the two costs of that declaration: it is the author's judgment, and it cannot support the OSD reform argument.
- Replaced the earlier worked example (which recorded a failing verdict) with the declaration, keeping its requirement-by-requirement assessment.
- Rewrote P7 around the risk that declaring quietly replaces recognizing.
- Added an “advance exclusions” item to the Human Impact Statement and a row for H3/H3b exclusions to the mechanisms table.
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

FH is an unfinished conceptual draft. It is not legal advice and does not create a legal relationship. Laws and their application vary by jurisdiction. Consult a qualified professional before relying on any licensing or enforcement mechanism described here.
