# Security policy

To report a vulnerability in ARCNM, email **security@arcnm.io**. Encrypted
mail is welcome; ask for a key in your first message if you need one.
Reports in English or German.

Please don't open a public issue, post in a forum or describe the issue on
social media until a fix is released.

The same contact is published at
[`/.well-known/security.txt`](https://arcnm.io/.well-known/security.txt)
(RFC 9116). The full policy is at
[arcnm.io/docs/security](https://arcnm.io/docs/security).

## What to include

- The affected endpoint, page or feature: for the API, the method and path;
  for the web app, the URL.
- Steps to reproduce, ideally a minimal request or script, with any
  `X-Request-ID` values from the responses you saw.
- The impact you believe an attacker could achieve.
- Whether you accessed, changed or kept any data that isn't yours. Please
  stop at the proof and go no further.

## Testing

Testing against accounts and data you own is fine. Please don't test against
other customers' tenants, run denial-of-service traffic, or use automated
scanners at a rate that degrades the service for others.

In scope: `arcnm.io`, `api.arcnm.io` (REST and the MCP server at
`/mcp-server/mcp`), the web application and the documentation. Out of scope:
third-party services ARCNM relies on (report those to their owners), and
findings that need physical access to a user's device.
