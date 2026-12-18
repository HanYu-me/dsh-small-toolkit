# Changelog

## 0.6.1 — 2026-12-18

- Supported DSH versions are declared in `engines.dsh` (`>=0.1.1-rc.2 <0.4.0-0`), the field DSH checks. The range used to sit under `dsh.engines`, which DSH does not read, so it had no effect. Checked against DSH 0.3.0-rc.4: the plugin loads and its DSH APIs are unchanged.

## 0.6.0 — 2026-11-23

- Keep awake: a new switch 「允许息屏和锁屏」 (`keepAwake.allowDisplaySleep`, off by default). On, caffeinate runs with `-i` only: the display sleeps and the screen locks as System Settings say, while the system stays awake and tasks keep running behind the lock. Off, it keeps `-di` as before (the display stays on, so the screensaver and the automatic lock never start). The switch is live: caffeinate restarts with the other flags within a few seconds; it is greyed out while 保持亮屏 is off.

## 0.5.1 — 2026-11-06

- The browser half now leaves a breadcrumb (`~/Library/Application Support/dsh-small-toolkit/client-boot.log`: `apply`, `registered`, `page-shown`) so a missing settings page can be told apart from a page that never loaded.

## 0.5.0 — 2026-11-06

- Choose which conversations notify, by hand: workspaces are the big unit, conversations the small one. Switch a whole workspace on or off, then pick exceptions inside it; "all on / all off"; a search box for long workspaces; archived conversations are marked. Nothing set means notify, so existing setups behave as before.
- The choices are kept in `~/Library/Application Support/dsh-small-toolkit/notify-rules.json` and read on every task end (no restart). The host half serves them to the settings page at `/small-toolkit/notify-rules` (same-origin writes only).
- A conversation's workspace is looked up in the host's workspace registry; without it only per-conversation choices apply.

## 0.4.0 — 2026-11-06

- A settings page on dsh's Plugins page (row `dsh-small-toolkit#small-toolkit`): a switch per feature plus sound, "also notify when I stop a task", click-to-open and a minimum duration. Changes apply immediately and are saved in the profile config.
- The plugin now ships a browser half (`client/client.js`, built from `src/client/`) and exports a `Config` schema whose switches are `volatile`, so the loader updates the running plugin in place.
- All features always load; their `enabled` switch is read live (`enabled: false` no longer skips loading, it just silences the feature).
- Removed the 0.3.0 `settings.json` switch file; the settings page replaces it.
- New option `notifyOnAborted` (same as adding `aborted` to `notifyOn`).

## 0.3.1 — 2026-11-06

- The notification helper is now compiled through `xcrun swiftc`. Before, the plugin ran the Xcode toolchain's own `swiftc` directly, which cannot find the SDK that way ("unable to load standard library"), so on machines with full Xcode the helper never built and notifications fell back to the AppleScript banner without the whale icon.

## 0.3.0 — 2026-11-03

- Features can be switched on and off by hand: edit `~/Library/Application Support/dsh-small-toolkit/settings.json` (`{ "keepAwake": true, "taskNotify": false }`). No restart needed: `taskNotify` checks the switch on every task end, `keepAwake` re-reads it every 3 seconds and releases or retakes the sleep assertion.
- The file is created with every feature on the first time the plugin loads. A missing or broken file leaves everything on. `enabled: false` in `cordis.patch.yml` still removes a feature completely.

## 0.2.2 — 2026-11-02

- The task-finished notification now carries the DeepSeek Harness whale icon: the helper app bundles the icon and macOS is handed an explicit `CFBundleIconFile`.
- The helper app moved to `~/Applications/DSHNotifier.app` with a fresh bundle identifier, because macOS refused to deliver notifications from a bundle under `~/Library` and cached the old, icon-less identity.
- The helper is rebuilt on demand when it is missing, instead of silently falling back for every notification.
- Two notifications on one task end fixed: the running plugin kept pointing at the previous helper path and fell back to AppleScript.

## 0.2.1 — 2026-11-02

- Clicking a task-finished notification brings DeepSeek Harness forward instead of opening Script Editor, via a helper app built from `lib/features/notifier.swift`.
- Builds the helper with the Swift toolchain; falls back to the AppleScript notification when no toolchain is installed.

## 0.2.0 — 2026-11-02

- Renamed from `dsh-keep-awake` to `dsh-small-toolkit`: one file per feature under `lib/features/`, each switchable, one failing feature never stops the others.
- New feature `taskNotify`: a macOS notification when a conversation finishes its task (outcome and duration, top-level conversations only).

## 0.1.0 — 2026-10-27

- `keepAwake`: keep the Mac display and system awake while DSH runs (`caffeinate -di -w <host pid>`).
