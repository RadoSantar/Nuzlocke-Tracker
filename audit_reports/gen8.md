# Rechercheaudit — Generation 8: Galar (Schwert/Schild) inkl. DLC

Stand: **umgesetzt in v1.9.99** (Task T6, 2026-12-14, von Andi freigegeben; Fragen aus Teil 6
nach den dort genannten Vorschlägen bzw. Andis Entscheid entschieden). Komplette Neu-Recherche: der alte `gen8.md` ging
verloren, nur die Kurzliste im `CHANGELOG_HTML` (Follow-up-Eintrag "Galar (Schwert/Schild, ohne
DLC)") überlebte. **Alle Punkte dieser alten Kurzliste wurden durch die Neu-Recherche bestätigt**
(siehe 1.2, 2.2-2.6) — plus deutlich mehr.

Quellen: Serebii-Charakterseiten (`swordshield/hop.shtml`, `bede.shtml`, `marnie.shtml`,
`gyms.shtml`, `championcup.shtml`, `klaraavery.shtml`, `mustard.shtml`), Serebii-Pokéarth
(`rosetower`, `energyplant`, `circhester`, `stow-on-side`), Bulbapedia (Walkthrough-Teile 1-6, 8,
9, 19, 21; Isle-of-Armor-Teile 1, 3, 4; Crown-Tundra-Teile 1, 2; Ortsseiten Galar Mine No. 2,
Crown Tundra, Isle of Armor). Deutsche Namen: PokéWiki (`Galar`, `Pokémon Schwert und Schild`,
`Schwerthold`, `Rüstungsinsel`, `Kronen-Schneelande`), Bisafans-Routendex (je Gebiet mit
englischem Namen und Nachbargebieten) und Bisafans-DLC-Komplettlösungen.
Einschränkung: Bulbapedia-Walkthrough-Teile 7, 10, 12-14 waren in dieser Sitzung nicht abrufbar;
die Inhalte dort wurden über Serebii-Charakter- und Ortsseiten abgedeckt.

Abgleich gegen `GALAR_LOCATIONS` / `GALAR_BOSSES` / `GALAR_BOSS_AFTER` /
`GALAR_SCHILD_OVERRIDES` in `nuzlocke-v2-editionen.html` (Stand v1.9.98).

---

## Teil 1: Standorte (Hauptspiel)

### 1.1 Falsche deutsche Ortsnamen (Übersetzer-Befund)

| App heute | Korrekt (offiziell dt.) | Englisch | Beleg |
|---|---|---|---|
| Krallenstadt | **Claw City** | Hammerlocke | PokéWiki `Galar`, Bisafans-Routendex |
| Glitzerwald | **Wirrschein-Wald** | Glimwood Tangle | PokéWiki, Bisafans |
| Schlummernder Hain | **Schlummerwald** | Slumbering Weald | PokéWiki, Bisafans |
| Motostoke-Umgebung | **Engine-Ortsrand** | Motostoke Outskirts | Bisafans-Routendex |
| Lockloch-Umgebung | — (Ort existiert nicht) | — | in keiner Quelle; steht vermutlich für die Naturzone, siehe 1.3 |

Alle übrigen Städtenamen sind korrekt: Furlongham, Brassbury, Turffield, Keelton, Engine City,
Passbeck, Fairballey, Circhester, Spikeford, Score City.

### 1.2 Fehlende Standorte (Existenzprüfung)

- **Galar-Mine** (Galar Mine) — zwischen Route 3 und Route 4, eigene Höhlen-Wildpokémon
  (Digda, Kiesling, Fleknoil, Rotomurf, Praktibalk, Klonkett). Ort des ersten Betys-Kampfs.
- **Galar-Mine 2** (Galar Mine No. 2) — verbindet Keelton mit dem Engine-Ortsrand (Bulbapedia
  "Connecting areas"), wird also NACH Kates Arena durchquert. Ort des zweiten Betys-Kampfs.
- **Naturzone** (Wild Area) — fehlt als echter Standort komplett (siehe 1.3).
- **Route-9-Tunnel** — Rückweg von Spikeford Richtung Route 7/Claw City. Keine eigenen
  Wildpokémon belegt → nur relevant, falls als `noCatch`-Durchgang gewünscht.
- **Rose Tower** (Score City) und **Energiewerk** (Claw City) — Pflicht-Storyorte mit Bosskämpfen
  (Olivia bzw. Rose/Endynalos), keine Wildpokémon → `noCatch:true`.
- Unterbereiche, bewusst NICHT als eigene Standorte vorgeschlagen (gehören zu ihrer Route):
  Route 8 (Dampfschwaden-Pfad), Route 9 (Circhester-Bucht, Spikeford-Ortsrand).

### 1.3 Naturzone (Wild Area) — Modellierungsfrage für Andi

Die Naturzone besteht aus **17 Arealen** mit je eigener Wildpokémon-Tabelle. Vor dem 3. Orden
ist nur der Süden zugänglich, danach der Norden (Bulbapedia Walkthrough Teil 3 bzw. Teil 9):

- **Süd (ab Route 2):** Treffpunkt (nur Bahnhof, kein eigenes Fanggebiet), Wonnewiesen,
  Wipfelscheinwald, Wachturmruine, Milza-See (Westen), Milza-See (Osten), Milza-See (Auge),
  Milotic-See (Süden), Sitz des Giganten, Milotic-See (Norden)
- **Nord (nach Kabu, vor Claw City):** Engine-Flussufer, Brückental, Megalithen-Ebene,
  Sandsturmkessel, Spiegel des Giganten, Claw-Plateau, Hut des Giganten, Wutanfall-See

Unsicher: ob „Milotic-See (Norden)" schon vor dem 3. Orden voll erreichbar ist. Bulbapedia
nennt ihn in Teil 9 (Nord) nicht, Teil 3 ist abgeschnitten. Deshalb hier vorläufig im Süden.

Optionen: (A) jedes Areal ein eigener Standort (17 Kacheln, verbreitetste Nuzlocke-Regel für
Schwert/Schild), oder (B) nur zwei Kacheln „Naturzone (Süd)" / „Naturzone (Nord)".
**Empfehlung: A** — entspricht der gängigen Community-Regel und den echten Fundort-Tabellen.

### 1.4 Reihenfolge (verifiziert über Connecting areas + Story-Ablauf)

Vorgeschlagene Gesamtreihenfolge Hauptspiel (fett = neu bzw. umbenannt):

Furlongham → Route 1 → Brassbury → Route 2 → **Naturzone Süd** → Engine City → Route 3 →
**Galar-Mine** → Route 4 → Turffield → Route 5 → Keelton → **Galar-Mine 2** →
**Engine-Ortsrand** → **Naturzone Nord** → **Claw City** → Route 6 → Passbeck →
**Wirrschein-Wald** → Fairballey → Route 7 → Route 8 → Circhester → Route 9 → Spikeford →
(**Route-9-Tunnel**, optional `noCatch`) → Route 10 → Score City → **Rose Tower** (`noCatch`) →
**Energiewerk** (`noCatch`) → **Schlummerwald** (Postgame, als Endkachel)

Fehler in der heutigen Reihenfolge:
- „Route 5" hängt Betys-Kampf 1 an — der findet aber in der Galar-Mine statt (2.3).
- „Motostoke-Umgebung" steht VOR Engine City; der Engine-Ortsrand wird aber erst nach Keelton
  (über Galar-Mine 2) betreten. Engine City selbst ist schon beim ersten Besuch ein Fangort
  (Angeln: Karpador, Kamehaps, Schmerbe).
- Claw City steht heute hinter Spikeford; tatsächlich wird es schon nach der Naturzone Nord
  erstmals betreten (vor Route 6). Roys Arena kommt erst nach Spikeford.
- Schlummerwald: beim ersten Besuch (Prolog) nur Pflichtkämpfe, kein freier Fang → bleibt
  korrekt als Postgame-Endkachel (Regel aus `CLAUDE.md`).

Mehrfachbesuche (Engine City: Mary + Kabu; Claw City: Hop + Roy) bitte NICHT als zweite
Stadtkachel abbilden (Route-22-Falle), sondern per `bossAfter` hinter der Kachel, nach der der
Kampf stattfindet, mit `place:"Engine City"` bzw. `place:"Claw City"`.

---

## Teil 2: Bosse Hauptspiel

### 2.1 Arenaleiter (Gym-Kämpfe) — Serebii `gyms.shtml`

| ID | Arena | App Ass / Lv. | Korrekt Ass / Lv. | Befund |
|---|---|---|---|---|
| milo | Yarro, Turffield | Cottomi 20 | Cottomi 20 | ok |
| kate | Kate, Keelton | Kamalm 24 | Kamalm 24 | ok |
| kabu | Kabu, Engine City | Infernopod 27 | Infernopod 27 | ok |
| saida | Saida (Schwert), Passbeck | Machomei 36 | Machomei 36 | ok |
| saida→Schild | Nio (Schild), Passbeck | Gengar 36 | Gengar 36 | ok |
| papella | Papella, Fairballey | Pokusan **35** | Pokusan **38** | **Level falsch** |
| mac | Mac (Schwert), Circhester | Montecarbo 42 | Montecarbo 42 | ok |
| mac→Schild | Mel (Schild), Circhester | Lapras **41** | Lapras **42** | **Level falsch** |
| nezz | Nezz, Spikeford | **Skuntank 45** | **Barrikadax 46** | **Ass + Level falsch** |
| roy | Roy, Claw City | Duraludon 48 | Duraludon 48 | ok (Ort umbenennen) |

### 2.2 Hop (Rivale) — 8 Story-Kämpfe + 2 Postgame, App hat 6

| Nr. | Ort | Höchstes Lv. (Starter) | App heute |
|---|---|---|---|
| 1 | Furlongham | 5 | rival1 ✓ |
| 2 | Route 2 (vor Magnolicas Haus) | 8 | rival2, Ort „Brassbury" → **Route 2** |
| 3 | Engine City (Westausgang, vor Route 3) | 14 | **rival3 = Route 4, Lv.19 → falsch** |
| 4 | Ende Route 5 | 21 | **fehlt** |
| 5 | Passbeck (vor der Arena) | 33 | **rival4 = Glitzerwald → Ort falsch** (Level stimmt) |
| 6 | Claw City (nach Fairballey, vor Route 7) | 37 | **fehlt** |
| 7 | Circhester | 41 | **fehlt** |
| 8 | Champion Cup Halbfinale, Score City | 49 | rival5 ✓ |
| 9 | Schlummerwald (Postgame; Team wie im Halbfinale plus Urgl) | 60 | rival6 ✓ (Ort umbenennen) |
| 10 | Schlummerwald (Postgame, nach Schwerthold/Schildrich) | 70 | **fehlt** (Ass: Zamazenta in Schwert / Zacian in Schild, gleichauf mit Starter Lv.70) |

Ass bleibt wie bisher `null` (Starter-abhängig). Galar-Mine 2 und Rose Tower: Hop ist dort
**Verbündeter** (Multi-Kampf gegen Team Yell bzw. Macro-Cosmos-Angestellte) → keine Bosskarte.

### 2.3 Betys (Bede) — 4 Story-Kämpfe + 1 Postgame, App hat 3

| Nr. | Ort | Ass / Lv. | App heute |
|---|---|---|---|
| 1 | Galar-Mine (vor dem Ausgang) | Brimova (Hatenna) 16 | bede1 = Route 5, Lv.25 → **Ort + Level falsch** |
| 2 | Galar-Mine 2 | Brimova (Hatenna) 23 | bede2 = Lockloch-Umgebung, Lv.40 → **Ort + Level falsch** |
| 3 | Passbeck (nach der Arena) | Brimano (Hattrem) 35 | **fehlt** |
| 4 | Champion Cup Finale (Zwischenkampf), Score City | Silembrim 53 | bede3 ✓ — `cls` aber „Arenaleiter" → hier noch Herausforderer |
| 5 | Fairballey (Postgame, als neuer Arenaleiter) | Silembrim 63 | **fehlt** |

### 2.4 Mary (Marnie) — 3 Story-Kämpfe + Postgame, App hat 1

| Nr. | Ort | Ass / Lv. | App heute |
|---|---|---|---|
| 1 | Engine City, Knospi Inn (nach Engine-Ortsrand, vor Kabu) | Morpeko 26 | **fehlt** |
| 2 | Route 9 | Morpeko 44 | **fehlt** |
| 3 | Champion Cup Halbfinale, Score City | Olangaar 49 | mary ✓ (Ass `null` → **Olangaar** ergänzen) |
| 4 | Spikeford (Postgame) | Olangaar 60 | fehlt (optional) |

### 2.5 Macro Cosmos — Olivia, Rose, Endynalos (Präzedenzfall `cls:"Vorstand"`)

- **Olivia** (Oleana): Dach des **Rose Tower**, Ass **Deponitox Lv.52** (Team laut Serebii: Froslass 50,
  Tsareena 50, Salazzle 50, Milotic 51, Garbodor 52). App: Ort Score City, Ass `null`, Lv.50 → **Ort, Ass, Level falsch**.
  Als Vizepräsidentin von Macro Cosmos ist `cls:"Vorstand"` analog Kalos/Johto sinnvoll.
- **Rose**: **Energiewerk**, Ass **Patinaraja Lv.57** (Gigadynamax). App: Score City, Lv.60 →
  **Ort + Level falsch**.
- **Endynalos** (Eternatus): Turmspitze des Energiewerks, direkt nach Rose — **fehlt komplett**.
  Zweistufig wie Lysandre im Kalos-Audit: (1) normaler Kampf Lv.60, kein Fang möglich;
  (2) Unendynamax-Kampf Lv.60 mit Zacian/Zamazenta als Helfer. Danach garantierter Fang
  (Pflicht-Story-Fang, keine freie Begegnung → Hinweistext statt Standortkachel).

### 2.6 Champion Cup Finale und Champ

| ID | Gegner | App Lv. | Korrekt Ass / Lv. |
|---|---|---|---|
| finale-kate | Kate | 52 | Kamalm **53** |
| finale-saida | Saida (Schwert) | 53 | Machomei **54** |
| finale-saida→Schild | Nio (Schild) | 53 (geerbt) | Gengar **54** |
| finale-roy | Roy | 55 | Duraludon 55 ✓ |
| champion | Delion | **55** | Glurak **65** |

### 2.7 Postgame-Kämpfe, optional

Schwerthold (nur Schwert) bzw. Schildrich (nur Schild): Kampf im Schlummerwald (Postgame) und auf
dem Dach des Energiewerks (alle vier Pokémon Lv.64). Betys/Mary-Postgame-Kämpfe siehe 2.3/2.4.
Vorschlag: als Gruppe „Postgame" aufnehmen; Schwerthold↔Schildrich über `GALAR_SCHILD_OVERRIDES`.
Der Wedgehurst/Brassbury-Kampf gegen beide ist ein Multi-Kampf MIT Hop → keine eigene Karte.

---

## Teil 3: DLC „Die Rüstungsinsel" (Isle of Armor)

Zugang ab Brassbury-Bahnhof, schon früh im Hauptspiel möglich. **Trainer-Level skalieren in zwei
Stufen**: vor bzw. nach dem Champion-Titel (Bulbapedia/Serebii geben je „vorher/nachher" an).
Die App kann pro Boss nur ein Level führen → siehe Frage 3 am Ende.

### 3.1 Standorte (16 Areale, Namen per Bisafans-Routendex mit englischem Namen geprüft)

Vorgeschlagene Reihenfolge (Story-Ablauf laut Bisafans-DLC-Komplettlösung, Rest nach
Nachbarschaft; offene Spielwelt, Reihenfolge ab Mitte frei):
Grußgefilde (Fields of Honor) → Balsamsumpf (Soothing Wetlands) → Fleißebene (Training
Lowlands) → Aufwärmtunnel (Warm-Up Tunnel) → Wüstensenke (Potbottom Desert) → Fokusforst
(Forest of Focus) → Strand der Prüfung (Challenge Beach) → Tapferkeitshöhle (Courageous Cavern)
→ Ringbucht (Loop Lagoon) → Kämpfergrotte (Brawlers' Cave) → Pfad der Prüfung (Challenge Road)
→ Fitnessmeer (Workout Sea) → Inselkettenmeer (Stepping-Stone Sea) → Fernarchipel (Insular
Sea) → Wabenmeer (Honeycalm Sea) → Wabeninsel (Honeycalm Island)

Gebäude ohne Wildpokémon (keine eigene Kachel nötig): Rüstungs-Station, Meister-Dojo, Turm des
Unlichts / Turm des Wassers.

### 3.2 Bosse

Deutsche Namen (Bisafans): Mustard = **Mastrich**, Klara = **Sophora** (nur Schwert),
Avery = **Saverio** (nur Schild).

| Kampf | Ort | Ass | Lv. vor / nach Champ |
|---|---|---|---|
| Sophora/Saverio 1 | Grußgefilde (bei Ankunft) | Galar-Flegmon | 12 / 60 |
| Mastrich 1 | Meister-Dojo | Lin-Fu / Sheinux (gleichauf) | 13 / 61 |
| Sophora/Saverio 2 | Aufwärmtunnel (2. Prüfung) | Schwert: Rollum · Schild: Kadabra | 19 / 63 |
| Sophora/Saverio 3 | Kampffeld hinter dem Dojo (3. Prüfung) | Galar-Lahmus (Dynamax) | 25 / 67 |
| Mastrich (Abschluss) | Meister-Dojo | Wulaosu (Gigadynamax) | — / 75 (nur nach Champ) |

Nicht als Bosskarte vorgeschlagen: die Turm-Prüfung (Turm des Unlichts/Wassers), weil dort nur
das geliehene/geschenkte Dakuma kämpft und kein eigenes Team-Mitglied sterben kann.

---

## Teil 4: DLC „Die Kronen-Schneelande" (Crown Tundra)

### 4.1 Standorte (16 Areale, Namen per Bisafans-Routendex mit englischem Namen geprüft)

Vorgeschlagene Reihenfolge (Story-Ablauf laut Bisafans-DLC-Komplettlösung + Nachbarschaft):
Schlitterfeld (Slippery Slope) → Freezedale (Freezington) → Frostfeld (Frostpoint Field) →
Bett des Giganten (Giant's Bed) → Uralter Friedhof (Old Cemetery) → Schneeschlucht (Snowslide
Slope) → Aufstiegstunnel (Tunnel to the Top) → Schneegipfelpfad (Path to the Peak) →
Kronentempel (Crown Shrine) → Sohle des Giganten (Giant's Foot) → Ballsee-Ufer (Ballimere
Lake) → Ballsee-Höhle (Lakeside Cave) → Hügel des Dyna-Baums (Dyna Tree Hill) → Rauschende
Höhlen (Roaring-Sea Caves) → Dreiwegpass (Three-Point Pass) → Schollenmeer (Frigid Sea)

Sonderort: Dyna-Riesennest (Max Lair, unter dem Schlitterfeld) — Dynamax-Abenteuer, eigene
Fangregeln (ein Legendäres pro Lauf) → keine normale Standortkachel, höchstens Hinweis.

### 4.2 Bosse

- **Peony** (dt. ebenfalls Peony): Schlitterfeld, gleich nach der Ankunft. Patinaraja Lv.70,
  Stolloss Lv.70. Niederlage blockiert die Story nicht — trotzdem ein echter Kampf.
- **Polaross** (Polarkarotte) bzw. **Phantoross** (Phantomkarotte): Freezedale,
  Lv.75, nicht fangbar, Pflichtkampf. Hinweis: die Wahl ist NICHT versionsgebunden, sondern
  hängt von der Karotte ab → Bosskarte mit Ass „Polaross/Phantoross" statt Override.
- **Coronospa** (Calyrex): Kronentempel, Schimmel-/Rappenreiter-Form Lv.80, danach fangbar
  (Pflicht-Story-Fang) → Hinweistext statt Bosskarte, analog Endynalos.
- Galar-Arktos/-Zapdos/-Lavados, Regis, Regieleki/Regidrago, Kobalium/Terrakium/Viridium,
  Keldeo: Legendären-Begegnungen (Lv.65-70), keine Bosse. Galar-Star-Turnier: frei wählbare
  Doppelkampf-Partner → keine Bosskarte.

---

## Teil 5: Übersetzer-Prüfung (Zusammenfassung)

Geprüft gegen PokéWiki/Bisafans: alle Arenaleiter (Yarro, Kate, Kabu, Saida, Nio, Papella, Mac,
Mel, Nezz, Roy), Delion, Hop, Betys, Mary, Rose, Olivia, Magnolica, Sania, Schwerthold,
Schildrich, Endynalos, Mastrich, Sophora, Saverio, Peony, Coronospa, Polaross, Phantoross;
alle Orte aus Teil 1, 3 und 4. Funde: die vier Ortsnamen in 1.1. Bei der Prüfung der Ass-Namen selbst fiel auf, dass ähnlich
klingende Namen leicht verwechselt werden (Hatenna = Brimova, Hattrem = Brimano, Cramorant = Urgl,
per PokéWiki/Bisafans-Pokédex bestätigt). Ass-Namen der neuen Einträge:
Barrikadax (Obstagoon), Olangaar (Grimmsnarl), Deponitox (Garbodor), Patinaraja (Copperajah),
Silembrim (Hatterene), Brimova (Hatenna), Brimano (Hattrem), Urgl (Cramorant), Wulaosu (Urshifu), Galar-Lahmus
(Galar-Slowbro), Stolloss (Aggron).

---

## Teil 6: Offene Fragen an Andi (vor der Umsetzung)

1. **Naturzone:** 17 Einzelareale (Empfehlung) oder 2 Sammelkacheln Süd/Nord? (siehe 1.3)
   → **Entschieden (Andi, 2026-12-14): 17 einzelne Areale.**
2. **DLC-Einordnung:** Vorschlag: Rüstungsinsel und Kronen-Schneelande als eigene
   Regionsgruppen in `GALAR_LOCATIONS` hinter dem Hauptspiel (wie Paldea mit mehreren Gruppen),
   da beide frei zugänglich sind und meist nach dem Hauptspiel gespielt werden.
3. **Rüstungsinsel-Level:** vor-Champ-Level (12-25) oder nach-Champ-Level (60-75) eintragen?
   Vorschlag: nach-Champ-Level, passend zu Vorschlag 2; vor-Champ-Werte als Notiz im Boss.
4. **Postgame-Rückkämpfe** (2.3 Nr. 5, 2.4 Nr. 4, 2.7): aufnehmen oder weglassen?
   Vorschlag: aufnehmen in Gruppe „Postgame" (Pflichtkämpfe der Schwerthold/Schildrich-Episode
   ja, reine Champion-Cup-Rückkämpfe nein).
