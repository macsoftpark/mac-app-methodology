# Chips: Apple Silicon, Intel, universal

A Mac program is a Mach-O file. Its header names the processor it was compiled for; a "fat" file
carries several programs, one per processor, behind a small table of contents.

The app's main executable (the one its Info.plist names) is opened and that header is read:

- `arm64` only: the app runs on Apple Silicon Macs and not on Intel Macs;
- `x86_64` only: the app is built for Intel and runs on Apple Silicon through Rosetta 2;
- both in one file: a universal build.

When the developer offers two downloads, each is read. Two files that together cover both chips are
reported as "separate builds". If the second file turns out to be an earlier release kept for Intel
Macs, the current release is reported as Apple Silicon only and the earlier one is named.

The report built from this: [Which Mac apps no longer run on Intel Macs](https://macsoftpark.net/guides/mac-apps-without-intel-support/).
