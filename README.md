# Soil Monitor

Field soil monitoring: a Flutter app (`app/`) that reads measurements from a
connected probe and shows them on phone or tablet.

[![Flutter](https://img.shields.io/badge/Flutter-app-02569B?logo=flutter&logoColor=white)](app/)
[![Android](https://img.shields.io/badge/Android-USB%20device-3DDC84?logo=android&logoColor=white)](app/android/app/src/main/res/xml/device_filter.xml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

## Platforms

Builds for Android, iOS, Linux, macOS, Windows and web from one codebase. The
Android manifest registers a `device_filter.xml`, so plugging the probe in over USB
brings the app to the foreground automatically instead of needing it opened by hand.

## Run

```bash
cd app
flutter pub get
flutter run                 # attached device
flutter build apk --release
```

Application id: `com.soil.soil_monitor`.

## License

Apache-2.0 — see [LICENSE](LICENSE).
