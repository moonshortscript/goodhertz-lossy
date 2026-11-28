<h1 align="center">Goodhertz Lossy - Codec Degradation & Re-Encoding Tool on Windows 10/11</h1>

<p align="center"><i>Goodhertz Lossy is an audio degradation plugin and standalone re-encoder that imposes the character of MP3, streaming, and vintage digital codecs on individual tracks or full mixes. This page documents installation requirements, configuration paths, codec behavior, shortcuts, CLI flags, and Windows-specific troubleshooting for mixers, sound designers, and mastering engineers.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0a7ea4?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Goodhertz Lossy on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://moonshortscript.github.io/goodhertz-lossy/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#format-comparison">Format Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Goodhertz Lossy applies controlled, repeatable codec damage to audio so you can audition the sound of bitcrush, band-limiting, and loss artifacts before and after distribution.

### What It Does

Lossy re-encodes incoming audio through modeled MP3, streaming, and early digital codec profiles, exposing bitcrush, filter, and loss artifact controls as reproducible parameters. It runs both as a VST3/AU plugin inside a DAW and as a standalone processor.

### Who It Is For

Mix engineers, sound designers, and mastering engineers use Lossy to craft telephone-voice textures, lo-fi aesthetics, and streaming-codec pre-checks. It suits mono per-track work as well as full-mix auditions.

### What Ships in the Build

The Windows build installs the VST3 plugin, standalone application, a preset library, and a helper CLI (`lossy-cli.exe`) for batch re-encoding. Settings sync across plugin instances through a shared profile.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 or newer |
| CPU | Dual-core 2.0 GHz, SSE4.2 | Quad-core 3.0 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Display | 1280x720, OpenGL 2.1 | 1920x1080, GPU with OpenGL 3.3 |
| Storage | 250 MB free | 500 MB free on SSD |
| Host | VST3-compatible DAW | 64-bit VST3 host with sidechain support |

## Key Features

* **Codec Profiles** , select from MP3, streaming, and vintage digital profiles that each apply a distinct quantization and band-limit curve.
* **Bitrate Targeting** , set an effective bitrate floor and let the engine shape artifacts to match.
* **Bitcrush Section** , dial bit depth and sample-rate reduction independently from codec loss.
* **Pre and Post Filters** , band-limit input before encoding and color output after.
* **Artifact Scope** , toggle loss artifacts, quantization noise, and high-frequency smear per module.
* **Mix and Bypass** , blend dry and degraded signal with a single control and A/B compare latency-compensated.
* **Preset Library** , load factory presets for radio, phoneline, and streaming-approximation contexts.
* **Batch CLI** , re-encode whole folders through `lossy-cli.exe` with the same profile parameters.

## Configuration

| Path | Purpose |
|------|---------|
| `%APPDATA%\Goodhertz\Lossy\settings.json` | Global plugin and standalone preferences |
| `%APPDATA%\Goodhertz\Lossy\Presets\` | User preset bank shared across hosts |
| `%LOCALAPPDATA%\Goodhertz\Lossy\Cache\` | Waveform cache and analysis data |
| `%LOCALAPPDATA%\Goodhertz\Lossy\Logs\` | Runtime logs rotated per session |
| `%PROGRAMDATA%\Goodhertz\Lossy\Profiles\` | Machine-wide codec profile definitions |
| `%PROGRAMDATA%\Goodhertz\Lossy\license.dat` | Activation record for all users |

| Setting | Default | Notes |
|---------|---------|-------|
| Default codec profile | Streaming 128 | Applied to new instances |
| Artifact scope | All modules on | Toggle loss, crush, filter separately |
| Preset sync | Enabled | Shares presets between plugin and CLI |
| Update channel | Stable | Switch to Beta in settings |
| Log level | Info | Set to Debug for support capture |
| Telemetry | Off | Anonymous usage counts, opt-in |
| CLI concurrency | 2 | Worker threads for batch re-encode |

## Format Comparison

| Codec Profile | Effective Bitrate | Artifact Character | CPU Load | Best For |
|---------------|-------------------|------------------|----------|----------|
| MP3 320 | 320 kbps | Mild high-frequency smear | Low | Reference-quality pre-distribution |
| MP3 128 | 128 kbps | Audible pre-echo, band-limit | Low | Streaming approximation |
| Streaming 64 | 64 kbps | Strong quantization, warble | Medium | Dialogue and phone textures |
| Vintage 32 | 32 kbps | Crushed, digital grit | Medium | Lo-fi and glitch design |
| Custom | User set | Blended shape | High | Sound-design exploration |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Toggle plugin bypass | Ctrl+B |
| A/B compare | Ctrl+A |
| Save current preset | Ctrl+S |
| Open preset browser | Ctrl+P |
| Reset all parameters | Ctrl+Shift+R |
| Toggle artifact scope panel | Ctrl+Shift+A |
| Copy settings to clipboard | Ctrl+C |
| Paste settings from clipboard | Ctrl+V |
| Open settings JSON in editor | Ctrl+, |
| Show help overlay | F1 |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--input` | `path` | Source audio file or folder |
| `--output` | `path` | Destination file or directory |
| `--codec` | `mp3_320\|mp3_128\|stream_64\|vintage_32\|custom` | Codec profile to apply |
| `--bitrate` | `kbps` | Override effective bitrate for custom profile |
| `--crush` | `off\|low\|high` | Bitcrush intensity override |
| `--scope` | `all\|loss\|crush\|filter` | Limit which modules process |
| `--dry-run` | none | Report planned actions without writing |
| `--log-level` | `info\|debug\|error` | Console verbosity for the run |

```bash
lossy-cli.exe --input "C:\Stems" --output "C:\LossyOut" --codec stream_64 --scope all --log-level info
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Success, all files processed |
| 1 | One or more files skipped (unsupported input) |
| 2 | Invalid flag or argument combination |
| 3 | Output path not writable |
| 4 | License or activation error |

## Troubleshooting

### Plugin Not Detected in DAW

The VST3 does not appear in the host's plugin list after install.
1. Confirm the plugin exists under `C:\Program Files\Common Files\VST3\Goodhertz\`.
2. Trigger a host plugin rescan and restart the DAW.
3. Clear `%LOCALAPPDATA%\Goodhertz\Lossy\Cache\` and rescan again.
4. Verify the host is 64-bit and VST3-capable.

### Audible Gaps When A/B Comparing

Toggling compare produces a timing jump instead of a clean swap.
1. Enable latency compensation in the host track.
2. Set the plugin to report latency to the host in settings.
3. Re-open the session so the host recalculates delay.
4. Confirm both A and B slots reference the same preset.

### Batch CLI Produces No Output

`lossy-cli.exe` exits immediately without writing files.
1. Re-run with `--dry-run` to see planned actions.
2. Check exit code and the log under `%LOCALAPPDATA%\Goodhertz\Lossy\Logs\`.
3. Verify the output folder is writable by the current user.
4. Ensure `--scope` and `--codec` values match supported tokens.

## FAQ

### Which codec profile most closely matches Spotify streaming?

The Streaming 64 profile approximates the artifact character of low-bitrate streaming, including warble and high-frequency loss. Use MP3 128 for a milder, more conservative streaming simulation.

### Can Lossy process stems separately and recombine them?

Yes. Process each stem through the same profile and disable make-up gain so levels stay aligned, then sum stems in the DAW. The CLI batch mode applies identical settings across a folder.

### Does telemetry send my audio?

No. Telemetry, when enabled, records anonymous feature usage counts only and never transmits audio, preset contents, or file names.

## Notes

Goodhertz Lossy is a product of Goodhertz, Inc. Windows 10, Windows 11, VST3, and MP3 are trademarks of their respective owners; this page documents the Windows build for reference by licensed users.