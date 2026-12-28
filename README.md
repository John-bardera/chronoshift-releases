# ChronoShift Releases

Official download and update distribution repository for **ChronoShift**, a translucent analog clock utility for macOS.

## Official Website

See the landing page for the product overview, features, pricing, and legal notices.

- English: https://chronoshift.johnbardera.work/en/
- 日本語: https://chronoshift.johnbardera.work/
- 简体中文: https://chronoshift.johnbardera.work/zh/

## Download

- **Latest version (fixed URL):** https://github.com/John-bardera/chronoshift-releases/releases/latest/download/ChronoShift.dmg
- [Latest release](https://github.com/John-bardera/chronoshift-releases/releases/latest) (release notes and changelog)
- [All releases](https://github.com/John-bardera/chronoshift-releases/releases)

Every release attaches the installer under the fixed asset name `ChronoShift.dmg`. The official site always links to the `latest` URL, so no site update is needed for new versions.

### System Requirements

- macOS 13 Ventura or later
- Apple Silicon Mac only
- Intel Macs and Windows are not supported

## First Launch (Not Yet Notarized)

As an early independent release, this build is currently **not notarized by Apple**. On first launch, macOS Gatekeeper requires a one-time manual approval (subsequent launches open normally):

1. Move `ChronoShift.app` to `/Applications` and try opening it once, then click **Done** on the warning dialog.
2. Within **1 hour**, open **System Settings → Privacy & Security**, scroll down to the Security section, and click **Open Anyway**.
3. Confirm **Open** and enter your login password when prompted.

On macOS 14 Sonoma or earlier, you can also Control-click `ChronoShift.app` → **Open**.

SHA-256 checksums for the release assets are listed in each release's notes.

## Free vs Pro

- **Free**: $0, no time limit. Includes the 3 core modes, 2 dial styles (Classic & Ticks), 5 matte palettes, and core window controls.
- **Pro**: one-time purchase ($7.99 USD / ¥980 JPY / CN¥38 CNY, no subscription; local taxes are shown at checkout). Unlocks Position Lock (click-through), continuous 0.5×–3.0× speed control (20–120s per cycle), custom presets, all 5 dial styles, and all 8 palettes plus per-element custom hex colors. One personal license covers up to 3 Macs you own simultaneously.

You can try all Pro features over your own wallpaper with the built-in **Pro Preview** before purchasing. See the pricing section on the [official website](https://chronoshift.johnbardera.work/) for purchase and license activation details.

## Privacy

ChronoShift collects **no in-app telemetry**. All preferences are stored locally in JSON. Outbound network requests occur only for startup update checks and optional online license activation or deactivation.

## Support

- Contact: support@johnbardera.work
- Bug reports and feature requests: [GitHub Issues](https://github.com/John-bardera/chronoshift-releases/issues)

GitHub Issues are public. Please do not include license keys, order numbers, email addresses, or other personal information. For purchase and licensing matters, contact the email address above.
