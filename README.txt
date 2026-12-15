MY ROOM MANAGER - ANDROID STUDIO PROJECT

This is the Android source project for a simple offline 15-room rent and electricity manager.
Features: first-launch 4-digit PIN, local on-device records, 15 rooms, tenant/mobile, rent due day, common rent and per-unit electricity rate, per-room meter readings, automatic units and bill, separate rent/electricity received amounts, monthly records, JSON backup/restore.

IMPORTANT SECURITY NOTE:
The starter PIN is stored locally as a simple value in this starter project and is not suitable for highly sensitive information. Do not reuse a banking or account PIN. For production distribution, replace this with a secure Android Keystore-backed PIN hash and add encrypted backups.

BUILD APK:
1. Install Android Studio on a computer and install Android SDK Platform 35.
2. Open this RoomManager folder in Android Studio.
3. Allow Gradle sync to finish.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Android Studio will show the APK location, usually app/build/outputs/apk/debug/app-debug.apk.
6. Transfer the APK to your Samsung S25 Ultra, open it, and allow installation from that source if Android asks.

No cloud account or internet permission is included. Data is stored in this app's local WebView storage. Uninstalling/clearing app data may erase records; use Backup regularly.
