# Tastenkombinationen
<!-- id: stereosat.config.atajos -->
<!-- origen: 8a6b63d0aeb45b503410dc0ae3f048ebb8b1d45a -->

Im Abschnitt „Tastenkombinationen“ weisen Sie Befehlen Tasten zu. Eine Tastenkombination kann aus einer
Kombination wie Ctrl+K oder aus zwei aufeinanderfolgenden Kombinationen wie Ctrl+K und danach Ctrl+L bestehen.
Die Standardkombinationen finden Sie in der Tabelle des [Befehlsfelds](../cuadro-de-comandos.md).

![Abschnitt „Tastenkombinationen“ mit den Feldern zum Zuweisen einer Tastenkombination und der Befehlstabelle](../../images/stereosat-atajos.png)

Die Tabelle zeigt „Befehl“, „Befehlsname“, „Tastenkombination“, „Standard“ und „Hinweis“. Der Hinweis gibt an,
ob die Standardkombination wegen eines Konflikts mit einer anderen Tastenkombination nicht verwendet wird.
„Nach Befehl, Befehlsname oder Tasten suchen“ filtert die Tabelle.

## Eine Tastenkombination zuweisen

1. Klicken Sie in das Feld „Kombination“ und drücken Sie die Tasten. Für eine Tastenkombination mit zwei
   Schritten drücken Sie anschließend die zweite Kombination.
2. Wählen Sie unter „Befehl“ den Befehl aus.
3. Klicken Sie auf „Zuweisen“.
4. Sind die Tasten bereits einem anderen Befehl zugewiesen, bestätigen Sie „Tastenkombination ersetzen?“
   mit „Ersetzen“.

Die Schaltfläche „Kombination löschen“ leert das Feld.

## Schaltflächen in jeder Zeile

| Schaltfläche | Aktion |
|---|---|
| „Diesen Befehl zum Erfassen einer Tastenkombination auswählen“ | Übernimmt den Befehl in das Feld „Befehl“ |
| „Diese Tastenkombination entfernen“ | Entfernt diese Tastenkombination vom Befehl |
| „Die Tastenkombinationen dieses Befehls auf die Standardkombination zurücksetzen“ | Stellt die Standardkombination wieder her |

Die Änderungen werden ohne Neustart von StereoSat übernommen.

## Besondere Tasten

- F1 ist die Standardkombination für den Befehl `help`, der die Hilfe öffnet. Sie können dem Befehl `help`
  eine andere Tastenkombination zuweisen oder seine Tastenkombination entfernen.
- Esc ohne Ctrl oder Alt kann nicht der zweite Schritt einer Tastenkombination sein, da die Taste das
  Warten auf den zweiten Schritt abbricht.
- Der erste Schritt einer Tastenkombination mit zwei Schritten kann nicht gleichzeitig eine eigenständige
  Tastenkombination mit einem Schritt sein.
- Einige Tasten ohne Ctrl oder Alt dienen zur Navigation im Menüband mit der Tastatur. Wenn Sie diese
  zuweisen, erhält das Menüband sie nicht mehr.

Tastenkombinationen wirken nicht, während Sie in ein Textfeld schreiben oder ein Dialogfeld oder Menü
geöffnet ist. Die Tastenkombination für `help` wirkt auch in diesen Fällen, sofern sie eine Funktionstaste
(F1 bis F24) oder eine Kombination mit Ctrl oder Alt ist, die nicht zur Textbearbeitung verwendet wird.
Kombinationen zur Textbearbeitung wie Ctrl+C sind ausgeschlossen.
