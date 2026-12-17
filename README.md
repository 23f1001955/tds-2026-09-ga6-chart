# GA6 Q2 Chart Extraction

**Assignment ID:** da7d8aff1e83d32859487c07

**Chart Type:** Bar chart with two weeks (6 dates each)

**Extracted Values:**
- Week 1: D01=$3,000, D02=$18,000, D03=$20,000, D04=$4,000, D05=$12,000, D06=$2,000
- Week 2: D07=$8,000, D08=$7,000, D09=$17,000, D10=$11,000, D11=$2,000, D12=$15,000

**Method:** Decoded base64 PNG images from the chart's JavaScript `points` array. Each image contains the exact revenue figure. The `bucket` property scales to thousands of dollars (bucket × 1000), confirmed by Y-axis grid lines at 25k intervals.
