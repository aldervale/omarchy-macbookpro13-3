# Status and upstream plan — December 10, 2026

## December 10: Omarchy 4.6.1-1 (`linux-omarchy 7.3.6-17`), working encrypted hibernation, and native Wayland GPU fix

- **Encrypted hibernation working on stock `7.3.6-17-omarchy` ([hibernate.md](hibernate.md)):**
  - On Dec 8, closed-lid `s2idle` hit an 8-cycle 3–4s wake/re-suspend loop
    (`19:56–20:00`) and then depleted the battery to 0% in ~3h 42m
    (`20:00 → 23:42`).
  - First hibernate test on `7.3.6-15-omarchy` (default `HibernateMode=platform`,
    `pm_async=1`, `brcmfmac` loaded) hard-hung in `PM: hibernation: hibernation entry`
    before writing the image (`PM: Image not found (code -22)`), leaving 5 Intel
    Skylake MCE watchdog timeouts (`be00000000800400` / `fe00000000800400`) across
    all 4 CPU cores.
  - Adding `brcmfmac` + undocked `thunderbolt` unload/reload, `pm_async=0`,
    `HibernateMode=shutdown` (ACPI S5, same pattern as
    [omarchy #14961](https://github.com/omacom/omarchy/pull/14961)), and
    pre/post `t1bridge` hooks on `systemd-hibernate.service` /
    `systemd-suspend-then-hibernate.service` resolved the freeze hang:
    - `pm_test=devices` dry run passed cleanly (`6.39 GB` snapshot in `3.47s`,
      Wi-Fi `CONNECTED_GLOBAL` in `~3.5s`, `t1bridge-keybag` in `~1s`).
    - Attended 5.5-minute battery hibernate (`11:49 → 11:54`) powered off and
      resumed into the same boot with zero coredumps (`6.43 GB` in `3.01s`,
      Wi-Fi back in `~4.5s`).
    - Real 1h 7m unplugged lid-close hibernate (`12:18 → 13:25`, via
      `HandleLidSwitch=hibernate` in `40-macbook-lid-hibernate.conf` and
      battery-only idle hibernate) held charge (`39% → 40%`), resumed cleanly
      after LUKS unlock, and unlocked via Touch ID (while also cold-resetting
      the T1 SEP's 64-slot handle table).
- **Mesa 26.3 AMD GFX8 `SIGILL` GPU crash resolved in Omarchy `4.6.1-1`:**
  - Confirmed `omarchy 4.6.1-1` ([omarchy #21702](https://github.com/omacom/omarchy/issues/21702) /
    [PR #21834](https://github.com/omacom/omarchy/pull/21834)) automatically
    exports `HYPRLAND_EGL_NO_MODIFIERS=1` for Radeon Pro 450 (`1002:67ef`),
    fixing Chromium `159.0.8154.58-3` and 1Password `8.12.48-1` on native
    Wayland with hardware acceleration active and zero coredumps.
- **DKMS & Touch ID latency on `7.3.6-17-omarchy`:**
  - All 4 DKMS modules (`snd_hda_macbookpro/0.1`, `t1bridge-dkms` PR #47,
    `macbook-ec-wake/0.1`, `acpi_call/1.2.2`) auto-rebuilt cleanly for
    `7.3.6-17-omarchy`; speakers (`CS8409`, `line_outs=2 ... type:speaker`)
    initialized automatically at boot.
  - Millisecond tracing of Polkit Touch ID auth (`5.80s` total vs `0.85s`
    actual T1 scan) showed two sequential `t1bridge-keybag.service` stop/start
    handoffs (~1.07s each) per unlock; filed upstream as
    [T1Bridge #77](https://github.com/standardagents/t1bridge/issues/77).

## December 7–8: Omarchy 4.6.0-1 (`linux-omarchy 7.3.6-15`), Touch ID, CS8409 7.3 audio, and sleep lifecycle

After updating to **Omarchy `4.6.0-1`** and stock **`linux-omarchy 7.3.6-15-omarchy`**
(with `t1bridge 0.1.12-1`, `t1bridge-omarchy 0.2.2-1`, and locally packaged
`t1bridge-dkms 0.1.12.r47.d43d2c5-1` rebuilt cleanly via DKMS):

- **CS8409 audio on Linux 7.3:** `snd_hda_macbookpro/0.1` (at `89b22ff`) failed
  to build against `7.3.6-15-omarchy` because Linux 7.3 backported the
  `codec->jacktbl` linked-list conversion (`jacktbl`, `jacktbl_last`,
  `jacktbl_used` in `include/sound/hda_codec.h`), leaving the stock in-tree
  module active with `speaker_outs=0`. Applying the `HDA_JACKTBL_LIST` patch
  (from `davidjo/snd_hda_macbookpro#238` / [omarchy #21970](https://github.com/omacom/omarchy/pull/21970))
  and updating `dkms.conf` to `MAKE="make KERNELRELEASE=$kernelver"`
  (`davidjo/snd_hda_macbookpro#244`) compiled cleanly, installed to
  `updates/dkms/snd-hda-codec-cs8409.ko.zst`, and live PCI unbind/rebind on
  `0000:00:1f.3` restored `CS8409/CS42L83` (`line_outs=2 (0x24/0x25...) type:speaker`)
  and the PipeWire `Built-in Audio Analog Stereo` sink.
- **Touch Bar desktop provider:** after boot, `t1-touchbar.service` logged
  `configured desktop provider is unavailable` during initial startup; running
  `/usr/lib/t1bridge-omarchy/session-start --autostart` recovered
  `T1BRIDGE-DESKTOP 1 13 12 1`.
- **Touch ID verified (`libfprint-t1bridge 1.94.100-20`, `fprintd-t1bridge 1.94.5-17`):**
  preserved `t1bridge-dkms` PR #47, enabled `t1-touchid-auth.socket` and
  `t1bridge-fingerprint.socket`, added a scoped UFW rule allowing inbound TCP
  `61500` on the private `apple_t1_ncm` link strictly from the validated T1 peer
  (`fe80::aede:48ff:fe33:4455`), and imported the regenerated Apple EFI data via
  `t1bridge-import.service` (`ExecMainStatus=0`).
  - The first `fprintd-enroll -f right-index-finger` failed in ~5 seconds with
    `t1bridge keybag: prepare device keybag failed` (`enroll-unknown-error`),
    matching the documented one-time SEP device-keybag bootstrap behavior
    ([T1Bridge #29](https://github.com/standardagents/t1bridge/issues/29)).
  - After the broker deactivated cleanly, the second `fprintd-enroll` completed
    (`enroll-completed`), `fprintd-verify -f right-index-finger` returned
    `verify-match (done)`, and `t1bridge status` reported `keybag: ready`.
  - Configured PAM for `sudo` and `polkit-1` (retaining `omarchy-hw-laptop-closed`
    clamshell skip) and `/etc/pam.d/omarchy-lock-fingerprint` (`max-tries=3 timeout=10`)
    while preserving `/etc/pam.d/omarchy-lock-password`. Omarchy `4.6.0-1`'s lock
    screen (`Service.qml`) also pauses fingerprint polling while displays are
    blanked (`fingerprintPaused`).
- **Overnight `s2idle` and 64-load SEP keybag wedge:**
  - Stock `7.3.6-15-omarchy` (with `macbook-suspend` unloading `thunderbolt`)
    completed an **8-hour 54-minute `s2idle` sleep** (`04:18:16`–`13:12:08`) and
    resumed in ~1 second (`13:12:07` → `13:12:08`).
  - However, earlier that night between `21:30` and `02:32`, 21 short idle-sleep
    cycles (~3.5s each) exposed a lifecycle conflict: `t1bridge-keybag.service`
    stayed running across suspend, crashed on each cycle with
    `t1bridge keybag relay: receive keybag notifications failed`, and raced
    `fprintd-resume` / lock-screen verification during `RestartSec=2` — triggering
    **3 keybag loads per sleep cycle**. At `02:32:56`, on load **64**
    (`21 × 3 + 1`), the T1 SEP hit its 64-handle limit with
    `t1bridge keybag relay: load biometric keybag failed`
    ([T1Bridge #14](https://github.com/standardagents/t1bridge/issues/14)).
  - Installed `/usr/local/sbin/macbook-t1bridge-sleep` via
    `/etc/systemd/system/systemd-suspend.service.d/95-t1bridge-keybag-sleep.conf`
    (sorted after `90-macbook-pr47-trial.conf`) to stop `fprintd`,
    `t1-touchid-auth`, and `t1bridge-keybag` before suspend and start
    `t1bridge-keybag` synchronously (8s bounded timeout) after resume before the
    lock screen calls `fprintd`. Clearing the volatile 64-slot SEP wedge itself
    requires one full shutdown/power-on.

## November 10–12: battery/AC comparison with FEM v3

The first eight completed S3 cycles retained the same FEM v3 Wi-Fi module, original
PR #47 display driver, guarded post-S3 recovery, kernel and wake settings.
The seventh added EC query and native wake-source logging; the eighth added
earlier register snapshots. A ninth cycle temporarily disabled the PCIe wake
group while preserving the other wake sources:

| Power source | Actual time in S3 | Owner-visible result |
| --- | --- | --- |
| Battery, short cycle | 57.41 seconds, until lid opening | Immediate screen wake; Touch Bar, Fn and Wi-Fi worked |
| AC, port unrecorded | 2.73 seconds; kernel resume finished 47.20 seconds before lid opening | Screen stayed dark; owner waited about 30 seconds and pressed power; Touch Bar/Fn and Wi-Fi seemed to work |
| Battery, longer cycle | 295.97 seconds, until lid opening | Owner reported immediate wake and everything seeming to work |
| AC, right port nearest hinge | 3.12 seconds; kernel resume finished 46.92 seconds before lid opening | Screen stayed dark; power pressed 32.24 seconds after opening; everything seemed to work |
| AC, left port nearest hinge | 3.30 seconds; kernel resume finished 46.23 seconds before lid opening | Screen stayed dark; power pressed 31.06 seconds after opening; owner reported everything working |
| AC, Apple 87 W charger, left port nearest hinge | 2.96 seconds; kernel resume finished 49.79 seconds before lid opening | Screen stayed dark; power pressed 41.24 seconds after opening; owner reported everything else seeming to work |
| AC, same Apple setup, wake-event logging | 2.74 seconds; kernel resume finished 50.10 seconds before lid opening | Screen stayed dark; power pressed 31.00 seconds after opening; owner confirmed Touch Bar, Fn and Wi-Fi working |
| AC, same Apple setup, earlier register capture | 2.76 seconds; kernel resume finished 46.63 seconds before lid opening | No automatic screen wake; power pressed 28.68 seconds after opening; owner reported everything seeming to work |
| AC, same Apple setup, PCIe wake group disabled | 2.71 seconds; kernel resume finished 48.97 seconds before lid opening | Screen stayed dark; power pressed 23.97 seconds after opening; owner reported everything working |

Actual suspended time comes from the change in `CLOCK_BOOTTIME -
CLOCK_MONOTONIC`, excluding preparation and any time awake behind a dark
screen. In the longer battery cycle, kernel suspend exit followed the logged
lid opening by 0.61 seconds. Wi-Fi reached global connectivity about
5.36 seconds after kernel exit and rejoined 5 GHz.

All nine cycles captured the FEM repair path with `chipcontrol 0x00000000`
and subsequent 5 GHz reconnection; no independent post-write register
readback was performed. Guarded `SOCW(1)` returned zero, and the panel already
reported awake mode, so the HID helper sent no unpark write. The FEM candidate
therefore supports Wi-Fi recovery in these tests but did **not** resolve
premature AC wake. Two successful battery cycles strengthen the power-source
association without identifying the responsible firmware or device behavior.

The longer battery recording does **not** establish sleep power or battery
retention. Its reported charge rose from 5,487 to 5,546 mAh across S3 while
unplugged. There were additional upward jumps while awake, including one
when unplugging. During the first three minutes after wake, the reported
charge fell 196 mAh, whereas integrating sampled current gives approximately
124 mAh. That integration uses the same gauge and is only a cross-check,
not an independent measurement. These discontinuities prevent a defensible
sleep-drain estimate; they are not evidence of zero drain. The recording
contains about 126 seconds unplugged before sleep and 181 seconds after.

The captured pre-S3 wake-register status and enable masks were identical
between the short battery and AC cycles. GPE `0x2a` had status and enable set
after both wakes, so it does not distinguish success from premature wake.
The saved firmware assigns the same wake GPE to the adapter and lid; blindly
masking it could interfere with lid wake. Wake permissions were unchanged in
the first eight cycles; the ninth changed only the reviewed PCIe group.

Rollback completed after every cycle: the original Wi-Fi driver reconnected,
normal `s2idle` hooks returned, and private traces, observer and inhibitor
were removed. No installed module or initramfs changed.
These results remain local pending publication. Overnight retention,
broader repeatability and external-port recovery remain unqualified.

The matching right- and left-port cycles both reproduced premature wake
with the same charger and cable. Wi-Fi reached global connectivity 7.84 and
7.65 seconds after kernel exit, respectively, while the lid remained closed.
Their pre/post wake-register status and enable masks matched, and both
returned raw `EC.WAKE=0`; that value does not identify a wake source.
One cycle on each side weakens a side-specific explanation, but does not
isolate the charger, cable, firmware or a common controller path.

Two earlier left-port preparations expired without a candidate S3 attempt.
An ordinary `s2idle` cycle after one expiry woke immediately; it is excluded
from the completed S3 cycles and from the port comparison. A later
wake-event preparation also expired without a sleep attempt and is excluded.
The first PCIe comparison preparation likewise expired before lid closure.
Ordinary `s2idle` afterward lasted about 12 minutes and woke automatically,
with Touch Bar/Fn/Wi-Fi working; this is excluded from the nine S3 cycles.

The owner identified the charger used for the port comparison as a Lenovo
45 W USB-C unit. The same power source was used on both sides, so moving ports
did not test a charger-specific effect. Apple supplied this model with an
[87 W adapter](https://support.apple.com/en-us/111975), but explicitly permits
[lower-wattage USB-C adapters](https://support.apple.com/en-us/109509); the
45 W rating alone does not establish a fault. AC remained present in the
saved pre/post and awake samples, but these do not capture USB-C negotiation
during S3, and this Linux boot exposes no Type-C/USB-PD class telemetry.

The online comparison also remains mixed. A [13,3 report](https://github.com/omacom/omarchy/pull/11570#issuecomment-6745365111)
describes an approximately hour-long AC S3 cycle with a different hook and
module strategy. Conversely, a [14,2 follow-up](https://github.com/omacom/omarchy/issues/12194#issuecomment-6666275994)
still saw repeated short sleeps after the proposed Thunderbolt wake-disable
settings. Neither report validates those settings on this laptop.

An Apple 87 W charger on that same left port also reproduced the early wake
(2.96 seconds). Its pre/post wake-register masks matched the Lenovo test;
raw `EC.WAKE` again returned zero, and Wi-Fi reached global connectivity
7.42 seconds after kernel exit. The cable rating and negotiated input power
were not exposed, and a cable change was not established. This weakens a
Lenovo-only explanation without identifying the cause or proving that the
Apple setup delivered 87 W. Rollback and complete trace capture were verified.

The additional wake-event recording reproduced early AC wake after 2.74
seconds. Native wake-source events recorded only the later lid opening and
power-button press. The sole `0x20` EC lid query arrived about 50 seconds after
kernel exit; no `0x21` adapter query was captured. There were 273 `0x10`
queries before sleep and after resume, but these do not establish a battery
alarm: the SMBus host driver uses the query path for ordinary transaction
completion as well, and the recorder itself reads battery capacity. The
original wake trigger remains unidentified. No trace overruns occurred;
firmware may nevertheless handle or clear a wake source before Linux can log it.

Diagnostic preparation passes 70 checks, and the session runner passes 13.
The one-authentication workflow now completed setup, arming, S3, restoration
and automatic private-log export on hardware. Extra EC logging was disabled
again, with the trace instance and observer removed. No further password
prompt was required for collection.

The November 12 recorder captured PM1/GPE status immediately before Linux
wrote `SCI_ENABLE=1`, the original snapshot after that write, and the first
eight SCI handler entries. All snapshots completed with zero missed probes.
Status and enable registers were identical across that write; only PM1
control bit 0 changed (`0x1400` to `0x1401`). The sampled wake evidence was
therefore not cleared by that particular Linux write. Firmware had already
executed before the earliest snapshot, so this does not identify its original
wake trigger. Subsequent EC interrupt activity also does not establish a cause.
The new observer passed 256 register-read patterns and tests exercising 1,600
concurrent simulated SCI calls, with address/undefined-behavior sanitizers,
before this hardware trial. It was removed successfully afterward.

The ninth cycle disabled system-wake permission for PEG0/1/2, RP01, RP17,
ARPT and the two Thunderbolt NHI children, which can propagate wake requests
to their parent bridges. The recorder verified GPE `0x69` was disabled at the
actual S3-entry boundary; only `0x17`, `0x6d` and `0x6f` remained enabled, and
fixed power-button wake stayed enabled. Despite that, actual S3 lasted just
2.707 seconds. The tested OS-armed PCIe wake path is therefore not required
for the premature resume. This does not exclude other PCIe/Thunderbolt or
firmware paths, and changing wake policy can also change device power states.

All original wake permissions were restored and verified, along with the
original Wi-Fi driver and ordinary sleep hooks. This comparison passed 85
automated controller, recovery and capture-analysis checks before its attended
hardware test; the recorder reported no missed probes or trace overruns.
No permanent configuration or installed driver changed.

Next: review the separate USB-controller wake group (`0x6d`), preserving
lid/shared `0x6f` and fixed power-button wake, with the same boundary-mask
verification and automatic restoration. No next test is armed or prepared.
Keep Thunderbolt SXFP v4 review separate from the FEM change. Battery-gauge
reporting needs its own investigation; another short charge-delta test alone
cannot resolve it.

## Current investigation: sustained deep sleep

Fast `s2idle` wake and sustained `deep`/S3 sleep are separate milestones. The
current private S3 trial runs `7.2.15-1-omarchy-s3-trial`, carrying the ACPICA
correction and additional PCI, Thunderbolt and graphics changes. It is not an
unmodified Omarchy kernel, and the installable workaround in this repository
has not been replaced by the private experiment.

Two isolated S3 cycles on November 6 returned after approximately **3.01 and
3.42 seconds**, while the lid was still closed. In the latest cycle the lid
opened about 52 seconds after kernel resume; the owner saw a dark screen and
an apparently lit Touch Bar, waited 30 seconds, then pressed a key. The screen
turning on at that point is not a measurement of system resume latency.

The guarded post-S3 `SOCW(1)` notification returned zero in both cycles. The
panel already reported awake mode, so the conditional HID helper sent no
unpark write. Wi-Fi reconnected before lid opening. These short cycles support
device recovery; they do **not** validate sustained S3, lid-triggered S3 wake,
battery retention or long-sleep Touch Bar reliability. Fn was not separately
confirmed in the latest cycle.

A fresh-boot ordinary `s2idle` baseline on November 9 remained suspended for
about 5 minutes 38 seconds, then woke on lid opening without a keypress. The
owner reported everything working, and Wi-Fi reconnected. This was on AC;
it does not measure battery retention.

Later on the same boot, after the S3 comparison below, an ordinary `s2idle`
cycle lasted approximately 32 minutes 42 seconds. The normal suspend hooks
completed, but Wi-Fi failed three association attempts with `status_code=16`
and remained disconnected until reboot. Reboot restored connectivity. This
is not a clean fresh-boot long-sleep comparison, and it does not prove the
FEM patch addresses this failure. It does show that the short successful
baseline has not established reliable longer-sleep Wi-Fi recovery.

The next S3 comparison disabled SPI keyboard/trackpad wake for one cycle. The
register capture confirmed its GPE wake-enable bit was off immediately before
and after S3. Nevertheless, the machine left S3 after **3.06 seconds**, nearly
58 seconds before the lid opened. The Touch Bar was lit when the lid opened;
the main screen required a later power-button press. The owner reported that
everything then seemed fine. Wi-Fi had already reconnected. No second sleep
occurred, and normal wake permissions and sleep settings were restored.
This establishes that OS arming of SPI wake is not necessary for the observed
early wake; firmware changes during sleep remain possible. It does not
establish the initiating wake source or reliable lid-triggered S3 wake.

A temporary read-only observer captured wake-register status and enables
immediately before S3 and early on return. The enable mask changed across
that boundary. One enabled status flag maps, using the current firmware GPIO
routing, to a pin used by an embedded-controller mailbox handshake. It was
disabled before sleep and also had status set while normally awake, so it is
not a proven wake source. The SPI comparison above retained lid wake and the
existing recovery sequence. Its 52 software checks passed before the hardware
test. Normal sleep settings and wake permissions remain restored between
experiments.

[T1Bridge #58](https://github.com/standardagents/t1bridge/pull/58) proposes paired
host sleep/wake notifications and a corresponding change to display parking.
Its reported exact-branch hardware test is on MacBookPro14,3 using s2idle;
it does not establish MacBookPro13,3 S3 support. We have reviewed the exact
branch at `bd58a718`, built its display module against the running trial
kernel with warnings treated as errors, and passed its SOCW, resume-failure
and protocol tests, including address/undefined-behavior sanitizers. The first
sanitizer attempt could not run LeakSanitizer inside the sandbox; rerunning
outside that sandbox passed without disabling checks.

The exact PR #58 display module was then loaded temporarily, and the owner
confirmed that the Touch Bar lit and Fn changed its icons. The first sleep
attempt did **not** test the candidate: the controller's suspend request was
refused before its sleep hook ran. It restored PR #47, after which logind
performed ordinary `s2idle` while the lid was still closed. That wake was fast,
and the owner confirmed Touch Bar, Fn and Wi-Fi worked. No candidate S3 entry
or SOCW handshake was recorded, so this is not a PR #58 sleep pass.

The corrected controller preserves command errors, keeps lid handling inhibited
through rollback, and uses logind's API with inhibitor checking enabled. Its
41 controller/capture tests and background authorization check passed before
the next attempt.

That next attempt completed one S3 cycle with exact PR #58 loaded and no
userspace SOCW/unpark helper. Passive tracing captured both `SOCW(0)` and
`SOCW(1)` within the driver's PM notifier; both returned an integer zero with
successful ACPICA status. Despite that acknowledged pair, the machine remained
suspended for only **3.50 seconds**. Kernel resume completed approximately
**55 seconds before the lid opened**. The screen stayed dark on opening and
returned after a brief power-button press about 27 seconds later. Wi-Fi had
already reconnected, reaching global connectivity about 5.1 seconds after
kernel resume.

The owner subsequently reported Touch Bar, Fn and Wi-Fi working, with a
renderer notification. That report overlapped automatic rollback and does not
establish isolated PR #58 display recovery. The original PR #47 driver,
ordinary `s2idle` policy and normal hooks were restored; probes, observer and
the trial inhibitor were removed. The installed driver and initramfs remain
unchanged. This is evidence that the acknowledged PR #58 handshake alone did
not resolve premature S3 wake in this configuration, not a sustained-sleep pass.

These checks do not constitute hardware acceptance or the full project
quality gate. A controlled handshake trial must avoid duplicate userspace
notifications and account for aborted suspend: the author reports that sending
the sleep/wake pair without a real sleep left the panel dark until a full
power-off. The existing fast `s2idle` setup remains the working fallback.

The separate [BCM43602 Apple FEM v3 proposal](https://lore.kernel.org/linux-wireless/20261101172011.1591620-1-dolph-in@yandex.ru/)
now has an isolated build for this trial kernel. The unmodified baseline
reproduces the installed driver's source identity; the candidate builds with
warnings treated as errors and preserves exported symbols. The patch's model
selection, bit preservation and repeat-call behavior passed 100 synthetic
cases. Nine module-swap/rollback checks passed before an awake live probe.

During that probe, the candidate loaded with the existing Wi-Fi module options
preserved, associated on 5 GHz and reported full connectivity. The controller
then restored the original driver, which also associated on 5 GHz. This is
**load/reconnect/rollback evidence only**: the band change does not establish
an improvement, and the test did not exercise FEM recovery after sleep. No
installed module, firmware/NVRAM file or initramfs was changed. The subsequent attended battery S3 comparison is recorded at the top of
this page; it retained the original PR #47 display driver and verified
automatic rollback.

The remaining work is reliable sleep retention and wake, battery and
critical-power behavior, audio/USB-C qualification, and final validation of
the atomic contributions below. Trackpad edge rejection remains a separate,
lower-priority issue. No replacement code PR is ready for submission yet.

## Upstream review — November 9

This review covers the tracked Omarchy, package, T1Bridge, ACPICA and audio
threads, new related GitHub reports, and linked kernel mailing-list proposals.
Reports from other machines are evidence for selecting candidates, not tests
on this laptop. No released complete fix for sustained S3 and battery retention
was found. These notes and the November 9 results are local pending publication.

| Area | New evidence and consequence for this machine |
| --- | --- |
| Wi-Fi after deep sleep | A [November 9 report on #11570](https://github.com/omacom/omarchy/pull/11570#issuecomment-6745365111) tests the FEM v3 patch on **MacBookPro13,3, subsystem `106b:015a`**, matching this laptop. With the driver retained across S3, three battery tests rejoined 5 GHz in about four seconds. The patch is absent from our trial source and the mainline file checked. The awake probe and one short battery S3 test now passed locally; the latter captured the FEM repair path and 5 GHz reconnection. The AC comparison also recovered 5 GHz but reproduced premature host wake; longer battery tests remain. |
| T1 sleep handshake | [T1Bridge #58](https://github.com/standardagents/t1bridge/pull/58) remains open at `bd58a718`; exact-branch hardware coverage remains 14,3 s2idle. The exact-branch comparison above completed: both SOCW calls returned zero, but S3 still ended after 3.50 seconds. The original driver is restored; this is not a sustained-S3 fix here. |
| Thunderbolt power sequencing | The latest located [SXFP proposal is v4](https://lore.kernel.org/linux-usb/20261103115104.13845-1-fbeltranmillalen@gmail.com/), newer than our v3 backport. Callback placement and locking changed; the author raises an unresolved hotplug timing question. Review independently of the T1 change. New [#10758 shim results](https://github.com/omacom/omarchy/pull/10758#issuecomment-6720126997) concern 14,1 s2idle, not 13,3 S3. |
| Audio recovery | A [same-model report on #198](https://github.com/davidjo/snd_hda_macbookpro/pull/198#issuecomment-6745399962) describes three successful S3 cycles and two hibernation restores using `test_unsol` plus an additional GPIO-based recovery port. That exact port was not published in the comment. The maintainer [clarifies that the branch's recent resume additions are diagnostics](https://github.com/davidjo/snd_hda_macbookpro/pull/220#issuecomment-6742934818), so updating the branch alone is not that fix. Separately test [internal-mic capture freezing when playback closes](https://github.com/davidjo/snd_hda_macbookpro/issues/234); a workaround that keeps playback open must not silently alter battery measurements. |
| T1 USB configuration | [T1Bridge #64](https://github.com/standardagents/t1bridge/issues/64) and [usbmuxd #291](https://github.com/libimobiledevice/usbmuxd/issues/291) report a packaged rule switching the T1 away from configuration 2. Here, `usbmuxd` and the conflicting rule are absent, and configuration 2 is active. No workaround is warranted on this installation. |
| External-monitor detection | With only the internal panel and Touch Bar connected, the installed Omarchy 4.5.0-3 helper incorrectly reports an external monitor. A read-only run of the exact [#11516](https://github.com/omacom/omarchy/pull/11516) helper at `78190a23` correctly excludes the Touch Bar. It is not installed or physically tested with an external display. This separate desktop bug does not establish the cause of the premature S3 exit. |
| Releases and latency | Installed Omarchy 4.5.0-3 is on the latest 4.5.0 release line checked. The kernel recipe's [7.2.15-2 change](https://github.com/omacom/omarchy-pkgs/commit/bffb8bf70650d5f1a0d25aa26a9f8985b7b15291) concerns NVIDIA packaging. [ACPICA #1235](https://github.com/open-acpica/acpica/pull/1235) and [package #544](https://github.com/omacom/omarchy-pkgs/pull/544) remain open, and the correction is absent from the mainline source checked. Retain the custom kernel and working ordinary-sleep fallback. |

The earlier hardware proposals #7196, #11570, #10758 and #12211 were rechecked,
along with the IOMMU **issue** #12119. None justifies removing the current
workarounds wholesale. No new report in our guide's battery issue or the
existing combined draft changes this order. No new fix for trackpad edge/palm
rejection was identified; tap-to-click remains enabled.

## October 20 baseline and published evidence

On this MacBookPro13,3, the experimental ACPICA correction reduced visible wake
from 17–18 seconds to about one second. T1Bridge PR #47 restored the Touch Bar
without our separate userspace unpark hook. **Battery retention remains broken.**
These are results on one machine, not a general release or a complete sleep fix.

## What has been physically tested

- **Touch Bar:** seven directly observed display/Fn recoveries with
  [T1Bridge #47](https://github.com/standardagents/t1bridge/pull/47) at
  `d43d2c52d965ce0ee495e311a6cf982ab6cc9b4f`. Four were on the original kernel,
  including two after a packaged reboot; three were on the ACPI trial kernel.
  The separate unpark hook was disabled. Earlier live-swap attempts included
  aborted suspends on both stock and trial drivers and are not counted as passes.
- **Wake speed:** three attended recoveries across two boots of
  `7.2.5-3-omarchy-acpi-trial`. The first was reported as about one second,
  the second as nearly immediate; the third passed without a numerical timing.
  The latter two included 15 minutes asleep on battery.
- **Kernel evidence:** before the correction, all 200,160 traced ACPI mailbox
  reads at register `0x530` targeted host bridge `00:00.0`, and two Thunderbolt
  bridge callbacks accounted for 17.65 seconds of a 17.86-second noirq resume.
  The corrected kernel has not yet had an equivalent address/timing trace.
- **Retained dependencies:** model-specific EC lid wake, guarded s2idle and
  Thunderbolt unload/reload remain in use. Recovery tests were undocked.
  Controller bindings returned; external port functionality is not validated.
- **Battery:** saved history shows nearly full charge falling to 0% across
  about five hours of confirmed suspend on October 15. A short automatic test
  confirmed successful sleep but showed charge estimates increasing across
  sleep and falling in steps afterward. It does not establish sleep watts.
  The critical-battery suspend-then-hibernate path also lacks a recorded
  completion and bypasses the ordinary MacBook suspend hooks.

The local kernel builds the correction from
[ACPICA #1235](https://github.com/open-acpica/acpica/pull/1235), carried by
[omarchy-pkgs #544](https://github.com/omacom/omarchy-pkgs/pull/544), on the
existing `7.2.5-3` recipe. It is **not** a test of #544's exact newer package
recipes or its BORE variant. Kernel, headers and the installed DKMS modules
built successfully. The original kernel remains available for rollback.

See [findings](findings.md) for dates, measurements and limitations.
Until battery retention is fixed and validated, shut down for long unplugged
periods and transport.

## Published reports

| Discussion | Our October 20 update |
| --- | --- |
| T1Bridge display fix | [Seven observed recoveries on #47](https://github.com/standardagents/t1bridge/pull/47#issuecomment-6299070893) |
| ACPICA upstream correction | [Built-kernel evidence on #1235](https://github.com/open-acpica/acpica/pull/1235#issuecomment-6299076144) |
| Omarchy kernel carry | [Recipe scope and hardware results on #544](https://github.com/omacom/omarchy-pkgs/pull/544#issuecomment-6299083330) |
| Existing Omarchy draft | [Progress and atomic submission gates on #14894](https://github.com/omacom/omarchy/pull/14894#issuecomment-6299145124) |
| Omarchy T1 driver discussion | [Scoped hardware cross-reference on #10825](https://github.com/omacom/omarchy/issues/10825#issuecomment-6299159271) |
| Battery investigation | [Retention and critical-power tracking issue](https://github.com/aldervale/omarchy-macbookpro13-3/issues/1) |

## Atomic contributions

| Area | Destination and present status | Remaining gate |
| --- | --- | --- |
| Keyboard classification / touchpad typing suppression | Standalone local branch (`fix/mbp13-3-keyboard`) rebased cleanly onto `omacom/omarchy` `quattro` (`7efcaf135`); `apple-keyboard-integration-test.sh` passes; companion `omarchy-pkgs` settings packaging needs rebase | Final owner sign-off to push and open PR |
| Lid wake and suspend | Local opt-in Omarchy proposal for EC wake, guarded `s2idle` and controller cleanup; `omarchy#11624` separately covers NVMe `d3cold_allowed` scoping | Full final-branch checks, attended split-installer/removal validation and unresolved power/recovery behavior |
| Touch Bar display recovery | Hardware evidence on [T1Bridge #47](https://github.com/standardagents/t1bridge/pull/47) (including `7.3.6-15` + Touch ID compatibility) and PR #58 comparison; hold our separate display-hook PR | Broader/long-sleep testing and upstream driver delivery; do not ship duplicate recovery by default |
| Touch ID & keybag sleep lifecycle | Coordinate with [omarchy #14627](https://github.com/omacom/omarchy/pull/14627) (selected upstream for T1 Touch ID detection) and report 64-load suspend/wake lifecycle evidence to [T1Bridge #14](https://github.com/standardagents/t1bridge/issues/14) | Cold power-off reset and multi-cycle verification of `95-t1bridge-keybag-sleep.conf` |
| CS8409 audio on Linux 7.3 | Corroborate [omarchy #21970](https://github.com/omacom/omarchy/pull/21970) with `7.3.6-15-omarchy` live-reload verification and `dkms.conf` `KERNELRELEASE=$kernelver` catch | Upstream PR review and merge |
| Resume latency | [ACPICA #1235](https://github.com/open-acpica/acpica/pull/1235) was merged for `linux-t2` in [omarchy-pkgs #4396](https://github.com/omacom/omarchy-pkgs/pull/4396); downstream carry [omarchy-pkgs #544](https://github.com/omacom/omarchy-pkgs/pull/544) for `linux-omarchy` remains open and needs rebase onto `7.3.6` | Maintainer rebase and merge of `#544` onto `linux-omarchy` |
| Battery retention / critical power | Separate investigation, with evidence in this repository | Identify the cause and validate a fix before choosing its upstream code destination |

These are five work areas, not a promise of five PRs. Keyboard source and
packaging need separate changes; other areas already have upstream proposals.
The existing [Omarchy draft #14894](https://github.com/omacom/omarchy/pull/14894)
preserves the earlier combined proposal and stays a draft. New code submissions
wait for the full applicable test gate. Documentation and hardware reports can
be published while those gates remain open.

The last complete baseline run used Omarchy `77bfaca`, companion packages
`7aa7343` and ISO sources `4f4b3e3`. After environment-specific reruns, three
baseline failures remained: a Grok assertion mismatch, package removal lifecycle
and polkit file ownership. This is a report of those pinned revisions, not a
claim about today's upstream head. Final atomic branches still need their own
complete runs and package checks. Missing CI results and skipped tests are not
passes. [The review](review.md#test-gate-and-current-blockers) records the detail.

## Work order

1. Investigate premature AC wake using the completed battery/AC comparison.
   Preserve Wi-Fi recovery as a separate finding; do not infer a wake source
   from a status bit also present after the successful battery wake.
2. Repeat and extend battery S3 testing, including measured retention and
   critical-power recovery. One short successful cycle does not pass these gates.
3. Review Thunderbolt SXFP v4 against our v3 backport separately; account for
   the author's unresolved locking/hotplug question before selecting a test.
4. Consolidate Touch Bar evidence: exact PR #58 acknowledged both notifications
   but still woke prematurely on AC; the successful battery cycle retained
   PR #47 and its guarded post-S3 recovery. Do not combine those claims.
5. Qualify audio, including capture while playback closes, and external USB-C
   functionality. Track the published GPIO recovery port before selecting it.
6. Address the separate external-monitor helper bug and refresh the atomic
   source/package proposals. Publish scoped evidence; submit code only after
   its applicable checks and physical validation pass. Retire duplicate
   recovery only when the driver path is sufficiently validated and available.
7. Revisit trackpad edge/palm rejection last, keeping tap-to-click enabled.

The security review also repaired local audio DKMS source ownership and hardened
the published installers. Click-to-focus was restored locally; extended typing
validation remains pending. Wi-Fi, audio and conditional T1 firmware recovery
remain documented community prerequisites rather than automatic new installers.
