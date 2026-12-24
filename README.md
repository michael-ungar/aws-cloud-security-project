# AWS Cloud Security Project

A small serverless notes web app on AWS, built to practice designing, securing, testing and documenting a cloud workload. It was a practice project: no real data was stored. The live site was taken down and all AWS resources were deleted on December 24, 2026; the screenshots in the evidence folder document the work.

**Author:** Michael Ungar

## What it does

A signed-in user can save and read short notes. Every request passes through CloudFront and the AWS WAF firewall. The web page files are served from a private S3 bucket, and the notes API runs on API Gateway, Lambda and DynamoDB.

![Architecture](docs/architecture.png)

## Security controls

| Area | Control |
|---|---|
| Account | MFA with a hardware key and an authenticator app; $10 and $25 budget alerts |
| Website | Private S3 bucket, public access blocked, readable only through CloudFront; HTTPS only |
| Firewall | AWS WAF with managed rules (core rules, IP reputation, known bad inputs, SQL injection) and a per-address rate limit |
| Sign-in | Amazon Cognito, no self-registration; the API requires a valid token |
| API | Requests must come through CloudFront (secret header); a least-privilege role limits the function to one table |
| Data | DynamoDB table encrypted with a customer managed KMS key, with yearly rotation |
| Monitoring | CloudTrail in all Regions with log file validation; CloudWatch error alarm with an email alert |

## Testing

I tested only my own site, in small volumes. Highlights:

- **SQL injection was not blocked at first.** The rule sets I had enabled did not include SQL injection protection. After adding the AWS SQL database rule set, the same request was blocked (403).
- Cross-site scripting was blocked by the core rule set.
- A burst of 150 requests was allowed up to about 145 and then blocked by the rate-limit rule.
- Requests without a sign-in token were refused with 401, and requests that skipped CloudFront were refused by the function.
- A deliberately forced function error raised the alarm and sent an email in about five minutes.

Details: [Test results](docs/test-results.md) and [Threat model](docs/threat-model.md).

## Other findings

- The Lambda function's execution role defaulted to a broad role (PowerUserRole). I replaced it with a role limited to the notes table and its own logs.
- This AWS account type could not use CloudWatch billing alarms, a WAF blocked-requests alarm (it needs another Region), or advanced features such as GuardDuty. These limits are noted in the threat model.

## Evidence

- [Full evidence document (PDF)](docs/AWS_Project_Evidence.pdf)
- [Screenshots](evidence/)

Account numbers, email addresses, IP addresses, resource identifiers and secrets were removed from everything published here.

## Tools

AWS CloudFront, WAF, S3, Cognito, API Gateway, Lambda (Python), DynamoDB, KMS, CloudTrail, CloudWatch, SNS, IAM.
