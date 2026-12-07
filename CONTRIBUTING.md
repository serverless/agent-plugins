# Contributing

## The skills are generated

`skills/` is a copy of the skills in a release of the [Serverless Framework](https://github.com/serverless/serverless), made by `scripts/sync-skills.mjs`. A change made here is overwritten by the next sync, and the checks reject it before that. To change what a skill says, open a pull request against [`skills/`](https://github.com/serverless/serverless/tree/main/skills) in the Framework repository; the change reaches this plugin with the next Framework release.

## The Claude plugin folder

`plugins/serverless/` is a self-contained copy of the plugin for Claude: `.claude-plugin/plugin.json` (the root Claude manifest with `icon` pointing at `.claude-plugin/icon.png`), the icon, a copy of `skills/`, a README and the license. It holds nothing else, so it can be installed and reviewed without this repository's scripts and workflows. `scripts/sync-skills.mjs` writes its skills together with `skills/`, and `scripts/validate.mjs` fails when it differs from the root files, holds another file, or its files other than images pass 500 KiB together.

## What lives here

- The manifests that make the skills installable: `plugin.json`, `.claude-plugin/`, `.codex-plugin/`, `.agents/plugins/`, `gemini-extension.json` and `plugins/serverless/.claude-plugin/`.
- The scripts in `scripts/` and the workflows in `.github/workflows/`.
- This documentation.

## Checks

The scripts use only Node.js built-ins; the repository has no `package.json` on purpose, because agents install the whole repository as the plugin. With Node.js 24 or later:

```bash
node --test "scripts/test/*.test.mjs"
```

```bash
node scripts/validate.mjs
```

```bash
node scripts/sync-skills.mjs --check
```

## Versions

Every manifest carries the same version. A change to a manifest, a marketplace file, `assets/` (such as the icon) or `plugins/serverless/` needs a higher patch version in all of them, and an entry in `CHANGELOG.md`. A sync that changes a skill raises the minor version by itself. Once a version reaches `main`, the "Sync and release" workflow tags it and creates its GitHub Release.

## Not accepted

The plugin stays skills-only: no hooks, MCP server configuration, executables or package dependencies.
