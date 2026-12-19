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
| App framework | Unity-based |

## Local audit copy

The original APK was pulled from the test device and stored locally at:

`C:\Users\zum\Desktop\SharkChan_Audit\SharkChan-original.apk`

This path is specific to the audit workstation. The APK itself is intentionally not stored in this repository.

## Findings so far

1. The APK does not appear to contain a conventional Android English resource directory such as `res/values-en`.
2. The asset layout is Unity-oriented, with bundles and manifests under `assets/`.
3. A character asset directory was observed at `assets/pro/character/20001/`.
4. That directory contains a `sounds/` folder and a separate `sounds-tw/` folder. The exact language and contents of each set have not yet been confirmed by decoding/listening.
5. Related files observed include:
   - `assets/pro/pro.manifest`
   - `assets/pro/character/20001/config/20001_info.manifest`
   - `assets/pro/character/20001/heisha.manifest`
   - `assets/heisha/heisha.unity.actionsound.json`
   - `assets/heisha/music.mp3`
   - `assets/heisha/voice_alarmclock_sound_1.mp3`
   - `assets/heisha/voice_alarmclock_sound_2.wav`
   - additional recordings under `assets/sounds/`
6. No English voice pack or explicit English language option has been confirmed.

## Important limitations

This was a partial inspection, not a complete reverse-engineering pass.

Not yet completed:
- Full enumeration and decoding of Unity asset bundles.
- Complete inventory and playback verification of audio clips.
- Inspection of all manifests and configuration JSON with reliable Unicode handling.
- Inspection of DEX code for locale selection, remote configuration, or download logic.
- Observation of network requests or server-delivered configuration.
- Confirmation of whether any language/voice assets are downloaded into app-private storage at runtime.

The separate `sounds-tw` directory is a clue, not proof of a particular language. Do not label it definitively until its clips are checked.

## Device and preservation notes

- Test phone: Xiaomi 13T Pro.
- ADB serial used: `6HPREM79Q8YPHEZX`.
- Package was not modified or reinstalled during the recorded audit.
- Do not grant IMEI, MAC address, Android ID, or other sensitive permissions just to inspect localization.
- Private app data was not confirmed accessible through normal ADB. Do not claim that no private downloads exist based only on a shared-storage scan.

## Next audit actions

1. Record SHA-256 and APK signing-certificate details for the local APK.
2. Inventory every APK entry and identify all Unity bundle formats.
3. Decode manifests and action-sound mappings as UTF-8/UTF-16 where appropriate.
4. Extract audio metadata (duration, codec, sample rate) without publishing audio files.
5. Inspect code paths for locale selection and remote asset downloads.
6. Keep findings reproducible and distinguish confirmed facts from hypotheses.
