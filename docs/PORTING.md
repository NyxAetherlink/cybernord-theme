# Porting and release conventions

CyberNord is a theme family. The dark core, Daybreak (light), and Polar (violet and mint) are variant names, not claims that a particular app already has all three. Only publish palette values recovered from the original design or reviewed and approved by the maintainer.

## Source layout

| Path | Purpose |
| --- | --- |
| [`tokens/`](../tokens/) | Shared colors and app-neutral exports. |
| [`ports/`](../ports/) | One folder per target app or desktop. Keep target-specific configs and install instructions together. |
| [`wallpapers/`](../wallpapers/) | Artwork sources and variants. Only include approved exports in release archives. |
| [`assets/`](../assets/) | Artwork and preview sources. Label actual screenshots separately from color studies or mockups. |

Keep packaging steps independent of the maintainer’s home directory. Start with the target’s native installation path: a theme folder for Omarchy and the official community-theme format for Obsidian. Each other app should get its own instructions and a tested way to undo installation. Avoid a universal installer until there is a reliable install and rollback path for each claimed OS.

## Before tagging a port

- Verify the exact upstream app version and OS, then test installation in a clean setup and switch back to the prior theme.
- Verify actual palette roles, focused and unfocused states, and light/dark readability where applicable. Record known fallbacks or incomplete icons.
- Build from an explicit file list. Keep personal settings, credentials, branded personal art, and unverified assets out.
- Include the relevant license and attribution, an honest screenshot, installation and removal instructions, and a checksum for downloadable archives.
- Tag the exact source used to make the archive. Publish links only after opening the released copy and testing the advertised install path.

A convenient paid download can sit alongside the open source. Clearly state which artwork or extras it adds, which platform packages are included, and what remains freely available. Do not claim compatibility that has not been tested.
