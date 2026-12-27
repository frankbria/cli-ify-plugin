# cli-ify

[![Follow on X](https://img.shields.io/twitter/follow/FrankBria18044?style=social)](https://x.com/FrankBria18044)

> A Claude Code skill that turns your skills, commands and agents into standalone command-line tools.

Some of what you've built as Claude Code skills doesn't need a model at all: scanning files, syncing repos,
checking a project before a commit. `cli-ify` helps Claude convert those into plain Bash (Linux and macOS)
or PowerShell (Windows) scripts. You can run them by hand, call them from CI, or hand them to an agent as
an ordinary shell command. It also checks first whether a capability is worth converting, and says so when
it isn't.

Here's the example CLI in [`examples/`](examples/), converted from a `verifying-implementation` skill,
scanning another project:

```text
$ verify-impl git-ai-summary --output text
═══════════════════════════════════════════════════════════
  Implementation Verification Report
═══════════════════════════════════════════════════════════

Summary:
  ● TODO/FIXME markers: 1

TODO/FIXME Markers
  → git-ai-summary/git-ai-summary.py:454:                    if 'TODO' not in line and 'console.log' not in line:

───────────────────────────────────────────────────────────
⚠ REVIEW NEEDED - 1 items need attention
$ echo $?
1
```

*A real run: the match is a line of code that mentions "TODO", which a pattern scan can't tell apart from a
real marker.*

## Install

`cli-ify` is a skill. Copy it into your Claude Code skills folder:

```bash
git clone https://github.com/frankbria/cli-ify-plugin.git
mkdir -p ~/.claude/skills
cp -rn cli-ify-plugin/skills/cli-ifying ~/.claude/skills/   # -n: keep any existing copy's files
```

To update an existing copy, remove `~/.claude/skills/cli-ifying` first, then copy it again.

Start a new Claude Code session and the skill loads as `cli-ifying`.

> [!NOTE]
> The repo has a `plugin.json`, but it can't be installed with `claude plugin install` yet: there's no
> marketplace manifest, the manifest isn't in `.claude-plugin/`, and `claude plugin validate` rejects two of
> its fields. Use the copy above.

## Usage

Ask in plain words. The skill triggers on phrases like "cli-ify", "make this a CLI" or "convert to command line":

```text
CLI-ify the validating-pre-commit skill for Linux and Windows
Convert the fhb:update-readme command to a standalone CLI
CLI-ify: create a CLI that syncs all git repos in a directory
```

The skill also understands a compact form, which you can pass to `/cli-ifying`:

```text
--linux skill:validating-pre-commit
--linux,windows command:fhb:update-readme
--all agent:<agent-name>
--prompt "Find and delete node_modules folders recursively"
```

`--linux` (or `--bash`) makes a Bash script, `--windows` (or `--powershell`) a PowerShell script, and
`--all` both. `--all` is the default with `--prompt`.

There are two modes:

- **Convert** an existing skill, command or agent. Claude reads its instructions, first judges whether it
  suits a CLI, and then writes the script.
- **Create from a prompt.** Claude asks a few scoping questions before writing anything, so the tool does
  one thing well.

### When it says no

Some capabilities need a model and should stay skills. The skill pushes back on these and explains why:

| Keep as a skill | Why |
|---|---|
| Code review | Needs semantic understanding |
| Explanation or mentoring | Needs language generation |
| Refactoring decisions | Needs judgment |
| Multi-turn workflows | Needs a conversation |

The full criteria are in [`suitability-assessment.md`](skills/cli-ifying/references/suitability-assessment.md).

## What the generated CLIs look like

The scripts start from the templates in [`skills/cli-ifying/templates/`](skills/cli-ifying/templates/):

- `--help` text with commands, options, environment variables and examples
- Subcommands (`run`, `list`, `get <id>`, `help`, `version` in the template)
- JSON output by default, and text with `--output text`
- Exit codes that mean something, so `tool && next-step` works
- Settings from environment variables with defaults (`OUTPUT_FORMAT`, `VERBOSE`, `QUIET`)
- Colour only when the output is a terminal

## The example: verify-impl

[`examples/verify-impl`](examples/verify-impl) (Bash) and [`examples/verify-impl.ps1`](examples/verify-impl.ps1)
(PowerShell) scan Python and JavaScript/TypeScript files in a folder for unfinished work:

- `NotImplementedError` and "not implemented" errors (both)
- TODO/FIXME/XXX/HACK comments (both)
- Skipped tests, such as `@pytest.mark.skip`, `.skip(` and `xit(` (both)
- Empty Python functions whose body is just `pass` (Bash only)

They don't detect functions that only log or return a fixed value, even though their help text says so.

```bash
verify-impl [path] [-c|--critical-only] [-o|--output auto|json|text] [-v|--verbose]
```

With `--output auto` (the default), it prints the text report to a terminal and JSON to a pipe. The Bash
version needs [`jq`](https://jqlang.org) to write JSON when there are findings.

| Exit code | Meaning |
|---|---|
| `0` | Nothing found |
| `1` | TODOs, FIXMEs or skipped tests |
| `2` | Critical: not-implemented errors, or (Bash only) empty `pass` functions |
| `3` | Invalid arguments |

To install the Bash version for your user:

```bash
mkdir -p ~/.local/bin
cp cli-ify-plugin/examples/verify-impl ~/.local/bin/
chmod +x ~/.local/bin/verify-impl
```

`~/.local/bin` must be on your `PATH`. Many Linux setups add it once the folder exists, after you open a new
shell. If `command -v verify-impl` prints nothing, add `export PATH="$HOME/.local/bin:$PATH"` to your
shell's startup file.

## Repository layout

```
skills/cli-ifying/
├── SKILL.md            # The skill's instructions
├── references/         # Design principles, conversion examples, discovery questions, suitability criteria
└── templates/          # Bash and PowerShell starting points
examples/               # verify-impl, in Bash and PowerShell
plugin.json             # Plugin metadata (not installable yet; see Install)
```

## Contributing

Issues and pull requests are welcome: improvements to the skill, its references or templates, or new example CLIs.

## License

No license file yet. `plugin.json` declares MIT.
