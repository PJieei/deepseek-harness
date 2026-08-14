# Agent Note: Fetch carrier falls back when browsers lack modern platform primitives

Status: implemented

English | [中文](2026-08-14-apiproxy-legacy-browser-primitives.zh.md)

## Problem

The browser fetch carrier (`packages/host/apiproxy/src/fetch/client.ts`, the `./client` channel every browser RPC rides) relied on three platform APIs that are not universally available on the supported LAN-over-HTTP deployment posture: `crypto.randomUUID` exists only in secure contexts (HTTPS or loopback), and `AbortSignal.timeout` / `AbortSignal.any` landed in 2022/2023 engines. On an insecure-origin or pre-2023 browser every unary RPC failed in the carrier itself — `crypto.randomUUID is not a function` and `AbortSignal.any is not a function` — taking down arbitrary features (provider directory, agent presets, anything that calls the API directly through `AbstractApiClient`).

## Decision

The carrier keeps its native paths whenever the engine provides them and falls back only when a primitive is absent, all inside `fetch/client.ts` with no new exports and no new dependencies:

- `randomUuid()` returns `crypto.randomUUID()` when present; otherwise builds an RFC 4122 v4 UUID from `crypto.getRandomValues`, which every engine exposes on every origin. Drives `AbstractApiClient.mintRpcId`.
- `timeoutSignal(ms)` returns `AbortSignal.timeout(ms)` when present; otherwise a controller aborted by a one-shot timer.
- `anySignal(signals)` returns `AbortSignal.any(signals)` when present; otherwise a composite controller aborted by the first aborted source, adopting that source's reason — the same first-reason semantics the native API documents.

The fallbacks mirror the equivalent client-side helpers used by `dsh-client-connection` (`client/random-uuid.ts`), which contribute the same compatibility goal; the carrier cannot import them because it is the wire-protocol base the connection package re-exports, not a consumer.

## Alternatives considered

- **Depend on `core-js` or another polyfill package**: rejected — a maintained polyfill would cover the whole matrix, but one hand-rolled fallback list is ten lines per primitive here, and a dependency would ride the browser bundle of every consumer of the base channel.
- **Reuse `dsh-util/timeout` / connection helpers**: rejected — `util/timeout` runs on the Node side of the product, and the connection package is a consumer of this channel, so importing upward would invert the dependency direction.

## Consequences

- Pre-2023 engines and insecure-origin (LAN HTTP) deployments run every unary RPC through the native path when available or the fallback otherwise, with identical v4 UUID and first-reason-abort semantics.
- The regression test (`tests/fetch-carrier.spec.ts`, legacy-browser fetch carrier) removes all three primitives from the runtime with property descriptors and proves a full unary round trip still succeeds; 36/36 carrier tests, repo typecheck, lint, and build pass.
- No public API, wire format, or documented config changes.