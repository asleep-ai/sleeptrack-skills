# Required API audit

Start from the applicable [Android](android.md) or [iOS](ios.md) native contract. For wrappers also inspect the [React Native boundary](react-native.md). The rows below are checks to perform. Their applicability depends on version, platform, ownership and feature use. For ODA substitute the matching setup, capture and analysis contract. Do not require a cloud join or cloud report there.

## Report format

Identify revision, variant, wrapper, native versions, patches and evidence level. Output this table before general findings, with separate verdicts for each app and OS.

| Target and OS | Layer and owner | ID and actual function or callback | Obligation and trigger | Verdict | Caller → implementation, order and error handling | Contract source |
| --- | --- | --- | --- | --- | --- | --- |

- Classify each operation as required, conditional (state the condition) or recommended. Cite a versioned public source for requirements. Distinguish a sample idiom from a required API. Add rows for mandatory steps specific to the resolved API. Split independent calls and callbacks if their evidence or verdict differs.
- PASS requires a reachable implementation in the right order, including completion and failure handling where required. Trace every relevant entry point. A wrapper, delegate, equivalent permission API or backend can own a step where the contract permits. Show the mapping with file and line references. Names, imports, test mocks and successful builds alone do not count.
- FAIL requires evidence of an applicable violation. For a missing call, record the search scope, aliases, wrappers, patches and alternate owners checked. UNKNOWN means insufficient evidence, including an unresolved version conflict. N/A requires a reason. Never silently omit an unchecked row. Count required and triggered conditional failures separately from recommendations.
- Distinguish source verdicts from runtime proof. A source PASS does not establish deployed behavior. Attach focused regression checks to failures. Keep other product defects separate.

- In a wrapper-only audit mark host-owned obligations N/A (host) and list them for the integrator. Check whether the wrapper makes each obligation possible.
- Score RN guards separately. If a guard prevents recording, report that user impact under A07 and assign the failure to the RN layer. Do not invent a native violation for a call that never reached the SDK.

## Service-based recording

Give one native verdict per target, ID and OS for comparable totals. If subchecks differ, show them and roll up applicable native obligations with FAIL taking precedence over UNKNOWN, then PASS. Use N/A only when none apply. Cite the native rule, version and source path. Split out native implementation issues, wrapper defects, wrapper documentation mismatches, host integration defects and intentional product policies. Attribute each cause once. Report affected apps separately. Only a demonstrated breach of an applicable native requirement counts toward native FAIL totals. Keep RN-only guards, optional features, recommendations and product risks separate even when severe. Without a native mandate, do not promote a wrapper rule to one. A verified equivalent can pass even when the wrapper guide prescribes a different call.

| ID | What to trace |
| --- | --- |
| A01 | Retained native listeners and delegates, registration before events, lifetime and disposal. Map RN `useAsleep()` or `Asleep.initialize()` and cleanup. |
| A02 | Determine live, interrupted and idle state before a new join. Inspect cold launch and failure paths. RN-only prerequisite: await `checkAndRestoreTracking()` even on iOS where applicable. |
| A03 | Idle path waits for native join success for the current owner before tracking. Verify persistence and reuse of the returned user ID for that account. Check failure, sign-out and stale completions. Verify setup when required by the chosen registration flow. |
| A04 | Surviving Android service checks `isSleepTrackingAlive`, `connectSleepTracking` and current state. Check post-restore configuration separately (below). |
| A05 | Verify native declarations and runtime grants, user-initiated permission requests, denial and retry, microphone service or background audio, and Android notifications. Map RN helpers or equivalent host checks. |
| A06 | Check the Android exemption for stable tracking ([Android setup](https://docs-en.asleep.ai/docs/android-get-started), [Quickstart](https://docs-en.asleep.ai/docs/quickstart)). Distinguish setup guidance from an enforced start prerequisite. Mark conflicting requirements UNKNOWN unless resolved for the target version. Native iOS battery exemption is N/A. Separately verify the [RN 2.1.0 guard](https://github.com/asleep-ai/asleep-sdk-react-native/blob/9e43702518e8e1e6f87cfc8ff589bdac476502c0/src/AsleepStore.ts#L574-L587) requiring `checkBatteryOptimization()` on both OSes, Android exemption request and recheck. |
| A07 | Native start, confirmation, rejection and repeated requests. Compare RN `startTracking()` resolution with the native callback. Identify one owner. Check native prerequisites such as available storage. |
| A08 | Upload callback and state consumption, structured errors, silence and recovery. Determine whether the native session survived each error before checking RN categories such as `recordingDead`. |
| A09 | Trace iOS `didInterrupt`, `didResume`, automatic recovery, user guidance for `cannotActivateInBackground`, audio ownership and stop during interruption. Separately check RN `resumeTracking()` for `recoveryRequired`. Do not mandate a direct resume call for native iOS. |
| A10 | If live analysis is used, trace the native request and callback through the consumer, including RN `onAnalysisResult` if used. Distinguish acknowledgement from analysis. |
| A11 | Native end and close callback, including failure without a callback. Compare RN `stopTracking()` settlement. Check start/stop overlap, failed stop, session ID retention and cleanup after confirmed termination. |
| A12 | If reports are used, verify completion callback or later lookup, `getReport(sessionId)` or equivalent backend path, pending states, retries and null fields. |

### A04 recovery distinction

Separate reconnection, owner-bound configuration, upload continuity and analysis. Check whether a new join closes an open session or clears state before recommending it. Skipping RN init alone does not fail the native check. Verify the alternative, including missing or mismatched saved credentials. If a guide recommends a harmful sequence, flag the guide. If an operation lacks required configuration, identify which layer lost it. Mark unproven continuity UNKNOWN.

For interrupted Android sessions trace `hasUnfinishedSession` and `restoreAsleepConfig` where supported. A saved session is not proof of a live recorder.

## Native function map

Use the matching row for A07, A08 and A11. Inspect the selected listener protocol in the resolved SDK, including default implementations. Do not require both Android alternatives or optional callbacks for unused features. Verify wrapper-owned native calls without asking host code to repeat them.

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
