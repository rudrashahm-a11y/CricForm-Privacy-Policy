# Location permission and other permissions: declaration answers

App: CricForm: Bat & Bowl Analysis. Package com.pacelab.cricket. Build 0.27.20 (62). The permission list is unchanged from 0.27.19 (13 entries); the Google Analytics library adds none (its install-referrer permission is removed and its WAKE_LOCK is not requested).

## Location

| Item | Answer |
|---|---|
| Permissions in the app | ACCESS_FINE_LOCATION and ACCESS_COARSE_LOCATION only. There is no ACCESS_BACKGROUND_LOCATION. |
| When location is read | Only after the person taps **Start run** in Pace Lab, while the run screen is open and the screen is kept on. Location stops when the run ends, is paused, or the app is left. |
| Why | Core feature: the run tracker measures distance, pace and kilometre splits, and optionally draws the route as a line. |
| Where positions go | Nowhere. Positions are processed on the device. They are not sent to the developer, Firebase, AdMob or any map service. No map is loaded. |
| What is saved | Totals, kilometre splits, exact moving time and, if the "Save route with the run" setting is on, a simplified route line stored only on the device. |
| User control | Android permission prompt at first use; "Save route with the run" and "Auto-pause" switches on the Run screen; deleting a run removes its route. |

Play Console: because the app uses foreground location only and no background location, Play does not require the "Location permissions" declaration form that applies to background access. If Console shows a location question anyway, use these answers:

- Does the app access location in the background? No.
- Is location a core feature? Yes: run tracking (distance, pace, splits).
- Is location data shared off the device? No.

Text you can paste if a reviewer asks for the purpose:

> CricForm uses precise location only in the foreground, only after the user taps Start run, to calculate the distance, pace and splits of a run and to draw an optional route line. Location is not accessed in the background, is not transmitted anywhere, and is stored only as totals and an optional simplified route on the user's own device.

In-app disclosure that exists today: the Run screen's "What is kept" card (location asked only when you tap Start; what is saved; nothing sent anywhere) and the policy section "Location and permissions".

## Other permissions in the release build (13 entries)

| Permission | Why it is there |
|---|---|
| INTERNET, ACCESS_NETWORK_STATE | Firebase sign-in, Google ads, and the Google Play update check. |
| ACCESS_FINE_LOCATION, ACCESS_COARSE_LOCATION | Run tracker (above). |
| CAMERA | Recording or capturing bowling and batting video or stance photos inside the app. |
| POST_NOTIFICATIONS | Optional reminders, asked for only when the person turns them on. |
| com.google.android.gms.permission.AD_ID, ACCESS_ADSERVICES_AD_ID, ACCESS_ADSERVICES_ATTRIBUTION, ACCESS_ADSERVICES_TOPICS | Added by the Google Mobile Ads SDK. See 03_ADS_AND_ADVERTISING_ID.md. |
| READ_GSERVICES | Added by Google Play services libraries. |
| FOREGROUND_SERVICE | Added by a library. The app's own manifest declares no foreground service and no foregroundServiceType. If Play Console ever asks for a foreground-service declaration, tell me which type it names and I will check the merged manifest. |
| com.pacelab.cricket.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION | Added by AndroidX to protect internal receivers. |

Not requested: background location, READ_MEDIA_IMAGES, READ_MEDIA_VIDEO, READ_EXTERNAL_STORAGE, MANAGE_EXTERNAL_STORAGE, contacts, microphone as a separate permission, SMS or call log. Videos and photos are chosen with the Android system picker, so no photo and video permission declaration is needed.
