# nova::memoryresource

[![CI](https://github.com/timblechmann/nova_memoryresource/actions/workflows/ci.yml/badge.svg)](https://github.com/timblechmann/nova_memoryresource/actions/workflows/ci.yml)

C++ `std::pmr::memory_resource` implementations for various allocators.

## Components

| Type | Backend | Notes |
|------|---------|-------|
| `tlsf_memory_resource` | [tlsf](https://github.com/mattconte/tlsf) | Real-time safe, $O(1)$ allocations. |
| `mimalloc_memory_resource` | [mimalloc](https://github.com/microsoft/mimalloc) | Backed by a purely-local `mi_heap_t`. Requires mimalloc v3. |
| `static_monotonic_buffer_resource` | C++17 with <memory_resource> | Monotonic allocator with compile-time fixed buffer. |


### TLSF Memory Resource

The `tlsf_memory_resource` is a **real-time safe** memory allocator powered by the excelent
[Two-Level Segregated Fit (TLSF)](https://github.com/mattconte/tlsf) algorithm. It provides $O(1)$ constant time
allocation and deallocation guarantees and is great for e.g. real-time audio threads.

`tlsf_memory_resource` is configured through policy tags:

| Policy | Effect |
|--------|--------|
| `static_size<N>` | Embeds an `N`-byte pool directly in the object (no heap allocation). |
| `use_mutex<M>` | Protects allocations with mutex `M` (default: `std::mutex`). |
| `lock_memory` | Locks the pool into physical memory via `mlock` (POSIX) / `VirtualLock` (Windows), preventing pagefaults. |

#### Examples

```cpp
#include <nova/pmr/tlsf_memory_resource.hpp>

// 64 KB static pool, single-threaded (real-time safe — no heap allocation)
nova::pmr::tlsf_memory_resource< nova::pmr::static_size< 65536 > > mr;
std::pmr::vector<int> v({1, 2, 3}, &mr);

// 64 KB static pool, thread-safe
nova::pmr::tlsf_memory_resource< nova::pmr::static_size< 65536 >,
                                 nova::pmr::use_mutex< std::mutex > > mr;

// Dynamic pool of 64 KB, single-threaded
nova::pmr::tlsf_memory_resource<> mr( 65536 );

// Dynamic pool of 64 KB, thread-safe
nova::pmr::tlsf_memory_resource< nova::pmr::use_mutex< std::mutex > > mr( 65536 );

// Compile-time memory locking (always locked)
nova::pmr::tlsf_memory_resource< nova::pmr::static_size< 65536 >,
                                 nova::pmr::lock_memory > mr;

// Runtime opt-in via constructor tag (only that instance is locked)
nova::pmr::tlsf_memory_resource<> mr( 65536, nova::pmr::enable_memory_locking );
nova::pmr::tlsf_memory_resource< nova::pmr::static_size< 65536 > > mr( nova::pmr::enable_memory_locking );
```

### Mimalloc Memory Resource

The `mimalloc_memory_resource` is a general-purpose allocator backed by a purely-local [`mi_heap_t`](https://microsoft.github.io/mimalloc)
instance from the **mimalloc** library v3. Each resource owns its own heap, providing fast, isolated allocations with no
cross-contention — ideal as a drop-in replacement for `std::pmr::unsynchronized_pool_resource` or
`std::pmr::monotonic_buffer_resource` when deallocation is required.

#### Examples

```cpp
#include <nova/pmr/mimalloc_memory_resource.hpp>

// Default-constructed — owns a private mi_heap_t
nova::pmr::mimalloc_memory_resource mr;
std::pmr::vector<int> v({1, 2, 3}, &mr);
```

### Static Monotonic Buffer Resource

The `static_monotonic_buffer_resource` is a header-only monotonic allocator with a compile-time fixed buffer, based on [std::pmr::monotonic_buffer_resource](https://en.cppreference.com/w/cpp/memory/monotonic_buffer_resource) but with static storage. Memory is only freed when the resource is destroyed. This makes it ideal for temporary allocations in tight loops or real-time contexts.

`static_monotonic_buffer_resource` is configured through policy tags:

| Policy | Effect |
|--------|--------|
| `static_size<N>` | Embeds an `N`-byte buffer directly in the object. **Required.** |
| `use_mutex<M>` | Protects allocations with mutex `M` (default: `std::mutex`). |
| `lock_memory` | Locks buffer into physical RAM via `mlock`/`VirtualLock`. |

#### Examples

```cpp
#include <nova/pmr/static_monotonic_buffer_resource.hpp>

// 64 KB static buffer, single-threaded
nova::pmr::static_monotonic_buffer_resource< nova::pmr::static_size< 65536 > > mr;

// 64 KB static buffer, thread-safe
nova::pmr::static_monotonic_buffer_resource< nova::pmr::static_size< 65536 >,
                                             nova::pmr::use_mutex<> > mr;

// Static buffer with memory locking
nova::pmr::static_monotonic_buffer_resource< nova::pmr::static_size< 65536 >,
                                             nova::pmr::lock_memory > mr;

// Query allocation state
std::size_t used = mr.used();
std::size_t available = mr.available();
bool locked = mr.is_memory_locked();
```

## Requirements

- C++20 (GCC 12+, Clang 20+, MSVC 2022+)
- [nova_parameter](https://github.com/timblechmann/nova_parameter) v0.9+

## Build & test

```sh
cmake -B build
cmake --build build
ctest --test-dir build
```

## License

MIT — see [LICENSE](LICENSE)
