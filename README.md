# Revenue Observatory Chart Extraction

**Assignment ID:** `da7d8aff1e83d32859487c07`

**Chart Type:** Bar chart with 12 dates across 2 weeks (6 dates per week)

**Extracted Values:**
| Date | Revenue (USD) |
|------|---------------|
| D01  | $3,000 |
| D02  | $18,000 |
| D03  | $20,000 |
| D04  | $4,000 |
| D05  | $12,000 |
| D06  | $2,000 |
| D07  | $8,000 |
| D08  | $7,000 |
| D09  | $17,000 |
| D10  | $11,000 |
| D11  | $2,000 |
| D12  | $15,000 |

**Method:** Values extracted from the embedded JavaScript `points` array where each `bucket` unit = $1,000. Verified by decoding base64 PNG images attached to each data point.
