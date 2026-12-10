# Findings and limits of the evidence

This chronology summarizes our local repair notes and the owner's observations.
It contains no raw journals, machine identifiers, restore transcripts or
firmware. Times are approximate where the owner reported them.

## Update: Omarchy 4.6.1-1 (`7.3.6-17`), encrypted hibernation fix, Wayland GPU fix, and Touch ID latency trace, December 10

- **Closed-lid `s2idle` battery depletion (Dec 8 → Dec 10):** after closing the
  lid on battery at `19:55:30`, `s2idle` woke every 3–4 seconds for 8 cycles
  (`19:56–20:00`) before staying suspended at `20:00:15` and draining to 0% by
  `23:42:57` (~3h 42m; UPower left an incomplete atomic voltage temp file at
  `23:42:57.394` and the hardware RTC stopped at `23:49:35`). That full power
  loss also cold-reset the wedged T1 SEP.
- **Hibernate hang diagnosis and fix (`7.3.6-15` → `7.3.6-17`):**
  - Default `HibernateMode=platform` with `pm_async=1` and `brcmfmac` loaded
    hard-hung inside `PM: hibernation: hibernation entry` before writing a swap
    image (`PM: Image not found (code -22)` on next boot), triggering 5 Intel
    Skylake MCE 3-strike watchdog timeouts (`Bank 3/4: be00000000800400` /
    `fe00000000800400`) across all 4 cores.
  - Adding `pm_async=0`, unloading `brcmfmac` + undocked `thunderbolt`,
    switching to `HibernateMode=shutdown` (ACPI S5), and stopping `fprintd` /
    `t1-touchid-auth` before `t1bridge-keybag` eliminated the hang:
    `pm_test=devices` (`6.39 GB` in `3.47s`), a 5.5-minute battery hibernate
    (`6.43 GB` in `3.01s`), and a **1h 7m unplugged lid-close hibernate
    (`12:18 → 13:25`, `39% → 40%`)** all resumed cleanly into the live session
    with zero coredumps, Wi-Fi back in ~4.5s, and Touch ID working.
- **Mesa 26.3 AMD GFX8 `SIGILL` GPU crash:** `gdb` inspection of Chromium's
  `gpu-process` core (`SIGILL` at `ud2`) confirmed AMD modifier
  `0x02000001D0CA0400` in `%rbx` tripping `test %ebx,%ebx; js ud2`
  (Chromium's signed `EGLint` range check). Upgrading to Omarchy `4.6.1-1`
  ([#21702](https://github.com/omacom/omarchy/issues/21702) /
  [#21834](https://github.com/omacom/omarchy/pull/21834)) automatically set
  `HYPRLAND_EGL_NO_MODIFIERS=1`, eliminating all GPU crashes on Chromium `159`
  and 1Password `8.12.48-1` under native Wayland.
- **Touch ID unlock latency ([T1Bridge #77](https://github.com/standardagents/t1bridge/issues/77)):**
  a millisecond journal trace of Polkit Touch ID auth (`5.80s` total; `0.85s`
  actual T1 scan) showed `t1-touchid-auth` stopping and synchronously restarting
  `t1bridge-keybag.service` (`+1.07s` each) twice per unlock (`list` and
  `verify`, separated by 69 ms). Immediately after a cold hibernate resume, T1
  boot + `t1bridge-keybag` retry adds another ~8.5s (~14s total).

## Update: Omarchy 4.6.0-1 (`7.3.6-15`), Touch ID, CS8409 7.3 audio, and 64-load SEP keybag wedge, December 7–8

After updating to Omarchy `4.6.0-1` and stock `linux-omarchy 7.3.6-15-omarchy`
(keeping `t1bridge-dkms 0.1.12.r47.d43d2c5-1` and `macbook-suspend`), we verified
Touch ID and Linux 7.3 audio locally and observed a multi-cycle sleep interaction:

- **CS8409 audio (`7.3.6-15-omarchy`):** `snd_hda_macbookpro/0.1` (`89b22ff`)
  failed DKMS compilation on `7.3.6-15` at `codec->jacktbl.used` because Linux
  7.3 backported the linked-list `jacktbl` conversion. Applying the
  `HDA_JACKTBL_LIST` patch from `omacom/omarchy#21970` (`cs8409-jacktbl-7.3.patch`)
  plus `MAKE="make KERNELRELEASE=$kernelver"` in `dkms.conf` compiled cleanly and
  restored `CS8409/CS42L83` (`line_outs=2 ... type:speaker`) via live PCI
  `0000:00:1f.3` reload.
- **Touch ID (`t1bridge 0.1.12-1`, `libfprint-t1bridge 1.94.100-20`, `fprintd-t1bridge 1.94.5-17`):**
  after enabling the Touch ID sockets, adding a scoped UFW rule allowing inbound
  TCP `61500` on the `apple_t1_ncm` link strictly from `fe80::aede:48ff:fe33:4455`,
  and running `t1bridge-import.service` (`ExecMainStatus=0`), the first
  `fprintd-enroll -f right-index-finger` failed in ~5 seconds with
  `t1bridge keybag: prepare device keybag failed`. After clean broker exit, the
  second attempt completed (`enroll-completed`), `fprintd-verify` passed
  (`verify-match`), `t1bridge status` reported `keybag: ready`, and PAM was
  configured for `sudo`, `polkit-1`, and `omarchy-lock-fingerprint`
  (`max-tries=3 timeout=10`).
- **Overnight `s2idle` and SEP 64-load exhaustion:**
  - Stock `7.3.6-15-omarchy` entered `s2idle` at `04:18:16` and slept
    continuously for **8 hours 54 minutes** until `13:12:08`, resuming in ~1
    second with `thunderbolt` unloaded/reloaded (`host_reset=0`).
  - Between `21:30` and `02:32` before that long sleep, 21 short idle-sleep
    cycles (~3.5s each) left `t1bridge-keybag.service` active across suspend,
    causing `t1bridge keybag relay: receive keybag notifications failed` on each
    cycle and racing `fprintd-resume` / lock-screen verification during
    `RestartSec=2` (**3 keybag loads per sleep cycle**). At `02:32:56`, on the
    **64th** load (`21 × 3 + 1`), `t1-keybag-relay` began failing continuously
    with `t1bridge keybag relay: load biometric keybag failed`
    ([T1Bridge #14](https://github.com/standardagents/t1bridge/issues/14)).
  - A guarded `systemd-suspend` drop-in (`95-t1bridge-keybag-sleep.conf` ->
    `/usr/local/sbin/macbook-t1bridge-sleep`) now stops `fprintd`,
    `t1-touchid-auth`, and `t1bridge-keybag` before suspend and starts
    `t1bridge-keybag` synchronously (8s timeout) after resume. Resetting the
    volatile SEP wedge requires one full shutdown and power-on.

## Update: November 10–12 S3 battery/AC comparison and premature AC wake

Across nine completed S3 cycles on `7.2.15-1-omarchy-s3-trial` with temporary Wi-Fi
FEM v3 (`chipcontrol 0x00000000`), PR #47 display driver, and `macbook-suspend`:

- **Battery S3 (2 cycles):** slept 57.41s and 295.97s until lid open, with
  immediate screen wake, Touch Bar/Fn, and 5 GHz Wi-Fi recovery (global
  connectivity ~5.36s after resume).
- **AC S3 (7 cycles, both hinge-side ports, Lenovo 45 W and Apple 87 W):**
  exited S3 prematurely after **2.71–3.30s** while the lid stayed closed, leaving
  the screen dark on lid open until a brief power-button press (~24–41s later).
  The 9th cycle confirmed that disabling OS wake permissions for the PCIe/NHI
  group (`GPE 0x69`) still exited S3 in **2.707s**; the exact firmware wake
  trigger remains unidentified.
- **T1Bridge PR #58 check:** an isolated exact-PR #58 test logged both
  `SOCW(0)` and `SOCW(1)` returning `0`, yet AC S3 still exited after 3.50s.
- **Battery gauge discontinuity:** during the 295.97s unplugged battery cycle,
  reported remaining charge jumped **5,487 → 5,546 mAh** across S3 and fell
  196 mAh over 3 minutes awake afterward (~124 mAh integrated), confirming gauge
  stepping prevents short-cycle sleep-wattage estimates.

## Update: automatic battery recording and third ACPI recovery, October 20

The repeat test recorded 322 snapshots, including about five minutes unplugged
before sleep, 900.67 seconds suspended and 121 seconds after wake. AC remained
disconnected through the entire sleep and post-wake capture. The owner reported
that all seven test steps worked, including automatic wake and Touch Bar/Fn;
no numerical wake-time estimate was supplied for this cycle. Suspend counters
advanced from one to two successes with zero failures, both controller pairs
recovered, and `pm_async` returned to 1. This is the third attended ACPI-kernel
recovery and seventh directly observed #47 display/Fn recovery.

The recorder exposed remaining-charge estimates that do not track a simple
before/after sleep comparison:

| Sample | Reported remaining charge |
| --- | --- |
| Last sample before suspend, 10:40:31 PDT | 5,256 mAh |
| First sample after wake, 10:55:38 | 5,310 mAh |
| End of post-wake recording, 10:57:39 | 5,012 mAh |

The apparent 54 mAh increase happened while unplugged. The following 121
seconds showed a 298 mAh decrease, while trapezoidal integration of sampled
awake current accounts for about 67 mAh. For comparison, the last minute
before sleep showed a 42 mAh decrease and about 42 mAh from sampled current.
Delayed reporting of sleep consumption or gauge recalculation could explain
the post-wake discrepancy; neither cause is established. These are readings
from the same battery interface, not independent electrical measurements.
Do not publish the residual as measured sleep power or claim battery retention
is fixed. The earlier five-hour depletion remains unresolved.

A separate source review found that this kernel's ACPI SBS driver obtains
`capacity` from command `0x0e`, the percentage of original design capacity,
rather than `0x0d`, the percentage of current full-charge capacity. An existing
[upstream patch proposal](https://lists.openwall.net/linux-kernel/2026/09/03/1310)
addresses that mismatch. This explains why the raw percentage and percentages
computed from remaining/full charge differ; it does **not** explain the
remaining-charge jumps or fix sleep consumption. No driver change was made.

## Update: second fast wake; battery measurement inconclusive, October 20

On a different boot of the same ACPI trial kernel and PR #47 driver, the owner
closed the lid on battery for 15 minutes, opened without pressing keys and
reported nearly immediate wake with Touch Bar/Fn working. Kernel suspend
counters advanced from zero to one success with zero failures. The difference
between elapsed boot time and elapsed monotonic time was 908.5 seconds asleep.
Both Thunderbolt and both USB-C controller driver bindings recovered, and
`pm_async` returned to 1. No userspace unpark was used. This is the second
fast-wake observation and sixth directly observed #47 display/Fn recovery.

The last charge-history sample before sleep was 94.62% at 08:41:07 PDT.
Suspend preparation began at 08:41:36; the first sample after wake was 93.76%
at 08:56:49. That apparent 0.85-percentage-point difference is **not a reliable
isolated sleep-consumption measurement**: the first resume sample reported
zero instantaneous power, and charge readings subsequently dropped to 89.85%
within 40 seconds and 88.95% within 70 seconds. Readings also changed sharply
just after unplugging before the test. Delayed gauge updates or recalculation
are possible; this test does not establish the cause.

The final manual snapshot at 09:02:40 included about 6.6 minutes awake across
the before/after interval, and charging was already recorded by 09:01:48.
Its raw charge difference must not be divided by the sleep duration to claim
sleep power. The 22–30 W history samples after wake describe awake operation.
The next test needs automatic sampling before sleep and through the post-wake
settling period, with the charger disconnected throughout. The earlier severe
long-sleep battery depletion remains unresolved.

## Update: fast wake and severe battery depletion, October 14–19

The separately named `7.2.5-3-omarchy-acpi-trial` build carries the ACPICA
address-derivation correction from
[omarchy-pkgs #544](https://github.com/omacom/omarchy-pkgs/pull/544), using the
same kernel baseline and PR #47 Touch Bar driver as the preceding tests.
The original kernel remains installed as a fallback.

After booting the trial on October 14, the owner confirmed startup illumination
and Fn. The attended 30-second lid cycle that evening resumed successfully,
with the owner reporting **about one second to illumination and everything
working**. Controller cleanup ran without the separate userspace unpark hook.
This is the fifth directly observed #47 display/Fn recovery, and the first on
the corrected kernel. It is one fast-wake observation, not repeated validation.
No new per-bridge timing or corrected mailbox-address trace was captured.

On October 19 the owner reported finding the battery flat after about four
days unplugged with the lid closed. Saved journals and battery history narrow
the depletion to October 15; times below are Pacific daylight time:

| Time | Evidence |
| --- | --- |
| 06:43:09 | Last charge-percentage sample before sleep: 97.94% |
| 08:01:17–18 | Lid closed; guarded preparation succeeded; kernel entered `s2idle`; battery history still reported fully charged |
| 13:08:12 | Returned from suspend after about 5 hours 7 minutes, without a recorded lid-open event; battery reported 0% and 9.751 V |
| 13:08:32–34 | UPower requested `suspend-then-hibernate`; userspace froze; the journal ends without confirmed hibernation or orderly shutdown |

There are no intervening full resumes in the saved journal. This strongly
supports severe battery depletion during the closed-lid suspend interval.
It does not identify the device drawing power, the wake trigger or what
happened after the last record. The 17.844 W sample shortly after resume is
an **awake** reading, not a sleep-power measurement. A controlled test with
charge/energy readings immediately before and after sleep is still needed.

The installed controller preparation/recovery hooks apply only to
`systemd-suspend.service`, not the emergency `suspend-then-hibernate` or
hibernate services. That is a compatibility gap to resolve and test; it does
not prove why the emergency action failed to record completion, since the
battery already reported 0%. No sleep policy was changed during this review.
Shut down for long unplugged periods until battery retention is fixed.

## Update: Touch Bar recovery confirmed, October 9

The earlier dark-after-resume limitation below is superseded for the tested
configuration. One report-3 unpark restored illumination and Fn in two manual
tests. The automatic hook then recovered the display in four owner-confirmed
lid cycles, including one after a full reboot. The last two owner-timed wakes
were about 13 seconds each. See [the implementation and scope](touchbar.md).

Corresponding kernel traces measured 12,684.043 and 12,690.102 ms in noirq
resume. The two upstream bridge callbacks took 6,242.186 + 6,242.833 ms and
6,246.280 + 6,244.691 ms respectively. The complete Touch Bar hook took 0.738
and 0.739 seconds; its writes took 11.9 and 12.1 ms. Different timing boundaries
mean these numbers should not be added to the owner's estimates.

No SOCW call, USB reset, driver replacement or firmware regeneration was used
to recover the panel. Longer sleeps, battery retention and external port
function remain unvalidated. The [October review](review.md) records subsequent
security, focus and upstream work separately from physical sleep validation.

## Startup hardware, September 27

The initial Omarchy installation had missing T1 firmware, weak/unconfigured
Wi-Fi, missing speaker support, an obsolete unbuilt SPI driver package and an
NVMe workaround pointed at the discrete GPU. We installed a model-specific
BCM43602 board configuration and the community audio driver, corrected the
NVMe target, removed the obsolete package and built `t1-revive 0.1.3`.

The owner performed attended regeneration, then we installed signed T1Bridge
packages. A full shutdown/power-on loaded the T1 as `05ac:8600` and configuration
2. The owner confirmed speakers, Wi-Fi and a lit, working Touch Bar. That
established startup behavior, not sleep recovery.

## Sleep experiments, September 28

Deep/S3 resume failed with Radeon SMU firmware errors and inaccessible Alpine
Ridge controllers. The initial `s2idle` test recovered graphics but both USB-C
xHCI controllers logged `not ready 65535ms after resume; giving up` and lost
their driver bindings. The Touch Bar was dark.

Temporarily unloading Thunderbolt and using synchronous callbacks prevented
those recorded controller failures. Automatic lid wake was still missing in
one test: the owner opened the lid, waited a minute and then used Shift.

Tracing measured **12,673.906 ms in noirq resume**, including bridge callbacks
of **6,236.185 ms** and **6,238.227 ms**. The later device-resume phase took
**504.606 ms**. These kernel phase measurements do not cover the same start/end
points as the owner's visible wake estimates.

Lid wake permission was enabled and EC wake policy was `N`, but the EC GPE's
wake-mask capability check returned `AE_TYPE`. Our model-gated EC module called
the kernel's EC helper; the follow-up returned `AE_OK`.

With that helper, the owner confirmed automatic wake from opening the lid,
without Shift, in about **10 seconds**. The logs recorded an EC wake and no
repeat of the prior xHCI, inaccessible-PCI or Radeon failures. A further trace
measured **12,672.744 ms in noirq resume**, again largely the two bridges.

The combination was installed persistently through DKMS and systemd. This did
not resolve Touch Bar display recovery.

## After reboot, September 29

The first fresh-boot lid cycle woke automatically in about **15 seconds**, per
the owner. The persistent pre/post hooks ran and both controller pairs remained
bound without the earlier readiness/graphics failures.

The owner explicitly confirmed the Touch Bar was lit after reboot, then went
dark after sleep. Touch input still appeared to work. T1 configuration 2, DRM
`connected`/`enabled`/`On`, and active services persisted despite visible darkness.
DRM card numbers changed across boots; hard-coded card indices are inappropriate.

Restarting the renderer did not illuminate the display. A hardware-service
restart also did not establish a working recovery. A later short reply trace
captured no responses, but a confirmed display update was not established within
the capture window. That trace is inconclusive and identifies no failing component.

## Owner follow-up, October 5

The owner reported that lid closing/opening works in general. The Touch Bar
display **never reappears after waking**, although the button zones still work.
They also reported the laptop ran flat while closed over a couple of days.

That battery report is an observed limitation. The available evidence does not
distinguish a missed suspend, an unexpected wake, or continuous excessive
`s2idle` draw. Existing October 5 review noted a September 30 log ending at
suspend followed by a new boot with no recorded resume; that does not by itself
identify the cause of the depletion.

## Touch Bar recovery and controlled driver trial, October 9–13

Two manual unparks and four automatic recoveries were confirmed on October 9,
including a sleep cycle after a full reboot. The display was parked while its
touch input still worked; one bounded HID awake report restored visible icons
and Fn behavior. See [the optional recovery hook](touchbar.md).

On October 13 we tested [T1Bridge PR #47](https://github.com/standardagents/t1bridge/pull/47)
at `d43d2c52d965ce0ee495e311a6cf982ab6cc9b4f`, based on installed 0.1.12,
with the userspace display hook disabled and the existing controller workaround
retained. Initial attempts aborted with internal xHCI EBUSY; a stock-driver
comparison in that same boot also aborted. These were not successful sleeps
or faster resumes, and their cause remains unresolved. A failed suspend also
exposed a limitation of our hook: it skips recovery when the suspend service
fails, which can leave the panel parked after an abort.

After a fresh boot, three stock cycles passed, including one after unloading
and reloading the unchanged stock display driver. The subsequent #47 trial
produced two directly observed successful sleep/display recovery cycles without
the userspace unpark hook: approximately 28 seconds and 120 seconds asleep,
with working Touch Bar/Fn afterward. One further suspend succeeded in the logs
without a separate visual report. Kernel counters and systemd results confirm
actual sleep, rather than screen blanking after an aborted attempt.

Visible wake remained 17–18 seconds. In the observed two-minute #47 test,
the two Alpine Ridge bridge callbacks consumed 8.705 and 8.582 seconds of a
17.491-second noirq-resume phase; ordinary device resume took 0.526 seconds.
Stock controls had comparable timings. This locates the dominant delay in
bridge recovery but does not identify the precise firmware operation responsible.
[Kernel packaging PR #544](https://github.com/omacom/omarchy-pkgs/pull/544)
is a candidate for a separate investigation; its correction has not been
tested on this machine. No faster-wake or battery improvement is claimed.

The tested #47 source passed all components of its quality target across staged
runs, including 980 Rust tests, native/sanitizer checks, dependency policy,
kernel builds and isolated packaging verification. Three opt-in
firmware/hardware tests were not run. A local package built from that exact
source, `t1bridge-dkms 0.1.12.r47.d43d2c5-1`, is now installed.
Its extracted sources rebuilt successfully, and installation
verified the disk modules and boot image while preserving the kernel and boot
arguments. The unpark override now persists across reboot.

A full reboot then loaded the expected #47 module, with visible Touch Bar and
working Fn at startup. The first lid cycle after that reboot also passed:
automatic wake in approximately 18 seconds, visible icons and working Fn.
Kernel counters advanced from zero to one successful suspend with zero failures;
systemd reported success and ran only controller cleanup, with no userspace
unpark. This is the third directly observed #47 sleep/display recovery pass.
Detailed per-device timing was disabled after reboot, so this cycle adds a
visible-wake estimate, not a new bridge timing measurement. These results
validate this local package's startup and one post-reboot recovery; they do
not validate long sleeps, other models or the separate Omarchy installers.

A second post-reboot cycle also passed, bringing #47 to four directly observed
recoveries, with two after installing the package and rebooting. The owner again
reported approximately 18 seconds and working Touch Bar/Fn; counters reached
two successes and zero failures in that boot. A temporary entry kprobe counted
ACPI PCI configuration reads at segment 0, register `0x530`, width 32, without
changing arguments or return values. The baseline count was zero. Across the
attended cycle, **all 200,160 matching reads went to `00:00.0`**, with no dropped
histogram entries or missed probe hits. This is the host bridge, rather than
the two Thunderbolt upstream bridges at `04:00.0` and `7a:00.0` whose firmware
declares the mailbox regions. Static firmware review found the matching bounded
CIOR/CRMW polling paths. This supports the wrong-address diagnosis behind #544;
the observation does not itself test the fix or capture first-use region
derivation, which may already have been cached.

This instrumented cycle slept for 25.561 seconds. The two bridge callbacks took
8.883304 and 8.768498 seconds; total noirq resume was 17.859020 seconds and
ordinary device resume was 0.531384 seconds. Instrumentation can add overhead,
so this is diagnostic evidence, not a precise speed comparison. The trace was
removed and prior logging settings restored. At that point the original kernel
and sleep workaround were unchanged; the subsequent patched-kernel result is
recorded in the October 14–19 update above.

## What remains to prove

| Question | Current evidence | Required next measurement |
| --- | --- | --- |
| Does lid opening reliably wake it? | Several recorded successes and owner follow-up | Repeated cycles after fresh boots, on mains and battery |
| How fast is visible wake? | About 1 second in two ACPI-trial tests on separate boots, including 15 minutes on battery; previously 17–18 seconds | Broader repeated testing |
| Does the correction remove the bridge delay? | Old kernel: 200,160 wrong-address reads; corrected kernel: two visibly faster wakes | Verify corrected addresses and per-bridge timing on the trial kernel |
| Can the display hook be retired? | Seven observed #47 recoveries with it disabled, including three on the ACPI trial | Broader repeated/long-sleep validation and upstream driver delivery |
| Is closed-lid power use acceptable? | No: nearly full to 0% across about five hours of confirmed suspend | Controlled undocked charge/energy snapshots and device power-state investigation |
| Is critical-battery handling safe? | Emergency suspend-then-hibernate bypasses the MacBook hooks; completion unconfirmed | A compatible, tested critical-power action and recovery path |
| Do external ports work after wake? | Controllers remain bound | Functional USB-C, display and Thunderbolt tests |
| Does it work while docked? | Current helper deliberately refuses that suspend | A separate docked policy and hardware tests |

Related upstream work includes
[Omarchy discussion #4695](https://github.com/omacom/omarchy/discussions/4695)
and [T1Bridge issue #18](https://github.com/standardagents/t1bridge/issues/18).
Similar symptoms on a `14,2` using S3 do not establish the same cause on our
`13,3` using `s2idle`. These are references to compare, not proof of a fix here.
