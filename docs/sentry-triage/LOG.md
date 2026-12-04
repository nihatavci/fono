# Sentry triage log (coupleai / fono)

Statuses: new | pr-open | fixed | monitoring | escalate

## 2026-11-25

Open sentry/ PRs checked: could not list via `gh pr list` (GraphQL blocked in this environment); no sentry/ branches exist on origin.

### FONO-6 — `Error: audio_start_narrowband`
- First seen 2026-10-15, last seen 2026-11-24 19:15 UTC; 18 events, 1 user (regressed). Release com.nihtavci.fono@1.1.0+122, iPhone17,2, iOS 27.2.1.
- Source: deliberate diagnostic report, `reportAudioDiag` (lib/audioDiag.ts:43) called from `startEngine` (hooks/useTalkSession.ts:4958). Event context: hands-free, BluetoothHFP output, 16 kHz session rate, voice processing enabled, vpioSetupCount 0.
- Root cause: **cause unconfirmed**. `lib/audioDiag.ts`, `hooks/useTalkSession.ts` and the talk-loop code do not exist in origin/main of this repo (hooks/ has no useTalkSession), so the frames cannot be read or traced. Not fixed, no guess-fix.
- Status: new (attempts: 0). Seen in 1 daily run so far.
- Next run: if the talk code lands in main, trace `audioDiagProblem` narrowband detection for Bluetooth HFP (16 kHz) sessions. Likely expected behavior for HFP, may only need downgrading to a breadcrumb/warning.

## 2026-11-26

Open sentry/ PRs: `gh pr list` blocked (GraphQL); checked via origin branches only. Prior log branches (sentry/log-*) are unmerged, so main has no LOG.md; this entry carries the 11-25 entry forward.

### FONO-G — `Error: Failed to set install_timestamp!`
- First seen 2026-11-25 20:48 UTC, last 21:48; 3 events, 0 users identified (no Sentry user set). Release com.nihtavci.fono@1.1.0+123, iPhone17,2, iOS 27.2.1, handled=yes.
- Root cause: `Prefs.setInt` (store/mmkv.ts:84 in release) calls native `prefsStorage.set` with no guard; native MMKV write throws, and the throw escapes the mount effect in app/(app)/_layout.tsx:208-210 (`Prefs.setInt('install_timestamp', now)`). Why the native write fails (likely low device storage; event shows ~190 MB free memory) is not provable from the event.
- Fix (client, needs new build): shared `_safeSet` in store/mmkv.ts used by `Prefs.set/setBool/setInt`; on native failure it falls back to the in-memory map. Test: `__tests__/prefs-write-failure.test.ts`.
- Evidence: `npx jest __tests__/prefs-write-failure.test.ts` fails before the fix, passes after; full `npx jest` 11 suites / 59 tests pass. `npm run typecheck` reports 8 pre-existing errors in other files (className typings, lib/appsflyer.ts), none in changed files.
- Status: pr-open (attempts: 1). Next run: check FONO-G count drops after build 124+ ships.

### FONO-6 — carried over, not re-listed in 24h window today. Status unchanged: new, cause unconfirmed (talk-loop code absent from main).

## 2026-11-27

Open sentry/ PRs: #22 (FONO-G, pr-open, draft). Others are log-only PRs.

- Sentry coupleai/fono: 0 unresolved issues in the last 24h. Clean run, no fixes.
- FONO-G: pr-open, did not recur in window (fix not yet shipped; verify count drops after build 124+ ships).
- FONO-6: not in 24h window; status unchanged (new, cause unconfirmed, talk-loop code absent from main).
- gitleaks not installed; diff is a markdown log only.

## 2026-11-28

- Sentry coupleai/fono: 0 unresolved issues in the last 24h. Clean run, no fixes.
- FONO-G: pr-open (#22), did not recur; verify count drops after build 124+ ships.
- FONO-6: not in window; status unchanged (new, cause unconfirmed, talk-loop code absent from main).

## 2026-11-29

Open sentry/ PRs: #22 (FONO-G, draft) plus log-only PRs #1-#24. No second PR opened for any issue.

### FONO-6 — `Error: audio_start_narrowband` (ESCALATE)
- Recurred 2026-11-28 12:40 UTC (19 events total, 1 user, Berlin). Release com.nihtavci.fono@1.1.0+124, iPhone17,2, iOS 27.2.1, handled=yes. Related: FONO-D (same stack).
- Frames: `startEngine` hooks/useTalkSession.ts:4986 -> `reportAudioDiag` lib/audioDiag.ts:43 (deliberate `captureError`). Context: hands-free, BluetoothHFP output, 16 kHz session rate, VoiceChat mode, VPIO enabled, vpioSetupCount 1.
- Root cause: **cause unconfirmed**. `lib/audioDiag.ts` and `hooks/useTalkSession.ts` are not in origin/main (grep confirmed), so the frames cannot be read. Likely expected behavior for Bluetooth HFP (16 kHz); may only need downgrading to a warning/breadcrumb. No guess-fix.
- Seen in 4+ daily runs (11-05 as FONO-D, 11-22, 11-24, 11-25, 11-29), still on build 124 -> status: escalate (attempts: 0).
- Needs owner: add the talk-loop source to this repo (or point the routine at the repo that has it).

### FONO-G — pr-open (#22), did not recur; verify count drops after build 125+ ships (FONO-6 shows build 124 is still current).

## 2026-11-30

- Sentry coupleai/fono: 0 unresolved issues in the last 24h. Clean run, no fixes.
- FONO-G: pr-open (#22), did not recur; verify count drops after build 125+ ships.
- FONO-6: not in window; status escalate (talk-loop source absent from main), unchanged.

## 2026-12-01

Open sentry/ PRs: #22 (FONO-G, draft) plus log-only PRs. `gh pr list` blocked (GraphQL); checked via REST.

### FONO-3 — `C++ Exception: N8facebook3jsi7JSErrorE: (null)` (regressed, new)
- First seen 2026-10-12, last 2026-12-01 07:13 UTC; 7 events total, 2 users (1 in the window, Berlin). Release com.nihtavci.fono@1.1.0+133, iPhone17,2, iOS 27.2.1, fatal, unhandled (cpp_exception).
- Evidence: the event has no crashed thread and no frames in app code. Breadcrumbs show the crash ~1 s after cold start (index -> (app) navigation, app-config, PostHog, OneSignal, Supabase refresh_token all 200). The JS thread (com.facebook.react.runtime.JavaScript) is the only plausible origin; a JSError escaping to native is not attributable to any file in this repo from this event.
- Root cause: **cause unconfirmed**. No JS stack/source map frame to trace. No guess-fix.
- Status: new/regressed (attempts: 0). Seen in 1 daily run. Next run: if it recurs, pull the JS-thread frames (thread 9) and check source map upload for build 133.

### FONO-G / FONO-6 — not in 24h window; status unchanged (pr-open #22 / escalate, talk-loop source absent from main).

## 2026-12-02

- Sentry coupleai/fono: 0 unresolved issues in the last 24h. Clean run, no fixes.
- FONO-3: not in window; status new/regressed (cause unconfirmed); if it recurs, pull JS-thread frames and check source map upload for build 133.
- FONO-G: pr-open (#22), did not recur; verify count drops after build 125+ ships.
- FONO-6: not in window; status escalate (talk-loop source absent from main), unchanged.

## 2026-12-03

- Sentry coupleai/fono: 0 unresolved issues in the last 24h. Clean run, no fixes.
- Open sentry/ PRs (REST): #22 (FONO-G, draft) plus log-only PRs. No second PR opened.
- FONO-3: not in window; status new/regressed (cause unconfirmed).
- FONO-G: pr-open (#22), did not recur; verify count drops after build 125+ ships.
- FONO-6: not in window; status escalate (talk-loop source absent from main), unchanged.

## 2026-12-04

- Sentry coupleai/fono: 0 unresolved issues in the last 24h. Clean run, no fixes.
- Open sentry/ PRs (REST): #22 (FONO-G, draft) plus log-only PRs. No second PR opened.
- FONO-3: not in window; status new/regressed (cause unconfirmed).
- FONO-G: pr-open (#22), did not recur; verify count drops after build 125+ ships.
- FONO-6: not in window; status escalate (talk-loop source absent from main), unchanged.
- Note: log-only PRs #20-#29 are stacked and unmerged; LOG.md is not yet on main. Merge the latest to land the full log.
