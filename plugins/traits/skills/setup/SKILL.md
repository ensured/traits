---
name: setup
description: Adopt traits on a project in one command. Explains what traits are and the terms used, derives traits from the code and from rules already written in the agent instructions, asks the few questions that need a person, audits the code and hands over a plan. Use when a project has no traits/ directory, when the user asks to set up, adopt, start with or get started with traits, or asks how traits work or what to do next.
argument-hint: "[path]"
---

# Set up traits

One command takes a project from nothing to proposed traits, an audit and a plan. Run
the steps in order. Do not skip the explaining: someone running this for the first time
does not yet know what a trait is, what they will be asked, or what is expected of
them afterwards.

You propose. A person ratifies by merging, so write files but never commit them.

If the project already has traits, do not start again. Show the guide in step 1, then
report where the project stands and what comes next: proposed traits waiting to be
merged, decisions left open, how many traits are aligned and how many tolerated, and the
next pull request in `traits/AUDIT.md`. Offer `derive` for an area that has no traits
yet, and `audit` if the audit is missing or old.

## 1. Explain

Before doing anything, tell the user what traits are and what is about to happen. Use
this, adapted to the project, and keep it about this long.

> **What a trait is.** A short file in `traits/` that states one recurring pattern in
> your code, such as "every scheduled job takes the shared lock". People and coding
> agents read the traits before writing code, and changes are checked against them.
>
> **What happens now.**
> 1. I read your code, the rules already written in your agent instructions, and your
>    recent code reviews.
> 2. I write one proposed trait per pattern, and move the written rules into traits so
>    each rule lives in one place.
> 3. I ask you a few questions where the code or the rules disagree.
> 4. I audit the code against the traits and write a plan for the rest.
>
> **What it asks of you.** Answer the questions, read the proposed traits, and merge
> them. No existing code has to change first.

Then give the terms. Show this table as it is.

| Term | Meaning |
|---|---|
| Trait | One pattern, one file: what the code does, and when it matters |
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

## 2. Check the ground

Check each of these and say what you found in one line each. Fix what you can.

| Check | If it fails |
|---|---|
| The project is a Git repository | Stop and say so |
| The current branch is not the default branch | Create a branch for the adoption, following the project's own branching rules if its instructions give any, and say which |
| The working tree has no unrelated uncommitted changes | Say what is there and ask whether to carry on |
| The repository host's tool can read pull requests (for example `gh auth status`) | Carry on without review history and say that reasons and directions from past reviews will be missing |
| Agent instructions exist (`AGENTS.md`, `CLAUDE.md`) | Carry on. Step 6 will ask where the reading guidance should go |

Then settle the scope. With a path, use it. Without one, cover the whole repository, and
say what that will cost before starting: roughly how many areas it splits into, so how
many survey agents, and that it takes minutes. If the repository is large, offer to
start with one area, and name the one you would pick.

Say which model the session is running. Deriving is where judgement matters most and it
happens once, so if a more capable model is available, suggest the user switch to it
before going on.

## 3. Prepare the directory

Run `index`. On a new project it installs `traits/SPEC.md` and writes an empty index.

## 4. Derive

Run `derive` on the scope, all of it: collecting written rules, reading the review
history, surveying, verifying, looking for reasons, writing the traits, moving the
written rules out of the documents they came from, and checking the traits against each
other.

Keep the user informed while it runs: when the surveys start and how many there are,
and when each stage finishes.

## 5. Ask the decisions

Put `derive`'s decisions to the user in the order it gives, a few at a time, with your
recommendation first. Ask the cosmetic ones as one question. Write a trait for each
answer as it comes and regenerate the index at the end.

Do not press for an answer. A decision the user leaves open stays open, and setup goes
on without it.

## 6. Make sure the traits get read

Check that the agent instructions now tell an agent to read `traits/README.md` before
writing code. `index` adds that guidance when it can find the instructions. If it could
not, ask the user which file to put it in. A project where nothing points at the traits
has adopted nothing.

## 7. Audit

Run `audit` on the same scope. It writes `traits/AUDIT.md`: where the code follows each
trait, where it breaks it, anything that needs a ruling, and the pull requests that
would bring the rest into line, in order, with a title for each.

## 8. Hand over

Finish with a short account of what exists now and what to do with it. Keep to this
shape.

**What I wrote.** How many traits, how many came from rules that were already written,
how many have a Why, and which documents lost rules to traits. How many decisions are
still open.

**Where the code stands.** How many traits are aligned and how many tolerated, and
anything that needs a ruling, as a question.

**What to do now.**

1. **Read the traits.** Start with `traits/README.md`. For each trait, check that it
   says what you mean. Add the Why where you know it: you are the source for it.
2. **Ratify.** Commit the `traits/` directory and the edited instruction files and merge
   them as one pull request, with no code changes in it. Suggest a title in the
   project's commit convention, for example `docs(traits): adopt traits`. From that
   merge the traits are in force for new and edited code.
3. **Bring the rest into line, one pull request at a time.** Name the first three from
   the order of work in `traits/AUDIT.md`, with their titles. Say that none of them is
   urgent, that each can be asked for by its number, and that `audit` can be run again
   at any time to see what is left.

**From now on.** One line each:

- `check` before asking for review. It reports breaks in what a change wrote, and
  reminders for old code in the files it touched.
- `capture` happens on its own when you correct how code was shaped.
- `propose` when you want to state a rule yourself.
- `extract` after a pull request whose review pushed on how code was shaped.
- Delete a trait's file to retire it.

Do not commit, push or open a pull request unless the user asks.
