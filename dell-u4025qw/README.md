# DELL U4025QW — built-in speaker EQ (Linux / PipeWire)

A PipeWire EQ profile for the **DELL U4025QW** monitor's built-in speakers over
HDMI/DisplayPort on Linux. The bare speakers are boxy and mid-forward; this cuts
the 250 Hz cabinet resonance and the ~1 kHz nasal peak, adds a little warmth and
air, and applies a digital makeup boost.

- **Profile:** [`dell-u4025qw.calibrated.conf`](dell-u4025qw.calibrated.conf)
- **Measured with** a RØDE VideoMic NTG close-miked at low volume.
- **Portable:** it matches the monitor by its EDID name, so the same profile
  works whether the U4025QW is on a desktop's HDMI or a laptop's
  Thunderbolt/DisplayPort — the sink name differs, the monitor name doesn't.

## Install

**With [pwtune](https://github.com/jakobhviid/pwtune):**
```sh
cd dell-u4025qw
pwtune install dell-u4025qw
```

**Manually (no pwtune):**
```sh
mkdir -p ~/.config/pipewire/pipewire.conf.d
cp dell-u4025qw.calibrated.conf ~/.config/pipewire/pipewire.conf.d/
# find the monitor's sink (the HDMI/DisplayPort one):
pactl list short sinks
# replace __TARGET_SINK__ in the copied file with that sink name, then:
systemctl --user restart pipewire pipewire-pulse
```
Select **"DELL U4025QW Speakers (EQ)"** as your output in the sound settings.
Loudness comes from the monitor's own volume; raise/lower the `preamp` gains in
the file to taste. Remove by deleting the file and restarting PipeWire.
