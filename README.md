# GA6 Q2 Chart Extraction

**Assignment ID:** `da7d8aff1e83d32859487c07`

**Chart Type:** Bar chart with two weeks (6 dates each, 12 total).

**Extraction Method:** Parsed the embedded JavaScript `points` array from the page source. Each point contains a `bucket` value (0-20) representing vertical position. The y-axis labels (0k, 25k, 50k, 75k, 100k) and pixel scaling (13px per bucket, 310px baseline) confirm 1 bucket = $5,000.

**Values (whole dollars):**
- D01: $15,000
- D02: $90,000
- D03: $100,000
- D04: $20,000
- D05: $60,000
- D06: $10,000
- D07: $40,000
- D08: $35,000
- D09: $85,000
- D10: $55,000
- D11: $10,000
- D12: $75,000

**Verification:** Base64 PNG images for each bar were decoded and OCR'd, confirming exact dollar amounts match bucket × 5000.
