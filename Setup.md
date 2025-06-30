# Setup

This section explains how to install and configure the TotalPay Flutter SDK in your Flutter project.

---

## 1. Requirements

Before starting, make sure you have the following:

- Flutter SDK: **3.10.0 or above**
- Dart SDK: **3.0.0 or above**
- Internet access (required for API communication)
- Android (minSdkVersion 21+) and iOS (version 12.0+)

---

## 2. Installation

Add the SDK to your `pubspec.yaml` file:

```yaml
dependencies:
  totalpay_checkout_sdk:
    git:
      url: https://github.com/TotalPayAPI/TotalPay_Flutter_SDK.git
      path: totalpay_checkout_sdk

`Then run:`

flutter pub get

---
