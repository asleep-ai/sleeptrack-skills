# Android review

Inspect the resolved runtime classpath for the target variant, merged manifest, SDK listener and service declarations, startup code, notification actions and any app-owned foreground service. Include the process named on each service. Avoid extrapolating from a dependency snippet.

## Check the integration

1. **Microphone access.** Compare [SDK setup](https://docs-en.asleep.ai/docs/android-get-started) with the packaged app. Check INTERNET, RECORD_AUDIO and its runtime grant, FOREGROUND_SERVICE, microphone service type and FOREGROUND_SERVICE_MICROPHONE for targets 34+. Trace where the foreground service is actually created. Starting from the background can fail even with a stored permission grant. Check the [while-in-use rules and exceptions](https://developer.android.com/develop/background-work/services/fgs/service-types#microphone).
2. **Service ownership.** Identify [SDK-managed begin/end](https://docs-en.asleep.ai/docs/android-begin-end-sleep-tracking) or [app-managed start/stop](https://docs-en.asleep.ai/docs/android-sleep-tracking-manager). Check that only one owner captures and closes a given session. Verify notification channel, ongoing notification, tap destination and stop action if provided. On Android 13+, [notification denial](https://developer.android.com/develop/ui/views/notifications/notification-permission) can hide the notification from the drawer. The service still needs a notification. Distinguish OS rules from SDK checks and app battery guidance.
3. **Reconnection.** For SDK-managed startup inspect `isSleepTrackingAlive(context)` before a fresh join. If live, inspect `connectSleepTracking(listener)` and current data retrieval. Verify one listener, the original session, usable config for later analysis and access to stop. Trace whether a fresh init could end the open session. The [public sample](https://github.com/asleep-ai/asleep-sdk-android-sampleapp-public/blob/cee37292d971cade9537fd7cf73d6c31d4efffb7/app/src/main/java/ai/asleep/asleep_sdk_android_sampleapp/ui/main/AsleepViewModel.kt#L94-L175) illustrates reconnecting.
4. **Recovery.** A saved unfinished session alone does not prove a live service. Trace pending data handling before a new start. [Saved config](https://docs-en.asleep.ai/docs/android-asleep-config) restoration can return null. For supported versions, check the credential-specific overload, compare the restored user with the intended owner and reject mismatches without binding another user's data. Avoid losing pending uploads or triggering a second join on retries.
5. **Errors.** Under the matching [error table](https://docs-en.asleep.ai/docs/android-error-codes), distinguish 11005 (silenced) and 11006 (sound returned) from recording failure. Trace how the app detects persistent gaps, clears warnings, and avoids repeatedly logging recovery as a fatal error. Missing or zero input can compromise results while the service stays alive. Do not infer a specific cause from silence alone.
6. **Completion.** Match `onPerform` or `onUpload` and `onFinish` or `onClose` to the selected API. Trace the completion-capable listener when relying on `onComplete`. A completion timeout (28000) after close calls for a later report lookup, not another stop. Check overload compatibility when requesting recording files.

## Version traps

Consult [Android release history](https://docs-en.asleep.ai/docs/android-version-history) before prescribing a fix.

- 3.3.0 renamed `getSavedAsleepConfig` to `restoreAsleepConfig`. On earlier releases inspect the available API.
- 3.3.2 fixed active tracking state reset on restore, unfinished-session detection while recording and pre-init end handling. Upload HTTP 408 now follows the retry path. Do not assume those fixes in 3.3.1.
- 3.3.3 fixed token-provider restoration for app ID and secret authentication. It also addressed missed callbacks, authentication failures after host recovery and missing `onFinish` in some restore paths. It fixed a pre-init crash in `getCurrentSleepData()`, so check the call order before querying current data on earlier builds. On older versions check SDK behavior before attributing a missing callback to the app. Exercise the authentication mode actually shipped.

## Focused proof

For a separate recorder process, compare main and service PIDs before and after losing **only** the main process. A package force-stop removes the condition under test. Reenter normally. Expect the same surviving service and session, new accepted sequences, a subsequent analysis result when eligible, no early close and one normal stop. Test recorder death separately when relevant. For a single-process design, check how the app reconciles interrupted data instead of demanding a surviving PID.
