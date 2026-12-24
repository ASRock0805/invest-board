# ADR-0001: Dual-Target Monorepo

## Context

One generated HTML template served both sites; shared logic was untestable and drift-prone.

## Hypothesis

Extracting a shared domain and design system into a monorepo will keep both sites consistent and unit-testable while preserving offline singlefile delivery.

## Experiment & Empirical Evidence

Dual-target builds succeed; singlefile external references = 0; shared components render identically on both sites.

## Decision

Adopt npm-workspaces monorepo with apps/dashboard, apps/portfolio, packages/domain, packages/design-system.

## Consequences & Falsifiability

Consistency and testability improve; build complexity rises. Falsified if singlefile cannot stay zero-CDN or sites diverge visually.
