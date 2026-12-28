# KEY CHAI Bridge — initial Android companion

This project reads Android media-session metadata exposed to a NotificationListenerService
and sends track metadata plus 56x56 RGB565 album artwork to KEY CHAI V2 over BLE.

## Build on GitHub
1. Create a new repository named `KEY-CHAI-Bridge`.
2. Upload all files and folders from this ZIP to the repository's `main` branch.
3. Open Actions and select **Build KEY CHAI Bridge APK**.
4. Tap **Run workflow** (or wait for the push build).
5. Open the completed run and download artifact `KEY-CHAI-Bridge-debug`.
6. Extract `app-debug.apk` and install it on Android.

## Phone setup
1. Open KEY CHAI Bridge.
2. Tap **Enable music access** and enable KEY CHAI Music Access in Android settings.
3. Return and tap **Connect to KEY CHAI V2**; grant Nearby devices permissions.
4. Ensure the ESP32 advertises the service UUID and device name `KEY CHAI V2`.

## Compatibility notes
- Android 8.0+; target SDK 35.
- Spotify/JioSaavn must expose a media session and artwork for automatic updates.
- Android battery restrictions can pause background delivery; allow background activity if needed.
- This is the first integration milestone: metadata and artwork transport are included. ESP32-to-phone playback-command handling and robust reconnect/status UI are follow-up work.
- Firmware artwork characteristic must accept acknowledged writes (`NIMBLE_PROPERTY::WRITE`) as well as write-without-response if retaining both modes.
