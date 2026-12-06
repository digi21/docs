# Filter cross sections
<!-- id: filtrar-transversales -->

[Roads General](../../fichas-de-herramientas/ficha-de-herramientas-viales/viales-general.md)

Shows only the cross sections of the road that meet some conditions: those of a chainage range, those of a clearance, those of a
crossfall or a superelevation, those of a width, those with terrain or those with a ceiling (overpasses and tunnels).

## How to use it

With the cross section view of a road document, in the **Cross sections** tab, **Filter** group, click **Filter...**. Type the
conditions and click **OK**. Only the cross sections that meet all of them are drawn, and **Previous** and **Next** go only
through them. The information panel says how many are shown. **Remove filter** shows them all again.

If no cross section meets the filter, it is said and the previous one stays. The filter applies to the road shown and to those
chosen afterwards, until it is removed. It is not saved with the document.

## The dialog box

Each condition has a minimum and a maximum. An empty one does not limit; with both empty, the condition does not count. Numbers
accept a decimal point or comma.

| Field | Meaning |
|---|---|
| Chainage (m) | The chainage of the cross section. |
| Clearance (m) | The lowest gap between the ceiling (an overpass or a tunnel) and the grade line or, without a grade line, the terrain. A cross section without a ceiling meets no clearance condition. |
| Left slope (%) and Right slope (%) | The slope of the grade line on each side, from the axis to the edge of the platform (without the ditch or the slope of a typical section; if the cross section has no platform marked, to its last point), in percent: negative if it goes down. With crossfall, about -2 % on both sides; with superelevation, one side goes up and the other down. Without a grade line at the axis or on that side, it does not meet it. |
| Grade line width (m) | That of the platform: from one edge to the other (without the ditches or the slopes); if it is not marked, from its first point to its last. |
| Only those with terrain | Those that have terrain. |
| Only those with a ceiling | Those that have a ceiling: those of overpasses and tunnels. |

For example, to see the cross sections with less than 5 m of clearance, type 5 in the maximum clearance; to see those with more
than 4 % superelevation to the right, -4 in the maximum right slope.
