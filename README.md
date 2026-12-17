# Revenue Observatory Extraction

**Assignment ID:** da7d8aff1e83d32859487c07

**Method:** Extracted `bucket` values from the embedded JavaScript `points` array in the chart page. The bar chart uses a linear scale where each bucket unit equals $5,000 (derived from y-axis: 65 px per 25k, bar height = bucket × 13 px).

**Values:**
| Date | Bucket | Revenue |
|------|--------|---------|
| D01  | 3      | $15,000 |
| D02  | 18     | $90,000 |
| D03  | 20     | $100,000 |
| D04  | 4      | $20,000 |
| D05  | 12     | $60,000 |
| D06  | 2      | $10,000 |
| D07  | 8      | $40,000 |
| D08  | 7      | $35,000 |
| D09  | 17     | $85,000 |
| D10  | 11     | $55,000 |
| D11  | 2      | $10,000 |
| D12  | 15     | $75,000 |

All values are whole dollars as required.
