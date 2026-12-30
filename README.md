# RiceKit downloads

[RiceKit](https://ricekit.app) changes how your whole Mac looks: themes, wallpapers and the colors of your apps, plus a bar, window borders, tiling and a Dock of its own.

This repository holds its downloads. The source code of RiceKit is not public.

## Install

RiceKit needs macOS 14 Sonoma or newer.

[Download RiceKit](https://download.ricekit.app/latest), open the DMG and drag **RiceKit.app** to **Applications**. Older versions are under [Releases](https://github.com/brs98/ricekit-releases/releases).

Or with [Homebrew](https://brew.sh):

```bash
brew install --cask brs98/tap/ricekit
```

RiceKit updates itself. What is new in each version is at [ricekit.app/changelog](https://ricekit.app/changelog).

## What it costs

Everything works for the first 14 days. You need no account and no credit card.

After that, themes, wallpapers, app colors and the app launcher stay free. Tiling, the bar, window borders, RiceKit's Dock, Rices, the schedule and integrations need a license: $29 once, no subscription, for up to 2 Macs.

[Buy RiceKit](https://buy.ricekit.app)

## Remove RiceKit

Turn these off in RiceKit first, so that your Mac goes back to how it was:

1. Your Rice, under **Rices**.
2. The Dock, the bar, window borders and window tiling, under **Desktop**.
3. The change of themes by time of day, if you use it, under **Settings**.

Then choose **Quit** in the menu of RiceKit's menu bar icon and move **RiceKit.app** to the Trash. If you hid the icon, turn on **Show RiceKit in the menu bar** in **Settings** first. If you installed it with Homebrew, run `brew uninstall --cask ricekit` instead.

Did you remove RiceKit while its Dock was on, and the Dock of macOS stays away? Run this in Terminal:

```bash
defaults delete com.apple.dock autohide-delay
defaults write com.apple.dock autohide -bool false
killall Dock
```

Your settings and your own themes stay in `~/.config/ricekit`. Delete that folder if you don't want to keep them. It also holds the license of this Mac: to use it on another one, choose **Remove…** next to Move to another Mac in **Settings** before you remove RiceKit.

## Check the signature

RiceKit is signed with a Developer ID certificate and notarized by Apple. To check that yourself:

```bash
spctl --assess --type install --verbose RiceKit.dmg
codesign --verify --verbose=4 /Applications/RiceKit.app
```

## Help

- **Something doesn't work:** [open an issue](https://github.com/brs98/ricekit-releases/issues/new/choose)
- **Licenses, payments and anything else:** [support@ricekit.app](mailto:support@ricekit.app)
- **Security problems:** see [SECURITY.md](./SECURITY.md)
- **Your own themes, templates and integrations:** [ricekit-community](https://github.com/brs98/ricekit-community)

## License

The downloads are © 2026 Brandon Southwick. All rights reserved. See [LICENSE.md](./LICENSE.md).
