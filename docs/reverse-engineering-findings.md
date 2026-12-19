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
- Il2CppDumper recognized metadata/runtime version 24.1 and generated a structural dump.
- The APK contains 54 paths under `assets/pro/character/`, all belonging to character ID `20001`. Other character bundles referenced by the manifest are not embedded in this APK sample.

## Language system discovered

The IL2CPP dump contains an app-defined static class named `LanguageSystem` with these methods:

- `get_langCode()` at RVA `0x772730`
- `Init()` at RVA `0x772900`
- `Refresh(string lang)` at RVA `0x773184`
- `SetLanguage()` at RVA `0x77299C`
- `SetLang(string langCode)` at RVA `0x77361C`
- `MatchLangCode()` at RVA `0x77278C`

The app also contains `ChannalSystem` (spelling preserved from the binary) with channel enum values `CN = 1` and `OTHER = 2`.

The native implementation of `LanguageSystem.SetLanguage()` reads Unity's `Application.systemLanguage`, bounds-checks the value against `0x2A` (42), then dispatches through a 43-entry switch table at RVA `0x1437E38`. The generated `UnityEngine.SystemLanguage` enum confirms `English = 10` and `Estonian = 11`. The English case is at RVA `0x772C30`, not `0x772C5C`; the latter is the Estonian case.

The English branch loads a static string-reference slot at `0x1A0A0060` and passes the value through the shared setter path to `LanguageSystem.SetLang(string)` at RVA `0x77361C`. This proves that English has a dedicated executable language-selection branch. The exact literal held in that static slot is not yet proven. The metadata contains `en` and `en-US` strings, but their presence alone does not establish which one the branch passes.

`MatchLangCode()` at RVA `0x77278C` is distinct from `get_langCode()` at RVA `0x772730`. The latter is the method called by `ResourceManager.MatchAssetBundleName()` at RVA `0x7787CC` (call site `0x778824`). Earlier notes conflated these methods; this has now been corrected.

`MatchLangCode()` performs string equality checks against static string references. `Refresh(string lang)` uses hash-based dispatch and equality checks. The exact normalization/fallback map remains under investigation.

The metadata includes locale strings such as `fa-IR`, `ja-JP`, `zh-TW`, `en-US`, and `en`. These strings alone do not prove that every locale has a complete translated UI or voice pack.

The native code also exposes an Android bridge method/log path named `refreshLanguage`, which passes a language value into the Unity layer.

The `ChannalSystem` static constructor at RVA `0x7F2658` initializes its `Channal` field to `1` (`CN`). This establishes the default channel at class initialization, but later writes have not yet been traced. It is a plausible lead for the Chinese UI observed while Android reports `en-US`, not a proven complete explanation. See [language switch and channel analysis](language-switch-analysis.md) for the disassembly notes.

## Live device observations

A live ADB session was established with the Xiaomi 13T Pro during this audit.

- Installed package: `com.blackshark.sharkman`.
- Installed version observed on the phone: `5.0.388.20250331` (version code `2050000388`), matching the audited APK metadata.
- Android's runtime log reports the app's resource locale as `en-US`.
- The visible app state still contained Chinese UI text while Android reported `en-US`.
- The app's Settings screen was inspected at both scroll positions; no visible language selector was found.
- The package is not marked debuggable, so ordinary ADB shell access cannot inspect `/data/user/0/com.blackshark.sharkman`.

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

The decoded `cfg/20001` TextAsset contains 28 action records (IDs 1001-1028). Each record links an action ID to an animation name/ID, audio name/ID where present, a touch collider, trigger type, Chinese action label, and a short context remark. A draft English translation preserving IDs is stored in `translations/character-20001-draft.md`. The app's other character/resource text may be served remotely.

## Remote resource architecture

The IL2CPP dump includes a `ResourceManager` with `DataPath`, `DataURL`, version-list loading, manifest loading, and asset-bundle download/cache methods. The APK's `assets/pro/pro.manifest` references many character bundles not embedded in the APK. This strongly suggests that a substantial portion of character content is delivered through the app's resource-update system.

Do not assume that editing the base APK alone will translate all content. The downloaded resource manifests and language-specific bundle naming/routing need to be understood first.

## Current conclusions

1. An app-level language-selection system exists.
2. The `SystemLanguage.English = 10` branch is explicitly present in `SetLanguage()` and calls `SetLang(string)`.
3. The exact literal passed by the English branch and the downstream resource-language mapping are not yet resolved.
4. `ResourceManager.MatchAssetBundleName()` calls `get_langCode()`, while `MatchLangCode()` is a separate method.
5. A live device reports `en-US`, but the observed app UI remains Chinese.
6. Character 20001 has extractable Chinese text and two distinct audio bundle groups.
7. The second audio group has not yet been language-identified.
8. Most character resources referenced by the manifest are not packaged in the inspected APK and may be downloaded.

## Next technical steps

1. Resolve the exact string held in the English branch's static slot.
2. Reconstruct `MatchLangCode()` and `Refresh(string lang)` mappings.
3. Trace the resource updater/version-list path to identify how language-specific bundles are selected.
4. Determine whether the Chinese UI is caused by channel selection, account/region state, missing locale resources, or a separate app-level preference.
5. Listen to/transcribe a small sample from each audio group before labeling the voice language.
6. Only after confirming resource routing, build a separate patch/test APK. Keep the original installation and signing identity untouched.