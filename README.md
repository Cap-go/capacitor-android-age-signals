# @capgo/capacitor-android-age-signals

Read Google Play Age Signals from your Capacitor app to detect supervised accounts, guardian approvals and verified users. A small Android-only bridge for age assurance flows.

<a href="https://capgo.app/?ref=plugin_android_age_signals"><img src="https://capgo.app/readme-banner.svg?repo=Cap-go/capacitor-android-age-signals" alt="Capgo - Build Capacitor apps with AI, ship updates instantly" /></a>

<div align="center">
  <p><b>Capgo</b>: push fixes to your Capacitor users in minutes, build signed iOS and Android apps without a Mac, and roll back in one click.</p>
  <h2><a href="https://capgo.app/register/?ref=plugin_android_age_signals">➡️ Get started for free</a></h2>
  <p>14-day unlimited free trial. No credit card required</p>
</div>

> 🤖 **Building with an AI coding agent?** Install [Capgo skills](https://capgo.app/skills/?ref=plugin_android_age_signals) so Claude Code, Codex, Cursor, Copilot, or Gemini CLI know how to install and use `@capgo/capacitor-android-age-signals` in your Capacitor app: `npx skills add Cap-go/capgo-skills`. Then ask your agent: *"Add @capgo/capacitor-android-age-signals to my Capacitor app and wire it up."* [Agent setup guides](https://capgo.app/agents/?ref=plugin_android_age_signals) · [Hosted MCP](https://capgo.app/docs/ai/mcp/?ref=plugin_android_age_signals)

<p align="center">
  <img src="https://raw.githubusercontent.com/Cap-go/capacitor-android-age-signals/main/assets/github-social-preview.png" alt="@capgo/capacitor-android-age-signals for Capacitor apps" width="300" />
</p>

## Built and maintained with AI

We build, improve and fix our plugins with heavy use of AI, so issues usually get fixed in under a day and pull requests get feedback the same day. A human still reviews, tests and merges 50+ pull requests daily.

- Most plugin issues get a fix pull request the same day, often within a couple of hours, and are usually resolved in one to two days.
- Every pull request goes through our AI review system, usually within minutes.
- Our AI pre-checks tests, code review, conventions and security, then a human reviews, tests and merges.
- A human, Martin, reviews, tests and merges 50+ pull requests every day.
- In the last 90 days, 95% of plugin issues were resolved.

[Learn more about how we build with AI](https://capgo.app/docs/plugins/ai-engineering/)

## Key features

- **One call**: `checkAgeSignals()` requests the current Play Age Signals for the active user.
- **Supervised accounts**: tells you when the user is on a supervised account and whether a guardian approved.
- **Verified users**: reports when Google Play verified the user's age.
- **Official library**: uses the Google Play `age-signals` library.
- **Platforms**: Android. Android only. iOS and web are not supported (see capacitor-age-range for both platforms).

## Why Android Age Signals?

The only **free** Capacitor plugin for Google Play's Age Signals API. Implement COPPA and teen safety compliance with:

- **Supervised account detection** - Identify users with parental controls
- **Age verification** - Detect 18+ verified users
- **Guardian approval tracking** - Monitor pending approvals and denials
- **Compliant features** - Build age-appropriate experiences and comply with regulations
- **Same JavaScript API** - Compatible interface with paid alternatives

Critical for apps targeting families, children, and teens who need age-gate functionality.

## Documentation

Authoritative docs live inside this repo for now. Explore the TypeScript definitions in `src/definitions.ts` and the Android implementation under `android/` for platform behavior. Run the included example app for an end-to-end walkthrough.

## Compatibility

| Plugin version | Capacitor compatibility | Maintained |
| -------------- | ----------------------- | ---------- |
| v9.\*.\* | v9.\*.\* | ✅ |
| v8.\*.\* | v8.\*.\* | On demand |
| v7.\*.\*       | v7.\*.\*                | On demand   |
| v6.\*.\*       | v6.\*.\*                | ❌          |
| v5.\*.\*       | v5.\*.\*                | ❌          |

> **Note:** The major version of this plugin follows the major version of Capacitor. Use the version that matches your Capacitor installation (e.g., plugin v9 for Capacitor 9). Only the latest major version is actively maintained.

## Migrating from v8 to v9

v9 of `@capgo/capacitor-android-age-signals` targets Capacitor 9. Update Capacitor and this plugin together, then sync the native projects:

```bash
npm install @capacitor/core@^9.0.0 @capacitor/cli@^9.0.0 @capacitor/ios@^9.0.0 @capacitor/android@^9.0.0 @capgo/capacitor-android-age-signals@^9.0.0
npx cap sync
```

Capacitor 9 needs Node.js 24+, iOS 16+ (Xcode 27) and Android minSdk 26 / compileSdk 37. Follow the official [Capacitor 9 update guide](https://capacitorjs.com/docs/updating/9-0) for the app side changes.

APIs that were deprecated in v8 are removed in v9:

- `AgeSignalsPermissionState` type: the plugin needs no permissions.

## Install

You can use our AI-Assisted Setup to install the plugin. Add the Capgo skills to your AI tool using the following command:

```bash
npx skills add https://github.com/cap-go/capacitor-skills --skill capacitor-plugins
```

Then use the following prompt:

```text
Use the `capacitor-plugins` skill from `cap-go/capacitor-skills` to install the `@capgo/capacitor-android-age-signals` plugin in my project.
```

If you prefer Manual Setup, install the plugin by running the following commands and follow the platform-specific instructions below:

```bash
npm install @capgo/capacitor-android-age-signals
npx cap sync android
```

Google Play Age Signals is available only on Android phones with the Play Store installed.

## Usage

```ts
import { AgeSignals } from '@capgo/capacitor-android-age-signals';
import { UserStatus } from '@capgo/capacitor-android-age-signals';

const result = await AgeSignals.checkAgeSignals();

if (result.userStatus === UserStatus.Supervised) {
  console.info(`Supervised user aged between ${result.ageLower} and ${result.ageUpper}`);
} else if (result.userStatus === UserStatus.Verified) {
  console.info('User is 18+ and verified by Google.');
} else {
  console.warn('No definitive age signal returned.');
}
```

<!-- capgo-related-plugins:start -->
## Related Capgo Plugins

### Need more features? Full-suite Capgo plugins

This plugin is a focused, lightweight package. If you need a broader native feature set in one plugin:

- [`@capgo/capacitor-age-range`](https://github.com/Cap-go/capacitor-age-range) ([docs](https://capgo.app/docs/plugins/age-range/)) — Need more than Google Play Age Signals API on Android (supervised accounts, verified users, guardian approvals)? `@capgo/capacitor-age-range` includes this plus iOS Apple `DeclaredAgeRange` support and a single normalized cross-platform response shape (`requestAgeRange`).

<!-- capgo-related-plugins:end -->

## API

<docgen-index>

* [`checkAgeSignals()`](#checkagesignals)
* [`getPluginVersion()`](#getpluginversion)
* [Interfaces](#interfaces)
* [Enums](#enums)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

Capacitor interface for retrieving Play Age Signals.

### checkAgeSignals()

```typescript
checkAgeSignals() => Promise<CheckAgeSignalsResult>
```

Request the current Play Age Signals for the active user.

Only available on Android devices with Google Play installed.

**Returns:** <code>Promise&lt;<a href="#checkagesignalsresult">CheckAgeSignalsResult</a>&gt;</code>

**Since:** 0.0.1

--------------------


### getPluginVersion()

```typescript
getPluginVersion() => Promise<{ version: string; }>
```

Get the native Capacitor plugin version.

**Returns:** <code>Promise&lt;{ version: string; }&gt;</code>

**Since:** 1.0.0

--------------------


### Interfaces


#### CheckAgeSignalsResult

Structured result returned by {@link AgeSignalsPlugin.checkAgeSignals}.

| Prop                         | Type                                              | Description                                                                                                                                                                                                              | Since |
| ---------------------------- | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----- |
| **`userStatus`**             | <code><a href="#userstatus">UserStatus</a></code> | The user's verification status as reported by Google Play.                                                                                                                                                               | 0.0.1 |
| **`ageLower`**               | <code>number</code>                               | Inclusive lower bound of the supervised user's age range. Present only when `userStatus` is `SUPERVISED`, `SUPERVISED_APPROVAL_PENDING`, or `SUPERVISED_APPROVAL_DENIED`.                                                | 0.0.1 |
| **`ageUpper`**               | <code>number</code>                               | Inclusive upper bound of the supervised user's age range. Present only when `userStatus` is `SUPERVISED`, `SUPERVISED_APPROVAL_PENDING`, or `SUPERVISED_APPROVAL_DENIED` and the user's age is reported as less than 18. | 0.0.1 |
| **`mostRecentApprovalDate`** | <code>string</code>                               | Effective date for the most recent significant change that received guardian approval. Present only when `userStatus` is `SUPERVISED_APPROVAL_PENDING` or `SUPERVISED_APPROVAL_DENIED`.                                  | 0.0.1 |
| **`installId`**              | <code>string</code>                               | Identifier assigned to supervised installs in Google Play for revocation notifications. Present only when `userStatus` is `SUPERVISED`, `SUPERVISED_APPROVAL_PENDING`, or `SUPERVISED_APPROVAL_DENIED`.                  | 0.0.1 |


### Enums


#### UserStatus

| Members                         | Value                                      | Description                                                                                                                                                                                                               | Since |
| ------------------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- |
| **`Verified`**                  | <code>'VERIFIED'</code>                    | The user is over 18 and their age has been verified by Google.                                                                                                                                                            | 0.0.1 |
| **`Supervised`**                | <code>'SUPERVISED'</code>                  | The user has a supervised Google Account managed by a guardian. Use `ageLower` and `ageUpper` to determine the user's age range.                                                                                          | 0.0.1 |
| **`SupervisedApprovalPending`** | <code>'SUPERVISED_APPROVAL_PENDING'</code> | The supervised user has pending significant changes awaiting guardian approval. Use `ageLower` and `ageUpper` to determine the user's age range and `mostRecentApprovalDate` to identify the most recent approved change. | 0.0.1 |
| **`SupervisedApprovalDenied`**  | <code>'SUPERVISED_APPROVAL_DENIED'</code>  | The supervised user's guardian denied one or more significant changes. Use `ageLower` and `ageUpper` to determine the user's age range and `mostRecentApprovalDate` to identify the last approved change.                 | 0.0.1 |
| **`Unknown`**                   | <code>'UNKNOWN'</code>                     | The user is not verified or supervised in supported regions. You should prompt the user to resolve their status in the Play Store.                                                                                        | 0.0.1 |
| **`Empty`**                     | <code>'EMPTY'</code>                       | All other users return this value.                                                                                                                                                                                        | 0.0.1 |

</docgen-api>
