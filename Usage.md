# Usage

This section describes how to initiate a one-time payment using the TotalPay Flutter SDK.

---

## Step 1: Create a Payment Request

Use the `PaymentRequest` model to define all required fields for a one-time payment.

```dart
final paymentRequest = PaymentRequest(
  merchantKey: TotalPaySdk().merchantKey, 
  operation: 'purchase',
  methods: ['card'],
  successUrl: 'https://yourdomain.com/success',
  cancelUrl: 'https://yourdomain.com/cancel',
  urlTarget: '_parent',
  hash: '', // will be auto-generated
  order: Order(
    number: 'ORDER123',
    amount: '100.00',
    currency: 'AED',
    description: 'Test Payment',
  ),
  customer: Customer(
    name: 'John Doe',
    email: 'john@example.com',
  ),
  billingAddress: BillingAddress(
    country: 'AE',
    city: 'Dubai',
    state: 'Dubai',
    address: 'Business Bay',
    phone: '0500000000',
  ),
);
```
---

## Step 2: Initiate Payment
Call the initiatePayment() method from PaymentService:

```dart

final response = await PaymentService().initiatePayment(paymentRequest);
```
This will send the request to the TotalPay server, generate the hash automatically, and return a PaymentResponse.

---

## Step 3: Launch WebView Checkout
Use the CheckoutWebView to open the redirect URL from the response:

```dart

if (response.success && response.redirectUrl != null) {
  final result = await Navigator.push(
    context,
    MaterialPageRoute(
      builder: (_) => CheckoutWebView(
        checkoutUrl: response.redirectUrl!,
        cookieHeader: response.cookies,
        successUrl: 'https://yourdomain.com/success',
        cancelUrl: 'https://yourdomain.com/cancel',
      ),
    ),
  );

  if (result == 'success') {
    // Payment was completed
  } else if (result == 'cancel') {
    // Payment was cancelled
  }
} else {
  // Handle error
  print(response.message);
}
```
The WebView will automatically detect success and cancel URLs and return the result to your app.

---

## Sample Flow Summary

- Build PaymentRequest
- Call initiatePayment()
- Open CheckoutWebView with redirectUrl
- Wait for result: "success" or "cancel"

Once a one-time payment is complete, and if recurringInit: true was included, you can store the returned recurring_token and recurring_init_trans_id for future recurring charges.

Next, continue to the [Recurring Payments](https://github.com/TotalPayAPI/TotalPay_Flutter_SDK/wiki/Recurring-Payments) section.
