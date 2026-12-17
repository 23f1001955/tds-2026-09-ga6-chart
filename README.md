# GA6 Q2 Chart Extraction

**Assignment ID:** da7d8aff1e83d32859487c07

## Extracted Revenue Values (whole dollars)

| Date | Revenue |
|------|---------|
| D01  | $75,000 |
| D02  | $450,000 |
| D03  | $500,000 |
| D04  | $100,000 |
| D05  | $300,000 |
| D06  | $50,000 |
| D07  | $200,000 |
| D08  | $175,000 |
| D09  | $425,000 |
| D10  | $275,000 |
| D11  | $50,000 |
| D12  | $375,000 |

## Method

The chart's JavaScript contains a `points` array with 12 entries (D01-D12). Each entry has:
- `label`: date code
- `bucket`: vertical position index (0-20 scale)
- `image`: base64-encoded PNG showing the exact revenue number

The y-axis grid lines are at 0, 25k, 50k, 75k, 100k (buckets 0, 1, 2, 3, 4). Each bucket = $25,000.

Values verified by both bucket calculation and OCR of the embedded PNG images.
