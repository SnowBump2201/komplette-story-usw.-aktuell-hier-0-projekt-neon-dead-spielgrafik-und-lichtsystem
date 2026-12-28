# Linie 7 · Erster spielbarer Abschnitt

[Entwicklungsplan](Plan.html) · [Story-Entwurf](../Assets/NeonDead/Docs/Story.md) · [Zonen](../Assets/NeonDead/Docs/Zonen.md)

## Start

Das normale Spiel startet mit [NeonDead.exe](../Builds/HorrorTest/NeonDead.exe) im Wellenmodus. Esc öffnet die Pause, H startet einen neuen Durchlauf im jeweils anderen Modus. Dabei endet die aktuelle Runde. Der Startparameter `-linie7` wählt den Test direkt. Die beiden älteren Windows-Ordner gehören zum bisherigen Stand.

| Taste | Funktion |
|---|---|
| WASD, Maus, Umschalt, Leertaste | Bewegen, umsehen, sprinten, springen |
| Linke und rechte Maustaste, R | Schießen, zielen, nachladen |
| T oder linke Schultertaste | Taschenlampe umschalten |
| F | Terminal lesen, Funkgerät aufnehmen oder Akku einsetzen |
| Tab | Ziel im Horror-Test wieder anzeigen |
| F3 | Phase und Intensität im Horror-Test |
| Esc, dann J oder L | Gelesene Terminaltexte durchblättern oder das gefundene Funkgerät erneut hören |
| Esc, dann K | Kamerawackeln auf 0, 50 oder 100 Prozent stellen |
| F8 | Grafikstufe im Windows-Spiel wechseln |
| Esc, dann Q | Spiel beenden |

## Erster Durchlauf

Wer den Weg selbst finden möchte, spielt zuerst ohne die folgende Auflösung. Der Testmodus startet hinter dem Gittertor. Die Türen öffnen für diesen Durchlauf kostenlos. Beim Lesen bleibt die Spielwelt aktiv.

1. An der rechten Wand Relais 01 lesen. Das Funkgerät hängt links vor dem Schacht.
2. Am Gitter vorbeigehen, die Lichtfolge beobachten und den Notstrom an der rechten Wand prüfen.
3. Am Ende des Gangs den Trenner bedienen. Unter dem Schild LINIE 7 rechts in die Halle gehen.
4. Die Abschlussmeldung beendet den Versuch. Über Esc und H lässt sich der Wellenmodus neu starten. Für den Elite-Test den Gang mindestens fünf Minuten lang vor dem Abschluss erkunden. Ein Gegner braucht einen geeigneten Spawnpunkt außerhalb des Kamerabilds.

## Prüfung und Grenzen

- Der Sicherungsstand liegt im lokalen Commit `d477b1f` und in einem separaten ZIP mit 2.312 geprüften Dateien. Keine Übertragung an GitHub.
- Unity bestätigte 35 bestehende und 12 zusätzliche Decals. Die Bestandsszene wurde gezielt ergänzt. Der Generator ruft denselben Tunnelbau beim Neubau auf.
- Der automatische Test überprüfte die Trennung von normalem Strom und Blackout, Lichtkegel, Staub, Lampenmaske, Entladung, Akkuaufnahme, die drei Terminaltexte, das Funkgerät und die Zielerkennung in der Halle. Das Testskript versetzt den Spieler und ruft die Interaktionen direkt auf. Das prüft keine manuelle Bedienung, Wegfindung, Tonqualität oder Gruselwirkung.
- Das Vergleichsbild wurde mit Unity im Batchbetrieb bei 1280 × 720 aufgenommen. Die mediane Zeit pro Editorframe über 110 Messwerte lag vor dem Umbau bei 90,05 ms, im ersten Versuch bei 153,34 ms und nach dem Zusammenfassen der Leitungen und der Fehlerkorrektur bei 105,03 ms. Die Messung enthält zusätzliche Kamera-Renderings und Editorlast. Der GPU-Zähler lieferte keine gültigen Werte. Das Ziel von maximal 1,5 ms zusätzlicher GPU-Zeit ist offen.
- Das PC-Profil lässt Zusatzschatten aus. Die Lampe arbeitet mit einer selbst erzeugten Maske. Die Funkstimme ist ein lokaler Testplatzhalter. Figuren und Geschichte sind vorläufig.
- Für den nächsten Durchgang sind Spieldauer, Richtungswirkung der Geräusche, Sichtbarkeit der Gegner, Lesbarkeit und Helligkeit zu bewerten. Erweiterungen für weitere Sektoren oder den Boss stehen zurück, bis der Abschnitt im Spiel überzeugt.

## Technische Änderungen

| Baustein | Zuständigkeit |
|---|---|
| [TunnelBuilder](../Assets/NeonDead/Editor/TunnelBuilder.cs) | Leitungen, Atmosphäre, Decals und wiederholbarer Szenenaufbau |
| [TunnelStationBuilder](../Assets/NeonDead/Editor/TunnelStationBuilder.cs) | Geräte, Fundstücke und Bildschirmpositionen |
| [TunnelCheck](../Assets/NeonDead/Editor/TunnelCheck.cs) | Automatischer Szenen- und Ablaufvergleich |
| [TunnelAir](../Assets/NeonDead/Scripts/World/TunnelAir.cs) | Zonennebel, Raumhall, Metallgeräusche |
| [HandLamp](../Assets/NeonDead/Scripts/Player/HandLamp.cs) und [BatteryCell](../Assets/NeonDead/Scripts/Game/BatteryCell.cs) | Licht, Stromverbrauch und Akkus |
| [TunnelRun](../Assets/NeonDead/Scripts/Game/TunnelRun.cs) | Alternativer Spielablauf, Gegnerphasen, Lichtausfall und Ziel |
| [TunnelStation](../Assets/NeonDead/Scripts/Game/TunnelStation.cs) und [TunnelRecord](../Assets/NeonDead/Scripts/Game/TunnelRecord.cs) | Interaktion und Inhalte |
| [FieldRecorder](../Assets/NeonDead/Scripts/Game/FieldRecorder.cs) | Wiedergabe, Untertitel und Archiv |

## Windows-Build am 21.12.2026

Der 64-Bit-Build aus dem Stand `d623fbc` wurde mit 0 Buildfehlern erzeugt. [Direkt in den Tunnel](<../Builds/HorrorTest/Linie 7 - Horror-Test.lnk>) · [Normal starten](../Builds/HorrorTest/NeonDead.exe) · [ZIP mit 195 geprüften Dateien](<../Builds/NEON DEAD - Linie 7 - Windows x64.zip>).

Beide automatischen Windows-Läufe endeten mit Exitcode 0. Der Wellenlauf blieb ohne Fehlereintrag. Bei der Kombination `-linie7 -benchmark` meldete Unity zu Beginn des künstlichen Gegneraufkommens zwei ungültige Navigationspositionen und einen Fehler beim Anhalten eines Agenten. PerfProbe verteilt die Testgegner auf einem Bogen vor dem Spieler. Der enge Tunnel eignet sich dafür nur eingeschränkt. Der reguläre Director prüft seine Positionen separat mit NavMesh.SamplePosition. Die Gegnerplatzierung im normalen Spielbetrieb muss noch manuell beobachtet werden.

Der unsichtbare Windows-Test meldete null Draw Calls. Seine Bildraten sind für sichtbares Spielen nicht aussagekräftig. Der nächste Benchmark sollte eigene begehbare Positionen im Tunnel wählen und die Grafik mit echter Bildausgabe messen.

## Vergleich

![Vor dem Umbau](Tunnel-vorher.png)

![Aktueller Tunnel im Unity-Test](Tunnel-aktuell.png)
