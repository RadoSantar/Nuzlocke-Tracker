# Rechercheaudit — Generation 9: Paldea (Karmesin/Purpur) inkl. DLC

Stand: **recherchiert, noch NICHT umgesetzt** (Task T7, 2026-12-20). Wartet auf Andis Gegencheck
und die Entscheidungen in Teil 0.3. Erster Audit für Gen 9 überhaupt (die Edition kam in einem
einzigen Schritt ohne Rechercheaudit in die App, die DLCs fehlen bis heute komplett).

Ablauf nach `CLAUDE.md`, Subagent-Rollen: zwei Rechercheur-Durchgänge (Hauptspiel bzw. beide DLCs),
danach Nachprüfung offener Punkte und Übersetzer-Prüfung durch den Orchestrator. Existenz- und
Reihenfolge-Prüfung sind je Teil getrennt geführt.

Abgleich gegen `PALDEA_LOCATIONS` / `PALDEA_BOSSES` / `PALDEA_BOSS_AFTER` in
`nuzlocke-v2-editionen.html` (Stand v1.9.99).

Quellen: PokéWiki, Bisafans-Routendex (je Gebiet mit englischem Namen und Nachbarn) und
Komplettlösungen, Bulbapedia (Trainer- und Ortsseiten), Serebii (Pokéarth, Trainerseiten),
PokémonDB; Einzelnachweise in den Teilen A und B. **Einschränkung:** das WebFetch-Kontingent war
während der Recherche zeitweise erschöpft. Die Nachbarschaft im Hauptspiel stammt deshalb aus den
„Angrenzend“-Abschnitten von Bisafans statt aus Bulbapedias „Connecting areas“. Alles, was nicht
belegt werden konnte, ist als **unsicher** markiert.

---

## Teil 0: Zusammenfassung

### 0.1 Wichtigste Befunde

**Hauptspiel**
- Ortsnamen: fast alle richtig. Einziger falscher Name ist „nordwestlich von Fermanca City“, das
  ist die **Östliche Zone 3**. „Westliche Zone 1 (Titan)“ und „Westliche Zone 1 (Team Star)“ sind
  **dasselbe Gebiet zweimal** (Route-22-Falle).
- Existenz: Paldea hat **30 Fanggebiete** (15 Zonen, 10 sonstige Orte, 4 Meere, Zone Null) und 12
  Städte ohne eigene Wildpokémon. Die App führt nur 9 davon, **21 fehlen** (Teil A, Abschnitt 2).
  Alle Städte brauchen `noCatch:true`.
- Bosse: Arenen, Top Vier, Champ, Herrscher und Team Star stimmen bei Ass und Level. Es fehlen
  **Nemila** (6 Kämpfe, Ass hängt vom Starter ab), **Pepper** (2), **Direktor Clavel**,
  **Antiqua-/Futurus-KI** und **Koraidon/Miraidon**. Herrscher 4 braucht den
  Versionsunterschied **Eisenrad** in Purpur.

**DLC „Die Türkisgrüne Maske“ (Kitakami)**
- 18 Gebiete, davon 14 mit Wildpokémon und 4 `noCatch` (Teil B, A1).
- Trainer haben **zwei feste Levelstufen**: vor bzw. nach Abschluss von „Der Heimweg“
  (Lv. 12–38 bzw. 59–76). Bei manchen Bossen wechselt mit der Stufe auch das Ass.
- Bosse: Hana (3 Kämpfe), Jo (5 Kämpfe). Die Drei Gefährten und Ogerpon kämpft man mit Hana als
  Partnerin.

**DLC „Die Indigoblaue Scheibe“ (Blaubeer-Akademie)**
- Startet erst nach Hauptspiel UND Türkisgrüner Maske, deshalb nur eine Levelstufe.
- 6 Fanggebiete in der Tera-Kuppel (4 Areale, Elektrolithgrotte, Fackellabyrinth). Zentralplatz,
  Akademie und Höhlensystem Null haben keine regulären Wildpokémon.
- Bosse: Blaubeer-Top-Vier Matt, Erin, Tara, Levy (Lv. 79–80), Champ Jo (Hydrapfel 82), Hana
  (75), Tara-Ankunftskampf (72). Terapagos ist ein Pflicht-Fang, dafür gibt es einen Hinweis statt
  einer Kachel.
- Epilog „Die Mo-Mo-Manie“: keine neuen Fanggebiete. Nemila (87), danach Infamomo (88, Pflicht-Fang).

**Spezies:** Die App kennt nur Arten bis #1008. Für die DLCs fehlen **#1009–1025** (Windewoge bis
Infamomo, Liste in Teil B, Abschnitt C).

### 0.2 Übersetzer-Prüfung (Orchestrator, gegen PokéWiki/Bisafans/Serebii)

Geprüft: alle Orte, Trainer, Orden, Herrscher-Titel und alle Pokémon-Namen beider Rechercheur-
Berichte. Die Funde unten sind in Teil A und B schon korrigiert:

| Fund | falsch im Rohbericht | richtig | Beleg |
|---|---|---|---|
| Grushas erstes Team-Mitglied (Frosmoth) | Frosdedje (= Froslass) | **Mottineva** | PokéWiki Grusha |
| Clavels Oranguru | Kasanoh | **Kommandutan** | PokéWiki Clavel |
| Polteageist / Sinistea | Polteageist = Fatalitee | **Polteageist = Mortipot**, Sinistea = Fatalitee | PokéWiki Clavel |
| Kombus Wugtrio | Schligda (= Wiglett) | **Schligdri** | App-Dex #960/#961 |
| Shugis Skuntank | Glibunkel (= Stunky) | **Skuntank** | Bulbapedia Atticus (engl. Skuntank) |
| Nemilas Goodra im Champ-Kampf | Viscargot (= Sliggoo) | **Viscogon** (aus dem Gedächtnis, gegenprüfen) | Entwicklungsreihe Viscora → Viscargot → Viscogon |
| Hanas ID-Team | „Irokex“ unklar | Irokex = **Scrafty** | Entwicklung Zurrokex → Irokex |
| Erins Team | „Zytomega“ unklar | Zytomega = **Reuniclus** | Teamabgleich Serebii |
| Geschwister in den DLCs | Auftrag nannte „Ione“ | **Hana** = Carmine, **Jo** = Kieran | PokéWiki Jo |
| Loyal Three | „Treue Drei“ | **Drei Gefährten** | PokéWiki Kitakami |

Ebenfalls nachgeprüft (Bulbapedia Nemona): Nemila nimmt immer den Starter, der gegen den des
Spielers **im Nachteil** ist. Bei Felori hat sie also Kwaks. Clavel nimmt dagegen den Starter, der
im **Vorteil** ist. Bei Felori hat er also Skelokrok.
Keine Verwechslung bei den heutigen App-Assen, Trainernamen, Orden und Herrscher-Titeln. Einzige
Kleinigkeit: PokéWiki schreibt „Herrscher des **v**erborgenen Stahls“.

### 0.3 Entscheidungen für Andi (vor der Umsetzung)

Die ausführlichen Fragen stehen in Teil A, Abschnitt 5 und Teil B, Abschnitt E. Die wichtigsten:

1. **Gruppierung Hauptspiel:** (A) die heutigen 3 Story-Stränge, (B) Provinzen oder (C) eine
   Gesamtliste in Level-Stufen. **Empfehlung: C** mit der Reihenfolge aus Teil A, 3c. A erzwingt
   Dubletten und lässt bosslose Gebiete ohne Gruppe.
2. **Nemila-Kämpfe 3–5** hängen an der 3./5./7. Arena, die man spielt, nicht an einem festen Ort.
   Vorschlag: an die Arenen der empfohlenen Reihenfolge hängen, mit Hinweistext.
3. **Meere:** 4 Einzelkacheln oder eine Sammelkachel? Vorschlag: 4 Kacheln, einsortiert nach dem
   2. Herrscher (ab dann kann man schwimmen).
4. **Kitakami-Level:** vor oder nach „Der Heimweg“? Vorschlag: analog zur Rüstungsinsel bei Galar
   die Werte nach Story-Ende, die früheren Werte als Notiz.
5. **DLC-Gruppen:** „Die Türkisgrüne Maske“ und „Die Indigoblaue Scheibe“ als eigene
   Regionsgruppen hinter Paldea, wie bei Galar. Epilog Mo-Mo-Manie nur als Nemila-Bosskarte plus
   Infamomo-Hinweis?
6. **Drei Gefährten:** Bosskarte im Stil der Herrscher (Hana ist Partnerin, nicht Gegnerin) oder
   nur ein Hinweis? Vorschlag: Bosskarte, sobald die Level belegt sind.
7. **cls Team Star:** „Team-Star-Boss“ beibehalten oder nach Präzedenzfall `cls:"Vorstand"`?
   Vorschlag: beibehalten. Team Star ist im Spiel keine Verbrecherorganisation, sondern eine
   Schülerbande.

### 0.4 Für die Umsetzung zu beachten

- Umbenennung „nordwestlich von Fermanca City“ → „Östliche Zone 3“ und Zusammenlegung der beiden
  „Westliche Zone 1“-Einträge brauchen Einträge in `LOCATION_ID_ALIASES`. Sonst verliert ein
  laufender Run still seine Fänge dort.
- Spezies #1009–1025 nachtragen verschiebt Indizes. Die Sprite-Zuordnung muss geprüft werden (wie
  beim Galar-Rest #891–905 in `BACKLOG.md`).
- Trainer-Sprites für Nemila, Pepper und Clavel sind schon vorhanden (`PdNemona`, `PdArven`,
  `PdClavell`), aber kein Boss nutzt sie. Für Eisenrad gibt es `PdEisenrad`. DLC-Trainer
  (Hana, Jo, Blaubeer-Top-Vier) haben noch keine Sprites.

---


# Teil A: Hauptspiel Paldea

## 1. Übersetzer-Befund Ortsnamen (App heute)

| App-Name | korrekter offizieller dt. Name | englisch | Befund | Beleg |
|---|---|---|---|---|
| Moldrid | Moldrid | Cortondo | ✓ korrekt | [B-Lang], [PW-Paldea], [BF-Dex] |
| Bolardin | Bolardin | Artazon | ✓ | [B-Lang], [BF-Dex] |
| Fermanca City | Fermanca City | Levincia | ✓ | [B-Lang], [BF-Dex] |
| Garrafosa City | Garrafosa City | Cascarrafa | ✓ | [B-Lang], [BF-Dex] |
| Mesclarra | Mesclarra | Medali | ✓ | [B-Lang], [BF-Dex] |
| Frigomonta | Frigomonta | Montenevera | ✓ | [B-Lang], [BF-Dex] |
| Asarilla | Asarilla | Alfornada | ✓ | [B-Lang], [BF-Dex] |
| Montanata | Montanata | Glaseado Mountain | ✓ Name korrekt. **Montanata ist der Berg** (PokéWiki: „Berge und Höhlen“), kein Stadtort. Die Arena liegt auf dem Berg. Montanata hat viele Wildpokémon. | [PW-Paldea], [BF-Montanata], [PW-Eisorden] |
| Pokémon-Liga | Pokémon-Liga (Paldea) | Pokémon League | ✓. Hat laut Bisafans auch Wildpokémon (Gelände um das Gebäude). | [BF-Liga] |
| Südliche Zone 3 | Südliche Zone 3 | South Province (Area Three) | ✓ | [BF-Dex], [PW-Herrscher] |
| Westliche Zone 1 (Titan) | Westliche Zone 1 | West Province (Area One) | ⚠ Der Name stimmt, aber der Klammerzusatz ist App-intern. Das Gebiet ist **identisch** mit „Westliche Zone 1 (Team Star)“: Adebom und das Versteck der Segin-Bande liegen beide in der Westlichen Zone 1. | [PW-Herrscher], [BF-TeamStar] |
| nordwestlich von Fermanca City | **Östliche Zone 3** | East Province (Area Three) | ✗ **Kein offizieller Ortsname.** Der Herrscher des verborgenen Stahls (Schlurm) sitzt in der Östlichen Zone 3. | [PW-Herrscher], [B-Titan] |
| Brutzelwüste | Brutzelwüste | Asado Desert | ✓ | [BF-Dex], [PW-Herrscher] |
| Caldero-See | Caldero-See | Casseroya Lake | ✓ | [BF-Dex], [PW-Herrscher] |
| Westliche Zone 1 (Team Star) | Westliche Zone 1 | West Province (Area One) | ⚠ Dublette, siehe oben | [BF-TeamStar] |
| Östliche Zone 1 | Östliche Zone 1 | East Province (Area One) | ✓ (Versteck der Schedir-Bande) | [BF-TeamStar] |
| Schmierhain | Schmierhain | Tagtree Thicket | ✓ (Versteck der Tsih-Bande) | [PW-Schmierhain], [BF-TeamStar] |
| Nördliche Zone 3 | Nördliche Zone 3 | North Province (Area Three) | ✓ (Rukbat-Bande) | [BF-TeamStar] |
| Nördliche Zone 2 | Nördliche Zone 2 | North Province (Area Two) | ✓ (Caph-Bande) | [BF-TeamStar] |
| Sportplatz | Sportplatz (Teil der Orangen-/Trauben-Akademie in **Mesalona City**) | Schoolyard (Naranja/Uva Academy) | ⚠ Offizieller Name, aber nur ein Unterort der Akademie ohne Wildpokémon. Besser wäre der Kampf am Standort Mesalona City (noCatch) oder ein eigener noCatch-Eintrag „Akademie (Sportplatz)“. | [PW-Paldea], [BF-TeamStar] |

**Weitere Namensprüfungen:**
- Ordensnamen der App: „Käfer-Arenaorden“, „Pflanzen-Arenaorden“, „Elektro-Arenaorden“,
  „Wasser-Arenaorden“, „Normal-Arenaorden“, „Geister-Arenaorden“, „Psycho-Arenaorden“ und
  „Eis-Arenaorden“. Alle 8 stimmen mit PokéWiki überein [PW-Eisorden].
- Herrscher-Titel: alle 5 korrekt [PW-Herrscher]. Einziger Fund ist die Großschreibung:
  PokéWiki schreibt „Herrscher des **v**erborgenen Stahls“, die App „Verborgenen“.
- Bandennamen (falls die App sie anzeigt): Segin-Bande, Schedir-Bande, Tsih-Bande, Rukbat-Bande
  und Caph-Bande [B-TeamStar].
- Hinweis zu Bulbapedia: Dort steht „Cucharigo“ für Cabo Poco. PokéWiki und Bisafans schreiben
  übereinstimmend **Cucharico**. Das ist vermutlich ein Tippfehler auf Bulbapedia, verwendet
  werden sollte „Cucharico“.

**Trainernamen (deutsch):** alle App-Namen korrekt.

| englisch | deutsch | Beleg |
|---|---|---|
| Katy | Ronah | [BF-Moldrid] |
| Brassius | Colzo | [BF-Bolardin] |
| Iono | Enigmara | [BF-Fermanca] |
| Kofu | Kombu | [BF-Garrafosa] |
| Larry | Aoki | [BF-Mesclarra], [BF-Liga] |
| Ryme | Etta | [BF-Frigomonta] |
| Tulip | Tulia | [BF-Asarilla] |
| Grusha | Grusha | [PW-Eisorden] |
| Rika | Cay | [BF-Liga] |
| Poppy | Poppy | [BF-Liga] |
| Hassel | Sinius | [BF-Liga] |
| Geeta | Sagaria (Top-Champ) | [BF-Liga] |
| Nemona | Nemila | [B-Nemona], [BF-Frigomonta] |
| Arven | Pepper | [B-Arven], [BF-Cucharico-Pfad] |
| Penny / „Cassiopeia“ | Cosima (Big Boss) | [BF-TeamStar] |
| Giacomo | Pinio | [B-Giacomo] |
| Mela | Irsa | [BF-TeamStar] |
| Atticus | Shugi | [B-Atticus] |
| Ortega | Otis | [BF-TeamStar] |
| Eri | Rioba | [B-Eri] |
| Clavell | Direktor Clavel (verkleidet als „Leval“) | [B-Clavell], [BF-TeamStar] |
| Sada | Professor Antiqua (Karmesin) | [B-AISada] |
| Turo | Professor Futurus (Purpur) | [BF-ZoneNull] |

Hinweis zur App: Der Champ-Titel lautet auf Bisafans „Top-Champ Sagaria“. Die App schreibt
„Top-Championin“, was als weibliche Form vertretbar ist.

---

## 2. EXISTENZPRÜFUNG – alle Paldea-Fanggebiete des Hauptspiels

Quellen für die Liste: [BF-Dex] (vollständiger Bisafans-Routendex Paldea), [PW-Paldea] und
[B-Template]. Die Wildpokémon-Angaben sind je Ort auf der Bisafans-Seite geprüft. Dort heißt
„leer“, dass unter „Durch Gebiet“ keine Einträge stehen.

### 2a. Städte/Siedlungen

| dt. Name | englisch | Wildpokémon? | in App? | Bemerkung |
|---|---|---|---|---|
| Cucharico | Cabo Poco | nein (nur Starter-Geschenk) [BF-Cucharico] | **fehlt** | Startort, 1. Nemila-Kampf. Als noCatch-Kachel oder Starter-Kachel führen. |
| Pratolido | Los Platos | nein [BF-Pratolido] | **fehlt** | noCatch, keine Bosse |
| Mesalona City | Mesagoza | nein [BF-Mesalona] | **fehlt** | Akademie. Hier kämpfen Clavel, Cosima und Nemila (finaler Kampf). noCatch. |
| Moldrid | Cortondo | nein (keine Wild-Sektion) [BF-Moldrid] | vorhanden | **noCatch fehlt** in der App? (prüfen) |
| Bolardin | Artazon | nein [BF-Bolardin] | vorhanden | noCatch |
| Fermanca City | Levincia | nein (keine Wild-Sektion) [BF-Fermanca] | vorhanden | noCatch |
| Garrafosa City | Cascarrafa | nein [BF-Garrafosa] | vorhanden | noCatch |
| Puerto Marinedo | Porto Marinada | nein [BF-PuertoM] | **fehlt** | noCatch, keine Bosse (optional weglassen) |
| Mesclarra | Medali | nein [BF-Mesclarra] | vorhanden | noCatch |
| Pinchores | Zapapico | nein [BF-Pinchores] | **fehlt** | noCatch, keine Bosse (optional weglassen) |
| Frigomonta | Montenevera | nein [BF-Frigomonta] | vorhanden | noCatch |
| Asarilla | Alfornada | nein (keine Wild-Sektion) [BF-Asarilla] | vorhanden | noCatch |

Kein Stadtort hat laut Bisafans eigene Wildbegegnungen. Pokémon in den Randbereichen
werden dort der umgebenden Zone zugeordnet. → Alle Städte, die in der App bleiben, brauchen
`noCatch:true`. Sie dienen nur als Arena- bzw. Bossanker.

### 2b. Zonen (Provinzen/Areale) – alle mit Wildpokémon

| dt. Name | englisch | in App? |
|---|---|---|
| Südliche Zone 1 | South Province (Area One) | **fehlt** |
| Südliche Zone 2 | South Province (Area Two) | **fehlt** |
| Südliche Zone 3 | South Province (Area Three) | vorhanden |
| Südliche Zone 4 | South Province (Area Four) | **fehlt** |
| Südliche Zone 5 | South Province (Area Five) | **fehlt** |
| Südliche Zone 6 | South Province (Area Six) | **fehlt** |
| Westliche Zone 1 | West Province (Area One) | vorhanden (doppelt) |
| Westliche Zone 2 | West Province (Area Two) | **fehlt** |
| Westliche Zone 3 | West Province (Area Three) | **fehlt** |
| Östliche Zone 1 | East Province (Area One) | vorhanden |
| Östliche Zone 2 | East Province (Area Two) | **fehlt** |
| Östliche Zone 3 | East Province (Area Three) | **fehlt** (stattdessen „nordwestlich von Fermanca City“) |
| Nördliche Zone 1 | North Province (Area One) | **fehlt** |
| Nördliche Zone 2 | North Province (Area Two) | vorhanden |
| Nördliche Zone 3 | North Province (Area Three) | vorhanden |

### 2c. Sonstige Fanggebiete (Wege, Höhlen, Wald, Berg, See, Wüste)

| dt. Name | englisch | Wildpokémon? | in App? |
|---|---|---|---|
| Cucharico-Pfad | Poco Path | ja. Bisafans' Wildtabelle ist leer, Bulbapedia ordnet den Pfad aber als eigenes Areal ein. **Unsicher**, vor der Umsetzung gegenprüfen. | **fehlt** |
| Meeresbuchthöhle | Inlet Grotto | ja (Bisafans: nur Hunduster) [BF-Meeresbucht] | **fehlt** |
| Mesclores-Passage | Dalizapa Passage | ja (viele) [BF-Mesclores] | **fehlt** |
| Asarilla-Grotte | Alfornada Cavern | ja (~36 Arten) [BF-AsGrotte] | **fehlt** |
| Schmierhain | Tagtree Thicket | ja [BF-Schmierhain] | vorhanden |
| Montanata | Glaseado Mountain | ja [BF-Montanata] | vorhanden (als Arenaort) |
| Brutzelwüste | Asado Desert | ja (~78 Arten) [BF-Brutzel] | vorhanden |
| Caldero-See | Casseroya Lake | ja [BF-Caldero] | vorhanden |
| Knusperwaldweg | Socarrat Trail | ja [BF-Knusper], englischer Name belegt [PW-Knusper] | **fehlt** |
| Pokémon-Liga | Pokémon League | ja [BF-Liga] | vorhanden (aktuell vermutlich ohne Fang gedacht → klären) |

### 2d. Meere (Wildpokémon, erst mit Koraidon/Miraidon-Schwimmfähigkeit erreichbar)

| dt. Name | englisch | in App? |
|---|---|---|
| Südliches Meer von Paldea | South Paldean Sea | **fehlt** |
| Westliches Meer von Paldea | West Paldean Sea | **fehlt** |
| Östliches Meer von Paldea | East Paldean Sea | **fehlt** |
| Nördliches Meer von Paldea | North Paldean Sea | **fehlt** |

### 2e. Schlund von Paldea (Great Crater of Paldea)

| dt. Name | englisch | Wildpokémon? | in App? | Bemerkung |
|---|---|---|---|---|
| Zone Null | Area Zero | ja, inkl. versionsexklusiver Paradox-Pokémon (Karmesin: Riesenzahn, Wutpilz, Sandfell, Brüllschweif, Flatterhaar, Donnersichel, Kriechflügel. Purpur: Eisenrad, Eisenfalter, Eisenhand, Eisenhals, Eisendorn, Eisenbündel, Eisenkrieger) [BF-ZoneNull] | **fehlt** | Finale „Heimweg“ (The Way Home). Observationsstationen 1–4 sind Unterpunkte. Empfehlung: **eine** Kachel. |
| Tor Null | Zero Gate | nein | fehlt | höchstens noCatch-Zwischenpunkt, nicht nötig |
| Labor Null | Zero Lab | nein | fehlt | Ort des KI-Kampfs. Der Boss sollte an „Zone Null“ hängen. |
| Höhlensystem Null | Area Zero Underdepths | – | – | **DLC („Die Indigoblaue Scheibe“), nicht ins Hauptspiel aufnehmen** |

### 2f. Bewusst NICHT als Fanggebiet

- **Kristallgrotte** (Crystal Cavern) ist laut PokéWiki ein Tera-Raid-Ort, kein normales
  Fanggebiet [PW-Kristall]. **Unsicher**, ob sie im Hauptspiel überhaupt ein betretbarer Ort
  ist. Nicht aufnehmen.
- Die Insel im Caldero-See, die Aussichtstürme, Schreine und die Zehn Wunder Paldeas sind
  Teilorte der übergeordneten Zonen, keine eigenen Fanggebiete [PW-Paldea].
- Kitakami und die Blaubeer-Akademie sind DLC.

**Summe:** 15 Zonen + 10 Sonstige + 4 Meere + Zone Null = **30 echte Fanggebiete**, dazu
12 Städte (noCatch). Davon führt die App heute nur **9 Fanggebiete** (S3, W1 doppelt, O1,
N2, N3, Schmierhain, Brutzelwüste, Caldero-See, Montanata). Es fehlen also **21**.

---

## 3. REIHENFOLGE-PRÜFUNG (getrennt von 2.)

### 3a. Nachbarschaft je Gebiet (Abschnitt „Angrenzend“ auf Bisafans)

Bulbapedia-Einzelseiten („Connecting areas“) waren im Rahmen des Abrufbudgets nicht für jeden
Ort abrufbar (WebFetch-Limit erreicht). Die Nachbarschaft ist deshalb einheitlich aus dem
Bisafans-Routendex übernommen, wo jede Seite einen „Angrenzend“-Abschnitt hat. Offensichtliche
Dubletten bzw. Selbstverweise auf Bisafans sind weggelassen.

| Gebiet | angrenzend |
|---|---|
| Cucharico | Cucharico-Pfad, Südl. Meer |
| Cucharico-Pfad | Südl. Zone 1, Cucharico, Südl. Meer (Meeresbuchthöhle liegt am Pfad) |
| Meeresbuchthöhle | Cucharico-Pfad, Südl. Meer |
| Südl. Zone 1 | Mesalona City (N), Südl. Zone 3 + 5 (O), Cucharico-Pfad (S), Südl. Zone 2 + 4 (W). Pratolido liegt in Zone 1. |
| Mesalona City | Südl. Zone 3, Südl. Zone 1, Südl. Zone 2 (+ Pokémon-Liga NW, Westl. Zone 3 → Zone Null N) |
| Südl. Zone 2 | Westl. Zone 1, Pokémon-Liga, Mesalona City, Südl. Zone 4. Moldrid liegt in Zone 2. |
| Südl. Zone 3 | Östl. Zone 1, Südl. Meer, Südl. Zone 5, Südl. Zone 1, Mesalona City. Bolardin grenzt an. |
| Südl. Zone 4 | Südl. Zone 2, Südl. Zone 1, Südl. Meer, Südl. Zone 6 |
| Südl. Zone 5 | Südl. Zone 3, Südl. Meer, Südl. Zone 1 |
| Südl. Zone 6 | Westl. Zone 1, Asarilla-Grotte, Südl. Zone 4, Südl. Meer. Asarilla liegt in Zone 6. |
| Asarilla-Grotte | Südl. Zone 6, Westl. Zone 1 |
| Bolardin | Östl. Zone 1, Südl. Zone 3 |
| Östl. Zone 1 | Pinchores, Östl. Zone 2, Östl. Zone 3, Mesclores-Passage, Bolardin, Südl. Zone 3 |
| Östl. Zone 2 | Östl. Zone 3, Fermanca City, Östl. Meer, Östl. Zone 1 |
| Fermanca City | Östl. Zone 3, Östl. Zone 2, Östl. Meer |
| Östl. Zone 3 | Nördl. Zone 1, Nördl. Zone 2, Östl. Zone 2, Östl. Meer, Pinchores, Mesclores-Passage |
| Pinchores | Mesclores-Passage, Östl. Zone 3, Östl. Zone 1 |
| Westl. Zone 1 | Brutzelwüste, Westl. Zone 2, Westl. Zone 3, Südl. Zone 4 (Bisafans; vermutlich eher Südl. Zone 2, **unsicher**), Südl. Zone 6, Westl. Meer. Garrafosa City liegt hier. |
| Garrafosa City | Westl. Zone 1, Westl. Zone 2, Brutzelwüste |
| Brutzelwüste | Westl. Zone 2, Westl. Zone 1, Westl. Meer |
| Westl. Zone 2 | Caldero-See, Westl. Zone 3, Brutzelwüste, Westl. Meer. Puerto Marinedo liegt hier. |
| Westl. Zone 3 | Caldero-See, Montanata, Mesclores-Passage, Zone Null, Westl. Zone 1, Westl. Zone 2. Mesclarra liegt hier. |
| Mesclarra | Westl. Zone 3, Mesclores-Passage |
| Mesclores-Passage | Montanata, Schmierhain, Pinchores, Östl. Zone 1, Westl. Zone 3 |
| Schmierhain | Montanata, Nördl. Zone 1, Nördl. Zone 2, Östl. Zone 3, Mesclores-Passage |
| Montanata | Nördl. Zone 3, Nördl. Meer, Nördl. Zone 1, Schmierhain, Mesclores-Passage, Westl. Zone 3, Caldero-See. Frigomonta liegt auf dem Montanata. |
| Nördl. Zone 1 | Nördl. Meer, Nördl. Zone 2, Schmierhain, Östl. Zone 3, Montanata |
| Nördl. Zone 2 | Nördl. Zone 1, Östl. Zone 3 |
| Nördl. Zone 3 | Nördl. Meer, Montanata |
| Caldero-See | Knusperwaldweg, Nördl. Meer, Montanata, Westl. Zone 2, Westl. Zone 3 |
| Knusperwaldweg | Nördl. Meer, Montanata, Caldero-See |
| Pokémon-Liga | Mesalona City, Südl. Zone 2 |
| Zone Null | Zugang über Tor Null. Westl. Zone 3 listet Zone Null als Nachbarn. Bisafans' Angrenzend-Liste ist leer. |

### 3b. Empfohlene Story-Reihenfolge nach Bosslevel

Quellen: Level-Reihenfolge nach [PPX] und [PDB], Herrscher-Level nach [B-Titan]/[PW-Herrscher],
Team-Star-Level nach [BF-TeamStar]/[SER-Star].

| # | Boss | Ort | Ass-Lv. (max. Lv.) |
|---|---|---|---|
| 1 | Nemila (1) | Cucharico | 5 |
| 2 | Pepper (1, optional) | Cucharico-Pfad | 5 |
| 3 | Nemila (2) | Südl. Zone 1 | 9 |
| 4 | Ronah | Moldrid | 15 |
| 5 | Herrscher Klibbe | Südl. Zone 3 | 16 |
| 6 | Colzo | Bolardin | 17 |
| 7 | Herrscher Adebom | Westl. Zone 1 | 20 |
| 8 | Pinio (Segin) | Westl. Zone 1 | 20 (21) |
| 9 | Enigmara | Fermanca City | 24 |
| 10 | Irsa (Schedir) | Östl. Zone 1 | 26 (27) |
| 11 | Herrscher Schlurm | Östl. Zone 3 | 29 |
| 12 | Kombu | Garrafosa City | 30 |
| 13 | Shugi (Tsih) | Schmierhain | 32 (33) |
| 14 | Aoki | Mesclarra | 36 |
| 15 | Etta | Frigomonta | 42 |
| 16 | Tulia | Asarilla | 45 |
| 17 | Herrscher Riesenzahn/Eisenrad | Brutzelwüste | 45 |
| 18 | Grusha | Montanata | 48 |
| 19 | Otis (Rukbat) | Nördl. Zone 3 | 50 (51) |
| 20 | Rioba (Caph) | Nördl. Zone 2 | 56 |
| 21 | Herrscher Nigiragi (+ Heerashai) | Caldero-See | 57 |
| 22 | Pepper (2) | Cucharico-Pfad (Leuchtturm) | 63 |
| 23 | Top Vier + Sagaria | Pokémon-Liga | 58–62 |
| 24 | Nemila (Champ-Kampf) | Mesalona City | 66 |
| 25 | Clavel → Cosima | Mesalona City (Akademie/Sportplatz) | 61 → 63 |
| 26 | Antiqua-/Futurus-KI → Koraidon/Miraidon | Zone Null (Labor Null) | 67 → 72 |

Die Nemila-Kämpfe 3–5 sind an die **3., 5. und 7. Arena gebunden, die der Spieler betritt
bzw. abschließt**. Sie hängen also an keinem festen Ort [B-Nemona], [OG-Nemona]. In der
Level-Reihenfolge oben sind das Fermanca City (Lv. 22), Garrafosa City (Lv. 37) und
Asarilla (Lv. 43). Die Level (22/37/43) passen nur grob zu diesen Arenen, weil Nemila nicht
skaliert.

Die Reiten-Fähigkeiten durch die Herrscher sind **aus dem Gedächtnis und nicht in dieser
Sitzung belegt**: Klibbe → Sprint, Adebom → Schwimmen, Schlurm → Hochsprung,
Riesenzahn/Eisenrad → Gleiten, Nigiragi → Klettern. Daraus folgt: Die **Meere** sind
frühestens nach dem 2. Herrscher erreichbar.

### 3c. Vorgeschlagene Gesamt-Kachelreihenfolge (Level-Route, geografisch plausibel)

Grundsatz: Jedes Gebiet kommt einmal vor, und zwar an der Stelle, an der es auf der
Level-Route zuerst sinnvoll betreten wird. Bosse hängen über `bossAfter` am Gebiet bzw. an der
Stadt. Städte sind noCatch.

1. Cucharico (noCatch/Starter; Nemila 1)
2. Cucharico-Pfad (Pepper 1)
3. Meeresbuchthöhle
4. Südl. Zone 1 (Nemila 2)
5. Pratolido (noCatch, optional)
6. Mesalona City (noCatch)
7. Südl. Zone 2
8. Moldrid (noCatch; Ronah)
9. Pokémon-Liga-Gelände? (Fang ja, Bosse erst später → siehe offene Frage 4)
10. Südl. Zone 3 (Klibbe)
11. Bolardin (noCatch; Colzo)
12. Südl. Zone 4
13. Südl. Zone 5
14. Westl. Zone 1 (Adebom + Pinio)
15. Östl. Zone 1 (Irsa)
16. Östl. Zone 2
17. Fermanca City (noCatch; Enigmara, Nemila 3)
18. Östl. Zone 3 (Schlurm)
19. Pinchores (noCatch, optional)
20. Garrafosa City (noCatch; Kombu)
21. Westl. Zone 2
22. Puerto Marinedo (noCatch, optional)
23. Schmierhain (Shugi)
24. Mesclores-Passage
25. Westl. Zone 3
26. Mesclarra (noCatch; Aoki, Nemila 4)
27. Montanata
28. Frigomonta (noCatch; Etta)
29. Südl. Zone 6
30. Asarilla-Grotte
31. Asarilla (noCatch; Tulia, Nemila 5)
32. Brutzelwüste (Riesenzahn/Eisenrad)
33. Montanata-Arena → als Boss an „Montanata“ (Grusha). Achtung: Montanata steht schon bei
    Pos. 27. Eine zweite Kachel wäre die Route-22-Falle. Entweder Grusha direkt an „Montanata“
    hängen oder eine noCatch-Kachel „Montanata-Arena“ anlegen.
34. Nördl. Zone 1
35. Nördl. Zone 3 (Otis)
36. Nördl. Zone 2 (Rioba)
37. Caldero-See (Nigiragi)
38. Knusperwaldweg
39. Südl./Westl./Östl./Nördl. Meer von Paldea (4 Kacheln; bzw. früher einsortieren, siehe
    Frage 5)
40. Cucharico-Pfad (2. Besuch, **noCatch**, nur für Pepper 2). Alternativ: Pepper 2 an ein
    späteres Gebiet hängen.
41. Pokémon-Liga (Top Vier + Sagaria)
42. Mesalona City (2. Besuch, **noCatch**: Nemila Champ-Kampf, Clavel, Cosima)
43. Zone Null (KI + Koraidon/Miraidon)

Pos. 40 und 42 sind Wiederholungsanker für Bosse und **müssen** `noCatch:true` haben
(Route-22-Falle). Das Gleiche gilt für Pos. 41, falls das Liga-Gelände schon früher als
Fanggebiet geführt wird.

### 3d. Modellierungsvorschlag Gruppierung (Entscheidung beim Nutzer)

**Option A – heutige 3 Story-Gruppen beibehalten** (Weg des Champs / Pfad der Legenden /
Straße der Sterne)
- Plus: entspricht der Story-Struktur im Spiel.
- Minus: Fanggebiete lassen sich **nicht** eindeutig einer Story-Gruppe zuordnen. Die
  Westliche Zone 1 gehört z. B. zu Pfad **und** Sterne, deshalb gibt es heute die Dublette.
  Gebiete ohne Boss, also die meisten Zonen, Höhlen und Meere, haben gar keine Gruppe.
  Die Reihenfolge springt zwischen den Gruppen. **Nicht empfohlen.**

**Option B – geografische Gruppen nach Provinz** (Südprovinz / Ostprovinz / Westprovinz /
Nordprovinz / Schlund von Paldea, + „Finale“). So gruppiert auch Bulbapedias Navigation
[B-Template].
- Plus: eindeutig, keine Dubletten. Die Gruppen entsprechen der Karte, was für die spätere
  Karten-Kalibrierung hilfreich ist. Die Einklapp-Mechanik pro Gruppe funktioniert gut.
- Minus: Innerhalb der Story springt man oft zwischen Provinzen (S → W → O → W → N). Die
  „Fortschrittslinie“ ist dann nicht durchgehend.

**Option C – eine Level-basierte Gesamtliste** in Stufen, z. B. „Start (Lv. 5–15)“,
„Stufe 1 (bis Lv. 20)“, „Stufe 2 (bis 30)“, „Stufe 3 (bis 45)“, „Stufe 4 (bis 57)“,
„Finale“, gemäß 3c.
- Plus: passt am besten zur Nuzlocke-Logik (Level-Cap, „nächstes Gebiet“). Die Reihenfolge
  in 3c lässt sich 1:1 umsetzen.
- Minus: Die Stufen sind eine Konvention. Spieler, die eine andere offene Reihenfolge
  spielen, sehen eine „falsche“ Liste.

**Empfehlung des Rechercheurs:** **Option C** mit der Reihenfolge aus 3c, die
Gruppennamen ggf. nach dem Leit-Boss je Stufe. Option B ist die robuste Alternative, falls der
Nutzer Paldea als „offene Welt ohne feste Reihenfolge“ modellieren will.

---

## 4. BOSSE – App heute vs. korrekt

Legende: ✓ = korrekt · ⚠ = kleiner Befund · ✗ = falsch · NEU = fehlt in der App.
Wo die App das Ass-Level als `baseLevel` führt und ein anderes Teammitglied höher ist, steht
das in Klammern (wichtig für Level-Caps).

### 4a. Arenaleiter (erster Kampf)

| App | korrekt (Ass, Lv.) | Tera | Team | Befund | Beleg |
|---|---|---|---|---|---|
| Ronah, Moldrid, Teddiursa 15 | Teddiursa 15 | Käfer* | Micrick 14, Tarundel 14, Teddiursa 15 | ✓ | [PDB], [BF-Moldrid] |
| Colzo, Bolardin, Mogelbaum 17 | Mogelbaum 17 | Pflanze (belegt) | Lilminip 16, Olini 16, Mogelbaum 17 | ✓. Bisafans nennt Mogelbaum Lv. 16, Bulbapedia und PokémonDB nennen 17. **17 ist korrekt.** | [B-Brassius], [PDB], [BF-Bolardin] |
| Enigmara, Fermanca City, Traunmagil 24 | Traunmagil 24 | Elektro* | Voltrel 23, Wampitz 23, Luxio 23, Traunmagil 24 | ✓ | [PDB], [BF-Fermanca] |
| Kombu, Garrafosa City, Krawell 30 | Krawell 30 | Wasser* | Agiluza 29, **Schligdri** 29, Krawell 30 | ✓ (Übersetzer: Wugtrio = Schligdri, nicht Schligda) | [PDB], [BF-Garrafosa] |
| Aoki, Mesclarra, Staraptor 36 | Staraptor 36 | Normal* | Koalelu 35, Dummimisel (Zweisegmentform) 35, Staraptor 36 | ✓ | [PDB], [BF-Mesclarra] |
| Etta, Frigomonta, Riffex 42 | Riffex (Tief-Form) 42 | Geist* | Banette 41, Mimigma 41, Friedwuff 41, Riffex 42 | ✓ | [PDB], [BF-Frigomonta] |
| Tulia, Asarilla, Florges 45 | Florges 45 | Psycho* | Farigiraf 44, Guardevoir 44, Psiopatra 44, Florges 45 | ✓ | [PDB], [BF-Asarilla] |
| Grusha, Montanata, Altaria 48 | Altaria 48 | Eis* | Mottineva 47, Siberio 47, Kolowal 47, Altaria 48 | ✓ | [PDB], [PW-Grusha] |

\* Tera-Typ = Arenatyp. In dieser Sitzung **nur für Colzo per Quelle belegt**, die übrigen
sind allgemein bekanntes Muster (jede Arenaleitung terakristallisiert ihr Ass in den
Arenatyp). Vor Übernahme ggf. stichprobenartig gegenprüfen.

### 4b. Top Vier + Champ (Pokémon-Liga)

| App | korrekt | Team | Befund | Beleg |
|---|---|---|---|---|
| Cay, Suelord 58 | Suelord 58 (Tera Boden*) | Welsar, Camerupt, Donphan, Digdri 57 | ✓ | [BF-Liga], [PDB] |
| Poppy, Granforgita 59 | Granforgita 59 (Tera Stahl*) | Patinaraja, Bronzong, Krarmor, Magnezone 58 | ✓ | [BF-Liga], [PDB] |
| Aoki (Top Vier), Flaminkno 60 | Flaminkno 60 (Tera Flug*) | Tropius, Staraptor, Choreogel (Pompom), Altaria 59 | ✓ | [BF-Liga], [PDB] |
| Sinius, Espinodon 61 | Espinodon 61 (Tera Drache*) | UHaFnir, Tandrak, Drapfel, Maxax 60 | ✓ | [BF-Liga], [PDB] |
| Sagaria, Lumiflora 62 | Lumiflora 62 (Tera Gestein*) | Psiopatra, Arktilas, Gladimperio, Agiluza, Chevrumm 61 | ✓ | [BF-Liga], [PDB] |

\* Die Tera-Typen sind aus dem Gedächtnis und nicht in dieser Sitzung belegt.

### 4c. Herrscher-Pokémon (Pfad der Legenden, Multi-Battle-Partner Pepper → trotzdem Bosskarte, da Herrscher der Gegner ist)

| App | korrekt | Ort korrekt | Befund | Beleg |
|---|---|---|---|---|
| Herrscher der Steinklippe, Klibbe 16, Südl. Zone 3 | Klibbe 16 | Südliche Zone 3 | ✓ | [PW-Herrscher], [B-Titan] |
| Herrscher des weiten Himmels, Adebom 20, „Westl. Zone 1 (Titan)“ | Adebom 20 | Westliche Zone 1 | ✓ Level. ⚠ Ort ist eine Dublette, mit Pinio zusammenlegen. | [PW-Herrscher], [B-Titan] |
| Herrscher des **V**erborgenen Stahls, Schlurm 29, „nordwestlich von Fermanca City“ | Schlurm 29 | **Östliche Zone 3** | ✗ Ortsname. ⚠ Schreibweise „verborgenen“ klein. | [PW-Herrscher], [B-Titan] |
| Herrscher der bebenden Erde, Riesenzahn 45, Brutzelwüste | **Karmesin: Riesenzahn 45 · Purpur: Eisenrad 45** | Brutzelwüste | ✗ **Versionsunterschied fehlt** | [PW-Herrscher], [B-Titan] |
| Herrscher der Drachentäuschung, Nigiragi 57, Caldero-See | Heerashai 56, dann Nigiragi 57 | Caldero-See | ✓. Optional kann Heerashai als Vorstufe in den Notizen stehen. | [PW-Herrscher], [B-Titan] |

Hinweis: [PPX] nennt andere, niedrigere Herrscher-Level (19/28/44/55). PokéWiki und
Bulbapedia stimmen aber überein (16/20/29/45/56+57), daher gelten die App-Werte.

### 4d. Team Star (Straße der Sterne)

Das Starmobil ist **Knattatox** in Bandentyp-Form. Es ist Teil **desselben Kampfes** und wird
als letztes Pokémon geführt [B-Starmobile], [B-Atticus], [B-Eri], [BF-TeamStar].

| App | Team korrekt (dt.) | Starmobil | max. Lv. | Befund | Beleg |
|---|---|---|---|---|---|
| Pinio, Knattatox 20, W1 | Gladiantri 21 | Segin-Starmobil (Unlicht) 20 | 21 | ✓ Ass-Wahl vertretbar. ⚠ Level-Cap: Gladiantri ist 21. | [BF-TeamStar], [B-Giacomo], [SER-Star] |
| Irsa, Knattatox 26, O1 | Qurtel 27 | Schedir-Starmobil (Feuer) 26 | 27 | ✓ / ⚠ wie oben | [BF-TeamStar], [SER-Star] |
| Shugi, Knattatox 32, Schmierhain | Skuntank 32, Sleimok 32, Knattatox (normal) 33 | Tsih-Starmobil (Gift) 32 | 33 | ✓ / ⚠ Höchstes Level ist das normale Knattatox mit 33. | [B-Atticus], [BF-TeamStar] |
| Otis, Knattatox 50, N3 | Azumarill 50, Knuddeluff 50, Backel 51 | Rukbat-Starmobil (Fee) 50 | 51 | ✓ / ⚠ Backel 51 | [BF-TeamStar], [PDB] |
| Rioba, Knattatox 56, N2 | Toxiquak 55, Quartermak 55, Lucario 55, Epitaff 56 | Caph-Starmobil (Kampf) 56 | 56 | ✓ | [B-Eri], [BF-TeamStar] |
| Cosima, Feelinara 63, „Sportplatz“ | Nachtara, Aquana, Blitza, Flamara, Folipurba 62, Feelinara 63 (Tera Fee) | – | 63 | ✓ Ass/Level. ⚠ Ort: Akademie in Mesalona City, Sportplatz nachts. cls „Team-Star-Anführerin“; Bisafans nennt sie „Big Boss“. | [BF-TeamStar], [SER-Star], [PDB] |

Tera bei den Bandenbossen: Keine der abgerufenen Quellen nennt einen Tera-Einsatz. Das ist
**unbelegt**, daher keine Tera-Angabe übernehmen.
cls-Frage: Die App nutzt „Team-Star-Boss“. Laut Präzedenzfall wäre `cls:"Vorstand"` denkbar.
Siehe offene Frage 6.

### 4e. NEU – fehlende Bosse

**Nemila (Rivalin, cls „Rivale“)**, nach [B-Nemona] und [OG-Nemona]. Alle Kämpfe sind
optional bzw. ohne Story-Zwang. Das Ass hängt vom Spieler-Starter ab: Nemila hat immer den
Starter, der **gegen** den Spielerstarter schwach ist.

| # | Auslöser/Ort | Team | Ass (Lv.) je Spielerstarter Felori / Krokel / Kwaks | Tera |
|---|---|---|---|---|
| 1 | Cucharico (Strand) | nur Starter | Kwaks 5 / Felori 5 / Krokel 5 | – |
| 2 | Südliche Zone 1 (vor Mesalona) | Starter 8, Pamo 9 | **Pamo 9** | Pamo → Elektro |
| 3 | beim Betreten der **3. Arena** (ortsvariabel) | Wuffels 21, Pamo 21, Starter-Mittelstufe 22 | Fuentente / Feliospa / Lokroko 22 | Starter-Typ |
| 4 | nach Abschluss der **5. Arena** (Sagaria sieht zu) | Wolwerock 36, Viscora 36, Pamamo 36, Starter-Endstufe 37 | Bailonda / Maskagato / Skelokrok 37 | Starter-Typ |
| 5 | beim Betreten der **7. Arena** | Wolwerock 42, Viscargot 42, Pamamo 42, Starter 43 | Bailonda / Maskagato / Skelokrok 43 | Starter-Typ |
| 6 | **Champ-Kampf, Mesalona City** (nach der Liga; Ende „Weg des Champs“) | Wolwerock, Viscogon (Goodra, Name aus dem Gedächtnis), Dummimisel (Dreisegmentform), Schlurm, Pamomamo 65, Starter 66 | Bailonda / Maskagato / Skelokrok 66 | (unbelegt) |

Weitere Hinweise zu den Nemila-Kämpfen:
- Englische Spezies laut Quellen: Kampf 4 Goomy und Pawmo, Kampf 5 Sliggoo und Pawmot.
  Die deutschen Namen dazu (Viscora, Viscargot, Pamamo, Pamomamo) folgen Bisafans und sind
  dort etwas uneinheitlich, daher vor der Umsetzung gegenprüfen. Die deutschen Namen der
  Starter-Endstufen Bailonda und Skelokrok stammen aus dem Gedächtnis, Maskagato ist durch
  Bisafans belegt.
- Bisafans ordnet die Kämpfe 3–5 festen Städten zu (Bolardin, Asarilla, Frigomonta). Das ist
  eine Konvention von Bisafans. Im Spiel ist der Auslöser die n-te Arena.
- Das Akademie-Ass-Turnier (Lv. 71/72) ist Postgame und keine Bosskarte.

**Pepper (cls „Rivale“)**, nach [B-Arven] und [BF-Cucharico-Pfad]:

| # | Ort | Team | Ass | Befund |
|---|---|---|---|---|
| 1 | Cucharico-Pfad (früh, optional) | Raffel 5 | Raffel 5 | NEU, optional |
| 2 | Cucharico-Pfad, Leuchtturm. Kommt nach allen 5 Herrschern, Abschluss des Pfads der Legenden. | Schlaraffel 58, Austos 59, Halupenjo 60, Tenterra 61, Saltigant 62, Mastifioso 63 | **Mastifioso 63, Tera Unlicht** | NEU. Levels nach Bulbapedia, Bisafans weicht bei den Nicht-Assen ab. |

Pepper ist bei den Herrscher-Kämpfen und in der Zone Null **Partner**. Das gibt keine eigene
Bosskarte.

**Direktor Clavel**: Kampf in der Akademie (Mesalona City) im Finale der Straße der Sterne,
vor dem Kampf gegen Cosima [BF-TeamStar], [B-Clavell].
- Team laut PokéWiki [PW-Clavel], je nach Spielerstarter drei Varianten: immer Kommandutan
  (Oranguru), Rexblisar, Mortipot (Polteageist), dazu zwei aus Hutsassa/Garados/Hundemon, alle
  Lv.60, und als **Ass Lv.61 der Konter-Starter mit Tera seines Typs**: Skelokrok (Tera Feuer),
  Bailonda (Tera Wasser) oder Maskagato (Tera Pflanze).
- Zuordnung Spielerstarter → Ass: Felori → Skelokrok, Krokel → Bailonda, Kwaks → Maskagato
  (Konter-Starter, analog zur Logik des Spiels; PokéWiki beschriftet die Varianten nur nach Version).
- cls-Vorschlag: „Direktor“.

**Finale „Heimweg“ – Zone Null (Labor Null)**, nach [B-AISada] und [BF-ZoneNull]:

| Version | Kampf 1 | Ass | Kampf 2 |
|---|---|---|---|
| **Karmesin** | Antiqua-KI: Kriechflügel, Brüllschweif, Wutpilz, Flatterhaar, Sandfell 66, **Donnersichel 67** | Donnersichel 67 | **Koraidon 72** („Wächter des Paradieses“; Zwangs-Terakristallisierung des Spielers nach Sonnenende) |
| **Purpur** | Futurus-KI: Eisenfalter, Eisendorn, Eisenbündel, Eisenhand, Eisenhals 66, **Eisenkrieger 67** | Eisenkrieger 67 | **Miraidon 72** |

Vorschlag: zwei Bosskarten, „Antiqua-KI/Futurus-KI“ (cls „Professor“) und
„Koraidon/Miraidon“ (cls „Legendäres Pokémon“ o. ä.), beide mit Versions-Override wie bei
Herrscher 4. Die Zuordnung der Paradox-Pokémon von Purpur zur KI kommt von Bisafans. Ob die KI
terakristallisiert, ist **unbelegt**.
Nemila, Pepper und Cosima begleiten in der Zone Null. Es gibt **keine** Kämpfe gegen sie,
also keine Bosskarten.

### 4f. Deutsche Pokémon-Namen der App-Asse

Teddiursa, Mogelbaum, Traunmagil, Krawell, Staraptor, Riffex, Florges, Altaria, Suelord,
Granforgita, Flaminkno, Espinodon, Lumiflora, Klibbe, Adebom, Schlurm, Riesenzahn, Nigiragi,
Knattatox und Feelinara sind alle in den deutschen Quellen in der jeweils passenden
Teamliste belegt ([BF-*], [PW-Herrscher], [BF-TeamStar]). Es gibt keine Verwechslung.

---

## 5. Offene Fragen an den Nutzer (Modellierung)

1. **Gruppierung:** Option A (Story-Pfade), B (Provinzen) oder C (Level-Stufen, Empfehlung)?
   Siehe 3d.
2. **Städte ohne Wildpokémon:** Sollen alle 12 Städte als noCatch-Kacheln geführt werden, oder
   nur die mit Bossen? Ohne Bosse wären das Pratolido, Pinchores und Puerto Marinedo.
   Cucharico könnte als „Starter“-Kachel dienen.
3. **Nemila-Kämpfe 3–5** hängen an der n-ten Arena, nicht an einem Ort. Wie sollen sie in die
   Daten?
   - (a) fest an die Arena der Empfehlungsreihenfolge (Fermanca/Mesclarra/Asarilla)
     hängen, ggf. mit Hinweistext „erscheint bei deiner 3./5./7. Arena“;
   - (b) nur Kampf 1, 2 und 6 als Bosskarten führen.
   Gleiches gilt für Starter-abhängige Asse: Gibt es in der App schon einen
   Mechanismus wie bei Gen 5–8-Rivalen?
4. **Pokémon-Liga-Gelände** hat Wildpokémon. Soll es als eigenes frühes Fanggebiet geführt
   werden, mit der Liga-Bosskachel später als noCatch-Anker? Oder bleibt die Liga reine
   Boss-Kachel?
5. **Meere:** Sollen sie als 4 Einzel-Kacheln oder als 1 Sammelkachel „Meere von Paldea“
   geführt werden? Wo werden sie einsortiert: ab Schwimmfähigkeit (nach Herrscher 2) oder am
   Ende?
6. **cls für Team-Star-Bosse:** Bleibt es bei „Team-Star-Boss“, oder gilt der Präzedenzfall
   `cls:"Vorstand"`? Für Cosima: „Team-Star-Anführerin“ oder „Big Boss“?
7. **Level-Cap-Basis:** Soll `baseLevel` bei Team Star das Starmobil-Level bleiben, oder das
   höchste Teamlevel (Pinio 21, Irsa 27, Shugi 33, Otis 51)?
8. **Optionale Kämpfe:** Sollen Pepper 1 (Raffel 5) und Nemila 1/2 als Bosskarten erscheinen?
   Sie sind im Spiel optional bzw. verlustfrei.
9. **Montanata/Grusha:** Grusha direkt an die Fanggebiet-Kachel „Montanata“ hängen oder eine
   separate noCatch-Kachel „Montanata-Arena“ anlegen? Die Arena-Herausforderung liegt laut
   Level-Route deutlich später als der erste Besuch auf dem Berg.

---

## Grenzen dieser Recherche

- Das WebFetch-Kontingent war während der Recherche erschöpft (100/h). Bulbapedia-Einzelseiten
  zu „Connecting areas“ wurden deshalb **nicht** pro Ort einzeln geprüft. Die Nachbarschaft
  stammt einheitlich aus Bisafans' „Angrenzend“-Abschnitten.
- Die Wildlisten auf Bisafans sind teils abgeschnitten. „Wildpokémon ja“ ist verlässlich,
  Artenzahlen sind nur ungefähr.
- Unbelegt, also aus dem Gedächtnis, sind:
  - Tera-Typen außer bei Colzo, Nemila 2–5, Pepper 2, Clavel (Felori-Variante) und Cosima;
  - die Reiten-Fähigkeiten je Herrscher;
  - die Clavel-Teams bei Krokel/Kwaks;
  - (die zunächst unbelegten deutschen Spezies-Namen wurden vom Übersetzer geprüft, siehe Teil 6).
- Die Wildpokémon am Cucharico-Pfad sind unsicher.

## Quellen

- [B-Lang] https://bulbapedia.bulbagarden.net/wiki/List_of_locations_in_other_languages
- [B-Template] https://bulbapedia.bulbagarden.net/wiki/Template:Paldea
- [B-Titan] https://bulbapedia.bulbagarden.net/wiki/Titan_Pok%C3%A9mon
- [B-Starmobile] https://bulbapedia.bulbagarden.net/wiki/Starmobile
- [B-TeamStar] https://bulbapedia.bulbagarden.net/wiki/Team_Star
- [B-Giacomo] https://bulbapedia.bulbagarden.net/wiki/Giacomo
- [B-Atticus] https://bulbapedia.bulbagarden.net/wiki/Atticus
- [B-Eri] https://bulbapedia.bulbagarden.net/wiki/Eri
- [B-Nemona] https://bulbapedia.bulbagarden.net/wiki/Nemona
- [B-Arven] https://bulbapedia.bulbagarden.net/wiki/Arven
- [B-Clavell] https://bulbapedia.bulbagarden.net/wiki/Clavell
- [B-AISada] https://bulbapedia.bulbagarden.net/wiki/AI_Sada
- [B-Brassius] https://bulbapedia.bulbagarden.net/wiki/Brassius
- [PW-Paldea] https://www.pokewiki.de/Paldea
- [PW-Herrscher] https://www.pokewiki.de/Herrscher-Pok%C3%A9mon
- [PW-Eisorden] https://www.pokewiki.de/Eis-Arenaorden
- [PW-Knusper] https://www.pokewiki.de/Knusperwaldweg
- [PW-Schmierhain] https://www.pokewiki.de/Schmierhain
- [PW-Kristall] https://www.pokewiki.de/Kristallgrotte
- [PW-Grusha] https://www.pokewiki.de/Grusha
- [PW-Clavel] https://www.pokewiki.de/Clavel
- [B-Nemona] (Nachprüfung Übersetzer) bestätigt: „Nemona uses the first partner Pokémon with a type disadvantage to the one the player chooses.“
- [BF-Dex] https://www.bisafans.de/routendex/paldea (sowie Einzelseiten unter /routendex/paldea/*.php:
  mesalona-city, cucharico, cucharico-pfad, meeresbuchthoehle, pratolido, moldrid, bolardin,
  fermanca-city, garrafosa-city, mesclarra, frigomonta, asarilla, pinchores, puerto-marinedo,
  montanata, asarilla-grotte, brutzelwueste, caldero-see, knusperwaldweg, mesclores-passage,
  schmierhain, pokemon-liga, zone-null, suedliche-zone-1…6, westliche-zone-1…3,
  oestliche-zone-1…3, noerdliche-zone-1…3)
- [BF-TeamStar] https://www.bisafans.de/spiele/editionen/karmesin-purpur/team-star.php
- [SER-Star] https://serebii.net/scarletviolet/starfallstreet.shtml
- [PDB] https://www.pokemondb.net/scarlet-violet/gymleaders-elitefour
- [PPX] https://www.powerpyx.com/pokemon-scarlet-violet-all-gym-leaders-titans-team-stars/
- [OG-Nemona] https://outsidergaming.com/pokemon-scarlet-violet-rival-all-nemona-battles/


---

# Teil B: DLCs (Kitakami, Blaubeer-Akademie, Epilog)

- **Türkisgrüne Maske: ZWEI feste Levelstufen, abhängig vom Hauptspiel-Fortschritt.** Ob die Hauptstory
  „Der Heimweg“ (The Way Home, Zone Null / Labor Null) abgeschlossen ist, entscheidet über die Stufe.
  - Vor dem Abschluss liegen Trainer bei ca. Lv 12 bis 38 und Wildpokémon bei ca. Lv 14 bis 37.
  - Danach liegen sie bei ca. Lv 59 bis 76, die Maskonis bei 75 bis 82.
  - Quellen: Bulbapedia „Carmine“ und „Kieran“ (Tabellen „Before/After completing The Way Home“),
    Serebii Pokéarth (Doppel-Level je Spawn), Bisafans-Komplettlösung TTM („Vor Abschluss … ca. Level 12. Danach … mindestens Level 59“),
    game8 („level 10-30 before … 60+ after“).
  - Es gibt keine weiteren Zwischenstufen (z. B. nach Orden). In keiner Quelle ist eine gefunden.
- **Indigoblaue Scheibe: nur EINE Levelstufe.** Alle Quellen nennen jeweils nur einen Levelsatz: Top Vier Lv 77 bis 80, Champ Jo 80 bis 82,
  Terapagos 85. Voraussetzung laut Sportskeeda: Hauptspiel-Story UND Türkisgrüne Maske müssen abgeschlossen sein, deshalb gibt es keine zweite Stufe.
- **Epilog Mo-Mo-Manie:** fest, Lv 79 bis 88 (Serebii „Mochi Mayhem“).

→ **Offene Frage 1** unten: welche TTM-Stufe als `baseLevel` eingetragen werden soll.

---

## A) Die Türkisgrüne Maske / Kitakami

### A1. Existenzprüfung (alle Gebiete)

Quellen: Bisafans-Routendex Kitakami (Übersicht + je Gebietsseite, mit engl. Namen und Nachbarn), PokéWiki „Kitakami“,
Serebii Pokéarth Kitakami (Index + Einzelseiten).
Serebii listet 17 Gebiete, Bisafans 2 Orte + 17 Zonen. Beide Listen decken sich vollständig.

| # | Deutsch (offiziell) | Englisch | Wildpokémon | Nachbarn (Bisafans) | Bemerkung |
|---|---|---|---|---|---|
| 1 | **Midoriya** | Mossui Town | **nein** (nur Geschenk Hisui-Fukano von Gemma) → `noCatch:true` | Oniyama (N), Pfad des Tanzes (O), Kitakami-Straße (S), Apfelhügel (W) | Kämpfe Hana 1+2, Jo 1 |
| 2 | **Kitakami-Kulturzentrum** | Kitakami Hall | **nein** → `noCatch:true` | Oniyama, Mündungsufer, Pfad des Tanzes | Tafel 2; Maskoni Muramasa (Postgame) |
| 3 | **Kitakami-Straße** | Kitakami Road | ja (13 Arten) | Apfelhügel (NW), Midoriya (N), Mündungsufer (O), Wisterienfelder (W) | Ankunft (Bushaltestelle) |
| 4 | **Apfelhügel** | Apple Hills | ja (14) | Gefährten-Platz (N), Midoriya (O), Kitakami-Straße (S), Wisterienfelder (W) | |
| 5 | **Gefährten-Platz** | Loyalty Plaza | **nein** (Bisafans und Serebii ohne Wildtabelle) → `noCatch:true` | Oniyama (N), Apfelhügel | Tafel 1; Jo 4, Hana 3; Epilog: Infamomo |
| 6 | **Pfad des Tanzes** | Reveler's Road | ja (34) | Oniyama (N), Mündungsufer (O), Kulturzentrum (SO), Kitakami-Straße (S), Midoriya (W) | |
| 7 | **Mündungsufer** | Mossfell Confluence | ja (45, inkl. Höhle + Apfelhäuschen: Knapfel/Drapfel/Schlapfel) | Kulturzentrum, Hornschlucht (N), Midoriya, Kitakami-Straße, Pfad des Tanzes | |
| 8 | **Hornschlucht** | Fellhorn Gorge | ja (29, inkl. Höhle am Flugpunkt) | Wildnis von Kitakami (N), Mündungsufer (S), Kulturzentrum (SW), Oniyama (W) | |
| 9 | **Oniyama** | Oni Mountain | ja (50) | fast alle Gebiete | „Hub“-Gebiet |
| 10 | **Kaltwasserkarst** | Chilling Waterhead | ja (15) | nur Oniyama | Höhle im Oniyama |
| 11 | **Kristallsee** | Crystal Pool | ja (12 laut Bisafans, Serebii nennt mehr) | Infernopass (N), Oniyama | Milotic-Kampf (Story) |
| 12 | **Infernopass** | Infernal Pass | ja (5: Smogon, Hunduster, Karpador, Schneckmag, Lichtel) | Oniyama, Kristallsee | Weg zur Schreckenshöhle |
| 13 | **Rachen des Oni** | Oni's Maw | ja (7) | Oniyama, Schreckenshöhle | |
| 14 | **Schreckenshöhle** | Dreaded Den | **nein** (nur Ogerpon, Story-Fang) → `noCatch:true` | Oniyama, Rachen des Oni | Jo 2 + Jo 5, Ogerpon |
| 15 | **Wisterienfelder** | Wistful Fields | ja (31) | Paradiesebene (N), Apfelhügel (O), Oniyama (O), Kitakami-Straße (S) | Benesaru (Wisterienteich) |
| 16 | **Paradiesebene** | Paradise Barrens | ja (22) | Wildnis von Kitakami (O), Oniyama (S), Wisterienfelder (SW) | Tafel 3; Jo 3; Boninu |
| 17 | **Wildnis von Kitakami** | Kitakami Wilds | ja (ca. 54, Nord/Süd/2 Höhlen) | Oniyama, Immerwald (O), Hornschlucht (S), Paradiesebene (W) | |
| 18 | **Immerwald** | Timeless Woods | ja (ca. 34) | Wildnis von Kitakami, Oniyama | Postgame-Quest Ursaluna (Blutmond-Form) |

Kein eigenes Fanggebiet sind: Kristallgrotte (nur Tera-Raid), die „Sechs Kleinode“ (Horn des Oni, Kreis der Erkenntlichkeit, Wisterienteich …).
Das sind PokéWiki-Unterorte innerhalb der obigen Gebiete. Der Wisterienteich liegt in den Wisterienfeldern.

### A2. Reihenfolge-Prüfung (separat)

Ablauf der Story nach Bisafans-Komplettlösung TTM, Bulbapedia Kieran/Carmine (Kampfnummern + Orte), game8-Walkthrough und Thonky:

1. Anreise per Bus → **Kitakami-Straße** → **Midoriya**: Hana 1 (optional, kein Blackout), Jo 1.
2. Drei Tafeln (Wegweiser). Tafel 1 steht am **Gefährten-Platz** (über **Apfelhügel**), Tafel 2 im **Kulturzentrum** (über **Pfad des Tanzes**).
3. **Oniyama** → Schreckenshöhle: **Jo 2** (Lv 15–16).
4. Maskenfest in Midoriya: **Hana 2** (Lv 16–19), erste Begegnung mit Ogerpon.
5. Tafel 3 auf der **Paradiesebene** (über Wisterienfelder oder Apfelhügel): **Jo 3** (Lv 22–25).
6. **Kristallsee** (Oniyama-Gipfel): Kampf gegen Milotic, **Multi-Kampf mit Hana als Partnerin** (Bulbapedia Carmine „First Multi Battle partner“). Man erhält das Kristallfragment.
7. **Jo 4** am Gefährten-Platz (Lv 25–28). Danach stehlen die Gefährten die Masken.
8. **Drei Gefährten in frei wählbarer Reihenfolge** (Thonky, Bisafans), jeweils mit Hana als Partnerin: Boninu auf der Paradiesebene,
   Benesaru auf den Wisterienfeldern, Beatori im Oniyama-Osten. Laut NintendoLife soll man sie in Pokédex-Reihenfolge machen, das ist **[UNSICHER]**.
9. **Jo 5** in der Schreckenshöhle (Lv 33–38, Zugang über den Infernopass laut Thonky), danach Ogerpon (Kampf + sicherer Fang).
10. **Hana 3** am Gefährten-Platz (Lv 33–35, nur wenn Ogerpon im Team ist oder nicht besessen). Rückkehr zum Gemeindehaus, Story-Ende.

Hornschlucht, Mündungsufer, Wildnis von Kitakami, Immerwald, Kaltwasserkarst und Rachen des Oni sind für die Story nicht zwingend.
Sie sind über die Nachbarschaft des Oniyama frei erreichbar, Kitakami ist offen.
Bulbapedias (unfertige) Walkthrough-Gliederung ordnet so: Pt 1 Kitakami Road, Mossui Town, Kitakami Hall, Apple Hills, Loyalty Plaza.
Pt 2 Reveler's Road, Mossfell Confluence, Fellhorn Gorge, Timeless Woods. Pt 3 Kitakami Wilds, Paradise Barrens, Wistful Fields, Chilling Waterhead.

**Vorschlag `KITAKAMI_LOCATIONS`**, eine Gruppe „Kitakami“, hinter Paldea angehängt (vgl. Galar-DLC):

```
["Die Türkisgrüne Maske", [
  "Kitakami-Straße", "Midoriya" (noCatch), "Apfelhügel", "Gefährten-Platz" (noCatch),
  "Pfad des Tanzes", "Kitakami-Kulturzentrum" (noCatch), "Mündungsufer", "Oniyama",
  "Rachen des Oni", "Schreckenshöhle" (noCatch), "Wisterienfelder", "Paradiesebene",
  "Hornschlucht", "Wildnis von Kitakami", "Immerwald", "Infernopass", "Kristallsee",
  "Kaltwasserkarst"
]]
```

Begründung: Die Liste folgt den Story-Stationen (Tafeln → Oniyama/Höhle → Paradiesebene → Kristallsee → Gefährten).
Optionale Gebiete sind dort eingeordnet, wo man auf dem Weg geografisch vorbeikommt.
**Hinweis:** Die Reihenfolge der optionalen Gebiete (Hornschlucht, Wildnis, Immerwald, Kaltwasserkarst) ist nicht eindeutig belegbar.
Bitte vom Nutzer bestätigen lassen.

### A3. Bosse Türkisgrüne Maske

Level-Format: **vor / nach „Der Heimweg“**. Ass = höchstlevelige Pokémon (bzw. das letzte bei Gleichstand).
Vorschlag `cls`: „Rivalin“/„Rivale“.

| id-Vorschlag | Name (dt.) | Ort | Kampfart | Team (dt.) | Ass | Level (vor/nach) | Quelle |
|---|---|---|---|---|---|---|---|
| hana1 | Hana | Midoriya | Einzel, optional (kein Blackout) | Fiffyen, Vulpix, Mortcha | Mortcha | 13 / 60 | Bulbapedia Carmine; Serebii Mossui |
| jo1 | Jo | Midoriya | Einzel, optional (kein Blackout) | Wiesor, Yanma | Yanma | 12 / 60 | Bulbapedia Kieran; PokéWiki Jo |
| jo2 | Jo | Schreckenshöhle | Einzel | Quapsel, Yanma, Wiesenior | Yanma/Wiesenior | 16 / 66 (Quaputzi) | Bulbapedia Kieran; Serebii Dreaded Den |
| hana2 | Hana | Midoriya (Maskenfest) | Einzel | Morpeko, Kikugi, Magnayen, Mortcha | Mortcha | 19 / 64 (Fatalitcha) | Bulbapedia Carmine; Bisafans |
| jo3 | Jo | Paradiesebene | Einzel | Yanma, Quaputzi, Wiesenior, Sirapfel | Sirapfel | 25 / 67 | Bulbapedia; Serebii Paradise Barrens |
| jo4 | Jo | Gefährten-Platz | Einzel | Yanma, Skorgla, Urgl, Sirapfel, Quaputzi | Quaputzi | 28 / 71 (Quappo) | Bulbapedia; Serebii Loyalty Plaza |
| jo5 | Jo | Schreckenshöhle (Kampf um Ogerpon) | Einzel | Tengulist, Yanmega, Sirapfel, Voluminas, Quappo, Skorgro | Quappo | 38 / 72 (Skorgro 76) | Bulbapedia; Serebii; Thonky |
| hana3 | Hana | Gefährten-Platz | Einzel | Magnayen, Morpeko, Vulnona, Matrifol, Fatalitcha | Fatalitcha | 35 / 74 | Bulbapedia; Serebii; Thonky |

Anmerkungen:
- **Hana 2 / Team:** Bulbapedia nennt Swadloon = **Kikugi**. Bisafans schreibt bei Kampf 4 „Folikon“ (= Leafeon), das ist dort wohl ein Fehler.
  Der Abgleich mit Bulbapedia/Serebii ergibt Kikugi (Lv 16), auch beim Kristallsee-Partner. Das Ass Mortcha (Lv 19) ist davon nicht berührt.
- **Jo 2:** PokéWiki nennt Quapsel Lv 15 (vor), nach der Story Quaputzi Lv 66. Damit verschiebt sich das Ass nach der Story (Quaputzi 66).
- **Jo 5:** Das Ass vor der Story ist Quappo (38), danach Skorgro (76). Der Ass-Wechsel je Stufe sollte im Datenmodell bedacht werden (Frage 1).
- **Voluminas** = Probopass (Bulbapedia/Serebii/Thonky: Probopass; Bisafans: Voluminas). Nosepass heißt **Nasgnet** (eigenes Wissen, Übersetzer bitte prüfen).
- Kein Wegweiser-/Tafel-Trainer: An den Tafeln gibt es keine Bosskämpfe. Dort kämpft nur Jo 3 (Paradiesebene).
- **Hana-Multi-Kämpfe** (Kristallsee gegen Milotic, gegen die drei Gefährten) sind Partnerkämpfe. Laut Regel bekommen sie **keine Hana-Bosskarte**.

**Legendäre / Sonderkämpfe (Vorschlag: Hinweis statt Kachel bzw. Bosskarte, siehe Frage 3):**
- **Milotic am Kristallsee:** Story, Multi mit Hana; Postgame-Level 73 (Bisafans). Das Story-Level ist nicht belegt **[UNSICHER]**. → Hinweis.
- **Benesaru (Solo) vor der Schreckenshöhle:** Lv 70 nach der Story (Bisafans Oniyama). Das Story-Level ist nicht belegt.
  game8 listet es als eigenen Kampf. → Hinweis.
- **Die Drei Gefährten als „Riesige“ Herrscher-artige Kämpfe** (alle mit Hana als Partnerin, Ogerpon unterstützt von außen):

| Gefährte | dt. | Ort | Maske | Level (Story) |
|---|---|---|---|---|
| Okidogi | **Boninu** | Paradiesebene (Norden) | Fundamentmaske (Cornerstone) | **[UNSICHER]** |
| Munkidori | **Benesaru** | Wisterienfelder (Wisterienteich, SW) | Brunnenmaske (Wellspring) | **[UNSICHER]** |
| Fezandipiti | **Beatori** | Oniyama-Ost, Ausgang Kaltwasserkarst/Hornschlucht | Ofenmaske (Hearthflame) | **[UNSICHER]** (Thonky: „35/85“, unplausibel) |

  - **Ortskonflikt bei Beatori:** Serebii sagt „Oni Mountain, east side“. Bisafans (Oniyama-Seite) nennt den „Ausgang des Kaltwasserkarst“.
    Thonky und NintendoLife nennen Fellhorn Gorge (Hornschlucht), game8 Chilling Waterhead (Kaltwasserkarst).
    Die Bisafans-Komplettlösung vertauscht zudem Boninu und Beatori (Paradiesebene ↔ Kaltwasserkarst). Das widerspricht der eigenen Routendex-Seite,
    Serebii, PokéWiki und NintendoLife. → Mehrheit: Boninu = Paradiesebene, Beatori = Oniyama (Ost).
  - Hana-Partner-Level: 28 / 70 (Bulbapedia). Die Gegner-Level sind nicht direkt belegt.
  - **Fang nach Story** (Boninu, Benesaru, Beatori am jeweiligen Ort): Lv 70 (Serebii Legendary). Erst nach Story-Ende und Ogerpon-Fang möglich.
- **Ogerpon:** Kampf in der Schreckenshöhle gegen alle vier Masken nacheinander (Ofen, Brunnen, Fundament, Türkisgrün; Bisafans).
  Danach folgt ein sicherer Fang. Level 20 / 70 (Serebii Legendary, Thonky). → **Pflicht-Story-Fang = Hinweis**, keine Kachel.
- **Postgame:** Maskonis (Kitakami Ogre Clan) Lv 75–82, an mehreren Orten, optional.
  Gemma (Fotografin) Lv 68–70, danach Ursaluna (Blutmond-Form) im Immerwald.
  Nemila am Gefährten-Platz Lv 86–87. Der Kampf ist wohl Teil der Mo-Mo-Manie bzw. Postgame, s. u.

---

## B) Die Indigoblaue Scheibe / Blaubeer-Akademie

### B1. Existenzprüfung

Quellen: Bisafans-Routendex Blaubeer-Akademie (Übersicht), PokéWiki „Tera-Kuppel“ (engl. Terarium), Bisafans Canyon-Areal,
Bisafans Höhlensystem Null, Serebii „Area Zero Underdepths“.

| Deutsch | Englisch | Wildpokémon | Bemerkung |
|---|---|---|---|
| **Blaubeer-Akademie** (Ort) | Blueberry Academy | nein → `noCatch:true` | Ankunft: Kampf gegen Tara; Champ-Kampf am Haupteingang |
| **Zentralplatz** | Central Plaza | **nein** (nachgeprüft: nur Items + Trainerin Hana) → `noCatch:true` | Hana-Kampf (ID); grenzt an alle vier Areale |
| **Savannen-Areal** | Savanna Biome | **ja** (nachgeprüft, u.a. Owei, Kokowei, Rihorn, Scherox, Skallyk) | Matt (Top Vier) |
| **Küsten-Areal** | Coastal Biome | **ja** (nachgeprüft, u.a. Tentacha, Galar-Flegmon, Alola-Sleima, Seeper) | Tara (Top Vier) |
| **Canyon-Areal** | Canyon Biome | **ja** (32 + Unterbereiche, Bisafans) | Erin (Top Vier) |
| **Polar-Areal** | Polar Biome | **ja** (nachgeprüft, u.a. Alola-Sandan, Alola-Vulpix, Jurob, Lapras) | Levy (Top Vier) |
| **Elektrolithgrotte** | Chargestone Cavern (belegt) | **ja** (20 Arten, u.a. Magnetilo, Elektek, Porygon, Plusle, Minun, Tanhel) | Höhle unter Polar- und Canyon-Areal |
| **Fackellabyrinth** | Torchlit Labyrinth | **ja** (11 Arten, u.a. Alola-Digda, Magmar, Hydropi, Meteno) | Höhle mittig unter dem Küsten-Areal |
| (Kuppelkern) | Terarium core? | **[UNSICHER]** | laut PokéWiki in der Tera-Kuppel; im Bisafans-Routendex ohne eigene Seite |
| Savannen-/Küsten-/Canyon-/Polar-Platz | Plazas der Biome | nein (Teil des Areals) | keine eigene Kachel |
| **Höhlensystem Null** | Area Zero Underdepths | **keine regulären Wildpokémon** (Bisafans „Durch Gebiet“ leer). Nur fixe Stellar-Tera-Begegnungen (Lumiflora 78, UHaFnir 78, Sandfell 79, Eisendorn 79, Saltigant 80), die Kristalle freiräumen. Ob sie fangbar sind: **[UNSICHER]** | Terapagos (Story) |
| Zone Null / Labor Null | Area Zero / Zero Lab | gehören zum Hauptspiel | nicht neu |

Zugang zum Höhlensystem Null: nach dem Champ-Titel → Klassenzimmer → Sagaria gibt die Indigoblaue Scheibe → Labor Null → Aufzug (Serebii).

### B2. Reihenfolge (separat)

Quellen: Bisafans Blaubeer-Liga + Komplettlösung ID, Serebii Blueberry Elite Four.

1. Ankunft Blaubeer-Akademie: Kampf gegen **Tara** (Plusle 70, Minun 70, Stalobor 72).
2. **Hana** am Zentralplatz (Lv 74–75).
3. **Top Vier: Reihenfolge laut Bisafans frei wählbar.** Jedes Mitglied hat eine Prüfung in seinem Areal.
   - **Matt** (Savanne): scharfes Sandwich.
   - **Erin** (Canyon): Flug-Zeitrennen, 50 BP.
   - **Tara** (Küste): Quiz, 50 BP.
   - **Levy** (Polar): 3 Siege mit in der Tera-Kuppel gefangenen Pokémon, gegen Craig, Ray und Neve (Lv 68).
   - Serebii: „Drayton's challenge is introduced after the Carmine battle“. Möglicherweise ist Levy also erst nach dem Hana-Kampf verfügbar oder story-seitig zuletzt **[UNSICHER]**.
4. **Champ Jo** am Haupteingang, erst nach allen vier.
5. Expedition Höhlensystem Null → **Terapagos**.
6. Epilog **„Die Mo-Mo-Manie“** (siehe B3).

**Empfehlung Gruppen**, je eine eigene Gruppe hinter Kitakami:
`["Die Indigoblaue Scheibe", ["Blaubeer-Akademie"(noCatch), "Zentralplatz"(noCatch), "Savannen-Areal", "Küsten-Areal", "Canyon-Areal", "Polar-Areal", "Elektrolithgrotte", "Fackellabyrinth", "Höhlensystem Null"(noCatch?)]]`.
Die Reihenfolge der vier Areale folgt der Bisafans-Komplettlösung (Savanne → Canyon → Küste → Polar). Bei Serebii steht Küste vor Canyon.
Da die Reihenfolge frei ist, bitte den Nutzer fragen. Wo Elektrolithgrotte und Fackellabyrinth im Ablauf liegen, ist nicht geprüft **[UNSICHER]**.

### B3. Bosse Indigoblaue Scheibe + Epilog

Blaubeer-Kämpfe sind **Doppelkämpfe**. Für den Champ-Kampf ist das belegt (PokéWiki Jo: „Doppelkampf … Blaubeer-Champ“). Für die Top Vier ist es nicht direkt belegt, wird aber erwartet **[UNSICHER]**.

| id-Vorschlag | Name dt. (engl.) | cls-Vorschlag | Ort | Team (dt., Bisafans) | Ass (Tera) | Level | Quelle |
|---|---|---|---|---|---|---|---|
| tara_ankunft | Tara (Lacey) | „Top Vier“ (Vorkampf) – Frage 4 | Blaubeer-Akademie | Plusle, Minun, Stalobor | Stalobor | 72 | Bisafans Komplettl. |
| hana_id | Hana (Carmine) | Rivalin | Zentralplatz | Tukanon, Magnayen, Irokex, Fatalitcha | Fatalitcha | 75 | Bisafans Komplettl. |
| matt | **Matt** (Crispin), Feuer | Top Vier | Savannen-Areal | Hitze-Rotom, Fiaro, Camerupt, Magbrant, Kokowei, Lohgock | Lohgock (Tera Feuer) | 79 | Bisafans Liga; Serebii |
| erin | **Erin** (Amarys), Stahl | Top Vier | Canyon-Areal | Alola-Digdri, Panzaeron, Zytomega, Impoleon, Scherox, Metagross | Metagross (Tera Stahl) | 80 | Bisafans; Serebii |
| tara | **Tara** (Lacey), Fee | Top Vier | Küsten-Areal | Elfun, Granbull, Primarene, Lahmus, Pokusan, Stalobor | Stalobor (Tera Fee) | 80 | Bisafans; Serebii |
| levy | **Levy** (Drayton), Drache | Top Vier | Polar-Areal | Libelldra, Dragoran, Gewaldro, Seedraking, Maxax, Briduradon | Briduradon (Tera Drache) | 80 | Bisafans Liga; Serebii |
| jo_champ | **Jo** (Kieran) | Blaubeer-Champ | Blaubeer-Akademie (Haupteingang) | Dragoran, Quaxo, Fuegro, Porygon-Z, Olangaar, Hydrapfel | Hydrapfel (Tera Kampf) | 82 | Bisafans; Serebii; PokéWiki |
| jo_rematch | Jo (Kieran), Postgame | Rivale, optional | Liga-AG-Raum **[Ort UNSICHER]** | wie Champ | Hydrapfel | 87 | PokéWiki Jo; Serebii Mossui |

- Die Zuordnung dt. ↔ engl. ist über Typ und identische Teams aus Serebii und Bisafans abgesichert: Matt = Crispin, Erin = Amarys, Tara = Lacey, Levy = Drayton.
- Bisafans' Komplettlösung schreibt bei Levy „Dragoran 78, Dragoran 78“. Die Liga-Seite und Serebii nennen Libelldra (Flygon) + Dragoran. → Libelldra.
- „Irokex“ in Hanas ID-Team = Scrafty (Übersetzer; Vorstufe Zurrokex = Scraggy).
- „Zytomega“ in Erins Team = Reuniclus (Serebii-Teamabgleich).
- **Terapagos:** Höhlensystem Null, Lv 85. Jo fängt es zuerst, es bricht aus. Kampf gegen Terapagos (Stellar-Form), Hana und Jo greifen ein, danach folgt ein sicherer Fang (Serebii, Bisafans, PokéWiki).
  → **Pflicht-Story-Fang mit Partnern = Hinweis**, keine Bosskarte.
- **Direktorin/Direktor (engl. Cyrano):** keine der abgerufenen Quellen nennt einen Kampf oder den deutschen Namen **[UNSICHER]**. Nicht als Boss vorschlagen, bevor das belegt ist.
- **Bereich Zone Null:** Bulbapedias Carmine-Inhaltsverzeichnis nennt einen „Area Zero Multi Battle partner“. Das ist ein Partnerkampf, also keine Bosskarte.

**Epilog „Die Mo-Mo-Manie“ (Mochi Mayhem)**
Quelle: Serebii Mochi Mayhem, Bisafans (dt. Name).
Start: alle Storys inkl. erstem Akademie-Ass-Turnier, Mysteriöse Pirsifbeere, Plüschtier bei Momos Gemischtwaren in Midoriya.
Orte: Midoriya, Kap Poco (Hauptspiel), Kulturzentrum, Gefährten-Platz. Keine neuen Wildpokémon.

| Kampf | Ort | Art | Team | Ass/Level |
|---|---|---|---|---|
| Dorfbewohner Shige | Midoriya | **Multi mit Jo** → keine Bosskarte | Ariados, Noctuh | 79 |
| Dorfbewohnerin Aya | Midoriya | ? | Salazzle (dt. Amfira), Victreebel (dt. Sarzenia) | 79 |
| Großvater Yukito | Kulturzentrum | ? | Arbok, Smogmog | 80 |
| Großmutter Hideko | Kulturzentrum | ? | Skelabra, Mamutel | 82 |
| Pepper (Arven) | Midoriya | Doppel (Serebii) | Schlaraffel, Austos, Mastifioso | 83 |
| Cosima (Penny) | Midoriya | Doppel (Serebii) | Nachtara, Folipurba, Feelinara | 85 |
| **Nemila** (Nemona) | Gefährten-Platz | ? | starterabhängig, Ass = Starter Lv 87 | 87 |
| **Infamomo** (Pecharunt) | Gefährten-Platz | Boss (erhöhte KP) | – | 88, danach sicherer Fang → Hinweis |

Die dt. Namen Pepper und Cosima für Arven und Penny stammen aus Bisafans Midoriya („Pepper und Cosima, sechs Pokémon“), ebenso Amfira, Sarzenia, Schlaraffel, Austos und Mastifioso.
Diese fünf Artnamen sind aus eigenem Wissen ergänzt, nicht aus einer abgerufenen Seite **[Übersetzer prüfen]**.
Vorschlag: Mo-Mo-Manie als eigene kleine Gruppe „Epilog: Die Mo-Mo-Manie“, ohne Fangkacheln, mit Nemila als Bosskarte und Infamomo als Hinweis. Siehe Frage 5.

---

## C) Fehlende Spezies (App kennt nur bis #1008)

| Nr. | Deutsch | Englisch | Herkunft | Beleg dt. Name |
|---|---|---|---|---|
| 1009 | Windewoge | Walking Wake | Event / ID (Stellar-Pokémon/Mr. Mampf) | Bisafans-Pokédex |
| 1010 | Eisenblatt | Iron Leaves | Event / ID | Bisafans-Pokédex #1010 |
| 1011 | Sirapfel | Dipplin | TTM (Entw. Knapfel, Sirup-Apfel) | PokéWiki/Bisafans-Teams |
| 1012 | Mortcha | Poltchageist | TTM | Bisafans/PokéWiki-Teams |
| 1013 | Fatalitcha | Sinistcha | TTM | Bisafans |
| 1014 | Boninu | Okidogi | TTM | PokéWiki Kitakami |
| 1015 | Benesaru | Munkidori | TTM | PokéWiki |
| 1016 | Beatori | Fezandipiti | TTM | PokéWiki |
| 1017 | Ogerpon | Ogerpon | TTM | PokéWiki |
| 1018 | Briduradon | Archaludon | ID (Entw. Duraludon) | Bisafans Liga |
| 1019 | Hydrapfel | Hydrapple | ID (Entw. Sirapfel) | Bisafans/PokéWiki |
| 1020 | Keilflamme | Gouging Fire | ID (Karmesin) | Bisafans-Pokédex #1020 |
| 1021 | Furienblitz | Raging Bolt | ID (Karmesin) | Bisafans-Pokédex #1021 |
| 1022 | Eisenfels | Iron Boulder | ID (Purpur) | Bisafans-Pokédex #1022 |
| 1023 | Eisenhaupt | Iron Crown | ID (Purpur) | PokéWiki (Sammelkarte) |
| 1024 | Terapagos | Terapagos | ID | Bisafans/PokéWiki |
| 1025 | Infamomo | Pecharunt | Epilog | PokéWiki Kitakami; Serebii (Loyalty Plaza) |

**Neue Formen** (keine neue Nummer, ggf. für die Sprite-/Formen-Logik): Ursaluna (Blutmond-Form, #901).
Ogerpon hat 4 Masken-Formen, Terapagos die Normal-, Terakristall- und Stellar-Form.
Mortcha und Fatalitcha haben je eine „Imitat“- und eine „Original“-Form, dt. Formnamen **[UNSICHER]**.
Neue Entwicklungen bereits bekannter Arten: Knapfel → **Sirapfel** → **Hydrapfel**; Duraludon (dt. Duraludon) → **Briduradon**.
Alle übrigen Kitakami- und Blaubeer-Dex-Arten sind ≤ #1008, also bereits vorhanden.

---

## D) Übersetzer-Hinweise (zur Gegenprüfung)

- **Hana = Carmine, Jo = Kieran** (PokéWiki Jo, Bisafans). „Ione“ ist kein offizieller Name, bitte nicht verwenden.
- **Brianna = Briar**, **Gemma = Perrin**, **Nemila = Nemona**, **Sagaria = Geeta**.
  Großvater Yukito und Großmutter Hideko heißen wie im Englischen (nur die Namen, Bisafans).
- **Maskonis = Kitakami Ogre Clan** (Bisafans).
- **Die Drei Gefährten = Loyal Three** (PokéWiki: „Drei Gefährten“, Ort „Gefährten-Platz“). NICHT „Treue Drei“.
- Masken: Türkisgrüne Maske (Teal), Ofenmaske (Hearthflame), Brunnenmaske (Wellspring), Fundamentmaske (Cornerstone) (Bisafans).
- Wegweiser heißen in Bisafans' Komplettlösung **„Tafeln“** (engl. signboards).
- Top Vier: **Matt** (Crispin), **Erin** (Amarys), **Tara** (Lacey), **Levy** (Drayton). Champ: **Jo**.
- Tera-Kuppel = Terarium. Areale heißen „-Areal“ (Savannen-Areal usw.), nicht „Biom“.
- Höhlensystem Null = Area Zero Underdepths. Epilog „Die Mo-Mo-Manie“ = Mochi Mayhem. Erweiterung insgesamt „Der Schatz von Zone Null“.
- **Ähnlich klingende Arten:**
  - **Voluminas** = Probopass ≠ **Nasgnet** (Nosepass).
  - **Quapsel** (Poliwag), **Quaputzi** (Poliwhirl), **Quappo** (Poliwrath), **Quaxo** (Politoed). Das sind vier verschiedene Stufen, genau prüfen.
  - **Sirapfel** (Dipplin) ≠ **Schlapfel** (Appletun) ≠ **Drapfel** (Flapple) ≠ **Hydrapfel**.
  - **Skorgla** (Gligar) ≠ **Skorgro** (Gliscor).
  - **Mortcha** (Poltchageist) ≠ **Fatalitcha** (Sinistcha) ≠ **Fatalitee** (Sinistea) ≠ **Mortipot** (Polteageist) (Übersetzer-Korrektur, Beleg PokéWiki Clavel: Polteageist = Mortipot).
  - **Folikon** (Leafeon) ≠ **Kikugi** (Swadloon) ≠ **Matrifol** (Leavanny).
  - **Libelldra** (Flygon) ≠ **Dragoran** (Dragonite).
  - Lahmus: bei Tara laut Bisafans-Liga-Seite **Galar-Lahmus**, laut Serebii nur „Slowbro“. Die Form ist **[UNSICHER]**.
  - Kokowei bei Matt: Normal- oder Alola-Form **[UNSICHER]**.
- **Bisafans-Fehler entdeckt:**
  1. Komplettlösung TTM: „Folikon“ statt Kikugi bei Hana 2.
  2. Komplettlösung TTM: Gefährten-Orte Boninu ↔ Beatori vertauscht.
  3. Komplettlösung ID: „Dragoran, Dragoran“ bei Levy.
  4. Komplettlösung TTM: „Quaputzi 15“ bei Jo 2, wo PokéWiki Quapsel nennt.

---

## E) Offene Fragen an den Nutzer

1. **Levelstufe Türkisgrüne Maske:** Sollen die Bosse das Story-Level vor „Der Heimweg“ (Lv 12–38) oder danach (Lv 59–76) bekommen?
   Oder beide, z. B. `baseLevel` + `postLevel`? Das Ass wechselt teils mit der Stufe (Jo 2: Yanma → Quaputzi, Jo 5: Quappo → Skorgro).
2. **Gruppen:** zwei bzw. drei eigene Regionsgruppen hinter Paldea, analog Galar-DLC?
   Vorschlag: „Die Türkisgrüne Maske“, „Die Indigoblaue Scheibe“ und optional „Epilog: Die Mo-Mo-Manie“.
3. **Drei Gefährten** (Boninu, Benesaru, Beatori): Sie sind Herrscher-artige Riesen-Bosse, aber Multi-Kämpfe mit Hana als Partnerin.
   Bosskarte im Stil der Herrscher-Pokémon (`cls:"Gefährte"`) oder nur ein Hinweis?
   Nach Projektregel wäre es ein Partnerkampf, aber Hana ist hier nicht der Gegner. Es würde also nichts Falsches suggeriert. Empfehlung: Bosskarte. Bitte entscheiden.
4. **Tara-Ankunftskampf (Lv 72):** als eigene Bosskarte oder weglassen? Er ist Pflicht beim Eintreffen.
5. **Mo-Mo-Manie:** Soll der Epilog überhaupt in die App? Er hat keine neuen Fanggebiete. Wenn ja: nur Nemila als Boss?
6. **Höhlensystem Null:** Kachel mit `noCatch:true` (nur für Terapagos-Hinweis/Positionierung) oder gar keine Kachel?
7. **Postgame-Trainer** (Maskonis, Jo-Rückkampf Lv 87, Nemila Lv 86–87 am Gefährten-Platz): aufnehmen, als ans Ende angehängte Kacheln?
8. **Windewoge/Eisenblatt (#1009/1010):** Sie sind keine reinen DLC-Arten (Hauptspiel-Event). Trotzdem gemeinsam mit 1011–1025 ergänzen? Empfehlung: ja.

---

## Quellen

- PokéWiki: https://www.pokewiki.de/Kitakami · https://www.pokewiki.de/Jo · https://pokewiki.de/Tera-Kuppel
- Bisafans-Routendex Kitakami: https://www.bisafans.de/routendex/kitakami. Einzelseiten: midoriya, apfelhuegel, gefaehrten-platz, hornschlucht, immerwald,
  infernopass, kaltwasserkarst, kitakami-strasse, kristallsee, muendungsufer, oniyama, paradiesebene, pfad-des-tanzes, rachen-des-oni,
  schreckenshoehle, wildnis-von-kitakami, wisterienfelder, kitakami-kulturzentrum (.php)
- Bisafans Komplettlösung TTM: https://www.bisafans.de/spiele/editionen/karmesin-purpur/dlc/tuerkisgruene-maske/komplettloesung.php
- Bisafans Komplettlösung ID: https://www.bisafans.de/spiele/editionen/karmesin-purpur/dlc/indigoblaue-scheibe/komplettloesung.php
- Bisafans Blaubeer-Liga: https://www.bisafans.de/spiele/editionen/karmesin-purpur/dlc/indigoblaue-scheibe/blaubeer-liga.php
- Bisafans Routendex Blaubeer-Akademie: https://www.bisafans.de/routendex/blaubeer-akademie · …/canyon-areal.php · https://www.bisafans.de/routendex/paldea/hoehlensystem-null.php
- Bisafans Pokédex (Suchergebnisse): /pokedex/windewoge, /pokedex/eisenblatt, /pokedex/keilflamme, /pokedex/furienblitz, /pokedex/eisenfels
- Bulbapedia: https://bulbapedia.bulbagarden.net/wiki/Carmine · https://bulbapedia.bulbagarden.net/wiki/Kieran · https://bulbapedia.bulbagarden.net/wiki/The_Teal_Mask ·
  https://bulbapedia.bulbagarden.net/wiki/Walkthrough:The_Teal_Mask · https://bulbapedia.bulbagarden.net/wiki/Loyal_Three · Okidogi_(Pokémon).
  Die Charakterseiten werden beim Abruf nach 120k Zeichen abgeschnitten, deshalb fehlen dort die ID-Tabellen.
- Serebii: https://www.serebii.net/pokearth/kitakami/index.shtml · mossuitown · loyaltyplaza · wistfulfields · paradisebarrens · onimountain · crystalpool · dreadedden (.shtml) ·
  https://www.serebii.net/scarletviolet/blueberryelitefour.shtml · https://www.serebii.net/scarletviolet/legendary.shtml ·
  https://www.serebii.net/scarletviolet/mochimayhem.shtml · https://www.serebii.net/scarletviolet/areazerounderdepths.shtml
- Sekundär: https://thonky.com/pokemon-scarlet-violet/the-loyal-three-and-ogerpon · https://game8.co/games/Pokemon-Scarlet-Violet/archives/425695 ·
  https://www.nintendolife.com/guides/pokemon-scarlet-and-violet-the-teal-mask-dlc-walkthrough-where-to-find-the-loyal-three
