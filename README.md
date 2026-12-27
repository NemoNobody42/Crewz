# Crewz

An Android app for car clubs: see your crew on a live map, chat, and share photos. Written in Kotlin with
Jetpack Compose and Firebase.

## What it does

- **Live crew map:** members who turn on sharing appear on a Google Map with their own marker color. A
  position is sent only after moving at least 10 meters, to limit updates.
- **Crews and roles:** create or join a crew, with member roles and online status.
- **Chat:** multiple chatrooms per crew, updated in real time.
- **Gallery:** upload photos and share them with your crew.
- **Sign-in:** email and password, with optional biometric login on Android 9 and newer. Saved credentials are encrypted on the
  device.

## How it's built

Compose screens read from ViewModels, which use repository classes to talk to Firebase. Realtime Database
listeners push changes to every member's phone, so the map and chat update without refreshing.

| Path (under `app/src/main/java/cypherdesigns/gamestudio/crewz`) | What's there |
|---|---|
| `ui/screens/` | map, chat, gallery and settings screens |
| `viewmodel/` | screen state |
| `data/repository/` | Firebase reads and writes |

## Run it

You need Android Studio and your own Firebase project.

1. In Firebase, turn on email/password sign-in, Realtime Database and Storage.
2. Replace `app/google-services.json` with the one from your project.
3. Create `secrets.properties` in the project root with `MAPS_API_KEY=your_key`.
4. Run the app on Android 7.0 (API 24) or newer.

## Status

A proof of concept, currently on hold. Location is shared only while the map is open, and planned group routes
aren't built yet.
