# Keyboard shortcuts
<!-- id: stereosat.config.atajos -->
<!-- origen: 8a6b63d0aeb45b503410dc0ae3f048ebb8b1d45a -->

The "Keyboard shortcuts" section assigns keys to commands. A shortcut can be a key combination, such as
Ctrl+K, or two combinations in sequence, such as Ctrl+K followed by Ctrl+L. The default shortcuts are listed in the
[command box](../cuadro-de-comandos.md) table.

!["Keyboard shortcuts" section with the fields for assigning a key combination and the table of commands](../../images/stereosat-atajos.png)

The table shows "Command", "Command name", "Shortcut", "Default", and "Note". The note indicates whether the
default shortcut is not applied because it conflicts with another shortcut. "Search by command, command name or keys"
filters the table.

## Assign a shortcut

1. Click the "Combination" box and press the keys. For a two-step shortcut, then press
   the second combination.
2. Choose the command under "Command".
3. Click "Assign".
4. If the keys are already assigned to another command, confirm by clicking "Replace" in "Replace the shortcut?".

The "Clear the combination" button clears the box.

## Buttons in each row

| Button | Action |
|---|---|
| "Select this command to capture a shortcut" | Places the command in the "Command" field |
| "Remove this shortcut" | Removes that shortcut from the command |
| "Reset the shortcuts of this command to its default shortcut" | Restores the default shortcut |

Changes take effect without restarting StereoSat.

## Special keys

- F1 is the default shortcut for the `help` command, which opens the help. You can assign a different shortcut to the `help` command or remove the command's shortcut.
- Esc without Ctrl or Alt cannot be the second step of a shortcut because it cancels waiting for the second step.
- The first step of a two-step shortcut cannot also be a one-step shortcut.
- The ribbon uses some keys without Ctrl or Alt for keyboard navigation. If you assign them, the
  ribbon no longer receives them.

Shortcuts do not work while you are typing in a text box or while a dialog or menu is open. The
`help` shortcut does work in these cases if it is a function key (F1 to F24) or a combination with Ctrl or Alt that is not
used for text editing. Combinations used for text editing, such as Ctrl+C, are excluded.
