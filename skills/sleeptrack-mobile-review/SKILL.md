---
name: sleeptrack-mobile-review
description: Audit Android and iOS SDK requirements first, including React Native wrapper implementations, their guides and consuming apps. Audit or debug an existing Asleep SleepTrack SDK integration in React Native (Expo or bare), Android or iOS. Use for code or PR reviews, lost recordings, silent audio, interrupted or duplicate sessions, cold restore, missing analysis and report readiness. Includes version-specific source checks and physical QA criteria.
---

# Review a mobile SleepTrack integration

Start with a read-only review. For a PR, trace the changed paths into unchanged callers and native code. For an incident, reconstruct one session before generalizing. A request to audit does not authorize recording, killing processes, changing permissions, modifying data or deploying.

## Establish the contract

1. Identify the target, build variant, commit, service-based tracking versus on-device analysis (ODA), and who owns the microphone and session. If only a snippet is available, scope conclusions to it. For ODA, use the matching ODA contract and skip cloud-specific checks.
2. Record the **resolved** wrapper and native versions. Inspect the shipped binary or build record, lockfiles, dependency overrides and patches. Distinguish repository HEAD, installed package, native binary and JS update. If a version is missing, give conditional advice and name the artifact needed.
3. Load the relevant local guides. Each links to public specifications and examples. Recheck the rule against the target release, especially if an older integration guide and release notes disagree.

| Target | Read |
| --- | --- |
| RN wrapper itself, Expo or a hybrid host | [React Native](references/react-native.md) **and** each underlying target below. Include native host flows that can also start or stop. |
| Android | [Android](references/android.md) |
| iOS | [iOS](references/ios.md) |

For each OS, establish native obligations from the matching official Android or iOS documentation and release notes. Verify behavior in the resolved native source or binary. Samples illustrate choices. RN code and RN documentation are review targets, never authority for a native requirement. If documentation and implementation conflict, report both and the test that distinguishes them. Private discussions cannot establish requirements. Keep private evidence and internal paths out of public deliverables.

Review in dependency order, even when only an app was supplied:
1. Identify the native owner, API family, required call order, success and failure callbacks and session lifetime.
2. Trace the wrapper in both directions against that contract, then compare its guide with actual behavior. For a wrapper-only audit, distinguish SDK-owned responsibilities from host obligations. Compare released code with the requested revision when they differ.
3. For each app reconcile its actual dependency and patches, then audit host calls and effects. Reuse bridge evidence only for matching paths. Show whether each inherited issue is exposed, mitigated or unverified.

## Audit required calls first

Before looking for broader defects, complete the [API checklist](references/api-checklist.md) for every target. For a full integration review, cover every row, including unmet and inapplicable conditions. For a narrow incident or diff, identify the subset and never label it a full audit. Follow each selected platform guide for version-specific additions.

## Trace one recording

Find the actual entry points (button, alarm, notification or deep link), session owner, callbacks and cleanup. Follow both success and failure through these transitions. Record file and line evidence at each relevant boundary.

- **Launch and identity.** Distinguish idle, surviving recorder, interrupted recording and unfinished upload. Check the SDK user belongs to the current account and environment. Trace account changes during a pending join. A missing in-memory ID cannot prove ownership. Do not log keys, personal data, audio or raw session IDs.
- **Start.** Check permission denial and retry, repeated taps, background transitions and asynchronous failures. Look for one eligible owner and one session. Show where the app learns recording actually started.
- **Capture and upload.** Compare capture callbacks, accepted chunks and usable analysis separately. A running timer or HTTP success alone cannot establish usable input. Check for silence and recovery, missing sequences, route changes and stalled uploads. Count unique sequences within a session, allowing for retries and a partial last chunk.
- **Recovery.** Compare warm foregrounding with process loss. Follow reconnect, configuration and report access separately. Trace delayed callbacks after stop, account switch and a second start. A retry must have a limit, an owner and a cancellation condition. Keep stop and any time-critical alarm path reachable during recovery.
- **Finish.** Check double stop, network failure during close and late callbacks. Preserve the identifier for the correct session. Look for one logical close and no unintended replacement session. An SDK-owned session should not acquire a second independent close path.
- **Report.** [Quickstart](https://docs-en.asleep.ai/docs/quickstart) describes a five-minute minimum for analysis. A short smoke test cannot prove report generation. Separate local minimum-duration rules from analysis eligibility. Under [Get Session v4](https://docs-en.asleep.ai/docs/data-api-get-session-v4), distinguish OPEN, CLOSED (analysis may be pending) and COMPLETE. Check nullable fields even after completion. Render unavailable values separately from measured zero. Check units, time zone, selected analysis range and stale responses after changing sessions. Bound retries for pending reports and surface terminal failures.

## Verify and report

Use the smallest relevant tests. For a static review, propose device scenarios only for unproven behavior. When authorized, use a controlled TEST account and non-private audio, respect the time limit, confirm idle before starting, and stop only the test recording. Verify microphone and service cleanup. Correlate redacted session fingerprints and timestamps across app, native and server evidence where available.

Lead with the API matrix and required failures, missing calls and unverified items by target. Then rank additional findings by user impact. For each include **trigger → observed code path → consequence**, file:line, SDK version and public source, confidence, smallest correction and regression test. Identify recommendations separately from violated contracts. Then summarize coverage:

| Scenario and target | Expected invariant | Evidence | Verdict |
| --- | --- | --- | --- |
| e.g. Android process loss | Same session and later accepted upload | State which artifacts were inspected | Pass, fail, unverified or not applicable |

State what passed statically, what ran on a device and what remains unknown. A missing test is an evidence gap, not by itself a defect. If no defects are demonstrated, say so. Never infer cross-platform parity, whole-night accuracy or production readiness from one successful run.
