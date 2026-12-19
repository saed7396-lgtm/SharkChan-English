# Unity Asset Map

This document records paths observed during the initial read-only APK inspection. It is an index of clues, not a complete inventory.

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
- `sounds/`: audio files with names such as `a-ssj-sound-10` and `a-ssj-sound-11`.
- `sounds-tw/`: audio files with names such as `v-ssj-10` and `v-ssj-20`.
- `config/20001_info.manifest`: manifest referencing character information configuration.
- `heisha.manifest`: Unity asset manifest.

The meaning of the folder suffix `-tw` and the spoken language of either folder remain unverified.

## Heisha-related assets

Observed paths:
- `assets/heisha/heisha.unity.actionsound.json`
- `assets/heisha/music.mp3`
- `assets/heisha/voice_alarmclock_sound_1.mp3`
- `assets/heisha/voice_alarmclock_sound_2.wav`

The action-sound JSON should be decoded with correct Unicode handling and cross-referenced against Unity asset names before drawing conclusions.

## Rules for future asset work

- Record original APK path, SHA-256, and app version for every audit.
- Keep proprietary audio and image files outside Git.
- Store only filenames, metadata, hashes, and short factual descriptions in this repository unless redistribution rights are established.
- Do not rename or replace assets until their references and runtime behavior are understood.
- Maintain a mapping table with columns for asset path, character, event/action, language (verified/unverified), duration, and evidence.
