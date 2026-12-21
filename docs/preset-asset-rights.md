# Bundled Preset Asset Rights Worksheet

This sheet is the human-readable companion to the machine-checkable source of
truth in [`docs/preset-asset-rights.json`](/Users/rob/Claude/vox/docs/preset-asset-rights.json).

Current shipped preset inventory:

| Preset / asset | File path | Current status | Notes |
| --- | --- | --- | --- |
| Warm Narrator | `backend/app/presets/audio/warm-narrator.wav` | `approved` | ElevenLabs Voice Design output, paid Creator plan; rights owner Robert Hanson; approved 2026-03-16 |
| Bright Host | `backend/app/presets/audio/bright-host.wav` | `approved` | ElevenLabs Voice Design output, paid Creator plan; rights owner Robert Hanson; approved 2026-03-16 |
| Deep Anchor | `backend/app/presets/audio/deep-anchor.wav` | `approved` | ElevenLabs Voice Design output, paid Creator plan; rights owner Robert Hanson; approved 2026-03-16 |
| Gentle Reader | `backend/app/presets/audio/gentle-reader.wav` | `approved` | ElevenLabs Voice Design output, paid Creator plan; rights owner Robert Hanson; approved 2026-03-16 |
| Crisp Lecturer | `backend/app/presets/audio/crisp-lecturer.wav` | `approved` | ElevenLabs Voice Design output, paid Creator plan; rights owner Robert Hanson; approved 2026-03-16 |
| Velvet Evening | `backend/app/presets/audio/velvet-evening.wav` | `approved` | ElevenLabs Voice Design output, paid Creator plan; rights owner Robert Hanson; approved 2026-03-16 |
| Young Storyteller | `backend/app/presets/audio/young-storyteller.wav` | `approved` | ElevenLabs Voice Design output, paid Creator plan; rights owner Robert Hanson; approved 2026-03-16 |
| Wise Elder | `backend/app/presets/audio/wise-elder.wav` | `approved` | ElevenLabs Voice Design output, paid Creator plan; rights owner Robert Hanson; approved 2026-03-16 |
| News Anchor | `backend/app/presets/audio/news-anchor.wav` | `approved` | ElevenLabs Voice Design output, paid Creator plan; rights owner Robert Hanson; approved 2026-03-16 |
| Noir Detective | `backend/app/presets/audio/noir-detective.wav` | `approved` | ElevenLabs Voice Design output, paid Creator plan; rights owner Robert Hanson; approved 2026-03-16 |
| Cheerful Teacher | `backend/app/presets/audio/cheerful-teacher.wav` | `approved` | ElevenLabs Voice Design output, paid Creator plan; rights owner Robert Hanson; approved 2026-03-16 |
| Epic Trailer | `backend/app/presets/audio/epic-trailer.wav` | `approved` | ElevenLabs Voice Design output, paid Creator plan; rights owner Robert Hanson; approved 2026-03-16 |
| Soothing Guide | `backend/app/presets/audio/soothing-guide.wav` | `approved` | ElevenLabs Voice Design output, paid Creator plan; rights owner Robert Hanson; approved 2026-03-16 |
| Bold Commercial | `backend/app/presets/audio/bold-commercial.wav` | `approved` | ElevenLabs Voice Design output, paid Creator plan; rights owner Robert Hanson; approved 2026-03-16 |

## Verification

Use:

- `uv run --project backend python backend/verify_preset_assets.py`
- `uv run --project backend python backend/verify_preset_assets.py --strict`

`--strict` is the release gate. It fails unless every shipped preset asset is
fully approved.

## Submission rule

If any bundled preset/reference asset remains in `pending_replacement`,
`pending`, or any status other than `approved`, the App Store build is not ready
to upload.

