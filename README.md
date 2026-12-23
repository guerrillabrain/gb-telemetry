# GB.Telemetry

GB.Telemetry is a Stream Deck plugin that shows system stats on Stream Deck keys. It is made for a Stream Deck + XL on Windows with an NVIDIA GPU, and it has one action per stat: CPU, GPU, memory, disk, drive health, network, ping, FPS, fans, temperatures, voltages, and more.

This is version 26.11.12. The plugin UUID is `io.gb.telemetry`.

## Requirements

- Windows 10 or later
- Stream Deck 7.1 or later
- An NVIDIA GPU for the GPU stats (read with `nvidia-smi`)
- LibreHardwareMonitor, running with its web server turned on, for temperatures, fans, voltages, and drive health
- PresentMon 2.6.0 for FPS. It is bundled in `io.gb.telemetry.sdPlugin/presentmon/` under its own license (see `LICENSE.txt` and `THIRD_PARTY.txt` there).

## Layout

- `io.gb.telemetry.sdPlugin/manifest.json`: plugin manifest
- `io.gb.telemetry.sdPlugin/bin/plugin.js`: the plugin code (bundled JavaScript, run by the Stream Deck app's Node.js 24 runtime)
- `io.gb.telemetry.sdPlugin/ui/`: property inspector pages
- `io.gb.telemetry.sdPlugin/imgs/`: action and plugin icons
- `io.gb.telemetry.sdPlugin/profiles/`: the GB.Telemetry profiles for Stream Deck + XL and Stream Deck XL
- `io.gb.telemetry.sdPlugin/presentmon/`: bundled PresentMon

## Build

The plugin needs no compile step. The installable bundle is a zip of the plugin folder with the `.streamDeckPlugin` extension:

```sh
python3 -m zipfile -c io.gb.telemetry-26.11.12.streamDeckPlugin io.gb.telemetry.sdPlugin
```

## Install

Download `io.gb.telemetry-26.11.12.streamDeckPlugin` from the Releases page and double-click it on Windows. Stream Deck asks you to confirm the installation.
