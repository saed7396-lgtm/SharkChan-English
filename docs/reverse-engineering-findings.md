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

The language-selection method reads Unity's `Application.systemLanguage` and contains a switch covering the Unity SystemLanguage enum range. This is direct evidence that the app has an explicit system-language selection path, not merely generic .NET culture strings.

The metadata includes locale strings such as `fa-IR`, `ja-JP`, `zh-TW`, and `en-US`. These strings alone do not prove that every locale has a complete translated UI or voice pack. The exact mapping from each switch case to the app's selected resource language still needs to be resolved.

The native code also exposes an Android bridge method/log path named `refreshLanguage`, which passes a language value into the Unity layer.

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
2. The language-selection path is driven at least partly by Android/Unity system language.
3. English-related locale data (`en-US`) exists in the binary, but complete English UI support is not yet confirmed.
4. Character 20001 has extractable Chinese text and two distinct audio bundle groups.
5. The second audio group has not yet been language-identified.
6. Most character resources referenced by the manifest are not packaged in the inspected APK and may be downloaded.

## Next technical steps

1. Resolve the exact language-code mapping in `LanguageSystem.SetLanguage` and `MatchLangCode`.
2. Inspect the resource updater/version-list path to identify how language-specific bundles are selected.
3. Decode the app's text/resource manifests and inspect other embedded JSON/configuration assets.
4. Listen to/transcribe a small sample from each audio group before labeling the voice language.
5. Only after confirming resource routing, build a separate patch/test APK. Keep the original installation and signing identity untouched.
