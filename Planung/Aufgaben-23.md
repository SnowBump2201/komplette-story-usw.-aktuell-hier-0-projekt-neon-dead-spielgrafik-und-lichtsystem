# Vorarbeit zu den Aufgaben 23.1 bis 23.4 (Stadt)
Stand 28.12.2026, Commit `a7ff55a`. Nur gemessen und gerechnet, in Unity ist noch nichts geändert.

## 23.3 Autos: Schritt 1
60 Autos (26 Limousinen, 22 Vans, 12 Kleinwagen). Dreiecke je Auto: nah rund 1.290 (1.104 bis 1.442), ab 48 m rund 34, ab 105 m 22. Sie stecken in den 40-m-Zellen, die Stufe wechselt also für eine ganze Zelle.

| Fotopunkt | gemessen (Tsd.) | frei bis 350 | 3.500 / 600, Stufen wie heute | eigene Stufen je Auto * |
|---|---:|---:|---:|---:|
| eingang | 241 | 109 | +28,9 Tsd. | +1,4 Tsd. |
| ankunftsplatz | 269 | 81 | +30,7 Tsd. | +0,5 Tsd. |
| wasserbecken | 274 | 76 | +6,2 Tsd. | +0,0 Tsd. |
| boulevard_sued | 277 | 73 | +35,7 Tsd. | +8,3 Tsd. |
| boulevard_mitte | 254 | 96 | +29,5 Tsd. | −1,9 Tsd. |
| boulevard_nord | 289 | 61 | +31,8 Tsd. | +7,6 Tsd. |
| tuerme_von_unten | 219 | 131 | +16,8 Tsd. | +3,1 Tsd. |
| hochbahn | 362 | −12 | +23,9 Tsd. | −2,6 Tsd. |
| vorstadt_strasse | 271 | 79 | +15,1 Tsd. | +4,0 Tsd. |
| vorstadt_garten | 370 | −20 | +31,8 Tsd. | +0,5 Tsd. |
| lowgrid_gasse | 194 | 156 | +13,8 Tsd. | +1,3 Tsd. |
| lowgrid_nord | 357 | −7 | +31,1 Tsd. | +4,4 Tsd. |

\* 3.500 bis 30 m, 300 bis 105 m, danach wie heute. „gemessen“ ist der Median aus `Stadt-22-10c`; die Prüfung im Editor zählt höchstens 279 Tsd., weil sie Gegner, Waffe, Spuren und den Spiegel weglässt.
Atlas mit Farbe und Normal zu je 2048 × 1024 in BC7: 2 × 2,67 = 5,3 MB. Aus 111 MB werden rund 116 MB (Grenze 120).

## 23.4 Texturen: Schritt 1 und 2
Alle Texturen außer der Schattenkarte sind BC7 (1 Byte je Pixel, mit Mips × 4/3). Welche Textur an welchem Fotopunkt zu sehen ist, fehlt noch.

| Gruppe | Größe im Spiel | Speicher | Pixel je Meter |
|---|---|---:|---|
| Schattenkarte | 4096, 16 Bit | 32,0 MB | 10 |
| Laub (Efeu, Gras, Baum, Busch), Farbe | 4 × 2048 | 21,3 MB | Karten |
| Schilder, Farbe | 2048 | 5,3 MB | Atlas |
| Gehweg / Asphalt, Farbe | je 2048 | je 5,3 MB | 853 / 410 |
| Holz, Innenboden, Fliesen, Wellblech, Metall, Rost, Lack, Trümmer | je 1024 | je 1,3 MB | 512 bis 640 |
| Erde, Ziegel, Beton alt, Innenwand | je 1024 | je 1,3 MB | 341 bis 410 |
| Wiese, Putz, Beton, Dachziegel | je 1024 | je 1,3 MB | **256** |
| Wasser | 1024 | 1,3 MB | 205 |
| Turmfassaden a, b, c | je 1024 | je 1,3 MB | 43 × 37 |
| Normalkarten | 512, vier davon 1024 | je 0,3 / 1,3 MB | 102 bis 427 |

- **Verschwendung, Kandidaten:** Gehweg (853 Pixel je Meter, doppelt so fein wie der Asphalt daneben), Baum- und Buschkarten in 2048. Eine Halbierung spart je 4 MB.
- **Zu wenig Pixel, Kandidaten:** Putz, Wiese, Beton (256 Pixel je Meter, Normalkarte 128). Für Putz, Wiese und Ziegel liegen 2048er Quellen schon im Projekt, sie werden beim Import nur halbiert. Ein Download ist dafür nicht nötig.
- Die drei schwächsten Flächen aus 2 m stehen erst nach 23.1 fest, weil das neue Licht den Eindruck ändert.

## 23.2 Klang: Schritt 1
| Klang | Länge | Spitze | Lautheit |
|---|---|---:|---:|
| Gewehr, MP, Pistole, Flinte, DMR, Plasma (10 Dateien) | 0,6 bis 2,0 s | −1,9 bis −0,7 dBFS | −20,9 bis −19,3 LUFS |
| Fleisch (4) | 0,36 s | −1,4 | −18,5 bis −17,5 |
| Kopfplatzer / Kopfmarke / Tötungsmarke | 0,50 / 0,13 / 0,22 s | −0,9 / −1,4 / −1,4 | −17,8 / −24,4 / −22,6 |
| Einschlag Beton / Metall, Platscher | 0,38 / 0,55 / 0,88 s | −2,5 / −2,5 / −1,1 | −22,4 / −22,1 / −21,9 |
| Waffenmechanik (4) | 0,12 bis 0,32 s | −3,1 bis −2,5 | −28,9 bis −22,7 |
| Musik Fläche / Klavier (stereo, gestreamt) | 96 / 131 s | −3,1 | −15,6 / −18,8 |
| Funkaufnahme Linie 7 | 16,7 s | −2,9 | −22,3 |

Alles Eigenbau (`klaenge.py`, `musik.py`, Synthese in `Sfx.cs`), keine fremden Quellen. Klänge unter 0,4 s sind auf 0,4 s bezogen. Gut 50 weitere Klänge erzeugt `Sfx.cs` erst im Spiel, sie sind hier nicht gemessen.

- **Audio Mixer:** gibt es nicht. Schüsse, Gegner, Stimme, Kulisse und Musik sind nicht getrennt regelbar.
- **Hall:** nur im Wartungstunnel von Sektor 7. **Dämpfung hinter Wänden:** vorhanden, Tiefpass und leiser, geprüft einmal beim Start des Klangs. Beides gilt auch in der Stadt, dort fehlt aber jeder Hall.
- **Stadt heute:** ein einziger Windton (stereolos, ohne Richtung) und die leise Musik. Kein Bezirk klingt anders. `AmbientEvents` schickt zusätzlich ferne Schreie und Stöhnen, auch wenn dort niemand ist. Das widerspricht der Regel „nur wenn wirklich etwas kommt“.
- **Schritte:** vier Untergründe (Beton, Metall, nass, Glas/Fliese) mit je vier Varianten, synthetisch. Gras und Laub fehlen.
- **Stimmen:** 32 echte in den Projekteinstellungen, der eigene Vorrat fasst 48. Die Grenze 24 lässt sich im Vorrat setzen, ohne die Projekteinstellung anzufassen.
- **Kopfschuss übersteuert, rechnerisch:** Schuss, Fleischtreffer, Kopfplatzer und Tötungsmarke starten im selben Bild und ergeben zusammen +3,4 dBFS, 2,5 ms lang über der Grenze. Einzeln ist jede Datei sauber. Mit dem Raumklang-Abzug bleiben grob +1,6 dB. Ein Kopftreffer ohne Tod kommt auf 0 bis +1,5 dB.

## 23.2 Klang: Schritt 2, höchstens 25 Dateien
Suchergebnisse auf Freesound vom 28.12.2026 mit eingeschaltetem Filter „Creative Commons 0“, **nicht angehört und nicht geladen**. Vor dem Laden die Lizenz auf der Klangseite noch einmal ansehen.

| Nr. | Klang | Dateien | Suchbegriff | Kandidat |
|---|---|---:|---|---|
| 1 | Wind zwischen Hochhäusern (stereo, Schleife) | 1 | wind city ambience | noch keiner passt, Platzhalter |
| 2 | Blätterrauschen (stereo, Schleife) | 1 | wind leaves trees | [breeze, 65 s](https://freesound.org/people/keweldog/sounds/181801/) · [wind in the trees, 121 s](https://freesound.org/people/deleted_user_229898/sounds/150174/) |
| 3 | Sehr ferner Metallton | 1 | distant metal groan | [Baltic Shipyard1, 12 s](https://freesound.org/people/FullMetalJedi/sounds/396531/) |
| 4 | Ankunftsplatz: Seil am Mast | 1 | rope flagpole clanking | [Flagpole Wind Birds, 377 s](https://freesound.org/people/conleec/sounds/176784/) (Vögel herausschneiden) |
| 5 | Boulevard: knarrende Hochbahn | 1 | rusty metal creak | [Rusty Metal Creaking, 56 s](https://freesound.org/people/unfa/sounds/207993/) |
| 6 | Vorstadt: Insekten (Schleife) | 1 | crickets day field | [LoneCricket, 71 s](https://freesound.org/people/kvgarlic/sounds/198545/) · [cicadas, 40 s](https://freesound.org/people/harryScary/sounds/268964/) |
| 7 | Vorstadt: Gartentor | 1 | rusty gate creak | [Old rusty gate squeaking, 10 s](https://freesound.org/people/ihitokage/sounds/394673/) |
| 8 | Low Grid: klapperndes Blech | 1 | corrugated metal rattle | [Rattling Sign, 29 s](https://freesound.org/people/FlippantMoniker/sounds/61313/) |
| 9 | Low Grid: Tropfen | 0 | – | eigene Synthese genügt |
| 10 | Seltene ferne Einzelklänge | 5 | distant crow / dog bark / construction | [crow-calls, 33 s](https://freesound.org/people/a1234/sounds/26959/) · [dog barking far, 20 s](https://freesound.org/people/v23/sounds/440865/) · [Hammern, 101 s](https://freesound.org/people/khenshom/sounds/650696/), zwei Platzhalter |
| 11 | Schritte Gras | 4 | footstep grass | [footsteps grass, 35 s](https://freesound.org/people/Yuval/sounds/206030/) (vier Schritte schneiden) |
| 12 | Schritte Laub | 4 | footstep dry leaves | [Forest dry leaves walk, 34 s](https://freesound.org/people/rempen/sounds/274833/) (vier Schritte schneiden) |
| | **Summe** | **21** | | |

Schritte auf Asphalt und Blech gibt es schon als Beton und Metall. Das Sonniss-Paket ist als Quelle vorgemerkt, einzelne Dateien daraus sind noch nicht ausgesucht.

## 23.1 Licht: Teil A
Probebilder aus `stadt.py` (Blender, kein Spielbild): `Stadtbilder/licht-23-1`. Anteil der Straße im Bild, der direkt in der Sonne liegt, aus einer Maske gemessen. Die Sonne in Variante 1 und 2 ist im Probebild wärmer gefärbt als heute. Vertexfarben (Moosseite) und Kulisse stammen noch vom heutigen Sonnenstand.

| Ansicht | heute 39° | V1 25° | V2 25° | V1 20° | V2 20° |
|---|---:|---:|---:|---:|---:|
| eingang | 96 % | 13 % | 0 % | – | – |
| boulevard | 85 % | 32 % | 11 % | 12 % | 11 % |
| vorstadt | 70 % | 13 % | 0 % | – | – |
| lowgrid (Erdboden) | 20 % | 11 % | 9 % | – | – |
| Boulevardmitte (Gegnertest) | 89 % | 63 % | 19 % | – | – |

Drei Figuren in 25 m, Helligkeitsunterschied zur direkten Umgebung: heute 29 bis 42 %, V1 18 bis 62 %, V2 19 bis 46 %. In V2 sind sie dunkel vor dunkel (0,17 bis 0,18). Gemessen an einfarbig grauen Figuren, ohne Bewegung und ohne den Stadt-Shader.
