---
title: Back to Safety
publishDate: 2026-12-08 00:00:00
img: /assets/back-to-safety.webp
img_alt: Three Back to Safety screens showing the home page, a search in progress with its countdown, and the 911 call script
description: |
  An app that helps caregivers act fast when someone with dementia goes missing
tags:
  - Rust
  - Android
  - iOS
  - Jetpack Compose
  - SwiftUI
  - Open Source
---

## What It Does

[Back to Safety](https://backtosafety.app/) is for people who care for someone with dementia, or anyone else who is at risk of wandering. I built it for NIJII, the same organization I made the [map](/work/nijii-map/) for.

When someone goes missing, one tap starts a guided 15-minute search. The app walks you through where to look and in what order, keeps a countdown going, and tells you when it's time to call 911. It also has a call script ready to read to the dispatcher, with the person's name, age, description and what they were wearing.

The rest of the app is for getting ready before that happens: a profile with a photo and medical details, emergency contacts, and the familiar places to check first. There's no account to make, and the profile, contacts and places are stored on the phone.

## How It's Built

The whole app is written once in Rust. The screens are built with [ferrotwin](https://github.com/JacobBanghart/ferrotwin), a tool I made that turns a Rust screen into Jetpack Compose on Android and SwiftUI on iOS, so both apps use the platform's own widgets. The database, the search steps and the call script are in a shared Rust core.

It took a few versions to get here. It started in React Native, moved to native Android and iOS apps on a shared Kotlin core, and then that core moved to Rust. Each version had to install over the last one as a normal update without losing anyone's saved details, so upgrades are tested on real builds of the older versions.

## Where It Is Now

It's in beta on Google Play, and the [code](https://github.com/JacobBanghart/BackToSafety) is on GitHub.
