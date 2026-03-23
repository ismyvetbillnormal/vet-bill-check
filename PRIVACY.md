# Privacy Policy

**Vet Bill Check** — A community tool from r/IsMyVetBillNormal

Last updated: March 21, 2026

## What We Collect

When you upload a vet invoice through the app, we extract:

- **Procedures and prices** — the line items on your bill
- **Clinic location** — city and state only (for regional price comparisons)
- **Pet type and size** — dog or cat, breed if provided (for species-specific comparisons)

All personal details are stripped before any data is stored. We only keep what's needed to make pricing comparisons accurate.

## What We Do NOT Collect

- Your name
- Your address
- Your phone number or email
- Your pet's name
- Patient IDs or account numbers
- Payment information or credit card details
- Your Reddit username (uploads are anonymous)
- IP addresses or device identifiers

## How We Use Your Data

Your anonymized invoice data is aggregated with data from other pet owners to build pricing comparisons. When someone asks "is my vet bill normal?", we compare their charges against this aggregated dataset.

Your individual invoice is never displayed to other users. Only aggregated statistics (medians, ranges, and sample sizes) are shown.

Invoice data may be used to improve the accuracy of our pricing comparisons and procedure matching algorithms. It is not used to train external AI models or sold for AI training purposes.

## We Will Never Sell Your Data

We will never sell, license, or share your data with third parties. Not to insurance companies, veterinary clinics, advertisers, data brokers, or anyone else. This applies to both individual invoice data and aggregated datasets.

This is a community tool built for pet owners, not a data monetization product.

## Bot Usage (!vetbill command)

When you use the `!vetbill` command in Reddit comments, we process your comment text to identify the procedure and location you're asking about. We do not store your comment text, Reddit username, or any identifying information. Only the procedure lookup is logged anonymously (procedure name, state, and whether we had data for it).

## Redaction Feature

When you use the Redact feature, our system automatically detects and removes personal information from your invoice image before you download or share it. The redacted version replaces names, addresses, phone numbers, patient IDs, and other personal details with opaque blocks.

The original uploaded image is stored securely on our servers to allow for reprocessing and accuracy improvements. Access to original images is restricted and they are never shared with other users or third parties.

## Data Storage

- Invoice data is stored in Google Cloud Firestore (Google Cloud Platform)
- Uploaded images are stored securely and are never shared with other users or third parties
- Aggregated pricing data is stored indefinitely to maintain the accuracy of comparisons
- No data is sold, licensed, or shared with third parties

## Data Deletion

If you want your contributed data removed from the dataset, including any uploaded invoice images, contact the moderators of r/IsMyVetBillNormal with your request. We will process deletion requests within 30 days.

Since data is anonymized and aggregated at the point of collection, it may not be possible to identify and remove a specific individual's contribution from the aggregated dataset. However, we will make reasonable efforts to do so upon request.

## Third-Party Services

The following services are involved in processing your data:

- **Google Cloud Platform** — data storage and processing (Firestore, Cloud Run)
- **Reddit (Devvit)** — app hosting, user interface, and comment triggers

No third-party service receives your personal information. They process only anonymized procedure and pricing data.

## Children

This tool is not directed at children under 13. We do not knowingly collect data from anyone under the age of 13. If you believe a child has submitted data through this tool, contact us and we will delete it.

## Your Rights

You have the right to:

- **Know** what data we hold related to your contributions
- **Request deletion** of your contributed data
- **Opt out** at any time by simply not uploading invoices

Since we do not collect identifying information, we cannot link stored data back to a specific person. This is by design — it protects your privacy but also means we cannot provide a "data export" of your specific contributions.

## Changes to This Policy

We may update this policy from time to time. Changes will be posted to the r/IsMyVetBillNormal community and pinned for visibility. Continued use of the tool after changes are posted constitutes acceptance of the updated policy.

## Contact

For privacy questions or data removal requests, message the moderators of r/IsMyVetBillNormal.
