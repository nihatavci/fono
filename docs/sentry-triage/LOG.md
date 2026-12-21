# Sentry triage log (coupleai / fono)

Written by the daily Sentry triage routine. One dated entry per run, oldest first.
Statuses: new | pr-open | fixed | monitoring | escalate. Per issue: first seen, run dates seen, root cause, fix commit, PR, status, attempts.

Entries up to 2026-12-07 were combined on 2026-12-07 from the unmerged log PRs #1 to #33 (the newest copy of each day was kept). There is no entry for 2026-11-06 (no run log was found). The 2026-11-26 entry came from the FONO-G fix PR #22.

## 2026-11-04
| Issue | First seen | Events/Users | Status | Notes |
|---|---|---|---|---|
| FONO-C | 2026-11-03 | 1 / 1 | new (cause unconfirmed) | App hang >2s, main thread in Skia `SkSVGClipPath::resolveClip` -> `SkOpSegment::rayCheck`, via RNSkia `ImageSVGCmd::draw` called from a worklet recorder. No first-party `ImageSVG`/`useSVG` usage found in repo (grep), so the SVG source is likely a dependency or an asset. Build 1.1.0+104, iOS 27.0.1 (beta OS), free_memory ~90MB. Single event; no fix attempted. |
| FONO-9 | 2026-10-18 | 4 / 1 | new (cause unconfirmed) | WatchdogTermination (likely OOM) while foreground, build 106, iOS 26.6.1. No stack trace/breadcrumb evidence of cause. Seen 10-18 and 11-03. No fix attempted. |

Next run: check whether FONO-C recurs on other users/OS versions; if FONO-9 recurs on a 3rd run, escalate. Consider adding memory-usage breadcrumbs.
No fixes or PRs this run.

## 2026-11-05

Window: unresolved, last 24h. 1 issue found.

### FONO-D — `Error: audio_start_narrowband` (culprit `reportAudioDiag`)
- First seen 2026-11-04 21:40Z; 1 event, 1 user; release com.nihtavci.fono@1.1.0+106 (adhoc), iPhone17,2, iOS 26.6.1. Runs seen: 2026-11-05.
- Event is `handled: yes`: a deliberate diagnostic report, not a crash. Context: output route BluetoothHFP, sessionSampleRate 16000, VoiceChat mode, voice processing on, battery 5%.
- Likely expected behavior (Bluetooth HFP is 16 kHz narrowband), but unconfirmed: no `reportAudioDiag` / `audio_start_narrowband` string exists in this repo at origin/main (single "Initial commit"), so the frames cannot be read.
- Status: **cause unconfirmed**, no fix attempted. Attempts: 0. No PR.
- Next run: check if it recurs or if more users hit it; confirm where reportAudioDiag lives (native module or unsynced source).

## 2026-11-07
- Sentry coupleai/fono: 0 unresolved issues in the last 24h. Clean run.
- No fixes, no open sentry/ PRs to track.

## 2026-11-08
- Query: unresolved, lastSeen -24h, project fono -> 0 issues.
- Open PRs checked: #1, #2, #3 (log-only). No sentry/<issue> fix PRs open.
- Status: clean run. Nothing to verify next run.

## 2026-11-09
- Query: unresolved, lastSeen -24h, project fono -> 1 issue.
- FONO-A (App Hanging >2000ms, culprit GrMtlPipelineStateBuilder::finalize): first seen 2026-10-20, 3 events / 3 users total, 1 in window (release 1.1.0+97, iPhone16,1, iOS 27.2).
  Main thread blocked in Skia (RNSkia) Metal fragment-shader compile (FillRRectOp -> newRenderPipelineState -> MTLCompilerScheduler). No first-party frames. Status: ignored: third-party Skia/Metal shader-compile hang, low volume, cause in app code unconfirmed. Seen in runs: 2026-11-09.
- No fix PR. Next run: escalate if FONO-A event count grows or it appears in 3+ daily runs.

## 2026-11-10
- Query: unresolved, last 24h, project fono -> 0 issues. Clean run.
- FONO-A did not recur in window. No fix PR.

## 2026-11-11
- Query: unresolved, last 24h, project fono -> 0 issues. Clean run.
- FONO-A did not recur. No fix PR.

## 2026-11-12
- Query: unresolved, last 24h, project fono -> 0 issues. Clean run.
- FONO-A did not recur. No fix PR.

## 2026-11-13
- Query: unresolved, last 24h, project fono -> 1 issue.
- FONO-A recurred: 1 new event at 2026-11-12T20:50Z (same culprit GrMtlPipelineStateBuilder::finalize, App Hanging >2000ms). Total occurrences still low (1 user in window).
  Status: ignored: third-party Skia/Metal shader-compile hang, no first-party frames, cause in app code unconfirmed. Seen in runs: 2026-11-09, 2026-11-13 (2 of 3 for escalation).
- No fix PR. Next run: escalate if FONO-A appears again (3rd daily run) or event count grows.

## 2026-11-14
- Query: unresolved, last 24h, project fono -> 0 issues. Clean run.
- FONO-A did not recur. No fix PR. Seen in runs stays 2026-11-09, 2026-11-13 (2 of 3).

## 2026-11-15
- Query: unresolved, last 24h, project fono -> 0 issues. Clean run.
- FONO-A did not recur. No fix PR. Seen in runs stays 2026-11-09, 2026-11-13 (2 of 3).

## 2026-11-16
- Query: coupleai/fono, is:unresolved lastSeen:-24h → 0 issues.
- Issues seen: none. Changes: none. Status: clean run.
- Note: `gh pr list` is blocked in this environment (GraphQL 403); no sentry/* remote branches exist, so no open sentry PRs.

## 2026-11-17
- Issues seen (unresolved, last 24h, project fono): none.
- Changes: none. Tests: n/a.
- Status: clean run.
- Next run: nothing pending. Prior daily log-only PRs (#1-#12) are still open and unmerged.

## 2026-11-18
- Sentry `is:unresolved` in last 24h for coupleai/fono: 0 issues. Clean run.
- No fixes, no PRs for issues. Nothing for next run to verify.
- Note: `gh pr list` fails (GraphQL blocked); used `gh api repos/nihatavci/fono/pulls` instead.
- Note: open log-only PRs #4-#13 (sentry/log-*) are unmerged, so LOG.md is not on main.

## 2026-11-19
- Sentry query: unresolved issues in coupleai/fono, last 24h -> 0 issues.
- No fixes attempted; no PRs opened for issues. Status: clean run.
- Next run: nothing to verify.

## 2026-11-20
- Sentry query: unresolved issues in coupleai/fono, last 24h -> 0 issues.
- No fixes attempted. Status: clean run.
- Note: earlier daily log PRs (#1-#15) remain open and unmerged.
- Next run: nothing to verify.

## 2026-11-21
- Sentry coupleai/fono: 0 unresolved issues in last 24h (also 0 in last 7d).
- Issues seen: none. Fixes: none. PRs: none.
- Note: `gh pr list` (GraphQL) is blocked in this environment; open sentry/ PRs were not checked via CLI. No prior log existed.
- Next run: nothing to verify.

## 2026-11-22
- Sentry coupleai/fono, last 24h: 2 unresolved issues.
- **FONO-E** (new, 3 events, 1 user, build 118, iPhone17,2, iOS 27.2.1): `TypeError: undefined is not a function` at `components/zumi/ZumiRive.tsx:99` (`setNum`), called from the effect cleanup at `:189` (`setNum('emphasis', 0)`) during unmount on the talk screen. Hypothesis from the Sentry frames only: `instance.numberProperty(name)` returns an object whose `.set` is undefined, or the Rive instance is already disposed at unmount. Status: **cause unconfirmed, no fix**. `components/zumi/` does not exist in this repo (origin/main is a single "Initial commit"; no branch has it). Client fix when found. Attempts: 0.
- **FONO-6** (regressed, 16 events lifetime, 2 users, first seen 2026-10-15, last 2026-11-21, build 117): handled diagnostic `audio_start_narrowband` from `lib/audioDiag.ts:43`, called at `hooks/useTalkSession.ts:4537`. Context: BluetoothHFP output, 16 kHz narrowband, hands-free. This is a deliberate diagnostic report, likely device/route state and not a code bug. Neither file exists in this repo. Status: **cause unconfirmed, no fix**. Attempts: 0.
- Other issues: none. Fixes: none. PRs: none opened for fixes.
- Environment notes: `gh pr list` (GraphQL) is blocked, so the REST API was used. Open sentry/ PRs are log-only PRs #1-#17. The log lives only on the unmerged log branches, so this branch is based on sentry/log-2026-11-21. `gitleaks` is not installed.
- Next run: confirm the app source (components/zumi, hooks/useTalkSession.ts, lib/audioDiag.ts) is synced into this repo. Check whether FONO-E recurs (day 2 of seen) and whether FONO-6 recurs on builds after 117.

## 2026-11-23
- Sentry coupleai/fono, last 24h: 0 unresolved issues.
- FONO-E and FONO-6 (from 2026-11-22) did not recur in the window; both remain "cause unconfirmed" (source files absent from this repo). Fixes: none.
- Environment notes: `gh pr list` GraphQL blocked (403); REST used for PRs.
- Next run: confirm app source is synced into this repo; watch FONO-E / FONO-6 recurrence.

## 2026-11-24
- Sentry coupleai/fono, last 24h: 2 unresolved issues, 1 event each.
- **FONO-E** (new, last seen 2026-11-23 08:14Z): `TypeError: undefined is not a function` in `setNum` (components/zumi/ZumiRive). Recurred after the 11-22 log. Status: **escalate, cause unconfirmed**. Source file absent from this repo. Attempts: 0.
- **FONO-6** (regressed, last seen 2026-11-23 18:11Z): handled diagnostic `audio_start_narrowband` from `lib/audioDiag.ts`. Seen in 3 daily runs (11-22, 11-23 events, 11-24). Status: **escalate, cause unconfirmed**. Source absent from this repo. Attempts: 0.
- Fixes: none. PRs: log-only.
- Env notes: `gh pr list` GraphQL blocked; gitleaks not installed.
- Next run: confirm app source (components/zumi, hooks/useTalkSession.ts, lib/audioDiag.ts) is synced into the repo, then investigate both.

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

## 2026-12-05
- Run aborted: Sentry MCP refused the stored sign-in (re-auth needed). No issues triaged, no fixes attempted.
- Next run: verify Sentry connector is re-authorized.

## 2026-12-06
- Run blocked: Sentry MCP refused authentication (sign-in needed). No issues could be listed.
- Open sentry/ PRs checked via `gh api` (GraphQL `gh pr list` is blocked in this environment).
- No fixes attempted. Next run: verify Sentry connector is re-authorized.

## 2026-12-07
- Run aborted: Sentry MCP server refused the stored sign-in (needs re-authorization). No issues were read.
- No fixes, no PRs. Next run must verify Sentry access first.
- Update 2026-12-07 08:57 UTC: the Sentry connector was reconnected and answers again. Unresolved in coupleai/fono over 7 days: only FONO-3 (last seen 2026-12-01, build 133). Release 1.1.0+139 shows no events.

## 2026-12-16
- Sentry coupleai/fono: 0 unresolved issues in the last 24h. Clean run, no fixes.
- FONO-G: PR #22 is merged into main; verify event count stays at zero once build 125+ is live.
- FONO-3: not in window; status new/regressed (cause unconfirmed).
- FONO-6: not in window; status escalate (talk-loop source absent from main), unchanged.

## 2026-12-17

- Sentry coupleai/fono: 0 unresolved issues active in the last 24h. Clean run, no fixes.
- FONO-3: not in window (last seen 2026-12-01, build 133); status new/regressed (cause unconfirmed), unchanged.
- FONO-G: PR #22 merged; FONO-6: escalate (talk-loop source absent from main), unchanged.
- Open sentry/ PRs (REST): #22 plus stacked log-only PRs #35-#43. No second PR opened. Merge the latest log PR to land the full log.

## 2026-12-18

- Sentry coupleai/fono: 0 unresolved issues in the last 24h. Clean run, no fixes.
- FONO-3: not in window; status new/regressed (cause unconfirmed). FONO-G: pr-open (#22 merged per main history; verify count after build 125+). FONO-6: escalate (talk-loop source absent), unchanged.

## 2026-12-19
- Sentry coupleai/fono: 0 unresolved issues in the last 24h. Clean run, no fixes.
- FONO-3: not in window; status new/regressed (cause unconfirmed), unchanged.
- FONO-G: pr-open (#22), did not recur. FONO-6: escalate (talk-loop source absent from main), unchanged.

## 2026-12-20

### FONO-B — `App Hanging: App hanging for at least 2000 ms` — ignored: single old-build cold-start hang
- First seen 2026-10-23, last 2026-12-19 11:55 UTC; 3 events total, 1 user (Berlin). Release com.nihtavci.fono@1.1.0+104 (build_type test), iPhone16,1, iOS 18.7.8, free memory ~185 MB.
- Evidence: the main-thread stack has only dyld/main/UIApplicationMain frames (no app code). Breadcrumbs show a cold start (app-config, PostHog, AppsFlyer, OneSignal, Supabase all 200) and the hang during the streak-moment screen load. Build 104 is far behind current (133+). Not attributable to repo code. **cause unconfirmed**, no guess-fix.
- Status: ignored (low impact, stale build). Re-evaluate if it appears on a current build.

- FONO-3: not in window; status new/regressed (cause unconfirmed), unchanged.
- FONO-G: PR #22 merged; did not recur. FONO-6: escalate (talk-loop source absent from main), unchanged.
- Open sentry/ PRs (REST): stacked log-only PRs #35-#46. No fix PR opened. Merge the latest log PR to land the full log.

## 2026-12-21
- Sentry coupleai/fono: 0 unresolved issues in the last 24h. Clean run, no fixes.
- FONO-3: not in window; status new/regressed (cause unconfirmed), unchanged.
- FONO-G: PR #22 merged; did not recur. FONO-6: escalate (talk-loop source absent from main), unchanged.
- Open sentry/ PRs (REST): stacked log-only PRs #35-#47. No fix PR opened.
