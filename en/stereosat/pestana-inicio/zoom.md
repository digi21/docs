# “Zoom” group
<!-- id: stereosat.group.zoom -->
<!-- origen: 131746915b510d1810c54ffe76d243166e4c7b2c -->

The “Zoom” group on the “Home” tab changes the image scale. All four buttons require an open
image or stereo pair. View changes are animated.

| Button | Shortcut | Action |
|---|---|---|
| “Zoom in” | Page Down | Multiplies the scale by 2 |
| “Zoom out” | Page Up | Multiplies the scale by 0,5 |
| “Zoom extents” | F3 | Fits the view to the window |
| “Zoom 1x1” | F4 | Displays one image pixel in the area of one screen pixel |

Hold Page Down or Page Up to zoom repeatedly.

## Zoom center

- With a stereo pair, zooming keeps the center of each eye's view fixed, where the mark is.
- With a single image, zooming keeps the pointer position fixed. If the mouse is captured or the
  pointer is outside the image, it keeps the center of the image area fixed.

## Zoom extents

With a single image, “Zoom extents” centers the image and applies the largest scale that shows it entirely in the window. With a stereo pair,
it fits the area covered by the left image and moves the cursor to its center, at the height of the model's
origin point (the reference height of the rational polynomial coefficients, or RPCs). It preserves the
vertical parallax correction.

## Zoom 1x1

With a stereo pair, “Zoom 1x1” calculates the scale using the left image at the cursor position. Use it to view
pixels without enlarging or reducing them.

## Zoom with the mouse

The mouse wheel changes the zoom: each notch multiplies or divides the scale by 2. With a stereo pair and an
XYZ mouse, use Shift + wheel to change the zoom (see [“Mice”](../configuracion/ratones.md)). Double-clicking
fits the view to the window. See [“Mouse” group](raton.md).
