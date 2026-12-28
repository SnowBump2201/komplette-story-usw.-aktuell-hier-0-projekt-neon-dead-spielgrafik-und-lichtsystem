# NEON DEAD · Ideen-Panel

Stand: 22.12.2026. Grundlage sind 25 Ideen von vier Ideengebern (Sektor, Gegner, Spielmodi, Mechanik). Geprüft habe ich sie gegen `Docs/Ausbauplan.md`, `Story.md`, `Story_Anfang.md`, `Story_Ausbau.md` und `Zonen.md`, die Code-Anker stichprobenartig gegen die Skripte.

## Wie bewertet wurde

Jede Idee bekam in fünf Kriterien je 1 bis 5 Punkte, zusammen also höchstens 25.

| Kürzel | Kriterium | Worauf geachtet wurde |
|---|---|---|
| G | Grusel/Spielspaß | Erzeugt die Idee Spannung oder eine echte Entscheidung, nicht nur mehr Kampf? |
| S | Story-Passung | Knüpft sie an F01–F15, die Schreibregel, 73 BPM und den Eigentakt an, ohne der Story zu widersprechen? |
| L | Laptop-Machbarkeit | Iris Xe mit GPU fest bei ~17 ms und 7,7 GB RAM: keine neuen schattenwerfenden Lichter, kein zusätzliches Rendering ohne Not |
| A | Aufwand-Nutzen | Wie viel Spiel bringt ein Arbeitsgang, und wie viel davon nutzt Vorhandenes? |
| O | Originalität | Eigene Idee statt Genre-Standard, kein Nachbau eines bestimmten Spiels |

Bei Gleichstand entscheidet A, dann S, dann die Zahl der Ideen, die darauf aufbauen.

Ergebnisse der Prüfung:
- **Ausbauplan:** Keine Idee steht dort schon in gleicher Form. Sechs Ideen entwickeln einen vorhandenen Punkt deutlich weiter und sind so markiert: Taktmaske (4.1), Stimmköder (4.3), Netzabdeckung (4.6), Satzträger (grenzt sich von 4.8 ab), Augen im Takt (2.6) und Belegungssoll (2.10 und Zählfehler-Schreck). Der Knoten füllt den Höhepunkt von Akt 3 (1.2) und macht den Boss aus 5.8 konkret.
- **Nachbauten:** Keine Idee übernimmt Namen, Figuren, Level oder Looks eines bestimmten Spiels. Am nächsten an einem fest etablierten Genre-Kern liegt der Taktlauf (Aktionen im Takt bringen einen Punktefaktor). Er ist verworfen, siehe unten.
- **Code-Anker:** Die genannten Schnittstellen gibt es, unter anderem `Noise.Emit/Heard`, `EigenTakt.StageChanged/Hit/Raise`, `PulseLineUI.netBpm`, `FlickerLight.SetPower/SetBlackout/seed`, `TunnelRecord.Quelle`, `TensionDirector.SpawnOutOfSight`, `WaveManager.SpawnScripted`, `StoryEndings.GoUp/StayDown/GoOffline` und `Sfx.Heartbeat(bpm)`. Wo der Code etwas nicht hergibt, steht es bei der jeweiligen Idee.

## Fünf Befunde vorab

1. **Erst Akt 2 und 3.** Laut Ausbauplan endet die Story heute nach Akt 1; 1.1 und 1.2 sind Pflicht. Die stärksten Ideen passen in Akt 2 und 3 (Kolonne, Satzträger, Zapfer, Knoten, Phonothek). Neue Sektoren für einen Akt 4 kommen erst danach.
2. **Vier gemeinsame Grundbausteine** braucht mehr als die Hälfte der Ideen. Jeder ist klein (S) und kostet keine GPU-Leistung:
   - **Eine Taktquelle (BeatClock):** Heute rechnet `UI/PulseLineUI.cs` die Netzphase nur intern in `phaseNet`.
   - **Netzabdeckung:** `NetzKnoten` plus `Netz.At(pos)`, zusammengeführt aus „Satzträger“ und „Funkschatten“.
   - **Wahrnehmung einstellbar machen:** Die Konstanten in `Enemies/Zombie.cs` Zeile 184 (`HearWalk`, `SightRange`, `AwareHold`) wandern in ein ScriptableObject „GegnerWerte“, mit den heutigen Werten als Standard.
   - **Hörweiten-Faktoren multiplizieren statt überschreiben:** `EigenTakt.cs` setzt heute `Noise.PlayerHearingScale` direkt (z. B. auf 1 nach dem Stabilisator). Kolonne, Netzmodule, P6-Ventil und Störungskarten wollen den Wert ebenfalls ändern.
3. **Neue Modi brauchen zuerst das Modus-Profil.** `PowerBox.Active`, `Interactable.NoPower`, der Eigentakt und die Zombie-Wahrnehmung hängen an `GameMode.Story` (die Wahrnehmung in `Zombie.cs` Zeile 234). Das Modus-Profil berührt funktionierende Dateien und wird erst nach Rückfrage umgesetzt.
4. **Widerspruch „die Elf“.** Kolonne (Tunnel, Akt 2), Knoten (Rack 07, Akt 3) und Kühlwerk (Becken, Akt 4b) beanspruchen alle die 11 Personen aus F05 und F11. Kolonne und Knoten passen zusammen: Wer in Akt 2 tötet, trifft in Akt 3 weniger Träger. Das Kühlwerk müsste andere Körper zeigen.
5. **Laufende Arbeiten abstimmen:** Wahrnehmungsstörungen (falsche Uhr im Schichtwechsel, Karte „Falsche Anzeige“), Ruheräume (Pulsschloss-Barrikade) und Speichern (Dienstakte, Echo-Dateien). Außerdem gibt es einen Namenskonflikt: „Doppelbelegung“ heißen ein Gegner und eine Störungskarte. Die Karte heißt besser „Nachbelegung“.

## Rangliste

| Rang | Titel | Kategorie | G | S | L | A | O | Gesamt | Aufwand |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Die Phonothek (Sprachlabor) | Sektor | 5 | 5 | 5 | 4 | 5 | **24** | M |
| 2 | Der Zähler | Gegner | 5 | 5 | 5 | 4 | 4 | **23** | M |
| 3 | Pulsschlösser (+ Pulskontrolle aus „Wohnblock“) | Mechanik | 4 | 5 | 5 | 4 | 5 | **23** | M |
| 4 | Netzabdeckung / Funkschatten (+ NetzKnoten aus „Satzträger“) | Mechanik | 4 | 5 | 5 | 4 | 4 | **22** | M (Kern) / L (voll) |
| 5 | Satzträger | Gegner | 4 | 5 | 5 | 4 | 4 | **22** | M |
| 6 | Die Kolonne | Gegner | 5 | 5 | 4 | 4 | 4 | **22** | M |
| 7 | Taktmaske (+ „Mitschwingen“ aus „Wohnblock“) | Mechanik | 5 | 5 | 5 | 4 | 3 | **22** | M |
| 8 | Stimmköder (Diktiergerät) | Mechanik | 4 | 5 | 5 | 4 | 4 | **22** | M |
| 9 | Der Zapfer | Gegner | 4 | 4 | 5 | 4 | 4 | **21** | M |
| 10 | Schichtwechsel 06:00 | Spielmodus | 4 | 4 | 5 | 4 | 4 | **21** | M |
| 11 | Boss: Der Knoten (Rack 07) | Gegner | 4 | 5 | 4 | 4 | 3 | **20** | L |
| 12 | Kernträger | Spielmodus | 4 | 4 | 5 | 4 | 3 | **20** | M |
| 13 | Belegungssoll | Horror | 4 | 5 | 4 | 3 | 4 | **20** | M |
| 14 | Doppelbelegung | Gegner | 4 | 5 | 4 | 3 | 4 | **20** | M |
| 15 | Gegenprobe | Spielmodus | 4 | 5 | 5 | 2 | 4 | **20** | L |
| 16 | Netzmodule | Mechanik | 3 | 5 | 5 | 3 | 3 | **19** | L |
| 17 | Augen im Takt (ohne Lügenbild) | Horror | 4 | 4 | 4 | 3 | 3 | **18** | M |
| 18 | Wohnblock Sektor 5 | Sektor | 4 | 5 | 3 | 2 | 4 | **18** | L |
| 19 | Parkhaus-Farm P6 | Sektor | 4 | 4 | 4 | 2 | 4 | **18** | L |
| 20 | Tagesschicht mit Echo | Spielmodus | 3 | 3 | 5 | 3 | 3 | **17** | M |
| 21 | Lastenschacht Ost | Sektor | 4 | 4 | 4 | 2 | 3 | **17** | L |
| 22 | Störungskarten | Mechanik | 3 | 3 | 5 | 3 | 2 | **16** | M |
| 23 | Kühlwerk „Becken der Elf“ (nur mit Änderung) | Sektor | 4 | 3 | 3 | 2 | 3 | **15** | L |
| – | Modus-Profil und Dienstakte | Grundlage | 1 | 3 | 5 | 4 | 2 | 15 | M, außer Konkurrenz |
| – | Taktlauf | Spielmodus | 2 | 3 | 5 | 3 | 2 | 15 | verworfen |

Zusammengeführt wurden:
- **Netzabdeckung:** Mechanik-Idee „Funkschatten“ und der NetzKnoten-Baustein aus der Gegner-Idee „Satzträger“.
- **Taktmaske:** Mechanik-Idee und „Mitschwingen“ aus der Sektor-Idee „Wohnblock“.
- **Pulsschlösser:** Mechanik-Idee und das Pulsgerät an der Barrikade aus „Wohnblock“.
- **BeatClock als Grundbaustein:** aus „Taktlauf“, „Taktmaske“ und „Augen im Takt“.

---

## Neuer Sektor

### Rang 1 · Die Phonothek, Sprachlabor (24 Punkte, M)

**Beschreibung.** Ein schallgedämmter Ringflur liegt um eine verglaste Regie. Außen liegen Aufnahmekabinen mit schweren Türen und roter AUFNAHME-Lampe, unter dem Boden ein Kabelkanal.

Leit-Mechanik „Mitschnitt“: Laute Aktionen des Spielers werden aufgenommen und 15–30 s später aus einem anderen Lautsprecher im Ring wiedergegeben. Die Wiedergabe ist echter Lärm, dem die Gegner folgen.
- Der Spieler kann das als zeitversetzte Ablenkung nutzen: In Kabine 3 schießen, eine halbe Minute später rennt die Meute dorthin.
- Das Netz nutzt es auch: Es spielt die eigenen Schritte hinterher und zum Schluss das eigene Nachladen direkt hinter dem Rücken.

Gegner und Licht:
- Schlurfer mit Kopfhörern sitzen in den Kabinen und stehen erst bei einem Mitschnitt auf. Läufer jagen den Abspielorten nach, Kriecher sind im Kanal. Einen Brute gibt es bewusst nicht.
- Licht kommt nur von roten Emissive-Lampen und warmen Tischlampen in der Regie. Der Hall ist trocken (PaddedCell).

**Story-Bezug.**
- Hier wurden vor 72 h die Stimmproben aufgenommen (Story.md). In der Regie liegt Ilhans Sitzung mit der Satzliste (F12).
- Dazu kommt eine Datei „SATZ 041 – Lass mich raus.“. Sie ist aus F15 zusammengeschnitten, das „nicht“ fehlt.
- Ein Kabinenschild nennt „OFFLINE-GERÄT, 05:00, Stimmprobe ausstehend“.
- In Kabine 12 bittet die Stimme freundlich, Satz 014 nachzusprechen (F halten). Wer es tut, sieht im Epilog von Ende 1 die Untertitel des Netzes mit der eigenen Personalnummer als Sprecher. Wer sich weigert, wird von den roten Lampen verfolgt, bis er draußen ist.

**Jury-Änderung.** Die Phonothek kommt nicht erst in Akt 4. Sie wird in verkleinerter Fassung (6 Kabinen, Ring etwa 16 m) in Akt 3 eingebaut, neben dem Kontrollraum oder als kurze eigene Szene. Gründe:
- Akt 4 gibt es noch nicht.
- Die Stimmproben gehören laut Story.md nach Sektor 7, und F12 und F15 werden in Akt 3 gefunden.
- Liegt der Raum in Sektor 7, trennt ihn das gebackene Occlusion Culling ab. Innen leuchtet fast nur Emissive, die GPU wird also eher entlastet.

**Anbindung.**
- `Scripts/Core/Noise.cs` bekommt ein statisches Ereignis in `Emit()`. Wiedergaben brauchen eine Kennung (Parameter oder Flag). Sonst nimmt die Phonothek ihre eigenen Wiedergaben wieder auf und schaukelt sich auf. `Recent` hält nur 16 Ereignisse.
- Heute rufen nur Schüsse (`Weapons/Weapon.cs`), Granaten, Leuchtstab, `Game/PowerBox.cs` und `Story/Act1Sequence.cs` `Noise.Emit` auf. Für Schritte, Nachladen und Türen braucht es kleine Ereignisse in `Player/PlayerController.cs` (dort, wo `Sfx.Step` läuft), in `Weapons/Weapon.cs` und in `Game/Door.cs`. Sie gelten nur innerhalb der Phonothek.
- Ein neues `Phonothek`-Script hält eine Warteschlange mit höchstens 3 Mitschnitten. Verzögerung, Abstand und Lautsprecherliste sind SerializeField-Werte. Abgespielt werden die vorhandenen Clips aus `Core/Sfx.cs`.
- Der Hall läuft über eine AudioReverbZone wie in `World/TunnelAir.cs`. Die Kabinen-Schlurfer folgen dem Muster von `Horror/ScareSpawn.cs`.
- Kabine 12 ist ein Interactable mit Halten wie `Story/TreatmentChair.cs`. Es setzt die Marke über `StoryDirector.SetFlag("stimmprobe")`, ausgewertet wird sie in `Story/StoryEndings.cs` (EndUp). Funde laufen als `StoryFind`, die Satzliste kommt ins `StoryArchive`.

**Aufwand.** M. Der Grundriss ist der kleinste aller Sektor-Ideen. Es braucht ein neues Script und kleine Haken in drei vorhandenen Dateien.

### Rang 18 · Wohnblock Sektor 5 und die stille Etage (18 Punkte, L)

**Beschreibung.** Ein Plattenbau steht um einen Lichthof mit kaputtem Glasdach, durch das Regen fällt. Es gibt drei Laubengang-Etagen, ein Treppenhaus und einen Müllschlucker; Etage 3 ist verbarrikadiert.
- Die Bewohner sitzen am gedeckten Tisch vor Fernsehern, die alle im selben Bild flackern. Derselbe Jingle hallt wie ein Chor durch den Hof.
- Hier wird die Taktmaske (Rang 7) zur Pflicht: Nur wer im Takt ist, wird ignoriert. Wer „Ruhig“ ist, weckt eine ganze Etage.
- Vor der stillen Etage verlangt ein Pulsgerät das Gegenteil (Pulsschloss, Rang 3): erst absinken, dann wieder hochkommen.

**Story-Bezug.** Das ist der stärkste Story-Gedanke aller Sektor-Ideen.
- Die „Stillen“ haben ihre Implantate herausgeschnitten und sprechen nicht mehr, weil das Netz Stimmen sammelt.
- Sie schreiben auf Zettel und Tafeln, duzen und brechen ab. Sprachaufnahmen braucht es dafür nicht.
- Anne Voß (F14) könnte eine von ihnen sein. Sie liefert den Hinweis, dass das alte Implantat nur mit Gewalt herausgeht (Akt-2-Richtung in Story_Anfang.md).

**Anbindung.**
- Eigene Szene; eine Etage wird als Prefab gebaut und dreimal gestapelt. Möbel CC0 von Kenney/Quaternius, Beton von ambientCG.
- Fernsehlicht über `World/FlickerLight.cs` mit gleichem `seed`, der Jingle als `Sfx.Loop` mit kleinem Startversatz.
- Müllschlucker mit `Horror/ScareVentKnock.cs`, Türen mit `Story/BreathingBehindDoor.cs`, Regen über `World/WeatherFollow.cs` und `RainRipples.cs`.
- Die Zettel sind `StoryFind`-Texte mit höchstens 3 Zeilen.

**Jury-Anmerkung.**
- Die Machbarkeit bekommt nur 3 Punkte, weil viele flackernde Lichtquellen und Regen zusammenkommen. Das Fernsehlicht sollte Emissive sein; nur jede vierte Wohnung (statt jeder zweiten) bekommt ein echtes Punktlicht, ohne Schatten.
- Den Blickzug Richtung Aufzug sehr schwach halten, damit die Kamera dem Spieler nicht weggenommen wird.
- Erst sinnvoll, wenn Taktmaske und Pulsschlösser fertig sind.

### Weitere Sektor-Ideen, kurz

- **Parkhaus-Farm P6 (Rang 19, 18 Punkte, L).** Der Lichtzyklus (60 s Tag, 25 s Nacht) ist ein gut lesbarer Fahrplan zum Schleichen und originell. Er erfordert aber viel Neubau für einen Akt 4, den es noch nicht gibt. Der günstigste Teil sind die „Bestäuber“ (`Enemies/Drone.cs` ohne Waffe, mit Lichtkegel und Lärmalarm); sie könnten schon in Sektor 7 auftauchen. Für später vormerken.
- **Lastenschacht Ost (Rang 21, 17 Punkte, L).** Die Technik ist gut gelöst: Die Plattform steht still, ein Kulissenring wandert, und das NavMesh bleibt gültig. Plattform-Verteidigung ist ein verbreitetes Muster; eigen sind die Tore, die zeigen, wie andere Sektoren auf den Träger reagieren. Das lohnt erst, wenn es diese Sektoren gibt. Das vierte Ende „Zwischen den Etagen“ nur nach Rückfrage.
- **Kühlwerk (Rang 23, 15 Punkte, L, nur mit Änderung).** „Den Sektor fluten“ (Story_Anfang.md) ist ein guter Kern für Ende 2. Allerdings hängen die Elf laut F11 am Rack 07 und nicht im Becken, das widerspricht dem Knoten. Stromstöße im Wasser auf jeden vierten Schlag sind ein verbreitetes Gefahren-Muster. Wasser, Licht-Cookie und Bogenblitze kämen in die ohnehin volle Szene Sektor7. Weiterverfolgen nur mit anderen Körpern (z. B. der Nachtschicht aus den Kapseln) und als eigene kleine Szene.

---

## Gegner

### Rang 2 · Der Zähler: existiert nur im Takt (23 Punkte, M)

**Beschreibung.** Er ist über 2,2 m groß und dürr, der Kopf liegt auf der Schulter, der rechte Arm ist waagerecht nach vorn gestreckt. Auf der Brust leuchtet eine rote Anzeige „11“.

Auftritt und Bewegung:
- Er erscheint nur, wenn der Eigentakt mindestens 10 s in Stufe Synchron liegt. Erst hört man leises Zählen („Eins, zwei.“), dann steht er am Rand des Lichts.
- Er bewegt sich nur auf dem Netztakt (73 BPM): 0,9 m pro Schlag, dazwischen ist er starr.
- Zwei Schläge vor dem Griff hört das Zählen auf und die Hand hebt sich.

Regeln:
- Töten kann man ihn nicht; Treffer lassen ihn nur einen Schlag aussetzen. Helles Licht betritt er nicht.
- Erreicht er den Spieler, springt die Anzeige auf „12“ und der Eigentakt fällt auf Null: doppelte Hörweite, nahe Gegner hören den Spieler. Das ist kein Tod, aber der schlimmste Moment der Runde.
- Konter gibt es nur über den eigenen Takt: Licht, Stabilisator, Ruheraum. Ab der Stufe Gestört (≥ 30) zerfällt er.

**Story-Bezug.** Er macht die Stufe Synchron sichtbar.
- Das Zählen ist Ilhans Satz aus F07, die „11“ die Zahl aus F05 und F11. Der Spieler wäre der zwölfte.
- Nur im Story-Modus, höchstens einer gleichzeitig, ab Akt 2.
- Abgegrenzt von 2.8 (Gestalt im Lichtkegel): Hier zählt der Puls, nicht die Lampe.

**Anbindung.**
- `Story/EigenTakt.cs`: `StageChanged`, `Stage`, `Value`, `Hit(100)` für den Nullpunkt. Stufe Null und `zeroHearingScale` gibt es schon.
- Modell über `Enemies/ProcModels.cs` (gestreckter Humanoid, feste Gelenkwinkel) mit einer TextMesh-Anzeige.
- Bewegung über einen NavMeshAgent nur auf dem Schlag: `Warp`/`Move` per Timer, kein Pfad pro Frame. Der Takt kommt vom BeatClock.
- `Sfx.Heartbeat(73)` läuft als Loop am Zähler. Das Zerfallen funktioniert wie in `Horror/ScareSilhouette.cs`. Gespawnt wird außerhalb der Sicht nach der Regel von `TensionDirector.SpawnOutOfSight`.

**Jury-Anmerkung.**
- `EigenTakt.Sample()` misst die Helligkeit nur am Spieler. Für „betritt kein Licht“ reicht vorerst die Prüfung, ob ein eingeschaltetes `FlickerLight` in Reichweite ist.
- Er sollte höchstens einmal pro Akt erscheinen, sonst nutzt sich der Schreck ab (Grusel-Regel aus Story_Anfang.md).

**Aufwand.** M. Kein neues Licht, keine neue Animation.

### Rang 5 · Satzträger: das Megafon des Netzes (22 Punkte, M)

**Beschreibung.** Ein Schlurfer hält ein Megafon hoch, darauf eine Nummer aus der Satzliste (z. B. 022).
- Beim Suchen sagt er alle 6–9 s „Hören Sie mich?“ und verrät damit seine Position. Er patrouilliert bevorzugt unter brennendem Neon.
- Sieht er den Spieler, folgt der Telegraph: Megafon hoch, Funkklick, der Trichter glüht 1,4 s. Dann sagt er „Gut so.“. Alle Gegner im Umkreis (bis 30 m, je nach Netzabdeckung) kennen die Position, und der Spieler verliert 8 Eigentakt.
- Konter: das Megafon in diesen 1,4 s zerschießen (er stottert und bleibt stumm), die Sichtlinie brechen, ihn in ein Funkloch locken oder den Stabilisator nehmen.
- Jeder eingeschaltete Notstromkasten vergrößert seinen Sendebereich. Wer Licht kauft, kauft auch Netz.

**Story-Bezug.**
- Er setzt die Schreibregel als Gegner um und bereitet F12 vor: Wer die Satzliste liest, erkennt die Nummern wieder und versteht, dass das Netz nur 40 Sätze hat (F15).
- Erster Auftritt am Tunnelausgang in Akt 2.
- Abgegrenzt von 4.8: Der Rufer lockt weg, der Satzträger verrät an alle. Untertitel und Funk-Sounds können beide nutzen.

**Anbindung.**
- Neuer `ZombieKind`-Eintrag in `Enemies/Zombie.cs` und eine kleine Komponente.
- Senden ist `Noise.Emit(PlayerPos, radius)`; Zombies laufen über `Noise.Heard` schon zur Quelle.
- Das Megafon entsteht über `ProcModels.Part` mit eigener Hitbox an `rig.foreArmR` (`Enemies/EnemyRig.cs`).
- Dazu `EnemyBase.CanSee`, `HUD.Caption`, `Sfx.RadioStatic` und `PaChime`, `EigenTakt.Hit(8)`.
- Im Wellenmodus über `WaveManager`, ab Runde 7, höchstens einer gleichzeitig.
- Werte kommen in das ScriptableObject GegnerWerte, der Sendebereich aus dem Grundbaustein Netzabdeckung.

**Aufwand.** M. Der NetzKnoten-Teil ist der gemeinsame Grundbaustein (S).

### Rang 6 · Die Kolonne: elf Leute, alle mit dem linken Fuß (22 Punkte, M)

**Beschreibung.** Fünf bis sechs Körper in Kliniknachthemden gehen in Zweierreihe, alle in exakt derselben Animationsphase. Vorn geht der „Vorgänger“ mit erhobener Stablampe, der einzige Gegner mit eigener Lichtquelle.
- Die Kolonne läuft eine feste Route im 73er-Takt, jeder Schritt ist ein dumpfer Stampfer.
- Sehen kann sie nur durch den Lichtkegel. Erfasst er den Spieler, ist es einen Schlag lang still, alle Köpfe drehen sich im selben Frame, die Lampe wird rot, und die Reihe stürmt los.
- Konter: dem Kegel ausweichen, einen Leuchtstab auf die Route werfen oder zuerst den Vorgänger ausschalten. Dann fallen die anderen aus dem Takt und werden zu einzelnen, schwachen Schlurfern.
- In Funklöchern wird der Rhythmus hörbar unsauber.

**Story-Bezug.**
- Direkt aus F05 („11 Pers., gehen selbst“) und F07 („Alle mit dem linken Fuß.“).
- Jedes getötete Mitglied fehlt in Akt 3 als Träger am Rack. Der Knoten wird leichter, und F11 zeigt die echte Zahl. Die Entscheidung fällt ohne ein Wort.
- Im Wellenmodus kommt alle 6 Runden eine Gleichschritt-Runde.

**Anbindung.**
- Es gibt nur einen NavMeshAgent, für den Vorgänger (`Enemies/GroundSpawn.cs`).
- Die Mitläufer sind Modellinstanzen mit `Health` und `EnemyRig.AddHitboxes` auf Formationsplätzen und laufen mit gleicher `normalizedTime`. Bricht die Reihe auf, bekommen sie die normale Zombie-KI über `WaveManager.SpawnScripted` an ihrer Position.
- Die Lampe ist ein Spot ohne Schatten mit Cookie wie bei `Player/HandLamp.cs`.
- Das Stampfen ist `Sfx.RobotStep` tief gepitcht plus ein kleines `CameraShake.Shake`. Abgelenkt wird über die Liste aktiver Leuchtstäbe in `Items/Glowstick.cs`.
- Kills laufen als Zähler bzw. Marke über `StoryDirector.SetFlag` zum Knoten und zum F11-Text. Die Route ist eine Wegpunkt-Liste, die `Editor/TunnelBuilder.cs` anlegt.

**Jury-Anmerkung.**
- Die Formationsplätze nur 4× pro Sekunde mit `NavMesh.SamplePosition` nachführen und die Reihe in Kurven auf eine Spalte verengen. Sonst laufen Mitläufer durch die Tunnelwände.
- Die Lärm-Überdeckung läuft über Grundbaustein 4 (Faktoren multiplizieren).
- Machbarkeit 4: Sechs zusätzliche Skinned Meshes und ein Spot im Tunnel sind vertretbar, Animation-Culling einschalten.

**Aufwand.** M.

### Rang 9 · Der Zapfer frisst deinen Notstrom (21 Punkte, M)

**Beschreibung.** Ein flacher Kriecher, dessen Arm in ein Kabelbündel übergeht.
- Der Lärm beim Einschalten eines Kastens lockt ihn an, und er dockt an. Dann läuft der Akku dreimal so schnell leer, und eine eingesetzte Sicherung brennt nach 40 s durch.
- Telegraph schon aus der Ferne: Die Lichter der Zone dimmen im 73er-Takt, umso schneller, je leerer der Akku ist. Die Statuslampe flackert orange-rot, ein Knistern schwillt an.
- Kommt man näher als 4 m, reißt er das Kabel heraus und peitscht damit 3 m weit.
- Konter: das Kabel zerschießen (dünne Trefferzone). Solange er angedockt ist, nimmt sein Körper nur halben Schaden.

**Story-Bezug.**
- Er gibt den knappen Notstrom-Entscheidungen echtes Risiko und erzählt Omar Klees Spur weiter („Sein Netzmodul speist den ersten Blackout“).
- Erst ab Akt 2, damit Akt 1 das System ungestört beibringt.
- Entwickelt 3.4 weiter: Das Pulsieren ist hier ein Ortungssignal mit Countdown, an einen Gegner gebunden.

**Anbindung.**
- Kriecher-Modell (`ZombieKind.Crawler`).
- `Game/PowerBox.cs` braucht kleine öffentliche Haken: ein Ereignis beim Einschalten (das `Noise.Emit` dort gibt es schon), einen Drain-Faktor und `BurnFuse()`.
- Der Puls läuft über `World/FlickerLight.cs` (MaterialPropertyBlock vorhanden), ohne neues Licht.
- Das Kabel besteht aus wenigen `ProcModels.Part` mit eigener Hitbox. Dazu `Fx.Sparks`, `Sfx.Breaker`/`NeonBuzz` und `EigenTakt.LightsChanged()`.

**Jury-Anmerkung.** `Interactable.NoPower` ist heute statisch an `GameMode.Story` gebunden. Einzelne Automaten im Wellenmodus zu sperren braucht daher eine Eigenschaft pro Objekt. Zuerst den Story-Teil bauen.

**Aufwand.** M.

### Weitere Gegner, kurz

- **Boss: Der Knoten (Rang 11, 20 Punkte, L).** Höhepunkt für Akt 3 (Ausbauplan 1.2), direkt aus F11 und F12.
  - Ein Ring aus Trägern steht um Rack 07. Alle 8 Schläge kommt eine Gleichtakt-Welle; Säulen geben Deckung. Man schießt die Stecker ab, und der Takt wird schneller (73 → 90 → 110 BPM).
  - Die Sicherungs-Lösung macht die Moral spielbar: Gibt man dem Netz Strom, kommen alle Träger frei, aber die Welle ignoriert dann Deckung.
  - Die Deckungs-Welle selbst ist ein verbreitetes Boss-Muster, daher O 3. Nur ein Echtzeitlicht, alles andere emissiv.
  - Baut auf Kolonne und Satzträger auf und kommt deshalb danach. Anbindung: `Zone_Serverraum` aus `Editor/SceneBuilder.cs`, Raycast wie `EigenTakt.Blocked`, `FlickerLight.SetBlackout`, `Sfx.Heartbeat(bpm)`, Werte im ScriptableObject KnotenWerte.
- **Doppelbelegung (Rang 14, 20 Punkte, M).** Ein Träger mit einem rückwärts hängenden Reiter, der Augen und Stimme ist.
  - Löst F03 und F04 auf („Nachtdienst, Beck.“) und gibt eine echte Wahl der Reihenfolge: Reiter zuerst, dann ist der Träger blind. Träger zuerst, dann wird der Reiter zum schnellen Kriecher und schreit.
  - Als einmaliges, geskriptetes Treffen in den Wohnkapseln beim Holen von F15 passt er sehr gut.
  - Zwei Rigs aneinanderzuhängen ist fummelig (A 3). Das „Ignorieren in Synchron“ weglassen, weil es mit Taktmaske und Zähler kollidiert.

---

## Spielmodi

Voraussetzung für alle Modi ist das **Modus-Profil** (außer Konkurrenz bewertet).
- Variante A ist klein und ändert kein Verhalten: zusätzliche Eigenschaften in `Core/GameMode.cs` wie das vorhandene `Horror`, z. B. `UsesEigenTakt` und `UsesPowerBoxes`. Für Story, Wellen und Linie 7 liefern sie genau das bisherige Ergebnis.
- Umsetzung nur nach Rückfrage, weil dafür `EigenTakt`, `PowerBox`, `Inventory`, `PlayerHealth`, `HUD`, `LootSpawner` und `Zombie` angefasst werden.
- Die „Dienstakte“ sollte mit dem Speichersystem zusammengelegt werden, das gerade entsteht, damit es nur eine Speicherdatei gibt.

### Rang 10 · Schichtwechsel 06:00: Die Uhr gehört dem Netz (21 Punkte, M)

**Beschreibung.** Man überlebt von 03:47 bis 06:00 (1 Spielminute = 10 s, rund 22 Minuten). Gewonnen hat nur, wer im Fenster 06:00–06:06 im Aufzug steht. Wer zu früh dort wartet, steht im Freien und zieht Spitzen an.

Der Haken ist die HUD-Uhr, denn sie ist die Implantat-Uhr:
- Bei Gestört springt sie gelegentlich zurück, bei Synchron zeigt sie glaubwürdige falsche Zeiten.
- Die echte Zeit liefern nur analoge Wanduhren in den Zonen, die man mit [F] abliest.
- Zu jeder vollen Stunde kommen 3 s Blackout und eine Spitze, ab 05:00 mit Brute.
- Verstecktes Ergebnis „Saubere Schicht“: Eigentakt über 60 bei der Abfahrt.

**Story-Bezug.** Uhrzeiten sind der Kern der Story (Bon 19:40/03:12, Tod 02:31, Funk 03:28). Hier fälscht das Netz auch die Zeit. Der Modus hat eine eigene Endtafel und widerspricht der Story nicht.

**Anbindung.**
- Neuer Eintrag in `Core/GameMode.cs` (Name, Next, Startparameter).
- `ShiftRun` nach dem Vorbild von `Game/TunnelRun.cs`, mit eigener Weiche in `WaveManager.Start`. In `Story/TensionDirector.cs` kommt nur eine neue Methode `ForcePeak()` dazu.
- Der Stundenschlag läuft über `FlickerLight.SetBlackout`, der Ausgang ist `Game/ElevatorIntro.cs`.
- Neu sind `WallClock : Interactable` (Zeiger per Transform), ein ScriptableObject `ShiftSettings` und eine eigene LootTable.

**Jury-Anmerkung.** Die Uhrabweichung mit den laufenden Wahrnehmungsstörungen abstimmen, damit es nur ein System gibt. Das ist der beste neue Modus, weil er die vorhandene Karte ohne Neubau neu lesen lässt.

**Aufwand.** M, plus Modus-Profil.

### Rang 12 · Kernträger: Der Sektor ist schwarz, das Licht trägst du (20 Punkte, M)

**Beschreibung.** Alle Lichter sind aus, nur rote Notlampen brennen. An Notstrom 02 steht der „Kern“, eine tragbare Energiezelle mit eigenem Licht (7 m).
- Wer ihn trägt, hat keine Waffe und kann nicht sprinten, bekommt aber Licht und Eigentakt-Erholung.
- Abgesetzt kann man kämpfen, doch sein Brummen lockt alles an.
- Ziel: den Kern nacheinander in die Kästen von Klinik, Kantine und Kapselhotel stecken und jeweils 30 s Hochfahren verteidigen. Die Zone bleibt danach hell. Zuletzt kommt der Generator im Kontrollraum.
- Routenwahl und der Zeitpunkt zum Nachladen bestimmen die Wertung.

**Story-Bezug.** Die Regel „Licht ist Sicherheit, die man verlieren kann“ wird zur ganzen Spielstruktur. Der Spieler gibt dem Sektor den Strom zurück, den die Träger ersetzen (F11).

**Anbindung.**
- Ein dritter Eingang „Kern“ an `Game/PowerBox.cs`, über den vorhandenen Weg `SwitchOn(State.Sicherung)` plus Verzögerung.
- Der Kern ist ein Light ohne Schatten; beim Aufheben und Absetzen `EigenTakt.LightsChanged()`. Alle 2 s `Noise.Emit`.
- Die Ladung hält `Core/Health.cs`, der WeaponManager steckt die Waffe weg. Spitzen über den TensionDirector, eine LootTable ohne Akkus.

**Jury-Anmerkung.** Für die GPU eher günstiger als heute, weil die meisten Lichter aus sind. Ein Objekt ohne Waffe zu tragen ist ein bekanntes Muster, deshalb steht der Modus hinter dem Schichtwechsel.

**Aufwand.** M, plus Modus-Profil.

### Rang 15 · Gegenprobe: Wer von ihnen ist das Netz? (20 Punkte, L)

**Beschreibung.** Ein Rätselmodus: Mehrere Stimmen führen über Funk durch den Sektor.
- Genau eine davon ist in diesem Durchlauf die Netz-Kopie und führt in Hinterhalte und an leere Fundorte.
- Wer die Kopie ist, die Todeszeiten und die Fundorte werden in jedem Durchlauf neu gewürfelt.
- Überführen kann man sie über den Abgleich der Uhrzeiten im Archiv und über die Sprechweise.
- Entschieden wird am Leitpult mit „Kanal sperren: [Name]“. Ist es falsch, bricht ein echter Mensch mitten im Satz ab, die Kopie sagt „Gut so.“, und bis zum Aufzug folgt eine harte Verteidigung.

**Story-Bezug.** Die zentrale Frage „Wer spricht da mit mir?“ und die Schreibregel werden zum lernbaren Werkzeug. Die Wendung der Story wird nicht verraten, weil jedes Mal jemand anderes die Kopie ist.

**Anbindung.**
- `Game/TunnelRecord.cs` hat schon `Quelle {Echt, Netz}`, Uhrzeit, Sprecher und Zeilen. Einträge entstehen zur Laufzeit per `ScriptableObject.CreateInstance<TunnelRecord>()`.
- Angezeigt wird über `StoryFind`, abgeglichen im `StoryArchive` (sortiert nach Uhrzeit).
- Funk über `FieldRecorder` und `HUD.Caption`, Fundorte auf `LootSpot`-Positionen.

**Jury-Anmerkung.** Die Story-Passung ist hoch, aber die Textarbeit ist groß: je Person ein echter und ein falscher Satzvorrat sowie Vorlagen für Hinweise. Deshalb A 2. Richtig stark erst nach den Stimmaufnahmen (Ausbauplan 1.6).

**Aufwand.** L.

### Weitere Modi, kurz

- **Tagesschicht mit Echo (Rang 20, 17 Punkte, M).** Eine tägliche Saat ist ein verbreitetes Muster. Eigen ist das Echo: Der beste Lauf des Tages geht als dunkle Gestalt mit und kostet in der Nähe Eigentakt. Das Echo funktioniert auch ohne Tagesmodus, etwa als einmaliger Schreck auf dem Rückweg der Story (1.3): Jemand geht voraus, genau wie der Spieler selbst. Die Saat läuft über `LootTable.Roll(System.Random, …)`, aufgezeichnet werden höchstens 1800 Proben.
- **Störungskarten (Rang 22, 16 Punkte, M).** Frei kombinierbare Regelbrüche mit Wertungsfaktor. Sinnvoll erst, wenn es mehrere Modi gibt. Der Weg über Kopien der Settings per `Instantiate()` statt Änderungen an den Assets ist richtig. Die Karte „Doppelbelegung“ wird umbenannt (Namenskonflikt). Am besten zusammen mit der Tagesschicht planen.

---

## Mechaniken und Horror

### Rang 3 · Pulsschlösser: Türen, die deinen Herzschlag lesen (23 Punkte, M)

**Beschreibung.** Manche Türen, Schränke und Abkürzungen haben ein Pulspanel. Mit [F halten] legt man die Hand auf, und das Panel zeigt die Zielkurve neben der eigenen Pulslinie.
- **Netzschlösser** öffnen nur bei Eigentakt unter 30 (Synchron). Für einen Netz-Vorrat muss man sich absichtlich synchronisieren und danach wieder zu sich zurückfinden.
- **Ruheschlösser** öffnen nur bei Eigentakt über 70. Das geht nur mit Stabilisator oder Ruheraum, weil Licht laut `EigenTaktSettings.lightCap` nur bis 70 auffüllt.
- **Barrikade:** Im Zustand Ruhig lässt sich eine Tür hinter sich mit dem eigenen Puls verriegeln. Die Synchronen stauen sich davor und drücken im 73er-Takt dagegen. Sinkt der Eigentakt drinnen auf Synchron, erkennt die Tür den Spieler als einen von ihnen und öffnet sich für alle.

**Story-Bezug.**
- F03 „Puls: synchron“ und F11 „Last folgt Puls: 73/min“: Das Netz erkennt Träger am Herzschlag. Anne Voß (F14) hat die Ausgänge gesperrt.
- Die Barrikade wird an die Ruheräume (in Arbeit) angebunden, ohne sie zu ersetzen.
- Die Pulskontrolle an der Barrikade der stillen Etage (Wohnblock) ist dieselbe Komponente.

**Anbindung.**
- Neue Komponente `PulseLock : Interactable` (HasHold, HoldSeconds), die `EigenTakt.Value` und `Stage` liest.
- Die Zielkurve kommt als zweite Linie in `UI/PulseLineUI.cs`. Geöffnet wird über `Game/Door.cs` oder `Story/OpenOnFlag.cs`, verriegelt mit einem NavMeshObstacle (carve).
- Das Drücken läuft über `Sfx.DoorSlam`/`MetalImpact` im Abstand von 0,82 s wie `ElevatorIntro.thumpInterval`. Das Beulen ist ein kleiner Skalierungsruck.
- Die Schwellen sind SerializeField-Werte.

**Jury-Änderung.** Die vorgeschlagenen „Menschenschlösser (über 100 BPM)“ fallen vorerst weg, weil es keinen echten Spielerpuls in BPM gibt. `PulseLineUI.ownBpm` ist eine Anzeige zwischen etwa 62 und 76, und der 120-BPM-Herzschlag im HUD hängt am Leben. Zwei Schlosstypen reichen für die Kernidee. Ein drittes Schloss kommt erst, wenn es einen solchen Wert gibt, etwa „Adrenalin aktiv“ über `Inventory.AdrenalineLeft`.

**Aufwand.** M. Das ist der günstigste Weg, den Eigentakt von einem Warnwert zu einer Entscheidung zu machen.

### Rang 4 · Netzabdeckung / Funkschatten (22 Punkte, M für den Kern, L voll)

**Beschreibung.** Das alte Implantat hört die Netzstärke: drei Signalstriche an der Pulslinie und ein Knistern im Ohr.
- Netzzellen liegen um sichtbare Relaiskästen mit Takt-LED. Funkschatten gibt es im Kühlraum, in Tunnelnischen und unter Stahldecken.
- In einer Zelle sind die Synchronen verbunden: Sieht einer den Spieler, wissen es alle. Nur dort kann die Stimme sprechen.
- Im Funkschatten kommen die Gegner aus dem Takt und verlieren den Spieler schneller. Dafür ist es dort dunkel.
- Wer ein Relais zerschießt, schafft dauerhaft Funkschatten. Das ist aber laut und löscht das Licht der Zelle.
- Nach etwa 3 Minuten steckt sich ein Träger als Ersatz ins Relais.

**Story-Bezug.**
- Anne Voß (F14): „Es kann laufen, es kann reden. Aber nur da, wo Netz ist.“ Story.md: „Die Beleuchtung folgt den Trägern hoher Netzlast.“
- Der Ersatz-Träger wiederholt im Kleinen Omar Klee am Rack 07.
- Erweitert die Karte aus Ausbauplan 4.6 um eine Abdeckungsschicht.

**Anbindung.**
- **Kern (S–M):** `NetCell`/`NetzKnoten` mit Bounds und Stärke, dazu statisch `Netz.At(pos)`. Die Abfrage läuft 4× pro Sekunde, ohne Physik-Trigger und ohne Allokation. Eine Zelle ist aktiv, solange der Zonenstrom über `PowerBox`/`FlickerLight` an ist.
- **Voller Ausbau (L):**
  - `NetRelay` mit Health und Hitbox; es sammelt die FlickerLights wie `PowerBox.Start`.
  - Ein Term `netDrain` in `EigenTakt.Update` und ein Alarm für alle Gegner einer Zelle in `Zombie.StoryAware`.
  - Signalstriche in `PulseLineUI`, die Reparatur über `TensionDirector.SpawnOutOfSight`, Werte in NetSettings.

**Jury-Anmerkung.** Der Kern ist der Grundbaustein für Satzträger, Zapfer, Kolonne, Zähler, Kameras und Belegungssoll und gehört an den Anfang. Den vollen Ausbau mit Relais und Reparatur erst angehen, wenn der Kern im Spiel verständlich ist.

### Rang 7 · Taktmaske: unter den Synchronen einschwingen (22 Punkte, M)

**Beschreibung.** Hält der Spieler die Einschwing-Taste, tickt das Implantat mit 73 BPM. Die Schritte rasten im Takt ein, das Tempo sinkt auf Schlurfen.
- Solange man im Takt bleibt (nicht sprinten, nicht schießen, keine Schritte zwischen den Schlägen), halten die Synchronen den Spieler für einen von ihnen.
- Das kostet etwa 2 Eigentakt pro Sekunde, und die eigene Pulslinie rutscht sichtbar auf die Netzlinie.
- Ein verpasster Schritt verrät den Spieler an den nächsten Gegner.
- Fällt der Eigentakt dabei auf Null, kippt die Maske: Alle Köpfe drehen sich gleichzeitig, eine Sekunde ist es still, dann schreien sie.

**Story-Bezug.**
- Der Eigentakt wird zu einer Währung, die man bewusst ausgibt. Ilhan (F07): „Ich merk es immer erst, wenn ... wenn ich aufhöre.“
- Der Funkspruch im Aufzug bricht ab mit „Folgen Sie nicht dem Takt der—“. Genau das tut der Spieler hier freiwillig.
- Eingearbeitet ist „Mitschwingen“ aus dem Wohnblock (die passive Variante über die Stufe) als spätere Regel für diesen Ort.

**Anbindung.**
- Takt vom BeatClock: `PulseLineUI.phaseNet` öffentlich machen oder einen gemeinsamen statischen Takt einführen.
- `Player/PlayerController.cs`: die Schrittauslösung auf die Phase einrasten, dazu eine Eigenschaft `IsMasked`.
- `Zombie.StoryAware`: Bei `IsMasked` nehmen Gegner den Spieler nur unter 2 m oder bei einem Taktfehler wahr.
- `EigenTakt.Hit` pro Sekunde. Das Metronom ist `Sfx.Heartbeat(73)`; die Schleife ist schon nahtlos.
- Neue Felder `maskDrain`, `beatWindow` und `maskSpeed` in `Story/EigenTaktSettings.cs`.

**Jury-Anmerkung.**
- Entwickelt Ausbauplan 4.1 deutlich weiter: aktive Tarnung mit Rhythmus-Eingabe, laufenden Kosten und einem Kippmoment.
- Sich unter Gegner zu mischen ist ein verbreitetes Motiv (O 3). Eigen sind die Rhythmus-Eingabe und der Preis in Eigentakt.
- Das Zeitfenster großzügig wählen (±120 ms plus Latenzausgleich), sonst wird es auf einem Laptop mit schwankender Bildrate unfair.
- Die Wechselwirkung mit dem Zähler ist gewollt: Wer zu lange maskiert, ruft ihn.

**Aufwand.** M.

### Rang 8 · Stimmköder: das Diktiergerät (22 Punkte, M)

**Beschreibung.** Ein altes Offline-Diktiergerät ist ein neues Hotbar-Item. Es schneidet eine laufende Stimmenschleife mit (Kantinenradio, Durchsage, Funk) oder kopiert ein Archivband. Abgelegt oder geworfen spielt es nach 3 s ab.
- Glatte Netz-Aufnahmen ziehen die Synchronen ruhig an: Sie stellen sich im Kreis auf und stehen still im Takt. Das ist ein Fenster zum Vorbeischleichen.
- Echte, brüchige Aufnahmen machen sie wütend: Sie zerschlagen das Gerät und suchen 20 s lang die Umgebung ab.
- Liegt der Eigentakt unter 30, ist der eigene 73er-Puls mit auf dem Band. Beim Abspielen antworten dann alle Lautsprecher der Zone mit „Gut so.“ und verraten den Spieler.
- Ein Band hält drei Abspielungen, danach leiert die Stimme.

**Story-Bezug.**
- Die Schreibregel wird zur Spielregel, weil die Gegner auf glatte und brüchige Stimmen verschieden reagieren. `TunnelRecord.Quelle` (Echt/Netz) bekommt erstmals eine Wirkung.
- Der Spieler benutzt die Stimmen der Toten genauso wie das Netz.
- Abgegrenzt von 4.8 (Rufer) und 4.3 (Werfen): Hier missbraucht der Spieler die Stimmen.

**Anbindung.**
- `ItemType.Diktiergeraet` in `Items/ItemType.cs` mit ItemInfo-Eintrag.
- Halten zum Werfen wie beim Leuchtstab in `Items/Inventory.cs`.
- Neue Komponente `VoiceLure` nach dem Muster von `Items/Glowstick.cs`: `Noise.Emit` jede Sekunde, AudioSource mit pitch für das Leiern.
- Mitgeschnitten wird an `StoryFind`-Objekten oder aus dem `StoryArchive`.
- Der Zustand „lauschen“ nutzt Ringpunkte; `RingPoint()` gibt es in `Zombie.cs` schon. Werte in LureSettings.

**Jury-Anmerkung.**
- Passt als Fundstück in die Phonothek (Rang 1).
- `TunnelRecord.Quelle` ist laut Tooltip „nur für uns, nie anzeigen“. Das bleibt so; die Wirkung zeigt sich nur im Verhalten der Gegner.

**Aufwand.** M.

### Weitere Mechaniken und Horror, kurz

- **Belegungssoll (Rang 13, 20 Punkte, M).** Jede Netzzelle hat eine Wandanzeige wie „Anwesend: 6 von 6“. Getötete werden nach etwa 40 s ersetzt, und in Stufe Synchron zählt die Anzeige den Spieler mit. Das macht aus 2.10 und dem Zählfehler ein laufendes System. Risiko: Der Nachschub darf die Erholungsphasen des TensionDirector nicht aushebeln. Ersatz deshalb nur in Aufbau-Phasen, und er zählt gegen `MaxAlive`. Braucht die Netzabdeckung.
- **Netzmodule (Rang 16, 19 Punkte, L).** Implantat-Upgrades, die Netzlast kosten, mit starker Verbindung zu Ende 1 und Ende 3 (der Stuhl braucht länger). Sie bringen aber neue Spielerstärke und Balancing-Arbeit in ein Spiel, das von Knappheit lebt. Die Anbindung an `TreatmentChair.holdSeconds` und `StoryEndings` ist sauber. Für später.
- **Augen im Takt (Rang 17, 18 Punkte, M).** Kameras schwenken im 73er-Takt, man schlüpft zwischen zwei Schlägen durch, und die Monitorwand dient zum Ausspähen. Das „Lügenbild“ (eine Gestalt direkt hinter dem Spieler) ist praktisch Ausbauplan 2.6 und wird gestrichen. Die Monitorwand nutzt nur eine Kamera mit 256×144, rendert alle 0,5 s ohne Post-Processing und ist nur in Zone_Kontrollraum aktiv.

---

## Empfohlene Reihenfolge

1. **Grundbausteine (S, ohne GPU-Kosten).** BeatClock als einzige Taktquelle, der Kern der Netzabdeckung (`Netz.At`), die Wahrnehmungswerte aus `Zombie.cs` im ScriptableObject GegnerWerte und das Multiplizieren der Hörweiten-Faktoren. Das bestehende Verhalten bleibt gleich, weil die Standardwerte den heutigen Konstanten entsprechen.
2. **Eigentakt spürbar machen.** Pulsschlösser (zwei Typen, Barrikade im Ruheraum) und der Zähler. Beide brauchen nur den Eigentakt und vorhandene Systeme und machen die Stufen Ruhig und Synchron zu Entscheidungen.
3. **Akt 2 ausbauen, zusammen mit Ausbauplan 1.1.** Die Kolonne im Linie-7-Tunnel, der erste Satzträger am Tunnelausgang und der Zapfer an den Notstromkästen.
4. **Akt 3 ausbauen, zusammen mit 1.2.** Boss Der Knoten in Zone_Serverraum (Trägerzahl aus der Kolonne), die Phonothek in verkleinerter Fassung mit dem Stimmköder als Fund dort, danach die Taktmaske.
5. **Neue Modi, nach Rückfrage zum Modus-Profil.** Erst Modus-Profil Variante A, dann Schichtwechsel 06:00, danach Kernträger. Neue Sektoren für Akt 4 (Wohnblock, Parkhaus-Farm, Lastenschacht) erst, wenn die Story bis Akt 3 ohne Debug durchspielbar ist.

## Verworfen und warum

- **Taktlauf als eigener Modus (verworfen).** Punktekette und Faktor ×8 passen schlecht zum Horror-Ton. Der Kern (Aktionen im Takt bringen einen Punktefaktor) ist im Genre der Rhythmus-Shooter fest etabliert und daher wenig eigen. Übernommen werden der BeatClock als Grundbaustein und der „Stolperschritt“ als mögliche Ergänzung der Taktmaske: Wer absichtlich aus dem Takt fällt, bekommt Eigentakt zurück.
- **Kühlwerk in der vorgeschlagenen Form (verworfen).** Es widerspricht F11 und dem Knoten (wo sind die Elf?) und brächte Wasser und Blitze in die bereits volle Szene Sektor7. Nur neu einreichen mit anderen Körpern und als eigene Szene.
- **„Lügenbild“ der Monitorwand (verworfen).** Dublette zu Ausbauplan 2.6.
- **Menschenschlösser über 100 BPM (zurückgestellt).** Es gibt keinen echten Spielerpuls in BPM, das kommt erst, wenn es einen gibt.
- **Ignorieren in Synchron bei der Doppelbelegung (gestrichen).** Kollidiert mit Taktmaske und Zähler.
- **Störungskarte „Doppelbelegung“ (nur umbenannt).** Wegen des Namenskonflikts mit dem Gegner; der Inhalt bleibt als „Nachbelegung“.
- **Viertes Ende „Zwischen den Etagen“ aus dem Lastenschacht (zurückgestellt).** Nicht ohne Rückfrage, weil es die drei bestehenden Enden in `Story/StoryEndings.cs` ergänzt.

