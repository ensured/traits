# Traits

Traits document recurring code patterns as short Markdown files. Contributors
and coding agents use them to follow project conventions and review changes.

## Install

Use Git credentials with read access to `ensured/traits`. In Claude Code
2.1.275 or later, run this in a session.

```text
/plugin install traits --marketplace ensured/traits
```

For OpenCode, copy the skills into your project. See
[Install from a local checkout or ZIP](docs/install.md#opencode).

## Get started

Run one command in the project, on the most capable model you have.

```text
/traits:setup
```

It explains the terms, derives traits from your code and from the rules already
in your agent instructions, asks you the few questions that need a person, and
writes an audit with a plan. Adopting traits does not require changing any
existing code.

In Claude Code, start an onboarding conversation with a change you want to make.

```text
/traits:architect I'm adding my first CLI command here.
```

In OpenCode V2, use `@architect` with the same prompt.

- [How it works](docs/how-it-works.md)
- [Write and review traits](docs/workflow.md)
- [Install from a local checkout or ZIP](docs/install.md)
- [Trait file format](plugins/traits/skills/index/SPEC.md)
- [Examples](examples/README.md)
- [Build a release](docs/releasing.md)
