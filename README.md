# sleeptrack-skills

Skills marketplace for [Asleep](https://docs-en.asleep.ai) sleep tracking API integration with Claude Code.

## Skills

| Skill | Description |
|---|---|
| `sleeptrack-foundation` | Core concepts, sleep metrics, error codes |
| `sleeptrack-api` | REST API endpoints, webhooks, response schemas |
| `sleeptrack-android` | Android SDK API surface, permissions, lifecycle |
| `sleeptrack-ios` | iOS SDK API surface, delegates, background audio |
| [`sleeptrack-mobile-review`](skills/sleeptrack-mobile-review/SKILL.md) | Check required calls, callbacks and order against resolved React Native, Android and iOS SDK versions before reporting other issues. |

## Install

```bash
/plugin marketplace add asleep-ai/sleeptrack-skills
/plugin install sleeptrack-skills@sleeptrack-skills
```

## Review an integration

Open the app repository and ask, for example:

> Use sleeptrack-mobile-review to audit our React Native recording flow on both platforms. Trace cold restart, interruptions and stop through the native bridges. Cite code and versioned SDK sources. Separate confirmed bugs from checks that need a device.

For a native app, name the platform and build variant. The review starts read-only. It can use existing redacted device evidence without a live account or a microphone.
