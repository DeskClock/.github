<p align="center">
  <img src="assets/icon-clock.png" width="88" alt="Desk Clock icon">
</p>

<h1 align="center">Desk Clock</h1>

<p align="center">
  A desk and bedside clock that shows what's on your phone: your next meeting, notifications, alarms and activity.
</p>

<p align="center">
  <img src="assets/clock.png" width="760" alt="The clock face: the time in large figures, the next meeting on the left and new notifications on the right">
</p>

Desk Clock turns an Archos Hello 5 into a clock that stays in step with your phone. It dims itself at night and brightens when you come near. Your data goes straight from your phone to the clock, with no account and no cloud service in between.

## The apps

| | App | Runs on | Built with |
|:-:|---|---|---|
| <img src="assets/icon-clock.png" width="40" alt=""> | **[Clock](https://github.com/DeskClock/deskclock-android)** | Archos Hello 5, Android 8.1 | Kotlin, Jetpack Compose |
| <img src="assets/icon-phone.png" width="40" alt=""> | **[iPhone and Apple Watch](https://github.com/DeskClock/deskclock-ios-companion)** | iOS 26 | Swift |
| <img src="assets/icon-phone.png" width="40" alt=""> | **[Android phone](https://github.com/DeskClock/deskclock-android-companion)** | Android 10 and newer | Kotlin, Jetpack Compose |

## What your phone can share

| | iPhone | Android |
|---|:-:|:-:|
| Calendar | ✓ | ✓ |
| Notifications | ✓ | ✓ |
| Steps, distance and workouts | ✓ | ✓ |
| Activity rings | ✓ | – |
| Phone alarms and timers | ✓ | Not yet |
| Find my phone | ✓ | Not yet |

## Private by design

- **Direct link.** The phone and clock talk over Bluetooth or, if you switch it on, an encrypted connection on your own Wi-Fi.
- **Paired by QR code.** Wi-Fi sync only accepts the phone you paired.
- **Notifications aren't stored.** The clock keeps them in memory only.

## For developers

All three apps follow one protocol, described in [`companion-app.md`](https://github.com/DeskClock/deskclock-android/blob/main/docs/companion-app.md). Each repository's README explains how to build and install its app.
