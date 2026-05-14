## 2025-05-15 - Optimize Leaderboard Complexity
**Learning:** Google Apps Script performance can be significantly impacted by repeated filtering of large datasets within loops (O(N*M)). Pre-grouping data into maps before the loop reduces complexity to O(N+M).
**Action:** Always pre-group or index large datasets before processing them in a loop over another collection.
