# Sektor 7 – Zonenplan

Sektor 7 besteht heute aus drei gebauten Bereichen (`Editor/SceneBuilder.cs`): **Platz (Start)**, **Halle (liminal)**, **Korridor**.
Die sechs Zonen teilen diese Flächen nach Funktion auf. Die vorhandenen Neonschilder passen schon größtenteils zur Palette.
Die Mitte des Platzes (Autos, Barrieren) bleibt die offene Kampffläche und gehört bewusst zu keiner Zone.

Die Container liegen in der Szene unter `Zonen/Zone_<Name>`, jeweils im Mittelpunkt der Zone. Neue Props bitte dort einhängen.

| Zone (Container) | Lage (Weltkoordinaten) | Funktion | Lichtpalette (max. 2 Neon) | 5 typische Props | Blickfang | Geräusch |
|---|---|---|---|---|---|---|
| **Kantine** (`Zone_Kantine`) | Platz Ost, Ladenzeile x 15…20, z −13…15 (RAMEN, NUDELN, KARAOKE) | Garküchen-Zeile: Versorgung der Bewohner; erste Story-Hinweise (Zettel, „heute geschlossen“) | Pink `#FF2699` + Cyan `#1AD9FF` | Garküchen-Theke mit Hockern, Nudel-Automat, Stapel Plastiktabletts, umgekippte Suppentöpfe, Gasflasche hinter der Theke | Flackerndes Ramen-Schild, unter dem eine Suppe noch dampft – niemand ist da | Brutzelndes Fett aus einer leeren Pfanne + leises Radio-Jingle in Schleife |
| **Wohnkapseln** (`Zone_Wohnkapseln`) | Platz Süd, vor Hochhaus Süd A/B, x −17…17, z −15…−10 (HOTEL, BAR, 24H KIOSK) | Kapselhotel: Schlafwaben der Arbeiter; Hinweise auf das, was mit den Bewohnern passiert ist | Blau `#3359FF` + Amber `#FF8C33` | Kapselwaben (2er-Stapel), Gepäckschließfächer, Getränkeautomat, Wäschesack-Haufen, Klappleiter | Eine offene Kapsel mit noch laufendem Bildschirm und Abdruck im Kissen | Entferntes Schnarchen/Atmen aus einer geschlossenen Kapsel, das abbricht, wenn man näherkommt |
| **Krankenstation** (`Zone_Krankenstation`) | Platz West + Lagerhaus-Front, x −20…−15, z −13…15 (APOTHEKE, KLINIK, IMPLANTATE) | Notfall-Klinik und Implantat-Werkstatt; Ursprung der Cyber-Zombies (Story) | Grün `#40FF66` + Cyan `#1AD9FF` | Krankentrage, Infusionsständer, Medizinschrank mit Glasfront, OP-Lampe, Kisten mit Implantat-Teilen | Ein Behandlungsstuhl mit gerissenen Fixiergurten im grünen Licht | EKG-Piepen, das in einen Dauerton übergeht |
| **Wartungstunnel** (`Zone_Wartungstunnel`) | Korridor (L-Form), x −26…−15, z −1…37 (LINIE 7) | Versorgungsgang zwischen Platz und Halle; enger Flankenweg, Spawns | Giftgrün `#BFFFCC` (Röhren) + Violett `#9933FF` | Kabelbündel an der Decke, Rohrleitungen mit Ventilen, Werkzeugwagen, Warnschild „Nasser Boden“, Wartungsklappe in der Wand | Am Tunnelende eine halb offene Wartungsklappe, aus der rotes Licht fällt | Tropfendes Wasser + metallisches Klopfen in Rohren (in der Ferne, unregelmäßig) |
| **Serverraum** (`Zone_Serverraum`) | Halle Süd, x −15…15, z 16…36 (LAGER 7, Säulenreihen) | Ehemaliges Lager, umgebaut zum Rechenzentrum des Sektors; Daten-Logs als Story-Sammelobjekte | Kaltweiß (Röhren) + Cyan `#1AD9FF` | Serverracks mit Status-LEDs, Kabelkanäle am Boden, Kühlaggregat, Paletten mit Ersatzlaufwerken, Terminal-Pult | Ein Rack, das als einziges noch läuft und mit blinkenden LEDs ein Muster pulsiert | Lüfterrauschen + tiefes Brummen (vorhandenes **Brummen**-Loop) |
| **Kontrollraum** (`Zone_Kontrollraum`) | Halle Nord, x −15…15, z 36…55 (NOTAUSGANG, ZONE B, CLUB, Generator) | Leitstand des Sektors: Überwachung, Notstrom, Ausgang „ohne Griff“; Finale/Boss-Arena | Rot `#FF1A14` + Violett `#9933FF` | Monitorwand, Leitpult mit Schaltern, Notstromgenerator, Flutlicht, Drehstuhl | Die Tür ohne Griff unter dem grünen NOTAUSGANG-Schild, flankiert von einer Monitorwand mit Bildern der Spieler-Position | Durchsagen-Fragment über Lautsprecher („…Sektor 7 abgeriegelt…“) + Generatorbrummen |

## Hinweise für die Umsetzung

- **Nur kostenlose CC0-Assets** (Poly Haven, ambientCG, Kenney, Quaternius); jedes neue Asset in `Assets/NeonDead/CREDITS.md` eintragen.
- **Paletten sind Vorgaben:** Ein paar vorhandene Schilder weichen ab und sollten beim Einrichten der Zone angeglichen werden: KARAOKE (violett) in der Kantine, die violette Neonleiste West (z 3…15) in der Krankenstation, die rosa Bodenleisten West und CLUB/ZONE B (pink/violett) in Serverraum/Kontrollraum.
- **Geräusche:** Endlosschleifen müssen nahtlos sein (wie Wind, Brummen, Herzschlag).
- **Container sind leer.** Nichts ist platziert. Die Container werden von `SceneBuilder.Zones()` angelegt, damit sie ein Neubau der Szene überlebt.
