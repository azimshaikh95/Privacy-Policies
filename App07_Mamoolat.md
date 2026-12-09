# Privacy Policy for Mamoolat: Wird & Muhasabah

**Effective Date:** December 9, 2026  
**Last Updated:** December 9, 2026  
**App Name:** Mamoolat: Wird & Muhasabah (معمولات)  
**Package / Bundle ID:** `com.azim.mamoolat`  
**Website version:** [mamoolat.vercel.app](https://mamoolat.vercel.app/)  
**Developer:** Zaytun Web Solutions  
**Contact Email:** [azim.zaytunweb@gmail.com](mailto:azim.zaytunweb@gmail.com)

---

## 1. Overview

Mamoolat ("we," "our," or "the App") helps a seeker (*salik*) keep a daily record of their prescribed devotions (*mamoolat*: wird, tasbih, prayers, Quran tilawat, muraqabah), review the month (*muhasabah*) and send a monthly report (*karguzari*) to their Shaykh or Khanqah. This policy covers the Android app and the website version. We respect your privacy and collect only what is needed for these features.

> We do **not** sell personal data, display advertisements, or use analytics, advertising or behavioral-tracking SDKs.

---

## 2. Information We Collect

### A. Usage Without an Account (Guest Access)
You can use every daily-tracking feature without signing in. Your records are then stored **only on your device**, and none of them are sent to us.

### B. Account Information (Optional Google Sign-In)
If you choose to sign in with Google (to back up your records, use them on another device, or let your Khanqah see your progress), Firebase Authentication processes:
* Email address
* Display name and profile photo (from your Google account)
* Authentication User ID (UID) and sign-in provider metadata

### C. Profile Details You Choose to Enter
All optional, and synced only when you are signed in:
* Your name, title and city / place
* Your phone / WhatsApp number and country
* Your silsila (tariqah), Shaykh, Khanqah, and the Khanqah's WhatsApp number or email

### D. Your Daily Records and Monthly Notes
When you are signed in, the following are stored in Google Cloud Firestore so they sync across your devices and can be reviewed by the Mamoolat administrators (see section 3):
* Daily records of your mamoolat (prayers, counts, timings, muraqabah minutes, Quran progress)
* Your mamoolat list, targets and Quran khatm position
* Monthly reflections, questions for your Shaykh, personal-meeting requests, and the administrators' replies
* The date and time you last opened the App

### E. Locally Stored Data (On-Device)
The App stores your records, settings (language, theme, Hijri date adjustment, reminder times) and an offline copy of the App on your device so it works without an internet connection. You can clear it at any time by clearing the App's storage or uninstalling it.

---

## 3. Who Can See Your Data

Synced data (sections 2B–2D) is visible only to:
* **you**, and
* the **Mamoolat administrators**: the Shaykh and Khanqah team who run the Mamoolat dashboard, and the people they appoint as administrators. They use it to guide you and to reply to your questions.

It is not shown to other users and is not shared with anyone else. If you do not sign in, nobody but you can see your records.

---

## 4. Reports, Backups & Sharing

* The **Karguzari PDF, backup file and spreadsheet (CSV) export** are created on your device.
* When you send a report or use **Share the App** (for example via WhatsApp or email), the App only opens your device's share sheet. The app you choose then handles the message under its own privacy policy.
* Some buttons (for example the Al-Hizbul Aazam readings or the Google Play page) open other websites or apps, which have their own privacy policies.

---

## 5. Third-Party Services

* **Google Firebase Authentication & Cloud Firestore:** optional sign-in and cloud storage / sync. These are governed by the [Google Privacy Policy](https://policies.google.com/privacy) and Firebase's privacy and security documentation.
* **Firebase App Check:** protects our database from abuse by checking that requests come from the genuine App.
  * In the Android app it uses **Google Play Integrity**, which asks Google Play to confirm that the App and device are genuine.
  * On the website it uses **Google reCAPTCHA Enterprise**, which collects hardware and software information (such as device and browser data) and sends it to Google for security analysis. reCAPTCHA is subject to the [Google Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms).
* **Google Sign-In / Android Credential Manager:** shows the Google accounts on your device so you can sign in.
* **Google Play In-App Updates:** checks Google Play for a newer version of the App.
* **Vercel:** hosts the website version. Like any web host, it receives standard request data (such as IP address and browser type) when the website is loaded.

All fonts are included in the App, so no font requests are sent to third parties.

---

## 6. Device Permissions (Android)

* **Internet (`INTERNET`):** to sync your records, sign in and check for updates.
* **Notifications (`POST_NOTIFICATIONS`):** for your daily mamoolat reminders and the muraqabah timer. You are asked before any notification is shown, and you can turn this off at any time in your phone's settings.
* **Exact alarms (`SCHEDULE_EXACT_ALARM`):** so reminders and the end-of-muraqabah sound arrive on time.
* **Run after restart (`RECEIVE_BOOT_COMPLETED`):** to set your reminders again after the phone restarts.
* **Wake lock (`WAKE_LOCK`):** to deliver a reminder on time while the phone is asleep.
* **Vibration (`VIBRATE`):** for a light vibration when you count tasbih or turn the muraqabah time wheels, and for notifications.
* **Credentials / biometric (`USE_CREDENTIALS`, `USE_BIOMETRIC`, `USE_FINGERPRINT`):** used only by Google's account picker when you sign in (for example to confirm with a fingerprint or passkey). The App itself never reads your fingerprint.

Reminders are scheduled on your device; reminder times are not sent to us.

The App does **not** access your location, camera, microphone, contacts, photos, SMS or call logs.

---

## 7. Data Security & Retention

* All communication between the App and Firebase is encrypted in transit (HTTPS/TLS), and data is stored encrypted at rest by Google Cloud.
* Database rules allow each signed-in user to read and write only their own records; only Mamoolat administrators can read other users' records.
* Synced data is kept while your account is active and is deleted when you delete your account or ask us to delete it (see below).

---

## 8. Your Rights & Account / Data Deletion

You can:
* Use the App without an account at any time.
* Edit or remove your profile details: **Nisbat → Shaykh & Nisbat**.
* Sign out at any time: **Nisbat → Account & Backup → Sign Out**.
* Delete the records on your device: **Nisbat → Account & Backup → Danger Zone → Reset All Daily Logs**, or uninstall the App.
* **Delete your account inside the App:** **Nisbat → Account & Backup → Danger Zone → Delete My Account**. After you confirm with Google, your sign-in account and all synced data (profile, mamoolat list, daily records, monthly notes, questions and replies) are deleted straight away from the cloud and from your device.
* Or request deletion by emailing [azim.zaytunweb@gmail.com](mailto:azim.zaytunweb@gmail.com) from the Google account you signed in with. Email requests are completed within **30 days**.

Nothing is kept after deletion. The only exception is a report you have already sent through WhatsApp or email, which stays with the person you sent it to.

---

## 9. Children's Privacy

Mamoolat is a general-audience religious application. We do not knowingly collect personal information from children under the age of 13 (or the applicable age of digital consent in your country). If you believe a child has created an account, please contact us so we can delete it.

---

## 10. Changes to This Privacy Policy

We may update this Privacy Policy to reflect App updates or legal requirements. Revisions will be posted here with an updated "Effective Date." A link to this policy is in the App under **Nisbat → Settings → Privacy Policy**.

---

## 11. Contact Us

For any questions about this Privacy Policy or the App, please contact:

* **Developer:** Zaytun Web Solutions
* **Email:** [azim.zaytunweb@gmail.com](mailto:azim.zaytunweb@gmail.com)
