# Privacy Policy

_Last updated: 2026-12-22_

Dryveway is a vehicle maintenance tracker that keeps your data on your device and in your own backups. This policy explains what data the app uses, when anything leaves your device, and your choices. Backup details below apply to version 1.1.3 and later.

## Data storage

Everything you enter — vehicles, mileage, VIN, license plate, service history, notes, costs, and settings — is stored on your device, along with any photos and documents you attach. If backup is on, a copy is also kept in your own iCloud or Google account, as described below. Dryveway has no user accounts, and apart from the questions you choose to ask the mechanic (see below), nothing from your garage reaches our server, so we (the developers) have no access to it.

## Photos and camera

Dryveway opens your photo library or camera only when you tap to add an image: a vehicle photo, a receipt, a document, or a photo for the mechanic. The photos are stored with your other vehicle data and included in the backups described below. They are never sent to us, except a photo you attach to a mechanic question (see below).

## Receipt scanning

Scanning a receipt reads its text on your device. The photo and its text aren't sent anywhere.

## Location

When you log or edit a service, you can have Dryveway fill in the service location. This uses your current location once, with your permission, and your phone's own location service (from Apple or Google) turns it into an address. Only the address is saved, with that service record. Dryveway doesn't track your location in the background.

## Dictation

If you tap the microphone in the mechanic chat to dictate a question, Dryveway asks for microphone and speech recognition access. Your phone's speech service (from Apple or Google) turns your voice into text, which can happen on their servers, and Dryveway receives only the text.

## Notifications

Reminders about maintenance, registration, mileage, and recalls are created and delivered on your phone. We don't send them from a server.

## Backups

**iCloud Drive (iPhone and iPad).** "Back up to iCloud" is on by default. It automatically saves a full copy of your garage, including photos and documents, to the Dryveway folder in your own iCloud Drive. You can turn it off any time in Settings → Data. Turning it off stops new backups; a copy already in iCloud Drive stays there until you delete it in the Files app.

**iCloud Backup (iPhone and iPad).** If your device's own iCloud Backup is on, it includes Dryveway's data too. You control this in your device's iCloud settings, separately from the Dryveway setting.

**Google account backup (Android).** If backup is on in your phone's settings, Android saves Dryveway's data, photos, and documents to your Google account. Android skips the backup when the data is over 25 MB. You control this in your phone's backup settings.

These backups are stored by Apple or Google under your account and their privacy policies. We can't see them.

## Exports

You can export a full backup (ZIP) or a spreadsheet (CSV) and choose where to save or share it. Dryveway doesn't send exported files anywhere on its own.

## Recall checks and model lookup

A recall check sends a vehicle's saved VIN (or its year, make, and model if there's no valid VIN) to the U.S. National Highway Traffic Safety Administration (NHTSA). Checks run when you tap "Check now" in a vehicle's Glovebox and, while "Weekly recall check" is on, about once a week per vehicle, in the background or when you open the app. Weekly checks are on by default; turn them off in Settings → Reminders and checks only run when you tap the button.

If you tap "Choose exact model" when adding or editing a vehicle, its make and year are sent to NHTSA to list matching models.

When you add a vehicle and tap "Look up VIN" or enter a full VIN in the make search, that VIN is sent to NHTSA to fill in the year, make, model, and trim.

In Fault Codes, the My car view sends the vehicle's year, make, and model to NHTSA's public complaints database to show what owners report.

## Affiliate links

A few screens include optional links to other sites: a parts search on maintenance items and an OBD-II scanner link on the Fault Codes screen (via Amazon Associates), and a vehicle history report link in the Glovebox (via VinspectorAI). They only open when you tap them. The parts search includes the vehicle's year, make, and model and the part name, so Amazon can show parts that fit; the other links include no vehicle details. We may earn a commission if you buy something. Once you leave the app, the destination site's own privacy policy applies.

## App updates and reference data

Dryveway checks Expo's update service for app updates, and downloads average ownership-cost figures from GitHub. These requests don't include anything from your garage. Like any internet request, they share basic technical information such as your IP address with those services.

## Feedback

"Submit Feedback" opens a message in your own mail app, and nothing is sent until you send it. Your app version and device details are included only if you turn that option on. We receive whatever is in the email, including your email address.

## Dryveway Plus subscriptions

Dryveway Plus is bought through the App Store or Google Play, which handle the payment. Dryveway uses RevenueCat to check whether your subscription is active. RevenueCat receives a random ID created for this install, your purchase receipts from Apple or Google, and basic device details such as the app version and country of your store account. It receives nothing from your garage. Apple, Google, and RevenueCat each apply their own privacy policies.

## The mechanic (Dryveway Plus)

When you ask the mechanic a question, the app sends your question and the conversation so far to Dryveway's server, along with the vehicle's year, make, model, trim, mileage, tire size (if you entered one), engine, transmission and drivetrain (when known), what you told the mechanic about the car in earlier chats, its 50 most recent services (date, mileage, name and a shortened version of any note on them), its 10 most recent notes (shortened), and its open recalls. If the vehicle has an owner's manual PDF in the Vault, it also sends the passages that match your question. When you ask about common problems, the app looks up NHTSA's public owner complaints for the vehicle's year, make and model and sends a summary of them too. A photo you attach to a question is shrunk and sent too. The first time you ask about a vehicle with a saved VIN, the app sends that VIN to NHTSA to look up its engine and other specifications. Dryveway's server never gets the VIN, license plate, costs, locations or any other photos. The server passes this to Anthropic, which runs the Claude AI model that writes the answer. When the vehicle's details and manual don't answer a question, or it's about current products or prices, the mechanic can search the web: Anthropic runs the search, with a query written from your question and the vehicle's details, and the app shows the websites the answer used. Dryveway doesn't store your questions, answers or photos, and Anthropic doesn't use them to train its models.

To enforce usage limits, the server keeps counts linked to a scrambled form of your subscription ID, or of a random ID kept in your phone's secure storage: questions per day, deleted after 7 days, and questions, photo questions and the month's AI cost, deleted after the following month. It links a scrambled form of this install's ID to the scrambled subscription ID for up to 60 days after your last question, and remembers for up to 7 days whether that subscription is active. Like any website, the server sees your IP address, which it uses to slow down too many requests, and Cloudflare, which hosts it, may log it. The app keeps each vehicle's mechanic chat on your phone until you start a new one: its latest 80 messages, text only (photos aren't kept). When you state a lasting fact about the car, the app saves it with the vehicle and sends it with later questions; see or remove these with the bookmark button in the chat. Both are part of the vehicle's data, so they're included in your iCloud, full and Android backups, and if you delete the vehicle they stay in Trash with it for 30 days.

## App performance and error reports

To find slow screens and errors, Dryveway uses Expo Observe. It sends Expo how long the app takes to start and each screen to open, the screen names, error reports, the battery, heat, and network state at startup and which server was slowest to answer, along with a random ID for this install, the device model, operating system, language, and app version. It sends nothing from your garage: vehicle details, fault codes, and documents stay on your phone. Expo keeps your IP address and the country it comes from. Expo keeps this data for about three months, uses it only for Dryveway, and doesn't use it for advertising.

## Advertising and tracking

Dryveway has no advertising, doesn't track you across apps, and we don't sell your data.

## Deleting your data

Deleted vehicles move to Trash for 30 days and are then permanently removed. Uninstalling the app removes the data stored on your device, but not your backups or exported files. On iPhone, the mechanic's random ID stays in the Keychain after you delete the app. Delete the iCloud Drive copy in the Files app, and manage device backups in your iCloud or Google account settings.

## Children's privacy

Dryveway is not directed at children and does not knowingly collect personal information from children.

## Changes to this policy

If Dryveway's data practices change, we'll update this page and the date at the top.

## Contact

Questions about this policy, or about the app in general, can be sent to **dryveway@signatureapps.app**.

## About the app

[Readme](https://www.signatureapps.app/dryveway-readme)
