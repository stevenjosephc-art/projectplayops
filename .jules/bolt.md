## 2025-05-14 - [Hash Map Grouping for Leaderboards]
**Learning:** Nested `.filter()` calls inside a `.map()` or loop over spreadsheet data lead to $O(N*M)$ complexity, which degrades rapidly in Google Apps Script as data grows.
**Action:** Always pre-group spreadsheet datasets into hash map objects (indexed by LDAP or similar unique key) before entering a loop. This reduces complexity to $O(N+M)$ and provides measurable speed gains.

## 2025-05-22 - [Optimizing Multi-Month Trends with Hash Maps]
**Learning:** For trend calculations involving multiple months across large datasets, grouping data by both LDAP *and* Month into a nested hash map or a single-pass per-agent grouping is significantly more efficient than filtering the entire dataset for each agent-month combination.
**Action:** In `getTeamCsatData`, group the full year's data by LDAP once. Then, for each agent, perform a single pass over their specific data to build the monthly `trendData` map. This prevents redundant full-dataset scans.
