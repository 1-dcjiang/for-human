# FH-1.0 (Draft) — For Human

**Proposed draft v0.4. Unfinished, unreviewed, no badge, no registry, no certification. This is not legal advice. Do not rely on this draft as the basis for legal, safety, or business decisions.**

> For Human asks what it would mean for source-available works to serve humanity. Its starting commitments are human welfare, dignity, agency, and broadly shared public benefit. Rules and enforcement mechanisms are possible tools, not the goal.

## Status

FH is an early-stage design framework and a request for criticism. It is not a license, a legal standard, an ethical certification, or a finished definition.

Draft v0.4 deliberately reframes the project. Earlier drafts focused too heavily on exclusion procedures. Those procedures may be useful in some circumstances, but procedural compliance does not establish that a work benefits people.

No author can make a work beneficial to humanity merely by attaching the FH name to it. An FH-related claim should remain open to evidence, disagreement, and revision.

## Why this exists

Publicly available source can support learning, inspection, reuse, and accountability. Public availability alone, however, does not show who benefits, who bears the risks, or whether foreseeable harms have been addressed.

Authors sometimes add restrictions to publicly available works. Some restrictions target particular people or organizations; others limit fields of use. Calling a restriction “behavior-based” does not change its practical effect. FH aims to make these choices more explicit and open to challenge, rather than hiding them behind a new label.

FH was prompted partly by discussions about identity-based exclusion, including `MITNC-1.0`, but its purpose is broader than responding to any one license, organization, or technology.

## What “For Human” means

“For Human” means **for the benefit of people**. It does not mean “humans-only,” and it is not inherently anti-AI.

The people affected by a work may include those who never choose to use it. Benefits and harms may also be distributed unevenly. A statement that a work is “good for humanity” is therefore the beginning of an argument, not evidence that the argument has been won.

Good intentions, public source code, a TDM reservation, and an appeal procedure are not, by themselves, proof of human benefit.

## What FH is

FH currently consists of:

- a purpose-centered vocabulary for discussing source-available works;
- a set of design commitments;
- a Human Impact Statement for making claims and uncertainties visible;
- optional implementation patterns that authors may adapt when appropriate; and
- a list of unresolved problems that should not be hidden by a badge or checklist.

## What FH is not

FH is not:

- an open-source definition or a request for special treatment within the Open Source Definition;
- a license that grants or removes legal rights by itself;
- a certification that a work is ethical, safe, or beneficial;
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

### H3 — Equal starting access

Do not maintain an advance exclusion list based on names, nationality, ethnicity, religion, political views, gender, organizational identity, or similar characteristics. Every person and organization should receive the same initial access and license offer.

A restriction that targets an identity must be recognized as an identity-based restriction. It cannot be made compatible with this commitment by changing its wording.

### H4 — Explicit, proportionate, and satisfiable limitations

Any limitation should be written clearly, connected to the stated purpose, no broader than necessary, and possible to satisfy.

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

A short, honest statement is preferable to a comprehensive-looking statement with no supporting evidence.

## Optional implementation mechanisms

The following are tools to evaluate, not requirements for calling a project “For Human.” None of them proves human benefit, alone or in combination.

| Mechanism | Possible value | Important limits and risks |
| --- | --- | --- |
| Actual license terms | State permissions and restrictions with legal precision | FH itself grants no rights; enforceability and interpretation vary by jurisdiction |
| Machine-readable TDM reservation | Express a rights reservation in a standard form where applicable | It is not inherently pro-human, and its legal effect depends on context and law |
| Notice and cure | Reduce surprise and allow correctable violations to be fixed | A cure period may not address irreversible harm |
| Appeal and restoration | Correct mistakes and reduce arbitrary enforcement | Procedures can be gamed, costly, inaccessible, or controlled by the same author whose decision is challenged |
| Public exclusion register | Make enforcement patterns visible | It may expose personal data, amplify accusations, enable harassment, or create defamation and safety risks |
| Response or restoration deadlines | Reduce indefinite uncertainty | Deadlines may be arbitrary, difficult to maintain, or ineffective unless reflected in the actual license |

`EXCLUSIONS.md` is retained as an **optional experimental template**, not as an FH requirement. Authors should not publish accusations or personal information merely to follow the template.

## Relationship to open source and source-available works

FH does not seek to redefine open source.

The Open Source Definition addresses different questions in different clauses. OSD §5 concerns discrimination against persons or groups; OSD §6 concerns restriction of fields of endeavor. A license does not become open source because an identity restriction is relabeled as a behavioral condition, or because a use restriction is relabeled as a compliance rule.

If a work’s actual terms are incompatible with the Open Source Definition, describe the work as **source-available**, not open source. When in doubt, state the restrictions plainly instead of relying on a category name.

The reverse inference also matters: open-source status does not, by itself, prove that a particular application benefits humanity. FH’s human-impact questions remain separate from the open-source question.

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

## Honesty checklist

This checklist is for self-review. It is not a certification test.

- Have I stated who is expected to benefit and who may be harmed?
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

Please use issues for contested questions and pull requests for concrete textual changes. Badges, visual identity, and promotional language are not current priorities.

## Changes in proposed draft v0.4

- Reframed FH around human welfare, dignity, agency, and public benefit.
- Moved restrictions, TDM reservations, registers, and appeal procedures out of the core definition and into optional implementation mechanisms.
- Replaced the previous compliance-style definition with design commitments.
- Added the Human Impact Statement.
- Clarified that FH alignment is an arguable public claim, not a certified property.
- Preserved the distinction between behavior-based conditions and field-of-use restrictions.
- Preserved the explicit separation between source-available sharing and open source.
- Added privacy, power asymmetry, uncertainty, and distribution of benefits and harms as first-class concerns.

## Legal note

FH is an unfinished conceptual draft. It is not legal advice and does not create a legal relationship. Laws and their application vary by jurisdiction. Consult a qualified professional before relying on any licensing or enforcement mechanism described here.
