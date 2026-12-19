# SharkChan English Investigation

A research and localization project for the Black Shark Shark Chan Android app.

## Goal

Determine whether the app already contains an English language option or English voice assets. If not, investigate a responsible, reversible path toward an English interface and (where feasible) English voice support.

## Target app

- Package: `com.blackshark.sharkman`
- Audited version: `5.0.388.20250331`
- Version code: `2050000388`
- Platform: Android
- App technology: Unity IL2CPP

## Current findings

- The APK contains an app-defined `LanguageSystem` with `Init`, `Refresh`, `SetLanguage`, `SetLang`, and `MatchLangCode` methods.
- The language-selection path reads Unity's `Application.systemLanguage`; the English enum case is confirmed in native code, but its exact resource string remains unresolved.
- `ChannalSystem` initializes its channel to `CN` (1); whether later code switches it to `OTHER` (2) is still under investigation.
- A live ADB check reports Android locale `en-US` while the observed app interface remains Chinese; both the top and bottom of the app's Settings screen show no language picker.
- Locale strings including `en-US`, `fa-IR`, `ja-JP`, and `zh-TW` occur in the binary. Their presence alone does not prove complete translated UI or voice support.
- Character 20001 contains a 28-record animation/action map, Chinese action/dialogue text, and 24 decoded WAV clips across two separate sound groups.
- The second sound group is named `sounds-tw`, but its spoken language has not yet been verified.
- The APK embeds character bundle files only for character ID `20001`; the main resource manifest references many other character bundles. The app has a resource manager with version-list and asset-bundle download logic, so some content is likely delivered remotely.
- A preliminary ID-preserving translation draft is available at [translations/character-20001-draft.md](translations/character-20001-draft.md).
- No English patch has been produced or tested.

Read [the audit notes](AUDIT.md), [the asset map](docs/asset-map.md), [the reverse-engineering findings](docs/reverse-engineering-findings.md), and the [language switch/channel analysis](docs/language-switch-analysis.md).

## Safety and preservation

- Keep the original APK unchanged and retain a separate backup.
- Do not publish the original APK, extracted proprietary audio, character art, or other copyrighted app assets in this repository.
- Do not accept privacy prompts or grant sensitive device permissions merely to investigate localization.
- Do not uninstall or replace the original app as part of testing without explicit approval.
- Any modified APK would have a different signature unless signed with the original developer's private key. Installing a differently signed build may require uninstalling the original, which risks app data.
- Prefer source-level analysis, text-only reports, and small reproducible inspection scripts.

## Repository contents

- `AUDIT.md`: APK metadata, confirmed findings, limitations, and next steps.
- `docs/asset-map.md`: observed Unity asset paths and unresolved questions.
- `docs/reverse-engineering-findings.md`: IL2CPP language system, character assets, and remote resource findings.
- `docs/language-switch-analysis.md`: English switch branch, CN channel default, and live-device correlation.
- `tools/`: future inspection scripts. Do not commit proprietary extracted assets.
- `translations/character-20001-draft.md`: preliminary English labels/dialogue mapped to the original action IDs; wording still needs review.

## Roadmap

1. Resolve the language-code mapping in the IL2CPP language-selection methods.
2. Identify how the resource updater selects and downloads language-specific bundles.
3. Catalogue user-facing strings with their context.
4. Verify the language of both voice groups and map clips to in-app events.
5. Decide whether a translation-only patch is feasible before considering voice replacement.
6. Test any changes separately from the original installation.

## Status

Reverse-engineering is underway. The language-selection system is confirmed, but English UI/voice completeness and a working patch are not yet verified.
