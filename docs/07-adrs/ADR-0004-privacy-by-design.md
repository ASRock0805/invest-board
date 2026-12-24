# ADR-0004: Privacy-by-Design Anonymized Public Portfolio

## Context

The owner needs rich portfolio tooling while the public site must never expose real holdings.

## Hypothesis

A public anonymized demo plus local-only import/export satisfies both needs with zero server trust.

## Experiment & Empirical Evidence

Privacy scans of the deploy repository find no holdings, amounts, or identifiers; import validation tests pass.

## Decision

Public build ships demo data only; personal data stays in browser storage with sandbox fallback.

## Consequences & Falsifiability

Strong privacy boundary. Falsified if any personal figure reaches the public repository.
