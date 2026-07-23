# ThinkPad X1 Carbon (Gen 13) — internal speaker EQ (Linux / PipeWire)

A PipeWire EQ profile for the **Lenovo ThinkPad X1 Carbon Gen 13** built-in
speakers on Linux. Out of the box these sound thin and tinny (no Dolby tuning
like on Windows); this profile boosts the weak bass and cuts the ~700 Hz
"tin-can" resonance so they sound fuller and warmer.

- **Profile:** [`thinkpad-x1carbon.calibrated.conf`](thinkpad-x1carbon.calibrated.conf)
- **Measured with** the laptop's built-in DMIC (low/low-mid corrections are
  measured; the top end is hand-tuned by ear, since the DMIC is unreliable there).
- **Also likely helps:** X1 Carbon Gen 12 and other thin Lenovo laptops with
  RT1318 speaker amps (re-measure to be sure).

## Install

**With [pwtune](https://github.com/jakobhviid/pwtune):**
```sh
cd thinkpad-x1-carbon-gen13
pwtune install thinkpad-x1carbon
```

**Manually (no pwtune):**
```sh
mkdir -p ~/.config/pipewire/pipewire.conf.d
cp thinkpad-x1carbon.calibrated.conf ~/.config/pipewire/pipewire.conf.d/
# find your internal-speaker sink (looks like alsa_output.pci-…sof…Speaker…sink):
pactl list short sinks
# replace __TARGET_SINK__ in the copied file with that sink name, then:
systemctl --user restart pipewire pipewire-pulse
```
Select **"Internal Speakers"** as your output in the sound settings. Remove by
deleting the file and restarting PipeWire.
