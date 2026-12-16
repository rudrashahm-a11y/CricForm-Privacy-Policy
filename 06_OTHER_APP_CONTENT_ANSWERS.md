# Other App content answers (Play Console)

App: CricForm: Bat & Bowl Analysis. Package com.pacelab.cricket. Build 0.27.20 (62).
Play Console path: Policy and programs > App content. Work through the list top to bottom.

| Section | Answer |
|---|---|
| Privacy policy | `https://rudrashahm-a11y.github.io/CricForm-Privacy-Policy/privacy.html` (use the exact URL you tested signed out on a phone) |
| Ads | Yes, the app contains ads (see 03_ADS_AND_ADVERTISING_ID.md) |
| App access | All functionality is available without special access: sign-in is optional and a guest can use every feature (the welcome screen has "Continue as guest"). Signing in is only needed to keep data in an account. If Console offers "All or some functionality is restricted", choose "All functionality is available without special access"; the reviewer steps below are then optional. |
| Content rating | Complete the questionnaire using 04_CONTENT_RATING_ANSWERS.md |
| Target audience and content | Age groups: 13-15, 16-17, 18 and over. Not designed for children. Does not appeal primarily to children. Not part of the Families program. |
| Data safety | Use 01_DATA_SAFETY_ANSWERS.md |
| Government apps | No |
| Financial features | None of them (no loans, banking, payments, crypto or trading) |
| Health apps | The app has activity and fitness features (workout log, run tracker). Answer the Health apps form honestly: fitness and activity tracking, not a medical device, no diagnosis, no clinical claims, no health data sent off the device. |
| News apps | Not a news app |
| COVID-19 contact tracing and status apps | Not applicable |
| Advertising ID | Yes (see 03_ADS_AND_ADVERTISING_ID.md) |
| Account deletion | URL: `https://rudrashahm-a11y.github.io/CricForm-Privacy-Policy/account-deletion.html`. In-app path: Settings > Delete account. |
| Trader information | See 05_TRADER_AND_DEVELOPER_DETAILS.md |
| Photo and video permissions | Not applicable: the app uses the Android system picker and requests no media permissions. |
| Foreground service permissions | Not applicable: the app declares no foreground service of its own (see 02_LOCATION_AND_PERMISSIONS.md). |

## Store listing choices

- App category: Sports (proposed in docs/PLAY_STORE_LISTING.md). Tags: choose only ones that apply.
- Developer website: the site that serves `app-ads.txt`.
- Contact email: rudrakshshah33@gmail.com. Use the same address everywhere.
- Listing text, short description and screenshots: docs/PLAY_STORE_LISTING.md in the app's repository holds the reviewed draft. It does not claim radar verification, accuracy percentages, release speed or an AI coach, and your listing should not either.

## App access: instructions for the reviewer

Fill this in inside Play Console's secure "App access" box. Do not store the credentials in this repository.

1. Create a dedicated email account for Google's reviewers, with its own password. Create a CricForm account with it and complete email verification before you submit.
2. Paste the email and password into the Console credentials fields.
3. Paste these instructions: "Open the app and sign in with the email and password above. After sign-in, choose Pace Lab or Bat Lab on the first screen. Pace Lab: Analyze (choose a short video, set two markers, enter the distance), Train (log a workout, Run tracker), Progress. Bat Lab: Analyze, Train, Progress. Location is requested only when you tap Start run. The app may show a Google Play update check on first launch."
4. Tell the reviewer in the same box that the app needs an internet connection for sign-in and the Google Play update check.

## Reminders before you press publish

- Closed test first (and the 12-tester, 14-day rule if your account is subject to it). Then production at a small percentage and watch Android vitals.
- Upload `CricForm-0.27.20-release.aab` only (not the BADGE-OVERLAP-SUPERSEDED files). The APK is for testing on a phone.
- After the first Play-signed install, copy Play's app-signing certificate fingerprints into Firebase (Project settings > your Android app) so Google sign-in works for Play installs.
