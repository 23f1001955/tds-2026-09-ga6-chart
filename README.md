# GA6 Q2 Chart Extraction

**Assignment ID:** `da7d8aff1e83d32859487c07`

**Source:** Interactive bar chart at the GA6 "Chart without a CSV" page. The chart toggles between Week 1 (D01-D06) and Week 2 (D07-D12).

**Method:** The exact revenue values are encoded in the page's JavaScript `points` array. Each point has a `bucket` integer (0-20) and a base64 PNG image showing the precise dollar amount. The y-axis scale is 0k–100k over 260px (65px per 25k). The rendering formula `y = 310 - bucket * 13` reveals 1 bucket = 13px = $5,000. Decoding the D01 image (bucket 3) confirms "15000" = 3 × 5000.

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

**Files in commit:** `report.json` (this data), `extract.txt` (reproduction steps), `README.md` (this file).
