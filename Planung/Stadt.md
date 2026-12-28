# Stadt · Oberfläche von Sektor 7
Stand 27. Dezember 2026 · Unity 6000.7.0f1 · Branch `codex/stadt-unity`

Die Karte wird über eine Schleuse aus dem laufenden Spiel geladen. Sie hat keinen eigenen Menüpunkt. Zum Testen immer mit `Assets/NeonDead/Scenes/Sektor7.unity` starten. `Stadt.unity` wird als zweite Szene additiv geladen. Der Spieler, das HUD und der Spielfortschritt bleiben in Sektor 7. Die Stadtmitte liegt bei x = 1024.

## Wege in die Stadt

- **Wellen** · Am Aufzug beim Schild BAR die Schleuse zur Oberfläche mit F öffnen. Der erste Durchgang kostet 1.500 Punkte aus `Resources/CombatTuning.asset`. Eine aktive Runde läuft weiter. Beim zweiten Eintritt innerhalb derselben Partie fällt der Preis weg.
- **Story** · Strom am Kasten neben der Schleuse herstellen. F setzt einen Akku ein, langes Drücken eine Sicherung. Auf dem Dach des Ausgucks neben der Warnlampe liegt das Dienstbuch S01. Der Code gilt nach dem Lesen automatisch. Am Terminal an der Rückschleuse speichern, laden und zurückgehen.
- **Linie 7** · Die Schleuse bleibt gesperrt.

## Stadtplan und Ausstattung

Die Spielfläche misst 280 × 280 Meter. Ankunftsplatz, Boulevard mit Hochbahn und Türmen, Vorstadt und Low Grid bieten unterschiedliche Sichtweiten und Wege. Am Kontrollposten erzählen die schiefe Plane, Gepäck, verstreute Papiere, Fußspuren und eine Blutspur von der abgebrochenen Evakuierung. Verlassene Autos haben teils offen stehende Türen. Fassadenmodule, Kabel, Rohre, Dachbegrünung, Ranken und Bewuchs in beschädigten Hallen stammen aus dem wiederholbaren Blender-Aufbau.

| Spielobjekt | Zahl |
|---|---:|
| Gegnerpunkte am Boden | 44 |
| Drohnenpunkte | 14 |
| Mögliche Fundorte | 290 |
| Behälter | 106 |
| Werkbänke | 2 |

Die Anzahl der möglichen Fundorte gibt keine Garantie für die Zahl tatsächlich ausgewürfelter Gegenstände. Die beiden Aufzugtürme sind Anschlüsse für die späteren Sky-Villen. Diese Erweiterung ist noch nicht begehbar.

## Technische Umsetzung

- `BlenderQuellen/stadt.py` und `stadt_bau.py` erzeugen die Modelle und die Spielpunkte. Die Endposition jedes Behälters wird nach dem Versatz zur Wand nochmals geprüft. Die Dekoration hat einen eigenen Zufallszustand.
- `stadt_dekor.py` setzt nach dem Aufbau Kleinteile in Dichtezonen, drei stumme Szenen (Boulevard-Stau, gedeckter Tisch, Krankenstation) und das Fassaden-Kit bis 12 m. Jeder Teil hat eine eigene Zufallsfolge, vor Türen und auf Laufwegen kommt nichts hin.
- `stadt_gruen.py` verteilt den Bewuchs. `stadt_texturen.py` nutzt die mitgelieferten Poly-Haven-Aufnahmen für Efeu, Gras, Baumkronen und Büsche. Quellen stehen in `Assets/NeonDead/CREDITS.md`.
- Die Vertexfarben steuern Schmutz, Moos und Feuchte. Zwei weitere Texturen mischen Erdreich und Bewuchs in den Untergrund. Die Stadt greift für Spuren auf die vorhandenen Decals zurück. Der Builder setzt Bodenmotive per Raycast.
- Sonnenstand und vorberechnete 4096²-Schattenkarte stimmen zwischen Modell und Stadtshader überein. Das indirekte Licht kommt aus einem vorberechneten 64 × 64-Raster auf Straßenhöhe. Bewegliche Gegner nutzen daraus berechnete Lichtproben. Zwei lokale Reflection Probes verwenden vorab berechnete Cubemaps. Das Raster ist eine Näherung mit einem diffusen Lichtweg. Die Stadt hat ein eigenes Farbprofil, sieben schmale Lichtbahnen (drei in den Hallen, vier an Hochbahn und Passage), warmen Dunst zur Sonne hin, Pollen und vier transparente Nebelflächen.
- Die Geometrie ist in 40-Meter-Zellen mit Detailstufen aufgeteilt. Die lokale Sichtprüfung blendet vollständig verdeckte Gruppen hinter massiven Bauteilen aus. Wiederkehrende Spuren werden je Motiv instanziert. Die gebackene Verdeckung der Startkarte gilt weiterhin für Sektor 7.

## Elf Bildeffekte

Alle Rechnungen stehen in `StadtKern.hlsl`, `StadtGlas.shader`, `NeonDead_StadtNebel.shader` und `NeonDead_StadtFigur.shader`. `StadtEffekte.cs` steuert Spiegelkamera und Nebel. F8 wechselt die Stufe.

| Effekt | Umsetzung | Niedrig | Mittel | Hoch |
|---|---|---|---|---|
| Prozedurales Rauschen | `StadtRauschen`, Wert und Steigung aus einer Abtastung | ja | ja | ja |
| Normalmaps, Feinrelief | Normalmap je Material, Relief aus dem Rauschen | nur Normalmap | ja | ja |
| Rauheit | Glätte im Alphakanal, dazu Schmutz, Nässe; rauer Boden höchstens 0,45 | ja | ja | ja |
| Umgebungsverdeckung | Vertexfarbe, Fugen; auf Hoch zusätzlich im Bild | ja | ja | ja, mit SSAO |
| Weiche Sonnenschatten | Schattenkarte, Rand wächst mit dem Abstand | hart | bis 35 m | bis 60 m |
| Durchscheinen | Haut der Gegner, Laub im Gegenlicht | ja | ja | ja |
| Ebene Spiegelung | Spiegelkamera am Wasserbecken | Würfelkarte | bis 35 m, 512 px, jedes zweite Bild | bis 60 m, 960 px |
| Kaustik | Beckengrund und Widerschein am Rand | nur Grund | ja | ja |
| Randlicht | Laub und Gegner im Gegenlicht | ja | ja | ja |
| Volumetrischer Nebel | Strahlgang durch die Schattenkarte | Nebelkarten | 10 Schritte, 1/3 Auflösung | 16 Schritte, 1/2 Auflösung |
| Leuchten mit Bloom | drei Ladenschilder, einzelne Fenster | ja | ja | ja |

Bilder dazu: derselbe Aufruf wie unten, aber ohne `-nographics` und mit `-ndstadtfotos -stadt`. Sie landen in `Logs/stadtfotos` als `<Punkt>_<Stufe>.png`. Die Zeiten im Log stammen aus dem Editor und taugen nicht als Spielwerte.

## Wiederholen und prüfen

Für eine Prüfung der gespeicherten Szenen den Unity-Editor geschlossen halten und genau eine Instanz mit folgenden Argumenten starten. Das Prüfskript beendet den Editor selbst.

```text
-batchmode -nographics -job-worker-count 1 -projectPath "<Projekt>" -executeMethod NeonDead.EditorTools.StadtPrueflauf.Batch -wellen -ohneaufzug -logFile "<Log>"
```

Der Zusatz `-ndstadtbauen` erzeugt die Stadt samt Schleuse neu und speichert beide Szenen. `SceneBuilder.Build()` würde dagegen die komplette Startkarte ersetzen. Für Änderungen an den Stadtmodellen zuerst aus `BlenderQuellen` die passenden Schritte einzeln mit Blender 5.3.1 ausführen.

```text
blender -b --factory-startup --python-use-system-env -t 3 --python-exit-code 3 -P stadt_texturen.py -- laubpaket
blender -b --factory-startup --python-use-system-env -t 3 --python-exit-code 3 -P stadt.py -- bauen schatten bilder eingang boulevard vorstadt lowgrid
```

`punkte` darf `bauen` nur bei unveränderter Geometrie und unveränderter Kollision ersetzen. Der Vollprojekt-Export enthält die benötigten Scans. In Unity sind die fertigen Assets bereits enthalten.

## Grenzen und weitere Arbeiten

Siehe [Prüfbericht](Pruefbericht-Stadt.md) und [Übergabe](START-HIER-CLAUDE.md). Die vier Bilder in `Stadtbilder` für Eingang, Boulevard, Vorstadt und Low Grid sind Vorschauen aus Blender. Laufzeit-Decals, Spielobjekte, das Unity-Farbprofil und die endgültige Beleuchtung können abweichen. Die älteren Übersichtsbilder `oben.jpg` und `totale.jpg` dokumentieren den frühen Grundriss.

Handlampe und Mündungsfeuer beleuchten die Stadtflächen über einen einzigen berechneten Kegel ohne Schatten (`StadtLampe` in `StadtKern.hlsl`); ist die Lampe an, bleibt das Mündungsfeuer dort unsichtbar. `StadtTuerBewuchs.cs` baut den Bewuchs um die Schleuse in Sektor 7 bei jedem Schleusenbau neu. Die direkte Sonne für bewegliche Objekte richtet sich nach dem Spieler. Die indirekte Beleuchtung reagiert auf die Position der Figur, höhere Stockwerke teilen sich die Probe auf Straßenhöhe. Die zwei Aufzüge führen künftig zu den Sky-Villen.
