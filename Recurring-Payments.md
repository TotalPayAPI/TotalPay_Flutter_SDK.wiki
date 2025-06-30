# 🔁 Recurring Payments

The TotalPay Flutter SDK supports recurring payments using secure tokens returned from an initial transaction.

---

## Key Concepts

- `recurring_token`: A secure token representing the customer’s card details
- `recurring_init_trans_id`: The transaction ID from the initial payment
- These are returned only when the initial payment has `recurringInit: true`

---

## Step 1: Initial Transaction (Tokenization)

In your `PaymentRequest`, include:

```dart
recurringInit: true,
```
Example:

``dart

final paymentRequest = PaymentRequest(
  ...
  recurringInit: true,
);
```
After a successful transaction, you’ll receive these fields in PaymentResponse:

```dart

response.recurringToken
response.recurringInitTransId
```
You must store these values securely in your backend to use for future charges.

---

## Step 2: Trigger Recurring Payment
Use the makeRecurringPayment() method like this:

```dart

final recurringResponse = await PaymentService().makeRecurringPayment(
  recurringToken: 'TOKEN_FROM_FIRST_PAYMENT',
  recurringInitTransId: 'INIT_TRANS_ID_FROM_FIRST_PAYMENT',
  order: Order(
    number: 'ORDER456',
    amount: '50.00',
    currency: 'USD',
    description: 'Monthly Subscription',
  ),
  customer: Customer(
    name: 'John Doe',
    email: 'john@example.com',
  ),
);
```
- Response Handling

The PaymentResponse returned by makeRecurringPayment() will contain:

- success: true or false
- transactionId: the new charge ID
- status / message

You can now display success/failure to the user or log it in your backend.

---

## Important Notes

- Do not re-display WebView for recurring payments. They are backend-based and instant.
- Tokens should be securely stored in your backend or encrypted locally.
- You must comply with TotalPay’s recurring transaction rules (consult support if needed).

Proceed to [Hashing & Security](https://github.com/TotalPayAPI/TotalPay_Flutter_SDK/wiki/Recurring-Payments) to understand how hashes protect every transaction.