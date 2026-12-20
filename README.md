# FH-1.0 (Draft) — For Human

**本文是草稿，未定稿，不是法律意见。在真正懂许可证的人看过之前，不要据此做决策。**

中文摘要：FH-1.0 想给「源码公开、但带有主体/行为限制」的作品一个可判定的名字，与开源并行而不冒充开源。目前有三个没解决的问题（F2/F3 边界、F4 无中立第三方、自我认证），见下文 Open Problems。欢迎直接在 Issues 里拆。

---

## Status

Draft v0.2, first public airing. Three problems below are unresolved, and one of them (P1) may be fatal to the framing rather than merely to the wording. Treat this as a question, not a standard.

## What this is

A proposed **category** — a name plus a conformance test — for work whose source is public and whose terms limit *what a party may do*, with a cure path, rather than excluding parties by identity.

It is not a license. `MITNC-1.0` was its first candidate implementation; see P1 for why that implementation does not currently qualify.

## What this is not

- **Not open source, and makes no claim to be.** OSD §5 (no discrimination against persons or groups) and §6 (no discrimination against fields of endeavor) rule out actor-based exclusion. This category sits beside open source, not inside it.
- **Not an ethical-use license family.** Those bind every user to permitted purposes. This one conditions rights on conduct with a cure path.
- **Not certified.** No registry, no auditor, no badge that means anything beyond "the maintainer says so".

## Open Problems

These are listed before the definition on purpose. A definition that presents itself as settled while these are open is worse than no definition.

### P1 — F2 and F3 contradict each other (possibly fatal)

If the excluded conduct is "using this work to train a model", then every party that performs it is excluded, and the condition is identical in effect to a field-of-endeavor restriction. Calling it "conduct-based" rather than "use-based" is a change of vocabulary, not of substance.

**An honest statement of the distinction:**

- *Use restriction:* "This work may not be used to train large language models." Applies to everyone equally, forever, no cure, no list.
- *Conduct-conditioned termination:* "A party that uses this work to train a general-purpose model, and does not stop within 90 days of written notice, loses its grant when that period expires." Does not trigger for a party that was never noticed; stops when the conduct stops; decides a party's *status*, not a purpose category.

The structural difference is real but narrow: it is the difference between denying a grant up front and terminating a grant on breach, which is the mechanism GPLv3 §8 already uses inside an OSI-approved license.

**Consequence:** `MITNC-1.0` as written is an *a priori* exclusion, so it does not satisfy this category. FH-1.0 would describe a future version of that license, not the current one. If that makes the category useless for its original purpose, better to know now.

### P2 — F4 needs a neutral party that does not exist

Notice, appeal, and annual review are meaningless when the licensor is also the judge and the only party. Three partial fixes, none sufficient alone:

1. **Lapse on silence.** If the licensor does not answer an appeal within 30 days, the restriction is suspended until it does. Self-executing; needs no third party.
2. **A named reviewer is mandatory.** If the license cannot name a real, reachable reviewer other than the licensor — an individual, a foundation, an arbitration service — it does not conform.
3. **Annual review means a published diff.** Not "we reviewed it", but a dated public list of additions and removals. No diff published means all restrictions lapse.

**Still unresolved:** who pays for a reviewer, what happens when the named reviewer disappears, and whether any of this is worth its cost on a single-person project.

### P3 — Self-certification

A project that writes the definition, publishes the badge, and awards the badge to itself has certified nothing. The honest version is therefore:

- Badge text says **"claims FH-1.0 conformance"**, not "For Human 1.0".
- Conformance is self-declared and unverified until an independent registry exists.
- This repository will not operate that registry, because a registry run by the definition's author has the same problem one level up.

## Draft definition v0.2

A work conforms if F1–F5 hold.

| | Condition | Requirement |
|---|---|---|
| F1 | Source complete | Complete corresponding source, no gate, no fee, no registration |
| F2 | Grant to everyone | Every party receives the same grant, commercial use included, with no a priori exclusion by identity |
| F3 | Conditions, not classes | Any limitation is written as a condition with a cure period; non-compliance terminates the grant rather than pre-emptively excluding a class |
| F4 | Procedure | Written notice, 90-day cure, 30-day lapse on silence, a named reviewer other than the licensor, annual published diff |
| F5 | Machine-readable | Any TDM reservation expressed in a standard form (EU DSM Art. 4(3), W3C TDMRep) |

F2 and F3 are the pair under strain in P1. Until P1 is answered, treat them as a hypothesis, not a rule.

## A limit that no wording fixes

Copyright grants are irrevocable once made. A public repository distributes to everyone who clones it. Any restriction here therefore binds future distribution, not copies already obtained. No procedure in F4 changes that, and a definition that implies otherwise would be misleading.

## Relationship to the Open Source Definition

This category does not seek OSD amendment and does not argue that OSI is wrong. OSD §5 and §6 exist so that "open source" means something predictable; a category that exempts itself from that predictability is not an improvement to the term, it is a different term. The two should stay distinct, and this document is explicit about which side it is on.

## Feedback

Open an issue. The three problems above are the ones worth arguing about; naming, badge text, and formatting are not.

Nothing in this repository is legal advice. If any of it matters to you, take it to someone qualified in your jurisdiction.
