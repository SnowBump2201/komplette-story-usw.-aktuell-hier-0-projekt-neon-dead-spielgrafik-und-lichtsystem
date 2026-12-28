# NEON DEAD · Entwicklungsstand
Stand 27. Dezember 2026. Der Stand je Bereich ist aussagekräftiger als eine Prozentzahl.

| Bereich | Stand |
|---|---|
| Grundspiel (Bewegung, Waffen, Wellen, Loot, Behälter, Werkbank, Speichern, Minimap) | Läuft in allen drei Modi |
| Tempo auf dem Laptop vor der Stadterweiterung | 50 FPS im früheren Test (Akku, 1080p, Grafikstufe 1, Render Scale 0,50–0,55). Ohne Bildratengrenze 59 FPS im Kampf. Für die Stadt fehlen GPU-Messwerte. |
| Waffen | Sechs neue Modelle, neue Hände, Rückstoß repariert. Im Spiel fotografiert |
| Zombies | Fünf Outfits in je zwei Farben plus vier Sondertypen. Im Spiel fotografiert |
| Blut, Treffer, Klang, Musik | Eingebaut. Bild geprüft, **Klang und Musik hat noch niemand angehört** |
| Helligkeit und Liminal-Stimmung der alten Map | Eingebaut, Spielbilder geprüft |
| Stadt | Stadt und Schleuse als zweite Szene und Zugang in Sektor 7. [Stadtplan](Stadt.md) und [Prüfbericht](Pruefbericht-Stadt.md). Sky-Villen bleiben eine spätere Erweiterung. |
| Story | Seit 28.12.2026 von Akt 1 bis zu allen drei Enden verbunden. Automatisch durchlaufen (siehe unten), noch nicht von Hand gespielt. Stimmen fehlen, es laufen Rauschen und Untertitel. S5 gebaut, Klang und Gruselwirkung nicht angehört |
| Entwicklungsplan | 14.1 gilt als abgenommen (Nutzer: „fühlt sich flüssig an, mach weiter mit dem plan“). 14.2–14.5, D6, C, R offen |

## Letzter getesteter Build
Ordner `Spielbarer-Build`, gebaut am 27.12.2026 um 13:43 aus Commit `9a3bd84` (**ohne** Stadt). Waffen-, Level-, Fund- und Speicherprüfung ohne Problem.
Diese ältere Windows-Version gehört zur ursprünglichen Codex-Übergabe. Der neue Claude-Export enthält das Unity-Projekt ohne Player. Für die Stadterweiterung gilt der [Prüfbericht](Pruefbericht-Stadt.md).

## Messwerte (27.12.2026)
| Lauf | Ergebnis |
|---|---|
| Linie 7 wie gespielt, 12 Zombies und Soldat | 49,9 FPS, längstes Bild 50 ms |
| Linie 7 Dauerfeuer | 50 FPS, jedes Bild 20 ms |
| Story wie gespielt (vorheriger Build) | 50 FPS, jedes Bild 20 ms. Die Testgegner erscheinen dort nicht (Exitcode 2), also keine Aussage über Kämpfe |
| Ohne Bildratengrenze (vorheriger Build), Kampf | 59 FPS, GPU 14,6 ms, Render Scale 0,75 |

## Story Akt 2 und 3 (28.12.2026)
- **Ablauf:** Relais → Funk am Eingang → Klopfen → Notstrom (F09) → zwei Hebel in beliebiger Reihenfolge → Stille, „Danke. Jetzt bringen Sie mich nach oben.“ → Halle → Rack 07 (F11, F12) → Leitpult (F13, F14) → Rolltor offen, Aufzug (Ende 1 und 2) oder Kapsel 14 (F15) und Stuhl (Ende 3).
- **Bauen:** `Act23Builder.Batch` ersetzt in Sektor 7 nur das Objekt „Akt 2 und 3 (Story)“. `SceneBuilder.Build()` ist dafür nicht nötig.
- **Prüfen:** `StadtPrueflauf.Batch -story -ndstoryprobe -ohneaufzug` läuft Marken, Laden zwischen den Hebeln, Stillstand der Gegner und die Freigabe der Enden ab. Mit `-ndstadtfotos` statt `-nographics` entstehen Bilder in `Logs/storyfotos`. Der Spieler wird dabei versetzt, Wege und Wirkung prüft das nicht.
- **Selbst entschieden:** Das Rolltor öffnet, sobald F13 gelesen ist. Rack und Leitpult bleiben bis zum Trennen dunkel, sonst wäre die Wendung zu früh lesbar. Stände mit altem Ziel „halle“ oder „ende“ führen zu den Hebeln. Die Stimme lobt einen sinkenden Eigentakt („Gut so.“) und lockt bei hohem ins Dunkle.

## Story-Feinschliff S5 (28.12.2026)
- **Zonenklang:** `Sektorklang` blendet je Zone einen leisen Grundton über. Das EKG der Klinik wird nach dem Trennen zum Dauerton, die Serverlüfter folgen 73/min.
- **Puls-Klopfen:** ab der Akt-1-Spitze, alle 80–150 s, nie im Kampf oder während jemand spricht. 66/min bei vollem Leben, bis 120/min bei wenig.
- **Falsche Durchsage:** einmal vor und einmal nach dem Trennen nennt sie die Zone des Spielers.
- **Schleichen:** Geduckt sehen ahnungslose Zombies nur nach vorn, 11 m im Licht, 5 m im Dunkeln (sonst 22 m rundum). Wer schon jagt, verliert den Spieler dadurch nicht. Rutschen ist so laut wie Rennen. Aufrecht gelten die alten Werte, Wellen sind unberührt. Lärm lockt Zombies jetzt zur Lärmquelle statt direkt zum Spieler.
- **Verstecken:** fünf Spinde (`Versteck`). Gegner hören den Atem auf 3 m, Shift hält ihn an und kostet Eigentakt. Wer beim Hineingehen gesehen wird, wird herausgeholt. Beide Kopflampen gehen drinnen aus.
- **Werte:** `CombatTuning` (Schleichen, Verstecken) und `WahrnehmungSettings` (Klänge).
- **Kanon:** Netz-Untertitel durchgehend cyan, Aufzugfunk ohne Abbruch, Grund für jeden freien Menschen in `Story.md`, dafür ein neuer Satz in F14.
- **Geprüft:** Storyprobe mit S5-Teil, Gesamtprüfung und Wellen/Stadt ohne Fehler, Bilder der Spinde angesehen. Nicht angehört, nicht von Hand gespielt, Bildrate nicht gemessen, kein neuer Build.
- **Weggelassen:** Taktschritte (im 73er-Takt unhörbar gehen).

## Bekannte Schwächen
- Zombies ab etwa 10 m kantig (LOD2). Brute nicht wuchtig genug, eine Schulterplatte schwebt. Sondertypen schwächer als die fünf Grundtypen.
- Blutstreifen flach, Lachen wirken wie Farbe, Flecken können über Kanten ragen.
- Hologramm der Wandkauf-Waffen blass. Bodenwaffen und Mündungsfeuer bei jeder Waffe im Kampf nicht einzeln geprüft.
- Kopfschussklang könnte kurz übersteuern (nur berechnet).
- Verlangsamung beim Abtrennen von Gliedmaßen durch mehr Dreiecke nicht gemessen.
- Bewohner (16.2), Ratten (Branch `tiere/15.1-ratten`) und Zielwahl (16.1) nur teilweise getestet.
- `Scripts/Core/LastProbe.cs` ist ein Messwerkzeug und kann nach der Optimierung weg.

## Einzelberichte
`Bericht-waffen.md`, `Bericht-zombies.md`, `Bericht-treffer.md`, `Bericht-stimmung.md` (Arbeitsberichte und Vorarbeiten, teils älter als der Code).
