# Changelog

All notable changes to LL-Connect 3 are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [1.5.0] - 2026-12-19 — Smooth mode & steadier fan control

### Added
- **Smooth mode**: New optional checkbox next to the RPM box on the Fan Profile page (off by default, saved as `FanControl/SmoothMode`). When on, the CPU/GPU temperature is filtered with a ~4 s heating / ~6 s cooling time constant so brief spikes are ignored, fan speed follows the curve exactly (no look-ahead, feed-forward or boost), and speed changes ramp gradually (300 RPM/s up, 200 RPM/s down). Useful on CPUs whose temperature jumps for a split second on light loads, such as Ryzen. Contributed by jeiku5 in [#29](https://github.com/joeytroy/ll-connect3/pull/29).

### Fixed
- **Fans surging on light loads**: With Smooth mode off, the predictive fan controller treated every 1 °C step and every sub-second temperature spike as a fast heat-up, briefly driving the fans far above the curve (up to 98% duty where the Quiet curve asked for ~48%). The heating rate is now calculated only when a new temperature reading arrives, and counts as heating only after a sustained climb (3 rising readings in a row, at least 3 °C in total). Fans still respond just as quickly to real load. Resolves [#30](https://github.com/joeytroy/ll-connect3/issues/30) in [#31](https://github.com/joeytroy/ll-connect3/pull/31).
- **Fan control timing**: The controller's step timer was never started, so every step assumed 0.1 s had passed when the loop actually runs every 50 ms. It now measures the real time between steps.
- **Fan Profile control bar cut off**: At the default window width the Smooth mode checkbox squeezed the control bar, truncating "Control Source" and overlapping the Temp and RPM boxes. The checkbox now sits under the Apply To All and Default buttons.

### Changed
- **Docs**: README and screenshots updated for 1.5.0.
- **Version**: Bumped to 1.5.0.

---

## [1.4.0] - 2026-08-29 — DKMS kernel driver & CI

### Added
- **DKMS support for the kernel driver**: New `kernel/dkms.conf` plus `make dkms-install` / `make dkms-uninstall` targets register `Lian_Li_SL_INFINITY` with DKMS so it is rebuilt automatically on every kernel update — no more re-running the installer after each kernel upgrade. `USE_LLVM=1` is forwarded into `dkms.conf` for clang-built kernels (CachyOS). On distros that ship a DKMS MOK key (e.g. Ubuntu `shim-signed`) the module is signed automatically and loads with Secure Boot enabled.
- **Installer driver method prompt**: `install.sh` now asks how to install the kernel driver after the distro menu — **DKMS (recommended, default)** or **Manual (current kernel only)**. The `dkms` package is only installed when chosen; post-install notes adapt accordingly. Bazzite always uses the manual path (`/lib/modules` is read-only).
- **CI workflows**: GitHub Actions now build the kernel module (including a full DKMS add/build/install/remove cycle) and the Qt app on every PR, and run ShellCheck, a Unicode/hidden-character scan, and zizmor (workflow audit). A Claude Code review bot posts a read-only review on each PR.

### Changed
- **Uninstaller**: `uninstall.sh` deregisters the module from DKMS (every registered version, discovered via `dkms status`) before the existing manual removal.
- **Kernel Makefile**: `KERNEL_VERSION` is now overridable (`?=`) so DKMS can build for kernels other than the running one; `dkms build` uses `--force` so re-running the installer is idempotent, and `dkms add` errors are no longer silenced.
- **Docs**: README and `kernel/INSTALL.md` document DKMS as the recommended install path and the Secure Boot implications.
- **Version**: Bumped to 1.4.0.

---

## [1.3.0] - 2026-05-22 — Import/Export settings & fan curve point editing

### Added
- **Import / Export settings**: New buttons on the Settings page write all user settings to a JSON file (fan curves, per-port profiles, custom profile names, port display names, lighting effect + per-effect colors, temperature unit, fan port configuration, CPU/GPU control source, target temp/RPM). Import validates the file format, confirms before overwriting, and prompts to restart so the cached page state refreshes. Resolves [#19](https://github.com/joeytroy/ll-connect3/issues/19).
- **Click-to-edit fan curve points**: Clicking a circle on the fan curve now selects it (highlighted in gold) and binds the Temp/RPM editor in the control bar to that specific point. Typing in the spinboxes moves the selected point instead of always rewriting the same hard-coded middle anchor. The selection also tracks live while dragging.

### Fixed
- **Numeric Temp/RPM editor only changed one point**: The Temp/RPM spinboxes on the Fan Profile page always rewrote curve index 3 regardless of which fan curve point the user was looking at, so curves built from a different anchor could not be edited numerically. The editor now follows the user's selected point (falling back to the legacy middle anchor only when nothing is selected). Resolves [#19](https://github.com/joeytroy/ll-connect3/issues/19).

### Changed
- **Version**: Bumped to 1.3.0.

---

## [1.2.0] - 2026-02-28 — Lighting overhaul, real RPM, version check & driver fixes

### Added
- **3 new lighting effects**: Color Cycle (3 colors, direction), Render (4 colors, direction), and Stack Multi Color (no colors, direction) — now 17 effects total, matching the full OpenRGB mode set for this device.
- **Correct per-effect color controls**: Effects now show the right number of color buttons matching the hardware protocol — per-port colors for Static/Breathing, 2 mode-specific colors for Staggered/Tide/Runway/Mixing, 3 for Color Cycle, 4 for Tunnel/Render, 1 for Stack/Meteor/Groove, and no color controls for Rainbow Wave/Spectrum Cycle/Neon/Voice/Stack Multi Color.
- **Real fan RPM from hardware**: Kernel driver now queries the hub via USB GET_REPORT (Input Report 0xe0) and exposes actual RPM per port at `/proc/Lian_li_SL_INFINITY/Port_X/fan_rpm` (read-only). The app reads these instead of faking RPM from the curve.
- **Update checker**: New "Check for updates on startup" toggle in Settings (on by default). On launch the app fetches `VERSION.md` from GitHub, compares with the running version using semantic versioning, and offers to open the releases page when an update is available.
- **CachyOS / Clang kernel support**: New installer option (5) for CachyOS and Arch systems built with a Clang kernel. Passes `LLVM=1` to the kernel module build automatically.

### Fixed
- **Lighting color data layout**: The interleaved 72-byte color pattern used by all multi-color effects (Staggered, Tide, Runway, Mixing, Meteor, Groove, Color Cycle, Tunnel, Render) was incorrectly treating OpenRGB's byte offsets as LED indices and multiplying by 3, spacing the data 3x too wide. The hardware received garbled color data. Now matches OpenRGB's `SetChannelMode` exactly.
- **Color button enable state**: Mode-specific color buttons (Color 1/2/3/4) were incorrectly disabled based on which physical fan ports were connected. Now only per-port effects (Static, Breathing) disable buttons for empty ports; mode-specific buttons are always enabled.
- **LED settings persistence**: `resetToDefaults()` now explicitly saves via `saveLightingSettings()` so reset values survive a restart. Added `m_isLoading` guard and `blockSignals()` in `loadLightingSettings()` to prevent spurious saves during load. `onSpeedChanged()` now saves. `onDeviceConnected()` now reapplies the current effect to hardware.
- **Fan speed commit command**: Kernel driver now sends the `0xe0 0x50` commit command after each per-port speed write, matching the protocol observed in Windows USB captures. Without this the hub firmware may not apply buffered speed changes.
- **RPM query via direct USB**: The initial `hid_hw_raw_request(HID_INPUT_REPORT)` returned `-EAGAIN` because the Linux HID subsystem routes Input reports through the interrupt endpoint. Replaced with a direct `usb_control_msg()` to bypass this restriction.

### Changed
- **Version**: Bumped to 1.2.0.

---

## [1.1.0] - 2026-02-25 — Fan profile controls & versioning

### Added
- **CPU/GPU fan control source**: New selector on the Fan Profile page to choose whether curves follow CPU or GPU temperature, with GPU temperature support for NVIDIA/AMD/Intel (falling back gracefully when unavailable).
- **Per-port target temp/RPM editor**: Numeric controls for temperature (°C/°F, following Settings) and RPM per fan port, wired into the custom fan curves so you can set concrete points like “50 °C → 1000 RPM” and have the curve update accordingly.
- **Custom port names**: Port column in the fan table is now editable, allowing per-port labels (e.g. "CPU Rad", "Top Intake"), persisted across sessions.
- **Global °C/°F toggle**: New fan temperature unit option on the Settings page; Fan Profile table, Temp editor, curve X‑axis, and System Info CPU/GPU temperatures all respect the selected unit.

### Changed
- **Versioning**: Application version is now read from `VERSION.md` at build time; a generated header drives `QApplication::applicationVersion()` and the sidebar version label so they always match the current build.
- **Installer**: Bazzite OS support is integrated into the main `install.sh` menu (option 4), and the dedicated `install-bazzite.sh` script has been removed.

### Fixed
- **Version label**: Sidebar version text now reflects the actual application version instead of a hardcoded `v1.0.0`.

---

## [1.0.0] - 2025-12-26 — Bazzite & UI polish

### Added
- **Bazzite OS support**: Installer for immutable (rpm-ostree) systems.
  - Kernel module installed to `/usr/local/lib/modules/` (writable location).
  - Application installed to `/usr/local` prefix.
  - Installs only missing dependencies; proper checks for `libusb1-devel` and `hidapi-devel`.
  - Uses `--allow-inactive` flag for `rpm-ostree install`.
- **Multi-distro installer**: Interactive menu to select distribution type (Debian, RHEL, Arch).
- **Minimize to tray**: App can minimize to system tray instead of closing.
- **Kernel logging toggle**: In-app toggle to enable/disable kernel module logging; hardened debug print behavior.
- **Logo light/dark mode**: Logo adapts to light and dark themes; logo fix for correct display.

### Changed
- Updated Bazzite installer script (`install-bazzite.sh`) for immutable system constraints.

### Fixed
- Logo display in light and dark mode.

---

## 2025-11-03 — Lighting, docs & packaging

### Added
- **Per-port RGB colors**: Per-port color control for lighting.
- **Per-port breathing colors**: Breathing effect configurable per port.
- **Lighting debug toggle**: UI option to aid lighting debugging.
- **Lighting persistence**: Lighting settings are saved and restored.
- **Desktop integration**: Desktop file and install rules for Application Launcher (e.g. KDE/GNOME).
- **Install/uninstall scripts**: `install.sh` and `uninstall.sh` for driver + app.
- **Auto-load kernel module**: Module loads on boot (`Lian_Li_SL_INFINITY`).

### Changed
- **Executable rename**: Application binary renamed to **LLConnect3**.
- **README overhaul**: Clearer install steps, supported distros, and usage.
- **System Info page**: Text moved lower below circles; reduced bottom spacing.
- **Fan profile assignment**: Correct profile tracked and displayed per port.

### Fixed
- **RGB lighting**: Added udev rule and improved HID device detection.
- **Static color**: Correct behavior for all 4 ports with proper dual-channel mapping.
- **Demo display**: Shows all 4 fans correctly.

---

## 2025-11-01

### Added
- Desktop file and install rules for Application Launcher integration.

---

## 2025-10-20

### Changed
- README updates.

---

## 2025-10-05 — Fan profiles & static color

### Added
- **Static Color lighting**: Static color mode for RGB control.
- **Customizable fan profiles**: User-defined fan profiles.
- **Per-port fan size**: Configuration for fan size per port.
- **Per-port custom fan curves**: Custom curves with dBA-calibrated defaults.

### Changed
- Documentation updated for new lighting and fan features.

---

## 2025-10-04

### Added
- **Manual fan configuration UI**: UI for manual fan setup.
- **Fan profile display**: Improved display of fan profiles.
- **Fan-only kernel driver**: Kernel driver focused on fan control with OpenRGB compatibility.

---

## 2025-10-02 — Protocol & per-port control

### Added
- **Protocol documentation**: Wireshark-based protocol documentation.
- **Individual port control**: Per-port control for SL-INFINITY fan hub.

---

## 2025-09-30 — Initial driver & app

### Added
- **L-Connect3 Linux driver and application**: Complete Linux support for Lian Li SL-Infinity hub.
- **Lian Li SL-Infinity fan control**: Kernel driver and Qt app for fan and lighting control.

---

## 2025-09-29 — Project bootstrap

### Added
- **Qt main window**: Qt Creator–compatible main window UI.
- **GPLv2 license**: Project under GPLv2; GitHub repository references updated.

### Changed
- Build files cleaned up; proper `.gitignore` added.

### Fixed
- CMake conditional target include directories corrected.

### Notes
- Initial commit: L-Connect3 Linux — native Lian Li device control application.

---

*Changelog generated from git history. For exact commits, see the repository log.*
