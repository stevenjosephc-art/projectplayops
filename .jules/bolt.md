## 2025-05-14 - [Hash Map Grouping for Leaderboards]
**Learning:** Nested `.filter()` calls inside a `.map()` or loop over spreadsheet data lead to $O(N*M)$ complexity, which degrades rapidly in Google Apps Script as data grows.
**Action:** Always pre-group spreadsheet datasets into hash map objects (indexed by LDAP or similar unique key) before entering a loop. This reduces complexity to $O(N+M)$ and provides measurable speed gains.

## 2026-05-20 - [Stale Chunked Cache Management]
**Learning:** When using chunked `CacheService` storage, it's critical to explicitly remove the metadata key (e.g., `_chunks`) when storing a single key, and vice versa. Failing to do so can result in serving stale data if the payload size fluctuates around the 100KB limit, as the retrieval logic typically checks for the presence of chunks first.
**Action:** Always implement a clean-up step in the cache-writing logic to remove "other mode" keys (e.g. `cache.remove(key + '_chunks')` when writing to `key`).
