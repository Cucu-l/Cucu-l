# Infinity Matrix – Root OS Architektur- und Strukturierungsspezifikation

> **Status:** Zielentwurf für Strukturierung und Entwicklung  
> **Umfang:** Root OS, Infinity Matrix, Customization Settings, Root Control sowie Build- und LadeLogik  
> **Wichtig:** Dieses Dokument beschreibt eine empfohlene Zielarchitektur. Es behauptet keine bereits erfolgte Integration und keine verifizierte Vollständigkeit des vorhandenen Codes.

## 1. Zweck des Dokuments

Dieses Dokument definiert eine neue, systematisch geordnete Struktur für die weitere Entwicklung von **Infinity Matrix** innerhalb von **Root OS**.

Die Struktur soll:

- alte, uneinheitliche Ordner-, Projekt- und Modulbezeichnungen aus der sichtbaren Oberfläche entfernen,
- fachliche Module nach ihren Aufgaben gruppieren,
- Root OS, Infinity Matrix und Customization Settings klar trennen,
- Module gezielt statt pauschal laden,
- Vollbild- und Code-Ansichten einheitlich behandeln,
- eine nachvollziehbare SCSS-/JS-Entwicklung und Minification ermöglichen,
- Server, Datenbanken und Überwachung von der Browser-Oberfläche trennen.

## 2. Leitprinzipien

1. **Ein sichtbarer Produktname:** In der Oberfläche wird durchgehend **Infinity Matrix** verwendet.
2. **Keine technischen Altnamen in der UI:** Repository-Namen, Ordnernamen und alte Projektbezeichnungen werden nicht als sichtbare Modul- oder Reiterbezeichnungen verwendet.
3. **Keine nummerischen Modulnamen:** Es werden keine Bezeichnungen wie „M01“, „M02“ usw. als fachliche Modulnamen verwendet.
4. **Trennung der Schichten:** Root OS steuert, Infinity Matrix enthält die Fachlogik, Customization Settings enthält Einstellungen und Gestaltung.
5. **Additive Migration:** Vorhandene Engines werden über Adapter und Schnittstellen eingebunden, nicht unkontrolliert kopiert oder gelöscht.
6. **Bedarfsgesteuertes Laden:** Nur aktive Module und deren Abhängigkeiten werden ausgeführt.
7. **Nachvollziehbarkeit:** Jedes Modul erhält eine kanonische ID, einen fachlichen Namen, Abhängigkeiten, Berechtigungen und einen Ladezustand.

## 3. Architektur auf einen Blick

```text
                         ROOT OS
        Shell · Routing · Modulregister · Berechtigungen · Ansichten
                                │
                                │ kanonische Modulverträge
                                ▼
                 ┌──────────────────────────────┐
                 │       INFINITY MATRIX        │
                 │                              │
                 │  Planung                     │
                 │  Ausführung                  │
                 │  Finanzen                    │
                 │  Governance                  │
                 │                              │
                 │  Module · Services · Adapter │
                 └──────────────────────────────┘
                                │
                                ▼
                 ┌──────────────────────────────┐
                 │       SERVER / DATA          │
                 │  PHP · Python · SQL · Files  │
                 └──────────────────────────────┘

 CUSTOMIZATION SETTINGS
 Tokens · Theme · Settings-Schema · Darstellungsadapter
 keine Fachlogik und keine Modulausführung

 ROOT CONTROL
 Systemüberwachung · Signale · Änderungskontrolle · Build-Status
 nur im Operations-Bereich sichtbar und ladbar
```

## 4. Verantwortlichkeiten der Schichten

| Schicht | Aufgabe | Nicht enthalten |
|---|---|---|
| **Root OS** | Shell, Routing, Modulregister, LadeLogik, Berechtigungen, Vollbild-/Code-Umschalter | Fachberechnungen und Datenbanklogik |
| **Infinity Matrix** | Fachmodule, Domain Services, Rechenlogik, Integrationen und fachliche Adapter | Theme-Einstellungen und Betriebsoverwachung |
| **Customization Settings** | Design-Tokens, Theme, Settings-Schema und Darstellungsadapter | Fachmodule und Rechenkern |
| **Root Control** | Systemmetriken, Signale, Änderungskontrolle und Build-Status | Öffentliche Fachinhalte |
| **Server / Data** | PHP-Services, Python-Engines, SQL, Datei- und Integrationszugriffe | Direkte Datenbankzugriffe aus dem Browser |

## 5. Empfohlene Zielordnerstruktur

Die folgende Struktur ist ein logischer Zielentwurf. Sie ist nicht als bestehender Ordnerbestand zu verstehen. `Root-OS/` ist die oberste Ordnerebene; `Infinity Matrix` ist keine separate Wurzel.

```text
Root-OS/
├── development/
│   ├── root-os/
│   │   ├── src/
│   │   │   ├── app/
│   │   │   ├── registry/
│   │   │   ├── router/
│   │   │   ├── loader/
│   │   │   ├── views/
│   │   │   └── styles/
│   │   └── tests/
│   ├── infinity-matrix/
│   │   ├── src/
│   │   │   ├── domains/
│   │   │   │   ├── planning/
│   │   │   │   ├── execution/
│   │   │   │   ├── finance/
│   │   │   │   └── governance/
│   │   │   ├── modules/
│   │   │   ├── services/
│   │   │   ├── adapters/
│   │   │   └── styles/
│   │   └── tests/
│   ├── customization-settings/
│   │   ├── src/
│   │   │   ├── schema/
│   │   │   ├── tokens/
│   │   │   ├── adapters/
│   │   │   └── styles/
│   │   └── tests/
│   ├── root-control/
│   │   ├── src/
│   │   │   ├── monitor/
│   │   │   ├── signals/
│   │   │   ├── git/
│   │   │   └── styles/
│   │   └── tests/
│   └── shared/
│       ├── contracts/
│       └── config/
├── production/
│   ├── root-os/
│   ├── infinity-matrix/
│   ├── customization-settings/
│   └── root-control/
├── server/
│   ├── php/
│   ├── python/
│   └── sql/
├── runtime/
│   ├── manifests/
│   └── cache/
└── docs/
    └── architecture.md
```

### Regeln für die Ordnerstruktur

- `Root-OS/` ist die oberste Ordnerebene und enthält alle folgenden Bereiche.
- `development/` enthält ausschließlich bearbeitbare Quelldateien.
- `production/` enthält die generierten Endprodukte und wird nicht manuell bearbeitet.
- `runtime/` enthält generierte Manifeste und Laufzeit-Cache-Dateien.
- `server/` enthält serverseitige Technologien und nicht browserladbare Logik.
- Root OS, Infinity Matrix, Customization Settings und Root Control haben getrennte Quell- und Produktionsziele.

## 6. Master-Reiter und Spektren

### 6.1 Master-Reiter

| Master-Reiter | Zweck | Sichtbarkeit |
|---|---|---|
| **Infinity Matrix** | Fachliche Module, Domänen und Modulansichten | für berechtigte Benutzer der jeweiligen Zone |
| **Customization** | Darstellung, Tokens und Einstellungen | nur für berechtigte Administratoren |
| **Root Control** | Überwachung, Signale, Änderungskontrolle und Build-Status | nur für berechtigte Betriebsbenutzer |

Root OS ist die technische Shell und kein zusätzlicher sichtbarer Fachreiter.

### 6.2 Spektren-Switcher

Der Switcher wird als Routing- und Darstellungsmechanismus innerhalb von **Infinity Matrix** geführt. Die folgende Zehn-Spektren-Struktur ist ein **neu definierter Vorschlag**, keine Übernahme der nicht verfügbaren HTML-Vorlage.

| Nr. | Vorschlag für Spektrum | Inhalt |
|---:|---|---|
| 01 | Übersicht | Modulübersicht und Status der aktiven Domänen |
| 02 | Planung | Module des Bereichs Planung |
| 03 | Ausführung | Module des Bereichs Ausführung |
| 04 | Finanzen | Module des Bereichs Finanzen |
| 05 | Governance | Module des Bereichs Governance |
| 06 | Visualisierung | Dashboards und visuelle Modulansichten |
| 07 | Integrationen | Adapter und externe Schnittstellen |
| 08 | Berichte | Berichte und Exporte |
| 09 | Verlauf | Herkunft, Änderungen und Provenienz |
| 10 | Hinweise | Glossar, Hilfe und kontextbezogene Informationen |

Die endgültigen Namen und die Zuordnung der zehn Spektren müssen mit der ursprünglichen HTML-Vorlage abgeglichen werden, sobald diese verfügbar ist. Bis dahin dürfen keine Behauptungen über eine 1:1-Übernahme aufgestellt werden.

## 7. Kanonisches Modulregister

Jedes Modul wird genau einmal im Modulregister geführt. Das Register ist die einzige Quelle für sichtbare Modulzuordnung und LadeLogik.

### 7.1 Benennung

- **Sichtbarer Name:** fachlich und verständlich, beispielsweise nach Aufgabe oder Inhalt.
- **Kanonische ID:** `infinity.<domäne>.<feature>`.
- **Domänen:** `planning`, `execution`, `finance`, `governance`.
- **Alte IDs:** nur als interne Migrations-Aliase, niemals als sichtbarer Name.
- **Keine nummerischen Namen:** M-Nummern werden nicht als Produkt- oder Modulbezeichnungen verwendet.

### 7.2 Felder eines Modul-Eintrags

| Feld | Bedeutung |
|---|---|
| `id` | Eindeutige kanonische Modul-ID |
| `displayName` | Sichtbarer, fachlicher Name |
| `domain` | Planung, Ausführung, Finanzen oder Governance |
| `spectrum` | Zugehöriges Spektrum im Switcher |
| `entry` | Technischer Einstiegspunkt des Moduls |
| `styles` | Zugehörige SCSS-/CSS-Dateien |
| `dependencies` | Benötigte andere Module und Services |
| `permissions` | Erforderliche Rollen und scopes |
| `loadMode` | aktiv, passiv, on-demand oder deaktiviert |
| `views` | Inhalt, Vollbild und optional Code-Ansicht |
| `source` | Interne Herkunft für Migration und Tests |
| `build` | Zugehöriges Build-Ziel |

## 8. Lade- und Laufzeitlogik

### 8.1 Ladezustände

| Zustand | Bedeutung |
|---|---|
| **aktiv** | Für die aktuelle Route und Berechtigung erforderlich; wird geladen und ausgeführt |
| **passiv** | Im Register vorhanden, aber nicht für die aktuelle Ansicht erforderlich; kein Code wird ausgeführt |
| **on-demand** | Wird durch Auswahl des Moduls oder einer Ansicht nachgeladen |
| **deaktiviert** | Für Rolle, Route oder Zustand nicht verfügbar |

### 8.2 Startsequenz

```text
Root OS starten
    │
    ├── Shell und Routing laden
    ├── Berechtigungen prüfen
    ├── Customization Settings laden
    ├── aktives Spektrum bestimmen
    ├── aktive Module und Abhängigkeiten laden
    ├── passive Module nur registrieren
    └── Root Control nicht in öffentlichen Ansichten laden
```

### 8.3 Modulöffnen

```text
Modul auswählen
    │
    ├── Berechtigung prüfen
    ├── abhängig von Ladezustand: registriert oder nachladen
    ├── ausschließlich dieses Modul und seine Abhängigkeiten laden
    └── in der gewählten Ansicht darstellen
```

## 9. Vollbild- und Code-Ansicht

### 9.1 Vollbild / Nur-Inhalt

Die Vollbild-Ansicht zeigt ausschließlich den vollständigen Inhalt des ausgewählten Moduls sowie dessen notwendige Daten. Shell-Navigation und andere Module werden ausgeblendet.

Vollbild bedeutet **nicht**, dass alle Module geladen werden. Es bedeutet, dass nur das ausgewählte Modul und seine Abhängigkeiten sichtbar und aktiv sind.

### 9.2 Code-Ansicht

Die Code-Ansicht ist ein separater, nur für berechtigte Entwickler zugänglicher Modus. Sie wird für dasselbe Modul verwendet und darf:

- keine beliebigen Serverdateien offenlegen,
- keine Geheimnisse oder Zugangsdaten anzeigen,
- keinen Code ohne Berechtigung ausführen,
- keine direkte Datenbank- oder Systemverwaltung aus der Browser-Ansicht ermöglichen.

## 10. SCSS- und JS-Entwicklung

### 10.1 SCSS

- SCSS-Quellen liegen im Development-Bereich der jeweiligen Schicht.
- Zentrale Tokens werden über Customization Settings bereitgestellt.
- CSS-Ebenen werden für Root OS, Infinity Matrix, Customization Settings und Root Control getrennt geführt.
- `!important` wird nur als kontrollierte Ausnahme eingesetzt, nicht als Standardlösungsmittel.
- Generierte CSS-Dateien werden nicht manuell verändert.

### 10.2 JavaScript / TypeScript

- Für neue Root-OS-Funktionen ist **TypeScript** empfohlen, weil Modulverträge, Ladezustände und Abhängigkeiten typisiert werden können.
- Vorhandene JavaScript-Module werden über Adapter eingebunden und müssen nicht vollständig umgeschrieben werden.
- Dynamisches `import()` wird für On-Demand-Module verwendet.
- Es werden keine neuen Monolithen erzeugt.

### 10.3 Build und Minification

Der Build-Prozess folgt konzeptionell diesen Schritten:

1. TypeScript-/JavaScript-Quellen prüfen und transpilieren.
2. SCSS kompilieren.
3. Module nach Routes und Schichten bündeln.
4. JavaScript und CSS minifizieren.
5. Dateinamen mit Hash versionieren.
6. Laufzeit-Manifeste erzeugen.
7. Interaktions-, Berechtigungs- und Regressionstests ausführen.

Die Ausgabe erfolgt in `Root-OS/production/` als minifiziertes JavaScript (`*.min.js`) und minifiziertes CSS (`*.min.css`). **MinJS ist dabei als minifiziertes JavaScript zu verstehen, nicht als separate Programmiersprache.**

Minification darf die Interaktivität nicht verändern. Event-Bindings, Datenattribute, Routing und Modul-Laden müssen nach dem Build getestet werden. Konkrete Build-Befehle werden erst nach Erkennen des vorhandenen Build-Systems festgelegt.

## 11. Server, Datenbanken und Überwachung

### 11.1 Server-seitige Technologien

| Technologie | Verwendungsbereich |
|---|---|
| PHP 8 | Server-APIs, Berechtigungen, Datenbankanbindung und Integrationen |
| Python | Rechen- und Fachengines, sofern bereits vorhanden |
| SQL | Schemas, Migrationen und Datenzugriffe |
| PowerShell | Vorhandene Windows-Server-Skripte, sofern weiterhin erforderlich |
| TypeScript / JavaScript | Browser-Oberfläche und Root-OS-Shell |

### 11.2 Dokumentierte SQL-Ziele

Die folgende Liste stammt aus der vorhandenen Ausgangsdokumentation und muss vor produktiver Verwendung verifiziert werden:

- MariaDB auf Port `3306`
- MySQL-Mirror auf Port `3308`
- PostgreSQL auf Port `5432`
- MySQL-Archiv auf Port `3309`

Browser-Module greifen nicht direkt auf diese Datenbanken zu. Der Zugriff erfolgt ausschließlich über serverseitige Services und kontrollierte Schnittstellen.

### 11.3 Root Control

Root Control enthält:

- System- und Dienstestatus,
- Signale und Alarme,
- Änderungs- und Git-Status,
- Build- und Deployment-Status,
- Zugriff nur für berechtigte Betriebsbenutzer.

Root Control ist standardmäßig passiv und wird nur im Operations-Bereich geladen.

## 12. Integrationsreihenfolge

| Phase | Aufgabe | Abnahmekriterium |
|---|---|---|
| 0 | Bestandsaufnahme und Sicherung | Alle Quellen und Abhängigkeiten sind erfasst; Sicherung ist vorhanden |
| 1 | Kanonisches Modulregister und Verträge | Jedes Modul hat ID, Namen, Domäne, Abhängigkeiten und Ladezustand |
| 2 | Adapter und Fassaden | Bestehende Engines sind über kontrollierte Schnittstellen erreichbar |
| 3 | Domänen und Spektren | Module sind den vier Domänen und den Spektren zugeordnet |
| 4 | Ansichten und Build | Vollbild, Code-Ansicht, SCSS und Minification sind getestet |
| 5 | Betrieb und Abnahme | Root Control, Berechtigungen und Regressionstests sind grün |

Nach jeder Phase ist eine ausdrückliche Freigabe erforderlich, bevor die nächste Phase beginnt.

## 13. Abnahmekriterien

Die Zielarchitektur ist erst dann als umgesetzt zu betrachten, wenn:

- alle tatsächlich vorhandenen Module im kanonischen Register erfasst sind,
- keine alten Projektnamen und keine M-Nummern in der sichtbaren Oberfläche erscheinen,
- Root OS, Infinity Matrix, Customization Settings und Root Control getrennte Quell- und Produktionsziele haben,
- aktive, passive und On-Demand-Module nachweisbar unterschiedlich behandelt werden,
- Vollbild nur den Inhalt des ausgewählten Moduls zeigt,
- die Code-Ansicht berechtigt und sicher ist,
- SCSS und JS reproduzierbar gebaut werden können,
- minifiziertes JavaScript interaktiv bleibt,
- Datenbankzugriffe ausschließlich serverseitig erfolgen,
- Root Control getrennt von öffentlichen Fachansichten bleibt,
- Regressionstests keine Fehler zeigen.

## 14. Nicht erfundene oder noch offene Details

Folgende Punkte sind in diesem Dokument bewusst nicht als Tatsachen behauptet:

- Die referenzierte HTML-Datei mit den zehn Spektren und Master-Reitern war nicht verfügbar. Deren exakte visuelle Struktur und Reiterbezeichnungen wurden nicht übernommen.
- Die vollständige Modulliste und die tatsächlichen Abhängigkeiten aus den vorhandenen Projects- und Visual-Quellen müssen noch aus dem Code ermittelt werden.
- Das vorhandene Build-System und die konkreten Build-Befehle müssen ebenfalls aus dem Repository ermittelt werden.
- Die zehn Spektren in Abschnitt 6.2 sind ein neuer Strukturvorschlag und keine behauptete 1:1-Übernahme.

## 15. Nächster sinnvoller Schritt

Der nächste Schritt ist eine code-basierte Bestandsaufnahme. Dabei werden die vorhandenen Module, ihre Einstiegspunkte, Abhängigkeiten und Sprachen erfasst und anschließend dem kanonischen Register zugeordnet. Erst danach kann die konkrete Migration beginnen.
