# Voice Library — Human Voice References

Reusable library of real human voice recordings, harvested on 2026-12-26 from
local sources (HDD + Telegram downloads). Purpose: reference material for
voice cloning (e.g. XTTS zero-shot) and character voice design — NOT for
playing music or as BGM.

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
| `refs/ugm-male/` | `/media/gondrong/DATA/Unduhan/Gadjah Mada University.m4a` (+ takes 2, 4, 5; same event as `Unduhan/IMG_90xx.MOV` testimonial videos) | 95 s / 80 s / 92 s / 20 s | Indonesian | Male (visual check: man in maroon shirt on camera; self-intro "Aku lulusan UGM, Magister Ilmu Komputer") | Intro + event sharing about a chatbot ("Jetbot") demo | `clip_intro.wav` (12-30 s), `clip_sharing.wav` (30-60 s) = clean reference windows |
| `refs/memo-voice/` | `/media/gondrong/DATA/Unduhan/Telegram Desktop/10-16-2026 11.26.m4a` (voice memo, 19 min) | 18 m 48 s | Indonesian | unknown gender (meeting-style talk about app modules, PM role, startup teams; mentions "Budina", "Nuno") | Continuous flowing speech; good for cloning | `clip_01..03.wav` (60-150 s windows) = clean reference windows |

## Known gaps

- No verified female voice yet (needed for female characters). Sources to try:
  Telegram group media stats scan (see `py-lib/telegram_voice_harvest.py`),
  other chats, or record fresh reference.
- Telegram group "atur seplenger mungkin" (id 4403230237) fully scanned
  (61,576 messages): zero voice notes / audio / video notes.

## Tooling

- Transcription/verification: `whisper.cpp` at `/media/gondrong/DATA/Tools/whisper.cpp`
  (model `models/ggml-base.bin`), run via `build/bin/whisper-cli -l id -nt -np`.
- Telegram harvesting: `py-lib/telegram_voice_harvest.py` (run with the
  telethon-mcp venv python; supports `--stats` to count media kinds).