# Strix Halo Linux Setup

![Version](https://img.shields.io/badge/version-6.10.0-blue?style=for-the-badge)
[![Repository Validation](https://github.com/foolish-dev/strix-halo-linux-setup/actions/workflows/validate.yml/badge.svg)](https://github.com/foolish-dev/strix-halo-linux-setup/actions/workflows/validate.yml)

Linux setup and tuning for AMD Strix Halo (Ryzen AI MAX / MAX+) devices, with the ASUS ROG Flow Z13 (GZ302) as the fully supported device.

> **This is a fork** of [th3cavalry/strix-halo-linux-setup](https://github.com/th3cavalry/strix-halo-linux-setup).
> The installer, libraries and command center are upstream's work. This fork adds correctness fixes
> found on real GZ302EA hardware and a verification layer, listed under
> [Differences from upstream](#differences-from-upstream).

One Bash installer, `strix-halo-setup.sh`, detects the device, distribution, kernel and
capabilities, then offers hardware fixes, a tray dashboard, gaming, AI/LLM and other tools section
by section. ASUS hardware control (RGB, power profiles, TDP, fans, battery limit) goes through
[z13ctl](https://github.com/dahui/z13ctl).

## Differences from upstream

Commits on `main` that are not in upstream `main` (upstream is at 6.8.0, this fork at 6.10.0):

| Commit | Change |
| --- | --- |
| `130a6a9` | Real-hardware detection fixes, verified on a GZ302EA (Ryzen AI MAX+ 395, CachyOS). Probes shaped `producer \| grep -q` returned 141 under the installer-wide `pipefail`, so present hardware was reported absent. MT7925 WiFi and CS35L41 audio detection matched the wrong IDs or could never match. |
| `4dba6a6` | v6.9.0: a second correctness pass, 65 fixes across every subsystem. Mostly settings that were written for a module or parameter that does not exist (for example `fnlock_default` written for `hid_asus` instead of `asus_wmi`) and probes that could not match. |
| `24974c8` | v6.10.0: the verification layer (`--verify`, `--json`), the device fixture format and replay harness (`--fixture-root`, `tests/fixtures/`), and the redacted diagnostic report (`--report`, `--report-logs`, `--report-out`). |
| `c8b78df` | `command-center/README.md` points at [armoury-crate-linux](https://github.com/foolish-dev/armoury-crate-linux), a standalone copy of the tray app. |
| `8e8a82c` | New monochrome tray icons in `command-center/assets/` (AC plug, battery, bolt, profile badges). |

Details are in [docs/CHANGELOG.md](docs/CHANGELOG.md).

## Supported devices

<!-- BEGIN:SUPPORTED_DEVICE_TABLE -->
<!-- AUTO-GENERATED from strix-halo-lib/device-profile-data.sh via scripts/sync-device-matrix.sh -->
| Device | APU | Class | Support tier | Coverage |
| :--- | :--- | :--- | :--- | :--- |
| **ASUS ROG Flow Z13 (GZ302)** | Ryzen AI Max+ 395 / Max 390 | Tablet / Gaming 2-in-1 | Full | Full stack |
| **HP ZBook Ultra G1a** | Ryzen AI Max+ PRO 395 | Workstation laptop | Partial | Dashboard + core stack |
| **HP Mini Workstation (Z2 G1a)** | Ryzen AI Max+ 395 | Mini workstation | Partial | Dashboard + core stack |
| **Framework Desktop** | Ryzen AI Max 385 / Max+ 395 | Desktop | Partial | Dashboard + core stack |
| **ASUS TUF Gaming A14** | Ryzen AI Max+ 392 | Laptop | Partial | Dashboard + ASUS control |
| **Sixunited AXP77** | Ryzen AI Max+ 395 | Mini-PC | Experimental | Dashboard + baseline stack |
| **GMKtec EVO-X2** | Ryzen AI Max+ 395 | Mini-PC | Experimental | Dashboard + baseline stack |
| **Minisforum MS-S1 Max** | Ryzen AI Max+ 395 | Mini-PC | Experimental | Dashboard + baseline stack |
| **AYANEO NEXT 2** | Ryzen AI Max+ 395 | Handheld | Experimental | Dashboard + baseline stack |
| **GPD Win 5** | Ryzen AI Max+ 395 | Handheld | Experimental | Dashboard + baseline stack |
| **Other Strix Halo** | Ryzen AI MAX family | Laptop / Mini-PC / Handheld | Experimental baseline | Dashboard + baseline stack |

> Coverage labels: **Full stack** = dashboard + core fixes + ASUS control + the full GZ302 command-center surface; **Dashboard + ASUS control** = dashboard + core fixes + ASUS control on supported ASUS devices; **Dashboard + core stack** = dashboard + cross-device fixes, gaming, AI/ROCm, and integrations; **Dashboard + baseline stack** = the same dashboard-first path under experimental validation.
<!-- END:SUPPORTED_DEVICE_TABLE -->

Only the GZ302 has a captured hardware fixture (`tests/fixtures/asus-gz302`). To add one for another
device, see [docs/contributing-a-device-fixture.md](docs/contributing-a-device-fixture.md).

## Install

The installer downloads any library it is missing from this fork's `main`, so the script alone is enough:

```bash
curl -L https://raw.githubusercontent.com/foolish-dev/strix-halo-linux-setup/main/strix-halo-setup.sh -o strix-halo-setup.sh
chmod +x strix-halo-setup.sh
sudo ./strix-halo-setup.sh
```

Each section is prompted with Y/n:

| Section | What it does |
| :--- | :--- |
| **1. Hardware fixes** | WiFi, GPU, input, audio, display, suspend |
| **2. Command center** | Strix Halo tray dashboard; z13ctl control on supported ASUS devices |
| **3. Gaming** | Steam, Lutris, MangoHUD, GameMode, Proton-GE |
| **4. AI / LLM** | Ollama, ROCm, vLLM, ComfyUI, PyTorch |
| **5. Other tools** | Hypervisor (KVM/QEMU), community integrations |

An Arch package recipe is in `pkg/arch/PKGBUILD`.

## Usage

### Installer flags

| Flag | Effect |
| :--- | :--- |
| `-y`, `--assume-yes` | Accept all defaults. In the AI / LLM module this skips the large backend, frontend and Python-library prompts. |
| `--fixes-only` | Hardware fixes only (skip z13ctl, tools, modules). |
| `--tools-only` | Tools only (skip hardware fixes and modules). |
| `--no-fixes` | Skip hardware fixes. |
| `--no-z13ctl` | Skip z13ctl installation. |
| `--no-tools` | Skip display tools and the tray app. |
| `--no-modules` | Skip optional modules. |
| `--verify` | Check every applied fix against live kernel state and exit. |
| `--json` | With `--verify`, print the result as JSON. |
| `--print-profile` | Print the detected device profile and exit. |
| `--report` | Write a redacted diagnostic bundle and exit. |
| `--report-logs` | As `--report`, plus a filtered kernel-log excerpt. Only when a maintainer asks. |
| `--report-out DIR` | Write the bundle to `DIR` (default: your home directory). |
| `--fixture-root DIR` | Read hardware state from a captured fixture. Only with `--verify` or `--print-profile`. |
| `-h`, `--help` | Show help and the supported device list. |

`--verify`, `--print-profile` and `--report` apply nothing and need no `sudo`:

```bash
./strix-halo-setup.sh --verify
./strix-halo-setup.sh --verify --json
./strix-halo-setup.sh --print-profile
./strix-halo-setup.sh --report
```

### Verification

`--verify` reads the kernel's own state (`/sys/module/*/parameters`, `/proc/cmdline`, `modinfo`,
`systemctl`, udev), never the config files the installer wrote. Each check is `live`, `pending`
(needs a reboot), `rejected`, `absent`, `unknown` or `na`. It exits 1 only when the kernel rejects
a setting. A check that needs privilege it does not have reports `unknown` instead of failing.

### Diagnostic report

`--report` writes a Markdown bundle plus a machine-readable device fixture. Serial numbers, MAC
addresses, filesystem UUIDs, WiFi network names, the hostname and the username are removed before
the file is written, and the file is re-scanned afterwards to confirm. See
[docs/diagnostic-report.md](docs/diagnostic-report.md).

### z13ctl (ASUS devices)

On ASUS devices where z13ctl is supported:

```bash
z13ctl apply --color cyan --brightness high
z13ctl apply --mode rainbow --speed normal
z13ctl off
z13ctl profile --set balanced
z13ctl tdp --set 50
z13ctl batterylimit --set 80
z13ctl fancurve --set "48:2,53:22,57:30,60:43,63:56,65:68,70:89,76:102"
z13ctl status
```

The installer also writes two wrappers to `/usr/local/bin`:

| Command | Maps to |
| :--- | :--- |
| `pwrcfg` or `pwrcfg status` | `z13ctl status` |
| `pwrcfg silent` (alias `quiet`) | `z13ctl profile --set quiet` |
| `pwrcfg balanced` | `z13ctl profile --set balanced` |
| `pwrcfg performance` | `z13ctl profile --set performance` |
| `pwrcfg gaming` (aliases `turbo`, `max`) | `z13ctl profile --set performance` |
| `pwrcfg custom` | `z13ctl profile --set custom` |
| `pwrcfg auto` | `balanced` on AC, `quiet` on battery |
| `pwrcfg tdp ...` | `z13ctl tdp ...` |
| `pwrcfg fan ...` (alias `fancurve`) | `z13ctl fancurve ...` |
| `pwrcfg battery ...` | `z13ctl batterylimit ...` |
| `gz302-rgb static [color] [brightness]` | `z13ctl apply --mode static --color <color> --brightness <level>` |
| `gz302-rgb breathe [c1] [c2] [speed]` | `z13ctl apply --mode breathe --color <c1> --color2 <c2> --speed <speed>` |
| `gz302-rgb cycle\|rainbow [speed]` | `z13ctl apply --mode <mode> --speed <speed>` |
| `gz302-rgb strobe [color] [speed]` | `z13ctl apply --mode strobe --color <color> --speed <speed>` |
| `gz302-rgb brightness <level>` | `z13ctl brightness <level>` |
| `gz302-rgb off` | `z13ctl off` |
| `gz302-rgb status` | `z13ctl status` |
| `gz302-rgb colors` (alias `list`) | `z13ctl apply --list-colors` |

Every device that gets the dashboard also gets `rrcfg`, a refresh-rate control generated from
`strix-halo-lib/display-manager.sh`.

### Tray dashboard

The command center (`command-center/`, Python + PyQt6) appears in the system tray as
"Strix Halo Dashboard". It shows temperatures, CPU load, battery state and fan telemetry. On ASUS
devices with z13ctl it also drives power profiles, RGB, battery limits and fan curves; on other
devices those controls stay disabled. See [command-center/README.md](command-center/README.md).
A standalone copy lives at [armoury-crate-linux](https://github.com/foolish-dev/armoury-crate-linux).

## Kernel compatibility

From `strix-halo-lib/kernel-compat.sh`:

| Kernel | Status |
| :--- | :--- |
| **< 6.12** | Unsupported |
| **6.12 – 6.13** | Minimum. MT7925 WiFi and XDNA NPU need 6.14+ |
| **6.14 – 6.16** | Workarounds for WiFi (MT7925), touchpad, tablet mode |
| **6.17+** | Native support; obsolete workarounds are removed |

## OLED display fix

Purple/green artifacts while scrolling, idle corruption, or colour fringing on the built-in OLED come
from the eDP power-save features (PSR-SU, Panel Replay) and ABM. The installer adds
`amdgpu.dcdebugmask=0x600` to the kernel command line and writes `/etc/modprobe.d/amdgpu.conf`
with `abmlevel=0`, `sg_display=0` and `cwsr_enable=0`.

## Uninstall

```bash
sudo bash scripts/uninstall/uninstall.sh
```

## Layout

```text
strix-halo-setup.sh        Installer, the single entry point
strix-halo-lib/            Libraries: device, kernel, wifi, gpu, audio, input, display,
                           verify-manager, report-manager, fixture-format, probe-source
modules/                   Optional packs: gaming.sh, llm.sh, hypervisor.sh
command-center/            PyQt6 tray dashboard (icons in command-center/assets/)
scripts/                   fix-suspend, fixture capture/extract, device-matrix sync, uninstall
tests/                     Regression checks; tests/fixtures/ holds the replayed GZ302 fixture
pkg/arch/                  PKGBUILD
docs/                      Changelog, testing guide, report and fixture docs; docs/technical/
```

## Development

CI (`.github/workflows/validate.yml`) runs on pushes to `main`. The same checks locally:

```bash
find . -name '*.sh' -type f -print0 | xargs -0 -n1 bash -n
find . -name '*.sh' -type f -print0 | xargs -0 shellcheck
bash tests/device-manager-detection.sh
bash tests/detection-pipeline-robustness.sh
bash tests/verify-layer.sh
bash tests/fixture-sanitization-lint.sh tests/fixtures
bash tests/device-fixture-replay.sh
bash tests/report-redaction.sh
flake8 --select=E9,F63,F7,F82 --show-source command-center/src
bash tests/validate-version-sync.sh
bash scripts/sync-device-matrix.sh && git diff --exit-code
```

The supported-device table above is generated from `strix-halo-lib/device-profile-data.sh` by
`scripts/sync-device-matrix.sh`; edit the data file, not the table. The version badge must match
`VERSION`. Contribution rules are in [CONTRIBUTING.md](CONTRIBUTING.md) and
[.github/copilot-instructions.md](.github/copilot-instructions.md).

## Credits

- [th3cavalry/strix-halo-linux-setup](https://github.com/th3cavalry/strix-halo-linux-setup), the upstream project.
- [z13ctl](https://github.com/dahui/z13ctl) by Jeff Hagadorn, the ASUS hardware control backend.
- [g-helper](https://github.com/seerge/g-helper) by seerge, reference for the ASUS HID protocol.
- [Strix-Halo-Control](https://github.com/TechnoDaimon/Strix-Halo-Control) by TechnoDaimon, a GTK4 GUI for z13ctl.
- [amd-strix-halo-toolboxes](https://github.com/kyuz0/amd-strix-halo-toolboxes) by kyuz0, container AI toolboxes.

## License

Upstream declares the project MIT-licensed in its README. Neither upstream nor this fork ships a
`LICENSE` file. This fork's changes are offered under the same MIT terms.
