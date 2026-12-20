# How to Implement Camera Kit on Kids Watch

HarmonyOS smart watch codelab for kids watches that takes a photo with the Camera Kit system picker. One page with a "Take photo" button calls `cameraPicker.pick` for a photo with the front camera and shows the returned file URI in an `Image`, or a "Capture cancelled" / error hint. As a system picker it needs no camera permission. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, state management V2 (`@ComponentV2`, `@Local`) |
| SDK | HarmonyOS 6.1.1(24), target and compatible (`build-profile.json5`) |
| Kits | Camera Kit (`cameraPicker.pick`, `camera.CameraPosition.CAMERA_POSITION_FRONT`), Ability Kit (`common.Context`), Basic Services Kit (`BusinessError`) |
| Permissions | None |
| Tested on | Huawei Watch Kids X1 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Button, `takePhoto()`, photo or hint |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Loads `pages/Index` |

## Gotchas

- `resultCode === 0` means a photo was taken; any other value is a cancel. `resultUri` is a file URI that `Image()` reads directly.
- Needs a watch with a camera; standard smart watches such as Huawei Watch 5 have none.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a kids watch with a camera. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
