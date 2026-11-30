# paste-annotate

Draw on an image before Ctrl+V pastes it. Text pastes go through. Works on Xorg and on GNOME Wayland.

```bash
curl -fsSL -o paste-annotate.deb https://github.com/VictorSoaresDev/paste-annotate/releases/download/v1.1.0/paste-annotate_1.1.0_all.deb
sudo apt install ./paste-annotate.deb
```

Those two commands install it and start it for the current graphical login. It also starts at later logins. Stop it with `paste-annotate --stop`.

Tools: pen (P), arrow (A), circle (C) and text (T). For text, click the image and type: Enter finishes it, Shift+Enter starts a new line, and the width slider sets the text size. Enter again pastes.

## GNOME on Wayland

Wayland does not let apps grab keys, so on GNOME the helper works differently:

- While the clipboard holds an image, it adds a GNOME custom shortcut for Ctrl+V (Settings → Keyboard → Custom Shortcuts shows it as "Paste Annotate"). When the clipboard holds anything else, the shortcut is released, so text pastes and terminals behave as usual. The shortcut is removed when the helper stops.
- After you mark the image and press Paste, the helper types Ctrl+V into the previous window through the desktop's remote-control portal. GNOME asks once to allow this. Later pastes reuse that permission. The remote-control icon shows in the top bar for a few seconds after each paste.
- Other Wayland desktops (KDE, Sway, …) are not supported yet. Use an Xorg session there.

To build the package from this checkout: `sh packaging/build.sh` (prints the .deb path).
