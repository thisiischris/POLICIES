# Privacy Policy

**Last updated:** January 2, 2027

Staqqed is a personal credit card wallet app. This page explains how your information is handled when you use it.

---

## The short version

**We never see your card data.** Everything you enter, from card details to balances and rewards, is stored on your device. On iPhone, a backup copy is also saved to your own iCloud Drive unless you turn that off (see "iCloud Backup" below), and if you turn on calendar sync, your payment due dates are added to your own calendar. There are no accounts to create, and Staqqed has no servers that receive your card data.

Beyond that, the app goes online to process and verify optional Staqqed Pro purchases, handled by Apple and our payments provider, RevenueCat (see "In-app purchases" below), to check for app updates through Expo, and to send performance and crash diagnostics to Expo Observe (see "Internet access" below). None of these involve your card data.

---

## What you enter

When you add a card, you might fill in things like:

- The card name, bank, and network
- Your credit limit and current balance
- APR, annual fee, and dates such as payment due, statement closing and account opening
- Rewards rates and categories
- Sign-up bonus details
- Perks, credits, and points balances
- Payments and purchases you log
- Notes and security questions
- The last four digits or expiration date (optional)

All of this is stored on your device. The app makes copies outside itself only in your own accounts: the iCloud backup, and the due date calendar if you turn it on. Both are described below.

---

## Where it's stored

Your card data is saved in your phone's private local storage (AsyncStorage), which other apps can't read. That includes a history of your balances and utilization, your payoff plan settings, cards you started adding but didn't finish, and your app settings. The app also keeps its latest backup and up to 10 dated ones on your phone, so a card you deleted can remain in those until newer ones replace them.

**Notes and security questions** are kept separately, encrypted in your phone's keychain (iOS Keychain / Android Keystore). They are never included in iCloud backups or exported files. A card's notes are deleted when you delete the card. Security questions stay until you remove them.

You can remove your cards from within the app at any time. If you delete the app, the card data stored in it is deleted too, but these can stay:

- a backup in your iCloud Drive
- notes and security questions in your phone's keychain
- the "Staqqed due dates" calendar, if you turned on calendar sync

Delete those first if you don't want them kept.

---

## iCloud Backup

On iPhone, if you're signed in to iCloud with iCloud Drive available, Staqqed automatically saves a copy of your card data to your iCloud Drive after you make changes. It's there so you can restore your cards if you lose or replace your phone.

- **It's on by default.** You can turn it off anytime with the iCloud Backup switch in the app's backup settings. Turning it off stops new copies but doesn't delete the one already saved.
- **What's included:** your cards and the details you entered for them, including the last four digits, expiration date and logged payments if you added them. Notes, security questions, your balance history, payoff settings and display settings are not included.
- **Where it goes:** your own iCloud account. Staqqed has no access to it. Apple stores it under [Apple's privacy policy](https://www.apple.com/legal/privacy/).
- **How to delete it:** open the Files app, go to iCloud Drive › Staqqed, and delete "Staqqed Backup.json". Restoring cards or setting up Staqqed on a new phone can leave an earlier backup there as a separate dated file, so delete those too. Turn the switch off first, or the app will save a new copy.

---

## Calendar

If you choose to add due dates to your calendar, Staqqed creates a calendar called "Staqqed due dates" with each card's name and payment due date, up to six months ahead. If your calendar syncs with iCloud, Google, or another account, those events sync there too. Turning the option off deletes that calendar.

---

## Widgets

If you add a Staqqed widget, it can show card names, due dates, and amounts on your Home Screen or Lock Screen. Hiding balances in the app hides the amounts there, but not the card names.

---

## Internet access

Staqqed's core wallet features work offline — you can add, edit, and view cards without a connection. There are no ads and no tracking.

The app uses the internet for four things:

- **iCloud Backup** (see above), if it's on
- **Staqqed Pro** (see below), to process purchases and verify your entitlement
- **App updates**, which are checked for and downloaded through Expo. No card data is included. See [Expo's privacy policy](https://expo.dev/privacy).
- **Performance and crash diagnostics**, sent to Expo Observe, a service run by Expo. This covers how long the app takes to start and to load each screen, the names of the screens you open, error and crash reports, your device model, OS version, and language, the app version, a random ID for this install of the app, battery, network, and thermal state at startup, and the web address of the slowest server the app contacted. Like any connection, it also shares your IP address, which Expo uses to work out your country. Your card data and card IDs are not included. Expo keeps this data for about 90 days, doesn't use it for advertising, and doesn't link it to your identity.

---

## In-app purchases

Staqqed offers an optional upgrade, **Staqqed Pro**, that unlocks unlimited cards, the payoff plan and calculator, promo APR tracking, the annual fee review, file export, and more reminders. iCloud Backup is free. You can get it in one of three ways:

- **Monthly** — a subscription that renews every month
- **Annual** — a subscription that renews every year
- **Lifetime** — a one-time purchase with no recurring charge

Current prices are shown in the app before you buy. Subscriptions renew automatically unless you cancel at least 24 hours before the current period ends. You can manage or cancel a subscription anytime in your App Store account settings.

Purchases are processed by the App Store and managed using **RevenueCat**, a third-party subscription/purchase platform. When you make or restore a purchase, or a subscription renews, RevenueCat receives an anonymous device/purchase identifier and your transaction receipt from Apple in order to verify and store your entitlement status. RevenueCat does not receive any of your card data — it only ever sees purchase-related information. See [RevenueCat's privacy policy](https://www.revenuecat.com/privacy) for details on how they handle that data.

If you never purchase Staqqed Pro, this SDK still initializes on launch to check whether you already own it (e.g. after reinstalling), which involves a network request to RevenueCat with the same anonymous device identifier — no card data is ever included.

---

## Face ID / biometric balance lock

Staqqed lets you hide balances and limits with one tap, and use Face ID, Touch ID, or your passcode to reveal them again. If your phone has none of these set up, they are shown without a check. This authentication happens entirely on-device through Apple/Android's system frameworks — Staqqed never receives, stores, or transmits your biometric data.

---

## Reminders and notifications

You can turn on reminders for due dates, a weekly check-in, and credits and perks. Staqqed Pro adds reminders for promo APR endings, annual fees, milestones, rotating categories, and a monthly payoff check-in. These notifications are scheduled and delivered entirely on your device using local (not push) notifications — nothing is sent to a server to generate or trigger them.

---

## Importing from a spreadsheet

When you import cards from an Excel or CSV file, the file is read directly on your device. Nothing in that file is sent to any server.

---

## Children

Staqqed is not intended for children under 13 and does not knowingly collect information from anyone in that age group.

---

## Changes to this policy

If anything here changes, we'll update the "Last updated" date at the top of this page.

---

## Questions?

Reach out anytime at **staqqed@signatureapps.app**.

---

[Readme](https://www.signatureapps.app/staqqed-readme)
