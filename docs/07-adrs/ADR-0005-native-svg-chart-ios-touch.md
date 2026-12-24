# ADR-0005: Native SVG Charts and iOS Touch Isolation

## Context

Canvas chart libraries add weight and opaque touch behavior; iOS Safari pinch zoom hijacked two-finger measurement.

## Hypothesis

Hand-built SVG with non-passive touch/gesture listeners and an isPinchingRef lock will deliver scrub, drag, pinch, and measure modes without a chart dependency.

## Experiment & Empirical Evidence

Device tests: single-point readout, drag range, measure mode, and pinch lock verified; bundle stays singlefile-compatible.

## Decision

Implement LineChart in the design system with touch-action pan-y and gesture interception.

## Consequences & Falsifiability

Full control, zero chart CDN. Falsified if pinch remains unreliable on real iOS hardware.
