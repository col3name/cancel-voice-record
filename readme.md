# Recording Cancel Dust Effect — Telegram iOS

An Android-inspired particle disintegration animation for cancelling voice and video message recordings in Telegram iOS.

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

Built with Swift, UIKit, Core Graphics, and CADisplayLink. Animation geometry and timing are based on frame-by-frame analysis of the Android reference.

Fully local rendering with no additional dependencies.
