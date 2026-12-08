# Orientation of stereo pairs on the screen
<!-- id: orientacion-de-los-pares-en-pantalla -->
<!-- origen: 319a7d46f8adab26221213beb56079a43faab77f -->

The examples use two types of satellite stereo pair: the optical pair that the satellite acquires along the ground track in a single pass, and the ICEYE synthetic aperture radar (SAR) pair, which is formed from two passes. Digi3D.AI orients each image with its Rational Polynomial Coefficients (RPC), which transform longitude, latitude and height into the row and column of the image. A program calculates every figure with sensor models; the numbers in the figures are results of that calculation.

## Conventions

* Plan views have north at the top and east on the right.
* On the screen, a positive rotation is counterclockwise.
* Parallax is the displacement of a point between the left image and the right image. If xL and xR are the horizontal screen coordinates of the point in the left image and in the right image, relief is correct when xL − xR increases with the height of the point: the operator then perceives high points as closer than low points.
* Blue identifies the left image of the model, orange the right image, and green the vector p4 − p3 that Digi3D.AI calculates (section 6).
* The example scene has a road with an intersection and a crosswalk, a plot, a house with a gable roof (eaves 5 m and ridge 8 m above the ground) and a 20 m tower.

## 1. Satellite orbit and ground track

Optical Earth observation satellites and ICEYE satellites follow near-polar, sun-synchronous orbits (the orbit passes over each latitude at the same local solar time), with an inclination close to 98°. On each revolution, the satellite makes a descending pass, from north to south, and an ascending pass, from south to north (figure 1).

![Near-polar orbit and descending and ascending passes](../../../../../images/rpc-orientacion-orbita-y-pasadas.png)

**Figure 1.** (a) Near-polar orbit with the descending pass (north → south) and the ascending pass (south → north). (b) In plan view, the ground track of a descending pass has an azimuth close to 192° and that of an ascending pass close to 348°: both deviate about 12° west of the meridian.

### Ground track azimuth

The ground track is the line that the point directly below the satellite follows over the ground. The ground track azimuth is the angle of the direction in which the point directly below the satellite moves, measured clockwise from north: 0° is north, 90° east, 180° south and 270° west. An azimuth of 192° indicates a southward direction deviated 12° to the west. In a descending pass, two causes deviate the ground track west of the meridian (figure 2):

1. Orbit inclination. With an inclination i of 98°, the orbital plane does not contain the axis of the Earth and the satellite also moves west. Without the rotation of the Earth, the direction of motion at latitude φ deviates from south by an angle d₁ that satisfies sin d₁ = |cos i| / cos φ: d₁ is 8.0° at the equator, 8.5° at 20° latitude and 10.5° at 40°.
2. Rotation of the Earth. The surface of the Earth moves east at 465 m/s at the equator, at 437 m/s at 20° latitude and at 356 m/s at 40°. The satellite moves over the ground at about 6.8 km/s at an altitude of 700 km and, relative to the ground, it also moves west at the speed of the surface. That component deviates the ground track a further 3.8° at the equator, 3.6° at 20° latitude and 2.9° at 40°.

The two deviations add up to 11.8° at the equator, 12.1° at 20° latitude (azimuth 192.1°) and 13.4° at 40° (azimuth 193.4°). The examples on this page use a descending ground track with an azimuth of 192°. In an ascending pass, both causes deviate the ground track west of north and the azimuth is 348°, with the same deviation. Because of this deviation, the rotation that Digi3D.AI calculates for the optical pair is +102° or −78°, not ±90° (section 5), and north ends up 12° below or above the horizontal of the screen.

![Contributions to the ground track azimuth](../../../../../images/rpc-orientacion-acimut-traza.png)

**Figure 2.** Descending ground track at 20° latitude with an inclination of 98°. The dashed purple arrow is the direction of motion without the rotation of the Earth; the red arrow is the westward displacement caused by the rotation of the Earth, at the same scale as the satellite velocity; the blue arrow is the ground track. The box magnifies the tips of the arrows 6 times.

## 2. Acquisition of the along-track optical pair

An along-track optical pair is acquired in a single pass. In a descending pass, the satellite first acquires the forward image, looking 20° forward, while it is north of the scene, and seconds later the backward image, looking 20° backward, when it is already south of the scene.

Digi3D.AI displays each image projected onto the reference plane, at height H (section 4). In that projection, a point at a height h above the reference plane appears displaced by h·tan 20° away from its sensor: the forward image displaces the top of the tower 7.3 m to the south and the backward image 7.3 m to the north (figure 3). Points on the ground are not displaced. The parallax is the difference between the two displacements, 2·h·tan 20° = 0.728·h (14.6 m for the tower and 5.8 m for the house ridge), and it has the direction of the ground track.

![Optical pair acquisition: rays and displacements](../../../../../images/rpc-orientacion-toma-par-optico.png)

**Figure 3.** Top: vertical section along the ground track with the rays from the ridge and from the top of the tower to the satellite in its two positions. Each ray intersects the reference plane at the point where the projected image shows the top. Bottom: position of the base and of the top of each object in the two projected images, calculated with the camera model.

## 3. Acquisition of the ICEYE radar pair

ICEYE acquires synthetic aperture radar (SAR) images. The antenna looks sideways (side-looking), perpendicular to the ground track, and the radar places each point in the image according to its slant range to the antenna. An ICEYE stereo pair is formed from two different passes, close in time, that observe the scene from the same side with different incidence angles. In the examples, both passes are descending, they have incidence angles of 30° and 35°, and both sensors are east of the scene. See also the [ICEYE](/digi3d-ai/referencia/ventana-fotogrametrica/sensores/rpc/extensiones/iceye.md) extension.

The top of an object of height h is closer to the antenna than its base. The radar places the top at the point of the reference plane that has the same slant range to the antenna, and that point is displaced toward the sensor by h / tan θ, where θ is the incidence angle (figure 4). This displacement causes the foreshortening of slopes that face the sensor and, when the slope exceeds the incidence angle, layover: the top appears between the base and the sensor. The displacement of the top toward the sensor is opposite to the displacement in an optical image, which displaces high points away from the sensor.

![ICEYE pair acquisition: foreshortening and layover](../../../../../images/rpc-orientacion-toma-par-iceye.png)

**Figure 4.** Top: section perpendicular to the ground track. The solid lines are the rays toward the sensors; the dashed lines join each top with the point of the reference plane that has the same slant range. Bottom: displacements calculated with the radar model; the top of the tower appears 34.6 m toward the sensor in the 30° image and 28.6 m in the 35° image.

Both images displace the tops in the same direction, toward the sensors, by different amounts: h / tan 30° = 1.732·h and h / tan 35° = 1.428·h. The parallax of the pair is the difference, 0.304·h (6.1 m for the tower and 2.4 m for the ridge), and it is perpendicular to the ground track. For the same height, the parallax of this pair is less than half that of the 20° optical pair (0.728·h). Figure 5 shows the two images of the scene, projected and with north at the top.

![30° and 35° SAR images of the scene](../../../../../images/rpc-orientacion-imagenes-iceye.png)

**Figure 5.** SAR images of the scene with incidence angles of 30° and 35°, projected to height H with north at the top. Tall objects lean toward the sensors, which are east-southeast of the scene.

## 4. Projection of the images to the reference system

Digi3D.AI does not display satellite images with their original rows and columns. The RPC Satellite (stereoscopic) sensor draws each image projected onto the ground: it transforms each pixel into longitude and latitude with the inverse transformation of the RPC of that image, at the `HEIGHT_OFF` height of that same RPC, and then into coordinates of the coordinate reference system (CRS) of the model. The result is an image with north at the top and east on the right, in which distances on the screen are proportional to distances on the ground. The projection changes three properties of the image (figures 6 and 7):

* Orientation. The rows of an original image follow the ground track and the columns are perpendicular to it, so north in the original image forms the angle of the ground track with the vertical: 12° in the examples. Depending on the direction in which rows and columns increase, the original image can also appear rotated 180°, as in an ascending pass whose first row is the first one the sensor acquires, or mirrored, with east on the left. The projected image always has north at the top and east on the right.
* Shape of the pixel on the ground. If an optical sensor samples equal angles in rows and columns and looks θ degrees away from the vertical, the pixel covers 1 / cos θ times more ground in the look direction than in the perpendicular direction: 1.064 times with θ = 20°, 6.4% more. In a slant range radar image, a pixel of size Δρ covers Δρ / sin θ on the ground perpendicular to the ground track: 2.00 times Δρ with a 30° incidence angle and 1.74 times with 35°. Without the projection, the two images of that pair would have scales that differ by 15% in that direction. Radar products that are already resampled to ground range, such as GRD (Ground Range Detected) products, do not have this elongation.
* Common system. Both images are in the same CRS and have the same orientation. Digi3D.AI calculates the rotation in that CRS (section 6) and applies the same rotation to both images.

The projection uses a single height for each image, so it does not remove the displacement of points at other heights: that displacement is the parallax that makes relief visible. The projection uses the RPCs that Digi3D.AI loads when it opens the pair; the [RPC block adjustment](/digi3d-ai/referencia/ventana-fotogrametrica/sensores/rpc/ajuste-en-bloque-de-rpcs.md) does not modify the projection.

To draw each projected image, Digi3D.AI calculates the bounding rectangle of the four projected corners of the image and a scale factor equal to the number of pixels on the longest side of the original image divided by the longest side of that rectangle, in CRS units. Each image has its own factor: both images are displayed at the same scale when the two factors are equal, as in the pairs of figures 6 and 7.

![Projection of the optical pair to the CRS](../../../../../images/rpc-orientacion-proyeccion-optico.png)

**Figure 6.** Optical pair of the descending pass. (a) Crop of each original image, with row 0 at the top: north forms 12° with the vertical and the pixel measures 0.50 m × 0.53 m on the ground. (b) Footprint of the crop on the ground, with a line every 40 pixels, and the bounding rectangle of its four corners (dashed line). (c) Projected image: the bounding rectangle with north at the top. Both projected images have the same scale factor, 1.69 pixels per meter.

![Projection of the ICEYE pair to the CRS](../../../../../images/rpc-orientacion-proyeccion-iceye.png)

**Figure 7.** ICEYE pair with incidence angles of 30° and 35°, in slant range. (a) Crop of each original image: the columns increase with the range to the sensor, so east is on the left (mirrored image), and the scene appears compressed along the columns by a factor sin θ (0.50 with 30° and 0.57 with 35°). (b) Footprint of the crop on the ground. (c) Projected image, with the same scale factor in both images, 1.69 pixels per meter.

## 5. Why Digi3D.AI rotates the images

The eyes of the operator are separated horizontally. The operator fuses the two images in stereo when the parallax is horizontal on the screen; a vertical component of the parallax prevents fusion. Figures 8 to 11 show the example scene as Digi3D.AI would present it to each eye without rotating the images and after the rotation that it calculates, and an overlay of the two images: red is the image that the left eye sees and cyan the image that the right eye sees, as in an anaglyph. Δx and Δy are the differences x(left eye) − x(right eye) and y(left eye) − y(right eye) of the top of each object, in ground meters.

### Optical pair

In an along-track pair, the parallax has the direction of the ground track, close to the north-south direction. Without rotating the images, with north at the top, the top of the tower appears 14.2 m lower in the image of the left eye than in the image of the right eye, and the ridge 5.7 m lower: that vertical parallax prevents fusion. Digi3D.AI rotates both images by the same angle so that the ground track becomes horizontal. After the rotation, the parallax of the tower is +14.6 m horizontally and 0 m vertically. Ground features coincide in both images, and the horizontal separation increases with the height of the object: 5.8 m for the ridge, at 8 m, and 14.6 m for the tower, at 20 m.

![Case A not rotated and rotated](../../../../../images/rpc-orientacion-giro-caso-a.png)

**Figure 8.** Case A: optical pair of the descending pass with the forward image on the left. Top, not rotated: the tops are separated almost vertically. Bottom, after the +102° rotation: the tops are separated only horizontally and north points to the left.

The sign of the rotation depends on which of the two images is the left image of the model. In case A, the left image is the forward image and Digi3D.AI rotates the pair +102°; in case B, the left image is the backward image and the rotation is −78° (figure 9). The two rotations differ by 180°: north is on the left in case A and on the right in case B.

![Case B not rotated and rotated](../../../../../images/rpc-orientacion-giro-caso-b.png)

**Figure 9.** Case B: the left image is the backward image. After the −78° rotation, the parallax is horizontal and north points to the right.

### ICEYE pair

In an ICEYE pair, the parallax is perpendicular to the ground track, close to the east-west direction, and it is already almost horizontal with north at the top: Digi3D.AI rotates the pair by an angle close to 0° or 180°. The difference from 0° or 180° is the angle between the ground track and the meridian, 12° in the example. In case C, the left image is the 30° image: the rotation is +12° and north is at the top (figure 10). In case D, the left image is the 35° image: the rotation is −168° and north is at the bottom (figure 11).

![Case C not rotated and rotated](../../../../../images/rpc-orientacion-giro-caso-c.png)

**Figure 10.** Case C: ICEYE pair with the 30° image on the left. Without rotation, the parallax of the tower is already almost horizontal (Δx = +5.9 m, Δy = −1.3 m). After the +12° rotation, Δy is 0.

![Case D not rotated and rotated](../../../../../images/rpc-orientacion-giro-caso-d.png)

**Figure 11.** Case D: the left image is the 35° image. Without rotation, Δx is negative (−5.9 m) and relief would appear inverted. After the −168° rotation, Δx = +6.1 m and north points down.

### Which image is on the left: the sensors in plan view

In the calculated cases, the rotation places the base of the pair on the right of the screen: the vector, in plan view, from the sensor of the left image to the sensor of the right image. Figures 12 to 15 show, for each case, the sensors in plan view, the vector p4 − p3 that Digi3D.AI calculates (section 6) and the screen after the rotation.

* Case A: the left image is the forward image, acquired north of the scene. The base points south and north is on the left.
* Case B: the left image is the backward image. The base points north and north is on the right.
* In an ascending pass, the satellite acquires the forward image south of the scene: with the forward image on the left, north is on the right (case G in table 1); with the backward image on the left, north is on the left (case H).
* Case C: the sensor of the left image (30°) is west of the sensor of the right image (35°). The base points east and north is at the top.
* Case D: the sensor of the left image (35°) is east of the sensor of the right image. The base points west and north is at the bottom.
* If the sensors of both passes are west of the scene (cases E and F in table 1), the relationship with the incidence angle is reversed: with the 30° image on the left, north is at the bottom.

![Case A in plan view and on the screen](../../../../../images/rpc-orientacion-planta-caso-a.png)

**Figure 12.** Case A in plan view (left) and on the screen after the +102° rotation (right). The vector p4 − p3 points south, from the left sensor to the right sensor; on the screen it points to the right.

![Case B in plan view and on the screen](../../../../../images/rpc-orientacion-planta-caso-b.png)

**Figure 13.** Case B. The vector p4 − p3 points north; after the −78° rotation it points to the right of the screen, and so does north.

![Case C in plan view and on the screen](../../../../../images/rpc-orientacion-planta-caso-c.png)

**Figure 14.** Case C: the left image was acquired during the pass with a 30° incidence angle; its sensor is west of the sensor of the 35° image. The vector p4 − p3 points east-southeast; after the +12° rotation, north is at the top.

![Case D in plan view and on the screen](../../../../../images/rpc-orientacion-planta-caso-d.png)

**Figure 15.** Case D: the left image was acquired during the pass with a 35° incidence angle. The vector p4 − p3 points west-northwest; after the −168° rotation, north is at the bottom.

## 6. How Digi3D.AI calculates the rotation

Digi3D.AI does not apply the rules of section 5: it calculates the rotation when it opens the model, from the RPCs of both images, with the method of section 3.1 of the paper "Epipolar resampling of linear pushbroom satellite imagery by a new epipolarity model" (direction of the epipolar line). The same calculation works for optical and radar images, because it only uses two transformations of each RPC: the forward transformation, from ground to row and column, and the inverse transformation, from row and column to ground at a given height. Digi3D.AI performs these steps (figure 16):

1. Takes the normalization point of the left RPC (`LONG_OFF`, `LAT_OFF`, `HEIGHT_OFF`), which is approximately at the center of the left image, and calculates with the left RPC its position a (row and column) in the left image. The height H of the calculation is `HEIGHT_OFF`.
2. Calculates with the left RPC the ground points p1 and p2 that project onto a at heights H + 10 m and H − 10 m. Both points are on the ray of a.
3. Calculates with the right RPC the positions b and c of p1 and p2 in the right image.
4. Calculates with the right RPC the ground points p3 and p4 that project onto b and c at height H.
5. Transforms p3 and p4 from longitude and latitude to the ground CRS of the model and calculates the azimuth of the vector p4 − p3. This vector is the direction of the epipolar line on the ground: it indicates where a point of the ray of a moves, in the right image projected to height H, when its height decreases.
6. Rotates both images by the angle azimuth − 90°, counterclockwise. After the rotation, p4 − p3 points to the right of the screen: a higher point appears in the right image displaced to the left relative to the left image, and the operator perceives it as closer.

If any inverse transformation does not converge, Digi3D.AI does not apply this rotation.

![Steps of the rotation calculation](../../../../../images/rpc-orientacion-calculo-del-giro.png)

**Figure 16.** The six steps of the calculation in case A. Steps 1 to 4: vertical section through the plane that contains both rays, with exaggerated vertical scale; in each panel, the elements of the step are in full color. Step 5: azimuth of p4 − p3 in the CRS. Step 6: screen after the rotation.

### Numerical check

A program reproduces steps 1 to 6 with two sensor models on a flat Earth: a pushbroom camera at an altitude of 700 km with a look angle of ±20° along the ground track, and a radar at 560 km with incidence angles of 30° and 35° and zero Doppler. The ground track has an azimuth of 192° in descending passes and 348° in ascending passes (cases G and H), and H = 500 m. The "xL − xR" column of table 1 gives the horizontal screen difference, in ground meters, of a point 50 m higher than H; it is positive in all eight cases, with the "Keep north in the upper half of the screen" option enabled or disabled, and the vertical difference is less than 10⁻¹⁰ m. The same program draws the figures with the positions that it calculates and stops if a figure does not match the calculation.

## 7. The "Keep north in the upper half of the screen" option

Beta version 2027.0.0.436 adds the [Keep north in the upper half of the screen](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion/satelite-rpc-estereoscopico/mantener-el-norte-en-la-mitad-superior-de-la-pantalla.md) option. After the epipolar rotation, Digi3D.AI measures the angle of north on the screen relative to the vertical, positive clockwise. If the option is enabled and that angle is outside the interval (−90°, 90°], that is, if north would be in the lower half of the screen (cases A, D, E and G in table 1), Digi3D.AI makes two changes at the same time:

* it adds 180° to the rotation of both images, and
* it swaps the eyes: it shows the left image of the model to the right eye and the right image to the left eye.

A 180° rotation keeps the parallax horizontal but changes its sign: the difference x(left eye) − x(right eye) of a high point becomes negative, and the operator perceives high points as farther away than low points. This inverted relief is called pseudostereo. Swapping the eyes changes the sign of the difference again and restores the relief. For this reason, Digi3D.AI never applies the 180° rotation without swapping the eyes. Figure 17 shows how the 180° rotation and swapping the images between the eyes affect relief in case A.

![180° rotation with and without eye swap](../../../../../images/rpc-orientacion-pseudoestereo.png)

**Figure 17.** Case A. Overlay of the left eye image (red) and the right eye image (cyan) with the calculated rotation (+102°), with the −78° rotation (+102° + 180°) without swapping the eyes, and with the eye swap. The black arrows go from the top in the left eye image to the top in the right eye image.

With the option enabled, north is in the upper half of the screen in all eight cases (figure 18). In descending passes (A and B) it is at the upper right, at +78° from the vertical with the 192° ground track; in ascending passes (G and H), at the upper left, at −78° with the 348° ground track; and in ICEYE pairs (C to F), at the top, at −12°.

![North direction in each case without and with the option](../../../../../images/rpc-orientacion-opcion-norte-arriba.png)

**Figure 18.** Screen of each case in table 1 without and with the option. The shaded area is the lower half of the screen. The angle of north is measured from the vertical, clockwise.

**Table 1.** Results of the numerical calculation. "North" is the angle of north on the screen relative to the vertical, positive clockwise, and the half of the screen where it is. xL − xR corresponds to a point 50 m higher than H. The last three columns give the result with the option enabled ("yes": the eyes are swapped).

| Case | Pair | Left image | p4 − p3 (E; N), m | Azimuth | Rotation | North | xL − xR (m) | Rotation (option) | North (option) | Eyes (option) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| A | Optical, descending | forward (north) | −3.03; −14.24 | 192.0° | +102.0° | −102° (lower) | +36.4 | −78.0° | +78° (upper) | yes |
| B | Optical, descending | backward (south) | +3.03; +14.24 | 12.0° | −78.0° | +78° (upper) | +36.4 | −78.0° | +78° (upper) | no |
| C | ICEYE, sensors east | 30° (sensor farther west) | +5.95; −1.26 | 102.0° | +12.0° | −12° (upper) | +15.2 | +12.0° | −12° (upper) | no |
| D | ICEYE, sensors east | 35° (sensor farther east) | −5.95; +1.26 | 282.0° | −168.0° | +168° (lower) | +15.2 | +12.0° | −12° (upper) | yes |
| E | ICEYE, sensors west | 30° (sensor farther east) | −5.95; +1.26 | 282.0° | −168.0° | +168° (lower) | +15.2 | +12.0° | −12° (upper) | yes |
| F | ICEYE, sensors west | 35° (sensor farther west) | +5.95; −1.26 | 102.0° | +12.0° | −12° (upper) | +15.2 | +12.0° | −12° (upper) | no |
| G | Optical, ascending | forward (south) | −3.03; +14.24 | 348.0° | −102.0° | +102° (lower) | +36.4 | +78.0° | −78° (upper) | yes |
| H | Optical, ascending | backward (north) | +3.03; −14.24 | 168.0° | +78.0° | −78° (upper) | +36.4 | +78.0° | −78° (upper) | no |
