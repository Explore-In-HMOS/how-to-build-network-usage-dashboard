# How To Build Network Usage Dashboard

HarmonyOS smart watch codelab for network awareness on a standalone watch. Seven screens in an `ArcSwiper`: a usage ring with Wi-Fi and mobile tiles, per-interface RX/TX details, a bar chart of saved daily usage, settings (usage limit in MB, notifications, history reset), the default network's bearer, metered state and bandwidth, a PEM certificate trust check plus cleartext policy, and an mDNS browser for `_http._tcp` and `_https._tcp`. Traffic counters are polled every 30 seconds through Network Kit `statistics`; when the threshold is reached a local notification is published. Settings and daily history persist in ArkData preferences. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page (`pages/Index`) hosting child components in `ArcSwiper` |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | Network Kit (`statistics`, `connection`, `networkSecurity`, `mdns`), Notification Kit (`notificationManager`), ArkData (`preferences`), ArkUI (`ArcSwiper`), Ability Kit, `@ohos.process` |
| Permissions | `ohos.permission.GET_NETWORK_INFO`, `ohos.permission.INTERNET` |
| Third-party packages | None |
| Tested on | Huawei Watch 5, DevEco Studio simulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `ArcSwiper` shell; starts polling (30 s) in `aboutToAppear`, stops it in `aboutToDisappear` |
| `entry/src/main/ets/pages/DashboardScreen.ets`, `DetailPage.ets`, `HistoryPage.ets`, `SettingsPage.ets` | Usage ring, per-interface list, saved history chart, settings |
| `entry/src/main/ets/pages/PolicyPage.ets` | `connection.isDefaultNetMetered`, `getDefaultNet`, `getNetCapabilities` (bearer, metered, internet, bandwidth) |
| `entry/src/main/ets/pages/SecurityPage.ets` | `networkSecurity.certVerification` with an embedded ISRG Root X1 PEM; cleartext checks for `CHECK_HOST` (`www.example.com`) |
| `entry/src/main/ets/pages/ServicesPage.ets` | `mdns.createDiscoveryService` per `SERVICE_TYPES`, `resolveLocalService` |
| `entry/src/main/ets/services/NetworkMonitorService.ets` | Polling; `getIfaceRx/TxBytes` for `KNOWN_IFACES` (`wlan0`, `rmnet0`, `eth0`, `lo`), then `getAllRx/TxBytes`, then `getUidRx/TxBytes(process.uid)`; publishes the snapshot to `AppStorage` |
| `entry/src/main/ets/services/AlertService.ets` | Threshold check, at most one notification per day (id 1001) |
| `entry/src/main/ets/services/StorageService.ets` | Preferences store `net_usage_prefs` for settings and history |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Initializes storage; on background appends today's usage record from the `netSnapshot` in `AppStorage` |
| `entry/src/main/ets/models/`, `components/`, `utils/` | Data types, UI tiles and ring, `LazyForEach` data source, byte and Wi-Fi helpers |

## Before it runs

- Traffic counters are often unavailable to normal debug builds and on simulators; the dashboard then shows an unavailable state while the other screens still work.
- Do not add `ohos.permission.GET_NETWORK_STATS`: it is a system-level permission and can stop the app from installing on some simulators.
- mDNS discovery needs other devices advertising HTTP/HTTPS services on the same local network.
- The app never calls `notificationManager.requestEnableNotification`; enable notifications for the app in system settings before testing the limit alert.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- The sample shows awareness and local alerts only; it does not set system cellular quotas or block other apps.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
