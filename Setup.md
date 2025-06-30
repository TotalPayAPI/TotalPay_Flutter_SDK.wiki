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
```
Then run:

```bash
flutter pub get
```
---

## 3. Initialization

Before calling any payment functions, initialize the SDK with your merchant credentials:

```dart
import 'package:totalpay_checkout_sdk/totalpay_checkout_sdk.dart';

void main() {
  TotalPaySdk().init(
    key: 'YOUR_MERCHANT_KEY',
    password: 'YOUR_MERCHANT_PASSWORD',
    enableDebug: false, // Set to true only for development logs
  );

  runApp(MyApp());
}

Important: Do not enable debug mode in production builds. It prints sensitive payload data.

