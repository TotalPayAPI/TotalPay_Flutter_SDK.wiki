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

Then run:

flutter pub get

---

## 3. Initialization

Before calling any payment functions, initialize the SDK with your merchant credentials:

import 'package:totalpay_checkout_sdk/totalpay_checkout_sdk.dart';

void main() {
  TotalPaySdk().init(
    key: 'YOUR_MERCHANT_KEY',
    password: 'YOUR_MERCHANT_PASSWORD',
    enableDebug: false, // Set to true only for development logs
  );

  runApp(MyApp());
}

 Do not enable debug mode in production builds. It prints sensitive payload data.

---

## 2. Installation

Add the SDK to your `pubspec.yaml` file:

```yaml
dependencies:
  totalpay_checkout_sdk:
    git:
      url: https://github.com/TotalPayAPI/TotalPay_Flutter_SDK.git
      path: totalpay_checkout_sdk

Then run:

flutter pub get

---

## 3. Initialization

Before calling any payment functions, initialize the SDK with your merchant credentials:


import 'package:totalpay_checkout_sdk/totalpay_checkout_sdk.dart';

void main() {
  TotalPaySdk().init(
    key: 'YOUR_MERCHANT_KEY',
    password: 'YOUR_MERCHANT_PASSWORD',
    enableDebug: false, // Set to true only for development logs
  );

  runApp(MyApp());
}

 Do not enable debug mode in production builds. It prints sensitive payload data.

---

## 4. Permissions

-Android
No additional permissions are required. However, make sure internet access is enabled in your AndroidManifest.xml:

```xml

<uses-permission android:name="android.permission.INTERNET"/>

-iOS
Ensure the app has the correct platform version in your ios/Podfile:

```ruby

platform :ios, '12.0'

---

## 5. Dependencies Used Internally

<html>
<body>
<!--StartFragment-->
Package | Purpose
-- | --
http | REST API communication
crypto | Hash generation
webview_flutter | Checkout flow (embedded)
flutter_inappwebview | Cookie injection (optional)

<!--EndFragment-->
</body>
</html>

After setup, proceed to the Usage section to learn how to trigger one-time payments. 
