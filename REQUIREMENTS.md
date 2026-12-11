# Requirements: ai-memory

## Measurement tier

MS-1 of the measurement standard (audit 2026-12-09 wave 2). One row per workspace member.

| crate | tier | why | N/A items |
|-------|------|-----|-----------|
| ai-memory-core | T2 | core domain types and errors shared by every crate | MS-7 (no distributed binary), MS-12 (no telemetry) |
| ai-memory-store | T2 | SQLite storage engine with single-writer actor | MS-7 (no distributed binary), MS-12 (no telemetry) |
| ai-memory-wiki | T2 | wiki file store, watcher, git versioning | MS-7 (no distributed binary), MS-12 (no telemetry) |
| ai-memory-mcp | T2 | MCP server transport and tool router | MS-7 (no distributed binary) |
| ai-memory-hooks | T2 | hook ingress and sanitisation | MS-7 (no distributed binary) |
| ai-memory-llm | T2 | LLM provider clients | MS-7 (no distributed binary), MS-12 (no telemetry) |
| ai-memory-consolidate | T2 | ingest/query/lint consolidation pipeline | MS-7 (no distributed binary), MS-12 (no telemetry) |
| ai-memory-web | T2 | read-only wiki HTTP browser | MS-7 (no distributed binary) |
| ai-memory-cli | T2 | shipped CLI entry point | MS-12 (no telemetry) |
| ai-memory-workstream | T2 | harness adapters and launch planning | MS-7 (no distributed binary), MS-12 (no telemetry) |
| ai-memory-test-support | T1 | dev-only test helpers, never shipped | MS-6 (test-only), MS-7 (never shipped), MS-12 (no telemetry) |
| ai-memory-eval | T1 | offline A/B eval harness | MS-6 (offline harness), MS-7 (never shipped), MS-12 (no telemetry) |
