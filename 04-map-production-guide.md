# Map Production Guide

Version [x.y], [month year]

## 1. Purpose

Reports need maps that can be printed and read without the dashboard, not screenshots. The system offers three ways to produce them.

## 2. Choosing a method

| Need | Method |
| --- | --- |
| The same set of maps every reporting period | Batch scripts |
| One filtered map for a specific request | On-demand generator |
| A map around a custom area drawn or uploaded by the user | Boundary builder |

## 3. Batch scripts

Run on the server when the data have been refreshed:

```
cd [app folder]
venv/bin/python scripts/generate_report_maps.py
```

Each map is saved as PNG and PDF, with a manifest listing the files and a zip of the set. A typical set includes point maps coloured by status, one version per site, a site comparison chart, and density maps. Density surfaces are drawn only where a category has enough points to support them (for example at least 20); below that, the script marks the points individually so that a few records are not shown as a hotspot.

## 4. On-demand generator

Open `[dashboard domain]/maps/custom`, choose the layer and filters (site, category, sex of household head, referral status), choose a basemap and format, preview, then download. The generator reads the current data files on each request, so it always reflects the latest refresh.

## 5. Boundary builder

Open `[dashboard domain]/maps/boundary`, draw or upload the boundary, and choose the point layer. The script projects the shape, clips the points to it and returns the map. Check the licence of any boundary file you upload before using it in a published report.

## 6. Shared layout

All maps carry a title and subtitle, legend, north arrow, scale bar, data source and date. Reuse the shared helper functions in the scripts rather than writing new layout code.

## 7. Before sharing a map outside the team

Household points at full precision can identify homes. For maps leaving the team, show counts by area, use a coarse grid or density surface, or move points by a random offset, as agreed with the data protection focal point.
