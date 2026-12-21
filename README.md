# Image upload and result history

A Flutter research prototype that submits an image to an external service and presents the returned result alongside previous submissions.

## How it works

The upload flow sends a multipart image using Dio. Firebase handles accounts, and the result and history screens use Firestore records associated with the user. Classification depends on a separate server.

**Flutter / Dart** · [upload_screen.dart](lib/modules/upload/upload_screen.dart) · [result_screen.dart](lib/modules/result/result_screen.dart) · [history_screen.dart](lib/modules/history/history_screen.dart)

## Run locally

This repository contains the client. Point its network configuration at a compatible test service before using connected features.

Configure your own Firebase project for Authentication and Cloud Firestore. Replace the sample Firebase options and platform configuration with your own.

Use a Flutter release that bundles Dart `>=2.7.0 <3.0.0`, as specified in [pubspec.yaml](pubspec.yaml). Run these commands from the project root with an emulator or device connected.

```sh
flutter pub get
flutter run
```

## Try it

Use a mock endpoint and synthetic images only. Check upload failure, successful response and history retrieval separately. This demo has no established clinical validity and must not guide diagnosis or care.
