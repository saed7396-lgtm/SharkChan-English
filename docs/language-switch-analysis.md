# Language switch and channel analysis

Date: 2026-12-19

## LanguageSystem.SetLanguage

The IL2CPP dump identifies `LanguageSystem.SetLanguage()` at RVA `0x77299C`.

Static disassembly shows that the method:

1. Calls Unity's `Application.systemLanguage`.
2. Checks that the returned enum value is no greater than `0x2A` (42).
3. Dispatches through a 43-entry native switch table at RVA `0x1437E38`.
4. Has a dedicated branch for Unity `SystemLanguage.English` (enum value 11), at RVA `0x772C5C`.
5. That branch loads a static string reference and passes it through the shared setter path to `LanguageSystem.SetLang(string)` at RVA `0x77361C`.

The English branch is real executable logic, not just an isolated `en-US` string in metadata. The exact string object referenced by the branch has not yet been conclusively mapped to its literal, so it is not yet safe to claim that the branch selects `en`, `en-US`, or another resource key.

## Locale metadata

The Il2CppDumper string-literal output contains locale identifiers including:

- `en-US`
- `zh_CN`, `zh_TW`
- `zh_Hans`, `zh_Hant`
- `fr_FR`, `ja_JP`, `pt_PT`, `es_ES`, `ms_MY`, `in_ID`, `th_TH`
- `tw`

These are concrete strings embedded in metadata. Their presence does not prove that every locale has a complete translated UI, matching voice pack, or downloadable resource set. The app's runtime locale log reported `en-US`, while its visible UI remained Chinese.

## MatchLangCode flow

`LanguageSystem.MatchLangCode()` is listed at RVA `0x77278C`. Static disassembly reportedly shows it first invokes the language-system initialization path, then performs a sequence of string equality checks against static string references. Depending on the comparisons, it returns one of several static string references. The literal values behind those references have not yet been resolved, so the exact locale normalization/fallback map remains open.

**RVA verification required:** the ResourceManager notes separately state that `MatchAssetBundleName()` calls the language-matching path at RVA `0x772730`. This does not match the `0x77278C` address listed above. These addresses may refer to different instruction locations or reflect a transcription error, but the current repository evidence does not settle that. Before relying on either address, compare both against the original `libil2cpp.so`, the generated method-address dump, and the actual call instruction in `MatchAssetBundleName()`. Do not treat the two RVAs as interchangeable until verified.

This matters because the value chosen by `SetLanguage()` is not necessarily the final resource key. The app has a separate matching/normalization stage, and that stage must be understood before selecting or patching resource names.

## Channel default

The IL2CPP dump identifies `ChannalSystem` (original spelling) and its enum:

- `CN = 1`
- `OTHER = 2`

Its static constructor is at RVA `0x7F2658`. The disassembly initializes the static `Channal` field to integer `1`, which corresponds to `CN`.

This is a concrete default-channel initialization. It may help explain why the app can remain Chinese even when Android reports `en-US`, but it does not prove the channel remains CN forever. A later startup, server, account, or configuration path could overwrite it. Writes to this field still need to be traced.

## ApplicationPlatform and resource routing

`ApplicationPlatform.Init()` is at RVA `0x7E6888`. Static disassembly shows a branch table based on Unity's runtime platform value and initialization of the platform-specific URL/path fields held by `ApplicationPlatform` (`WWWURL`, `WWWStreamingDataURL`, `StreamingDataPath`, `StreamingDataURL`, `PersistentDataPath`, and `PersistentDataURL`). `GetURL(path)` and `SetWebRoot(path)` then operate on those path/URL values.

The inspected `ApplicationPlatform` initialization does not by itself establish a language-specific URL or prove that the channel is used to select English resources. The next step is to trace the resource manager's `DataURL`/`DataPath` construction and the writes to `ChannalSystem.Channal`, rather than infer routing from locale strings alone.

## ResourceManager inspection

The IL2CPP dump identifies `ResourceManager` (TypeDefIndex 3975) with static string fields `DataPath` and `DataURL`, plus per-instance resource/version/manifest collections. Relevant methods:

- `LoadVersionList()` at RVA `0x779FA4`
- `MatchAssetBundleName(string)` at RVA `0x7787CC`
- `ResourceManager` constructor at RVA `0x77A0FC`
- `ResourceManager` static constructor at RVA `0x77A234`
- `ResourceManagerInstance.Start()` at RVA `0x77A304`
- `ResourceManagerInstance.OnManifestLoad()` at RVA `0x77A91C`

The `LoadVersionList()` disassembly performs initialization checks, accesses the version-list-related instance field, and enters request/response handling through shared native helpers. This confirms that version data is loaded through a runtime request path, but the inspected instructions do not expose a clear language suffix or a direct read of `ChannalSystem.Channal`. The constructor and startup path also initialize resource-manager state, but their observed instructions alone do not establish how `DataURL` is composed.

`MatchAssetBundleName()` invokes the language matching path before continuing with asset-bundle name matching. The call-site RVA is currently recorded as `0x772730`, but see the RVA verification note above. This is a stronger connection between locale normalization and resource lookup than the locale-string inventory alone. It still does not reveal which exact locale key is returned or prove that English bundles are available.

The next step is to resolve the literal strings returned by `MatchLangCode()` and follow the asset-bundle name matching logic into manifest/version lookup. The write-xref scan for the channel field has not yet produced reliable results, so no claim is made about later channel writes.

## Live-device correlation

The Xiaomi 13T Pro was connected through ADB. The installed package was `com.blackshark.sharkman`, version `5.0.388.20250331`, version code `2050000388`.

Android runtime logs reported `en-US` for the app's resource locale, while the visible app state still contained Chinese UI text. The package is not debuggable, so ordinary `run-as` access to private app data is denied. The accessible external app directory did not contain downloaded character bundles at the time of inspection. The app's Settings screen was inspected at its top and bottom: it contains no visible language-selection control.

The device observation is consistent with a channel/resource-selection issue, but does not identify the exact cause. No language setting was changed and no APK was modified.

## Next proof points

1. Reconcile the two recorded `MatchLangCode()` RVAs against the original binary and generated method-address dump.
2. Map the static string reference in the English switch branch to its exact literal.
3. Resolve the string literals used by `MatchLangCode()` and document its fallback mapping.
4. Find every write to `ChannalSystem.Channal` and determine whether CN is later replaced by OTHER.
5. Trace `ResourceManager.DataURL`/`DataPath`, version-list, and manifest construction to determine whether language or channel affects remote bundle selection.
6. Only then decide whether English resources already exist or a translation patch is required.
