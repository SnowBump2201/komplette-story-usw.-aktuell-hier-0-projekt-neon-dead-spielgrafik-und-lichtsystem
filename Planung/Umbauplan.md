# Umbauplan NEON DEAD – Spieltest Dezember 2026

Grundlage: Spieltest-Rückmeldung des Nutzers und die Beiträge Level, Story, Systeme und Animation.
Zielgerät: Iris Xe, 1600×900, Render Scale 0,75 + FSR, GPU heute ~10–14 ms.
Gilt für alle Pakete:
- Erst vorhandene Skripte lesen und darauf aufbauen.
- Neue Laufzeit-Skripte nach `Scripts/<Bereich>/`, Werte als `[SerializeField]` oder ScriptableObject.
- Keine neuen schattenwerfenden Lichter.
- Nur CC0-Assets, jedes neue Asset in `CREDITS.md`.
- Nach jedem Paket nur kompilieren und die Szene neu bauen. `NeonDead.exe` wird erst am Meilenstein gebaut (Ende Welle 2).
- `auftrag.txt` und `Editor/Fernsteuerung.cs` nicht löschen.
- In `arme.py` die `REST`-Werte nicht ändern.
- Achsen in den Blender-Skripten: (-rechts, -vorn, oben).
- Loop-Sounds (Wind, Brummen, Herzschlag) müssen nahtlos bleiben.

---

## 1. Kurzfassung: was sich für den Spieler ändert

| Bereich | Heute | Nach dem Umbau |
|---|---|---|
| Platz | offener Hof 40×30 m | Quarantäne-Labyrinth aus gestapelten Containern: 3-m-Gassen, Engstellen 1,6–2 m, überdachte Gänge, ein kleiner Hof (~13×8,5 m), Ausguck auf dem Kontrollposten |
| Halle | große Säulenhalle | Serverraum mit Rack-Gängen, Trennwand mit 3 Durchgängen, Kontrollraum mit niedriger Deckung |
| Atmosphäre | kaum Nebel, fast kein Rot | dichter rotbrauner Nebel (bei 25 m ~43 %), Nebelbänke in Gassen, rotierende rote Warnlampen, rote Notleuchten, flackernde und sterbende Laternen, rotes Flugwarnlicht auf dem Turm als Orientierung |
| Blutrausch | – | Kill-Serien füllen einen Balken. Bei vollem Balken: 8–15 s Blutrausch mit kräftigem roten Bildfilter (Rot gesättigt, Grün/Blau gedrückt, blutige Ränder, Laufspuren von oben, Puls bei 140 BPM), mehr Schaden, mehr Tempo, kleine Heilung pro Kill |
| Einstieg | Aufzug direkt | 48-s-Cutscene „Ein Gerät ist noch frei“ (Netz-Kameras, Monitor wählt **K. Adler, WT-3**, Miras Sprachnachricht). Halten von Enter überspringt. Danach der Aufzug |
| Story | Spieler ist namenlos | Spieler ist K. Adler. Mira hat seine Schicht übernommen. Das Netz siezt, echte Menschen duzen (spielbarer Hinweis). Ziel-Texte nennen den Grund |
| Führung | nur Tab-Text | Tab / Q / Gamepad-View: rote Pulsspur am Boden entlang des NavMesh-Wegs (bis 22 m), Ziel-Text erscheint wieder. Hinweis nach 120 s Hänger |
| Minimap | – | unten rechts, rund, durchsichtig; Grundriss aus dem NavMesh, leere Flächen durchsichtig; Spieler als Pfeil; „!“ für Missionen, Symbole für Items, Tonnen, Werkbank, Ruheraum |
| Loot | ~15 Funde pro Lauf | dazu ~30 Mülltonnen/Container/Säcke (F halten). Darin Heilung, Munition, Granaten, Akkus, selten Waffen und vor allem Schrott (Metall, Holz, Plastik, Elektro) |
| Crafting | – | Werkbank im Ruheraum (Story) bzw. 3 Bänke (Wellen): Munition, Rohrbombe, Spritze, Akku, Waffen mit steigenden Kosten |
| Animation | weich, steif | Treffer immer sichtbar (richtungs- und zonenabhängig), Hitstop und Aufblitzen, mehrere Todesarten, Gang-Varianten ohne Gleichschritt, Waffe mit Gewicht (Nachschwingen, Rollen, Landung), schärfere Clips, getrenntes Nachladen voll/leer, Inspect, später Finger |

**Nicht in diesem Umbau** (hängen an Akt 2/3, Ausbauplan 1.1/1.2): Kette „Miras Funk“ (M01–M03) und „Jun unter dem Tresen“. Die Flags dafür werden vorgemerkt. Begonnen wird erst, wenn Akt 2 steht.

---

## 2. Arbeitspakete in Bauwellen

Regel: Innerhalb einer Welle fasst jedes Paket **nur seine eigenen Dateien** an. Wellen laufen nacheinander.
- Braucht ein Paket eine fremde Datei, meldet es das im Bericht. Es ändert die Datei nicht.
- Laufzeit-Komponenten ohne festen Platz in der Szene installieren sich selbst über `[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterSceneLoad)]`. Ihre Settings laden sie aus `Resources/`. Dadurch muss niemand außer dem Hauptentwickler `SceneBuilder.Player()` anfassen.

### Welle 0 – Schnittstellen (nur Hauptentwickler, seriell, S)

**P00 Schnittstellen und Stubs**
- **Neu:**
  - `Scripts/Core/CombatModifiers.cs`: statische Werte `DamageMul`, `SpeedMul`, `AnimSpeedMul`, `RecoilStiffMul`, `HitstopMul`, alle Standard 1.
  - `Scripts/UI/MapMarker.cs`:
    - `enum Art { Mission, Heilung, Waffe, Munition, Granate, Material, Muelltonne, Werkbank, Ruheraum, Notstrom, Fund }`
    - Felder `art`, `revealRadius = 12`, `onlyWhenSeen`, `searched`
    - statische `List<MapMarker> All`, gepflegt in `OnEnable`/`OnDisable`
  - `Scripts/Story/GuideTarget.cs`:
    - `static Func<Vector3?> Provider`
    - `static bool TryGet(out Vector3 p)`
    - `static event Action PingRequested`
    - `static void RequestPing()`
  - Editor-Stubs, jeweils mit leerem `public static void Build()`:
    - `Editor/Level/MazeBuilder.cs`
    - `Editor/Level/AtmosphereBuilder.cs`
    - `Editor/Items/ContainerBuilder.cs`
    - `Editor/Items/WorkbenchBuilder.cs`
- **Ändern:**
  - `SceneBuilder.Build()`: siehe Abschnitt 3.
  - `EnemyBase.cs`:
    - neues Ereignis `public static event Action<EnemyBase, DamageInfo> KilledByPlayer`
    - wird in `OnDiedBase` im Zweig `fromPlayer` ausgelöst
  - `Weapon.cs` Z. ~352 und `WeaponManager.cs` Z. ~156: Schaden mit `CombatModifiers.DamageMul` multiplizieren (Granaten nicht).
  - `PlayerController.cs`:
    - Z. ~131: Tempo `* CombatModifiers.SpeedMul`
    - neues Ereignis `public event Action<float> Landed(impact)` an der Landestelle Z. ~170
  - `GameInput.cs`: `GuidePressed` = Tab oder Q oder Gamepad-`selectButton`, nur wenn nicht `Blocked`.
  - `ItemType.cs`: **hinten anhängen** `Metallschrott, Holz, Plastikschrott, Elektroschrott`. Die Werte nicht einfügen, weil Spielstände int speichern.
  - `HUD.cs`: siehe Abschnitt 3.
- **Abnahme:**
  - Kompiliert, Szene baut.
  - `SaveRoundTripCheck` grün.
  - Spiel startet unverändert.

### Welle 1 – parallel (8 Pakete)

| Paket | Titel | eigene Dateien (exklusiv in Welle 1) |
|---|---|---|
| P01 | Level-Labyrinth, Halle, Ausguck | `Editor/Level/MazeBuilder.cs`, `Editor/Level/LevelCheck.cs`, `Scripts/World/LevelLayout.cs`, `LevelLayout.asset`, `Scripts/World/NavMeshNoTop.cs`, `SceneBuilder.cs` (Funktionsinhalte), `LevelNavMesh.cs`, `OcclusionBake.cs`, `Editor/Horror/HorrorPass.cs` |
| P02 | Atmosphäre: Nebel, Rot, Laternen, LightLod | `Editor/Level/AtmosphereBuilder.cs`, `Scripts/World/BeaconSpin.cs`, `Scripts/World/LightLod.cs`, `FlickerLight.cs`, `AmbientZones.cs`, `HorrorLook.asset` |
| P03 | Blutrausch und Angriffs-Token | `Scripts/Combat/BloodRush.cs`, `Scripts/Combat/BloodRushSettings.cs`, `Resources/BloodRushSettings.asset`, `Scripts/UI/BloodRushUI.cs`, `HorrorFilter.shader`, `HorrorFilterDriver.cs`, `HorrorFilterSettings.cs`, `Resources/HorrorFilterSettings.asset`, `Sfx.cs`, `TensionDirector.cs`, `AttackTokens.cs`, `CombatTuning.cs` + Asset |
| P04 | Materialien und Behälter-Logik | `ItemInfo.cs`, `Inventory.cs`, `Pickup.cs`, `LootSpawner.cs`, `HotbarUI.cs`, `SaveData.cs`, `SaveDirector.cs`, `SaveRoundTripCheck.cs`, `Scripts/Items/LootContainer.cs`, `Scripts/Items/ContainerLootTable.cs`, `Items/ContainerLoot.asset`, `Items/ContainerLoot_Story.asset` |
| P05 | Story-Führung und Pulsspur | `StoryDirector.cs`, `StoryGoal.cs`, `StoryFind.cs`, `TunnelRun.cs`, `Story/Ziele/*.asset`, `Editor/Story/StoryBuilder.cs`, `Scripts/Story/PulseTrail.cs` |
| P06 | Intro-Cutscene und Spieler-Akte | `Scripts/Story/IntroCutscene.cs`, `Scripts/Story/IntroShots.cs`, `Story/IntroShots.asset`, `ElevatorIntro.cs`, `Editor/Story/Act1Builder.cs`, `Docs/Story.md` (nur Abschnitt „Spielerfigur“) |
| P07 | Minimap | `Scripts/UI/Minimap.cs`, `Shaders/MinimapUI.shader`, `Resources/MinimapSettings.asset` |
| P08 | Animation C#: Treffer, Timing, Waffengewicht | `Zombie.cs`, `EnemyRig.cs`, `Scripts/Enemies/HitReact.cs`, `Weapon.cs`, `WeaponManager.cs`, `Editor/BlenderImport.cs` |

#### P01 Level-Labyrinth, Halle, Ausguck (L)

- **Ziel:** keine großen freien Flächen mehr. Story-Orte und Wandkäufe bleiben an ihrer Stelle.
- **Inhalt:**
  - `LevelLayout` (ScriptableObject):
    - Liste `{name, center, size, materialKey, noTop, occluder}`
    - enthält alle Blöcke aus dem Level-Beitrag (B1–B10, S1, E1, W1, B5a/b, B8a/b mit Durchgangscontainer, C1, B9a/b, N1/N2, Gitter- und Planendächer bei 3,2 m)
  - Halle (Vorschlag 7):
    - Rack-Reihen bei x ±8 und ±3
    - Kühlaggregate K1 (−11,5/31,5) und K2 (11,2/22,8)
    - Trennwand bei z 40 mit Durchgängen x −12…−9, −1,5…1,5 und 9…12
    - Leitpulte L1 (−4/47,5) und L2 (4,5/49)
  - Ausguck B6: Treppe x 7,2…8,2 / z 3…6, Stufen ≤ 0,4 m, Geländer 1 m.
  - `MazeBuilder.Build()` baut alles mit `EditorKit.Block`:
    - Container aus `mCorr`, eingefärbt Rostrot/Petrol, danach `HorrorPass.Dirty`
    - Mauern aus `mBrick`
    - Bauzaun und Planen **ohne** `OccluderStatic`
    - Schablonenschrift „QUARANTÄNE · SEKTOR 7“
  - `NavMeshNoTop` auf allen Dächern außer B6. In `LevelNavMesh.Awake` einen Markup mit `area = 1` (nicht begehbar) eintragen.
  - Änderungen in `SceneBuilder.cs` (nur P01):
    - Spawns −15/−8 → −18,5/−9,5, −16/13 → −17/13 und Halle −12/40 → −12/42,5
    - Barrieren nach −1/−1,5, 1,2/−1,9 und 9,5/4,5; die Barriere bei −12/−3 fällt weg
    - Kisten in den Hof, Reifen nach 16,5/−5, Fass nach 16,8/−8,2, Dampf nach 8,5/−8
    - Laternenwerte (Index aus der Liste Z. 493):
      - L0, L3 und L5: `brokenness 0,45`
      - L2: `mode Dying`
      - L1 und L6: Glas rot (1/0,18/0,1)
      - Spot-Reichweite 16 → 9, Winkel 105 → 90°
      - `fl.beam` zuweisen
    - `Weather()`:
      - `maxParticles` 40, `startSize` 2,5–5
      - Box 30×30, Höhe 0,25
      - Alpha 0,14, Farbe (0,5/0,38/0,42)
    - `farClipPlane` 220 → 110
    - `Corridor()`:
      - tote Röhren i = 2 und i = 5 entfernen (P02 setzt an derselben Stelle rote Notleuchten)
      - Deckenleiste rot
    - Schild „ZONE B“ rot
    - Spiegelungsprobe Platz ersetzen durch 3 Proben (Hof, Südgasse, Nordgasse) mit Auflösung 128
  - `HorrorPass.cs`:
    - Platz-`rayTop` 5 → 7
    - `plazaProps` 14 → 24
    - `Ground`-Strahl ebenfalls ab 7 m
  - `OcclusionBake.smallestOccluder` 2,5 → 2,0. Den vorhandenen Gitterzaun aus `OccluderStatic` nehmen.
  - `LevelCheck.cs` (Menü und Batch, wie `FindCheck`) prüft:
    - Gassenbreite ≥ 1,6 m per `CheckCapsule`, Radius 0,5
    - NavMesh-Pfad von jedem Spawn zum Hof, zum Rolltor und zum Gittertor
    - Story-Orte und Freihalteboxen der Ruheräume frei
    - Aufzugsausstieg frei
- **Inspector-Werte:** alle Blöcke in `LevelLayout.asset`. `LevelCheck`: `minWidth 1.6`, `bruteRadius 0.5`.
- **Abnahme:**
  - Szene bauen.
  - `LevelCheck`, `FindCheck` und `TunnelCheck` sind grün.
  - Laufweg Aufzug → Kantine → Kapseln → Klinik → Tor ohne Hänger.
  - Vom Streifen z −5,5…−2,5 nach Osten löst die Silhouette aus.
  - Brute kommt durch alle Engstellen.
- **Leistungsbudget:**
  - ~56 statisch gebatchte Boxen, CPU ≈ 0
  - netto −1 bis −2 ms GPU durch Verdeckung
  - NavMesh-Backen beim Start +10–30 ms

#### P02 Atmosphäre: Nebel, Rot, Laternen, LightLod (M)

- **Ziel:** Nebel, viel mehr Rot, Blinken. Höchstens 26 neue echte Lichter, alle schattenlos.
- **Inhalt:**
  - `HorrorLook.asset`: `fogDensity 0,030` (nie über 0,035), `fogColor (0,055/0,026/0,03)`.
  - `AmbientZones.Zone` um `fogColor` und `fogDensity` erweitern und mitblenden:
    - Halle 0,024, Korridor 0,036
    - Equator-Farbe Platz (0,2/0,08/0,09)
  - `AtmosphereBuilder.Build()` (läuft nach `MazeBuilder`):
    - **6 Warnlampen:**
      - Kuppel mit HDR-Emission ×6, Spot 40°, Reichweite 8, Intensität 5, `shadows:false`
      - Kegel über `BeamMat("beam_red")`, Drehung über `BeaconSpin` (120°/s)
      - Positionen (x/y/z): 9,2/3,3/−2,2 · 0/3,3/8,2 · 2,5/2,9/−10,7 · −16,5/2,3/−6,7 · −10,6/2,9/12,2 · 0/4,2/39,7
    - **27 Notleuchten:**
      - Kasten 0,35×0,15×0,12 m auf 2,4 m Höhe, Glow rot ×3
      - Verteilung: Platz 16, Halle 6, Korridor 5 (davon 2 an den Stellen der toten Röhren z 12,6 und 28,5)
      - Jede zweite bekommt ein Punktlicht: Reichweite 4, Intensität 1,6, Farbe (1/0,06/0,04), `FlickerLight` mit brokenness 0,1–0,5. Zusammen 13 Lichter.
      - Lichter nie näher als 1,5 m an dünnen Wänden.
    - **Rote Neonleisten** bei y 5,1 auf B1, B4, B8a und B9b, je 1 Licht. Hallen-Trennwand nur als Emission.
    - **6 Wandlaternen** `industrial_wall_lamp` mit brokenness 0,3, davon 3 mit Licht.
    - **10 Nebelbänke:**
      - je 4 Partikel, Prewarm, Simulation Local
      - flache, langsame Variante von `Steam()`, an Gassenmündungen und unter Notleuchten
    - **Flugwarnlicht** Turmspitze (0/38,2/35): nur Emission HDR ×20, blinkt 1 Hz.
  - `LightLod.cs` (selbst-installierend):
    - teilt alle `FlickerLight` in 16-m-Zellen ein
    - prüft alle 0,25 s mit quadriertem Abstand
    - aktiviert nur Zellen innerhalb von ~30 m (Zellradius + Lichtreichweite), keine Allokation pro Frame
  - `FlickerLight.cs`:
    - `SetLod(bool)` schaltet Komponente, Licht und Brumm-AudioSource
    - Lauflicht-Unterstützung über das vorhandene `ExternalMultiplier`
- **Abnahme:**
  - Szene bauen und Frame-Debugger öffnen: höchstens 6 Lichter pro Pixel im Hof.
  - Turm und „SEKTOR 7“ sind vom Aufzug aus erkennbar.
  - Keine roten Lichtflecken in Nachbargassen.
  - Mit `PerfProbe` auf dem Laptop GPU-Zuwachs ≤ +1,5 ms.
- **Leistungsbudget:** Lichter +0,6–1,0 ms, Kegel +0,2 ms, Partikel +0,2–0,4 ms GPU. `LightLod` spart CPU.

#### P03 Blutrausch und Angriffs-Token (M)

- **Ziel:** Blutrausch als Belohnung für Serien, mit klar anderem Rot als der Schadensrand.
- **`BloodRush` (selbst-installierend, liest `Resources/BloodRushSettings`):**
  - hört auf `EnemyBase.KilledByPlayer`
  - Ladebalken 0…100:
    - pro Kill Wellen +10 (= 10 Kills), Story +20 (= 5 Kills)
    - Kopfschuss ×1,5, Messer ×2, Explosion ×0,5
  - Abfall:
    - Wellen: nach 4 s ohne Kill, 6 pro s
    - Story: nach 12 s, 1,5 pro s
  - Pity: Nach 20 Kills (Wellen) bzw. 12 Kills (Story) ohne Blutrausch fällt der Balken nicht mehr.
  - Auslösen automatisch bei 100.
  - Dauer:
    - Wellen 10 s, +1 s pro Kill, höchstens 15 s, Abklingzeit 20 s
    - Story 8 s, +0,75 s pro Kill, höchstens 12 s, Abklingzeit 45 s
  - In der Abklingzeit lädt der Balken halb so schnell.
  - Wirkung über `CombatModifiers`:
    - `DamageMul` 1,35, `SpeedMul` 1,12
    - `AnimSpeedMul` 1,2, `RecoilStiffMul` 1,15, `HitstopMul` 1,3
    - Heilung pro Kill: Wellen 6 % des Max-Lebens, Story 8 HP
    - keine Unverwundbarkeit
  - Ende:
    - 1,2 s Nachbrennen
    - Story: `EigenTakt.I.Hit(10)` und `Sfx.MuffleFor(6)`
    - Der Zustand wird nicht gespeichert.
- **`HorrorFilter.shader`:**
  - neuer Wert `_HF_Blood` (x Stärke, y Puls, z Laufspuren, w Rauschmaßstab)
  - neuer Block mit `UNITY_BRANCH` nach dem Block für wenig Leben:
    - Farbmischung (Rot gesättigt, Grün/Blau gedrückt)
    - Kanten-Vignette aus `ValueNoise`
    - Laufspuren für `uv.y > 0,6`, nur bei Qualität 2
    - Puls im 140-BPM-Takt
  - kein neuer Pass, kein zusätzliches Sample
- **`HorrorFilterDriver`:**
  - Blutrausch-Wert **nicht** mit `wavesScale` dämpfen, in die `any`-Prüfung aufnehmen
  - während des Rauschs `desat` ×0,3 und `edgeA` ×0,4
- **`HorrorFilterSettings`:** Abschnitt „Blutrausch“ mit:
  - `bloodGrade 0.75`, `bloodEdge 0.55`, `bloodEdgeStart 0.45`, `bloodDrip 0.35`
  - `bloodBpm 140`, `bloodRise 4`, `bloodFall 1.2`
  - `EffectScale` skaliert nur den Puls
- **`BloodRushUI`:**
  - Balken 300×4 px bei (86,196) unter dem HUD-Root aus P00
  - dunkelrot, pulsiert ab 70 %, läuft im Rausch als Restzeit herunter
  - `HUD.Announce("BLUTRAUSCH")`
- **`Sfx.cs`:**
  - `BloodRushStart` (tiefer Schlag + Grollen)
  - Herzschlag-Loop 140 BPM, nahtlos (Loop-Länge = ganzzahliges Vielfaches der Schlagperiode)
  - `Duck(0.5)`
  - Den 120-BPM-Alarm über `HUD.AlarmMuteUntil` (aus P00) stummschalten
- **`TensionDirector`:** Stress-Wert während des Rauschs einfrieren.
- **`AttackTokens`:**
  - `maxMeleeAttackers` 3 → 2
  - Mindestabstand `CombatTuning.tokenGrantGap = 0.34` s zwischen zwei Vergaben
- **Abnahme:**
  - Wellenmodus: 10 schnelle Kills lösen aus. Nach 20 verstreuten Kills löst der nächste Kill-Schub sicher aus.
  - Filter klar rot, HUD lesbar.
  - Bei Qualität 0 ohne Laufspuren.
  - `PlaytestLog` zählt Auslösungen. Ziel: Story 1–2 pro Akt, Wellen etwa alle 2 Runden ab Runde 3.
- **Leistungsbudget:** Shader +0,1–0,2 ms nur im Rausch, CPU ≈ 0.

#### P04 Materialien und Behälter-Logik (M)

- **`ItemInfo`:**
  - `IsMaterial`
  - Namen und Glow-Farben: Metall grau-blau, Holz bernstein, Plastik weiß-pink, Elektro cyan
  - Icons für die Minimap
- **`Inventory`:**
  - `int[] materials = new int[4]`
  - `[SerializeField] materialCap` Wellen 20 / Story 10
  - `Add` mit eigenem Fall; bei voller Tasche „Tasche voll“ und der Rest bleibt liegen
  - `HasMaterials(int[])`, `Spend(int[])`
- **`SaveData` und `SaveDirector`:**
  - `materials`
  - `containersSearched` (SaveIds-Pfade)
  - `containerPity int[3]`
  - `weaponsCrafted`
  - `SaveRoundTripCheck` erweitern
- **`HotbarUI`:** Zeile „⚙4 ▤2 ◇3 ϟ1“ neben `keysText`.
- **`LootContainer : Interactable`:**
  - Arten Klein/Groß/Sack, `HasHold`
  - Haltezeit:

    | Art | Wellen | Story |
    |---|---|---|
    | Klein | 1,0 s | 1,8 s |
    | Groß | 1,6 s | 2,4 s |
    | Sack | 0,6 s | 1,0 s |

  - Kurzer Druck zeigt nur den Hinweis.
  - Klappern alle 0,3 s.
  - Story: `Noise.Emit(pos, 9)` beim Start.
  - Würfeln beim Öffnen deterministisch: `new System.Random(LootSpawner.Seed ^ (stableId * 7919))`.
  - Ausgabe:
    - Material direkt in die Tasche, mit `HUD.Announce`-Zeile
    - Gegenstände und Waffen per `LootSpawner.SpawnItem`/`SpawnWeapon` auf den Deckel
  - Danach Deckel 70° auf, Material dunkler.
  - `MapMarker` Muelltonne; nach dem Durchsuchen `searched = true`.
- **`ContainerLootTable` (SO):**
  - Würfe: klein 1 (+25 % Chance auf einen zweiten), groß 3 nach Controlled RNG (Bedarf / Zufall / Seltenheit, Anzeige gemischt), Sack 1
  - Gewichte, Material-Aufteilung, Zonen-Bonus ×3 und Pity genau wie im Systeme-Beitrag Nr. 10
  - Heilungs-Pity: `min(0,60; 0,05 + 0,08·miss)`
  - „Leer“ nie zweimal hintereinander
- **`Pickup`:** `MapMarker` passend zum Typ. Glanz-`Update` nur innerhalb von 15 m (quadrierter Abstand, Prüfung alle 0,2 s).
- **Abnahme:**
  - Testszene mit je einem Behälter jeder Art: Durchsuchen, Neu laden würfelt nicht neu, Tasche voll greift, Spielstand-Rundlauf grün.
  - Simulation folgt in P09.
- **Leistungsbudget:** keine laufenden Kosten. `Pickup` wird billiger.

#### P05 Story-Führung und Pulsspur (M)

- **`StoryDirector`:**
  - Ruhezeit ab `Begin()` zählen (`startTime`), gilt für `Quiet`, `holdMaxSeconds` und `EnemiesAllowed`
  - Tab-Abfrage auf `GameInput.GuidePressed` umstellen
  - `TryGetTarget(out Vector3)` mit dieser Reihenfolge:
    1. `guideAnchor` (einmal pro Ziel per `Find`, gecacht)
    2. `guidePoint`
    3. `areaCenter`
    4. Schlüsselkarte → `FixedLoot` mit passender `keyId` bzw. die `Door`
    5. sonst kein Ziel
  - beim Start als `GuideTarget.Provider` registrieren
  - Hänger-Hinweis: wenn seit 120 s, weniger als 8 m Annäherung und kein Ping, einmal pro Ziel „[Tab] Auftrag orten“ für 5 s
- **`StoryGoal`:** neue Felder `guidePoint`, `guideAnchor`.
- **Ziel-Assets** (direkt in den Dateien setzen, weil `StoryBuilder` vorhandene Assets nicht überschreibt):

  | Ziel | Wegpunkt | Text |
  |---|---|---|
  | weg | (−20,5/0/0,5) | „Mira war zuletzt in Linie 7. Finde einen Weg hinein.“ |
  | tunnel | (−23,5/0/4) | |
  | linie7 | (−24,5/0/31) | „Folge Linie 7 · Miras Funkkanal 7“ |
  | halle | (0/0/26) | |

  Die Texte in `StoryBuilder.cs` mitziehen.
- **`PulseTrail` (selbst-installierend):**
  - bei `GuidePressed` oder `GuideTarget.PingRequested`
  - Pfad: `NavMesh.SamplePosition` (2,5 m) und `CalculatePath`; bei `PathPartial` endet die Spur an der Tür
  - 14 gepoolte Boden-Quads 0,25×0,5 m alle 1,6 m, höchstens 22 m, 3 cm über dem Boden
  - ein unlit-additives Material #FF1A14, HDR ×2,5
  - 3 Wellen à 0,82 s (73 BPM), danach 3 s Ausblenden
  - `Sfx.ImplantBeep` in 3D am Spur-Ende
  - Abklingzeit 6 s (Wellen 2 s)
  - ohne Ziel „KEIN SIGNAL“
  - Eigentakt-Stufe *Synchron*: Marken zittern und setzen aus, die Richtung bleibt richtig
  - Wellenmodus: Ziel = nächste ungeöffnete Tonne bzw. Werkbank aus `MapMarker.All`
- **`TunnelRun`:** Tab-Abfrage auf `GuidePressed` umstellen.
- **`StoryFind`:** setzt erst nach Hören oder Sehen einen `MapMarker` vom Typ Fund. F07 und F15 bleiben unmarkiert, bis sie gefunden sind.
- **Abnahme:**
  - Jedes Akt-1-Ziel liefert ein Ziel; ein Prüfmenü listet Ziele ohne Ziel.
  - Spur endet am Gittertor bzw. an der Karte.
  - Ruhezeit ist nach 80 s Intro noch volle 240 s.
- **Leistungsbudget:** `CalculatePath` 0,1–0,4 ms nur im Frame des Tastendrucks, Mittel unter 0,05 ms.

#### P06 Intro-Cutscene und Spieler-Akte (M)

- **`IntroShots` (SO):** Shots S0–S6 laut Story-Beitrag mit Positionen, Zeiten, Bildausschnitt, `farClipPlane` und Untertiteln.
- **`IntroCutscene` (selbst-installierend, `static bool Active`):**
  - Kamera vom Spieler lösen; am Ende Elternobjekt und lokale Pose exakt zurücksetzen
  - `GameInput.Blocked` während der Cutscene
  - `CameraShake` und `DynamicQuality` pausieren
  - CCTV-Overlay (eigene Canvas: Scanlines, Timecode, REC) und Entsättigung über `HorrorFilterDriver.SetExternalDesat` (falls nicht vorhanden: im Bericht melden, nicht ändern)
  - 5 statische Zombie-Figuren ohne Animator und Agent in S4
  - Überspringen: Enter 0,8 s halten, mit Füllring
  - `PlayerPrefs "nd_intro_gesehen"`: danach Hinweis sofort sichtbar
  - übersprungen bei `-ohneaufzug` und `ElevatorIntro.Skip()`
  - Wellenmodus: nur S0, S4 und S5 (18 s)
- **`ElevatorIntro`:**
  - wartet auf `!IntroCutscene.Active`
  - `bootLines[2]` = „AUFTRAG ZUGEWIESEN · 03:46 · WT-3 / ADLER, K.“
  - `radioLines[3]` = fremdes Fragment, geduzt und abbrechend („ILHAN? …folg nicht dem Takt…“), danach Netz: „Ich führe Sie. Gut so.“
  - Netz-Zeilen mit `HUD.Caption(..., netz:true)`
  - Türspalt: `GuideTarget.RequestPing()` statt „Durch den Spalt zwängen“, dazu `HUD.Prompt("[Tab] Auftrag orten")` für 6 s
  - Enter-Überspringen erst nach Ende der Cutscene auswerten
- **`Act1Builder`:**
  - Fund A01 „Reparaturschein“ unter dem Schild IMPLANTATE (≈ −19,5/0/3)
  - Text: „WT-3 / ADLER, K. 3107 · Austausch: abgelehnt, Teile fehlen · Ersatz-Schicht: M. ROTH“
  - Präfix A, F01–F15 bleiben unberührt
- **`Story.md`:** Abschnitt „Spielerfigur K. Adler“ (Kanon, Zeitleiste 03:09 Nachricht vor 03:12 Relais).
- **Abnahme:**
  - Cutscene läuft durch.
  - Halten überspringt, Tippen nicht.
  - Ein Enter überspringt nicht zusätzlich den Aufzug.
  - Kamerapose nach dem Ende identisch.
  - `FindCheck` grün (A01).
  - `PerfProbe`-Lauf mit `-ohneaufzug` unverändert.
- **Leistungsbudget:** teuerster Shot (Kranfahrt) ≈ wie im Spiel, CCTV-Shots billiger. Kein zusätzlicher Kamera-Pass.

#### P07 Minimap (M)

- **`Minimap` (selbst-installierend, `[DefaultExecutionOrder(100)]`):**
  - Backen beim Start:
    - `NavMesh.CalculateTriangulation`
    - in eine R8-Textur 256×256 rastern (Welt aus den Vertex-Bounds + 2 m, ≈ x −30…24 / z −18…58)
    - 3×3-Kantenpass: Kante Alpha 0,8, Fläche 0,22, leer 0
    - `Apply(false, true)`
    - Ebenen getrennt: y < −1 (Tunnel) und Rest
  - Anzeige:
    - eigener Sub-Canvas 210×210, Anker unten rechts, Position (−36, 250)
    - runde Maske im Shader `UI/NeonDead/Minimap`, keine Stencil-Maske
    - Karte dreht sich mit, Pfeil fest in der Mitte (Textur aus `HUD.MakeArrow`, abgeschrägt)
  - Symbole:
    - Pool mit 24 Images aus `MapMarker.All`, Aktualisierung 10× pro Sekunde
    - Items erst im Umkreis von 12 m oder nach Sicht
    - durchsuchte Tonne grau
    - Missions-„!“ aus `GuideTarget.TryGet`, pulst im 73er-Takt, außerhalb des Radius am Rand eingerastet
    - Ruheräume und Notstrom: einmal `FindObjectsByType<RestRoom/PowerBox>`, sichtbar nach erstem Betreten
  - Nebel des Krieges (Story an, Wellen aus): 64×64-Aufdeckungs-Textur, 4× pro Sekunde 10 m Radius. Keine Speicherung in diesem Paket.
  - Eigentakt-Stufe *Synchron*: UV-Zittern; einmal pro Lauf ein Geister-„!“ für 1,5 s
  - Schalter `storyMinimap` Aus/Grundriss/Voll
- **Abnahme:**
  - Grundriss passt zum Labyrinth.
  - Leere Flächen durchsichtig.
  - Pfeil dreht korrekt.
  - Symbole erscheinen nach Regel.
  - Im Tunnel Ebenenwechsel.
  - Haupt-HUD wird nicht neu aufgebaut (Profiler).
- **Leistungsbudget:** Backen 5–20 ms einmal, Laufzeit unter 0,05 ms GPU.

#### P08 Animation C#: Treffer, Timing, Waffengewicht (M)

- **`Zombie.cs`:**
  - `StrikeNormal = 13/30`, `StrikeBrute = 20/30`, `LungeBite = 14/30`
  - Clip-Tempo = `Strike / (windup * PlayerHealth.WindupFactor)`
  - `OnDamaged`: immer additiver Treffer (30-%-Würfel und Angriffssperre entfernen)
    - Auswahl HitHead / HitLeg / HitL / HitR nach Zone und `Dot(direction, right)`
    - Fallback auf den heutigen Hit-Clip, wenn `rig.Has()` fehlt
  - Abbruch des Ausholens bei `stagger > 0,85` vor dem aktiven Frame, Token freigeben
  - Schrot unter 5 m: `agent.Move` 0,35 m über 0,12 s
  - `OnDied`:
    - Kopf → `DieHead`
    - Schuss von hinten (`Dot > 0,5`) → `DieFwd`
    - sonst `Die` oder `DieSide`
    - vorher Raycast 1,8 m in Fallrichtung, bei Treffer ausweichen
    - fehlender Clip → `Die`
  - `walkClip` gewichtet: Walk 40 / Walk2 25 / Walk3 25 / Walk4 10, nur vorhandene. Zufällige `normalizedTime`, Tempo ±10 %.
- **`EnemyRig`:** `Hit*`-Clips auf Ebene 1, additiv, `WrapMode.Once`. Methode `PlayHit(c)`.
- **`HitReact.cs`:**
  - Hitstop pro Zombie über Clip-Tempo 0: Kopf 40 ms, Schrot nah 70 ms, Messer 80 ms, Messer-Kill 120 ms
  - Verrechnung mit `Max`, mal `CombatModifiers.HitstopMul`
  - Zittern ±2 cm
  - Aufblitzen: 33 ms Weiß, 67 ms Rot über das geteilte Material `ND_HitFlash` (kein `PropertyBlock`)
- **`WeaponManager`:**
  - Melee-Schaden nach 0,15 s statt 0,1 s
  - Granate nach 0,34 s statt 0,28 s
  - `Lower()` setzt `w.holster`
  - Messer-Hitstop: Ego-Clip 60 ms anhalten
- **`Weapon.Animate()`:**
  - `holster` (0..1)
  - Sway-Feder `swayK 180` / `swayC 14`
  - Seitenrollen `−lv.x·2,2°` (±6°), Nachziehen bei Beschleunigung ±0,02 m
  - Landung über `PlayerController.Landed` (Feder k 140, c 12; Höhe 0,035; Drehung 6°/2°)
  - Luft-Versatz ±0,02
  - Ducken −0,015 m und 4° Rollen
  - Zielen: Rollen 3° und Ankunfts-Impuls
  - alles mal `Lerp(1; 0,2; AimAmount)`, `sdt` begrenzt
  - Clip-Dauer geteilt durch `CombatModifiers.AnimSpeedMul`, Rückstoß-Federn mal `RecoilStiffMul`
- **`BlenderImport.cs`:** `p[0].StartsWith("Die")` für `ClampForever`.
- **Abnahme:**
  - Brute-Schaden fällt auf den sichtbaren Aufprall (Zeitlupe 0,25).
  - Waffenwechsel sichtbar.
  - Treffer beim Gehen sichtbar.
  - Keine Wand-Clips beim Tod in 2-m-Gasse.
  - Alles ohne Neu-Backen lauffähig.
- **Leistungsbudget:** CPU < 0,05 ms bei 18 Zombies, GPU ≈ 0.

### Welle 2 – parallel (4 Pakete, nach Abnahme von Welle 1)

| Paket | Titel | eigene Dateien (exklusiv in Welle 2) |
|---|---|---|
| P09 | Behälter und Welt-Loot platzieren | `Editor/Items/ContainerBuilder.cs`, `Editor/Items/LootBuilder.cs`, `Editor/Story/FindCheck.cs`, `LootTable*.asset`, `WaveManager.cs` |
| P10 | Werkbank und Rezepte | `Scripts/Items/Workbench.cs`, `Scripts/Items/CraftRecipe.cs`, `Crafting/*.asset`, `Editor/Items/WorkbenchBuilder.cs`, `Editor/Story/RestRoomBuilder.cs` |
| P11 | Waffen-Animationen Blender, Durchgang 1 | `BlenderQuellen/waffen.py`, erzeugte `Blender/FP_*`-Dateien, `Weapon.cs`, `SceneBuilder.cs` (nur `WeaponStats`-Werte) |
| P12 | Gegner-Animationen Blender | `BlenderQuellen/gegner.py`, erzeugte Zombie-FBX und `*.clips.txt` |

Wichtig: P11 und P12 **nacheinander backen** (7,7 GB RAM). Der Code kann parallel geschrieben werden.

#### P09 Behälter und Welt-Loot platzieren (M)

- **Feste Liste in `ContainerBuilder`:**
  - Platz 17 große Tonnen (Koordinaten und Drehungen aus dem Level-Beitrag Vorschlag 8) und ~6 kleine in Nischen der Querriegel
  - Halle 8: 14,3/20,5 · −14,3/25 · 14,3/38 · −14,3/44 · −3,5/54,3 · 10,5/54,3 · 12,5/41,3 · −6/38,5
  - Korridor 3 kleine an der Westwand: −25,9/8,5 · −25,9/21 · −25,9/29,5
- **Automatische Ergänzung:**
  - je Gangsegment mindestens 1, dazu 1 pro 8–10 m, Sackgasse 1 (groß, wenn tief)
  - Rücken zur Wand (≤ 1,2 m)
  - Abstände: ≥ 2 m zu Kreuzungen und Spawns, ≥ 2,5 m zu F01–F15/A01 und `FixedLoot`, ≥ 1,6 m zu Interactables, nie in Freihalteboxen oder `StoryGoal`-Bereichen
  - Restbreite ≥ 2,2 m
- **Modelle:**
  - groß: prozedural per `Block`, 1,7×1,1×1,15 m, schräger Deckel, grün/blau + `mRust`
  - klein: `metal_trash_can`
  - Sack: `trashbag`
  - Verhältnis 50 klein / 20 groß / 30 Sack
  - static, Box-Collider, keine Lichter
- **`LootBuilder`:** Platz `spots` 6 → 10, `rayTop` 7. `ContainerBuilder.Build()` am Ende von `Install` aufrufen.
- **`LootTable_Story`:** `fillRatio` 0,40 → 0,30.
- **Waffen und Granaten am Boden:** in beiden Tabellen sichtbar, aber selten (Story nur Index 1/2, Wellen 1/2/4).
- **`WaveManager`:** nach jeder 3. Runde 30 % der durchsuchten Behälter wieder füllen.
- **`FindCheck`:** `LootBuilder.SimulateContainers` mit 1000 Durchläufen. Zielwerte:
  - 0 % Läufe ohne Heilung (inklusive baubarer Spritzen)
  - längste Serie ohne Heilung ≤ 7
  - Slot-3-Position ≈ 33/33/33
  - Material Akt 1 ≈ 30–35
- **Abnahme:** `LevelCheck` und `FindCheck` grün. Story ~26–30 Behälter, Wellen 32–36.
- **Leistung:** 3–6 Draws gebatcht, keine Skripte pro Frame.

#### P10 Werkbank und Rezepte (M–L)

- **`Workbench : Interactable`:**
  - nicht von `NoPower` betroffen
  - F kurz = nächstes Rezept, F halten 2,5 s = bauen
  - Prompt „[F] Rezept ▸ Rohrbombe ⚙2 ϟ1 ◇1 [F halten] bauen“
  - `MapMarker` Werkbank
- **`CraftRecipe` (SO):** `output`, `cost[4]`, `modes`, `escalates`. Werte laut Systeme-Beitrag Nr. 8.
- **Kostenleiter für Waffen:**
  - × (1 + 0,25·`weaponsCrafted`)
  - pro Ruheraum-Besuch 1 Waffe (Story), im Wellenmodus 1 pro Bank und Pause
  - Zerlegen ergibt 3 Metall und 1 Holz
- **Standorte:**
  - Story: Ruheraum 1 als Wandbank 0,4 m tief an der Rückwand (z ≈ −14,6), Ruheraum 2 neben der `StorageBox`
  - `RestRoomBuilder.CheckFree` muss grün bleiben
  - Wellen: `WorkbenchBuilder` setzt 3 Bänke (Kantine ≈ 17/4, Serverraum ≈ 0/30, Wartungstunnel ≈ −22/20), Platz per `CheckBox` prüfen
- **Abnahme:**
  - Jedes Rezept baubar.
  - Kosten steigen.
  - Spielstand-Rundlauf grün.
  - Simulation aus P09 neu laufen lassen.
- **Leistung:** keine laufenden Kosten.

#### P11 Waffen-Animationen Blender, Durchgang 1 (M)

- **Vorher:** `waffen.py` als `waffen_v3_vor_feinschliff.py` sichern.
- **Interpolation pro Key:** `EASE`-Dictionary und Durchlauf vor `CONSTANT`. Zuordnung genau wie im Animations-Beitrag Vorschlag 6.
- **Neue Clips, hinten angehängt:**
  - `Holster`
  - `Reload` ohne Verschluss (endet `s+46`) und `ReloadEmpty`
  - Nachschwingen nach dem Einrasten
  - Zwischenpose „Magazin prüfen“
  - Pistole `FireLast`
  - `Inspect` (90 Frames)
- **`Weapon.cs`:**
  - `ReloadEmpty` bei leerem Magazin, `tacticalFactor 0.82`
  - Ton-Bruchteile je Clip
  - `Inspect` per R bei vollem Magazin, abbrechbar
  - `FireLast` bei `Ammo == 0`
- **`SceneBuilder.cs`:** nur `magOutAt`, `magInAt` und `boltAt` neu eintragen.
- **Abnahme:**
  - Alle 6 Waffen gebacken.
  - Töne synchron.
  - Inspect bricht bei Feuer, Zielen und Sprinten ab.
  - Vorschaubilder geprüft.
- **Leistung:** 0, ~20 KB pro Clip.

#### P12 Gegner-Animationen Blender (M)

- **In `gegner.py`** (`gegner_v1_alt.py` bleibt unverändert):
  - `hit_anims` ab Frame 400: HitL, HitR, HitHead, HitLegL. Jeder beginnt und endet in der Idle-Pose.
  - Tode ab Frame 470: DieFwd, DieSide, DieHead
  - `walk_variants` 500–625: Walk2, Walk3, Walk4
  - Überlappung mit Phasenversatz in allen Gängen
  - additiver Clip `Twitch`
  - Interpolation pro Key für Schlag-Frames
- **Backen:** über `gegner_backen.cmd`, alle Varianten in einem Durchgang.
- **Abnahme:** P08-Code nutzt die Clips. Kein dauerhafter Versatz durch additive Clips. Welle ohne Gleichschritt.
- **Leistung:** 0 GPU, ~30 KB pro Clip.

### Welle 3 – Feinschliff und Abschluss

- **P13 Finger-Knochen (L):**
  - `arme.py`: Gruppen `Fingers.L/R`, `Thumb.L/R`, `Index.R` ergänzen, `REST` unverändert
  - `waffen.py`: Knochen und Keys laut Animations-Beitrag Vorschlag 8
  - bei verschmolzenen Fingern `voxel_size 0.0016`
  - alle Waffen nacheinander neu backen
- **P14 Begrenztes Ragdoll (L, optional):**
  - `Zombie.cs`/`EnemyRig.cs`: Rigidbody und `CharacterJoint` an den 11 Hitbox-Knochen
  - höchstens 3 gleichzeitig, nach 2 s kinematisch, Impuls an `info.point`
- **P15 Abschluss-Integration (Hauptentwickler):** Occlusion- und Reflection-Bake, Docs, Messlauf, Meilenstein-Exe (siehe Abschnitt 3).

---

## 3. Integrationspunkte (nur Hauptentwickler)

**`SceneBuilder.Build()`-Reihenfolge** (Welle 0 setzt die Aufrufe, Stubs machen es kompilierbar):
1. … `Plaza(spawns)`, `Hall(spawns)`, `Corridor(spawns)`
2. **`MazeBuilder.Build()`** direkt nach `Corridor` (heute Z. ~72)
3. **`AtmosphereBuilder.Build()`**
4. `ScareEvents` → `HorrorPass.Scatter` → `StoryBuilder.PlaceWorld` → `LootBuilder.Install` (ruft am Ende `ContainerBuilder.Build()`, ab P09)
5. **`WorkbenchBuilder.Build()`** nach `LootBuilder.Install`
6. `OcclusionBake` zuletzt

**`HUD.cs`** (Welle 0):
- `public static HUD I` und `public RectTransform Root` (falls nicht vorhanden), für `BloodRushUI`, `Minimap` und das CCTV-Overlay
- `Caption(string line, bool netz = false)`: Netz-Zeilen in Cyan #9FE8FF (Alpha 0,9), sonst warmes Weiß
- `public static float AlarmMuteUntil`, ausgewertet in `UpdateClutch`
- Clutch-Fehler: In der Story gilt `low` nur, wenn `health.Normalized < storyRegenCap − 0,02`. Die `damageVignette` wird relativ zur Heilgrenze berechnet.
- Granaten-Anzeige auf (86,215)

**`GameInput.cs`** (Welle 0):
- `GuidePressed` (Tab, Q, Gamepad View)
- Keine neue Taste für den Blutrausch (löst automatisch aus).
- Inspect nutzt R bei vollem Magazin, keine neue Taste.
- Prüfen, dass `StorageBox` während `Blocked` weiter Tab zum Schließen liest.

**`PlayerController.cs`, `EnemyBase.cs`, `Weapon.cs`/`WeaponManager.cs`, `ItemType.cs`:** nur die Haken aus P00.

**P15 Abschluss:**
- Szene neu bauen.
- `OcclusionBake.BakeBatch` (mit Grafikkarte) und `ReflectionBake`.
- Decal-Layout mit dem Decal-Pinsel prüfen (gespeicherte Decals in neuen Blöcken).
- Docs aktualisieren:
  - `Zonen.md`: Platzmitte nicht mehr offen, „Quarantäne-Rot“ als zonenübergreifende Farbe
  - `Ausbauplan.md` 4.6: Minimap und Pulsspur auf Wunsch des Nutzers, beides diegetisch begründet
- `PerfProbe`-Messlauf auf dem Laptop. Ziel: GPU nicht über heute + 1 ms.
- Danach `NeonDead.exe` als Meilenstein bauen.

**Gesamtbudget GPU:**

| Posten | Kosten |
|---|---|
| Lichter | +0,6–1,0 ms |
| Kegel | +0,2 ms |
| Partikel | +0,2–0,4 ms |
| Blutfilter (nur im Rausch) | +0,1–0,2 ms |
| Minimap | < 0,05 ms |
| Verdeckung durch Container und Trennwand | −1 bis −2 ms |
| **Netto** | etwa ±0 |

---

## 4. Offene Entscheidungen für den Nutzer

1. **Blutrausch-Schwelle.**
   - Vorschlag: Wellenmodus 10 Kills in Serie, nach 20 Kills ohne Rausch garantiert. Story 5 Kills, weil dort nur 4–7 Gegner pro Spannungszyklus kommen.
   - **Empfehlung:** so lassen. Die Story mit 10 Kills würde den Rausch fast nie auslösen.
2. **Minimap in der Story: ganzer Grundriss sofort oder erst aufgedeckt, wo man war.**
   - **Empfehlung:** In der Story aufdecken (Nebel des Krieges), im Wellenmodus voll. Das hält das Verlaufen-Gefühl im Horror, die Pulsspur verhindert echtes Festhängen.
3. **Länge der Einstiegs-Cutscene.**
   - 48 s Vollfassung mit Monitor-Szene und Miras Nachricht oder 25 s Kurzfassung (nur S0, S4, S5).
   - **Empfehlung:** 48 s, mit Halten-zum-Überspringen und ab dem zweiten Start sofort überspringbar.

---

## 5. Skill-Nachweis

Hinweis: Von `game-brain-60` sind lokal nur `SKILL.md` und `free-10.md` installiert. Für Regeln außerhalb von `free-10.md` wurden Name und Index genutzt. Die Zahlen dort sind eigene Ableitungen. Das Audit-Skript wurde nicht ausgeführt.

| Skill / Regel | Angewandt in |
|---|---|
| game-brain-60 #11 Pacing (alle ≤ 12 m etwas zu finden) | P01 Wegverlängerung, P09 Tonnenabstand |
| #12 Orientierung / Landmarken | P02 Flugwarnlicht, „SEKTOR 7“ trotz Nebel |
| #13 Sichtlinien | P01 Blick aus dem Aufzug auf B6, Klinik-Durchbruch aufs Tor |
| #49 Breadcrumbing | P05 Pulsspur bis zur nächsten Ecke, P02 rotes Lauflicht, P07 Missions-„!“ |
| #50 Environmental Storytelling | P01 Quarantäne-Container, P06 Akte A01 statt Texttafel |
| #53 Vertikalität, #54 Risiko gegen Belohnung | P01 Ausguck B6, P04 Lärm beim Durchsuchen |
| #18 Diegetic UI | P05 Pulsspur als Implantat, P07 Eigentakt-Störungen |
| #28 Invisible Tutorial | P06 Auto-Ping im Türspalt, P05 Hänger-Hinweis |
| #20 Loot-Gradient, #21 variable Belohnung, #22 Pity | P04/P09 Behältergrößen, Tabelle, Pity; P03 Abfall und Pity |
| #23 Economy Sink, #24 Encumbrance, #60 Faucet | P10 Kostenleiter, P04 Materialgrenze, P09 Nachschub |
| #27 AI Director | P04 Bedarfs-Slot |
| #29 Hitstop, #30 Screen Shake, #41 Telegraphing | P08 HitReact, Strike-Konstanten |
| #16 Active Ragdolls, #31 Juice, #32 Squash/Überschwingen | P08 additive Treffer, P11/P12 Interpolation, P14 Ragdoll |
| #43 Animation Cancelling | P11 Inspect abbrechbar |
| #06 Silhouette Readability | P12 Gang-Varianten |
| #05/#19 Audio-Priorität und Ducking | P03 Blutrausch-Ton |
| frustum-culling 01/02/04 | P02 LightLod (Sicherheitsrand, 16-m-Zellen, keine Allokation); P01 Occluder |
| hit-feel Ebenen 01–05 | P08 Kontakt-Timing, Hitstop, Aufblitzen, Rückstoß; P11 Ton auf dem Frame |
| clutch-hp-illusion | P00 Clutch-Fehler, P03 Spannung und Entladung |
| attack-token-queue 01/02 | P03 Token-Abstand 340 ms, maximal 2 |
| controlled-rng | P04 3 Slots, Mischen, Pity-Deckel 60 %; P09 1000er-Simulation |
| escalating-sink | P10 Waffen-Kostenleiter, eine pro Besuch |
| campfire-greed | P10 Werkbank nur im Ruheraum (Story) |
| anti-sl-seed | P04 deterministisches Würfeln beim Öffnen |
| non-railroaded-tutorial 01–03 | P06 48-s-Obergrenze, überspringbar; P05 nur ein nächster Schritt |
| cross-act-events | vorgemerkt für „Miras Funk“ (nach Akt 2/3) |
