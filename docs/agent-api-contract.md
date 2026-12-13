# APK Sentinel — API contract and verification boundary

**The paid API is enabled under the current published terms.** See [status](product-status.json) and [availability](pricing.md). Private/confidential samples remain outside the service scope.

## Production request flow

Check [readiness](https://api.willowbirdie.com/readyz) and [current terms](product-status.json). The December 13, 2026 launch check confirmed an unsigned HTTP 402 offer for 0.005 USDC (5000 atomic units) on Base mainnet (`eip155:8453`). No expiration applies to the offer; individual payment authorizations and result access still have time limits. If readiness fails or the challenge differs, stop before signing.

## Historical public observation

An empty unpaid `POST https://api.willowbirdie.com/v1/apk/triage` returned **402**, not an analysis report, on September 24, 2026 (America/Chicago). The `PAYMENT-REQUIRED` header is base64-encoded JSON describing an x402 v2 challenge. Inspect its `accepts` entries for scheme, network, asset, amount, recipient and timeout. Do not hardcode historical pricing.

The observed JSON body has an `error` string and a `paymentRequired` object. It is **not** the previously illustrated nested `error.code/message/request_id` shape. The [OpenAPI document](openapi.json) records the observed 402 response and the [report schema](schemas/analysis-report.schema.json) describes published report artifacts.

The JSON body is a server convenience representation with v1-style field names (`paymentRequired.maxAmountRequired`); it is **not** the decoded v2 header, which uses `accepts[].amount`. In the [captured observation](../tests/fixtures/unpaid-402-observation.json) from 2026-09-25T03:04Z, the body and decoded header agreed on scheme, network, asset and amount. The recipient is replaced with `REDACTED_PUBLIC_RECIPIENT` and some header fields are omitted, as listed in the fixture. This record describes one past response. It does not promise future values or define a paid-client contract.

An unpaid inspection (no upload, signature or payment):

```sh
curl --max-time 20 --request POST --dump-header challenge.headers \
  --output challenge.json https://api.willowbirdie.com/v1/apk/triage
```

Treat challenge headers as untrusted data; this command does not authorize responding with payment. Do not paste signed payment headers into logs or support requests.

## Deployed paid flow and verification limits

The corrected API and queue use the following exchange. Deployment, unpaid challenge and synthetic pipeline checks passed; no new paid mainnet transaction was performed at launch. Availability is not a guarantee of successful settlement or analysis:

1. One APK is sent as multipart field `file`, with a lowercase SHA-256 in `X-APK-Sentinel-Request-Digest` and an x402 payment payload in `PAYMENT-SIGNATURE`.
2. The API returns **202 admission**, not an immediate 200 report. The body includes `job_id`, `artifact_sha256`, `artifact_bytes`, `result_token`, `result_url`, and `status: queued`. `PAYMENT-RESPONSE` carries the encoded settlement result when available.
3. Poll the returned `GET /v1/apk/triage/{job_id}/result` URL with `X-APK-Sentinel-Result-Token`. Keep the token private. A 202 poll is nonterminal; a 200 contains a terminal result envelope, which can report `abandoned` with `error.code: lease_expired` rather than success. Admission and settlement are not proof of successful analysis. Inspect the result's analysis outcome and partial markers.
4. Source error bodies include `{"error":"invalid_upload"}` and framework `{"detail":"..."}` responses. Payment errors, digest conflicts, 413 size limits, unavailable/expired results, and facilitator failures are distinct conditions. Clients must inspect the actual error and request support for ambiguous outcomes rather than automatically pay again.

The old synchronous 200-only description was misleading. `/healthz` and `/readyz` were verified publicly at activation. `/v1/apk/preflight` is not established by this activation check.

## Ambiguous failure and duplicate-payment safety

Do **not** automatically replay a paid POST after a timeout, disconnect, 409, or ambiguous server failure. Preserve the original admission/settlement identifiers privately, poll a known result URL when available, and request operator reconciliation otherwise. Do not create a new payment authorization to “try again.” The inspected source contains binding/replay checks, but that is not a documented idempotency guarantee or a guarantee that ambiguous payments can be retried safely.

No cancellation API, automatic refund, retry interval, public busy-service SLA, or end-to-end timeout guarantee is established by this review. The observed challenge's payment timeout is not an analyzer-runtime promise. The application caps each APK at 125 MiB. This is not a guarantee that every upload up to the cap will pass ingress and analysis limits. Result access is time-limited: HTTP 404 means unavailable and HTTP 410 means expired. Neither proves deletion.

## Report interpretation

Use the [report guide](report-guide.md) for evidence references, score arithmetic, truncation and version limits. Static analysis does not execute an APK or fetch extracted URLs. [Support](contact.md) is available without a response-time SLA. See [data-handling limits](security.md).

A paid client example is deliberately withheld until deployed headers, request limits, terminal result/error schemas, cleanup, settlement and safe reconciliation are verified together. An invented example would be worse than a clearly marked incomplete contract.
