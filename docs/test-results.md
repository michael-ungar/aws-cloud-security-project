# Test results

All tests were run on December 24, 2026 against my own site, in small volumes.

| Test | Expected | Actual |
|---|---|---|
| SQL injection string in the address, first attempt | Blocked | **Not blocked.** The page loaded. The three WAF rule sets in place had no SQL injection protection. |
| Add the AWS SQL database managed rule set (all eight rules on Block) | n/a | Added; web ACL now has five rules |
| SQL injection string, retest | Blocked | Blocked, 403 |
| Cross-site scripting string in the address | Blocked | Blocked, 403 (core rule set) |
| 150 requests at a gentle pace (100 per 5 minutes allowed) | Blocked after the limit | 1 to 145 returned 200; 146 to 150 returned 403 (`rate-limit-per-ip`). WAF counts with a short delay. |
| API request with no sign-in token, through CloudFront and directly | Refused | 401 both times |
| Function test event without the secret header | Refused | 403 Forbidden |
| Signed-in note save on the live site | Success | Status 201; note listed |
| Forced function error (malformed test event) | Alarm and email | Alarm went to In alarm; email arrived in about 5 minutes |

Screenshots for each test are in the `evidence` folder, and the full write-up is in `docs/AWS_Project_Evidence.pdf`.
