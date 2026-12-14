# FamilyHome

**Turn a first-generation Meta Portal into a sketchbook, a piano, a guitar and a photo booth for kids.**

FamilyHome is an Android home screen for a shared family touchscreen. Each child can pick up a drawing where they left off, play a few chords or make a four-picture photo strip. These activities run on the device.

[See all screenshots](screenshots/README.md) · [Build and install](docs/INSTALL.md) · [Contribute](#contribute) · [MIT license](LICENSE)

![FamilyHome with Sam's timers, example weather and five illustrated activity buttons](screenshots/home.png)

**Developer preview** · First-generation touchscreen Meta Portal · Android 9 · 1280 × 800 landscape

You’ll need to build and sign the app, supply service settings and install it through Android Debug Bridge (ADB). There’s no ready-to-install APK or public hosted service. The screenshots show an Android emulator with sample data.

## What kids can do

| Draw | Make music |
| --- | --- |
| ![Drawing a house with a rainbow and flowers](screenshots/drawing.png) | ![Choosing between piano and guitar](screenshots/music.png) |
| Choose a brush and color. Each child has a separate drawing collection. | Play two octaves on the [piano](screenshots/piano.png) or choose a chord and swipe across six [guitar strings](screenshots/guitar.png). |
| **Take pictures** | **Take turns** |
| ![Photo Booth with four photos selected and a virtual camera scene](screenshots/photo-booth.png) | ![Sam and Alex in the profile selector](screenshots/profiles.png) |
| Choose a frame or filter, then pose for the countdown. Photo Booth saves pictures in a local album for each child. | Switch profiles to find your own pictures and timers. Start a reading or toothbrushing timer or choose a duration. |

The [game library](screenshots/games.png) opens Kart, Blocks, Tiles and Match. Install each game separately. See the [game guide](android/GAMES.md) for builds and licenses.

## How it works

- **On the Portal** — Profiles, timers, drawings, instruments and Photo Booth work offline. Profile selection and Settings are open to anyone using the Portal.
- **With the Go service** — Add a calendar feed, get weather and clothing suggestions, ask questions by voice or text, or share a drawing. Anyone with a drawing link can view the image.
- **During setup** — The build embeds a service address and an installation credential even if you only use offline activities. The service shares one credential across an installation and cannot separate households. Keep builds with live credentials private. [Multi-family support](docs/MULTI-FAMILY.md) is a proposal.

FamilyHome can open as an app or become the default home screen. The original launcher stays installed. You can [switch back to Meta Home](docs/INSTALL.md#restore-the-meta-home-screen).

## Contribute

Development time is limited. We’d especially welcome a maintainer interested in packaging an offline edition that families could install without configuring a service.

[Open an issue](https://github.com/MarcoPoloResearchLab/FamilyHome/issues) to describe how your family would use it or what you’d like to maintain. For bugs, include the Portal model, Android version, app version and steps to reproduce. Use sample family data in reports and screenshots.

Start with the [development guide](docs/DEVELOPMENT.md), [Android app](android/README.md) and [Go service](service/README.md). Review the [contributor terms](CONTRIBUTOR_LICENSE.md) before submitting changes.

## License

Marco Polo Research Lab LLC licenses original FamilyHome code and documentation under the [MIT License](LICENSE). [Third-party components and games](THIRD_PARTY.md) retain their own licenses.
