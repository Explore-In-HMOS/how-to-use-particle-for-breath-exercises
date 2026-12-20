# How To Use Particle for Breath Exercise

HarmonyOS smart watch codelab that shows an ArkUI `Particle` emitter as a breathing guide: 1,000 pink point particles in a 300 x 300 circle, pushed outward and pulled inward by a circular `disturbanceFields` entry whose strength flips between `100` and `-100` to mirror inhaling and exhaling. A 6-second countdown runs first, then the phase toggles every 2.6 s. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 5.0.2(14), compatible (`build-profile.json5`; no `targetSdkVersion`) |
| Kits | ArkUI only (`Particle`, `disturbanceFields`); no `@kit.*` imports |
| Permissions | None |
| Third-party packages | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | The whole sample: `Particle` emitter config, disturbance field, countdown and phase timers |
| `entry/src/main/module.json5` | Module config, wearable only |
| `screenshots/Animation1.gif` | Preview used by the README |

## How the animation works

- Emitter: `ParticleType.POINT`, radius 1, `count: 1000`, `lifetime: -1` (particles never expire), `emitRate: 1000`, `ParticleEmitterShape.CIRCLE`.
- Color is `Color.Pink` from start to end; the `CURVE` color updater only switches easing (`EaseOut`/`EaseIn`) by phase.
- Breathing comes from `disturbanceFields`: a 200 x 200 circle centred at (150, 150) with strength `+100` (out) or `-100` (in).
- `isRedPhase` and `countdown` are plain fields, not `@State`, and `countdown` is not rendered. Changing them does not trigger a rebuild, so check on a device whether the phase flip actually reaches the UI before building on this pattern.
- Both `setInterval` handles are never cleared on page exit.

## Build and run

1. Open the repository root in DevEco Studio 5.0.2 or later (README: 5.1.0.842).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
