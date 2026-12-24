# ADR-0006: Static Quick Lookup with Anonymized Prompts

## Context

Users need arbitrary-ticker lookup beyond the watchlist, but no backend may be introduced and portfolio context must stay private.

## Hypothesis

Client-side token classification, 404-safe external URL templates, and weight-only prompt generation satisfy lookup and privacy simultaneously.

## Experiment & Empirical Evidence

Unit tests cover Taiwan/bond-ETF/US/keyword classification, combination parsing, link building, and anonymized prompts.

## Decision

Ship QuickLookupDialog on both sites; external links open in new tabs; prompts carry symbols and percents only.

## Consequences & Falsifiability

Useful lookup with no server and no leakage. Falsified if external URL templates begin returning 404 for valid symbols.
