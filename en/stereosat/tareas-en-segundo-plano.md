# Background tasks
<!-- id: stereosat.panel.background-tasks -->
<!-- origen: 74d47b9eb450f49b06c77857d9204cb3db94093f -->

The “Background tasks” panel, below the image, shows long-running jobs that StereoSat performs
while you continue using the program:

- converting JPEG 2000 images and DIMAP products (a satellite image delivery format) to COG
  (Cloud Optimized GeoTIFF);
- downloading the EGM2008 geoid grid (the difference between ellipsoidal heights and heights above the
  geoid);
- extension computations: DSM (digital surface model), point cloud, and orthophoto.

![“Background tasks” panel with a completed task, a failed task, and a running task](../images/stereosat-tareas.png)

When there are no tasks, the panel shows “No background tasks”. The panel draws your attention when a
task starts.

## Elements in a row

Each task has a name, a status, a progress bar, and a button.

| Status | Meaning |
|---|---|
| Text describing the current phase, such as “Writing the COG” | The task is still running |
| “Cancelling…” | You clicked the cancel button |
| “Task finished” | The task completed successfully |
| “Cancelled” | The task was canceled |
| “Error: …” | The task failed; the text explains why |

## Cancel or remove a task

1. Click the “Cancel” button for a running task to stop it. StereoSat deletes the temporary
   files.
2. Click the “Remove” button for a finished task to remove its row.
3. Click “Remove finished tasks” to remove all rows for tasks that are no longer running.

StereoSat does not remove any rows automatically. A cancellation requested while the task is writing
the destination files may not stop the write operation; in that case, the task completes and writes the destination files.

## Close StereoSat with tasks running

StereoSat shows the “Close StereoSat?” dialog with the number of running tasks.

1. Click “Keep StereoSat open” to continue working. This is the default option.
2. Click “Cancel tasks and close” to stop them. StereoSat waits up to 30 seconds for them to finish
   and shows “Cancelling the background tasks before closing StereoSat…”.
