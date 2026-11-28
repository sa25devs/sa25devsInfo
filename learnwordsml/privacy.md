---
title: LearnWordsML Privacy Policy
---

# Privacy Policy for LearnWordsML

**Last updated:** 25 October 2026

LearnWordsML (“the App”) is a vocabulary study app for iPhone. This policy explains what data the App handles and how it is used.

By using the App, you agree to this policy.

## Who we are

LearnWordsML is provided by **sa25**.  
If you have questions about privacy, contact us at [sa25.devs@gmail.com](mailto:sa25.devs@gmail.com).

## Summary

- Your vocabulary lists are stored **on your device**.
- The App does **not** create an account and does **not** run its own backend that collects your words by default.
- Camera and photo access are used only to scan or import vocabulary lists; text recognition runs **on device**.
- If you use **Ask** (grammar / sentence practice), the words you select and the answer you type are sent to a **cloud AI service** that you configure with your own API key.
- The App does not sell your personal data.

## Data the App stores on your device

The App may store on your iPhone:

| Data | Purpose |
|------|---------|
| English–German word pairs, progress (repeat / learned), answer streaks | Core study features |
| API settings (base URL, model name) | Configure Ask mode |
| API key | Authenticate to the AI provider you choose |

Word lists are saved in the App’s private storage on the device. The API key is stored in the iOS Keychain.

Uninstalling the App removes this on-device data (unless you previously exported and saved a copy elsewhere).

## Permissions

### Camera

Used only when you choose **Scan paper**, so the App can capture a vocabulary list. Images are processed for text recognition on your device. The App does not upload scan images to our servers (we do not operate such servers for this App).

### Photo library

Used only when you choose **Import photo**, to read a vocabulary list from an existing image. Processing is on device.

### Mail / Share sheet

If you use **Email** or share export, a readable list and/or CSV file is prepared so you can send it with Apple Mail or another share destination you pick. Recipients and delivery are under those apps’ and services’ policies, not controlled by LearnWordsML beyond creating the file content you chose to share.

## Cloud AI (Ask mode)

Ask mode is optional.

When you generate or grade a question:

1. You must supply an API key for an OpenAI-compatible provider (for example OpenAI, Groq, or OpenRouter).
2. The App sends the **selected vocabulary items**, the **prompt**, and (when grading) **your typed answer** to the **base URL and model you configured**.
3. That provider processes the request under **its own** privacy policy and terms. LearnWordsML does not control how that provider stores or uses the data.

If you do not use Ask mode and do not enter an API key, study data stays on your device for Add, Practice, and Lists features.

## Data we do not collect

The App developer does not operate a LearnWordsML cloud account system that receives:

- your full vocabulary database by default,
- analytics or advertising profiles,
- precise location for ads,
- contacts, or
- health data.

Crash or diagnostic data may be collected by **Apple** if you have agreed to share analytics with app developers in iOS Settings. That is governed by Apple’s privacy policy.

## Children

The App is a general language-learning tool. It is not directed at children under 13. Do not submit personal data of children through Ask mode or exports if you are not permitted to do so.

## International transfers

If you use Ask mode, your selected words and answers may be processed on servers of your chosen AI provider, which may be located outside your country. Review that provider’s documentation for transfer and retention details.

## Your choices

- Do not use Ask mode if you do not want vocabulary text sent to a third-party AI.
- Delete words in the Lists tab, or uninstall the App, to remove on-device data.
- Clear or change the API key in Settings at any time.
- Export only when you intend to share a list.

## Changes to this policy

We may update this file when the App’s behavior changes. The “Last updated” date at the top will change. Continued use after an update means you accept the revised policy for new behavior described here.

## App Store / TestFlight

This document may be linked from App Store Connect (Privacy Policy URL) and shown to TestFlight or App Store users. Hosting a copy on a public URL (for example GitHub Pages or a gist) is recommended when Apple asks for a privacy policy link.

---

*This policy describes the LearnWordsML iOS app as implemented in the learnWordsML project. It is not legal advice. If you need a lawyer-reviewed policy for commercial distribution, consult a qualified professional.*
