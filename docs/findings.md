# 🔎 Findings

What was broken on stock Fedora 45 on the Dell XPS 16 DA16260, how it was tracked down, and why each fix looks the way it does. The short version is the table below; open the dropdowns for the debugging notes.

✅ fixed, ⚠️ partly fixed or open, ⛔ blocked upstream, ℹ️ not a Linux problem

## Summary

| | Area | Status | Fix |
| --- | --- | :---: | --- |
| 🌈 | [VRR](#display-vrr) | ✅ | kernel patch 0029 reads the DisplayID Adaptive Sync range |
| ✨ | [Panel self refresh](#display-panel-self-refresh) | ✅ | PSR2 with selective fetch and Early Transport, driver defaults (`dell-xps-ptl-config` 1.7) |
| 🌗 | [HDR](#display-hdr) | ✅ | `libdisplay-info` 0.3.0-2.fc45.1 reads the DisplayID 2.0 HDR and luminance blocks |
| 🔐 | [Secure Boot](#secure-boot) | ✅ | kernel-install hook signs with the akmods key |
| 📷 | [Camera](#camera-ipu7) | ✅ | `intel-ipu7-kmod` with ACPI, `intel-ipu7-camera`, `v4l2-relayd` |
| 🙂 | [IR camera](#ir-camera-himax-hm1092) | ✅ | kernel 301.2: 19.2 MHz hm1092, ipu-bridge entry; Gaze face unlock on the lock screen |
| ⚡ | [NPU](#npu) | ✅ | `intel-npu-driver` 1.38 with Intel's compiler |
| ❄️ | [Thermal](#thermal) | ✅ | thermald waits for the sensors before starting |
| 🎚️ | [Power profiles](#power-profiles) | ✅ | tuned profiles that set both platform profile handlers |
| 💡 | [Ambient light](#ambient-light) | ✅ | plasma-light-and-presence |
| 👤 | [Presence sensor](#presence-sensor) | ⛔ | camera based, needs Intel or Synaptics |
| 🤖 | [Copilot key](#copilot-key) | ✅ | input-remapper maps F23 to F19 |
| 🔌 | [External displays](#external-displays) | ℹ️ | refresh rate depends on the dock or adapter |
| 🎬 | [Codecs, fingerprint, haptics](#not-hardware-problems) | ℹ️ | not hardware problems |

The kernel in use is `7.3.11-300.1.dellptl` with the patches in `packages/kernel/series`: 0020, 0029, 0031 to 0033 and 0038. 0035, 0036 and 0039 were dropped in 7.3.11 because they are in mainline 7.3, and 0029 was rebased on the 7.3 DisplayID parsing. 0040 (the revert of the 7.2.11 OT25 DAI switch that left no sound card) was dropped in 7.2.15 because stable 7.2.12 took the missing cs35l56 side (86c8360c97f6).

## Display: VRR

The panel's `vrr_range` was `0/0`. The EDID has no legacy range descriptor, only a DisplayID 2.x Adaptive Sync block (tag `0x2b`, 20 to 120 Hz), which stock DRM ignores. Patch **0029** fills `monitor_range` from it. KDE then reports VRR as capable, but its policy defaults to "Never", so set it to "Automatic".

<details>
<summary>How it was found</summary>

- Stock `7.2.9-300.fc45` carries none of Omarchy's `linux-ptl` patches. Checked by searching for each patch's unique log string in `xe.ko` and in the decompressed `vmlinuz`.
- Chrome YouTube stutter: `chrome://gpu` already showed hardware video decode. The stutter went away with the patched kernel.
- Kernel packaging: Fedora dist-git f45 at `kernel-7.2.9-300`, patches added as `Patch1001` onwards with `ApplyOptionalPatch`, `buildid .dellptl`. They apply cleanly on top of `patch-7.2-redhat.patch`.

</details>

## Display: panel self refresh

The current setup is **PSR2 with selective fetch and Early Transport**, the deepest mode this panel offers, with the driver's defaults (`enable_psr=-1`). `dell-xps-ptl-config` 1.7 no longer sets `enable_psr2_sel_fetch=0`. The panel has no Panel Replay (`Panel Replay = no`), so there is nothing further to enable.

```text
$ sudo head -7 /sys/kernel/debug/dri/0/i915_edp_psr_status
Sink support: PSR = yes [0x04] (Early Transport), Panel Replay = no, ...
PSR mode: PSR2 enabled (Early Transport)
PSR2 selective fetch: enabled
```

`[0x04]` is the panel's PSR version byte: 0x03 is PSR2 with Y coordinates, 0x04 adds Early Transport. Updating from 1.6 rebuilds the initramfs; a leftover `/etc/modprobe.d/dell-xps-ptl-xe.conf` from the trial can be deleted.

<details>
<summary>Panel Replay and the first patch set (0020, 0028)</summary>

- `dmesg`: `Applying disable Panel Replay quirk`. Upstream turns Panel Replay off for the LGD OLED on XPS 14 (`1028:0db9`) and XPS 16 (`1028:0dba`), because AUX-less ALPM wake and sleep make the cursor lag. The panel then falls back to PSR2 with selective fetch.
- **0028** replaced that quirk with a workaround: leave Panel Replay on frontbuffer activity, re-enter after 50 ms idle. It is no longer applied.
- **0020** programs `PR_ALPM_CTL` only when Panel Replay is actually active. Still applied.

</details>

<details>
<summary>DSB poll errors, FIFO underruns and a stuck PSR on 300 and 300.1</summary>

- DSB poll errors already on `300` (187 in one boot). Opening Spectacle's screenshot overlay was followed within 0.6 s by `[CRTC:151:pipe A] DSB 0 poll error` (22 times), then `CPU pipe A FIFO underrun`, then `Timed out waiting for PSR Idle for re-enable` about 8 times a second (500+), with heavy artifacts on every mouse move. VRR on or off made no difference.
- The timeout message comes from `__psr_wait_for_idle_locked()`, which 0028's delayed Panel Replay re-enable calls on every frontbuffer flush.
- Recovery without a reboot: `kscreen-doctor --dpms off; sleep 3; kscreen-doctor --dpms on` re-initializes PSR. Writing `i915_edp_psr_debug` does not work, because Secure Boot lockdown blocks debugfs writes.

</details>

<details>
<summary>The ALPM fast wake quirk and the move to PSR1 (300.2)</summary>

- Root cause candidate: "drm/i915/alpm: Add a quirk to keep the fast wake ahead of the IO buffer wake" v2 (Jake Steinman, intel-gfx, Message-ID `20260903131724.49496-1-j@metarealtyinc.ca`, not merged). On the LG `00:22:b9` panel the spec formulas give fast wake equal to IO buffer wake (11 and 11 lines at 3200x2000@120), and every ALPM link wake then fails with a Link CRC error (70 of 71 polls). Fast wake above IO wake gives 0 of 71. v1 was generic; Intel (Jouni Högander) asked for a panel quirk, hence v2.
- `300.2` is 0020, 0029 and the quirk as **0034**, without 0028, so Panel Replay stays off through the upstream quirk and the display runs PSR2.
- Result: 0 PSR idle timeouts, DSB poll errors and underruns (hundreds before). But PSR2 selective updates then misbehave exactly as the patch author predicted: UI glitches and a screen that feels frozen.
- `xe.enable_psr2_sel_fetch=0` fixes that. On display version 20 and later PSR2 needs selective fetch, so this ends up as PSR1 (`PSR mode: PSR1 enabled`, status `SRDENT`). PSR1 does not use ALPM, so the quirk is inactive there but harmless.

</details>

<details>
<summary>Back to PSR2 (300.3 onwards)</summary>

- The quirk's author withdrew 0034 on 2026-09-23, since fast wake above IO wake is what stops PSR2 selective updates. `300.3` dropped it and added 0035 to 0037 from mainline 7.3.
- PSR2 trial from 2026-10-09 to 2026-10-12 on `300.3` and `301.2`, with an empty `/etc/modprobe.d/dell-xps-ptl-xe.conf` overriding the package option: no glitches or freezes seen. The journal shows two short bursts of `[PLANE:125:plane 4A] fault` and `[PLANE:35:plane 1A] fault` in four days, one as the polkit dialog opened, with nothing visible on screen. The unmerged intel-gfx series "Fix stale selective fetch enable bit" (2026-09-09) addresses a related stale per-plane fetch state.
- `dell-xps-ptl-config` 1.7 drops the option, so the driver defaults pick PSR2.

</details>

## Display: HDR

HDR works: Plasma detects the panel as HDR capable with its real luminance, 525 nits peak, 400 nits frame average and 0.0005 nits black, and HDR is turned on under System Settings, Display & Monitor.

```text
$ kscreen-doctor -o | grep -iA6 hdr
	HDR: enabled
		Peak brightness: 525 nits
		Max average brightness: 400 nits
		Min brightness: 0.0005 nits
	Wide Color Gamut: enabled
```

Stock Fedora shows "HDR: incapable". The driver is not the problem: `xe` offers `HDR_OUTPUT_METADATA`, the `Colorspace` property with `BT2020_RGB` and `max bpc` 10 on eDP-1. The panel declares HDR only in a DisplayID 2.0 extension, with no CTA-861 extension at all, and libdisplay-info 0.3.0, the EDID library KWin uses, looks for HDR only in CTA-861 blocks.

| EDID block | What the LG panel (`LGD 0x1989`) declares |
| --- | --- |
| DisplayID 2.0 Display Interface Features (0x26) | 10 bpc RGB; DCI-P3 and BT.2020 with SMPTE ST 2084 (PQ) |
| DisplayID 2.0 Display Parameters (0x21) | 400 cd/m² full screen, 525 cd/m² on a 10% window, 0.0005 cd/m² minimum, 12 bpc native |

`libdisplay-info` 0.3.0-2.fc45.1 in the xps-fedora COPR carries three patches:

1. **0001**: DisplayID 2.0 data block parsing, upstream commit 788c0563 from 0.4.0.
2. **0002**: [libdisplay-info MR 210](https://gitlab.freedesktop.org/emersion/libdisplay-info/-/merge_requests/210) by Sean Paul (ChromeOS), not merged: Display Interface Features as a fallback for HDR and BT.2020 detection. On its own it makes HDR capable, but KWin still shows peak and average brightness as "unknown".
3. **0003**: ours, the panel luminance from the Display Parameters block as the HDR static metadata (10% window maximum as peak, full screen maximum as frame average).

It stays on 0.3.0, so the library version (`libdisplay-info.so.3`) and every symbol Fedora's KWin uses are unchanged; the 64 upstream tests pass.

<details>
<summary>How it was found</summary>

- `edid-decode /sys/class/drm/card0-eDP-1/edid` shows the two DisplayID 2.0 blocks above; a small ctypes script against `libdisplay-info.so.3` showed `pq` and `bt2020_rgb` false and all luminance 0.
- KWin 6.7.5 (`drm_output.cpp`) offers HDR only when the connector has `HDR_OUTPUT_METADATA`, `Colorspace` with BT.2020 and the EDID reports PQ and BT.2020. `KWIN_FORCE_ASSUME_HDR_SUPPORT=1` skips the EDID check but leaves the luminance unknown.
- `LD_LIBRARY_PATH` cannot be used to test a library in KWin: `kwin_wayland` has `cap_sys_nice`, so the loader ignores it. The patched library has to be installed as a package.
- With "unknown" luminance a manual peak brightness override in Display settings is easy to set too high; set it back to automatic so Plasma uses the panel's 525 nits.

</details>

## Secure Boot

`dell-xps-ptl-config` ships `10-sign-dellptl.install`, a kernel-install plugin that runs before `20-grub.install`. It removes every signature from `vmlinuz` with `sbattach --remove` and signs it again with the akmods key. Kernel modules are signed during the kernel build with a temporary key built into that kernel, so only `vmlinuz` needs the MOK key. akmods signs the out-of-tree modules with the same akmods key.

<details>
<summary>Why strip the signatures first</summary>

Local Fedora kernel builds come signed with the untrusted "Red Hat Test Certifying CA" (`signkernel 0`). `sbsign` adds a second signature after it, and some shim versions only check the first one.

</details>

## Camera (IPU7)

Hardware: IPU7.5 (`8086:b05d`) and an OV08X40 behind the Intel CVS vision chip (`INTC10E1`, USB `06cb:0701`). Stock Fedora loads the staging `intel_ipu7`, `intel_ipu7_isys` and `intel_cvs`, which give raw Bayer nodes only: no image processor (PSYS) and no HAL. RPM Fusion's IPU6 stack does not help either, its HAL asks for `libcamhal/plugins/ipu75xa.so`, which only exists in Intel's IPU7 HAL.

The fix is Omarchy's `intel-ipu7-camera` split into two Fedora specs, an akmod and the userspace, with the same pinned commits and patches. akmod rather than DKMS, the same layout as RPM Fusion's `intel-ipu6-kmod`, and akmods signs with the key that is already enrolled.

<details>
<summary>Problems on the way</summary>

1. **Firmware**: Fedora's `intel-vsc-firmware` already ships `ipu7ptl_fw.bin`, so it is not shipped again.
2. **`intel-vision-drivers`** is not needed, 7.2 has `intel_cvs` in tree.
3. **ACPI build fails on Fedora**: `serdes-pdata.h` includes `media/i2c/lt6911uxe.h` because Fedora enables the mainline `CONFIG_VIDEO_LT6911UXE=m`, and mainline has no such header. Omarchy's kernel does not enable it.
4. Building without ACPI gave a black camera (`intel_ipu7_isys: no subdevice info provided`). The async notifier that binds sensors through `ipu_bridge` and CVS is only compiled with `CONFIG_INTEL_IPU_ACPI`, so `BUILD_INTEL_IPU_ACPI=1` is required.
5. With ACPI back on, an outdated LT6911 path breaks the build (`set_csi2()` called with 3 of 4 arguments). Patch **0101** force-includes a header that undefines the LT6911 Kconfig symbols for this module build only.
6. **The out-of-tree modules did not win**: depmod kept picking `kernel/drivers/staging/media/ipu7/` over `extra/intel-ipu7/`, and the out-of-tree PSYS then hung off the in-tree bus (`deferred probe pending`, no `/dev/ipu7-psys0`). Per-module `override` lines in `depmod.d` were ignored; `search updates extra built-in weak-updates` works.
7. **HAL build**: Fedora's jsoncpp lives in `/usr/include/json`, but the HAL includes `jsoncpp/json/json.h`. A symlink in the build staging directory fixes it.
8. **Bogus Provides**: `gstreamer1.prov` loads the plugin to list its elements, the HAL logs to stdout while probing, and those lines became `Provides`. The generator is turned off for this package.
9. **`v4l2-relayd`**: Fedora's generator starts `v4l2-relayd@<name>` for every `/etc/v4l2-relayd.d/*.conf`, so `ipu7.conf` is enough. Its unit has `LimitNPROC=1` and an empty capability set, which would stop the multithreaded HAL. The drop-in relaxes that, orders it after `camera-init.service` and opens up the device sandbox. The loopback card keeps Fedora's label "Intel MIPI Camera" (`/dev/video50`).

</details>

<details>
<summary>Initramfs regression (2026-10-07)</summary>

After `dell-xps-ptl-config` 1.1 ran `dracut --regenerate-all`, host-only dracut put the IPU7 akmod modules into the initramfs without `intel/ipu/ipu7ptl_fw.bin`. The bus driver probed at about 2 s, before the root filesystem mounted at about 15 s, failed with `-ENOENT` and never retried: no `/dev/ipu7-psys0` and no camera.

Fixed in `intel-ipu7-camera` 1.0.6-3 with `omit_drivers` for the IPU7 modules in `/usr/lib/dracut/dracut.conf.d/90-intel-ipu7-camera.conf`. Live recovery: `echo 0000:00:05.0 > /sys/bus/pci/drivers/intel-ipu7/bind`, then restart `v4l2-relayd@ipu7`. Anything that regenerates the initramfs can pull firmware dependent drivers into early boot.

</details>

<details>
<summary>Camera opens only once, or not at all (2026-10-08)</summary>

Two separate causes, both seen as `PSysDevice: Failed to open psys device Device or resource busy` in the relay log and `intel_ipu7_psys: Runtime PM failed (-16)` in the kernel log. The CVS vision chip (`/sys/bus/i2c/devices/i2c-INTC10E1:00`) and the IPU7 PCI device then show `error` in `power/runtime_status`, and that state only clears with a reboot.

1. **BIOS `HPDSensor=IntelHPD`**: the camera does not open at all, even right after boot. Intel's presence detection keeps the vision chip. The setup screen has no option for it; read and set it from Linux with `dell-wmi-sysman`, it applies on the next boot:

   ```bash
   sudo cat /sys/class/firmware-attributes/dell-wmi-sysman/attributes/HPDSensor/current_value
   echo MSHPD | sudo tee /sys/class/firmware-attributes/dell-wmi-sysman/attributes/HPDSensor/current_value
   ```

2. **The vision chip fails to resume from runtime suspend**: with `MSHPD` the first camera session after boot works, but once the chip suspends it never comes back, so every later open fails. `dell-xps-ptl-config` 1.4 ships a udev rule that keeps only the vision chip awake (`power/control=on`); the IPU7 still suspends and resumes normally. Not yet reported upstream.

Do not use `unbind` on `0000:00:05.0` as a reset: the IPU7 driver crashes in `ipu7_psys_remove` (`ipu7_dma_free`, `find_iova`) and only a reboot recovers.

</details>

<details>
<summary>Camera stuck after a USB IO bridge reset (2026-10-16)</summary>

The OV08X40 sits behind the CVS vision chip and gets its power and GPIOs through the Synaptics SVP7500 USB IO bridge (`06cb:0701`, usb 3-3). Once, while the camera streamed, the bridge dropped off USB and came back (`usb 3-3: USB disconnect`, then `INT3472:01-avdd: failed to disable: -ENODEV`). `intel_cvs` probed again and its link to CSI2 port 0 was gone, so the HAL only logged `Poll: Device node fd 22 poll timeout`.

Restarting `v4l2-relayd@ipu7` then crashed the driver: after `stream stop time out`, `ipu7_isys_csi2_disable_streams` read the missing remote pad (`kernel NULL pointer dereference 0x20`). The relay stayed `<defunct>` holding the stream locks and only a reboot brought the camera back. The same code is in mainline `staging/media/ipu7`.

`intel-ipu7-kmod` 1.0.6-4 (`0007`) skips the missing source and still stops the receiver, so the relay can exit. The bridge reset itself is not explained yet; autosuspend is already off for it.

</details>

<details>
<summary>PipeWire crashes when a camera app opens (2026-10-19)</summary>

Opening Kamoso crashed PipeWire in `spa_v4l2_use_buffers` (`libspa-v4l2.so`). The app asked for fewer buffers than the 16 the `v4l2loopback` device hands out once the relay streams, and PipeWire 1.6.9 walked all 16 entries of the app's shorter buffer list. Upstream fixed it in master as `7a8e4938` ("spa: v4l2: do not walk past the buffers the caller provided"), not yet in 1.6.x. The second crash, in `mmap_read`, was a dequeued buffer index that was never queued (upstream `682932a6`, "spa: v4l2: skip a dequeued buffer that was never queued"). `pipewire` in `thunderbirdtr/intel-ai-stack` carries both, from `rebuilds/pipewire/` (1.6.11-1.fc45.1.ovstack; 1.6.11 has neither).

</details>

<details>
<summary>Yellow picture with red and blue corners: the wrong module tuning (2026-10-19)</summary>

The picture had a yellow cast, with red and blue tints toward the corners. The neutral-pixel R−G / B−G, measured in thirds (left, centre, right), was +6.6/−7.3, +10.1/−5.1, +7.9/−11.6. Intel's HAL only has tuning for its reference module `KAFE799`. The XPS 16 module is `BBG809N3A`: ACPI `_DDN` of the sensor, and `BBG809` in the module EEPROM next to Dell's part number. Windows uses two things that Linux was missing:

- **Tuning.** Dell's driver (YMY0G) ships `OV08X40_BBG809N3A_PTL.aiqb` and 19 other OV08X40 module tunings.
- **Calibration.** It reads per-module calibration (lens shading and AWB) from the module EEPROM at I2C `0x50` on the USB IO bridge bus (`NVMStartAddr` 4096 in its INF). The HAL can load NVM from a file (`nvmOverwrittenFile`), and `intel-ipu7-camera` 1.0.6-6 adds that file to the OV08X40 config: `/var/lib/intel-ipu7-camera/ov08x40-uf.nvm`.

With both, the thirds are +3.2/−6.0, +1.0/−1.7, +1.5/+0.2. The Dell files are not redistributable, so `dell-xps-ptl-config` 1.8 has `sudo dell-xps-ptl-camera-tuning` to do it on the machine. Dell's server refuses scripted downloads, so YMY0G is downloaded in a browser; the tool finds it in `~/Downloads` (or takes `--driver <file>`) and checks its sha256. It reads the EEPROM once while the camera streams, then installs the tuning for the module it found over the KAFE799 one (keeping Intel's as `.intel`) and installs the NVM. `--restore` undoes it.

The EEPROM is only powered while the sensor streams. The SVP7500 bridge hangs on an I2C transfer nobody answers: `i2cdetect` on that bus wedged it, and the `usbio` driver then oopsed in `usbio_bulk_msg` after the bridge disconnected. Do not probe that bus.

</details>

## IR camera (Himax HM1092)

The Windows Hello IR sensor is a Himax HM1092 (ACPI `HIMX1092`, `\_SB_.LNK0`). Power, reset and the IR flood LED come from `INT3472:00`, which already exposes `/sys/class/leds/HIMX1092_00::ir_flood_led`. The three `OVTI01AF` entries are disabled BIOS placeholders.

It **works** on kernel `7.2.9-301.2.dellptl` with `intel-ipu7-kmod` 1.0.6-3: 648x368 10-bit greyscale at 30 fps on CSI2 port 2, with the RGB camera unaffected. The earlier "blocked by CVS" conclusion was wrong. The sensor is wired straight to the IPU7 (`bind hm1092 17-0024 nlanes is 1 port is 2`); only the sensor driver was missing the 19.2 MHz clock setup Dell uses.

<details>
<summary>Patches (PR #22)</summary>

- `0033` Jake Steinman, linux-media 2026-10-10 ([series 31855](https://patchwork.linuxtv.org/project/linux-media/list/?series=31855)): ACPI `HIMX1092` and a configuration table picked by clock rate, with the 19.2 MHz one (648x368, PLL 19.2 MHz x 94 / 10 = 180.48 MHz link). On top of Ramshouriesh R's v6 driver (`0031`, `0032`). Tested by him on a DA16260, here on a second one.
- `0038` ours: `-EPROBE_DEFER` until ipu-bridge has created the fwnode endpoint, the part of our old ACPI patch that 0033 lacks.
- `0039` `media: ipu-bridge: Add Himax HM1092 IR sensor`, mainline [4fdb0342f05e](https://github.com/torvalds/linux/commit/4fdb0342f05e) (7.3).
- `intel-ipu7-kmod` `0006`: Y10 and Y10P capture formats, patch 2 of the same series ported from staging/ipu7 to the ipu7-drivers tree. Without it no monochrome sensor can be captured.
- `intel-ipu7-kmod` `0008`: Y10 shares the RAW10 data type, so the driver took it for Bayer and setting the IR crop hit `WARN_ON` in `ipu7_isys_convert_bayer_order` on every capture, tainting the kernel. Since 1.0.6-5 Y10 is reported as not Bayer. Mainline staging/ipu7 has the same code.

</details>

<details>
<summary>How we got here</summary>

- 300.1 (2026-10-06): the v6 driver plus our ACPI ID probed, but failed with `external clock 19200000 is not supported`. With the ipu-bridge entry present and hm1092 failing, the ISYS notifier never completed and the RGB camera broke too, so the entry was dropped until the sensor driver worked.
- We first blamed the CVS bridge, which only handles port 0. The IR sensor never goes through it: it sits on CSI2 port 2 directly ([omarchy#8641](https://github.com/omacom/omarchy/issues/8641), [fix pack findings](https://github.com/HritwikSinghal/svp7500-camera-fix-pack)).
- 301.2 (2026-10-11): with the 19.2 MHz configuration the sensor binds, the notifier completes and both cameras work.

</details>

<details>
<summary>Capturing a frame</summary>

The raw ISYS nodes are root only on purpose (`71-ipu7-hide-isys.rules` from `intel-ipu7-camera`). The IR flood LED is `/sys/class/leds/HIMX1092_00::ir_flood_led`; nothing in the kernel drives it, userspace switches it around a capture.

```
media-ctl -d /dev/media0 -l '"Intel IPU7 CSI2 2":1 -> "Intel IPU7 ISYS Capture 16":0 [1]'
media-ctl -d /dev/media0 -V '"Intel IPU7 CSI2 2":0 [fmt:Y10_1X10/648x368]'
media-ctl -d /dev/media0 -V '"Intel IPU7 CSI2 2":1 [fmt:Y10_1X10/648x368 crop:(0,0)/648x368]'
sudo v4l2-ctl -d /dev/video16 --set-fmt-video=width=648,height=368,pixelformat='Y10 '
echo 1 | sudo tee /sys/class/leds/HIMX1092_00::ir_flood_led/brightness
sudo v4l2-ctl -d /dev/video16 --stream-mmap --stream-count=10 --stream-to=ir.raw
echo 0 | sudo tee /sys/class/leds/HIMX1092_00::ir_flood_led/brightness
```

Y10 is 16 bits per pixel with 1344 bytes per line; shift right by 2 for 8 bit. Exposure is fixed for now (mean level about 66 of 255 at arm's length in a dark room); there is no auto exposure yet.

</details>

<details>
<summary>Face login (Gaze)</summary>

[Gaze](https://github.com/GunduLabs/gaze) 0.3.9 (COPR `gundulabs/gaze`, `gaze-kde`) works IR only: enrollment, `gaze auth`, PAM (checked with `pamtester` on a separate service first) and hands-free unlock on the KDE lock screen, with the password field still working as a fallback. A phone photo of the enrolled face is rejected.

- `gazed` only captures from a kernel `/dev/video*` node and GStreamer cannot read Y10, so a relay converts the IR stream to GREY into a v4l2loopback node, `/dev/video42` "Dell IR Camera". It starts the sensor and the LED only while a client streams, using v4l2loopback's client usage event, like `v4l2-relayd` does for the RGB camera.
- Gaze has no sysfs LED emitter support, so the relay drives the LED and `emitter_enabled` stays `false`.
- `/etc/gaze/config.toml`: `rgb = ""`, `ir = "/dev/video42"`, `emitter_enabled = false`.
- `gaze-kde` puts Gaze in `/etc/pam.d/kde-smartcard` (the up-front biometric slot), `[success=done default=ignore]`, so a failed match falls through to the password. `sudo gaze-kde-pam disable` removes it.
- Not Howdy: its last stable release was in 2020.
- The relay ships in `dell-xps-ptl-config` 1.6 (`dell-xps-ptl-ir-relay.service`), started by a udev rule when hm1092 binds, because at boot the driver binds after `camera-init.service` loads it.
- **NPU:** Gaze runs its models on the NPU through onnxruntime's OpenVINO provider from the `intel-ai-stack` COPR, about 8 to 16 times faster than CPU per model ([benchmarks](benchmarks.md#-face-login-gaze-on-the-npu)). Instead of the symlinks under `/usr/lib/gaze/runtimes` that Gaze's docs describe, point `gazed` at the system library with its `ORT_DYLIB_PATH` override and set `[inference] execution_provider = "openvino"`, `device = "npu"`. `gaze doctor` then still warns that the runtime is "not registered"; the benchmark lines showing `openvino / npu` are what count. Needs onnx 1.22.0-2 or newer: earlier builds abort on a duplicate `onnx-ml.proto`.
- Still to do: auto exposure.

</details>

## NPU

Fedora's `intel-npu-driver` is built with `ENABLE_NPU_COMPILER_BUILD=OFF` and ships only `libze_intel_npu.so`, so OpenVINO 2026.4 fails with `Unsupported configuration key: NPU_MAX_TILES`. The package here is Fedora's spec updated to 1.38, built from source, plus an `intel-npu-compiler` subpackage with Intel's prebuilt compiler.

<details>
<summary>Details</summary>

- Intel's 1.38 release ships the compiler prebuilt: `libopenvino_intel_npu_compiler.so` and `_loader.so`.
- Driver and compiler versions have to match: 1.32 loads `libnpu_driver_compiler.so`, 1.38 loads `libopenvino_intel_npu_compiler_loader.so`.
- Fedora's `intel-npu-firmware` works; Intel's newer `vpu_50xx_v1.bin` is not needed.

</details>

## Thermal

`thermald` was inactive after every boot. `dell-xps-ptl-config` adds a drop-in that clears the fallback marker and waits up to 30 s for RAPL, coretemp and `TCPU` before starting. thermald then keeps running and puts every zone into `user_space`. `intel-lpmd`, `tuned` and `tuned-ppd` run fine as they are.

<details>
<summary>Why thermald stopped</summary>

- Fedora's unit already passes `--adaptive`, and Panther Lake (`6:204`) is adaptive only in thermald 2.5.13.
- The first start at boot logs `NO RAPL sysfs present`, `No coretemp sysfs found`, then `Adaptive policy couldn't create any zones`. thermald writes `/run/thermald/ignore_adaptive`, exits, and systemd restarts it in non-adaptive mode, which refuses the CPU (`Unsupported cpu model`).
- Dell's data vault (`INTC10D4:00/data_vault`) is fine. Started after the sensors exist (`SEN1` to `SEN7`, `TCPU`, `TCPU_PCI`, RAPL, coretemp), thermald works.

</details>

## Power profiles

The machine has two platform profile handlers, and KDE's power saver never reached either of them. `dell-xps-ptl-config` ships `xps-ptl-powersave`, `xps-ptl-balanced`, `xps-ptl-balanced-battery` and `xps-ptl-performance` tuned profiles that set each handler by name, and maps tuned-ppd to them.

| KDE profile | Dell thermal mode | SoC slider | Notes |
| --- | --- | --- | --- |
| 🍃 Power saver | quiet | low-power | EPP power, no turbo |
| ⚖️ Balanced | balanced | balanced | |
| 🚀 Performance | performance | performance | EPP performance |

Use KDE's slider or `sudo tuned-adm profile xps-ptl-...`. tuned-ppd has no `powerprofilesctl`, and power-profiles-daemon must not be installed, it conflicts with tuned-ppd.

<details>
<summary>Details</summary>

- `dell-pc` offers cool, quiet, balanced and performance (the BIOS `ThermalManagement` modes Cool, Quiet, Optimized and UltraPerformance, switched at runtime). Intel's "SoC Power Slider" offers low-power, balanced and performance. The legacy `/sys/firmware/acpi/platform_profile` only offers what both share, balanced and performance, so tuned's power saver request reached neither.
- tuned-ppd's original `/etc/tuned/ppd.conf` is kept as `ppd.conf.dell-xps-ptl.orig` and restored on removal.
- In 1.3 tuned-ppd's `sysfs_acpi_monitor` is turned off. It treated legacy platform profile changes it did not make as a firmware hotkey and switched back, undoing every power saver switch 1 ms later. The XPS has no such hotkey.

</details>

## Ambient light

PowerDevil 6.7.5 has no ambient light support, so [plasma-light-and-presence](https://github.com/onuralpszr/plasma-light-and-presence) adds a user service, a System Settings page and a Plasma widget. The light sensor is the ISH ALS through iio-sensor-proxy (`HasAmbientLight`, lux); readings only update while a client holds `ClaimLight`.

<details>
<summary>Pitfalls hit while building it</summary>

- KDE control path: `org.kde.ScreenBrightness/display0` (0 to 10000), `SetBrightness(value, flags)`; flag `0x1` hides the OSD. KDE sends `BrightnessChanged` on the root object and `PropertiesChanged` on the display, and announces unchanged values again, which must not count as user changes.
- iio-sensor-proxy only signals changes, so `LightLevel` is polled every tick; otherwise a smoothed value gets stuck when the room is steady.
- The session's start brightness is not taken as the preference; the learned offset is kept in `~/.local/state/plasma-light-and-presence/state`.
- The ALS reports **bursts of impossible values**: 1 lx in a dark room, but 15 338 and 114 697 lx for 0.5 to 1.5 s at a time, on both ALS devices. It is not the screen's own light, which moves it only 0 to 1 lx from 10 % to 90 %. Fix: 0.5 s sampling, drop anything above 40 000 lx, 30th percentile of a 6 s window, then smoothing.
- Wayland KDE has no `GetSessionIdleTime` and no logind IdleHint, so idle dimming is detected as a sharp drop (50 % or more) and the service waits for the restore.
- Widget: `DBusServiceWatcher.registered` only changes on events, so `NameHasOwner` is checked too. Popups need `Layout.minimumHeight` and `preferredHeight` in the panel or they collapse to the header.
- Icons are original (screen, sensor and light rays), not Dell trademarks, and named after the app id: KDE shortens unknown icon names at each dash inside Breeze first, so a `plasma-...` name turns into the Plasma logo.
- No systemd preset, because a preset enables the unit for every user. Users run `systemctl --user enable --now plasma-light-and-presence`.

</details>

## Presence sensor

Intel "Human Presence v2" (HID `0x200011`, model `HuP v2`, detection type facial) behind the ISH (`ish_ptl_39ceeaf8.bin`, firmware 5.8.1.7783). It is camera based: the Synaptics SVP7500 CVS (`06cb:0701`) runs the vision model on frames from the RGB sensor. Linux exposes it as iio `prox` (`hid-sensor-prox`); its own state field is only visible in the raw HID reports (`plasma-light-and-presence/tools/hpd-diag.py`).

**Not usable on Linux** (BIOS 1.8.2, kernel 7.2.9):

| Condition | Sensor |
| --- | --- |
| sysfs `_raw` reads | presence -1 / 65535 (no data) |
| buffered stream, camera idle | `NOT AVAILABLE`, then silent |
| ov08x40 runtime PM forced on, not streaming | `READY`, then silent |
| test `intel_cvs` with `ICVS_HOST_VISION_SENSING` | no change |
| BIOS `HPDSensor=IntelHPD` (default `MSHPD`) | the same, and the camera stops working; set it back to `MSHPD` (see Camera) |
| camera streaming to an app | about 4 s presence bursts, on motion only |

The CVS only sees frames while the host streams; nothing on Linux sets up its standalone mode, where the chip drives the sensor itself. Four ISH clients have no Linux driver: `1F050626-…`, `A7216DFB-…`, `BB579A2E-…`, `C1CC78B9-…`. This needs Intel or Synaptics and should be reported together with the CVS and IR thread.

## Copilot key

The key sends `LEFTMETA + LEFTSHIFT + F23`. xkeyboard-config 2.48 maps Shift+Super+`<FK23>` to `XF86Assistant`, and Qt 6.11 has no key for it, so KDE cannot bind it. `fkeys:basic_13-24` would fix it but also turns F20 (mic mute) and F21 and F22 (touchpad) into plain F keys. Instead input-remapper maps F23 to F19 and KDE binds Meta+Shift+F19 (`tools/copilot-key`). Upstream, Qt needs a `Key_Assistant` for `XF86Assistant`.

## External displays

- Direct HDMI from the laptop: 4K at 60 Hz works.
- USB-C works through DisplayPort Alt Mode. The top refresh rate depends on how many DisplayPort lanes the dock or adapter gives the monitor.
- Example: an Anker USB-C hub (`291a:8383`, VIA Labs hubs, AX88179 Ethernet, NS1081 card reader) runs USB 3 next to DisplayPort, so the monitor gets 2 lanes (about 8.6 to 13 Gbit/s). That is too little for 4K at 60 Hz or 1440p above 120 Hz, so a 1440p 144 Hz monitor went black or flickered at high rates and settled at 60 Hz. USB, Ethernet and the card reader work. Use 60 Hz, 4K at 30 Hz, or a 4 lane or Thunderbolt dock.

## Not hardware problems

- 🎬 **Codecs**: Fedora's `libva-intel-media-driver` has no H.264 or HEVC; RPM Fusion's `intel-media-driver` has them.
- 👆 **Fingerprint**: the DA16260 has no reader (Dell spec page, nothing on USB, I2C or SPI). `06cb:0701` is the CVS camera bridge. The machine has an IR camera for face login instead.
- 📳 **Touchpad haptics**: the touchpad is `2C2F:0033`. Omarchy's `dell-xps-touchpad-haptics` targets a Synaptics part, so it does not apply.
- ⌨️ **Keyboard backlight**: all levels work.

## Still open

- `xe` `[PLANE:135:plane 5A] fault`, also on the stock kernel. It shows up when a camera or video window opens in KWin, likely an overlay plane buffer freed while still on screen. No visible effect so far.
- Brief green flash when the camera opens, because the relay starts before the first ISP frame; a black splash source would hide it.
- thermald fix: confirm over several cold boots.
- SVP7500 USB IO bridge reset once while the camera streamed (2026-10-16); cause unknown.
- Battery: 10 to 15 hours in daily use so far; idle and sleep drain still to measure.
