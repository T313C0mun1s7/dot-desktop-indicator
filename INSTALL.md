# Install, upgrade, or remove

Dot Desktop Indicator requires a KDE Plasma 6 session with KWin. Manual installation uses `kpackagetool6` and applies to the current user. The runtime uses the Plasma Workspace D-Bus QML module, Plasma5Support, Qt 6's Qt5Compat Graphical Effects module, and `/usr/bin/dbus-send`.

## Install

Open the panel's widget picker and choose **Get New… → Download New Plasma Widgets**. Search for **Dot Desktop Indicator**, install it, and add it to your panel.

For a manual installation, download the widget ZIP attached to a [GitHub release](https://github.com/T313C0mun1s7/dot-desktop-indicator/releases). Choose **Get New… → Install Widget From Local File…** in the picker or run this command in a terminal.

```sh
kpackagetool6 -t Plasma/Applet -i /path/to/widget.zip
```

To install from a source checkout, run `kpackagetool6 -t Plasma/Applet -i .` from its root. Open a panel's widget picker and add **Dot Desktop Indicator**. You can search by name or look under **Windows and Tasks**.

## Upgrade

For a manual upgrade, pass the new ZIP to `--upgrade` to keep your existing panel instance and settings. For a source checkout, use `.` as the path.

```sh
kpackagetool6 -t Plasma/Applet -u /path/to/widget.zip
```

Restart Plasma Shell so the running panel loads the updated files. If your session uses the Plasma Shell user service, run the following in your Plasma session.

```sh
systemctl --user restart plasma-plasmashell.service
```

On sessions without that service, sign out and back in when convenient. A shell restart can also refresh the widget picker if a new installation doesn't appear.

## Remove

Remove the widget from your panels, then uninstall the per-user package if you no longer need it.

```sh
kpackagetool6 -t Plasma/Applet -r net.prime42.plasma.dotdesktopindicator
```
