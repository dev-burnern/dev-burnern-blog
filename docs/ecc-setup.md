# ECC Setup Notes

Source repository: `https://github.com/affaan-m/everything-claude-code.git`

Checked revision:

```text
4e66b2882da9afb9747468b08a253ca2f09c85f3
```

## What Was Imported

This project uses a selective, project-local ECC setup.

- `.codex/agents/explorer.toml`
- `.codex/agents/reviewer.toml`
- `.codex/agents/docs-researcher.toml`
- `.codex/rules/common`
- `.codex/rules/typescript`
- `.codex/rules/web`
- selected `.agents/skills`

## Why Selective

The upstream repository is a broad multi-harness toolkit. This blog only needs the parts that help with Next.js, TypeScript, frontend quality, content work, verification, and documentation lookup.

## Update Checklist

When refreshing from upstream:

1. Clone or fetch `affaan-m/everything-claude-code`.
2. Review changes in `.codex/`, `rules/common`, `rules/typescript`, `rules/web`, and selected `.agents/skills`.
3. Copy only changes that still fit this project.
4. Re-read `AGENTS.md` and keep blog-specific rules intact.
5. Run `git diff` and verify no unrelated upstream files were pulled in.

