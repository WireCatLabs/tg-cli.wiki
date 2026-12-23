# tg — Telegram CLI for AI agents

The full guide lives at **[wirecat.dev/en/docs/tg](https://wirecat.dev/en/docs/tg)**. These wiki pages
copy the [`docs/` folder](https://github.com/WireCatLabs/tg-cli/tree/main/docs) on every change to `main`,
so an edit made here is overwritten. To fix a page, open a pull request against `docs/`.

Questions and ideas: [Discussions](https://github.com/WireCatLabs/tg-cli/discussions). What changed in each
version: [releases](https://github.com/WireCatLabs/tg-cli/releases). `tg` is part of
[WireCat](https://wirecat.dev).

`tg` connects your own Telegram account to the terminal and to your AI agent (for example Claude
Code, Codex, Cursor or Gemini CLI). Use it when you want to read, search and answer your chats
without opening the Telegram app, or hand that work to an agent within limits you set.

This page tells you what `tg` can do, how to start in about five minutes, and which page answers
which question.

Three terms appear on every page:

*   **Terminal** (command line): the window where you type commands, such as Terminal on macOS or
    PowerShell on Windows. `tg` is one command you type there.
*   **AI agent**: a program that does tasks for you and can run commands, such as Claude Code or
    Codex. It uses `tg` for you.
*   **Skill**: a short instruction file that tells your agent how to use `tg`. Setup installs it.

## What it can do

| You want to | Where |
|---|---|
| Read your chats and other people's unread messages; by default nothing is marked read | [Using tg](usage) |
| Find what was said, by words, people, dates, files or topic | [Search](search) |
| Keep a copy of your messages on this computer, and search or export it | [The local store](archive) |
| Find public channels and groups about a topic that you are not in yet; joins nothing | [Discover public chats](discover) |
| Answer and send, yourself or through an agent, within the limits you set | [Using tg](usage), [Permissions](permissions) |
| See which questions nobody answered in the groups you run, and who joined | [Groups you run](groups) |
| Run a Telegram bot from the terminal | [A Telegram bot](bot) |
| Use Telegram from an app with no terminal (for example Claude Desktop or Cursor) or from a chat in the browser | [The MCP server](mcp), [ChatGPT, Codex or Claude in the browser](remote) |

Every command does one thing, gives the same shape of answer every time, and has a fixed exit
code for each kind of failure. This is why scripts and agents can rely on it.

## Get started

```sh
pnpm add -g @wirecat/tg-cli   # or: npm install -g @wirecat/tg-cli
tg skill install --for all  # the agent skill
tg personal setup         # guided app registration, login and agent skill
tg personal inbox         # other people's unread messages, in every chat; nothing is marked read
tg personal messages list me  # Saved Messages, the latest 20
```

Allow about five minutes for setup. Downloading older chat history is a separate step. To choose
the agent that gets the skill, add `--agent` with `codex`, `cursor`, `claude`, `gemini`, `hermes` or `all`
(for example `tg personal setup --agent codex`). `tg setup --help` shows the login choices and the Windows
instructions.

With a bot (`support` here is an example name of a bot profile):

```sh
tg support bot auth set                          # the token, typed without showing it
tg support bot api get-me --json
```

`tg` needs Node 22.19+ or 24+, or Bun ([what to install first](installation#what-it-needs)). The
first login asks for your own Telegram app; `tg` can register it for you
([your Telegram app](sessions#the-app-from-mytelegramorg)).

How `tg` differs from other tools: [compared with other tools](compare).

## Where to go next

| Page | Answers |
|---|---|
| [Installation](installation) | What does it need, where do its files go, how do I upgrade or remove it? |
| [Using tg](usage) | How do I read, page, send, and use it from a script? |
| [Login, sessions and profiles](sessions) | How does login work, where are the keys, how do profiles work? |
| [The local store](archive) | What does the local store keep, and how do I fill, search, export and back it up? |
| [Discover public chats](discover) | How do I find public channels and groups about a topic that I am not in? |
| [Groups you run](groups) | How do I keep up with a group I run? |
| [A Telegram bot](bot) | How do I run a Telegram bot from the command line? |
| [The MCP server](mcp) | How do I connect Claude Desktop, Cursor or another client without a terminal? |
| [ChatGPT, Codex or Claude in the browser](remote) | How do I reach it from ChatGPT or Claude in the browser? |
| [Recipes](recipes) | What can an agent do for me every day, and how do I run it on a schedule? |
| [All commands](commands) | Every command, option and exit code |
| [Configuration](configuration) | What can I set, and which value wins? |
| [Diagnostics: what a command did](diagnostics) | What did a command do, and what is never recorded? |
| [Troubleshooting](troubleshooting) | Something does not work: what the screen says, and what to do |
| [Security](security) | What reaches the disk and the network, and what stops a send going to the wrong place? |
| [Roadmap](roadmap) | What is coming next? |

[Search](search): `tg personal search all` covers messages and notes at once (mail is `wcat search mail`); `search messages`
finds messages by words, people, dates, files and tags; [topic search](topic-search) finds
discussions by what they were about; the [search query language](query-language) is the full
reference.

[Message and author rankings](rankings): metrics, scores, saved queries and bounded evidence.
