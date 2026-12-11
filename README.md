# tigr-queue

Bounded FIFO queue with explicit backpressure for cooperative Tigr workers. Platform-independent, no OS threads required.

## Install

```
daomai install tigr-queue
```

## Quick start

```tigr
import queue

q = queue.Queue(16)

# producer
q.push("task-1")
q.push("task-2")

# worker
while not q.is_empty():
    item = q.pop()
    print(item)
```

## API

### `Queue(capacity: int)`
Create a bounded FIFO queue. Raises `ValueError` when `capacity <= 0`.

### `Queue.push(value: str) -> bool`
Append one value. Returns `False` without growing when the queue is full.

### `Queue.pop() -> str`
Remove and return the oldest value, or `""` when empty.

### `Queue.size() -> int`
Number of queued values.

### `Queue.is_empty() -> bool`
True when no value is waiting.

### `Queue.is_full() -> bool`
True when the queue has reached its capacity.

### `Queue.clear() -> None`
Discard all queued values and retain the capacity.

## Platform support

| Platform | Status |
|----------|--------|
| Windows x64 | ✅ |
| Linux x64 | ✅ |
| Android ARM64 | ✅ |

## License
MIT or Apache-2.0 — see LICENSE files.
