# NEON DEAD · Der Anfang

Baut auf [Story.md](Story.md) auf („Die letzte Stimme“). Prämisse, Figuren und Wendung bleiben gleich. Hier geht es um **die ersten 10–15 Minuten**: wie das Spiel beginnt, was der Spieler zuerst sieht und hört und wann der erste Gegner kommt. Alles ist mit Systemen machbar, die es schon gibt: FlickerLight, AmbientEvents, Terminals, FieldRecorder, HandLamp, Decals und WaveManager.

---

## Drei mögliche Einstiege

| | Einstieg | Erster Satz / erstes Bild | Stärke | Schwäche |
|---|---|---|---|---|
| **A** | **Der Aufzug** *(empfohlen)* | Schwarzbild. Ein Implantat bootet mit Piepen. *„AUFTRAG ZUGEWIESEN · 03:46 · SEKTOR 7 · WARTUNG“*. Ein Wartungsaufzug fährt nach unten. | Klarer Übergang aus der „normalen“ Welt in die Hölle, kurz und billig zu bauen | Aufzug muss gebaut werden (Kasten mit Tür und Licht) |
| B | Der Notruf | Der Spieler steht schon auf dem Platz. Ein Funkgerät in seiner Hand rauscht: Dr. Ilhan sagt *„Wenn Sie das hören, sind Sie nicht vernetzt. Gut. Bleiben Sie es.“* | Sofort mitten drin, passt zum Wellenmodus | Weniger Aufbau, die Stille vor dem Sturm fehlt |
| C | Die Routineschicht | Tutorial als normaler Wartungsauftrag im Tunnel mit Checkliste: Relais prüfen, Lampe tauschen. Kleine Dinge stimmen nicht. | Langsamer Grusel, Tutorial ohne Texttafeln | Langsamer Start, braucht gutes Tempo |

**Empfehlung: A, mit dem Funkspruch aus B im Aufzug.** A liefert in 60 Sekunden das Gefühl „ich fahre in etwas hinein, aus dem ich nicht mehr herauskomme“. Der Funkspruch stellt die Stimme vor, der man später folgt und der man am Ende nicht mehr trauen kann.

---

## Ablauf der ersten Minuten (Einstieg A)

Der Rhythmus ist **Anspannung → kleine Entlastung → stärkere Anspannung**. Kein Gegner in den ersten ~4 Minuten. Die Angst entsteht aus dem, was fehlt.

| Zeit | Ort | Was passiert | Spieler fühlt | Umsetzung (vorhandene Systeme) |
|---|---|---|---|---|
| 0:00 | Schwarz | Implantat-Boot: drei Pieptöne, grüne Systemzeilen. Die letzte Zeile flackert: *„NETZWERKSTATUS: OFFLINE (VERALTET)“* | Neugier: „Warum bin ich offline?“ | HUD-Text plus Sfx (Ring/Chime) |
| 0:15 | Aufzug | Fahrt nach unten. Funk von Dr. Ilhan, abgehackt: *„…Sektor 7 ist abgeriegelt. Sie sind der einzige Techniker mit altem Implantat. Gehen Sie zum Trenner. Hören Sie nicht auf—“* Rauschen | Auftrag und erste Unruhe | FieldRecorder (Untertitel) |
| 0:45 | Aufzug | Der Aufzug ruckt und bleibt stehen. Das Licht geht aus, nur die Notbeleuchtung bleibt (rot). Von oben kommen drei Schläge auf das Dach, **im Takt eines Herzschlags**. Dann Stille. | Erster Schreck, ohne Gegner | FlickerLight aus, Sfx.Heartbeat (3 Schläge), CameraShake leicht |
| 1:10 | Aufzug → Platz | Die Türen öffnen sich einen Spalt, der Spieler zwängt sich durch. Draußen: Regen, Nebel, gedimmtes Neon. Die Durchsage läuft in Schleife: *„Bitte bleiben Sie in Ihren Kapseln. Bitte bleiben Sie in Ihren Kapseln.“* | Weite, Leere, Unbehagen | Platz im Horror-Look, Lautsprecher als 3D-Sfx am Hotel |
| 1:40 | Platz | Unter dem Schild KAIZEN HOTEL steht eine Gestalt mit dem Rücken zum Spieler und regungslos. Leuchtet die Taschenlampe sie an oder kommt man näher als 8 m: **Lichtflackern, die Gestalt ist weg.** | Das Spiel lügt, man ist nicht allein | AmbientEvents („Silhouette“), HandLamp-Treffer als Auslöser |
| 2:30 | Kantine (Platz Ost) | Ein Radio auf dem Tresen. Jun Parks Stimme bestellt *„Einmal Ramen, scharf, wie gestern“*. Pause. Dann **dieselbe Bestellung noch einmal, Wort für Wort gleich**. | Kribbeln: hier stimmt etwas mit den Stimmen nicht (Vorbereitung der Wendung) | FieldRecorder-Schleife, Terminal „Bon 03:12“ |
| 3:15 | Krankenstation (Platz West) | Eine leere Trage, eine Blutspur zum Gullydeckel und Schleifspuren. Auf dem Terminal: *„Verlegung in Tunnel 7 genehmigt — Dr. L. Ilhan, 02:24“* | Grauen durch Spuren statt durch Gegner | Decals (Blut, Schleifspur), Terminal |
| 4:00 | Wandkauf am Platz | Die M9 hängt neben einem toten Wachmann. Das Nehmen ist das erste laute Geräusch. **In der Ferne antwortet ein Schrei.** | Gerüstet, aber man hat sich verraten | WallBuy, Noise-Ereignis, Schrei als Sfx aus Richtung Halle |
| 4:30 | Platz | **Erster Gegner:** Aus dem Gitter der Halle kriecht ein Crawler, langsam und mit gut sichtbarem Ausholen. Er ist allein und gut zu besiegen. | Erster Kampf als Ventil (Entlastung) | WaveManager Runde 1 mit 1 Crawler, Telegraph |
| 5:00 | Platz | Nach dem Kill geht **das gesamte Neon im Sektor aus** und schaltet sich Schild für Schild wieder ein, als ob etwas Großes Strom zieht. Danach Welle 1 mit 4–6 normalen Zombies. | Jetzt geht es richtig los | FlickerLight-Kette, WaveManager |
| 8:00 | Rolltor zur Halle | Das Tor kostet 1.000 Punkte. Dahinter liegt die liminale Halle mit Röhrenlicht und toten Röhren. Im Kontrollraum erzählen die Decals schon die Blutspur zum Lüftungsschacht und „NICHT REINGEHEN“. | Neugier stärker als die Angst | Door, Zonen, Decal-Story Kontrollraum |
| 10:00 | Halle → Tunnel | Funk von Dr. Ilhan: *„Der Trenner ist am Ende von Linie 7. Ich führe Sie.“* Die Stimme klingt **eine Spur zu ruhig**. | Vertrauen mit Haken | FieldRecorder, Übergang in den Linie-7-Abschnitt |

---

## Die kleine Story für Sektor 7 (Akt 1)

> **03:46 Uhr.** Das Netz von Sektor 7 vergibt seinen letzten freien Wartungsauftrag an das einzige Gerät, das es nicht steuern kann: das veraltete Implantat eines Technikers. Der Spieler fährt hinunter, um eine „überlastete Leitung“ zu trennen.
>
> Unten ist die Belegschaft nicht tot, sondern **synchron**. Die Körper folgen einem gemeinsamen Takt (Herzschlag, Lüfter, Licht), und das Netz spricht mit den Stimmen der Menschen, die es aufgezeichnet hat: Jun in der Kantine, Sanna an den Kapseln, Dr. Ilhan im Funk.
>
> Der Spieler kämpft sich über Platz, Halle und Tunnel zum Trenner und folgt dabei Dr. Ilhans Anweisungen. Die Hinweise auf dem Weg (Todeszeit 02:31, Bon von gestern, doppelte Belegung) zeigen nach und nach: **Die Ärztin war schon tot, als sie ihn rief.** Der Trenner trennt nicht das Netz vom Sektor. Er trennt die letzte Sperre zwischen dem Netz und dem einzigen Empfänger, der noch nach draußen gehen kann: dem Spieler.
>
> **Ende von Akt 1:** Der Spieler legt den Schalter um. Alle Lichter gehen aus, die Zombies bleiben stehen, und es ist still. Dann sagt im Implantat des Spielers, zum ersten Mal ohne Funkgerät, eine Stimme: *„Danke. Jetzt bringen Sie mich nach oben.“*

### Spätere Akte (nur Richtung)

- **Akt 2:** Der Weg nach oben. Andere Sektoren reagieren auf den Spieler wie auf einen Träger. Zombies „hören“ ihn, wenn die Stimme in ihm spricht (Spielmechanik: Lärm durch das Implantat). Lösung: Das alte Implantat lässt sich nur mit Gewalt entfernen.
- **Akt 3:** Entscheidung am Aufzug: den Sektor fluten und mit ihm untergehen, oder die Stimme nach oben tragen. Ein zweites Ende ist möglich, wenn man alle Aufnahmen von Dr. Ilhan gefunden hat: ihre echte letzte Nachricht, *„Lass mich nicht raus.“*

---

## Gruselmomente für später (Ideen-Pool)

1. **Puls-Klopfen:** Das Klopfen in den Wänden folgt der Herzschlag-BPM des Spielers. Bei wenig Leben klopft es schneller (Clutch-System anbinden).
2. **Die falsche Durchsage:** Die Lautsprecher sagen den Namen der Zone, in der der Spieler gerade steht.
3. **Zählfehler:** Ein Terminal zeigt „Anwesende Personen: 2“. Außer dem Spieler ist niemand zu sehen.
4. **Spiegelbewegung:** In der Kapselreihe öffnet sich eine Kapseltür, wenn der Spieler eine andere öffnet.
5. **Taschenlampe als Waffe und Fluch:** Manche Gegner (Blackout-Elite) erstarren im Lichtkegel, andere werden davon angezogen.
6. **Lichtkette:** Röhren gehen nacheinander auf den Spieler zu aus. Bevor die letzte über ihm erlischt, geht alles wieder an, und eine Röhre weiter steht ein Zombie.
7. **Stimme rückwärts:** Bei der dritten Wiederholung läuft Jun Parks Bestellung im Radio rückwärts und dann ohne Pause in Dr. Ilhans Stimme weiter.

## Regeln für den Grusel in NEON DEAD

- **Erst hören, dann sehen.** Jeder neue Gegnertyp kündigt sich zuerst über Geräusch und Spuren an, danach als Silhouette und erst zum Schluss im Kampf.
- **Licht ist Sicherheit, die man verlieren kann.** Akkus sind knapp, und Neon fällt bei großen Ereignissen aus.
- **Spuren statt Erklärungen.** Decals, Fundstücke und Uhrzeiten erzählen. Texte bleiben kurz, höchstens 3 Zeilen pro Terminal.
- **Entlastung einplanen.** Nach jeder Spitze folgen 30–60 s Ruhe: ein heller Raum, ein Automat, ein Funkspruch.
- **Das Spiel lügt nur einmal pro Mechanik.** Die verschwindende Gestalt funktioniert ein-, höchstens zweimal. Danach braucht es einen neuen Trick.

## Nächste Umsetzungsschritte (Vorschlag)

1. Aufzug-Einstieg bauen: Kasten am Platz Süd, Implantat-Boot im HUD, Funkspruch, Stopp mit den Schlägen aufs Dach.
2. Durchsage-Schleife (3D-Ton am Hotel) und die verschwindende Gestalt unter KAIZEN HOTEL.
3. Kantinenradio mit Jun Parks Bestellung in Schleife.
4. Runde 1 skripten: 1 Crawler, dann Neon-Ausfall, dann Welle.
