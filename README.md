# AgoraVideoCall
A one-on-one video calling app built using Flutter, Agora SDK, Firebase Cloud Messaging (FCM), and CallKit. The app allows real-time video calls, call notifications, and maintains call logs using Hive database

# Features

 One-on-one video calls using Agora RTC

 Incoming call notifications with CallKit

Push notifications using Firebase Messaging

Permissions handling (Camera + Microphone)

Call logs saved locally with Hive

Secure project structure with Provider state management

# Tech Stack

Flutter (UI & Logic)

Agora RTC Engine (Video Calls)

Firebase Core & Messaging (Push Notifications)

Flutter CallKit Incoming (Call Notifications)

Hive + Hive Flutter (Local Call Log Storage)

Provider (State Management)

# Project Structure
lib/
 ├── models/
 │    └── call_log.dart       # Hive model for call logs
 ├── screens/
 │    ├── user_selection_screen.dart
 │    ├── home_screen.dart
 │    └── video_call_screen.dart
 ├── services/
 │    ├── call_service.dart
 │    └── notification_service.dart
 ├── state/
 │    └── call_state_notifier.dart
 ├── main.dart




