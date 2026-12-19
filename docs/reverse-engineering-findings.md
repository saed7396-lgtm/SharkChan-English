# Reverse-engineering findings

Date: 2026-12-19

## Scope and handling

Analysis was performed against the locally held original APK. The original APK was not modified or uploaded. No proprietary audio, images, Unity bundles, or APK binaries are committed to this repository.

## Confirmed APK structure

- APK size: approximately 175.8 MB.
- APK archive contains 3,226 entries.
- Unity runtime is IL2CPP, not a conventional managed-assembly-only Unity build.
- ARM64 native runtime: `lib/arm64-v8a/libil2cpp.so` (approximately 28.2 MB).
- IL2CPP metadata: `assets/bin/Data/Managed/Metadata/global-metadata.dat` (approximately 5.22 MB).
- Il2CppDumper successfully recognized metadata/runtime version 24.1 and generated a structural dump.
- The APK contains 54 paths under `assets/pro/character/`, all belonging to character ID `20001`. Other character bundles referenced by the manifest are not embedded in this APK sample.

## Language system discovered

The IL2CPP dump contains an app-defined static class named `LanguageSystem` with these methods:

- `get_langCode()`
- `Init()`
- `Refresh(string lang)`
- `SetLanguage()`
- `SetLang(string langCode)`
- `MatchLangCode()`

The app also contains `ChannalSystem` (spelling preserved from the binary) with channel enum values `CN = 1` and `OTHER = 2`.

The native implementation of `LanguageSystem.SetLanguage()` was disassembled at RVA `0x77299C`. It reads Unity's `Application.systemLanguage`, bounds-checks the value against `0x2A` (42), then dispatches through a 43-entry switch table. The Unity `SystemLanguage.English` enum value (11) has its own branch at RVA `0x772C5C`, which passes a statically held string value into `LanguageSystem.SetLang(string)` at RVA `0x77361C`.

This proves that English has a dedicated branch in the language-selection code. The exact string value supplied by that branch, and the downstream resource-language mapping, are not yet resolved. Do not equate the branch's existence with a complete English translation.

The metadata includes locale strings such as `fa-IR`, `ja-JP`, `zh-TW`, and `en-US`. These strings alone do not prove that every locale has a complete translated UI or voice pack.

The native code also exposes an Android bridge method/log path named `refreshLanguage`, which passes a language value into the Unity layer.

The `ChannalSystem` static constructor at RVA `0x7F2658` initializes its `Channal` field to `1` (`CN`). This establishes the default channel at class initialization, but later writes have not yet been traced. It is a plausible lead for the Chinese UI observed while Android reports `en-US`, not a proven complete explanation. See [language switch and channel analysis](language-switch-analysis.md) for the disassembly notes.

## Live device observations

A live ADB session was established with the Xiaomi 13T Pro during this audit.

- Installed package: `com.blackshark.sharkman`.
- Installed version observed on the phone: `5.0.388.20250331` (version code `2050000388`), matching the audited APK metadata.
- Android's runtime log reports the app's resource locale as `en-US`.
- The app was launched and remained running during inspection.
- The visible app state still contained Chinese UI text while Android reported `en-US`. This shows that the Android locale alone does not currently produce a fully English interface in the observed app state.
- The app's Settings screen was inspected at both scroll positions. It exposes feedback, sound, frame-rate, state/touch response, contact, privacy, auto-update, WLAN-download, and version controls, but no visible language selector.
- The app's accessible external files directory contained Unity IL2CPP metadata/runtime support files and an empty `files/ssj/` directory. `UnityCache/Shared` contained only its small `__info` marker. No downloaded character asset bundles were visible in the inspected shared-storage app directory at that time.
- The package is not marked debuggable: `adb shell run-as com.blackshark.sharkman` is rejected. Therefore, ordinary ADB shell access cannot inspect `/data/user/0/com.blackshark.sharkman` or prove that no private downloads exist.
- The device had a validated cellular network during the inspection. The app's visible external files still did not show downloaded character bundles.

These are observations of accessible storage only. They do not establish that the app has no private cache or that its resource updater did not make requests.

## Character 20001 assets

The following files were extracted locally from the APK and decoded with UnityPy:

- Character config bundle: `assets/pro/character/20001/config/20001_info`
- Character action/animation map: `assets/pro/character/20001/cfg/20001`
- Character prefab manifest: `assets/pro/character/20001/heisha.manifest`
- Action/dialogue JSON: `assets/heisha/heisha.unity.actionsound.json`
- 16 default sound bundles under `sounds/`
- 8 alternate sound bundles under `sounds-tw/`

UnityPy decoded 24 AudioClip bundles into WAV samples. The default group is stereo and the `sounds-tw` group is mono. Their sample rates are predominantly 48 kHz. Several clips in the two groups have matching or near-matching durations, which suggests related dialogue/action slots but does not identify the spoken language.

The `sounds-tw` folder name is a useful clue, not proof of the voice language. Audio must be listened to or transcribed before assigning a language label.

The decoded `cfg/20001` TextAsset contains 28 action records (IDs 1001-1028). Each record links an action ID to an animation name/ID, audio name/ID where present, a touch collider, trigger type, Chinese action label, and a short context remark. This is the strongest mapping found so far for preserving behavior during translation. The separate action-sound JSON contains Chinese action titles and dialogue lines for a subset of IDs. A draft English translation preserving IDs is stored in `translations/character-20001-draft.md`. The app's other character/resource text may be served remotely.

## Remote resource architecture

The IL2CPP dump includes a `ResourceManager` with `DataPath`, `DataURL`, version-list loading, manifest loading, and asset-bundle download/cache methods. The APK's `assets/pro/pro.manifest` references many character bundles not embedded in the APK. This strongly suggests that a substantial portion of character content is delivered through the app's resource-update system.

Do not assume that editing the base APK alone will translate all content. The downloaded resource manifests and language-specific bundle naming/routing need to be understood first.

## Current conclusions

1. An app-level language-selection system exists.
2. The English `SystemLanguage` case is explicitly present in `SetLanguage()` and calls `SetLang(string)`.
3. The exact resource-language string used by the English branch is not yet resolved.
4. A live device reports `en-US`, but the observed app UI remains Chinese. System locale selection is therefore not sufficient evidence of a translated interface.
5. Character 20001 has extractable Chinese text and two distinct audio bundle groups.
6. The second audio group has not yet been language-identified.
7. Most character resources referenced by the manifest are not packaged in the inspected APK and may be downloaded.
8. The accessible external app directory showed no downloaded character bundles; private app storage remains uninspected because the app is not debuggable.

## Next technical steps

1. Resolve the exact string passed by the English switch branch and the mapping in `MatchLangCode()`.
2. Inspect the resource updater/version-list path to identify how language-specific bundles are selected.
3. Determine whether the Chinese UI is caused by channel selection, account/region state, missing locale resources, or a separate app-level preference.
4. Decode the app's text/resource manifests and inspect other embedded JSON/configuration assets.
5. Listen to/transcribe a small sample from each audio group before labeling the voice language.
6. Only after confirming resource routing, build a separate patch/test APK. Keep the original installation and signing identity untouched.
