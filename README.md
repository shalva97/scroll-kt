# Scroll-KT

A small macOS menu bar app, written in Kotlin/Native, that makes mouse wheel scrolling feel like Windows and Linux.

## Install

Requires an Apple Silicon Mac. The app is not notarized, but files downloaded with `curl` aren't quarantined, so installing from the terminal avoids the Gatekeeper warning:

```bash
curl -fsSL https://github.com/shalva97/scroll-kt/releases/latest/download/ScrollKT.app.zip -o /tmp/ScrollKT.app.zip \
  && unzip -oq /tmp/ScrollKT.app.zip -d /Applications \
  && xattr -cr /Applications/ScrollKT.app \
  && rm /tmp/ScrollKT.app.zip \
  && open /Applications/ScrollKT.app
```

## Usage

1. Launch **ScrollKT**. A bold **W** appears in the menu bar.
2. On first launch, click it and choose **Grant Accessibility permission**, then enable ScrollKT under **System Settings > Privacy & Security > Accessibility**. The app starts working as soon as you do, with no restart needed.
3. Optionally enable **Start at Login** from the same menu.

## Build

Requires JDK 11+.

```bash
./gradlew packageApp
```

The app bundle is created at `build/dist/ScrollKT.app`.

## Customization

Adjust scroll speed with `MULTIPLIER_Y` and `MULTIPLIER_X` in `EventTap.kt`:

```kotlin
private const val MULTIPLIER_Y = 4L
private const val MULTIPLIER_X = 4L
```
