# Signature and notarization

A signed Mac program carries its signature inside the executable. Read from it:

- the kind of signature: a Developer ID certificate, the Mac App Store, another certificate, an
  ad-hoc signature, or none;
- the name and team identifier in the Developer ID certificate;
- the hash of the code directory, which identifies exactly this build.

That hash is sent to Apple's public ticket service, the same one macOS asks when an app is first
opened. If Apple returns a ticket, the app page says "Notarized by Apple: Yes".

When no ticket is returned the page says nothing. A missing ticket is not proof that an app was
never notarized (the lookup can miss), and it says nothing about whether the app is safe.
