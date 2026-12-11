# Development and packaging

## Desktop state and input

The widget watches `org.kde.KWin` on the session bus and reads `desktops`, `current`, and `navigationWrappingAround` from `org.kde.KWin.VirtualDesktopManager` at `/VirtualDesktopManager`. It sorts desktops by position, uses their IDs for switching, and shows the active desktop's name in the tooltip. It refreshes the properties on QML notifications and polls every 150 ms while KWin is registered.

Reads use `org.kde.plasma.workspace.dbus`. Writes use Plasma5Support's executable data source to run `/usr/bin/dbus-send` and set the `current` property. Keep that write path unless a replacement has been verified in a running panel.

A mouse area covers the widget so wheel events over dots, gaps, and padding can switch desktops. A positive delay filters subsequent events after each accepted event. Zero bypasses the timer because even a zero-interval QML timer waits for the animation clock. Dot delegates handle left clicks, consume middle clicks, and leave right clicks to Plasma's context menu.

## Panel layout and widget discovery

The representation switches between a row and a column using the panel's `Plasmoid.formFactor`. Unconstrained font metrics set the preferred panel thickness, and rendered glyphs are sized to the available thickness. Keeping those measurements separate avoids a layout binding loop. A Qt5Compat color overlay applies theme or custom colors to the glyphs.

In `metadata.json`, `FormFactors` declares the desktop platform. Panel orientation is determined at runtime. The picker icon is the bundled `contents/icons/dot-desktop-indicator.svg`.

## Prepare a release archive

Set `KPlugin.Version` in `metadata.json` to the intended release version and commit the change. Run these commands from the repository root.

```sh
version=$(git show HEAD:metadata.json | python3 -c 'import json, sys; print(json.load(sys.stdin)["KPlugin"]["Version"])')
archive="dist/net.prime42.plasma.dotdesktopindicator-${version}.zip"
mkdir -p dist
git archive --format=zip --output="$archive" HEAD metadata.json contents LICENSE
unzip -t "$archive"
sha256sum "$archive"
```

The archive places `metadata.json` and `contents/` at its root for KPackage. Build a new archive from the selected release commit if anything changes. Verify the archive using the [test checklist](TEST-CHECKLIST.md) in an isolated Plasma VM. The [changelog](CHANGELOG.md) supplies the release notes, and [STORE-LISTING.md](STORE-LISTING.md) supplies the listing copy and screenshot order.
