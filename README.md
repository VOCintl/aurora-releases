# Aurora

A Mac-native mod manager for RimWorld. Aurora keeps hundreds of mods up to date, in the right order, and never lost: Workshop mods update without Steam, git mods update from any host, and every update can be undone.

**[Download Aurora](https://github.com/VOCintl/aurora-releases/releases/latest/download/Aurora.dmg)** · Free · macOS 26 or later · [vocintl.com/aurora](https://vocintl.com/aurora)

This repository holds Aurora's releases and its issue tracker. Aurora's source code isn't here.

## What it does

- **Workshop mods without Steam.** Aurora downloads and updates Workshop mods itself, through [DepotDownloader](https://github.com/SteamRE/DepotDownloader) and an anonymous login: no Steam client, no account, nothing of yours to ban.
- **git mods from any host**, GitHub, GitLab, Codeberg or your own. Updates only ever fast-forward and list the commits they bring. When your branch stops supporting your game version, Aurora offers the one that does.
- **Updates you can undo.** Review them before anything changes. Updates that drop your game version wait for you. Undo Update puts back what was there, even an older Workshop version, and a held mod stays where it is.
- **Sorting** that keeps your order and moves a mod only when a rule says it must: the mods' own rules, RimSort's community rules, and yours above both. Each issue in the active list comes with its fix.
- **Mod lists**, as many as you like, used one at a time or combined. Make one from a save, import and export RimWorld's own lists. A list remembers where each mod comes from, so its missing mods download in one go.
- **A Safari extension**: on a Workshop or repository page, one click sends the mod to Aurora's downloads.
- **AI assistants**: Aurora comes with a command-line tool and an MCP server, so an assistant can read your mods and build a list for you to look over. It never downloads or saves on its own.

## Install

1. Download Aurora, open the disk image and drag Aurora into your Applications folder.
2. Open it. Aurora finds RimWorld and shows your mods. It moves them into **Mods Library (Aurora)**, a folder inside RimWorld.app, and leaves links to the active ones in Mods, so inactive mods don't slow the game's startup. Help ▸ Aurora Help explains how to go back to a plain Mods folder.
3. For the Safari extension: in Safari, choose Settings ▸ Extensions and tick Aurora.

Aurora updates itself: it checks once a day, or choose Aurora ▸ Check for Updates…. Every version and its release notes are under [Releases](https://github.com/VOCintl/aurora-releases/releases).

## Bugs and ideas

Most answers are in Aurora, under Help ▸ Aurora Help. Found a bug or have an idea? [Open an issue](https://github.com/VOCintl/aurora-releases/issues). Not on GitHub? Write to [aurora@vocintl.com](mailto:aurora@vocintl.com).

## Privacy

Aurora collects nothing about you: no analytics, no account, no tracking. Your lists, history and settings stay on your Mac. It connects to Steam's public Workshop servers (anonymously), your mods' git hosts, GitHub for the community's sort rules and mod databases, and vocintl.com once a day to check for a new version. More on [its page](https://vocintl.com/aurora#privacy).

## Enjoying Aurora?

Aurora is free. If it saves you an evening of sorting, [leave a tip](https://vocintl.com/tip?app=aurora): it helps all our apps. Or tell a friend who plays RimWorld about [vocintl.com/aurora](https://vocintl.com/aurora).

## Thanks

Sorting uses [RimSort](https://github.com/RimSort/RimSort)'s community rules and Workshop database, continuations come from [Use This Instead](https://github.com/emipa606/UseThisInstead), and Workshop downloads from [DepotDownloader](https://github.com/SteamRE/DepotDownloader).

Aurora is not affiliated with or endorsed by Ludeon Studios. RimWorld is a trademark of Ludeon Studios.

---

© 2026 VOC International LLC
