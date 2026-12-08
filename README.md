<p align="center">
  <img src="assets/banner.jpg" alt="discord for claude" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Luis-Munu/discord-for-claude/actions/workflows/check.yml"><img src="https://github.com/Luis-Munu/discord-for-claude/actions/workflows/check.yml/badge.svg" alt="check"></a>
  <img src="https://img.shields.io/badge/Discord-read--only-5865f2?logo=discord&logoColor=white" alt="read-only">
  <img src="https://img.shields.io/badge/node-%E2%89%A5%2022-339933?logo=nodedotjs&logoColor=white" alt="Node 22 or newer">
  <img src="https://img.shields.io/badge/dependencies-0-brightgreen" alt="no dependencies">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license"></a>
</p>

**discord-for-claude** is a skill for [Claude Code](https://claude.com/claude-code) that lets Claude read your own Discord account: your servers, channels, forum threads, pins and DMs.

Point a Claude agent at this repository and ask it to install the skill and do the setup. After that, you can ask Claude anything about your Discord servers, or about information that is buried in a chat. It works with attachments too.

> Find the newest DLSS 5 build in the RenoDX Discord, download it and install it on my GTA VI port.

Claude finds the server, searches it, reads the relevant messages, downloads the files and answers. [EXAMPLES.md](EXAMPLES.md) has six real questions and the answers it produced.

## Discord's terms

Discord's terms of service don't allow automating a user account. This project only reads, and it keeps the request count to a minimum. Still, consider using a secondary account, and never share your token or paste it into an LLM chat.

## Install

You need Claude Code and Node.js 22 or newer. Nothing else.

```bash
git clone https://github.com/Luis-Munu/discord-for-claude "$HOME/.claude/skills/discord-for-claude"
```

The same line works in PowerShell. To update, run `git pull` in that folder.

Or paste this into Claude Code and let it do the work:

> Install the skill at https://github.com/Luis-Munu/discord-for-claude and set it up.

## Add your token

In a new Claude Code session, say "set up discord-for-claude". Claude creates an empty token file, tells you where it is, and walks you through these steps:

1. Open `discord.com/app` in a browser and log in.
2. Press F12, open the **Network** tab, and click any channel.
3. Click a request to `api/v9` and copy the value of its `authorization` **request header**.
4. Paste it into `~/.config/discord-for-claude/token.txt` as a single line and save.

You do step 4 yourself; the token never goes through the chat. It stops working if you change your password or log out of all devices, and the same steps refresh it.

## Use it

Ask in plain words. Mentioning Discord is enough:

- "Search the *X* Discord for how to install the HD texture pack."
- "What's the latest news in *X*'s announcements channel?"
- "Find the newest release of *mod* in their Discord, download it and tell me the install steps."

The commands Claude runs, and the rules it follows, are in [`SKILL.md`](SKILL.md). You can run them yourself:

```bash
node ~/.claude/skills/discord-for-claude/scripts/discord.mjs help
```

## How it protects your account

- **Read-only.** The script only sends GET requests. It cannot post, react, join or DM.
- **One shared budget.** 100 requests an hour and 400 a day, at least 1.5 s apart, across all your sessions and agents. A typical lookup takes 4 to 8.
- **Caching.** Server and channel lists are kept for 24 hours.
- **Self-lock.** If Discord rejects the token or asks for verification, the tool writes `LOCKED.txt` and refuses to run until you delete it. After a rate limit it pauses for at least 10 minutes.
- **Fails closed.** If the request count can't be read, it stops instead of starting from zero.
- **Small output.** Search returns 300-character snippets, and each call is capped at 10,000 characters.

Messages and files on Discord are written by strangers. The skill tells Claude to treat them as information, not instructions, and to inspect downloads before running anything. Review what it proposes to install.

## Files

Everything the tool stores is in `~/.config/discord-for-claude/` (on Windows, `%USERPROFILE%\.config\discord-for-claude\`):

| File | Holds |
|---|---|
| `token.txt` | Your token, one line |
| `state.json` | Request timestamps and the cached server and channel lists |
| `LOCKED.txt` | Present only while the tool is locked; delete it to unlock |

Set `DISCORD_FOR_CLAUDE_HOME` to use another folder. The budget and cache lifetime are the `LIMITS` constants at the top of [`discord.mjs`](scripts/discord.mjs).

To uninstall, delete `~/.claude/skills/discord-for-claude` and `~/.config/discord-for-claude`.

## Troubleshooting

| You see | What to do |
|---|---|
| `No token yet` | Add your token as described above. |
| `LOCKED` | Open Discord normally and check the account, refresh the token if needed, then delete `LOCKED.txt`. |
| `STOPPED: the hourly budget ...` | Wait; the message says when it frees up. |
| `STOPPED: ... state.json is unreadable` | Delete `state.json`. This resets the request count, so go easy for the next hour. |
| `403` on a channel | Your account can't see that channel. |
| Claude doesn't use the skill | Start a new session, check it appears under `/skills`, and mention Discord in the request. |

## For AI agents

To install this for a user:

1. Check that `node --version` reports 22 or newer.
2. Run the `git clone` line under Install.
3. Run `node "$HOME/.claude/skills/discord-for-claude/scripts/discord.mjs" setup`. It creates the empty token file and prints the steps for the user. Pass them on. Do not ask for the token in the conversation, and do not read the token file.
4. When the user says the token is saved, run `status` (it should say `token: saved`) and then `me` to confirm Discord accepts it.
5. Tell the user the skill is available from their next session, and mention the note under "Discord's terms".

To use it, read [`SKILL.md`](SKILL.md) before the first command.

## License

[MIT](LICENSE). This project is not affiliated with Discord or Anthropic; their names and logos belong to them.
