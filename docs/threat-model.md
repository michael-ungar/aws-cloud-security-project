# Threat model

Each main threat, the control that addresses it, how it was tested and the result, as of December 24, 2026. Tests were run only against my own site, in small volumes.

| Threat | Control | How tested | Result |
|---|---|---|---|
| Cross-site scripting (script injected through a web address) | WAF core rule set | Harmless script tag sent to my own site | Blocked, 403 |
| SQL injection | WAF SQL database rule set (added after the first test failed) | Harmless SQL string, before and after adding the rule set | First not blocked; after the fix, blocked, 403 |
| Request floods and automated abuse | WAF rate-limit rule: 100 requests per 5 minutes per address | 150 requests from my own computer | 1 to 145 allowed, 146 to 150 blocked (403); WAF counts with a short delay |
| Known bad sources and exploit patterns | WAF IP reputation and known bad inputs rule sets | Not tested: no safe way to trigger them | Enabled; not tested |
| Anyone using the API without signing in | Cognito sign-in token checked by API Gateway on both routes | Requests with no token, through CloudFront and directly | 401 both times |
| Going around CloudFront and WAF to reach the function | Secret header checked by the Lambda function | Test event without the header | 403 Forbidden |
| Public access to stored website files | S3 Block Public Access and a CloudFront-only bucket policy | Direct S3 address | Access denied |
| Stolen function credentials used for more than needed | Least-privilege role `notes-api-role`: query and add on the notes table only | Found PowerUserRole by default; replaced it and reviewed the policy | Fixed and verified |
| Stored notes read by someone who obtains the data | Customer managed KMS key with yearly rotation; only the function role can use it | Table encryption settings before and after | Table uses the key |
| Unrecorded or altered account activity | CloudTrail, all Regions, log file validation | Trail status | Logging on |
| Function failures going unnoticed | CloudWatch error alarm with email alert | Forced a function error | Alarm fired; email arrived in about 5 minutes |
| Stolen AWS password | MFA with YubiKey and authenticator app | MFA devices page | Both enrolled |
| Strangers creating accounts | Cognito self-registration off | Sign-up settings | Off; one administrator-created user |
| Unexpected spend | $10 and $25 budget alerts | Budgets page | Both OK |

## Known limits

- A WAF blocked-requests alarm and billing alarms are not available on this account type.
- WAF logging was skipped to avoid extra cost and setup.
- GuardDuty and Security Hub are not enabled, because they need advanced features that can't be undone.
- The CloudFront secret header is a shared secret and was not rotated, since this was a practice site.
- The test user's email was marked verified so a password could be reset.
