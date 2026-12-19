# APK Audit Notes

## Target

| Field | Observed value |
|---|---|
| Package | `com.blackshark.sharkman` |
| Version name | `5.0.388.20250331` |
| Version code | `2050000388` |
| Minimum SDK | 28 |
| Target SDK | 30 |
| ABI observed | `arm64-v8a` |
| App framework | Unity IL2CPP |

## Local audit copy

The original APK is stored locally at:

`C:\Users\zum\Desktop\SharkChan_Audit\SharkChan-original.apk`

This path is specific to the audit workstation. The APK itself is intentionally not stored in this repository.

## Confirmed findings

1. The APK archive contains 3,226 entries and is approximately 175.8 MB.
2. Unity runtime is IL2CPP. The ARM64 native runtime is `lib/arm64-v8a/libil2cpp.so`; metadata is `assets/bin/Data/Managed/Metadata/global-metadata.dat`.
3. Il2CppDumper successfully recognized metadata/runtime version 24.1 and generated a structural dump.
4. An app-defined `LanguageSystem` class exists with `get_langCode`, `Init`, `Refresh`, `SetLanguage`, `SetLang`, and `MatchLangCode` methods.
5. `LanguageSystem.SetLanguage` reads Unity's `Application.systemLanguage`. Its native switch table has 43 entries (0-42). Unity `SystemLanguage.English` (11) has a dedicated branch at RVA `0x772C5C`, which passes a statically held string to `SetLang(string)`. The actual string and downstream resource mapping remain unresolved.
6. `ChannalSystem` has enum values `CN = 1` and `OTHER = 2`. Its static constructor at RVA `0x7F2658` initializes the channel field to `CN` (1); later overrides remain to be traced.
7. Locale strings such as `en-US`, `fa-IR`, `ja-JP`, and `zh-TW` occur in the binary. These may include runtime culture data; their presence alone is not proof of a complete translated UI or voice pack.
8. There are 54 APK entries under `assets/pro/character/`, all for character ID `20001`. The main `assets/pro/pro.manifest` references additional character bundles that are not embedded in the APK.
9. The app contains a `ResourceManager` with data URL/path fields, version-list loading, manifest loading, and asset-bundle download/cache methods.
10. Character 20001 has an embedded Unity TextAsset configuration and Chinese action/dialogue JSON. UnityPy decoded 24 AudioClip bundles into WAV samples: 16 in `sounds/` and 8 in `sounds-tw/`.
11. The default sound group is stereo; the `sounds-tw` group is mono. Several clips have matching or near-matching durations. This does not establish the language of either group.

## Live device check

- ADB connection to the Xiaomi 13T Pro was confirmed.
- The installed package and version matched the audited APK: `com.blackshark.sharkman`, version `5.0.388.20250331`, code `2050000388`.
- Android runtime logs reported locale `en-US`.
- The visible app state still contained Chinese UI text while Android reported `en-US`; changing the Android locale alone is not enough to establish English UI support.
- The accessible external app files directory contained IL2CPP runtime/metadata files, an empty `files/ssj/` directory, and only a UnityCache `__info` marker. No downloaded character bundles were visible there during this check.
- The package is not debuggable. `run-as` is denied, so ordinary ADB cannot inspect the app's private `/data/user/0` storage. No claim is made that private downloads or caches are absent.
- Cellular connectivity was validated during the check.

## Relevant paths

- `assets/pro/pro.manifest`
- `assets/pro/character/20001/config/20001_info`
- `assets/pro/character/20001/heisha.manifest`
- `assets/heisha/heisha.unity.actionsound.json`
- `assets/pro/character/20001/sounds/`
- `assets/pro/character/20001/sounds-tw/`
- `assets/bin/Data/Managed/Metadata/global-metadata.dat`
- `lib/arm64-v8a/libil2cpp.so`

## Important limitations

- The exact string passed by the English branch of `SetLanguage` and the mapping in `MatchLangCode` are not fully resolved.
- The spoken language in either audio group has not been confirmed by listening or transcription.
- Server-delivered resource bundles and remote language configuration have not yet been retrieved or inspected.
- Private app data remains inaccessible through ordinary ADB because the package is not debuggable.
- No APK modification, repackaging, signing, or installation has been performed.

The `sounds-tw` folder name is a clue, not proof of a particular spoken language. Do not label it definitively until clips are checked.

## Device and preservation notes

- Test phone: Xiaomi 13T Pro.
- ADB connection was verified on the audit workstation. The device serial is intentionally not recorded in this repository.
- The original APK remains unmodified.
- Do not grant IMEI, MAC address, Android ID, or other sensitive permissions just to inspect localization.
- Do not claim that no private downloads exist based only on a shared-storage scan.

## Next audit actions

1. Resolve the exact language-code string and `MatchLangCode` behavior.
2. Inspect resource updater/version-list logic and identify language-specific bundle routing.
3. Trace writes to `ChannalSystem.Channal` to determine whether channel/account/region state overrides the default CN channel and system language.
4. Decode additional text/config assets and catalogue user-facing strings.
5. Verify the language of the two sound groups and map clips to action IDs.
6. Keep any eventual patch separate from the original installation and signing identity.
