# 📍 GeoTasker

## 📌 Overview

GeoTasker is a smart, context-aware Android application that helps users manage tasks by tying them to specific geographic locations. It utilizes geofencing technology to provide real-time alerts, ensuring you never forget a task when you are near a relevant destination—whether it's picking up groceries, returning library books, or arriving home.

---

## 📸 App Screenshots

<p align="center">
  <img src="add task .jpeg" alt="Add Task Screen" width="280"/>
  <img src="pending.jpeg" alt="Pending Task Screen" width="280"/>
  <img src="completed.jpeg" alt="Completed Task Screen" width="280"/>
</p>

---

## 🚀 Key Features

* 📍 **Geofencing Integration**
  Create virtual "reminder zones" around coordinates to trigger alerts based on proximity.

* 🗺️ **Interactive Map**
  Visualize all your pending tasks and their locations on a map interface.

* 🔔 **Smart Proximity Alerts**
  Receive high-priority notifications when entering or departing a designated task area.

* 🏷️ **Task Categorization**
  Organize to-dos with tags such as Shopping, Work, or Home, and use filters to sort by date or distance.

* ⚙️ **Advanced Customization**
  Define specific reminder radii, custom notification tones, and active working hours.

---

## 🛠️ Technical Stack

* **Language:** Kotlin
* **UI Framework:** Jetpack Compose (Declarative UI)
* **Architecture:** MVVM with Hilt (Dependency Injection)
* **Local Database:** Room Persistence Library
* **Networking:** Retrofit & OkHttp
* **Location Services:** Google Play Services Location API
* **Maps & Geocoding:** Geoapify API
* **Background Processing:** WorkManager & Foreground Services

---

## 🔐 Permissions

GeoTasker requires the following permissions:

* `ACCESS_FINE_LOCATION` & `ACCESS_COARSE_LOCATION` — Precise user location
* `ACCESS_BACKGROUND_LOCATION` — Geofence triggers when app is closed
* `FOREGROUND_SERVICE_LOCATION` — Active tracking while app is in use
* `POST_NOTIFICATIONS` — Notifications on Android 13+

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/satyabrat-panda/GeoTasker.git
```

### 2️⃣ API Key Setup

This project requires a **Geoapify API Key**.

Add your key to the `local.properties` file:

```properties
GEOAPIFY_API_KEY=your_api_key_here
```

### 3️⃣ Build the Project

* Open in **Android Studio**
* Sync Gradle files
* Requirements:

  * Target SDK: **34**
  * JDK: **17**

---

## ✅ You're Ready!

Run the app on an emulator or device and start managing tasks based on your location 🚀
