# Pong Game

Pong for SportWatch on a Canvas. The player drags the bottom paddle, the computer moves the top one, and each side scores when the ball gets past the other paddle. The single page has a stop and a play button above the board. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

> **Known issue:** the UI is drawn with the Canvas component. It runs as expected on the SportWatch emulator but not reliably on physical SportWatch devices. The same note is in `README.md`; keep it there.

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, `apiType: faMode`). No ArkTS, no `module.json5` |
| SDK | `compatibleSdkVersion` 5.0.0(12); no `targetSdkVersion` in `build-profile.json5` |
| System modules | None; only the lite `canvas` component |
| Permissions | None |
| Supported devices | GT 4/5/6, GT 4/5 Pro, Fit 3/4, D2, Ultimate (README device list) |

## Layout

Paths are under `entry/src/main/js/MainAbility/` unless they start with `entry/`.

| Path | Role |
|---|---|
| `pages/index/` | Canvas, buttons, touch forwarding |
| `lib/game_controller.js` | `GameController` singleton: state, physics, scoring, timer |
| `lib/game_renderer.js` | `GameRenderer`: draws board, paddles, ball and scores |
| `lib/constants.js` | `GAME_CONFIG` sizes and speeds; `COLORS`, `UI_CONFIG` and `SCORE_CONFIG` are not used |

## How the game loop works

- `startGame()` resets the scores and calls `update()` every 16 ms; `update()` moves the ball, handles collisions and scoring, moves the computer paddle and draws the frame.
- `stopGame()` also resets the scores. `pauseGame()` exists but no button uses it. There is no winning score.
- After a point the ball bounces back from the wall; `resetPositions()` runs only in `onShow`.
- Each paddle hit adds or subtracts the ball speed from `vx`, so the horizontal speed can grow over a rally.
- `getInstance(renderer)` keeps the first renderer it receives. A new canvas context after a page restart is ignored unless you update the instance.
- Paddle movement is the difference between `globalX` values. `lastTouchX` is set on move and end, not on `touchstart`, so the first move of a drag can jump.
- Board size is fixed at 300 x 300 in `GAME_CONFIG`; `#game-canvas` in `index.css` is 304 x 305 with its border. Change them together.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later and let it sync.
2. `signingConfigs` in `build-profile.json5` is empty. For a physical watch, configure signing in DevEco Studio and do not commit the result.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on the SportWatch emulator: [Previewer and emulator](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#4-previewer-and-emulator).

## Conventions

- Keep drawing in `GameRenderer` and rules in `GameController`.
- Lite JS only: `@system.*` modules and `@ohos.router`; no `@kit.*` imports, no ArkUI components.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
