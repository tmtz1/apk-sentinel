# APK Sentinel availability and pricing

**0.005 USDC per APK on Base mainnet.**

- Pay per APK: **5000 atomic units** of canonical Base USDC via x402 v2 exact.
- No expiration, subscription or recurring charge.
- Endpoint: `POST https://api.willowbirdie.com/v1/apk/triage`.

Read the [canonical status](product-status.json) and the live unsigned payment challenge before signing. The server can pause new admission if the analysis pipeline is unavailable. HTTP 402 requests payment; HTTP 202 means admission, not successful analysis. Never pay by an unsolicited direct transfer.

## Scope and verification

This is a paid API for APKs you are authorized to analyze. Browser uploads, confidential/private-data intake and unrestricted general-customer intake are not enabled. APKs are analyzed statically, not installed or executed. A risk score is not a guarantee that an APK is safe or malicious.

The corrected API and queue are deployed. The synthetic production pipeline, cleanup and paused rollback were verified. At activation, public readiness and the unsigned challenge were checked for the advertised network and amount. No new paid transaction was submitted as part of this activation; these checks do not claim a new mainnet settlement test. Earlier isolated payment tests are historical evidence, not a promise of uptime or successful analysis.

## Failed or uncertain analysis

For payment or analysis problems, contact [admin@willowbirdie.com](mailto:admin@willowbirdie.com). This address is monitored for the API; no response-time SLA is promised. Provide the job ID and public transaction hash, if available. Do not send APKs, signed payment headers, result tokens, credentials or private keys.

Do not pay again or create a second authorization after a timeout or ambiguous failure. Poll an existing result when possible, then ask support to reconcile it. An abandoned job is a terminal failure, not a successful report. Refunds and no-charge retries are not automatic; verified cases require operator review and an explicitly approved remedy. This service does not establish a guaranteed retention period or data-residency SLA; see [security and data handling](security.md).
