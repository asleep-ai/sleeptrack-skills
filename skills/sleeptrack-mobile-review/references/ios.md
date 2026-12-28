# iOS review

Check the linked SDK in the actual target, package resolution or Pod lock, built Info.plist, startup flow, tracking manager and delegates. Search the host and dependencies for AVAudioSession writes, audio engines, interruption handlers, alarms and media playback.

## Check the integration

1. **Setup.** Follow [Get started](https://docs-en.asleep.ai/docs/ios-get-started) and the selected [setup path](https://docs-en.asleep.ai/docs/ios-setup). Check NSMicrophoneUsageDescription, the audio background mode and runtime permission. Reuse the SDK identity for the same account. Passing nil can create a new user. For product registration wait for setup success before joining. Do not require optional setup in the direct configuration flow. Verify successful join before creating the manager.
2. **Ownership.** Trace which object retains the manager and delegates across navigation and backgrounding. Check for repeated starts or configuration from scene, deep link and foreground handlers. Under [3.3.2 behavior](https://docs-en.asleep.ai/docs/ios-sdk-v332), `isSleepTrackingAlive` includes transitions and resets on process death. Reinitialization during tracking can close the session. Creating another manager during tracking may reuse the original delegate and configuration. Do not rely on a second start producing a callback.
3. **Audio.** Follow [audio session constraints](https://docs-en.asleep.ai/docs/important-notes). Since 3.1.7 the SDK manages AVAudioSession during tracking. Inspect conflicting `setCategory` or `setActive` calls, including player teardown. Check SDK-supported options such as `additionalAudioSessionOptions` at start. Identify when a write actually executes before reporting a conflict.
4. **Interruptions.** Distinguish route changes from `didInterrupt` and `didResume`. Verify stop while paused, duplicate resume notifications, pending foreground recovery and cancellation of any interruption alert on recovery or close. [Other app audio](https://docs-en.asleep.ai/docs/ios-other-app-audio-v331) can delay resume. A foreground transition alone does not prove capture restarted.
5. **Close and report.** Verify the actual [manager overload and delegate callbacks](https://docs-en.asleep.ai/docs/ios-sleep-tracking-manager). From 3.3.2, check the completion-capable `createSleepTrackingManager(config:delegate:recordingPath:recordingType:)` when expecting `didComplete`. Otherwise provide report lookup after `didClose`. Distinguish close failure from `completeTimeout` after successful close. Preserve the session and allow a bounded later lookup.

## Version traps

[3.3.3 changes](https://docs-en.asleep.ai/docs/ios-sdk-v333) affect failure handling:

- Upload HTTP 408 was terminal in 3.3.2. In 3.3.3 an exhausted 408 or 5xx retry can skip a chunk while tracking continues (23500). Other upload 4xx responses including 429 terminate tracking (23499). Avoid applying this matrix to other operations.
- Check low-storage start failure and the sequence of an insufficient-storage error followed by close during recording. Avoid duplicate cleanup. A background activation failure can recover on foregrounding.
- A delegate error alone does not establish termination. Compare the [sample's event handling](https://github.com/asleep-ai/asleep-sdk-ios-sampleapp-public/blob/ad91b9b3c884ed24e59043e61894606cf1114af7/AsleepSDKSampleApp/Scene/Main/MainViewModel.swift#L176-L193) with the linked version.

## Focused proof

With permission, test lock and unlock, interruption by another audio source, and subsequent foregrounding. Check an accepted upload on the same session after recovery. Repeat with stop during interruption when relevant. A late resume must not start a new recording. Test process termination separately and inspect how the app presents unfinished work.
