# Revenue Observatory Chart Extraction

**Assignment ID:** `da7d8aff1e83d32859487c07`

**Chart Type:** Bar chart with 12 daily revenue values (D01–D12) across two weeks.

**Extraction Method:**
- Parsed the embedded JavaScript `points` array from the page source.
- Each point contains a `bucket` (0–20) determining bar height and a base64-encoded PNG image displaying the exact revenue.
- Y-axis scale: 20 buckets = $100,000 → 1 bucket = $5,000.
- Decoded each base64 image to verify the exact whole-dollar values.

**Values:**
| Date | Revenue (USD) |
|------|---------------|
| D01  | 15,000 |
| D02  | 90,000 |
| D03  | 100,000 |
| D04  | 20,000 |
| D05  | 60,000 |
| D06  | 10,000 |
| D07  | 40,000 |
| D08  | 35,000 |
| D09  | 85,000 |
| D10  | 55,000 |
| D11  | 10,000 |
| D12  | 75,000 |

All values are whole dollars as required.
