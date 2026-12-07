# Serverless Framework plugin for Claude

This folder is the Serverless Framework agent plugin packaged for Claude on its own: the plugin manifest, its icon, the skills, this README and the license, with none of the repository's scripts or workflows. It gives Claude the [Serverless Framework](https://www.serverless.com/framework/docs) skills: how to build, deploy and operate applications on AWS Lambda with `serverless.yml` and the `serverless` CLI, plus one skill each for Dev Mode, MCP servers, sandboxes and upgrades from v1-v3 to v4.

## Install

In Claude Code, add the repository as a plugin marketplace and install the plugin from it:

```bash
claude plugin marketplace add serverless/agent-plugins
claude plugin install serverless@serverless
```

The [repository README](https://github.com/serverless/agent-plugins#readme) covers Codex, GitHub Copilot CLI, Gemini CLI and other agents.

## How this folder is made

The skills are generated: they are copied unchanged from releases of the Serverless Framework, the same copy as the repository's `skills/` folder, and the checks fail when the two differ. To change a skill, open a pull request against [`skills/`](https://github.com/serverless/serverless/tree/main/skills) in the Serverless Framework repository.

## License

[MIT](./LICENSE). The Serverless name and logo are trademarks of Serverless, Inc. and are not covered by this license.
