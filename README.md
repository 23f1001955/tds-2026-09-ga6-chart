# GA6 Q2 Chart Extraction

**Assignment ID:** `da7d8aff1e83d32859487c07`

**Source:** Revenue Observatory interactive bar chart (two weeks, 6 dates each). The page embeds all 12 data points in a JavaScript `points` array with `bucket` values (0–25). The y-axis scale is 0–100k in 25k steps over 260 px → 1 bucket = 5,000 USD.

**Values (whole dollars):**
| Date | Bucket | Revenue |
|------|--------|---------|
| D01  | 3      | 15,000  |
| D02  | 18     | 90,000  |
| D03  | 20     | 100,000 |
| D04  | 4      | 20,000  |
| D05  | 12     | 60,000  |
| D06  | 2      | 10,000  |
| D07  | 8      | 40,000  |
| D08  | 7      | 35,000  |
| D09  | 17     | 85,000  |
| D10  | 11     | 55,000  |
| D11  | 2      | 10,000  |
| D12  | 15     | 75,000  |

**Verification:** Each point includes a base64 PNG (`image` field) showing the exact dollar amount; decoding confirms the bucket×5000 calculation.
