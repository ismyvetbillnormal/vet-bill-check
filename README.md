# Vet Bill Check

A free, community-run Reddit app that helps pet owners understand if their vet bills are normal.

Built on [Reddit's Developer Platform (Devvit)](https://developers.reddit.com) for [r/IsMyVetBillNormal](https://reddit.com/r/IsMyVetBillNormal).

## What It Does

- **Bill Checker** — Upload your vet bill and see how each charge compares to what other pet owners paid
- **Price Lookup** — Look up typical prices for any vet procedure by state
- **Redact & Share** — Remove personal info from your bill so you can safely share it
- **Upload & Contribute** — Share your invoice anonymously to help build better pricing data for everyone

## How It Works

Pet owners voluntarily upload their vet invoices. We extract procedures, prices, and clinic location — then strip all personal details. This anonymized data is used to show other pet owners how their bills compare.

No personal information is ever stored or shared. See our [Privacy Policy](PRIVACY.md) for details.

## Bot Command

Type `!vetbill` followed by a procedure and optionally a state in any comment where the app is installed:

```
!vetbill dental cleaning california
!vetbill spay texas
!vetbill emergency visit
```

The bot replies with what other pet owners actually paid for the same procedure based on real invoice data.

## Fetch Domains

The following domains are requested for this app:

- `us-central1-pet-cost-research.cloudfunctions.net` — Firebase Cloud Functions endpoint used for:
  - **Price lookup**: Queries a Firestore database of anonymized vet procedure pricing data to return typical costs by procedure and state
  - **Invoice pre-screening**: Lightweight check to verify uploaded images are veterinary documents before processing, preventing spam and junk uploads from consuming resources
  - **Bill scorecard**: Compares an uploaded invoice's line items against aggregated pricing data and returns a breakdown showing which charges are fair, above average, or overpriced
  - **Redaction status**: Checks the status of a PII redaction job so users can download or share a clean copy of their invoice

  This is a Firebase Cloud Functions v2 endpoint deployed via `firebase deploy`. Firebase Cloud Functions use the `cloudfunctions.net` domain — this is the most granular subdomain possible for our project. Devvit's built-in KV store does not support the complex aggregation queries needed to compute pricing comparisons across thousands of invoices by procedure type and geographic region.

## Community

- **Subreddit**: [r/IsMyVetBillNormal](https://reddit.com/r/IsMyVetBillNormal)
- **App**: Available on Reddit's [Developer Platform](https://developers.reddit.com)

## Legal

- [Privacy Policy](PRIVACY.md)
- [Terms of Service](TERMS.md)

## License

MIT
