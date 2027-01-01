# Privacy Policy

**Effective Date: January 1, 2027**

Factor Feed does not require a user account. Most preferences and cached data stay on your device; uninstalling the App removes that local data. If you enabled push notifications, we also stored a device push token and alert preferences on our servers so delivery could work (versions of the App before 1.2.0 send alert preferences even if alerts are off, and we no longer save those) — turn off Notification Alerts in Settings (or revoke system notification permission) to stop using that token, and email factorfeed@signatureapps.app or use Contact in Settings if you want confirmation of server-side deletion beyond uninstall.

## Introduction

This Privacy Policy describes how Factor Feed ("we," "us," or "our") handles information when you use the Factor Feed mobile application (the "App"). Factor Feed is a client for economic and market information; your preferences and cached data are stored primarily on your device.

By using the App, you acknowledge this Policy. If you do not agree, please discontinue use of the App.

## What we do not do

The App does not require you to create a user account. We do not collect your name, email address, or similar profile information through a sign-in flow for use in our own customer database.

The production App does not include third-party advertising SDKs, cross-app behavioral tracking, or sale of personal information for targeted advertising. The exceptions are RevenueCat, which processes optional Factor Feed Pro subscription/purchase status (see "Subscriptions (Factor Feed Pro)" below) and Expo's EAS Observe, which processes app performance and error data (see "Analytics and diagnostics" below).

## Information stored on your device

The App persists data locally using the platform’s AsyncStorage (and similar mechanisms) so that your experience works offline-first and restarts quickly. Categories of locally stored information include:

- **Appearance:** which of the two chart looks you use.
- **Your lists:** which indicators you track, the order of your sections, which ones you hide, sections you create, the Treasury yields you pick, and optional notes you attach to indicators.
- **Optional questions about you:** if you choose to answer them, what you own, whether you rent or own your home, whether you plan to buy one and whether you carry a card balance. These answers are stored only on your device; the App never sends them to us or anyone else.
- **Charts:** the charts you save in the Terminal.
- **Alerts:** which alerts and badges are on, your threshold alerts and quiet hours, and the alerts waiting for your next summary.
- **Places, feed and search:** pinned U.S. states, the news sources you choose, the time of the newest story you have seen, and the search results you opened recently.
- **Cached responses:** the App uses TanStack Query with a persisted cache (macro and market payloads you have already fetched) so charts and figures can render from the last known good data. Cache entries are bounded by age and version as configured in the App. The App also keeps whether you have Pro, a random identifier for notifications, the last notification you opened, and the last values you saw, so it can mark what is new.

This locally stored information resides on your device unless you copy it elsewhere. Uninstalling the App or clearing the App’s storage (where the operating system allows) generally deletes this data.

## Network requests and servers

When you use live or refreshed data, the App makes HTTPS requests to our configured backend endpoints. In production, consolidated market and macro series are requested from our backend API, which runs on Cloudflare Workers, using the App’s publishable API key in request headers where required by the gateway. Those requests identify the data resources being fetched (for example, FRED series identifiers or structured resource IDs), not your personal identity.

Our backend API and related server-side logic may call upstream public and commercial data providers (such as FRED, U.S. Treasury, Census, BLS-related releases, World Bank, NY Fed, Alternative.me for crypto sentiment indices, RapidAPI-hosted indices where we have configured access, and similar sources listed in the App’s Data Sources disclosure) to assemble responses. Those providers receive requests from our infrastructure under their own terms and privacy policies. Some requests go straight from your device instead: news feeds and story photos come from their publishers (such as CNBC, Politico, NPR and U.S. government agencies), state migration figures can come from the U.S. Census Bureau when our backend has none, and Expo’s update service is asked for new versions of the App, with a random identifier for the installation. Those services receive technical metadata such as your IP address.

Standard web servers and cloud platforms may automatically process technical metadata such as IP address, TLS information, timestamps, and request size. We use this category of information only in the ordinary course of operating and securing the service, not to build individual marketing profiles about you.

## Notifications

When you turn on Notification Alerts (or leave granular alert types enabled) and grant the operating system’s notification permission, the App obtains an Expo push token and sends it, together with a random install identifier, your platform, the App version, whether you have Factor Feed Pro and your alert settings (which alerts are on, the indicators and limits of your threshold alerts, and your quiet hours), to our backend API on Cloudflare Workers using the same publishable API key as other API calls. Versions of the App before 1.2.0 also send the look and the light or dark theme you use. Versions of the App before 1.2.0 send these details each time you open it, even if alerts are off, but without the push token. If alerts are off, we save only the random install identifier, that alerts are off, and the dates we first and last saved that record. Tokens are stored in our database only so we can deliver the notifications you asked for. If you have Factor Feed Pro, the App also sends your RevenueCat app user identifier so our backend can confirm your subscription with RevenueCat; we store only whether you have Pro, not that identifier. When a number passes one of your threshold alerts, the App tells our backend too, which checks it against your limits and sends the alert, or holds it until your quiet hours end. So that nothing is sent twice, our backend keeps a record for your device of each notification it handles, sent or not: what it is about (such as a number or a release) and its date, whether it waits for your quiet hours to end, when we made the record and last tried to send it, how many times we tried, and whether Expo accepted it. It deletes the notification’s text once it is sent or given up on, about a day later at most. It deletes the record 7 days after its last change (400 days for a threshold alert), or when it deletes the record of your device. We keep the records of alerts we already sent or gave up on for that time even if you turn alerts off, because they stop the same alert from being sent again.

Push delivery is relayed through Expo’s push notification service, which in turn uses Apple (APNs) on iOS and Google (FCM) on Android. Expo and those providers process technical identifiers needed to deliver messages; see their respective privacy notices for details.

If you turn off Notification Alerts, the App tells our server. We then delete your push token, your alert settings, the other details listed above and any alerts still waiting to be sent. We keep only the random install identifier, that alerts are off, the dates we first and last saved this, and the records of alerts we already sent or gave up on. While alerts are on, we keep the record of a device until Expo reports that it no longer receives notifications, or until you ask us to delete it. Once alerts are off, we keep what is left until you ask us to delete it, but we still delete the records of alerts after the times given above. You can withdraw consent at any time using the toggles in Settings or by revoking notification permission in the system settings for Factor Feed. Uninstalling the App removes local preferences; you may request deletion of server-side push rows by emailing factorfeed@signatureapps.app or via Contact in Settings if you need confirmation beyond uninstall.

## Subscriptions (Factor Feed Pro)

Factor Feed is free to use; an optional auto-renewing subscription, Factor Feed Pro, unlocks additional features. Purchases are processed by Apple's App Store and by [RevenueCat](https://www.revenuecat.com/privacy), which we use to validate receipts and manage subscription entitlement status. RevenueCat receives a device/app identifier and your purchase/subscription state; it does not receive your name, email, or payment card details, which are handled entirely by Apple. We do not sell or share this data with advertisers. See RevenueCat's own privacy policy for how it processes this information. You can view or cancel your subscription at any time in iOS Settings → your name → Subscriptions.

## Links and embedded browsing

Where the App opens external web pages (for example, news or feed links), those pages are opened in the system browser or an in-app browser session provided by the platform. Those sites are governed by their own privacy policies, not this Policy.

## Analytics and diagnostics

The App uses EAS Observe, a performance monitoring service from Expo (650 Industries, Inc.), so we can find slow launches, slow screens and app errors. The App does not include behavioral analytics or advertising SDKs, and we do not use this data to build a profile of you, for advertising, or to track you across other apps.

When you use the App, EAS Observe collects the following and sends it to Expo:

- **Performance timings:** how long the App takes to launch, to draw its first screen and to become usable, overall and for each screen you open, with that screen’s name and its on-screen selection (for example, which indicator or U.S. state is open).
- **App errors:** errors in the App’s code that it does not handle and crash reports from the operating system, with the error message and where in the code it happened.
- **Device and network conditions:** app version, device model, operating system version, device language, memory use, how smoothly the screen draws, battery level and charging state, low-power and thermal state, connection type (such as Wi-Fi or cellular), and summary counts and timings of the network requests made during launch, including the host name of the slowest one.
- **A random install identifier:** created when the App is installed, used to group events from the same installation. It changes if you reinstall the App and is not linked to your name, email address, or Apple or Google account.

Expo processes this data under its own privacy policy.

## Children’s privacy

The App is a general-audience financial information tool and is not directed at children under 13 (or the minimum age required in your jurisdiction). We do not knowingly collect personal information from children for targeted purposes. If you believe a child has provided personal information in a context we control, contact us at factorfeed@signatureapps.app or through Contact in Settings.

## International users

If you access the App from outside the United States, your information may be processed in the United States or other countries where our service providers operate. Those countries may have data protection laws that differ from those in your country.

## Your choices and retention

You may adjust many data-related behaviors inside the App (for example, which indicators to track, your sections, and your alerts) through Settings and related screens. Clearing cached queries or uninstalling the App removes locally persisted caches subject to operating-system behavior.

Our hosting providers may retain standard server and security logs in accordance with their own retention policies. We do not use those logs to build or maintain a personal profile of you within the App.

## Security

We use industry-standard transport security (HTTPS) for network calls. API keys that ship in the client are publishable keys scoped to our data proxy, not privileged database credentials. You should still treat your device as sensitive: anyone with access to an unlocked device may see cached economic data and preferences stored by the App.

## Changes to this Policy

We may update this Privacy Policy from time to time to reflect changes in the App, legal requirements, or data practices. When we make material changes, we will revise the Effective Date at the top of this Privacy Policy (currently January 1, 2027). Continued use of the App after an update constitutes acceptance of the revised Policy where permitted by law.

## Contact

For privacy questions or requests regarding this Policy, email factorfeed@signatureapps.app or use Contact in the App’s Settings.

---

[Readme](https://www.signatureapps.app/factor-feed-readme)

© 2026 Factor Feed. All rights reserved.
