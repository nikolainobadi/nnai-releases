# nnai

Tool to manage AI agents

nnai is a macOS command-line tool for people maintaining AI agent skills. It checks and fixes skill folders, supports registered skill sources, provides batch checks for automation, and saves and switches between named Claude Code setups. Validation checks a skill folder for structural issues, including missing `SKILL.md` files, invalid YAML frontmatter, missing names or descriptions, names that differ from the folder name, and broken relative links in `SKILL.md`.

This repository contains release builds, not source code.

## Install

Requires macOS 15 or later and Homebrew.

```sh
brew install nikolainobadi/nn/nnai
```

### Update

Homebrew installations check for updates in the background during interactive terminal sessions. After a command succeeds, nnai can offer to install a newer major or minor release. Confirm **Update now?** to let nnai run the upgrade. With `--yes`, nnai displays the manual upgrade command when it finds an eligible update.

To upgrade manually, including for patch releases, run the following command.

```sh
brew update && brew upgrade nikolainobadi/nn/nnai
```

## Check a skill

Pass the path to an existing folder containing your skill's `SKILL.md`, replacing the example path with your own:

```sh
nnai skill lint /path/to/my-skill
```

The command reads the skill without modifying files or calling an AI agent. It prints `No issues in 9 checks.` when clean, or lists issues with their file, line when available, rule, and tier.

From a directory containing skills, you can also select one by name:

```sh
nnai skill lint my-skill
```

Or let nnai find skills under the current directory:

```sh
nnai skill lint
```

It checks the only skill found or asks you to choose when there are several. Hidden folders such as `.claude` are excluded from discovery; pass a skill folder's path directly to check one there. When names are duplicated or no interactive terminal is available, pass the folder path to select a specific skill.

Frontmatter checks also enforce a 64-character name limit, lowercase letters/numbers/hyphens, reserved words (`anthropic` and `claude`), a 1,024-character description limit, and no XML tags in names or descriptions.

Linting checks local relative file links in `SKILL.md`. It skips web links, heading-only links, and links inside code blocks or inline code. It does not assess skill behavior or provide a complete specification audit.

**Exit status:** single-skill lint is informational by default: reported issues return exit code 0. Use `--fail-on spec`, `--fail-on official`, or `--fail-on personal` to exit 1 for issues at that tier or stricter tiers; `--fail-on none` keeps reports informational. Use `--format json` for machine-readable output.

For command options:

```sh
nnai skill lint --help
```

## Check registered sources

Register an existing folder containing skills, replacing the example path with your own:

```sh
nnai skill source add /path/to/skills --name my-skills
nnai skill source list
nnai skill lint-all
```

Sources are stored in `~/.nnai/registry.json`. Use `nnai skill lint-all --source my-skills` to check one source, or add `--failing` to hide clean skills. By default, `lint-all` exits 1 for any reported issue. It supports the same `--format` and `--fail-on` options as `lint`.

To unregister a source without deleting its files:

```sh
nnai skill source remove my-skills
```

## Check explicit paths for automation

Check one or more skill folders, or folders containing skills, without reading the registry:

```sh
nnai skill check /path/to/skills --format json
```

`check` exits 1 for specification issues by default. Use `--fail-on personal` to include all issue tiers, or `--fail-on none` for informational output.

## Fix skills

Fix commands modify skill files. To apply only mechanical corrections to an existing skill folder:

```sh
nnai skill fix /path/to/my-skill --no-ai
```

For registered skills, use `nnai skill fix-all --no-ai`, optionally with `--source my-skills`. Fix commands refuse affected skill folders with uncommitted changes unless you pass `--allow-dirty`.

Omit `--no-ai` to allow Claude Code to resolve issues requiring judgment. AI fixes require Claude Code and an enabled `nn-skill-gen` plugin containing the fix workflow. nnai asks for confirmation before Claude edits; `--yes` grants it, while `--non-interactive` without `--yes` permits only mechanical fixes.

Fix commands lint again after edits, with up to three passes by default (`--max-passes` changes the limit). They report remaining issues and leave changes uncommitted. Use a command's `--help` for its options.

## Manage Claude Code setups

Save your Claude Code configuration under a name and switch back to it later. Quit every Claude Code session before linking, switching, or clearing a setup, and run those commands from a terminal outside Claude Code.

For first-time setup on a Mac with no saved nnai setups, link configuration items from an existing folder, replacing the example path with your own:

```sh
nnai claude link /path/to/claude-config
```

This creates `~/.claude` if needed and links each non-hidden source item, such as `CLAUDE.md`, `hooks`, or `skills`, into it. Items already linked to the source are skipped; links pointing elsewhere are replaced. Conflicting real files or folders move to the Trash after confirmation (`--yes` approves this without a prompt). Items absent from the source folder stay untouched. Source folders containing shared session data, backup copies, or broken symlinks are rejected.

The results show what changed and, for nonstandard items such as `PAI`, the `nnai claude save <name> --include ...` command needed to retain them in your first saved setup. Keep the source folder available: these are symbolic links to its items. If linking fails partway, completed changes remain and items moved to the Trash stay there; rerunning skips links already created. If you already have saved setups, use `nnai claude switch` instead.

If you are saving an existing configuration without linking, run Claude Code once first so `~/.claude` exists.

To save the current setup without clearing it:

```sh
nnai claude save my-setup --keep
nnai claude list
nnai claude current
```

Saving includes standard configuration files, skills, agents, commands, hooks, output styles, plugins, and top-level and per-project MCP server settings. It asks which additional items in `~/.claude` the setup owns when no selection is recorded. Use repeated `--include <name>` options to choose extras explicitly, or `--no-extras` to save only the standard items. Change that selection later with `nnai claude extras my-setup`.

To prepare for a different configuration, use `nnai claude save my-setup --clear`. This saves first, then clears the setup's items and MCP settings from the live configuration. Your login and shared history and session data stay in place. Without `--keep` or `--clear`, saving offers to clear afterward when Claude Code is not running.

After configuring Claude Code differently, save it under another name before switching back:

```sh
nnai claude save other-setup --keep
nnai claude switch my-setup
```

Switching saves the outgoing setup first and restores the target's items and MCP settings. Items the outgoing setup does not own stay in place; switching refuses to overwrite conflicting items. Saved symbolic links remain links, so their targets must still exist when restoring a setup.

Saved setups live in `~/.nnai/claude/setups/`, with their registry at `~/.nnai/claude/setups.json`. Use `nnai claude remove other-setup` to move an inactive saved setup to the Trash without changing the live configuration. Use `nnai claude --help` or a subcommand's `--help` for options.

## Releases

Builds and release notes for every version are on the [releases page](https://github.com/nikolainobadi/nnai-releases/releases).