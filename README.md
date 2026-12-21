# FH-1.0 (Draft) — For Human

**Proposed draft v0.6.3. Unfinished, unreviewed, no badge, no registry, no certification. This is not legal advice.**

## In one screen

- **What this is.** A draft proposal asking whether the Open Source Definition should ever grant narrow special treatment to a work that can show a human-benefit purpose.
- **What it is not.** Not a license. Not a certification, badge, registry, or institutional finding. Not legal advice.
- **What it asks for.** A narrow §5 exception for advance exclusion of specifically named parties on independently established grounds, and a narrow §6 exception for proportionate field restrictions backed by a published impact statement. Both reviewable, neither self-executing.
- **What it does not ask for.** No exclusion by nationality, ethnicity, religion, political views, gender, or similar classes. No relabeling of an identity restriction as a behavioral condition.
- **Three tracks.** recognized (H3): outside findings, review date. declared (H3b): the author's reasoning, review date. special condition (H3c): in force with no scheduled end — the easiest of the three to abuse, and this draft does not use it on its own behalf.
- **Evidence labels.** Every claim attached to an exclusion carries one of three labels — external fact, policy choice, unverified — and the labels may not be traded up. The tracks say where the constraint comes from; the labels say what the author is holding.
- **Where concrete exclusions live.** The normative text names no party. Case studies in `CASE-*.md` apply a track to a real party and are labeled as cases. The operative record belongs to the license that contains the exclusion.
- **Status.** Unreviewed draft. No adoption, no permission to use the name. Criticism welcome as issues.

## Status

FH is an early-stage reform proposal and design framework, and a request for criticism. It is not a license, a legal standard, an ethical certification, or a finished definition.

From v0.6 this repository holds **the framework**, and the framework names no excluded party. A previous draft stated a concrete exclusion in this file; that was a mistake of sequencing, for reasons set out in H3c. The party now appears here only as a case study in a separate file, published after the framework, and the exclusion itself belongs to the work whose license contains it.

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

- a proposal for narrowly defined human-benefit exceptions within the OSD, including limited advance exclusions under H3;
- three exclusion tracks — recognized (H3), declared (H3b), special condition (H3c) — defined here, applied nowhere in the normative text;
- an evidence-labeling requirement that applies to every track;
- case studies that apply a track to a real party, in `CASE-*.md`;
- a purpose-centered vocabulary for discussing source-available works;
- a set of design commitments;
- a Human Impact Statement for making claims and uncertainties visible;
- optional implementation patterns that authors may adapt when appropriate; and
- a list of unresolved problems that should not be hidden by a badge or checklist.

## What FH is not

- a claim that the current OSD already provides special treatment for human-benefit claims;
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

H3 defines the **recognized track**. FH permits two weaker instruments, the **declared exclusion** (H3b) and the **special condition** (H3c). Authors must say which track they are on. The three are not interchangeable.

### Evidence labels — required on every track

A track says where the constraint comes from. It does not say what the author is holding. Every claim attached to an exclusion must carry one of three labels, and the labels may not be traded up.

| Label | What it means | What it does not mean |
| --- | --- | --- |
| **External fact** | A dated, independently checkable record: a published document, a court or regulator decision, a filing, a public registry entry | Not proof that a particular act occurred, that a person is who they appear to be, or that the record covers the scope claimed |
| **Author's policy choice** | A rule the author deliberately wrote, within rights they hold | Not a finding, not consensus, not evidence that the rule is enforceable, and not a reason anyone else should adopt it |
| **Unverified / evidence-limited** | A suspicion, inference, or allegation without independent corroboration | Must not be promoted by repetition, by a matching IP, domain, hosting provider, or tool name, or by being repeated on the same page |

Rules that follow from the table:

- **A policy choice does not become a fact** by being published, by being popular, or by being repeated by its author.
- **Unverified material may be named as unverified**, and may be why an author acts, but it cannot be the grounds of a recognized exclusion (H3), and it cannot be described as the grounds of a declared one either: a declared exclusion must rest on records it can show, even where the inference drawn from them is the author's own.
- **A dated document is still only a document.** The announcement at issue in [`CASE-001-anthropic.md`](CASE-001-anthropic.md) is an external fact as a text; the claim that it restricts the research commons while exempting the author is an inference, and is labeled as one there.
- **Labels travel.** An adopter repeating a claim inherits its label. If they cannot show the record, they hold the weakest of the three.

Why this is a separate axis: the tracks distinguish *where the constraint comes from*; the labels distinguish *what the author actually has*. An exclusion can be honestly labeled and still be a bad idea, and a bad exclusion can be filed under a strong-sounding track. The labels are what make the second case visible.

**Source.** This taxonomy is adapted from `all_license_na`'s `POLICY-DECISIONS.md` and `EXCLUSION-REGISTER.md` (2026-12-21), which list the same three categories — external fact, rights-holder policy choice, unverified — and apply them per register entry. That version came first and is the better one; the difference is that it uses labels instead of a track system, while this draft uses both. Their scope choice — exclusion bound to the work rather than to the party — is not adopted here, and is argued on the other side at [mitnc#111](https://github.com/the-shop/mitnc/pull/111). Naming a source is not agreement with everything in it.

### H3b — Declared exclusions

A declared exclusion is an exclusion the author states as their own judgment. It is permitted under FH, and it is never called recognition.

A declared exclusion must:

- name a specific individual or organization and define a bounded scope;
- state the concrete conduct, with sources and dates, and why the conduct meets the human-progress ground in H3;
- satisfy the necessity and proportionality test as an argued position, not a proven one, and say so;
- carry a review date and a correction route;
- label each claim it makes by evidence status, and never describe an inference as a record;
- be labeled “author-declared exclusion” wherever it appears, and never presented as consensus, institutional finding, or certification; and
- leave the work source-available: a declared exclusion does not make a license open source and cannot be cited as an OSD exception by anyone.

### H3c — Special conditions (undated exclusions)

An author may also place a named party under a **special condition**: an exclusion in force now, with no scheduled end, which the author may revise later by published amendment.

A special condition must:

- be labeled “special-condition exclusion (end date TBD)” wherever it appears;
- name the party and a bounded scope, and say whether the party's products are covered and whether the products' end users are;
- state the conduct it rests on, with sources and dates, labeled by evidence status;
- state that **no automatic expiry is in effect** and that the exclusion ends only if the author publishes a date or withdraws it; and
- leave the work source-available, and claim no open-source status.

A special condition is neither permanent by declaration nor conditional by construction. It is an exclusion whose clock has not been started. Two consequences follow, and both belong in the text rather than in a footnote: nothing in it will end it on its own, and nothing in it promises that it will not end.

**This track is the weakest thing in this document, by construction.** With no date there is nothing to check, and with no schedule the proportionality test in H3 cannot be run at all — so what remains, stripped of ceremony, is a channel through which the author can name a party at will and cannot be contradicted on when it ends. No labeling fixes that; it only discloses it.

Two consequences are therefore required of anyone using H3c, and both are about timing rather than wording:

1. **Publish the rule before the party.** A framework and its first exclusion target issued together invite the reading that the rule was reverse-engineered from the target — and a reader who suspects that is not being unfair, because the text provides no way to tell otherwise.
2. **Keep the register with the license, not with the framework.** The framework defines the track; the work's own repository records who is on it, on what grounds, with what scope, and what the end status is. A framework that carries a party's name in its normative text cannot later be read as neutral.

This draft follows both: its normative text uses H3c nowhere, and the one case it records is kept in a separate file, labeled as a case, and published after the framework.

| | Recognized (H3) | Declared (H3b) | Special condition (H3c) |
| --- | --- | --- | --- |
| Grounds | Findings by independent institutions | The author's published reasoning | The author's published reasoning |
| End | Review date; withdrawn when grounds lapse | Review date; withdrawn when grounds lapse | TBD; not triggered |
| Required label | “publicly recognized identity-based exclusion” | “author-declared exclusion” | “special-condition exclusion (end date TBD)” |
| What others can check | The record | Sources, scope, review date | Sources and scope only; the end is a decision not yet made |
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

A special condition cannot offer restoration on any schedule, because it has no schedule. It can offer a place to object, and that should be said plainly rather than pointed at an issue tracker as if it were a remedy.

### H7 — Humility and revision

Document important disagreements, uncertainty, and changes. Do not convert self-assessment into a badge, registry, or claim of external validation. If a framework's first application is the author's own dispute, say so — the sequencing is what makes the framework suspect.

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
9. **Advance exclusions (if any):** Which specific parties are excluded, on which track, with what sources, scope, and — where applicable — review date or end status. Point to the register; do not duplicate it.

A short, honest statement is preferable to a comprehensive-looking statement with no supporting evidence.

## Optional implementation mechanisms

These are tools to evaluate, not requirements for calling a project “For Human.” None of them proves human benefit, alone or in combination.

| Mechanism | Possible value | Important limits and risks |
| --- | --- | --- |
| Actual license terms | State permissions and restrictions with legal precision | FH itself grants no rights; enforceability and interpretation vary by jurisdiction |
| Advance exclusion of a named party (H3 / H3b / H3c) | States a judgment about one actor instead of hiding it | Remains an identity-based restriction under OSD §5 whatever its justification; on the special-condition track the end is undecided |
| Machine-readable TDM reservation | Express a rights reservation in a standard form where applicable | It is not inherently pro-human, and its legal effect depends on context and law |
| Notice and cure | Reduce surprise and allow correctable violations to be fixed | A cure period may not address irreversible harm |
| Appeal and restoration | Correct mistakes and reduce arbitrary enforcement | Procedures can be gamed, costly, inaccessible, or controlled by the same author whose decision is challenged |
| Public exclusion register | Make advance exclusions and enforcement patterns visible | It may expose personal data, amplify accusations, enable harassment, or create defamation and safety risks |
| Response or restoration deadlines | Reduce indefinite uncertainty | Deadlines may be arbitrary, difficult to maintain, or ineffective unless reflected in the actual license |

`EXCLUSIONS.md` in this repository is an **empty template**: it shows the fields an entry needs and contains no entry.

## Special cases

A case study applies a track to a real party so that the track can be examined against something concrete rather than asserted. Cases live in `CASE-*.md`, are labeled as cases, and are not normative text.

- [`CASE-001-anthropic.md`](CASE-001-anthropic.md) — Anthropic, PBC under H3c: end date TBD, termination not triggered, the boundary between the company, its products, and those products' end users stated line by line, and the conditions that would falsify the case.

Why a case at all, given H3c's own recommendation to separate rule from party: a track that never touches its hardest case is untested advertisement. The separation required here is narrower — rule before party, case in a separate file, case labeled as a case. That is weaker than not naming a party at all, and a reader is entitled to treat it as weaker. Sequence is checkable; motive is not.

The operative record of any actual exclusion belongs to the license that contains it. This repository defines tracks; it does not bind licensees.

## Relationship to the Open Source Definition

FH **does seek special treatment within the Open Source Definition**. It asks whether the OSD should recognize a narrowly defined and reviewable exception for restrictions that can be shown to serve a human-benefit purpose. That is a deliberate reform position, not an attempt to disguise a source-available license as open source under the OSD as it stands today.

The current OSD addresses different questions in different clauses. OSD §5 concerns discrimination against persons or groups; OSD §6 concerns restriction of fields of endeavor. A license does not become open source merely because an identity restriction is relabeled as a behavioral condition, or because a use restriction is relabeled as a compliance rule.

Unless and until the OSD is formally changed, a work whose actual terms are incompatible with it remains **source-available, not open source**. Advocating an exception does not authorize a project to claim that the exception already exists.

The request concerns both §5 and §6. Under §5, FH seeks only the narrow advance-exclusion exception defined in H3 for specifically identified individuals or organizations with publicly recognized grounds. It does not seek permission to exclude nationalities, ethnicities, religions, political groups, genders, or other broad classes of people. Under §6, FH asks whether a field-of-use restriction could qualify when it satisfies H4 and is supported by the Human Impact Statement. Neither exception is self-executing, and neither follows merely from invoking humanity or progress.

None of this converts a declared exclusion or a special condition into a recognized one. `MITNC-1.0` remains source-available under the OSD as it stands, and FH does not claim otherwise.

**A note on this repository's own license.** This repository is licensed under `MITNC-1.0`, and that license contains an advance exclusion of a named party. The exclusion lives in `LICENSE` and in that license's own register; it is not stated in this framework's normative text. If that reads as a tension, it is one: a neutral framework published under a non-neutral license is exactly the situation this draft is about, and the honest description is that the framework describes a track while the license uses it.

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

### P7 — Is an undated exclusion a decision or a deferral?

A special condition keeps conduct-based grounds and leaves the end unresolved. Two readings are honest and both apply: it is a deferral, and the deferral is the accurate state of the author's knowledge; or it is a decision wearing a date-shaped blank, and if nothing ever fills it, the blank was the decision.

FH offers no test that distinguishes the two from outside — which is why it requires the rule and the party to be published separately. Separation does not resolve the question, but it at least makes the order of events checkable: a rule that existed before its target is weak evidence, and a rule that appeared with its target is no evidence at all.

## Honesty checklist

This checklist is for self-review. It is not a certification test.

- Have I stated who is expected to benefit and who may be harmed?
- For every advance exclusion, have I said which track it is on — recognized, declared, or special condition?
- Have I labeled each claim as external fact, author's policy choice, or unverified — and kept the labels from drifting upward?
- If a special condition, have I said plainly that the end is TBD, not triggered, and whether a party's products and their end users are covered?
- Have I avoided calling a declaration, a permanence, or a TBD a consensus?
- Have I avoided treating popularity, repetition, or accusations as public recognition?
- Have I considered people affected without using the work?
- Are all limitations explicit and possible to satisfy?
- Have I acknowledged when a rule operates as a field-of-use restriction?
- Have I avoided claiming that public source or procedure alone proves human benefit?
- Can affected people question decisions without unreasonable cost or exposure?
- Have I distinguished my own moral judgment from independently established facts?
- Did my framework exist before the party it excludes, or did it appear alongside?
- Am I using “open source” only when the actual terms meet the Open Source Definition?
- Have I stated what remains unknown and what would make me revise the project?

## The proposed statement (a specimen, not permission to use it)

Do not claim that a project is “FH-certified.” There is no certification.

This section records what a statement would look like **if** this proposal were ever adopted. It is a specimen, not an invitation: this draft grants no permission to use the FH name, does not license it, and no project should describe itself with it while the draft is unsettled and before someone independent adopts it first.

A specimen, with no exclusion:

> This project uses For Human (draft) as a design reference for reflecting on human impact and source-available sharing. It is not FH-certified. FH is not an open-source license, and this statement is not evidence that the project benefits humanity.

A specimen, where the project withholds rights from a named party:

> This project uses **For Human (draft)** as a design reference. It is **not open source** and does not claim to be. Its exclusion of 〔named party〕 is a **special-condition exclusion** under FH H3c: the grounds are 〔document, date〕, labeled as a policy choice rather than a finding; its end date is TBD — not scheduled, not triggered — and the products-versus-users boundary is stated in the register. It is not certified, not endorsed, and not a claim of consensus.

What such a statement would have to be checkable against, if one were ever made: the cited document and its date, whether the license's scope matches the field named in it, and the register entry that fixes what “the party” covers. The end date cannot be checked because it does not exist yet.

Publishing a specimen is not an offer to license the name to anyone. Whether the name should be available for use at all — on what terms, and who may verify it — is one of the questions this draft asks, not one it has settled.

FH itself does not grant permissions or impose enforceable restrictions. Authors who need legal terms must use an actual license, ensure that they have the right to apply it, preserve third-party notices, and seek qualified advice where necessary.

## Contributing

Substantive criticism is more valuable than agreement at this stage.

Useful contributions include: identifying internal contradictions; showing how a mechanism could cause harm or be abused; explaining whose perspective the framework overlooks; comparing FH with existing public-interest, ethical-use, source-available, and open-source approaches; proposing evidence that could support or weaken an impact claim; and improving the separation between values, design principles, and legal mechanisms.

Please use issues for contested questions and pull requests for concrete textual changes. Objections to any particular exclusion belong with the work that made it, in that work's register. Badges, visual identity, and promotional language are not current priorities.

## Changes in proposed draft v0.6.3

- **Recorded the outcome of the purpose-template offer**, so the next person does not re-propose it blind. An unfilled `PURPOSE.md` (six questions, no answers) was offered to `all_license_na` as PR #13 on 2026-12-21 and closed the same day at the maintainer's judgement in issue #12, with no merge. Four review rounds ran on it; the last ended with **no open issues** and a single human-assessment note.
- **Kept the one piece of that file which belongs to the repository rather than to this draft.** Its *Linking* section described that project's twelve `README*` files — ten full-language introductions, one Traditional Chinese landing summary, one compatibility entry point. That count is their documentation surface, not a property of the template. Anyone reusing the six questions should **delete that section**, or rewrite it against the target repository's own project map. It is a local note, not part of the framework.
- **Recorded what is still open.** The stated reason for closing was that the file was not needed at all, without further argument; a question asking which of three senses was meant — the repository needs no purpose file, the question itself fails, or purpose can only be discussed at the adopter level — is pending in that issue. The third answer would move this draft's purpose material out of the framework and into an adopter self-check, which is a structural change rather than a wording one. Until it is answered, the six questions stay here as framework material and are not proposed anywhere else.

## Changes in proposed draft v0.6.2

- **Adopted an evidence-labeling axis** alongside the three tracks: external fact, author's policy choice, unverified. Adapted from `all_license_na`'s `POLICY-DECISIONS.md` and `EXCLUSION-REGISTER.md` (2026-12-21), with the source named in the section itself and in this entry; that version came first and the credit is theirs.
- Stated why the two axes are not the same: tracks say where the constraint comes from, labels say what the author is holding.
- Prohibited label drift: a policy choice does not become a fact by being published, popular, or repeated; an inference is not a record.
- Required H3b and H3c to label each claim by evidence status, and added a checklist item for label drift.
- Recorded that the source's scope choice — exclusion bound to the work rather than to the party — is not adopted here.

## Changes in proposed draft v0.6.1

- Added `CASE-001-anthropic.md`: the party recorded as a **case study** under H3c rather than as this draft's own exclusion, in a separate file, after the framework, with the scope boundary and the falsification conditions stated.
- Added a “Special cases” section that says why a case exists at all and why this separation is weaker than naming no party — sequence is checkable, motive is not.
- Stated that the operative record of an exclusion belongs to the license, not to this repository.

## Changes in proposed draft v0.6

- **Split the framework from the exclusion.** Removed the named excluded party from the normative text; a concrete exclusion belongs to a specific work's license and that work's own register.
- Added a one-screen summary at the top.
- Stated H3c's structural weakness plainly: no date means nothing to check, so proportionality cannot be tested and what is left is a channel to name a party at will.
- Required two things of anyone using H3c, both about timing: publish the rule before the party, and keep the register with the license rather than the framework.
- Required a scope statement covering whether a party's products are included and whether their end users are.
- Restored `EXCLUSIONS.md` here to an empty template.
- Added a note that this repository's own license contains an advance exclusion, so the framework and the license it ships under are not neutral in the same way.
- Rewrote P7 around whether an undated exclusion is a decision or a deferral.

## Changes in proposed draft v0.5

- Added H3b and H3c as weaker instruments alongside the recognized track, with required labels and the rule that the three are not interchangeable.
- Added the requirement that a special condition disclose the absence of any end date.
- Added the “advance exclusions” item to the Human Impact Statement and a row for H3 / H3b / H3c to the mechanisms table.
- Reframed the sample statement as a specimen of the proposal rather than an offer of use.

## Changes in proposed draft v0.4

- Reframed FH around human welfare, dignity, agency, and public benefit.
- Moved restrictions, TDM reservations, registers, and appeal procedures out of the core definition and into optional implementation mechanisms.
- Replaced the previous compliance-style definition with design commitments.
- Added the Human Impact Statement.
- Clarified that FH alignment is an arguable public claim, not a certified property.
- Preserved the distinction between behavior-based conditions and field-of-use restrictions, and the separation between source-available sharing and open source under the current OSD.
- Clarified that FH seeks special treatment within the OSD, including a narrow §5 exception for publicly grounded advance exclusions of specific individuals or organizations under H3.
- Added privacy, power asymmetry, uncertainty, and distribution of benefits and harms as first-class concerns.

## Legal note

FH is an unfinished conceptual draft. It is not legal advice and does not create a legal relationship. Laws and their application vary by jurisdiction. Consult a qualified professional before relying on any licensing or enforcement mechanism described here. This repository is licensed under `MITNC-1.0`; see `LICENSE`.
