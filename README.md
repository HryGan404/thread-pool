# thread-pool

A header-only C++17 thread pool with a sequential task queue.

This header-only C++17 implementation takes inspiration from LLVM.
Submit independent jobs to a pool or use a queue when one job must finish
before the next starts.

## Install

### Dependencies

Use a C++17 compiler with thread support. Copy [thread_pool.h](thread_pool.h)
and [task_queue.h](task_queue.h) into the same include directory.
The headers define non-inline functions, so include them in a single
translation unit to avoid duplicate symbols at link time.

From the repository root, copy both headers into a local include directory.

```sh
mkdir -p include
cp thread_pool.h task_queue.h include/
```

## Usage

```cpp
#include "task_queue.h"
#include <iostream>

int main() {
    ThreadPool pool(2);
    TaskQueue queue(&pool);
    auto a = pool.Submit([] { return 40; });
    auto b = queue.Enqueue([] { return 2; });
    std::cout << a.get() + b.get() << std::endl;
}
```

To run the longer [example](example.cc) on Linux, use the following commands.
The example uses POSIX `sleep` to make execution order visible.

```sh
g++ -std=c++17 -pthread example.cc -o example
./example
```

The queued jobs print `1, 5, 2, 4, 3` in submission order. Independent jobs
can finish in a different order.

## API

- `ThreadPool pool(n)` starts worker threads. Supply a positive count.
- `pool.Submit(fn, args...)` returns a future. Call `get()` for the result or exception.
- `TaskQueue queue(&pool)` borrows the pool. Keep the pool alive longer than the queue.
- `queue.Enqueue(fn, args...)` returns a future and runs one job at a time per queue.
- `pool.Wait()` waits for pool work to finish. Destroying a queue calls this
  pool-wide operation, so unrelated work may delay destruction.

## Contributing

Use [GitHub Issues](https://github.com/HryGan404/thread-pool/issues) for questions and bug reports.
Pull requests are welcome. Please include a small reproducer for scheduling changes and run `example.cc`.

## License

[GNU General Public License v3](LICENSE) © HryGan404.
