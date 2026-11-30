# Trait file specification

<!-- traits-format: 2 -->

A trait describes a recurring code pattern so a reader can predict how unseen code
is written. The pattern holds wherever it applies, subject to documented exceptions.

## Location and naming

- One trait per file, in a `traits/` directory at the root of the repository. The
  directory stays flat.
- The file name is a short, stable, lowercase kebab-case slug and is the trait's
  identifier. It does not change when the wording does.
- `traits/README.md` is the index of every trait's `description` and `when`. It is
  generated from the files and never edited by hand.
- `traits/SPEC.md` is a copy of this document, so the format travels with the project.
- `traits/AUDIT.md` is the latest audit: where the code follows each trait, where it
  does not, and the order in which to bring the rest into line. It is generated and
  never edited by hand.

`README.md`, `SPEC.md` and `AUDIT.md` are not traits. Every other Markdown file in
`traits/` is.

The `traits-format` marker identifies the format described by the spec. An unmarked
project copy uses format 1. Keep the marker with the spec when copying it into a
project.

Format 2 adds the `existing` field and `AUDIT.md`. A format 1 trait file is a valid
format 2 trait file, so a format 1 project is upgraded by replacing its `traits/SPEC.md`
with this document.

## Frontmatter

| Field | Required | Meaning |
|---|---|---|
| `description` | Yes | One sentence stating what the code does. Positive, present tense and specific enough to check. |
| `when` | Yes | The situation in which the trait is relevant, described as an activity, independent of code layout. |
| `paths` | No | Globs for where the pattern lives. A hint for finding the pattern, not a limit on where violations are looked for. |
| `existing` | No | `aligned` once all the code that predates the trait follows it. Left out until then. |
| `check.test` | No | A test that fails when the trait is broken. Its failure message names the trait file. |
| `check.covers` | With `check.test` | The part of the trait the test verifies, in one sentence. |

Start the file with frontmatter between two `---` lines. Put `description` and
`when` on separate lines with double-quoted values.

## Body

Every section is optional, and they appear in this order:

1. **Opening paragraph**: what the description leaves out, in a few sentences.
2. **Why**: the reason the trait exists, confirmed by a person. It is the grounds for
   applying, bending or retiring the trait. Leave it out sooner than guess.
3. **Pattern**: a minimal snippet showing the shape to follow, trimmed from real code
   and containing nothing unrelated to the trait.
4. **Exceptions**: the conditions under which code may depart from the trait, and where
   such departures are recorded.

## Example

`traits/feature-flags.md`:

````markdown
---
description: "Feature flags are read through flags.is_enabled"
when: "Making behaviour depend on a feature flag"
existing: aligned
check:
  test: tests/architecture/test_flags.py::test_flags_are_read_through_is_enabled
  covers: "That no module outside flags/ reads the flag store"
---

Code that branches on a flag calls `flags.is_enabled(name, account)` for the current
account.

## Why

`is_enabled` records each evaluation so maintainers can measure usage when deciding
whether to retire a flag.

## Pattern

```python
if flags.is_enabled("bulk-export", account):
    return export_in_bulk(account)
```

## Exceptions

Start-up code that runs before the flag store is reachable reads `flags.DEFAULTS`.
````

## New code and existing code

A trait binds the code a change adds or edits from the moment it is ratified. Code
that predates the trait and breaks it is **tolerated until touched**: nobody has to fix
it to adopt the trait, and a change that edits a file containing it is reminded to
bring it into line, without being held up if it does not.

Existing code is brought into line by separate changes, one trait at a time, in the
order the audit gives. The change that fixes the last of it sets `existing: aligned`.
From then on any code that breaks the trait is a defect, wherever it is.

Tolerated code is not an exception. Exceptions say where departing from the trait is
right and stays right. Tolerated code is wrong and waiting its turn.

## Rules

- **One prediction.** If two parts of a trait can be violated independently, they are
  two traits.
- **Shape only.** One-off decisions, environment facts and domain knowledge are not
  traits.
- **State what the code does**, not what is forbidden.
- **One home.** A rule about the shape of code lives in its trait and nowhere else. When
  a rule written in the agent instructions or contributor documentation becomes a trait,
  it is removed from there, and those documents point to `traits/README.md`.
- **Ratified by merge.** A trait takes effect when a person merges its file. An agent
  proposes; it does not ratify. Adopting a trait requires no change to existing code.
- **Enforced by review.** Every trait is checked against each change by a reviewer,
  human or model, working from the file alone. `check` adds to that and does not
  replace it.
- **Retired by deletion.** When the why no longer holds, the file is removed.

## Lifecycle

Generate code, review and refine it, turn what the review established into traits,
ratify them, repeat. Alongside that, audit the code against the traits and bring what
predates them into line, one trait at a time.
