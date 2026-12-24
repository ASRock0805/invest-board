# ADR-0003: Rust/WASM Strangler Fig

## Context

Calculation logic existed only in Python; browser-side recomputation and long-term performance were uncertain.

## Hypothesis

A Rust core verified against Python fixtures can be adopted incrementally without risking production correctness.

## Experiment & Empirical Evidence

Cargo parity tests pass within <= 1e-4 / <= 0.01; CI builds wasm32 target successfully.

## Decision

Add crates/invest-core behind parity gates; Python remains production entry until full equivalence.

## Consequences & Falsifiability

Safe migration path. Falsified by any parity breach beyond tolerance on real fixtures.


## Rust Parity Status: Verified Reference & Parity Core

Production schedule remains on Python for dynamic watchlist agility; WASM
build retained as optional client-side acceleration. Parity fixtures cover
006208.TW, 0050.TW, 0056.TW, 2330.TW, and an 80-session short-history
boundary series within <= 1e-4 (floats) and <= 0.01 (money).

## Watchlist Configuration

Edit `config/watchlist.json` (symbol, name, market tw/us, asset_type
etf/stock, optional thresholds) and rerun the pipeline; no Python or
frontend code changes are required to add, remove, or replace symbols.
