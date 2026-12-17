# Revenue Observatory Chart Extraction

**Assignment ID:** `da7d8aff1e83d32859487c07`

**Chart Type:** Bar chart with two weeks (6 dates each)

**Extraction Method:** The exact revenue values are embedded in base64-encoded PNG images within the page's JavaScript `points` array. Each image renders the precise whole-dollar amount. The bucket scale (0-20) maps linearly to $0-$200,000 (1 bucket = $10,000).

**Values:**
- Week 1: D01=$30,000, D02=$180,000, D03=$200,000, D04=$40,000, D05=$120,000, D06=$20,000
- Week 2: D07=$80,000, D08=$70,000, D09=$170,000, D10=$110,000, D11=$20,000, D12=$150,000

**Verification:** Decoded all 12 base64 PNG images; each displays the exact integer matching bucket × 10,000.
