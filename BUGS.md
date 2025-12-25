# Bugs found in SCALE

The table shows whether the generated tests using the same zones can reveal the bugs found in Iceberg. 

We check whether SCALE generates the query that triggers the current BUG, or whether there are any corresponding differences. 

| Bug ID | Status | # of queries | # of differences | Description |
| ------ | ------ | ------------ | ---------------- | ----------- |
| 1      | ❌     | 9            | 1                | No required query or difference |
| 2      | ❌     | 6            | 0                | No required query |
| 3      | ❌     | /            | /                | MX not supported  |
| 4      | ❌     | /            | /                | MX not supported  |
| 5      | ❌     | /            | /                | MX not supported  |
| 6      | ❌     | 5            | 0                | No required query |
| 7      | ✅     | 7            | 3                | `Differences/6.json` for details |
| 8      | ❌     | /            | /                | SRV not supported |
| 9      | ✅     | 6            | 4                | `Differences/3.json` for details |
| 10     | ❌     | /            | /                | SRV not supported |
| 11     | ❌     | 4            | 0                | No required query |
| 12     | ❌     | 11           | 1                | No required query or difference |
