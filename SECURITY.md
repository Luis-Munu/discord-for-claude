# Security

discord-for-claude handles a Discord account token, which is full access to that account.

## What the tool does with the token

- It reads the token from `token.txt` in `~/.config/discord-for-claude/` (or the folder named by `DISCORD_FOR_CLAUDE_HOME`).
- It sends the token only to `https://discord.com/api/v9`, in the `Authorization` header of GET requests.
- It does not send the token to Discord's CDN when downloading attachments, and it contacts no other host.
- It never prints or logs the token.

One script, [`discord.mjs`](scripts/discord.mjs), with no dependencies, is all the code that touches it.

## Reporting a problem

If you find a way the token could leak, the request budget could be bypassed, or the tool could send anything other than a read request, report it privately through the repository's **Security** tab ("Report a vulnerability"). Please don't open a public issue for it.

Never include a token in an issue, a report or a log. If a token has been exposed, change your Discord password, which invalidates it.
