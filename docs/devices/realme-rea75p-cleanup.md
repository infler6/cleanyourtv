# Realme TechLife REA75P cleanup record

Device: Dixon India realme TechLife REA75P, Android/Google TV 14 (SDK 34), firmware UKRE.260524.035 / 15882790. This records one owner's session, not a several-day validated universal debloat list.

## Final state

After a factory reset, the stock Google TV launcher was retained. The following packages were disabled for user 0 and appeared in the disabled-package output again after the requested restart check:

| Package | Effect |
| --- | --- |
| `com.google.android.youtube.tvmusic` | Disables YouTube Music; ordinary YouTube remains enabled. |
| `com.google.android.play.games` | Disables the Play Games app. |
| `tv.anoki.acr.anokiacroptin` | Disables the Anoki ACR opt-in/control component; this does not establish that all tracking stops. |
| `com.google.android.feedback` | Disables Google feedback and bug-report handling. |

The owner confirmed YouTube playback and the Input button worked during cleanup. No measured performance improvement or complete ad blocking was established. Google TV promotional banners remain. SonyLIV was absent from the post-reset package inventory, so it was not included in the final batch.

Google TV Home, setupwraith, Play Store/Services, the keyboard, Bluetooth, TV/HDMI middleware including `com.cltv.mal`, firmware updates, and casting services were retained. Realtek partnercustomizer, retailmode and Android feedbackconsent were inspected but not disabled. No new launcher is part of this final cleanup. Earlier launcher experiments were superseded by the owner's reset and return to stock Home.

## Reproduce only with the owner's chosen apps

Back up packages, disabled packages, getprop and all settings first. Keep backups and recovery records private. Confirm the exact model and inspect packages before applying this to another TV. From the repository root, with the existing Python environment and authorized ADB connection:

```powershell
$tvIP = Read-Host "TV IP address"
New-Item -ItemType Directory -Force work | Out-Null
$list = "work\cleanup-$(Get-Date -Format yyyyMMdd-HHmmss).txt"
@(
    "com.google.android.youtube.tvmusic"
    "com.google.android.play.games"
    "tv.anoki.acr.anokiacroptin"
    "com.google.android.feedback"
) | Set-Content $list -Encoding ascii
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\tools\disable.ps1 -TvHost $tvIP -List $list
```

Use the existing guarded tool, not a blanket uninstall list. Stop on errors. Preserve the exact list path and the recovery record the tool prints. Verify the disabled list and take screenshots between small batches. Wait at least 15 seconds or run `adb shell sync` before rebooting; reconnect and verify again. Test actual remote buttons and playback.

## Restore

For a new run above, use the same `$list` and recovery record:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\tools\restore.ps1 -TvHost $tvIP -List $list -Stock com.google.android.apps.tv.launcherx
```

For the original session, use the original locally saved restore script and list instead. A copied or newly created list is not a substitute for the original recovery record. No system packages were uninstalled.

## Debugging closure

Port 5555 initially remained open. After switching the ADB daemon to USB mode with `adb -s <tv ip>:5555 usb`, the owner reported that `tools/adb-closed.py` found the port closed with a refused connection. This confirms closure at that moment only, not persistent closure after reboot or closure of a separate Wireless debugging port.

For permanent closure, turn USB debugging, Network/ADB debugging and Wireless debugging off in TV settings and revoke authorizations. Record any Wireless debugging port from `adb mdns services` and check it before rebooting; then reboot and check 5555 again:

```powershell
.\tools\venv\Scripts\python.exe tools\adb-closed.py $tvIP
```

The ADB-based laptop remote requires debugging and cannot operate through a closed port. No backups, account information, device addresses, keys, screenshots or compiled APKs are published with this record.
