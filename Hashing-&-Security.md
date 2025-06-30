# 🔐 Hashing & Security

TotalPay requires a **secure hash** to be included in every payment request to validate its integrity. The Flutter SDK handles this automatically for you.

---

## 🧠 Why Hashing is Needed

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


