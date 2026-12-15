# Skydive Teardown

Reverse-engineering notes on **Skydive**, the voice-driven computer-control
feature in ChatGPT's macOS desktop app.

**Read the full report: [SKYDIVE-TEARDOWN.md](SKYDIVE-TEARDOWN.md)**

## What's here

Static analysis of the shipped binary — no decompilation, no runtime
observation. Everything is sourced from symbols, string literals, embedded
prompt fragments, SQL schema, and plist metadata, with the artifact hashes
recorded so the findings are reproducible.

## Headline findings

- Skydive is **not** a feature in the Electron app. It is a separate 18 MB
  native Swift app (`com.openai.sky.dive`) embedded at
  `ChatGPT.app/Contents/Resources/Skydive.app`.
- Transport is **WebRTC** (LiveKit): H.264 High video from ScreenCaptureKit +
  Opus 48 kHz stereo mic, signalled over
  `https+skydive-v1://chatgpt.com/realtime/sd`.
- The model emits a **streamed line-delimited text command DSL**, not JSON tool
  calls — because a line protocol is valid after every newline and can be parsed
  and executed mid-generation.
- Speed comes from removing the screenshot request/response boundary entirely:
  continuous media in, incrementally-parsed commands out, plus encoder warm-up,
  context compaction, and Fast/Fastest inference tiers.
- Cursor motion uses **logarithmic timing** calibrated at 600 points, tuned for
  being interruptible rather than for raw throughput.

## Artifact

| | |
|---|---|
| DMG | `Codex.dmg` (2026-12-14) |
| SHA-256 | `20d765122b356bd09d46cb6cd6fd2f980017e981bab7c0b29d45d4525c4b0c87` |
| Skydive | v26.1214.1002552, commit `9e02b9ab` |
| Binary SHA-256 | `1d88c39b3933e46e785f795099e91bcd0ac0dd39a18489d3a60d681844266493` |

Note: the older `sidekick/public/ChatGPT.dmg` is from July 2026 and contains no
Skydive code at all. Skydive ships via the Codex app channel.

## Scope

Static analysis only. No decompiler was available, so function bodies are
unread; the model is not pinned in the client (selection is server-side); and
the 17x/26x speed figures are vendor claims whose *mechanisms* I corroborated
but did not measure. Section 10 of the report lists every limit explicitly.
