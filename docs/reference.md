# Authorize.Net integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `authorizenet`
- Class: `Modules\PaymentGateways\Authorizenet\AuthorizenetGateway`
- Installed path: `modules/payment-gateways/authorizenet/AuthorizenetGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `login_id` (text), required — API Login ID
- `transaction_key` (password), required — Transaction Key
- `signature_key` (password) — Signature Key. Used to verify webhooks. Add a webhook in Account > Webhooks for the event net.authorize.payment.authcapture.created pointing to the MyBill webhook URL.
- `currency` (select) — Account currency. An Authorize.Net account settles in one currency. Choose the currency of your merchant account.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
