# Virtuelle Realität
<!-- id: stereosat.config.realidad-virtual -->
<!-- origen: 60665b3851d25e215210bf7b1a94d76c97ac4ae3 -->

Im Abschnitt „Virtuelle Realität“ stellen Sie das Fenster ein, das der Befehl [„VR-Fenster“](../pestana-inicio/vision-estereoscopica.md)
(VR, virtuelle Realität) in der VR-Brille anzeigt. Das Fenster ist flach und bleibt an einer festen Position
im Raum.

| Option | Bereich | Standard | Wirkung |
|---|---|---|---|
| „Fensterbreite (m)“ | Von 0,3 bis einschließlich 3 Meter | 1 | Die Breite des Fensters; die Höhe beträgt 9/16 der Breite |
| „Abstand (m)“ | Von 0,5 bis einschließlich 5 Meter | 1,2 | Der Abstand zwischen Ihrem Kopf und der Fenstermitte beim Zentrieren |
| „Passthrough“ | Ein oder aus | Ein | Zeigt den Raum um das Fenster herum |

„Passthrough“ (die Sicht durch die Brille auf die reale Umgebung) funktioniert, wenn die Brille und ihre
OpenXR-Laufzeitumgebung (OpenXR ist der Khronos-Standard für virtuelle Realität) diese Funktion unterstützen.
Falls die zuletzt verwendete Brille sie nicht unterstützt, weist die Beschreibung der Option darauf hin. Eine
über Link verbundene Meta Quest-Brille bietet StereoSat kein Passthrough.

Änderungen werden auch während einer laufenden Sitzung übernommen. Um das Fenster wieder vor Ihrem Kopf
zu positionieren, verwenden Sie „VR-Fenster zentrieren“.
