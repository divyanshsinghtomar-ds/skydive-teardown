# Skydive: A Reverse-Engineering Teardown

**Target:** ChatGPT's Skydive — voice-driven computer control, macOS
**Method:** static analysis of the shipped binary
**Date:** 2026-12-15

---

## 0. Scope and provenance

Everything below comes from artifacts I actually downloaded and inspected. No
speculation is presented as fact; where I infer, I say so.

| Item | Value |
|---|---|
| Artifact | `Codex.dmg` (contains today's ChatGPT desktop app) |
| URL | `https://persistent.oaistatic.com/codex-app-prod/Codex.dmg` |
| Downloaded | 2026-12-15, last-modified header `Mon, 14 Dec 2026 16:47:57 GMT` |
| DMG SHA-256 | `20d765122b356bd09d46cb6cd6fd2f980017e981bab7c0b29d45d4525c4b0c87` |
| App bundle id | `com.openai.codex` v`26.1212.32238` (build `41890`) |
| Skydive bundle id | `com.openai.sky.dive` v`26.1214.1002552` |
| Skydive commit | `9e02b9abfd07fe04508ab8e1376fb203496cfede` |
| Skydive binary SHA-256 | `1d88c39b3933e46e785f795099e91bcd0ac0dd39a18489d3a60d681844266493` |
| Skydive binary | Mach-O 64-bit **arm64** executable, 18,304,080 bytes |

An important correction to note up front: the older DMG at
`persistent.oaistatic.com/sidekick/public/ChatGPT.dmg` is from **July 9, 2026**
and contains **zero** references to Skydive. Skydive shipped in the December 14,
2026 build, which is distributed through the Codex app channel. Anyone
reverse-engineering this from the "ChatGPT.dmg" URL is looking at a seven-month-old
binary and will find nothing.

### Layout inside the app

Skydive is not a feature bolted onto the Electron app. It is a **separate native
Swift app** embedded at:

```
ChatGPT.app/Contents/Resources/Skydive.app
  Contents/MacOS/Skydive                     18 MB Swift binary
  Contents/SharedSupport/SkydiveHelper.app   XPC/LaunchAgent helper
  Contents/Library/LaunchAgents/SkydiveHelper.plist
  Contents/Frameworks/LiveKitWebRTC.framework  12 MB  ← the realtime transport
  Contents/Resources/Skydive_Skydive.bundle    sounds, shaders, onboarding media
  Contents/Resources/Package_SkyPermissions.bundle
```

Two other pieces sit alongside it:

```
ChatGPT.app/Contents/Resources/cua_node/lib/node_modules/@oai/sky   v0.8.6
  Codex Computer Use.app   (SkyComputerUseService, CUALockScreenGuardian, ...)
  docs/                    full TypeScript API contracts + agent skills
```

The `@oai/sky` package is the **Computer Use** client library — the `sky.click()`
/ `sky.get_app_state()` API surface. Skydive and Computer Use share infrastructure
but are distinct products with different design centres. Skydive owns the realtime
voice loop; `@oai/sky` owns the accessibility-tree automation primitives.

---

## 1. The one-paragraph answer

Skydive is a native Swift macOS app that opens two WebRTC tracks to an OpenAI
realtime endpoint (`https://chatgpt.com/realtime/sd`, schema `skydive_v1`) — one
H.264 screen video track captured via ScreenCaptureKit, one Opus 48 kHz stereo
microphone track. A model (GPT-6.1 Terra per launch coverage) receives a
continuous stream rather than discrete screenshots and returns a streamed
line-oriented **command DSL** (`move X,Y`, `click`, `scrollDY`, `label X,Y : TEXT`).
The client parses and executes that DSL incrementally while the model is still
emitting, injecting events through CGEvent / IOHIDPostEvent under Accessibility
permission. Speed comes from removing the request/response round trip: continuous
media in, incrementally-parsed commands out, speculative pre-warming, and
client-side pacing that throttles the pointer just enough to stay steerable.

---

## 2. Transport: how the audio and video actually travel

### 2.1 It is WebRTC, not a websocket-and-poll design

The binary links `LiveKitWebRTC.framework` and
`libwebrtc-audio-processing-2.1.dylib`, and exports the full LiveKit Swift surface:

```
VoiceRendererLiveKit          Transceiver.WebRTCVideoView
VoiceWebRTCAudioSessionConfigurator   WebRTCTransceiverRuntime
WebRTCManagedTransceiverRuntimeAudioBackend
WebrtcStatsPollingIntervalMs
```

Strings confirm the negotiation targets exactly one codec pair:

```
Cannot negotiate Opus and H.264.
LKRTCVideoEncoderH264 / LKRTCVideoFrameBuffer / LKRTCI420Buffer
_AVVideoCodecTypeH264
_kVTProfileLevel_H264_HighAutoLevel
CMVideoFormatDescriptionCreateFromH264ParameterSets
Skydive audio requires 48 kHz stereo PCM.
```

So: **H.264 High profile video** and **Opus at 48 kHz stereo**. Opus packetization is
tunable (`skydive.opusPacketMilliseconds`) — short packets trade bitrate overhead for
latency, which is the correct trade for an interactive loop.

### 2.2 The signaling handshake

```
https+skydive-v1://chatgpt.com/realtime/sd     ← custom scheme, v1 protocol
/backend-api/conversation/voice/skydive/feedback/complete
```

The connection sequence is visible in the error strings, and it is worth reading as
a timeline because each step is a latency contributor:

```
Cannot create a WebRTC peer connection.
Cannot add WebRTC media tracks.
Cannot create the Transceiver data channel.
Missing the local WebRTC offer.
Timed out gathering WebRTC candidates.
Timed out opening the Transceiver data channel.
Skydive disconnected during the WebRTC handshake.
Timed out waiting for Skydive session.created.
Skydive session.created did not match the WebRTC answer.
```

And the transport restrictions are explicit:

```
WebRTC-ForceDtls13/Enabled/
WebRTC-IceHandshakeDtls/Enabled/
WebRTC-Sctp-Snap/Enabled/
WebRTC-Pacer-PadInSilence/Enabled/
WebRTC-Bwe-ProbingBehavior/min_packet_size:0/
WebRTC-ProbingScreenshareBwe/2.0,2875,80,40,-60,3/
```

`WebRTC-ProbingScreenshareBwe` is the screen-share bandwidth estimator with tuned
probing parameters — they are pre-tuning the congestion control for a screencast
workload, not a video-call workload. `PadInSilence` keeps the pacer active during
silence so bandwidth estimates don't collapse when you stop talking and then
penalise you the moment you speak again.

### 2.3 Two channels, two jobs

Data flows over **both** a media path and a data channel:

- **Media tracks** (H.264 video, Opus audio) carry the continuous input.
- **Data channel** carries control: `session.created`, command acknowledgements,
  telemetry, and the JSON line `{"type":"audio_clear"}`.

The v1 protocol envelope is JSON, capped hard:

```
Skydive event exceeds 65,536 bytes.
Skydive event does not match the v1 protocol.
Skydive event contains invalid JSON.
```

Known event types from the wire schema:

```
computer.commands          computer.command.results
computer.command.results   computer.input.nack
computer.label.updated     computer.inspect.started
computer.safety.started    computer.safety.finished
input.text.append          tool.result.submit
telemetry.report           skydive_v1_event
```

Note `computer.input.nack` — the server can reject an input frame, and the client
has explicit handling for it (`Unexpected Skydive input receipt`,
`advertisedNackTimes`). That is backpressure in the inbound direction.

---

## 3. The input pipeline: screen → model

### 3.1 Capture

ScreenCaptureKit, confirmed by direct symbol references:

```
_OBJC_CLASS_$_SCStream            _OBJC_CLASS_$_SCContentFilter
_OBJC_CLASS_$_SCStreamConfiguration   _OBJC_CLASS_$_SCShareableContent
_OBJC_CLASS_$_SCScreenshotManager  addStreamOutput:type:sampleHandlerQueue:error:
```

Types: `SkydiveTransceiver.ExternalScreenEncoder`,
`PreparedScreenEncoder`, `ExternalScreenEncoderFactory`, `WarmupPicture`,
`FrameMetadata`, `DisplayFrameFence`.

Three capture modes exist, visible in the frame-source enum:

```
SkydiveTransceiver.ExternalScreenFrame    ← real external display capture
DesktopCapture.H264AnnexBSamples          ← already-encoded H.264
Raw media requires local display capture.
```

### 3.2 Encoding

`VTCompressionSession` with `_kVTProfileLevel_H264_HighAutoLevel`, plus explicit
real-time hints that matter:

```
_kVTCompressionPropertyKey_RealTime          = true
_kVTCompressionPropertyKey_MaximumRealTimeFrameRate
Set maximum video frame rate
```

`RealTime = true` tells VideoToolbox to prefer latency over compression efficiency —
it will drop quality before it will buffer. That single flag is one of the biggest
latency decisions in the app.

Quality is adaptive and the failure mode is user-visible:

```
Local video encoding cannot keep up. Choose a lower FPS.
This resolution is too big for video. Choose a smaller scale.
Capture size is too large
```

### 3.3 The multi-display model — and why it matters for speed

This is the most interesting design decision I found. The model does **not** get a
single screenshot of one window. It gets a **composited virtual desktop**: one large
view plus thumbnails of every display, laid out in a fixed order.

From the embedded prompt text:

```
Display IDs in thumbnail order (left,top,right,bottom in desktop points):
. Coordinates are pixels in the image.
Active view at top left (
The large view follows the mouse by default. The red thumbnail outline marks the
mouse's display. The user may be looking elsewhere. Peek to find relevant windows.
Thumbnails may be stale or gray. Click a thumbnail (moveX,Y then click) to peek.
Wait for a fresh picture. Peek or draw without moving the mouse. When you start
working on another display, move the mouse there with moveX,Y inside the large view.
Drawings persist per display. Do not mention this internal view to the user.
```

This is a deliberate bandwidth/latency strategy. Instead of streaming N full-resolution
displays, they stream **one full-resolution active view plus cheap low-res thumbnails**,
and let the model *choose* to promote a display by clicking its thumbnail. Most of the
time the user is looking at one screen; the thumbnails cost almost nothing and preserve
the ability to notice that something happened elsewhere.

Coordinates are **picture pixels**, normalised at the boundary:

```
Use picture coordinates. 100 picture pixels span <N> desktop points.
```

So the model reasons in image space and the client converts to desktop points. The
model never has to know the display's backing scale factor.

### 3.4 Frame metadata injected into the prompt

Every frame carries a telemetry header the model sees. This is how the model knows
*when* it is, not just *what* it sees:

```
Date: {date}
Time: {time}
Monotonic time: {monotonic_s}
Frame time: {frame_time}
Round-trip time: {rtt_s}
Held modifiers: {modifiers}
Confirmed commands:
{recent_commands}
```

`Confirmed commands` is the feedback loop — the model is told which of its own
commands actually landed. Combined with this line, seen on re-anchor after a display
change:

```
Earlier commands may already have taken effect. Use this picture to decide what to
do next. Do not repeat those actions blindly.
```

...you get a model that is explicitly designed to *not* re-do work after a frame
arrives. That is a latency *and* correctness win: no redundant clicks.

---

## 4. The output pipeline: model → OS

### 4.1 The command language

Skydive does not emit tool-call JSON per action. It emits **newline-delimited text
commands**, parsed incrementally. The grammar is recoverable from the validator
strings:

```
move X,Y [SPEED]              relative offsets via + or -
click [left|right|middle]     clickCount, modifiers supported
scrollDY or scrollDY,DX       integer pixels
drag                          with waypoints
key_hold / key_release        symbolic hotkeys
release                       takes no arguments; clears all holds
text                          literal characters
sleep / sleepMILLISECONDS
wait TIMESTAMP                monotonic seconds
confirm MILLISECONDS X,Y      local only
```

Drawing primitives (annotations rendered *into* the video the user sees):

```
label X,Y [COLOR] [style STYLE | size N] [font "NAME"] [emphasized] [id NAME] : TEXT
line X1,Y1,X2,Y2     [COLOR] [stroke COLOR] [width N] [id NAME]
rect X1,Y1,X2,Y2     [COLOR] [fill COLOR] [stroke COLOR] [width N] [id NAME]
circle CX,CY,R       [COLOR] [fill COLOR] [stroke COLOR] [width N] [id NAME]
arc CX,CY,R,START,END
polyline X1,Y1 X2,Y2 ...
platter X1,Y1,X2,Y2  [tint COLOR] [radius N] [id NAME]
```

Plus a separate ink DSL (`pen2`/`pen4`/`pen6`, `bg`, `selection copy/cut/paste`,
`text1`), which is the freehand-drawing surface.

**Why a text DSL instead of JSON tool calls?** Because it streams. A JSON array is
only valid once closed; a line-oriented DSL is valid after every newline. The parser
is named `streaming_parser` in the binary, and the client executes commands as they
are recognised. That is the structural reason Skydive "can start clicking, typing, or
scrolling while you're still talking."

### 4.2 Event injection — three backends

The app can inject via three distinct mechanisms, selectable in
`Settings → Developer → Model & Input`:

```
CGEvent               CGEventCreateMouseEvent / CGEventCreateKeyboardEvent
                      CGEventCreateScrollWheelEvent2
                      cgEventPointerLock
IOHIDPostEvent        ioHIDPostEvent, IOHIDManager, IOHIDSystem
                      "IOHIDPostEvent + HID Manager"
CGEvent (Pointer Lock)
```

`IOHIDPostEvent` is the lower-level path — it posts into the HID event stream, which
matters for games and for apps that ignore synthetic CGEvents. Pointer Lock support
means the model can drive relative-motion apps. This is not a toy automation layer;
it has a genuine low-level fallback.

### 4.3 Cursor motion: logarithmic timing

This is the single best-engineering detail in the product. From
`DesktopControl/ClickPacing.swift`, the prompt text reads:

```
The Cursor speed preset at session start is <preset>. Use move X,Y [SPEED]. Omit SPEED
to use the current preset. Balanced and deliberate use <N> desktop points per second.
Ordinary moves on a local capture target use logarithmic timing calibrated to those
rates at 600 points. Fast moves immediately.

Specify SPEED to override the preset with a finite rate of at least 1 desktop point
per second. Timed moves with an explicit SPEED use distance divided by speed. Ordinary
pointer moves at rates above <N> points per second move immediately.
```

Three presets exist: `deliberate`, `balanced`, `fast`.

Read that again. Ordinary moves are timed **logarithmically**, calibrated at 600
points. A short move (a button 40 px away) is *slower per pixel* than a long move
(across the screen). That is not an accident — it mirrors human motor control
(Fitts's law: movement time grows with log of distance/width). The result is a cursor
that looks and feels hand-driven rather than teleporting, which is precisely what makes
it *steerable*: the user has time to see where it is going and interrupt.

And the escape hatch is explicit: above a threshold rate, moves "immediately" —
because for a drag in a game you need to not be interpolated.

### 4.4 Interruption and steering

The control model is implemented as a priority inversion the user can always win:

```
Move your mouse or start typing in another app to take over.
Skydive can resume when you pause.
Commands interrupted for launcher steering.
Blocked or interrupted by user input.
Escape pressed twice          ← stop
Stop shortcut pressed
The rest of the affected reply was skipped. All held keys, modifiers,
and mouse buttons were released.
```

That last string is the important safety property: interrupting mid-command **releases
all held state**. If the model was mid-drag or holding Shift, an interrupt does not
leave the system in a wedged state. There are dedicated types for this:
`UserInputInterruption`, `PhysicalInputMonitor`, `LocalInputStatistics`,
`releaseInputForComposerPause()`.

---

## 5. Why it is fast — the actual mechanisms

Ranked by how much I believe each contributes, based on what the binary shows.

### 5.1 Continuous streaming instead of screenshot round-trips (dominant)

The old Computer Use loop is: screenshot → send → wait for model → parse tool call →
act → screenshot again. Each cycle costs a full network round trip, and the model is
blind between cycles.

Skydive's loop is: H.264 frames flow continuously → model emits commands → client
executes → frames continue. There is no request/response boundary for the *observation*
channel at all. Launch coverage puts this at **~17× faster in Default mode, up to 26×
in Fastest**, attributed to GPT-6.1 Terra "processing a continuous stream of desktop
activity rather than relying on individual screenshots." The binary corroborates the
mechanism completely; the specific multipliers are the vendor's numbers, not mine.

The timestamp instrumentation shows they measure this precisely. These are real
metric names from the binary:

```
input_video_capture_ntp_ms   →  capture_to_ready_ms
engine_request_start_ts      →  engine_first_token_received_ts
input_frame_received_ts      →  input_frame_enqueued_ts → input_frame_injected_ts
capture_to_first_accepted_token_ms
prompt_send_to_first_accepted_token_ms
send_to_first_token_ms       video_queue_to_send_ms
injected_to_completed_ms     received_to_completed_ms
polling_for_input_frame_ms
offer_to_data_channel_open_ms  data_channel_open_to_session_created_ms
```

They are instrumenting the pipeline at every hop, with NTP-anchored capture timestamps
and WebRTC frame timestamps (`webrtc_frame_timestamp_ns`,
`estimated_video_capture_ntp_ms`, `capture_ntp_estimate_basis`). The last one is subtle:
they estimate when a frame was *actually captured* by correlating the client wall clock
with the WebRTC frame timestamp, because the encoder pipeline adds unknown delay. That
is the work of a team that is actively hunting latency, not guessing at it.

### 5.2 Incremental parsing and execution (large)

Line-oriented DSL + `streaming_parser` means the first `move` executes while the model
is still generating the `click` on the next line. Speculative execution is measured
too — `speculation_step_count`, `proposals`, `extraAccepted`, `observedSpeculation`.

### 5.3 Fast / Fastest model speeds (large, and paid for)

Two speed tiers, gated by plan:

| Tier | Availability | Effect |
|---|---|---|
| Default | Pro 100 / 200 / 500, Business Premium | baseline |
| Fastest | **Pro 500 only** | up to 26× vs old computer-use baseline |

Separately, the platform-wide **Fast** and **Ultrafast** token modes exist — Ultrafast
is up to **4.5×** Standard on GPT-6.2 Astra/Sol, and GPT-6 Astra reaches **8×** in
Codex. These use priority inference capacity and burn allowance faster. Ultrafast is a
separate permission, off by default in Enterprise.

### 5.4 Warm-up and pre-connection (moderate)

```
WarmupPicture            warmupIdle → warmupRequested → warmupEncoding → warmupSent
PreparedScreenEncoder    PrepareH264
ready_at_submit / ready_at_speech
submit_to_first_frame_ms / submit_to_first_action_ms
speech_to_first_frame_ms / speech_to_first_action_ms
```

"Ready at submit" and "ready at speech" as distinct booleans mean they measure whether
the pipeline was already warm *before* you asked. A warmup picture is encoded and sent
ahead of time so the first real frame is not the first keyframe. `PrepareH264` suggests
encoder session pre-initialisation, avoiding VideoToolbox cold-start on the critical path.

### 5.5 Context compaction (moderate; a throughput trick)

```
compaction_count          skydive.contextWindow
contextResetPercent       ContextWindowHistory
lastContextReset          . Use its numeric ID after compaction.
```

A bounded context window with compaction means every turn is processed against a
predictable token count. Long-running sessions do not degrade into slow, expensive
prompts. This is a latency-stability mechanism as much as a cost one.

### 5.6 Deliberate pacing (not a speed win — a *perceived* speed win)

Counter-intuitively, the mouse speed throttle makes Skydive feel faster. A cursor that
teleports is unnerving and impossible to interrupt; a cursor that moves at a
human-plausible rate with logarithmic easing reads as confident and controlled. The
`Mouse speed` setting exists so users can *slow it down further* to give themselves
more time to steer. They are trading raw throughput for trust, deliberately.

---

## 6. Architecture, in one diagram

```
   ┌─────────────────────── Skydive.app (native Swift, arm64) ───────────────────────┐
   │                                                                                │
   │  ScreenCaptureKit ──► VTCompressionSession (H.264 High, RealTime=true)          │
   │        │                        │                                              │
   │  multi-display composite       │  H.264 track                                  │
   │  (large view + thumbnails)     │                                              │
   │                                ▼                                              │
   │  Microphone ──► Opus 48k stereo ──► LiveKitWebRTC ──► wss chatgpt.com/realtime/sd
   │                                          │                    (skydive_v1)     │
   │                                          │  data channel ◄──────┐              │
   │                                          ▼                      │              │
   │                              streaming_parser ◄─────────────────┘              │
   │                                    │                                           │
   │                    ┌───────────────┼───────────────┐                           │
   │                    ▼               ▼               ▼                           │
   │              DesktopInput    VirtualInput     Ink/Drawing                      │
   │              CGEvent         IOHIDPostEvent   Metal renderer                   │
   │              + ClickPacing (log timing)       → composited into video          │
   │                    │                                                           │
   │                    ▼                                                           │
   │             macOS Accessibility  →  target app                                  │
   │                                                                                │
   │  Telemetry: NTP-anchored capture→token→inject→complete at every hop             │
   └────────────────────────────────────────────────────────────────────────────────┘
```

Note the loop back: **drawings are composited into the video stream the model sees**,
which is why annotations persist and why the model can reference its own past
annotations. `Library/Logs/Skydive/Drawing`, `DrawingFrameDecoder`,
`SubmissionShadow` all point at a render-into-stream design.

---

## 7. Permission and safety model

### 7.1 TCC surface

```
TCC_ScreenRecording   → "Skydive looks at your screen to help you use your Mac."
TCC_Accessibility     → control input injection
TCC_Microphone        → "Skydive uses your mic so you can control your Mac with your voice."
```

`--skydive-after-tcc-restart` and `skydive.pendingScreenPermissionRestart` exist because
macOS requires a relaunch after Screen Recording is granted. `_CGPreflightScreenCaptureAccess`
/ `_CGRequestScreenCaptureAccess` are used for the pre-flight check.

### 7.2 Safety gating

The model's actions can be intercepted server-side:

```
Action blocked by auto-review
Checking this action for safety
Task stopped for safety
computer.safety.started / computer.safety.finished
Send approval for this action immediately
A review is pending. Click or press a key when ready, or use confirm cancel to dismiss it.
The review is still in progress. Check the next picture.
```

So there is an auto-review pass on sensitive actions with an explicit pending state,
and the model is told to wait rather than retry. `confirm cancel` dismisses it.

### 7.3 The helper and locked use

```
com.openai.sky.dive.agent        LaunchAgent, RunAtLoad, KeepAlive on non-success
                                 MachServices: com.openai.sky.dive.agent
```

The Computer Use side installs an Apple **authorization plug-in**
(`CodexComputerUseAuthorizationPlugin`) to support locked use, with
`CUALockScreenGuardian` monitoring. Documented behaviour: cover all displays,
temporarily unlock for a trusted turn only, relock on detected local input. The
plugin is signature-pinned — the app verifies
`identifier "com.openai.sky.dive" and certificate leaf[subject.OU] = "2DC432GLL2"`.

The app's Info.plist declares its own capabilities:

```
SkydiveSupportsBackgroundLaunch   SkydiveSupportsHostReturn
SkydiveSupportsSettingsHelper     SkydiveSupportsWorkspaceLaunch
```

These are feature flags the Electron host reads before deciding how to launch
the companion — including "handoff", where a running Skydive is handed a new
socket and token rather than restarted (avoiding a cold start on every update).

---

## 8. Data model and persistence

SQLite, at `~/Library/.../skydive.sqlite3`. Recovered schema fragments:

```sql
CREATE TABLE context_windows (...);
CREATE INDEX context_windows_in_session ON context_windows(run_id,cursor,window_id);
CREATE INDEX history_order ON history_entries(run_id,window_id,position,batch_order,cursor);
  item_id TEXT NOT NULL, item_number INTEGER NOT NULL
    CHECK(item_number BETWEEN 1 AND 999999),
  media_type TEXT NOT NULL,
    byte_count INTEGER NOT NULL CHECK(byte_count BETWEEN 1 AND 8388608)
```

Limits are enforced in schema, not just in code: **8 MiB per attachment**, 999999 items
per run. Task snapshots are separately capped:

```
The Skydive task snapshot exceeds the 7 MiB limit.
Input exceeds maximum size of
```

Attachments are chunked with an update protocol (`update_id`, `base_revision`,
`upsert_tasks`, `delete_task_ids`, `upsert_files`, ...) — optimistic concurrency with
revision checks, which is what lets the client and server both edit task state without
clobbering each other.

`ciphertext`, `owner_task_id`, `referenced_task_ids` in the same schema indicate
encrypted-at-rest memory and a task graph. Memory config is tunable via
`skydive.notesPerTask`, `skydive.wordsPerNote`, `skydive.permanentMemoryWords`.

---

## 9. What surprised me

1. **It's a separate app.** I expected a mode inside Electron. It is an 18 MB native
   Swift binary with its own bundle ID, its own LaunchAgent, and a handoff protocol for
   updates. That is a significant investment, and it buys them direct ScreenCaptureKit
   and VideoToolbox access without crossing a JS boundary.

2. **The DSL is text, not JSON.** Every instinct says "use tool calls." They chose a
   line protocol specifically so it could be parsed and executed mid-stream. The
   constraint drove the design.

3. **Logarithmic cursor timing.** Genuinely thoughtful. It optimises for *being
   interruptible* rather than for raw speed, and then calls that speed.

4. **Multi-display compositing with model-driven promotion.** Streaming thumbnails and
   letting the model click to promote a display is an elegant answer to "N monitors,
   one stream."

5. **The instrumentation is obsessive.** NTP-anchored capture timestamps, WebRTC
   frame-timestamp correlation to estimate true capture time, per-hop millisecond
   counters, and a `Connection trace` with an explicit evidence budget. This is a team
   with a latency SLO and a dashboard.

6. **Speculative execution is measured.** `speculation_step_count` plus
   `extraAccepted` implies they predict and pre-execute, then reconcile. I cannot see
   the prediction policy from strings alone — this is the one area where I would need
   dynamic analysis to say more.

---

## 10. Limits of this analysis, honestly

This is **static** analysis of a stripped Swift binary. Specifically:

- **No decompilation was run.** Ghidra/IDA/Hopper were not available on this host, so
  function bodies are unread. Everything above comes from symbols, string literals,
  embedded prompt text, SQL schema, and plist metadata.
- **Swift symbols are mangled** but demangleable (`$s16ChatGPTSkybridge...`); I read the
  type and member names rather than the implementations.
- **The system prompt is not fully recoverable.** It is assembled at runtime from
  fragments (`User's custom instructions:`, the display header, the cursor-motion
  section, the drawing grammar). I recovered the fragments and the template hash
  (`system_prompt_template_sha256`) but not the assembled whole — the ordering logic is
  in code I did not read.
- **The model is not pinned in the client.** The binary contains no `terra`/`astra`
  model strings; model selection and reasoning effort are server-side. The GPT-6.1 Terra
  attribution is from launch coverage, not from the binary.
- **The 17×/26× numbers are vendor claims.** I confirmed the *mechanism* that would
  produce large speedups; I did not measure them.
- **No runtime observation.** I did not execute the app (it is arm64 macOS; this host
  is x86-64 Linux). All timing behaviour is inferred from instrumentation names and
  prompt text, not observed.

The one thing I would do next with a Mac: attach to a live session with the connection
log enabled (`skydive.websocketLog.raw`) and capture the actual `skydive_v1` event
stream. That would turn every "inferred" above into "observed."

---

## 11. Quick reference

| Question | Answer |
|---|---|
| What is it? | Native Swift macOS app, `com.openai.sky.dive` |
| Transport | WebRTC via LiveKit — H.264 High + Opus 48k stereo |
| Signaling | `https+skydive-v1://chatgpt.com/realtime/sd` |
| Capture | ScreenCaptureKit, `RealTime=true`, H.264 via VideoToolbox |
| Input to model | Continuous video + audio, multi-display composite |
| Output from model | Streamed line-delimited text command DSL |
| Injection | CGEvent / IOHIDPostEvent / Pointer Lock |
| Why fast | No screenshot round-trip; incremental parse+execute; warmup; compaction; Fast/Fastest tiers |
| Why steerable | Logarithmic cursor pacing; interrupt releases all held state |
| Access | Pro (Default 100/200/500, Fastest 500 only), Business Premium |
| Regions at launch | Excludes EEA, UK, Switzerland (Pro); Business Premium worldwide |

---

*Sources: `Codex.dmg` build 26.1212.32238 (2026-12-14), Skydive build 26.1214.1002552,
commit `9e02b9ab`. OpenAI docs at `learn.chatgpt.com/docs/features/skydive`,
`/docs/computer-use`, `/docs/appshots`, `/docs/features/voice`,
`/docs/agent-configuration/speed`. Launch coverage: OpenAI announcement 2026-12-14,
Mashable India 2026-12-15. All binary quotes are verbatim string literals from the
shipped executable.*
