# Voice Library — Human Voice References

Reusable library of real human voice recordings, harvested on 2026-12-26 from
local sources (HDD + Telegram downloads). Purpose: reference material for
voice cloning (e.g. XTTS zero-shot) and character voice design — NOT for
playing music or as BGM.

## Repository

Public repo: `jejakmasgondrong/libray-visual-sound` (GitHub, SSH alias
`github-jejakmasgondrong`). Only the recordings live here — the video project
itself is NOT uploaded (it stays local at
`/media/gondrong/DATA/Workspace/Video untuk ciyosat/`).

## Structure

```
voice-library/
  README.md          <- this index
  refs/
    <speaker-id>/    <- one folder per voice source
      <source>.wav   <- full source audio (24 kHz mono WAV, converted)
      clip_NN_*.wav  <- clean 18-30 s speech windows picked via transcript
  transcripts/       <- whisper.cpp (base model) transcripts of the sources
```

## Rules

- Convert sources to 24 kHz mono WAV before storing (cloning-friendly, small).
- Only keep `clip_*.wav` windows that contain continuous speech (verified
  against the transcript in `transcripts/`).
- Never store secrets here.
- When a new voice source is added: add a row to the index below, mark gender
  and verification status honestly (visual check or transcript self-intro only;
  if unverified, write `unknown`).

## Index

| Folder | Source (original path) | Duration | Language | Speaker / gender | Transcript notes | Cloning use |
|---|---|---|---|---|---|---|
| `refs/ugm-male/` | `/media/gondrong/DATA/Unduhan/Gadjah Mada University.m4a` (+ takes 2, 4, 5; same event as `Unduhan/IMG_90xx.MOV` testimonial videos) | 95 s / 80 s / 92 s / 20 s | Indonesian | Male (visual check: man in maroon shirt on camera; self-intro "Aku lulusan UGM, Magister Ilmu Komputer") | Intro + event sharing about a chatbot ("Jetbot") demo | `clip_intro.wav` (18 s) = PRIMARY reference (whisper-verified continuous self-intro speech); `clip_sharing.wav` (30 s) = WEAK (single fragment "Kalo kamu bisa nanti?", mostly ambient) |
| `refs/memo-voice/` | `/media/gondrong/DATA/Unduhan/Telegram Desktop/10-16-2026 11.26.m4a` (voice memo, 19 min) | 18 m 48 s | Indonesian | unknown gender (meeting-style talk about app modules, PM role, startup teams; mentions "Budina", "Nuno") | Continuous flowing speech; good for cloning | `clip_01..03.wav` (60-150 s windows) = clean reference windows |
| `refs/ugm-female/` | `/media/gondrong/DATA/Unduhan/Gadjah Mada University 5.m4a` (same UGM event, take 5) | 20 s | Indonesian | Female (verified: Gondrong listened 2026-12-26; single-speaker pattern — every line addresses "Pak", consistent with one female MC/host) | Fragmented short utterances (1-3 s per segment, whisper transcript timestamps); cleaned 2026-12-26 (highpass 80 Hz + afftdn denoise + loudnorm -16 LUFS) -> `ugm_take5_cleaned.wav` | candidate female reference — window cut pending Gondrong's listen of cleaned version |

## Cleaned versions (2026-12-26)

All source `.m4a` recordings were cleaned (read-only pass; originals in
`/media/gondrong/DATA/Unduhan/` untouched — verified by size) with the same
pipeline: `highpass=f=80, afftdn=nf=-35, lowpass=f=7600, loudnorm=I=-16:TP=-1.5`
-> 24 kHz mono WAV. Durations verified identical to originals.

- `refs/ugm-male/ugm_take_{1,2,3,4}_cleaned.wav`
- `refs/ugm-female/ugm_take5_cleaned.wav`
- `refs/memo-voice/memo_full_cleaned.wav`

## Original m4a masters (2026-12-26)

Small source `.m4a` originals are stored alongside their cleaned versions
(Gondrong's rule: include in git when not heavy; the 19-minute memo m4a
(~18 MB) is excluded — only its cleaned WAV is kept):

- `refs/ugm-male/Gadjah Mada University.m4a` (+ takes 2, 3, 4) — total ~2.6 MB
- `refs/ugm-female/Gadjah Mada University 5.m4a` — 165 KB (the 19 s take)

These are verbatim copies (byte size verified against `Unduhan/`); the files
in `Unduhan/` remain the laptop-side masters.

## Known gaps

- No verified female voice yet (needed for female characters). Sources to try:
  136 `.mp3` Documents found in the Telegram group scan (sampling in progress
  via `telegram_voice_harvest.py --doc-audio`), Common Voice id clips,
  other chats, or record fresh reference.
- Telegram group "atur seplenger mungkin" (id 4403230237) fully scanned
  (61,576 messages): zero voice notes / audio / video notes; 1,841 Documents
  (136 mp3, 226 webm, 1,182 webp, 36 tgs, 24 pdf, ...).

## Tooling

- Transcription/verification: `whisper.cpp` at `/media/gondrong/DATA/Tools/whisper.cpp`
  (model `models/ggml-base.bin`), run via `build/bin/whisper-cli -l id -nt -np`.
- Telegram harvesting: `py-lib/telegram_voice_harvest.py` (run with the
  telethon-mcp venv python; supports `--stats`, `--doc-names`, `--doc-audio N`).
- Engine compatibility (2026-12-26): Coqui XTTS-v2 does NOT support Indonesian
  (supported: en/es/fr/de/it/pt/pl/tr/ru/nl/cs/ar/zh-cn/hu/ko/ja/hi). Primary
  candidate for id + zero-shot cloning: `Nugrozz/CosyVoice2-0.5B-id` (HF,
  Apache-2.0). XTTS fallback hack: `--lang en`/`--lang pt` on id text
  (quality unverified).