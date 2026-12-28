# Road classification
<!-- id: clasificacion-de-carreteras -->
<!-- origen: 8803429e2b435844766dce29596706327c0a71d1 -->

[Alignment](./)

Classifies the point cloud of a road captured with a mobile mapping system (MMS) and, if requested, generates its vector data and the database of its inventory. It replaces the [Bare ground](clasificar-suelo-de-trazado.md), [Asphalt](clasificar-lineas-de-vial.md), [Road lines](buscar-lineas-de-vial/) and [Road inventory](buscar-objetos-en-el-trazado.md) tools with a single reading of the point cloud.

It detects the following elements:

* the carriageway, the hard shoulders (from the solid edge line to the safety barrier or to the edge of the platform), the road markings (linear and area markings), the other asphalt (accesses, lay-bys; also with a road marking or a darker patch inside it), the median (between the two carriageways), the ditches, the slopes and the rest of the ground;
* the vehicles on the carriageway (also one seen only from one side and one travelling at the speed of the sensor, which comes out stretched); the pavement seen below them, carriageway;
* the overpasses and the tunnels;
* the sign gantries and cantilever signs, with the pillars that hold them;
* the safety barriers: the W-beams (with the motorcyclist protection screen below the beam, if they have one, and the
  double-height ones; also the stretches that, seen from the ground, look like a wall, if they are joined to the W-beam and in
  line with it) and the walls (New Jersey barriers, parapets);
* the street lights, the signs and the signs on posts (also a street light next to a hedge or behind a W-beam and a sign with two plates facing different ways);
* the bollards (the plastic cylindrical delineators that separate the lanes) and the delineator posts;
* the overhead cables (the power and telephone lines that cross the road or run along it), only with the class of their points:
  they go neither to the vector data nor to the database;
* the low vegetation and the noise below the ground.

At each place, the median, the ditches, the slopes, the other asphalt and the rest of the ground take the most abundant class
within 5 m along the road: this way they do not come out in stripes.

A ditch with a stretch in the middle that is not recognized, 60 m long or less, goes on through it if the hollow also goes on; a
lay-by, an access or a crossing at road level is not taken as ditch. Where the asphalt of a slip road reaches the ditch, the ditch ends at it. The edge of the pavement, with soil or with the concrete of the ditch, is not a road marking.

What lies behind the safety barrier of the edge is ground, ditch or slope, unless it is a carriageway or a slip road: with a
painted line of 20 m or more, joined to the platform at a nose, 6 m wide or more, reaching the platform through a gap in the
barrier, or continuing in its plane, smooth, for 6 m or more (the opposite carriageway, behind the median). The berm at the foot
of a cutting, 1.5 m wide or less, is slope.

If requested, it fills the gaps that the vehicles leave in the carriageway with synthetic points. A gap that borders the terrain,
such as the triangle between two carriageways, is filled with ground (or median), with the height interpolated between its two sides.

It only changes what has to do with the road: outside the corridor, each point keeps its class. Inside it, what is not
recognized becomes unclassified. Where there is no ground below (the shadow of a New Jersey barrier or of a wall, the top of a
slope), the ground next to it, 3 m away or less, is taken for what is more than 0.5 m above it: so a sign behind a New Jersey
barrier is detected. For posts, up to 8 m: so a wide sign panel behind a wall is detected whole. What is at
the height of that ground or below it (terrain that has not been reached), or has no ground
nearby, keeps its class, unless it is one of the classes of the tool (from a previous run) other than those of the terrain
(ground, low vegetation, ditch or slope): then it becomes unclassified.

**Road vector**, the button next to it, only generates the vector data and the database from a point cloud that is already classified, without changing it. It is useful for a point cloud classified with this tool and then corrected by hand, or for one classified with another program with the same classes.

## How to use it

**With a file.** Open the point cloud. On the **MMS** tab, **Car path** group, click **Road classification**. Fill in the dialog box and click **OK**. The point cloud is classified in memory; save it to keep the result.

**With a project.** From the project view, click **Road classification**, fill in the dialog box and choose the files. The corridor is computed with all the files at once, so it continues from one file to the next. Each classified file is saved at the end.

The trajectory of the vehicle, or the axis of the road, is needed, in any format MDTopX reads (for example, a .BIN). Everything is measured along that line: the chainage is the distance along it from its first vertex. A decimated trajectory or an axis drawn with long segments also work.

The MMS module dongle is needed to save the classified point cloud, the vector data and the database.

## What it generates

* **The class of each point**, with the classes of the table below.
* **Synthetic points** (optional) in the gaps of the carriageway behind the vehicles, on the surface of the carriageway. They have the class of the inferred carriageway (that of the ground, in the gaps that border the terrain) and the synthetic point flag, so that they are recognised and replaced in another pass.
* **Objects of "Edit objects"**: one per vehicle. In a project, they are saved in the .OBJ next to each file.
* **The vector data** (optional), in a new document:
  * the limits of the carriageway and of the other asphalt;
  * the lane lines, continuous and dashed (also when the trajectory or the axis are not parallel to them);
  * the axis: a single one, that of the carriageway the trajectory (or the given axis) runs along, from end to end and
    always along the same reference (see [below](#the-axis));
  * the bottom of the ditches;
  * the top and the toe of the slopes;
  * the axis of each safety barrier and of each wall, with its prism (at its foot at the bottom, and at its top);
  * each street light and each sign, as in the [urban classification](../urbana/clasificacion-urbana.md): the prism of its pole (with the orientation of its head), the prism of its head (the arm with the lamp, or the plate) and a point at its foot;
  * each bollard, each delineator post and each gore marker: a prism from the ground to its top and a point at its foot;
  * each arrow and each give way triangle: the outline of its figure of the 8.2-IC Standard, placed where it is (see
    [below](#the-arrows-and-the-give-way-triangles));
  * each hatched area: its zone and its bands, regularized (see [below](#the-hatched-areas));
  * the rest of the area road marking (letters, patches), the outline of each patch;
  * each sign gantry, cantilever sign or sign on posts: the prism of each post that reaches the ground (from its foot to
    where the sign board or its arm starts), the prism of its sign board (adjoining panels, a single one) and that of each arm
    or stretch of beam, and a point between its posts;
  * each overpass and each tunnel: its outline in plan, at the height of its underside (it follows the grade); if its edge can
    be seen, the prism of the deck up to the top of its edges (with the parapet, if it has one; with an edge of 3 m or more,
    no prism); and the prism of each pier or side wall that reaches the ground, from its foot to the underside of the deck.
    Thin things left in the overpass class, such as a cable, do not come out; neither does an overpass 1 m wide or less (a very
    narrow footbridge), and one of 1.5 m may not come out. Whatever hangs from the deck without reaching the ground (an edge
    beam, the crosshead of a hammerhead pier) belongs to the deck. Whatever the classification leaves in the overpass class,
    such as the crown of a tree next to the deck, comes out as part of the overpass.
* **The database of the objects of the vector data**, with one row per object, linked to its lines. See
  [below](#the-objects-of-the-vector-data).
* **The alignment of the axis** (optional, with the vector data), in a new road document, not saved, called *Path of …*:
  the plan (straights, clothoids and circular curves) and the vertical alignment (grades and vertical curves)
  of the axis of the vector data, fitted as with **Fit axis geometry**, with its report if requested; and, measured with the
  carriageway limits and the lane markings of the vector data, its typical sections (lanes and shoulders) and its superelevation
  table; and its cross sections and longitudinal profile, with the terrain of the point cloud. See [below](#the-axis).
* **The inventory database** (optional), in the file chosen in the dialog box (a text file or, with extension .html or .htm,
  a web page): one row per safety barrier, wall, street light, sign, sign on posts, bollard, delineator post and overpass or tunnel. See [below](#the-inventory-database).

## The dialog box

| Field | Meaning |
| --- | --- |
| Trajectory (or axis of the road) | The file with the trajectory of the vehicle or with the axis of the road. |
| Keep what is already classified | The points that already have a class (neither 0 nor 1) are not touched. |
| Synthetic points in the gaps of the carriageway (behind the vehicles) | Adds the synthetic points. Those of a previous pass are replaced. |
| Vector | Generates the vector data in a new document. |
| Alignment with its geometry (.VIA) | With the vector data, fits its axis and opens it as an alignment in a new road document. The **Parameters…** button opens the dialog box of **Fit axis geometry**, with the road type of track and the axis code of the code table; its values are the same as those of that tool. |
| Inventory database (MMS database) | Writes the inventory database to the file below (choose it with the **...** button): a .txt or, with extension .html or .htm, a web page with the same table. It can be requested without the vector data. By default, next to the data: in the folder of the point cloud or of the project, with its name and `_BBDD.html`. If the file in the dialog box belongs to other data, it is replaced by that one. |
| Arrows and give way markings with the shape measured in the point cloud (unchecked: the figure of the standard) | In the vector data, when checked, each arrow and each give way triangle with the mean shape of those of its type in the file, if there are three or more, instead of the figure of the standard. |
| LiDAR classes... | The class of each element. See [Road classification LiDAR classes](clases-lidar-carreteras.md). |
| Vector codes... | The code of each element of the vector data and of the database. See [Road classification vector codes](codigos-vector-carreteras.md). |
| Default values | Returns the check boxes of the dialog box to their default values (not the classes nor the codes, which have their own button in their table). |

In **Road vector** there are only the trajectory, the alignment, the database, the measured shape check box and the buttons of the
classes and of the codes.

### The classes

The class of each element and its default, in [Road classification LiDAR classes](clases-lidar-carreteras.md).

### The vector codes

The code of each element and its default, in [Road classification vector codes](codigos-vector-carreteras.md).

## The street lights, the signs and the signs on posts

They are searched among what, with everything else already classified, would be left unclassified, at 30 m or less from the line. Each one is a separate object with its foot on the ground, on the top of a low safety barrier, like the chainage plates behind the W-beam, or hidden up to 1 m by low vegetation, a slope or a ditch. It has a thin pole at the bottom and a head at the top:

* **Street light**: 6 m high or more, with an arm of 0.6 m or more in its head; without an arm, 9 m high or more.
* **Sign**: 1.4 m high or more, with a pole of 0.3 m or less and a plate 0.25 m long or more and 0.2 m thick or less. Also a plate hanging next to another pole already recognised, even if it does not reach the ground, or with its own pole below it, apart from it, even if only pieces of the pole can be seen among the grass (if the plate is 0.9 m high or more); and a plate on top of a New Jersey barrier. With the foot hidden, only with a thin plate (0.12 m thick or less): a bush measures more.
* **Sign on posts**: 2 to 9 m high, with a panel 1.8 m long or more and 0.3 m thick or less, on two posts or more (up to four, 0.5 m wide or less). It is enough that the foot of one of its posts is on the ground or hidden: a wide one may have one post behind a wall and another further away. On a single post, even with a large panel, it is a sign. At 6 m high or more, only if the panel is tall and full: the arms of a double street light or the beams of a gantry do not count. The supports of a cantilever sign, which touch its panel, are also a sign on posts.

The signs and the signs on posts must be next to the road: with the ground 1.5 m or less above or below that of the nearest asphalt. Those with the foot hidden, with the plate on a barrier or with the pole apart, and the supports of cantilever signs, also 4 m or less from the asphalt. This way, plates seen on top of a slope or far from the road are not detected.

The sign gantries and cantilever signs over the carriageway are recognised by their full plate above the clearance, and their pillars take their class. The cables are not gantries.

A tree, a bush, a plain pole without a plate, the edge of a wall or a standing person are not street lights nor signs.

A few cases still come out wrong:

* a few points of a hedge touching a sign come out as sign;
* a cabinet touching the foot of a street light comes out, in part, as street light;
* two signs less than 0.5 m apart come out as a single one in the vector data.

## The bollards

The plastic bollards that separate the lanes, like the ones at a merge, are also searched among what would be left unclassified. A bollard is a separate object with its foot on the ground, about 0.6 to 1.2 m high. Also:

* it is narrow: 0.15 to 0.3 m long in plan and 0.26 m thick or less;
* it has points from bottom to top, with no gaps;
* there is nothing around it at its height, except another bollard.

On the asphalt, a bollard bent by a car, up to 0.8 m long in plan, is also accepted.

A traffic cone also comes out as bollard.

A delineator post (taller and with a thinner profile), a bush, a loose branch or what touches a safety barrier are not bollards.

In the vector data, each bollard is a prism from the ground to its top with a point at its foot, and it has its row in the database. So do the delineator posts.

A few cases still come out wrong:

* a loose stalk among sparse vegetation, a fire hydrant, a loose post of 0.15 m or a child seen from the front, with the height and thickness of a bollard, come out as bollard;
* bollards with unclassified grass around them do not come out;
* far from the trajectory, if the scanner leaves gaps of more than 0.1 m in height, a bollard may not come out.

## The delineator posts

The delineator posts are the white posts on the edge of the hard shoulder, 1 to 1.2 m high, one every 50 m. They are also searched among what would be left unclassified. A delineator post is a separate object with its foot on the ground, about 0.9 to 1.6 m high. Also:

* it has a thin profile: 0.2 m long in plan or less and 0.1 m thick or less;
* it has points from bottom to top, with a gap of 0.1 m at most (the reflector does not always give points);
* there is nothing next to it at its height;
* there is no other one within 5 m on its same line (two delineator posts facing each other across a narrow carriageway do come out).

The posts of a fence, a few metres apart, and what touches a safety barrier are not delineator posts. If something meets both the conditions of a delineator post and of a sign, it is a sign.

A few cases still come out wrong:

* a sign pole without its plate, 1.2 to 1.5 m high, a tree stake, a straight cane, a snow pole or fence posts more than 5 m apart come out as delineator posts;
* a delineator post 1.15 m high or lower, seen at an angle, may come out as bollard;
* a delineator post with unclassified grass around it does not come out.

## The gore markers

The gore marker is the green half-cylinder that warns of a fork, on the nose of a slip road. It comes out with the class of the delineator posts if it is on the asphalt, is 0.7 to 1.6 m high and 0.75 to 2.2 m long in plan, and its sides are smooth and curved. A box or a bush is not. A container with rounded corners or a bottle bank on the asphalt also comes out with that class.

## The arrows and the give way triangles

In the vector data, what has the class of the area road marking is recognized by its shape. These figures of the 8.2-IC
Standard are searched for:

* the straight arrow M-5.2 (5 m) and M-5.1 (7.5 m);
* the 16 m straight arrow (the one of the other lanes next to an exit arrow);
* the exit arrow M-5.3 (16 m, with its branch towards the exit);
* the end of lane arrow M-5.4;
* the turn arrows of M-5.1 (7.5 m) and M-5.2 (5 m): «to the right» and «straight on or to the right», and the same ones to the
  left;
* the give way triangle M-6.5.

Each one in both directions and towards both sides, and turned up to 4° with respect to the road. A figure is recognized if
the paint covers half of it or more and almost all the paint around it falls inside or within 5 cm of its edge (the measured
paint comes out somewhat wider than the figure). Besides, the paint must reach the wings of the head (or the branch of the exit
arrow, the barb of the end of lane arrow, or each spike of the turn head and what joins it to the shaft) and must not go on
beyond its ends: so a dash of a broken line or a band of a hatched area do not come out as an arrow. If two figures fit the
same paint, the one that explains more of it: the head of a 16 m arrow with gaps in its shaft does not come out as an M-5.1.

Arrows are usually painted in all the lanes. So, next to each recognized arrow, each lane adjoining its own (between two lane
lines 2.5 to 4.6 m apart) that has no arrow at its height is checked: if it has some area road marking paint (0.2 m² or
more), the arrow that best explains it is placed. The 16 m one can be straight or an exit arrow towards either side: it is
an exit arrow if its branch has paint. It is enough for the paint to cover part of the figure (the classification leaves part
of some out of the road marking), but almost all the paint around it must fall inside. Turn arrows are not placed in the
other lanes: the adjoining ones usually have a different one.

With the measured shape check box, each arrow and each give way triangle is drawn with the mean of those of its type in the file
(laid one on top of the other; without those of the other lanes, with little paint), if there are three or more; otherwise,
with the figure of the standard.

What is not recognized (letters, patches) comes out with the LB_S code, with its outline.

Not yet recognized:

* an arrow or a give way triangle of which the classification leaves less than half of the paint as area road marking: the
  outline of what there is comes out;
* an arrow turned more than 4° with respect to the road;
* for an arrow in another lane with paint only on its head, the position along the road is not precisely known: it is
  placed level with the one next to it and, if it is behind it, it can come out up to 0.8 m ahead; and if it is turned up
  to 1° with respect to it, it comes out with its turn.

## The hatched areas

The classification leaves only pieces of the bands of a hatched area (their edges, their vertices) as area road marking, but
they repeat with a fixed spacing. With that periodicity the bands are fitted and drawn whole:

* The zone of the hatched area: the unrecognized paint of 2 m² or more and 12 m or more long, between the two lines that
  enclose it. Its paint must cross it (fill a good part of its width or more than 1 m across): a dashed line between two
  nearby lines is not a hatched area.
* Its bands: parallel (all with the same angle) or chevrons (V-shaped, with the vertex on the axis of the zone), with the
  angle, the spacing along the road and the phase in which the paint repeats the most; their width, that of the paint folded
  by the spacing. They are fitted in stretches of about 24 m, and the consecutive ones that match, together; each one is
  then extended at its ends while the paint keeps falling on its bands (up to the tip of a wedge).

The zone (code ZCEBRA) and each band (code CEBREA), clipped by the zone, come out.

Limits:

* where only one arm of each chevron can be seen (the other, hidden or without points), parallel bands come out;
* two different hatched areas one after the other (chevrons and then parallel bands) can come out as a single one;
* a dashed line right after the end of a hatched area, with the same spacing as its bands, can stay inside its zone for a
  few metres;
* a hatched area with more than 8 m without paint along the road between one band and the next does not come out.

## The axis

The axis comes out as a single one, from end to end: that of the carriageway the trajectory (or the given axis) runs along.
Where a stretch is lost (an island separating some lanes, the nose of a slip road, an overpass), it is filled in. And it
always follows the same reference: the center of the central lane, if almost everything has an odd number of lanes, or the
central line, if it is even. Where there is an extra or a missing lane, it follows the same lane or the same line, without
jumping. Where its markings are missing, it goes on parallel to the others.

The other carriageways (the other carriageway of a dual carriageway in the corridor) have their own axis, if they are 200 m
long or more.

Limit: if the trajectory goes from one carriageway to the other crossing the median, the axis can jump from one to the other.

With **Alignment with its geometry (.VIA)**, each axis of 100 m or more is fitted with straights, clothoids and circular curves
in plan, and with grades and vertical curves in elevation, and comes out as a road of the alignment. The axis of the vector
data is a measured line with its undulations (about 10 cm), so the alignment separates from it a few decimetres; where the road
does not follow a design geometry (a merge, a lane change, the end of a slip road), somewhat more. The alignment report says,
curve by curve, how much.

### The typical section and the superelevation

They are measured with the lines of the vector data every 2 m of the fitted plan. On the normal to the plan, from the axis of
the vector data, the nearest carriageway limit on each side and the lane markings between them are taken (two markings less
than 0.5 m apart are one: a double line). Between two markings there is a lane. What lies outside the last marking is a
shoulder if it measures less than 2.5 m and a lane if it measures more (a lane without an edge line); if the marking is less
than 30 cm from the limit, there is no shoulder.

* **Typical sections**: one per stretch with the same lanes and shoulders, with the median of their widths. A change shorter
  than 100 m goes to the neighbouring stretch. Between two stretches, the section changes from one to the other over 50 m,
  centred on the change (on a stretch shorter than 100 m, over half its length). If the axis moves from the centre line to
  the centre of a lane, the section is another one. Each element (*Carril 1*, *Carril 2*…, *Arcén izquierdo*, *Arcén derecho*)
  is stored in the typical section with its distances to the axis.
* **Superelevation**: that of each side of the axis is the slope of a straight line from the axis through the heights of the
  markings; that of the limit only counts on a side without markings, because it may be the top of a kerb. In each curve it is
  the median of its arc; on the straights, the crossfall, the median of each straight. The superelevation table of the road,
  *Peralte medido*, has the crossfall of the straight at the start and end of each curve with clothoids and the
  superelevation of the arc on the circle. In a curve without clothoids, the change from crossfall to superelevation is a ramp
  on the straight. Between the two arcs of a compound curve there is no crossfall.

The alignment report includes the table of the stretches, that of the superelevation of each curve (with the crossfall before
and after) and the graph of the superelevation measured on each side against that of the table. It highlights a curve whose
inner edge is higher than the outer one.

Limits: the superelevation assumes the crown is on the axis. If the axis runs along the centre of a lane and the crown is on
the centre line, the side of the centre line comes out biased. Without a carriageway limit on one side there is no section at
that point, but there is superelevation if there are markings on both sides. If lane markings continue beyond the nearest
limit, that limit belongs to an island inside the carriageway and the edge is the next one; at an exit or an entry, the slip
road may end up inside the section. The tapers of an acceleration or deceleration lane go into its stretch: its lane comes out
narrower than it is.

### The profiles

Each road of the alignment carries its profiles, like that of the railway classification:

* **Cross sections**: one every 10 m of chainage, 10 m to each side of the axis, which are the default spacing and widths of the
  cross sections of a road document. The grade line of each cross section goes through the carriageway limits and the lane
  markings it crosses, so that the profile table gives the distance to the axis and the elevation of each line. Two lines less
  than 5 cm apart are one. If there is none on one side, the grade line also goes through the axis, at the elevation of the
  longitudinal profile.
* **Longitudinal profile**: the grade line of the axis.
* **Terrain**: on each cross section, from one side to the other, and on the longitudinal profile, along the axis. It comes from
  the ground points of the classified point cloud, in 25 cm cells: the carriageway, the shoulders, the ditches, the slopes and
  what the classification filled in under the cars. Where there are no ground points, as in a shadow, there is no terrain. With
  the terrain, the road also has volumes.
* **Overpasses and tunnels**: where there is a ceiling over the axis (the underside of the deck measured by the vector data,
  without its piers), there is a passage. One of 100 m or less is called *Paso superior N* (overpass); a longer one, *Túnel N*
  (tunnel). The name carries its minimum clearance: the smallest one, every metre, between the underside and the grade line of
  the carriageway (straight from one line to the next). Each one carries its ceiling in the longitudinal profile and cross
  sections at its entry, at its exit and every 2.5 m under it, with the ceiling in pieces (the piers cut it). With
  **Clearance** checked in the profile table settings, the profile table gives the clearance; and the points row of the
  longitudinal profile marks the entry and the exit of each passage (*E.PS1* and *S.PS1*, *E.T1* and *S.T1*).

The summary says how many cross sections there are, how many cross some carriageway line, how many have terrain and which
overpasses and tunnels there are, with their minimum clearance.

Limits: with the default text of the profile table, of two lines less than 1 m apart (a narrow shoulder between the edge line
and the carriageway limit) only one may be labelled. A step, such as a kerb, is spread over the width of a cell.

### The codes

The alignment is drawn with these codes (their colours, those of the code list; a code that is not in it comes out grey):

* **Plan**: the axis, *EJETRA*; with **Typical section** (View), the carriageway edge, *BORCAL*, the lane separation, *SEPCAR*, and
  the shoulder edge, *BORARC*; the chainage marks and labels, those of **Label road**.
* **Profiles**: the grade line, the terrain and the ceilings of the overpasses and tunnels, those of the profile settings.

With the **3D alignment** check box (View, next to **Typical section**), the plan takes the elevation of the grade line: the axis and, with
**Typical section**, the platform with its crossfall. It is rotated with **Rotate**, which is switched on when the box is checked.
The chainage marks and labels are not shown in 3D. When the box is cleared, the plan is seen from above again. Like **Typical
section**, it is not saved with the document.

The **Properties** panel of the road document shows them in two groups, *Existing codes* (those in the code list) and *Not existing
codes*, with what each one draws. Double-clicking a code:

* one of *Existing codes* opens its dialog, with its colour and its weight; on accepting, all the views are redrawn;
* one of *Not existing codes* opens the dialog to add it to the code list (also with the add button of the panel).

The same in the panel of a drawing document; there, **Del** deletes the selected code from the drawing (it can be undone). The code
list is case sensitive: an alignment made before 05/12/2026 has the axis with *EjeTra*.

## The objects of the vector data

The vector data of Road classification and of Road vector carry a database with one row per object: each limit of the carriageway or of other asphalt, axis, lane line, ditch bottom, top or toe of a slope, safety barrier, wall, street light, sign, sign on posts, bollard, delineator post, arrow, give way triangle, hatched area, area marking patch and overpass or tunnel. Each line of the drawing is linked to the row of its object, and the lines of the same object (the prisms of the posts and of the plate of a sign on posts; the zone and the bands of a hatched area) to the same row.

The columns, empty where there is no data, are those of [the objects of the railway vector data](../ffcc/clasificacion-ffcc.md#the-objects-of-the-vector-data) (that of the track, always empty). The objects of the [inventory database](#the-inventory-database) have the same values here. In **DETALLE**, what is specific to each one:

| Object | Detail |
| --- | --- |
| Dashed line | The dash and the gap. |
| Safety barrier, wall | The width. |
| Sign | The length of its plate and the height of its bottom edge. |
| Sign on posts | The supports that reach the ground and, for its plate, the length, the height and the height of its bottom edge. |
| Overpass or tunnel | The supports and the depth of the deck. |
| Arrow | Where it points. |
| Hatched area | The number of bands. |

* **The whole table**: **Edit** ribbon, **Databases** group, **Database**.
* **The object of a line**: with the line selected, open its [information](../../otras-herramientas/editar-elementos/informacion-de-linea.md) and press the **[View links](../../otras-herramientas/editar-elementos/informacion-de-atributos.md)** button, which gives its record, with all its columns.

When the vector data are saved as .bin, DXF, DWG or DGN, the database goes next to it, in a .dbf file with the same name, and is read when it is opened.

## The inventory database

A text file with the format of the [MMS database](base-de-datos-mms.md) of vector data: a header and one row per object, with the following columns. With extension .html or .htm, a web page with a table of the same columns and the same values, to open with the browser or with a spreadsheet.

| Column | Meaning |
| --- | --- |
| CODIGO | The code of the object in the vector data (FAROLA, PUENTE, BARRER, CARTEL, SENAL, MURO...). |
| PK_INI, PK_FIN | What it covers along the line, in "km + m": its start and its end. |
| LADO | The side of the line: **Izq** (left), **Der** (right) or **Ambos** (both; a gantry that crosses it). Less than 0.5 m from the line, **Centro**. The side of a street light or a sign is that of its foot. |
| X_UTM_INI, Y_UTM_INI, X_UTM_FIN, Y_UTM_FIN | Its points at the chainage of its start and at that of its end. |
| Z_BAJA | The height of its foot (the ground under it; for an overpass or a tunnel, the lowest ground under its plan, without the stray points). |
| ALTURA | How high it rises above its foot. For a safety barrier or a wall, the median along it; for an overpass or a tunnel, how high it rises above the ground under each point (in a sloping tunnel, without the slope). |
| LONGITUD | In plan: the length of its axis for a safety barrier or a wall; the long side of its plan for a post (the arm of a street light, the plate of a sign); what it covers along the line for an overpass or a tunnel. |
| AREA | In plan: the length of its axis times its width for a safety barrier or a wall; the area of its plan for a post, an overpass or a tunnel. |
| DIST_EJE | The distance in plan to the line: the mean along it for a safety barrier or a wall; that of its foot for a street light or a sign; the mean of that of its points for a sign on posts, a gantry, an overpass or a tunnel. |

The rows are grouped by type of object, in this order: street lights, overpasses and tunnels, safety barriers, signs on posts, signs, delineator posts, bollards and walls. Within each type they are sorted by chainage. They are the same objects as in the vector data.
