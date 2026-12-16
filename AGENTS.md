# AGENTS.md — SleepHabit

Project context for AI coding agents working in this repo.

## What this is

**SleepHabit** — an iOS sleep-pattern journal. The user logs a night (bedtime, wake time,
night wakings, energy 1–5) plus behaviour tags for the day before (caffeine, alcohol,
exercise, stress, screens, nap) with a coarse time-of-day bucket. Everything is computed
on-device into *correlation* insights ("On nights with caffeine within 2h of bed you fell
asleep 38 min later").

- Bundle ID: `com.vega.sleephabit.app` · Display name: **SleepHabit** · App Store name:
  **Sleep Habit Track** (the Home screen keeps the short name)
- Tagline: "Find what's wrecking your sleep."
- Deployment target: **iOS 18.0**, iPhone only, Swift 6 language mode, strict concurrency
- Ships in **English (US), English (UK), German and French**, chosen in Settings → Language and
  applied without a relaunch (see "Localization" below). Every string key lives in one catalog,
  `Shared/Localizable.xcstrings`, compiled into both the app and the widget.
- No third-party dependencies of any kind. No network calls except StoreKit.
- Version **1.2.1** (build 3), set at project level in `SleepHabit.xcodeproj/project.pbxproj`
  (`MARKETING_VERSION` / `CURRENT_PROJECT_VERSION`); the widget extension inherits both. Bump
  both for every upload — App Store Connect rejects a build it has already seen — and keep
  `Docs/AppStore.md` §10 in step.

## Status

v1 feature-complete, compiling, building and green under test.

- `make verify` — 190 core assertions + 54 SwiftData assertions, a type-check of the app
  (Debug and Release), both test targets and the widget extension, then a catalog check
  (355 keys × 4 languages, format specifiers matching).
- Shell `xcodebuild test` on the iOS 27 simulator reports **129 unit tests via Swift Testing
  (17 suites) + 12 XCUITest flows**, all passing, and builds the app plus the embedded
  `SleepHabitWidgetExtension.appex` clean (no warnings). Xcode MCP's `BuildProject`,
  `RunAllTests` and `RenderPreview` work too; reach them through
  `mcp({server: "xcode", tool: "..."})`. The `xcode_build`/`xcode_render_preview` wrappers can
  report "no Xcode MCP tools are connected" when the server connected mid-session; the
  gateway call works.

Verified on a real device by the maintainer: the app runs, the purchase completes against an
App Store Connect sandbox account, and reinstalling the app comes back unlocked without paying
again (the entitlement is read from `Transaction.currentEntitlements`, not from a local flag
alone). Still unverified by anyone: VoiceOver, Dynamic Type at the largest sizes, dark-mode
polish, and the refund/revocation downgrade path. The bedtime widget has been built, unit
checked and preview-rendered on the simulator, but has **not** been run on a device — see
"App Group" below.

## Commands

```bash
make verify          # everything below — use this first
make verify-core     # host-side execution of the pure engine + fixtures (no simulator needed)
make verify-store    # host-side execution of NightRepository + backup + widget import (SwiftData, in-memory)
make verify-compile  # type-checks app + unit tests + UI tests + widget extension against the iOS Simulator SDK
make verify-l10n     # every catalog key has en / en-GB / de / fr with matching format specifiers
make build           # xcodebuild build, unsigned (SIM= picks the simulator)
make build-signed    # signed build — required to exercise the widget (App Group)
make test            # xcodebuild test (needs a simulator runtime installed)
make sample-report   # re-render Docs/sample-report.txt from the real engine
```

Inside Xcode (or via Xcode MCP) the same work runs end to end: build the `SleepHabit` scheme,
run the test plan (unit + UI), and render previews. That path is not subject to the sandbox
restriction below.

Manual run:

```bash
xcrun simctl list devices available          # the simulator's name is the destination
xcrun simctl boot "iPhone 17 Pro (iOS27)"
make build
xcrun simctl install booted .build/Build/Products/Debug-iphonesimulator/SleepHabit.app
xcrun simctl launch booted com.vega.sleephabit.app
```

Debug launch arguments (DEBUG builds only):

- `-seedDemoData 30` — replaces the store with a deterministic 30-night fixture, skips onboarding
- `-unlockPro` — force-unlocks the paid tier (UI tests, screenshots)
- `-resetEntitlement` — clears the cached unlock before it is read. UI tests need it: the app
  keeps a cached `true` when a StoreKit scan reports nothing, so a run expecting the paywall
  would otherwise inherit the previous run's unlock and pass/fail by ordering.
- `-sleepSessionInProgress 180` — starts a widget-style night that began 180 minutes ago, so
  Today shows "Sleep in progress" and XCUITest can stop it. XCUITest cannot tap the widget's
  own Start button, so this is how the widget's app-side path is tested.
- `-sleepSessionRecorded 1` — the same, but already stopped, i.e. a session waiting to be
  imported. Anything under 60 minutes exercises the "widget night not saved" card.
- `-sleepSessionRecordedYesterday` — a finished session from 23:00 yesterday, used by the
  "Add details" UI flow so its bedtime is valid whatever hour the suite runs at (`-sleepSessionRecorded`
  counts back from now and drifts into daytime).
- `-settings.language en|en-GB|de|fr` — starts in that language without touching the stored
  choice (it lands in `UserDefaults`' argument domain). UI tests use `-settings.language en` so a
  simulator left in German cannot fail an English-copy assertion, and the screenshot commands in
  `Docs/AppStore.md` §6 use it for the de/fr captures.
- `-widgetDetailsRequest` — the request `OpenSleepHabitIntent` leaves behind, so XCUITest can
  test the widget's *Add details* route without tapping the widget.
- `-motionWakeAfterStart <minutes>` — injects a motion-derived wake candidate that many minutes
  after a seeded `-sleepSessionInProgress`, so the forgotten-Stop flow can be exercised without
  generating CoreMotion events in Simulator. It also turns on the Settings switch for that launch.
- `-motionWakeDemo` — a time-independent 23:00 → 07:00 candidate for the UI flow; pair with
  `-seedDemoData 0` (which now seeds no nights) so the suggested night does not already exist.
- `-dumpMotionHistory` — DEBUG only: query the last 36 hours of CoreMotion activity and write
  `Library/Preferences/motion_history.json` into the App Group container. Pull it with
  `devicectl device copy from --domain-type appGroupDataContainer` to explain a missed suggestion.
  Every real `MotionWakeService.estimate` call also writes `motion_diagnostic.json` with the samples,
  access status and candidate it saw.

Prefer the harness tools when available: `xcode_build`, `xcode_test`,
`xcode_render_preview` for SwiftUI previews, `pi_ios_*` for simulator/accessibility work.

The two static pages at the repo root feed App Store Connect (privacy policy and support
URLs) and are served by GitHub Pages for this repo. They must stay true to the app's
behaviour: if the app ever gains sync, accounts or analytics, update `index.html` in the
same change. `support.html` documents shipped behaviour feature by feature (logging,
widget, trends, insights, the unlock, devices, troubleshooting), so a new user-facing
feature gets a FAQ entry there in the same change; `index.html` only needs a pass when
what is stored or sent changes, plus the version line in its closing section. The app keeps no second copy of the policy — Settings links out through
`SupportLinks`, so these pages are the single source of truth.

Both pages hold all three languages at once: three `<main data-lang>` blocks, an inline
~70-line script that toggles them (header buttons, `?lang=de|fr`, `localStorage`, then the
device language), and language-specific `<title>`/description in a small map at the top of that
script. With JavaScript off the English block is what shows, so nothing disappears. Anything you
add to the English block needs the same paragraph in the German and French blocks, or one
storefront reads a policy that no longer matches the others. `SupportLinks` appends `?lang=`
from the app's own language, so the first load is already right.

### Environment caveat (important)

Shell `xcodebuild` can be blocked in this sandbox (it cannot write its build/log store) and
`xcodegen` cannot run at all, which is why the project is checked in instead of generated.
That is **not** a statement about Xcode itself: when Xcode is running — or when Xcode MCP can
start it — building, testing and preview rendering all work, because Xcode does the writing.
If a shell `xcodebuild` returns `Operation not permitted`, drive Xcode over MCP; only fall back
to `make verify` (type-check every target with `swiftc` + run the pure core natively) when no
Xcode is available. Do not "fix" any of this by weakening build settings.

## Layout

```
SleepHabit.xcodeproj/          # checked in; uses file-system synchronized groups
project.pbxproj                #   → adding/removing Swift files needs NO project edits
Shared/                # compiled into BOTH targets; Foundation only, no SwiftData/WidgetKit
  SleepClock            # 18:00 timeline conversions, duration text
  SleepSessionStore     # App Group hand-off: start/stop/settle, "needs details" marker,
                        #   the "Add details" request the intent leaves behind
  AppLanguage           # the four shipped languages + the resolver every lookup goes through
  Localizable.xcstrings # the one String Catalog: en (source) · en-GB · de · fr
SharedIntents/         # compiled into BOTH targets; the one intent that must run in the app
  OpenSleepHabitIntent  # "Add details" — see "Opening the app from a widget button"
SleepHabitWidget/      # widget extension target (SleepHabitWidgetExtension.appex)
  SleepHabitWidgetBundle, SleepSessionWidget (provider + small/medium views),
  SleepSessionIntents (Start / Stop / Open App)
Config/                # entitlements + the widget's Info.plist (referenced by path)
SleepHabit/
  App/            SleepHabitApp (container + seeding), RootView/MainTabView, AppSettings
  Features/       Onboarding · Today · LogNight · History · Insights (+ AIAnalysisCard) ·
                  Settings (incl. LanguageSectionView) · Paywall
  Models/         NightEntry (@Model), NightEntryDraft (pure validation), NightSample,
                  FactorKind, TimeBucket, FactorTag, Insight (+Window/Gate/Report)
  Services/       InsightEngine, InsightCopy, InsightPresenter, NightRepository,
                  SleepSessionImporter (widget session → night), SleepSessionCoordinator,
                  SleepTrendSeries (chart windows + weekly means), EntitlementStore,
                  ReminderScheduler, ReminderCoordinator, BackupCodec, DemoData,
                  AIAnalysisPrompt (JSON brief + Pocket deep links)
  DesignSystem/   Theme + SectionCard/PrimaryButton/TagPill, EnergyPicker, FactorPicker,
                  TimeOffsetField
  Resources/      Assets.xcassets (AppIcon, AccentColor), PrivacyInfo.xcprivacy
Sleep Habit Track.storekit   # App Store Connect-synced StoreKit config, selected by the scheme
SleepHabitTests/     Swift Testing suites for the core, repository, backup, presenter, fixtures
SleepHabitUITests/   XCUITest flows driven by `-seedDemoData`
Tools/               verify-core.sh (+ CoreCheck/main.swift), verify-store.sh (+ StoreCheck),
                     verify-compile.sh
index.html, support.html   # GitHub Pages: privacy policy + support, each page in
                           #   English/German/French with an in-page switch
Docs/                AppStore.md (submission + IAP checklist)
                     分析规则.md — the insight rules in full: gates, effect floors, ranking,
                     copy templates, and what the product deliberately does not claim
                     insight-rules.md — the same rules in English; edit both together
Docs/ReviewNotes.md   submission notes to paste into App Store Connect (review notes, IAP,
                     App Privacy answers, rejection risks)
Docs/样本报告.md       sample insight report for a 14-day window, annotated
Docs/20261101软件规划思考.md  decision record: why the six factor categories stay fixed
                     (custom tags cost statistics, copy grammar and backup compatibility)
Docs/sample-report.txt  generated by `make sample-report` — never hand-edit
Docs/screenshots/       six App Store captures (6.9", 1320 x 2868), documented in AppStore.md §6
```

## Architecture rules

**Pure core, dumb shell.** `InsightEngine`, `InsightPresenter`, `SleepClock`, `BackupCodec`
and `NightEntryDraft` import only Foundation. `SleepClock` lives in `Shared/` because the
widget needs the same time model; `SleepSessionStore` follows the same rule. They take/return
value types and are covered by both `SleepHabitTests` and `Tools/CoreCheck` (so they can be
executed without a simulator). Do not import SwiftData/SwiftUI/WidgetKit into those files —
the compile-check harness depends on it.

**One writer.** `NightRepository` is the only place that creates, updates or deletes
`NightEntry`. It enforces one record per `nightDate` and validates drafts. Views never call
`context.insert` / `context.delete` directly. The widget cannot reach SwiftData at all, so it
never writes nights either — see "Bedtime widget" below.

**Bedtime widget (App Group hand-off).** The widget lives in
`SleepHabitWidgetExtension.appex` and only knows two timestamps. `SleepSessionStore`
(`Shared/`, `UserDefaults` in the App Group `group.com.vega.sleephabit.app`) records them;
`-sleepSessionInProgress` and the widget's Start/Stop intents are its only writers.
`SleepSessionImporter` (app target) turns a finished session into a
`NightEntryDraft` — bed from Start, wake from Stop, `nightDate` = the morning the session
ended — and saves it through `NightRepository`. Rules that must not be relaxed:

- An existing night for that date is **kept**, never overwritten by the widget's times.
- Sessions under an hour, or with a bedtime past 06:00, are rejected and discarded.
- A stop later than 16 hours is clamped (`SleepSessionStore.maxDuration`, tested against
  `NightEntryDraft.maxDurationMinutes`), and a wake past 12:00 clamps to `SleepClock.maxOffset`;
  both set the `capped` flag so Today can say so.
- Energy/awakenings come from the form's neutral defaults and the importer leaves a
  "needs details" marker; `LogNightView` clears it when the user saves that night. Never
  present widget-imported energy as if the user chose it.
- Anything the app changes must call `WidgetRefresh.reload()`; a tap *inside* the widget
  reloads itself when its intent returns.

- A refused session is **kept**, not dropped: `SleepSessionStore.discard(_:reason:)` stores it
  so Today can say why ("lasted 15 sec — a night has to be at least an hour") and hand the
  times back through `LogNightView(draft:)`. A session that vanishes without a word reads as a
  broken feature.

**App Group capability — this is what the widget needs to work at all.** Both targets declare
`Config/SleepHabit*.entitlements`. Without a *signature* that carries them,
`UserDefaults(suiteName:)` falls back to each process's own domain, so the widget's Start/Stop
never reaches the app and nothing is imported — the tap looks like it did nothing. Two
consequences:

- `make build` is unsigned (`CODE_SIGNING_ALLOWED=NO`) and therefore cannot test the widget.
  Settings shows a red "Widget sharing: Unavailable" row in DEBUG whenever the running
  binary's signature has no App Group — the fastest way to tell a signing problem from a
  widget problem. Also confirm with
  `xcrun simctl get_app_container booted com.vega.sleephabit.app group.com.vega.sleephabit.app`
  — it must print a `Shared/AppGroup/...` path, and the session keys must appear in that
  path, not in the app's own `Library/Preferences`. Verified that way on iOS 27.
- On a device, the App ID needs the App Groups capability in the developer account before it
  will sign (see Docs/AppStore.md §9). The `<appex>` is embedded by the checked-in
  `Embed Foundation Extensions` phase — do not delete it.

**Opening the app from a widget button.** Three rules, one per iOS generation — miss one and
the tap silently does nothing, which is exactly how this shipped broken once:

| iOS | What the intent needs |
|---|---|
| 18–25 | `openAppWhenRun = true` |
| 26 | `supportedModes = .foreground` (`.foreground` **is** `.foreground(.immediate)`) |
| 27 | `allowedExecutionTargets = .main` **and** the intent compiled into the app target |

The last one is the trap: from iOS 27 a widget's `Button(intent:)` runs the intent in the
process named by `allowedExecutionTargets`, and an intent that exists only in the extension can
never bring the app forward. That is why `OpenSleepHabitIntent` lives in `SharedIntents/`,
which both targets compile; `StartSleepIntent` / `StopSleepIntent` stay extension-only on
purpose so Start/Stop never wake the app.

Check the built metadata — both `SleepHabit.app/` and its `PlugIns/*/Metadata.appintents/`
must carry `OpenSleepHabitIntent` with `allowedTargets => [{type = 1}]` (1 = main app,
3 = widget extension), `supportedModes => 2` and `openAppWhenRun => true`.

**…and the app half of that button.** Bringing the app forward is only half of "Add details":
the button promises a **form**. The intent writes a request into the App Group
(`SleepSessionStore.requestDetails`) and posts `SleepSessionStore.detailsRequested`;
`MainTabView` consumes it on `task`, on `scenePhase == .active` and on that notification
(the intent can run before the app has a scene, or after it is already up — the flag covers
one order, the notification the other). `SleepSessionCoordinator.handleWidgetDetailsRequest`
then imports the session *itself*, resolves the night and raises `wantsDetailsForm`; Today
presents `LogNightView` on that night, or on the times a refused session hands back. Rules:

- Import **inside** the handler, never before it. Importing first consumes the session, so
the form has no night to open — this was a real bug.
- `wantsDetailsForm` is a flag on the coordinator, not a callback: the request can arrive
while Today is off-screen, and Today reads it with `onChange(initial: true)`.
- One shot. Presenting calls `detailsFormShown()`, so a dismissed form does not reopen on the
next foreground; only another widget tap does.

**AI hand-off on Insights (an export, not a feature).** The card directly under the window row
turns the nights *that screen is showing* into a JSON brief: `AIAnalysisPrompt` filters with
`InsightEngine.filtered`, so the export can never disagree with the insight list above it.
Rules:

- Foundation only, like the pure core, and executed by `Tools/CoreCheck` — the JSON shape and
  the URL encoding are the two things that fail silently on a phone.
- The JSON is English and fixed-format (`2026-11-03`, `23:50`, `duration_h: 7.3`), encoded with
  `.sortedKeys` so the same log always produces the same text; only the sentences around it are
  localized. Never format those dates or times through `Locale.app`: a German phone would hand an
  AI "3.11.26", which reads as 11 March.
- **Keys and enum values stay English in every language** (`daily`, `sleep`, `before_bed`) — the
  brief is a schema, not copy, and the localized `how_to_read` line glosses the vocabulary
  (`morning (morgens)`, `morning (matin)`). Translating keys in passing would give two storefronts
  two incompatible formats for the same night. **Deferred (v1.0.6, decided 2026-11-04):** localized
  keys for customers who ask for them. If it is picked up, the change is `kind.rawValue`,
  `bucketCode(_:)` and the `CodingKeys` in `AIAnalysisPrompt` going through `L10n`, plus new
  factor/bucket keys in the catalog — and `AIAnalysisPromptTests`, `Tools/CoreCheck` and the
  "same log, same text" guarantee have to move with it (same nights would then export different
  JSON per language, which is the reason it is not the default).
- Deep links go through `URLComponents` (`pocketllmg://ask?text=`), never concatenation: the
  brief is multi-line, so a space must be `%20` (not `+`) and `&`, `#`, `?` escaped, or Pocket
  receives a truncated prompt.
- `openURL`'s completion handler, not `canOpenURL`, decides the App Store fallback: the latter
  needs an `LSApplicationQueriesSchemes` entry that the generated Info.plist does not carry.
- The card is free on both tiers and gated on nothing but having a night to export. It uploads
  nothing itself, and the Pocket app does not send the brief until the user presses send — the
  privacy pages say exactly that, so keep them in step if this ever changes.
- No `accessibilityIdentifier` on the card itself. An identifier on a SwiftUI container is
  inherited by its children and swallows theirs, so `insights.ai.pocketLLMG` disappears and the
  UI test fails on a card that is visibly there; identifiers belong on the buttons.

**Localization (four languages, one switch).** The app is drawn in English (US), English (UK),
German or French; `AppLanguage` is the choice, `Settings → Language` sets it, and it applies
immediately with no relaunch. How that works, and the rules that keep it working:

- **`Bundle.main`'s class is swapped once** (`Localization.install()`) for a `Bundle` subclass that
  forwards `localizedString(forKey:value:table:)` to the chosen language's `.lproj`. That is what
  makes SwiftUI's `Text("literal")` — 200+ call sites — follow the choice at all; Apple exposes no
  supported in-app language API. `Localization.apply(_:)` moves the target and is lock-protected
  because widget/timeline code can resolve strings off the main actor.
- **Views re-resolve strings only when their bodies run again**, so `SleepHabitApp` puts
  `.id(settings.language)` on the root. The tab selection lives in the `App` (`RootTab`), not in
  `MainTabView`, or a language change would bounce the user out of Settings.
- **Non-SwiftUI copy goes through `L10n`** (`L10n.string`, `L10n.format`), which reads the same
  bundle. Models and services (`FactorKind`, `TimeBucket`, `InsightWindow`, `InsightCopy`,
  `NightEntryDraft.ValidationError`, `BackupError`, `EntitlementStore` messages, `SleepClock`)
  must never return a hardcoded English sentence.
- **Sentences, not fragments.** `InsightCopy` holds a whole template per kind × metric × direction
  (20 keys): German puts the verb last and French needs the article inside the clause, so gluing
  "On nights with " + "you fell asleep later" together produces translated-software fragments.
  `FactorKind` therefore has three forms — `title` (after "with"), `displayTitle` (chip/sentence
  start), `frequencyTitle` (after "you logged") — because the three grammars disagree.
- **Counts branch in code, not in a stringsdict.** Anything that can be 1 gets an explicit
  `.one` / `.other` key pair (`wakings.one`, `today.streak.one`, `settings.nightsOnDevice.one`), so
  de/fr can inflect without a plural token and `make verify-l10n` can check the arity.
- **Dates and numbers use `Locale.app`,** never `Locale.current`: `LocalizedFormat.time/decimal/
  shortDate` and `FormatStyle.locale(.app)`. en-GB exists as its own choice precisely so British
  users get day-first dates and a 24-hour clock.
- **A view must not take display text as `String`.** `SectionCard`, `PrimaryButton`,
  `DocumentationLink`, `TimeOffsetField`, `OnboardingView.Page` and `PaywallView.Benefit` take
  `LocalizedStringKey`; a `String` parameter silently reaches `Text(String)`, which never
  localizes. Where a string is already localized (a count), wrap it once with
  `LocalizedStringKey(text)` and say why.
- **The widget is its own process.** It installs the same resolver in `SleepHabitWidgetBundle.init`,
  reads the choice from the App Group (`AppLanguage.stored(in: AppGroup.defaults)`), and compiles
  the same catalog because it lives in `Shared/`. `LanguageSectionView` calls
  `WidgetRefresh.reload()` and reschedules reminders so notification bodies are not left in the
  previous language.
- `make verify-l10n` fails on a key missing a language or a specifier mismatch; `LocalizationTests`
  pins what each language resolves to, and the UI flow `testLanguageSwitchesWithoutRelaunch`
  covers the switch itself.

**Time model.** A night stores two minute offsets from **18:00 on the previous evening**
(`SleepClock.offset(hour:minute:)`). Both bed and wake live on that one timeline, so duration
is a plain subtraction and 01:20 bedtimes need no special case. Never store "minutes after
midnight". `SleepSchedule` (Settings → Sleep schedule) only widens the two upper bounds
(`maxBedOffset(for:)` to 10 AM, `maxOffset(for:)` to 6 PM in night-shift mode); the origin and the
stored offsets never change, so a night keeps its times when the mode is switched. Every validator
and writer takes the schedule: `NightEntryDraft.validate/clamped`, `NightRepository.save`,
`SleepSessionImporter`, `MotionWakeEstimator` and `MotionWakeService`.

**Tags.** `FactorTag(kind, bucket)`; a kind may appear in several buckets per night, an
identical pair may not. Tags describe the waking day *before* the night.

**Insight gates (do not loosen without product sign-off).**

| Tier | Window | n with | n without | total nights |
|---|---|---|---|---|
| Free | 14 days (default); 7 days also selectable | ≥3 | ≥3 | ≥5 |
| Paid | 14/30/90/365/all | ≥5 | ≥5 | ≥14 |

A window shorter than `minTotal` days falls back to the free gate (`InsightGate.effective(isPro:window:)`); otherwise a paid 7-day window could never show anything.

Which window an account *opens* on is separate from what it may select: `InsightsView` keeps the
user's choice in an optional and falls back to `.month` when paid, `.freeDefault` (14 days) when
free. Do not replace that with a `@State` default, or a paid account will open on the free window
and a free account will keep a paid window it can no longer see.

Plus an effect floor: 15 min (onset/duration), 0.5 wakings, 0.3 energy points. Wording is
"correlates", never "causes" — `InsightCopy.disclaimer` must render wherever insights do.
`InsightReport.lockedCount` is computed from real paid-gate results, never guessed.

## Conventions

### Swift
- Swift 6, strict concurrency, no warnings tolerated. UI state is `@MainActor`.
- No force unwraps in app code (`PreviewData` and `#Preview` blocks are the exceptions).
- `async`/`await` only; no completion handlers, no `DispatchQueue` for ordering.
- Value types for models; `@Model` only for persisted nights; `@Observable` for
  `AppSettings` / `EntitlementStore`.
- Services that touch SwiftData/UIKit take the context/center as a parameter or use the
  environment — they must stay replaceable in tests.

### SwiftUI
- One screen per file, `#Preview` for every view you add or change.
- **Do not use Swift Charts for the comparison bars or the History trend line.** On iOS 27 a
  `BarMark` is no longer clipped to its plot, so a y-domain sitting far from zero (every onset
  and duration comparison lives around 440 minutes past 18:00) paints bars hundreds of points
  tall — straight through the card and over the tab bar — and frames, `chartPlotStyle` and
  `clipped()` all leave the overflow in place. An `AreaMark` filling to zero does the same to
  the trend line. All three are hand-drawn now (`ComparisonChart`, `SleepTrendSparkline`,
  `SleepTrendChart`), which also keeps the pixels the same across OS versions. The trend line's
  series, window and weekly aggregation live in the Foundation-only `SleepTrendSeries`, so the
  views only draw. Reintroducing Charts means re-testing this.
- **The trend chart's gestures are split on purpose.** Pinching changes one thing
  (`SleepTrendChart`'s `visible` fraction window, horizontal only, y domain fixed) and a
  one-finger drag is the crosshair that reads a night out of the line. Panning a zoomed chart
  lives on `TrendWindowStrip`, because a gesture that means two things feels broken at both.
  The callout is decoration (`accessibilityHidden`): the same details go out through the
  chart's `accessibilityValue`, which is also what the UI test asserts. Chart identifiers
  belong on the plot's a11y element, never on the chart container — an identifier on the
  container is inherited by every child and breaks the single-match query.
- Keep `body` under ~40 lines; extract subviews instead of long `@ViewBuilder` chains.
- `NavigationStack` + typed destinations; sheets use a single identifiable enum/wrapper so
  two `.sheet` modifiers never fight (see `TodayView.LogSheet`).
- Views stay dumb: no persistence, networking, or insight math in `body`.
- Use the platform HIG, SF Symbols, and system colours via `Theme`.

### Accessibility & copy
- Every control has an `accessibilityLabel`; every testable element has an
  `accessibilityIdentifier` (`feature.element.role`, e.g. `log.factor.caffeine`).
- Support Dynamic Type (no fixed font sizes) and light/dark. Never claim a layout looks
  right without a build or a rendered preview.
- Widget view: one state per `SleepSessionState`, `@Environment(\.widgetFamily)` for the
  small/medium layout difference, `.containerBackground(for: .widget)` (a widget without it
  renders as an error), and live elapsed time via `Text(timerInterval:)` instead of timeline
  reloads. Buttons are `Button(intent:)`; a two-word title needs `lineLimit(1)` or it wraps.
- No hardcoded user-facing strings in new code. In a view use SwiftUI literals (they are
  `LocalizedStringKey`s); anywhere else use `L10n.string` / `L10n.format`. Add `de`, `fr` and
  `en-GB` for every new key and run `make verify-l10n` — the catalog is
  `Shared/Localizable.xcstrings`, not a per-target file.
- New copy that contains a count almost always needs a singular form: add an explicit `.one`
  key rather than interpolating a number into a plural noun.

### Testing
- **Swift Testing** (`@Test`, `#expect`, `@Suite`) for unit tests; XCTest only for UI tests.
  Suites that assert English wording call `TestSupport.pinEnglishLanguage()` in `init()`, because
  the app container may be left in German from a screenshot run; `LocalizationTests` covers the
  three other languages through `Localization.resourceBundle(for:)`, which does not move the
  process-global choice.
- Test behaviour through public interfaces. The engine's gates, floors, ranking, timing
  contrast, frequency, backup interop and demo fixture all have suites — extend them, don't
  duplicate fixtures (use `TestSupport`).
- `Tools/CoreCheck/main.swift` mirrors the core suites so it can run without a simulator.
  When you change engine behaviour, update **both** the suite and the harness.
- The widget's hand-off has four layers of coverage and each has its place:
  `SleepSessionStoreTests` (Swift Testing, per-test `UserDefaults` suite), `Tools/StoreCheck`
  (import outcomes against a real in-memory `ModelContainer`), the UI flows
  `testWidgetNightCanBeStoppedFromToday`, `testWidgetAddDetailsOpensTheForm` and
  `testShortWidgetNightIsExplainedAndHandedBack` (driven by `-sleepSessionInProgress`,
  `-sleepSessionRecorded` and `-widgetDetailsRequest`), and `xcode_render_preview`
  on `SleepSessionWidget.swift` plus Today's "widget night refused" preview. What none of them
  cover is the widget's own button taps — those need `make build-signed` and a human. The
  *Add details* route is covered only up to the request the intent would have written: the
  tap itself, and whether iOS honours `allowedExecutionTargets`, still need a device.

## Product decisions (locked)

- Manual entry only, plus one opt-in motion shortcut: a forgotten widget Stop can be filled in
  with a wake time inferred from iPhone motion history, but the form must still be saved by the
  user. No HealthKit, no account, no server, no analytics, no ads. See "Motion wake suggestion".
- **Shift patterns (v1.2).** Only three presets ship: Continental 8 h (European default, four crews, fast forward rotation) and, for 12 h work, 4-on-4-off (simplest) or Panama 2-2-3 (even rhythm). The seven shift types and eight rotations stay closed until these three are proven. v1.2 records sleep manually: a chosen Shift pattern is copied into a new night's note as an editable prefix so later reads show the shift in force; Settings → Sleep schedule defaults to Auto, which infers night shift once from a Start between 06:00 and 10:59; an explicit Standard/Night shift choice is a durable override that disables inference until Auto is chosen again. A manually started rest of at least four hours is the main sleep; a shorter one is offered as a nap card with a Nap note. The user confirms every time; the pattern creates no rotation calendar.
- **Nap vs main sleep (v1.2.1).** A nap is a supplement to the main sleep and always needs a manual Start **and** a manual Stop; motion never starts or stops it, and walking after a short rest does not auto-stop the session. A `SleepSessionImporter` outcome of 1–4 hours is offered as a nap form; under an hour is still refused. Motion is only used for a main sleep: a stationary stretch anchored near Start lasting at least four hours, followed by sustained movement, produces a wake *candidate* when the app is next opened. No background wake, and the user confirms every write.
- **Night shift mode** is a free, per-device choice that widens the log form and the motion check to daytime sleep; it is not a purchase benefit. Brief screen touches followed by renewed stillness are ignored; sustained movement after the rest period is the wake signal. The daily reminder time is left to the user.
- **Motion wake suggestion (opt-in, foreground only).** `Shared/MotionWakeEstimator` is a pure
  Foundation rule: a stationary stretch anchored near Start, lasting at least four hours and
  followed by movement, yields a *candidate*. `MotionWakeService` (app target) only queries
  `CMMotionActivityManager` history while the app is active — CoreMotion does not wake third-party
  apps in the background, and there is no public "screen on / picked up" event — so a suggestion
  can only appear when the app is opened. The switch lives in Settings and requests Motion & Fitness
  access when first turned on. `SleepSessionCoordinator` checks both a still-running session and one
  that was stopped but not yet imported: a Stop at least 15 minutes later than the motion candidate is
  corrected in the form instead of being filed as the wake time. The session is marked handled so the
  importer cannot save a 16-hour cap underneath it, and `TodayView` opens the candidate in
  `LogNightView(draft:)`; `LogNightView`'s save closure calls `finishMotionWake()` so no second night
  is imported. The widget's own Start/Stop is unchanged.
  Never present the estimate as measured data, never write it without the form, and keep the pure
  estimator mirrored in `Tools/CoreCheck`.
- Logging and history records are free forever; the paid tier unlocks the longer insight
  windows (30 / 90 / 365 days and all-time) — the full ranked list for a window is visible on
  both tiers, so never market "the full list" as a paid feature. The History trend chart
  (`SleepTrendView`: duration / bedtime / wakings / energy over 30 / 90 / 365 days or all time)
  is **free on both tiers**: it only redraws nights the user already logged, and what the
  purchase buys is the comparison between tagged and untagged nights. Product:
  `com.vega.sleephabit.app.lifetime`, non-consumable,
  $4.99 / ¥38, App Store Connect display name "Life Member"
  (StoreKit IDs must match `EntitlementStore.productID`).
- The unlock is cached in `UserDefaults` and the reconciliation is one-sided: an empty
  `Transaction.currentEntitlements` list is not evidence of non-purchase (offline, fresh
  install, wiped local StoreKit test store), so only a transaction StoreKit reports as
  revoked may downgrade. Never make the paywall reappear because a scan came back empty.
- Four languages, chosen **inside** the app (Settings → Language) rather than through iOS's
  per-app language setting, and applied without a relaunch. English (UK) is a separate choice
  from English because the region, not the spelling, is what changes. The widget follows the
  app. **The switch is free on both tiers** — it is one stored `UserDefaults` value, never an
  entitlement, so it must not appear among the purchase benefits in the app, the ASC listing or
  a release note. Copy is written for the language, not translated fragment by fragment — see
  "Localization" above before touching a sentence.
- Local storage with JSON export/import as the only backup path.
- One daily local reminder (default 08:30), scheduled as 7 one-shot requests and skipped for
  nights already logged — do not switch back to a repeating trigger.
- The bedtime widget is a start/stop shortcut only: Home Screen (small + medium), no Lock
  Screen accessory, no Control Center control, no Live Activity, no widget configuration
  intent. It is free (it only writes timestamps) and it must never invent a night the user
  did not log — see "Bedtime widget" above.
- The Insights AI card is an export shortcut with exactly two destinations that belong to us
  (Pocket LLM, Pocket LLMG) plus the clipboard. There is no API key, no model inside this app
  and no server: the app writes a URL or the pasteboard and nothing else. Adding a third
  assistant means adding it to `AIAssistant`, not adding a network call. It is on-device
  end to end: the brief is handed to another app on the same iPhone (or the pasteboard), both
  Pocket apps answer locally, and SleepHabit makes no network request of its own — that is what
  `index.html` §4 and the support FAQ promise, so keep the wording in step.
- Deferred, not v1: localized JSON keys in the AI brief (see the AI hand-off rules above). Revisit
  only when a customer asks; the current contract is an English schema plus a localized
  `how_to_read` line.
- Out of scope for v1: interaction analysis (alcohol × stress), custom tags, dose fields,
  Live Activities, Lock Screen / Control Center / Watch entries, iCloud sync, statistics
  beyond the sample gate + effect floor. The trend chart stops at a line: pinch zooms the
  date axis and a press-drag reads one night out of it, but there is no average or smoothing
  overlay, no trend line (regression) and no export.

## Working agreement

- Read the surrounding code first; match the existing style.
- Keep changes scoped; call out unrelated problems instead of silently fixing them.
- Do not add dependencies, change the bundle ID, or alter the purchase product ID without
  asking.
- If this file disagrees with the code, trust the code and fix this file.
