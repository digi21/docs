# Railway classification
<!-- id: clasificacion-ffcc -->
<!-- origen: e430ba9dbadcc7bf148085889dd1a4c4d5797cd7 -->

[Railways](./)

Classifies the point cloud of a railway or metro line captured with a mobile mapping system (MMS) and generates its vector data. It detects the tracks with their rails, sleepers and guard rails, the track bed and the ballast, the ground, the platforms, the walls, the canopies of platforms and stations, the tunnels, the catenary (wires, droppers, masts, cantilevers and cross connections), the vegetation, the trackside signals and the trackside objects (track pegs, balises, cable pits and cabinets). If requested, it fills the gaps of the rails and of the ground with synthetic points and generates the alignment of the tracks (.VIA) and the inventory database.

It only changes what has to do with the railway. The other points keep their class.

## How to use it

**With a file.** Open the point cloud. On the **MMS** tab, **FFCC** group, click **Railway classification**. Fill in the dialog box and click **OK**. The point cloud is classified in memory; save it to keep the result.

**With a project.** From the project view, click **Railway classification**, fill in the dialog box and choose the files. The tracks are searched in all the files at once, so they continue from one file to the next. From the previous and the next file of each one (its neighbours in the project), a 10 % strip is used as context: it gives continuity at the ends, but those points are neither classified nor saved. Each classified file is saved at the end.

The trajectory of the vehicle, or the axis of the line, is needed, in any format MDTopX reads (for example, a .BIN). The tracks are searched along it.

## What it generates

* **The class of each point**, with the classes in the table below.
* **Synthetic points** (optional) in the gaps of the rails (on the adjusted rail, as in the vector data) and of the ground. They take the class of what they fill and the synthetic point flag, so another run recognizes and replaces them.
* **"Edit objects" objects**: one for each rail, sleeper, platform, wall, tunnel, guard rail, catenary mast (with its cantilever), catenary wire, patch of vegetation, canopy, signal, track peg, balise, cable pit, cabinet and street light. In a project they are saved in the .OBJ file next to each file.
* **The vector data** (optional), in a new document: the axes of the rails and of the tracks (adjusted: the two rails of each track, parallel and without kinks, also across the gaps where they are not seen; a turnout or the end of a rail not seen, as tracked), the sleepers and the outlines of the rails and of the sleepers, the faces of the platforms towards the track (a vertical plane: their edge, at the height of their surface, and their foot), the faces of the walls (a closed vertical plane, only one per wall, also when cut at the edge of a file of a project: their top and their foot, which follow the slope; that of a platform wall, on its slab), the outline of each canopy (a platform canopy, a station roof: a closed line in plan, with straight sides and right-angle corners, at the height of the canopy, which is filled if its code has [Fill if closed](../../otras-herramientas/lista-de-codigos/codigo-nuevo.md) checked), the tunnel profiles, the guard rails, the catenary wires, the droppers, the masts (the prism of their footprint), the cantilevers, the cross connections and the prism of each signal, track peg, balise, cable pit and cabinet (its outline at the bottom and at the top, and its four edges) and the two of each street light (see [below](#street-lights)). With a database of its objects, to which each line is linked (see [below](#the-objects-of-the-vector-data)).
* **The alignment** (optional), in a new road document: the geometry of the tracks, with their template and their profiles, as in **Fit axis geometry**.
* **The inventory database** (optional), in the file chosen in the dialog box (a text file or, with extension .html or .htm, a web page): one row per catenary mast, portal, tunnel, wall, signal, track peg, balise, cable pit, cabinet, street light, platform, turnout and patch of vegetation near the track. And in the file next to it, with "_PK" before the extension, a chainage table of each track with its gauge, its cant, its track spacing, its clearances and the distance to the vegetation. See [below](#the-inventory-database).

## The dialog box

| Field | Meaning |
|---|---|
| Trajectory (or axis of the line) | The file with the trajectory of the vehicle or with the axis of the line. |
| Search for tracks up to this distance on each side (m) | How far from the trajectory the tracks are searched, on each side. By default, 20 m. |
| Point classification | Sets the class of each point. Without it, only the vector data are generated. |
| Keep what is already classified | Points that already have a class (neither 0 nor 1) are not changed. |
| Synthetic points in the gaps of the rails and of the ground | Adds the synthetic points. Those of a previous run are replaced. |
| Vector | Generates the vector data in a new document. |
| Alignment with its geometry and template (.VIA) | Also generates the alignment. **Parameters...** opens those of **Fit axis geometry**, which are the same. |
| Inventory database (MMS database) and chainage table | Writes the inventory database to the file below (choose it with the **...** button): a .txt file or, with extension .html or .htm, a web page. By default, a web page next to the data, with their name and "_BBDD": for `Metro33.las`, `Metro33_BBDD.html`; for a project, next to the project file. The previous file is kept if it is in the folder of the data and its name starts with theirs; otherwise it is replaced by the default one, so as not to overwrite that of other data. The chainage table goes in the file next to it, with "_PK" before the extension. As web pages, both open in the browser when the tool finishes. It can be requested without classifying and without the vector data: then it comes from the classes the points already have. The MMS module dongle is needed. |
| One row of the chainage table every (m) | How many metres apart the rows of each track go in the chainage table. By default, 10 m. |
| LiDAR classes... | The class of each element. See [Railway classification LiDAR classes](clases-lidar-ffcc.md). |
| Vector codes... | The code of each element of the vector data. See [Railway classification vector codes](codigos-vector-ffcc.md). |
| Default values | Restores the default values of the fields of the dialog box (not of the classes or the codes, which have their own button in their table). |

### The classes

The class of each element and its default, in [Railway classification LiDAR classes](clases-lidar-ffcc.md). Each element must have a class different from the others; only the catenary classes can repeat among themselves.

### The vector codes

The code of each element and its default, in [Railway classification vector codes](codigos-vector-ffcc.md).

## Railway vector

In the **MMS** ribbon, **FFCC** group, **Railway vector** generates the vector data from an already classified point cloud, without changing it, with the same dialog box without the classification fields or the trajectory. If requested, also the alignment and the inventory database. It works with a file and with a project, like Railway classification.

The tracks come from the classified rails, without the trajectory. It gives the same as Railway classification (the tracks, the sleepers, the catenary, the tunnels, the face of the platforms and that of the walls, the outline of the canopies, the signals and their objects, and the street lights) from the points of their class, so it picks up the corrections made by hand and works with a point cloud classified by another program:

* A platform or a wall with 2 m or more of its points moved to another class comes out split at that stretch. Gaps of 3 m or less with no points are skipped.
* A canopy comes out whole, with the same outline as in Railway classification, as long as 40 % or more of its area still has points of its class; otherwise it does not come out.
* What is in the class of a signal, a track peg, a balise, a cable pit, a cabinet or a street light and no detector recognises (placed by hand, for example) comes out as a prism for each group of 10 points or more.

Without the trajectory, the frame of the tracks is somewhat different: the ends of the platforms and of the walls may move up to 1 m from those of Railway classification, and the signals and the street lights, a few centimetres.

## The platforms

A platform is a flat surface along the track, 0.4 to 1.4 m above the rail and 1.2 m wide or more and 20 m long or more, with its edge 5 m or less from the track axis. Its edge is searched from the track: a slot next to it, through which lower ground is seen, does not cut it, nor does what is seen under a platform overhanging its refuge; what is not a surface (a bush in front of the platform) is not platform. The face of the platform, from its edge to its foot, is platform. Its ends reach as far as its slab; at the border of a file, the platform continues in the next one.

The wall at the outer edge of a platform (a wall 2 m high or more standing on its slab, along the track) is wall, also its top leaning outwards, even if something is seen behind it or the cloud ends at it.

On the slab of a platform (up to 4 m above it) there is no vegetation: the pillars of the canopy are canopy; the signs with the name of the station (on two posts or hanging between pillars) and the information panels on two posts, signal, with their prism in the vector data; anything else (a bench, a person, a panel hanging from a pillar), unclassified. This also applies to the points that already had another class, except with **Keep what is already classified**. The crown of a tree from outside hanging over the platform is vegetation. A sign less than 1.5 m long (1 m, for a panel on two posts), or across the track, stays unclassified.

## The walls

A wall is wall from top to bottom, also above a recess in its face 1 m high or less, however shallow (some grilles, a niche) if above it the face goes on in its plane; what is inside the recess may stay unclassified. What lies in the plane of the face with air behind it (a sign, the edge of an overpass) is not wall.

A fence on a low wall is wall as a whole, with both its layers if it has two (also a back layer of sparse bars, only seen from above); whatever is attached behind it (a tree crown, a hedge) is not.

A wall or a fence along the track is wall from one end of its alignment to the other: also the short stretches, or those next to the edge of the cloud, that follow another one; the panels of the plinth between the pillars, and the gaps of 3 m or less between two stretches of the same alignment; also a stretch between two of them through which what lies behind is seen (a fence). Each one is wall where it really runs, even if it has a bend or comes closer to or moves away from the track, with the post at its end; beyond it, up to the wall it meets, or 3 m at most if it meets none. What covers the face (a bush or a post against it) and what lies behind it, not.

Cables running against the foot of a wall, along it, are wall. A wall or a fence across the track (at the corner of another one) is wall along its whole length, also beyond the wall it crosses, except a hedge. A wall with vegetation against part of it (behind or in front) is wall in the rest. What covers the top of a wall on both sides without coming from the ground (a bush wider than the wall) is not wall, but the crest of the wall is.

## The catenary wires

The pieces of the same wire of a track (the contact wire or the messenger wire) are joined into one even if there is an unseen stretch between them, if they match relative to the track (their stagger and their height above the running plane): the gap follows the track and passes through the points of the wire seen in it. A piece at a different height from the others is skipped; one running inside the joined contact wire, at another height, is another cable.

A track with no contact wire seen, next to another that has one (in a tunnel, the track the vehicle runs on, whose contact wire lies above the scanner and is hardly seen), gets its own: at the height given by its few points, close to that of the other contact wire, and only where those points confirm it. And a wire at the height of the messenger wire of its track, with no contact wire under it, is the messenger wire.

A dropper takes what lies between the contact wire and the messenger wire 8 cm or less from it across the track and 20 cm or less along it (the mobile mapping system stretches vertical things along the track); next to a mast (1.5 m or less), 8 cm along it too: what is beside it belongs to its cantilever.

## The objects of the vector data

The vector data of Railway classification and of Railway vector carry a database with one row per object: each track, guard rail, sleeper, catenary wire or cable, mast, portal, cantilever, tunnel, platform, wall, canopy, signal, track peg, balise, cable pit, cabinet and street light. Each line of the drawing is linked to the row of its object, and the lines of the same object (the two rails, the axis and the outlines of a track; the two prisms of a street light) to the same row.

The columns, empty where there is no data:

| Column | What it is |
| --- | --- |
| ID | The number of the object, from 1. |
| CODIGO | Its code in the vector data. Its lines may also have other codes, such as the outlines of the rails of a track. |
| OBJETO | Its name: Track, Pole (a mast), Platform… |
| VIA | The number of its track, from 1. |
| PK_INI, PK_FIN | The chainage where it starts and where it ends, such as "2 + 555". |
| M_INI, M_FIN | The same chainages, in metres, to sort and filter. |
| LADO | The side of the line: Izq (left), Der (right), Ambos (both) or Centro (centre). |
| X_INI, Y_INI, X_FIN, Y_FIN | The coordinates of its ends. |
| Z_BAJA | Its lowest height. |
| ALTURA | How much it rises above its foot. In a wall or a platform, the average along it, without the slope of the track. |
| LONGITUD, AREA | Length and area, in metres and square metres. The area is empty in a platform or a canopy cut by the limit of the files. |
| DIST_EJE | The average distance to the line. |
| DETALLE | What is specific to each object: the gauge and the cant of a track, the height of a wire above the rail, the masts of a portal… |

* **The whole table**: **Edit** ribbon, **Databases** group, **Database**.
* **The object of a line**: with the line selected, open its [information](../../otras-herramientas/editar-elementos/informacion-de-linea.md) and press the **[View links](../../otras-herramientas/editar-elementos/informacion-de-atributos.md)** button, which gives its record and all its columns. Records start at 0: record 311 is the object with ID 312.
* **The lines of an object**: **Select by links** (**Edit** ribbon, **Databases** group), with table 2 and its record.

When the vector data are saved as .bin, DXF, DWG or DGN, the database goes next to it, in a .dbf file with the same name, and is read when it is opened. With DXF, DWG and DGN, if the folder has a Shapefile with that name, the .dbf belongs to it: the database is not saved and the panel says so. Its ALTURA is not the one of the [inventory database](#the-inventory-database), which in a long object also counts how much the track rises.

## The inventory database

It comes from the point cloud with its classes: those the classification has just set or, without classifying (or in **Railway vector**), those the points already had, also the ones corrected by hand. In a project, from all the chosen files at once: a wall that continues from one file to the next is a single row. The chainage is the distance along the line (the trajectory or the axis) from its start.

**The objects**, in the chosen file, with the format of the [road database](../trazado/clasificacion-de-carreteras.md#the-inventory-database): the same columns, CODIGO, PK_INI, PK_FIN, LADO, X_UTM_INI, Y_UTM_INI, X_UTM_FIN, Y_UTM_FIN, Z_BAJA, ALTURA, LONGITUD, AREA and DIST_EJE. Each object is the touching points of its class (in 0.5 m cubes): a catenary mast, with the code of the mast (a portal, with its masts and its beam, is a single row: **Ambos** if it crosses the line), a tunnel, a wall, a signal, a track peg, a balise, a cable pit, a cabinet and a platform, each one with the code of its vector data (the platform, that of its edge). And, with their own code, the turnouts (**DESVIO**) and the nearby vegetation (**VEGETA**).

* **Z_BAJA**: the lowest of its points. **ALTURA**: how far it rises above that.
* **LONGITUD**: what it covers along the line or across it, whichever is larger.
* **AREA**: that of its footprint, in 0.5 m squares.
* **DIST_EJE**: the mean distance of its points to the line.

A tunnel, a wall or a platform with a footprint under 1 m² is not output: it is a loose piece.

**The turnouts** come from the detected tracks: where the axis of a diverging track, extended, crosses that of another one. Each one goes from the crossing (its coordinates, at the chainage of that side) to where the diverging track is already detected as a track, with its rails. **LADO** is the side of the diverging track with respect to the other one (never «Centro», even if the crossing is next to the line); **Z_BAJA**, the height of the axis at the crossing; **LONGITUD**, the distance along the line between both chainages; and **DIST_EJE**, that from the crossing to the line. **ALTURA** and **AREA** are 0. A crossover between two parallel tracks is two turnouts.

**The nearby vegetation** is each patch of vegetation (its touching points, in 0.5 m cubes) with something 6 m or less horizontally from a rail, at any height (also in a gap of up to 25 m where the track was not detected: what covers it). In it, **DIST_EJE** is that minimum distance to the nearest rail (0 if there is vegetation between the rails), not the distance to the line. Only the vegetation in that 6 m band counts: of a wood next to the track, what lies in it is output. A patch with a footprint under 1 m² is not output. Its **LADO** is the side of the line where it lies, even if it is next to it.

The rows go by type, in that order (the turnouts and the vegetation, at the end), and within each type by chainage.

**The chainage table**, in the file next to it and in the same format: for each detected track (all of them, not only the surveyed one), one row every 10 m (as set in the dialog box). What belongs to each rail goes in two columns, that of the left rail and that of the right rail, in the direction of the line. A cell without a measurement holds "-".

| Column | Meaning |
|---|---|
| VIA | The number of the track. |
| RECORRIDA | **Si** on the track the vehicle runs on. |
| PK | In "km + m". |
| X_UTM, Y_UTM, Z_CARRIL | The axis of the track at that chainage, with the elevation of the running plane (the mean of the two rails). |
| ANCHO | The track gauge: the median of what was measured in the metres of the row. |
| PERALTE | The elevation of the left rail minus that of the right rail: the median in the metres of the row. |
| ENTREEJE_IZQ, ENTREEJE_DER | The distance from the axis of the track to that of the next track, on the left and on the right. |
| H_CONTACTO_IZQ, H_CONTACTO_DER | The height of the contact wire above each rail, vertically: the median in the metres of the row. |
| GALIBO_V_IZQ, GALIBO_V_DER | The vertical clearance of each rail: from it to the lowest thing above it, 0.25 m from it or less across: the vault of a tunnel, a canopy, the beam of a portal, a wall or a signal. Unclassified points (an overpass) only count 0.3 m or more above the contact wire, because there may be a train below and a pantograph next to the wire (without a catenary, above 4.5 m), and if they are above both rails at once, 1 m or less apart in height: what is above a single rail is usually a cable. The catenary wires, droppers, cables, cantilevers and cross connections, the tunnel elements and the vegetation do not count. |
| GALIBO_L_IZQ, GALIBO_L_DER | The lateral clearance: horizontally, from the left rail to the nearest thing on its left and from the right rail to the nearest thing on its right, up to 4 m above the rail and 6 m from it or less: a mast, a wall, a platform, a canopy, a tunnel or its elements, a signal, a track peg, a cable pit or a cabinet. Between two tracks only what lies before the other one counts, also up to 2 m beyond where the other one starts or ends and where only one of its rails is seen; unclassified points (a train) and the vegetation do not count. |
| DIST_VEGETACION_IZQ, DIST_VEGETACION_DER | The distance to the vegetation: horizontally, from the left rail to the nearest one on its left and from the right rail to the nearest one on its right, at any height and up to 6 m. As in the lateral clearance, between two tracks only what lies before the other one counts. |

The metres of a row are those with their centre from 5 m before to 5 m after its chainage (each metre goes in a single row). The clearances and the distance to the vegetation are the minimum in them; the gauge, the cant and the height of the contact wire, the median of what was measured in them; the axis and the track spacing, those of its chainage.

## Catenary masts

A mast is a solid column 1.5 to 5 m above the track plane, between 1.2 and 4 m from the axis of the nearest track and higher than the contact wire, with its cantilever up to the wire (the nearest one running over a track; at a turnout, if the cantilever also holds the catenary of the other track, 0.8 m or less beyond that wire, up to it). Without a cantilever, it is also a mast if two or more catenary cables, seen along 20 m or more, run close to it (0.6 m or less), it is thin (its narrower side, 0.45 m or less) and there is no tree crown around it: the feeder masts, or one with signals that carries its cables. Without a cantilever, a mast where two or more catenary wires end, seen along 3 m or more, with their end 1.5 m or less from it and not continuing on the other side (a tree hiding the cables is not a mast), is also a mast: an anchor or tensioning mast. Its equipment (what is attached to it 1.2 m or less from it, from 0.5 m above the track plane, and what hangs below it: the counterweights and the pulleys; not what touches it without rising above 2.5 m and spans more than 0.6 m, such as a bush, a hedge or a cabinet) is found as mast, and its guy wires (also two, one above the other) as other cables. A mast without a cantilever touching it (a counterweight filling its columns) is the same mast. A mast with a cantilever where two or more such wires end, with no tree crown around it (a tensioning mast that also holds the catenary of another track), also gets its equipment and its guy wires. A street light or a high signal touching two catenary cables is also found as a mast. Where a track splits (at a boarded level crossing, with a flush rail that is not seen), its axis continues, up to 15 m, along the rail that is seen: the mast in that stretch is not lost.

## Trackside signals

It detects the posts with a plate (signs and kilometre or hectometre posts) and the high light signals (a mast with the box of the lights). The dimensions come from the Spanish catalogue of railway signals (BOE-A-2017-556): signals are placed about 2.8 m from the track axis; the box of a high signal, with its lowest light 2.5 m above the rail; the plates, with their lower edge 1.2-1.65 m above it.

A signal is an isolated object, between 1.3 and 4.5 m from the axis of the nearest track, with a thin, vertical post and a head on top:

* **Plate**: a thin head, with its lower edge 2 m or less above the rail. Also a small head (0.35 m wide or less), even if it is not thin, on a post thinner than it; so the cap of a post slightly wider than the post and 15 cm high or more is also found as a plate.
* **High signal**: a box taller than it is wide, from 2 m above the rail.
* **Plate on a catenary mast**: a thin plate (0.15 m wide or more, 0.9 m long or less and 15 cm thick or less) hanging from a catenary mast, vertical and no more than four times longer than wide, between 1 and 6 m above the ground: discs, diamonds or signs. The mast stays a mast. A counterweight seen only from its face is also found as a plate; a diamond of 0.9 m or more, a double-sided plate or one seen edge-on may not be found.

* **Stacked plates on a mast**: when the plates on a mast touch each other (two diamonds tip to tip, tangent discs), are split into two wings by the mast or are thickened by their bracket, the pieces that do not pass on their own are also found as plates if they lie in the plane of a plate on the same mast, or in a parallel plane 0.4 m or less away (the one on the other side), are vertical, measure up to 2.7 x 1 m and have at least two empty corners: diamonds, discs and their wings. A flat counterweight, a flat bar or a cable (rectangles) are not; flat ivy stuck to the mast next to a plate may be found as a plate.
* **Light signal mast**: a single mast, 3.5 to 7 m high, starting 1.5 m or less above the ground (it may stand on its plinth), with its inclined ladder (straight, with its two parallel rails and its rungs every 0.2-0.4 m, 0.25 to 0.7 m wide and between 6° and 45° from the vertical; a tie from the ladder to the mast or boxes hanging from the mast do not spoil it; a guy wire, a strut or a branch is not a ladder) and the platform with the signal in its top 2.5 m. It is found as a high signal; its plinth, if it does not touch the mast, as a track cable pit. A vertical ladder, one with half of its rungs not seen, one seen in pieces or a lower platform may not be found; a two-stemmed tree with twigs crossing at regular intervals may be found as a light signal mast.
* **Tower**: a high signal with its cage and its ladder, 3.5 to 7 m high and 2.5 m or less in plan, made of vertical members (the columns of the cage, the ladder and the mast), with the mast 0.4 m or more above the rest or with all its members together, within 0.5 m (an H post with signals). It is found as a high signal.

A post on its own, a street light, a cabinet (it has its own class), a bin on its post, the crown of a young tree on its trunk, a tree (it has no vertical members) and the foot of a catenary mast are not signals.

Low light signals and signals hanging from a wall or a tunnel side wall are not detected yet. Neither is a signal touching a fence or a bush.

## Low trackside objects

Each one, with its own class:

* **Track peg**: an isolated stake 0.35 to 0.9 m high and 0.3 m or less in plan, solid and with nothing above it, between 1.9 and 4.5 m from the track axis. Sometimes its lowest 15-20 cm stay as ground.
* **Balise**: an object between the two rails of a track, 0.2 to 2 m long and 0.7 m wide or less, with its top between 30 cm below and 10 cm above the rail heads. Only on the tracks that are detected (also in the gap between two pieces of the same track): if a track is not found, neither are its balises.
* **Track cable pit**: a box 0.3 to 1 m high and 0.4 to 2.5 m wide, with a flat lid and its foot on the ground, 8 m or less from the track axis. It can carry a post. Whatever has that shape is also found as a cable pit: a box on a short post, a bench without a backrest, a bin with a lid or a trimmed hedge.
* **Trackside cabinet**: a box 1.1 to 2.5 m high and 0.3 to 1.5 m wide, with a flat top, walls and nothing above it, with its foot on the ground and 8 m or less from the track axis, outside the platforms. Whatever has that shape is also found as a cabinet: a container, a chest, a trimmed hedge, a pillar or a small hut. A cabinet turned with respect to the track, with its door open or less than 0.3 m deep may not be found.

The balise, the cable pit and the cabinet are classified whole: what lies in their footprint, from 8 cm above the ground, belongs to them even if the ground, the ballast or a sleeper had taken it.

A tuft of grass (it has few points per voxel), a stone, a round bush and the foot of a bollard or of a bin are not trackside objects.

What already had the signal class (for example, from the [urban classification](../urbana/clasificacion-urbana.md)) and is not found as a signal now becomes unclassified, but only where a trackside signal could be (from 0.55 to 5.25 m from the axis of a track and up to about 7.5 m high). What was a track peg, a balise or a cable pit, in the whole strip where they are searched for.

## Street lights

A street light is a thin post (0.35 m or less) 3 m high or more above what it stands on (on a platform, its slab), with an arm at the top of 0.5 m or more (the lamp) or 9 m high or more without it, away from the catenary masts and between 3.5 and 15 m from the centreline of the nearest track (the catenary masts and the signals stand closer). The pole must be a single one, thin and straight; a sign, a banner or a branch attached to it does not matter. A tree (its crown is thick, or its trunk bends or splits into branches), a pillar of a canopy or of an underground station (under a canopy or a tunnel vault, 1 m or less above its top, or touching them) or anything against a wall are not street lights. A sign at the top of a post 5 m high or less is not a street light either, even off the platform (a thin panel at least 1.2 m long and 0.4 m high, such as a station name sign sticking out from its post): it is a signal, with its prism in the vector data.

What already had the street light class (for example, from the [urban classification](../urbana/clasificacion-urbana.md)) and is not found as a street light now becomes unclassified, but only in the track corridor.

In the vector output, each street light is two prisms, as in the urban and road classifications: the pole, from its foot to the head, and the head (the arm with the lamp), oriented along the arm. The head is the wide part that reaches the top: a small box or plate attached to the pole lower down is not, but another, lower lamp is. The identical street lights of a station (consecutive along the track, 25 m or less from one another, of a similar height and three or more, on both sides) are all drawn with the same model, that of their median measurements: each one in its place, at its foot and with the arm towards its side (that of the others on its platform, or towards the other platform). This way the extra points of one street light do not distort its drawing. Those that belong to no series keep their own measurements.

## Vegetation

Vegetation is what is left without another class 0.25 m or more above the ground and has the shape of a tree crown, a shrub or a bush (its points, spread out in space), with the branches inside and outside it and the trunks below; not built structures, even with corners: a wall, a mesh fence, a low wall or a cabinet.

A wire fence with posts is not vegetation, even if its wires are sparse or a bush is pressed against it: it keeps the class it had. A fence is a row of four posts or more (thin columns, full from 0.3 to 0.8 m above the ground and 0.8 to 2 m high) 1.2 to 6.5 m apart (also if one is missing), with their tops at the same height, in line (also if the fence turns) and with the top wire from one post to the next, with nothing at its sides just below it (tall grass does not count). A hedge or a row of trees is not a fence. A stretch of fence covered by a tall bush can still come out as vegetation.

## Tunnels

* **What a tunnel is**: a stretch of track closed above and at the sides (a vault or a slab, with its side walls) 20 m long or more. A shorter one is an overpass, except under a vault (its roof changes height across the track): from 6 m, it is a tunnel. A flat-roofed underpass is not, even with haunches in its corners.

* **The tracks**: under the vault all of them are detected, also the one that, in the shadow of its rails, only lets the vault be seen.

* **Its class**: the lining, 0.2 m or less from the contour of its section, is tunnel; what is attached to it on the inside, up to 1 m (cables, trays, brackets), tunnel elements. Outside the contour, 3 m or more from the portals, the lining that the section does not capture (the joints between rings, a recess, a niche) is also tunnel. What lies less than 10 cm above the foot of the side walls (the floor and its ditches) is the track bed, with its own classes; but a ditch or a channel (a face that ends 0.3 m or more below the track) is wall, also under the vault and from portal to portal even where it is not seen inside.

* **What hangs from the roof**: the catenary supports are cantilever: what hangs 0.4 m or more below the lining, touches it, runs across (it is no longer along than across), above the track, 1.5 m long or less and 2 m or more from the portals. Not what runs along (the wires, the cables, the conductor rail) nor what lies along the track (a light fitting).

* **The portals**: the headwall (the wall of the portal above and around the vault, across the track, also hanging over it in an underpass) and the walls of the portal, along the track, are wall.

The back of a niche more than 1 m from the contour stays unclassified, and a flat roof with very rounded corners is taken as a slab.
