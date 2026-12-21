# Foundry Vox: Store Listing Draft and Launch Checklist

Draft written 2026-12-21. Nothing here is submitted. Every claim below matches
the current code: local generation, local storage, loopback only, no account.

## App Store Connect fields

- **Name (30 max):** Foundry Vox
- **Subtitle (30 max):** Private text to speech on Mac
- **Category:** Productivity (secondary: Utilities)
- **Price:** $14.99 one time (Rob confirms)
- **Age rating:** 4+
- **Privacy label:** Data Not Collected
- **Privacy Policy URL:** https://garblesnarff.github.io/foundry-vox/privacy-policy
- **Support URL:** https://garblesnarff.github.io/foundry-vox/support
- **Keywords (100 max):** tts,voice,narration,audiobook,voiceover,speech,offline,clone,podcast,read aloud,narrator

## Promotional text (170 max)

Turn any script into natural speech in seconds. Foundry Vox runs a modern neural voice model on your Mac. No account, no subscription, no cloud.

## Description

Foundry Vox turns your writing into natural, expressive speech, right on your Mac.

Paste a script, pick a voice and press Generate. The voice engine runs on Apple Silicon, so your text and audio stay on your computer. There is no account to create and no monthly fee.

WHAT YOU CAN DO
- Choose from 14 built-in voices, from a warm narrator to a noir detective.
- Clone a voice from a short, clean recording that you have the right to use.
- Nudge the mood with style direction.
- Work with long text, up to 50,000 characters per generation.
- Export to WAV (16, 24 or 32 bit) or AAC.
- Find past takes again in your local history.

PRIVATE BY DESIGN
- Speech is generated on your Mac, not on a server.
- Your scripts, voices and audio are stored only in your local app data.
- The app talks only to its own bundled engine on your Mac.

GOOD FOR
- Voiceovers for videos and tutorials
- Audiobook and podcast drafts
- Proofreading your writing by ear
- Game and story prototypes

REQUIREMENTS
- A Mac with Apple Silicon (M1 or later).
- The first generation after launch takes longer while the engine warms up.

Voice cloning is for voices you own or have permission to use.

Built by Hanson Foundry. Built with Llama. Voice model: TADA by Hume AI (MIT).

## Screenshots (capture from the signed App Store build)

Mac App Store size: 2880 x 1800 (or 1440 x 900). Use dark mode. Use only the
real review build, with no dev or mock-engine banners.

1. Main editor: a short script, "Warm Narrator" selected, waveform after a finished take. Caption: "Your script, spoken in seconds."
2. Voice picker open, showing the 14 built-in voices. Caption: "14 voices built in."
3. Clone flow: upload done, consent box ticked, quality rating shown. Caption: "Clone a voice from a short clip."
4. History list with several takes. Caption: "Every take, saved on your Mac."
5. Settings: Privacy section ("On-device", "Local app data only"). Caption: "No account. No cloud."
6. Export: format menu showing WAV and AAC. Caption: "Export WAV or AAC."

## Launch checklist

Done in the repo:
- [x] Voice-clone consent checkbox (App.tsx)
- [x] 14 preset voices approved in `docs/preset-asset-rights.json`
- [x] License texts bundled into the sidecar (`docs/licenses`)
- [x] "Built with Llama" shown in the app footer
- [x] MP3 export fails cleanly without ffmpeg (Core Audio has no MP3 encoder)

Needs the Mac (anyone with the Mac):
- [ ] Put the model files (HumeAI/tada-1b, HumeAI/tada-codec, meta-llama/Llama-3.2-1B tokenizer) in the folder that `FOUNDRY_VOX_MODELS_SOURCE_DIR` points to, then run `scripts/build-sidecar.sh`
- [ ] Run `docs/same-mac-clean-validation.md` with a fresh user account
- [ ] Test WAV and AAC export in the signed sandboxed build
- [ ] Capture the 6 screenshots above

Only Rob:
- [ ] Join the Apple Developer Program (yearly fee) and create the app record
- [ ] Sign, notarize and upload (`docs/app-store-runbook.md`)
- [ ] Turn on GitHub Pages for this repo (Settings > Pages > Deploy from a branch > `main`, folder `/docs`) after this PR merges. `docs/_config.yml` publishes only the home, privacy and support pages. Today the URLs do not load.
- [ ] Replace `support@example.com` in `docs/support.md` with a real support address
- [ ] Confirm the final price
- [ ] License call: TADA 1B is built on Llama 3.2 1B, so treat the model weights (not only the tokenizer) as covered by the Llama 3.2 Community License. Accept the license on Hugging Face to get the files, keep the "Built with Llama" notice, and keep the license text in the bundle.
- [ ] License call: ElevenLabs terms (updated 2026-10-09) say paid-plan output may be used commercially and you keep the rights, except for Beta services. Confirm Voice Design was not a Beta service when the clips were made (March 2026).
