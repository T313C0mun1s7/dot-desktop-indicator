# Test Checklist

## Install and load

- Install the plasmoid with `kpackagetool6 -t Plasma/Applet -i .`
- Restart Plasma Shell
- Confirm `Dot Desktop Indicator` appears in the widget picker
- Add it to a panel
- Remove it from the panel and add it again

## Desktop state updates

- Confirm one dot is shown for each current virtual desktop
- Change the active desktop with a keyboard shortcut and confirm the solid dot moves immediately
- Add a virtual desktop in Plasma settings and confirm a new dot appears immediately
- Remove a virtual desktop and confirm the dot count decreases immediately
- Rename or reorder desktops in Plasma settings and confirm the widget keeps following KWin's desktop order without stale state

## Interaction

- Click each dot and confirm it switches to that desktop
- Middle click a dot and confirm nothing happens
- Right click the widget and confirm the normal plasmoid context menu still appears
- With wheel switching enabled, scroll up and down over a dot and confirm the previous and next desktops are selected
- Repeat over the gaps and padding between and around dots; confirm each area switches desktops
- Check that wheel events over neighboring panel widgets retain their normal behavior
- Disable wheel switching and repeat over dots, gaps, and padding; confirm no desktop switch occurs
- Repeat the interaction checks on horizontal and vertical panels

## Scroll delay

- On a fresh instance, confirm **Scroll delay (ms)** starts at 140. Scroll rapidly in each direction and check that events arriving during the cooldown are ignored.
- Set the delay to 600 ms. Try two notches less than 600 ms apart, then wait and confirm the next notch switches again.
- Set the delay to 0. With enough desktops available, confirm that rapid consecutive notches each advance one desktop in both directions. Disable mouse wheel switching and confirm the same input leaves the active desktop in place.
- Save a custom delay, restart Plasma Shell, and reopen the settings. Confirm the saved value is still displayed and applied.

## Configuration

- Change the inactive symbol and confirm all inactive desktops update
- Change the active symbol and confirm the active desktop updates
- Change the font family override and confirm the dots use it
- Clear the font family override and confirm the widget goes back to the default font
- Change the font size and confirm the dots resize without clipping at common panel heights
- Change spacing and confirm the gaps between dots update
- Disable theme colors and confirm the inactive and active color pickers control the dots
- Reopen the settings dialog after disabling theme colors and confirm the toggle state persists
- Enable `Bold active symbol` and confirm only the active dot changes weight
- Enable `Dim inactive symbols` and confirm inactive dots become visually quieter

## Panel sizes

- Test the widget on a short panel height
- Test the widget on a medium panel height
- Test the widget on a taller panel height
- Test a vertical panel at narrow, medium, and wide widths with at least four desktops; confirm all symbols fit in a column
- Resize both panel orientations with custom symbols, font sizes, and colors; confirm symbols remain centered and legible
- Restart Plasma Shell and check its journal for widget-specific QML binding-loop warnings
