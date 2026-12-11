# tigr-queue

Small bounded FIFO queue for safe cooperative workers in Tigr. Its behavior
is the allocation-conscious, explicit subset shared by Rust Tokio `mpsc` and
Go buffered channels: producers receive backpressure when capacity is full,
and consumers remove values in insertion order.

## Capabilities

Install `tigr-queue` with `daomai install tigr-queue` and import `queue`. There are no external module dependencies. The release declares Windows x64 and Linux x64.

| Task | Public API | Source |
| --- | --- | --- |
| Queue strings in insertion order with a fixed maximum capacity | `Queue(capacity)`, `push`, `pop` | `queue.tg` |
| Detect backpressure or inspect queue occupancy | `push`, `size`, `is_full`, `is_empty` | `queue.tg` |
| Discard queued work while retaining capacity | `clear` | `queue.tg` |

Use this queue in single-threaded cooperative code. If empty strings are valid items, check `is_empty()` before `pop()` because an empty queue returns the same string.

## Import

Run `daomai install tigr-queue` in your application project. The distribution exposes `queue.tg` as `queue` and has no runtime module dependencies. Save this as `app.tg` and run `daomai run app.tg`.

```tigr
from queue import Queue

q = Queue(1)
assert q.push("work item")
assert not q.push("other item")
print(q.pop())
```

The example prints `work item`. The queue operates on strings in insertion order.
It uses a head index with amortized compaction and is intended for single-threaded cooperative workers.
An empty string is accepted as an item and is also the empty-queue sentinel. Check `is_empty()` before `pop()` if you queue empty strings.

## Test

```sh
daomai run --strict --path . tests/queue_test.tg
daomai build tests/queue_test.tg --path . --release -o queue-test
```

## License

MIT. See [LICENSE-MIT](LICENSE-MIT).

## API reference

Use `from queue import Queue`. The methods below belong to the resulting instance.

| API | Behavior |
| --- | --- |
| `Queue(capacity: int)` | Create an empty bounded FIFO. Raises `ValueError` when capacity is zero or negative. |
| `size() -> int` | Count the items currently queued. |
| `is_empty() -> bool` | Report whether the queue has no items. |
| `is_full() -> bool` | Report whether the number of queued items has reached capacity. |
| `push(value: str) -> bool` | Append an item and return `True`, or return `False` immediately if full. |
| `pop() -> str` | Remove the oldest item, or return `""` immediately if empty. |
| `clear() -> None` | Discard all queued items and keep the configured capacity. |


## Module map

See [MODULE_MAP.md](MODULE_MAP.md) for source ownership, public API signatures and import/dependency edges.

