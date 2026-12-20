# Exclusion register

This file is the public register required by F4.1 of `FH-1.0`. An exclusion that is not recorded here has no effect.

## Rules

1. One row per exclusion. No row may be deleted; superseded entries are marked in `status`.
2. Every row names: the party, the specific clause violated, a public evidence link, the date written notice was sent, the cure deadline (notice date + 90 days), the current status, and the restore date if any.
3. **Silence rule.** If the licensor does not respond to an appeal within 14 days, the exclusion is suspended. If it is not handled within 30 days, rights are restored by default. Delay favours the party whose rights are at stake.
4. Appeals are opened as public issues in this repository, not by private email.
5. An entry with no evidence link is invalid on its face.

## Register

| Date | Party | Clause violated | Evidence | Notice sent | Cure deadline | Status | Restored |
|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | none | — |

## How to appeal

Open an issue titled `appeal: <date> <party>` and state which row you contest and why. Both sides argue in public. If the register owner does not reply within 14 days, the row is suspended automatically; after 30 days, it lapses.
