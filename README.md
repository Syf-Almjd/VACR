# VACR Services

Android app for a residential community: a service directory where residents pick a home service and send a pre-filled WhatsApp order request in a couple of taps.

[![Java](https://img.shields.io/badge/Java-Android-ED8B00?logo=openjdk&logoColor=white)](https://developer.android.com)
[![Platform](https://img.shields.io/badge/platform-Android%205.0%2B-3DDC84?logo=android&logoColor=white)](app/build.gradle)
[![Last commit](https://img.shields.io/github/last-commit/Syf-Almjd/VACR)](https://github.com/Syf-Almjd/VACR/commits)
[![Stars](https://img.shields.io/github/stars/Syf-Almjd/VACR?style=flat)](https://github.com/Syf-Almjd/VACR/stargazers)

> **Academic / community project.** Written in early 2022 as a small community-service app for the residents of a condominium in Kuala Lumpur. Archived as a portfolio piece; not actively maintained.

## What it does

VACR Services (`com.mjd.vacrservices`, version 1.0.2) lists everyday services for residents (car wash, grocery delivery, house cleaning, tutoring, fitness coaching, car maintenance, hairdressing, pet walking, laundry, electrical work, recycling and donations). Each service has its own screen with options; choosing one opens WhatsApp with a ready-written message to the service coordinator. There is no backend: the app is a thin front end over WhatsApp, phone/email intents, Google Forms and a few web pages.

## Features

- **Searchable service list** - main screen with 14 entries (title, description, image, status label) and a live text filter.
- **Per-service screens** - separate Villa and Kuala Lumpur variants for car wash, house cleaning and market/grocery services, plus location pickers.
- **One-tap ordering** - options launch a WhatsApp deep link (`api.whatsapp.com/send`) with a pre-filled request message.
- **Request forms** - Google Forms links for custom or "other service" requests and feedback.
- **Community pages** - about, contact options (call / email intents), a food-bank information page, news and updates screens.
- **First-run intro** - an info slider shown once, tracked with `SharedPreferences`.
- **Offline screen** - dedicated "no internet" activity.

## Tech stack

| Area | Technology |
|---|---|
| Language | Java 8 |
| Platform | Android (`minSdk 21`, `compileSdk`/`targetSdk 30`), Gradle |
| UI | AndroidX AppCompat, Material Components, ConstraintLayout, Navigation |
| Integrations | WhatsApp deep links, Android intents (call, email), WebView, Google Forms |

## Architecture

```mermaid
flowchart TD
    SP["SplashScreen"] --> MA["MainActivity<br/>searchable service list"]
    MA -->|"first launch"| IP["infoPage<br/>intro slider"]
    MA --> LOC["Location pickers<br/>car wash, cleaning, market, workout"]
    MA --> VS["Villa_Services<br/>one activity per service"]
    LOC -->|"on-site"| VS
    LOC -->|"Kuala Lumpur"| KL["KL_Services<br/>car wash, cleaning, market"]
    VS --> WA["WhatsApp deep link<br/>pre-filled request"]
    KL --> WA
    VS --> GF["Google Forms<br/>custom requests"]
    MA --> AB["Main/About<br/>contact, feedback, food bank"]
    AB --> IN["Call / email intents"]
```

## Project structure

```
app/src/main/java/com/mjd/vacrservices/
├── Main/              # Splash, main list, adapter, news, updates, offline screen
│   └── About/         # About, contact, feedback, food-bank pages
├── Villa_Services/    # One activity per on-site service
│   └── Service_Providers/
├── KL_Services/       # Kuala Lumpur variants of selected services
└── Locations/         # Location selection screens
app/src/main/res/      # Layouts and drawables
```

## Getting started

**Prerequisites:** Android Studio, a JDK compatible with Android Gradle Plugin 7.1.1, and an Android device or emulator (API 21+).

```bash
git clone https://github.com/Syf-Almjd/VACR.git
cd VACR
./gradlew assembleDebug      # or open the project in Android Studio and run "app"
```

> The build setup dates from 2022 (`jcenter()`, AGP 7.1.1) and has not been re-verified recently; it may need dependency updates for current toolchains. Order links point to the original community's WhatsApp number and forms; replace them before reusing the app.

## Status

Archived coursework-style community project. Ratings and status labels in the service list are hard-coded display values, not live data. There are no automated tests beyond the Android template stubs.

## Author

**Saif Almajd** - [github.com/Syf-Almjd](https://github.com/Syf-Almjd)
