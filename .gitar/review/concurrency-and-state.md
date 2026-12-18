# Concurrency and shared state

Gitar already reviews for race conditions, check-then-act bugs and unsynchronised shared state. This file adds two patterns and the repository's concurrency model.

## Scope

Code under `[[SOURCE_PATHS]]` that uses threads, goroutines, async tasks, locks or shared mutable state.

## Also flag

- A lock held across a network call, file I/O or database query.
- A goroutine or async task started without cancellation, error handling or a bound on concurrency.

## Repository facts

- Concurrency model: `[[CONCURRENCY_MODEL]]` (for example single-threaded event loop, worker pool, actor system).
