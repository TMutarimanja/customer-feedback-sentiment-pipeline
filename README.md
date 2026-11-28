# Customer Feedback Sentiment Pipeline (AWS)

We built a cloud pipeline on AWS. When a customer feedback file is uploaded, it automatically labels each comment as positive, neutral or negative, shows the results on a dashboard, and sends an email alert if there is too much negative feedback.

**Tools:** AWS (S3, Lambda, DynamoDB, SNS, API Gateway), Python, Chart.js

## Why

Support teams get feedback from surveys, app reviews and tickets. Reading it all by hand is slow, and a sudden rise in complaints can go unnoticed for days.

## How it works

1. A feedback file (CSV, JSON or TXT) is uploaded to an **S3** bucket.
2. The upload starts a **Lambda** function (Python) that labels each comment.
3. Results are saved in **DynamoDB**.
4. If more than 30% of comments are negative, **SNS** sends an email alert.
5. A **dashboard** shows sentiment by channel and recent comments.

## Testing the classifier

To stay on the AWS free tier, we used a simple word-list classifier instead of a paid AI service. I tested it on 30 labelled comments and it got **24 right (80%)**.

Where it went wrong:
- It missed word forms that weren't on the list, like "crashes" when only "crashed" was listed.
- It didn't understand negation. "No major issues" was labelled negative because of the word "issues".
- "Unhelpful" matched "helpful", and "dislike" matched "like".

30 comments is only a quick check. The next step would be fixing these problems and testing on a much larger sample.

## Files

- [`backend/lambda/`](backend/lambda/): the three Lambda functions
- [`backend/infrastructure/sam/template.yaml`](backend/infrastructure/sam/template.yaml): AWS setup (SAM template), deployed with [`deploy.sh`](backend/infrastructure/deploy.sh)
- [`frontend-new/`](frontend-new/): dashboard
- [`sample-data/`](sample-data/): demo feedback files
- [`docs/`](docs/): project report, deployment guide and slides

The AWS deployment has been shut down to avoid charges.

---
*Team project with Peter Mangoro, Cloud Computing, M.S. Data Analytics & Visualization, Yeshiva University (Fall 2025)*
