# Dot Desktop Indicator

Dot Desktop Indicator shows one dot per virtual desktop in a KDE Plasma panel. The active desktop uses a solid dot (●), and the others use hollow dots (○). The dots form a row on horizontal panels and a column on vertical panels.

![Dot Desktop Indicator showing four virtual desktops with custom colors](screenshots/ManualColors-ActiveBold-InactiveDimmed-Panel.png)

## Install

Open the panel's widget picker and choose **Get New… → Download New Plasma Widgets**. Find and install **Dot Desktop Indicator**, then add it to your panel. For installation from a ZIP or source checkout, see the [installation and upgrade guide](INSTALL.md).

The widget requires KDE Plasma 6 with KWin. Panel and wheel behavior were tested in Fedora KDE Wayland VMs running Plasma 6.6.4 and 6.8.1. See the [release notes](CHANGELOG.md) for changes.

## Use and configure

Click a dot to switch directly to that desktop. Scroll up for the previous desktop or down for the next one anywhere over the indicator, including the gaps. Wheel navigation follows KWin's desktop wrapping setting.

The first wheel event switches immediately. **Scroll delay (ms)** sets how long the widget ignores subsequent wheel events. The default is 140 ms, with a range of 0–1,000 ms. Increase it if a sensitive or free-spinning wheel overshoots. Set it to 0 to disable the cooldown, or turn off **Enable mouse wheel switching** to switch by clicking only.

Right-click the widget and open **Configure Dot Desktop Indicator** to change the symbols, font, spacing, colors, active dot weight, or inactive dot dimming.

The expanded scroll area and configurable delay were contributed by [muskit](https://github.com/muskit) in [PR #1](https://github.com/T313C0mun1s7/dot-desktop-indicator/pull/1).

## Contribute

See the [development and packaging notes](DEVNOTES.md), [test checklist](TEST-CHECKLIST.md), and [KDE Store listing materials](STORE-LISTING.md). Report problems through [GitHub Issues](https://github.com/T313C0mun1s7/dot-desktop-indicator/issues).

Licensed under [GPL-3.0-or-later](LICENSE).
