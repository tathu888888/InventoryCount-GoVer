# Cleanroom Stock Reconciler

A small educational Go application that demonstrates how to compare recorded stock against counted stock and generate reconciliation documents.

This repository is designed for public sharing as a generic training example.

## Features
- Load count lines from JSON
- Split variances into outbound and inbound reconciliation documents
- Aggregate totals by product
- Keep batch/lot-level detail entries
- CLI output as formatted JSON
- Minimal web UI for uploading sample data and viewing generated documents

## Quick start

```bash
go run ./cmd/reconcile --in sample/input.json
```

Start the web UI:

```bash
go run ./cmd/reconcile --serve
```

Then open `http://localhost:8080`.

## Input format
See `sample/input.json`.

## Notes
- This is a generic training sample.
- Product names, fields, and structure are intentionally generalized.
- No ERP-specific APIs are used.
