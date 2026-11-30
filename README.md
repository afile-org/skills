# aFile for AI assistants

Give your assistant its own private storage. It can keep reports, files you send it, notes and API keys, encrypted on your machine before they leave. It can share one file by link, collect files through a link, and ask you for a detail that only you keep.

## Install

```sh
npx @afile/cli add
```

In Claude Code, add `afile-org/skills` as a plugin marketplace and install `afile@afile`. For Gemini CLI, run `gemini extensions install https://github.com/afile-org/skills`. The plugin also adds the MCP server, `afile-mcp`, which comes with the CLI, so install that first with `npm i -g @afile/cli`.

## Connect

Ask your assistant to run `afile connect`, then ask it to save something: "Save this report in aFile and give me a link that works for a day." Keep the key it exports somewhere safe. Run `afile link` once so you can see, recover and delete what it keeps from your own vault. Your assistant asks before using any detail you keep there, and you decide in your vault.

[CLI](https://github.com/afile-org/cli) · [Protocol](https://github.com/afile-org/protocol) · [aMessage](https://github.com/amessage-org/skills)
