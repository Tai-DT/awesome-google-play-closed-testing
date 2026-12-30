# Awesome Google Play Closed Testing & App Store Publishing 🚀

[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com)
[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Verified on Real Devices](https://img.shields.io/badge/Testing-Real_Devices-success.svg)](#)

A curated collection of resources, guidelines, checklists, and field-tested troubleshooting guides for **Google Play Console's 12 testers / 14 days closed testing requirement**, **2026–2027 Play Console technical deadlines**, and **Apple App Store Connect review approvals**.

> *Disclosure: This repository is maintained by [TE2SR](https://te2sr.com), an independent mobile app testing and store publishing team.*

---

## 📖 Table of Contents
- [Free Interactive Developer Tools](#️-free-interactive-developer-tools-100-in-browser)
- [Google Play Closed Testing Policy](#google-play-closed-testing-policy)
  - [The Core Requirements](#the-core-requirements)
  - [The 14-Day Timeline Trap](#the-14-day-timeline-trap)
  - [Why Emulators Get Accounts Banned](#why-emulators-get-accounts-banned)
- [Production Access Questionnaire Guide](#production-access-questionnaire-guide)
- [Troubleshooting & 2026–2027 Deadlines](#troubleshooting--20262027-deadlines)
- [Apple App Store Publishing Playbook](#apple-app-store-publishing-playbook)
- [Community & Testing Services](#community--testing-services)
- [Official Documentation & Tools](#official-documentation--tools)

---

## 🛠️ Free Interactive Developer Tools (100% In-Browser)

* [Play Store, Foldable (April 2027) & App Store Screenshot Validator](https://te2sr.com/tools/play-store-screenshot-checker) ([Tiếng Việt](https://te2sr.com/vi/tools/play-store-screenshot-checker) · [日本語](https://te2sr.com/ja/tools/play-store-screenshot-checker) · [한국어](https://te2sr.com/ko/tools/play-store-screenshot-checker) · [Deutsch](https://te2sr.com/de/tools/play-store-screenshot-checker) · [Français](https://te2sr.com/fr/tools/play-store-screenshot-checker) · [Español](https://te2sr.com/es/tools/play-store-screenshot-checker) · [Português](https://te2sr.com/pt/tools/play-store-screenshot-checker) · [Türkçe](https://te2sr.com/tr/tools/play-store-screenshot-checker) · [Bahasa Indonesia](https://te2sr.com/id/tools/play-store-screenshot-checker) · [繁體中文](https://te2sr.com/zh-tw/tools/play-store-screenshot-checker)) — Drop PNG/JPEG files locally to verify Google Play 320–3840 px & ≤2.3:1 limits, track the 3 mandatory April 2027 foldable ratios (`1:1`, `4:3`, `10:16`), check exact Apple iPhone/iPad pixels, and strip alpha transparency in 1 click.
* [Google Play 14-Day Closed Testing Calculator & Production Questionnaire Builder](https://te2sr.com/tools/production-questionnaire-builder) ([Tiếng Việt](https://te2sr.com/vi/tools/production-questionnaire-builder)) — Calculate your exact Day-14 unlock date (+24h UTC margin), generate structured English drafts for Google Play's 3-part Production Access Questionnaire, and lint *"More testing required"* red flags.
* [TE2SR Public Read-Only MCP Server & Embeddable Release Badges](https://te2sr.com/tools/mcp-server) ([Tiếng Việt](https://te2sr.com/vi/tools/mcp-server) · [GitHub](https://github.com/Tai-DT/te2sr-play-store-mcp) · [skills.sh](https://www.skills.sh/Tai-DT/te2sr-play-store-mcp/te2sr-store-release) · Official MCP Registry `com.te2sr/play-store-release`) — Zero-auth Streamable HTTP MCP server (`https://te2sr.com/mcp`) exposing 14-day closed testing math, April 2027 foldable screenshot validation, Production Questionnaire linting, and release guide search to Claude, Cursor, and VS Code.

---

## 📱 Google Play Closed Testing Policy

Starting November 2023 (and updated in **December 2024** to reduce the minimum tester count from 20 to 12), Google requires new personal developer accounts to run a mandatory closed test before applying for production access.

### The Core Requirements
1. **Closed Track Only:** Must be published to the **Closed Testing** track (Internal and Open tracks do NOT count).
2. **At Least 12 Opted-in Testers:** Testers must accept the web or Android opt-in link. Merely adding email addresses to an email list does not count.
3. **14 Continuous Days + Real Engagement:** Active opted-in count must remain >= 12 across 14 consecutive days, with genuine tester usage.

### The 14-Day Timeline Trap
> ⚠️ **Crucial:** The 14-day clock does **NOT** start when you upload your build!
>
> 1. Day 1: You upload the AAB build to Closed Testing.
> 2. Day 3: Google reviews and approves the closed test release.
> 3. Day 4: Your 12th tester opts in through the test link.
> 4. **Day 4:** The 14-day countdown *actually* begins.

Read the full breakdown: [Google Play 12 Testers, 14 Days Rule Explained](https://te2sr.com/blog/google-play-12-testers-14-days) and [Why 12 Opted-In Testers Alone Is Not Enough](https://te2sr.com/blog/google-play-closed-testing-engagement-not-just-opt-in).

### Why Emulators Get Accounts Banned
Google Play Services evaluates device and behavior signals including:
* Hardware sensor telemetry (accelerometer, gyroscope, battery charge/discharge cycles).
* Play Integrity API attestation on OEM-certified physical devices.
* Account history and residential vs. datacenter IP patterns.

Using emulators or click/bot farms risks silent exclusions, production rejection, or account termination under **Section 8.3 of the Developer Distribution Agreement**. Always test on physical hardware.

See technical comparison: [Real Devices vs. Emulators in Google Play Testing](https://te2sr.com/blog/google-play-closed-testing-real-devices-vs-emulators).

---

## 📝 Production Access Questionnaire Guide

Once the 14 continuous days finish, Play Console asks a **3-part Production Access Questionnaire** (About your closed test, About your app/game, and Production readiness):

* **Tester Recruitment & Engagement:** Explain how you recruited testers, whether they used core features, and how you collected feedback.
* **Feedback & Concrete Changes:** Reference specific crashes, UI fixes, or performance adjustments you shipped in an updated build during the 14-day test.
* **Production Readiness:** Explain how you verified stability before applying.

Full answer structure & examples: [Google Play Production Questionnaire Answers Template](https://te2sr.com/blog/google-play-production-questionnaire-answers-template).

---

## 🔧 Troubleshooting & 2026–2027 Deadlines

### Upcoming Google Play Mandatory Deadlines
- [Google Play 16 KB Page Size Requirement (Feb 1, 2027): How to Check and Fix](https://te2sr.com/blog/google-play-16-kb-page-size-error)
- [Google Play Target API 36 / Android 16 Deadline (Aug 31, 2026)](https://te2sr.com/blog/google-play-target-api-36-android-16-requirements)
- [Google Play Foldable Screenshots & Adaptive Rules (April 2027)](https://te2sr.com/blog/google-play-foldable-screenshots-requirement-2027)

### Publishing, Cost & 12-Tester Strategy Guides
- [How to Publish an Android App on Google Play (2026 Step-by-Step Guide)](https://te2sr.com/blog/how-to-publish-android-app-google-play-step-by-step)
- [Cost to Publish an App on Google Play & App Store (2026): Fees & Hidden Costs](https://te2sr.com/blog/cost-to-publish-app-google-play-app-store)
- [How to Get 12 Testers for Google Play: Free Swaps vs Paid Services (2026)](https://te2sr.com/blog/how-to-get-12-testers-google-play-free-vs-paid)

### Common Rejection & Build Errors
- ["More Testing Required" on Google Play: What to Do](https://te2sr.com/blog/google-play-more-testing-required)
- [Release Build Crashes with R8: WorkDatabase_Impl Error](https://te2sr.com/blog/r8-workdatabase-impl-crash-release-build)
- [Testers See "Item Not Found" on Google Play Closed Test Link](https://te2sr.com/blog/google-play-testers-item-not-found)
- [Google Play Data Safety Form: Why Apps Get Rejected](https://te2sr.com/blog/google-play-data-safety-form)
- [Personal vs. Organization Google Play Developer Account](https://te2sr.com/blog/google-play-personal-vs-organization-account)
- [ITMS-91053 Missing API Declaration (PrivacyInfo.xcprivacy) on App Store](https://te2sr.com/blog/itms-91053-missing-api-declaration)
- [Flutter & React Native on Google Play Closed Testing: Build & Release Checklist](https://te2sr.com/blog/flutter-react-native-google-play-closed-testing)
- [Google Play Account Deletion Policy: In-App & Web URL Checklist](https://te2sr.com/blog/google-play-account-deletion-policy-checklist)
- [How to Get 5-Star App Reviews Safely (In-App Review API & Policy Rules)](https://te2sr.com/blog/how-to-get-5-star-app-reviews-safely)
- [Android App & Game Performance Testing Checklist (FPS, ANR, Memory)](https://te2sr.com/blog/android-app-game-performance-testing-fps-anr-memory)

---

## 🍏 Apple App Store Publishing Playbook

Apple reviews every app manually against the App Store Review Guidelines:

* **Guideline 2.1 (App Completeness):** Provide working demo credentials and ensure backend endpoints work from US review networks.
* **Guideline 4.0 (Minimum Functionality):** Avoid thin WebView wrappers without native mobile functionality.
* **Guideline 5.1.1 (Data Privacy):** Include in-app account deletion when account creation is offered, and ship a valid `PrivacyInfo.xcprivacy` manifest.

References: [App Store Submission Checklist](https://te2sr.com/blog/app-store-submission-checklist-first-ios-app) · [TestFlight iOS Beta Testing Guide](https://te2sr.com/blog/testflight-ios-beta-testing-guide) · [How to Fix App Store Guidelines 4.0, 2.1, and 5.1.1](https://te2sr.com/blog/app-store-review-guidelines-common-rejections-fix).

---

## 🤝 Community & Testing Services

### Testing Platforms
* [TE2SR](https://te2sr.com/services/testing) *(maintainer)* — 12 real testers on physical Android devices for 14 continuous days (Basic $15 upfront; Standard $25 & Done-for-you $39 with 50% kickoff / 50% post-approval split and free re-run coverage). Available in [English](https://te2sr.com/services/testing), [Tiếng Việt](https://te2sr.com/vi/services/testing), [日本語](https://te2sr.com/ja/services/testing), [Español](https://te2sr.com/es/services/testing), [Français](https://te2sr.com/fr/services/testing), [한국어](https://te2sr.com/ko/services/testing), [Deutsch](https://te2sr.com/de/services/testing), [Português](https://te2sr.com/pt/services/testing), [Bahasa Indonesia](https://te2sr.com/id/services/testing), [Türkçe](https://te2sr.com/tr/services/testing), [繁體中文](https://te2sr.com/zh-tw/services/testing), [Italiano](https://te2sr.com/it/services/testing), [Polski](https://te2sr.com/pl/services/testing), [ไทย](https://te2sr.com/th/services/testing), [العربية](https://te2sr.com/ar/services/testing), [Nederlands](https://te2sr.com/nl/services/testing), [हिन्दी](https://te2sr.com/hi/services/testing), [Українська](https://te2sr.com/uk/services/testing), and [Bahasa Melayu](https://te2sr.com/ms/services/testing).
* [TestFi](https://testfi.app) — Closed testing management platform.

### Developer Communities
* [Reddit: r/AndroidClosedTesting](https://www.reddit.com/r/AndroidClosedTesting/) — Active developer community for mutual testing.
* [Reddit: r/androiddev](https://www.reddit.com/r/androiddev/) — General Android engineering discussions.
* [Reddit: r/FlutterDev](https://www.reddit.com/r/FlutterDev/) — Cross-platform Flutter mobile development.

---

## 📚 Official Documentation & Tools
* [Google Play Console Help: App Testing Requirements for New Personal Accounts](https://support.google.com/googleplay/android-developer/answer/14151465)
* [Android Developers: Support 16 KB Page Sizes](https://developer.android.com/guide/practices/page-sizes)
* [Apple App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
* [Play Integrity API Documentation](https://developer.android.com/google/play/integrity)

---

## 📄 License
This project is open-source under the [MIT License](LICENSE).
