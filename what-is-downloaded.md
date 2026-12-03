# What is downloaded

For apps that Homebrew installs from a file, the file is the one named in the app's Homebrew cask:
the developer's own disk image, zip archive or installer package, fetched from the developer's
server. When a developer publishes one file per chip, both are fetched.

The file's size and SHA-256 checksum are computed from the bytes received. When Homebrew records a
checksum for that file, the two are compared, and the app page says when they match.

The file is unpacked with 7-Zip, without mounting or opening it. Inside, the app bundle named by
the cask is located; helper apps that ship in the same package (updaters, uninstallers) are not
taken for the app.

Apps sold only in the Mac App Store, and apps installed through a publisher's own installer, have
no file that can be fetched this way. Their pages show no "Inside the download file" block.

A file is read again when the app's version changes. See [MacSoftPark](https://macsoftpark.net/) for the pages themselves.
