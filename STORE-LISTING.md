# KDE Store listing materials

- **Name** — Dot Desktop Indicator
- **Plugin ID** — `net.prime42.plasma.dotdesktopindicator`
- **Store category** — Plasma 6 Applets
- **License** — GPL-3.0-or-later
- **Project and source** — [GitHub repository](https://github.com/T313C0mun1s7/dot-desktop-indicator)

## Short description

A compact KDE Plasma 6 panel widget that shows one dot per virtual desktop.

## Description

Dot Desktop Indicator shows a solid dot for the active desktop and hollow dots for the others. It forms a row on horizontal panels and a column on vertical panels.

Click a dot to switch directly, or scroll anywhere over the indicator, including the gaps. The first wheel event switches immediately. An adjustable cooldown helps prevent overshooting with sensitive or free-spinning wheels. Set it to zero for rapid switching or turn off wheel switching entirely.

Customize the symbols, font, spacing, and colors. You can also bold the active dot or dim the inactive dots.

Requires KDE Plasma 6 with KWin. Add the widget from panel edit mode.

**Upgrading to v1.1**

Upgrade the existing widget in place to keep its settings. If you installed from a ZIP, use `kpackagetool6 -t Plasma/Applet -u /path/to/widget.zip`. Restart Plasma Shell after upgrading so scrolling works in the gaps between the dots. [Upgrade and restart instructions](https://github.com/T313C0mun1s7/dot-desktop-indicator/blob/v1.1/INSTALL.md#upgrade)

## Screenshot order

1. [Panel with theme colors](screenshots/ThemeColors-ActiveNormal-InactiveNotDimmed-Panel.png)
2. [Panel with custom colors](screenshots/ManualColors-ActiveBold-InactiveDimmed-Panel.png)
3. [Widget settings, including scroll delay](screenshots/DefaultSettings.png)

## Release materials

Use the relevant entry in the [changelog](CHANGELOG.md) for the update notes and the tested ZIP from the [packaging instructions](DEVNOTES.md#prepare-a-release-archive) for the uploaded file. Keep the store version, archive version, and GitHub release version in sync.
