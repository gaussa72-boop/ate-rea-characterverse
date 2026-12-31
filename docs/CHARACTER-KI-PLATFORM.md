# CharacterVerse ↔ Astralis Character Registry

Status: preparation only; current creator still saves custom personas in browser-local storage unless a future authenticated registry adapter is implemented.

## Intended role
CharacterVerse is the character-authoring and lore source. The existing `/creator.html` and `POST /api/characters/generate` flow should produce the canonical profile fields described in `docs/CHARACTER-KI-PLATFORM.md`.

## Required next implementation
1. Add an owner-authenticated registry client; do not call the registry directly from an unauthenticated browser.
2. After generation, validate the structured persona and show a review screen.
3. On explicit Save, POST the profile to the registry; retain the returned stable persona UUID and version.
4. Gallery loads owner profiles from the registry; local storage is cache/offline draft only.
5. Keep original CharacterVerse lore/source references separate from generated prompt text.
6. Display destination availability: saved centrally, pending offline, or local draft.

## Mapping
- CharacterVerse ID → stable registry UUID (preserve current canonical IDs as aliases)
- Character lore → `origin` and `lore_version`
- Traits, values, goals, voice style, boundaries → `personality`
- Generated role instructions → `system_prompt`
- Gallery palette and visual preset → `avatar`

## Security and privacy
Only the authenticated owner may create or read profiles. Uploaded reference media must not be copied to the registry by default; store only approved asset references. Do not put API keys or service credentials in client JavaScript.

## Acceptance
A custom character saved once in CharacterVerse is visible in AUREALIS Mobile and ULTIMA Agent Intelligence with the same UUID, prompt version, avatar preset and voice metadata. This is not implemented by this document alone.
