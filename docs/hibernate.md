# Encrypted Hibernation on MacBookPro13,3 (Omarchy 4.6.1 / Linux 7.3.6)

Because `s2idle` on `MacBookPro13,3` still drains the battery to 0% in ~3.5–5
hours (and occasionally wakes every 3–4 seconds while closed), **encrypted
hibernation to disk** is the reliable zero-drain sleep path on stock
`linux-omarchy 7.3.6-17-omarchy`.

## Why stock hibernation failed first

With only Omarchy's default hibernation setup (`omarchy-hibernation-setup`,
encrypted `/swap/swapfile` on `/dev/mapper/root`, `resume=` / `resume_offset=`,
and `HOOKS+=(resume)`) plus `thunderbolt` unloaded:

- `systemctl hibernate` entered `PM: hibernation: hibernation entry` and
  hard-hung during device freeze/snapshot before writing an image.
- The next cold boot logged `PM: Image not found (code -22)` and 5 Intel
  Skylake Machine Check Exceptions across all 4 CPU cores
  (`Bank 3/4: be00000000800400` / `fe00000000800400` — Internal Timer /
  3-strike watchdog timeout, with two cores inside loadable kernel modules).

## Working configuration

Three additions made hibernation reliable on `Omarchy 4.6.1-1` /
`linux-omarchy 7.3.6-17-omarchy`:

1. **Unload `brcmfmac` (Broadcom Wi-Fi) + undocked `thunderbolt`, and force
   `pm_async=0`** across hibernate/thaw via
   [`hibernate/macbook-hibernate-thunderbolt`](../hibernate/macbook-hibernate-thunderbolt)
   installed on both `systemd-hibernate.service.d/` and
   `systemd-suspend-then-hibernate.service.d/`.
2. **Use `HibernateMode=shutdown`** via
   [`hibernate/61-macbook-hibernate-shutdown.conf`](../hibernate/61-macbook-hibernate-shutdown.conf)
   so the system powers off via ACPI S5 after writing the swap image instead of
   entering Apple's ACPI S4 `platform` path (same pattern as
   [omacom/omarchy#14961](https://github.com/omacom/omarchy/pull/14961)).
3. **Stop/start `t1bridge` Touch ID services cleanly around sleep/hibernate** via
   [`hibernate/macbook-t1bridge-sleep`](../hibernate/macbook-t1bridge-sleep) and
   [`hibernate/40-t1bridge-keybag-sleep.conf`](../hibernate/40-t1bridge-keybag-sleep.conf)
   (sorted **before** `50-macbook-thunderbolt-hibernate.conf` with `systemctl start --no-block`
   so `t1bridge-keybag.service` initializes in parallel with `thunderbolt`/`brcmfmac`
   reload on wake). Bonus: because `HibernateMode=shutdown` powers the T1 chip
   completely off, every hibernate cycle also clears the T1 SEP's 64-load keybag
   handle table ([T1Bridge #14](https://github.com/standardagents/t1bridge/issues/14)).
4. **Hybrid instant-wake + zero-drain (`suspend-then-hibernate`) with ACPI wakeup trim:**
   [`hibernate/macbook-wakeup-trim`](../hibernate/macbook-wakeup-trim) +
   [`hibernate/macbook-wakeup-trim.service`](../hibernate/macbook-wakeup-trim.service)
   disables noisy PCIe/USB ACPI wakeups (`PEG0`, `PEG1`, `XHC2`, `PEG2`, `XHC3`,
   `RP01`, `ARPT`, `RP17`, `XHC1`), leaving only `LID0`, `SPIT`, and `rtc0`
   (`rtc_cmos.use_acpi_alarm=Y` is enabled by default on `7.3.6-17-omarchy`).
   Combined with `HibernateDelaySec=15min` and
   `HandleLidSwitch=suspend-then-hibernate`, short breaks (<15 min) wake in
   ~0.4s without chime or LUKS prompt, while longer breaks automatically
   transition via RTC alarm to 0 W encrypted hibernate.

## Install

Ensure Omarchy hibernation is already enabled and encrypted first:

```bash
omarchy-hibernation-available && omarchy-hibernation-encrypted
```

Then install the helpers and systemd drop-ins:

```bash
sudo install -Dm755 hibernate/macbook-wakeup-trim /usr/local/sbin/macbook-wakeup-trim
sudo install -Dm644 hibernate/macbook-wakeup-trim.service \
  /etc/systemd/system/macbook-wakeup-trim.service
sudo install -Dm755 hibernate/macbook-hibernate-thunderbolt /usr/local/sbin/macbook-hibernate-thunderbolt
sudo install -Dm755 hibernate/macbook-t1bridge-sleep /usr/local/sbin/macbook-t1bridge-sleep
sudo install -Dm644 hibernate/61-macbook-hibernate-shutdown.conf \
  /etc/systemd/sleep.conf.d/61-macbook-hibernate-shutdown.conf

for unit in systemd-hibernate.service.d systemd-suspend-then-hibernate.service.d; do
  sudo install -Dm644 hibernate/40-t1bridge-keybag-sleep.conf \
    "/etc/systemd/system/$unit/40-t1bridge-keybag-sleep.conf"
  sudo install -Dm644 hibernate/50-macbook-thunderbolt-hibernate.conf \
    "/etc/systemd/system/$unit/50-macbook-thunderbolt-hibernate.conf"
done

sudo systemctl daemon-reload
sudo systemctl enable --now macbook-wakeup-trim.service
```

### Validate before making it automatic

1. Test an attended battery hibernate first:
   ```bash
   systemctl hibernate
   ```
   Wait for full power-off, press power, enter your LUKS passphrase, and verify
   display, Wi-Fi, Touch Bar, and Touch ID recovery. *(If resume ever hangs,
   press `E` in Limine and append `noresume` to boot normally.)*
2. Once verified, route **lid close on battery** to `suspend-then-hibernate`
   (instant wake <15 min, automatic 0 W hibernate after 15 min; keeping
   `HandleLidSwitchExternalPower=ignore` when plugged in):
   ```bash
   sudo install -Dm644 hibernate/40-macbook-lid-hibernate.conf \
     /etc/systemd/logind.conf.d/40-macbook-lid-hibernate.conf
   sudo systemctl reload systemd-logind.service
   ```

## Observed results (December 10, 2026)

- **`pm_test=devices` dry run (`7.3.6-17-omarchy`):** allocated `6.39 GB`
  snapshot in `3.47s`, froze/thawed cleanly with zero MCEs/errors; `t1bridge-keybag`
  returned in `~1s` and Wi-Fi reached `CONNECTED_GLOBAL` in `~3.5s`.
- **Attended 5.5-minute battery hibernate (`11:49 → 11:54`):** allocated
  `6.43 GB` in `3.01s`, powered off cleanly, resumed into the same boot with
  zero coredumps; Wi-Fi reached `CONNECTED_GLOBAL` in `~4.5s`.
- **Real 1h 7m unplugged lid-close hibernate (`12:18 → 13:25`):** battery
  remained flat (`39% → 40%`, effectively 0% drain), resumed cleanly into the
  live session on lid open + LUKS unlock, and unlocked via Touch ID.
- **20-second `s2idle` + RTC alarm test (`14:35:21 → 14:35:44`) & short lid-close
  `suspend-then-hibernate` (`14:39:50 → 14:40:09`):** after trimming noisy
  `/proc/acpi/wakeup` entries, `s2idle` stayed cleanly asleep with zero 3–4s
  spurious wakes, woke automatically on `/dev/rtc0` ACPI alarm (`23s`), and
  woke on lid open in **`0.40s`** with Touch ID unlock.
- **Expected UX notes:**
  - Apple EFI plays the Mac startup chime on wake (full S5 power-on).
  - You enter the LUKS passphrase first, then unlock the Omarchy lock screen.
  - Touch ID right after hibernate takes ~14s total (~8.5s for the cold-booted
    T1 chip + `t1bridge-keybag.service` retry, plus ~5.4s for the double
    `t1-touchid-auth` handoff tracked in
    [T1Bridge #77](https://github.com/standardagents/t1bridge/issues/77)).
