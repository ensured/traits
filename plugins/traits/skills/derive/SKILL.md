---
name: derive
description: Survey existing code and written conventions and propose traits for the patterns found, moving rules out of the agent instructions as they become traits, and surface the few patterns that need a person's ruling. Use when adopting traits on a codebase or an area of it, or when asked what conventions the code already has. To adopt traits on a project from scratch, use setup, which runs this.
argument-hint: "[path]"
---

# Derive traits from existing code

Find the shapes the code already repeats, and the rules about shape that are already
written down, and turn both into proposed trait files.
Load `index` and follow its `--check-spec` instructions first. Stop if
the check fails. Read `traits/SPEC.md`. If the project has no copy, read
`SPEC.md` from the base directory of the loaded `index` skill. In
Claude Code, the bundled file is at `${CLAUDE_SKILL_DIR}/../index/SPEC.md`.

Use the path from the request as the scope. With no path, cover the whole
repository.

You propose. A person ratifies by merging, so write files but never commit them.

Adopting a trait asks nothing of existing code. Code that breaks a new trait is
tolerated until touched, as the spec describes, so derive writes the trait, counts the
breaks and moves on. Bringing that code into line is the job of `audit`.

This is the step where judgement matters most, and its results are read by every later
session. Run it on the most capable model available, and give the survey agents that
model too where the harness lets you choose.

## 1. Collect what is already written

Read `traits/README.md`, and read the trait files directly if the index is missing or
stale. A pattern an existing trait covers is not a new finding.

Then read the project's agent instructions (`AGENTS.md`, `CLAUDE.md` and files they
include), contributor documentation and linter configuration, and list every rule in
them about the shape of code: where a kind of thing lives, how it is named, what it
takes and returns, how it fails, how it is tested. Each one is a **written rule** and a
candidate trait, whatever the code does. Note the file and lines it came from and any
reason it gives.

| What the document says | What it is |
|---|---|
| A rule about the shape of code | A written rule: a candidate trait |
| Process, such as how to propose a dependency or who approves what | Not a trait. Leave it where it is |
| An environment fact, such as how to run the tests | Not a trait. Leave it where it is |
| Domain knowledge or a one-off decision | Not a trait. Leave it where it is |
| Something a linter or formatter already enforces | Not a trait. The tool is its home |

## 2. Read the review history

The code shows what was written. Past reviews show what people asked for, which is the
better evidence of what the team wants. If the repository's pull requests are
reachable, use the repository host's tools to read reviews of recently merged changes
in scope. On GitHub, the following commands list recent merges and read the review of
pull request 123.

```bash
gh pr list --state merged --limit 100 --json number,title,files
gh pr view 123 --json reviews
gh api --paginate 'repos/{owner}/{repo}/pulls/123/comments'
```

Keep to pull requests that changed files in scope and had comments from human
reviewers. Ignore automated comments, and treat an automated code reviewer's remarks as
bug reports, never as statements about shape. Say how many pull requests you read.

Use what you find in three ways:

- **Candidates.** A remark that reviewers make more than once about the shape of code,
  such as "this belongs in…" or "we name these…", is a candidate even if the code
  counts alone would not have surfaced it.
- **Direction for a split.** When the code is divided between variants, the reviews
  often show which one people ask for, and commit dates show which is newer.
- **Rules cited but written nowhere.** A reviewer may cite a rule that no document
  holds and that the code only partly follows. Treat it as a written rule whose source
  is the review.

If the history cannot be reached, say so and carry on from the code alone.

## 3. Survey

For one package or directory, survey it yourself. For anything wider, split it into
areas that do not overlap, following the project's own boundaries (for example its
services, its layers, its tests), and give each to a read-only agent in parallel. Say
how many agents that is before starting them: a whole repository is minutes of work
for a dozen agents, not a quick command. Tell every agent:

- Which written rules and existing traits to count the code against.
- Which code follows each pattern and which code departs from it, with counts and file
  and line references for both.
- Which generated and vendored code to exclude.
- Where to label estimated counts.
- That it cannot run the project, if it cannot.

Look for what lets someone predict code without reading it: where a kind of thing lives,
how it is named, what it takes and returns, how it fails, how it is tested.

## 4. Sort the candidates

Because a new trait tolerates the code that breaks it, a pattern does not have to hold
everywhere to be written down. Keep decisions for the cases where the right answer is
not visible in the code.

| What you found | What it is | What to do |
|---|---|---|
| Holds across its scope, with no departures | A trait, already aligned | Write it with `existing: aligned` |
| Holds, with departures | A trait | Write it and list the departures as breaks |
| A clear majority with a real minority | A trait for the majority | Write it, list the minority as breaks, and say in the report that the majority was chosen |
| A written rule the code mostly follows | A trait | Write it, list the breaks, move the rule (step 7) |
| A written rule the code mostly breaks | A trait the code has not caught up with | Write it, give the counts, and flag it in the report so the person can confirm they still want it |
| An even split, or a majority that looks like a mistake | A decision | Put it to the user (step 9) |
| A written rule the code contradicts everywhere, or two written rules that contradict each other | A decision | Put it to the user (step 9) |
| Too few occurrences to establish a convention | Insufficient evidence | Leave it out |

Use counts to describe the strength and limits of the evidence.

- **Count places the pattern could apply**, and say what you counted: call sites,
  functions or files give different ratios.
- **Leave out places it does not apply to**, such as empty stubs.
- **Check whether departures share a reason.** A small group may reflect a deliberate
  exception, which belongs in the trait's Exceptions, or a competing convention.

Then two tests of judgement:

- **Common is not the same as good.** If the majority variant looks like a mistake, say
  so and treat it as a decision.
- **Would knowing it change how someone writes or reviews code?** A pattern that holds
  but does not matter, such as a decorative habit, is not worth a file. Drop it.

## 5. Verify before writing

Agent reports arrive sounding certain. For every candidate you intend to write, rerun
the count yourself and open the code the pattern will be taken from. Drop a claim you
cannot reproduce.

- **Recount across the whole scope.** An agent that surveyed one area undercounts a
  pattern that crosses areas, and never sees a variant that lives somewhere else.
- **Check what a ratio was a ratio of.** "Every route has a summary" may be every route
  in the router modules and none of the routes declared elsewhere.
- **Check the check.** A count that comes back zero may be a broken search.

## 6. Look for the reason

For each trait you intend to write, look for its Why in this order, and stop at the
first one you find.

1. A reason stated in the written rule it came from.
2. A reason a human reviewer gave, quoted with the pull request number.
3. A comment or docstring beside the pattern.
4. The commit that introduced the pattern, or converted code to it, and that commit's
   pull request. Find it with the history search for a token the pattern always
   contains, for example `git log -S'<token>' --reverse -- <paths>`, then read the
   commit message, the pull request description and its review.

Quote, never infer. Say where each reason came from and who gave it.

A reason in a pull request description or commit message that a model may have written
is a lead, not a Why. Leave it out of the file and list it in the report for the person
to confirm. If the reason lives somewhere you cannot read, such as a linked design
document, say where.

Most traits will still have no Why. That is expected: say which, so the person
ratifying can supply them.

## 7. Write the proposed traits and move the written rules

One file per trait in `traits/`, following the spec. In particular:

- **One prediction per file.** If two parts could be broken separately, write two files.
- **Name the slug for its area** when the trait is local to one, as in `cli-errors`,
  so related traits sort together in the index.
- **The pattern is trimmed from real code**, never composed. Do not invent a function
  name, a test name or a signature. If no code follows the trait yet, leave the Pattern
  out.
- **Never infer a Why.** A plausible reason you made up reads as fact once merged.
- **Set `existing: aligned` only when you counted no breaks** across the trait's whole
  scope. Otherwise leave the field out.
- **Tolerated code is not an exception.** Do not write "existing code is exempt" under
  Exceptions. Exceptions are for departures that are right and stay right.
- **Record `check` only for a test that exists**, and say in `covers` how much of the
  trait it verifies.

Then, for each written rule that became a trait, remove the rule from the document it
came from. A rule lives in one place.

- Remove only what the trait now says. Leave process, environment facts and domain
  knowledge where they are.
- If the rule gave a reason, make sure the trait's Why quotes it before you delete it.
- Where a section loses rules, leave one line in their place pointing to
  `traits/README.md`. If the whole section went, replace it with that line.
- Leave the linter configuration alone.
- Do not commit. The person reviews the trait files and the edited documents together.

After writing, run `index` to generate the index, install the specification if
needed and add the reading guidance to the agent instructions.

## 8. Check the traits against each other

Read the index you just generated as a whole. Report, and do not silently fix:

- two traits that cannot both be followed by the same code;
- a trait whose own Pattern breaks another trait;
- a trait that a document you did not edit still contradicts.

## 9. Report

Lead with what needs a person. Keep the rest short and point to the files.

**Decisions.** Put these first, in this order, and ask them as questions the user can
answer in a word. If you can ask structured questions, ask them a few at a time with
your recommendation first; otherwise list them.

1. Splits where the smaller side looks like a mistake.
2. Written rules the code contradicts, and rules that contradict each other.
3. Even splits where the choice affects many places.
4. Everything cosmetic, as a single question: "Take the more common variant for each of
   these?", with the list.

For each one give the question in one line, each variant with its count and one real
example, and your recommendation with its reason. Nothing is written for a decision
until the user answers it. When they pick a variant, write the trait and count the other
sites as breaks. If they describe something else, write that. If they decline, leave it
open for a later run. Regenerate the index after writing.

**Conflicts.** Anything from step 8.

**Proposed traits.** A table of slug, description, how many places follow and break it,
and whether it is `aligned`. Mark the traits that came from a written rule, the ones
where you chose a majority, and the written rules the code mostly breaks. Say how many
pull requests' reviews you read.

**Reasons.** Which traits have a Why and where each came from, so the person ratifying
can confirm it. Which have leads to confirm. Which have none.

**Moved rules.** For each document you edited, which rules left it and which traits
hold them now.

**Next.** Tell the user that the traits take effect when they merge them, that no
existing code has to change first, and that `audit` lists the breaks and the order
in which to fix them.
