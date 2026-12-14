# Nuzlocke Tracker — Tasks

Übergabe-Datei zwischen Projektleiter-Chat (plant, formuliert Tasks) und Programmierer-Chat
(diese Claude-Code-Sitzung, setzt sie um).

**Schreibzugriff (seit 2026-11-06):** Der Projektleiter-Chat hat per fine-grained GitHub-Token
(nur dieses Repo, nur *Contents*) Schreibrecht und trägt Tasks selbst hier ein. Regeln:
1. Der Projektleiter schreibt standardmäßig nur in `TASKS.md`. Doku-Dateien (`CLAUDE.md`,
   `BACKLOG.md`, `IDEEN.md`, `audit_reports/INDEX.md`) nur, wenn der Nutzer ihm einen Task
   ausdrücklich direkt zuweist. App-Code, Daten und `tools/` bleiben immer beim Programmierer-Chat.
2. Projektleiter-Commits sind klein und mit `TASKS:` (bzw. `DOKU:`) präfixiert (z. B. "TASKS: T3 eingetragen").
3. Programmierer macht zu Beginn jeder Arbeit `git pull`, damit er neue Einträge sieht und keine
   Push-Konflikte entstehen, und prüft dann `TASKS.md` auf offene Einträge.
4. Nach Abschluss: Eintrag zu "Erledigte Tasks" verschieben, abhaken und mit Version markieren —
   NICHT löschen (gleiches Prinzip wie `BACKLOG.md`: der Projektleiter soll den Fortschritt
   nachvollziehen können, auch ohne Git-Historie zu durchsuchen).
5. Status-Zwischenstände ("in Arbeit", Rückfragen) darf der Programmierer direkt am Eintrag ergänzen.

**Format pro Task:**
```
- [ ] <Kurztitel> — <Kontext: was soll sich ändern, warum, Bezug zu CLAUDE.md/BACKLOG.md-Stelle
  falls vorhanden> (vorgeschlagen: Projektleiter, YYYY-MM-DD)
```

## Offene Tasks

- [ ] **T6 — Galar-Rechercheaudit inkl. DLC (Rechercheur + Übersetzer), nach T5** — Erster Schritt
  Richtung v2.0: Für Schwert/Schild existiert kein Bericht mehr (`gen8.md` verloren, siehe
  `audit_reports/INDEX.md`), und das DLC ist ausdrückliches v2.0-Kriterium. Der Rechercheur
  erstellt `audit_reports/gen8.md` nach Muster `gen6.md`: Hauptspiel plus Isle of Armor und Crown
  Tundra, Existenz- UND Reihenfolge-Prüfung der Standorte, Bosse/Level/Ass, Präzedenzfall
  Vorstands-Bosskarten (`cls:"Vorstand"`) beachten. Der Übersetzer prüft alle deutschen Namen im
  Bericht. Bericht sofort committen und dem Nutzer zum Gegenchecken vorlegen — noch KEINE Änderung
  am App-Code. (vorgeschlagen: Projektleiter, 2026-11-06)
  **Stand 2026-12-14 (Programmierer):** Bericht `audit_reports/gen8.md` erstellt und committet
  (PR gegen magical-cray). Wartet auf Gegencheck durch Andi und Antworten auf die 4 Fragen in
  Teil 6 — danach Umsetzungs-Task formulieren.

- [ ] **T9 — Benutzer-Sync: mehrere Runs unter einem gemeinsamen Code (Supabase-Schema + UI)** —
  Nutzerfund (Andi, 2026-12-12): zwei Runs heißen beide „Andi", haben aber verschiedene Sync-Codes,
  ein gemeinsames Laden aller Runs ist nicht möglich. Ursache (kein Bedienfehler): Ein Sync-Code
  gehört heute zu genau EINEM Run (`state.syncCode`, eine Zeile in `nuzlocke_saves` pro Code), und
  der Anzeigename ist nur geräte-lokal (`USERNAME_KEY`), nicht in der Cloud. „Laden" ersetzt den
  aktiven Run komplett, ein Anhängen an einen vorhandenen Code gibt es nicht. Gewünscht (Andi hat
  die große Variante gewählt): ein Benutzer-/Sammelcode, unter dem ALLE Runs eines Nutzers
  gesynct werden; auf einem neuen Gerät holt ein Code alle Runs als eigene Spielstände.
  Anforderungen: (1) weiterhin ohne Konto/Login, Sammelcode mit mind. derselben Entropie wie
  heute; (2) Supabase per `apply_migration`: neue Tabelle bzw. Zuordnung Sammelcode→Runs, Zugriff
  nur über neue SECURITY-DEFINER-RPCs (RLS ohne Policies wie bisher), danach
  `get_advisors(type:"security")` (siehe CLAUDE.md "Betrieb/Infrastruktur"); (3) Migration
  bestehender Einzelcodes: einen vorhandenen Run mit eigenem Code an einen Sammelcode anhängen
  können, ohne dass ein Run überschrieben wird; (4) Laden über Sammelcode legt fehlende Runs als
  NEUE Spielstände an und überschreibt nie still einen anderen lokalen Run; (5) Duo-Vergleich,
  Soul-Link und Kurz-PIN/QR, die heute den Einzel-Code nutzen, müssen weiter funktionieren;
  (6) Erklärtext `cloudsync` in den Einstellungen anpassen, Anzeigename ggf. mit in die Cloud.
  Vorgehen: zuerst kurzen Entwurf (Datenmodell, RPCs, UI-Ablauf) dem Nutzer vorlegen, erst nach
  Freigabe umsetzen. Nicht in `BACKLOG.md` vorhanden. Test-Zeilen nach Live-Tests löschen, echte
  Nutzer-Zeilen nie anfassen. (vorgeschlagen: Projektleiter, 2026-12-12)

- [ ] **T7 — Karmesin/Purpur-Rechercheaudit inkl. DLC (Rechercheur + Übersetzer), nach T6** —
  v2.0-Kriterium "alle Editionen vollständig": Für Gen 9 gibt es weder einen Bericht noch Daten zu
  den DLC-Gebieten in der App (BACKLOG.md Abschnitt 1, `audit_reports/INDEX.md` "Fehlende
  Berichte"). Der Rechercheur erstellt `audit_reports/gen9.md` nach Muster `gen6.md`: Hauptspiel
  plus "Die türkisgrüne Maske" (Kitakami) und "Die Indigoblaue Scheibe" (Blaubeer-Akademie),
  Existenz- UND Reihenfolge-Prüfung der Standorte (beide Prüfungsarten einzeln einplanen), Bosse/
  Level/Ass, Präzedenzfall Vorstands-Bosskarten (`cls:"Vorstand"`) beachten. Der Übersetzer prüft
  alle deutschen Namen. Bericht sofort committen und dem Nutzer zum Gegenchecken vorlegen — noch
  KEINE Änderung am App-Code. Vom Nutzer eingeplant, Start erst auf seine Freigabe.
  (vorgeschlagen: Projektleiter, 2026-12-11)
- [ ] **T8 — Alola-Rechercheaudit (Rechercheur + Übersetzer), nach T7** — Der frühere Bericht
  `gen7.md` ging verloren (BACKLOG.md Abschnitt 1, `audit_reports/INDEX.md`). Der Rechercheur
  erstellt `audit_reports/gen7.md` nach Muster `gen6.md` für Sonne/Mond und Ultrasonne/Ultramond:
  Existenz- UND Reihenfolge-Prüfung, Bosse/Level/Ass (inkl. Inselprüfungen/Totems und
  Vorstands-Bosskarten wie Faba/Plumeria). Der Übersetzer prüft alle deutschen Namen. Bericht
  sofort committen und dem Nutzer vorlegen — noch KEINE Änderung am App-Code. Vom Nutzer
  eingeplant, Start erst auf seine Freigabe. (vorgeschlagen: Projektleiter, 2026-12-11)

## Erledigte Tasks

- [x] **T4 — Drei Lücken in `BACKLOG.md` nachgetragen** (erledigt vom Projektleiter auf direkte
  Zuweisung des Nutzers, 2026-11-06, reine Doku → kein `APP_VERSION`-Bump). BACKLOG.md Abschnitt 1
  um Schwert/Schild-DLC, Sinnoh-Exklusivstandorte und Karmesin/Purpur (Gen 9) inkl. DLC ergänzt;
  `audit_reports/INDEX.md` "Fehlende Berichte" um Gen 9 ergänzt.
- [x] **T5 — Subagent-Rollen in CLAUDE.md verankert + `IDEEN.md` angelegt** (erledigt vom
  Projektleiter auf direkte Zuweisung des Nutzers, 2026-11-06, reine Doku → kein
  `APP_VERSION`-Bump). Neuer Abschnitt "Subagent-Rollen" (8 Rollen), `IDEEN.md` mit Ablauf/Format,
  Dateiübersicht ergänzt. Schreibregel des Projektleiters in CLAUDE.md und hier angepasst: Doku-
  Dateien nur bei ausdrücklicher Nutzer-Zuweisung, App-Code/Daten/`tools/` nie.
- [x] **T3 — `audit_reports/INDEX.md` angelegt und Status-Köpfe korrigiert** (erledigt,
  2026-11-06, kein App-Code/-Daten betroffen → kein `APP_VERSION`-Bump). `audit_reports/INDEX.md`
  neu angelegt: listet alle 7 Berichte mit Generation, Thema, Status (per Changelog-Cross-Check
  gegen `nuzlocke-v2-editionen.html` verifiziert, nicht nur README). Dabei drei fälschlich auf
  "noch nicht umgesetzt" stehende Status-Köpfe korrigiert (`gen5.md`→v1.9.38, `gen6.md`→
  v1.9.39/40, `order-gen1-3.md`→v1.9.50 — alle drei waren längst umgesetzt). `BACKLOG.md`
  Abschnitt 1 verweist jetzt auf die neue `INDEX.md` und nennt explizit, dass Alola/Galar
  (Gen 7/8) als einzige Generationen noch gar keinen Bericht in `audit_reports/` haben.
  (vorgeschlagen: Projektleiter, 2026-11-06)
