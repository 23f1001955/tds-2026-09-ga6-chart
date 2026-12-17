# GA6 Q2 Chart Extraction Report

**Assignment ID:** `da7d8aff1e83d32859487c07`

**Chart Type:** Bar chart with two weeks (6 dates each)

**Extracted Values:**
| Date | Revenue (USD) |
|------|---------------|
| D01  | 3,000 |
| D02  | 18,000 |
| D03  | 20,000 |
| D04  | 4,000 |
| D05  | 12,000 |
| D06  | 2,000 |
| D07  | 8,000 |
| D08  | 7,000 |
| D09  | 17,000 |
| D10  | 11,000 |
| D11  | 2,000 |
| D12  | 15,000 |

**Method:** The exact values are encoded in the page's JavaScript `points` array. Each point has a `bucket` property (0-20 scale) where each unit = $1,000, confirmed by the Y-axis labels (0k, 25k, 50k, 75k, 100k) and by decoding the base64 PNG images attached to each point which render the precise dollar amounts.
