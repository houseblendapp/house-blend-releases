# House Blend releases

Downloads and update files for **House Blend**: Windows apps and games on a Mac.
Website: https://houseblend.app

- **Install:** download `HouseBlend.dmg` from the [latest release](https://github.com/houseblendapp/house-blend-releases/releases/latest)
  (or https://houseblend.app/download/), open it and drag House Blend to Applications. House Blend is signed with
  our Apple Developer ID and notarized by Apple. Each release lists the DMG's SHA-256. Latest: Beta 1.4.3.2 (build 2408, 16 December 2026).
- **Updates** come to House Blend by itself through `https://houseblend.app/releases/<channel>/manifest.json`
  (signed manifests; the `channel-beta` pre-release holds the current beta channel files).
- **Beta:** House Blend is in beta and free to use until version 1.0. From 1.0, every Mac gets a 30-day trial, then
  House Blend is a paid licence (https://houseblend.app/pricing/).
- **Source code** of the open-source components (Wine, vkd3d-proton, DXVK and others, with our changes) is attached to
  each release as `house-blend-sources-<version>.tar.gz`.

## Help and reporting a problem
The quickest way is **Report a Problem…** on the app in House Blend (it attaches that app's logs, which you see
before sending). You can also open an issue here with the reference code it gives you, ask the community on
[Discord](https://discord.gg/sdaxuZduKW), or mail support@houseblend.app. House Blend's own code is not in this
repository, so pull requests can't be accepted here.

Security issues: please use GitHub's private vulnerability reporting on this repository, or mail
security@houseblend.app (https://houseblend.app/security/).
