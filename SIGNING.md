# Signing — retired

This repo holds the v1.0.0 to v1.1.0 release line. **Do not build or sign anything here.**

The release keystore used for those APKs (`yourfiles-release.jks`, alias `yourfiles`) was committed to this repo together with its passwords, so it is public in the git history and cannot be used again. It is retired. The v1.1.0 APK on the Releases page is still signed with it.

The live key and the current release line are in [Bilal140202/Your-Files-Redesign](https://github.com/Bilal140202/Your-Files-Redesign); its `SIGNING.md` says where the current key lives.

Signing material must never be committed here or anywhere else: `*.jks`, `*.keystore` and `keystore.properties` are gitignored, and they stay that way.
