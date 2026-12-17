# Revenue Observatory Chart Extraction

**Assignment ID:** `da7d8aff1e83d32859487c07`

**Chart Type:** Bar chart with two weeks (6 dates each).

**Extraction Method:** Parsed the embedded JavaScript `points` array from the page source. Each point has a `bucket` value (0–20). The y-axis renders labels 0, 25k, 50k, 75k, 100k at bucket steps of 5, giving a scale factor of 5,000 dollars per bucket unit.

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

**Files in this commit:** `report.json`, `extract.txt`, `README.md`.
