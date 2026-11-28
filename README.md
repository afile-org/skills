# aVault for AI assistants

Give your assistant its own private storage. It can keep reports, files you send it, notes and API keys, encrypted on your machine before they leave. It can share one file by link, collect files through a link, and ask you for a detail that only you keep.

## Install

```sh
npx @avault/cli add
```

In Claude Code, add `avault-org/skills` as a plugin marketplace and install `avault@avault`. For Gemini CLI, run `gemini extensions install https://github.com/avault-org/skills`. The plugin's MCP server is `avault-mcp`, which comes with the CLI.

## Connect

Ask your assistant to run `avault connect`, then ask it to save something: "Save this report in aVault and give me a link that works for a day." Keep the key it exports somewhere safe. Run `avault link` once so you can see, recover and delete what it keeps from your own vault. Your assistant asks before using any detail you keep there, and you decide in your vault.

[CLI](https://github.com/avault-org/cli) · [Protocol](https://github.com/avault-org/protocol) · [aMessage](https://github.com/amessage-org/skills)
