# AGENTS.md

Notes for coding agents and contributors working on Mistfall. Every command below was run
on 2026-12-08 on macOS 15 with Xcode 26.3 and XcodeGen 2.45.2.

## What is where

- `project.yml` is the project definition. `Mistfall.xcodeproj` is generated from it, so
  change `project.yml`, run `xcodegen generate`, and commit both.
- The version and build number are set once, in the top-level `settings` of `project.yml`
  (`MARKETING_VERSION`, `CURRENT_PROJECT_VERSION`). All three targets use them.
- `Mistfall/` holds the engine and the standalone app. `Saver/` is the screen saver wrapper
  around the same engine. `Store/` holds the Mac App Store listing and entitlements.
  `tools/` holds two small helper programs.
- Targets: `MistfallSaver` (builds `Mistfall.saver`), `Mistfall` (the app, with the screen
  saver inside it) and `MistfallStore` (the sandboxed Mac App Store app).

## Build

Mistfall builds on macOS only. The code uses AppKit, CoreGraphics, Metal and ScreenSaver,
which other systems do not have.

```
xcodegen generate
xcodebuild -scheme Mistfall -configuration Release -derivedDataPath /tmp/MistfallBuild CODE_SIGNING_ALLOWED=NO build
xcodebuild -scheme MistfallStore -configuration Release -derivedDataPath /tmp/MistfallStoreBuild CODE_SIGNING_ALLOWED=NO build
```

- The first build leaves `Mistfall.app` and `Mistfall.saver` in
  `/tmp/MistfallBuild/Build/Products/Release`.
- Both schemes produce a `Mistfall.app`, so give each its own `-derivedDataPath`.
- `CODE_SIGNING_ALLOWED=NO` builds without a certificate. Leave it out to sign with your own.

## Checks

There are no unit tests. These are the checks that exist:

- Syntax only, no build: `swiftc -parse Mistfall/*.swift`
- Draw a pattern to a picture without opening a window:
  `/tmp/MistfallBuild/Build/Products/Release/Mistfall.app/Contents/MacOS/Mistfall --screenshot /tmp/out.png --pattern orb --frames 120 --size 800x500`
  Add `--cpu` to draw on the processor instead of the graphics chip. A drawing change should
  look the same both ways. `--pattern` takes a name from `enum Pattern` in
  `Mistfall/Engine.swift`, and `--seed <number>` makes a run repeatable.
- Run the built screen saver in a plain window for a few seconds:
  `swiftc tools/saver-test.swift -o /tmp/mistfall-saver-test` then
  `/tmp/mistfall-saver-test /tmp/MistfallBuild/Build/Products/Release/Mistfall.saver 3`.
  It prints `saver ok` and the frame rate.
- Each file in `tools/` is a separate program with code at the top level. Compile them one
  at a time, never together with the app sources.
- Continuous integration (`.github/workflows/build.yml`) builds both schemes, unsigned, on
  every pull request and every push to `main`.

## Releasing

`release.sh` builds, signs, notarizes and zips the app and the screen saver into `dist/`.
`release-app-test.sh` makes a test build of the app alone in `dist-test/`. Both need a
"Developer ID Application" certificate in the keychain and a notarytool keychain profile
named `mistfall`. `release-app-test.sh` also needs an existing
`dist/Mistfall-Screensaver.zip`. Only the maintainer can run them.

## Things to know before changing code

- The screen saver draws on the processor: `drawWithGPU` is `false` in
  `Saver/MistfallView.swift`. With graphics-chip drawing, the screen saver showed a black
  screen on macOS 26. Do not switch it on without testing on macOS 26.
- The project does not use a formatter. Keep the existing style and do not reformat files.
- `Mistfall/Engine.swift` is about 1,600 lines. Make small, targeted edits to it.
