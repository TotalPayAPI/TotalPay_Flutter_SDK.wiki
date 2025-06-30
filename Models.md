# Models

The TotalPay Flutter SDK provides structured data models for building payment requests and handling responses.

---

## 1. PaymentRequest

Used to initiate a new payment session.

### Fields

| Field             | Type        | Required | Description |
|------------------|-------------|----------|-------------|
| `merchantKey`     | `String`    | Yes      | Set internally via `TotalPaySdk.init()` |
| `operation`       | `String`    | Yes      | Typically `'purchase'` |
| `methods`         | `List<String>` | Yes | Payment methods to use, e.g. `['card']` |
| `successUrl`      | `String`    | Yes      | Called when payment is successful |
| `cancelUrl`       | `String`    | Yes      | Called when payment is cancelled |
| `urlTarget`       | `String`    | Yes      | Usually `'_parent or _self'` |
| `hash`            | `String`    | Yes      | Auto-generated for security |
| `order`           | `Order`     | Yes      | Order details |
| `customer`        | `Customer`  | Yes      | Customer details |
| `billingAddress`  | `BillingAddress` | Yes | Billing address info |
| `recurringInit`   | `bool?`     | No       | If `true`, initiates a recurring token |
| `recurringToken`  | `String?`   | No       | Used only for repeat recurring payments |
| `recurringInitTransId` | `String?` | No    | Used only for repeat recurring payments |

---

## 2. Order

```dart
Order(
  number: 'ORDER123',
  amount: '100.00',
  currency: 'AED',
  description: 'Some description',
)
```

Field | Type | Required
-- | -- | --
number | String | Yes
amount | String | Yes
currency | String | Yes
description | String | Yes

---

## 3. Customer

```dart

Customer(
  name: 'John Doe',
  email: 'john@example.com',
)
```

Field | Type | Required
-- | -- | --
name | String | Yes
email | String | Yes

---

## 4. BillingAddress

```dart

BillingAddress(
    country: 'AE',
    city: 'Dubai',
    state: 'Dubai',
    address: 'Business Bay',
    phone: '0500000000',
)

```
Field | Type | Required
-- | -- | --
country | String | Yes
city | String | Yes
state | String | Yes
address | String | Yes
phone | String | Yes

---

## 5. PaymentResponse

Returned by both initiatePayment() and makeRecurringPayment().

Field | Type | Description
-- | -- | --
success | bool | True if the request succeeded
transactionId | String? | Transaction ID
status | String? | Transaction status
message | String? | Server message or error
redirectUrl | String? | WebView URL (only for new payments)
recurringToken | String? | Returned if recurringInit: true
recurringInitTransId | String? | Returned with token
token, cardBrand | String? | (Optional) Tokenization info
cookies | String? | Used for WebView session

These models make the SDK safe and extensible for any Flutter app using TotalPay.
Continue to [Hashing & Security](https://github.com/TotalPayAPI/TotalPay_Flutter_SDK/wiki/Hashing-&-Security) to understand how transactions are protected.


