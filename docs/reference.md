# Tap Payments integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `tappayments`
- Class: `Modules\PaymentGateways\Tappayments\TappaymentsGateway`
- Installed path: `modules/payment-gateways/tappayments/TappaymentsGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `secret_key` (password), required — Secret Key. Use the sk_test_ key in test mode and the sk_live_ key in live mode.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
