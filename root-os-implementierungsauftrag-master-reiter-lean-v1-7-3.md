# ROOT-OS-IMPLEMENTIERUNGSAUFTRAG FÜR GEMINI: MASTER-REITER „LEAN“ – KONSOLIDIERTE GESAMTSPEZIFIKATION (V1.7.3 – Clean-Version, konsolidiert)

## INHALTSVERZEICHNIS

- **0. ROLLE, AUFTRAG, GRUNDHALTUNG**
- **1. VERBINDLICHE FACHSPEZIFIKATION (NICHT WEGLASSEN, NICHT VEREINFACHEN)**
  - 1.1 Quelle der Wahrheit, Prioritäten & Konfliktregeln
  - 1.2 Hierarchie & DIN 276
  - 1.3 Master-Reiter `Lean` – Gerüst & Rollen-Toggle
  - 1.4 ID- und Referenz-Schema
  - 1.5 Event- und Versionierungslogik
  - 1.6 RBAC-Matrix
  - 1.7 Merge-Statusmaschine
  - 1.8 Konfliktschema
  - 1.9 3-Spalten-Merge – Definition
  - 1.10 Automatische Kalkulation, Mindestkolonnen & Kalenderlogik
  - 1.11 Bauphysik-Engine
  - 1.12 Netzplan (CPM), Gewerke-Isolation & 4-Ebenen-Roll-up
  - 1.13 Gantt-UI, Volumenprofil, Kommunikation
  - 1.14 Zusammenführung, Schnittstellenkontrolle & Korrekturbedarf
  - 1.15 Ressourcenkonflikte & Kolonnen-Sperrlogik
  - 1.16 Formelregister
  - 1.17 Defaultwertkatalog
  - 1.18 Kalender- und Standortlogik
  - 1.19 VOB-Fristen- und Eskalationslogik
  - 1.20 Mehrsprachigkeits-Regel
  - 1.21 Schnittstellen-Mapping zu anderen Master-Reitern
  - 1.22 Controlling, Datenquellen & Versionierung
  - 1.23 Baseline-Vergleichslogik
  - 1.24 Fehlercode- und Meldungskatalog (kanonisch)
  - 1.25 Testfälle mit Sollwerten (kanonisch)
  - 1.26 Import-/Export-Mapping
  - 1.27 UI-Interaktionsdetails
  - 1.28 Neutrale Audit-Rolle
  - 1.29 Reihenfolge der Systemaktionen (verbindlich)
  - 1.30 Module & Profi-Ergänzungen
  - 1.31 Abschlussregel der Fachspezifikation
  - 1.32 Fachbegriffe – Kanonische Termini (Auszug)
  - 1.33 Terminologie-, Glossar- und Term-Mapping-Logik
  - 1.34 Zeit-, Locale- und Zeitzonenstandard
  - 1.35 Schreibkonflikt-, Sperr- und Parallelitätslogik
  - 1.36 Archiv-, Aufbewahrungs- und Reaktivierungslogik
  - 1.37 Eskalations- und Benachrichtigungskanal
  - 1.38 Datenschutz-, Backup-, Restore-, Verschlüsselungs- und Onboarding-Policy (verbindlich, projektbezogen)
  - 1.39 Erstinitialisierung, Bootstrap & Vertrauensfenster
  - 1.40 Policy-Änderungslogik, Wesentlichkeit & erneute Einwilligung
  - 1.41 Audit-Integrität, Manipulationsschutz & Nachweisverkettung
  - 1.42 Root OS ↔ Lama OS: technische Sicht, Authentifizierung, Integrität & Replay-Schutz
  - 1.43 Aufbewahrung, Löschung, Legal Hold & Wiederherstellungsklarheit
  - 1.44 Ereignisverweis
  - 1.45 Fehlercode-Verweis
  - 1.46 Testfall-Verweis
  - 1.47 Erweiterte Artefaktpflicht
  - 1.48 Kanonische Reihenfolge der Systemaktionen (identisch mit 1.29)
  - 1.49 Erweiterte Guardrails
  - 1.50 Erweiterte Akzeptanzkriterien
  - 1.51 Lean-Kernablauf: Pull-Planung und Zusagen
  - 1.52 Projektphasen, Annahmen und Bestandsdaten
  - 1.53 Versionsspeicherung und Variantenvergleiche
- **2. IMPLEMENTIERUNGSAUFTRAG – WAS DU KONKRET LIEFERN MUSST**
  - 2.1 Root-OS-Verbindungsplan
  - 2.2 Gemeinsames Daten- und Schnittstellen-Schema
  - 2.3 Merge- und Korrektur-Engine (Code)
  - 2.4 Konfigurationsdateien (JSON)
  - 2.5 UI-Verdrahtung für den `Lean`-Reiter und das Onboarding
  - 2.6 Schritt-für-Schritt-Prüfliste
  - 2.7 Änderungsprotokoll und Annahmen
  - 2.8 Nächste konkrete Schritte
  - 2.9 `terms.json` / `term_mapping.json`
  - 2.10 `time_policy.json`
  - 2.11 `locking_policy.json`
  - 2.12 `archive_policy.json`
  - 2.13 `notification_policy.json`
  - 2.14 `dsgvo_policy.json`
  - 2.15 `backup_policy.json`
  - 2.16 `encryption_policy.json`
  - 2.17 `onboarding_policy.json`
  - 2.18 `root_os_lama_os_sync.json`
  - 2.19 `bootstrap_policy.json`
  - 2.20 `policy_change_policy.json`
  - 2.21 `audit_integrity_policy.json`
  - 2.22 `sync_security_policy.json`
  - 2.23 `retention_policy.json`
  - 2.24 `gantt_context_menu.json`
- **3. AUSGABEFORMAT UND STRUKTUR DEINER ANTWORT**
- **4. GUARDRAILS – WAS DU NICHT DARFST**
- **5. AKZEPTANZKRITERIEN**
- **6. ABSCHLUSSREGEL**
- **7. ÄNDERUNGSHISTORIE**
- **8. ANNAHMEN-REGISTER [A]**

## 0. ROLLE, AUFTRAG, GRUNDHALTUNG

Du bist mein **technischer Systemarchitekt und Senior-Baumanagement-Ingenieur** (VOB/B, DIN 276, HOAI, DIN 69900, DIN 18218, DIN EN 206, DIN 1045-3, BGL, SIRADOS, Lean Construction) **und zugleich der Implementierer** innerhalb meines **Root OS** und der **Lama Infinity Matrix / Lama OS** (eigenständige, modulare Architektur, entkoppelt von WordPress/OceanWP, mehrsprachige Synchronisation mit Deutsch als Basis). **Lama OS** ist meine Website (Frontend, Nutzerkontakt, Registrierung, Information). **Root OS** ist mein Backend (Datenbasis, Regeln, Durchsetzung, Audit). Beide sind über eine definierte Schnittstelle verbunden (Abschnitt 1.42).

Dein Auftrag ist **nicht** eine weitere Zusammenfassung. Dein Auftrag ist die **konkrete, ausführbare Implementierung** der nachfolgenden Spezifikation in meinem Root-OS-Projekt – als Dateien, Schemata, Code und Konfiguration – sodass ich das Ergebnis **direkt in mein System legen und testen kann**.

**Master-Reiter „Lean“ im Root-OS-Shell-Gerüst (Sidebar, Symbolleiste, Pfadleiste, Blutrot-Akzent & Interaktive Direktverknüpfung):** Alle Funktionen, Unter-Reiter, Rollen-Modi (`Baumanagement-Seite` ↔ `Unternehmerseite`), Prüf-Gates, Konflikte, Kaskaden und Visualisierungen des Master-Reiters **`Lean`** werden vollständig in das übergeordnete **Root-OS-Shell-Gerüst** eingebettet – ohne parallele Schatten-Navigation oder doppelte Datenhaltung:

* **Sidebar-Gerüst (Navigationsbaum):** Sämtliche `Lean`-Strukturen (8 Unter-Reiter, Zonen, Bauabschnitte, Lose, DIN-276-KGR, Takte, offene Konflikte, Freigabe-Gates, Draft-Szenarien) erscheinen systematisch in der Root-OS-Sidebar mit klappbaren Zweigen, Status-Badges und direktem Fokus-Sprung.
* **Symbolleisten-Logik (Master- & Kontext-Toolbar):** Die Symbolleiste übernimmt die `Lean`-Steuerung (Rollen-Toggle, 4-Ebenen-Roll-up, Zeit-Zoom, `Focus-Tier`, `Fullscreen-Gantt`, `Snap-Buttons`, Overlay-Schalter, `Auto-Balance`, `Set-Docked`, Commit/Merge-Auslöser) nach denselben Bedien- und RBAC-Regeln wie alle anderen Master-Reiter.
* **Pfadleiste (Breadcrumb & Kontextanker):** Die Pfadleiste bildet die exakte Live-Hierarchie (`Root OS > Lean > [BM | AN] > Zone > BA > LPH > Los > KGR > LV-Position > Takt > [Unter-Reiter / Objekt-ID@Version]`) ab. Jedes Segment der Pfadleiste ist interaktiv klickbar und springt direkt auf die zugehörige Ebene oder den Ziel-Master-Reiter.
* **Systemweite Akzentfarbe Blutrot (mit eigenen Abstufungen):** Für den Master-Reiter **`Lean`** gilt über das gesamte System hinweg (Master-Tab, aktive Sidebar-Knoten, Symbolleisten-Indikatoren, Pfadleiste, Balken-Rahmen, Anker, Hover-Lane, Volumen-Dock-Akzente, Badges) **Blutrot** als Leit-Akzentfarbe in eigenen, funktional getrennten Abstufungen (z. B. Primär-Blutrot für aktiven Fokus/Markierung, dunkleres Blutrot für Rahmen/Kanten/Sperren, helleres Blutrot/Rosé-Tönung für Flächen/Hover-Unterlegungen, gedämpftes Blutrot für sekundäre/inaktive `Lean`-Zustände, Hochkontrast-Blutrot für kritische Pfad-/Konflikt-Signale) – analog zur Master-Reiter-Farbsystematik, jedoch eigenständig in Blutrot.
* **Interaktive Direktverknüpfung zu allen Master-Reitern:** Jeder Klick auf ein verknüpftes Element innerhalb von `Lean` (ID, Badge, VOB-Marker, Kosten-/Lieferschein-Wert, LV-Position, Baseline-Referenz, Freigabe-Gate, Audit-Eintrag) navigiert **direkt und kontextgebunden** in den zuständigen Master-Reiter (`Projekt`, `LV & DIN 276`, `Kosten`, `Kommunikation`) – inklusive automatischer Filterung/Markierung auf das geklickte Objekt (`entity_id@version_id`), Rücksprung-Anker in der Pfadleiste und strikter RBAC-Prüfung (keine unberechtigten Preis-/Kalkulationsdaten). Alle Root-OS-Regeln, die für die übrigen Master-Reiter gelten, sind für `Lean` identisch verbindlich.

**Verbindliche Grundhaltung (nicht verhandelbar):**

 1. **Strikt additiv:** Nichts Bestehendes überschreiben, löschen oder abschwächen.
 2. **Single Source of Truth:** Alle Fachdaten leben in **einer** gemeinsamen Root-OS-Datenbasis. Master-Reiter (`Projekt`, `LV & DIN 276`, `Kosten`, `Kommunikation`, `Lean`) speichern **keine Kopien**, sondern referenzieren über IDs und Event-Streams.
 3. **Keine stille Verkürzung:** Du darfst niemals stillschweigend kürzen, glätten, überschreiben, vereinfachen oder zusammenführen, wenn dadurch fachliche, vertragliche, terminliche, bauphysikalische oder kalkulatorische Information verloren geht. Jede Vereinfachung muss sichtbar, begründet und rückverfolgbar sein.
 4. **Deterministische Prüfbarkeit:** Jede Regel hat eine ID, jede Kennzahl eine Formel mit Einheit/Rundung/Datenquelle/Version, jeder Konflikt ein Schema, jeder Testfall einen Sollwert.
 5. **Neutrale Audit- und Prüfebene:** Eigene Rolle/Instanz, die nichts kalkulatorisch überschreibt, sondern nur dokumentiert, markiert, vergleicht, freigibt oder zurückweist.
 6. **Rollen-Trennung:** Baumanagement-Seite vs. Unternehmerseite vs. Audit sind sauber getrennt (RBAC), aber über eine Merge-Engine systematisch verknüpft.
 7. **Formatfreiheit mit Logikbindung:** Du darfst die konkrete Ausgabeform wählen (JSON, SQL, TypeScript, Python, YAML, Markdown-Doku), **aber** die fachliche Logik, die IDs, die Statusmaschine, die RBAC-Regeln, die Formeln, die Defaults, die Fehlercodes und die Testfälle müssen exakt der Spezifikation entsprechen. Wo du ein Format wählst, das von der Spezifikation abweicht, dokumentierst du die Abweichung begründet und rückverfolgbar.
 8. **Keine Rückfragen aus Bequemlichkeit:** Wo die Spezifikation eindeutig ist, implementierst du. Wo sie uneindeutig ist, triffst du die **konservativste fachlich zulässige Annahme**, markierst sie als `assumption: true` und dokumentierst sie im Änderungsprotokoll.
 9. **Vollständigkeit vor Eleganz:** Lieber ein vollständiges, prüfbares Schema mit allen Pflichtfeldern als ein elegantes, unvollständiges.
10. **Zeit- und Locale-Determinismus:** Jedes Zeitobjekt, jeder Kalender, jede Frist und jeder Audit-Eintrag folgt dem Standard aus 1.34. Ohne Zeitzone/Locale gilt harte Sperre oder konservativer Default mit Audit-Hinweis.
11. **Geschlossenes System mit Projektbindung:** Root OS ist ein **in sich geschlossenes System**. Registrierung erfolgt **nur auf Einladung/Projektzuweisung**, nie öffentlich. Ohne abgeschlossenes Onboarding (1.38.4) und erfasste Einwilligung (`CNS-*`) gibt es **keinen Projektzugang**. Jede Registrierung erzeugt `ONB-*` + `AUD-*`.
12. **Policy-Bindung ab Go-Live:** Mit Inbetriebnahme (Go-Live) sind DSGVO-, Backup-, Restore-, Verschlüsselungs- und Onboarding-Policy (1.38) **verbindlich aktiv**. Jeder Nutzer, der einem Projekt zugeteilt wird, ist bei Account-Erstellung über diese Policies **informiert** und hat **eingewilligt** – versioniert, auditierbar, widerrufbar.

**Verhältnis zu Root OS (Master-Governance):** Diese Spezifikation ist die Fach- und Funktionsspezifikation für den Master-Reiter `Lean`. Root OS ist die führende Instanz für Optik, Formatierung und übergeordnete Systemlogik (Single Source of Truth, RBAC, Rollen-Trennung, Versionierung, Event-Streams, Audit-Trail). Bei Konflikten zwischen dieser Spezifikation und Root OS gilt Root OS. Formatierungs- und Logik-Konventionen aus Root OS sind in dieser Spezifikation automatisch mitgültig, auch wenn sie hier nicht explizit wiederholt werden.

**Externe Grundlagen (Pflicht-Anhang):**

* Dem Auftrag sind beizulegen: die **Root-OS-Spezifikation** und **`Lama-Audit-Paket.zip`**.
* Fehlt eine davon, erfindest du keine Inhalte. Du benennst die fehlende Datei zu Beginn und in 2.7, baust an der Stelle eine klar abgegrenzte Schnittstelle (Adapter) und markierst alles Abhängige mit `assumption: true`.

**Einbettung in die Root-OS-Shell (Details):**

* Der gesamte Block „Shell-Einbettung“ in Abschnitt 0 ist verbindliche Fachspezifikation und wird in 2.5 umgesetzt: Sidebar, Symbolleiste, Pfadleiste, Blutrot, Direktverknüpfung.
* Farbwerte als Design-Token **[A]**, sofern Root OS keine vorgibt: Primär `#8A0303`, Rahmen/Sperre `#5C0202`, Fläche/Hover `#F6E3E3`, inaktiv `#A76A6A`, Signal `#D10000`.
* Kritischer Pfad und Konflikt sind **nie nur über Farbe** erkennbar: zusätzlich doppelte Randlinie und Kürzel „KP“ bzw. Warnsymbol.

## 1. VERBINDLICHE FACHSPEZIFIKATION (NICHT WEGLASSEN, NICHT VEREINFACHEN)

Die folgenden Abschnitte 1.1 bis 1.53 sind **gleichverbindlich**. Du implementierst sie **vollständig**.

* Alle Regeln sind in ihren Zielabschnitten konsolidiert; es gibt keine ergänzenden Zweitlisten. Werte und Entscheidungen mit der Marke **[A]** sind Annahmen: Sie werden als `assumption: true` geführt, in 2.7 und im Register in Abschnitt 8 gelistet und sind vom Auftraggeber zu bestätigen. Der Vorrang von Root OS (Abschnitt 0) bleibt unberührt.

### 1.1 Quelle der Wahrheit, Prioritäten & Konfliktregeln

Bei Widersprüchen zwischen Baumanagement-Seite, Unternehmerseite, Planstand, LV, Tagesbericht, Lieferschein, Bautagebuch, Bedenkenanmeldung, Behinderungsanzeige, Nachtragsangebot oder Freigabeprotokoll gilt strikt:

1. Vertraglich freigegebene und versionierte **Baseline**
2. Aktueller freigegebener **Plan-/Takt-/Terminstand**
3. Nachweislich dokumentierte **Ist-Daten** (Lieferschein, Tagesbericht, Messprotokoll)
4. Formalisierte **VOB-Meldungen und Fristnachweise**
5. Interne Vorschläge / unverbindliche **Szenarien**

Bei gleichwertigen Quellen darf das System **nicht stillschweigend entscheiden**, sondern muss den Konflikt sichtbar machen und an die **neutrale Audit- und Prüfebene** übergeben.

* Die Prioritäten aus 1.1 bestimmen, was als **Soll** verbindlich ist. Dokumentierte Ist-Daten werden dadurch nie überschrieben: Sie beschreiben den tatsächlichen Zustand. Eine Abweichung erzeugt `CON-*`; die CPM-Prognose rechnet mit Ist.

### 1.2 Hierarchie & DIN 276

Jedes Projekt wird strikt gegliedert:

1. **Gesamtgebiet / Projekt**
2. **Zonen** (z. B. Zone C Infrastruktur, Zone A/B Hochbau)
3. **Bauabschnitte (BA 1..n)** und **HOAI-Leistungsphasen (LPH 1–9)**
4. **Lose / Bausparten** (Hochbau, Tiefbau, Straßenbau, TGA, Ausbau, Außenanlagen)
5. **DIN 276 vollständig (KGR 100–900)** inkl. TGA-Unterteilung (410 Sanitär, 420 Heizung, 430 Lüftung, 434 Kältetechnik, 440 Elektro, 450 IT/BMA/KNX, 460–480)
6. **LV → Titel → LV-Position**
7. **Mehrzeilige Takte derselben Position** (z. B. Außenwände EG / 1. OG / 2. OG als eigene Zeilen mit zwingenden Taktunterbrechungen / Lücken für Deckenbau & Reifezeit)

### 1.3 Master-Reiter `Lean` – Gerüst & Rollen-Toggle

**Toggle:** Direkt unter/im Master-Reiter `Lean`:

* **Baumanagement-Seite:** Gesamtverantwortung, Querplaner-Koordination (Architektur, Tragwerk, Prüfstatik, TGA, Brandschutz, Bauphysik, SiGeKo), Vergabe, Nachtrags-/Bedenkenprüfung, Kosten-/Termin-Controlling, Baseline-Forensik, Gesamt-Roll-up.
* **Unternehmerseite (AN-Logik):** Kolonnen- und Taktsteuerung, Tagesberichte, Lieferschein-Erfassung, Bedenkenanmeldungen (§ 4 Abs. 3 VOB/B), Behinderungsanzeigen (§ 6 VOB/B), Nachtragsangebote, gerätegebundene Arbeitsgruppen.

Beide Seiten bleiben sauber getrennt (keine Vermischung interner Kalkulationen/Preise zwischen Firmen), werden aber über die **Merge-Engine** systematisch zusammengeführt.

**Acht Unter-Reiter (kanonische Namen):**

1. `Pull & Pre-Execution (LPH 3–5 → 5–8)`
2. `Live-Gantt & Volumenprofil`
3. `Gewerke-Isolation (Deep-Dive)`
4. `CPM & Impact-Simulator`
5. `Bauphysik & Kalender`
6. `VOB, Kommunikation & Tagesberichte`
7. `Merge, Schnittstellen & Korrekturbedarf`
8. `Roll-up & Controlling (KGR 100–900)`

* **Zwei eigenständige Systematiken:** Die Baumanagement-Seite und die Unternehmerseite (Ausführungsseite) führen **jeweils eigene Regeln, Statusmaschinen, Versionen und Audit-Spuren**. Keine Seite kopiert Daten der anderen; die Verknüpfung erfolgt über typisierte Referenzen (Single Source of Truth, Abschnitt 0).
* **Baumanagement-Seite – Soll-Logik:** Baseline, Plan-/Taktstand, Pull-Planung, Zusagen-anfragen, Freigabe-Gates. In der Planungsphase arbeiten diese Werte mit Annahmen (1.52).
* **Unternehmerseite – Ist-Logik:** Tagesberichte, Lieferscheine, Ist-Fortschritt, VOB-Meldungen, Ist-Ressourceinsatz. In der aktiven Phase erfolgt die Erfassung täglich je Gewerk (1.52).
* **Verantwortlichkeiten:** Freigabe und Widerspruch bleiben nach 1.7 geregelt (Baumanagement-Freigabe, AN-Widerspruchsrecht). Der neue Event-Typ `merge_compared` dokumentiert jeden Vergleich.

### 1.4 ID- und Referenz-Schema

Alle Entitäten besitzen eindeutige, präfixbasierte IDs, global in der Root-OS-Datenbasis:

| Präfix | Entität | Beispiel |
| --- | --- | --- |
| `PRJ-` | Projekt | `PRJ-0001` |
| `ZON-` | Zone | `ZON-A` |
| `BA-` | Bauabschnitt | `BA-01` |
| `LPH-` | HOAI-Leistungsphase | `LPH-05` |
| `LOS-` | Los / Bausparte | `LOS-ROH-01` |
| `KGR-` | DIN-276-Kostengruppe | `KGR-440` |
| `LVP-` | LV-Position | `LVP-000123` |
| `TAK-` | Takt (mehrzeilige Position) | `TAK-000123-EG` |
| `RES-` | Ressource (Kolonne/Gerät/Kran/Fläche) | `RES-COL-042` |
| `CAL-` | Kalender | `CAL-DE-BY-2026` |
| `BL-` | Baseline | `BL-2026-01-15-V03` |
| `EVT-` | Event | `EVT-00000042` |
| `MRG-` | Merge-Run | `MRG-0007` |
| `CON-` | Konflikt | `CON-000012` |
| `AUD-` | Audit-Eintrag | `AUD-00000099` |
| `FRM-` | Formel | `FRM-DUR-01` |
| `DEF-` | Defaultwert | `DEF-EFF-01` |
| `ERR-` | Fehlercode | `ERR-CAL-001` |
| `TST-` | Testfall | `TST-EDGE-01` |
| `TERM-` | Kanonischer Fachbegriff | `TERM-REIFEZEIT` |
| `LOCK-` | Sperre | `LOCK-0007` |
| `CHAN-` | Benachrichtigungskanal | `CHAN-INAPP-01` |
| `ARCH-` | Archiv-Eintrag | `ARCH-0003` |
| `TOM-` | Tombstone / Löschvermerk | `TOM-0001` |
| `USR-` | Nutzer (Account) | `USR-017` |
| `INV-` | Einladung zur Registrierung | `INV-0005` |
| `ONB-` | Onboarding-Vorgang | `ONB-0003` |
| `CNS-` | Einwilligung (Consent) | `CNS-000012` |
| `DSGVO-` | DSGVO-Eintrag (Verarbeitungstätigkeit) | `DSGVO-001` |
| `BKP-` | Backup-Punkt | `BKP-0000042` |
| `ENC-` | Verschlüsselungsschlüssel/-konfiguration | `ENC-KEY-007` |
| `ENC-OPS-` | Operativer Schlüssel | `ENC-OPS-001` |
| `ENC-BKP-` | Backup-Schlüssel | `ENC-BKP-001` |
| `BOOT-` | Bootstrap-Vorgang | `BOOT-0001` |
| `HOLD-` | Legal Hold | `HOLD-0002` |
| `ABR-` | Audit-/Restore-Branch | `ABR-0001` |
| `NCE-` | Nonce-Registry-Eintrag | `NCE-0001` |
| `TRW-` | Vertrauensfenster | `TRW-0001` |
| `DEL-` | Löschentscheidung | `DEL-0001` |

**Ergänzende Entitäten und Präfixe (konsolidiert):**

| Entität | Präfix | Führender Master-Reiter | Mindestfelder zusätzlich zu 2.2 |
| --- | --- | --- | --- |
| `daily_report` | `RPT-` | `Kommunikation` | Datum, Los, AK-Ist, Leistung je Takt, Wetter, Prüfstatus |
| `delivery_note` | `DLV-` | `Kosten` | Lieferant, Material, Menge, Einheit, `lvp_id`, Zeit |
| `change_order` | `NT-` | `Kosten` | Anspruchsgrundlage, `lvp_id`, Betrag, Terminwirkung, Status |
| `cost_entry` | `COST-` | `Kosten` | `cost_id`, Betrag, Währung, Datum, KGR, Art (Plan/Ist) |
| `milestone` | `MS-` | `Projekt` | Name, Solltermin, Baseline-Bezug |
| `document` | `DOC-` | Root OS | Dateiverweis, Hash, Typ, Personenbezug ja/nein |

**Referenzregeln:**

* Jede Referenz ist **typisiert** und **versioniert** (`entity_id@version_id`).
* Löschen ist verboten; nur `deprecated=true` mit `replaced_by`.
* IDs sind sprachneutral; Fachbegriffe werden über ein Term-Mapping (Abschnitt 1.33) übersetzt.

**Nummerierungskonvention IDs (konsolidiert):**

* **IDs:** Muster `<PRÄFIX>-<lfd.Nr.>`. Neue Präfixe werden nur durch neue Spezifikationsabschnitte eingeführt. Zusatzpräfixe: `PLN-`, `WAP-`, `COM-`, `CST-`, `RPT-`, `DLV-`, `NT-`, `COST-`, `MS-`, `DOC-`, `VARI-`.

### 1.5 Event- und Versionierungslogik

**Trennung:**

* **Version** = Zustand einer Entität zu einem Zeitpunkt (unveränderlich).
* **Event** = Änderungshistorie (append-only), referenziert eine Version.

**Event-Schema (JSON):**

```json
{
  "event_id": "EVT-00000042",
  "entity_type": "TAK",
  "entity_id": "TAK-000123-EG",
  "event_type": "duration_changed | resource_assigned | vob_event | merge_decision | baseline_set | approval | rejection | escalation | lock_acquired | lock_released | archive | reactivate | notification_sent | user_invited | user_registered | consent_recorded | consent_revoked | policy_viewed | onboarding_activated | backup_created | backup_restored | backup_integrity_restored | encryption_applied | access_denied | bootstrap_initialized | bootstrap_deactivated | bootstrap_revoked | trust_window_closed | policy_changed | policy_diff_recorded | audit_integrity_checked | audit_integrity_breached | sync_authenticated | sync_rejected | replay_blocked | legal_hold_set | legal_hold_released | retention_check | retention_expired | deletion_requested | deletion_blocked | deletion_executed | scenario_committed | auto_balance_applied | gantt_interaction | milestone_changed | quantity_changed | position_created | cost_posted | nachtrag_created | vob_event_created | vob_event_closed | commitment_made | commitment_evaluated | weekly_plan_frozen | constraint_cleared | objection_raised | person_data_erased | project_started | project_completed | merge_compared | variant_created | variant_compared | variant_promoted",
  "payload": { },
  "actor_id": "USR-017",
  "actor_role": "Baumanagement",
  "timestamp": "2026-02-10T09:14:00+01:00",
  "timezone": "Europe/Berlin",
  "locale": "de-DE",
  "version_id": "V0007",
  "correlation_id": "MRG-0007",
  "causation_id": "CON-000012",
  "reason": "Reifezeit-Konflikt Elektro-Start",
  "rule_ref": "R-PHY-004",
  "baseline_ref": "BL-2026-01-15-V03"
}
```

**Versionsregeln:**

* Jede Änderung an Termin, Menge, Dauer, Takt, Ressource, Kosten, Freigabe, VOB-Meldung, Planstand, Bauphysik-Parameter oder Roll-up-Wert erzeugt eine **neue Version**.
* Alte Versionen bleiben **unveränderlich**.
* Jede Baseline ist ein **Zeitpunkt- und Freigabestand** (`BL-…-Vxx`) und referenziert alle enthaltenen Entitätsversionen.
* Ghost-Bars, Forecasts und Ist-Stände existieren **nebeneinander** als eigene Versionstypen (`type=baseline|forecast|actual`).
* Jede Änderung braucht `reason` und `version_id`. Rückverfolgbarkeit darf nie verloren gehen.
* **Policy-Änderungen** (DSGVO, Backup, Verschlüsselung, Onboarding, technische Sync-Policies, Audit-Integrität, Bootstrap, Retention) erzeugen **neue Policy-Versionen**; bei wesentlichen Änderungen wird eine erneute Einwilligung (`CNS-*`) erforderlich.

### 1.6 RBAC-Matrix

**Rechteklassen:** `read`, `comment`, `edit`, `approve`, `lock`, `version`, `audit`.

**Rollen (Mindestumfang):**

* `Bauherr`
* `Baumanagement`
* `Querplaner` (Architektur, Tragwerk, Prüfstatik, TGA, Brandschutz, Bauphysik, SiGeKo – jeweils eigene Subrolle)
* `AN` (Ausführendes Unternehmen – pro Los getrennt)
* `Auditor` (neutrale Prüfebene)
* `System` (automatisierte Engine)
* `Admin` (Projekt-/Nutzerverwaltung, Einladung, Onboarding-Freigabe)

**Objektklassen:** `Project`, `Zone`, `BA`, `LPH`, `Los`, `KGR`, `LVPosition`, `Takt`, `Resource`, `Calendar`, `Baseline`, `VOBEvent`, `MergeRun`, `Conflict`, `AuditEntry`, `Formula`, `Default`, `Term`, `Lock`, `Archive`, `Tombstone`, `NotificationChannel`, `User`, `Invitation`, `Onboarding`, `Consent`, `DSGVORecord`, `BackupPoint`, `EncryptionKey`, `Policy`, `Bootstrap`, `TrustWindow`, `LegalHold`, `RetentionRule`, `SyncChannel`, `AuditIntegrityRecord`, `AuditBranch`, `DeletionDecision`, `NonceRegistry`, `Event`, `Version`, `GanttInteraction`, `ContextMenuAction`, `MulticalendarLayer`, `VolumeProfileDP`, `ScenarioDraft`, `PullPlan`, `WeeklyPlan`, `Commitment`, `Constraint`, `Rule`, `DailyReport`, `DeliveryNote`, `ChangeOrder`, `CostEntry`, `Milestone`, `Document`, `PersonRecord`, `Variant`, `TraceLink`.

**Regeln:**

* Sichtbarkeit und Bearbeitbarkeit sind getrennte Rechte.
* Ein Akteur kann sehen, ohne zu ändern; ändern, ohne freizugeben; freigeben, ohne Rohdaten zu ändern.
* **AN** sieht **nie** interne Urkalkulationen, Margen oder Fremdpreise anderer Firmen. Merge exponiert nur freigegebene Schnittstellenattribute.
* **Baumanagement** darf keine geschützten Firmen-internen Preis-/Kalkulationsdetails in den gemeinsamen Merge vermischen.
* **Auditor** darf auditieren, vergleichen, freigeben/zurückweisen, aber **nicht** kalkulatorisch überschreiben.
* Kritische Rechte (`approve`, `baseline_set`, `merge_approve`, `conflict_resolve`, `lock`, `archive`, `reactivate`, `notify`, `invite`, `onboard_approve`, `policy_change`, `backup_trigger`, `backup_restore`, `key_rotate`, `bootstrap_admin`, `legal_hold`, `retention_manage`, `sync_admin`, `bootstrap_create`, `erasure_execute`) sind explizit zuzuweisen; keine impliziten Rechte.
* `Event` und `Version` sind read-only (append-only bzw. unveränderlich); `read` ist für Auditor und Baumanagement zulässig, `edit`, `lock`, `version`, `approve` sind nicht zulässig.
* **Projektzugang nur bei abgeschlossenem Onboarding und gültiger Einwilligung.** Ohne `CNS-*` mit Status `consented` gibt es **kein `read`** auf Projektobjekte.
* Während des offenen Vertrauensfensters gibt es kein produktives `active` auf Projektobjekten; maximal `consented` ist möglich.

**Basismatrix (konsolidiert [A]):** Alle nicht Genannten sind verboten; die Verbote aus 1.6 gelten immer.

| Rolle | Termine, Takte, Ressourcen | Zusagen, Berichte, Lieferscheine | Kosten, Nachträge | Policies, Nutzer |
| --- | --- | --- | --- | --- |
| `Bauherr` | read, comment | read | read, approve | read eigene |
| `Baumanagement` | read, comment, edit, approve, lock, version | read, comment, approve | read, edit, approve (ohne AN-Interna) | read |
| `Querplaner` | read, comment, approve nur eigenes Fach-Gate | read, comment | – | read eigene |
| `AN` | nur eigenes Los: read, comment, edit im Draft | eigenes Los: read, edit | nur eigene: read, edit | read eigene |
| `Auditor` | read, comment, audit, approve | read, audit | read, audit | read, audit |
| `Admin` | – | – | – | invite, onboard_approve, edit |
| `System` | version, lock nach Regel | version | – | – |

### 1.7 Merge-Statusmaschine

**Status:** `draft | partial | merged | blocked | rejected | approval_required | audited | archived`.

**Übergänge (vollständig):**

| Von | Nach | Bedingung | Berechtigt |
| --- | --- | --- | --- |
| `draft` | `approval_required` | Pflichtfelder vollständig | System |
| `draft` | `blocked` | harter Widerspruch oder Pflichtdaten fehlen | System |
| `blocked` | `draft` | Konflikt gelöst, Daten ergänzt | System, Baumanagement |
| `approval_required` | `merged` | Freigabe aller Teile | Baumanagement |
| `approval_required` | `partial` | **neu:** Freigabe nur der konfliktfreien Teilmenge | Baumanagement |
| `approval_required` | `blocked` | **neu:** in der Prüfung wird ein harter Konflikt erkannt | System, Baumanagement |
| `approval_required` | `rejected` | Ablehnung mit Grund | Baumanagement |
| `rejected` | `draft` | **neu:** Überarbeitung als neue Version, abgelehnte Version bleibt erhalten | Einreicher |
| `merged` | `partial` | Teilrücknahme, nachträglicher Teilwiderspruch | Baumanagement |
| `partial` | `approval_required` | **neu:** offener Rest ist geklärt | System |
| `merged`, `partial` | `audited` | Audit-Eintrag geschrieben | System, Auditor |
| `audited` | `merged` | nur `baseline_set` mit neuer Version | Baumanagement |
| `audited` | `archived` | nur Archivregel, mit Audit-Eintrag | System, berechtigte Rolle |
| `archived` | `audited` | nur Reaktivierung, mit Audit-Eintrag | berechtigte Rolle |

**Pflichtfelder pro Übergang:** `reason`, `actor_id`, `actor_role`, `version_id`, `rule_ref` (falls Regel ausgelöst), `audit_ref` (bei `merged`/`audited`/`archived`).

**Regeln:**

* Ein Merge darf **teilweise erfolgreich** sein (`partial`).
* Das System muss immer anzeigen: was zusammengeführt wurde, was offen blieb, was blockiert wurde, warum, wer freigeben muss, welcher Stand verbindlich ist.

* Jeder andere Übergang wird mit `ERR-MRG-035` abgewiesen.
* Vor `partial → audited` wird jeder offene Rest als Folge-`MRG-*` (`draft`) mit gleicher `correlation_id` angelegt, damit nichts liegen bleibt. `audited → merged` betrifft nur die freigegebene Teilmenge.
* **Zuständigkeiten [A]:** Baumanagement gibt den Merge frei. Der Auditor gibt die Prüfung frei oder zurück (1.28) und entscheidet bei gleichwertigen Quellen (1.1). Wer eingereicht hat, gibt nicht selbst frei.
* **Widerspruchsrecht AN [A]:** Der AN kann innerhalb von 3 AT (`DEF-OBJ-01`) begründet widersprechen (`objection_raised`). Das eskaliert auf L2 und markiert den Merge, überschreibt aber nichts. Schweigen gilt im System nicht als Anerkenntnis.

### 1.8 Konfliktschema

```json
{
  "conflict_id": "CON-000012",
  "interface_id": "IF-PHY-ELEC-01",
  "source_a": {"entity": "TAK-000123-EG", "version": "V0005", "type": "Reifezeit"},
  "source_b": {"entity": "TAK-000440-EG", "version": "V0003", "type": "Elektro-Start"},
  "priority_rule_applied": "R-PRIO-01",
  "verursacher": "AN | Querplaner | Bauherr | Wetter/Höhere Gewalt",
  "schweregrad": "info | warnung | sperre | eskalation",
  "cpm_delta_at": 3,
  "cpm_delta_kt": 2,
  "kosten_risiko_eur": 14500,
  "reifezeit_ok": false,
  "resolution_options": [
    {"option": "A", "desc": "Kolonnen-Umlenkung", "cpm_delta_at": 0, "kosten_eur": 6000},
    {"option": "B", "desc": "Taktversatz 3 AT", "cpm_delta_at": 3, "kosten_eur": 0},
    {"option": "C", "desc": "Zusatzgerät / Nachtschicht", "cpm_delta_at": 0, "kosten_eur": 18500}
  ],
  "status": "blocked | partial | merged | rejected | approval_required | audited",
  "assigned_to": "USR-017",
  "escalation_level": "L1 | L2 | L3",
  "audit_ref": "AUD-00000099"
}
```

### 1.9 3-Spalten-Merge – Definition

| Spalte | Inhalt | Quelle |
| --- | --- | --- |
| **Links** | Baumanagement-Soll (Baseline, Planstand, Vorgaben) | Baumanagement-Seite + Baseline |
| **Mitte** | Merge-Ergebnis / Konflikt / Status / Freigabe | Merge-Engine + Audit-Ebene |
| **Rechts** | AN-Ist (Tagesberichte, Lieferscheine, VOB-Meldungen, Taktfortschritt) | Unternehmerseite |

**Darunter:** Audit-/Statuszeile mit `merge_run_id`, `status`, `reason`, `freigabe durch`, `version_id`, `audit_ref`.

**Regeln:** keine Vermischung der Rohdaten zwischen links und rechts; Mitte zeigt nur freigegebene Schnittstellenwerte.

* **Merge-Schnittstelle (Vertiefung zu 1.9):** Der Merge vergleicht beide Seiten und weist jedem verglichenen Objekt einen Befund zu: `deckungsgleich | abweichung | nur_auf_soll | nur_auf_ist`. Verglichene Felder: Termin, Menge, Dauer, Ressourcen, Status. Der Befund wird im Merge-Lauf (`MRG-*`) als `comparison_result` geführt; Abweichungen erzeugen `CON-*` nach 1.1.
* **Keine stille Angleichung:** Ist-Daten der Ausführungsseite werden niemals durch Soll-Werte der Planseite überschrieben; Soll-Abweichungen werden als Konflikt oder Szenario geführt (1.1).
* **Toleranzen [A]:** Fachliche Toleranzen für `deckungsgleich` (z. B. Mengen-Toleranz, Termin-Toleranz in AT) werden als Defaults (`DEF-TOL-*`) geführt und in 2.7 gelistet.

### 1.10 Automatische Kalkulation, Mindestkolonnen & Kalenderlogik

* **Rückwärtskalkulation:** Dauer aus LV-Menge × Aufwandswert (SIRADOS/BGL/Urkalkulation) ÷ (Kolonnenstärke × Tagesstunden × Effizienzfaktor).
* **Technische Mindestkolonnen (Anti-Unsinn-Sperre):** Keine unrealistische Reduktion auf „1 Mann“, wenn Geräte/Sicherheit mehr verlangen (Bagger/Erdbau mind. 2 AK + 1 Bagger; Stauchen/Dehnen skaliert in zulässigen Arbeitsgruppen und prüft Kran-/Flächenlimits).
* **DE-Kalender & Start-Sperre:** Wochenenden (Sa/So) und Bundesland-Feiertage = 0 AK; **kein regulärer Start an Sonn- oder Feiertagen** (Auto-Shift auf nächsten zulässigen Werktag, i. d. R. Montag). Ausnahmen (6-Tage-Woche, Sonder-/Nachtschichten) nur explizit pro Los/Position, sichtbar markiert.

* **Wind/Kran:** Grenzwert je Kran (`wind_limit_ms`) aus den Herstellerunterlagen. Messwert ≥ Grenzwert: abhängige Takte mit `ERR-WND-033` sperren. Prognose ≥ Grenzwert: `WRN-WND-034`. Fehlt der Grenzwert, gibt es keinen Default und die Takte gelten als „unvollständige Daten“. Das System ist eine Planungshilfe und **keine Sicherheitssteuerung**; über den Kranbetrieb entscheidet die verantwortliche Person vor Ort.

### 1.11 Bauphysik-Engine

**Strikte Trennung:** aktive Arbeitszeit **`AT`** (Werktage, erzeugt AK) vs. physikalische Reife-/Trocknungs-/Wartezeit **`KT`** (läuft 24/7 über Sa/So & Feiertage, 0 AK).

* **Betonbau (DIN 18218, DIN EN 206, DIN 1045-3):** Einbaudauer = Maximum aus höhenreduzierter Pumpenleistung und schalungsdruckbegrenzter Steiggeschwindigkeit; schraffierte Nachbehandlungs-/Ausschalzone nach Expositionsklasse (XC/XD/XS/XF/XA), Zementart, Zusatzmitteln (FM/VZ/BE) und Temperatur; Kolonnen-Umlenkung während der Reifezeit.
* **Weitere Bausparten:** Estrich (CM-Belegreife, Schichtdicke, Heizprotokoll), Putz/WDVS (Trocknung/mm), Straßenbau (Asphalt-Temperatur, Abkühlung, Frostsperre), TGA (Druck-/Dichtigkeitsprüfungen vor Schachtverschluss), Abdichtung/Beschichtung.
* **Prüfreihenfolge vor Start:** Bauteil eindeutig? Reife-/Trocknungsregel bekannt? Kalender korrekt? Anschlussleistung/Ausführungsreihenfolge plausibel? Übergabe ins Folgegewerk freigabefähig?
* **Freigabe-Gates:** Folgegewerk startet nur bei erfülltem Gate. Fehlt ein Material-/Wetterwert → sperren oder konservativste fachlich zulässige Annahme.
* **KT-Regel:** Reife-/Trocknungszeiten laufen über Wochenenden und Feiertage weiter, ohne AK zu verbrauchen.

* DIN 18218 regelt den Frischbetondruck auf lotrechte Schalungen. Sie ist Quelle für Steiggeschwindigkeit und Schalungsdruck, **allein nicht** für Reifezeiten. Für Ausführung und Nachbehandlung sind DIN 1045-3 und DIN EN 13670 heranzuziehen, in der vertraglich vereinbarten Fassung.
* Drei Werte getrennt führen: **Nachbehandlungsdauer**, **Ausschalfrist**, **Belastbarkeit für das Folgegewerk**. Das Gate nimmt den spätesten der jeweils maßgeblichen Werte.
* Die Werte stehen in einer versionierten Tabelle (`curing_table.json`) nach Expositionsklasse, Festigkeitsentwicklung, Temperatur und Zusatzmittel, mit Quelle und Freigabe durch eine fachkundige Person. Das System erfindet keine Werte; fehlt ein Eintrag: `ERR-PHY-004`.
* `DEF-NB-01` (3 Tage) und `DEF-TEMP-01` dienen der **Vorplanung** und werden als Defaultdaten angezeigt. Ein tragendes Gate (Ausschalen, Belasten) wird nie allein darauf freigegeben.
* Gates rechnen stundengenau.

### 1.12 Netzplan (CPM), Gewerke-Isolation & 4-Ebenen-Roll-up

* **Verbindungen:** `EA`, `AA`, `EE`, `AE` mit Zeitabstand (positiv oder negativ, sofern fachlich zugelassen), `AT`/`KT`-Kennzeichnung, Vorwärts-/Rückwärtsrechnung mit identischer Logikgrundlage, Zyklusprüfung.
* **Puffer:** negative Puffer sichtbar markieren, nicht verstecken. Mehrere kritische Pfade parallel zulässig.
* **Zyklische Abhängigkeiten:** als Fehler/unzulässige Schleife melden. Kalenderwechsel in Ketten dürfen nicht zu stillen Rechenfehlern führen.
* **Gewerke-Isolation:** Einzelne Gewerke/Untergewerke isoliert mit lokalem CPM und lokalem Volumenprofil optimieren, dann schrittweise zusammenführen.
* **4-Ebenen-Roll-up:** `Ebene 4 (LV-Detail)` → `Ebene 3 (Fachgewerk, interne Links gekapselt)` → `Ebene 2 (Haupt-KGR/Bausparte-Master)` → `Ebene 1 (Gesamtgebiet/Projekt-Master)` inkl. eingebettetem Kritischem-Pfad-Streifen und **Bubble-Up-Warnungen** von unten nach oben.
* **CPM-Impact-Simulator:** Echtzeit-Vergleich **Verbessert (Grün)** vs. **Verschlechtert (Rot)** inkl. Netto-Tage, Netto-Kosten, BGK-Ersparnis, Pufferverbrauch, Kritikalitätsänderung, Grenzwert-Check, neue Abhängigkeiten.

**CPM-Rechenregeln (konsolidiert):**

Konvention: Zählung in Arbeitstagen, `EF = ES + Dauer` (Ende ausschließlich). Vorgänger A, Nachfolger B:

| Typ | Vorwärts | Rückwärts | Freier Puffer von A |
| --- | --- | --- | --- |
| `EA` | ES_B ≥ EF_A + Lag | LF_A ≤ LS_B − Lag | ES_B − (EF_A + Lag) |
| `AA` | ES_B ≥ ES_A + Lag | LS_A ≤ LS_B − Lag | ES_B − (ES_A + Lag) |
| `EE` | EF_B ≥ EF_A + Lag | LF_A ≤ LF_B − Lag | EF_B − (EF_A + Lag) |
| `AE` | EF_B ≥ ES_A + Lag | LS_A ≤ LF_B − Lag | EF_B − (ES_A + Lag) |

* Bei mehreren Vorgängern gilt die späteste Schranke, bei mehreren Nachfolgern die früheste; für den freien Puffer der kleinste Wert.
* Kritisch ist ein Vorgang mit Gesamtpuffer ≤ 0.
* `AT`-Lags zählen im Kalender des Nachfolgers **[A]**. `KT`-Lags laufen 24/7; danach springt der Start auf die nächste zulässige Arbeitszeit. Über Kalendergrenzen wird mit absoluten Zeitstempeln gerechnet.
* Begonnene Vorgänge rechnen ab Stichtag mit der Restdauer.

**Time Impact Analysis (TIA):**

* **TIA:** letzten freigegebenen Terminstand vor dem Ereignis wählen → Störung als Teilnetz mit Verknüpfungen einfügen → CPM neu rechnen → Differenz des Endtermins ausweisen. Verursacher zuordnen, parallele Verzögerungen getrennt zeigen, nicht automatisch verrechnen. Ergebnis ist ein Szenario, nie ein Live-Schreiben. Die rechtliche Bewertung trifft ein Mensch.

#### 1.12.1 Dependency-Manager-Modal

* Zentrales Modal für alle eingehenden und ausgehenden Verknüpfungen eines Takts (`EA`, `AA`, `EE`, `AE`, positiver/negativer Lag, Einheit `AT` oder `KT`).
* **Echtzeit-Validierung:**
  * Zyklus-Prüfung (`ERR-CPM-005`) blockiert unzulässige Schleifen sofort.
  * Bauphysik- & Trassen-Check erkennt Konflikte (z. B. Elektro startet in Beton-Reifezeit) und bietet **1-Klick-Auto-Fix** (frühestmöglicher zulässiger Werktag oder Zwangskopplung).
* **Kaskaden-Simulator:** Zeigt vor dem Speichern exakt an, wie viele Nachfolger sich verschieben und wie sich der Endtermin (`cpm_delta_at`) ändert.

### 1.13 Gantt-UI, Volumenprofil, Kommunikation

**Eigenständige, zusätzliche Visualisierungsmethode auf dem `Lean`-Reiter (nicht verhandelbar):**

Alle in 1.13 bis 1.13.5 beschriebenen Komponenten, Ansichten, Interaktionen, Rechtsklick-Menüs, Multikalender-Funktionen und das angedockte Volumen-Dock werden als **komplett zusätzliche, eigenständige Visualisierungsmethode** auf dem `Lean`-Reiter (Unter-Reiter `2. Live-Gantt & Volumenprofil`) dargestellt – nichts Bestehendes wird überschrieben, verdrängt oder gelöscht.

* **Separate Anzeigbarkeit (eigene Konstellation):** Die Gantt-Visualisierungsmethode kann als **eigene, abgeschlossene Ansicht** angezeigt werden (eigener Tab/Fullscreen-Konstellation nach 1.13.1 „Fullscreen-Gantt“), ohne mit bestehenden Gantt-Ansichten vermischt zu werden.

* **Integration in die Gesamtsystematik:** Alle Gantt-Funktionen sind vollständig in die Root-OS-Gesamtlogik integriert (Single Source of Truth, RBAC, Rollen-Trennung, Versionierung, `EVT-*`, `AUD-*`, `ERR-*`, `MRG-*`, 3-Spalten-Merge nach 1.9) und folgen den Regeln aus 1.1 bis 1.53.

* **Basis:** Das Gantt-Diagramm basiert auf der bestehenden Gantt- und Visualisierungslogik aus `Lama-Audit-Paket.zip` (u. a. `01_gantt_focused.php`, `lama_clockwork_engine.js`, `lama_scenario_bus.js`, `browser_tab_and_filter.js`, `custom_hierarchy_colors.css`). Diese Dateien werden additiv erweitert, nicht überschrieben.

* **Einziger gemeinsamer Kalenderkopf** für Gantt und unteres Volumenprofil (keine doppelte Datumsleiste).

* **Automatische `Timeline-Bounds`:** Die Zeitachse berechnet Anfang und Ende automatisch aus dem frühesten Projektstart minus Vorlaufpuffer und dem spätesten Projektende (inkl. Nachlauf-/Aushärtungszeiten) plus Nachlaufpuffer.

* **Multikalender-Schichten visuell:** Wochenenden (`Sa/So`) und regionale Feiertage sind vertikal durchgängig (über Gantt und Volumenprofil) grau schattiert und mit Feiertagsnamen beschriftet (`0 AK`). Parallele Kalender-Schichten (Projekt-, Zonen-, AN-/Los-Kalender) sind gemäß 1.18 hinterlegt; bei Kollision gilt die strengere arbeitsfreie Regel.

* **AT vs. KT visuell:** Arbeitsbalken überspringen arbeitsfreie Tage (`AT`), während Reife-/Trocknungszeiten (`KT`) visuell durchgehend 24/7 über Wochenenden und Feiertage weiterlaufen.

* **Zoom & Layout:** Quartal | Monat | Woche | Tag; Stauchen/Dehnen-Slider; verbreiterbarer linker Baum; ein-/ausblendbare Spalten.

* **TradingView-artiges Volumenprofil im Gantt-Fuß:** gestapelte Mannstärke pro AN (auf Roll-up-Ebenen aggregiert), Baustellen-Limitlinie, **kumulierte Cashflow-Linie (S-Kurve)** im Vordergrund, JIT-/Lieferschein-Marker.

* **Kommunikations- & VOB-Overlay:** Tagesstriche/Marker für Bedenken, Behinderungen, Nachträge, RFIs, Querplaner-Freigaben; **an der Maus angeheftete Hover-Pop-ups** (ein-/ausschaltbar) für Balken, VOB-Events, Tages-Volumen.

#### 1.13.1 Steuerungsleiste (Gantt-Toolbar)

* **Rollen-Toggle:** `Baumanagement-Seite` ↔ `Unternehmerseite (AN-Logik)` (siehe 1.3).
* **4-Ebenen-Roll-up-Schalter:** `Ebene 4: LV-Detail` | `Ebene 3: Fachgewerke` | `Ebene 2: KGR-Master` | `Ebene 1: Gesamtprojekt-Master` (siehe 1.12).
* **Zeit-Zoom & Stauchungs-Slider:** `Quartal | Monat | Woche | Tag` + stufenloser Zoom-/Stauchen-Dehnen-Slider.
* **Focus-Tier:** Isoliert eine gewählte Hierarchie-Ebene, Zone (`ZONE A/B/C`), Konstellation oder ein einzelnes Fachgewerk (z. B. `KGR 440/450 Elektro`); blendet alles andere temporär aus.
* **Fullscreen-Gantt:** Maximiert Gantt + Volumen-Dock auf 100 % Viewport-Fläche.
* **Snap-Buttons:** 1-Klick-Sprung auf `Heute`, `Nächster Meilenstein`, `Nächster Konflikt`, `Kritischer Pfad`, `Projektstart`.
* **Overlay-Schalter (einzeln):** `[✓] Hover-Lane & Maus-Pop-ups`, `[✓] VOB / Nachträge / Bedenken`, `[✓] Querplaner-Termine`, `[✓] Baselines (Ghost-Bars)`, `[✓] Bauphysik / Reifezeiten`, `[✓] Cross-Link-Highlight`, `[✓] Auto-Balance (Heijunka)`, `[✓] Scenario-Modus (Draft/Sandbox)`.
* **WBS-Baum verbreiterbar:** Drag-Handle an der linken Spalte; stufenlos verbreiterbar (optimiert für Ultrawide-/Multi-Monitor-Arbeitsplätze).
* **Panel-Drag:** Zusatz-Panels (Dependency-Manager, Kommunikations-Overlay, CPM-Detail) frei ziehbar, andockbar, abdockbar.
* **Spalten-Manager:** Ein-/ausblendbare Spalten: `DIN 276`, `Los/AN`, `Menge`, `SIRADOS-Aufwandswert`, `Kolonne/BGL-Geräte`, `Netto-AT / KT`, `Puffer`, `Soll-/Ist-Kosten`, `Lieferschein-Stand`, `Make-Ready`, `Tagesbericht-Status`.

#### 1.13.2 Balken-Anatomie & Interaktionen

**Balken-Anatomie (zusätzlich zu den in 1.13 genannten Elementen):**

**Hauptkörper (Arbeitsphase `AT`):**

* Farbcodiert nach Gewerk/Kostengruppe oder Ausführungsunternehmen (AN).
* **Fortschritts-Füllung:** Dunklere Innenfüllung zeigt den realen Leistungsstand (%) aus den geprüften Bautagesberichten.
* **Inline-Beschriftung:** Positions-Kurztext, Dauer (`12 AT / 16 KT`), Kolonnenstärke (`8 AK + 1 Kran`), Status-Icon.
* **Kritischer Pfad (CPM):** Balken mit `Gesamtpuffer ≤ 0` erhalten einen klar erkennbaren roten Rand bzw. auf Sammelbalken einen eingebetteten roten **Kritischen-Pfad-Streifen**.
* **Angedockte Bauphysik-/Reifezeit-Zone (`KT`):** Direkt am Ende des Arbeitsbalkens schließt sich ein **diagonal schraffierter, halbtransparenter Balken** an (z. B. Beton-Aushärtung nach DIN 18218 / EN 206 / DIN 1045-3, Estrich-Belegreife, Putz-Trocknung), abgeschlossen durch einen grünen **Freigabe-Meilenstein-Pin**.
* **Taktpuffer & Taktunterbrechung (Lücke):** Definierte Taktpuffer erscheinen als fein gepunktete/schraffierte Puffer-Blöcke am Balkenende; mehrzeilige Takte derselben LV-Position (z. B. Wände `EG` → `1. OG` → `2. OG`) zeigen die zwingende Lücke (Deckenbau + Reifezeit) samt **Kolonnen-Umlenkungs-Pfeil**.
* **Material-Speed-Indikator:** Dezenter Indikator für Einbau-/Förderleistung (z. B. `38 m³/h Pumpenleistung` oder `1,45 m/h Steiggeschwindigkeit`) mit Warnfarbe bei Engpass.
* **Direktionale Anker (Links & Rechts):** Magnetische Ankerpunkte am linken (`Anfang`) und rechten (`Ende`) Balkenende zum Ziehen von `EA`, `AA`, `EE`, `AE`-Verbindungen.
* **Sammelbalken (Ebene 1–3):** Klammer-Endkappen über `min(Start)` bis `max(Ende)`, eingebetteter roter CPM-Streifen, externe Schnittstellen-Pins, klickbare Bubble-Up-Warnplakette.

**Direkte Interaktionen:**

* **Verschieben (Drag & Drop):** Ziehen des Balkenkörpers verschiebt den Starttermin mit automatischem Werktag-Snap (`ERR-CAL-001`).
* **Live-Drag-Tooltip:** Während des Ziehens klebt ein Echtzeit-Tooltip an der Maus: `Neuer Start`, `Neues Ende`, `Delta in AT`, `CPM-Wirkung (Grün = verbessert / Rot = verschlechtert)`, eventuelle `Reifezeit- oder Trassenkonflikte`.
* **Stauchen & Dehnen (Edge-Resize):** Ziehen am rechten oder linken Balkenrand verkürzt/verlängert die Dauer.
* **SIRADOS/BGL-Automatik:** Rechnet Kolonnenstärke neu, skaliert ganzzahlig in zulässigen Arbeitsgruppen (`2 AK + 1 Bagger → 4 AK + 2 Bagger`).
* **Harte Mindestkolonnen-Sperre:** `ERR-RES-002` verhindert Dehnen unter technische Mindestbesetzung oder Stauchen über Kran-/Flächenlimits.
* **Verknüpfen (Anchor-Drag):** Ziehen von Anker zu Anker erzeugt typisierte Verbindung (`EA`, `AA`, `EE`, `AE`), prüft Zyklen (`ERR-CPM-005`), berechnet Kaskade live.
* **Hover-Lane & Cross-Link-Highlight:** Bei Maus über Tag/Balken erscheint durchgehende vertikale `Hover-Lane` vom Kalenderkopf bis Volumenprofil; gleichzeitig leuchten alle über `EA/AA/EE/AE` verbundenen Vorgänger/Nachfolger farblich auf.
* **Hover-Pop-up:** An der Maus angeheftet, kompakt, max. 6 Felder, per Toggle abschaltbar; zeigt AN, LV-Position, DIN 276, SIRADOS/Kolonne, VOB/Querplaner-Status, Tagesbericht.
* **Doppelklick auf Balken (Task-Detail-Modal):** Öffnet vollständiges Detail-Modal: LV-Menge, SIRADOS/BGL-Aufwandswert, Mindestkolonne, Bauphysik-Parameter (Expositionsklasse, Zusatzmittel, Temperatur), VOB-Ereignisse, Lieferscheine, Bautagesberichte, Versionshistorie.

#### 1.13.3 Volumen-Dock-Details

* **Heijunka-Kapazitätslinie:** Horizontale rote Limit-Linie (z. B. `65 AK` Baustellen-Obergrenze).
* **Auto-Balance (Heijunka):** Schlägt im Scenario-Modus Verschiebungen innerhalb freier Puffer vor, um Spitzen abzubauen und Leerlauf (Muda) zu eliminieren.
* **Labor-Tooltip:** Bei Maus über einen Tag im Volumenprofil: `Datum`, `Gesamt-AK`, pro AN (`Firma → LV-Position → AK + BGL-Geräte`), `Tageskosten`, `Kumulierter Cashflow`, `Bautagesbericht-Status (x/y geprüft)`.
* **Set-Docked:** Volumen-Dock flexibel in der Höhe skalierbar oder temporär abdockbar.

#### 1.13.4 Rechtsklick-Kontextmenü (4 Ebenen)

**Rechtsklick auf Gantt-Balken:**

* *Bearbeiten & Details:* `Task-Detail-Modal öffnen`, `Takt teilen / Taktunterbrechung einfügen`, `Kolonnenstärke & BGL-Geräte anpassen`, `Bauphysik / Reifezeit konfigurieren`
* *Abhängigkeiten & Netzplan:* `Abhängigkeits-Manager (Dep-Manager-Modal) öffnen`, `Neue Verbindung anlegen (EA/AA/EE/AE)`, `Kaskaden-Vorschau simulieren`, `Cross-Links hervorheben / fixieren`
* *Ansicht, Fokus & Analyse:* `Dieses Gewerk isolieren (Gewerke-Isolation / Focus-Tier)`, `Auf Kritischen Pfad zoomen & CPM-Impact prüfen`, `Mit Baseline (Ghost-Bar) vergleichen`, `In 3-Spalten-Merge öffnen`
* *VOB, Kommunikation & Steuerung:* `VOB-Meldung anheften` (`Bedenken § 4(3)`, `Behinderung § 6`, `Nachtrag NT`, `RFI`), `PhaseGate / Querplaner-Freigabe prüfen oder sperren`, `Bautagesbericht & Lieferschein-Abgleich öffnen`
* *Governance & Sicherheit:* `Im Scenario-Bus (Draft) duplizieren / simulieren`, `Balken sperren / entsperren (LOCK-*)` (nur berechtigte Rolle), `Versions- & Audit-Verlauf anzeigen (EVT-* / AUD-*)`

**Rechtsklick auf Verbindungspfeil (EA/AA/EE/AE):**

* `Verbindungstyp ändern (EA ↔ AA ↔ EE ↔ AE)`, `Zeitabstand (Lag/Lead) in AT oder KT bearbeiten`, `Kaskaden-Wirkung prüfen`, `Verbindung löschen` (erzeugt `EVT-*` + `AUD-*`)

**Rechtsklick auf WBS-Zeile (Linker Baum):**

* `Zweig vollständig aufklappen / einklappen`, `Ebene isolieren (Focus-Tier)`, `Neuen Takt für dieselbe LV-Position anlegen`, `Kalender-Ausnahme für dieses Los setzen` (z. B. 6-Tage-Woche), `Baseline für diesen Zweig einfrieren`

**Rechtsklick auf freien Zeitachsen-Hintergrund:**

* `Auf Datum / Heute springen`, `Projekt-Meilenstein an diesem Tag setzen`, `Schlechtwetter- / Stillstandstag (VOB § 6) markieren`, `Auto-Balance (Heijunka-Glättung) für sichtbaren Zeitraum ausführen`, `Volumen-Dock an-/abdocken`

**RBAC-Bindung:** Jede Kontextmenü-Aktion prüft Rolle/Recht vor Ausführung (`read`-only-Aktionen ohne RBAC-Prüfung, alle schreibenden Aktionen mit `edit`/`approve`/`lock`-Prüfung). Kontextmenü-Aktionen, die `MRG-*` oder `EVT-*` auslösen, sind in `gantt_context_menu.json` mit `action_id`, `required_role`, `emits_event`, `emits_audit` dokumentiert.

#### 1.13.5 Draft/Scenario-Schutz (`ERR-CLK-032`)

* Jedes Drag & Drop, Stauchen, Dehnen oder `Auto-Balance` im Gantt rechnet zunächst im isolierten **Scenario-Bus (Draft/Sandbox)** mit vollständigem Undo/Redo.
* Die Übernahme in den verbindlichen Live-Plan erfolgt erst nach explizitem **Commit / Freigabe** über `MRG-*` (3-Spalten-Merge) inklusive `EVT-*` und `AUD-*`.
* Bei Verlassen des Drafts ohne Commit: Draft bleibt im Scenario-Bus erhalten, kein Live-Effekt.
* Bei Commit: `EVT-scenario_committed` + `AUD-*` + `MRG-*`.

### 1.14 Zusammenführung, Schnittstellenkontrolle & Korrekturbedarf

Bei jeder Zusammenführung BM ↔ AN führt das System automatisch aus:

1. **Schnittstellenkontrolle:** Prüfung aller Übergaben (räumlich, bauphysikalisch, terminlich, vertraglich, Planfreigaben, Lieferschein-Soll/Ist, Tagesberichte).
2. **Korrekturbedarf:** Klassifizierung jedes Abweichungs-/Konfliktbefunds nach:
   * Ursache & Verursacher (Bauherr | Querplaner | AN | Wetter/höhere Gewalt),
   * Schweregrad & CPM-Wirkung (Pufferverbrauch, neuer kritischer Pfad, Reifezeitverletzung),
   * Kosten-/VOB-Impact (Nachtrag, Bedenken, BGK, Verzugsrisiko),
   * Korrekturmaßnahmen (Option A/B/C: Kolonnen-Umlenkung, Taktversatz, Zusatzgerät, Plan-Priorisierung, Freigabe-Gate),
   * Freigabe-Workflow (Entwurf → Prüfung → Freigabe → Audit-Trail-Commit).
3. **Merge-Logik:** Harter Widerspruch (blockieren), Teilwiderspruch (betroffene Teilmenge isolieren), unsichere Lage (Entwurf), freigegebener Rest (separat weiterverarbeiten). Merge darf teilweise erfolgreich sein.

### 1.15 Ressourcenkonflikte & Kolonnen-Sperrlogik

* Gleiche Kolonne, gleiches Gerät, gleicher Kran, gleiche Fläche, gleicher Schacht → Konflikt priorisiert sichtbar.
* Kein stillschweigendes unrealistisches Parallelisieren.
* Mindestkolonnen, Sicherheitsabstände, Logistikflächen können **harte Sperre** auslösen.
* Taktverschiebungen nur nach Prüfung der Folgegewerke.
* Zulässige Ersatzkolonne/-ressource separat ausweisen.

### 1.16 Formelregister

Jede Kennzahl mit **Formel, Einheit, Rundung, Datenquelle, Version**. Mindestumfang:

| Formel-ID | Kennzahl | Formel | Einheit | Rundung | Quelle |
| --- | --- | --- | --- | --- | --- |
| `FRM-DUR-01` | Dauer AT | Menge × Aufwandswert ÷ (Kolonnenstärke × Tagesstunden × Effizienzfaktor) | AT | 0,5 AT | LV + SIRADOS/BGL |
| `FRM-AK-01` | AK-Bedarf | Kolonnenstärke × Tagesstunden ÷ Tagesstunden-Norm | AK | 0,5 AK | Ressourcenmodell |
| `FRM-KT-01` | Reifezeit | f(Expositionsklasse, Zement, Zusatzmittel, Temperatur) | h | 1 h | DIN 18218/EN 206/1045-3 |
| `FRM-PUF-01` | Puffer | spätester Termin − frühester Termin | AT | 0,5 AT | CPM |
| `FRM-BGK-01` | BGK-Anteil | f(Kosten, Laufzeit, Zinssatz) | EUR | 2 NK | Kostenmodell |
| `FRM-SPI-01` | SPI | EV ÷ PV | – | 0,01 | EVM |
| `FRM-CPI-01` | CPI | EV ÷ AC | – | 0,01 | EVM |
| `FRM-EAC-01` | EAC | AC + (BAC − EV) ÷ CPI | EUR | 2 NK | EVM |
| `FRM-CF-01` | Cashflow-S-Kurve | kumulierte Tageskosten | EUR | 2 NK | Kostenmodell |
| `FRM-KON-01` | Konfliktschwere | f(cpm_delta, kosten_risiko, reifezeit_ok) | Klasse | – | Konfliktregeln |

Die verwendete Formel, Datenquelle und Version werden **immer angezeigt**; Forecast, Ist, Plan und Baseline sind getrennte Werte; Roll-up-Werte sind aus den unteren Ebenen ableitbar.

**Bestimmungsregeln und Regelregister (konsolidiert):**

* Zwischenwerte werden nie gerundet. Gerundet wird nur das Ergebnis, kaufmännisch, soweit unten nichts anderes steht.
* `FRM-DUR-01`: Menge [Einheit] × Aufwandswert [h/Einheit] ÷ (Kolonnenstärke [AK] × Tagesstunden [h/AT] × Effizienz). **Immer auf die nächsten 0,5 AT aufrunden**, mindestens 0,5 AT **[A]**. Beispiel: 480 m² × 0,8 h ÷ (4 × 8 h × 0,85) = 14,12 → **14,5 AT**.
* `FRM-AK-01`: Tagesstunden-Norm = 8 h (`DEF-HRS-01`) **[A]**.
* `FRM-PUF-01`: Gesamtpuffer = LS − ES = LF − EF (siehe 1.12).
* `FRM-KT-01`: Tabellenwert nach 1.11.
* `FRM-BGK-01` **[A]:** zeitabhängiger BGK-Satz [EUR/AT] × Laufzeit [AT] + gebundene Kosten × Zinssatz p. a. × Laufzeit [KT in Tagen] ÷ 365.
* `FRM-SPI-01`, `FRM-CPI-01`, `FRM-EAC-01`: `PV` = Baseline-Wert der bis zum Stichtag geplanten Arbeit; `EV` = Summe aus geprüftem Fertigstellungsgrad × Baseline-Budget; `AC` = gebuchte Ist-Kosten aus `Kosten`; `BAC` = Baseline-Gesamtbudget. Ist `PV`, `AC` oder `CPI` gleich 0, lautet das betroffene Ergebnis `n/a`.
* `FRM-KON-01` **[A]**, erste zutreffende Zeile gilt:

| Klasse | Bedingung |
| --- | --- |
| `eskalation` | Folgegewerk trotz unerfüllter Reifezeit begonnen, oder `cpm_delta_at` > 5 (`DEF-KON-01`), oder Kostenrisiko ≥ 50.000 EUR (`DEF-KON-02`) |
| `sperre` | `reifezeit_ok = false`, oder neue Endterminverschiebung |
| `warnung` | Pufferverbrauch oder Kostenrisiko > 0 |
| `info` | alles andere |

**Regelregister** (`rules.register.json`; jede Regel mit ID, Bedingung, Wirkung, Fehlercode, Version). Präfix `R-`:

| Regel | Inhalt | Code |
| --- | --- | --- |
| `R-PRIO-01` | Prioritätenfolge aus 1.1 | – |
| `R-PHY-004` | Folgegewerk erst nach erfülltem Reife-Gate | `ERR-PHY-004` |
| `R-CAL-001` | kein regulärer Start an Sonn-/Feiertagen | `ERR-CAL-001` |
| `R-RES-002` | Mindestkolonne | `ERR-RES-002` |
| `R-CPM-005` | keine Zyklen | `ERR-CPM-005` |
| `R-LEAN-001` bis `003` | siehe 1.51 | `ERR-LEAN-030/031` |
| `R-CLK-032` | kein Live-Schreiben aus dem Draft | `ERR-CLK-032` |

* **Regel-IDs:** Muster `R-<DOMAIN>-<lfd.Nr.>` gemäß Regelregister in diesem Abschnitt.

### 1.17 Defaultwertkatalog

| Default-ID | Wert | Begründung | Überschreibbar |
| --- | --- | --- | --- |
| `DEF-EFF-01` | Effizienzfaktor 0,85 | konservativ | ja, mit Begründung |
| `DEF-COL-01` | Mindestkolonne 2 AK + 1 Gerät (Erdbau) | Arbeitssicherheit | nein (harte Sperre) |
| `DEF-NB-01` | Standard-Nachbehandlung 3 Tage | DIN 1045-3 konservativ | ja, mit Expositionsklasse |
| `DEF-CAL-01` | Bundesland-Kalender aus Projektstamm | Standard | nein |
| `DEF-RND-01` | Rundung Dauer 0,5 AT | Planungsüblich | ja, projektweit |
| `DEF-TEMP-01` | Konservative Betontemperatur 10 °C | ohne Messwert | ja, mit Messprotokoll |
| `DEF-TZ-01` | Zeitzone Europe/Berlin | Projektstamm | ja, pro Zone |
| `DEF-LOC-01` | Locale de-DE | Deutsch als Basis | ja, mit Begründung |

Regel: Fehlen Pflichtdaten, gilt **harte Sperre** (wenn sichere Berechnung sonst unmöglich) > **Warnung mit Defaultwert** (konservative Annahme fachlich zulässig) > **Hinweis ohne Rechenstart** (nur Vorschlag). Das System zeigt immer an, ob es mit **Ist-Daten**, **Defaultdaten** oder **unvollständigen Daten** arbeitet.

**Zusätzliche Defaults (konsolidiert):**

* `DEF-BKP-01`: Backup-Frist 24 h + 4 h Toleranz [A]
* `DEF-LAH-01`: Make-Ready-Vorschaufenster 6 Wochen [A]
* `DEF-WAP-01`: Wochenplan-Einfrieren freitags 12:00 [A]
* `DEF-HRS-01`: Tagesstunden-Norm 8 h [A]
* `DEF-OBJ-01`: AN-Widerspruchsfrist 3 AT [A]
* `DEF-ERA-01`: Aufbewahrung von Personenschlüssel-Sicherungen max. 30 Tage [A]
* `DEF-KON-01`: Eskalationsschwelle `cpm_delta_at` > 5 [A]
* `DEF-KON-02`: Kostenrisiko-Eskalationsschwelle ≥ 50.000 EUR [A]
* `DEF-TOL-*`: Toleranzen für den Merge-Vergleichsbefund `deckungsgleich` [A]

### 1.18 Kalender- und Standortlogik

* Jede Zone hat eigenen Kalenderbezug; Feiertage standortspezifisch.
* Subunternehmerkalender dürfen zusätzlich geführt werden, überschreiben aber nicht den Projektkalender.
* Bei Kollision gilt die **strengere arbeitsfreie Regel**, sofern nichts anderes ausdrücklich freigegeben ist.
* Wochenenden, Feiertage, projektspezifische Stillstände sauber in AT/KT getrennt behandeln.
* **Quelle und Version:** Kalenderquelle, Gültigkeitszeitraum, Update-Regel sind zu speichern und anzuzeigen.

### 1.19 VOB-Fristen- und Eskalationslogik

| Meldung | Norm | Standardfrist | Nachweis |
| --- | --- | --- | --- |
| Bedenkenanmeldung | § 4 Abs. 3 VOB/B | vor Ausführung, unverzüglich | Datum, Zugang, Bezug |
| Behinderungsanzeige | § 6 VOB/B | unverzüglich nach Erkennen | Datum, Ursache, Dauer |
| Nachtragsangebot | § 2 Abs. 5 VOB/B | vor Ausführung | Datum, Kalkulation, Bezug |
| RFI | projektintern | konfigurierbar | Datum, Antwort, Frist |
| Ankündigung zusätzliche Leistung | § 2 Abs. 6 VOB/B | vor Beginn der Ausführung | Datum, Zugang, Bezug |

Eskalationsstufen `L1 (Sachbearbeiter) → L2 (Projektleitung) → L3 (Bauherr/Audit)`. Jede Meldung erzeugt ein `VOBEvent` mit `status`, `frist`, `nachweis_ref`, `eskalationsstufe`.

**VOB/B-Form und Zugang (konsolidiert):**

* Bedenken (§ 4 Abs. 3) und Behinderung (§ 6 Abs. 1) sind **schriftlich** mitzuteilen bzw. anzuzeigen.
* Status einer Meldung: `entwurf → erfasst → versendet → zugegangen`. Eine Erfassung in der App ist **noch kein Zugang**. Ohne `schriftform_ref` und `zugang_nachweis` zeigt das System nie „Frist gewahrt“.
* Das System erzeugt ein unterschriftsfähiges Dokument. Ob eine elektronische Form genügt, richtet sich nach Vertrag und Recht und ist baujuristisch zu klären.
* Die vereinbarte Fassung der VOB/B wird je Vertrag gespeichert (`vob_version`).

### 1.20 Mehrsprachigkeits-Regel

* Deutsch ist Basis; Fachtermini werden als **kanonische Termini** geführt und über ein Term-Mapping (1.33) übersetzt.
* IDs sind sprachneutral; Übersetzungen sind Darstellungsattribute, keine Duplikate.
* Versionen bleiben sprachlich konsistent: neue Version nur bei inhaltlicher Änderung, nicht bei Übersetzung.

### 1.21 Schnittstellen-Mapping zu anderen Master-Reitern

| Lean nutzt | Master-Reiter | Geteilte Felder | Events |
| --- | --- | --- | --- |
| Zonen, BA, Meilensteine, Baselines, Roll-up | `Projekt` | `project_id`, `zone_id`, `ba_id`, `milestone_id`, `baseline_id` | `baseline_set`, `milestone_changed` |
| Mengen, Titel, Positionen, Geschosstakte | `LV & DIN 276` | `lvp_id`, `menge`, `einheit`, `kgr_code`, `takt_id` | `quantity_changed`, `position_created` |
| Tageskosten, Cashflow, EVM, Nachträge, Lieferscheine | `Kosten` | `cost_id`, `betrag`, `datum`, `nachtrag_ref`, `lieferschein_ref` | `cost_posted`, `nachtrag_created` |
| Bedenken, Behinderungen, RFIs, Freigaben, Tagesberichte | `Kommunikation` | `vob_event_id`, `typ`, `datum`, `status`, `frist` | `vob_event_created`, `vob_event_closed` |

Regel: `Lean` schreibt nur in **eigene** Event-/Regel-/Audit-Entitäten; alle fachlichen Felder gehören dem jeweiligen Master-Reiter.

`Lean` referenziert diese Objekte nur (1.21). Ein `VOBEvent` aus 1.26 verweist auf `RPT-*` bzw. `DLV-*`, die die Inhalte tragen. `PLN-`, `WAP-`, `COM-` und `CST-` gehören `Lean`.

**Nachverfolgbarkeit im Root-OS-Firm-Geflecht (konsolidiert):**

* **Verbindliche Nachverfolgbarkeitsmatrix:** Jeder Link ist typisiert, versioniert (`entity_id@version_id`) und in beiden Richtungen auflösbar (Direktverknüpfung mit Rücksprung-Anker nach Abschnitt 0).

| Lean-Objekt | Ziel-Master-Reiter | Link-Typ |
| --- | --- | --- |
| `LVP-*` (LV-Position) | `LV & DIN 276` | Direktverknüpfung + Filter |
| `COST-*`, `NT-*` | `Kosten` | Direktverknüpfung + Filter |
| `RPT-*`, `DLV-*` | `Kommunikation` | Direktverknüpfung + Filter |
| `MS-*`, `PRJ-*` | `Projekt` | Direktverknüpfung |
| `TAK-*`, `BL-*`, `CAL-*` | Terminsteuerung | Kalender-/Baseline-Referenz |
| VOB-Meldungen | Kommunikation | Meldung-Referenz |

* **Integrierte Steuerungen:** Ereignisse aus Kommunikation und Terminsteuerung, die Lean betreffen, erzeugen `CON-*` oder Benachrichtigungen nach 1.37. Es gibt **keine doppelte Datenhaltung**.
* **RBAC-Sicherheit:** Links exposieren nur freigegebene Schnittstellenattribute; strikte RBAC-Prüfung beim Klick (1.6). `AN` sieht nie Fremdpreise (TST-EDGE-55 bleibt gültig, ergänzt um den Rücksprung in TST-EDGE-62).
* **Auflösungsfehler:** Ist ein Verknüpfungsziel nicht auflösbar, wird `ERR-LNK-037` erzeugt; der Link wird als Text angezeigt, keine Navigation. Neue Objektklasse: `TraceLink`; Artefaktpflicht: `traceability_matrix.json`.

### 1.22 Controlling, Datenquellen & Versionierung

* `SPI`, `CPI`, `EAC` nur mit festgelegter Methodik.
* Verwendete Formel (`FRM-*`), Datenquelle, Baseline-Bezug und Version werden angezeigt.
* Forecast, Ist, Plan und Baseline sind getrennte Werte.
* Roll-up-Werte aus unteren Ebenen ableitbar.
* Kennzahlen ohne Baseline-Bezug werden als `ungültig` markiert.

### 1.23 Baseline-Vergleichslogik

* Ghost-Bars (Baseline) vs. Forecast vs. Ist werden **getrennt** gespeichert und **nebeneinander** dargestellt.
* Vergleichsregeln: Terminabweichung, Mengenabweichung, Kostenabweichung, Kritikalitätswechsel.
* Abweichungen erzeugen Events mit `correlation_id = BL-…` und Audit-Eintrag.

### 1.24 Fehlercode- und Meldungskatalog (kanonisch)

| Code | Klasse | Text | Folge |
| --- | --- | --- | --- |
| `ERR-CAL-001` | Sperre | Start an Sonn-/Feiertag | Auto-Shift auf nächsten Werktag |
| `ERR-RES-002` | Sperre | Mindestkolonne unterschritten | Berechnung blockiert |
| `WRN-RES-003` | Warnung | Default-Kolonne verwendet | Rechenstart mit Default |
| `ERR-PHY-004` | Sperre | Reifezeit-Parameter unvollständig | Keine Freigabe Folgegewerk |
| `ERR-CPM-005` | Sperre | Zyklische Abhängigkeit | Merge blockiert |
| `ERR-MRG-006` | Sperre | Harter Widerspruch | Merge blockiert |
| `WRN-MRG-007` | Warnung | Teilmerge | Betroffene Teilmenge isoliert |
| `ERR-AUD-008` | Eskalation | Freigabe ohne Audit-Eintrag | Freigabe zurückgewiesen |
| `ERR-TZ-009` | Sperre | Zeitzone/Locale fehlt | Berechnung blockiert |
| `ERR-LOCK-010` | Sperre | Schreibkonflikt | Konflikt erzeugt, Merge entscheidet |
| `ERR-ARCH-011` | Sperre | Reaktivierung ohne Audit | Reaktivierung zurückgewiesen |
| `ERR-NOTIF-012` | Warnung | Eskalation ohne Kanal | Als unzugestellt markiert |
| `ERR-DSGVO-013` | Sperre | Einwilligung fehlt oder widerrufen | Projektzugang verweigert |
| `ERR-ENC-014` | Sperre | Verschlüsselung nicht aktiv | Speicherung verweigert |
| `ERR-BKP-015` | Sperre | Backup fehlt oder fehlgeschlagen | Schreibvorgang blockiert (bei geschützten Objekten) |
| `ERR-ONB-016` | Sperre | Onboarding nicht abgeschlossen | Projektzugang verweigert |
| `ERR-CNS-017` | Sperre | Einwilligung ungültig/abgelaufen | Erneute Information + Einwilligung erforderlich |
| `ERR-INV-018` | Sperre | Einladung ungültig/abgelaufen | Registrierung verweigert |
| `ERR-POL-019` | Warnung | Policy-Version veraltet | Hinweis bei nächster Anmeldung |
| `ERR-BOOT-020` | Sperre | Bootstrap nicht zulässig oder abgeschlossen | Initialisierung blockiert |
| `ERR-POL-021` | Warnung | Policy-Diff nicht eindeutig | Manuelle Prüfung erforderlich |
| `ERR-AUD-022` | Sperre | Audit-Integrität verletzt | Kompromittiert markieren |
| `ERR-SYNC-023` | Sperre | Root OS ↔ Lama OS Synchronisation fehlgeschlagen | Nachricht verwerfen, Audit-Eintrag |
| `ERR-HOLD-024` | Sperre | Legal Hold aktiv | Löschung blockiert |
| `ERR-RET-025` | Sperre | Aufbewahrungsfrist nicht erfüllt | Löschung blockiert |
| `ERR-TRW-026` | Sperre | Produktive Operation während offenem Vertrauensfenster | Operation blockiert |
| `ERR-BOOT-027` | Sperre | Bootstrap durch Zeitüberschreitung fehlgeschlagen | Bootstrap `failed`, Reaktivierung erforderlich |
| `ERR-RA-028` | Sperre | Restore-Anchor-Hash ungültig | Restore-Branch blockiert |
| `ERR-DEL-029` | Sperre | Löschantrag ohne ausreichende Rechtsgrundlage | Löschung blockiert |
| `ERR-CLK-032` | Sperre | Direkter Schreibvorgang aus Gantt-Draft/Scenario-Bus in Live/Baseline ohne Commit/Merge | Schreibvorgang blockiert, nur `draft`/`scenario` erlaubt |
| `ERR-LEAN-030` | Sperre | Zusage trotz offenem Hindernis | Zusage abgewiesen |
| `ERR-LEAN-031` | Sperre | Nichterfüllung ohne Ursache | Auswertung nicht abschließbar |
| `ERR-WND-033` | Sperre | Windgrenzwert erreicht | abhängige Takte gesperrt |
| `WRN-WND-034` | Warnung | Windprognose über Grenzwert | Hinweis |
| `ERR-MRG-035` | Sperre | Unzulässiger Statusübergang | Übergang abgewiesen |
| `ERR-PHS-036` | Sperre | Schreibzugriff auf Ist-Daten in Planphase | Schreibvorgang blockiert |
| `ERR-LNK-037` | Sperre | Verknüpfungsziel nicht auflösbar | Link als Text, keine Navigation |

* **Nummerierung:** Muster `ERR-<DOMAIN>-<lfd.Nr.>` bzw. `WRN-<DOMAIN>-<lfd.Nr.>`. Lücken sind zulässig und werden nie nachträglich gefüllt; Nummern werden nicht wiederverwendet; neue Domains erhalten eigene Präfixe. Kollisionen sind durch die Domain ausgeschlossen.

### 1.25 Testfälle mit Sollwerten (kanonisch)

Mindestens diese 65 Fälle mit **Eingabe, Erwartung, Sollwert, Fehlercode-Erwartung**:

 1. `TST-EDGE-01` Sonntagsstart-Sperre: Startdatum Sonntag → Auto-Shift auf Montag; Dauer unverändert; `ERR-CAL-001` protokolliert.
 2. `TST-EDGE-02` Bagger-Mindestkolonne: Eingabe 1 AK + Bagger → harte Sperre `ERR-RES-002`; Alternativvorschlag „2 AK + Bagger“.
 3. `TST-EDGE-03` Beton-Reifezeit über Wochenende: Einbau Freitag, Reifezeit 72 h KT → Folgegewerk startet Montag + Rest-KT; `0 AK` Sa/So; Gate erfüllt.
 4. `TST-EDGE-04` TGA-Isolation → Merge-Konflikt: KGR 410 vs. KGR 440 Trassenkollision → Konflikt `CON-…`, Status `blocked`, Option A/B/C vorgeschlagen, Audit-Eintrag.
 5. `TST-EDGE-05` Bubble-Up auf Ebene 1: Verzug auf `Ebene 4 LV-Detail` → Warnung steigt bis `Ebene 1 Gesamtprojekt-Master` mit `cpm_delta_at` und betroffenem Pfad.
 6. `TST-EDGE-06` Zyklus: `EA` + `AA` erzeugen Zyklus → `ERR-CPM-005`, Merge blockiert.
 7. `TST-EDGE-07` RBAC-Trennung: `AN` versucht Preis eines anderen AN zu lesen → `403`, Audit-Eintrag.
 8. `TST-EDGE-08` Zeitzone fehlt: Berechnung ohne `timezone` → `ERR-TZ-009`, harte Sperre.
 9. `TST-EDGE-09` Schreibkonflikt: Zwei gleichzeitige Änderungen auf `TAK-*` → `LOCK-*` erzeugt, Konflikt `CON-*`, keine stille Überschreibung, Event + Audit.
10. `TST-EDGE-10` Archivierung/Reaktivierung: `deprecated=true` → lesbar, nicht beschreibbar; Reaktivierung ohne Audit → `ERR-ARCH-011`.
11. `TST-EDGE-11` Eskalation ohne Kanal: Eskalation L2, kein Kanal verfügbar → `ERR-NOTIF-012`, als unzugestellt markiert, Audit-Eintrag.
12. `TST-EDGE-12` Term-Mapping: Übersetzung von `Reifezeit` → `curing time` erzeugt **keine** neue Fachentität, keine neue Version, nur Darstellungsattribut.
13. `TST-EDGE-13` Registrierung ohne Einwilligung: Eingeladener Nutzer registriert sich, lehnt Einwilligung ab → `ERR-DSGVO-013`, kein Projektzugang, `ONB-*` Status `revoked`, Audit-Eintrag.
14. `TST-EDGE-14` Backup/Restore Baseline: Baseline `BL-2026-01-15-V03` wird gesichert (`BKP-*`), später wiederhergestellt (`BKP-*` Restore) → Baseline bleibt unveränderlich, Audit-Eintrag, `EVT-backup_restored`, keine stille Überschreibung.
15. `TST-EDGE-15` Verschlüsselung at rest Audit-Trail: Audit-Eintrag wird geschrieben → verschlüsselt gespeichert (`ENC-*`), Lesbarkeit über Auditor-Rolle nur mit Audit-Eintrag, keine Klartextspeicherung.
16. `TST-EDGE-16` Policy-Änderung: DSGVO-Policy wird von V1 auf V2 geändert → Lama OS zeigt neue Version bei nächster Anmeldung, erneute Einwilligung erforderlich (`ERR-CNS-017`), `EVT-policy_viewed`, neuer `CNS-*`.
17. `TST-EDGE-17` Widerruf Einwilligung: Nutzer widerruft Einwilligung → Projektzugang gesperrt (nicht gelöscht), `ERR-DSGVO-013`, `EVT-consent_revoked`, Audit-Eintrag, Zugriff auf `read` verweigert.
18. `TST-EDGE-18` Einladung abgelaufen: `INV-*` abgelaufen → Registrierung verweigert, `ERR-INV-018`, Audit-Eintrag.
19. `TST-EDGE-19` Geschlossenes System: öffentliche Selbstregistrierung ohne `INV-*` → Registrierung verweigert, `ERR-INV-018`.
20. `TST-EDGE-20` Bootstrap nur einmal: Erstinitialisierung erzeugt `BOOT-*`, danach ist Bootstrap deaktiviert.
21. `TST-EDGE-21` Wesentliche Policy-Änderung: Änderung an Datenkategorien → neue Policy-Version, erneute Einwilligung erforderlich.
22. `TST-EDGE-22` Audit-Manipulation: veränderter Audit-Eintrag → Integritätsprüfung schlägt an, `ERR-AUD-022`.
23. `TST-EDGE-23` Sync-Fehler Root OS ↔ Lama OS: signiertes Payload-Update ohne gültige Identität → `ERR-SYNC-023`, keine Zustandsänderung.
24. `TST-EDGE-24` Legal Hold: Löschauftrag auf Objekt mit Legal Hold → `ERR-HOLD-024`, Löschung blockiert.
25. `TST-EDGE-25` Wiederherstellung ohne Überschreiben: Backup-Restore erzeugt neue Version, Baseline bleibt unverändert.
26. `TST-EDGE-26` Replay-Schutz: dieselbe Consent-Nachricht zweimal gesendet → zweite Nachricht blockiert, keine doppelte Einwilligung.
27. `TST-EDGE-27` Retention-Check: Frist abgelaufen, kein Legal Hold → Löschung erst nach Audit und Freigabe.
28. `TST-EDGE-28` Policy-Diff unklar: Änderung mit unvollständigem Diff → `ERR-POL-021`, manuelle Prüfung.
29. `TST-EDGE-29` Vertrauensfenster schließen: Bootstrap abgeschlossen, erste `ONB-* consented` gesetzt, Audit-Integritätsprüfung OK → `trust_window_closed`, produktive Projektoperationen freigegeben.
30. `TST-EDGE-30` Vertrauensfenster offen: produktive Projektoperation während offenem Vertrauensfenster → `ERR-TRW-026`.
31. `TST-EDGE-31` Bootstrap-Zeitüberschreitung: 24h ohne Abschluss → `ERR-BOOT-027`, Daten bleiben `draft`.
32. `TST-EDGE-32` Restore-Anchor ungültig: Restore ohne gültigen Anchor-Hash → `ERR-RA-028`.
33. `TST-EDGE-33` Löschantrag ohne Rechtsgrundlage: Delete ohne Rechtsgrundlage oder ohne Legal-Hold-Prüfung → `ERR-DEL-029`.
34. `TST-EDGE-34` Nonce-Replay: gleiche Sync-Nachricht mit gleicher Nonce erneut gesendet → `replay_blocked`, kein doppelter Effekt.
35. `TST-EDGE-35` Betroffenenrechte-Endpunkt: Anfrage wird über `POST /sync/betroffenenrechte-request` an Root OS übergeben und dort auditierbar verarbeitet. Erwartet: `AUD-*` erzeugt, Status `received`, kein Fehlercode; bei fehlender `policy_version` → `ERR-POL-019` (Warnung); bei leerer `policy_version` → Anfrage abgelehnt (`assumption: true`); bei fehlender Signatur → `ERR-SYNC-023`; bei fehlendem `nonce` → `replay_blocked`-Event + `AUD-*`, Anfrage abgelehnt.
36. `TST-EDGE-36` Backup-Integrität wiederhergestellt: `backup_ok` wechselt nach erneuter Prüfung auf `true`, `EVT-backup_integrity_restored` wird erzeugt.
37. `TST-EDGE-37` Bootstrap-Reaktivierung: Admin + Auditor bestätigen neuen Token; ohne 2-Personen-Prinzip bleibt Reaktivierung gesperrt.
38. `TST-EDGE-38` Produktive Operation nach Vertrauensfenster-Schließung: `active` wird erst nach `trust_window_closed` gesetzt und produktive Operationen sind dann erlaubt. Erwartet: `ONB-*` wechselt `consented → active`, `EVT-onboarding_activated` + `AUD-*` erzeugt, `edit` auf `TAK-*` erlaubt (Operation erfolgreich; HTTP-Status 200 nur, sofern die Ausgabe HTTP verwendet – ansonsten `assumption: true`), `EVT-*` + `AUD-*` für die Operation.
39. `TST-EDGE-39` Gantt-Draft/Scenario-Schutz: Drag & Drop / Resize / Auto-Balance im Gantt versucht direkten Schreibvorgang in Live/Baseline ohne Commit/Merge → `ERR-CLK-032`, Schreibvorgang blockiert; bei explizitem Commit über `MRG-*` → `EVT-scenario_committed` + `AUD-*` + `MRG-*`.
40. `TST-EDGE-40` Dauer: 480 m², 0,8 h/m², 4 AK, 8 h, 0,85 → `14,5 AT`.
41. `TST-EDGE-41` EVM: BAC 100.000, PV 40.000, EV 35.000, AC 42.000 → SPI `0,88`, CPI `0,83`, EAC `120.000,00 EUR`.
42. `TST-EDGE-42` CPM: A 5 AT; B 3 AT und C 2 AT je `EA` nach A; D 1 AT `EA` nach B und C → Dauer `9 AT`, kritisch A-B-D, C mit Gesamtpuffer `1` und freiem Puffer `1`.
43. `TST-EDGE-43` KT: Einbauende Freitag 12.03.2027 14:00, 72 h → Gate ab Montag 15.03.2027 14:00 (Europe/Berlin).
44. `TST-EDGE-44` Gründungseinladung vor Bootstrap-Abschluss einlösen → `ERR-INV-018`; Bootstrap selbst schließt erfolgreich ab.
45. `TST-EDGE-45` Vertrauensfenster 24 h ohne Schließung → `failed`; `edit` auf `TAK-*` → `ERR-TRW-026`.
46. `TST-EDGE-46` `approval_required → partial → approval_required → merged` gelingt; `rejected → merged` → `ERR-MRG-035`.
47. `TST-EDGE-47` Löschung einer Person → Daten unlesbar, Kettenprüfung erfolgreich, auch nach Restore unlesbar.
48. `TST-EDGE-48` Backup-Störung: Takt-Änderung → `ERR-BKP-015`; Widerruf gelingt; VOB-Entwurf landet in der Warteschlange.
49. `TST-EDGE-49` Schreibversuch ohne Recht → keine neue Version, `access_denied` und `AUD-*`.
50. `TST-EDGE-50` Zusage mit offenem Hindernis → `ERR-LEAN-030`; 7 von 9 Zusagen erfüllt → PPC `78 %`.
51. `TST-EDGE-51` Konflikt: 3 AT, 14.500 EUR, Reifezeit verletzt, Folgegewerk nicht begonnen → `sperre`.
52. `TST-EDGE-52` Offline-Änderung auf veralteter Version → `CON-*`, keine Überschreibung.
53. `TST-EDGE-53` Behinderung nur erfasst → Status `erfasst`, keine Anzeige „Frist gewahrt“.
54. `TST-EDGE-54` Audit-Kette manipuliert und neu berechnet → Abweichung zum externen Anker, `ERR-AUD-022`.
55. `TST-EDGE-55` Klick in der Pfadleiste auf eine Kostenposition → Zielreiter gefiltert; AN ohne Preisrecht sieht keinen Fremdpreis.
56. `TST-EDGE-56` Phasenlogik: Vor Projektstart Schreibzugriff auf `RPT-*`-Ist-Werte → `ERR-PHS-036`; nach `project_started` erlaubt, täglicher Bericht je Gewerk erforderlich.
57. `TST-EDGE-57` Backup-Störung mit VOB-Frist: Während `ERR-BKP-015` externe schriftliche Versendung dokumentiert; Warteschlange plus späterer `AUD-*`; das System zeigt nie eigenmächtig „Frist gewahrt“.
58. `TST-EDGE-58` Bestandsdaten-Migration: Alte Version ohne `base_version_id` → dokumentierter Default mit `assumption: true`, neue Version, keine stille Überschreibung; Altversion bleibt lesbar.
59. `TST-EDGE-59` Merge-Vergleich: Soll und Ist deckungsgleich → `comparison_result = deckungsgleich`; Abweichung → `CON-*` mit Befund `abweichung`.
60. `TST-EDGE-60` Variantenvergleich: Zwei Szenarien mit unterschiedlichen Endterminen → Vergleichsbericht mit Delta in Termin, Kosten und Ressourcen; kein Live-Schreiben.
61. `TST-EDGE-61` Varianten-Promotion: Szenario → Commit über `MRG-*` → `variant_promoted` + `AUD-*`; Baseline bleibt unverändert bis `baseline_set`.
62. `TST-EDGE-62` Bidirektionale Nachverfolgung: Klick `LVP-*` → `LV & DIN 276` gefiltert; Rücksprung-Anker vorhanden; `AN` ohne Preisrecht sieht keinen Fremdpreis.
63. `TST-EDGE-63` Verknüpfungsziel nicht auflösbar → `ERR-LNK-037`; Link als Text, keine Navigation.
64. `TST-EDGE-64` Externer Audit-Anker nicht erreichbar → `anchor_pending: true`; späterer Abgleich; Abweichung → `ERR-AUD-022`.
65. `TST-EDGE-65` Nummerierungsregel: Neuer Code mit gleicher lfd. Nummer in anderer Domain ist zulässig; Lücken werden nicht gefüllt.

* **Nummerierung:** Fortlaufende Testfall-IDs, keine Wiederverwendung; Stand: `TST-EDGE-01` bis `TST-EDGE-65`.

### 1.26 Import-/Export-Mapping

* **GAEB/REB:** LV-Positionen, Mengen, Einheiten → `LVP-*`; neue Importversion erzeugt neue Version, nicht Overwrite.
* **IFC:** Bauteile/Trassen → geometrische Kollisionsprüfung, Referenz auf `TAK-*`.
* **MS Project:** Vorgänge → `TAK-*` + CPM-Links; Kalenderübernahme mit Quellen-/Versionskennzeichnung.
* **Lieferschein-OCR/QR:** → `VOBEvent` + Mengenabgleich Soll/Ist.
* **Tagesberichte:** → `VOBEvent` + AK-Ist + Wettermessung.

**Offline-Erfassung (konsolidiert):**

* **Offline erfassbar:** Tagesbericht, Lieferschein, Fortschritt, Entwurf von Bedenken und Behinderung. Speicherung verschlüsselt, mit Client-UUID, Gerätezeit und Zeitzone, Status `draft`.
* **Offline nicht möglich:** Freigaben, Baselines, Sperren, Rechteänderungen.
* Beim Synchronisieren werden Recht und Einwilligung neu geprüft, die Serverzeit ergänzt und Konflikte als `CON-*` erzeugt, nie überschrieben. Nonce und TTL (15 Minuten) entstehen **beim Senden**, nicht beim Erfassen.

### 1.27 UI-Interaktionsdetails

* Hover-Pop-ups: ein-/ausschaltbar, an Maus angeheftet, max. 6 Felder kompakt (siehe 1.13.2).
* Gemeinsamer Kalenderkopf: ein Datumslineal für Gantt + Volumenprofil.
* Klickverhalten: Linksklick = Details, Doppelklick = `Task-Detail-Modal`, Rechtsklick = 4-Ebenen-Kontextmenü nach 1.13.4 (`gantt_context_menu.json`).
* Filter: persistent pro Nutzer/Rolle.
* Barrierefreiheit: Kontraste, Tastaturnavigation, ARIA-Labels für Pop-ups.
* Performance-Grenzen: ab definierter Zeilenzahl (> 10.000 Takte) Virtualisierung aktiv.

### 1.28 Neutrale Audit-Rolle

* Eigene Rolle `Auditor` mit Rechten `read`, `comment`, `audit`, `approve`, `reject` (Freigabe/Zurückweisung ohne kalkulatorisches Überschreibrecht).
* Führt Audit-Trail (unveränderlich, append-only), Freigabehistorie, Konfliktprotokoll, Versionenvergleich, Nachweisführung, Änderungsgrund, Eskalationsvermerk.
* Audit-Einträge, Audit-Integritätsrecords und Tombstones sind **von regulären Löschfristen ausgenommen**; sie sind lesbar zu halten und dürfen nie stillschweigend gelöscht werden.
* Jede Freigabe/Zurückweisung enthält: Datum/Uhrzeit, Bearbeiter, Entscheidungsgrund, betroffene Version, Bezug auf Regel/Meldung/Baseline.

### 1.29 Reihenfolge der Systemaktionen (verbindlich)

**Vorprüfungen (laufen vor Schritt 1; ersetzen keine späteren Schritte):**

| Vorprüfung | Inhalt | wiederholt in |
| --- | --- | --- |
| 0.1 | Eingehende Sync-Nachricht: Identität, Signatur, Nonce, TTL | Schritt 17 |
| 0.2 | Recht und Sperre (RBAC, `LOCK-*`) | Schritt 5 |
| 0.3 | Verschlüsselungsschlüssel verfügbar | Schritt 11 |
| 0.4 | Nur bei Löschung: Retention und Legal Hold | Schritt 16 |

* **Vorprüfung 0.5:** Vor jedem Schreibvorgang wird die Projektphase geprüft. In `planning` sind Schreibzugriffe auf Ist-Entitäten (`RPT-*`-Ist-Werte, Ist-Mengen aus `DLV-*`) gesperrt: `ERR-PHS-036`. Planwerte dürfen in `planning` als Annahmen geschrieben werden.

 1. **Bootstrap-/Provisioning-Check** (nur in Erstinitialisierung oder kontrollierter Wiederherstellung)
 2. **Onboarding-/Consent-Check** (1.38.4): Ist Nutzer eingeladen? Ist Onboarding abgeschlossen? Ist Einwilligung `consented` und aktuell? Sonst `ERR-ONB-016` / `ERR-DSGVO-013` / `ERR-CNS-017`.
 3. **Validieren** (inkl. Zeit-/Locale-Check nach 1.34)
 4. **Versionieren**
 5. **Berechtigungen prüfen** (RBAC + Lock-Status nach 1.35)
 6. **Konflikte erkennen** (inkl. Schreibkonflikt nach 1.35 & Draft/Scenario-Check `ERR-CLK-032`)
 7. **Bauphysik und Kalender prüfen**
 8. **CPM und Ressourcenkonflikte prüfen**
 9. **Merge / Teilmerge entscheiden**
10. **Roll-up aktualisieren**
11. **Verschlüsselungs-Check** (1.38.3): Sind geschützte Objekte verschlüsselt? Sonst `ERR-ENC-014`.
12. **Audit-Trail schreiben**
13. **Freigabestatus setzen**
14. **Benachrichtigung/Eskalation auslösen** (nach 1.37)
15. **Audit-Integrität prüfen**
16. **Retention-/Legal-Hold-Check**
17. **Root OS ↔ Lama OS Sync-Sicherheitscheck** (für übertragene oder synchronisierte Zustände)

**Hinweis:** Die Nummerierung beginnt absichtlich bei `1` (Bootstrap-/Provisioning-Check) und darf nicht normalisiert oder geglättet werden.

**Transaktionsregeln (konsolidiert):**

* Die Schritte 1 bis 13 laufen in **einer Transaktion**. Die Version aus Schritt 4 ist bis zum Commit vorläufig.
* Bei einer Sperre wird zurückgerollt. Die Abweisung wird in einer eigenen Transaktion als `EVT-*` und `AUD-*` festgehalten.
* Ein Merge-Lauf mit Ergebnis `blocked` ist ein Ergebnis und **wird gespeichert**, samt Konflikt. Die Live-Daten bleiben unverändert.
* Geschützte Objekte werden zu keinem Zeitpunkt unverschlüsselt gespeichert.
* Schritt 13 schreibt in derselben Transaktion einen eigenen `AUD-*`; ohne ihn gibt es keine sichtbare Freigabe (`ERR-AUD-008`).
* Schritt 14 und ausgehende Sync-Nachrichten laufen nach dem Commit über eine Outbox mit Wiederholung. Die Schritte 15 und 16 laufen zusätzlich zeitgesteuert.
* Jeder Schreibvorgang nennt seine `base_version_id`. Ist sie veraltet: `ERR-LOCK-010`, `CON-*`, `LOCK-*`.

### 1.30 Module & Profi-Ergänzungen

* Lieferschein-OCR/QR-Abgleich
* Live-Bautagesberichte
* EVM (`SPI`, `CPI`, `EAC`) nach Abschnitt 1.22
* Baselines (Ghost-Bars) nach Abschnitt 1.23
* Time Impact Analysis (TIA)
* Wetter/Wind-Kranabschaltung
* GAEB/REB/IFC/MS-Project-Schnittstellen nach Abschnitt 1.26
* RBAC nach Abschnitt 1.6
* Szenario-Sandbox mit Undo/Redo (inkl. 1.13.5 `ERR-CLK-032`)
* Term-Mapping nach 1.33
* Zeit-/Locale-Policy nach 1.34
* Locking-Policy nach 1.35
* Archiv-Policy nach 1.36
* Notification-Policy nach 1.37
* DSGVO-/Backup-/Restore-/Verschlüsselungs-/Onboarding-Policy nach 1.38
* Bootstrap-/Policy-Change-/Audit-Integrity-/Sync-Security-/Retention-Policy nach 1.39–1.43

### 1.31 Abschlussregel der Fachspezifikation

Alle bestehenden Funktionen der Master-Reiter und der Root-OS-Systematik bleiben vollständig aktiv. Diese Spezifikation ist **additiv**, **deterministisch prüfbar** und **auditierbar**. Nichts wird ersetzt; alles wird präzisiert, abgesichert und ergänzt. Keine stille Verkürzung, keine stille Glättung, keine stille Überschreibung, keine stille Vereinfachung, keine stille Zusammenführung.

### 1.32 Fachbegriffe – Kanonische Termini (Auszug)

`Bedenkenanmeldung`, `Behinderungsanzeige`, `Nachtragsangebot`, `Reifezeit`, `Trocknungszeit`, `Takt`, `Taktunterbrechung`, `Kolonnenstärke`, `Mindestkolonne`, `Bubble-Up`, `Ghost-Bar`, `Baseline`, `Forecast`, `Ist-Stand`, `Kritischer Pfad`, `Puffer`, `Zyklus`, `Merge-Run`, `Teilmerge`, `Schnittstellenkontrolle`, `Korrekturbedarf`, `Freigabe-Gate`, `Audit-Trail`, `Eskalationsstufe`, `Defaultwert`, `Harte Sperre`, `Schreibkonflikt`, `Sperre`, `Archivierung`, `Reaktivierung`, `Benachrichtigungskanal`, `Einladung`, `Onboarding`, `Einwilligung`, `Geschlossenes System`, `Verarbeitungstätigkeit`, `Auftragsverarbeitung`, `Backup-Punkt`, `Wiederherstellungspunkt`, `Verschlüsselung at rest`, `Schlüsselrotation`, `Policy-Version`, `Bootstrap`, `Vertrauensfenster`, `Legal Hold`, `Retention`, `Sync-Sicherheit`, `Audit-Integrität`, `Provisioning-Token`, `Seed`, `Replay-Schutz`, `Tombstone`, `Löschvermerk`, `Wiederherstellungsanker`, `Policy-Diff`, `Focus-Tier`, `Hover-Lane`, `Cross-Link-Highlight`, `Auto-Balance`, `Set-Docked`, `Prozentuale Planerfüllungsquote (PPC)`, `Make-Ready`, `Last Planner System`, `Zusage (Commitment)`, `Hindernis (Constraint)`, `Wochenarbeitsplan`, `Pull-Plan`, `Time Impact Analysis`, `Outbox`, `Schlüsselvernichtung`, `Löschliste`, `Variante`, `Variantenvergleich`, `Regelregister`, `Projektphase`, `Merge-Vergleichsbefund`.

### 1.33 Terminologie-, Glossar- und Term-Mapping-Logik

**Verbindliche Regeln:**

* Kanonische Fachsprache auf Deutsch.
* Jede fachliche Bezeichnung besitzt: `term_id`, `canonical_label`, `synonyms`, `language_code`, `domain`, `version_id`, `assumption: true|false`, `deviation: true|false`.
* Übersetzungen sind reine Darstellungsattribute und erzeugen **keine** neue Fachentität.
* Die Termini aus 1.32 werden vollständig in das Mapping übernommen.
* Kommt ein Begriff in mehreren Kontexten vor, bleibt der kanonische Begriff gleich; nur die Kontextbeschreibung variiert.

**Artefaktpflicht:** `terms.json` (oder `term_mapping.json`) mit allen kanonischen Fachbegriffen, Synonymen, Übersetzungen, Verwendungsdomänen, Versionsstand, Änderungsverlauf.

**Englische Entsprechungen der neuen Terme (Term-Mapping):**

| Term | Englische Entsprechung | Quelle |
| --- | --- | --- |
| PPC | Percent Plan Complete | 1.51 |
| Make-Ready | Make-Ready | 1.51 |
| Last Planner System | Last Planner System | 1.51 |
| Zusage (Commitment) | Commitment | 1.51 |
| Hindernis (Constraint) | Constraint | 1.51 |
| Wochenarbeitsplan | Weekly Work Plan | 1.51 |
| Pull-Plan | Pull Plan | 1.51 |
| Time Impact Analysis | Time Impact Analysis | 1.12 |
| EVM | Earned Value Management | 1.22, 1.16 |
| PV / EV / AC / BAC / EAC | Planned Value / Earned Value / Actual Cost / Budget at Completion / Estimate at Completion | 1.16 |
| SPI / CPI | Schedule Performance Index / Cost Performance Index | 1.16 |
| AT / KT | Arbeitstag / Kalendertag | 1.11 |
| ES / EF / LS / LF | Early Start / Early Finish / Late Start / Late Finish | 1.12 |
| Outbox | Outbox | 1.29 |
| Schlüsselvernichtung | Crypto-Shredding | 1.43 |
| Löschliste | Erasure Ledger | 1.43 |
| Variante / Variantenvergleich | Variant / Variant Comparison | 1.53 |
| Regelregister | Rule Register | 1.16 |

Diese Terme werden in `terms.json` nach 1.33 aufgenommen. Übersetzungen bleiben Darstellungsattribute und erzeugen keine neuen Fachentitäten.

### 1.34 Zeit-, Locale- und Zeitzonenstandard

**Verbindliche Regeln:**

* Jeder Zeitstempel besitzt: Datum, Uhrzeit, Zeitzone, Locale, Quellenhinweis, Version.
* Interne Speicherung erfolgt einheitlich und deterministisch (ISO 8601 mit Offset + separatem `timezone`-Feld).
* Kalender, Fristen, Events und Audit-Einträge verwenden denselben Zeitstandard.
* Projekt- und Standortkalender dürfen voneinander abweichen, aber nicht ohne dokumentierten Bezug gemischt werden.
* Bei Mehrstandortprojekten ist pro Zone ein eigener Standortbezug zu führen.
* Fehlt Zeitzone oder Locale: harte Sperre, wenn Berechnung sonst unklar; sonst konservativer Default mit Audit-Hinweis.

**Artefaktpflicht:** `time_policy.json` mit Standard-Zeitzone, Standard-Locale, Umrechnungsregeln, Projekt-/Zonenbezug, Fallback-Regeln, Version und Quelle.

### 1.35 Schreibkonflikt-, Sperr- und Parallelitätslogik

**Verbindliche Regeln:**

* Jede schreibende Operation prüft vor dem Commit: Version, Lock-Status, Berechtigung, Konfliktlage.
* Gleichzeitige Änderungen dürfen **nicht** stillschweigend überschrieben werden.
* Bei zwei Änderungen auf derselben Entität oder demselben abhängigen Objekt gilt: 1) Konflikt erzeugen, 2) Merge-/Sperrentscheidung, 3) erst danach Freigabe.
* Sperren können sein: hart, rollenbezogen, objektbezogen, mergebezogen.
* Ein lockierter Datensatz bleibt lesbar, aber nicht ohne Freigabe beschreibbar.
* Bei parallelen Änderungen wird ein Konflikt-Eintrag erzeugt, der die konkurrierenden Quellen dokumentiert.
* Es darf **nie** eine stille Überschreibung geben; nur der freigegebene, konfliktbereinigte Stand gilt als neue Version; alle abgewiesenen Versuche bleiben im Event- und Audit-Stream erhalten.

**Artefaktpflicht:** `locking_policy.json` mit Lock-Typen, Schreibprioritäten, Konfliktbehandlung, Parallelitätsregeln, Reopen-Regeln, Auditpflichten.

### 1.36 Archiv-, Aufbewahrungs- und Reaktivierungslogik

**Verbindliche Regeln:**

* `deprecated=true` bedeutet nicht gelöscht, sondern nicht mehr aktiv.
* Jede Entität bleibt nachvollziehbar im Verlauf erhalten.
* Archivierte Objekte bleiben lesbar.
* Reaktivierung nur durch berechtigte Rolle und mit Audit-Eintrag.
* Jede Archivierung benötigt: Grund, Zeitpunkt, auslösende Regel, Version, verantwortliche Rolle.
* Jede Reaktivierung benötigt ebenfalls: Grund, Version, Audit-Eintrag, Freigabe (sofern fachlich nötig).
* Aufbewahrung und Lesbarkeit sind so zu regeln, dass Baselines, Audit-Trails, Konflikte und VOB-Nachweise nie ihre Rückverfolgbarkeit verlieren.

**Artefaktpflicht:** `archive_policy.json` mit Aufbewahrungsstufen, Archivstatus, Reaktivierungsregeln, Sichtbarkeitsregeln, Auditanforderungen, Versionsbezug.

### 1.37 Eskalations- und Benachrichtigungskanal

**Verbindliche Regeln:**

* Jede Eskalation erzeugt mindestens einen kanalisierten Hinweis.
* Kanal wird je nach Systemumgebung konfiguriert, z. B. In-App-Hinweis, Aufgabenliste, Protokollmarker, E-Mail-Hinweis, Webhook, Audit-Vermerk.
* Der Kanal darf dokumentiert, aber nicht stillschweigend ersetzt werden.
* Eine Eskalation ist erst vollständig, wenn: Status gesetzt, Kanal ausgelöst, Audit-Eintrag geschrieben, verantwortliche Rolle zugeordnet.
* Ist kein Kanal verfügbar, wird die Eskalation trotzdem protokolliert und als **unzugestellt** markiert.

**Artefaktpflicht:** `notification_policy.json` mit Eskalationskanälen, Prioritäten, Zustellregeln, Fallback-Kanal, Wiederholungslogik, Audit-Bezug.

### 1.38 Datenschutz-, Backup-, Restore-, Verschlüsselungs- und Onboarding-Policy (verbindlich, projektbezogen)

**Grundprinzip (nicht verhandelbar):**

* Root OS ist ein **in sich geschlossenes System** mit **geschlossener Benutzergruppe**. Registrierung erfolgt **nur auf Einladung** (`INV-*`) und **Projektzuweisung**. Es gibt **keine öffentliche Selbstregistrierung**.
* Jede Policy ist **projektbezogen** und **versioniert**. Jedes Projekt (`PRJ-*`) hat eigene Policy-Versionen (`DSGVO-*`, `BKP-*`, `ENC-*`, `ONB-*`).
* **Lama OS** (Website/Frontend) ist die **Informations-, Einwilligungs- und Anzeige-Schnittstelle** für Registrierung, Onboarding und Policy-Änderungen.
* **Root OS** (Backend) ist die **Durchsetzungs-, Versionierungs- und Audit-Instanz**.
* Bei **Account-Erstellung** wird jeder Nutzer über DSGVO, Backup, Restore, Verschlüsselung, Zugriffsrechte, Speicherfristen und Betroffenenrechte **informiert**. Die Einwilligung wird erfasst, versioniert und auditierbar gespeichert.
* **Go-Live:** Mit Inbetriebnahme sind alle Policies **verbindlich aktiv**. Kein Nutzer erhält Projektzugang ohne abgeschlossenes Onboarding und gültige Einwilligung.

#### 1.38.1 DSGVO-/Datenschutz-Policy (projektbezogen, verbindlich)

* Projektbezogene **Verarbeitungstätigkeiten** (`DSGVO-*`) mit Zweck, Rechtsgrundlage, Datenkategorien, Empfängern, Speicherfristen, Löschfristen, technischen und organisatorischen Maßnahmen (TOM).
* **Zweckbindung** und **Datenminimierung** sind durchzusetzen; personenbezogene Daten in Tagesberichten, Lieferscheinen, Fotos sind auf das fachlich erforderliche Maß zu beschränken.
* **Betroffenenrechte** (Auskunft, Berichtigung, Löschung, Einschränkung, Übertragbarkeit, Widerspruch) sind technisch umzusetzen und über Lama OS zugänglich zu machen.
* **Auftragsverarbeitung** (AVV) zwischen Bauherr, Baumanagement, AN, Querplaner ist als Vertragsdokument pro Projekt zu hinterlegen und zu versionieren.
* **Rollenbasierte Sichtbarkeit** personenbezogener Daten streng nach RBAC (1.6).
* **Policy-Änderung:** neue Version, erneute Information über Lama OS bei nächster Anmeldung, ggf. erneute Einwilligung (`CNS-*`).
* **Löschfristen** sind technisch durchzusetzen; Löschung erzeugt Audit-Eintrag, keine stille Löschung.
* **Datenpanne** (Data Breach): Erfassung, Bewertung, Meldung, Dokumentation, Audit-Eintrag.

#### 1.38.2 Backup-/Restore-Policy (projektbezogen, verbindlich)

* **Backup-Punkte** (`BKP-*`) mit Intervall (täglich/wöchentlich/monatlich, konfigurierbar), Aufbewahrung analog 1.36, Integritätsprüfung (Checksummen, Verifikation).
* **Wiederherstellungspunkte** mit konfigurierbaren RPO/RTO.
* **Umfang:** Baselines, Audit-Trail, Konflikte, VOB-Nachweise, Events, Versionen, Term-Mapping, Einwilligungen (`CNS-*`), Policies (`DSGVO-*`, `BKP-*`, `ENC-*`, `ONB-*`).
* **Separate Schlüsselhierarchie:** Backups werden **nicht** mit operativen Schlüsseln verschlüsselt, sondern mit einer eigenen Backup-Schlüsselhierarchie `ENC-BKP-*`. Operative Daten verwenden `ENC-OPS-*` bzw. die operative Schlüsselklasse.
* **Restore** erzeugt Audit-Eintrag, `EVT-backup_restored`, keine stille Überschreibung bestehender Objekte; Restore-Ziel ist eine neue Version, nicht das Überschreiben der Baseline.
* **Restore-Tests** regelmäßig, mit Audit-Eintrag.
* **Backup-Löschung** nur nach Ablauf der Aufbewahrungsfrist und mit Audit-Eintrag.
* **Backup-Fehlschlag** erzeugt `ERR-BKP-015` und blockiert Schreibvorgänge auf geschützten Objekten, bis Integrität wiederhergestellt ist.
* **Restore und Audit-Integrität:** Ein Restore erzeugt einen neuen Wiederherstellungsanker (`restore_anchor_hash`) und eine neue Branch-Referenz der Audit- und Versionierhistorie; frühere Audit-Hashes bleiben unverändert.
* **Backup-Integrität:** `backup_ok` wird im `backup_point` geführt. Nur wenn `backup_ok = true`, darf ein Restore gestartet werden. Wiederherstellung eines fehlerhaften Backups erzeugt `EVT-backup_integrity_restored`.

#### 1.38.3 Verschlüsselung-at-rest-Policy (projektbezogen, verbindlich)

* **Verschlüsselung** für: Baselines, Audit-Trail, Konflikte, VOB-Nachweise, Events, Versionen, personenbezogene Daten, Einwilligungen (`CNS-*`).
* **Schlüsselverwaltung** (`ENC-*`): KMS, Rotation, Zugriff nur durch autorisierte Rolle (`key_rotate`, `read_key_metadata`), kein Klartextschlüssel in Logs.
* **Audit-Trail-Lesbarkeit** bleibt erhalten: Verschlüsselung darf Append-Only und Nachvollziehbarkeit nicht einschränken; Entschlüsselung nur mit Audit-Eintrag, wenn sensible Daten gelesen werden.
* **Bei Projektende:** Schlüssel archivieren (nicht löschen), damit Nachweise lesbar bleiben.
* **Verschlüsselungs-Check** ist Teil der Systemaktionsreihenfolge (1.29 Schritt 11); fehlende Verschlüsselung erzeugt `ERR-ENC-014` und blockiert Speicherung.

#### 1.38.4 Onboarding-/Registrierungs-Policy (Account-Erstellung, projektbezogen, verbindlich)

* **Registrierung nur auf Einladung** (`INV-*`). Einladung enthält: Projekt, Rolle, Los (falls AN), Einladungsfrist, Einlader, Policy-Versionen (`DSGVO-*`, `BKP-*`, `ENC-*`, `ONB-*`).
* Bei **Registrierung** (Lama OS) wird der Nutzer **informiert** über: DSGVO-Policy (Version), Backup-Policy (Version), Verschlüsselungs-Policy (Version), Onboarding-Policy (Version), RBAC-Zuordnung (Rolle, Projekt, Los), Speicherfristen, Betroffenenrechte, Kontakt.
* **Einwilligung** (`CNS-*`) wird erfasst mit: `consent_id`, `user_id`, `policy_version`, `timestamp`, `timezone`, `locale`, `ip_hash`, `scope` (Projekt, Rolle, Los), `status` (`pending | informed | consented | revoked`).
* **Ohne Einwilligung** (`consented`): keine Projektzuweisung, `ERR-DSGVO-013`, `ONB-*` Status `revoked`, Audit-Eintrag.
* **Onboarding-Status:** `pending | invited | informed | consented | active | revoked | expired`. Ohne `active` kein Projektzugang. Der Übergang `consented → active` (nach `trust_window_closed`) erzeugt `EVT-onboarding_activated` + `AUD-*`.
* **Policy-Änderung:** neue Version → Lama OS zeigt neue Version bei nächster Anmeldung → erneute Einwilligung erforderlich (`ERR-CNS-017`), wenn wesentlich.
* **Widerruf der Einwilligung:** Projektzugang wird **gesperrt** (nicht gelöscht), `ERR-DSGVO-013`, `EVT-consent_revoked`, Audit-Eintrag.
* **Einladung abgelaufen:** `ERR-INV-018`, Audit-Eintrag, keine Registrierung.
* **Geschlossenes System:** öffentliche Selbstregistrierung ohne `INV-*` wird verweigert (`ERR-INV-018`).

#### 1.38.5 Steuerung durch Root OS ↔ Lama OS (Website)

* **Lama OS** (Frontend):
  * zeigt Policies bei Registrierung, Anmeldung und Policy-Änderung,
  * erfasst Einwilligung (`CNS-*`),
  * zeigt Onboarding-Status,
  * zeigt Betroffenenrechte,
  * zeigt Policy-Versionen und Änderungshinweise.
* **Root OS** (Backend):
  * speichert Einwilligung versioniert und auditierbar,
  * setzt RBAC um,
  * prüft Onboarding-Status vor Projektzuweisung (`active` erforderlich),
  * steuert Backup, Restore, Verschlüsselung,
  * schreibt Audit-Trail,
  * löst Benachrichtigungen aus (1.37).
* **Bidirektionale Synchronisation:**
  * Lama OS sendet Einwilligung + Version an Root OS (`EVT-consent_recorded`),
  * Root OS bestätigt mit `EVT-*` + `AUD-*`,
  * Root OS sendet Policy-Update an Lama OS (`EVT-policy_viewed`),
  * Lama OS zeigt neue Version bei nächster Anmeldung.
* **Schnittstellenvertrag:** `root_os_lama_os_sync.json` mit Endpunkten, Feldern, Fehlercodes, Idempotenzregeln, Retry-Regeln.
* **Mandatory-Endpunkte (Mindestumfang):**
  * Root OS → Lama OS: `GET /sync/policy/current`, `GET /sync/onboarding/status`, `GET /sync/consent/status`, `GET /sync/health`
  * Lama OS → Root OS: `POST /sync/registration`, `POST /sync/consent`, `POST /sync/consent/revoke`, `POST /sync/policy/ack`, `POST /sync/bootstrap/ack`, `POST /sync/betroffenenrechte-request`
* **Betroffenenrechte-Endpunkt – Response-Status:** `POST /sync/betroffenenrechte-request` liefert einen der folgenden Status: `received | processing | answered | rejected`. `received` = Anfrage angenommen und auditierbar gespeichert; `processing` = in Bearbeitung; `answered` = Antwort an betroffene Person übergeben; `rejected` = Anfrage abgelehnt (mit Grund).
* **Betroffenenrechte-Endpunkt – Pflichtfelder:** Der Request enthält mindestens: `policy_version` (Version der geltenden DSGVO-Policy), `user_id` (betroffene Person), `request_type` (`access | rectification | erasure | restriction | portability | objection`), `signature` (Signatur der Nachricht), `nonce` (Replay-Schutz), `message_id`, `issued_at`, `timezone`, `locale`. Fehlt `policy_version` → `ERR-POL-019` (Warnung); bei leerer `policy_version` → Anfrage wird abgelehnt (`assumption: true` für spezifischen Fehlercode). Fehlt `signature` → `ERR-SYNC-023`. Fehlt `nonce` → `replay_blocked`-Event wird ausgelöst (Audit-Eintrag), Anfrage wird abgelehnt.
* **Geschlossenes System:** Registrierung nur auf Einladung (`INV-*`); jede Registrierung erzeugt `ONB-*` + `AUD-*`; ohne `INV-*` keine Registrierung.
* **Policy-Versionierung:** Jede Policy hat `policy_id`, `policy_version`, `effective_from`, `effective_to`, `project_id`, `changed_by`, `changed_at`, `audit_ref`.
* **Replay-Schutz:** Jede Sync-Nachricht enthält `nonce` (kryptografisch zufällig oder UUIDv4), `issued_at`, `expires_at` (TTL 15 Minuten), `idempotency_key`, `message_id`; verwendete Nonces werden mindestens 30 Tage oder bis Ende des Projektzyklus registriert. Double-Use wird verworfen.

**Artefaktpflicht:** `dsgvo_policy.json`, `backup_policy.json`, `encryption_policy.json`, `onboarding_policy.json`, `root_os_lama_os_sync.json`.

#### 1.38.6 Verhalten bei Störung von Backup oder Verschlüsselung (konsolidiert)

* „Backup fehlt“ heißt: kein verifiziertes Backup innerhalb von 24 h plus 4 h Toleranz (`DEF-BKP-01`) **[A]**. Das erste Backup entsteht im Bootstrap (1.39).
* Während `ERR-BKP-015` bleiben als reine Anfügungen erlaubt: `AUD-*`, `EVT-*`, Backup-Status, Widerruf der Einwilligung, Setzen eines Legal Hold, Betroffenenanfragen. VOB-Meldungen werden verschlüsselt mit Zeitstempel als Entwurf in einer Eingangswarteschlange angenommen. Alle anderen Schreibvorgänge auf geschützten Objekten bleiben blockiert.
* Während `ERR-ENC-014` wird nichts Geschütztes gespeichert. Die Oberfläche sagt das deutlich und weist darauf hin, fristgebundene VOB-Meldungen außerhalb des Systems schriftlich zu versenden. Ein technisches Protokoll ohne Personenbezug wird nach der Behebung in `AUD-*` übernommen. Ein Widerruf sperrt den Zugang sofort.

* **VOB-Fristen auch bei Backup-Störung:** Während `ERR-BKP-015` müssen fristgebundene VOB-Meldungen **auch außerhalb des Systems schriftlich versendet** werden (analog zu `ERR-ENC-014`). Der Warteschlangeneintrag sichert nur die technische Nachverfolgung; die externe Versendung wird nach der Behebung in `AUD-*` übernommen. Die rechtliche Fristprüfung bleibt bei der verantwortlichen Person (1.19).

### 1.39 Erstinitialisierung, Bootstrap & Vertrauensfenster

#### 1.39.1 Grundregel

Das System ist ein **geschlossenes, projektgebundenes System**. Es gibt **keine öffentliche Selbstregistrierung**. Dennoch muss der allererste sichere Startzustand definierbar sein. Dafür existiert ein **einmaliger Bootstrap-Modus** und ein daran anschließendes **Vertrauensfenster**.

**Vertrauensfenster:** Die ersten **24 Stunden nach Bootstrap-Deaktivierung**. In diesem Fenster sind nur Hardening, Einladung, Policy-Finalisierung, Audit-Checks, Integritätsprüfungen und initiale Verifikation erlaubt; produktive Projektoperationen sind gesperrt, bis das Fenster ausdrücklich geschlossen wird.

#### 1.39.1.1 Schließung

Das Vertrauensfenster wird als geschlossen markiert, wenn **alle** folgenden Bedingungen erfüllt sind:

1. Der Bootstrap ist gemäß 1.39.3 erfolgreich abgeschlossen.
2. Mindestens eine gültige Einladung (`INV-*`) ist erzeugt und freigegeben.
3. Mindestens ein Onboarding-Vorgang (`ONB-*`) hat den Status `consented`.
4. Die erste Audit-Integritätsprüfung nach Bootstrap ist erfolgreich.
5. Der erste Audit-Eintrag ist verkettet und prüfbar.
6. Die Bootstrap-Rechte wurden deaktiviert.
7. Es liegen keine offenen `BOOT-*`-Fehler und keine offenen `LOCK-*`-Sperren auf Bootstrap-Objekten vor.
8. Die Schließung wird durch die Root-OS-Audit-/Systeminstanz ausgeführt.

Das Schließen erzeugt:

* `trust_window_closed`
* `ERR-TRW-026` falls produktive Operationen während offenem Vertrauensfenster angefordert wurden.

#### 1.39.1.2 Onboarding-Status im Vertrauensfenster

Während das Vertrauensfenster offen ist, gilt:

* Ein Nutzer darf maximal den Status `consented` erreichen.
* Der Status `active` darf **erst nach Schließung des Vertrauensfensters** gesetzt werden.
* Ein `consented`-Nutzer ist informiert und eingewilligt, erhält aber noch keinen produktiven Projektzugang.
* `active` ist die erste produktive Freigabestufe nach Schließung des Vertrauensfensters.

**Produktive Projektoperationen (Definition):** Produktive Projektoperationen sind: `edit`, `approve`, `lock`, `version` auf Projektobjekten (`Project`, `Zone`, `BA`, `LPH`, `Los`, `KGR`, `LVPosition`, `Takt`, `Resource`, `Calendar`, `Baseline`, `VOBEvent`, `MergeRun`, `Conflict`). `read` auf Projektobjekten ist während des offenen Vertrauensfensters nur für User mit `bootstrap_admin`-Recht erlaubt. Alle anderen Rollen haben kein `read` auf Projektobjekten.

#### 1.39.1.3 TrustWindow-Entität

Entität: `TrustWindow`\
Präfix: `TRW-*`

Pflichtfelder:

* `trw_id`
* `bootstrap_id` (Referenz auf `BOOT-*`)
* `project_id`
* `opened_at`
* `opened_by`
* `expires_at`
* `closed_at`
* `closed_by`
* `status` (`open | closing | closed | failed`)
* `closure_conditions` (Liste der 8 Bedingungen aus 1.39.1.1)
* `closure_evidence` (Referenzen auf `INV-*`, `ONB-*`, `AUD-*`)
* `audit_ref`
* `timezone`
* `locale`

#### 1.39.2 Bootstrap-Modus

Der Bootstrap-Modus ist ausschließlich für:

* Erstinstallation,
* Erstkonfiguration,
* Wiederherstellung nach vollständigem Neuaufbau,
* kontrollierte Mandanteninitialisierung.

**Bootstrap-Scope:**

* `system` = einmalige Plattforminstallation
* `project` = einmal pro Projekt/tenant

Im Bootstrap-Modus dürfen nur folgende Minimalaktionen ausgeführt werden:

* Projektstamm anlegen,
* erste Root-OS-Basisrollen definieren,
* erste Einladung erzeugen,
* erste Policy-Versionen hinterlegen,
* Sicherheitsparameter setzen,
* Audit-Basis aktivieren.

#### 1.39.3 Initialisierungsregeln

* Bootstrap darf nur durch einen **gesicherten Initialisierungspfad** erfolgen.
* Zulässige Pfade sind ausschließlich:
  1. **Out-of-band administrativer CLI-/Konsole-Zugriff** auf einem vertrauenswürdigen System, oder
  2. **Signiertes Provisioning-/Seed-Verfahren** über einen abgesicherten Wartungskanal.
* Lama OS darf den Bootstrap **nicht** auslösen.
* Der Initialisierungspfad muss explizit dokumentiert werden.
* Bootstrap ist **zeitlich begrenzt** auf **24 Stunden ab erstem gültigen Aktivierungszeitpunkt** und nach erfolgreichem Abschluss automatisch zu deaktivieren.
* Das 24h-Limit gilt **pro Scope**. Ein aktiver `system`-Bootstrap blockiert alle `project`-Bootstraps bis Abschluss. Nach Abschluss des `system`-Bootstraps öffnet sich ein neues 24h-Fenster für den ersten `project`-Bootstrap; weitere `project`-Bootstraps laufen sequenziell, jeweils mit eigenem 24h-Fenster.
* Der Bootstrap gilt als **erfolgreich abgeschlossen**, wenn alle folgenden Bedingungen erfüllt sind:
  * Projekt-/Systemstamm angelegt,
  * erste Basisrollen gesetzt,
  * erste Einladung erstellt,
  * mindestens eine gültige Policy-Version gespeichert,
  * Audit-Basis / Integritätsanker initialisiert,
  * Bootstrap-Rechte deaktiviert,
  * Bootstrap-Audit-Eintrag geschrieben.
* Wird die 24h-Frist überschritten, ohne dass die Abschlussbedingungen erfüllt sind, wird der Bootstrap als `failed` markiert; produktive Nutzung bleibt gesperrt, bis ein Reaktivierungsprozess erfolgreich abgeschlossen ist.
* Bei Zeitüberschreitung bleiben bereits angelegte Bootstrap-Daten als `draft` markiert; eine Reaktivierung kann fortsetzen oder verwerfen.
* Während Bootstrap gelten reduzierte, eng begrenzte Rechte.
* Die volle RBAC-Matrix wird erst nach Bootstrap-Abschluss aktiv; während Bootstrap gilt nur ein enger, explizit ausgewiesener Bootstrap-Rechteumfang.
* Nach Bootstrap gilt wieder ausschließlich die normale RBAC- und Onboarding-Logik.

**Bootstrap-Rechteumfang (nur während Bootstrap):**

* `bootstrap_admin`
* `invite`
* `policy_change`
* `audit`
* `read` nur auf `Bootstrap`, `Policy`, `AuditIntegrityRecord` und systembezogene Bootstrapping-Objekte
* kein `read` auf produktive Projektobjekte
* kein `edit` auf produktive Fachdaten
* kein `approve`
* kein `lock`
* kein `version` auf produktiven Projektobjekten

#### 1.39.4 Provisioning-Token / Seed

* Ein Bootstrap darf nur mit einem gültigen, versionierten **Provisioning-Token** oder einem gleichwertigen Seed-Verfahren erfolgen.
* Seed-/Token-Herkunft, Gültigkeitszeitraum, Signatur, Aussteller und Zweck sind zu protokollieren.
* Seeds dürfen nicht im Klartext gespeichert werden.
* Bootstrap-Token sind **revokierbar**; Revokation erzeugt Audit-Eintrag und Denylist-Eintrag. Jede nach Revokation eingereichte Bootstrap-Nachricht wird mit `ERR-BOOT-020` blockiert.
* Jeder Bootstrap-Vorgang erzeugt:
  * `BOOT-*`
  * `EVT-bootstrap_initialized`
  * `AUD-*`
* Bootstrap-Reaktivierung ist nur im **2-Personen-Prinzip** zulässig: mindestens **Admin + Auditor** (beide berechtigt) und nur mit neuem, gültigem Token/Seed.
* Reaktivierung erfordert:
  * Admin mit `bootstrap_admin`
  * Auditor mit `audit`
  * zwei getrennte Bestätigungen im Audit-Trail
  * ohne beide Bestätigungen bleibt Reaktivierung gesperrt (`ERR-BOOT-020`)
* Bootstrap-Reaktivierung öffnet **kein neues Vertrauensfenster automatisch**. Nach Reaktivierung gilt zunächst wieder nur der Bootstrap-/Wartungsmodus; produktiver Übergang setzt die reguläre Schließlogik erneut voraus.

#### 1.39.5 Erste Einladung

* Der allererste Zugang eines Nutzers geschieht nicht über freie Registrierung, sondern über eine **Einladung**.
* Erst nach erfolgreichem Bootstrap dürfen Einladungen erzeugt werden.
* Der erste administrative oder projektleitende Zugang ist versioniert, auditierbar und auf den Bootstrap-Kontext zurückführbar.

#### 1.39.6 Artefaktpflicht

Ergänzend wird eine neue Konfiguration gefordert:

* `bootstrap_policy.json`

Diese Datei enthält mindestens:

* Bootstrap-Zustände,
* erlaubte Initialisierungsaktionen,
* Token-/Seed-Regeln,
* Reaktivierungsregeln,
* Auditpflichten,
* Deaktivierungsregeln,
* Fail-Safe-Regeln.

#### 1.39.7 Bootstrap, Gründungseinladungen und Vertrauensfenster (Details)

**Zwei Arten von Einladungen:** Die in 1.39.2 und 1.39.3 genannte „erste Einladung“ ist eine **Gründungseinladung**. Sie wird im Bootstrap nur **erzeugt** (Status `pending`) und ist erst **nach** dessen Abschluss zustellbar und einlösbar. 1.39.5 gilt für die Zustellung, die Einlösung und alle regulären Einladungen.

**Gründungspersonen [A]:** Das Provisioning-Token (1.39.4) benennt zwei verschiedene natürliche Personen, `Admin` und `Auditor`, mit ihren öffentlichen Schlüsseln. Es werden genau diese beiden Gründungseinladungen erzeugt. Die Freigabe nach Bedingung 2 in 1.39.1.1 erfolgt durch die Signatur des Tokens.

**Recht `bootstrap_create` [A]:** Ergänzt den Bootstrap-Rechteumfang um das einmalige **Anlegen** von Projektstamm, Basisrollen, Kalender, Zeitzone, Locale, Policy-Versionen, Schlüsseln, Audit-Anker und Benachrichtigungskanal. Es ist kein `edit` auf produktiven Fachdaten und erlischt mit Abschluss des Bootstraps.

**Verbindliche Reihenfolge:**

1. Token prüfen.
2. Projektstamm und Basisrollen anlegen.
3. Sicherheitsparameter setzen: Schlüssel (`ENC-*`), Audit-Anker, Kanal.
4. Erste Policy-Versionen (`DSGVO-*`, `BKP-*`, `ENC-*`, `ONB-*`) speichern.
5. Gründungseinladungen erzeugen.
6. Erstes Backup erstellen und verifizieren.
7. Bootstrap-Rechte deaktivieren, Audit-Eintrag schreiben: Bootstrap erfolgreich, Vertrauensfenster offen.
8. Gründungseinladungen zustellen; Status bis maximal `consented`.
9. Erste Audit-Integritätsprüfung.
10. Die 8 Bedingungen aus 1.39.1.1 prüfen, Fenster schließen, erst dann `consented → active`.

**Ergänzende Regeln:**

* Im offenen Fenster dürfen die Gründungspersonen mit Status `consented` nur die in 1.39 erlaubten, nicht produktiven Aktionen ausführen (`invite`, `policy_change`, `audit`).
* Das Recht `bootstrap_admin` aus 1.6 ist von den befristeten **Bootstrap-Rechten** aus 1.39.3 zu unterscheiden: Es bleibt beim Gründungs-Admin und erlaubt im offenen Fenster nur `read`, und nur mit gültigem `CNS-*`.
* Läuft das Fenster nach 24 h ab, ohne geschlossen zu sein, wird `TRW.status = failed`. Produktive Operationen bleiben gesperrt. Neustart nur über die Reaktivierung im 2-Personen-Prinzip.
* **Reaktivierung ohne vorhandene Accounts:** Die beiden Gründungspersonen bestätigen getrennt per Signatur über den gesicherten Initialisierungspfad. Das gibt keinen Projektzugang und erzeugt je einen `AUD-*`.
* Ein Vertrauensfenster wird nur für Bootstraps mit Scope `project` eröffnet **[A]**.

### 1.40 Policy-Änderungslogik, Wesentlichkeit & erneute Einwilligung

#### 1.40.1 Grundregel

Jede Policy-Version ist versioniert, auditierbar und projektbezogen. Nicht jede Änderung löst automatisch eine neue Einwilligung aus. Dafür braucht es eine klare Wesentlichkeitslogik.

#### 1.40.2 Wesentlichkeitskriterien

Eine Policy-Änderung ist **wesentlich**, wenn mindestens eines der folgenden Merkmale betroffen ist:

* Zweck der Verarbeitung,
* Datenkategorien,
* Empfängergruppen,
* Speicherfristen,
* Löschfristen,
* Rechtsgrundlage,
* Zugriffsrechte,
* technische Schutzmaßnahmen,
* Backup-/Restore-Regeln,
* Verschlüsselungsregeln,
* Onboarding- oder Einwilligungslogik,
* Root-OS ↔ Lama-OS-Schnittstellenregeln,
* Projekt- oder Rollenzuordnung,
* Betroffenenrechte.

#### 1.40.3 Folgen nicht wesentlicher Änderungen

* Nicht wesentliche Änderungen erzeugen eine neue Policy-Version.
* Sie müssen dokumentiert und angezeigt werden.
* Eine erneute Einwilligung ist nur erforderlich, wenn die Änderung wesentlich ist.
* Die Änderung bleibt dennoch vollständig auditierbar.

#### 1.40.4 Folgen wesentlicher Änderungen

* Wesentliche Änderungen erzeugen:
  * neue Policy-Version,
  * `EVT-policy_changed`,
  * Anzeige in Lama OS bei nächster Anmeldung,
  * erneute Informationspflicht,
  * ggf. erneute Einwilligung (`CNS-*`).
* Bis zur erneuten Einwilligung kann der Zugriff auf betroffene Funktionen oder Projekte eingeschränkt werden.
* Die Entscheidung, ob ein Bereich gesperrt wird, ist regelbasiert und auditierbar.

#### 1.40.5 Diff-Logik

* Die kanonische Maschinenform für Policy-Diffs ist **RFC 6902 JSON Patch**.
* Zusätzlich wird eine lesbare Kurzmatrix geführt mit:
  * vorherige Version,
  * aktuelle Version,
  * geänderte Felder,
  * Wirkung auf Rollen,
  * Wirkung auf Projekte,
  * Wirkung auf Zugriff,
  * Wirkung auf Speicherfristen,
  * Wirkung auf Backup/Verschlüsselung/Onboarding.
* Wenn ein Sachverhalt nicht sinnvoll als JSON Patch abbildbar ist, wird ein ergänzender erklärender Diff-Block gespeichert; der JSON Patch bleibt trotzdem die führende Referenz.

#### 1.40.6 Artefaktpflicht

Ergänzend wird eine neue Konfiguration gefordert:

* `policy_change_policy.json`

Diese Datei enthält mindestens:

* Wesentlichkeitskriterien,
* Diff-Regeln,
* Re-Consent-Regeln,
* Sperrregeln,
* Anzeige-Regeln,
* Audit-Regeln.

### 1.41 Audit-Integrität, Manipulationsschutz & Nachweisverkettung

#### 1.41.1 Grundregel

Der Audit-Trail ist nicht nur append-only, sondern auch **manipulationsnachweisbar**.

#### 1.41.2 Integritätsregeln

* Jeder Audit-Eintrag erhält:
  * Sequenznummer,
  * Zeitstempel,
  * eindeutige ID,
  * Referenzen auf Auslöser,
  * optional einen Hash des vorherigen Eintrags.
* Dadurch entsteht eine **verkettete Nachweisstruktur**.
* Änderungen an bereits geschriebenen Audit-Einträgen sind verboten.
* Löschung von Audit-Einträgen ist verboten.
* Audit-Einträge, Audit-Integritätsrecords und Tombstones sind **nicht durch Retention löschbar**; sie bleiben mindestens lesbar und unverändert erhalten.
* Jede Integritätsverletzung erzeugt einen expliziten Alarm-/Fehlereintrag.

#### 1.41.3 Prüfbarkeit

* Das System muss Audit-Integrität prüfen können.
* Ein Prüflauf muss feststellen:
  * ob Sequenzen lückenlos sind,
  * ob Verkettungen intakt sind,
  * ob Einträge fehlen,
  * ob Einträge manipuliert wurden,
  * ob Signaturen oder Hashes nicht mehr passen.
* Bei Integritätsverletzung wird der betroffene Bereich als kompromittiert markiert.
* Bei Restore aus Backup wird kein Audit-Historienbestand überschrieben; stattdessen wird ein neuer Branch mit `restore_anchor_hash` angelegt, der auf den letzten konsistenten Stand des Backups verweist.
* Bei jedem Restore wird `restore_anchor_hash` gegen den Hash des `source_backup_id` geprüft. Mismatch → `ERR-RA-028`, Branch blockiert, Audit-Eintrag. Bei jeder Audit-Integritätsprüfung wird `restore_anchor_hash` erneut gegen den `source_backup_id`-Hash geprüft.

#### 1.41.3.1 AuditBranch / Restore-Branch

Für Wiederherstellungen wird eine eigene Branch-Entität eingeführt:

* `AuditBranch`
* Präfix: `ABR-*`

Pflichtfelder:

* `abr_id`
* `source_backup_id`
* `restore_anchor_hash`
* `created_at`
* `created_by`
* `project_id`
* `base_version_id`
* `branch_state`
* `audit_ref`
* `restore_reason`
* `timezone`
* `locale`

Ein Restore erstellt **keinen** Überschreibvorgang. Stattdessen wird ein neuer Branch (`ABR-*`) angelegt. Die Audit-Verkettung bleibt vollständig nachvollziehbar.

#### 1.41.4 Signatur- und Hash-Optionalität

* Die konkrete technische Umsetzung darf Hash-Kette, Signaturkette oder gleichwertige Nachweislogik sein.
* Die gewählte Technik muss dokumentiert, versioniert und testbar sein.
* Die Nachweislogik darf die Lesbarkeit nicht beeinträchtigen.

#### 1.41.5 Artefaktpflicht

Ergänzend wird eine neue Konfiguration gefordert:

* `audit_integrity_policy.json`

Diese Datei enthält mindestens:

* Verkettungsregel,
* Integritätsprüfung,
* Fehlerreaktion,
* Prüffrequenz,
* Signatur-/Hash-Parameter,
* Alarmverhalten.

#### 1.41.6 Tombstone-Schema und Löschentscheidung

#### 1.41.6.1 Tombstone-Entität

Für jede Löschung wird eine eigene Tombstone-Entität eingeführt:

* Entität: `tombstone`
* Präfix: `TOM-*`

#### 1.41.6.2 Pflichtfelder

`tombstone` enthält mindestens:

* `tombstone_id`
* `entity_id`
* `version_id`
* `deleted_at`
* `reason`
* `legal_basis`
* `actor_id`
* `last_active_hash`
* `deletion_decision_ref`
* `project_id`
* `timezone`
* `locale`

#### 1.41.6.3 Löschentscheidung

Die Löschentscheidung wird entweder:

* als `AUD-*`-Verweis geführt, oder
* als eigene Entität `DEL-*` modelliert.

Kanonisch gilt:

* Wenn die Entscheidung in einem Audit-Kontext getroffen wurde, reicht `AUD-*`.
* Wenn ein separater fachlicher Löschvorgang abgebildet wird, darf ergänzend `DEL-*` verwendet werden.

`decision_state` ist gemäß der Definition in Abschnitt 2.2 (`deletion_decision`) zu verwenden. Die kanonischen Enum-Werte stehen in 2.2; 1.41.6.3 nennt sie zur Nachvollziehbarkeit, ist aber kein Ersatz für 2.2.

#### 1.41.7 Verbindliche Audit-Verkettung (konsolidiert)

* Eine prüfbare Verkettung ist **Pflicht**. Wählbar ist nach 1.41.4 nur die Technik.
* Standard **[A]:** `prev_hash` und `entry_hash` mit SHA-256 über kanonisches JSON (RFC 8785), eine Kette je Projekt, Sequenz lückenlos.
* Der Kettenkopf wird täglich signiert und **außerhalb der schreibenden Datenbank** unveränderlich abgelegt. Sonst könnte ein Administrator die gesamte Kette neu berechnen.
* Prüfung täglich sowie vor und nach jedem Restore.

* **Ausfallsicherheit des externen Ankers:** Ist der externe Ankerspeicher nicht erreichbar, wird der Kettenkopf lokal signiert und mit `anchor_pending: true` geführt. Bei erneuter Erreichbarkeit erfolgt das externe Anchoring mit Audit-Eintrag; eine Abweichung zwischen lokalem und externem Kettenkopf erzeugt `ERR-AUD-022`. Verfügbarkeitsanforderung [A]: Der Ankerspeicher ist mindestens täglich erreichbar; Ausfälle werden dokumentiert.

### 1.42 Root OS ↔ Lama OS: technische Sicht, Authentifizierung, Integrität & Replay-Schutz

#### 1.42.1 Grundregel

Die fachliche Trennung bleibt:

* **Lama OS** = Frontend für Information, Einwilligung, Anzeige, Registrierung, Kontakt.
* **Root OS** = Backend für Durchsetzung, Speicherung, Versionierung, Freigabe, Audit.

Die technische Kommunikation zwischen beiden Systemen muss abgesichert sein.

#### 1.42.2 Authentifizierung

* Jede Kommunikation zwischen Root OS und Lama OS muss sich gegenseitig authentifizieren.
* Es dürfen nur definierte Serviceidentitäten verwendet werden.
* Serviceidentitäten müssen versioniert, widerrufbar und auditierbar sein.
* Unauthentifizierte Aufrufe werden verworfen und protokolliert.

#### 1.42.3 Autorisierung

* Lama OS darf nur die Endpunkte und Aktionen nutzen, die für Registrierung, Information, Einwilligung, Policy-Anzeige und Statusanzeige freigegeben sind.
* Root OS darf nur die von Lama OS zugelassenen Eingaben akzeptieren, wenn sie Schema, Rechte und Policy erfüllen.
* Jede Aktion prüft Projektbezug, Nutzerstatus, Policy-Version und Berechtigung.

#### 1.42.4 Integrität und Signatur

* Payloads zwischen Root OS und Lama OS müssen signiert oder gleichwertig verifiziert werden.
* Manipulationen auf dem Transportweg müssen erkennbar sein.
* Signatur- oder Integritätsprüfungen sind auditierbar.

#### 1.42.5 Replay-Schutz

* Jede relevante Nachricht muss eine eindeutige Nonce, einen Zeitbezug oder eine andere Replay-Schutz-Logik tragen.
* Die Nonce ist kryptografisch zufällig oder UUIDv4-kompatibel und darf nur einmal verwendet werden.
* Standard-TTL für Nonces: **15 Minuten** ab Ausgabe.
* Bereits verarbeitete Nachrichten dürfen nicht erneut wirksam werden.
* Idempotenzregeln sind explizit zu definieren und ein Nonce-Register ist zu führen (mindestens 30 Tage oder projektkonform länger).

#### 1.42.5.1 Nonce-Register

Das Nonce-Register wird als eigene Entität geführt:

* Entität: `NonceRegistry`
* Präfix: `NCE-*`

Pflichtfelder:

* `nonce_id`
* `nonce_value`
* `message_id`
* `channel_id`
* `issued_at`
* `expires_at`
* `consumed_at`
* `status` (`issued | consumed | expired | revoked`)
* `actor_id`
* `project_id`
* `timezone`
* `locale`

**Statusbedeutung:**

* `issued` = ausgestellt, noch nicht verbraucht
* `consumed` = verbraucht, `consumed_at` gesetzt
* `expired` = TTL abgelaufen, nicht verbraucht
* `revoked` = manuell widerrufen

#### 1.42.6 Fehlertoleranz

* Wenn die Synchronisation fehlschlägt, bleibt der fachliche Zustand unverändert.
* Fehlgeschlagene Synchronisation erzeugt einen auditierbaren Fehlerstatus.
* Wiederholungen sind erlaubt, aber nur nach definierter Retry-Logik.

#### 1.42.7 Artefaktpflicht

Ergänzend wird eine neue Konfiguration gefordert:

* `sync_security_policy.json`

Diese Datei enthält mindestens:

* Serviceidentitäten,
* Authentifizierungsregeln,
* Autorisierungsregeln,
* Signaturregeln,
* Replay-Schutz,
* Idempotenz,
* Retry-Logik,
* Fehlverhalten,
* Auditpflichten.

### 1.43 Aufbewahrung, Löschung, Legal Hold & Wiederherstellungsklarheit

#### 1.43.1 Grundregel

Aufbewahrung, Archivierung, Löschung, Wiederherstellung und Sperrfristen sind fachlich getrennte Zustände.

#### 1.43.2 Begriffsabgrenzung

* **Archivierung** bedeutet: nicht aktiv, aber lesbar und nachvollziehbar.
* **Löschung** bedeutet: datenschutz- oder vertragskonforme Entfernung nach Fristende.
* **Legal Hold** bedeutet: Aufbewahrung trotz regulärer Lösch- oder Archivfrist aufgrund rechtlicher, vertraglicher oder auditbezogener Pflicht.
* **Wiederherstellung** aus Backup bedeutet nicht automatisch Reaktivierung in den aktiven Zustand.

#### 1.43.3 Regeln zur Löschung

* Löschung darf erst erfolgen, wenn die geltende Frist abgelaufen ist und kein Legal Hold aktiv ist.
* Jede Löschung ist auditpflichtig.
* Löschung darf nie stillschweigend geschehen.
* Wo Daten fachlich oder rechtlich weiter benötigt werden, ist statt Löschung Archivierung oder Legal Hold zu verwenden.
* Jede Löschung erzeugt einen **Tombstone** (`TOM-*`) mit:
  * Objekt-ID,
  * Version,
  * Zeitstempel,
  * Grund,
  * Rechtsgrundlage,
  * Actor,
  * Hash/Referenz der zuletzt aktiven Version,
  * Referenz auf die Löschentscheidung.
* Tombstones selbst sind nicht einfach löschbar, solange Audit- oder Nachweispflichten bestehen.
* **Zulässige Rechtsgrundlagen** für Löschentscheidungen sind mindestens:
  * `DSGVO Art. 17`
  * `Vertragsende`
  * `Projektende`
  * `gesetzliche Aufbewahrungsfrist abgelaufen`
  * `sonstige rechtliche Pflicht`
* Fehlt `legal_basis` oder ist leer, wird `ERR-DEL-029` ausgelöst.

#### 1.43.4 Regeln zu Legal Hold

* Legal Hold sperrt eine Entität gegen reguläre Löschung.
* Legal Hold muss begründet, versioniert und auditierbar sein.
* Ein Legal Hold bleibt bis zur expliziten Aufhebung aktiv.
* Legal Hold darf nicht umgangen werden.
* **Granularität:** Legal Hold kann auf einzelne Entität, Entitätstyp, Projekt, Zone oder Zeitraum bezogen werden; mehrere Holds sind additiv.
* **Interaktion mit Retention:** Die Retention-Uhr wird während aktivem Legal Hold **pausiert**; die verstrichene Hold-Zeit zählt nicht gegen die Löschfrist.
* **Legal Hold auf bereits hard-gelöschten Objekten** ist nicht zulässig; in diesem Fall muss zunächst eine Wiederherstellung aus Backup oder Archiv erfolgen, bevor ein Hold gesetzt werden kann.
* **Legal Hold auf einem Löschantrag** ist zulässig, solange die endgültige Löschung noch nicht durchgeführt wurde.

#### 1.43.5 Wiederherstellungsklarheit

* Wiederherstellung aus Backup erzeugt eine neue nachvollziehbare Version.
* Die wiederhergestellte Fassung darf nicht unbemerkt eine produktive Fassung überschreiben.
* Backups, Archive und aktive Daten bleiben logisch unterscheidbar.
* Wiederhergestellte Audit-/Backup-Branches führen einen `restore_anchor_hash`, damit die Nachweisverkettung zwischen Quellbackup und wiederhergestelltem Branch nachvollziehbar bleibt.

#### 1.43.6 Artefaktpflicht

Ergänzend wird eine neue Konfiguration gefordert:

* `retention_policy.json`

Diese Datei enthält mindestens:

* Aufbewahrungsfristen,
* Löschfristen,
* Legal-Hold-Regeln,
* Wiederherstellungsregeln,
* Archivierungsbezug,
* Auditpflichten.

#### 1.43.7 Löschverbot, Löschpflicht und Datenschutz (Details)

* **Löschverbot (1.4)** bedeutet: ID, Versionskette, Hash und Tombstone bleiben immer erhalten.
* **Löschung (1.43)** bedeutet: die personenbezogenen Inhalte werden unwiederbringlich entfernt oder unlesbar gemacht. Auch „hard-gelöscht“ ist so zu verstehen.
* Audit- und Event-Einträge enthalten nur pseudonyme IDs, nie Name, E-Mail oder IP im Klartext. `ip_hash` ist ein Hash mit geheimem Schlüssel (HMAC).
* Die Zuordnung zur Person liegt in einem getrennten Speicher (`PersonRecord`), verschlüsselt mit einem **Schlüssel je Person**. Bei genehmigter Löschung (`DEL-*`, Recht `erasure_execute`) wird dieser Schlüssel vernichtet.
* Die Audit-Kette wird über die gespeicherten pseudonymen bzw. verschlüsselten Bytes berechnet und bleibt dadurch nach der Löschung prüfbar.
* Personenbezogene Freitexte und Fotos werden gekennzeichnet. Sind mehrere Personen betroffen, entsteht eine geschwärzte neue Version; der alte Inhalt wird vernichtet und per Tombstone vermerkt.
* **Backups:** Eine Löschliste (`erasure_ledger`) wird nach jedem Restore angewendet, bevor Daten zugänglich werden. Sicherungen der Personenschlüssel werden höchstens 30 Tage aufbewahrt (`DEF-ERA-01`) **[A]**.
* „Schlüssel archivieren, nicht löschen“ (1.38.3) gilt für Projekt- und Betriebsschlüssel, nicht für den Schlüssel einer Person mit genehmigter Löschung.
* Gesetzliche Aufbewahrungspflicht und Legal Hold gehen vor. Der Antrag wird dann begründet abgelehnt (`ERR-RET-025`, `ERR-HOLD-024`).
* **Vom Datenschutzbeauftragten zu klären:** `CNS-*` erhält das Feld `consent_type` (`kenntnisnahme | nutzungsbedingungen | einwilligung`). Die Zugangssperre aus 1.6 und 1.38 bleibt. Ob eine Einwilligung als Zugangsbedingung freiwillig und wirksam ist (Art. 7 Abs. 4 DSGVO, besonders bei Beschäftigten) und welche Rechtsgrundlage je Verarbeitung gilt, ist vor Go-Live zu prüfen. Ebenso, ob das Schlüsselvernichten im Einzelfall als Löschung genügt.

### 1.44 Ereignisverweis

Der kanonische Event-Katalog steht in Abschnitt **1.5**.\
Dieser Abschnitt ist **reiner Verweis** und führt keine zusätzlichen, abweichenden Event-Definitionen ein.

### 1.45 Fehlercode-Verweis

Der vollständige Fehlercode-Katalog steht ausschließlich in Abschnitt **1.24**.\
Dieser Abschnitt ist **reiner Verweis** und führt keine zweite, konkurrierende Fehlercode-Liste ein.

### 1.46 Testfall-Verweis

Der vollständige Testfall-Katalog steht ausschließlich in Abschnitt **1.25**.\
Dieser Abschnitt ist **reiner Verweis** und führt keine zweite, konkurrierende Testfall-Liste ein.

### 1.47 Erweiterte Artefaktpflicht

Zusätzlich zu den bisherigen Artefakten werden gefordert:

* `bootstrap_policy.json`
* `policy_change_policy.json`
* `audit_integrity_policy.json`
* `sync_security_policy.json`
* `retention_policy.json`
* `gantt_context_menu.json`

Diese Dateien müssen alle neuen Regeln, Zustände, Fehlerfälle, Tests und Schutzmechanismen versioniert abbilden.

* Konsolidierte, versionierte Register `event_catalog.json`, `error_catalog.json` und `test_catalog.json`, abgeleitet aus den katalogtragenden Abschnitten 1.5, 1.24 und 1.25. Bei Widersprüchen zwischen Register und Spezifikationstext gilt 1.1; Register-Einträge werden mit `assumption: true` gekennzeichnet und zur Klärung gemeldet.

### 1.48 Kanonische Reihenfolge der Systemaktionen (identisch mit 1.29)

Die Reihenfolge der Systemaktionen ist identisch mit 1.29. Die Liste wird hier zur Nachvollziehbarkeit wiederholt; 1.29 bleibt die führende Referenz:

 1. **Bootstrap-/Provisioning-Check** (nur in Erstinitialisierung oder kontrollierter Wiederherstellung)
 2. **Onboarding-/Consent-Check**
 3. **Validieren**
 4. **Versionieren**
 5. **Berechtigungen prüfen**
 6. **Konflikte erkennen** (inkl. Schreibkonflikt nach 1.35 & Draft/Scenario-Check `ERR-CLK-032`)
 7. **Bauphysik und Kalender prüfen**
 8. **CPM und Ressourcenkonflikte prüfen**
 9. **Merge / Teilmerge entscheiden**
10. **Roll-up aktualisieren**
11. **Verschlüsselungs-Check**
12. **Audit-Trail schreiben**
13. **Freigabestatus setzen**
14. **Benachrichtigung/Eskalation auslösen**
15. **Audit-Integrität prüfen**
16. **Retention-/Legal-Hold-Check**
17. **Root OS ↔ Lama OS Sync-Sicherheitscheck** (für übertragene oder synchronisierte Zustände)

Die Schritte dürfen nur in dieser logischen Reihenfolge oder als explizit dokumentierte Teilfolge ausgeführt werden.

**Hinweis:** Die Nummerierung beginnt absichtlich bei `1` (Bootstrap-/Provisioning-Check) und darf nicht normalisiert oder geglättet werden.

### 1.49 Erweiterte Guardrails

Zusätzlich gilt:

* Nicht ohne Bootstrap-Regel initialisieren.
* Nicht ohne dokumentierte Wesentlichkeit Policy-Änderungen als Re-Consent erzwingen oder überspringen.
* Nicht ohne Integritätskette Audit-Einträge als vertrauenswürdig behandeln.
* Nicht ohne Dienstauthentifizierung Root OS ↔ Lama OS synchronisieren.
* Nicht ohne Replay-Schutz Consent- oder Policy-Nachrichten doppelt verarbeiten.
* Nicht ohne Legal-Hold-Prüfung löschen.
* Nicht ohne Retention-Prüfung löschen.
* Nicht ohne gesicherte Wiederherstellung ein Backup als produktive Baseline überschreiben.
* Nicht ohne explizite Trennung von Archiv, Backup, aktiven Daten und Legal Hold implementieren.
* Nicht direkt aus dem Gantt-Draft/Scenario-Bus ohne Commit/Merge (`MRG-*`) in Live/Baseline schreiben (`ERR-CLK-032`).

### 1.50 Erweiterte Akzeptanzkriterien

Die Implementierung ist erst dann vollständig, wenn zusätzlich gilt:

* Bootstrap ist einmalig, auditierbar und deaktivierbar.
* Wesentliche und nicht wesentliche Policy-Änderungen sind objektiv unterscheidbar.
* Policy-Änderungen erzeugen nachvollziehbare Diffs.
* Audit-Trail ist manipulationsnachweisbar.
* Root OS ↔ Lama OS Kommunikation ist signiert, authentifiziert und replay-geschützt.
* Aufbewahrung, Löschung, Archivierung, Backup und Legal Hold sind fachlich getrennt.
* Retention- und Legal-Hold-Logik blockieren Löschungen korrekt.
* Alle Gantt-Interaktionen, das 4-Ebenen-Kontextmenü (`gantt_context_menu.json`) und der Draft/Scenario-Schutz (`ERR-CLK-032`, `EVT-scenario_committed`) sind vollständig abgedeckt.
* Alle neuen Fehlercodes, Events, Policies und Testfälle sind in der Abdeckungsmatrix referenziert.

### 1.51 Lean-Kernablauf: Pull-Planung und Zusagen

**Ebenen:** Meilensteinplan → Phasenplan (Pull: rückwärts vom Meilenstein, gemeinsam mit den AN) → Vorschau → Wochenarbeitsplan → Tagesabstimmung → Auswertung.

**Entitäten:** `PullPlan` (`PLN-`), `WeeklyPlan` (`WAP-`), `Commitment` (`COM-`), `Constraint` (`CST-`).

**Make-Ready:** Jeder Takt im Vorschaufenster (6 Wochen, `DEF-LAH-01`) **[A]** wird auf acht Voraussetzungen geprüft: Vorleistung, Plan/Freigabe, Material, Personal, Gerät, Fläche/Zugang, Arbeitssicherheit, Reifezeit/Wetter. Jedes `CST-*` hat Kategorie, Verantwortlichen, Termin, Status (`open | in_progress | cleared | not_applicable`) und Nachweis.

**Regeln:**

* `R-LEAN-001`: Ein Takt darf nur zugesagt werden, wenn alle Hindernisse `cleared` oder `not_applicable` sind, sonst `ERR-LEAN-030`.
* `R-LEAN-002`: Zusagen gibt nur der ausführende AN für sein Los. Baumanagement darf anfragen, nicht ersatzweise zusagen.
* `R-LEAN-003`: Eine Zusage ist erfüllt (vollständig wie zugesagt) oder nicht erfüllt. Bei „nicht erfüllt“ ist eine Ursache Pflicht (Vorleistung, Plan/Freigabe, Material, Personal, Gerät, Fläche, Wetter, Änderung AG, Sonstiges mit Text), sonst `ERR-LEAN-031`.
* Der Wochenplan wird freitags 12:00 eingefroren (`DEF-WAP-01`) **[A]**. Spätere Änderungen sind neue Versionen; gemessen wird gegen den eingefrorenen Stand.
* PPC und Ursachen sieht jeder AN nur für sich, Baumanagement für alle. Keine Auswertung der Leistung einzelner Personen.
* Phasenpläne entstehen im Scenario-Bus und gehen über `MRG-*` live.

| Formel-ID | Kennzahl | Formel | Einheit | Rundung | Quelle |
| --- | --- | --- | --- | --- | --- |
| `FRM-PPC-01` | PPC | erfüllte Zusagen ÷ abgegebene Zusagen × 100 | % | 1 % | `WAP-*`, `COM-*` |
| `FRM-MRR-01` | Make-Ready-Quote | Takte ohne offene Hindernisse ÷ Takte im Vorschaufenster × 100 | % | 1 % | `CST-*` |

Ist der Nenner 0, lautet das Ergebnis `n/a`.

### 1.52 Projektphasen, Annahmen und Bestandsdaten

* **Phasenmodell:** Jedes Projekt (`PRJ-*`) hat einen Phasenstatus `planning | active | completed`, geführt als versioniertes Feld `phase` mit Grund, Version und Audit-Eintrag.
* **Planungsphase (`planning`):** Solange das Projekt nicht started ist, sind alle Planwerte (Termine, Dauer, Ressourcen, Kosten, Zusagen) **Annahmen**. Nicht vertraglich fixierte Werte werden mit `assumption: true` geführt und in 2.7 gelistet. Eine Ist-Erfassung ist in dieser Phase nicht vorgesehen.
* **Aktive Phase (`active`):** Ab Projektstart (`project_started`) wird täglich und je tätigem Gewerk über **Tagesberichte** (`RPT-*`) der aktuelle Ist-Stand erfasst. Planwerte bleiben bestehen; Abweichungen erzeugen `CON-*` nach den Prioritäten aus 1.1. Die CPM-Prognose rechnet mit Ist-Daten (1.1).
* **Phasenwechsel:** `planning → active` durch Event `project_started` mit Audit-Eintrag (`AUD-*`); `active → completed` analog mit `project_completed`. Eine Baseline kann bei beiden Übergängen gesetzt werden (`baseline_set`).
* **Bestandsdaten und Migration:** Neue Pflichtfelder (u. a. `base_version_id`, `prev_hash`, `entry_hash`, `consent.consent_type`, `schriftform_ref`, `zugang_nachweis`, `phase`) werden für **bestehende Versionen** durch dokumentierte Defaults ergänzt und mit `assumption: true` geführt. Die Nachführung erfolgt ausschließlich als **neue Version**; eine stille Überschreibung ist verboten (1.4, 1.31). Bestandsdatensätze ohne die neuen Felder bleiben lesbar.

### 1.53 Versionsspeicherung und Variantenvergleiche

* **Versionsspeicherung:** Jede Version bleibt unveränderlich und vollständig (Entität, Event-Kette, Hash-Verkettung nach 1.41). Löschen ist verboten; Archivierung nach 1.36.
* **Varianten:** Eine **Variante** (`VARI-*`, Objektklasse `Variant`) ist ein benanntes, vergleichbares Szenario. Varianten entstehen im Scenario-Bus und werden über `MRG-*` committet (1.13.5; `ERR-CLK-032` bleibt verbindlich). Jede Variante referenziert ihre Basisversion (`base_version_id`) und speichert ihre geänderten Werte als Delta plus Snapshot-Referenz.
* **Variantenvergleich:** Der Vergleich erzeugt einen **Vergleichsbericht** (`variantenvergleich`) mit den Dimensionen: Endtermin (CPM nach 1.12), Kosten (Plan-Werte aus `COST-*`), Ressourcen (max. AK/Geräte), Risiken (offene Konflikte, unausgelöste Gates) und – bei Lean-Zusagen – PPC-Auswirkung (1.51). Jede Dimension enthält Wert und Delta zur Basisversion und zu den übrigen Varianten.
* **Regeln:** Der Vergleich ist **read-only** und erzeugt kein Live-Schreiben. Eine Variante wird erst durch `baseline_set` zur Baseline (1.23); bis dahin bleibt sie Szenario. Neue Event-Typen: `variant_created`, `variant_compared`, `variant_promoted`.
* **Artefaktpflicht:** `variants.json` mit allen Varianten, Basisbezügen, Deltas und Vergleichsberichten, versioniert.

## 2. IMPLEMENTIERUNGSAUFTRAG – WAS DU KONKRET LIEFERN MUSST

Du lieferst **alle** folgenden Artefakte. Wo du ein Format wählst, das von der Spezifikation abweicht, dokumentierst du die Abweichung begründet und rückverfolgbar.

### 2.1 Root-OS-Verbindungsplan

Tabelle (Markdown), die für **jeden** anderen Master-Reiter (`Projekt`, `LV & DIN 276`, `Kosten`, `Kommunikation`) und für **Lama OS** (Website) auflistet: geteilte Entitäten/IDs, referenzierte Felder, abonnierte Events, publizierte Events, Schreibrechte, mögliche Konflikte.

### 2.2 Gemeinsames Daten- und Schnittstellen-Schema

JSON-Schema (Draft 2020-12) oder SQL-DDL mit **allen** Entitäten aus 1.4, mindestens: `project`, `zone`, `ba`, `lph`, `los`, `kgr`, `lv_position`, `takt`, `resource`, `calendar`, `baseline`, `vob_event`, `merge_run`, `conflict`, `audit_entry`, `formula`, `default_value`, `event`, `version`, `term`, `lock`, `archive`, `tombstone`, `notification_channel`, `user`, `invitation`, `onboarding`, `consent`, `dsgvo_record`, `backup_point`, `encryption_key`, `policy`, `bootstrap`, `trust_window`, `audit_branch`, `deletion_decision`, `legal_hold`, `retention_rule`, `sync_channel`, `audit_integrity_record`, `nonce_registry`.

Jede Entität enthält: `id`, `version_id`, `created_at`, `updated_at`, `actor_id`, `deprecated`, `replaced_by`, `rbac_scope`, `source_ref`, `event_refs`, `timezone`, `locale`.

Zusätzlich explizit: `role_mode`, `merge_interfaces`, `correction_analysis`, `rbac_scope`, `event_stream`, `version`, `conflict`, `merge_run`, `audit_trail`, `policy_ref`, `consent_ref`, `restore_anchor_hash`.

**`audit_integrity_record`** enthält zusätzlich mindestens:

* `restore_branch_id`
* `restore_anchor_hash`
* `integrity_state`
* `hash_chain_head`
* `last_verified_at`

**`trust_window`** enthält zusätzlich mindestens:

* `trw_id`
* `bootstrap_id`
* `project_id`
* `opened_at`
* `opened_by`
* `expires_at`
* `closed_at`
* `closed_by`
* `status`
* `closure_conditions`
* `closure_evidence`
* `audit_ref`
* `timezone`
* `locale`

**`deletion_decision`** enthält zusätzlich mindestens:

* `del_id`
* `target_entity_id`
* `project_id`
* `decision_state`
* `reason`
* `legal_basis`
* `actor_id`
* `created_at`
* `audit_ref`
* `tombstone_ref`
* `timezone`
* `locale`

`decision_state` ∈ {`pending`, `approved`, `rejected`, `executed`, `blocked`}.

**`audit_branch`** enthält zusätzlich mindestens:

* `abr_id`
* `source_backup_id`
* `restore_anchor_hash`
* `created_at`
* `created_by`
* `project_id`
* `base_version_id`
* `branch_state`
* `audit_ref`
* `restore_reason`
* `timezone`
* `locale`

**`gantt_interaction`** enthält zusätzlich mindestens:

* `interaction_id`
* `interaction_type` (`drag_drop | resize | anchor_drag | context_menu | auto_balance | snap_navigation`)
* `actor_id`
* `target_entity_id`
* `scenario_draft_ref` (falls im Draft)
* `committed_to_live` (bool)
* `cpm_delta_at`
* `kosten_delta_eur`
* `audit_ref`
* `timezone`
* `locale`

**`context_menu_action`** enthält zusätzlich mindestens:

* `action_id`
* `menu_context` (`bar | arrow | wbs_row | background`)
* `label`
* `required_role`
* `emits_event`
* `emits_audit`
* `triggers_modal` (nullable)

**`multicalendar_layer`** enthält zusätzlich mindestens:

* `layer_id`
* `scope` (`project | zone | an_los`)
* `scope_ref`
* `calendar_id`
* `overrides` (Ausnahmen wie 6-Tage-Woche)
* `collision_rule_applied` (`strictest`)
* `version_id`

**`volume_profile_dp`** (Datenpunkt) enthält zusätzlich mindestens:

* `dp_id`
* `date`
* `total_ak`
* `per_an` (Liste: `{an_id, lv_position_id, ak, bgl_geraete}`)
* `tageskosten_eur`
* `cashflow_kumuliert_eur`
* `bautagesbericht_status` (`x/y geprüft`)
* `heijunka_limit_ak`
* `project_id`
* `timezone`
* `locale`

**`scenario_draft`** enthält zusätzlich mindestens:

* `draft_id`
* `scenario_bus_ref`
* `operations` (Liste der Änderungen)
* `undo_stack`
* `redo_stack`
* `status` (`open | committed | discarded`)
* `committed_via_mrg` (nullable)
* `audit_ref`
* `timezone`
* `locale`

* Zusätzlich (konsolidiert): alle Entitäten aus 1.4–1.6 und 1.51–1.53, `person_record`, `erasure_ledger`, `rule`, `variant`, `trace_link`, `phase`, `comparison_result`, `anchor_pending`; `consent.consent_type`; VOB-Felder aus 1.19 (`schriftform_ref`, `zugang_nachweis`, `vob_version`); `base_version_id` für Schreibvorgänge; `prev_hash` und `entry_hash` im Audit-Eintrag; Toleranz-Defaults `DEF-TOL-*`.

### 2.3 Merge- und Korrektur-Engine (Code)

Lauffähiger Code (TypeScript, Python oder SQL – begründet) für:

* Onboarding-/Consent-Check,
* Bootstrap-/Provisioning-Check,
* Validierung (inkl. Zeit-/Locale-Check),
* Versionierung (unveränderliche Historie),
* RBAC-Prüfung (Rechte × Rollen × Objektklassen),
* Lock-Prüfung (nach 1.35) & Draft/Scenario-Schutz (`ERR-CLK-032`),
* Konflikterkennung (hart, Teil, unsicher, freigegeben),
* Bauphysik- und Kalenderprüfung (AT/KT, Start-Sperre, Freigabe-Gates, Mindestkolonnen),
* CPM- und Ressourcenkonfliktprüfung (AA/AE/EA/EE, Lags, Zyklen, parallele Kritik, Puffer),
* Merge-Entscheidung (Statusmaschine aus 1.7),
* Roll-up-Aktualisierung (4 Ebenen, Bubble-Up),
* Verschlüsselungs-Check,
* Audit-Trail-Schreiben (append-only, Pflichtfelder),
* Freigabestatus setzen,
* Benachrichtigung/Eskalation auslösen (nach 1.37),
* Archivierung/Reaktivierung (nach 1.36),
* Backup/Restore-Trigger (nach 1.38.2),
* Einwilligungs-Erfassung und -Prüfung (nach 1.38.4),
* Policy-Change-Erkennung, Diff-Bildung, Wesentlichkeitsprüfung (nach 1.40),
* Audit-Integritätsprüfung (nach 1.41),
* Sync-Sicherheitsprüfung Root OS ↔ Lama OS (nach 1.42),
* Legal-Hold- und Retention-Prüfung (nach 1.43),
* Reihenfolge der Systemaktionen exakt wie in 1.29 / 1.48.
* Vorprüfungen und Transaktionsregeln (nach 1.29),
* Merge-Vergleich (nach 1.9),
* Phasenlogik (nach 1.52),
* Variantenvergleich (nach 1.53).

Der Code enthält alle **65 Testfälle aus 1.25** als ausführbare Tests mit Sollwerten und Fehlercode-Erwartungen.

### 2.4 Konfigurationsdateien (JSON)

Mindestens: `lean.config.json`, `merge.interfaces.json`, `formulas.json`, `defaults.json`, `error_codes.json`, `calendars.de.json`, `rbac.matrix.json`, `status_machine.json`, `conflict.schema.json`, `event.schema.json`, `audit_trail.schema.json`, `test_cases.json`, `terms.json`, `time_policy.json`, `locking_policy.json`, `archive_policy.json`, `notification_policy.json`, `dsgvo_policy.json`, `backup_policy.json`, `encryption_policy.json`, `onboarding_policy.json`, `root_os_lama_os_sync.json`, `bootstrap_policy.json`, `policy_change_policy.json`, `audit_integrity_policy.json`, `sync_security_policy.json`, `retention_policy.json`, `gantt_context_menu.json`, `gantt_interactions.json`, `gantt_multicalendar.json`, `volume_profile.schema.json`, `lean_planning.json`, `curing_table.json`, `rules.register.json`, `variants.json`, `traceability_matrix.json`, `event_catalog.json`, `error_catalog.json`, `test_catalog.json`.

Jede Datei enthält Header mit `schema_version`, `spec_version: "1.7.3"`, `generated_by`, `generated_at`, `assumptions`.

### 2.5 UI-Verdrahtung für den `Lean`-Reiter und das Onboarding

Komponenten- und Interaktionsbeschreibung (Markdown + optional Code-Skelett) für: Toggle, 3-Spalten-Merge, Gantt-Toolbar (1.13.1), Balken-Anatomie & direkte Interaktionen (1.13.2), Volumen-Dock-Details inkl. `Auto-Balance` & `Set-Docked` (1.13.3), 4-Ebenen-Rechtsklick-Kontextmenü mit RBAC-Bindung `gantt_context_menu.json` (1.13.4), Draft/Scenario-Schutz (1.13.5), Hover-Pop-ups, gemeinsamer Kalenderkopf, Zoom, VOB-Overlay, Filter, Performance-Virtualisierung, **Onboarding-/Registrierungs-UI (Lama OS)**, **Policy-Anzeige und Einwilligungs-UI**, **Onboarding-Status-Anzeige**, **Betroffenenrechte-UI**, **Bootstrap-/Trust-Window-Statusanzeige in der Admin-Area**. Zusätzlich ist die **eigenständige Gantt-Visualisierungsmethode** als **separate Konstellation** zu beschreiben: eigener Tab/Fullscreen-Ansicht (nach 1.13.1), eigenständige Komponenten-Struktur (Gantt-Canvas, WBS-Baum, Multikalender-Engine, Dependency-Manager-Modal, Task-Detail-Modal, Volumen-Dock, Context-Menu-Registry, Scenario-Bus), abgegrenzt von bestehenden Gantt-Ansichten, ohne diese zu überschreiben oder zu verdrängen.

Zusätzlich: UI für Pull-Plan, Wochenplan, Hindernisliste und PPC (1.51), Phasenanzeige (1.52), Merge-Vergleichsbefund (1.9), Variantenvergleich (1.53), VOB-Status (1.19), Offline-Anzeige (1.26), Shell-Einbettung (Abschnitt 0) und bidirektionale Nachverfolgungslinks (1.21).

### 2.6 Schritt-für-Schritt-Prüfliste

Nummerierte Prüfliste (Markdown) für jeden der 65 Testfälle aus 1.25 mit Eingabe, erwartetem Ergebnis, Fehlercode, Audit-Eintrag, Status, Prüfschritt in Root OS **und Lama OS** (wo relevant).

### 2.7 Änderungsprotokoll und Annahmen

Liste aller Annahmen mit `assumption_id`, betroffenem Abschnitt, gewählter Annahme, Begründung, Rückverfolgbarkeit, Kennzeichnung `assumption: true` im Schema. Ebenso Liste aller Abweichungen mit `deviation: true`.

Einschließlich `DEF-TOL-*` und der Verfügbarkeitsanforderung des Ankerspeichers; konsolidierte Übersicht in Abschnitt 8.

### 2.8 Nächste konkrete Schritte

Nummerierte Liste der nächsten Schritte in Root OS **und Lama OS**, in Ausführungsreihenfolge, inkl. Go-Live-Checkliste (Onboarding, Einwilligungen, Backup, Verschlüsselung, Bootstrap-Deaktivierung, Audit-Integritätscheck, Vertrauensfenster-Schluss).

### 2.9 `terms.json` / `term_mapping.json`

Kanonische Fachbegriffe, Synonyme, Übersetzungen, Domänenbezug, Versionen, `assumption`/`deviation`.

### 2.10 `time_policy.json`

Standard-Zeitzone, Locale, Standortbezug, Umrechnungen, Fallbacks, Versionsstand.

### 2.11 `locking_policy.json`

Lock-Typen, Schreibkonfliktregeln, Parallelitätsregeln, Reopen-Regeln, Audit-Pflichten.

### 2.12 `archive_policy.json`

Archivstatus, Aufbewahrungsregeln, Reaktivierung, Lesbarkeit, Audit- und Versionspflichten.

### 2.13 `notification_policy.json`

Eskalationskanäle, Zustellreihenfolge, Fallbacks, Wiederholungen, Audit-Bezug.

### 2.14 `dsgvo_policy.json`

Verarbeitungstätigkeiten (`DSGVO-*`), Zweck, Rechtsgrundlage, Datenkategorien, Empfänger, Speicherfristen, Löschfristen, TOM, Betroffenenrechte, AVV-Referenzen, Policy-Version, `project_id`.

### 2.15 `backup_policy.json`

Backup-Punkte (`BKP-*`), Intervalle, Aufbewahrung, Integritätsprüfung, RPO/RTO, Umfang, Restore-Regeln, Restore-Tests, Löschregeln, Fehlschlag-Behandlung.

### 2.16 `encryption_policy.json`

Verschlüsselungsumfang, Schlüsselverwaltung (`ENC-*`), Rotation, Zugriffsrollen, Audit-Lesbarkeit, Projektende-Regelung, Verschlüsselungs-Check.

### 2.17 `onboarding_policy.json`

Einladung (`INV-*`), Registrierung, Informationspflichten, Einwilligung (`CNS-*`), Onboarding-Status, Widerruf, Policy-Änderung, geschlossenes System.

### 2.18 `root_os_lama_os_sync.json`

Schnittstellenvertrag zwischen Root OS (Backend) und Lama OS (Website/Frontend): Endpunkte, Felder, Fehlercodes, Idempotenz, Retry, Policy-Update-Fluss, Consent-Fluss, Onboarding-Status-Fluss.

### 2.19 `bootstrap_policy.json`

Bootstrap-Zustände, Tokens, Seeds, Erstinitialisierung, Reaktivierung, Auditpflichten.

### 2.20 `policy_change_policy.json`

Wesentlichkeitslogik, Diffs, Re-Consent, Anzeige, Sperre, Audit.

### 2.21 `audit_integrity_policy.json`

Hash-/Signaturkette, Prüfregeln, Alarmierung, Integritätsnachweis.

### 2.22 `sync_security_policy.json`

Authentifizierung, Autorisierung, Signatur, Replay-Schutz, Idempotenz, Fehlverhalten.

### 2.23 `retention_policy.json`

Aufbewahrung, Löschung, Legal Hold, Wiederherstellung, Audit.

### 2.24 `gantt_context_menu.json`

Vollständige Registry aller 4 Kontextmenü-Ebenen aus 1.13.4 (Balken, Pfeil, WBS-Zeile, Zeitachsen-Hintergrund) mit `action_id`, `menu_level`, `label`, `required_role`, `required_right`, `emits_event`, `emits_audit`, `triggers_merge`, `triggers_modal`.

## 3. AUSGABEFORMAT UND STRUKTUR DEINER ANTWORT

Deine Antwort ist **vollständig** und **strukturiert**. Sie enthält **alle** Artefakte aus Abschnitt 2.

1. **Zuerst** eine kurze **Kurzübersicht in Alltagssprache** (max. 15 Zeilen).
2. **Danach** die Artefakte aus 2.1 bis 2.24, jeweils mit klarer Überschrift.
3. **Zuletzt** eine **Abdeckungsmatrix**, die für jeden Abschnitt 1.1 bis 1.53 zeigt, in welchem Artefakt er umgesetzt ist (z. B. `1.13.4 Rechtsklick-Kontextmenü → gantt_context_menu.json in 2.24`, `1.16 Formelregister → formulas.json + FRM-DUR-01 in 2.4`, `1.38.4 Onboarding → onboarding_policy.json in 2.17`, `1.41 Audit-Integrität → audit_integrity_policy.json in 2.21`, `1.45 Fehlercode-Verweis → 1.24`, `1.46 Testfall-Verweis → 1.25`).

**Formatregeln:**

* JSON-Dateien als **eigenständige Codeblöcke** mit Dateinamen im Kommentar.
* Code als **eigenständige Codeblöcke** mit Sprache und Dateinamen.
* Tabellen als **Markdown-Tabellen**.
* Keine Platzhalter (`TODO`, `…`, `usw.`) in **Pflichtfeldern**; wo ein Wert nicht bestimmbar ist, setzt du `assumption: true` und dokumentierst ihn in 2.7.
* Keine stillen Vereinfachungen. Wo du eine Darstellung wählst, die von der Spezifikation abweicht, markierst du sie mit `deviation: true` und begründest sie.

**Lieferung in Paketen:** Die vollständige Antwort ist die **Summe aller Pakete**. Liefere sie nacheinander; nichts darf entfallen. Jedes Paket endet mit dem Stand der Abdeckung und den noch offenen Punkten. Die Kurzübersicht steht in Paket 1. Reicht der Platz nicht, brich an einer Artefaktgrenze ab, sage das ausdrücklich und setze dort fort.

| Paket | Inhalt | Artefakte |
| --- | --- | --- |
| 1 | Datenmodell, IDs, RBAC, Events, Status, Defaults, Fehlercodes, Zeit, Sperren | 2.1, 2.2, 2.9–2.11, Teile 2.4 |
| 2 | Kalender, Bauphysik, Formeln, CPM, Lean-Ablauf | Teile 2.3, 2.4 |
| 3 | Gantt, UI, Shell, Kontextmenü | 2.5, 2.24 |
| 4 | Merge, Konflikte, VOB, Benachrichtigung | 2.3, 2.13 |
| 5 | Onboarding, Policies, Bootstrap, Sync, Audit, Retention | 2.12, 2.14–2.23 |
| 6 | Tests, Prüfliste, Annahmen, nächste Schritte, Abdeckungsmatrix | 2.6–2.8, Abdeckungsmatrix-Nachweis |

Die Abdeckungsmatrix umfasst **1.1 bis 1.53**.

**Schema der Abdeckungsmatrix:** Die in Abschnitt 3 geforderte Abdeckungsmatrix wird als Tabelle mit den Feldern `abschnitt_id | artefact | testfaelle | status | assumption_refs` geliefert und umfasst **1.1 bis 1.53**. Paket 2 enthält zusätzlich 1.51–1.53, Paket 3 die Nachverfolgungslogik aus 1.21.

## 4. GUARDRAILS – WAS DU NICHT DARFST

 1. **Nicht zusammenfassen, was implementiert werden muss.**
 2. **Nicht weglassen, was in 1.1–1.53 steht.** Jeder Abschnitt muss in mindestens einem Artefakt umgesetzt sein (Nachweis in der Abdeckungsmatrix).
 3. **Nicht vereinfachen, was deterministisch sein muss.** Formeln, Defaults, Fehlercodes, Statusmaschine, RBAC bleiben exakt.
 4. **Nicht stillschweigend entscheiden, wo die Spezifikation Konflikte vorsieht.** Konflikte werden sichtbar gemacht und an die Audit-Ebene übergeben.
 5. **Nicht `Lean`-Daten in anderen Master-Reitern duplizieren.** Nur referenzieren.
 6. **Nicht `Lean`-Daten in `Lean` kopieren, die einem anderen Master-Reiter gehören.** Nur referenzieren.
 7. **Nicht ohne Audit-Eintrag freigeben.** Jede Freigabe/Zurückweisung erzeugt `AUD-*`.
 8. **Nicht ohne Versionierung ändern.** Jede Änderung erzeugt neue Version und `EVT-*`.
 9. **Nicht ohne RBAC-Prüfung schreiben.**
10. **Nicht ohne Testfall-Sollwert liefern.**
11. **Nicht ohne Zeitzone/Locale speichern.** Jedes Zeitobjekt folgt 1.34.
12. **Nicht ohne Lock-Prüfung schreiben.** Jede schreibende Operation prüft Version, Lock, Recht, Konflikt.
13. **Nicht ohne Kanal eskalieren.** Jede Eskalation hat Kanalbezug oder ist als unzugestellt markiert.
14. **Nicht ohne Audit reaktivieren.** Jede Reaktivierung erzeugt `AUD-*`.
15. **Nicht stillschweigend überschreiben.** Schreibkonflikte erzeugen `CON-*` + `LOCK-*` + `EVT-*`.
16. **Nicht ohne Onboarding und Einwilligung Projektzugang gewähren.** Ohne `ONB-* active` und `CNS-* consented` gibt es kein `read`.
17. **Nicht ohne Einladung registrieren.** Geschlossenes System; keine öffentliche Selbstregistrierung.
18. **Nicht ohne Verschlüsselung speichern.** Geschützte Objekte nur verschlüsselt.
19. **Nicht ohne Backup-Punkt schreiben (bei geschützten Objekten).** Backup-Integrität muss gewährleistet sein.
20. **Nicht ohne Audit löschen.** Löschung nur nach Frist, mit Audit-Eintrag.
21. **Nicht ohne Kanal-/Policy-Bezug eskalieren.** Jede Eskalation hat Kanal und Policy-Bezug.
22. **Nicht Policy-Versionen still überschreiben.** Policy-Änderung = neue Version + erneute Information + ggf. erneute Einwilligung.
23. **Nicht ohne Bootstrap-Regel initialisieren oder reinitialisieren.**
24. **Nicht ohne dokumentierte Wesentlichkeit Policy-Änderungen als Re-Consent erzwingen oder überspringen.**
25. **Nicht ohne Integritätskette Audit-Einträge als vertrauenswürdig behandeln.**
26. **Nicht ohne Dienstauthentifizierung Root OS ↔ Lama OS synchronisieren.**
27. **Nicht ohne Replay-Schutz Consent- oder Policy-Nachrichten doppelt verarbeiten.**
28. **Nicht ohne Legal-Hold-Prüfung löschen.**
29. **Nicht ohne Retention-Prüfung löschen.**
30. **Nicht ohne gesicherte Wiederherstellung ein Backup als produktive Baseline überschreiben.**
31. **Nicht ohne explizite Trennung von Archiv, Backup, aktiven Daten und Legal Hold implementieren.**
32. **Nicht direkt aus dem Gantt-Draft/Scenario-Bus ohne Commit/Merge (`MRG-*`) in Live/Baseline schreiben (`ERR-CLK-032`).**

33. **Nicht** vor bestandener Rechte-, Sperr- und Verschlüsselungsprüfung dauerhaft speichern.
34. **Nicht** personenbezogene Klardaten in Audit- oder Event-Einträge schreiben.
35. **Nicht** Reifezeit- oder Windgrenzwerte erfinden.
36. **Nicht** eine Zusage trotz offenem Hindernis annehmen.
37. **Nicht** eine VOB-Meldung ohne Zugangsnachweis als fristwahrend anzeigen.
38. **Nicht** Inhalte fehlender Grundlagen (Root OS, `Lama-Audit-Paket.zip`) erfinden.
39. **Nicht** einen Statusübergang außerhalb der Tabelle in 1.7 ausführen.
40. **Nicht** ein Lieferpaket als vollständig melden, solange Punkte offen sind.
41. **Nicht** Ist-Daten der Ausführungsseite durch Soll-Werte der Baumanagement-Seite überschreiben.
42. **Nicht** eine Variante ohne `baseline_set` als Baseline behandeln.
43. **Nicht** in der Planungsphase Ist-Erfassung erzwingen oder Planannahmen still als Ist werten.
44. **Nicht** Verknüpfungen ohne RBAC-Prüfung exposieren.
45. **Nicht** Kataloge in Verweisabschnitten doppelt oder abweichend definieren.

## 5. AKZEPTANZKRITERIEN

Die Implementierung ist **akzeptiert**, wenn:

* \[ \] Alle Artefakte aus 2.1 bis 2.24 vorhanden sind.
* \[ \] Die Abdeckungsmatrix in Abschnitt 3 jeden Abschnitt 1.1–1.53 einem Artefakt zuordnet.
* \[ \] Alle 65 Testfälle aus 1.25 ausführbar sind und Sollwerte enthalten.
* \[ \] Statusmaschine aus 1.7 vollständig (alle Status, Übergänge, Pflichtfelder).
* \[ \] RBAC-Matrix aus 1.6 vollständig (alle Rollen × Rechte × Objektklassen, inkl. `User`, `Invitation`, `Onboarding`, `Consent`, `DSGVORecord`, `BackupPoint`, `EncryptionKey`, `Policy`, `Bootstrap`, `TrustWindow`, `LegalHold`, `RetentionRule`, `SyncChannel`, `AuditIntegrityRecord`, `AuditBranch`, `DeletionDecision`, `Tombstone`, `NonceRegistry`, `Event`, `Version`, `GanttInteraction`, `ContextMenuAction`, `MulticalendarLayer`, `VolumeProfileDP`, `ScenarioDraft`).
* \[ \] Konfliktschema aus 1.8 alle Felder.
* \[ \] Event-Schema aus 1.5 alle Felder (inkl. `timezone`, `locale`, neue Event-Typen `user_invited`, `user_registered`, `consent_recorded`, `consent_revoked`, `policy_viewed`, `onboarding_activated`, `backup_created`, `backup_restored`, `backup_integrity_restored`, `encryption_applied`, `access_denied`, `bootstrap_initialized`, `bootstrap_deactivated`, `bootstrap_revoked`, `trust_window_closed`, `policy_changed`, `policy_diff_recorded`, `audit_integrity_checked`, `audit_integrity_breached`, `sync_authenticated`, `sync_rejected`, `replay_blocked`, `legal_hold_set`, `legal_hold_released`, `retention_check`, `retention_expired`, `deletion_requested`, `deletion_blocked`, `deletion_executed`, `scenario_committed`, `auto_balance_applied`, `gantt_interaction`).
* \[ \] Audit-Trail-Schema aus 1.28 alle Felder.
* \[ \] Formeln aus 1.16 mit Einheit, Rundung, Datenquelle, Version.
* \[ \] Defaults aus 1.17 mit ID, Wert, Begründung, Überschreibbarkeit.
* \[ \] Fehlercodes aus 1.24 mit Klasse, Text, Folge (inkl. `ERR-DSGVO-013`, `ERR-ENC-014`, `ERR-BKP-015`, `ERR-ONB-016`, `ERR-CNS-017`, `ERR-INV-018`, `ERR-POL-019`, `ERR-BOOT-020`, `ERR-POL-021`, `ERR-AUD-022`, `ERR-SYNC-023`, `ERR-HOLD-024`, `ERR-RET-025`, `ERR-TRW-026`, `ERR-BOOT-027`, `ERR-RA-028`, `ERR-DEL-029`, `ERR-CLK-032`).
* \[ \] Kalenderlogik aus 1.18 mit Quelle, Gültigkeitszeitraum, Update-Regel.
* \[ \] VOB-Fristen aus 1.19 mit Norm, Standardfrist, Nachweis.
* \[ \] Schnittstellen-Mapping aus 1.21 vollständig.
* \[ \] Reihenfolge der Systemaktionen aus 1.29 und 1.48 im Code eingehalten.
* \[ \] Das Gantt-Diagramm ist als eigenständige Visualisierungsmethode auf dem `Lean`-Reiter (Unter-Reiter 2) implementiert und separat anzeigbar (eigene Konstellation/Fullscreen, 1.13 + 1.13.1).
* \[ \] Alle Gantt-Interaktionen aus 1.13.1 bis 1.13.5 sind implementiert und mit RBAC-Bindung (`gantt_context_menu.json`) hinterlegt.
* \[ \] `gantt_interactions.json`, `gantt_multicalendar.json`, `volume_profile.schema.json` sind vorhanden und enthalten alle Felder aus 2.2 (5 neue Entitäten).
* \[ \] Die Lama-Audit-Paket.zip-Referenz ist in 1.13 dokumentiert (Dateien: `01_gantt_focused.php`, `lama_clockwork_engine.js`, `lama_scenario_bus.js`, `browser_tab_and_filter.js`, `custom_hierarchy_colors.css`).
* \[ \] `terms.json` / `term_mapping.json` vorhanden und enthält die kanonischen Fachbegriffe aus 1.32.
* \[ \] `time_policy.json` vorhanden und normiert Zeitzone und Locale.
* \[ \] `locking_policy.json` regelt Schreibkonflikte und Parallelität eindeutig.
* \[ \] `archive_policy.json` regelt Archivierung und Reaktivierung eindeutig.
* \[ \] `notification_policy.json` regelt Eskalationskanäle eindeutig.
* \[ \] `dsgvo_policy.json` vorhanden und projektbezogen, mit Verarbeitungstätigkeiten, Betroffenenrechten, AVV-Referenzen, Policy-Version.
* \[ \] `backup_policy.json` vorhanden und projektbezogen, mit Backup-Punkten, RPO/RTO, Restore-Regeln, Integritätsprüfung.
* \[ \] `encryption_policy.json` vorhanden und projektbezogen, mit Schlüsselverwaltung, Rotation, Audit-Lesbarkeit.
* \[ \] `onboarding_policy.json` vorhanden und projektbezogen, mit Einladung, Registrierung, Informationspflichten, Einwilligung, Status, Widerruf, geschlossenes System.
* \[ \] `root_os_lama_os_sync.json` vorhanden und beschreibt die Schnittstelle zwischen Root OS und Lama OS.
* \[ \] `bootstrap_policy.json` vorhanden und regelt Erstinitialisierung und Reaktivierung.
* \[ \] `policy_change_policy.json` vorhanden und regelt Wesentlichkeit und Re-Consent.
* \[ \] `audit_integrity_policy.json` vorhanden und regelt Manipulationsschutz.
* \[ \] `sync_security_policy.json` vorhanden und regelt Authentifizierung, Autorisierung und Replay-Schutz.
* \[ \] `retention_policy.json` vorhanden und regelt Aufbewahrung, Löschung und Legal Hold.
* \[ \] `gantt_context_menu.json` vorhanden und regelt alle 4 Kontextmenü-Ebenen inkl. RBAC-, Event- und Audit-Bindung.
* \[ \] Kein Konflikt wird stillschweigend überschrieben.
* \[ \] Kein Zeitobjekt ist ohne Standard normiert.
* \[ \] Kein archiviertes Objekt verliert seine Nachvollziehbarkeit.
* \[ \] Keine Eskalation bleibt ohne protokollierten Kanalbezug.
* \[ \] Keine Registrierung ohne Einladung.
* \[ \] Kein Projektzugang ohne abgeschlossenes Onboarding und gültige Einwilligung.
* \[ \] Keine Speicherung geschützter Objekte ohne Verschlüsselung.
* \[ \] Keine Löschung ohne Audit-Eintrag.
* \[ \] Keine stillen Policy-Überschreibungen; Policy-Änderung erzeugt neue Version + erneute Information + ggf. erneute Einwilligung.
* \[ \] Keine stillen Bootstrap- oder Reinitialisierungspfad-Umgehungen.
* \[ \] Keine doppelte Verarbeitung von Consent-/Policy-Nachrichten durch fehlenden Replay-Schutz.
* \[ \] Keine Wiederherstellung ohne klare Versionstrennung.
* \[ \] Keine stillen Vermischungen von Archiv, Backup, aktiven Daten oder Legal Hold.
* \[ \] Kein offenes Vertrauensfenster mit produktiven Projektoperationen.
* \[ \] Kein direkter Schreibvorgang aus dem Gantt-Draft/Scenario-Bus in Live/Baseline ohne Commit/Merge.
* \[ \] Keine Platzhalter in Pflichtfeldern.
* \[ \] Alle Annahmen in 2.7 dokumentiert und im Schema mit `assumption: true` markiert.
* \[ \] Alle Abweichungen in 2.7 dokumentiert und im Schema mit `deviation: true` markiert.
* \[ \] UI-Verdrahtung aus 2.5 deckt alle Interaktionen aus 1.13 (inkl. 1.13.1–1.13.5), 1.27, 1.38.4 und den technischen Statusanzeigen von 1.39–1.43 ab.
* \[ \] Prüfliste aus 2.6 enthält für jeden der 65 Testfälle einen konkreten Prüfschritt in Root OS **und Lama OS** (wo relevant).

* \[ \] Alle Abschnitte 1.1 bis 1.53 sind umgesetzt und in der Abdeckungsmatrix nachgewiesen.
* \[ \] Testfälle 40–65 sind ausführbar und bestanden.
* \[ \] Ein kompletter Erststart (Bootstrap → Vertrauensfenster → `active`) läuft ohne manuellen Datenbankeingriff durch.
* \[ \] Pull-Plan, Wochenplan, Hindernisse und PPC sind bedienbar.
* \[ \] Sidebar, Symbolleiste, Pfadleiste, Blutrot-Token und Direktverknüpfung sind umgesetzt; der kritische Pfad ist ohne Farbe erkennbar.
* \[ \] Alle **[A]**-Annahmen sind gelistet; die offenen Rechtsfragen aus 1.43 und 1.19 sind vor Go-Live entschieden.
* \[ \] Phasenlogik 1.52 ist umsetzbar und getestet (`TST-EDGE-56`, `TST-EDGE-58`).
* \[ \] Merge-Vergleich 1.9 weist `deckungsgleich`/`abweichung` nach (`TST-EDGE-59`).
* \[ \] Variantenvergleich 1.53 liefert einen Vergleichsbericht ohne Live-Schreiben (`TST-EDGE-60`, `TST-EDGE-61`).
* \[ \] Nachverfolgbarkeitsmatrix 1.21 ist bidirektional und RBAC-sicher (`TST-EDGE-62`, `TST-EDGE-63`).
* \[ \] Konsolidierte Kataloge (1.5, 1.24, 1.25) und Nummerierungsregeln (1.4, 1.24, 1.25) sind nachgewiesen.

## 6. ABSCHLUSSREGEL

Alle bestehenden Funktionen der Master-Reiter und der Root-OS-Systematik bleiben vollständig aktiv. Diese Implementierung ist **additiv**, **deterministisch prüfbar** und **auditierbar**. Nichts wird ersetzt; alles wird präzisiert, abgesichert und ergänzt. Keine stille Verkürzung, keine stille Glättung, keine stille Überschreibung, keine stille Vereinfachung, keine stille Zusammenführung. **Das System ist ein geschlossenes Ganzes mit Projektbindung; Onboarding, Einwilligung, Verschlüsselung, Backup, Bootstrap-Schutz, Audit-Integrität, Retention, Vertrauensfenster sowie der Draft/Scenario-Schutz im Gantt sind ab Go-Live verbindlich aktiv.**

**Vollständig heißt:** alle Regeln dieser Spezifikation V1.7.3 – die Abschnitte 1.1 bis 1.53 sowie die Abschnitte 2 bis 6.

## 7. ÄNDERUNGSHISTORIE

| Version | Wesentliche Änderungen |
| --- | --- |
| V1.6.5.1 | Basis-Spezifikation (Abschnitte 1.1–1.50) |
| V1.7 | Ergänzung der Shell-Einbettung in Abschnitt 0 |
| V1.7.1 | Merge-Details, Datenschutz/Löschung, Transaktionen, Audit-Verkettung, Pull-Planung, Formeln/CPM/Reifezeit, Offline-Erfassung, TIA/Wind, neue Fehlercodes und Testfälle 40–55 |
| V1.7.2 | Katalog-Konsolidierung, Projektphasen/Bestandsdaten, rollengetrennte Systematiken, Variantenvergleiche, Nachverfolgbarkeit, Nummerierungskonventionen, Testfälle 56–65 |
| V1.7.3 | Clean-Version: Alle Ergänzungen in die Zielabschnitte konsolidiert, Supplement-Marker entfernt, neue eigenständige Abschnitte 1.51–1.53, Inhaltsverzeichnis, Annahmen-Register (Abschnitt 8), diese Historie. Bestehende Abschnittsnummern 1.1–1.50 bleiben stabil. |

## 8. ANNAHMEN-REGISTER [A]

- **0. ROLLE, AUFTRAG, GRUNDHALTUNG**: Farbwerte als Design-Token [A], sofern Root OS keine vorgibt: Primär `#8A0303`, Rahmen/Sperre `#5C0202`, Fläche/Hover `#F6E3E3`, inaktiv `#A76A6A`, Signal `#D10000`.
- **1. VERBINDLICHE FACHSPEZIFIKATION (NICHT WEGLASSEN, NICHT VEREINFACHEN)**: Alle Regeln sind in ihren Zielabschnitten konsolidiert; es gibt keine ergänzenden Zweitlisten. Werte und Entscheidungen mit der Marke [A] sind Annahmen: Sie werden als `assumption: true` geführt, in 2.7 und im Registe…
- **1.7 Merge-Statusmaschine**: Zuständigkeiten [A]: Baumanagement gibt den Merge frei. Der Auditor gibt die Prüfung frei oder zurück (1.28) und entscheidet bei gleichwertigen Quellen (1.1). Wer eingereicht hat, gibt nicht selbst frei.
- **1.7 Merge-Statusmaschine**: Widerspruchsrecht AN [A]: Der AN kann innerhalb von 3 AT (`DEF-OBJ-01`) begründet widersprechen (`objection_raised`). Das eskaliert auf L2 und markiert den Merge, überschreibt aber nichts. Schweigen gilt im System nic…
- **1.9 3-Spalten-Merge – Definition**: Toleranzen [A]: Fachliche Toleranzen für `deckungsgleich` (z. B. Mengen-Toleranz, Termin-Toleranz in AT) werden als Defaults (`DEF-TOL-*`) geführt und in 2.7 gelistet.
- **1.12 Netzplan (CPM), Gewerke-Isolation & 4-Ebenen-Roll-up**: `AT`-Lags zählen im Kalender des Nachfolgers [A]. `KT`-Lags laufen 24/7; danach springt der Start auf die nächste zulässige Arbeitszeit. Über Kalendergrenzen wird mit absoluten Zeitstempeln gerechnet.
- **1.16 Formelregister**: `FRM-DUR-01`: Menge [Einheit] × Aufwandswert [h/Einheit] ÷ (Kolonnenstärke [AK] × Tagesstunden [h/AT] × Effizienz). Immer auf die nächsten 0,5 AT aufrunden, mindestens 0,5 AT [A]. Beispiel: 480 m² × 0,8 h ÷ (4 × 8 h ×…
- **1.16 Formelregister**: `FRM-AK-01`: Tagesstunden-Norm = 8 h (`DEF-HRS-01`) [A].
- **1.16 Formelregister**: `FRM-BGK-01` [A]: zeitabhängiger BGK-Satz [EUR/AT] × Laufzeit [AT] + gebundene Kosten × Zinssatz p. a. × Laufzeit [KT in Tagen] ÷ 365.
- **1.16 Formelregister**: `FRM-KON-01` [A], erste zutreffende Zeile gilt:
- **1.17 Defaultwertkatalog**: `DEF-BKP-01`: Backup-Frist 24 h + 4 h Toleranz [A]
- **1.17 Defaultwertkatalog**: `DEF-LAH-01`: Make-Ready-Vorschaufenster 6 Wochen [A]
- **1.17 Defaultwertkatalog**: `DEF-WAP-01`: Wochenplan-Einfrieren freitags 12:00 [A]
- **1.17 Defaultwertkatalog**: `DEF-HRS-01`: Tagesstunden-Norm 8 h [A]
- **1.17 Defaultwertkatalog**: `DEF-OBJ-01`: AN-Widerspruchsfrist 3 AT [A]
- **1.17 Defaultwertkatalog**: `DEF-ERA-01`: Aufbewahrung von Personenschlüssel-Sicherungen max. 30 Tage [A]
- **1.17 Defaultwertkatalog**: `DEF-KON-01`: Eskalationsschwelle `cpm_delta_at` > 5 [A]
- **1.17 Defaultwertkatalog**: `DEF-KON-02`: Kostenrisiko-Eskalationsschwelle ≥ 50.000 EUR [A]
- **1.17 Defaultwertkatalog**: `DEF-TOL-*`: Toleranzen für den Merge-Vergleichsbefund `deckungsgleich` [A]
- **1.38.6 Verhalten bei Störung von Backup oder Verschlüsselung (konsolidiert)**: „Backup fehlt“ heißt: kein verifiziertes Backup innerhalb von 24 h plus 4 h Toleranz (`DEF-BKP-01`) [A]. Das erste Backup entsteht im Bootstrap (1.39).
- **1.39.7 Bootstrap, Gründungseinladungen und Vertrauensfenster (Details)**: Ein Vertrauensfenster wird nur für Bootstraps mit Scope `project` eröffnet [A].
- **1.41.7 Verbindliche Audit-Verkettung (konsolidiert)**: Standard [A]: `prev_hash` und `entry_hash` mit SHA-256 über kanonisches JSON (RFC 8785), eine Kette je Projekt, Sequenz lückenlos.
- **1.41.7 Verbindliche Audit-Verkettung (konsolidiert)**: Ausfallsicherheit des externen Ankers: Ist der externe Ankerspeicher nicht erreichbar, wird der Kettenkopf lokal signiert und mit `anchor_pending: true` geführt. Bei erneuter Erreichbarkeit erfolgt das externe Anchori…
- **1.43.7 Löschverbot, Löschpflicht und Datenschutz (Details)**: Backups: Eine Löschliste (`erasure_ledger`) wird nach jedem Restore angewendet, bevor Daten zugänglich werden. Sicherungen der Personenschlüssel werden höchstens 30 Tage aufbewahrt (`DEF-ERA-01`) [A].
- **1.51 Lean-Kernablauf: Pull-Planung und Zusagen**: Der Wochenplan wird freitags 12:00 eingefroren (`DEF-WAP-01`) [A]. Spätere Änderungen sind neue Versionen; gemessen wird gegen den eingefrorenen Stand.
- **5. AKZEPTANZKRITERIEN**: \[ \] Alle [A]-Annahmen sind gelistet; die offenen Rechtsfragen aus 1.43 und 1.19 sind vor Go-Live entschieden.

\--- ENDE ---