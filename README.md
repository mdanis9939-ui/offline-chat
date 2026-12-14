# BlueChat — Offline Bluetooth Chat

## What it does
A minimal Android app for text chat between two Android phones using Bluetooth Classic RFCOMM. The app itself does not use mobile data or Wi-Fi.

## Build with Android Studio
1. Install Android Studio (with Android SDK Platform 35).
2. Extract this ZIP.
3. In Android Studio choose **Open** and select the `BlueChat` folder.
4. Allow Gradle sync to finish. The first build may need internet to download Android Gradle Plugin/Kotlin plugin; chatting after installation does not need internet.
5. Connect an Android phone with USB debugging enabled, then choose **Run**. Repeat on the second phone, or build APK using **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

## Pair and chat
1. On both phones, turn Bluetooth on.
2. Pair the phones in Android Settings > Bluetooth. Accept the pairing prompt on both phones.
3. Open BlueChat on both phones and allow the Nearby devices permission.
4. On phone A tap **Start Server**.
5. On phone B tap **Refresh**, select phone A from the paired-device list, then tap **Connect**.
6. Send messages. Either phone can send.

## Important notes
- This starter version supports text messages only, one-to-one, over Bluetooth Classic.
- Both phones must have Bluetooth and must be paired in Android settings first.
- Keep both apps open while chatting. It does not provide background notifications.
- This is a starter project, not a production-hardened messenger. It does not encrypt messages at the application layer, provide user accounts, or sync chat history.
- If connection fails, close/reopen the app and try again. Make sure one phone is waiting on **Start Server** before the other taps **Connect**.
