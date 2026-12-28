# NEON DEAD · Entwicklungsplan für den Horror-Umbau

[Aktueller Gesamtplan mit Grafik-Skills](Entwicklungsplan-aktuell.html#grafik) · [Markdown-Fassung](Entwicklungsplan-aktuell.md)

[Interaktiver Plan](Plan.html) · [Technische Bestandsaufnahme](Projektstand.md)

Stand 21.12.2026. Grundlage ist der eingefügte Plan „NEON DEAD – Horror-Umbau: Aufgaben & Prompts“. Die Nummern und Aufgabentexte bleiben erhalten. Die Befunde und Prüfungen sind der lokale Abgleich. Der Anhang bewahrt auch die früheren Annahmen. Er dient als Quelle, insbesondere ist Aufgabe 0.1 keine aktuelle Freigabe für einen Upload.

**Ziel** ist ein 3–5 Minuten langer spielbarer Abschnitt in Sektor 7. Vorschlag für die Route ist das Gittertor am Platz, dann der Wartungstunnel und der Übergang zur Halle am Serverraum. Zugang im Test ermöglichen, ohne den regulären Türpreis zu ändern. Zuerst 0.1 prüfen, dann in 3.3 die Ausgangswerte erfassen und 3.1 an einer Röhrengruppe umsetzen.

## Reihenfolge

### 01 · Fundament (0.1 · 0.2)

Sicherung, Projektstand, Route und Ausgangsmessung. Grobe Schätzung im Entwurf ist ein Abend.

### 02 · Tunnel und Atmosphäre (1.1–1.5 · 3.1–3.4)

Zonen und Werkzeuge prüfen. Lichtbudget vorab messen. Röhren, Hall, Luft und Taschenlampe zuerst im Tunnel abstimmen. Details dort ergänzen, wo sie den Blick führen. 3–5 Abende.

### 03 · Spielgefühl (2.1–2.5)

Die sechs Waffen im selben Gang vergleichen. Je Durchgang nur eine Eigenschaft verändern. 2 Abende.

### 04 · Angst und Entlastung (3.5–3.7)

Mit einem Kriecher beginnen. Director als Versuch mit dem Wellenmodus vergleichen. Blackout im langen Durchgang testen. 3–4 Abende.

### 05 · Ein Story-Moment (4.1–4.5)

Erst die Prämisse klären. Ein Geräusch, ein Fundstück und eine Konsequenz führen zum ersten Ziel. 2–3 Abende.

### 06 · Zehn Minuten beobachten (Spieltest)

Eine zweite Person spielt ohne Tipps. Schreckmoment oder freiwilliges Weiterspielen beobachten. Danach Ort, Story und nächste Handlung erklären lassen. Bei Unklarheit denselben Abschnitt verbessern.

### 07 · Sektor 7 ausbauen (Nach dem Test)

Erprobte Systeme auf die übrigen Zonen übertragen. Alle 8–10 Meter einen Blickfang oder ein Tonsignal prüfen. Bewusst stille Räume behalten.

### 08 · Langzeitmotivation (5.1–5.5)

Erst Wegwahl und Implantate, dann Risiko-Item. Weitere Sektoren nach dem ersten vollständigen Durchlauf. Boss zuletzt als spielbare Testarena.

Die Aufwandsschätzungen aus der Vorlage beziehen sich auf Abende von 2–3 Stunden. Sie sind keine Termine. Aufgabe 1.5 ist hier ausdrücklich dem ersten Korridor zugeordnet.

## Offene Entscheidungen

- **Spielkern** — Story-Erkundung mit Spannungsphasen als Variante testen. Bestehende Wellen erst nach einer Entscheidung ablösen.
- **Handlung** — Firmenlabor, Implantat-Update und immuner Techniker sind ein möglicher Ansatz. Die Klinik im Zonenplan bietet dafür einen Anknüpfungspunkt.
- **Steuerung** — F ist bereits die Interaktion. E aus dem Entwurf vor einer Umbelegung abgleichen.
- **Blackout** — Im normalen Durchlauf frühestens ab Minute 5. Für 5.3 klären, ob der Chip eine Ausnahme erlaubt.

## Arbeitsweise

Pro Durchgang eine Aufgabe mit stabiler Nummer. Vor Änderungen den Stand sichern. Funktionierende Systeme erhalten und Werte im Inspector einstellbar machen. Neue Assets einzeln auf kostenlose Nutzung und Lizenz prüfen, Herkunft in CREDITS.md festhalten. Unity- und Blender-Läufe bündeln. Nach einer Änderung zwei Minuten testen, Ergebnis und offene Punkte eintragen.

**Erster Umsetzungsschritt · Linie 7** · 3 offen · 20 teilweise · 6 vorhanden. „Vorhanden“ beschreibt den Dateibestand. Einzelne automatische Prüfungen ersetzen keinen Spieltest. [Testanleitung und Stand](Linie7.md). Änderungen in der HTML-Ansicht bleiben im jeweiligen Browser.

## 0 · Fundament

**Prüfziel** — Lokale Änderungen sichern und das Vorgehen für den Szenenneubau klären.

### 0.1 · Git und LFS · Vorhanden

Lokal gesichert in Commit d477b1f und einem geprüften ZIP mit 2.312 Dateien außerhalb des Projektordners. Keine Übertragung an GitHub.

- **Nächster Schritt** — Vor einem künftig gewünschten Upload LFS-Kontingent und Dateiauswahl kontrollieren.
- **Abnahme** — Lokale Sicherung ist nachvollziehbar. Remote-Stand und LFS sind separat geprüft, falls ein Upload gewünscht ist.

### 0.2 · Bestandsaufnahme · Vorhanden

Die Bestandsaufnahme beschreibt den Ausgangsstand. Zehn C#-Dateien für Tunnelbau, Spielablauf und Tests kamen hinzu.

- **Nächster Schritt** — Für die neuen Dateien das Protokoll zum ersten Durchlauf verwenden.
- **Abnahme** — Projektstand mit der geöffneten Szene abgleichen und offene Laufzeitfragen protokollieren.

## 1 · Welt und Details

**Prüfziel** — Du von jedem Punkt im Slice einen Screenshot machen kannst, der ohne Waffe im Bild nach einem bestimmten Ort aussieht.

### 1.1 · Sechs Zonen · Vorhanden

Die erste Strecke führt vom Gittertor durch den Wartungstunnel in die Halle. Kantine, Klinik und Wohnkapseln bleiben für spätere Abschnitte frei.

- **Nächster Schritt** — Leitwirkung des Schilds LINIE 7 beim ersten Spieltest beobachten.
- **Abnahme** — Alle sechs Container passen zum Zonenplan. Blickfang, Farbpalette und Geräusch sind pro Zone bestimmbar.

### 1.2 · Props aus Blender · Vorhanden

import_polyhaven.py, PropPipeline.cs, fünf Prefabs und die fünf Einträge in CREDITS.md sind vorhanden.

- **Nächster Schritt** — Einen vorhandenen Hocker als Referenz für Maßstab, Pivot, Material und Collider prüfen. Fehlende Props erst danach ergänzen.
- **Abnahme** — Alle fünf Objekte stehen korrekt auf dem Boden und lassen sich ohne doppelte Einträge neu verarbeiten.

### 1.3 · Decals und Spuren · Vorhanden

35 bisherige Decals wurden beibehalten, 12 weitere für Rost, Pfützen und eine Blutspur am Schacht ergänzt.

- **Nächster Schritt** — Sichtbarkeit aus Bewegung und nach einem kompletten Szenenneubau prüfen.
- **Abnahme** — Die 35 bisherigen Platzierungen bleiben erhalten. Die neue Spur ist ohne Text lesbar.

### 1.4 · Nebel und Luft · Teilweise

TunnelAir blendet auf ein dunkleres Nebelprofil. Fünf Staubquellen, drei Dampflecks und Tropfstellen sind angelegt.

- **Nächster Schritt** — GPU-Zeit in einer Windows-Messung mit identischer interner Auflösung bestimmen.
- **Abnahme** — Vorher und nachher bei gleicher Auflösung messen. Zusätzliche GPU-Zeit höchstens etwa 1,5 ms und klare Silhouetten.

### 1.5 · Kabel, Rohre und Kanten · Teilweise

Der Tunnel hat Rohre mit Schellen, Kabel mit Durchhang, Sockel und Träger. Feste Teile werden je Material zusammengeführt.

- **Nächster Schritt** — Abstände und Kanten prüfen. Modulare Rohrbögen und T-Stücke fehlen.
- **Abnahme** — Vergleichsbilder ohne Waffe zeigen einen erkennbaren Ort. Draw Calls und Kollisionen vor und nach dem Ausbau prüfen.

## 2 · Spielgefühl

**Prüfziel** — Alle sechs Waffen sind im Blindtest am Schussgefühl unterscheidbar. Schon das Schießen auf eine Wand macht Spaß.

### 2.1 · Treffer und Rückmeldung · Teilweise

Ein größerer roter Kopftreffer-Marker und ein eigener Ton ergänzen Trefferzonen und Blutreaktionen.

- **Nächster Schritt** — Kopftreffer und Kills beim Schrotgewehr vergleichen.
- **Abnahme** — Kopf, Körper, Gliedmaßen und tödliche Treffer sind auch im Stress unterscheidbar.

### 2.2 · Rückstoß · Teilweise

Waffenwerte steuern den ADS-Faktor und die Rückstellung. Standard ist 70 Prozent Rückstellung.

- **Nächster Schritt** — Alle sechs Waffen einzeln abstimmen. Migration in eigene Datenassets ist offen.
- **Abnahme** — Pro Waffe Einzel- und Dauerfeuer mit und ohne ADS vergleichen. Das Nachziehen bleibt kontrollierbar.

### 2.3 · Mündungsfeuer · Teilweise

Maximal zwei kurzzeitige Mündungslichter, 0,05 Sekunden, 6,5 oder 8 Meter, drei Größen und Rauch.

- **Nächster Schritt** — Varianten und Beleuchtung während Dauerfeuer kontrollieren.
- **Abnahme** — Die Umgebung wird kurz lesbar. Dauerfeuer hält das Lichtlimit ein und verschluckt keine anderen Effekte.

### 2.4 · Kamerawackeln · Teilweise

Im Pausenmenü schaltet K die Kamerabewegung zwischen 0, 50 und 100 Prozent. Die Auswahl wird lokal gespeichert.

- **Nächster Schritt** — Bei null auf Explosion und Treffer achten. Den Zielrückstoß separat beurteilen.
- **Abnahme** — Bei null bleibt die Kamera ruhig. Treffer sind weiterhin lesbar und die Explosionswirkung nimmt mit Entfernung ab.

### 2.5 · Bewegung und Nachladen · Teilweise

Vier Klangvarianten je Untergrund, Atem bei niedrigem Leben oder langem Sprint und ein eigener Verschlussklang bei leerer Waffe ergänzen das Bewegungssystem.

- **Nächster Schritt** — Glasflächen zuweisen und alle Materialien im Spiel abhören. Animation beim Magazinwechsel prüfen.
- **Abnahme** — Mit geschlossenen Augen sind Bodenwechsel hörbar. Beim Abbrechen oder Wechseln bleibt die Munition korrekt.

## 3 · Licht, Klang und Gegner

**Prüfziel** — Du im Slice mit ausgeschalteter Musik allein am Sound hörst, welcher Gegnertyp kommt und aus welcher Richtung.

### 3.1 · Schaltbare Neonröhren · Teilweise

FlickerLight hat vier Betriebsarten und eine separate Abschaltung für die Elite. Licht, Kegel, Staub, Leuchtmaterial und Brummen folgen dem Stromzustand.

- **Nächster Schritt** — Die fünf Tunnelröhren live prüfen. Varianten als eigenständige Prefabs ausarbeiten.
- **Abnahme** — Kurze und lange Röhren sowie Deckenpanel überstehen mehrere Schaltzyklen. Defekte Röhren bleiben nach Rückkehr des Stroms defekt.

### 3.2 · Taschenlampe · Teilweise

T oder linke Schultertaste schaltet den Lichtkegel mit unregelmäßiger Maske und Nachlauf. Zwei Akkus befinden sich an der rechten Tunnelwand.

- **Nächster Schritt** — Entladedauer prüfen. Weiche Zusatzschatten bleiben im Laptopprofil deaktiviert.
- **Abnahme** — Unter 20 % flackert sie, bei null geht sie aus. Ein Pickup stellt Licht wieder her. Türen bleiben bedienbar.

### 3.3 · Lichtbudget und Bake · Teilweise

Die Röhren sind schwächer eingestellt, tote Röhren bleiben aus. Die Messung im Editor liefert keine belastbare GPU-Zeit.

- **Nächster Schritt** — Lichtkosten, Bake und Probes in der Windows-Fassung prüfen.
- **Abnahme** — Bei höchstens etwa 4–6 sichtbaren Echtzeit-Schattenquellen bleiben Wege erkennbar. FPS und Framezeiten vor und nach dem Umbau liegen vor.

### 3.4 · Räumlicher Klang · Teilweise

Räumliche Schachtgeräusche, tiefer Grundton und Tunnelhall ergänzen die vorhandene Verdeckung.

- **Nächster Schritt** — Mixergruppen, Übergänge und Hörtest mit Kopfhörern stehen aus.
- **Abnahme** — Mit ausgeschalteter Musik sind Richtung, Distanz, Wand und Raumwechsel hörbar. Keine doppelten Geräusche nach einem Neustart.

### 3.5 · Gegnertypen · Teilweise

Schlurfer, Kriecher und Sprinter werden im Test getrennt eingesetzt. Vor dem Anlaufen warnen ein Kreischen oder ein metallisches Schachtgeräusch.

- **Nächster Schritt** — Schachtausstieg und Vorwarnung aus mehreren Richtungen prüfen.
- **Abnahme** — Typ und Richtung sind am Ton erkennbar. Sprinter warnen etwa eine Sekunde vor dem Angriff.

### 3.6 · Blackout-Elite · Teilweise

Der Cyber-Gegner dient als erste Elite mit Brummen, Vorwarnung und kaskadierendem Lichtausfall an den Tunnelröhren. Frühestens nach fünf Minuten.

- **Nächster Schritt** — Mit einem verlängerten Durchlauf Auftauchen, Erkennbarkeit und Rückkehr des Lichts prüfen.
- **Abnahme** — Im verlängerten Test bleiben Fluchtwege lesbar. Nach dem Tod kehrt der vorherige Lichtzustand zurück. Keine zweite Instanz.

### 3.7 · Spannungs-Director · Teilweise

H im Pausenmenü startet den alternativen Durchlauf. Schaden, Nähe und Kills steuern die Phasen. F3 zeigt die Intensität und aktive Phase.

- **Nächster Schritt** — Länge, Erholung, Sichtbarkeit der Spawns und Neustart im Wellenmodus testen.
- **Abnahme** — Ein Durchlauf zeigt alle drei Phasen. Sind alle Spawnpunkte sichtbar, wartet das System. Der bisherige Wellenmodus bleibt spielbar.

## 4 · Story und Erkundung

**Prüfziel** — Eine Testperson nach dem Slice in 2–3 Sätzen erzählen kann, was in Sektor7 passiert ist, ohne dass du es ihr erklärst.

### 4.1 · Story-Bibel · Vorhanden

Docs/Story.md enthält den Entwurf „Die letzte Stimme“ mit zwölf Zeitpunkten, sechs Figuren und sechs Schauplätzen.

- **Nächster Schritt** — Prämisse und Auflösung nach dem ersten Durchlauf beurteilen.
- **Abnahme** — Ein Fundstück im Tunnel und eines am Serverraum ergeben gemeinsam einen nachvollziehbaren Hinweis ohne vorzeitige Auflösung.

### 4.2 · Terminals · Teilweise

Drei Terminals mit F-Interaktion und Inhalten aus Datenassets. Gelesene Texte lassen sich im Pausenmenü mit J durchblättern.

- **Nächster Schritt** — Lesbarkeit, Reihenfolge und Gefahr während des Lesens prüfen. Scanlines und Kamerafahrt sind offen.
- **Abnahme** — Gegner bewegen sich beim Lesen weiter. Nach dem Schließen funktioniert die Steuerung und der gelesene Eintrag bleibt abrufbar.

### 4.3 · Audiologs · Teilweise

Ein Funkgerät enthält eine deutsche Testaufnahme mit sechs Untertiteln. Nach dem Aufnehmen mit F kann sie im Pausenmenü mit L erneut gespielt werden.

- **Nächster Schritt** — Sprachverständlichkeit prüfen. Die lokale Teststimme vor Veröffentlichung ersetzen.
- **Abnahme** — Laufen und Kämpfen bleiben möglich. Untertitel sind synchron und ein erneutes Abspielen erzeugt keine Überlagerung.

### 4.4 · Inszenierte Ereignisse · Teilweise

Ein Klopfen folgt der Annäherung an den Schacht. Beim Weitergehen fällt das Licht nacheinander aus.

- **Nächster Schritt** — Weitere Ereignisse und eine allgemeine Trigger-Komponente fehlen.
- **Abnahme** — Blickrichtung, Zeit und Wiederholung pro Auslöser prüfen. Alle fünf Beispiele funktionieren auch nach Neustart.

### 4.5 · Sektorziel · Teilweise

Die Reihenfolge ist Relais, Notstrom, Trenner und Halle. Tab ruft die aktuelle Aufgabe auf.

- **Nächster Schritt** — Die Route ohne Hilfestellung spielen lassen und die tatsächliche Dauer messen.
- **Abnahme** — Die Zielzeile verschwindet nach 5 s und ist abrufbar. Die Reihenfolge erlaubt keine Sackgasse.

## 5 · Progression

**Prüfziel** — Testpersonen nach dem ersten Durchlauf von selbst einen zweiten starten.

### 5.1 · Punkte und Türen · Teilweise

Score, Door, Zones, WallBuy und HUD bilden die bestehende Ökonomie ab.

- **Nächster Schritt** — Preise und Belohnungen abstimmen. Zwei Wege mit eigenen Story-Funden und sichtbaren Kosten erproben.
- **Abnahme** — Beide Wege lassen sich aus eigener Kraft finanzieren. Punkte werden pro Aktion einmal verbucht.

### 5.2 · Implantate und Waffen · Teilweise

Perks kennt TitanPlating, SpeedLoader, NeuroBoost und DoubleTap. PerkMachine verkauft Implantate.

- **Nächster Schritt** — Vier bis sechs Effekte mit drei bis vier Plätzen testen. Upgrade-Station für Schaden, Magazin und sichtbare Änderungen ergänzen.
- **Abnahme** — Slotlimit, Kaufabbruch, fehlende Credits und Waffenwechsel führen zu korrekten Werten.

### 5.3 · Risiko-Item · Offen

Der Übertakter ist ein Vorschlag. Abhängigkeiten sind Credits, Licht, Blackout und Director.

- **Nächster Schritt** — Für 30 s Schaden und Einnahmen verdoppeln. Ein bis zwei Funde je Durchlauf. Vorher klären, ob der Chip die Fünf-Minuten-Regel aufhebt.
- **Abnahme** — Nach Ablauf oder Tod enden alle Boni. Es entsteht keine zweite Elite und das Risiko ist vor Aktivierung erkennbar.

### 5.4 · Weitere Sektoren · Offen

In den Build-Einstellungen ist nur Sektor7 aktiv. Neustart und dauerhaftes Speichern müssen getrennt werden.

- **Nächster Schritt** — Erst nach erfolgreichem Sektor-7-Test Spieler, UI, Audio und Director dauerhaft laden. Sektoren additiv wechseln und Fortschritt als JSON sichern.
- **Abnahme** — Nach Aufzug und Neustart stimmen Waffen, Credits, Implantate, Logs und Ziele. Es gibt nur einen Spieler und ein HUD.

### 5.5 · Boss von Sektor 7 · Offen

Boss und Netz-Knoten bleiben offen, bis Story und Kernspiel geprüft sind.

- **Nächster Schritt** — Zuletzt eine Testarena mit Deckung und Lichtschaltern bauen. Drei Phasen nutzen bestehende Systeme. Erst nach Spieltest grafisch ausarbeiten.
- **Abnahme** — Jeder Angriff kündigt sich mindestens 0,7 s an. Alle drei Phasen lassen sich ohne Erklärung verstehen und erneut spielen.

## Spieltest und neue Ideen

| Datum | Aufgabe und Build | Was hat sich verbessert? | Wo stockt es? | Nächster Versuch |
|---|---|---|---|---|
| | | | | |

Neue Vorschläge zunächst unter einer eigenen Nummer sammeln. Ziel, betroffene Zone, Abhängigkeiten und beobachtbares Prüfkriterium ergänzen. Bestehende Nummern beibehalten.

---

## Anhang · Unveränderte Textvorlage

```text
NEON DEAD – Horror-Umbau: Aufgaben & Prompts
21. Dez. 2026
Ausgangslage
Das GitHub-Repo SnowBump2201/meinegoshooter ist leer: ein einziger Commit vom 13.12. mit einer README, die nur den Namen enthält. Kein Unity-Projekt, keine Skripte, keine Szene Sektor7. Was im Spiel schon existiert (4 Waffen, Gegner, Cyber-Zombie-Bake-Kette), kenne ich nur aus deinen Notizen, nicht aus Code.
Daraus folgt für dieses Dokument:
• Jeder Prompt lässt die Code-Session zuerst deinen echten Stand prüfen und auf vorhandenen Systemen aufbauen, statt blind Neues anzulegen.
• Render-Pipeline (Built-in, URP oder HDRP) und Unity-Version sind unbekannt. Davon hängen Decals, Nebel und Volumetrik ab. Die Prompts fragen das ab.
• Empfehlung vorab: Den lokalen Stand ins Repo pushen (Aufgabe 0.1). Dann kann ich oder eine Cloud-Session beim nächsten Mal echten Code lesen statt zu raten.
Kontext-Block für jede Code-Session
Diesen Block an den Anfang jeder neuen lokalen Session kopieren, danach den eigentlichen Aufgaben-Prompt:
Projekt: NEON DEAD, Unity-Ego-Shooter (Wellen-Zombies trifft Cyberpunk, Richtung: Horror mit Story, düster, liminal).
Projektpfad: C:\Users\<Benutzer>\Videos\Waschbär Escape\NEON DEAD
Hauptszene: Assets/NeonDead/Scenes/Sektor7
Blender 5.3.1 portable: C:\Users\<Benutzer>\Tools
Regeln:
- Nur kostenlose Assets mit klarer Lizenz (bevorzugt CC0: Poly Haven, ambientCG, Kenney, Quaternius). Lizenz jedes neuen Assets in Assets/NeonDead/CREDITS.md eintragen.
- Erst vorhandene Skripte, Prefabs und Szene lesen, dann auf bestehenden Systemen aufbauen. Nichts Funktionierendes ersetzen, ohne mich zu fragen.
- Neue Skripte nach Assets/NeonDead/Scripts/<Bereich>/, Werte als [SerializeField] oder ScriptableObject, damit ich im Inspector tunen kann.
- Am Ende: kurz auflisten, was geändert wurde, und wie ich es im Editor teste.
Empfohlene Reihenfolge
Nicht die fünf Phasen nacheinander über die ganze Map abarbeiten, sondern erst einen Abschnitt von Sektor7 (ca. 3–5 Minuten Spielzeit) komplett fertig machen: Welt, Licht, Sound, Game Feel, ein Gegnertyp, ein Story-Moment. Dieser Vertical Slice zeigt früh, ob sich der Horror überhaupt einstellt. Licht und Sound gehören dabei nach vorne, weil sie bei Horror mehr Atmosphäre liefern als jedes Prop.
1.  Fundament (1 Abend): 0.1 Git-Repo, 0.2 Bestandsaufnahme.
2.  Slice-Welt (3–5 Abende): 1.1 Zonen festlegen, 1.2 Prop-Pipeline, 1.3 Decals, 1.4 Nebel, dazu sofort 3.1 Neonröhren, 3.2 Taschenlampe, 3.3 Lichtbudget und 3.4 Sound-Grundlage.
3.  Game Feel (2 Abende): 2.1 bis 2.5. Schnell gemacht, macht jede Testrunde sofort besser.
4.  Gegner im Slice (3–4 Abende): 3.5 Gegnertypen, 3.6 Blackout-Elite, 3.7 Spannungs-Director.
5.  Story im Slice (2–3 Abende): 4.1 Story-Bibel, 4.2 Terminals, 4.3 Audiologs, 4.4 Scripted Events, 4.5 Sektor-Ziel.
6.  Playtest-Gate: Jemand anderes spielt den Slice 10 Minuten, du schaust nur zu. Erst wenn er sich gruselt oder weiterspielen will, geht es weiter.
7.  Ausrollen: Den Rest von Sektor7 mit denselben Werkzeugen füllen.
8.  Progression (Phase 5): 5.1 Punkte und Türen, 5.2 Upgrades, 5.3 Risiko-Item. Danach 5.4 weitere Sektoren, Boss (5.5) ganz zuletzt.
Die Abend-Angaben sind grobe Schätzungen für je 2–3 Stunden mit Code-Session, keine Messung.
Arbeitsweise mit den Code-Sessions
• Pro Session eine Aufgabe aus diesem Dokument. Große Sammel-Prompts erzeugen halbfertige Systeme.
• Vor jeder Session committen. Geht etwas schief, ist es ein git restore statt einer verlorenen Szene.
• Nach jeder Aufgabe 2 Minuten selbst spielen und eine Zeile ins Log schreiben: Was fühlt sich besser an, was nicht.
Aufgabe 0.1 – Projekt ins Repo
Richte Versionskontrolle für dieses Unity-Projekt ein und pushe es nach https://github.com/SnowBump2201/meinegoshooter (Branch main ist leer, nur README).
- Lege eine Unity-.gitignore an (Library/, Temp/, Obj/, Build/, Logs/, UserSettings/, *.csproj, *.sln ausschließen).
- Richte Git LFS ein für *.fbx, *.blend, *.png, *.jpg, *.tga, *.exr, *.hdr, *.wav, *.ogg, *.mp3, *.psd.
- Prüfe in Project Settings > Editor: Asset Serialization = Force Text, Version Control = Visible Meta Files.
- Prüfe vor dem ersten Commit die Gesamtgröße; GitHub-LFS-Gratis-Kontingent ist begrenzt. Melde mir, wenn es knapp wird.
- Keine Zugangsdaten oder API-Keys committen.
Aufgabe 0.2 – Bestandsaufnahme
Analysiere das Projekt, ohne etwas zu ändern, und schreibe das Ergebnis nach Assets/NeonDead/PROJECT_NOTES.md:
- Unity-Version, Render-Pipeline (Built-in/URP/HDRP), installierte Packages (Cinemachine, Input System, ProBuilder, Splines usw.).
- Alle Skripte unter Assets/NeonDead mit einem Satz Zweck. Wie sind Waffen, Gegner, Spieler, UI und Spawning gebaut?
- Szene Sektor7: Hierarchie grob, Anzahl und Art der Lichter (realtime/mixed/baked), ob Lightmaps gebacken sind, Post-Processing-Volumes, Fog-Einstellungen.
- Liste der Dinge, die für die Aufgaben Decals, volumetrischer Nebel, Kamerashake und Audio-Reverb fehlen oder schon da sind.
- Technische Schulden oder Bugs, die dir auffallen.
Phase 1: Welt dicht machen
Ziel: Kein Fleck der Map darf aussehen wie ein grauer Blockout. Faustregel: Alle 8–10 Meter gibt es etwas, das den Blick fängt (Licht, Prop-Gruppe, Decal, Geräusch). Jede Zone hat eine eigene Funktion, die man ohne Text versteht.
1.1 Zonen und Raumcharakter festlegen
Lies die Szene Sektor7 und schlage eine Aufteilung in 4–6 Zonen mit klarer Funktion vor (z. B. Wartungstunnel, Kantine, Serverraum, Krankenstation, Kontrollraum, Wohnkapseln). Für jede Zone: Funktion, Farbpalette der Lichter (max. 2 Neonfarben pro Zone), 5 typische Props, ein Blickfang, ein Geräusch.
Schreibe das als Tabelle nach Assets/NeonDead/Docs/Zonen.md und lege in der Szene leere GameObjects als Zonen-Container (Zone_Kantine usw.) an, damit spätere Props sortiert landen. Noch nichts platzieren.
1.2 Prop-Pipeline: Poly Haven → Blender → Unity
Baue eine wiederholbare Pipeline für kostenlose CC0-Props:
1. Ein Python-Skript für Blender 5.3.1 (C:\Users\<Benutzer>\Tools), das per Poly Haven API (https://api.polyhaven.com) ein Modell nach ID lädt (1k- oder 2k-Texturen), Maßstab auf Meter prüft, Ursprung auf den Boden setzt und als FBX mit eingebetteten Texturen nach Assets/NeonDead/Art/Props/<id>/ exportiert. Headless aufrufbar: blender -b -P import_polyhaven.py -- <asset_id>.
2. Ein Unity-Editor-Skript, das für jedes neue FBX in diesem Ordner Materialien für unsere Render-Pipeline anlegt und ein Prefab mit passendem Collider erzeugt.
3. Trage jedes Asset in CREDITS.md ein.
Teste mit 5 Props, die zu den Zonen aus Zonen.md passen (Kisten, Fässer, Stühle, Regale, Rohre). Wenn Poly Haven für etwas nichts hat, schlage Kenney oder Quaternius (beide CC0) vor.
1.3 Decals: Dreck, Blut, Schilder
Richte Decals für unsere Render-Pipeline ein (URP: Decal Renderer Feature + Decal Projector; HDRP: Decal Projector; Built-in: melde mir die Optionen).
- Lege 15–20 Decal-Prefabs an: Wasserflecken, Rost, Ruß, Blutspritzer, Schleifspuren, Graffiti, Warnschilder, Etagennummern, Firmenlogo (eigenes, fiktiv). Texturen von ambientCG oder Poly Haven (CC0), Schilder/Logos als einfache selbst gebaute Texturen.
- Ein Editor-Werkzeug: Decal-Prefab wählen, in der Scene View klicken, es wird an der Oberfläche ausgerichtet platziert, mit zufälliger Rotation und Größe ±20 %.
- Platziere als Test in einer Zone 30–40 Decals so, dass Geschichten entstehen (Blutspur, die in einen Lüftungsschacht führt; Schleifspuren vor einer verschlossenen Tür).
1.4 Nebel und Luft
Mach die Luft in Sektor7 sichtbar, ohne mehr als ca. 1,5 ms GPU-Zeit zu kosten:
- HDRP: Volumetric Fog im Volume plus Local Volumetric Fog in 2–3 Zonen.
- URP/Built-in: Höhennebel bzw. Distance Fog, dazu gefälschte Lichtkegel (additive Kegel-Meshes mit Fresnel-Shader) unter starken Lampen.
- Staubpartikel (langsam schwebend, nur im Lichtkegel sichtbar) als Prefab, das man unter Lampen setzt.
- Dampf aus 3–4 Rohren, Tropfwasser mit Pfützen (glänzendes Decal oder Planar Reflection, je nach Pipeline).
Alle Werte als Volume-Profile pro Zone, damit ich jede Zone anders einstellen kann.
1.5 Kleinteiligkeit: Kabel, Rohre, Kanten
Fülle leere Decken und Wände mit Technik:
- Ein Kabel-Werkzeug (Unity Splines Package, falls installiert, sonst einfaches Catenary-Mesh zwischen zwei Punkten mit Durchhang-Parameter).
- Modulare Rohr-, Lüftungs- und Kabelkanal-Teile aus Blender (gerade, Knick 90°, T-Stück, Ende), Rastermaß 1 m.
- Fußleisten, Türrahmen und Deckenpaneele, damit Wände nicht mehr glatt sind.
Teste in einem Korridor. Achte auf Static-Flags und Batching, damit die Draw Calls nicht explodieren.
Fertig, wenn: Du von jedem Punkt im Slice einen Screenshot machen kannst, der ohne Waffe im Bild nach einem bestimmten Ort aussieht.
Phase 2: Game Feel
Ziel: Jeder Schuss und jeder Treffer fühlt sich wuchtig an. Das ist der billigste Hebel im ganzen Plan, deshalb früh erledigen. Alle Werte pro Waffe in einem ScriptableObject, damit die 4 Waffen sich unterschiedlich anfühlen.
2.1 Hitmarker und Treffer-Feedback
Ergänze das vorhandene Waffensystem um Treffer-Feedback:
- Hitmarker im Fadenkreuz (4 kurze Striche, 0,15 s), anders bei Kopftreffer (größer, rot) und bei Kill (X, länger).
- Treffer-Sound (dumpfes Klatschen), Kopftreffer-Sound, Kill-Sound; leise und kurz, nicht arcadig. Quellen: freesound.org nur mit CC0-Filter oder Sonniss GDC Bundle.
- Gegner: Blut-Partikel am Trefferpunkt + Blut-Decal an der Wand dahinter (Raycast weiter), kurzes Zucken in der Animation oder Additive-Hit-Reaction.
- Schaden pro Trefferzone (Kopf, Körper, Gliedmaßen) über Collider-Tags, falls noch nicht vorhanden.
2.2 Rückstoss: Kamera und Waffe
Baue prozeduralen Rückstoss mit Feder-Dämpfung (Spring), getrennt für Kamera und Waffenmodell:
- Kamera: vertikaler Kick + zufälliger horizontaler Anteil, erholt sich zu ca. 70 % zurück (der Rest bleibt, Spieler muss gegenziehen).
- Waffenmodell: Kick nach hinten und oben, leichte Rotation, schnelle Rückfederung.
- Beim Zielen (ADS) Rückstoss um einstellbaren Faktor reduziert.
- Alle Werte im Waffen-ScriptableObject. Gib mir für jede der 4 Waffen Startwerte, die sich klar unterscheiden.
2.3 Mündungsfeuer mit Licht
Jeder Schuss erzeugt ein kurzes Punktlicht an der Mündung (ca. 0,05 s, warmes Orange, Reichweite 6–8 m, ohne Schatten), dazu ein Muzzle-Flash-Partikel mit 3 zufälligen Varianten und leichten Rauch nach Dauerfeuer.
Lichter aus einem Pool, maximal 2 gleichzeitig aktiv. In dunklen Zonen soll man beim Schießen kurz die Umgebung sehen; das ist ein Horror-Werkzeug, nicht nur Effekt.
2.4 Kamerashake
Richte ein Trauma-basiertes Kamerashake-System ein (Cinemachine Impulse, falls Cinemachine genutzt wird, sonst eigenes Perlin-Noise-Shake: Trauma 0–1, Shake = Trauma², klingt ab).
Auslöser: Schuss (sehr klein), Treffer am Spieler (mittel, dazu roter Vignette-Puls), Explosion in der Nähe (stark, nach Entfernung skaliert), Gegner-Landung/Schläge in der Nähe.
Eine Option im Menü, um Shake zu reduzieren (Barrierefreiheit).
2.5 Körpergefühl des Spielers
Verbessere das Spielergefühl:
- Weapon Sway (Waffe folgt Mausbewegung träge) und Head-/Weapon-Bob beim Laufen, stärker beim Sprinten.
- FOV-Zoom beim Zielen und leichtes FOV-Plus beim Sprinten.
- Schrittgeräusche nach Untergrund (Metall, Beton, Wasser, Glas) per Physic Material oder Tag, mit 4+ Varianten und Pitch-Zufall.
- Nachladen mit getrennten Sounds (Magazin raus, rein, Verschluss) und Animation, die einen Leerschuss-Zustand kennt.
- Leise Atem-Sounds bei Sprint-Erschöpfung und niedriger Gesundheit.
Fertig, wenn: Eine Testperson die 4 Waffen blind am Gefühl unterscheiden kann und das Schießen auf eine Wand allein schon Spaß macht.
Phase 3: Licht, Sound, Gegner
Ziel: Der Spieler hat Angst vor dem, was er hört und nicht sieht. Licht und Sound kommen dabei schon im Slice dran (siehe Reihenfolge), Gegner danach.
3.1 Flackernde Neonröhren
Baue eine NeonTube-Komponente für Leuchtröhren-Prefabs:
- Modi: stabil, flackernd (zufällige Aussetzer), sterbend (lange Pausen, kurzes Aufflackern), tot. Einstellbar per Inspector, mit Seed.
- Flackern synchron für Emission des Materials, das Light und ein 3D-Brummgeräusch (Brummen bricht bei Aussetzer ab, Klick beim Wiedereinschalten).
- Methode SetPower(bool) für spätere Events (Blackout-Gegner, Scripted Events).
- Erstelle 3 Varianten (kurz, lang, Deckenpanel) in 2–3 Neonfarben passend zu Zonen.md.
Wichtig: Lichter, die flackern oder ausgehen, müssen Realtime oder Mixed sein, gebackenes Licht kann man nicht ausschalten.
3.2 Taschenlampe
Baue eine Taschenlampe für den Spieler:
- Spot Light mit Cookie-Textur (unregelmäßiger Lichtkreis, selbst erzeugt), weiche Schatten, leicht träge der Kamera folgend.
- Akku-Mechanik: entlädt sich, wird schwächer und beginnt bei unter 20 % zu flackern; Batterien als Pickup. Werte tunebar, so dass Akku-Mangel selten, aber spürbar ist.
- Taste zum Ein/Aus mit Klick-Sound. Optional: Gegner bemerken den Spieler bei eingeschalteter Lampe aus größerer Entfernung.
3.3 Lichtbudget und Bake
Prüfe und ordne das Licht in Sektor7:
- Teile alle Lichter in zwei Gruppen: statisch (Baked, für Grundstimmung) und schaltbar (Realtime/Mixed, für Neonröhren mit Events, Taschenlampe, Mündungsfeuer).
- Maximal ca. 4–6 schattenwerfende Realtime-Lichter gleichzeitig sichtbar. Light Probes und Reflection Probes in jeder Zone.
- Grundhelligkeit insgesamt deutlich dunkler, aber nie komplett schwarz: der Spieler muss immer Umrisse sehen. Kontrast über Neon-Inseln statt über Gesamthelligkeit.
- Post-Processing: leichtes Filmkorn, Vignette, Chromatic Aberration minimal, Bloom für Neon, Color Grading leicht entsättigt mit kühlen Schatten.
Miss vorher und nachher die Framerate und berichte.
3.4 Räumlicher Sound
Baue das Audio-Fundament:
- Prüfe Steam Audio (kostenlos, Open Source von Valve) für Unity und richte es ein, falls kompatibel. Sonst: Audio Reverb Zones pro Raum + Raycast-Okklusion (Lowpass, wenn Wand zwischen Quelle und Spieler).
- Audio Mixer mit Gruppen: Ambience, SFX, Gegner, Stimme/Logs, Musik, mit Snapshots für "ruhig", "Gefahr", "Blackout".
- Ambience-Layer pro Zone: Grundbrummen, Lüftung, entferntes Metallknarzen, Tropfen. Zufällige One-Shots (Klopfen in Rohren, ferne Schritte, Schrei) im 3D-Raum um den Spieler, nie direkt sichtbar.
- Alle 3D-Sounds mit sinnvollem Rolloff (Logarithmic, Max Distance passend).
Quellen: freesound.org mit CC0-Filter, Sonniss GDC Bundles. In CREDITS.md eintragen.
3.5 Gegnertypen
Lies das vorhandene Gegner-System und erweitere es auf 3 klar unterscheidbare Typen (gemeinsame Basisklasse, Werte als ScriptableObject):
1. Schlurfer: langsam, viel Leben, in Gruppen, stöhnt. Grundgegner.
2. Sprinter: wenig Leben, sehr schnell, kreischt vor dem Angriff (Audio-Warnung ca. 1 s vorher), greift aus Seitenwegen an.
3. Kriecher: kommt aus Lüftungsschächten/Decke, klein, schwer zu treffen, Geräusch im Schacht kündigt ihn an.
Jeder Typ braucht eine eigene Silhouette, einen eigenen Sound und eine Animation, die man in 0,5 s erkennt. Nutze den gebackenen Cyber-Zombie als Basis, Varianten per Material/Anbauteile. Animationen: Mixamo (kostenlos, Adobe-Konto) oder vorhandene.
3.6 Elite: Der Blackout
Baue einen Elite-Gegner "Blackout" (eigener Name möglich):
- Schaltet beim Betreten einer Zone alle NeonTube-Lichter im Radius von ca. 15 m aus (Kaskade mit 0,1 s Abstand und elektrischem Knistern), Lichter gehen erst nach seinem Tod wieder an.
- Ist im Dunkeln nur durch eigene schwache Leuchtpunkte (Augen/Implantate) und ein tiefes Brummen sichtbar; Taschenlampe und Mündungsfeuer sind die Gegenmittel.
- Max. 1 gleichzeitig, erscheint nicht vor Minute 5 eines Durchlaufs.
- Ankündigung: 3 s vorher flackern alle Lichter im Bereich gleichzeitig.
3.7 Spannungs-Director
Baue einen einfachen Spannungs-Director, der das Spawning steuert (Prinzip wie der AI Director aus Left 4 Dead):
- Misst Intensität (Schaden genommen, Gegner in der Nähe, Kills pro Minute).
- Phasen: Aufbau (wenige Gegner, viel Ambience) → Höhepunkt (Welle) → Erholung (30–60 s fast nichts, nur Geräusche) → von vorn.
- Spawnt nie im Sichtfeld des Spielers, bevorzugt hinter ihm oder in Schächten.
- In der Erholungsphase löst er gezielt Schreck-Sounds aus statt Gegner.
Debug-Anzeige (Taste F3) mit aktueller Phase und Intensität.
Fertig, wenn: Du im Slice mit ausgeschalteter Musik allein am Sound hörst, welcher Gegnertyp kommt und aus welcher Richtung.
Phase 4: Story per Umgebung
Ziel: Der Spieler rekonstruiert selbst, was in Sektor7 passiert ist. Keine Zwischensequenzen, keine Textwände: kurze Fundstücke, die sich gegenseitig ergänzen. Zuerst die Story festlegen, dann die Systeme bauen, sonst entstehen leere Hüllen.
4.1 Story-Bibel (Schreibaufgabe, kein Code)
Das kannst du auch hier im Projekt mit mir machen. Ein Vorschlag als Ausgangspunkt, frei verwerfbar: Sektor7 ist ein Firmenlabor, das Nervenimplantate testet; ein Update hat die Implantate der Belegschaft übernommen; der Spieler ist ein Techniker mit einem älteren, nicht vernetzten Implantat und deshalb immun. Das erklärt Cyber-Zombies, Blackout (das Netz kontrolliert das Licht) und gibt ein Ziel (Netz abschalten).
Hilf mir, eine Story-Bibel für NEON DEAD zu schreiben, Datei Assets/NeonDead/Docs/Story.md:
- Prämisse in 3 Sätzen, Was ist passiert, wer ist der Spieler, was will er.
- Zeitleiste der letzten 72 Stunden vor Spielbeginn (10–15 Ereignisse).
- 5–6 Figuren der Belegschaft mit Name, Rolle, Schicksal, Ort ihrer Leiche oder ihres letzten Logs.
- Pro Zone aus Zonen.md: was dort geschah und welche 2–3 Fundstücke es erzählen.
- Eine Wendung, die erst im letzten Drittel klar wird.
4.2 Terminals
Baue ein Terminal-System:
- Interagieren (Taste E) öffnet einen Bildschirm in World Space (Spieler bleibt in der Welt, Kamera fährt leicht heran, Gegner laufen weiter, das ist Absicht).
- Inhalte als ScriptableObject: E-Mails, Protokolle, Kamera-Logs, mit Absender, Datum, Text. Retro-Terminal-Look mit Scanlines und Tipp-Effekt.
- Manche Terminals können Aktionen auslösen (Tür öffnen, Licht in Zone an, Code anzeigen).
- Gelesene Einträge werden in einem Log im Pausemenü gesammelt.
Lege 3 Beispiel-Terminals mit Platzhaltertexten aus Story.md an.
4.3 Audiologs
Baue Audiologs als Pickups:
- Aufheben startet die Wiedergabe, der Spieler kann weiterlaufen und kämpfen; Untertitel unten (Name + Text, zeitgesteuert).
- Daten als ScriptableObject (Clip, Sprecher, Untertitel mit Zeitstempeln).
- Bis echte Aufnahmen da sind: Platzhalter mit Windows-TTS oder eigener Stimme, verzerrt durch einen Funk-Filter im Audio Mixer.
- Erscheinen im Log des Pausemenüs und können dort erneut abgespielt werden.
4.4 Scripted Events
Baue ein Trigger-System für einmalige Schreckmomente:
- ScareTrigger-Komponente (Box-Collider): löst beim Betreten eine Liste von Aktionen aus, mit Verzögerung, Bedingung (nur wenn Spieler in eine Richtung schaut, nur ab Minute X) und einmalig/wiederholbar.
- Aktionsbausteine: Licht/Zone aus und an, Sound an Position abspielen, Tür zuschlagen, Objekt fallen lassen (Physik-Impuls), Silhouette kurz zeigen und verschwinden lassen, wenn der Spieler hinschaut, Gegner spawnen.
- Baue 5 Beispiel-Events im Slice: eine Tür hinter dem Spieler schlägt zu; Lichter gehen im Korridor nacheinander auf den Spieler zu aus; eine Figur steht am Korridorende und ist weg, wenn das Licht wieder angeht; Klopfen im Lüftungsschacht folgt dem Spieler; ein Terminal schaltet sich von selbst ein und zeigt seinen Namen.
4.5 Ziel pro Sektor
Baue ein schlankes Ziel-System:
- Pro Sektor 1 Hauptziel in 2–4 Schritten (z. B. Strom wiederherstellen → Zugangskarte finden → Serverraum öffnen → Netz-Knoten zerstören).
- Anzeige minimal: aktuelles Ziel eine Zeile oben links, blendet nach 5 s aus, erscheint wieder per Taste.
- Schritte als ScriptableObject, Abschluss per Event aus Terminals, Triggern oder Pickups.
- Kein Wegpunkt-Marker; die Umgebung (Licht, Schilder, Decals) führt den Spieler.
Fertig, wenn: Eine Testperson nach dem Slice in 2–3 Sätzen erzählen kann, was in Sektor7 passiert ist, ohne dass du es ihr erklärst.
Phase 5: Sog und Progression
Ziel: Der Spieler will noch eine Runde und noch eine Tür. Diese Phase erst angehen, wenn der Slice sich gut anfühlt; Progression macht ein langweiliges Spiel nicht spannend, nur länger.
5.1 Punkte und Türen freikaufen
Baue ein Credits-System (im Spiel z. B. "Creds"):
- Punkte für Treffer, Kills, Kopfschüsse, Nahkampf-Kills; Werte als ScriptableObject. Kleine Zahlen-Popups dezent, nicht arcadig.
- Kaufbare Türen/Absperrungen mit Preis-Anzeige an der Tür (Terminal-Stil), Öffnen mit Taste, Animation + Sound.
- Wandkäufe für Waffen und Munition an festen Terminals.
- Türpreise so verteilen, dass der Spieler zwischen 2 Wegen wählen muss; jeder Weg führt zu anderen Story-Fundstücken.
5.2 Upgrades als Implantate
Baue ein Upgrade-System, das zum Cyberpunk-Thema passt: "Implantate" an einer Implantat-Station gegen Creds:
- 4–6 Implantate mit klarem Effekt (schnelleres Nachladen, mehr Leben, Taschenlampen-Akku, Sprint-Ausdauer, Gegner durch Wände kurz hören, Nahkampf-Schock).
- Maximal 3–4 gleichzeitig, damit Entscheidungen nötig sind.
- Waffen-Upgrade-Station: Waffe für viele Creds verbessern (Schaden, Magazin, neues Aussehen mit Neon-Emission).
- Alles als ScriptableObjects, damit ich neue Implantate ohne Code anlegen kann.
5.3 Risiko-Item
Baue ein Risiko-Item, z. B. einen "Übertakter-Chip":
- Aktivierbar für 30 s: doppelter Schaden und Creds.
- Kosten: Alle Lichter im Umkreis flackern, der Director wird in die Höhepunkt-Phase gezwungen, ein Blackout-Elite kann sofort erscheinen.
- Selten zu finden (1–2 pro Durchlauf), kein Kauf möglich.
Ziel: eine Entscheidung, bei der der Spieler kurz zögert.
5.4 Mehrere Sektoren
Bereite das Projekt auf mehrere Sektoren vor:
- Additives Scene Loading: eine Persistent-Szene (Spieler, UI, Audio, Director) + Sektor-Szenen.
- Übergang per Aufzug oder Schleuse mit kurzer Ladezeit, die als Spielmoment getarnt ist (Aufzug ruckelt, Licht flackert, Audiolog läuft).
- Speichern beim Sektor-Wechsel: Creds, Waffen, Implantate, gelesene Logs, Story-Fortschritt (JSON in Application.persistentDataPath).
- Sektor-Daten (Name, Ziel-Schritte, Gegner-Mischung, Director-Werte) als ScriptableObject.
5.5 Boss
Entwirf und baue einen Boss für das Ende von Sektor7 (Story-Bibel beachten, z. B. ein Netz-Knoten, der Zombies steuert):
- 3 Phasen mit je einer neuen Mechanik, Arena mit schaltbaren Lichtern und Deckung.
- Lesbare Angriffe: jede Attacke hat eine Ankündigung (Licht, Sound, Animation) von mind. 0,7 s.
- Nutze vorhandene Systeme (Blackout-Licht, Director, Scripted Events) statt neuer Speziallösungen.
- Erst Blockout-Version mit Platzhalter-Grafik, ich teste, dann Feinschliff.
Fertig, wenn: Testpersonen nach dem ersten Durchlauf von selbst einen zweiten starten.
Kritische Punkte
• Horror und Wellen-Loop beissen sich. Horror lebt von Stille, Ungewissheit und wenigen Gegnern. Wellen mit Punkten liefern Dauerdruck und Routine; nach der dritten Welle ist nichts mehr unheimlich. Entscheide bewusst, was der Kern ist. Mein Vorschlag: Story-Erkundung mit Director-gesteuerten Spitzen (3.7) als Kern, Punkte und Türen als Belohnung, keine starren Wellen-Nummern.
• Breite vor Tiefe ist die häufigste Falle. Mehrere Sektoren und ein Boss, bevor 5 Minuten Spielzeit wirklich gut sind, führen zu genau dem Problem aus dem letzten Test: viel Fläche, wenig Inhalt. Deshalb der Slice.
• Licht und Performance. Viele schaltbare Realtime-Lichter mit Schatten fressen Leistung. Nur die Lichter schaltbar machen, die ein Event wirklich braucht; den Rest backen.
• Mehr Props ist nicht gleich dichter. Dichte entsteht durch Kontrast und Komposition: ein gut ausgeleuchteter, vollgestellter Raum neben einem fast leeren, dunklen Korridor wirkt stärker als gleichmäßig verteilter Kram überall.
• Lizenzen. Poly Haven, ambientCG, Kenney und Quaternius sind CC0. Bei freesound.org hat jede Datei eine eigene Lizenz; nur CC0 oder mit Namensnennung in CREDITS.md. Mixamo ist kostenlos, aber kein CC0; für Spiele nach Adobe-Bedingungen nutzbar.
• Versionskontrolle. Ohne Git ist jede Code-Session ein Risiko für die Szene, und ich kann deinen Code von unterwegs nicht lesen. Aufgabe 0.1 zuerst.
```
