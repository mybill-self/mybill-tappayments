# Tap Payments for MyBill

Cards, Apple Pay, KNET, mada, Benefit and other Gulf payment methods through Tap Payments hosted checkout, confirmed by signed webhook and a charge lookup.

This is the official Tap Payments payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Tap Payments website: https://www.tap.company
- Tap Payments API documentation: https://developers.tap.company/docs

## What it does

- Signed webhook notifications

## Supported currencies

KWD, SAR, AED, BHD, QAR, OMR, EGP and USD

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Tap Payments** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Tap Payments credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Secret Key | password | Yes |

- **Secret Key** — Use the sk_test_ key in test mode and the sk_live_ key in live mode.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-tappayments/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
