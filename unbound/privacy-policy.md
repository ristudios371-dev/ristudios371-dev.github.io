---
title: UNBOUND Privacy Policy
permalink: /unbound/privacy-policy/
---

# UNBOUND — Privacy Policy

**Last updated: 29 November 2026**

UNBOUND (package name: `com.ristudios.unbound`) is a mobile game developed and published by RiStudios ("we", "us", or "our").

This Privacy Policy explains how UNBOUND handles information, including information processed by third-party services integrated into the game.

**Developer:** RiStudios  
**Contact:** ristudios371@gmail.com

## 1. Information We Collect

UNBOUND does not directly collect personal information through its own servers. The game does not require users to create an account or sign in.

**Locally stored game data**

UNBOUND stores gameplay progress locally on the user's device, including:

- Coins, experience, and level.
- Unlocked monsters.
- Unlocked arenas.
- A record of recent in-game purchases made with coins (no real money is involved).
- Game settings and preferences.
- Privacy choices saved by Google's consent service (see Section 3).

This information is stored using the game's local storage system. It is not transmitted to RiStudios or stored on our servers.

UNBOUND does not use cloud synchronization, and Android app backup is turned off for the game. On Android 12 and later, some devices may still copy the game's local files directly to a new device during device setup. Uninstalling the game removes the locally stored data from that device. Because the gameplay save is encrypted with a key tied to the device, progress is not expected to be usable on a different device and cannot be restored after uninstalling the game.

**Device identifier used to protect the save file**

UNBOUND reads the identifier provided by the device's operating system (on Android, the Android ID, which is specific to the game's signing key, the user, and the device) to derive the key that protects the local save file. The game's own code uses this identifier only on the device, does not write it to the save file, and does not transmit it to RiStudios or to third parties.

The Google services described in Sections 2 and 3 can also read this identifier, including to recognize test devices. Any processing they carry out is described in those sections and in Google's policies.

**Third-party data collection**

Although RiStudios does not directly collect personal information through its own servers, third-party services integrated into UNBOUND may automatically collect and process certain information, as explained below.

## 2. Advertising — Google AdMob

UNBOUND uses Google AdMob, through the Google Mobile Ads SDK (GMA Next-Gen), to display advertisements.

The game may display:

- Interstitial advertisements between gameplay sessions.
- Optional rewarded video advertisements, such as watching an advertisement to receive additional coins.

Google AdMob may automatically collect and share information for advertising, analytics, and fraud prevention purposes, such as:

- IP address, which may be used to estimate the general (approximate) location of the device.
- Advertising ID and, where applicable, other identifiers related to accounts signed in on the device.
- App set ID. Google Play policy does not allow this identifier to be used for ads personalization or ads measurement.
- Device information and technical characteristics.
- App interaction and advertising interaction information, such as app launches, taps, and video views.
- Diagnostic information about app and SDK performance, such as crash logs, app launch time, hang rate, and energy usage.

The information processed may vary depending on the device, operating system, advertising configuration, user choices, and applicable regional requirements.

Google may use this information to provide advertisements, measure advertising performance, prevent fraud, and improve its advertising services.

Third parties, including Google, may place and read cookies on users' devices, or use web beacons, IP addresses, or other identifiers, as a result of ads shown in the game.

Depending on the user's choices, Google and its advertising partners may receive this information. Where a consent form is shown, it identifies those partners.

Depending on the user's consent, settings, and location, advertisements may be personalized, non-personalized, or otherwise limited.

For more information about Google's data practices:

- [Google Privacy Policy](https://policies.google.com/privacy)
- [How Google uses information from sites or apps that use its services](https://policies.google.com/technologies/partner-sites)

Users can also manage available advertising privacy settings through their Android device settings.

## 3. Consent and Privacy Choices — Google UMP

UNBOUND uses Google's User Messaging Platform (UMP), which is included with the Google Mobile Ads SDK, to manage advertising consent and privacy choices.

At startup, before any consent form is shown, the game contacts Google to request updated consent information and checks whether a privacy message or consent form is required.

Where applicable, a consent form may be presented before advertisements are requested.

Users can make their available privacy choices through the consent interface. Where UMP requires it, users can review, change, or withdraw their choices at any time in Options → Privacy Settings. Advertising behavior may change depending on those choices and applicable legal requirements.

The game only initializes and requests advertisements after the consent process has been handled according to the UMP SDK's requirements. If UMP does not report that consent was obtained or is not required, the game does not request advertisements. A status saved from an earlier session may be used if updated information cannot be retrieved.

Google UMP processes consent-related information to manage and remember user privacy choices. Its requests to Google include information such as the app identifier, package name and version, device model, operating system version, language, screen characteristics, and previously saved consent information. Consent choices are also saved on the device.

For more information:

[Google UMP SDK Documentation](https://developers.google.com/admob/android/privacy)

## 4. Permissions

The Android release of UNBOUND includes the following permissions. The game itself declares `INTERNET` and `ACCESS_NETWORK_STATE`; the others are added by the advertising components and supporting libraries.

- `INTERNET`: Allows the game to connect to the internet to load advertisements.
- `ACCESS_NETWORK_STATE`: Allows the game to check network connectivity.
- `AD_ID` (`com.google.android.gms.permission.AD_ID`, added by the Google Mobile Ads SDK, and `android.permission.AD_ID`, added by the AdMob plugin): Allows the advertising SDK to read the advertising ID. Users can reset or delete this ID in their Android settings.
- `READ_BASIC_PHONE_STATE`: Added by the Google Mobile Ads SDK. Allows it to read basic phone state, such as the mobile network type.
- `WAKE_LOCK` and `FOREGROUND_SERVICE`: Added by the AndroidX WorkManager library used by the Google Mobile Ads SDK, which runs background tasks.
- `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`: An internal permission added by the AndroidX Core library. It is restricted to the game itself and gives no access to user data.

UNBOUND does not request permission to access the user's contacts, camera, microphone, location, photos, or personal files.

## 5. Children's Privacy

UNBOUND is not directed to children under the age of 13.

We do not knowingly collect personal information directly from children under 13 through services operated by RiStudios.

However, Google AdMob and related Google services may process device and advertising information as described in this Privacy Policy.

If you believe that a child under 13 has provided personal information directly to RiStudios, please contact us at:

ristudios371@gmail.com

We will review the request and take appropriate action where required by applicable law.

## 6. Data Sharing and Third-Party Services

RiStudios does not sell users' personal information for money. Google's processing of information for personalized advertising may be considered "selling" or "sharing" under some privacy laws; where applicable, users can make their choices as described in Section 3.

UNBOUND integrates Google advertising and consent services:

- Google Mobile Ads SDK (AdMob), for displaying and measuring advertisements.
- Google User Messaging Platform (UMP), for managing consent and privacy choices.

These services may process information and communicate with Google's servers as necessary to provide their functionality.

Google handles information processed through these services according to its own privacy policies and applicable terms.

RiStudios does not operate its own advertising servers, user accounts, or cloud-based gameplay data storage.

## 7. Data Retention, Security and Deletion

Gameplay progress is stored locally on the user's device and is not transmitted to RiStudios.

The game does not use cloud synchronization, and Android app backup is turned off, subject to the device-to-device copying described in Section 1.

Locally stored gameplay data is removed when the application is uninstalled or its app data is cleared through Android settings.

The gameplay save file, and the previous copy of it kept on the device for recovery, are encrypted and include an integrity signature to help detect unauthorized modification. The file that stores audio and gameplay settings is not encrypted.

RiStudios does not hold advertising data on its own servers. The Google Mobile Ads SDK encrypts the information it collects in transit, and UMP sends its consent requests over HTTPS. Information processed by Google through AdMob and UMP is subject to Google's applicable data retention, security, and deletion practices.

For additional information about Google's privacy practices, please consult:

[Google Privacy Policy](https://policies.google.com/privacy)

## 8. User Rights and Privacy Requests

Users may have rights to access, correct, delete, or restrict the processing of their personal information depending on applicable privacy laws.

Gameplay progress is stored locally and is not held by RiStudios on its servers.

Requests concerning information processed by Google through its advertising services should be directed to Google through its available privacy controls and request mechanisms.

For privacy questions or requests concerning information handled directly by RiStudios, contact:

ristudios371@gmail.com

## 9. Changes to This Privacy Policy

We may update this Privacy Policy from time to time to reflect changes in UNBOUND, its integrated services, or applicable legal requirements.

Any changes will be published on this page, and the "Last updated" date will be revised accordingly.

## 10. Contact Information

If you have questions about this Privacy Policy or UNBOUND's privacy practices, you can contact the developer:

**Developer:** RiStudios  
**Email:** ristudios371@gmail.com
