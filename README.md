# Outreach — Driver App

An Android app for drivers of a free accessible transportation service for people with disabilities. Drivers see their daily and weekly schedule, start trips, share their live location, and record which passengers attended. It works together with the [Passenger app](https://github.com/TaghreedLouz/Client).

Built for the InterPal Outreach Project, 2023, as a team project.

![Android](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Language-Java-ED8B00?logo=openjdk&logoColor=white)
![Firebase](https://img.shields.io/badge/Backend-Firebase-FFCA28?logo=firebase&logoColor=black)
![Pattern](https://img.shields.io/badge/Pattern-MVP-5D9175)

## Features

- **Phone number login** with SMS verification code (Firebase Auth).
- **Schedule:** daily and full-week views of trips and their itinerary.
- **Start a trip** and share the driver's live location in the background (location service), so passengers can follow it on the map.
- **Attendance:** see the passengers (beneficiaries) of a trip and mark who attended and who was absent.
- **Archive** of past trips with their attendance.
- **Notifications.**
- **Profile** with editing (photo, vehicle ID, city, day off), plus settings, contact us, about us and onboarding.

## How the two apps work together

Both apps share one Firebase project (Cloud Firestore). This app publishes the driver's location and the trip schedule; the passenger app reads them and writes attendance confirmations back.

## Tech stack

| Library | Purpose |
|---|---|
| Firebase Auth | Phone login |
| Cloud Firestore, Realtime Database, Storage | Data, trips and profile images |
| Firebase Crashlytics, Analytics | Crash reports and analytics |
| Google Maps, Play Services Location, GeoFire | Maps and live location |
| EventBus | Location updates from the background service to the UI |
| Glide, Gson | Images and JSON |
| `pinview` | Verification code input |

## Architecture

Model-View-Presenter (MVP): each screen has an Activity or Fragment (view), a View interface and a Presenter that talks to Firebase.

```text
app/src/main/java/com/example/driveroutreach/
├── model/                 # data models
├── ui/activities/         # login, verification, main (with location service), profile, settings...
├── ui/fragments/          # home, schedule (days), archive, profile
├── ui/base_classes/       # base activity, fragment, presenter
├── adapters/
└── listeners/
```

## Getting started

Open the project in Android Studio and run it on a device with location enabled. To use your own Firebase project, replace `app/google-services.json`.
