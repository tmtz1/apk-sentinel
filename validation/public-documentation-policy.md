# Public documentation checks

`product-status.json` is canonical; `docs/product-status.json` must be identical. Schema 1.1 distinguishes endpoint reachability from verified paid availability: `payment.enabled: null` means unknown, not disabled. A historical challenge price is not a current offer.

Production requires current non-expiring terms (`test_ends: null`), an enabled endpoint and a matching observation of 5000 atomic Base USDC. Observation timestamps document the launch check, not an uptime guarantee. The scheduled job checks live readiness and the unsigned challenge separately.

An active `limited-beta` record requires callable endpoint, explicitly enabled payment, current terms, a future terms expiry, and verification no older than seven days (UTC). Future-dated verification is rejected. Paused, expired and unverified records are valid but must not advertise enabled payment. An honest unavailable state passes structural checks and prints an availability warning, separate from analyzer correctness.

The daily and manually dispatched workflows run `scripts/validate_public.py --live`. In production this checks `/readyz` and the unsigned triage challenge. It never uploads an APK, pays, renews terms or rewrites observation dates. Push and PR checks are offline.

The renderer generates ordinary HTML, canonical URLs, sitemap and status banners from Markdown and canonical JSON. Run `python scripts/render_docs.py` after editing their sources; `--check` rejects stale generated pages. Markdown remains available for agents.

Report checks validate every published example against the public schema, then check finding/indicator evidence, unique finding/contribution references, score arithmetic and duplicate copies. Tests deliberately corrupt reports and exercise truncation flags. These checks do not run the private analyzer or establish operational containment.

The exported report schema was inspected against local source on September 24, 2026. No private analyzer implementation or private data is included. The launch verified readiness, the unsigned price and synthetic processing separately. Complete paid-response schemas and historical report provenance remain separate work.
