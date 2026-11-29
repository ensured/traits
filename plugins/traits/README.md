# Traits

Traits document recurring code patterns as short Markdown files in a project's
`traits/` directory. Contributors and coding agents use them to follow project
conventions and review changes.

In Claude Code 2.1.275 or later, run this in a session.

```text
/plugin install traits --marketplace ensured/traits
```

| Skill | Use it to |
| --- | --- |
| `trait-derive` | Find recurring patterns in an area of the codebase. |
| `trait-capture` | Turn feedback about how code should be written into a proposal. |
| `trait-propose` | Check and draft a trait for a pattern you describe. |
| `trait-extract` | Find recurring conventions that surfaced in a code review. |
| `trait-check` | Review a diff against the applicable traits. |
| `trait-index` | Refresh the trait index and set up `traits/` on first use. |

The trait file format is in [SPEC.md](skills/trait-index/SPEC.md). Documentation
and worked examples are at https://github.com/ensured/traits.
