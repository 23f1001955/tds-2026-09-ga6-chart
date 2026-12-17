# GA6 Q2 Chart Extraction

**Assignment ID:** `da7d8aff1e83d32859487c07`

**Method:** The chart's embedded JavaScript contains a `points` array with 12 entries (D01-D12). Each entry has a `bucket` value (0-20) and a base64-encoded PNG image displaying the exact revenue. The y-axis labels (0k, 25k, 50k, 75k, 100k) correspond to buckets 0, 5, 10, 15, 20, establishing a linear scale of **5,000 USD per bucket**.

**Values:**
| Date | Bucket | Revenue (USD) |
|------|--------|---------------|
| D01  | 3      | 15,000        |
| D02  | 18     | 90,000        |
| D03  | 20     | 100,000       |
| D04  | 4      | 20,000        |
| D05  | 12     | 60,000        |
| D06  | 2      | 10,000        |
| D07  | 8      | 40,000        |
| D08  | 7      | 35,000        |
| D09  | 17     | 85,000        |
| D10  | 11     | 55,000        |
| D11  | 2      | 10,000        |
| D12  | 15     | 75,000        |

**Verification:** Decoded the base64 PNG for D03 (bucket 20) which renders "100000", confirming the 5,000 USD/bucket scale.
