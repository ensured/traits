# Write and review traits

## Adopt traits on a project

Run `/traits:setup` in Claude Code, or ask OpenCode to load `setup`. It derives
traits from the code and from rules already written in your agent
instructions, asks you where the code or the rules disagree, and writes
`traits/AUDIT.md`. Read the proposed traits and merge them. See
[How it works](how-it-works.md) for each step.

No existing code has to change to adopt a trait. Code that predates a trait and
breaks it is tolerated until a change touches its file. `audit` lists that code
and the order of pull requests that would bring it into line. The one that
fixes a trait's last break sets `existing: aligned` in its file.

## Onboard a contributor

Use `architect` when someone wants to learn the codebase or has
opinions about its conventions but hasn't put them into words yet. Start
with their next change or something they often explain in review.

For a workflow change, `architect` reads the task and the tasks it depends
on. If one task writes a file that another reads, it opens both implementations
and asks about the conventions they share.

A project may also describe a **journey** in `journeys/<slug>.md`: what a
person or service observes from a trigger to an outcome. For example, a buyer
retries a purchase after losing the confirmation and receives the original
receipt. Requiring each payment adapter to pass the stored purchase key is a
coding convention that helps achieve that outcome. The architect can help
turn that convention into a trait. Journey files are optional.

Expect one question at a time. The architect asks what you would accept in
review, where that answer applies, how you would handle a counterexample,
and why the distinction matters. You can leave a choice open, skip it, or
stop. Agreed conventions go to `propose`. If you want to adopt a convention
before any code follows it, `propose` can write it without a Pattern section.
Existing code can be brought into line separately.

## Write a trait

1. Pick a recurring pattern and check where it applies in the code.
2. Add a file such as `traits/feature-flags.md` with a `description` of the
   pattern and a `when` field for the activity that calls for it.
3. Explain why the pattern exists and show a short snippet from the project.
   Document any allowed exceptions.
4. If the rule was written in your agent instructions, remove it from there.
5. Regenerate `traits/README.md`. A maintainer ratifies the trait by merging it.

Ask contributors and coding agents to read the index before changing code and
open each trait whose `when` field applies. Update or retire a trait when its
rationale changes. See the [file format](../plugins/traits/skills/index/SPEC.md) and
[worked examples](../examples/README.md).

## Review a change

Use `check` with `main...HEAD` to check a branch against the ratified
traits at the merge base. Run `/traits:check main...HEAD` in Claude Code
or ask OpenCode to load `check` and review that range. The review uses
the rules at the start of the diff and reports proposed rule edits separately.
For a saved diff, run `/traits:check change.diff --base <base-commit>`
in Claude Code or give OpenCode the file and its exact `--base <base-commit>`.

A break in what the change wrote is reported as a break. Older code in the
files the change edits is reported as a reminder, which never holds the change
up.

## Audit the code

Run `/traits:audit` to check every trait against all the code. It writes
`traits/AUDIT.md` with where the code follows each trait, every break, traits
that conflict with each other or with your written instructions, and an ordered
list of pull requests with a title for each. Run it again after each one.

## Claude Code commands

| Command | Use it to |
| --- | --- |
| `/traits:setup` | Adopt traits on a project, with a guide to the terms. |
| `/traits:architect` | Walk through a contributor's first change and draw out conventions worth proposing. |
| `/traits:derive` | Turn patterns in the code, and rules already written down, into traits. |
| `/traits:audit` | Report where the code follows each trait and plan the rest. |
| `/traits:check` | Review a diff against the applicable traits. |
| `/traits:capture` | Turn feedback about how code should be written into a proposal. |
| `/traits:propose` | Check and draft a trait for a pattern you describe. |
| `/traits:extract` | Find recurring conventions that surfaced in a code review. |
| `/traits:index` | Refresh the trait index. |
