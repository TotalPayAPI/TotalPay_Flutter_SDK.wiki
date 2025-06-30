# Introduction

The **TotalPay Flutter SDK** is a secure and customizable solution to integrate the TotalPay payment gateway into Flutter applications.

This SDK is designed to simplify the implementation of payments within Flutter apps by handling all communication with the TotalPay backend, WebView-based checkout flows, and optional recurring payments.

---

## Purpose

The purpose of this SDK is to:
- Provide a **ready-to-use** payment solution for Flutter developers.
- **Support both one-time and recurring transactions**.
- **Simplify** WebView payment flow handling.
- Ensure **secure hash validation** using SHA1 + MD5.
- Allow **full customization** of the payment request and models.

---

## SDK Highlights

- Clean and modular Dart code
- Stateless `PaymentRequest` and `PaymentResponse` models
- Secure hash calculation on-device (no backend required)
- Handles redirect URLs, success/cancel detection in WebView
- Supports recurring token reuse
- Compatible with Android and iOS

---

## Features Overview

| Feature                 | Support |
|-------------------------|---------|
| One-time card payments  | ✅ Yes  |
| Recurring payments      | ✅ Yes  |
| Token reuse             | ✅ Yes  |
| In-app checkout (WebView) | ✅ Yes |
| SHA1/MD5 hash generation | ✅ Yes |
| Flutter 3.10+ support   | ✅ Yes  |

---

## Dependencies

The SDK relies on the following packages:

- [`http`](https://pub.dev/packages/http)
- [`crypto`](https://pub.dev/packages/crypto)
- [`webview_flutter`](https://pub.dev/packages/webview_flutter)
- [`flutter_inappwebview`](https://pub.dev/packages/flutter_inappwebview)

---

## Security Notice

This SDK does **not store** any sensitive data or keys. All operations are handled in memory and reset on restart. You are responsible for protecting merchant keys used during SDK initialization.

---

Please continue with the [Setup](Setup) section to integrate the SDK into your Flutter project.
