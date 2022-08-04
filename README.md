<div align="center">

# 📍 Android Geofencing App

**Android app that draws geofences on Google Maps and sends notifications on enter / dwell / exit.**

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white) ![Google Maps](https://img.shields.io/badge/Google%20Maps-4285F4?style=for-the-badge&logo=googlemaps&logoColor=white) ![2022](https://img.shields.io/badge/2022-2ea44f?style=for-the-badge)

</div>

---

## 📖 Overview

Long-press on the map to place a geofence; the app registers it with the Geofencing API and posts a notification when the device enters, stays in or leaves the area.

## ✨ Features

- Google Maps with circle overlays
- `GeofenceHelper` + `GeofenceBroadcastReceiver`
- Notification channel helper
- Background location permission flow

## 🚀 Getting Started

```bash
# Put your Maps key in app/src/debug/res/values/google_maps_api.xml, then build in Android Studio.
```

## 📁 Project Structure

```text
android-geofencing-app/
├── app/
│   ├── src/
│   ├── build.gradle
│   └── proguard-rules.pro
├── gradle/
│   └── wrapper/
├── build.gradle
├── gradle.properties
├── gradlew
├── gradlew.bat
└── settings.gradle
```

## 🎓 Context

Personal learning project, summer 2022.

---

<div align="center">

Made by **[Yunus Emre Coşkun](https://github.com/yunusemrecskn)** · Computer Engineering @ Fatih Sultan Mehmet Vakıf University

</div>
