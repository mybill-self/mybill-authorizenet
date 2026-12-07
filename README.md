# Authorize.Net for MyBill

Card and eCheck payments on the Authorize.Net Accept Hosted payment page, confirmed by a transaction lookup and signed webhooks.

This is the official Authorize.Net payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Authorize.Net website: https://www.authorize.net
- Authorize.Net API documentation: https://developer.authorize.net/api/reference/features/accept-hosted.html

## What it does

- Signed webhook notifications

## Supported currencies

USD, CAD, GBP, EUR, AUD and NZD

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Authorize.Net** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Authorize.Net credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| API Login ID | text | Yes |
| Transaction Key | password | Yes |
| Signature Key | password | No |
| Account currency | select | No |

- **Signature Key** — Used to verify webhooks. Add a webhook in Account > Webhooks for the event net.authorize.payment.authcapture.created pointing to the MyBill webhook URL.
- **Account currency** — An Authorize.Net account settles in one currency. Choose the currency of your merchant account.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-authorizenet/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
