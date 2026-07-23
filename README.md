# pipewire-speaker-profiles

Ready-to-use [PipeWire](https://pipewire.org/) **speaker EQ profiles** that make
thin laptop/monitor speakers sound fuller on Linux. Each profile is a PipeWire
filter-chain config — install it and your audio routes through the EQ before
reaching the speaker.

Built and measured with **[pwtune](https://github.com/jakobhviid/pwtune)** (the
calibration CLI), but you can install them **with or without** pwtune.

## Profiles

| Device | Folder | What it fixes |
|--------|--------|---------------|
| **Lenovo ThinkPad X1 Carbon (Gen 13)** — internal speakers | [`thinkpad-x1-carbon-gen13/`](thinkpad-x1-carbon-gen13/) | Adds bass, cuts the ~700 Hz "tin-can" resonance |
| **DELL U4025QW** — built-in monitor speakers (HDMI/DP) | [`dell-u4025qw/`](dell-u4025qw/) | Cuts 250 Hz/1 kHz boxiness, adds warmth + air |

Each folder has the `.calibrated.conf` profile and a README with device details
and per-device install steps.

## Install (two ways)

### With pwtune (recommended)
```sh
brew install jakobhviid/tap/pwtune      # Linux (x86_64 / arm64)
cd dell-u4025qw
pwtune install dell-u4025qw             # resolves your sink, deploys, sets it default
```

### Manually (no pwtune)
1. Copy the profile into PipeWire's drop-in config dir:
   ```sh
   mkdir -p ~/.config/pipewire/pipewire.conf.d
   cp dell-u4025qw/dell-u4025qw.calibrated.conf ~/.config/pipewire/pipewire.conf.d/
   ```
2. Point it at your speaker: run `pactl list short sinks`, find the sink for your
   speaker/monitor, and replace `__TARGET_SINK__` in the copied file with that name.
3. Restart PipeWire and select the new output:
   ```sh
   systemctl --user restart pipewire pipewire-pulse
   ```
   Pick the virtual sink (e.g. **"DELL U4025QW Speakers (EQ)"**) in your sound settings.

To remove: delete the file from `~/.config/pipewire/pipewire.conf.d/` and restart
PipeWire — or `pwtune uninstall`.

## Make your own

Use [pwtune](https://github.com/jakobhviid/pwtune): `pwtune create <name>` measures
your speaker with a mic and writes a draft; tune it by ear, `pwtune promote` to
freeze it as `<name>.calibrated.conf`, then open a PR adding a folder here.

## License

MIT — profiles free to use and adapt.
