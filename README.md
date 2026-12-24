# solana-mobile-flutter-kit

A starter and guides for building Solana Mobile apps in Flutter.

I build in Flutter, and when I looked at shipping an Android app to the
Solana dApp Store, the official path was React Native or Kotlin. The
Flutter page in Solana Mobile's docs still points at a package whose
repository is gone. There is a maintained wallet library,
[solana_kit](https://pub.dev/packages/solana_kit), but nothing that takes
you from a blank Flutter app to one that connects a wallet, signs, and is
ready for the store.

This is where I'm working that out.

## Where it stands

Early. I've confirmed solana_kit's wallet plugin builds on Flutter 3.47
and connects to a wallet. Signing and sending are next, on a real phone.
Nothing here is ready to use yet.
