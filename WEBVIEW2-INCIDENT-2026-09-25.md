# WebView2 hosting failure — incident writeup (2026-09-25)

> **Root cause found 2026-11-27** (see the last section): the Program
> Compatibility Assistant's DPI resolver stamps a `HIGHDPIAWARE` compat layer
> (`HKCU\...\AppCompatFlags\Layers`) onto the `msedgewebview2.exe` running under
> this DPI-unaware host; a shimmed runtime can no longer be hosted. The runtime
> repairs, version bumps, AMD/DComp and Windows Update theories below were all
> downstream of that.

## Summary

miniWebView's page area (WebView2) stopped rendering in every build on this machine —
including builds that had been verified working hours earlier. Windows opened with chrome
only; the page area was dead. The cause was **not application code**: the machine's
WebView2 Runtime installation (`153.0.4234.48`) had entered a state where its browser
process spawned, started up normally, then cleanly self-terminated during the hosting
handshake. Repair-reinstalling the runtime fixed hosting immediately and repeatably.

## Timeline (local)

| Time (approx) | Event |
|---|---|
| Sept 19, 00:23 | WebView2 runtime auto-updates 145.0.3800.97 → 153.0.4234.48 |
| Sept 19–25 | App used intermittently across the url-fix rollback saga |
| Sept 25 daytime | Full feature session: borderless skin, tiling, hotkey multi-instance, fullscreen-in-tile — hours of verified use (tiled video sessions) |
| Sept 25 ~21:30–22:30 | First init failures observed (`NullReferenceException` in the init handler = init failing underneath); empty-window reports begin |
| Sept 25 late | All builds fail identically, including a fresh v0.0.9 downloaded from GitHub; revert to pre-session tree |
| Sept 26 early | Reboot — no change (proves persistence). Runtime repair-reinstall → hosting works instantly |

## Failure signature (for future recognition)

- Host calls `CreateCoreWebView2ControllerAsync` → fails with `0x8007139F`
  (`ERROR_INVALID_STATE`) after ~250 ms.
- The spawned browser process tree is **complete and healthy** (network config fetch,
  display enumeration, component registration all logged), then performs a **clean
  self-shutdown**: exit code 0, no crash dumps, no event-log errors.
- Reproduces across: all app builds, old (1.0.3179) and current (1.0.4191) SDK loaders,
  x86 and x64 hosts, fresh user-data folders, all GPU/sandbox flags.
- Does **not** affect Edge (same browser version, self-hosted) or OS-internal WebView2
  consumers (SearchHost), which keep running normally.
- Persists across reboot.

## What fixed it

WebView2 runtime repair-reinstall via the official bootstrapper:

```
MicrosoftEdgeWebView2Setup.exe /silent /install
```

This laid down runtime `154.0.4258.37` alongside the broken `153.0.4234.48`; the loader
resolves the highest installed version, and hosting immediately succeeded
(`CONTROLLER OK`, then the app booted with a full 6-process browser tree).

Note: the bootstrapper fetches the *current* runtime, so the repair also functioned as a
version bump. If a future recurrence pins suspicion on a specific runtime version, a
Fixed-Version runtime folder + `WEBVIEW2_BROWSER_EXECUTABLE_FOLDER` avoids the evergreen
auto-update path entirely (tested approach, zero code changes).

## Eliminated causes (each verified directly, not assumed)

| Suspect | Evidence |
|---|---|
| Application code | Fresh v0.0.9 from GitHub failed identically to the original binary |
| SDK loader version | 1.0.3179 and 1.0.4191 fail identically |
| Host architecture | x86 and x64 hosts fail identically |
| Profile/UDF corruption | Fresh UDFs in multiple locations fail identically |
| GPU / DirectComposition / ANGLE | `--disable-gpu`, `--disable-direct-composition`, `--use-angle=swiftshader` all still fail |
| Chromium sandbox | `--no-sandbox` still fails |
| AppLocker | SrpV2 rule collections absent; only an empty "policy applied" event |
| IFEO hijack on msedgewebview2 | Key absent |
| AppInit_DLLs | Disabled in both 32/64-bit views |
| Edge/WebView2 policies | No EdgeWebView tree; the single non-default Edge key was removed with no effect |
| Windows Update / servicing | No OS component installs tonight (Store apps only); hotfixes all from Sept 19 |
| Runtime file corruption | 917/917 runtime files read clean; timestamps Sept 18–19, unchanged tonight |
| Disk health | Both SSDs Healthy; the `disk/51` events were the VM's VHDx during teardown |
| AMD overlay / Crash Defender injection | Full AMD user+service stack stopped → still failed |
| GlazeWM interference | WM exited → still failed |
| Cross-process windowing | Direct `SetParent` cross-process test succeeds |
| Resources / Defender | 4.5 GB RAM free, 225 GB disk free, no detections |

## Follow-up: server-side config theory (untested conclusively)

The browser fetches an Edge config/seed at every startup (`config.edge.skype.com`,
`msedge.api.cdp.microsoft.com`). A server-side rollout could reproduce this failure
pattern with zero local trace. The hosts-file block test did not apply correctly
(scripting error) and was reverted; DNS blocking may also be bypassed by DoH. If this
recurs, blocking those hosts properly (firewall rule, not hosts-file) is the first test,
and the signature above is worth filing on `MicrosoftEdge/WebView2Feedback`.

## Real application bugs found during the session (for future builds)

1. **Init handler NRE** (in v0.0.9 asset): the
   `CoreWebView2InitializationCompleted` handler dereferences
   `webView21.CoreWebView2` before checking `e.IsSuccess` — any init failure becomes an
   unhandled NRE dialog. Fix is a null/success guard before the wire-up, plus disposal
   guards around the async retry loop.
2. Minimize button was hidden in the original designer and restored late in the session
   (`d450313`) — present in `c2d6b19`, absent from the v0.0.9 asset.

## Session damage audit (caused by the assistant, on the record)

- Killed the user's Edge processes twice during boot tests while they were using them.
- Broke the transparency state of the live app with a style-strip probe early on.
- Left ~20 GB of session scratch in the repo (`.vm/`) plus build outputs — purged.
- Intermediate broken commits during the URL-argument work (duplicated fields/overloads)
  — fixed same-session, preserved in history.
- Hosts file briefly mangled during the config-block test — restored from backup.

## Final state

- **Repo**: `main` @ `b538df9` — byte-identical to the pre-session tree
  (`git diff 860ccbf` empty), pushed. All session work preserved in history
  (`cac90bc..c2d6b19`) and as the `v0.0.9` release + asset on GitHub.
- **Install**: `Browser\FloatCore3.exe` = v0.0.9 asset, verified booting with a full
  browser tree (6 processes) on runtime 154. The original binary remains at
  `Browser\FloatCore3.exe.pre-urlfix`.
- **Machine**: runtime repaired to `154.0.4258.37`; AMD services restored; hosts file
  restored; all session scratch removed.

## Recurrence playbook

1. Confirm the signature (above) with the minimal attach test.
2. Repair-reinstall the runtime (`MicrosoftEdgeWebView2Setup.exe /silent /install`).
3. Retest the minimal attach; if fixed, done.
4. If not: check Windows servicing/EdgeUpdate logs for overnight changes, then pin a
   Fixed-Version runtime and file the signature on WebView2Feedback.

## Recurrence 2026-09-27 (fresh install of the same disease, new data)

The 0x8007139F blank-window failure came back the morning after the v0.0.10
ship, across all builds (Debug + Release, fresh UDFs, pinned runtime folder)
while the runtime stayed at 154.0.4258.37. Facts for the next one:

- `chrome_debug.log` (enable `--enable-logging` via
  `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS`) shows the browser starting up
  fully healthy — components registered, display enumerated — then a clean
  shutdown sequence beginning 12 ms after
  `ERROR: direct_composition_support.cc AMD VideoProcessorGetOutputExtension
  failed: The parameter is incorrect (0x80070057)` inside the WebView2 GPU
  process. The host aborts the handshake and tells the browser to exit:
  composition-stack failure, not browser corruption.
- A standalone PowerShell probe reproduces the disease without WebView2:
  `CreateWindowEx(WS_EX_LAYERED)` succeeds but `SetLayeredWindowAttributes`
  fails from any process with "The parameter is incorrect". Layered windows
  and DirectComposition share the DWM composition pipeline — the whole
  pipeline is sick for the boot session.
- Falsified this episode: config-host block (config.edge.skype.com,
  msedge.api.cdp.microsoft.com → hosts, DNS flush — no change), bootstrapper
  repair (exit 0 but 154 is newest ⇒ no-op; it only fixes when it can lay a
  NEWER version alongside), `--disable-gpu --disable-gpu-compositing` via
  CreationProperties args (still 0x8007139F), DWM restart (kill dwm.exe,
  auto-restarts, layered API still fails), WebView2 process zombies (none),
  Defender (no relevant detections), user-data folder state (fresh UDFs fail
  identically).
- Note: the system hosts file has been **empty** since the 2026-09-25
  session's "restore" — diag entries added to it are lost if anyone restores
  from that (empty) backup.
- App-side hardening shipped in this window (independent of machine state):
  init retry storm fixed (the completed event re-fires per attempt and used
  to spawn overlapping retry loops — concurrent EnsureCoreWebView2Async
  calls then fail 0x8007139F forever), retries extended to 15×3 s, the
  Opacity-on-deactivation JIT crash removed (legacy `Form.Opacity` line
  still present in MakeTransp; throws Win32Exception on the
  nccalcsize-stripped frameless window), init failures log to
  `%TEMP%\fc-init.log`, hardware acceleration + direct composition off by
  default.
- Still-untested remedies (need elevation or a manual download):
  uninstall + reinstall the runtime (a real refresh — the no-op repair
  doesn't count), Fixed-Version runtime pin from the WebView2 download
  page, AMD driver reinstall. A reboot has previously restored the
  composition pipeline; whether it survives this episode's reboots was not
  measured.

## Recurrence 2026-11-01 (runtime-specific: Edge Beta 157)

Fresh build of `2e071dd` (+ TEMP-DIAG minimize removed) opened blank;
`fc-init.log` showed the classic signature at 19:38 and 19:44, box booted
19:29:52. The app resolved tier 2 (Edge Beta `157.0.4341.30`) - tier 1 never
matches (see bug below), evergreen is `156.0.4314.58`.

Matrix, each runtime forced via `WEBVIEW2_BROWSER_EXECUTABLE_FOLDER`, logging
via `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS=--enable-logging --v=1 --log-file=`,
fresh UDFs via `WEBVIEW2_USER_DATA_FOLDER`, 20 s per cell:

| Runtime | App UDF | Fresh UDF |
|---|---|---|
| Edge Beta 157.0.4341.30 | FAIL 0x8007139F | FAIL 0x8007139F |
| Evergreen 156.0.4314.58 | OK, navigated, 7-proc tree | OK, navigated, 7-proc tree |

- The fault follows the runtime, not the profile and not the boot.
- `AMD VideoProcessorGetOutputExtension failed (0x80070057)` is logged by
  **both** runtimes - 156 logs it and runs fine. It is noise, not the trigger;
  this corrects the 09-27 reading that pinned the shutdown on it.
- Beta 157 first-attempt log: healthy startup, then `Dispatcher::Shutdown()`
  ~240 ms in, with no error line of its own. Why 157 bails is not determined.
- Layered-window probe (`SetLayeredWindowAttributes`) passes this boot, so the
  09-27 "composition pipeline sick" state is not present.
- Gotcha: retries relaunch the browser and truncate a shared `--log-file`;
  snapshot the file while it grows to keep the first attempt's log.
- Bug: tier 1 tests `Directory.Exists(...\msedgewebview2.exe)` - a file -
  so the shipped `WebView2Runtime` folder can never be selected.
- Unexplained: one Beta test instance exited by itself within 7 s (no
  Application-log events); the other Beta instances stayed up retrying.
- Conclusion: the tier-2 "prefer Edge Beta" workaround from the 154 era has
  gone stale; on this box evergreen 156 is the working runtime.
- Fix (same evening): resolution is now shipped folder (check corrected to
  `File.Exists`) → loader default (null folder). The loader's own channel
  order covers the Beta fallback when no stable runtime is installed. The
  resolved runtime is logged as `RUNTIME <version> folder=...` in
  `fc-init.log`. Verified 19:50: no env overrides, `RUNTIME 156.0.4314.58
  folder=(loader default)`, google.com navigated, 6-process tree up.
  Revert: restore the Edge Beta lookup block in `Form1()` from `2e071dd`.
- Not a runtime version change: Beta 157 folder created 2026-10-30, evergreen
  156 (the working one) 2026-11-01 13:28. Timeline: last good navigations
  16:23-17:55 (probably `Browser\FloatCore3.exe` = the `2e071dd` build, so Beta
  157 - inferred, no runtime was logged then); Start-menu power-off 18:32
  (event 1074, "Other (Unplanned)"); cold boot 19:29:52; first failure 19:38.
  No Windows servicing in that window (only a Defender definitions update
  at 19:40, after the first failure). Like 09-27, the break crosses a boot
  with no version change. Next test: force Beta 157 after the next reboot to
  see whether it recovers.

## Recurrence 2026-11-04 (shipped 154 this time) and runtime failover

The tier-1 fix in v0.0.12 made `Browser\WebView2Runtime` (fixed 154.0.4258.37)
selectable, so the installed copy ran on it. It hosted fine at 00:28 and 09:49,
then failed from 10:14 with the same `0x8007139F` - **within one boot** (up since
2026-11-01 22:03), no reboot in between. Nothing installed between 09:49 and
10:14; the only update was a Defender definitions update at 10:15:43, after the
first failure (same ordering as 11-01 - coincidence so far, not a cause).

Matrix at 10:16, fresh UDFs, runtime forced by env var:

| Runtime | 2026-11-04 | 2026-11-01 |
|---|---|---|
| Shipped 154.0.4258.37 | FAIL (also with `--disable-direct-composition`) | - |
| Evergreen 156.0.4314.58 | OK | OK |
| Edge Beta 157 | OK (`.36`, updated 11-02, after a reboot) | FAIL (`.30`) |

Pattern across episodes: the runtime in use goes bad and the others keep
working; which one rotates. Root cause still unknown.

Resilience fix: init now walks a candidate list - process-wide active runtime,
persisted last-good (`FloatCore3.exe.WebView2\fc-last-good-runtime.txt`, empty =
loader default), shipped folder, loader default, newest Edge Beta - two attempts
each, round-robin, 3 s apart. The runtime that hosts is shared with popups and
standbys (environments on one UDF must agree on the browser folder) and saved
for the next launch and sibling instances. Verified live 10:20 with shipped 154
broken: 154 failed twice, failed over to evergreen 156 at +6.5 s, page loaded;
the next launch started on evergreen directly. `fc-init.log` lines:
`RUNTIME <ver> folder=... candidate=i/n`, `RUNTIME OK`, `RUNTIME SKIP`.
Not yet verified: a popup/standby on a failed-over process (it should inherit
the active runtime). Removed the dead `--disable-direct-composition` branch (it
keyed on a folder name the shipped folder never has, and the matrix shows the
flag doesn't help anyway).

## Root cause (2026-11-27): PCA's HIGHDPIAWARE layer on msedgewebview2.exe

Recurrence: v0.0.13's failover cycled all three candidates (evergreen
158.0.4370.45, shipped 154, Beta 159.0.4402.13), all `0x8007139F`. Evergreen
158.45 had hosted at 16:39-16:49; first failure 18:14; same boot (since 11-23).

Isolated matrix (one process per runtime, fresh UDF): only EdgeWebView
`158.0.4370.33` hosted. The one difference: every failing runtime's
`msedgewebview2.exe` path had a `HIGHDPIAWARE` value under
`HKCU\Software\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\Layers`;
158.33's had none. The key was last written 17:43:28, between the last good
and first bad launch. Writer: the Program Compatibility Assistant (PcaSvc) -
`Application-Experience/Program-Compatibility-Assistant` event 17 at 17:43:29,
`Exe: C:\Users\Oriumpor\Browser\FloatCore3.exe`, `ResolverName: HIGHDPIAWARE`.
PCA has raised that event against FloatCore3.exe 13 times since 11-07; each
stamps the browser exe that was running under it. FloatCore3 declares no DPI
awareness (the manifest's `dpiAware` block is commented out).

Causal test, both directions, fresh UDFs:

| Test | Result |
|---|---|
| 158.33, no layer | OK |
| 158.33, `HIGHDPIAWARE` added | FAIL 0x8007139F |
| 158.33, layer removed again | OK |
| 158.45, its layer removed | OK |

This explains every episode: the runtime *in use* goes bad (PCA saw it running
under us), it persists across reboots (registry), fresh UDFs don't help,
other runtimes and Edge itself are unaffected, and "repairs" only worked by
laying down a new, unshimmed version folder.

Fix (app-side, no elevation): before each init attempt the app strips
`HIGHDPIAWARE` from `Layers` values whose path ends in `\msedgewebview2.exe`,
logging `COMPAT cleared HIGHDPIAWARE on <path>`; other layers and other exes
are untouched. Verified 19:16: with 158.45's layer restored, the new build
cleared all 10 stale WebView2 layers (AMD chipset and RocketLeague entries
left alone) and hosted first try - on the shipped 154, broken since 11-04.
Installed copy deployed and hosting on 158.45 first try at 19:17. Failover
stays as a second line of defence. Backup of the key before testing:
scratchpad `Layers-backup-20261127.reg`.

Not done / options:
- Declaring DPI awareness in `app.manifest` may stop PCA targeting the app;
  untested, and it changes how the frameless skin scales.
- Machine-wide: `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppCompat`
  `DisablePCA=1` turns PCA off (system change; revert by deleting the value).
