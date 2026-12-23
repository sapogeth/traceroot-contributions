# TraceRoot Contributions

An evidence index for upstream TraceRoot, Harbor, Personal Agent Bench, and AgentBus proposals submitted by [@sapogeth](https://github.com/sapogeth).

<picture>
  <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="docs/visuals/workflow-mobile.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/visuals/workflow.png">
  <source media="(max-width: 600px)" srcset="docs/visuals/workflow-mobile.gif">
  <img src="docs/visuals/workflow.gif" alt="One proposed TraceRoot ingest path decodes an OTLP batch, normalizes nullable input and preserves valid spans for staging." width="1200">
</picture>

[PR index](#pull-requests) · [OTLP ingest](#otlp-ingestion-reliability) · [Harbor import](#harbor-dataset-import-reliability)

## How to review

Open a PR below for its patch, reproduction and review status. The diagram illustrates [TraceRoot #3867](https://github.com/traceroot-ai/traceroot/pull/3867), a proposed fix for explicit nulls during transformation. Benchmarks in the notes are contributor-reported local workloads. AgentBus Cockpit #140 merged upstream on Dec 23, 2026. The other five PRs were open at the latest check.

## Pull requests

| Project | Contribution | Pull request |
| --- | --- | --- |
| TraceRoot | Preserve valid spans when OTLP JSON contains explicit nulls | [#3867](https://github.com/traceroot-ai/traceroot/pull/3867) |
| TraceRoot | Speed up project-scoped trace existence lookups in the ingestion worker | [#3886](https://github.com/traceroot-ai/traceroot/pull/3886) |
| TraceRoot | Reduce peak memory allocations during credential redaction | [#4193](https://github.com/traceroot-ai/traceroot/pull/4193) |
| TraceRoot Harbor | Verify dataset snapshots before registering evaluation runs | [#23](https://github.com/traceroot-ai/traceroot-harbor/pull/23) |
| Personal Agent Bench | Preserve missing Harbor grades as verifier failures | [#12](https://github.com/traceroot-ai/personal-agent-bench/pull/12) |
| AgentBus Cockpit | Preserve the latest conversation turn while loading older history | [#140 · merged](https://github.com/StaysUp/agentbus-cockpit/pull/140) |

## OTLP ingestion reliability

Explicit nulls in OTLP collections and attributes could fail transformation and interrupt a batch. The patch handles those values and adds a regression case that verifies valid sibling spans still get processed. Local verification covered 186 transformer tests and nine ingestion robustness tests. [Pull request and verification](https://github.com/traceroot-ai/traceroot/pull/3867)

## ClickHouse ingestion performance

A batch containing only child spans checks whether the trace already exists before it creates a placeholder. For that project-scoped existence check, the patch removes `FINAL` while keeping the distinct trace IDs. The change relies on TraceRoot's shipped table schema, where deduplication cannot remove the last visible row for a matching key. The review checked the shipped schema against live ClickHouse and measured both the query and a local Celery-backed workload. [Pull request and benchmarks](https://github.com/traceroot-ai/traceroot/pull/3886)

## Credential redaction performance

The redactor streams candidate offsets for trace fields above 64 Ki characters, preserving credential matching and replacement behavior. In a local benchmark with a 2.15 MB OTLP batch, peak traced Python allocations fell by **14.3%**, from 3,163,665 to 2,709,923 bytes. [Pull request and benchmarks](https://github.com/traceroot-ai/traceroot/pull/4193)

## Trace Detail investigation

Reproduced a case where Trace Detail hides a persisted parent span until the root arrives. The worker retains the first rootless batch's provisional trace start. When a later batch contains a span that started more than one hour before that provisional start, the reader's time filter omits it. The reproduction used the actual OTLP ingestion route, S3-compatible storage, Redis-backed Celery, and the project's ClickHouse migrations. [Reproduction comment on #3947](https://github.com/traceroot-ai/traceroot/issues/3947#issuecomment-7777346387)

A local Bloom-indexed prototype restored the missing spans and passed all 11 original scenarios plus two assertions from a forced root/parent write interleaving, including with the change from #3886 applied. In a synthetic 12-partition fixture with four concurrent readers, the Bloom index cut an ordinary pending trace read from 393,218 rows in the unindexed prototype to 2 rows. Upstream already read 2 rows, and p50 still rose from 23.82 ms upstream to 34.52 ms with the index. Live ClickHouse tests also showed that a worker-side rewrite can retain a stale placeholder or replace the root, depending on how it versions the row. The investigation is at the maintainer-discussion stage, with a separate earliest-span bound as the next design to evaluate. [Reproduction comment on #3947](https://github.com/traceroot-ai/traceroot/issues/3947#issuecomment-7777346387) · [Related ingestion change #3886](https://github.com/traceroot-ai/traceroot/pull/3886)

## Harbor dataset import reliability

Concurrent imports could register an evaluation run against a dataset snapshot containing cases from another job. The proposed fix reads back the immutable version and verifies case IDs, inputs, and metadata before registering the run. If the snapshot differs, the importer retries against an explicit base and uses a stable repair key so a later retry can reuse the matching version. Local verification covered 13 focused regression cases and a CLI replay that simulated lost responses over loopback HTTP. The default suite passed 160 tests. [Pull request and verification](https://github.com/traceroot-ai/traceroot-harbor/pull/23)

## Harbor verifier correctness

When the benchmark world failed to export a grade, the upstream verifier emitted valid zero rewards. The patch leaves rewards absent so Harbor records a verifier exception. In a local Docker comparison with Harbor 0.28.0 and a rebuilt pre-split world, upstream recorded valid zero rewards and the patched verifier produced `RewardFileNotFoundError`. Bayline calibration classified both runs as infrastructure failures, so this change concerns Harbor rewards and their downstream consumers. The original stale image from the report was unavailable. [Pull request and reproduction context](https://github.com/traceroot-ai/personal-agent-bench/pull/12) · [Original report](https://github.com/traceroot-ai/personal-agent-bench/pull/11)

## AgentBus conversation history

A history page could arrive after a newer refresh and drop the newest turn. The patch rechecks freshness before publishing and preserves deeper history together with its cursor when the heads match. OpenAI Codex investigated, authored, and tested the patch. The PR adds regression coverage. The reported full-suite result includes existing upstream tests, and the browser replay used controlled responses. [Upstream PR #140](https://github.com/StaysUp/agentbus-cockpit/pull/140)
