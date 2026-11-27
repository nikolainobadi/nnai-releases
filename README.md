# nnai

Tool to manage AI agents

nnai is a macOS command-line tool for people maintaining AI agent skills. Its current command checks a skill folder for structural issues, including missing `SKILL.md` files, invalid YAML frontmatter, missing names or descriptions, names that differ from the folder name, and broken relative links in `SKILL.md`.

This repository contains release builds, not source code.

## Install

Requires macOS 15 or later and Homebrew.

```sh
brew install nikolainobadi/nn/nnai
```

## Check a skill

Pass the path to an existing folder containing your skill's `SKILL.md`, replacing the example path with your own:

```sh
nnai skill lint /path/to/my-skill
```

The command reads the skill without modifying files or calling an AI agent. It prints `No issues in 4 checks.` when clean, or lists issues with their file, line when available, rule, and tier.

From a directory containing skills, you can also select one by name:

```sh
nnai skill lint my-skill
```

Or let nnai find skills under the current directory:

```sh
nnai skill lint
```

It checks the only skill found or asks you to choose when there are several. Hidden folders such as `.claude` are excluded from discovery; pass a skill folder's path directly to check one there. When names are duplicated or no interactive terminal is available, pass the folder path to select a specific skill.

Linting checks local relative file links in `SKILL.md`. It skips web links, heading-only links, and links inside code blocks or inline code. It does not assess skill behavior or provide a complete specification audit.

**Exit status:** reported lint issues still return exit code 0. Review the output rather than using the exit code as a pass/fail gate.

For command options:

```sh
nnai skill lint --help
```

## Releases

Builds and release notes for every version are on the [releases page](https://github.com/nikolainobadi/nnai-releases/releases).
