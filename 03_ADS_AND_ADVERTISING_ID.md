# Ads declaration and Advertising ID: answers

App: CricForm: Bat & Bowl Analysis. Package com.pacelab.cricket. Build 0.27.20 (62). Google Analytics for Firebase (usage statistics) is separate from ads: it does not collect the advertising ID, and ad signals are denied for it.

## Play Console: App content > Ads

| Question | Answer |
|---|---|
| Does your app contain ads? | Yes |

## Play Console: App content > Advertising ID

| Question | Answer |
|---|---|
| Does your app use the advertising ID? | Yes. The Google Mobile Ads SDK declares com.google.android.gms.permission.AD_ID. |
| Purposes | Advertising or marketing, Analytics, Fraud prevention, security and compliance |

Do not remove the AD_ID permission unless you also remove the ad SDK. Answering "No" while the permission is in the build causes a Play Console error.

## How ads work in this build

- Network: Google AdMob through Google Mobile Ads SDK 25.5.0.
- Formats: App Open (when opening or returning to the app) and Interstitial (at natural breaks after a completed action). No banner.
- No personalised ads. Under-age-of-consent treatment (TFUA true) is applied in both the Mobile Ads SDK and the Google consent tool (UMP) for all users, with maximum ad-content rating G. This is a conservative restriction. It is not an age check and it does not make the app a Families app.
- Ads are not requested unless the consent tool says ads may be requested. Settings > Ad privacy choices is the place to review choices where Google requires it.
- The app is built so that ads are not shown while recording, analysing or reading results. This was checked in the code and tests, not on a phone, so confirm it during your closed test.
- Production AdMob IDs are in the release build (no Google test IDs, ads enabled). I did not print the IDs here.

## AdMob console steps still to do

1. Link the app to its Play listing in AdMob (Apps > the app > App settings) once the listing exists.
2. Publish `app-ads.txt` (file included in this folder). The file must be served from the root of the developer website domain that is entered in your Play listing, for example `https://example.com/app-ads.txt`. A project page on GitHub Pages (`username.github.io/repository/`) is not the domain root. Either use a user site (a repository named `<your-github-username>.github.io`, which serves from the root) and put that address as the developer website, or host the file on a domain you own.
3. Complete AdMob's app readiness review and any payment, identity and tax steps AdMob asks for.
4. In AdMob > Privacy and messaging, review the regional messages and publish them if required. Because the app tags every user as under the age of consent, the consent form may not show.
5. Test with Google's test devices only. Do not tap your own live ads.

## Audience consistency

The Play target audience for the app is 13 and over. Keep that, the policy text, the Data safety form and the ad restrictions saying the same thing.
