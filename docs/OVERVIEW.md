# Captionist overview

What Captionist is, what it does, how it's built, and what's known to be broken.
Written for people new to the project. Developers: see [DEVELOPMENT.md](DEVELOPMENT.md).

> [!WARNING]
> **Known problem: Intel graphics and NPU acceleration doesn't work yet.**
> Captionist detects this and keeps captions on the processor, so captions
> still work. It is waiting on fixes outside Captionist.
> See [Known problem: Intel acceleration](#known-problem-intel-acceleration).

## What it is

Captionist shows live captions for anything you hear on a Linux PC running
GNOME: videos, calls, meetings, podcasts, or your own microphone. It's an
open-source alternative to Windows 11 Live Captions.

Everything runs on your computer. There is no account and no cloud service,
and no audio or text ever leaves your PC. Captions are in English for now.

## What it does

| Feature | What you get |
|---|---|
| Live captions | Words appear as people speak |
| Self-correction | When a sentence ends, a second, more accurate model rewrites it (about 97% of words correct on standard test speech) |
| Choice of audio | Speakers, microphone, both, or just one app (for example only the browser) |
| Caption box | Floats over every window, even fullscreen video. Drag it, resize it, or snap it to the top or bottom |
| Quick controls | Text colour, background, opacity, text size and number of lines, from the box itself |
| On/off anywhere | Top-bar icon, Quick Settings toggle, or **Super + Ctrl + L** |
| Right models for your PC | A 10-second speed check picks the models your PC can run smoothly; one click downloads them |
| Custom words | Teach it names and jargon, and "always write X as Y" rules |
| History | Scroll back through captions; export as .txt, .srt or .vtt |
| Optional acceleration | Uses an NVIDIA GPU when one helps. Intel is detected but not working yet (see below) |
| Privacy | Crash reports are off unless you turn them on, and never include captions or audio |

## How it works

```
your speakers / mic / one app
            │  PipeWire (Linux sound system)
            ▼
   speech detector ── finds where each sentence starts and ends
            │
   ┌────────┴─────────┐
   ▼                  ▼
 live model      correction model
 (Kroko)         (NVIDIA Parakeet)
 words appear    rewrites the finished
 instantly       sentence, about 1 s later
   └────────┬─────────┘
            ▼
   your custom words + filters → caption box
```

Three pieces work together:

1. **Caption service** (`captionistd`): runs in the background, listens to the
   audio and turns speech into text. It starts when it's needed.
2. **Caption box and top-bar controls**: a GNOME Shell extension that draws
   the captions on screen.
3. **Settings window** (`captionist`): choose the audio source, models,
   appearance, custom words and history.

They talk to each other over D-Bus (the desktop's messaging system) and share
settings through GSettings.

## Technology stack

| Part | Technology |
|---|---|
| Programming languages | Rust (service, settings window, engine); JavaScript (GNOME Shell extension) |
| Settings window | GTK 4 and libadwaita (GNOME's own toolkit) |
| Caption box, top bar, Quick Settings | GNOME Shell extension (GNOME 46, 50, 51) |
| Communication | D-Bus between the parts; GSettings for shared settings |
| Audio capture | PipeWire, through `pw-record` |
| Speech detector | Silero VAD |
| Speech recognition | sherpa-onnx 2.0.1, running on ONNX Runtime 1.24.1 |
| Speech models | Kroko (live), NVIDIA Parakeet (correction), Moonshine and Nemotron (alternatives). Downloaded on demand, not bundled |
| Acceleration | NVIDIA GPUs through CUDA; Intel GPUs and NPUs through OpenVINO (not working yet) |
| Packaging | One `.deb` for Ubuntu 24.04, 26.04 and 26.10, with a signed APT repository for automatic updates |
| Build | Docker (Ubuntu 24.04 image), so no local Rust setup is needed |
| Testing | Unit tests; install tests on three Ubuntu releases in CI; an end-to-end test of the settings window ([tests/e2e](../tests/e2e/README.md)) |
| Releases | GitHub Actions with release-please: merging a `fix:` pull request leads to a release, the `.deb` and an APT update |

Code layout:

| Folder | What's in it |
|---|---|
| `crates/captionist` | Settings window |
| `crates/captionistd` | Caption service |
| `crates/captionist-engine` | Audio capture, speech detection, recognition, downloads, acceleration |
| `crates/captionist-core` | Hardware detection, model list, recommendations |
| `crates/captionist-bench` | Speed and accuracy test tool |
| `extension/` | GNOME Shell extension |
| `data/models.toml` | The list of speech models |

## Known problem: Intel acceleration

### In plain words

Speech models are big files full of numbers, and the computer does a lot of
arithmetic with them to turn sound into text. Captionist can do that
arithmetic on the **processor (CPU)**, which always works, or hand it to a
**graphics chip (GPU)** or **AI chip (NPU)**, which can be faster.

To use Intel graphics and AI chips, Captionist relies on two pieces of
software made by others: **ONNX Runtime** (Microsoft), which runs the models,
and **OpenVINO** (Intel), which makes them run on Intel chips.

To keep downloads small, Captionist's models are **compressed** ("int8": each
number is stored in a smaller, rougher form). That's where things go wrong:

1. **The Intel software can't run the compressed models.** With the version
   Captionist uses, Parakeet crashes partway through and Moonshine won't even
   load. Both are bugs in the Intel/Microsoft software, not in Captionist.
2. **Newer versions fix the crash but give wrong answers on Intel graphics.**
   By default the graphics chip does the arithmetic with short numbers
   (FP16). For these models the numbers get too big for that format, and the
   result is garbage ("NaN": not a number). Forcing longer numbers (FP32)
   avoids it, but the usual setting for that is ignored.
3. **Even when it runs, it isn't faster here.** On the test PC's small Intel
   graphics (Intel N150), the uncompressed model ran about 3–4 times slower
   than on the processor, used more memory, and used more processor time.

### Who is affected

| | Affected? |
|---|---|
| Intel graphics (any PC) | Yes. Problems 1 and 2 are software bugs, so they happen on every PC |
| Intel NPUs (Core Ultra laptops) | Yes, probably worse. NPUs work with short numbers, so the fix for problem 2 may not be available there (not tested: no NPU on the test PC) |
| NVIDIA graphics | No. Uses a different path (CUDA), which works |
| Processor only | No. This is the default, and it works everywhere |
| Speed (problem 3) | Mainly small Intel graphics like the N150. Bigger Intel graphics (Iris Xe, Arc) might be faster than the processor, but that's untested |

### What Captionist does meanwhile

Captionist never assumes acceleration works. In *Settings → Models →
Acceleration* it tests each model on the chip first. With Intel today the test
fails, so the settings show **"Couldn't run your speech models here; correction
stays on the processor"**, and captions keep working on the processor.

### Status

| What | Where | Status |
|---|---|---|
| Parakeet crashes ("Output names mismatch") on ONNX Runtime 1.24 | [microsoft/onnxruntime#34108](https://github.com/microsoft/onnxruntime/issues/34108) | Fixed in ONNX Runtime 1.31+ with the new OpenVINO plugin |
| Wrong output (NaN) on Intel graphics; FP32 setting ignored; about 20% difference from the processor's result | [microsoft/onnxruntime#34702](https://github.com/microsoft/onnxruntime/issues/34702) | Open. Reproduced by an Intel contributor |
| Moonshine won't load (`DynamicQuantizeMatMul`) | [openvinotoolkit/openvino#40174](https://github.com/openvinotoolkit/openvino/issues/40174) | Open. Fix in progress: [PR #40215](https://github.com/openvinotoolkit/openvino/pull/40215) |

The technical write-up of the first problem is in
[bug-report-openvino-ep-int8.md](bug-report-openvino-ep-int8.md).

Tested on 2026-12-18 with ONNX Runtime 1.32.0 and the OpenVINO plugin 1.8.1
(OpenVINO 2026.4.1) on an Intel N150:

| Setup | Wrong values (NaN) | Difference from processor result | Time per run |
|---|---|---|---|
| Intel graphics, default | 100% | — | 1.6 s |
| Intel graphics, FP32 forced (`load_config`) | 0% | 20.6% | — |
| OpenVINO on the processor | 0% | 19% | 0.55 s |
| Processor (Captionist's default) | 0% | reference | 0.56 s |

### What it takes to fix it in Captionist

When the upstream issues are solved:

1. **Switch to the new OpenVINO plugin.** The package Captionist downloads
   today (`onnxruntime-openvino`) is stuck at version 1.24.1. Newer fixes ship
   as plain ONNX Runtime plus a separate plugin (`onnxruntime-ep-openvino`).
   That means rebuilding the speech engine (sherpa-onnx) against the new ONNX
   Runtime, and loading the plugin.
2. **Force FP32 on Intel graphics** with `load_config`
   (`{"GPU": {"INFERENCE_PRECISION_HINT": "f32"}}`), unless #34702 makes the
   usual setting work.
3. **Check accuracy** with the benchmark tool (`captionist-bench eval`), not
   only that it runs: the 20% difference has to go away, or be shown not to
   hurt the captions.
4. **Measure speed** on more than one Intel PC, ideally with bigger graphics
   or an NPU.
5. **Update this page** and remove the warning at the top.
