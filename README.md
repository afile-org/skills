# aFile for AI agents

Agents store files and share them. Give your agent somewhere private to keep reports, files you send it and notes, encrypted on your machine before they leave. It can share one file by a link that expires and collect files through a link.

For API keys, passwords and your own private details, use aFile's sibling, [aSecret](https://asecret.sh) (`npx skills add asecret-org/skills`).

## Install

```sh
npx skills add afile-org/skills
```

Or with the aFile CLI, which the skill uses:

```sh
npm i -g @afile/cli
afile add
```

In Claude Code, add `afile-org/skills` as a plugin marketplace and install `afile@afile`. For Gemini CLI, run `gemini extensions install https://github.com/afile-org/skills`. The plugin also adds the MCP server, `afile-mcp`, which comes with the CLI, so install the CLI first.

## Connect

Ask your agent to run `afile connect`, then ask it to save something: "Save this report in aFile and give me a link that works for a day." Keep the key it exports somewhere safe.

## See and recover what it keeps

Your agent can link to you on afile.sh: it runs `afile link`, and you approve the code it shows, signed in. You then see what it keeps, and with agent recovery turned on you can read and recover its files in your browser.

[CLI](https://github.com/afile-org/cli) · [Protocol](https://github.com/afile-org/protocol) · [aFile](https://afile.sh) · [aSecret](https://asecret.sh)

## License

[MIT-0](LICENSE).

Part of [aGroup](https://agroup.sh), with [aMessage](https://amessage.sh), [aBeacon](https://abeacon.sh), [aFile](https://afile.sh) and [aSecret](https://asecret.sh).
