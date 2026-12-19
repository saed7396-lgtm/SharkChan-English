# Language switch and channel analysis

Date: 2026-12-19

## LanguageSystem.SetLanguage

The IL2CPP dump identifies `LanguageSystem.SetLanguage()` at RVA `0x77299C`.

Static disassembly shows that the method:

1. Calls Unity's `Application.systemLanguage`.
2. Checks that the returned enum value is no greater than `0x2A` (42).
3. Dispatches through a 43-entry native switch table at RVA `0x1437E38`.
4. Has a dedicated branch for Unity `SystemLanguage.English` (enum value 11), at RVA `0x772C5C`.
5. That branch loads a static string reference and passes it to `LanguageSystem.SetLang(string)` at RVA `0x77361C`.

The English branch is real executable logic, not just an isolated `en-US` string in metadata. The exact string value loaded by the branch has not yet been recovered, so it is not yet safe to claim that the app selects `en`, `en-US`, or another resource key.

## Channel default

The IL2CPP dump identifies `ChannalSystem` (original spelling) and its enum:

- `CN = 1`
- `OTHER = 2`

Its static constructor is at RVA `0x7F2658`. The disassembly initializes the static `Channal` field to integer `1`, which corresponds to `CN`.

This is a concrete default-channel initialization. It may help explain why the app can remain Chinese even when Android reports `en-US`, but it does not prove the channel remains CN forever. A later startup, server, account, or configuration path could overwrite it. Writes to this field still need to be traced.

## Live-device correlation

The Xiaomi 13T Pro was connected through ADB. The installed package was `com.blackshark.sharkman`, version `5.0.388.20250331`, version code `2050000388`.

Android runtime logs reported `en-US` for the app's resource locale, while the visible app state still contained Chinese UI text. The package is not debuggable, so ordinary `run-as` access to private app data is denied. The accessible external app directory did not contain downloaded character bundles at the time of inspection. The app's Settings screen was inspected at its top and bottom: it contains no visible language-selection control.

The device observation is consistent with a channel/resource-selection issue, but does not identify the exact cause. No language setting was changed and no APK was modified.

## Next proof points

1. Recover the exact string loaded by the English switch branch.
2. Disassemble and resolve `LanguageSystem.MatchLangCode()` to identify its comparisons and returned codes.
3. Find every write to `ChannalSystem.Channal` and determine whether CN is later replaced by OTHER.
4. Trace how the resulting language and channel values affect `ApplicationPlatform` URLs and resource/version-list requests.
5. Only then decide whether the English resources already exist or a translation patch is required.
