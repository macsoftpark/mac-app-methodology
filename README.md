# How MacSoftPark reads a Mac installer

MacSoftPark is a catalog of Mac software. Each app page carries a block called "Inside the download file":
the installer's size and checksum, the chips the app is built for, the lowest macOS it declares, who
signed it and whether Apple holds a notarization ticket. These pages explain where every one of
those facts comes from, and what the method cannot tell.

Nothing is run. The installer is downloaded, unpacked and read as data.

- [What is downloaded](what-is-downloaded.md)
- [Chips: Apple Silicon, Intel, universal](chips.md)
- [Minimum macOS](minimum-macos.md)
- [Signature and notarization](signature.md)
- [What the method cannot tell](limits.md)

The results for 1090 apps are published as open data: <https://macsoftpark.net/wp-json/mtc/v1/dataset.json>.
