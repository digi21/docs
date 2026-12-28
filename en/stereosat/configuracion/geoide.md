# Geoid
<!-- id: stereosat.config.geoide -->
<!-- origen: ebfa9fe30ee4deac9aa8f35966d7bab543707498 -->

The "Geoid" section downloads the EGM2008 geoid grid. The geoid is the reference surface for
orthometric heights (those used on maps), and EGM2008 is the Earth Gravitational Model 2008 from the
National Geospatial-Intelligence Agency (NGA). The 1-arc-minute grid takes up 933 MB (1 MB = 1.000.000
bytes) and is not included with StereoSat.

The grid is required to:

- display the cursor's EGM2008 height (see ["Coordinates"](coordenadas.md));
- use a [digital surface model](../modelos-digitales-de-superficies.md) (DSM) with EGM2008 heights;
- enter EGM2008 heights in "Go to coordinates" and in the points file for RPC
  (rational polynomial coefficients) block adjustment.

## Download

1. Click "Download".
2. Confirm in "Download the EGM2008 grid?".
3. Follow the progress in this section or under [Background tasks](../tareas-en-segundo-plano.md). Click
   "Cancel" to stop the download.

The status changes from "Not downloaded" to "Downloaded (…)". The grid is saved in
`%LOCALAPPDATA%\StereoSat\Mallas`.

## Delete

1. Click "Delete".
2. Confirm in "Delete the EGM2008 grid?". StereoSat stops displaying EGM2008 heights.

## Errors

| Message | What to do |
|---|---|
| "The download failed: …" | Check the connection and free space, then download again |
| "the downloaded file does not have the expected size. Download it again." | Download again |
| "the server did not send data for 60 seconds. Try the download again." | Try again later |
| "The grid could not be deleted: …" | Resolve the cause indicated in the message, such as a file in use, then delete again |
