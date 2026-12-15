# PaladinsAssistant Privacy Policy

_Last updated: December 14, 2026_

PaladinsAssistant ("the bot") is a Discord bot that shows Paladins player and match information. This policy explains
what data the bot reads, what it stores, and how you can have it removed. The bot is run by an individual developer.
The source code is public at <https://github.com/EthanHicks1/PaladinsAssistantDiscordBot>, so everything described
here can be checked against the code.

You can also read a short version inside Discord with the `/privacy_policy` (or `>>privacy_policy`) command.

## 1. What the bot reads

- **Message content.** The bot has Discord's Message Content intent so it can read text commands that start with its
  prefix (default `>>`, or a custom prefix set by a server). Message content is used only to work out whether a
  message is a command and to run it. Messages that are not commands are ignored and are not stored.
- **Discord IDs and basic metadata** (user, server, and channel IDs) that Discord supplies with each command, which
  are needed to reply and to apply per-server or per-user settings.

The bot does not use the Server Members or Presence intents, and it does not collect online status, activity, or
member lists.

## 2. What the bot stores

All stored data is kept in plain files on the machine that hosts the bot. It is not sold, shared with third parties,
or used for advertising.

| Feature | What is stored | Why |
|---|---|---|
| `>>store` | Your Discord user ID mapped to the Paladins account ID you chose, for up to three slots (`me`, `me2`, `me3`) | So you can use `me` instead of typing your name in later commands |
| `>>prefix`, `>>language` | A server ID and the prefix/language that server set | To apply per-server settings |
| `>>set_gm_lb` (server owner only) | A server ID, channel ID, and message ID | To edit the leaderboard message every 2 hours |
| Bot join/leave log | The name, ID, and time of each **server** the bot is added to or removed from. Nothing is logged about individual members joining or leaving a server | To track the bot's own usage |
| Daily statistics | Aggregate counts only (servers, errors, commands, API calls). No user or server identifiers | To monitor the bot |
| Bug reports | See section 3 | To fix bugs |

**Message content is not stored**, except for the opt-in bug reports described next.

## 3. Bug reports

If a command fails with an unexpected error, the bot shows a **Submit Bug Report** button. Nothing is sent unless you
press it. If you do, the bot posts a text file to a private Discord server that only the developer can access (this is separate from the public [support server](https://discord.gg/njT6zDE)) containing:

- the text of the command that failed (for example `>>match player_name`), and
- the technical error trace.

Your Discord ID is not added to the file. However, the command text itself may contain whatever you typed, such as a
player name, so please don't put anything private in a command. The text exists only in the bot's memory until you
submit it, and it is not written to disk by the bot. Once submitted, it is stored only on Discord, in that private
server, like any other Discord message. It is not copied anywhere outside Discord.

## 4. Data from other services

To answer commands the bot sends the player or match names you provide to the Paladins API (operated by Evil Mojo /
Hi-Rez) and uses public data such as Steam player counts. Those services have their own privacy policies.

## 5. How long data is kept, and how to remove it

- `>>unstore` shows a button for each stored account (`me`, `me2`, `me3`). Pressing one deletes that account link.
- `>>prefix reset` and `>>language reset` remove that server's saved settings. These settings are also deleted
  automatically when the bot is removed from the server.
- For `>>set_gm_lb`, the stored entry is removed at the bot's next 2-hourly update if the leaderboard message or its
  channel has been deleted, or if the bot is no longer in the server.
- The server join/leave log has no automatic expiry. To have your server's entry removed from it, or to ask about any
  other data tied to your Discord ID or server, message the developer in the
  [support server](https://discord.gg/njT6zDE), and I'll remove it when I see it.

## 6. Security

Stored data lives on a private machine and is not published. Files are not encrypted at rest. The data listed in
section 2 consists of Discord and Paladins identifiers and settings, not message content, passwords, or payment
information.

## 7. Children

The bot is subject to Discord's Terms of Service, which require users to meet Discord's minimum age. It is not
directed at children and does not knowingly collect their data beyond the IDs described above.

## 8. Changes

If this policy changes, the date at the top will be updated. The history is visible in the repository's commit log.

## 9. Contact

Ask in the [support server](https://discord.gg/njT6zDE). This is the only channel that is monitored. The bot is no
longer actively developed, so GitHub issues may not be seen.
