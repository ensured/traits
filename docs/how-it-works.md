# How Traits works

A trait is a short Markdown file that states one recurring pattern in your code, so that
a person or a coding agent can predict how unseen code is written. This page walks
through what happens at each step, from an untouched repository to traits that are
checked on every change.

The numbers in the examples come from one adoption, on a Python monorepo of about 330
source files and 310 test files.

## The short version

```text
/traits:setup
```

One command explains the terms, derives the traits, asks you a few questions and writes
a plan. You read the proposed traits and merge them. No existing code has to change
first. Everything below is what that command does and what follows it.

## Terms

| Term | Meaning |
|---|---|
| Trait | One pattern, one file in `traits/`: what the code does, and when it matters |
| Index | `traits/README.md`, one row per trait. Generated. It is what an agent reads first |
| Why | The reason for a trait, quoted from a person. Left out when nobody has given one |
| Pattern | A snippet trimmed from your real code that shows the shape |
| Exception | A stated condition under which departing from a trait is right |
| Propose | What an agent does: write a trait file and leave it uncommitted |
| Ratify | What a person does: merge the trait. From then on it is in force |
| Break | Code that does not do what a trait says |
| Tolerated | Code that broke a trait before the trait existed. Nobody has to fix it to adopt the trait |
| Reminder | What `check` gives a change that edits a file with tolerated code in it. It never blocks |
| Aligned | A trait all code follows. From then on a break anywhere is a defect |
| Decision | A question for you, where the code or the written rules disagree |
| Audit | `traits/AUDIT.md`: where the code follows each trait, where it does not, and the order to fix it in |

Three rules shape everything else:

- **An agent proposes; a person ratifies.** Every skill writes files and never commits
  them. A trait takes effect when a person merges it.
- **A Why is quoted, never inferred.** A plausible reason a model made up reads as fact
  once merged, so a trait with no sourced reason has no Why section.
- **Adopting a trait asks nothing of existing code.** A trait binds new and edited code
  from the day it is merged. Older code is brought into line later, one trait at a time.

## Step 1. Install

```text
/plugin install traits --marketplace ensured/traits
```

The plugin is enabled in the project's `.claude/settings.json` and its skills appear in
the session. Nothing is written to `traits/` yet.

## Step 2. Run setup

```text
/traits:setup
```

Setup explains what is about to happen, checks that you are on a branch and that it can
read your pull requests, and says how much work a whole repository will be. Then it runs
the steps below. Run it on the most capable model you have: deriving is where judgement
matters most, it happens once, and every later session reads the result.

### Derive

`derive` produces the proposed traits. In order, it:

1. **Collects what is already written.** Rules about the shape of code in your agent
   instructions (`AGENTS.md`, `CLAUDE.md`) and contributor documentation each become a
   candidate trait. Process, environment facts and domain knowledge stay where they are.
2. **Reads the review history.** Human review comments on recently merged pull requests
   show what the team asks for, which the code alone does not.
3. **Surveys the code.** For a whole repository it splits the code into areas that do
   not overlap and gives each to a read-only agent. Each reports candidate patterns with
   counts: how many places a pattern could apply, how many follow it, and every place
   that departs, with file and line.
4. **Sorts the candidates.**

   | What the survey found | What it becomes |
   |---|---|
   | Holds everywhere | A trait, already aligned |
   | Holds with departures, or for a clear majority | A trait. The rest are breaks, tolerated until touched |
   | A written rule, whatever the code does | A trait, with the breaks counted |
   | An even split, a majority that looks like a mistake, or rules that contradict | A decision for you |
   | Too few occurrences | Left out |

5. **Verifies.** It reruns each count itself and opens the code each pattern is taken
   from. Claims it cannot reproduce are dropped.
6. **Looks for the reason.** For each trait it checks the written rule, the reviews, the
   comments beside the pattern, and the commit and pull request that introduced it.
7. **Writes one file per trait**, and removes each written rule it captured from the
   document it came from, so a rule lives in one place.
8. **Checks the traits against each other** for conflicts.

What to expect:

- **It is not a quick command.** On the example repository the survey was ten agents
  running in parallel for about seven minutes, followed by verification and writing.
- **Verification matters.** Agents that each see one area undercount patterns that cross
  areas. One reported a pattern at 51 of 53; counted across the repository it was 57
  against 5, with a third variant the agent never saw.
- **Most traits arrive without a Why.** In the example about a quarter had one. Reasons
  were found in code comments, in the written rules and in older pull request
  descriptions written by people. Review comments supplied almost none: reviewers ask
  for a shape and rarely say why. Patterns that began in commits with no message leave
  no record at all. You are the source for the rest.

### Decisions

A decision is a question only a person can answer. Setup asks them a few at a time, in
this order, each with a recommendation:

1. Splits where the smaller side looks like a mistake. For example, 20 request handlers
   declared `async` that make blocking calls.
2. Written rules the code contradicts, and rules that contradict each other.
3. Even splits that affect many places.
4. Everything cosmetic, as one question: take the more common variant for each?

Each answer writes a trait. A question you leave open stays open for a later run.

### Audit

`audit` checks every trait against all the code and writes `traits/AUDIT.md`:

- where the code follows each trait, with counts and directories;
- every break, by file and line;
- traits that conflict with each other, and rules in your instructions that duplicate or
  contradict a trait;
- traits with no Why, or whose paths, pattern or test have gone stale;
- **the order of work**: a list of pull requests that would bring the remaining code into
  line, one trait each, with a title for each in your commit convention.

Defects come first in that order, then traits with a few mechanical breaks, then larger
work, and last anything with consequences outside the code, such as a rename that
changes a public interface.

## Step 3. Ratify

Read the proposed traits, starting from `traits/README.md`. Check that each says what
you mean, and add the Why where you know it. Then merge `traits/` and the edited
instruction files as one pull request with no code changes in it, for example
`docs(traits): adopt traits`.

From that merge the traits are in force for new and edited code. Until then they are
proposals: `check` reads traits from the base of the change it is checking, so an
unmerged trait is invisible to it.

## Step 4. Agents read the traits

Setup adds this to your agent instructions:

> Before writing code, read `traits/README.md` and open every trait whose `when`
> matches the work.
>
> When you edit a file, bring the code you touch into line with the traits, even
> where it broke them before you arrived.
>
> When the user corrects the shape of code you wrote, finish the work, then find out
> whether it is a general rule and why, and propose it as a trait.

What this buys: in a small trial, two less capable models each built the same feature
with and without the traits. Without them, both followed 12 of the 14 traits that
applied and missed the same two. One of the two was a lock that every scheduled job
takes; both models noticed it in neighbouring code and left it out because the task did
not ask for it. With the traits, both followed all 14. Reading the traits cost 7 to 13
percent more tokens. That is one run per case, so read it as an illustration.

## Step 5. Check changes

```text
/traits:check main...HEAD
```

`check` pins the comparison to exact commits, reads the traits as they stand at the
base commit, and decides from each trait's `when` whether the change does that activity.

For the lines the change wrote, each applicable trait gets a verdict:

| Verdict | Meaning |
|---|---|
| Follows | The change does what the trait says |
| Breaks | It does not; the report cites file and line and the fix the trait implies |
| Excepted | It departs in a way the trait's Exceptions allow |
| Unclear | The trait's wording does not settle it |

For older code in the files the change edits, a break of a trait that is not yet
`aligned` is a **reminder**. The author is in the file, which is the cheapest moment to
fix it, and the change passes either way.

The report also lists traits the change makes stale, edits the change proposes to
`traits/` itself, and new shapes no trait covers.

## Step 6. Bring the rest into line

Work through the order of work in `traits/AUDIT.md`, one pull request at a time. None of
it is urgent. Each pull request changes code for one trait, so a reviewer can check it
against one file. The one that fixes a trait's last break sets `existing: aligned` in
that trait's file, and from then on any break of it is reported as a break wherever it
is.

Run `audit` again after each one, or on a schedule. It reports what moved: traits newly
aligned, breaks fixed, and breaks that are new.

## Step 7. Keep the traits current

Three skills add traits after adoption. Each checks the idea against the existing traits
and counts how far the code follows it before writing anything.

| When | Skill | What it does |
|---|---|---|
| You correct how an agent shaped some code | `capture` | Finishes the work first, then asks once whether the correction is a general rule and why |
| You state a rule ("we always…") | `propose` | Restates it as a trait, tells you how it fits and how much code breaks it, then writes it |
| A pull request has been reviewed | `extract` | Reads what reviewers asked for and how the code changed in answer, and proposes traits from the shape remarks |

Run `index` after adding, rewording, renaming or deleting a trait file. When a trait's
reason no longer holds, delete the file: that retires it.

## The loop

Generate code, review it, turn what the review established into traits, ratify them,
repeat. Alongside that, audit the code and bring what predates the traits into line, one
trait at a time.
