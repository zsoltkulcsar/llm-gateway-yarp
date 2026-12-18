# LLM gateway on YARP

Put rate limits, privacy controls, and per-team spending behind one model endpoint.

**Status** · Project brief. Implementation and benchmark results are pending.

## Problem

Teams lack visibility into LLM spend, sensitive data can reach provider prompts, and provider outages interrupt applications.

## Proposed implementation

Use YARP for provider routing and fallback. Apply team keys and rate limits, redact PII before forwarding, scope caches by team, and record token usage, costs and OpenTelemetry signals without logging raw prompts.

## Evaluation plan

Compare cached and uncached runs. Track cache hit rate, cost per team, and added p95 latency against direct requests.

## Stretch goal

Stress the gateway with k6 and observe how fallback affects latency.
