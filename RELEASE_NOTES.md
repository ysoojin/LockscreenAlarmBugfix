# LockscreenAlarmBugfix v0.3.1 — iOS 17.0 / RootHide

RootHide `iphoneos-arm64e` package for the delayed hourly alarm notification problem on iOS 17.0.

**Changes in v0.3.1:** Unified the tweak display name, dylib, filter plist, and distribution filename as LockscreenAlarmBugfix. The package identifier and notification logic are unchanged.

**Previously verified on v0.3.0 in the user's device tests:**
- With **Lock Screen notifications OFF**, the hourly custom alarm sound plays once while locked.
- Returning to the Home screen approximately two minutes later produces **no late banner and no second sound**.
- Reopening the alarm app does not replay previously queued banners.
- Another hourly test also passed.

**How it works:** Prevents stale notifications for `com.xiaohaoxinxi.nz.hy` from being reposted through the iOS 17 notification dispatcher and banner destination, while leaving fresh alarms and unrelated apps alone. The delay threshold is 20 seconds.

**Installation:** Download `LockscreenAlarmBugfix_0.3.1_iphoneos-arm64e.deb` below and install with a **RootHide-compatible** package manager. Enable SpringBoard tweak injection if required by your RootHide setup; respring after installation. Replace older versions of the same package.

**Required notification settings for the original app:** Allow ON, Sounds ON, Banners ON (Temporary), Lock Screen OFF, Notification Center OFF, Badges OFF.

**Scope and cautions:** Tested on one iOS 17.0 configuration; not a universal iOS 17 fix. Other alarm apps are not covered unless their exact bundle IDs are added to the allowlist. As a SpringBoard hook, it may conflict with other notification tweaks; keep an uninstall/safe-mode recovery path. See the [README](https://github.com/ysoojin/LockscreenAlarmBugfix#readme) for configuration and troubleshooting.
