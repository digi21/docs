# Actions tab
<!-- id: lop.tab.actions -->
<!-- origen: 3cf3511caa99c2092749fc40e332d610d88dc8bd -->

The **Actions** tab applies an action to the selected points. The tab appears while there are selected points or a [selection tool](../seleccion/README.md) has the selection paused.

## Action group

| Control | What it does |
|---|---|
| **Delete** | Deletes the selected points. |
| **Classify** | Assigns to the selected points the class chosen in **Class**. |
| **Class** | Chooses the class assigned by **Classify** (2 by default). The list contains all the classes. |
| **Isolate** | Shows only the selection. Enabled if there are selected points or a paused selection. |
| **Restore** | Restores the deleted points inside the volume of the selection. Enabled if there is a paused selection with a volume. |

With a selection tool active, pause the selection before clicking **Delete**, **Classify**, **Isolate** or **Restore**: without a pause, the buttons do nothing. The **Polyline** tool does not allow isolating.
