# CropStitcher — proposed AWS architecture

CropStitcher is planned on AWS for one commodity first. It compares delivery slips, grading sheets and grower registers, and AWS Lambda applies buyer-approved deduction rules to calculate expected payouts for review. Procurement staff confirm ambiguous matches before figures are forwarded to finance.

## Request flow

1. Slips / grading sheets / registers
2. Amazon S3
3. Amazon Textract
4. Amazon Bedrock
5. Staff confirmation
6. AWS Lambda
7. Amazon DynamoDB
8. Finance hand-off

## Services

### Amazon Textract

**Role:** Read delivery slips

Extracts weights, bag counts, grower references, dates and collection points from scanned and photographed delivery slips and grading sheets, with a confidence score per field.

### Amazon Bedrock

**Role:** Grower aliases and grading notes

Suggests which registered grower a delivery belongs to across spelling and ID variations, and interprets brief grading notes into structured quality observations for staff to confirm.

### Amazon S3

**Role:** Store source evidence

Holds original slips, grading sheets and grower registers encrypted and versioned, so every payout adjustment links back to an unaltered source document.

### AWS Lambda

**Role:** Calculate expected payouts

Applies the buyer-approved grading thresholds and deduction schedule to confirmed deliveries and compares the expected payout with the recorded figure.

### Amazon DynamoDB

**Role:** Keep delivery records

Stores delivery records, grower match decisions, payout discrepancies and reviewer actions with fast reads for the review queue and evidence exports.

## Principles

- **Evidence for every deduction** — Each adjustment links to a grading record and an approved rule.
- **People settle ambiguity** — Uncertain matches and grades are confirmed by staff.
- **Rules as approved** — Lambda applies the buyer-approved terms exactly — no hidden adjustments.

## Safeguards

- **Staff confirm matches** — Ambiguous grower matches are never applied automatically. A procurement officer confirms each one.
- **Fair to growers** — Every quality deduction shows the grading record and the approved rule, so it can be explained and challenged.
- **Approved terms only** — Deductions are calculated only from crop terms the buyer has approved for the season.
- **Grower data protected** — Grower registers are encrypted, access is role-based and every view and decision is logged.

## MVP scope

We start with a single commodity — for example maize — and its buyer-approved grading terms. Your team uploads delivery slips, grading sheets and the grower register; CropStitcher matches deliveries to growers, calculates expected payouts and queues discrepancies for staff review.

- Delivery slip and grading sheet extraction
- Grower match suggestions with staff confirmation
- Grading note interpretation
- Expected vs recorded payout comparison
- Evidence export for finance
