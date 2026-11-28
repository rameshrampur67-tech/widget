# Eke Widgets (Android source prototype)

Native Android project implementing three home-screen widgets:
- Exam countdown: set dates for six named exams in the app; widget sorts configured dates earliest first.
- Mountain clock: 12-hour time, AM/PM, faded day and date.
- Daily streak: one check-in per local calendar day, incrementing streak if yesterday was also checked in.

## Build
Open this folder in Android Studio (recent version), allow Gradle sync, then Build > Build APK(s). Android SDK 35 and Gradle 8.6-compatible tooling are required.

## Install widgets
Install APK, open Eke Widgets to set exam dates, then long-press home screen > Widgets > Eke Widgets and place each widget.

## Limitations in this initial implementation
- The streak widget uses a tap-to-update mechanism; native RemoteViews widgets cannot deliver a full bespoke ripple animation reliably. The host launcher may show its standard tap feedback.
- The clock uses an alarm-based refresh and may be delayed by battery optimization/Doze. Android may restrict background refresh frequency.
- Countdown initially displays only exams for which a date was configured.
