# VisionAID

VisionAID is a Flutter application that helps users convert document images into readable and listenable content.

The app lets users:

- Capture a document image from camera or gallery.
- Send the image to a backend OCR endpoint for text extraction.
- Generate audio narration from the extracted text.
- Play back the generated audio.
- Save text and audio outputs locally and revisit them later.

## Tech Stack

- Flutter (Dart)
- HTTP client for backend communication
- Image Picker for camera/gallery input
- Path Provider for local file storage
- Flutter TTS for text-to-speech audio generation
- Just Audio for audio playback

## Project Structure

Core app files:

- `lib/main.dart`: App entry point and root theme setup.
- `lib/screens/home_screen.dart`: Home UI and navigation.
- `lib/screens/capture_screen.dart`: Image source selection and capture.
- `lib/screens/document_overlay_screen.dart`: OCR result view, audio generation, and playback controls.
- `lib/screens/saved_files_screen.dart`: List and open previously saved text/audio files.

Platform folders:

- `android/`, `ios/`, `linux/`, `macos/`, `web/`, `windows/`

## How It Works

1. User captures or selects an image in Capture screen.
2. App sends the image to backend OCR endpoint (`POST /extract/`).
3. Extracted text is displayed in the overlay screen.
4. App generates an audio file from the extracted text using TTS.
5. Text and audio file paths are saved locally and shown in Saved Files.

## Prerequisites

Install before running:

- Flutter SDK (latest stable recommended)
- Dart SDK (comes with Flutter)
- Android Studio / Xcode / Visual Studio (depending on target platform)

## Setup and Run

1. Clone the repository.
2. Open the project in VS Code or Android Studio.
3. Install dependencies:

```bash
flutter pub get
```

4. Configure backend host:
   - Update the backend host value in `lib/screens/capture_screen.dart`.
   - Ensure your backend service is running and reachable from the device/emulator.

5. Run the app:

```bash
flutter run
```

Optional checks:

```bash
flutter analyze
flutter test
```

## Notes for Deployment

- Do not commit private API keys, internal URLs, or credentials.
- Keep backend/network configuration environment-specific.
- Verify runtime permissions for camera and storage on target platforms.

## Current Scope

This repository contains the Flutter client application. OCR processing is handled by an external backend service that must expose a compatible extraction endpoint.
