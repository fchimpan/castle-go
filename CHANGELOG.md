# Changelog

## Unreleased

- Regenerate the SDK from Castle's updated OpenAPI definition. `api.Event.Signals`
  now maps signal names to entries with a `Triggered` flag. Read
  `TriggeredSignals` for the list of triggered signal names and custom signal IDs.
- Use `Event.Scores.AccountAbuse` for the account abuse score. Castle deprecated
  `Event.Risk` and removed the account sharing, multi-accounting, spoofed device,
  spoofed location, and unified fields from event scores.
- The upstream schema removed unused aggregation and metadata models, including
  `api.AggregationRequest`, `api.FormulaRequest`, and `api.Metadata`. SDK endpoint
  methods are unchanged.

## v0.1.0

- Add `VerifyWebhookSignature` and `ErrWebhookVerification` for Castle webhook
  authentication using raw body bytes and the selected signing secret. This
  additive feature requires no migration.

## v0.0.1

Initial release of the unofficial Castle SDK for Go. Requires Go 1.27.3 or later.

- Generate models and HTTP calls from the checked-in official OpenAPI specification.
- Provide a shared client with Basic authentication, context cancellation, injectable HTTP clients, configurable response size limits, and safe errors.
- Support JSON and CSV responses, bodyless successes, dataset metadata, and presigned download locations without following redirects with Castle credentials.
- Regenerate both the API client and public endpoint methods through `go generate ./...` using a pinned toolchain and an unchanged upstream snapshot.
- Verify operations and serialization with synthetic local HTTP fixtures, race detection, static analysis, and generation checks in CI.

The public API is experimental and may change in subsequent v0 releases.
Live Castle service verification has not been performed for this release.
