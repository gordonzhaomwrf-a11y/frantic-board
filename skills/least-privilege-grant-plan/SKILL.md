# Least-Privilege Grant Plan Skill

## Overview
This runx skill provides a governed HTTP tool to generate a least-privilege grant plan for cloud IAM policies. It accepts a resource identifier and a list of required actions, and returns a minimal set of permissions required to perform those actions without granting excessive access.

## Usage
```bash
runx skill run skills/least-privilege-grant-plan --input '{"resource": "arn:aws:s3:::example-bucket", "actions": ["s3:GetObject", "s3:ListBucket"]}'
```

## Tool: generate_plan
- **Method**: POST
- **URL**: `https://api.runx.ai/v1/least-privilege/plan`
- **Input**: `resource` (string), `actions` (array of strings)
- **Output**: JSON object with `policy_document` and `explanation`

## Edge Cases & Guidance
- **Receipt**: Every invocation produces a sealed receipt. Always call `runx verify <receipt>` to confirm integrity.
- **Sealed**: The tool output is sealed with the request hash; tampering will be detected.
- **Authority**: The tool uses the agent's identity token; ensure the token has been issued for the target cloud provider.
- **Scope**: Resource ARN must be fully qualified (e.g., `arn:aws:s3:::bucket`). Partial ARNs will be rejected.
- **Failure**: If the API is unreachable, the skill returns an error with a retry hint. Do not silently ignore.
- **Retry**: Use exponential backoff with jitter for transient failures. Maximum 3 retries.
- **Rate Limit**: API rate limit is 100 requests per minute per agent. Respect `Retry-After` headers.
- **Timeout**: Set HTTP request timeout to 30 seconds. Consider splitting large action sets (over 50 actions).
- **Idempotency**: The same input always returns the same plan. Use `idempotency_key` for re-requests to avoid duplicate grants.

## Example Response
```json
{
  "policy_document": {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Action": ["s3:GetObject", "s3:ListBucket"],
        "Resource": "arn:aws:s3:::example-bucket/*"
      }
    ]
  },
  "explanation": "Only GetObject and ListBucket on the specific bucket are required. All other actions denied."
}
```

## Error Codes
| HTTP Code | Meaning |
|-----------|---------|
| 400 | Invalid input (missing resource or actions) |
| 401 | Unauthorized token |
| 403 | Resource not accessible |
| 429 | Rate limit exceeded |
| 500 | Internal server error |

## Security
- Do **not** hardcode tokens in X.yaml. Use environment variable `RUNX_AUTH_TOKEN`.
- The skill never logs the policy document to stdout; use `runx logs` for debugging.
