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
5. `LanguageSystem.SetLanguage` reads Unity's `Application.systemLanguage` and switches across Unity SystemLanguage values. The exact mapping from switch cases to selected app resource codes still needs resolution.
6. `ChannalSystem` has enum values `CN = 1` and `OTHER = 2`.
7. Locale strings such as `en-US`, `fa-IR`, `ja-JP`, and `zh-TW` occur in the binary. These may include runtime culture data; their presence alone is not proof of a complete translated UI or voice pack.
8. There are 54 APK entries under `assets/pro/character/`, all for character ID `20001`. The main `assets/pro/pro.manifest` references additional character bundles that are not embedded in the APK.
9. The app contains a `ResourceManager` with data URL/path fields, version-list loading, manifest loading, and asset-bundle download/cache methods.
10. Character 20001 has an embedded Unity TextAsset configuration and Chinese action/dialogue JSON. UnityPy decoded 24 AudioClip bundles into WAV samples: 16 in `sounds/` and 8 in `sounds-tw/`.
11. The default sound group is stereo; the `sounds-tw` group is mono. Several clips have matching or near-matching durations. This does not establish the language of either group.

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

- The language-code mapping in `SetLanguage` and `MatchLangCode` is not fully resolved.
- The spoken language in either audio group has not been confirmed by listening or transcription.
- Server-delivered resource bundles and remote language configuration have not yet been retrieved or inspected.
- Private app data and any runtime-downloaded assets have not been confirmed accessible.
- No APK modification, repackaging, signing, or installation has been performed.

The `sounds-tw` folder name is a clue, not proof of a particular spoken language. Do not label it definitively until clips are checked.

## Device and preservation notes

- Test phone: Xiaomi 13T Pro.
- ADB serial used: `6HPREM79Q8YPHEZX`.
- The original package was not modified or reinstalled during this audit.
- Do not grant IMEI, MAC address, Android ID, or other sensitive permissions just to inspect localization.
- Do not claim that no private downloads exist based only on a shared-storage scan.

## Next audit actions

1. Resolve the exact language-code mapping from IL2CPP code and static data.
2. Inspect resource updater/version-list logic and identify language-specific bundle routing.
3. Decode additional text/config assets and catalogue user-facing strings.
4. Verify the language of the two sound groups and map clips to action IDs.
5. Keep any eventual patch separate from the original installation and signing identity.
