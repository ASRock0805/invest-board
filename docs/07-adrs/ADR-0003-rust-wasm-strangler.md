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
