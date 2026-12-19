# California Housing Explorer

## Reviewed plan

1. Set `summarize_cells` defaults to `age_range=None` and
   `income_range=None`, while retaining inclusive AND filters, fixed grid
   indexing, domain bounds, USD medians, empty-result behavior, and input
   preservation.
2. Audit the existing explorer against the map, heatmap, controls, click
   details, status, Reset, and pan/zoom requirements; make only necessary
   changes.
3. Verify calculation boundaries and immutability, then test interactive
   defaults, filters, click feedback, empty selections, Reset, clipping, and
   the fixed color scale using the course data.

## Implementation summary

- Restored full-dataset defaults in `summarize_cells`.
- Confirmed the explorer initializes both range controls to full-data bounds
  and labels `MedInc` in its native `$10,000s` units.
- The existing explorer uses the supplied California outline, clips the
  0.25-degree heatmap to land, and keeps its USD color scale based on the full
  dataset.

## Checks performed

- Confirmed `summarize_cells` accounts for all 20,640 course rows by default
  and returns 5,775 rows for `HouseAge` 20–40 and `MedInc` 3–6.
- Checked calculation grid boundaries, inclusive filters, empty results, and
  input preservation with controlled data.
- Exercised full-data defaults, filter updates, occupied/empty/outside-grid
  click details, stale-detail clearing, empty selection, clipping, fixed color
  limits, and Reset with the course data.
- Confirmed the notebook remains valid JSON.
- Generated `outputs/map_default.png` at 1575 × 1125 pixels with all 20,640
  observations and the full-dataset median color scale.
- Generated `outputs/map_filtered.png` at 1575 × 1125 pixels for `HouseAge`
  20–40 and `MedInc` 3–6, with 5,775 selected observations and the same
  full-dataset median color scale.

## Remaining limitations

- The notebook has not been restarted and run top-to-bottom for submission.
