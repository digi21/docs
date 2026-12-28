# Measurement tables tab
<!-- id: lop.tab.measurement-tables -->
<!-- origen: ec9380509eb033d17ec03a342657400ff48711c0 -->

The **Measurement tables** tab adds to a layer group the tables where Lot Of Points saves measurements.

The tab appears when the layer group selected in the **Layers** pane lacks any of the `lop_dimensions`, `lop_angles` or `lop_azimuths` tables, and the selected tab is [Drawing](../dibujar/README.md) or **Measurement tables**.

## Measures group

| Button | What it does |
|---|---|
| **Add measurement tables** | Creates the missing measurement tables in the selected layer group. |

If the layer group is saved in a GeoPackage (`.gpkg` geographic data file), creating the tables in the file requires the `lop.gis` license. In an in-memory group, the button requires no license.
