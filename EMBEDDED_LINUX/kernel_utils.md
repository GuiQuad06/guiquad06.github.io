---
layout: default
title: Kernel Utils
---

# Kernel Utilities

- [Linux Kernel used containers and data structure](#linux-kernel-containers)

---

## Linux Kernel Containers

Current page is based on the official [documentation](https://docs.kernel.org/core-api/index.html).

## Quick reference table

| Container / Utility | Primary Use Case | Key C Type / API |
| :--- | :--- | :--- |
| **Linked Lists** | Intrusive doubly-linked lists & queues | `struct list_head`, `list_add()`, `list_for_each_entry()` |
| **Red-black Trees** | Ordered sets/maps, timers, schedulers | `struct rb_root`, `struct rb_root_cached`, `rb_insert_color()` |
| **XArray** | Sparse/dense indexed pointers & ranges (e.g., page cache) | `struct xarray`, `xa_store()`, `xa_load()` |
| **Maple Tree** | Range-to-pointer mappings (e.g., VMAs) | `struct maple_tree`, `mas_store()`, `mas_walk()` |
| **Associative Array** | Keyed object lookups with RCU traversal | `struct assoc_array` |
| **IDR / IDA** | Integer ID assignment & ID-to-pointer lookup | `struct idr`, `struct ida`, `idr_alloc()`, `ida_alloc()` |
| **Min Heap** | Priority queue / smallest-element extraction | `DEFINE_MIN_HEAP()`, `min_heap_push()`, `min_heap_pop()` |
| **Circular Buffers** | Producer-consumer ring buffering | `CIRC_CNT()`, `CIRC_SPACE()`, memory barriers |
| **kobject / kset / kref** | Device/object model, hierarchy & refcounting | `struct kobject`, `struct kset`, `struct kref` |
| **Union-Find** | Disjoint sets / equivalence grouping | Kernel Union-Find API |

## Decision tree

Use this decision table to choose the appropriate Core API container in the Linux kernel based on your access patterns, key types, and synchronization needs.

| Access Pattern / Category | Specific Requirement / Key Type | Recommended Container | Key C Type / API |
| :--- | :--- | :--- | :--- |
| **1. Sequential / FIFO / LIFO / Stream** | Fixed-size ring buffer, single producer/consumer, lockless | **Circular Buffer** | `CIRC_CNT()`, `CIRC_SPACE()`, memory barriers |
| **1. Sequential / FIFO / LIFO / Stream** | General doubly-linked list, queue, stack, or embedded in structs | **Intrusive Linked List** | `struct list_head`, `container_of()` |
| **2. Sorted Order / Min-Max Extraction** | Always popping the smallest / highest-priority item | **Min Heap** | `struct min_heap`, `DEFINE_MIN_HEAP()` |
| **2. Sorted Order / Min-Max Extraction** | Ordered traversal, range/interval search, or cached leftmost node | **Red-black Tree** | `struct rb_root`, `struct rb_root_cached` |
| **3. Keyed Lookup** | Address or index range (`[start..end]` to pointer, e.g., VMAs) | **Maple Tree** | `struct maple_tree`, `mas_store()`, `mas_walk()` |
| **3. Keyed Lookup** | `unsigned long` index (dense or sparse) with RCU or entry marks | **XArray** | `struct xarray`, `xa_store()`, `xa_load()` |
| **3. Keyed Lookup** | Non-integer / multi-segment key with RCU lookups | **Generic Associative Array** | `struct assoc_array` |
| **3. Keyed Lookup** | Allocating / recycling integer IDs (with or without pointers) | **IDR / IDA** | `struct idr`, `struct ida`, `idr_alloc()`, `ida_alloc()` |
| **4. Grouping / Equivalence Sets** | Connected components or disjoint sets | **Union-Find** | Kernel Union-Find API |
| **5. Object Model / Refcounting** | Device/object hierarchy, `sysfs` exposure, or refcounted lifetime | **kobject / kset / kref** | `struct kobject`, `struct kset`, `struct kref` |

## Quick Tie-Breakers

* **RCU read-heavy integer/array lookup:** Prefer **XArray** (`struct xarray`) over legacy radix trees.
* **Sorted keys with frequent $O(1)$ minimum lookups** (such as earliest timers or deadlines): Use **`struct rb_root_cached`** with `rb_first_cached()`.
* **Intrusive vs. non-intrusive:** Prefer **`struct list_head`** when items naturally belong to one or a few lists and you want zero extra heap allocations per node.

[Back to Embedded Linux](./)
