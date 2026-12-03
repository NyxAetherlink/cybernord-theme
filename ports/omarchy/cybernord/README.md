# CyberNord for Omarchy

A core CyberNord preview for Omarchy 4.5. It includes the dark cyan palette and one approved unbranded wallpaper. There are no executable install hooks. Daybreak, Polar, and paid extras are not included as separate themes.

## Manual install

Run from the root of this repository. The command stops if a CyberNord theme is already installed so it won’t overwrite your settings.

```sh
mkdir -p "$HOME/.config/omarchy/themes"
if [ -e "$HOME/.config/omarchy/themes/cybernord" ] ||
   [ -L "$HOME/.config/omarchy/themes/cybernord" ]; then
  printf '%s\n' 'CyberNord is already installed; nothing was overwritten.'
else
  cp -a ports/omarchy/cybernord "$HOME/.config/omarchy/themes/"
fi
```

Use the Omarchy theme picker to select **CyberNord**. To undo, select your previous theme. A one-click registry release will use a dedicated repo with this theme’s files at the root; this multi-port repo is not that installer.
