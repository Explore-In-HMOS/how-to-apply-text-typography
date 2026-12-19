# How to Apply Text Typography

HarmonyOS smart watch codelab for the `Text` component's typography attributes: an `ArcList` of 12 sample texts, each showing one attribute (font size, style, family, weight, color, line spacing, line height, overflow, letter spacing, text case, indent); tapping a card cycles that attribute through its values and updates the label, and a "Reset typogrophies" button restores the defaults. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with one `NavDestination` |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`); hvigor model 6.0.0 |
| Kits | ArkUI (`ArcList`, `ArcListItem`, `ComponentContent`, `LengthMetrics`, `UIContext.getFont().registerFont`) |
| Permissions | None |
| Custom fonts | `lora.ttf`, `playfair_display.ttf`, `roboto_condensed.ttf` in `rawfile/`, registered as `lora`, `playfair`, `roboto` |
| Tested on | Huawei Watch 5, DevEco Studio simulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host; pushes `MainScreen` on start |
| `entry/src/main/ets/pages/MainScreen.ets` | Registers fonts, renders the `ArcList` (fixed 466px round frame), applies each `TextModel` to a `Text`, handles taps and reset |
| `entry/src/main/ets/model/TextModel.ets` | `TextModel` interface and `createDefaultTextModel()` |
| `entry/src/main/ets/datasources/MainData.ets` | `fillTextData`: initial value and label for each of the 12 cards |
| `entry/src/main/ets/datasources/DataEdit.ets` | `editTextData(data, index)`: value arrays per attribute and the cycle step for card `index` |
| `entry/src/main/resources/rawfile/` | Font files |

## How the cards work

- Card index is the attribute: 0 is the default text, 1 to 11 map to the `switch` cases in `DataEdit.ets`. Keep `MainData.ets` and `DataEdit.ets` in step when adding or reordering cards.
- Each tap finds the current value in its array with `indexOf` and moves to the next one; a value not in the array restarts at the first.
- Tap handlers mutate the item, then reassign `textTypologies` (`[...]`) so the `ForEach` (keyed on `item.text`) rebuilds.
- Font family names used in `DataEdit.ets` must match the names passed to `registerFont`.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
