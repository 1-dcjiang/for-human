# FH-1.0 (Draft) — For Human

**Proposed draft v0.5. Unfinished, unreviewed, no badge, no registry, no certification. This is not legal advice. Do not rely on this draft as the basis for legal, safety, or business decisions.**

> For Human asks when the demands of human progress might justify special treatment within the Open Source Definition. Its starting commitments are human welfare, dignity, agency, and broadly shared public benefit. Advance exclusions and use restrictions are possible exceptions to evaluate under strict conditions, not the goal.

## Status

FH is an early-stage reform proposal and design framework, and a request for criticism. It is not a license, a legal standard, an ethical certification, or a finished definition.

Draft v0.4 deliberately reframes the project. Earlier drafts focused too heavily on exclusion procedures. Those procedures may be useful in some circumstances, but procedural compliance does not establish that a work benefits people.

Draft v0.5 adds a worked example applying H3 to the case its early readers ask about — Anthropic, PBC, the company behind Claude — and records honestly where that application currently fails its own test.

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

No person or organization is inherently or permanently “recognized” as an exclusion target. Recognition attaches to a named party only in relation to specific public grounds and evidence, remains contestable, and must be reassessed. FH itself does not maintain or confer such recognition.

An advance exclusion remains an identity-based exclusion even when its justification is based on conduct. The evidence changes its justification, not its classification.

### H4 — Explicit, proportionate, and satisfiable limitations

Any limitation other than a valid H3 advance exclusion should be written clearly, connected to the stated purpose, no broader than necessary, and possible to satisfy.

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

## Worked example: Anthropic, PBC and Claude

H3 is worth having only if it can be applied to a live case without fudging the result. The case its early readers ask about is Anthropic, PBC, the company that makes Claude. This section applies the test and records the outcome as of 2026-12-21. It is one author's application of H3, not a recognition conferred by FH — H3 states that FH does not confer recognition, and this section does not create an exception to that.

**What is documented, from the party's own publication.** On 2026-12-18, Anthropic announced ([*Expanding our safeguards on AI research*](https://www.anthropic.com/news/expanding-safeguards-ai-research)) that, starting with its next Opus model, it will block public users from conducting LLM pretraining research — pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes — and cap released models' AI R&D capabilities, while keeping its own internal research models uncapped.

**Applying the five H3 requirements:**

| Requirement | Assessment | Verdict |
| --- | --- | --- |
| Human-progress ground | The conduct is specific, dated, attributable to the party, and bears on who is allowed to do research. It is not identity, belief, or lawful competition as such. | Arguably met |
| Publicly recognized grounds | The primary record is the party's own announcement. No independent finding from a credible institution — research-integrity body, funder, regulator, standards organization — states that this conduct warrants exclusion. Commentary is abundant; documented agreement among independent institutions is not. | **Not met** |
| Named and bounded target | Anthropic, PBC can be named precisely, and the scope can be limited to the entity and its own pipelines rather than to employees or customers. | Met in principle |
| Necessity and proportionality | Not established. No narrower instrument has been shown to fail; a TDM reservation, a narrower license term, or a field-of-use term scoped to pretraining research are all less restrictive candidates that have not been tested. | Not met |
| Review and correction | A review date and a correction route can be written. Neither exists yet. | Achievable, not yet present |

**Result.** An advance exclusion of Anthropic, PBC under H3 does not currently qualify: it fails the public-recognition requirement and does not yet show necessity. The honest description of `MITNC-1.0` therefore remains what that license says about itself — an identity-based restriction, justified in its author's view, and not open source.

**What would change this verdict**, stated in advance so that it can be checked rather than argued:

- independent findings, published and citable, from institutions with relevant standing, that the described conduct warrants exclusion;
- evidence that narrower instruments were tried or are structurally unable to address the harm;
- a named, bounded scope, a review date, and a correction route.

If those appear, the exclusion becomes arguable under H3 and the table above changes. If they do not, this example shows the mechanism working as designed: a widely felt grievance that does not meet its own evidentiary bar. That outcome is uncomfortable, and it is the price of a bar that is not decorative.

One honest note about the author of this draft: they are not neutral about the case. Recording a failing verdict against a party one disapproves of is the cheapest possible test of a rule, and passing it does not prove the rule is fair. It only proves the rule is not yet an instrument of the author's preference.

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
9. **Advance exclusions (if any):** Which specific parties are excluded, on what public grounds and with which sources, with what scope, review date, and correction route — and how each of the five H3 requirements is satisfied.

A short, honest statement is preferable to a comprehensive-looking statement with no supporting evidence.

## Optional implementation mechanisms

The following are tools to evaluate, not requirements for calling a project “For Human.” None of them proves human benefit, alone or in combination.

| Mechanism | Possible value | Important limits and risks |
| --- | --- | --- |
| Actual license terms | State permissions and restrictions with legal precision | FH itself grants no rights; enforceability and interpretation vary by jurisdiction |
| Advance exclusion of a named party (H3) | States a documented judgment about one actor instead of hiding it | Remains an identity-based restriction under OSD §5 whatever its justification, and is only as good as its public record |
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

The first live case shows the difficulty concretely. For Anthropic, PBC, the documented record is largely the party's own announcement plus commentary; no independent institutional finding yet states that exclusion is warranted. A threshold that the motivating case cannot meet is either correctly strict or unusably strict, and this draft cannot yet tell which. That ambiguity is P6, not a defect to be edited away.

### P7 — Does a failed first application make the mechanism useless?

If H3 cannot be satisfied by the case that prompted the project, two readings are available. The strict reading: the bar is working, and the case simply lacks evidence. The permissive reading: the bar demands institutions that do not exist for this kind of harm, so it will never be satisfied in practice.

FH currently takes the strict reading and does not soften the bar to fit the case. Whether that is integrity or self-defeat is unresolved.

## Honesty checklist

This checklist is for self-review. It is not a certification test.

- Have I stated who is expected to benefit and who may be harmed?
- For every advance exclusion, have I published independent evidence, a bounded target, a review date, and a correction route?
- Have I avoided treating popularity, repetition, or accusations as public recognition?
- Have I considered people affected without using the work?
- Are all limitations explicit and possible to satisfy?
- Have I acknowledged when a rule operates as a field-of-use restriction?
- Have I avoided claiming that public source or procedure alone proves human benefit?
- Can affected people question decisions without unreasonable cost or exposure?
- Have I distinguished my own moral judgment from independently established facts?
- Am I using “open source” only when the actual terms meet the Open Source Definition?
- Have I stated what remains unknown and what would make me revise the project?

## Using FH in a repository

Do not claim that a project is “FH-certified.” There is no certification.

A suitable experimental statement is:

> This project uses For Human (draft) as a design reference for reflecting on human impact and source-available sharing. It is not FH-certified. FH is not an open-source license, and this statement is not evidence that the project benefits humanity.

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

The most useful single contribution at this stage would be a worked example of a named identity-based exclusion whose author defends it openly as such, satisfies the H3 record, and does not relabel it. That position has not yet been demonstrated end to end.

Please use issues for contested questions and pull requests for concrete textual changes. Badges, visual identity, and promotional language are not current priorities.

## Changes in proposed draft v0.5

- Added “Worked example: Anthropic, PBC and Claude”, applying all five H3 requirements and recording where the case currently fails.
- Added P7 on whether a failed first application makes H3 useless in practice.
- Extended P6 with the evidentiary weakness of the first live case.
- Added an “advance exclusions” item to the Human Impact Statement.
- Added a row for H3 advance exclusions to the mechanisms table.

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
