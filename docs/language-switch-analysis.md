# Language switch and channel analysis

Date: 2026-12-19

## LanguageSystem.SetLanguage

The IL2CPP dump identifies `LanguageSystem.SetLanguage()` at RVA `0x77299C`.

Static disassembly confirms that this method:

1. Calls Unity's `Application.systemLanguage`.
2. Bounds-checks the enum value against `0x2A` (42).
3. Dispatches through a 43-entry native switch table at RVA `0x1437E38`.
4. Uses Unity's `SystemLanguage.English = 10` branch at RVA `0x772C30`.
5. Loads the static string-reference slot at `0x1A0A0060` and passes it through the shared setter path to `LanguageSystem.SetLang(string)` at RVA `0x77361C`.

Correction: the adjacent branch at RVA `0x772C5C` is enum value 11, which the generated `SystemLanguage` enum identifies as `Estonian`, not English. Earlier notes incorrectly labelled that branch as English. The English branch is `0x772C30`.

This confirms that the app has a dedicated English language-selection branch. It does not yet prove the exact string held in static slot `0x1A0A0060`. The metadata contains both `en` (string-literal address `0x1B096A0`) and `en-US` (`0x1B09490`), but a direct reference connecting either literal to that static slot has not been proven. Do not yet claim that the app selects `en` or `en-US` until that link is resolved.

## LanguageSystem methods and RVA correction

The generated IL2CPP dump gives these exact method addresses:

- `get_langCode()` at RVA `0x772730`.
- `MatchLangCode()` at RVA `0x77278C`.
- `Init()` at RVA `0x772900`.
- `SetLanguage()` at RVA `0x77299C`.
- `Refresh(string lang)` at RVA `0x773184`.
- `SetLang(string langCode)` at RVA `0x77361C`.

The earlier RVA discrepancy is now resolved. `0x772730` is `get_langCode()`, not `MatchLangCode()`. `MatchAssetBundleName(string)` at RVA `0x7787CC` calls `get_langCode()` at call site RVA `0x778824`. The two addresses are different methods and must not be used interchangeably.

`MatchLangCode()` at `0x77278C` is a separate method. Its disassembly initializes the language system and performs a sequence of string equality checks against static string references, returning one of several references. The literal values behind those references still need to be mapped.

`Refresh(string lang)` at `0x773184` performs hash-based dispatch followed by string-equality checks. Its full language-to-resource mapping has not yet been reconstructed.

## Locale metadata

The Il2CppDumper string-literal output contains locale identifiers including:

- `en-US`, `en`
- `zh_CN`, `zh_TW`, `zh_Hans`, `zh_Hant`
- `fa-IR`, `ja-JP`, `zh-TW`, `ko-KR`
- `fr_FR`, `ja_JP`, `pt_PT`, `es_ES`, `ms_MY`, `in_ID`, `th_TH`
- `tw`

These are concrete strings embedded in metadata. Some are part of the bundled Mono/.NET globalization data; their presence alone does not prove that the game has a complete translation or voice pack for each locale. The app's runtime locale log reported `en-US`, while its visible UI remained Chinese.

## Channel default

The IL2CPP dump identifies `ChannalSystem` (original spelling) and its enum:

- `CN = 1`
- `OTHER = 2`

Its static constructor is at RVA `0x7F2658`. The disassembly initializes the static `Channal` field to integer `1`, which corresponds to `CN`.

This is a concrete default-channel initialization. It may help explain why the app can remain Chinese even when Android reports `en-US`, but it does not prove the channel remains CN forever. A later startup, server, account, or configuration path could overwrite it. Writes to this field still need to be traced.

## ApplicationPlatform and resource routing

`ApplicationPlatform.Init()` is at RVA `0x7E6888`. Static disassembly shows a branch table based on Unity's runtime platform value and initialization of the platform-specific URL/path fields held by `ApplicationPlatform` (`WWWURL`, `WWWStreamingDataURL`, `StreamingDataPath`, `StreamingDataURL`, `PersistentDataPath`, and `PersistentDataURL`). `GetURL(path)` and `SetWebRoot(path)` then operate on those path/URL values.

The inspected `ApplicationPlatform` initialization does not by itself establish a language-specific URL or prove that the channel is used to select English resources. Trace `ResourceManager.DataURL`/`DataPath` construction and writes to `ChannalSystem.Channal` rather than infer routing from locale strings alone.

## ResourceManager inspection

The IL2CPP dump identifies `ResourceManager` (TypeDefIndex 3975) with static string fields `DataPath` and `DataURL`, plus per-instance resource/version/manifest collections. Relevant methods:

- `LoadVersionList()` at RVA `0x779FA4`
- `MatchAssetBundleName(string)` at RVA `0x7787CC`
- `ResourceManager` constructor at RVA `0x77A0FC`
- `ResourceManager` static constructor at RVA `0x77A234`
- `ResourceManagerInstance.Start()` at RVA `0x77A304`
- `ResourceManagerInstance.OnManifestLoad()` at RVA `0x77A91C`

`LoadVersionList()` enters request/response handling through shared native helpers. This confirms that version data is loaded through a runtime request path, but the inspected instructions do not expose a clear language suffix or direct read of `ChannalSystem.Channal`.

`MatchAssetBundleName()` calls `get_langCode()` before continuing with asset-bundle name matching. This links the current app language code to bundle-name matching, but it does not establish what value `get_langCode()` returns at runtime or whether matching English bundles exist.

## Live-device correlation

The Xiaomi 13T Pro was connected through ADB. The installed package was `com.blackshark.sharkman`, version `5.0.388.20250331`, version code `2050000388`.

Android runtime logs reported `en-US` for the app's resource locale, while the visible app state still contained Chinese UI text. The package is not debuggable, so ordinary `run-as` access to private app data is denied. The accessible external app directory did not contain downloaded character bundles at the time of inspection. The app's Settings screen was inspected at its top and bottom: it contains no visible language-selection control.

No language setting was changed and no APK was modified.

## Next proof points

1. Identify the exact literal held in static slot `0x1A0A0060` for the English branch.
2. Resolve the static string references used by `MatchLangCode()` and reconstruct its normalization/fallback map.
3. Reconstruct `Refresh(string lang)`'s language mapping.
4. Find every write to `ChannalSystem.Channal` and determine whether CN is later replaced by OTHER.
5. Trace `ResourceManager.DataURL`/`DataPath`, version-list, and manifest construction to determine whether language or channel affects remote bundle selection.
6. Determine whether English UI and voice resources already exist; only then decide between enabling existing resources and translating missing content.