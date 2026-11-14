# Implementation Queue

> Deferred work, captured mid-session, picked up deliberately. Managed by `/queue`;
> convention: `$CLAUDE_HARNESS_DIR/notes/implementation-queue.md`. Hand-editing is fine.

## Queued

### Support Pest 5 / PHPUnit 13 / PHP 8.4+ in the constraint matrix
- **Added**: 2026-08-07 · harness health & efficiency session — apps are queued to upgrade to Pest 5 for Tia; consuming apps can't move until this package allows it
- **Tier**: SOLO
- **Why deferred**: harness-wide decision made first; per-package constraint widening is independent work
- **Context**: current: php ^8.3, pest ^4.0. Widen composer constraints to include pest ^5 / phpunit ^13 / php 8.4+ and run the suite on the new matrix. Research + decisions: $CLAUDE_HARNESS_DIR/notes/harness-health-research-2026-08.md. Canonical checkout (the ~/dev/packages/yikes clone is stale — do not duplicate there)

### Extract the tool pill, picker and screenshot capture into a shared JS package
- **Added**: 2026-11-14 · Frontage v1 spec (`~/dev/php/packages/robinsonryan/frontage/docs/spec/frontage-v1.md`, decision 26, ledger YX1)
- **Tier**: LIGHT
- **Why deferred**: lands with the Frontage build, which needs helm's page dock to reuse the pill.
- **Context**: move `useDraggableFab.ts`, `useElementPicker.ts` (made multi-select), `usePendingScreenshots.ts` and the snapdom capture from `YikesFab.vue` into `@robinsonryan/capture`; yikes keeps identical behaviour; helm consumes it. Carry over the Android fix found in the Frontage prototype: while picking, lay a transparent button over each pickable region so a tap never lands on plain text (Chrome's Touch to Search).

## Blocked

## Archive
