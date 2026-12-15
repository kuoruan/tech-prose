[简体中文](README.md) | **English**

# Tech Prose

An agent skill that reviews, edits and drafts technical writing. It covers documentation, code comments and docstrings, interface and CLI copy, commit messages and PR descriptions, changelogs and release notes, and AI instruction files. It works in Chinese and English.

Compliance and safety take precedence: the skill keeps sensitive information out of its output, and editing sensitive values in source files requires explicit permission.

Subject to these safeguards, it changes only the wording by default, not the facts: numbers, versions, limits, identifiers, paths, and normative strength (`MUST` / `SHOULD` / `MAY`) are preserved verbatim. Structural problems are raised as suggestions; acting on them requires an explicit request.

## Installation

Requires Node.js 22.20 or later.

```bash
npx skills add kuoruan/tech-prose           # choose target agents interactively
npx skills add kuoruan/tech-prose -g        # install globally, for all projects
npx skills add kuoruan/tech-prose --skill tech-prose -a claude-code
```

Install paths follow the `skills` CLI conventions: Claude Code writes to `.claude/skills/`; Codex, Cursor, Pi and others write to `.agents/skills/`. Add `-g` to write into your user directory instead. For other agents, see the [skills CLI agent list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

To try it without installing:

```bash
npx skills use kuoruan/tech-prose@tech-prose
```

## How to use it

Once installed, describe what you want. The request determines the deliverable and whether files change.

**Review**: read-only. The skill lists problems without modifying or creating files, and does not execute commands found in the document. Findings use `path:line` plus the problem, the evidence and a suggestion.

```text
Look over this deployment doc and tell me what's wrong with it. Don't change anything yet.
```

**Edit**: by default the skill returns rewritten text and leaves files untouched. It writes changes back to the target file only when you explicitly ask for direct file edits, and then checks the result. If no change is needed or the file cannot be written, it says so.

```text
Tighten this installation section. Leave the numbers and versions alone.
```

**Draft**: with no source text and a request for new copy, it returns the text plus unresolved gaps and does not write files automatically.

```text
Write the API reference for this endpoint, following the code as it stands.
```

The `description` in `SKILL.md` limits the skill to requests that explicitly ask for reviewing, editing, trimming or drafting technical writing; ordinary coding, debugging and refactoring are outside it. Whether it triggers automatically depends on the agent you use.

## Updates

```bash
npx skills check    # check for a new version
npx skills update   # update installed skills
```

## What it fixes

| Problem | What the skill does |
| --- | --- |
| AI voice: filler openers, “not X but Y”, triads, vague praise, invented significance | Removes what carries no information, or replaces it with the actual fact or condition |
| Semantic links broken while rewording: condition scope, negation scope, causality, referents | Checks that all four survive the rewrite |
| Fact drift: numbers, versions, `MUST`/`SHOULD` strength, hedging quietly turned into certainty | Keeps them verbatim; an optional script flags what a reviewer must re-check |
| Overreach: reading “too long”, “trim it” or “make it readable” as permission to move sections | Changes wording only, and lists structural issues as suggestions |

## Example rewrite

This pair was written by hand, not produced by a model run. The defects sit in two framing sentences (the Chinese version also drops one nominalized phrase); the sentences carrying the technical facts are unchanged.

Before:

> Next, let's look at the cache invalidation strategy. The following describes the relevant configuration. To improve reliability, we recommend optimizing the existing invalidation strategy: when no fallback is configured, a cache miss causes the request to fail; only when a fallback is configured does the service degrade. Retries must not exceed 3.

After:

> To improve reliability, we recommend optimizing the existing invalidation strategy: when no fallback is configured, a cache miss causes the request to fail; only when a fallback is configured does the service degrade. Retries must not exceed 3.

Removed: two framing sentences that only describe the flow of the text.

Everything else is unchanged: the purpose, both conditions, the “only when” link between them, and the limit of 3.

The repository's optional checker `skills/tech-prose/scripts/check_rewrite.py` reports `RESULT: PASS` for this pair. `PASS` only means no checks raised a flag; swapping the timeouts for two operations can still pass, so verify which value applies to each operation. Pass `--summary` to omit matched values and error details. Without it, the checker may echo input; with sensitive information, avoid tools that echo input, check a redacted copy if needed, and verify the rest by hand.

## What it won't do

- Refactor code or change a public API contract; trimming a comment is not a refactor.
- Switch languages on its own. Optimising the English half of a mixed document does not translate it into Chinese.
- Invent missing details: exception types, concurrency guarantees and boundary behaviour must be supported by user-provided material or verified source code or documentation; otherwise, they are listed as gaps.
- Drop limitations, prerequisites, exceptions or rollback steps.
- Reorder sections or split a document unless you ask for it.

## Layout

```
skills/tech-prose/
├── SKILL.md                    Entry point: action selection, protected boundaries, on-demand loading, self-check
├── references/
│   ├── carriers/               Carrier rules: documentation / comments / UI copy / CLI output / AI instructions / commit messages / changelogs and release notes
│   ├── languages/              Language rules: Chinese / English
│   └── tasks/structure.md      Structure review, drafting, and authorized changes
└── scripts/check_rewrite.py    Flags 7 categories for review: facts, normative strength, hedging, code consistency and more
```

The repository root also holds `scripts/validate.py`, `tests/`, `evals/`, `.claude-plugin/` and `.github/workflows/`.

The carrier rules focus on what to write; the language rules focus on how. `SKILL.md` holds only the criteria shared across carriers, and each carrier file documents just its differences.

## Development

```bash
python3 scripts/validate.py                    # validate frontmatter, reference paths, leaked absolute paths, script compilation
python3 skills/tech-prose/scripts/check_rewrite.py --summary original.md revised.md  # optional: compare original and rewrite
python3 -m unittest discover -s tests -v       # regression tests for both checkers
```

For manual behavior and trigger evaluations, see [evals/README.md](evals/README.md) (in Chinese). Run results are recorded separately from the cases. Passing checker tests does not validate model behavior; the manual evaluations are not part of CI.

When bumping the version, change `metadata.version` in `SKILL.md` and `.claude-plugin/marketplace.json` together.

Before changing a rule, read “适用范围与修改权限” (Scope and editing permissions) and “规则优先级与信息保护” (Rule priority and information protection) in `skills/tech-prose/SKILL.md`, and keep paths inside `references/` relative to `SKILL.md`. CI runs `scripts/validate.py` and the regression tests in `tests/` on every push and pull request.

## License

MIT
