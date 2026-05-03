# Privacy Policy — Worklog

_Last updated: 2026-05-03_

This Privacy Policy describes how the **Worklog** mobile application ("the
app") handles your information. The app is published by
**Shashi Kant** ("we", "our", "us").

> **Plain-English summary**: Worklog is a local-first app. Everything you
> enter and the location used to verify your geofenced clock-in stays on
> your device. We do not collect, store, transmit, or share any personal
> data on a server. There is no account system, no analytics, and no
> advertising.

---

## 1. Information we process

| Category | What | Where it lives | When |
|---|---|---|---|
| Precise location | Latitude / longitude from your device's GPS | Only in memory, briefly, during a clock-in / clock-out check or when you save a work location | Only when you tap CLOCK IN, CLOCK OUT, or "Use current location" in onboarding/settings |
| Saved work locations | Office (and optional client-site) latitude / longitude you explicitly save | On-device storage (`SharedPreferences`), HMAC-signed | Until you clear them or uninstall the app |
| Work sessions | Clock-in and clock-out timestamps | On-device storage (`SharedPreferences`), HMAC-signed | Until you uninstall the app |
| Tasks | Task text, status (pending/working/complete), accumulated duration, timestamps | On-device storage (`SharedPreferences`), HMAC-signed | Until you delete them or uninstall |
| Notes | Free-form text and creation timestamps | On-device storage (`SharedPreferences`) | Until you delete them or uninstall |
| Settings | Shift / lunch hours, onboarding-completed flag | On-device storage (`SharedPreferences`) | Until you change them or uninstall |

We do **not** collect:

- Account, email, name, or contact information (there is no sign-in).
- Device identifiers (advertising ID, IMEI, MAC, etc.).
- Browsing history or activity outside this app.
- Microphone or camera input.
- Contacts, photos, or files.

## 2. How information is used

Information is used solely to provide the app's core features on your
device:

- **Location** is read at the moment of a clock-in / clock-out tap to
  verify you are within 100 metres of your saved work location, and when
  you explicitly save a new work location. The reading is used for that
  one check and is not retained.
- **Work locations**, **sessions**, **tasks**, and **notes** power the
  in-app views (Attendance, Tasks, Notes tabs) on your device.

## 3. How information is stored and protected

- All data lives in your device's app-private storage. Other apps cannot
  read it.
- Sensitive records (sessions, locations, shift, lunch, tasks) are
  signed with an HMAC-SHA256 key generated on first launch. The key is
  stored in your device's secure key store (Android Keystore or iOS
  Keychain). Tampered records are rejected on read.
- Nothing is transmitted to a server. The app makes no outbound network
  calls.

## 4. How information is shared

We do **not** share your information with any third party. The app has
no analytics, no advertising SDKs, and no crash reporting.

## 5. Permissions

| Platform | Permission | Why |
|---|---|---|
| Android | `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` | Verify you are at your saved work location when you tap clock-in or clock-out |
| iOS | `NSLocationWhenInUseUsageDescription` | Same as above |

You can revoke location permission at any time via your device's
Settings. The app will refuse to clock in / clock out without it.

## 6. Data retention

Data is retained on your device until you delete it within the app or
uninstall the app. Uninstalling clears all of the app's local storage
and the secure-storage key.

## 7. Children's privacy

Worklog is not directed at children under 13. We do not knowingly
collect data from children. Because the app collects no personal data
at all, this is a non-issue in practice.

## 8. Your choices

- **Delete a record**: use the in-app delete buttons (tasks, notes).
- **Clear locations**: Settings → Office Location / Client Site → CLEAR.
- **Re-grant or revoke location**: Device Settings → Apps → Worklog → Permissions.
- **Wipe everything**: uninstall the app.

## 9. Changes to this policy

If we materially change how the app handles data, we will update this
document and bump the date at the top. The current version is always
available at the URL where you found this document.

## 10. Contact

Questions or concerns? Email **dizayn3r@gmail.com** or open an issue
on the project's source repository.
