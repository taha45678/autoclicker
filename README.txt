ONE-POINT SCHEDULED TAPPER (Android Studio project)

WHAT IT DOES
- Lets you choose a phone-local start time (hour and minute).
- Lets you tap the screen once to save one screen coordinate.
- At the scheduled time, repeatedly taps that coordinate for 10 seconds.
- No intentional interval is added. Android's Accessibility gesture system controls the real maximum rate.

IMPORTANT ANDROID LIMITATIONS
- This is an Android Studio source project, not an installed APK.
- Android requires the user to manually enable the app's Accessibility Service in Settings.
- Android may interrupt gestures, restrict background execution, or limit how quickly gestures can be dispatched. No app can guarantee infinite or instantaneous taps.
- Keep the app's Accessibility Service enabled. Do not use this to automate payments, purchases, ads, CAPTCHA, games, or other actions where automated clicking is prohibited.
- The scheduled time uses the phone's local time. If the selected time has already passed today, it schedules for tomorrow.
- If Android kills/restarts the service, the pending schedule may be lost.

BUILD
1. Install Android Studio from https://developer.android.com/studio
2. Open this extracted folder as a project.
3. Allow Android Studio to sync Gradle and install required Android SDK components.
4. Connect your Android phone with USB debugging enabled, or use Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Install the generated APK on your phone.
6. Open the app > Enable Accessibility Service > select "One-Point Scheduled Tapper" and enable it.
7. Return to the app, choose time, tap Set click point, tap the desired screen location, then schedule.

Target: Android 8.0 (API 26) and newer. Built with Kotlin.
