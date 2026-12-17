# Revenue Observatory Chart Extraction

**Assignment ID:** `da7d8aff1e83d32859487c07`

**Chart type:** Bar chart with two weeks (6 dates each, D01–D12).

**Method:** The exact bucket values (2–20) are embedded in the page's JavaScript `points` array. The y-axis scale is 0–100k with grid lines every 25k. Pixel math confirms 1 bucket = $5,000. All 12 daily revenues are whole-dollar integers derived as `bucket × 5000`.

**Values:**
| Date | Revenue |
|------|---------|
| D01  | $15,000 |
| D02  | $90,000 |
| D03  | $100,000 |
| D04  | $20,000 |
| D05  | $60,000 |
| D06  | $10,000 |
| D07  | $40,000 |
| D08  | $35,000 |
| D09  | $85,000 |
| D10  | $55,000 |
| D11  | $10,000 |
| D12  | $75,000 |
