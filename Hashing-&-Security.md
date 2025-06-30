# Hashing & Security

TotalPay requires a **secure hash** to be included in every payment request to validate its integrity. The Flutter SDK handles this automatically for you.

---

## Why Hashing is Needed

Hashing ensures:

- The data hasn’t been tampered with
- The sender is authorized (using the merchant password)
- Secure verification without transmitting the password

---

## Hash Generation Logic

The Flutter SDK uses a **two-step hashing algorithm**:

1. Concatenate specific fields (depending on request type)
2. Convert to uppercase
3. Apply `MD5`
4. Then apply `SHA1` to the MD5 result

> This matches TotalPay’s backend expectation.

---

## 1. One-Time Payment Hash

The raw string format is:

ORDER_NUMBER + ORDER_AMOUNT + CURRENCY + DESCRIPTION + MERCHANT_PASSWORD

pgsql


Example (in Dart):

```dart
final raw = (order.number +
             order.amount +
             order.currency +
             order.description +
             merchantPassword).toUpperCase();

final md5Digest = md5.convert(utf8.encode(raw));
final sha1Digest = sha1.convert(utf8.encode(md5Digest.toString()));
```
The result is passed as hash in your request.

---

## 2. Recurring Payment Hash

Recurring payments use the following format:

```nginx

ORDER_NUMBER + ORDER_AMOUNT + CURRENCY + TOKEN + INIT_TRANS_ID + CUSTOMER_EMAIL + MERCHANT_PASSWORD
```
The SDK applies the same MD5 → SHA1 strategy to this string.

---

## Security Best Practices

- Never expose merchantPassword in logs or UI
- Set enableDebug: false in production
- Store recurring tokens securely (preferably on your backend)
- Do not skip hash generation (SDK handles it automatically)

---

##  Manual Hashing (optional)
If you want to use the HashUtil class manually:

```dart

final hash = HashUtil.generateHash(
  request: paymentRequest,
  password: 'your_merchant_password',
);

final recurringHash = HashUtil.generateRecurringHash(
  token: token,
  transId: initTransId,
  order: order,
  customer: customer,
  password: 'your_merchant_password',
);
```
---
Hashes ensure end-to-end integrity of your payment data and are essential for secure transactions in production environments.

