<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Bankita: mobile banking app interface

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Bankita is a Flutter interface for a digital bank. It walks through onboarding, sign-in with a PIN and a verification code, then a home screen with balances, recent activity, offers and a currency selector.

**Product form:** a mobile app for Android and iOS with responsive sizing. It is a UI study with sample data, not a bank.

![Bankita](assets/app_preview.png)

## Table of contents

- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Background

Banking apps need trust at first glance: clear sign-in steps, a readable balance and an obvious success state after each action. This project practises that flow and uses sizer so the layout scales across phone sizes.

## Features

**Access**
- Welcome screen and Get Started.
- Sign in, PIN entry with Forgot pin, and a verification code step.
- Success screen after verification.

**Home**
- Greeting, balance cards and recent activities.
- Offers and crypto sections.
- Currency selector.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.0.1 <4.0.0`) |
| Interface | sizer |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.10 or a later 3.x release (Dart SDK `>=3.0.1 <4.0.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/bankita.git
cd bankita
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
