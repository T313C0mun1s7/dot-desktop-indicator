# Changelog

## v1.1

- Scroll to switch desktops over the entire widget, including the gaps and padding. Set the cooldown from 0 to 1,000 ms. The first event switches immediately, and 0 disables the cooldown. The default remains 140 ms.
- Improved sizing on horizontal and vertical panels so the dots remain centered and fit the available panel thickness.
- Added a custom four-dot icon in the widget picker and updated the desktop platform metadata.

Thanks to [muskit](https://github.com/muskit) for the expanded scroll area and configurable delay. [Original contribution](https://github.com/T313C0mun1s7/dot-desktop-indicator/pull/1)

### Upgrading from v1.0

Upgrade the existing widget in place to keep its settings. If you installed from a ZIP, use `kpackagetool6 -t Plasma/Applet -u /path/to/widget.zip`.

Restart Plasma Shell after upgrading so the new scroll behavior takes effect, including in the gaps between the dots. [Upgrade and restart instructions](https://github.com/T313C0mun1s7/dot-desktop-indicator/blob/v1.1/INSTALL.md#upgrade)

## v1.0

Initial public release with clickable desktop dots, optional wheel switching, and appearance settings. [GitHub release](https://github.com/T313C0mun1s7/dot-desktop-indicator/releases/tag/v1.0)
