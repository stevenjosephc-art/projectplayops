## 2025-05-14 - [Hash Map Grouping for Leaderboards]
**Learning:** Nested `.filter()` calls inside a `.map()` or loop over spreadsheet data lead to $O(N*M)$ complexity, which degrades rapidly in Google Apps Script as data grows.
**Action:** Always pre-group spreadsheet datasets into hash map objects (indexed by LDAP or similar unique key) before entering a loop. This reduces complexity to $O(N+M)$ and provides measurable speed gains.
