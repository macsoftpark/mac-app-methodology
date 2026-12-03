# Minimum macOS

Three sources are used, in this order:

1. what the developer states on its own site, when someone has checked it by hand;
2. the requirement recorded in the app's Homebrew cask;
3. the version the executable itself declares in its load commands (`LC_BUILD_VERSION`, or
   `LC_VERSION_MIN_MACOSX` in older builds).

The executable's own figure comes last because apps often declare an older system than they in
fact need. It is still shown on the app page, labelled as what the file declares.
