---
name: audit
description: Audit the whole codebase against its traits and write traits/AUDIT.md, which shows where the code follows each trait, where it breaks it, which traits conflict with each other or with the written instructions, and the order of pull requests that would bring the remaining code into line. Use after adopting traits, when asked how consistent the code is, what is left to fix or what to fix next, or before marking a trait aligned.
argument-hint: "[path] [--trait <slug>]"
---

# Audit the code against the traits

`check` looks at one change. This looks at everything: every trait against all the code
it applies to, and the traits against each other. It writes the result to
`traits/AUDIT.md` and proposes the order in which to bring the remaining code into line.

Load `index` and follow its `--check-spec` instructions first. Stop if the check
fails. Read `traits/SPEC.md` and `traits/README.md`, and read the trait files directly if
the index is missing or stale. If there are no traits, say so and suggest `setup`.

With a path, audit only the code under it. With `--trait`, audit only that trait. A
partial audit says so at the top of the report and leaves `existing` fields alone.

The audit reads the traits in the working tree, so it covers proposed traits as well as
ratified ones. Mark a trait that is not yet on the default branch as proposed.

You report. Do not change code, and do not commit.

## 1. Check the traits against each other

Read every trait in full before reading any code. Report each of these as a
**conflict**, naming both traits and the code that could not satisfy both.

| Conflict | Example |
|---|---|
| Two traits that the same code cannot both follow | One says handlers return a model instance, another that they return a dictionary |
| A trait whose own Pattern breaks another trait | A Pattern that catches `except Exception as e` beside a trait that spells names out |
| An Exceptions section that swallows another trait | "Tests may do anything" beside a trait about how tests build data |
| Two traits that state the same prediction | Wording differs, verdicts never would |
| One trait that makes two predictions | Parts that could be broken separately |

A conflict needs a person's ruling. Say which trait you would change and why, and carry
on with the audit using the traits as written.

## 2. Check the traits against what else is written

Read the agent instructions (`AGENTS.md`, `CLAUDE.md` and files they include) and the
contributor documentation.

| Finding | What to report |
|---|---|
| A rule there that a trait also states | A **duplicate**. The spec gives a rule one home: name the lines to remove |
| A rule there that contradicts a trait | A **contradiction**. Name both and ask which stands |
| A rule about the shape of code that no trait holds | **Uncaptured**. A candidate for `propose` or `derive` |
| No instruction to read `traits/README.md` before writing code | **Unread**. Nothing makes an agent open the traits |

## 3. Check each trait's health

| Finding | What to report |
|---|---|
| No Why | List it, so a person can supply the reason |
| `paths` that match no file | Stale paths |
| A Pattern that no longer appears in the code it was trimmed from | Stale pattern |
| A `check.test` that does not exist | Stale check |
| An index that does not match the trait files | Stale index. Run `index` |

## 4. Count the code against each trait

For each trait, find every place its `when` applies and sort each into follows,
breaks or excepted. `paths` says where to start looking, not where to stop.

For one package, do it yourself. For a whole repository, split the code into areas that
do not overlap and give each to a read-only agent in parallel, with the traits that can
apply there. Say how many agents before starting them. Ask each agent for:

- per trait, how many places follow it and which directories they are in, with two or
  three examples by file and line;
- every break, by file and line, with a few words on what the trait expects there;
- every place it judged excepted, and under which condition;
- which counts are estimates.

Then verify, as `derive` does: rerun the counts for any trait whose numbers will decide
something, recount across the whole scope any pattern that crosses areas, and check that
a zero is a real zero. Mark what you did not recount.

Say plainly which traits you could not count. Some describe a judgement, such as what an
endpoint asks its caller for, and cannot be settled by search. List them as not counted
and do not guess.

## 5. Classify the breaks

For each trait with breaks, decide what fixing them involves.

| Kind | Meaning |
|---|---|
| Defect | The break changes behaviour or loses data, such as a missing lock or a wrong value. Fix first, whatever the trait's place in the order |
| Mechanical | The same small edit at every site, with no caller affected |
| Needs judgement | Each site has to be read and decided |
| Has consequences | Fixing it changes something outside the code: callers, a stored schema, a public interface, generated clients, operational history |

Some breaks are not worth fixing. A rename that would orphan run history, or a stored
field that would need a migration, can stay tolerated for good. Say so, and suggest the
trait gain an exception that names the condition.

## 6. Order the work

Propose the changes that bring the code into line, as a list of pull requests.

- **One trait per pull request.** Split a trait across several only when it has more
  sites than one review can hold, and then by area. Combine traits in one only when
  each has a handful of one-line fixes.
- **Each pull request changes code for its traits and nothing else**, so a reviewer
  can check it against one file in `traits/`.
- **The pull request that fixes a trait's last break sets `existing: aligned`** in that
  trait's file. If a trait is split, the last part does it.

Put them in this order:

1. Defects.
2. Conflicts and contradictions that need a ruling, as questions, since later work
   depends on the answers.
3. Traits with few, mechanical breaks. Each one finished is a trait that is fully
   enforced from then on.
4. Larger mechanical work.
5. Work that needs judgement.
6. Work with consequences, each with what it affects.

Give every pull request a title in the project's commit convention. Read recent history
to find it. If the project has none, use Conventional Commits: a type, an optional
scope, and what the change does in the imperative.

| The change | Type |
|---|---|
| Fixes a defect | `fix` |
| Changes shape without changing behaviour | `refactor` |
| Touches only tests | `test` |
| Touches only documentation or the traits themselves | `docs` |

For example: `fix(airflow): bind the provenance source in download tasks`,
`refactor(api): make route handlers plain functions`,
`test(internal-api): assert status codes with status constants`.

For each one also give the trait, the number of sites, the files, and the kind from
step 5.

## 7. Set `existing` where the audit proves it

After a full audit only:

- A trait with no breaks and no `existing` field: add `existing: aligned`, and say so in
  the report.
- A trait marked `existing: aligned` that has breaks: do not change it. Report it at the
  top as a regression, with the breaks, because code got past review.

Run `index` if you changed any trait file.

## 8. Write the report

Replace `traits/AUDIT.md` with the sections below, in this order. Leave out a section
that has nothing in it, except the summary.

```markdown
# Trait audit

Generated by the Traits audit skill; do not edit. Commit <id>, <date>. <Scope, if partial.>

## Summary

| | Traits | Places |
|---|---|---|
| Aligned: all code follows | <n> | |
| Tolerated: old code still breaks | <n> | <breaks> |
| Not counted | <n> | |

## Needs a ruling

<Conflicts and contradictions, each as a question with a recommendation.>

## Regressions

<Traits marked aligned that have breaks.>

## Where the code stands

| Trait | Existing | Follows | Breaks | Where it holds |
|---|---|---|---|---|
| [<slug>](<slug>.md) | aligned or tolerated | <n> | <n> | <directories, with counts> |

## Breaks

### <slug> (<n>, <kind>)

- `<file>:<line>` <what the trait expects there>

## Order of work

1. `<title>`: <slug>, <n> sites, <kind>. <Files or areas.>

## Written elsewhere

<Duplicates to remove, contradictions, uncaptured rules.>

## Trait health

<Traits with no Why, stale paths, patterns and checks.>

## Not counted

<Traits the audit could not count, and why.>
```

Order the table in "Where the code stands" with the most breaks first. Under "Breaks",
list every site for a trait with fewer than fifty; for more, list them grouped by file
with a count per file.

## 9. Tell the user

In a few lines: how many traits are aligned and how many tolerated, anything that needs
a ruling as a question, any regression, and the first three pull requests in the order
of work. Point to `traits/AUDIT.md` for the rest.

If the user asks you to carry out a step from the order of work, make that one change
on its own branch, set `existing: aligned` if it finishes the trait, run `index`, and
stop for review. Do not start the next step in the same change.

## Running it again

Run the audit again after each pull request in the order of work, or on a schedule.
Compare with the previous `traits/AUDIT.md` before replacing it, and report what moved:
traits newly aligned, breaks fixed, and breaks that are new since last time.
