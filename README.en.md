# Harf: an Arabic-first Android launcher with liquid glass

**Harf** (حرف, "letter") is an Android home screen designed for Arabic from the start: right-to-left layout, clear Arabic type, and liquid glass that bends what is behind it at the edges. It was built first to replace the Samsung One UI home screen.

[العربية](README.md)

> **Status:** in development. Builds are tested on an Android 15 emulator, and the first target phone is a Samsung Galaxy S21 5G running One UI 7. The code has not been uploaded yet; it will be added here with screenshots.

## Which phones does Harf run on?

Android 15 or newer. Harf is designed first for the Galaxy S21 5G. On other phones some parts may behave differently, mainly anything related to the notification panel.

## Does Harf need root?

No. The home screen works like any other launcher. Parts that go beyond what Android allows a launcher to do, such as appearing in place of Samsung's panel, need [Shizuku](https://github.com/RikkaApps/Shizuku), which does not require root.

## How does the liquid glass work?

The glass is an AGSL shader that runs on the GPU. A lens along the edge of each card pulls the content behind it inward, the centre stays clear, and a thin line of light runs along the rim.

A clearer version is being prepared for a later release: glass that lights up and stretches under your finger, and tones down only what is bright behind text so it stays readable.

The lens equation in that version is adapted from [Backdrop](https://github.com/Kyant0/AndroidLiquidGlass) by Kyant, licensed under Apache 2.0.

## What is it built with?

Kotlin and Jetpack Compose. Text is set in IBM Plex Sans Arabic and the clock in Rakkas, both under the SIL Open Font License.

## Can I use the code?

Yes. Harf is open source under the [GPL-3.0](LICENSE): use it, change it and share it. If you publish a modified version, publish its source under the same license. Parts taken from other projects keep their own licenses, listed in [THIRD_PARTY.md](THIRD_PARTY.md).

## Found a bug or have an idea?

Open an [issue](https://github.com/Basio96547/harf-launcher/issues) with your phone model, Android version and what happened. A short screen recording helps a lot.

---

Harf is an independent project and is not affiliated with Samsung or Apple.
