# Omarchy on MacBookPro13,3

A guide to the combination of fixes that brought a **2016 15-inch MacBook Pro
with Touch Bar and the Apple T1 chip** into daily use with Omarchy. It connects
existing community projects with our model-specific repair work and shares the
experimental lid-wake workaround.

**December 10 update (`Omarchy 4.6.1-1` / `linux-omarchy 7.3.6-17`):**
- **Hybrid `suspend-then-hibernate` + encrypted hibernation working ([docs/hibernate.md](docs/hibernate.md)):**
  after closed-lid `s2idle` drained the battery to 0% in ~3h 42m on Dec 8 and
  default `platform` hibernate hard-hung during device freeze with a 4-core
  Intel MCE 3-strike watchdog timeout (`be00000000800400`), adding
  **`brcmfmac` + undocked `thunderbolt` unload/reload, `pm_async=0`,
  `HibernateMode=shutdown` (ACPI S5), `macbook-wakeup-trim` (stopping 3–4s
  spurious `s2idle` wakes), and parallel pre/post `t1bridge` Touch ID hooks**
  passed a `pm_test=devices` dry run, a 5.5-minute battery hibernate, a
  **1h 7m unplugged lid-close hibernate (`39% → 40%`)**, a 20s `s2idle` + RTC
  alarm test, and a short lid-close `suspend-then-hibernate` (`0.40s` lid-open
  wake, `HibernateDelaySec=15min` to 0 W encrypted hibernate). Bonus: full S5
  power-off also clears the T1 SEP's 64-load keybag handle table on every
  hibernate cycle.
- **Native Wayland GPU crash fixed in Omarchy `4.6.1-1`:** Mesa `26.3.1`
  advertised AMD GFX8 DRM modifier `0x02000001D0CA0400` (bit 31 set), causing
  3× `SIGILL` (`ud2`) GPU crashes on Chromium `158` and 1Password. Omarchy
  `4.6.1-1` ([omarchy #21702](https://github.com/omacom/omarchy/issues/21702) /
  [PR #21834](https://github.com/omacom/omarchy/pull/21834)) now automatically
  exports `HYPRLAND_EGL_NO_MODIFIERS=1` for Radeon Pro 450 (`1002:67ef`),
  restoring hardware-accelerated native Wayland on Chromium `159` and 1Password
  with zero coredumps.
- **CS8409 audio & Touch ID across `7.3.6-17`:** all 4 DKMS modules
  (`snd_hda_macbookpro`, `t1bridge-dkms` PR #47, `macbook-ec-wake`, `acpi_call`)
  auto-rebuilt cleanly for `7.3.6-17-omarchy`. Touch ID unlock latency (~5–6s
  normal, ~14s immediately after cold hibernate) was traced to double
  `t1bridge-keybag.service` stop/start handoffs in `t1-touchid-auth` and filed
  upstream as [T1Bridge #77](https://github.com/standardagents/t1bridge/issues/77).

**December 7–8 update (`Omarchy 4.6.0-1` / `linux-omarchy 7.3.6-15`):**
- **Touch ID verified (`t1bridge 0.1.12-1` + `libfprint-t1bridge 1.94.100-20` +
  `fprintd-t1bridge 1.94.5-17`):** after enabling the T1Bridge Touch ID sockets,
  opening TCP `61500` inbound strictly on the private `apple_t1_ncm` link from
  the validated T1 peer, and running `t1bridge-import.service`, the first
  `fprintd-enroll` hit the documented one-time SEP device-keybag bootstrap
  error (`prepare device keybag failed`), and the second attempt completed
  enrollment (`enroll-completed`) and verified (`verify-match`) with `sudo`,
  Polkit, and Quickshell lock-screen PAM configured.
- **Overnight `s2idle` + Touch ID sleep finding:** stock `7.3.6-15-omarchy`
  (with `t1bridge-dkms` PR #47 and our `macbook-suspend` hook) survived an
  **8-hour 54-minute `s2idle` sleep** and resumed in ~1 second. Earlier
  unprotected cycles crashed `t1bridge-keybag.service` across suspend, raced
  `fprintd-resume` on wake (3 keybag loads per sleep cycle), and exhausted the
  T1 SEP's 64-load limit (`load biometric keybag failed`,
  [T1Bridge #14](https://github.com/standardagents/t1bridge/issues/14)) on the
  64th load. We installed a guarded pre-suspend/post-resume `t1bridge-keybag`
  hook (`ExecStartPre`/`ExecStopPost`) for future cycles; clearing the volatile
  SEP wedge requires one full shutdown/power-on.
- **CS8409 audio on Linux 7.3:** `snd_hda_macbookpro` failed to build on
  `7.3.6-15` due to the `codec->jacktbl` linked-list backport; applying the
  `HDA_JACKTBL_LIST` patch ([omarchy #21970](https://github.com/omacom/omarchy/pull/21970))
  and `MAKE="make KERNELRELEASE=$kernelver"` in `dkms.conf` restored live
  `CS8409/CS42L83` speaker initialization (`line_outs=2 ... type:speaker`).

**November 12 update:** with the same temporary Wi-Fi FEM v3 candidate,
battery S3 lasted 57 seconds and 4 minutes 56 seconds until lid opening,
with immediate wake reported. AC S3 ended after 2.7–3.3 seconds while the lid
was still closed, including with the charger in either hinge-side port,
leaving the screen dark on opening. Wi-Fi recovered at
5 GHz in all nine cycles, with working devices reported. An Apple 87 W
charger setup also reproduced the early AC wake. A ninth cycle verified that
disabling the PCIe wake group did not prevent it: actual S3 still lasted
2.71 seconds. Battery-gauge
jumps prevent a reliable sleep-drain estimate. Premature AC wake and
long-term battery retention remain unresolved. The earlier fast-wake
results below concern `s2idle`; see the
[current status and atomic upstream plan](docs/status.md) for the latest
evidence and test boundaries.

**The experimental ACPI kernel reduced visible wake from 17–18 seconds to about
1 second in two attended tests on separate boots, with Touch Bar/Fn working through
T1Bridge PR #47 and the separate unpark hook disabled. Battery retention remains
broken:** saved history reviewed October 19 shows a nearly full battery falling
to 0% across about five hours of closed-lid `s2idle` on October 15.

This is a record of progress on one machine, with reproducible source and
instructions. It is not a complete suspend/resume fix or a general installer
for other MacBook models.

## Results on this machine

| Feature | Observed result | Remaining limitation |
| --- | --- | --- |
| Keyboard and trackpad | Working with in-tree `applespi`; internal-keyboard quirk matches | Occasional focus changes reported; click-to-focus restored, awaiting extended typing check |
| Wi-Fi | Temporary FEM v3 driver recovered 5 GHz after two battery and seven AC S3 cycles; all traced its FEM repair path | Original driver restored after testing; repeatability and longer-sleep recovery remain unvalidated |
| Speakers | Patched `snd_hda_macbookpro` (`HDA_JACKTBL_LIST` + `KERNELRELEASE=$kernelver`) initializes `CS8409/CS42L83` (`line_outs=2`) on `7.3.6-15-omarchy`; PipeWire analog sink restored | Headphone switching and post-sleep audio mute/jack quirks not separately re-tested on `7.3.6-15` |
| T1 firmware at startup | Recovered with `t1-revive`; survives a full shutdown/power-on | Keep a verified backup off this disk |
| Touch Bar after startup | Display lights and controls work with T1Bridge (`0.1.12-1` / `0.2.2-1`) on `7.3.6-15` | Login provider race observed once on boot; `session-start --autostart` recovered it |
| Touch Bar after sleep | Experimental #47 recovered display/Fn without the hook in seven observed cycles, including three on the ACPI trial kernel | Multi-hour display recovery and broader reliability remain unvalidated |
| Lid-open wake | About **1 second** in two ACPI-kernel tests on separate boots, including a 15-minute battery sleep; previously 17–18 seconds. Stock `7.3.6-15` also woke in ~1s after 8h 54m `s2idle` with `thunderbolt` unloaded | Broader repeated testing and native Thunderbolt wake (`omarchy-pkgs#544`) remain pending |
| USB-C/Thunderbolt controllers after sleep | Driver bindings recovered in recorded undocked cycles | External port functionality and docked sleep are unvalidated |
| Battery retention with lid closed | **Working via encrypted hibernation ([docs/hibernate.md](docs/hibernate.md)):** 1h 7m unplugged lid-close hibernate held charge (`39% → 40%`, ~0% drain) on `7.3.6-17-omarchy` with `brcmfmac`/`thunderbolt` unload + `pm_async=0` + `HibernateMode=shutdown` | `s2idle` still drains to 0% in ~3.5–5h and hits 3–4s wake loops; S3 AC early wake remains unresolved |
| Camera | Detected by the driver | Capture untested here |
| Touch ID | Enrolled & verified (`verify-match`) on `Omarchy 4.6.1-1` / `7.3.6-17` via `t1bridge` (`sudo`, Polkit, Quickshell lock screen); recovers across hibernate cycles (which also reset the 64-slot SEP handle table) | ~5–6s unlock latency (~14s right after cold hibernate) due to double `t1bridge-keybag.service` handoff ([T1Bridge #77](https://github.com/standardagents/t1bridge/issues/77)) |
| Bluetooth and ambient light sensor | `iio-sensor-proxy` active; Bluetooth not separately validated here | Auto-brightness service optional (`t1bridge-omarchy`); Bluetooth audio/HID untested |

The visible wake estimates are owner reports. October 13 kernel traces measured
about **17.5 seconds in noirq device resume**, largely two Thunderbolt bridge
callbacks at about 8.6–8.9 seconds each. A later diagnostic counted 200,160
ACPI mailbox reads to host bridge `00:00.0`, supporting the wrong-address
mechanism described in [kernel PR #544](https://github.com/omacom/omarchy-pkgs/pull/544).
A separately named build of the same kernel with that correction passed the
October 14 attended wake test. No new per-bridge timing or corrected-address
trace was captured. Earlier traces measured about 12.67 seconds in that phase.
These measure different intervals from visible wake and should not be added
together. See [the evidence and chronology](docs/findings.md).

The sleep helper **refuses suspend while external USB devices, Thunderbolt
devices or displays are attached**. Disconnect them before a lid test; a direct
charger is permitted. A refused suspend can leave the laptop awake with its lid
closed. Until battery retention is fixed and validated, shut down for long unplugged
periods and transport.

## Start here

1. Read [the setup guide](docs/setup.md) for prerequisites, Wi-Fi, audio, the NVMe
   correction, conditional T1 firmware recovery and T1Bridge.
2. Read [the encrypted hibernation guide](docs/hibernate.md) for zero-drain
   battery sleep (`HibernateMode=shutdown` + `brcmfmac`/`thunderbolt` unload +
   `pm_async=0` + `t1bridge` hooks), or [the experimental sleep instructions](docs/sleep.md)
   for `s2idle` / EC wake. See [Touch Bar recovery](docs/touchbar.md) for the separate display hook.
3. Use [the validation guide](docs/validation.md) to measure wake time, Touch Bar
   behavior and battery loss. Hardware results and software checks are separate.
4. Consult [diagnostics](docs/diagnostics.md) for a small status report and local
   log commands.

The [October review](docs/review.md) records an audio-source ownership repair,
installer hardening, the touchpad review, wake experiments and their remaining
validation, and [draft Omarchy PR #14894](https://github.com/omacom/omarchy/pull/14894).
The existing draft contains the earlier combined proposal. Separate keyboard,
sleep and dependent Touch Bar contributions are now prepared locally, with a
companion keyboard packaging change. New submissions are held until the full
test gate passes; the review records blockers on the last tested upstream bases.
The split installers also need attended hardware validation.

Clone this repository:

```bash
git clone https://github.com/aldervale/omarchy-macbookpro13-3.git
cd omarchy-macbookpro13-3
```

Cloning does not install anything. There is no all-in-one setup command.

## Tested versions

Hardware work began September 27–29, 2026. Owner follow-up on October 5 confirmed
general lid wake, persistent Touch Bar display failure and closed-lid battery
depletion. Installed versions were checked again on October 9:

| Component | Version |
| --- | --- |
| Model | `MacBookPro13,3` |
| Omarchy | `4.0.4-1` |
| Kernel and matching headers | `linux-omarchy 7.2.5-3`; running release `7.2.5-3-omarchy` |
| DKMS | `3.4.3-2` |
| T1Bridge and kernel modules | `t1bridge 0.1.12-1`, `t1bridge-dkms 0.1.12-1` |
| Omarchy integration | `t1bridge-omarchy 0.2.2-1` |
| Firmware recovery used | `t1-revive 0.1.3`, commit `c2062f3` |

These are tested versions, not a claim that they are the newest releases or
that the same commands work unchanged on a future kernel.

On October 13, the controlled #47 trial was packaged locally as
`t1bridge-dkms 0.1.12.r47.d43d2c5-1` and installed for reboot validation.
Its four modules rebuilt successfully; the boot image and module selection
were verified. This is a local experimental package, not an official release.
The loaded module identity was verified after a full reboot. Startup and the
two subsequent lid-sleep cycles passed with the separate unpark hook
disabled; visible wake took about 18 seconds. The original signed package and
boot image are retained for rollback.

On October 14, the separately named `7.2.5-3-omarchy-acpi-trial` kernel booted
with the same #47 driver. Startup and one attended lid cycle passed; the owner
reported about one second to illumination with Touch Bar/Fn working. The
original kernel remains installed as a fallback. The October 15 battery
depletion happened on this trial kernel; faster wake does not establish lower
sleep power.

On October 20, a 15-minute battery sleep on another boot also woke nearly
immediately with Touch Bar/Fn working. Battery history and a later endpoint
were insufficient to isolate sleep consumption: readings changed sharply
after wake, and charging had resumed before the endpoint capture.

A second 15-minute battery test used automatic sampling and stayed unplugged
through two minutes after wake. Recovery passed again. Reported remaining
charge briefly increased across sleep, then dropped in steps after wake;
these observations still do not establish a trustworthy sleep-power figure.

## Projects that made this possible

- [dzanaga/macbookpro-2016-2017-linux](https://github.com/dzanaga/macbookpro-2016-2017-linux):
  model-specific setup references and the BCM43602 board template.
- [nohzafk/omarchy-macbookpro-t1](https://github.com/nohzafk/omarchy-macbookpro-t1):
  T1/EFI, Wi-Fi, audio and legacy Touch Bar research, primarily demonstrated on a
  `MacBookPro14,2`. Its results are distinct from our `13,3` results.
- [niconistal/t1-revive](https://github.com/niconistal/t1-revive): the attended
  Linux firmware recovery used on this machine.
- [standardagents/t1bridge](https://github.com/standardagents/t1bridge): our
  installed T1 runtime, kernel drivers, Touch Bar renderer and Omarchy integration.
- [davidjo/snd_hda_macbookpro](https://github.com/davidjo/snd_hda_macbookpro):
  the audio driver we installed through DKMS.
- [Omarchy discussion #4695](https://github.com/omacom/omarchy/discussions/4695):
  same-model reports that informed the EC wake and Thunderbolt experiments.

Our additions are the measured `13,3` results, guarded suspend sequence, EC
wake-capability module, Touch Bar recovery integration, NVMe target correction
and keyboard integration quirk.
See [credits and integration notes](docs/credits.md) and
[source provenance](docs/source-provenance.md).

## Contributing and license

Please include the model, software versions, connected peripherals, wake time,
Touch Bar display **and** input results, and measured battery loss in hardware
reports. See [CONTRIBUTING.md](CONTRIBUTING.md). The next priorities are battery
retention, faster wake and broader validation of Touch Bar recovery.

Repository code and documentation are GPL-2.0-only; see [LICENSE](LICENSE).
Referenced projects retain their own licenses. Apple firmware, device restore
data, host-specific NVRAM and raw private logs are not distributed here.
