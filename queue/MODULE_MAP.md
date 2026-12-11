# Module map

## Capabilities

Install `tigr-queue` with `daomai install tigr-queue` and import `queue`. There are no external module dependencies. The release declares Windows x64 and Linux x64.

| Task | Public API | Source |
| --- | --- | --- |
| Queue strings in insertion order with a fixed maximum capacity | `Queue(capacity)`, `push`, `pop` | `queue.tg` |
| Detect backpressure or inspect queue occupancy | `push`, `size`, `is_full`, `is_empty` | `queue.tg` |
| Discard queued work while retaining capacity | `clear` | `queue.tg` |

Use this queue in single-threaded cooperative code. If empty strings are valid items, check `is_empty()` before `pop()` because an empty queue returns the same string.

See the [consumer example](README.md#import).

Generated from the current .tg source tree for **tigr-queue**.

- Distribution/import identifiers: `queue`

## Source ownership

- `queue.tg`

## Public API

- `queue.tg` — `clear(self)`
- `queue.tg` — `is_empty(self)`
- `queue.tg` — `is_full(self)`
- `queue.tg` — `pop(self)`
- `queue.tg` — `push(self, value: str)`
- `queue.tg` — `size(self)`

## Dependencies

- No import edges found.
