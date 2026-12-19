# Unity Asset Map

This document records paths observed and decoded during the read-only APK inspection. It is an index of clues, not a complete inventory.

## General layout

- `assets/index`: Unity asset/bundle index observed in the APK.
- `assets/pro/pro.manifest`: manifest associated with the `pro` asset collection.
- `assets/pro/character/`: character-specific resources.
- `assets/heisha/`: assets associated with the Heisha character/app experience.
- `assets/sounds/`: additional sound resources.

## Character 20001

Observed directory:

`assets/pro/character/20001/`

Notable entries:

- `cfg/20001`: Unity TextAsset containing 28 action records, IDs 1001-1028. Each record maps animation IDs/names, audio IDs/names where present, trigger type, touch collider, Chinese action label, and context remark.
- `config/20001_info`: Unity TextAsset grouping action IDs into categories.
- `sounds/`: 16 AudioClip bundles with names such as `a-ssj-sound-10`, `a-ssj-sound-11`.
- `sounds-tw/`: 8 AudioClip bundles with names such as `v-ssj-10`, `v-ssj-20`.
- `heisha.manifest`: Unity asset manifest referencing the character prefab.

The meaning of the folder suffix `-tw` and the spoken language of either folder remain unverified. The two audio groups have different channel formats (stereo versus mono) and some clips have matching or near-matching durations, but those facts do not identify the spoken language.

## Heisha-related assets

Observed paths:

- `assets/heisha/heisha.unity.actionsound.json`
- `assets/heisha/music.mp3`
- `assets/heisha/voice_alarmclock_sound_1.mp3`
- `assets/heisha/voice_alarmclock_sound_2.wav`

The action-sound JSON contains Chinese action titles and dialogue text for a subset of action IDs. Cross-reference it with `cfg/20001` before changing any text or audio references.

## Other character resources

The APK contains 54 paths under `assets/pro/character/`, all for character ID `20001`. The `assets/pro/pro.manifest` references bundles for additional character IDs, but those bundles are not embedded in the inspected APK. The IL2CPP resource manager includes version-list and asset-bundle download/cache methods, so additional character content is likely loaded through the resource updater.

## Rules for future asset work

- Record original APK path, SHA-256, and app version for every audit.
- Keep proprietary audio and image files outside Git.
- Store only filenames, metadata, hashes, and short factual descriptions in this repository unless redistribution rights are established.
- Do not rename or replace assets until their references and runtime behavior are understood.
- Maintain a mapping table with columns for asset path, character, event/action, language (verified/unverified), duration, and evidence.
