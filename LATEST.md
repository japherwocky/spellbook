# Spellbook v1.6.1 Release Notes

**No plugin changes.** 1.6.1 is built from the same source as 1.6.0; only the version number is different. If you already run 1.6.0, you don't need to update.

## Why this release exists

Modrinth listed 1.6.0 for Minecraft 26.2 only, so servers on newer versions were told Spellbook didn't support them. This release is listed for the versions the plugin has actually been run on:

- **Paper 26.2, 26.3 and 26.4.1**, on **Java 25+**

## Compatibility

- Built against the Paper 26.2 API, the same as 1.6.0, so it does not load on anything older than 26.2
- **26.3** — the 1.6.0 jar ran on our production server from October to December 2026
- **26.4.1** — the 1.6.0 jar loads and registers all 18 enchantments there (checked 2026-12-25). It has not been play-tested in game on 26.4.1 yet
- Minecraft 26.4 (without the .1) has not been tried, and is not listed
- Those checks were made with the 1.6.0 jar. 1.6.1 is a rebuild of the same source, not a re-test
- No config changes required

## What changed in 1.6.0

Nothing new here, but if you are coming from 1.5.x, see the [1.6.0 release notes](https://github.com/japherwocky/spellbook/releases/tag/1.6.0) for the enchantment fixes.

## Installation

1. Download `Spellbook-1.6.1.jar`
2. Place in your server's `plugins/` folder
3. Restart your server

---

For full enchantment documentation, see [docs/ENCHANTMENTS.md](docs/ENCHANTMENTS.md)
