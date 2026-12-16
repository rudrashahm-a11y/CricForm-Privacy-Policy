# Data safety form: answers for CricForm 0.27.20 (62)

App: CricForm: Bat & Bowl Analysis. Package com.pacelab.cricket. Developer: Rudraksh Shah.
Play Console path: Policy and programs > App content > Data safety.

These answers come from the app's actual behaviour in this build and from Google's own SDK disclosure pages. You are solely responsible for the answers you submit, so read each row once against your Console screen. If any SDK is added or changed later, the form must be updated.

## Step 1. Overview questions

| Question | Answer |
|---|---|
| Does your app collect or share any of the required user data types? | Yes |
| Is all of the user data collected by your app encrypted in transit? | Yes. Firebase Authentication, Google Analytics for Firebase and the Google Mobile Ads SDK use TLS. Training data is never sent off the device. |
| Do you provide a way for users to request that their data is deleted? | Yes |
| Account deletion link | `https://rudrashahm-a11y.github.io/CricForm-Privacy-Policy/account-deletion.html` (use the exact URL you tested) |

## Step 2. Data types

Select only the rows below. Leave every other category unselected.

| Play category and type | Collected | Shared | Required or optional | Purposes to tick | Where it comes from |
|---|---|---|---|---|---|
| Personal info: Email address | Yes | No | Optional (sign-in is optional; a guest sends nothing to Firebase) | App functionality, Account management | Firebase Authentication |
| Personal info: User IDs | Yes | No | Optional (only when a person signs in) | App functionality, Account management | Firebase user ID |
| Personal info: Name | Yes | No | Optional (only when a person signs in with Google) | Account management | Google sign-in profile, handled by Firebase |
| Location: Approximate location | Yes | Yes (Google) | Required (collected automatically) | Advertising or marketing, Analytics, Fraud prevention, security and compliance | Google Mobile Ads SDK: IP address, which Google may use to estimate general location. Google Analytics for Firebase (usage statistics): coarse location Google derives from a masked IP address |
| App activity: App interactions | Yes | Yes (Google) | Required | Advertising or marketing, Analytics, Fraud prevention, security and compliance | Google Mobile Ads SDK: launches, taps, video views. Google Analytics for Firebase (usage statistics): the name of each screen opened (a fixed list, for example "Pace Lab: Train - Nets"), first open and sessions |
| App info and performance: Diagnostics | Yes | Yes (Google) | Required | Analytics, Fraud prevention, security and compliance | Google Mobile Ads SDK: launch time, hangs, energy use |
| Device or other IDs | Yes | Yes (Google) | Required (conservative; the Android advertising ID can be reset or deleted by the user in Android settings) | Advertising or marketing, Analytics, Fraud prevention, security and compliance | Google Mobile Ads SDK: advertising ID, app set ID, signed-in device account identifiers. Google Analytics for Firebase (usage statistics): an app instance ID for this installation (the advertising ID and Android ID are switched off for it) |

Notes on the choices:

- Usage statistics (new in 0.27.20): Google Analytics for Firebase counts which screens are opened, so the owner can see the most and least used features. It sends screen names from a fixed list only, never names, emails, account IDs, videos, speeds, measurements, notes, routes or GPS positions; no user ID or user properties are set; ad storage, ad user data and ad personalisation are denied; Google signals is off. It is on by default with a Settings switch (Settings > Usage statistics), and in the EEA, the UK and Switzerland nothing is counted until the person taps Allow. These data types were already ticked for the Mobile Ads SDK, so only the purposes and the source column change. Whether data sent to Google Analytics counts as "shared" depends on your Analytics data sharing settings; the rows stay "shared" because of the Mobile Ads SDK. Source: Google Analytics help, "Prepare for Google Play's data disclosure requirements" (support.google.com/analytics/answer/11582702).
- Firebase Authentication processes account data on your behalf as a service provider, so email, user ID and name are not marked "shared". The Google Mobile Ads SDK sends data to Google for Google's own advertising, analytics and fraud-prevention purposes, so those rows are marked "shared".
- Google's page for the Mobile Ads SDK says the SDK collects IP address, user product interactions, diagnostic information, and device and account identifiers, for advertising, analytics and fraud prevention. That page covers SDK version 25.5.0, which is the version in this build. Source: developers.google.com/admob/android/privacy/play-data-disclosure.
- Name: Firebase receives the name from the Google account only when someone chooses Google sign-in. The app's own "display name" and profile picture are typed or chosen by the person, stay on the device, and are not collected. If you prefer to over-declare rather than risk a mismatch, you may also tick Photos for the Google profile picture URL, but the app does not read or store it.
- Do not tick anything for training content. Precise GPS positions, run routes, workouts, videos, photos, pose data, notes and goals stay on the device and are not transmitted, so they are not "collected" for this form. They are described in the privacy policy instead.
- Health and fitness: leave unticked. Run and workout records stay on the device.

## Step 3. Security practices

| Question | Answer |
|---|---|
| Data encrypted in transit | Yes |
| Users can request data deletion | Yes (link above) |
| Committed to follow the Play Families Policy | No. The app is not designed for children. |
| Independent security review | No |

## What is not claimed

- No claim that the app collects no data. Advertising and sign-in data do leave the device.
- No claim of personalised ads. The app uses non-personalised, restricted advertising (see 03_ADS_AND_ADVERTISING_ID.md).
- Exported backups, PDFs and shared pictures are not encrypted by CricForm and go to the app the person chooses. That is a user-initiated share, described in the privacy policy.

## Keep the policy and the form identical

The privacy policy at `privacy.html` already describes each item above. If you change one, change the other.
