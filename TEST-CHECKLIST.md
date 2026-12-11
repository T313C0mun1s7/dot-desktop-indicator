# Test checklist

Use an isolated KDE Plasma VM. Record the Plasma version and session type, and test with at least four virtual desktops.

## Package and widget picker

- [ ] Check the release ZIP with `unzip -t`. Verify that `metadata.json`, `contents/`, and the license are at the archive root and the package version matches the intended release.
- [ ] Install the ZIP with `kpackagetool6 -t Plasma/Applet -i /path/to/widget.zip`. Search for **Dot Desktop Indicator** in the panel's widget picker and check the one-solid, three-hollow-dot icon.
- [ ] Add the widget to a panel, remove it, and add it again. Verify that it also works on a vertical panel.
- [ ] In a clean test profile, install the previous published archive and change a setting. Upgrade directly to the new ZIP with `kpackagetool6 -t Plasma/Applet -u /path/to/widget.zip`. Restart Plasma Shell and confirm the existing panel instance and saved setting survive.
- [ ] Open the store listing's selected screenshots and record the candidate ZIP's SHA-256 digest.

## Desktop state and interaction

- [ ] Click a dot and confirm it switches desktops. Change desktops with Plasma's keyboard shortcut and confirm the solid dot follows. Check that middle-click does nothing and right-click opens the applet menu.
- [ ] Add, remove, rename, and reorder desktops. Confirm the dot count and order and the active desktop name in the tooltip.
- [ ] Scroll up and down over a dot, between dots, and in the widget's padding on each panel orientation. Check KWin's wrapping setting at the ends and verify scrolling on an adjacent widget still works as expected.

## Scroll delay

- [ ] On a fresh instance, confirm **Scroll delay (ms)** is 140. Scroll in a quick burst. Check that the first event switches immediately and events within the cooldown are ignored.
- [ ] Set it to 600 ms. Verify the first event still switches immediately, an event inside the cooldown is ignored, and the next event after the cooldown switches again.
- [ ] At 0 ms, check that rapid notches switch multiple consecutive desktops in both directions. Turn off wheel switching and confirm the same input leaves the desktop unchanged.
- [ ] Save 0 ms and then a nonzero delay. After restarting Plasma Shell in each case, reopen the settings and verify both the displayed value and wheel behavior.

## Appearance and sizing

- [ ] Change both symbols, choose and clear a font override, and adjust font size and spacing.
- [ ] Turn off **Use theme colors**, change both colors, and reopen settings to verify persistence. Check **Bold active symbol** and **Dim inactive symbols**.
- [ ] On both orientations, try thin, medium, and thick panels. Confirm the indicators remain centered and legible. Check the Plasma Shell journal for widget-specific QML binding-loop warnings.
