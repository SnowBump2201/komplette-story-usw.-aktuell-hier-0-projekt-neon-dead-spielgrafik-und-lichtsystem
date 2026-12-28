# NEON DEAD · Einbauplan Phase 19 und 20

Stand 28.12.2026. Ergänzt den Plan „Lebendige Welt, Waffen & neue Mechaniken“ (14.1–18.2) und `Planung/Entwicklungsplan-aktuell.md`.

**Entscheidung:** Die bisherige Story bleibt (Wartungstechniker, Netz, Dr. Ilhan, Sektor 7, drei Enden). Aus dem Kael-Konzept kommen nur Mechaniken und Motive, die dazu passen.

**Grundlage:** `Entwicklungsstand.md` vom 28.12.2026. Der Code selbst wurde nicht gelesen. Jede Aufgabe beginnt deshalb mit einem Blick in den vorhandenen Code.

**Schon gebaut, aber nicht von Hand gespielt:** Akt 2, Rückweg und Akt 3 mit allen drei Enden (S2 bis S4), dazu S5 mit Schleichen, fünf Verstecken, Puls-Klopfen, falscher Durchsage und Zonenklang.

## Was übernommen wird

| Idee aus dem Kael-Konzept | Wird im Spiel zu | Aufgabe |
|---|---|---|
| Suchen, Geräusche, Dunkelheit | Gegner verlieren dich und suchen glaubwürdig | 19.1 |
| Infizierte greifen Kael nicht immer an | Synchrone halten dich für einen von ihnen | 19.2 |
| Infizierte Person, noch bei Bewusstsein | Eine Szene in der Klinik mit später Folge | 19.3 |
| Safehouse mit Ausbau | Der Container-Ruheraum wird dein Unterschlupf | 20.1, 20.2 |
| Händler | Ein Mensch hinter einer Klappe, der tauscht | 20.3 |
| Cyberimplantate mit Nachteil | Zwei Module, die das Netz mithören lassen | 20.4 |
| Lyras Stimme als Lockmittel | Schon da: die falsche Ilhan | Akt 2 (S2) |
| Gestörte Wahrnehmung | Schon da: Wahrnehmungsstörungen nach Eigentakt | – |
| Bossgegner | Der Zähler | 18.1 |

## Was draußen bleibt

- **Kael, Lyra, NEXUS, EREBUS, NOVA-9:** zweite Story neben der ersten.
- **Fünf Bezirke, Fraktionen, Bandenverstecke:** Umfang für ein eigenes Spiel.
- **Erfahrungspunkte, Questtypen, Questlog:** Der Sektor würde zur Aufgabenliste.
- **Hacking, Parkour, Klettern:** Hacking war schon im zweiten Plan gestrichen.
- **Dialogmenüs:** Entscheidungen fallen durch Handeln, wie beim Läufer (16.3).

## Reihenfolge

1. Die Story einmal von Hand durchspielen, vom Aufzug bis zu einem Ende. Automatisch geprüft ist sie, gespielt noch nicht.
2. 19.1, dann 19.2. Beide brauchen kaum neue Modelle.
3. 19.3.
4. 20.1, 20.2, 20.3, 20.4: Safehouse und Händler.
5. Danach spielen und mindestens eine Sache streichen.

## Regeln für jede Aufgabe (mit in den Prompt kopieren)

```
REGELN
- Zuerst git status. Liegt Fremdes uncommittet herum: stoppen und mich fragen. Danach
  eigener Branch. Eine Aufgabe pro Sitzung. Nichts pushen.
- Erst den vorhandenen Code lesen und nutzen. Weicht der Prompt ab, gilt der Code. Sag
  mir das dann.
- Kanon: Assets/NeonDead/Docs/Story.md und Story_Ausbau.md. Das Netz siezt, zögert nie.
  Menschen duzen, atmen, brechen ab. Kein Mensch ohne Grund, warum das Netz ihn nicht hat.
  Höchstens zwei Menschen gleichzeitig.
- Nur Story-Modus. Der Wellenmodus verhält sich exakt wie vorher.
- Szene nur über die Builder ändern, nie nur von Hand.
- Neue ItemType-Werte nur ans Ende. Zustände über StoryDirector.SetFlag speichern. Reicht
  das nicht, SaveSystem mit Versionsnummer erweitern; alte Spielstände müssen laden.
- Keine neuen Lichter mit Schatten, kein Speichermüll pro Frame. Assets nur kostenlos,
  bevorzugt CC0, mit Link in CREDITS.md. auftrag.txt und Fernsteuerung.cs nicht löschen.
- Vor dem Code /unity:using-unity aufrufen.
AM ENDE: Kompilieren, LevelCheck, FindCheck, SaveRoundTripCheck, -benchmark mit Kampf
vorher und nachher. Auf Deutsch sagen: was geändert ist, wie ich es teste, was du NICHT
geprüft hast.
```

# Phase 19: Gegner und Entscheidungen

### 19.1 Gegner, die suchen

```
AUFGABE 19.1: Gegner verlieren den Spieler, suchen ihn und geben irgendwann auf.
Seit S5 vorhanden, nicht neu bauen: geducktes Schleichen mit Sichtweite je nach Licht, Lärm
lockt zur Lärmquelle, fünf Verstecke. Offen ist vor allem: Wer schon jagt, verliert dich
nicht. Punkt 3 und 4 deshalb nur prüfen und ergänzen.
Zeig mir zuerst, welche Zustände Zombie und EnemyBase schon haben und was Noise und die
Sicht heute können. Ergänze nur, was fehlt.

1. Ablauf: Verdacht -> hingehen -> Verfolgen -> Kontakt verloren -> Suchen -> zurück.
2. Suchen: zum letzten bekannten Ort, dort 2 bis 3 erreichbare Punkte in der Nähe prüfen,
   nach 12 bis 20 s aufgeben. Der Gegner kennt deinen echten Ort dabei NICHT.
3. Lautstärke staffeln: Ducken leise, Gehen mittel, Sprinten laut, Schuss sehr laut.
4. Dunkelheit verkürzt die Sichtweite. Eingeschaltete Handlampe hebt das auf.
5. Glas an 4 bis 6 Stellen: Drauftreten ist laut. Vorher sichtbar, damit es fair ist.
6. Jeder Zustand hat eine erkennbare Haltung oder einen Laut.
7. Werte in ein ScriptableObject. Prüfungen gestaffelt, nicht jeder Gegner in jedem Frame.
Fertig, wenn: Du kannst einen Gegner abhängen, dich ducken und zusehen, wie er am falschen
Ort sucht.
```

### 19.2 Sie erkennen dich

```
AUFGABE 19.2: Je weiter der Eigentakt sich dem Netz angleicht, desto eher halten Gegner
den Spieler für einen von ihnen. Schutz und Drohung zugleich.
Begründung im Kanon: Das alte Implantat hört mit, der Puls gleicht sich dem Netz an.

1. Nur in der Stufe Synchron: Manche Gegner bleiben auf Sicht stehen, drehen den Kopf und
   lassen dich vorbei. Entscheidung einmal pro Gegner und Begegnung, kein Dauerwürfeln.
2. Der Schutz bricht sofort bei Sprint, Schuss, Rempeln oder Handlampe ins Gesicht. Dann
   greifen alle in der Nähe an.
3. Preis: In dieser Stufe laufen die vorhandenen Wahrnehmungsstörungen weiter. Der
   Stabilisator holt dich zurück und nimmt dir den Schutz.
4. Keine HUD-Anzeige und kein Tutorial. Hinweis nur über ihre Haltung und den Takt.
5. Genau einmal im Spiel macht eine Gruppe dir Platz und geht dann im Gleichschritt mit.
6. Kein Freifahrtschein: zeitlich begrenzen, Story-Gegner ausnehmen.
Fertig, wenn: Eine Testperson bleibt absichtlich im Dunkeln und fühlt sich schlecht dabei.
```

### 19.3 „Ich bin noch ich“

```
AUFGABE 19.3: Eine Szene in der Klinik. Jemand ist fast synchron, aber noch bei
Bewusstsein. Die Folge kommt erst viel später.
Keine bestehende Figur verbrauchen. Name und Text an Story_Ausbau.md anpassen.

1. Die Person sitzt am Boden und hält mit einer Hand die andere fest, die im Takt zuckt.
   Sie duzt, atmet und verliert mitten im Satz den Faden. Zwischendrin ein glatter Satz,
   der siezt. Danach erschrickt sie selbst.
2. Ausgänge ohne Menü:
   - Stabilisator geben (F): Du hast dann einen weniger.
   - Weggehen.
   - Schießen.
   - Tür von außen verriegeln.
3. Folgen frühestens im nächsten Akt:
   - Geholfen: Sie sitzt im Unterschlupf und warnt dich einmal vor einem Satz des Netzes.
   - Weggegangen: Du triffst sie als Festgefahrene (16.2) wieder.
   - Geschossen: Ihr letzter Satz kommt später aus einem Lautsprecher.
   - Verriegelt: Beim Rückweg ist die Tür von innen offen.
4. Keine Einblendung „Diese Entscheidung hat Folgen“. Kein Ausgang ist der richtige.
5. Speichern und Laden vor, während und nach der Szene prüfen.
Fertig, wenn: Alle vier Folgen erscheinen auch nach dem Laden.
```

# Phase 20: Unterschlupf und Händler

**Leitgedanke:** Der Unterschlupf ist der einzige Ort, an dem du etwas aufbaust. Genau deshalb tut es weh, wenn das Netz ihn irgendwann kennt.

### 20.1 Der Unterschlupf

```
AUFGABE 20.1: Den vorhandenen Container-Ruheraum zum Unterschlupf machen.
Bekannt aus dem Szenenbau: Container bei (-4,7 / -13,5) mit Lagerkiste, Liege und
Speicherterminal. Den zweiten Ruheraum (Nische Korridor C) unverändert lassen.

1. RestRoom und RestRoomBuilder erweitern, kein zweites System daneben bauen.
2. Feste Plätze vorsehen: Werkbank, Generator, Medizinplatz, Funkgerät, Sitzplatz für eine
   gerettete Person, Klappe für den Händler. Erst leer, aber als Lücke erkennbar.
   Reicht der Platz nicht, zeig mir einen Vorschlag für den Anbau, bevor du baust.
3. Anfangs kalt, dunkel, tropfend. Er soll sich verdient anfühlen, nicht geschenkt.
4. Innen gibt es keine Gegner und keine Schreckmomente, bis 20.2 Punkt 5.
5. LevelCheck um die neuen Freihalteboxen erweitern.
Fertig, wenn: Du freiwillig zurückgehst, ohne dass ein Ziel dich schickt.
```

### 20.2 Ausbau

```
AUFGABE 20.2: Vier Ausbauten mit den vorhandenen vier Materialien (Metall, Holz, Plastik,
Elektro). Jeder Ausbau ist zu sehen UND zu hören.

| Ausbau | Nutzen | Sichtbar |
| Generator | Strom für alles andere, lädt den Akku | Warmes Licht, Brummen |
| Werkbank | Vorhandene Werkbank-Rezepte am Ort | Werkzeug, Späne |
| Medizinplatz | Eine Spritze pro Besuch, wenn Material da ist | Saubere Liege, Lampe |
| Funkgerät | Echte Aufnahmen noch einmal anhören | Rauschen, Skala |

1. Preise als ScriptableObject. Mit der Behälter-Simulation prüfen, dass normales Spielen
   für zwei bis drei Ausbauten bis Ende Akt 2 reicht, nicht für alle.
2. Der Generator ist laut. Läuft er, wird es draußen gefährlicher. Du kannst ihn abstellen.
3. Bauen dauert wenige Sekunden, F halten, abbrechbar ohne Verlust.
4. Funkgerät: spielt echte Menschen. Einmal ist zwischen den Aufnahmen eine zu glatte.
5. Genau einmal in Akt 3 war jemand da: Nichts fehlt, alles ist aufgeräumt, das Bett ist
   gemacht. Kein Angriff, kein Ton.
6. Gebaute Teile, Generatorzustand und Lagerinhalt speichern.
Fertig, wenn: Zwei Spielstände sehen an Bildern des Raums verschieden aus.
```

### 20.3 Der Händler hinter der Klappe

Der alte Plan hatte Handel gestrichen, weil „ein Händler der Welt die Bedrohung nimmt“. Der Einwand stimmt für einen freundlichen Laden. Diese Fassung dreht ihn um: Der Händler hat mehr Angst als du.

```
AUFGABE 20.3: Ein Mensch, der durch eine Klappe in der Wand tauscht. Du siehst nie sein
ganzes Gesicht.
Warum das Netz ihn nicht hat: Er hat sich das Implantat herausgeschnitten. Name und Text an
Story_Ausbau.md anpassen, keine bestehende Figur verbrauchen, vom Läufer (16.3) und der
Stimme hinter der Tür (16.4) unterscheidbar halten.

1. Kein Geld. Er tauscht Material gegen Dinge: höchstens drei Angebote pro Besuch, je
   einmal. Eins davon ist etwas, das man sonst selten findet.
2. Bedienung ohne Ladenmenü: Die Angebote liegen auf der Klappe. Ansehen zeigt den Preis,
   F tauscht. Vorhandenes HUD.Caption und Materialtasche nutzen.
3. Er duzt, flüstert, verzählt sich. Pro Besuch ein neuer Satz, dann Stille.
4. Er prüft dich: Ist dein Eigentakt zu hoch, bleibt die Klappe zu. „Du klingst wie die.“
   Ein Gegner in der Nähe oder ein Schuss schließt sie ebenfalls.
5. Er verkauft dir einmal eine Information statt eines Gegenstands: einen Hinweis auf eine
   der drei echten Ilhan-Aufnahmen. Der Hinweis stimmt immer.
6. Spät in Akt 3 öffnet die Klappe sofort. Die Angebote sind besser und kosten nichts. Er
   siezt dich. Wer annimmt, bekommt die Ware, und der Eigentakt steigt.
7. Nichts Spielentscheidendes gibt es nur bei ihm. Wer ihn nie findet, kommt auch durch.
8. Angebote, Käufe und Besuchszahl speichern. Laden darf Angebote nicht neu würfeln.
Fertig, wenn: Eine Testperson merkt bei Punkt 6 an der Anrede, dass etwas nicht stimmt.
```

### 20.4 Zwei Module fürs Implantat

```
AUFGABE 20.4: Zwei Module, die das alte Implantat erweitern. Mehr nicht.
Prüfe zuerst Perks.cs und PerkMachine.cs. Die Automaten des Wellenmodus bleiben, wie sie sind.

1. Sensor (optisch): Taste halten zeigt für 2 s Gegner und Material in der Nähe.
   Preis: Eigentakt steigt pro Nutzung. In Stufe Synchron zeigt er einmal jemanden, der
   nicht da ist.
2. Reflex: Beim Zielen läuft die Zeit 1,5 s langsamer, mit langer Pause danach.
   Preis: Danach ist das Gehör kurz dumpf.
3. Es passt immer nur eins. Einbau am Medizinplatz im Unterschlupf (20.2), wechselbar.
4. Fundorte über die Builder: ein Modul in der Klinik, eins beim Händler oder im Tunnel.
5. Ende „Offline“: Mit dem Implantat fällt auch das Modul aus, in derselben Reihenfolge wie
   das HUD.
6. Sensor ohne Zusatzkamera und ohne neuen Bildschirmpass. GPU vorher und nachher messen.
Fertig, wenn: Du überlegst, ob du es benutzt.
```

## Risiken

- **Zu viel Sicherheit:** Unterschlupf, Händler und Schutz durch den Eigentakt nehmen Druck raus. Sinkt die Spannung im Test, zuerst Angebote und Heilung kürzen.
- **Materialhaushalt:** Ausbau, Werkbank und Händler ziehen am selben Vorrat. Nach 20.2 und 20.3 die Behälter-Simulation neu laufen lassen.
- **Stimmen:** Händler und Klinikszene brauchen Sprache. Mit Untertiteln muss alles ohne Ton lösbar sein.
- **Leistung:** Am 27.12. lief der Kampf mit rund 50 FPS, ohne Stadt und vor S5. Danach wurde die Bildrate laut Entwicklungsstand nicht mehr gemessen. Vor 19.1 neu messen.
- **Umfang:** Sieben neue Aufgaben zusätzlich zu den offenen. Muss etwas weg, zuerst 20.4.
