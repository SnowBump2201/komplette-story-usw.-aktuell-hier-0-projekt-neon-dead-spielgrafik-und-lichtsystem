# NEON DEAD · Ausbauplan (Horror, Atmosphäre, Mechaniken, Verbesserungen)

Stand: 22.12.2026. Gebaut sind Story-Modus, Akt 1 (F01–F07), Eigentakt, Items/Loot, Notstromkästen, Fundstück-Archiv, drei Enden.
Seit 28.12.2026 auch gebaut: 1.1 bis 1.5 (Akt 2, Akt 3, Rückweg, Warnungen der Stimme, Entscheidung). Offen bleibt 1.6 (Stimmen).
Ebenfalls gebaut (S5): 2.1, 2.2, 3.1, 4.1 ohne Taktschritte, 4.2 mit Spinden statt Kapseln.
In Arbeit: Wahrnehmungsstörungen, Ruheräume, Speichern, Messprotokoll.
Aufwand: **S** = Stunden, **M** = ein Arbeitsgang, **L** = mehrere Arbeitsgänge. ★ = meine Empfehlung als Nächstes.

## 1. Fehlt für die Geschichte (Pflicht, sonst endet die Story nach Akt 1)

| # | Inhalt | Aufwand | Warum |
|---|---|---|---|
| ★1.1 | **Akt 2 im Tunnel**: F09 neuer Text, Funk der falschen Ilhan (Eingang, Klopfen, Trenner, „Danke. Jetzt bringen Sie mich nach oben.“), beide Hebel am Trenner | M | Verbindet Linie 7 mit der Story; Linie-7-Inhalte sind schon da |
| ★1.2 | **Akt 3 Serverraum und Kontrollraum**: F11–F14, Omar Klee am Kabel, Kapsel 14 öffnet sich (F15), F07b in die Halle verlegt | M–L | Löst die Wendung auf; erst dann ist Ende 3 ohne Debug erreichbar |
| 1.3 | **Rückweg verändert**: Radio „Für K. Adler“, Kapsel 14 Anwesend 0 und offen, Durchsage „Bitte bleiben Sie.“, Trage leer | S | Billiger, starker Effekt: Bekanntes wird fremd |
| 1.4 | **Warnungen der Stimme an den Eigentakt koppeln** (dein Auftrag, wartet auf Akt 3) | M | Zentrale Frage „Wer spricht da?“ wird spielbar |
| 1.5 | **Entscheidung freischalten**: Nach Akt 3 Ziel „Zurück zum Aufzug“, Bedienfelder leuchten | S | Heute nur per Debug (F10) |
| 1.6 | **Stimmen aufnehmen** (oder freie TTS mit klarer Lizenz): F01, F04, F07, F14, F15, Funk | M | Untertitel + Rauschen tragen, echte Stimmen tragen viel mehr |

## 2. Horror-Elemente (neue Schreckmomente, je einmal pro Mechanik)

| # | Idee | Aufwand | Anbindung |
|---|---|---|---|
| ★2.1 | **Puls-Klopfen**: Klopfen in den Wänden folgt deinem Herzschlag; bei wenig Leben schneller | S | Herzschlag-System + ScareVentKnock |
| 2.2 | **Falsche Durchsage**: Lautsprecher nennt die Zone, in der du gerade stehst („Bitte bleiben Sie in der Kantine.“) | S | Durchsage-Schleife + Zonen |
| 2.3 | **Spiegelbewegung**: Öffnest du eine Kapsel, geht eine andere auf | S | Akt 3, Kapselreihe |
| 2.4 | **Lichtkette auf dich zu**: Röhren gehen nacheinander aus, eine weiter steht ein Zombie | S | gibt es im Korridor schon, auf Halle übertragen |
| 2.5 | **Stimme rückwärts**: Beim dritten Hören läuft Juns Bestellung rückwärts und geht in Ilhans Stimme über | S | F01-Schleife |
| 2.6 | **Monitorwand im Kontrollraum** zeigt dich von hinten – mit 1 s Verzögerung | M | Render-Texture (eine kleine Kamera, niedrige Auflösung) |
| 2.7 | **Atem auf dem Funk**: Zwischen zwei Funksprüchen atmet jemand, der nicht reden kann | S | Atem-Schleife vorhanden |
| 2.8 | **Gestalt im Lichtkegel**: Blackout-Elite erstarrt im Licht der Lampe, kommt näher, sobald es aus ist | M | Lampe + Gegnerwahrnehmung |
| 2.9 | **Tür, die zugeht, wenn du wegschaust** (einmal, im Wohnbereich) | S | ScareDoorSlam mit Blickregel |
| 2.10 | **Eigener Name**: Ein Terminal nennt die Personalnummer des Spielers und „Anwesend: 1 von 1“ | S | Terminal-Fund |

## 3. Atmosphäre (Licht, Ton, Welt)

| # | Idee | Aufwand |
|---|---|---|
| ★3.1 | **Zonen-Klang**: eigener leiser Grundton je Zone (Kantine Kühlschrankbrummen, Klinik Piepen, Serverraum Lüfter), weich überblendet | S |
| 3.2 | **Tropfwasser und Pfützen mit Echo** in Tunnel und Halle (Hall-Zonen über AudioReverbZone) | S |
| 3.3 | **Dampf über der Ramen-Schale, Nebelschwaden aus Gullys** (Partikel, sehr sparsam) | S |
| 3.4 | **Flackern koppeln**: Neon brummt im 73er-Takt, wenn Synchron-Gegner nahe sind (Vorwarnung) | S |
| 3.5 | **Requisiten ersetzen** laut Docs/Akt1_Requisiten.md (CC0: Kenney, Quaternius, Poly Haven) | M |
| 3.6 | **Spuren statt Text**: Blut- und Schleifspuren von der Trage zum Gully, Fußabdrücke „alle mit dem linken Fuß“ | S |
| 3.7 | **Regen innen hören**: auf Containerdach (Ruheraum 1) lauter und gemütlich | S |

## 4. Spielmechaniken

| # | Idee | Aufwand | Effekt |
|---|---|---|---|
| ★4.1 | **Ducken/leise gehen belohnen**: Schleichen ins Licht, Gegner im Synchron-Takt umgehen (Taktschritte = unhörbar) | M | Horror statt Schießerei; nutzt Eigentakt |
| 4.2 | **Verstecken**: In offene Kapseln/Spinde steigen, Atem anhalten (Taste halten kostet Eigentakt) | M | Klassischer Horror-Moment |
| 4.3 | **Werfen zum Ablenken**: Flasche/Dose werfen → Noise am Aufprallort | S | Leuchtstab-Wurf ist schon da |
| 4.4 | **Lampe überhitzt / Kurbel-Akku**: Lampe kurbeln macht Lärm, gibt aber Licht | S | Entscheidung Licht vs. Lärm |
| 4.5 | **Wunden statt Lebensbalken**: Blutung stoppen mit Spritze (Story) | M | Knappheit spürbarer |
| 4.6 | **Notizbuch/Karte** im Pausemenü: gefundene Orte, Kästen, Ruheräume | M | Orientierung ohne HUD-Pfeile |
| 4.7 | **Herstellen light**: Akku + Leuchtstab = Signalfackel (stärker, lauter) | S–M | Mehr Entscheidungen, wenig Inhalt nötig |
| 4.8 | **Gegner-Typ „Rufer“**: ahmt Funkstimmen nach und lockt dich | M | Direkt aus der Story-Idee |
| 4.9 | **Schwierigkeitsstufen Story**: „Ruhig“ (mehr Loot, langsamer Eigentakt) / „Synchron“ | S | Zugänglichkeit |

## 5. Verbesserungen am Bestehenden

| # | Punkt | Aufwand |
|---|---|---|
| ★5.1 | **Aufzug-Funk nach Schreibregel**: Die Netz-Stimme bricht nie ab und sagt „Gut so.“ (heute bricht Ilhan im Intro ab) | S |
| 5.2 | **Tutorial ohne Text**: erste Minute erklärt Lampe, F, Hotbar über die Welt (Akku vor dunklem Gang, Spritze nach erstem Treffer) | S |
| 5.3 | **Messer sichtbar**, wenn man ohne Waffe startet (heute unsichtbarer Stoß) | S |
| 5.4 | **Spielertests auswerten** (Messprotokoll in Arbeit) und Werte danach justieren | – |
| 5.5 | **Leistung**: Bloom/Körnung/Aberration als Option, interne Auflösung 85 % bei „Mittel“ (GPU liegt bei ~17 ms fest) | S |
| 5.6 | **Einstellungen**: Lautstärke getrennt (Musik/Effekte/Stimmen), Untertitelgröße, Maus-Empfindlichkeit, Tastenbelegung | M |
| 5.7 | **Ladezeit/Speicher**: Klänge werden schon vorab erzeugt; nächstes: große Texturen auf 1K für „Niedrig“ | S |
| 5.8 | **Wellenmodus**: eigene Belohnung (Highscore-Liste lokal), Boss alle 10 Runden | M |

## Vorschlag für die Reihenfolge

1. Akt 2 (1.1) und Rückweg-Veränderungen (1.3)
2. Akt 3 (1.2) + Warnungen der Stimme (1.4) + Entscheidung freischalten (1.5)
3. Ein Schwung Horror: Puls-Klopfen (2.1), falsche Durchsage (2.2), Zonen-Klang (3.1)
4. Schleichen/Verstecken (4.1, 4.2)
5. Stimmen (1.6), Requisiten (3.5), Einstellungen (5.6)
6. Spieltest mit Messprotokoll, danach Werte nach Auswertung anpassen
