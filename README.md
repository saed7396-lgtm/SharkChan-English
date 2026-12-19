# SharkChan English Investigation

A research and localization project for the Black Shark Shark Chan Android app.

## Goal

Determine whether the app already contains an English language option or English voice assets. If not, investigate a responsible, reversible path toward an English interface and (where feasible) English voice support.

## Target app

- Package: `com.blackshark.sharkman`
- Audited version: `5.0.388.20250331`
- Version code: `2050000388`
- Platform: Android
- App technology: Unity-based (observed from APK asset layout)

## Current findings

- No obvious English setting or English language resource pack has been identified in the APK inspection completed so far.
- No ordinary Android `values-en` resource directory was found.
- The app contains Unity asset bundles and character-specific audio directories.
- One inspected character asset directory contains both `sounds/` and `sounds-tw/`. The latter appears to be a regional voice variant, but its exact language/content has not yet been verified by listening or decoding.
- No English voice pack has been confirmed.
- The inspection is incomplete. In particular, Unity bundle contents, all audio clips, runtime language selection, and server-side configuration have not been exhaustively analysed.

Read [the audit notes](AUDIT.md) and [the asset map](docs/asset-map.md) for details.

## Safety and preservation

- Keep the original APK unchanged and retain a separate backup.
- Do not publish the original APK, extracted proprietary audio, character art, or other copyrighted app assets in this repository.
- Do not accept privacy prompts or grant sensitive device permissions merely to investigate localization.
- Do not uninstall or replace the original app as part of testing without explicit approval.
- Any modified APK would have a different signature unless signed with the original developer's private key. Installing a differently signed build may require uninstalling the original, which risks app data.
- Prefer source-level analysis, text-only reports, and small reproducible inspection scripts.

## Repository contents

- `AUDIT.md`: known APK metadata, findings, limitations, and next steps.
- `docs/asset-map.md`: observed Unity asset paths and unresolved questions.
- `tools/`: future inspection scripts. Do not commit proprietary extracted assets.
- `translations/`: future source-string and English translation files, once strings are extracted and verified.

## Roadmap

1. Finish a read-only inventory of the APK and Unity bundles.
2. Identify the app's language-selection mechanism, if one exists.
3. Extract and catalogue user-facing Chinese strings with their context.
4. Verify voice asset languages and map clips to in-app events.
5. Decide whether a translation-only overlay/patch is feasible before considering audio replacement.
6. Test any changes separately from the original installation.

## Status

Investigation in progress. No English patch or English voice pack has been produced or verified yet.
