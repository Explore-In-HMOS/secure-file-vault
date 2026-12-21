# Secure File Vault

HarmonyOS smart watch app that keeps three sample emergency records (contact, medical profile, insurance card) as files in the app sandbox and checks them with SHA-256 before showing their content. The user can break a file, restore it, raise its security label and see the free space of the filesystem. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder (no route map) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); `modelVersion` 6.0.1 |
| Kits | Core File Kit (`fileIo`, `fileUri`, `hash.createHash`, `securityLabel`, `statfs`), Ability Kit, Performance Analysis Kit (`hilog`) |
| Permissions | None |
| Bundle | `com.hmosdemos.wearable.secure_file_vault` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Setup screen, the three `NavDestination` pages (vault, record detail, storage) and all file operations |
| `entry/src/main/ets/model/VaultModels.ets` | Types and `SAMPLE_RECORD_SEEDS` with the sample content (fictional data) |
| `entry/src/main/ets/state/VaultPageState.ets` | `@Observed` state shared by the pages through `@ObjectLink` |
| `entry/src/main/ets/utils/VaultUiUtils.ets` | Initial items, health summary, label ranking, text formatting |
| `entry/src/test/`, `entry/src/ohosTest/` | DevEco template tests only |

## How the trust check works

- "Setup Sandbox" writes the seed files to `filesDir`, hashes them and saves the baseline to `secure-vault-baseline.txt`, one line per record: `id|sha256|currentLabel|recommendedLabel`.
- `restoreVaultIfPresent` reloads that file at start and marks every record `unknown` until it is verified again.
- Opening a record runs `verifyAndRefresh`: URI to path check, then hash comparison. The preview is filled only when the status is `verified`.
- "Refresh Sandbox" and "Restore Clean File" write the seed content again and set a new baseline.
- The baseline is a plain file next to the records and nothing is encrypted. The sample shows tamper detection, not protection against an attacker who can write to the sandbox.
- `securityLabel` can only be raised (`s0` to `s4`), never lowered; `canRaiseSecurityLabel` guards the call.
- To refresh the UI, replace the item with `copyItem` and reassign `items` with `slice()`; changing a field in place does not update the list.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Close every file descriptor in `finally`, as the existing helpers do.
- Keep the sample records fictional.
- `entry/src/test/`, `entry/src/ohosTest/` hold only the DevEco template tests. They import `@ohos/hypium`, which no `oh-package.json5` declares: add it to `devDependencies` before running tests.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
