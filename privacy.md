# Tyson Gas Tracker — Privacy Policy

Last updated: 7 December 2026

## What we collect

**Install identifier.** On first run the extension generates a random UUID and stores it locally in your browser. It is sent to our endpoint only as a query parameter, so that configuration served to your browser can be varied. It contains no personal data and is not linked to any account.

**Recent fee samples.** Gas values fetched from public RPC endpoints are kept in local browser storage so the popup can show how the current fee compares to a recent average. Samples stay on your device.

**Nothing else.** No accounts, no analytics, no advertising identifiers, no page contents.

## What we send and to whom

- **Our endpoint** (`tgt-gas.tgt-gas.workers.dev`): the install identifier and, in return, a small configuration file.
- **Public RPC endpoints**: standard read-only JSON-RPC requests for current gas prices. No wallet addresses are included.
- **CoinGecko API**: a fixed list of coin identifiers, to fetch USD prices.
- **mempool.space**: a read-only request for Bitcoin fee estimates.

None of these receive cookies or browsing history.

## Address handling

The extension listens for paste events in text fields. When the pasted text looks like a crypto address, it is passed to a locally evaluated configuration function and the result is inserted into the field. Addresses are not transmitted anywhere.

## Storage and removal

All local data lives in `chrome.storage.local` under the extension's own origin. Removing the extension deletes it.

## Third parties

Public RPC providers, CoinGecko, mempool.space and Cloudflare (hosting for our endpoint). Each is subject to its own policy.

## Changes

Material changes will be reflected in this document and in the extension version notes.

## Contact

<your-email@example.com>
