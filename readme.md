# Voice Recording Cancel Dust Effect

Particle disintegration effect when cancelling voice and video message recordings, with a smooth dust trail flowing into the trash icon

[Video Motion](motion.mp4)

<img src=preview.jpeg width=70% />
<img src=download.png width=70% />


## Features

- Contour-to-center disintegration of the recording button.
- Dynamic particle cloud transforming into an elongated, tapered trail.
- Smooth acceleration and attraction towards the trash icon.
- Adaptive particle opacity, density, and dispersion.
- Support for voice and round video messages.
- Preserved native trash animation and recording gestures.

## Implementation

Built with Swift, UIKit, Core Graphics, and CADisplayLink.

Fully local rendering with no additional dependencies.

## Build app

This branch uses the existing [Telegram-iOS build system](https://github.com/TelegramMessenger/Telegram-iOS)
```
# clone telegram-ios https://github.com/TelegramMessenger/Telegram-iOS

git checkout 24638bc69b

# apply changes https://github.com/col3name/live-subtitles/blob/main/changes.patch
git apply changes.patch

# follow build instruction at telegram-ios repo
```
