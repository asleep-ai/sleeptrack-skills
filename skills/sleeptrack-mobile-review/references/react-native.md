# React Native review

Use the public [2.1.0 integration guide](https://github.com/asleep-ai/asleep-sdk-react-native/blob/9e43702518e8e1e6f87cfc8ff589bdac476502c0/docs/INTEGRATION.md) as a versioned example for service-based tracking. Check the actual package before applying these rules. Follow the Android and iOS guides for the targeted builds.

## Audit the wrapper itself

Compare native obligations with exports, listener registration, promise settlement, event delivery, state changes and cleanup on each OS. Trace rejected, ignored and late calls. A resolved promise may only acknowledge dispatch. Check whether app code can observe actual start, terminal failure and close. Record independently what the wrapper enforces, what its guide claims and what the native version does. The same package version can cover different source revisions or app patches.

## Resolve the boundary

- Record the JS package and lockfile, Expo config plugins or bare projects, patches, generated native configuration, native dependencies and JS update runtime. Compare the [published requirements](https://github.com/asleep-ai/asleep-sdk-react-native/blob/9e43702518e8e1e6f87cfc8ff589bdac476502c0/README.md#requirements) to the build. For example, the published 2.1.0 matrix lists Android 3.3.1 and iOS 3.3.3. Unless overridden, that Android dependency predates the active restore fixes in 3.3.2 and callback fixes in 3.3.3.
- Trace each operation from screen or bootstrap through store, wrapper, native export, SDK and event back to UI. Check that the shipped binary exports every method used. A JS update cannot add a missing native method. If native changes are required, identify the smallest binary change and compatibility check.
- Check listener ownership. A mounted `useAsleep()` or explicit `Asleep.initialize()` with matching cleanup should cover the required lifetime. Importing the module alone is insufficient. Look for duplicate subscriptions on remount, lost events with no screen mounted and stale closures after a user switch.

## Map RN behavior to the native checklist

1. On cold launch await `checkAndRestoreTracking()` before configuration. For this wrapper, iOS also runs the prerequisite even though it returns false. Avoid racing restore, configuration, account transitions and start or stop.
2. On the idle path await `initAsleepConfig()` itself. A rejected configuration must not mark the SDK ready. Check repeated effects and concurrent joins, including a stale completion after logout.
3. On a **surviving Android recording**, separately prove recorder reattachment and availability of user-bound config for reports. The guide calls for configuration after restore. Inspect the [actual bridge](https://github.com/asleep-ai/asleep-sdk-react-native/blob/9e43702518e8e1e6f87cfc8ff589bdac476502c0/android/src/main/java/ai/asleep/reactnative/AsleepModule.kt#L230-L350) before recommending init. In [2.1.0 store code](https://github.com/asleep-ai/asleep-sdk-react-native/blob/9e43702518e8e1e6f87cfc8ff589bdac476502c0/src/AsleepStore.ts#L516-L529), the return field `hasActiveSession` comes from the native liveness check. Inspect connection failures and the resulting tracking state separately. Reattachment alone does not populate config. When already tracking, a successful fast path may omit the join event. A cold process may miss the in-memory fast path and perform a fresh join. Check its effect on the open session against the native version. Do not assume a native saved-config API is exported to JS.
4. For a new start verify `checkBatteryOptimization()` on both platforms, recheck after Android settings return, and request the microphone from a user action. Keep notification denial distinct. Confirm background and notification recovery using the built app.
5. Inspect structured errors and state in the installed wrapper. In `recordingDead`, tracking may be false with the session still open. The action and label should allow stop before another start. For terminal events clear stale session state. For transient events check subsequent uploads. For iOS `isRecoveryRequired`, serialize `resumeTracking()` while active and guard against a late resume after stop. Investigate unknown errors individually.
6. Trace the trigger for the next analysis request and its consumer. Android can return data and also emit the result. iOS can return only an acknowledgement. Prefer one reactive consumer of `onAnalysisResult`. Check deduplication, stale results and timeouts without a second recording. Keep report lookup retryable only for documented recoverable states.

## Focused proof

Contrast navigation remount, JS reload, warm foreground and actual process loss. A mock bridge can test action ordering and event races. It cannot prove native exports, service survival or microphone recovery. For a short test report the last verified sequence and any analysis trigger still unreached. For longer authorized runs, cross the actual app's analysis trigger and verify one result for the original session.
