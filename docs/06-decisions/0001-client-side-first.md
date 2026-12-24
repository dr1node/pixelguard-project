# ADR 0001: Client-Side-First MVP

- Status: Proposed
- Date: 2026-12-24

## Context
PixelGuard handles image files that may contain sensitive metadata. Uploading files to a server introduces additional privacy risks, costs, and complexity.

## Tentative decision
Prioritize browser-side processing for the core MVP workflow.

## Positive consequences
- Files can remain on the user's device.
- No image upload or storage infrastructure is required.
- Initial operating costs are lower.

## Negative consequences
- Performance depends on the user's device and browser.
- Browser image APIs are not fully consistent.
- Browser memory becomes an important constraint.

## Validation plan
Build a small prototype to test large files, browser compatibility, and metadata support before treating this decision as final.
