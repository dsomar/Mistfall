# Security Policy

Mistfall is a free, open-source screen saver and app for the Mac, maintained in spare time. Security reports are welcome and taken seriously.

## Supported versions

Only the latest release gets security fixes. Before reporting, please check that the problem still happens with the newest version from the [Releases page](https://github.com/dsomar/Mistfall/releases/latest).

| Version | Supported |
| --- | --- |
| Latest release | Yes |
| Older releases | No |

## Reporting a vulnerability

**Please do not open a public issue, pull request or discussion for a security problem.**

Report it privately through GitHub instead:

1. Go to the [Security tab](https://github.com/dsomar/Mistfall/security) of this repository.
2. Click **Report a vulnerability** ([direct link](https://github.com/dsomar/Mistfall/security/advisories/new)).

Helpful things to include:

- What the problem is and what someone could do with it
- Whether it affects the app, the screen saver, or both
- Where you got Mistfall (the Releases page, the Mac App Store, or your own build)
- Your Mistfall version (Get Info on `Mistfall.app` or `Mistfall.saver` in Finder), your macOS version, and whether your Mac has Apple silicon or an Intel chip
- Steps to reproduce it, and a proof of concept if you have one

## What happens next

- I aim to acknowledge your report within 7 days and keep you updated while I look into it.
- If the problem is confirmed, I'll fix it in a new signed and notarized release and publish a GitHub security advisory. You'll be credited in the advisory unless you'd rather stay anonymous.
- Please give me reasonable time to ship a fix before you disclose the problem publicly. I'm happy to agree on a disclosure date with you.
- Mistfall is a free project, so there is no bug bounty.

## Scope

In scope:

- The Mistfall app and screen saver built from this repository
- The signed, notarized downloads on the Releases page (`Mistfall-App.zip` and `Mistfall-Screensaver.zip`), for example a build that is not properly signed, notarized or hardened
- The sandboxed Mac App Store variant (`MistfallStore`)
- The build and release setup (`project.yml`, `release.sh`)

Out of scope:

- Copies of Mistfall from anywhere other than this repository's Releases page or Apple's Mac App Store
- Forks and modified builds (please report those to whoever maintains them)
- Problems in macOS itself, including Metal and the screen saver system. Please report those to [Apple](https://security.apple.com).
- Problems that need an attacker to already have administrator access to, or full control of, the Mac
- Crashes, high CPU or GPU use, and visual glitches with no security impact. Please [open a regular issue](https://github.com/dsomar/Mistfall/issues) for those.

## What Mistfall does on your Mac

In normal use, Mistfall:

- Makes no network connections and collects no data
- Stores only its own settings (patterns, idle timer, mouse options) in macOS preferences
- Uses the standard macOS login item if you turn on "Open at Login" (you can remove it in System Settings › General › Login Items)
- Hands its bundled screen saver to macOS to install when you choose "Install as Screen Saver…"

Anything beyond this, such as network traffic, files written elsewhere, or a request for extra permissions or administrator access, is unexpected and worth reporting.

## Checking your download

Official builds are signed with a Developer ID and notarized by Apple. To check a copy, run these in Terminal (adjust the paths if you installed elsewhere):

```
codesign --verify --deep --strict --verbose=2 /Applications/Mistfall.app
spctl --assess --type execute --verbose /Applications/Mistfall.app
spctl --assess --type install --verbose ~/Library/Screen\ Savers/Mistfall.saver
```

Each `spctl` check should report `accepted` and `source=Notarized Developer ID`. If a copy fails these checks, don't run it, and please report where you got it.
