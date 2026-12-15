# My TraceRoot contributions

A portfolio of public contributions by [@sapogeth](https://github.com/sapogeth) across TraceRoot and Personal Agent Bench. The linked pull requests contain the code, review discussions, and current status.

| Project | Contribution | Pull request |
| --- | --- | --- |
| TraceRoot | Preserve valid spans when OTLP JSON contains explicit nulls | [#3867](https://github.com/traceroot-ai/traceroot/pull/3867) |
| TraceRoot | Speed up project-scoped trace existence lookups in the ingestion worker | [#3886](https://github.com/traceroot-ai/traceroot/pull/3886) |
| Personal Agent Bench | Preserve missing Harbor grades as verifier failures | [#12](https://github.com/traceroot-ai/personal-agent-bench/pull/12) |

## OTLP ingestion reliability

Explicit nulls in OTLP collections and attributes could fail transformation and interrupt a batch. The patch handles those values and adds a regression case that verifies valid sibling spans still get processed. Local verification covered 186 transformer tests and nine ingestion robustness tests. [Pull request and verification](https://github.com/traceroot-ai/traceroot/pull/3867)

## ClickHouse ingestion performance

A batch containing only child spans checks whether the trace already exists before it creates a placeholder. For that project-scoped existence check, the patch removes `FINAL` while keeping the distinct trace IDs. The change relies on TraceRoot's shipped table schema, where deduplication cannot remove the last visible row for a matching key. The review checked the shipped schema against live ClickHouse and measured both the query and a local Celery-backed workload. [Pull request and benchmarks](https://github.com/traceroot-ai/traceroot/pull/3886)

## Harbor verifier correctness

When the benchmark world failed to export a grade, the upstream verifier emitted valid zero rewards. The patch leaves rewards absent so Harbor records a verifier exception. In a local Docker comparison with Harbor 0.28.0 and a rebuilt pre-split world, upstream recorded valid zero rewards and the patched verifier produced `RewardFileNotFoundError`. Bayline calibration classified both runs as infrastructure failures, so this change concerns Harbor rewards and their downstream consumers. The original stale image from the report was unavailable. [Pull request and reproduction context](https://github.com/traceroot-ai/personal-agent-bench/pull/12) · [Original report](https://github.com/traceroot-ai/personal-agent-bench/pull/11)
