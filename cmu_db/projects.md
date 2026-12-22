# projects

## project 0: C++ primer - count min-sketch
- create a probablistic data struct to estimate the freq of items with constant memory
- main implementation idea:
    - have `d` num of hash functions, with `w` width
    - add an item
        - pass the item through each hash fn, then for each index modulo by w
        - += 1 for each index
    - query for item
        - hash the item with the same d functions
        - find the min() of the counts => returns the freq of that item
- thread safe count min-sketch
    - need to thread safe BUT run in parallel
    - use atomic counters: `std::atomic<uint32_t>`, `fetch_add(1, std::memory_order_relaxed)`, `load (std::memory_order_relaxed)`

## project 1: Buffer pool manager

## project 2: DB index (B+ tree)

## project 3: Query execution

## project 4: Concurrency control

