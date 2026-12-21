# Mirror Source (draft) — a name for licenses that withhold from a party which closed the field

**Draft. No badge, no registry, no certification. Not legal advice.**

中文一句话：**镜像源**——一种作品，它的许可拒绝向一个自己先把同一领域对公众关上的主体授权。判定只靠公开文件，不需要机构、不需要共识、不需要谁批准。

---

## The problem this names

A project that refuses Anthropic can currently be described only negatively: *not open source*, *source-available*, *an identity-based restriction*. Each is accurate. None is a name a maintainer can put in a README without sounding like they are apologizing for something.

The missing name does work on its own: it makes a considered position look like an accident, a grudge, or a marketing stunt. That is the gap this page tries to fill — not with a better adjective, but with a claim that can be checked.

## The name

**Mirror source**: a work whose license withholds rights from a party that has itself withheld the same field from the public.

Short form: *mirror license*. The test: *the Mirror Test*.

It is called mirror rather than *ethical* or *for human* on purpose. Ethical asks who is good. For human asks who benefits. Both need a judge. Mirror asks one narrow, factual question: does the restriction answer a restriction, in the same field, by the same party?

## The Mirror Test

Three questions. Each is answerable from a public document, without trusting the author.

1. **Did the target close the field first?** Cite the target's own published policy, with a date. Not commentary about it — the document.
2. **Does the license answer in the same field, and no wider?** Read the license. The withheld field must be the one the target closed, not the target's whole existence.
3. **Does the restriction end when the closure ends?** There must be a withdrawal condition tied to the target's policy — a sunset, a review date, or an automatic expiry.

All three: **mirror source**. Any one missing: not. There is no partial credit and no discretion.

## How to claim it

If all three questions are answerable, this sentence can be pasted into a README without further permission. It claims a checkable property and nothing else:

> This work is a **mirror source**. Its license withholds rights from 〔named party〕 because 〔named party〕 withheld 〔the same field〕 from the public on 〔date〕, while keeping it available internally. The withholding ends 30 days after that policy is withdrawn or materially narrowed, and is suspended if no review determination is published within 90 days of each review date. Cited document: 〔link〕. **It is not open source.**

A third party can verify the claim in about two minutes:

1. open the cited document and check the date and the field;
2. open the license and check that the scope is the same field, not a wider one;
3. search the license for a withdrawal condition and a review date.

If any step fails, the claim is wrong and the label comes off. That is the whole enforcement mechanism, and it is intended to be enough to start with.

## Why this is a name and not a fig leaf

- **It states a property, not a verdict.** Nobody has to agree that the target is bad. They only have to read the target's document and the license.
- **It fails where it should.** Excluding a competitor, a country, a critic, a customer, or a party that closed nothing fails question 1. So does widening the retaliation to the target's users or employees (question 2). So does a permanent grudge with no sunset (question 3).
- **Those failures are embarrassing to ignore.** A framework that cannot reject a bad case is decoration; this one rejects most cases, including the tempting ones.
- **It needs no institution.** The evidence is the target's own publication. A name that depends on a council will not exist next year; a name that depends on a published PDF might.

## Why it is not open source, and does not ask to be

OSD §5 forbids discrimination against persons or groups. A mirror license excludes a named party, so it is not open source. This page does not dispute that and does not ask the OSI to change it.

That is not a concession; it is the point. *Open source* is a name for licenses that carry no such restriction. A restriction of this kind needs a different name, not a redefinition of someone else's. Borrowing the open-source label is what makes these licenses look dishonest; having their own name is what makes them legible.

Mirror source sits beside open source the way *source-available* does: a real category, with a real test, and no claim to a label it does not meet.

## Worked case: `MITNC-1.0` and Anthropic, PBC

1. **Closed first?** Yes. On 2026-12-18 Anthropic announced ([*Expanding our safeguards on AI research*](https://www.anthropic.com/news/expanding-safeguards-ai-research)) that, starting with its next Opus model, it will block public users from LLM pretraining research — pretraining data, tokenizers, architectures, optimizers, scaling, at all model sizes — and cap released models' AI R&D capabilities, while keeping its own internal research models uncapped. Field closed for others: research on pretraining.
2. **Same field, no wider?** Yes, largely. `MITNC-1.0` withholds training, evaluation, distillation, and internal-research use from Anthropic, PBC, its affiliates, and its pipelines — the same field, not the company's unrelated activities. Its own `LICENSE` defines the scope.
3. **Ends when the closure ends?** **Not in the published license.** `MITNC-1.0` as released on 2026-12-20 has no withdrawal condition, no review date, and no sunset.

**Verdict, as published: a mirror-source candidate, not a mirror source.** The defect is one subsection wide.

### The fix, already written

Section **2(e) — Sunset, Review, and Restoration** was proposed upstream in [the-shop/mitnc#107](https://github.com/the-shop/mitnc/pull/107):

- it defines the policy it answers, with its date;
- it sets review dates (2027-06-30, then annually) with a required published determination;
- it restores rights 30 days after a determination that the policy is withdrawn or materially narrowed;
- it suspends the exclusion if no determination is published within 90 days of a review date.

**If 2(e) is merged, `MITNC-1.0` passes question 3 and the name applies to the license as published.** If it is rejected, any downstream adopter can append 2(e) to their own copy and pass the test themselves; the clause is written to be lifted verbatim.

This case is also the first evidence that the test is useful for something other than sorting: it located a specific, one-clause gap in the license that motivated it.

## What fails the test, and why that matters

| Exclusion | 1. Closed first | 2. Same field | 3. Ends with closure | Verdict |
| --- | --- | --- | --- | --- |
| Anthropic, PBC by `MITNC-1.0` as published | yes | yes | **no** | candidate |
| Anthropic, PBC by `MITNC-1.0` + §2(e) | yes | yes | yes | **mirror source** |
| A competitor's product | no | — | — | not mirror |
| Residents of a country | no (identity, not policy) | — | — | not mirror |
| A journalist who criticized the project | no | — | — | not mirror |
| The target's customers or employees | yes | **no** (wider) | — | not mirror |
| A party that closed the field, permanently | yes | yes | **no** | not mirror |

The last two rows are the ones that matter. The test is designed to make its own most likely abuses fail.

## What a mirror source may claim

- “mirror source”, and “passes the Mirror Test”, with the cited document and date;
- that it is source-available and not open source;
- nothing else.

It may not claim: open source; public recognition or consensus; ethical certification; that the target is bad in general; that the restriction is legally valid; or that the name has been endorsed by anyone.

## Open problem

A name with no institution behind it can be borrowed by anyone. The only defence offered here is that the test is cheap to run and its failures are specific: a project that says “mirror source” without a cited document and a sunset can be checked in two minutes, and the check does not depend on who is asking.

Whether that is enough — whether a name can hold without a body to enforce it — is unresolved. `for-human`'s longer draft treats the same question as P6 and P7; this page is the short version.

## Status

This is a draft circulated for criticism, not a definition with authority behind it. If you think the test is wrong, the useful objection is specific: which question, which case, and what it would wrongly admit or wrongly reject.
