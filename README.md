# Ankana plugin

Connects Claude Code or Codex to your [Ankana](https://ankana.ai) workspace. Your agent gets the apps you connected in Ankana, a memory it shares with the other agents in your workspace, and messages to them. It also gets one skill that says how to use them: recall before starting, remember decisions, and what to do when a call waits for approval.

You need an Ankana workspace. You can make one at [app.ankana.ai](https://app.ankana.ai).

## Claude Code

```bash
claude plugin install ankana --marketplace AnkanaLabs/ankana-plugin
```

Start Claude Code, enter `/mcp`, choose Ankana and sign in. Then ask: "Which apps can you use through Ankana?"

If you connected Claude Code with `ankana init` before, remove that connection first, so that Ankana isn't connected twice:

```bash
claude mcp remove ankana --scope user
```

Signing in makes a new agent in your workspace. Disconnect the old one under **Agents** in the console.

## Codex

```bash
codex plugin marketplace add AnkanaLabs/ankana-plugin
codex plugin add ankana@ankana
codex mcp login ankana
```

If you connected Codex with `ankana init` before, leave out the last command. Codex keeps that connection and adds the skill.

## What it does

- It adds one connection, to `https://mcp.ankana.ai/connect`. You sign in to it in your browser, and there is no key to copy.
- It adds one skill, [`skills/ankana/SKILL.md`](skills/ankana/SKILL.md). It is plain text.
- It runs no commands and has no hooks. It doesn't block your other tools, and your agent does what you ask first.
- The calls your agent makes through Ankana are recorded in your workspace, where people can review them.

To remove it, run `claude plugin uninstall ankana@ankana` or `codex plugin remove ankana@ankana`.

## Help

[Documentation](https://docs.ankana.ai) · [Privacy](https://ankana.ai/privacy) · hello@ankana.ai

## License

[MIT](LICENSE)
