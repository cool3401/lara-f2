# lara-f2 — iPad 9 edition (A13, iPadOS 27.0–27.2.1)

**Semi-jailbreak kernel R/W — proven working on iPad 9th generation** (iPad12,1, iPadOS 27.2.1, build 24B156), believed to be the first working instance on this device.

Fork of [Ping-2o/lara-f2](https://github.com/Ping-2o/lara-f2) (ANE F2 plane-ID kernel R/W) with **iPad 9 fixes**. Everything is built on their work — go star the upstream too.

## What was broken on iPad 9 (A13) and how this fork fixes it

| Problem | Fix |
|---|---|
| Exploit init fails at ~78% / "initialization failed" — a single transient ANE model-load failure aborts the whole init (`proc walk` dies on first failed kread) | **kread64 auto-retry** (×3, 100 ms backoff) — init now survives ANE flakiness |
| "Disable OTA Updates" always fails: VFS path can't reach `/var/db` (seed sandbox extension only covers `/var/mobile`) | **OTA fallback to launchd RemoteCall** (launchd can read/write `/var/db/com.apple.xpc.launchd/disabled.plist`) |
| RemoteCall is flaky on iPad 9 (one success per several attempts, see upstream issue #82) | **Auto-retry ×5** with 3 s pauses — one button press does the whole roll |

Full experiment log: [`IPAD9_BUILDS.md`](IPAD9_BUILDS.md) — 8 builds, every failure and every lesson.

## Proven on

- iPad 9 Wi-Fi (iPad12,1), iPadOS 27.2.1 (24B156)
- ✅ Kernel R/W (kernel_base `0xfffffff0413f4000`, selftest all PASS, kwrite verified)
- ✅ Initialize System (VFS + SBX escape, seed extension)
- ✅ Screen Time disable (persists across reboots)
- ✅ OTA Updates disable via launchd (reboot to apply)
- ⚠️ RemoteCall remains flaky on A13 (upstream-known), OTA auto-retry works around it

Other iPadOS 27.0–27.2.1 devices from the upstream offsets DB (41+ devices / 701+ builds) should work even better — iPad 9 is the least-tested one we fixed.

## Install

1. Download the IPA from [Releases](../../releases).
2. Sideload with [Sideloadly](https://sideloadly.io) (free Apple ID works, 7-day resign) → trust in Settings → General → VPN & Device Management.
3. **Developer Mode ON** (Settings → Privacy & Security → Developer Mode, reboot + confirm).
4. Launch → **Fetch Signed Profile** (needs internet; in Russia the profile mirror `*.pages.dev` is intermittently blocked — use a VPN).
5. **Run Exploit** → **Initialize System** → **Initialize RemoteCall**.
6. Tweaks (🐞) → **OTA Updates → Disable OTA Updates** → **Screen Time → disable** → reboot.

> [!WARNING]
> - Kernel exploitation can panic the device. Back up first (we didn't — don't be us).
> - **Never update to iPadOS 27.3+**: the ANE bug is fixed there and the exploit window closes forever.
> - This is a semi-jailbreak: no persistence, effects of plist edits survive reboot, exploit session does not.

## FAQ

**Can this downgrade my iPad?** No. Downgrade below the currently-signed version is cryptographically impossible on A13 without a BootROM/SEP exploit (no checkm8 on A13, no public SEP work) — and no SHSH2 blobs can help without nonce control. This fork is about debloat/speed on 27.2.1, not downgrading.

**Does it speed up a slow iPad 9?** That's what we use it for: disabling OTA/update daemons, Screen Time agents, junk cleanup, animation speed tuning (Fluidity). See the ledger for the full debloat session.

**WiFi vs Cellular?** Offsets DB covers both iPad12,1 and iPad12,2 for 27.0–27.2.1.

## Credits & license

- [Ping-2o/lara-f2](https://github.com/Ping-2o/lara-f2) and upstream [rooootdev/lara](https://github.com/rooootdev/lara) — the toolbox and the ANE F2 exploit
- [Terminus](https://github.com/Revealer-team/Terminus) (GPL-3.0 + Dopamine exception), Cyanide (AGPL-3.0)
- This fork follows the same licenses. Source is here, builds are in [Releases](../../releases) and CI.

⭐ If this saved your iPad 9 from sluggishness — star the repo and the upstream.
