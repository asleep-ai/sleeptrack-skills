# Required API audit

Start from the versioned contract in [React Native](react-native.md), [Android](android.md) and [iOS](ios.md). The rows below are checks to perform. Their applicability depends on version, platform, ownership and feature use. For ODA substitute the matching setup, capture and analysis contract. Do not require a cloud join or cloud report there.

## Report format

Identify revision, variant, wrapper, native versions, patches and evidence level. Output this table before general findings, with separate verdicts for each app and OS.

| Target | ID and actual function or callback | Obligation and trigger | Verdict | Caller → implementation, order and error handling | Contract source |
| --- | --- | --- | --- | --- | --- |

- Classify each operation as required, conditional (state the condition) or recommended. Cite a versioned public source for requirements. Distinguish a sample idiom from a required API. Add rows for mandatory steps specific to the resolved API. Split independent calls and callbacks if their evidence or verdict differs.
- PASS requires a reachable implementation in the right order, including completion and failure handling where required. Trace every relevant entry point. A wrapper, delegate, equivalent permission API or backend can own a step where the contract permits. Show the mapping with file and line references. Names, imports, test mocks and successful builds alone do not count.
- FAIL requires evidence of an applicable violation. For a missing call, record the search scope, aliases, wrappers, patches and alternate owners checked. UNKNOWN means insufficient evidence, including an unresolved version conflict. N/A requires a reason. Never silently omit an unchecked row. Count required and triggered conditional failures separately from recommendations.
- Distinguish source verdicts from runtime proof. A source PASS does not establish deployed behavior. Attach focused regression checks to failures. Keep other product defects separate.

## Service-based recording

For RN use the [2.1.0 integration guide](https://github.com/asleep-ai/asleep-sdk-react-native/blob/9e43702518e8e1e6f87cfc8ff589bdac476502c0/docs/INTEGRATION.md) as the baseline for that version. For native apps apply the equivalent operations in their platform guide without requiring RN symbols. For RN trace native obligations inside the bridge too.

| ID | What to trace |
| --- | --- |
| A01 | Listener setup before restore, lifetime and removal. Check `useAsleep()` or `Asleep.initialize()` and cleanup, or retained native listeners and delegates. |
| A02 | Cold launch awaits `checkAndRestoreTracking()` before configuration, including RN iOS. Inspect alternate startup paths and rejected restore. |
| A03 | Idle path awaits `initAsleepConfig()` for the current owner before tracking. Verify persistence and reuse of the returned user ID for that account. Check failure, sign-out and stale completions. Verify setup when required by the chosen registration flow. |
| A04 | Surviving Android service checks `isSleepTrackingAlive`, `connectSleepTracking` and current state. Check post-restore configuration separately (below). |
| A05 | `hasRequiredPermissions()`, user-initiated `requestRequiredPermissions()` when needed, denial and retry. Check native declarations, microphone service or background audio, and Android notification handling separately. |
| A06 | `checkBatteryOptimization()` before start, `requestBatteryOptimizationExemption()` when needed and Android recheck on return. RN 2.1.0 requires the call on both OSes even though iOS returns exempt. See the [start guard](https://github.com/asleep-ai/asleep-sdk-react-native/blob/9e43702518e8e1e6f87cfc8ff589bdac476502c0/src/AsleepStore.ts#L574-L587). Do not impose the RN guard on native apps. |
| A07 | `startTracking()` and its native start, start confirmation, rejection and repeated requests. Identify one owner. Check native prerequisites such as available storage. |
| A08 | Upload callback and state consumption, structured errors, silence and recovery. Distinguish transient, terminal and `recordingDead` handling, including closing a still-open session. |
| A09 | iOS interruption and recovery via `didInterrupt`, `didResume`, and RN `resumeTracking()` when recovery is required. Check user notification to reopen on `cannotActivateInBackground`, audio ownership and stop during interruption. RN 2.1.0 requires `resumeTracking()` for `recoveryRequired`. In native iOS apps the SDK resumes on foregrounding, so do not fail a missing direct resume call. |
| A10 | If live analysis is used, trace `requestAnalysis()` and `onAnalysisResult` or equivalent through the consumer. Distinguish acknowledgement from analysis. |
| A11 | `stopTracking()`, native end and close callback. Check start/stop overlap, failed stop, session ID retention and cleanup after confirmed termination. |
| A12 | If reports are used, verify completion callback or later lookup, `getReport(sessionId)` or equivalent backend path, pending states, retries and null fields. |

### A04 recovery distinction

The stock RN 2.1.0 guide requires awaiting `initAsleepConfig()` after restore even when `hasActiveSession` is true. Mark omission against that contract as FAIL. For a patched bridge show the deviation and assess its replacement separately. Verify user-bound configuration and continued uploads under the original session. A cold join may close that session. Do not prescribe a new join without verifying its effect. Mark continuity UNKNOWN when unproven.

For interrupted Android sessions trace `hasUnfinishedSession` and `restoreAsleepConfig` where supported. A saved session is not proof of a live recorder.

## Native function map

Use the matching row for A07, A08 and A11. Inspect the selected listener protocol in the resolved SDK, including default implementations. Do not require both Android alternatives, direct native calls already owned by the wrapper, or optional callbacks for unused features.

| Owner | Start and confirmation | Upload and failure | End and close |
| --- | --- | --- | --- |
| [Android SDK service](https://docs-en.asleep.ai/docs/android-begin-end-sleep-tracking) | `beginSleepTracking` → `onStart` | `onPerform`, `onFail` | `endSleepTracking` → `onFinish` |
| [Android app service](https://docs-en.asleep.ai/docs/android-sleep-tracking-manager) | `createSleepTrackingManager`, `startSleepTracking` → `onCreate` | `onUpload`, `onFail` | `stopSleepTracking` → `onClose` |
| [iOS manager](https://docs-en.asleep.ai/docs/ios-sleep-tracking-manager) | `createSleepTrackingManager`, `startTracking` → `didCreate` | `didUpload`, `didFail` | `stopTracking` → `didClose` |

For A05 trace iOS `micPermissionWasDenied` where exposed. For A12 check `onComplete` or `didComplete` only when the integration relies on these events. A close callback alone does not prove report readiness.

- A03 conditional product registration uses `setup` with Android `onComplete` / `onFail` or iOS `setupDidComplete` / `setupDidFail`. In RN iOS wait for `onSetupDidComplete` / `onSetupDidFail`, not just promise resolution. Match credentials across setup and init.
- A03 native `initAsleepConfig` completes through Android `onSuccess` / `onFail` or iOS `userDidJoin` / `didFailUserJoin`.
- A10 check Android service `getCurrentSleepData`, Android manager `requestAnalysis(listener)` or iOS `requestAnalysis` and `analysing` as applicable.
- A12 for native report retrieval trace `createReports` and Android `getReport` or iOS `report(sessionId:)`. Distinguish close failure from completion timeout 28000 after a successful close.
