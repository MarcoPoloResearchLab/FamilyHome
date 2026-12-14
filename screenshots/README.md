# FamilyHome screenshots

[Back to FamilyHome](../README.md) · [Build and install](../docs/INSTALL.md)

## Home

![Home with reading and toothbrushing timers, example forecast and activity buttons](home.png)

## Drawing

![A saved house and rainbow in the drawing studio](drawing.png)

## Photo Booth

![A virtual room in the Photo Booth preview with four photos selected](photo-booth.png)

## Music

![Piano and guitar choices](music.png)

| Piano | Guitar |
| --- | --- |
| ![Two octaves of labeled keys](piano.png) | ![The C chord with finger positions and a strumming area](guitar.png) |

## Profiles

![Two sample profiles with Sam selected](profiles.png)

## Games

![Kart, Blocks, Tiles and Match before installation](games.png)

Install each game separately. These earlier captures show three [Portal adaptations](../android/GAMES.md) with their own [licenses](../THIRD_PARTY.md).

| Blocks | Tiles | Match |
| --- | --- | --- |
| ![Falling shapes](blocks.png) | ![Triangle puzzle](tiles.png) | ![Card matching game](match.png) |

## Capture details

On December 14, 2026, we captured FamilyHome 26.908.221450 (version code 20) on an Android API 36 emulator at 1280 × 800 and 160 dpi. The target Portal runs Android 9 (API 28). The separate Blocks, Tiles and Match screenshots date from September 7, 2026, on API 37.

The development build used a temporary signing key, a test credential and an invalid service address. Sam and Alex are sample profiles. The app rendered a sample drawing and a cached example forecast. Photo Booth shows the emulator’s virtual room. The [capture manifest](capture-manifest.json) identifies the source, build and images.

To refresh the gallery, use a dedicated emulator and sample data. Open each activity, dismiss system prompts and capture the full screen with `adb -s <emulator> exec-out screencap -p > screenshots/<name>.png`. Review the images and update the manifest and version details together.
