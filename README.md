# RiceKit

[RiceKit](https://ricekit.app) changes how your whole Mac looks and works: themes, wallpapers and the colors of your apps, plus a bar, window borders, tiling and a Dock of its own.

This repository holds its downloads. The source code of RiceKit is not public.

## Install

RiceKit needs macOS 14 or newer.

[Download RiceKit](https://download.ricekit.app/latest), open the DMG and drag **RiceKit.app** to **Applications**.

Or with [Homebrew](https://brew.sh):

```bash
brew install --cask brs98/tap/ricekit
```

RiceKit installs its updates by itself. You can turn that off in its Settings. What is new in each version is at [ricekit.app/changelog](https://ricekit.app/changelog).

## What it costs

Everything works for the first 14 days, without an account or a card.

After that, themes, wallpapers, app colors and the launcher stay free. Tiling, the bar, window borders, RiceKit's Dock, Rices, the schedule and integrations need a license: $29 once, no subscription, for up to 2 Macs.

[Buy RiceKit](https://buy.ricekit.app)

## Remove RiceKit

1. If you want to use your license on another Mac, choose **Remove…** next to **Move to another Mac** in RiceKit's Settings.
2. Turn off your Rice under **Rices**, so that your desktop goes back to how it was. Turn off what is still on under **Desktop**.
3. Choose **Quit** in the menu of RiceKit's menu bar icon, and move **RiceKit.app** to the Trash. If you installed it with Homebrew, run `brew uninstall --cask ricekit` instead.

If RiceKit's Dock was still on, the Dock of macOS comes back about a minute later.

Your settings and your own themes stay in the folder `~/.config/ricekit`. Delete it if you don't want to keep them.

## Check the signature

RiceKit is signed with a Developer ID certificate and notarized by Apple. To check that yourself:

```bash
spctl --assess --type open --context context:primary-signature --verbose RiceKit.dmg
codesign --verify --verbose=4 /Applications/RiceKit.app
```

## Help

- **Something doesn't work:** [open an issue](https://github.com/brs98/ricekit-releases/issues/new/choose)
- **Licenses, payments and anything else:** [support@ricekit.app](mailto:support@ricekit.app)
- **Security problems:** see [SECURITY.md](./SECURITY.md)
- **Your own themes, templates and integrations:** [ricekit-community](https://github.com/brs98/ricekit-community)

## License

All rights reserved. See [LICENSE.md](./LICENSE.md) and the [terms](https://ricekit.app/terms).
