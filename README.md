> **Release mirror.** This repository is a read-only snapshot of
> `conformance` 1.0.9, published from Overturo's main
> development repository. Issues and pull requests are welcome here; accepted
> changes are ported upstream and appear in the next release snapshot.
> Security reports: see [SECURITY.md](./SECURITY.md).

# Conformance corpus

Shared fixtures every Overturo client is tested against. Each directory is one corpus:

- `api_responses/` — recorded API exchanges keyed by `operationId`, validated against the published OpenAPI document; what client tests stub (see its README for the placeholder grammar).
- `discovery/` — the flow-disclosure inventory a client decodes before a decision session exists.
- `signed_records/` — signed receipt and record envelopes with fixed key material, for verification round-trips.
- `fixtures/` — authorization decision fixtures for the round-trip conformance check (`test_corpus_roundtrip.py`).
- `brand_colors/` — the brand colour rule, case by case (`cases.json`): which label a colour takes, whether it is refused, and whether it stands out from the light and the dark page or needs an edge. Written by hand; the server's rule, the workspace hint and `@overturo/js`'s `brandButtonStyle` are all tested against it.
- `name_check/` — the rule that compares the name a signer's wallet shows with the name an organisation wrote for that signer, case by case (`cases.json`, with the rule's version): what is not a difference (letter case, accents, hyphens, apostrophes, spacing), and what never matches. Written by hand, with made-up names; the server's rule is tested against every row. An application that asks through the interface receives the values once and compares for itself: these rows are the rule to hold its own comparison to.

## `elicitation/` — the decision shapes a tool call takes

Generated from the Ruby reference (`Oap::Elicitation::ResponseBuilder`,
`Oap::Canonical`) by their specs (`UPDATE_FIXTURES=1 bin/rspec
spec/services/oap/elicitation/response_builder_spec.rb spec/services/oap/canonical_spec.rb`);
the committed files must equal the builder's output (the spec is the drift gate).
`@overturo/mcp-authorize`'s builder and canonicaliser are tested against them.

- `url_error_data.json` — MCP 2025-11-25 "URL elicitation required" (`-32042`) error data: exactly one URL-mode elicitation.
- `input_required.json` — MCP 2026-07-28 input-required result with one URL-mode `elicitation/create` request under `decision` and the opaque `requestState`.
- `pending.json` — the pending tool result for a client that declared no URL elicitation: `structuredContent.held`, the decision id and URL, the expiry, the trigger and the next step.
- `context_hash_cases.json` — `{context, canonical, sha256}` rows: the canonical JSON (sorted keys, no insignificant whitespace, string numbers) and its hex digest, which is a receipt's `context_hash`.
