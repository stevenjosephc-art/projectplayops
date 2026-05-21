## 2025-05-14 - [Hash Map Grouping for Leaderboards]
**Learning:** Nested `.filter()` calls inside a `.map()` or loop over spreadsheet data lead to $O(N*M)$ complexity, which degrades rapidly in Google Apps Script as data grows.
**Action:** Always pre-group spreadsheet datasets into hash map objects (indexed by LDAP or similar unique key) before entering a loop. This reduces complexity to $O(N+M)$ and provides measurable speed gains.

## 2026-05-21 - [Chunked Cache for Large Datasets]
**Learning:** Google Apps Script's `CacheService` has a 100KB limit per entry. For large spreadsheet exports like AHT or CSAT data, the payload quickly exceeds this limit, causing cache writes to fail silently or throw errors.
**Action:** Implement a chunking strategy that splits the JSON-serialized data into ~90KB segments and stores a metadata key (e.g., `key_chunks`) to track the count for reassembly. Always ensure that the "other mode" (single-key vs. chunked) is cleared during writes to prevent serving stale data.
