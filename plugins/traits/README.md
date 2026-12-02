# Traits

Traits document recurring code patterns as short Markdown files in a project's
`traits/` directory. Contributors and coding agents use them to follow project
conventions and review changes.

In Claude Code 2.1.275 or later, run this in a session.

```text
/plugin install traits --marketplace ensured/traits
```

Then run `/traits:setup` in your project.

| Skill | Use it to |
| --- | --- |
| `setup` | Adopt traits on a project in one command, with a guide to the terms. |
| `architect` | Walk through a contributor's first change and draw out conventions worth proposing. |
| `derive` | Turn patterns in the code, and rules already written down, into traits. |
| `audit` | Report where the code follows each trait and plan the rest. |
| `check` | Review a diff against the applicable traits. |
| `capture` | Turn feedback about how code should be written into a proposal. |
| `propose` | Check and draft a trait for a pattern you describe. |
| `extract` | Find recurring conventions that surfaced in a code review. |
| `index` | Refresh the trait index. |

The trait file format is in [SPEC.md](skills/index/SPEC.md). Documentation
and worked examples are at https://github.com/ensured/traits.
