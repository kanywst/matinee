<img src="docs/demo.gif" alt="matinee turning the y509 VHS tape into a chaptered demo video" width="760">

With sound, on github.com. The GIF above is what every other site shows:

<!-- The bare URL is load-bearing: GitHub turns a user-attachments link alone
     on its own line into a video player, and wrapping it in link or image
     syntax turns it back into a plain link. Verified by rendering. -->
<!-- markdownlint-disable-next-line MD034 -->
https://github.com/user-attachments/assets/a5e3764a-c2af-4185-9358-72b9c32003a2

[![CI](https://github.com/kanywst/matinee/actions/workflows/ci.yml/badge.svg)](https://github.com/kanywst/matinee/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

# matinee

> [!NOTE]
> matinee is archived and no longer maintained (2026-12-27). v0.1.0 is the last release. Fork it if you want to keep using it.

Turn a [VHS](https://github.com/charmbracelet/vhs) `.tape` into a narrated, chaptered demo video.

> [!NOTE]
> **matinee is a personal tool.** I built it to make demo videos for my own repos, and each project is added by committing `projects/<id>/script.yaml` into this repo. It is not a general-purpose tool, and it may change or break without notice. You are welcome to fork it or borrow from it.

[Quick start](#quick-start) · [Adding your repo](#adding-your-repo) · [How it works](#how-it-works) · [Limitations](#limitations)

## What it does

- **Reuses the tape you already have.** If your repo records a README GIF with VHS, matinee builds a video from the same file. No second script to keep in sync.
- **Chapters come from your tape's comments.** `# Search` above a step becomes a chapter. You never write a timestamp.
- **Narration is yours, timing is derived.** You write one line per chapter; it gets spoken, laid down at that chapter's start, and captioned word-by-word from the audio that was actually produced.
- **16:9 and 9:16 from one source.** The vertical cut can zoom to whichever pane each chapter is about, so a dense TUI stays readable on a phone.
- **Local and free.** No API key. Recording, narration, captions and rendering all run on your machine. The one exception is opt-in and off by default: `make broll` can generate an abstract clip for the title card through a paid API, and nothing else needs it.

## Quick start

```bash
git clone https://github.com/kanywst/matinee && cd matinee
npm install
npx remotion studio src/index.ts
```

That opens on `hello`, the smallest complete example, and plays immediately: its tape, recording and narration are all checked in. To rebuild it from scratch — record, narrate, caption, render — install the tools below and run:

```bash
make video PROJECT=hello
```

`projects/` also carries three real ones: [y509](https://github.com/dyokto/y509), [prpr](https://github.com/kanywst/prpr) and [brtc](https://github.com/kanywst/brtc). Their tapes disagree about theme, resolution, framerate and comment style, which is deliberate — that variety is what the parser is built against. Their recordings are not checked in, so building one means cloning that repo to the path its `script.yaml` names and running `make video PROJECT=<id>`.

## Install

### macOS

```bash
brew install vhs ffmpeg whisper.cpp
npm install

# whisper model for captions
mkdir -p ~/.cache/whisper && cd ~/.cache/whisper
curl -LO https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-base.en.bin
```

Narration uses the built-in `say`. Nothing else to install.

### Linux

```bash
# vhs needs ttyd and ffmpeg; see charmbracelet/vhs for your distro
sudo apt-get install -y ffmpeg espeak-ng
npm install

# whisper-cli, for captions. No apt package; build it or grab a release.
# The code lives under ggml-org; the models are still published under
# ggerganov on Hugging Face. Both URLs below are correct.
# https://github.com/ggml-org/whisper.cpp
git clone https://github.com/ggml-org/whisper.cpp && cd whisper.cpp
cmake -B build && cmake --build build -j --config Release
sudo install build/bin/whisper-cli /usr/local/bin/
cd ..

mkdir -p ~/.cache/whisper && cd ~/.cache/whisper
curl -LO https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-base.en.bin
```

For narration, either `espeak-ng` (installed above — robotic but instant) or [piper](https://github.com/rhasspy/piper) for something listenable:

```bash
uv tool install piper-tts
mkdir -p ~/.cache/piper && cd ~/.cache/piper
curl -LO https://huggingface.co/rhasspy/piper-voices/resolve/main/en/en_US/lessac/medium/en_US-lessac-medium.onnx
curl -LO https://huggingface.co/rhasspy/piper-voices/resolve/main/en/en_US/lessac/medium/en_US-lessac-medium.onnx.json
```

### Japanese narration

```bash
docker run -d --name voicevox -p 50021:50021 voicevox/voicevox_engine:cpu-latest
```

Set `lang: ja` in your `script.yaml`. Captions need the multilingual whisper model (`ggml-base.bin`) rather than `ggml-base.en.bin`.

**Each VOICEVOX character has its own terms of use.** Check the one you pick before publishing anything.

Rendering needs a CJK font installed, or the captions come out as tofu. macOS has one; on Linux install Noto CJK (`apt-get install fonts-noto-cjk`).

Python runs through [uv](https://docs.astral.sh/uv/) — each script declares its own dependencies inline, so there is no environment to create.

## Adding your repo

**1.** Write `projects/<id>/script.yaml`:

```yaml
id: y509
title: y509
subtitle: X.509 chains in your terminal.
repo: github.com/dyokto/y509
accent: "#a6e3a1"
lang: en

source:
  repoDir: ~/y509
  tapeRel: demo.tape

narration:
  Launch: y509 opens any certificate chain in your terminal.
  Search: Search jumps straight to a certificate.

# Optional, 9:16 only: zoom to the part of the screen each chapter is about.
# Fractions of the recording. The shorter side wins: the region is centred on
# the rectangle you give and covers the card, so a crop much wider than it is
# tall will not show all of its width.
crop:
  Search: { x: 0.14, y: 0.24, w: 0.72, h: 0.46 }
```

Keys under `narration` and `crop` are chapter titles. A chapter you leave out plays silent, or unzoomed, which is often the right answer.

Titles are the tape's comment after trimming, not the comment verbatim: the text is cut at the first `" ("` or `", "`, a trailing `.` is dropped, and anything over 48 characters is truncated at a word boundary. So `# 8. Help (auto-generated from key.Binding)` becomes `Help`. Rather than working it out, ask:

```bash
uv run scripts/tape_timeline.py path/to/demo.tape
```

That prints the tape's sections. A section starting in the last second of the recording is dropped as a teardown, so the list can be one longer than the chapters you end up with — `build_project.py` warns about both a key that matches nothing and a key whose section was trimmed.

**2.** Add two lines to `projects/registry.ts` — an import and an array entry.

**3.** `make video PROJECT=<id>`

### What your tape needs

Chapters come from section comments:

- A **numbered** comment is always a section: `# 3. Search`.
- An **unnumbered** comment is a section when it stands alone on one line. A block of several consecutive comment lines is prose and is ignored — that is how the explanatory paragraphs in real tapes stay out of the chapter list.
- A tape with no section comments is an error, not an empty video.

If your tape assumes a built binary, build it first. matinee runs the tape verbatim and builds nothing for you.

A tape that pulls settings or steps in with `Source other.tape` is expanded the way VHS expands it, so sections in the included file become chapters and its `Set` lines are scaled with the rest. The path resolves against `repoDir`, where the tape is run, not against the tape's own directory, so to list the sections of such a tape yourself, pass `--base-dir <repoDir>` to `tape_timeline.py`. As in VHS, a sourced tape cannot `Source` another.

## How it works

```text
your-repo/demo.tape
        │
        ├─ record    run the tape, encode the frames          → terminal.mp4
        │            note the frame each chapter starts on    → marks.json
        ├─ build     chapter titles + measured starts         → project.json
        ├─ narrate   your lines, spoken                       → narration.wav
        ├─ captions  word-level timings, from the audio       → project.json
        └─ render    composite, both aspect ratios            → out/*.mp4
```

Each step is a `make` target, so you can rerun just the one you changed. `make studio` opens the [Remotion](https://www.remotion.dev) studio to preview interactively.

**The tape is the source of truth.** Chapter titles and timings are derived from it, which means editing the demo moves the chapters with it. Narration does not follow automatically — a renamed section drops its line with a warning.

**Captions transcribe the audio, not the script.** That gets the real timings, including the pauses the voice chose. The cost is that a word the voice slurs comes back misspelled — whisper heard "y509" as "Wi-5009" and "a cert" as "assert" in the example. Two remedies, in order of preference: reword the line until the transcription is right, or add the word to `captionFixes:` in `script.yaml`.

```yaml
captionFixes:
  Wi-5009: y509
  assert: a cert
```

Fixes apply per word, after transcription, to every occurrence — so they suit a distinctive mishearing, not a common word. `captions.py` reports which ones it applied and warns about any that never matched.

**Chapter starts are measured, not guessed.** `record.sh` puts a VHS `Screenshot` in front of each chapter's first statement. VHS notes which frame that lands on and later hands the frame to `ffmpeg`, and a stand-in `ffmpeg` on its `PATH` writes the frame number down instead of rendering it. So a step that is slow to respond moves only the chapters after it, by exactly as long as it took. If the measurement is missing or stale (the tape was edited after recording, or an older recording has no `marks.json`), `build_project.py` warns. It then falls back to an estimate: the tape walk models typing and sleeps, and the result is scaled to the recording's length.

**VHS writes frames, matinee encodes them.** The recording takes VHS's PNG frame output rather than its GIF or MP4, so the codec and quality are matinee's choice, and the window chrome VHS would have drawn is redrawn in `TerminalStage.tsx` instead. This began as a workaround: VHS v0.12.0's encoders wrote nothing while still exiting 0, a bug fixed in v0.12.1 ([charmbracelet/vhs#788](https://github.com/charmbracelet/vhs/pull/788)). Frame output works on either version.

## Limitations

- **The recording is not reproducible.** A tape may fetch and build before it records, so clip length depends on the machine and on cache state. The chapter marks are measured from each recording for that reason. Narration written to fit a chapter on one machine can still overrun it on a slower one.
- **`say` is macOS-only**, and `espeak` sounds like 1998. Linux narration worth listening to means installing piper.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). The most useful thing you can send is **a tape matinee gets wrong** — every bug the parser has had came from a real tape doing something reasonable it did not expect.

## License

[MIT](LICENSE).

matinee renders with [Remotion](https://www.remotion.dev), which is **not** MIT: it is free for individuals, non-profits, and companies with up to three employees, and larger organisations need a [company licence](https://www.remotion.dev/docs/licensing). Check where you fall before using this at work.
