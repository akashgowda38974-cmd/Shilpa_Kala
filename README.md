# Shilpa-Kala

Shilpa-Kala is a Kotlin and Jetpack Compose Android app for Indian artisans who want professional product photos for WhatsApp, Facebook, Instagram, and catalog use.

## Features

- Full-screen CameraX product capture
- Compose Canvas framing overlay with product outline and center guides
- Live framing guidance: `Move closer`, `Center product`, `Hold steady`
- Artisan profile form stored locally with DataStore
- Bitmap/Canvas branding engine
- Watermark-style `Handmade in Karnataka` label
- Artisan name, product name, wood/material type, craft location, price, and heritage label overlays
- Lightweight on-device enhancement simulation:
  - White studio background
  - Wooden texture background
  - Luxury craft catalog style
  - Saturation and lighting polish
- Gallery grid for saved branded images
- Delete and Android Share Intent support for WhatsApp, Facebook, Instagram, and other apps

## Tech Stack

- Kotlin
- Jetpack Compose and Material 3
- CameraX
- Navigation Compose
- DataStore Preferences
- Coroutines
- Bitmap and Canvas APIs
- MVVM-style ViewModel for artisan profile state

## Open in Android Studio

1. Open Android Studio.
2. Choose **Open**.
3. Select the `ShilpaKala` folder.
4. Let Gradle sync.
5. Run on a real Android device for CameraX testing.

Camera preview is best tested on a real device. Emulators may need a virtual camera configured.

## Project Layout

```text
app/src/main/java/com/shilpakala/
├── data/                  DataStore profile storage
├── navigation/            Navigation Compose routes
├── ui/components/         Camera overlay
├── ui/screens/            Splash, Home, Camera, Branding Editor, Gallery
├── ui/theme/              Earth-tone Compose theme
├── utils/                 Branding, storage, sharing helpers
└── viewmodel/             MVVM state holder
```

## Storage

Generated images are saved to the app external pictures directory under:

```text
Android/data/com.shilpakala/files/Pictures/ShilpaKala/
```

This keeps the app compatible with modern Android scoped storage rules while still producing shareable image files through `FileProvider`.

## Future GenAI Upgrades

The current app simulates AI-assisted enhancement locally. Later versions can add:

- ML Kit product segmentation
- Gemini API title and description suggestions
- On-device background removal
- Catalog templates by craft category
- Kannada/Hindi/English localization
