# Install Traits

## Claude Code

Register the GitHub marketplace and install the plugin. Your Git client needs
read access to `ensured/traits`.

```sh
claude plugin marketplace add ensured/traits
claude plugin install traits@traits
```

From a source checkout, register the local marketplace with
`claude plugin marketplace add "$PWD"`.

Start Claude Code in the project where you want to use Traits. For a single
session, run `claude --plugin-dir /path/to/plugin` from that project. Use the
checkout's `plugins/traits/` directory or the extracted plugin ZIP.

For a standalone install, extract the skills ZIP into your project's
`.claude/skills/`, or copy every directory from `plugins/traits/skills/`
there. Invoke standalone skills without the `traits:` prefix. Their names are
short (`setup`, `check`, `index`), so check that your project has no skill of
the same name first.

## OpenCode

Extract `traits-skills-<version>.zip` into `.opencode/skills/`. Download the
ZIP from [GitHub Releases](https://github.com/ensured/traits/releases), or copy
every directory from a source checkout's `plugins/traits/skills/`
directory. Keep `SPEC.md` alongside `index/SKILL.md`.

The [Skills CLI](https://github.com/vercel-labs/skills) can also install the
skills from `ensured/traits` for OpenCode. Follow its own instructions.

Ask OpenCode to use `setup` to adopt traits on your project. In OpenCode V2,
you can invoke the skill with `@setup`.

## Direct use

Any editor can read and edit trait files. To generate the index directly, run
this from the target project root with Bash and `awk` installed.

```sh
/path/to/traits/tools/generate-index.sh
```

The generator creates `traits/README.md` and installs `traits/SPEC.md` on
first use. Pass `--check-spec` to verify compatibility before editing. An
unmarked spec uses format 1. A format 1 project is upgraded to format 2 by
replacing its spec, which the generator does; no trait file changes. For any
other difference, use a matching Traits release or migrate the project traits
and spec together. The generator leaves `traits/AUDIT.md` alone.
