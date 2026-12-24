# Root OS und Lama OS – Architektur-, Integrations- und Auslieferungsspezifikation

> **Status:** Zielarchitektur für Strukturierung und spätere Implementierung
>
> **Grundlage:** Hochgeladener Ebene-0-Prompt `antigravity-prompt-lama-bauwesen-wp-root-os-geruest.md`
>
> **Abgrenzung:** Dieses Dokument definiert Struktur, Schnittstellen und Auslieferung. Es behauptet keine bereits erfolgte Code-Integration und erzeugt keine Apps oder Programme.

## 1. Ziel und leitende Entscheidungen

Diese Spezifikation trennt zwei zusammenwirkende, aber eigenständige Systeme:

- **Lama OS** ist die vorhandene WordPress-/Website-Ebene mit Web-Ansicht, Portal, Customizern, Customization Settings und Serveranbindung.
- **Root OS** ist das neue Infinity-Matrix-System mit Shell, Master-Reitern, Spektren, Modulregister und fachlichen Modulen.
- `Lama OS/development/` und `Root OS/development/` enthalten ausschließlich bearbeitbare Quellen mit Git- und MD-Verbindungen.
- `Lama OS/production/` und `Root OS/production/` enthalten ausschließlich generierte Ausgaben ohne Git-Verbindungen.
- Jeder Produktionsbereich enthält `DOKUMENTATION.md`, `LOGIK.md` und `MANIFEST.json` für hierarchische Beschreibung und Logik.
- `lama-bauwesen/wp-content/themes/lamaOS/` ist der WordPress-Integrationspfad für die Lama-OS-Web-, Customizer- und Settings-Ausgabe.
- Jeder UI-Bereich besitzt eigene SCSS-/JS-Quellen, eigene Build-Ausgaben und eigene MD-Dokumentation.
- Alle neuen Zielordner liegen unter `Projects/Lama-Bauwesen-WP/`.
- Bestehende Ordner außerhalb dieser Wurzel werden nur als Quellen für Adapter verwendet.
- Die Serveranbindung liegt logisch und strukturell unter Lama OS, nicht als separates System oberhalb der Projektwurzel `Projects/Lama-Bauwesen-WP/`.
- Das Lama-OS-Portal zeigt registrierten Personen und Mandanten ausschließlich die Module, die durch Rolle, Mandant, Projekt und Spektrum freigegeben sind.

**Kernaussage:** Lama OS und Root OS werden nicht zu einem einzigen Production-Ordner zusammengeführt. Ihre Production-Bereiche bleiben getrennt, werden aber über klare Schnittstellen miteinander verbunden.

### 1.1 Quellen und Vorrang

| Vorrang | Quelle | Verbindliche Aufgabe |
|---|---|---|
| 1 | Hochgeladener Ebene-0-Prompt `antigravity-prompt-lama-bauwesen-wp-root-os-geruest.md` | Systemverfassung, Integrationspfad für Root OS, Shell-Grundstruktur, RBAC-Grundsätze und Prompt-Hierarchie |
| 2 | Referenz-HTML `lama_infinity_matrix_root_os_bauspektren_switcher.html` | Verbindliche Referenz für visuelle und interaktive Details des Gerüsts der Root OS Shell |
| 3 | Diese Architekturspezifikation | Trennt Lama OS und Root OS, definiert Development/Production, Git-, Build-, Portal- und Serververbindungen |
| 4 | Vorhandene Root-OS-, Lean-, Lama-OS- und Infinity-Matrix-Dokumente | Fachregeln, RBAC, Onboarding, Audit, Rechenkern und Statuslogik über definierte Schnittstellen |

**Konfliktregel:** Der Ebene-0-Prompt ist die Verfassung für Root OS. Die Referenz-HTML ist die Referenz für visuelle und interaktive Details. Diese Spezifikation ergänzt beide, ohne die Verfassung zu ersetzen. Ein Widerspruch wird als ausdrückliche Änderung der Ebene-0-Verfassung behandelt.

## 2. Begriffliche Klarstellung

| Begriff | Bedeutung in dieser Spezifikation |
|---|---|
| **Lama OS** | Vorhandene WordPress-/Website-Ebene mit Web-Ansicht, Portal, Customizern, Customization Settings und Serveranbindung |
| **Root OS** | Neues Infinity-Matrix-System mit Shell, Backend-Schnittstellen, Modulregister und fachlichen Modulen |
| **Root OS Shell** | Orchestrierung in `Projects/Lama-Bauwesen-WP/Root OS/`: Routing, Registry, Slots, Navigation und Mount-Punkte |
| **Root OS Backend** | Serverseitige Durchsetzung von Berechtigungen, Speicherung, Versionierung und Audit |
| **Infinity Matrix** | Fachmodule und Rechenkern des Root-OS-Systems; nicht mit der Shell gleichzusetzen |
| **Customization Settings** | Design-Tokens, Theme und Einstellungen; keine Fachlogik |
| **Root Control** | Betrieb, Überwachung, Signale, Git- und Build-Status; nur für berechtigte Betriebsbenutzer |
| **Portal** | Benutzer- und Mandantenportal innerhalb von Lama OS; zeigt nur autorisierte Root-OS-Module |
| **Server / Data** | PHP-, Python- und SQL-Komponenten unter Lama OS; nicht Teil des öffentlichen Web-Roots |

Die sichtbare Produktbezeichnung der neuen fachlichen Systematik bleibt **Infinity Matrix**. Technische Integrationsnamen bleiben in Pfaden und Schnittstellen erhalten, werden aber nicht als neue sichtbare Modulnamen verwendet.

Die spätere Integration des Gesamtsystems in ein anderes WordPress- oder Zielsystem ist eine separate Migrationsphase. Sie wird nicht mit der aktuellen Basis vermischt.

## 3. Kanonische Zielhierarchie

Die folgende Struktur ist ein Zielentwurf. Sie ist nicht als bestehender Ordnerbestand zu verstehen.

Der bereitgestellte Lama-OS-Integrationspfad ist `Projects/Lama-Bauwesen-WP/lama-bauwesen/wp-content/themes/lamaOS/`.

```text
Projects/Lama-Bauwesen-WP/
├── Lama OS/
│   ├── LAMA_OS_DOKUMENTATION.md
│   ├── development/
│   │   ├── web/
│   │   │   ├── scss/
│   │   │   ├── js/
│   │   │   └── WORDPRESS_DOKUMENTATION.md
│   │   ├── portal/
│   │   │   ├── scss/
│   │   │   ├── js/
│   │   │   └── PORTAL_DOKUMENTATION.md
│   │   ├── customizer/
│   │   │   ├── scss/
│   │   │   ├── js/
│   │   │   └── CUSTOMIZER_DOKUMENTATION.md
│   │   ├── customization-settings/
│   │   │   ├── scss/
│   │   │   ├── js/
│   │   │   └── CUSTOMIZATION_SETTINGS_DOKUMENTATION.md
│   │   └── server/
│   │       ├── php/
│   │       ├── python/
│   │       ├── sql/
│   │       ├── runtime/
│   │       └── SERVER_DOKUMENTATION.md
│   └── production/
│       ├── web/
│       ├── portal/
│       │   ├── css/
│       │   └── js/
│       ├── customizer/
│       │   ├── css/
│       │   └── js/
│       ├── customization-settings/
│       │   ├── css/
│       │   └── js/
│       └── server/
│           └── deployment/
├── lama-bauwesen/
│   └── wp-content/
│       └── themes/
│           └── lamaOS/
├── Root OS/
│   ├── 00_ROOT_OS_GERUEST_PROMPT.md
│   ├── ROOT_OS_DOKUMENTATION.md
│   ├── infinity-matrix-root-os-architektur.md
│   ├── reference/
│   │   └── lama_infinity_matrix_root_os_bauspektren_switcher.html
│   ├── core/
│   │   ├── RootOsShell.*
│   │   ├── CORE_DOKUMENTATION.md
│   │   └── Shell-Controller
│   ├── registry/
│   │   ├── masterReiterRegistry.*
│   │   └── REGISTRY_DOKUMENTATION.md
│   ├── slots/
│   │   ├── ModuleSlot.*
│   │   └── SLOTS_DOKUMENTATION.md
│   ├── index.*
│   ├── development/
│   │   └── infinity-matrix-workspace/
│   │       ├── root-os/
│   │       │   ├── scss/
│   │       │   ├── js/
│   │       │   └── ROOT_OS_COMPOSITION_DOKUMENTATION.md
│   │       ├── infinity-matrix/
│   │       │   ├── scss/
│   │       │   ├── js/
│   │       │   └── INFINITY_MATRIX_DOKUMENTATION.md
│   │       ├── customization-settings/
│   │       │   ├── scss/
│   │       │   ├── js/
│   │       │   └── CUSTOMIZATION_SETTINGS_DOKUMENTATION.md
│   │       ├── root-control/
│   │       │   ├── scss/
│   │       │   ├── js/
│   │       │   ├── ROOT_CONTROL_DOKUMENTATION.md
│   │       │   ├── server-monitor/
│   │       │   │   ├── scss/
│   │       │   │   ├── js/
│   │       │   │   └── SERVER_MONITOR_DOKUMENTATION.md
│   │       │   ├── visual-master/
│   │       │   │   ├── scss/
│   │       │   │   ├── js/
│   │       │   │   └── VISUAL_MASTER_DOKUMENTATION.md
│   │       │   ├── git-cockpit/
│   │       │   │   ├── scss/
│   │       │   │   ├── js/
│   │       │   │   └── GIT_COCKPIT_DOKUMENTATION.md
│   │       │   ├── system-radar/
│   │       │   │   ├── scss/
│   │       │   │   ├── js/
│   │       │   │   └── SYSTEM_RADAR_DOKUMENTATION.md
│   │       │   └── language-audit/
│   │       │       ├── scss/
│   │       │       ├── js/
│   │       │       └── LANGUAGE_AUDIT_DOKUMENTATION.md
│   │       └── shared/
│   │           ├── contracts/
│   │           └── SHARED_DOKUMENTATION.md
│   └── production/
│       └── infinity-matrix-workspace/
│           ├── root-os/
│           ├── infinity-matrix/
│           ├── customization-settings/
│           ├── root-control/
│           │   ├── server-monitor/
│           │   ├── visual-master/
│           │   ├── git-cockpit/
│           │   ├── system-radar/
│           │   └── language-audit/
│           └── shared/
```

### 3.1 Hierarchieregeln

- `Projects/Lama-Bauwesen-WP/` ist die kanonische Projektwurzel für die aktuelle Basis.
- `Lama OS/` und `Root OS/` sind zwei eigenständige Hauptbereiche innerhalb dieser Projektwurzel.
- `Lama OS/development/` und `Root OS/development/` enthalten ausschließlich bearbeitbare Quellen mit Git- und MD-Verbindungen.
- `Lama OS/production/` und `Root OS/production/` enthalten ausschließlich generierte Ausgaben ohne Git-Verbindungen.
- `lama-bauwesen/wp-content/themes/lamaOS/` ist der WordPress-Integrationspfad für die Lama-OS-Web-, Customizer- und Settings-Ausgabe und enthält keine Git-Verbindung.
- Jeder Produktionsbereich enthält `DOKUMENTATION.md`, `LOGIK.md` und `MANIFEST.json` für hierarchische Beschreibung und Logik.
- `infinity-matrix-workspace/` ist nur eine Unterebene innerhalb von Root OS, nicht die oberste Wurzel.
- Die Root-OS-Dateien `00_ROOT_OS_GERUEST_PROMPT.md`, `ROOT_OS_DOKUMENTATION.md`, `reference/`, `core/`, `registry/`, `slots/` und `index.*` bleiben am Root-OS-Integrationswurzelverzeichnis.
- `core/` enthält die gemeinsame Root OS Shell-Engine genau einmal.
- `Root OS/development/infinity-matrix-workspace/root-os/` enthält nur die Root-OS-spezifische Komposition und den Bootstrap und verwendet `core/`; es entsteht keine zweite allgemeine Shell-Engine.
- `shared/` enthält nur gemeinsame Verträge und Typen, keine doppelten SCSS-/JS-Oberflächenlogiken.
- `Lama OS/development/customization-settings/` ist der separate Customizer-Settings-Bereich und wird nicht mit `customizer/` zusammengeführt.
- `Lama OS/development/server/` enthält die Serverquellen für Lama OS und Root OS.
- `Lama OS/production/server/deployment/` enthält nur Deployment-Artefakte. Serverquellen werden nicht öffentlich ausgeliefert.
- Server Monitor, Visual Master, Git Cockpit, System Radar und Sprachenprüfung haben eigene Unterbereiche, SCSS-/JS-Systeme, MD-Dateien und Production-Ziele unter Root Control.
- Lama OS Web, Lama OS Portal, Customizer, Customization Settings, Root OS, Infinity Matrix und Root Control haben jeweils eigene SCSS-/JS-Systeme und Production-Ziele.
- `lama-bauwesen/wp-content/themes/lamaOS/` ist das automatische WordPress-Deployment der Lama-OS-Production und kein zweiter Entwicklungsstand.
- Root OS Production wird entweder direkt in Root OS oder über das Lama-OS-Portal verwendet. Es werden keine Modulkopien erzeugt.
- Server Deployment stellt APIs und Datenpersistenz bereit, nicht die sichtbare Oberfläche.

### 3.2 Darstellung, Integration und Datenfluss

#### Lama OS Website

```text
Lama OS/development/
web, portal, customizer, customization-settings
        │ Build
Lama OS/production/
kompiliertes CSS, JS und Manifeste
        │ automatisches Deployment
lama-bauwesen/wp-content/themes/lamaOS/
WordPress-Theme und sichtbare Lama-OS-Oberfläche
```

- Es gibt nur einen bearbeitbaren Quellstand in `Lama OS/development/`.
- CSS und JS werden einmal gebaut und automatisch in den WordPress-Theme-Pfad übernommen.
- Es werden keine manuell gepflegten Duplikate und keine zweite Entwicklungsstruktur erstellt.
- `Lama OS/production/` und `lama-bauwesen/wp-content/themes/lamaOS/` sind Build- beziehungsweise Deployment-Ebenen ohne Git-Verbindung.

#### Root OS direkte Ansicht und Portal

```text
Root OS/development/
        │ Build
Root OS/production/
Modul-Bundles und Registry
        ├── direkte Root-OS-Ansicht
        └── Lama-OS-Portal über Server-RBAC und Mount-Slots
```

- Direkte Root-OS-Ansicht und Portal verwenden dieselben Production-Bundles.
- Das Portal lädt nur autorisierte Modulreferenzen über die Server-RBAC und mountet sie in seinen Slots.
- Es werden keine Root-OS-Module in das Portal kopiert.
- Registrierte Personen und Mandanten sehen ausschließlich ihre freigegebenen Module.

#### Server und projektbezogene Daten

```text
Lama OS, Root OS und Portal
        │ kontrollierte APIs
Lama OS Server mit PHP und Python
        │ Authentifizierung, RBAC und Fachservices
SQL-Datenbanken
```

- „Neu strukturiert“ bedeutet, dass die vorhandene Serveranbindung an die neue Hierarchie und das aktuelle Datenmodell angepasst wird. Es wird kein separates zweites Server-System angelegt.
- Es werden keine parallelen Datenbanken oder doppelten Datenquellen angelegt; bestehende Daten bleiben über Adapter angebunden.
- Interaktive Eingaben werden über die APIs gespeichert.
- Projektbezogene Daten werden über Mandant, Projekt und Spektrum verknüpft und systematisch integriert.
- Server Deployment enthält keine sichtbare Oberfläche, sondern APIs, Datenpersistenz und Audit.

## 4. Bereichs-, Git-, Dokumentations- und Build-Verbindungen

### 4.1 Bereichsmatrix

Die Remote-Namen sind Zielbezeichnungen für das neue Root-OS-Matrix-System. Die tatsächlichen Repository-URLs werden aus dem Bestandsaudit übernommen und nicht erfunden.

| Bereich | Git-Verbindung in development | Dokumentation im Bereich | Development → Production → Integration |
|---|---|---|---|
| Lama OS Web | Remote `lama-os` für die bestehende WordPress-/Lama-OS-Basis | `Lama OS/LAMA_OS_DOKUMENTATION.md` und `Lama OS/development/web/WORDPRESS_DOKUMENTATION.md` | `Lama OS/development/web/` → `Lama OS/production/web/` → `lama-bauwesen/wp-content/themes/lamaOS/` |
| Lama OS Portal | Remote `portal` für Portal und Mandantenansichten | `Lama OS/development/portal/PORTAL_DOKUMENTATION.md` | `Lama OS/development/portal/` → `Lama OS/production/portal/` |
| Customizer | Remote `customizer` oder klarer Bereich im Lama-OS-Repository | `Lama OS/development/customizer/CUSTOMIZER_DOKUMENTATION.md` | `Lama OS/development/customizer/` → `Lama OS/production/customizer/` → `lama-bauwesen/wp-content/themes/lamaOS/customizer/` |
| Customization Settings Lama OS | Remote `customization-settings` oder klarer Bereich im Lama-OS-Repository | `Lama OS/development/customization-settings/CUSTOMIZATION_SETTINGS_DOKUMENTATION.md` | `Lama OS/development/customization-settings/` → `Lama OS/production/customization-settings/` → `lama-bauwesen/wp-content/themes/lamaOS/customization-settings/` |
| Server | Remote `server` unter Lama OS | `Lama OS/development/server/SERVER_DOKUMENTATION.md` | `Lama OS/development/server/` → `Lama OS/production/server/deployment/` |
| Root OS | Remote `origin` für das neue Root-OS-Matrix-Repository | `Root OS/ROOT_OS_DOKUMENTATION.md` sowie `CORE_DOKUMENTATION.md`, `REGISTRY_DOKUMENTATION.md` und `SLOTS_DOKUMENTATION.md` | `Root OS/development/` → `Root OS/production/` |
| Infinity Matrix | Remote `infinity-matrix` für fachliche Module und Rechenkern | `Root OS/development/infinity-matrix-workspace/infinity-matrix/INFINITY_MATRIX_DOKUMENTATION.md` | `Root OS/development/infinity-matrix-workspace/infinity-matrix/` → `Root OS/production/infinity-matrix-workspace/infinity-matrix/` |
| Customization Settings Root OS | Remote `customization-settings` oder klarer Bereich im Root-OS-Repository | `Root OS/development/infinity-matrix-workspace/customization-settings/CUSTOMIZATION_SETTINGS_DOKUMENTATION.md` | `Root OS/development/infinity-matrix-workspace/customization-settings/` → `Root OS/production/infinity-matrix-workspace/customization-settings/` |
| Root Control | Remote `root-control` für Monitoring und Betrieb | `Root OS/development/infinity-matrix-workspace/root-control/ROOT_CONTROL_DOKUMENTATION.md` | `Root OS/development/infinity-matrix-workspace/root-control/` → `Root OS/production/infinity-matrix-workspace/root-control/` |
| Server Monitor | Remote `server-monitor` | `Root OS/development/infinity-matrix-workspace/root-control/server-monitor/SERVER_MONITOR_DOKUMENTATION.md` | `Root OS/development/infinity-matrix-workspace/root-control/server-monitor/` → `Root OS/production/infinity-matrix-workspace/root-control/server-monitor/` |
| Visual Master | Remote `visual-master` | `Root OS/development/infinity-matrix-workspace/root-control/visual-master/VISUAL_MASTER_DOKUMENTATION.md` | `Root OS/development/infinity-matrix-workspace/root-control/visual-master/` → `Root OS/production/infinity-matrix-workspace/root-control/visual-master/` |
| Git Cockpit | Remote `git-cockpit` | `Root OS/development/infinity-matrix-workspace/root-control/git-cockpit/GIT_COCKPIT_DOKUMENTATION.md` | `Root OS/development/infinity-matrix-workspace/root-control/git-cockpit/` → `Root OS/production/infinity-matrix-workspace/root-control/git-cockpit/` |
| System Radar | Remote `system-radar` | `Root OS/development/infinity-matrix-workspace/root-control/system-radar/SYSTEM_RADAR_DOKUMENTATION.md` | `Root OS/development/infinity-matrix-workspace/root-control/system-radar/` → `Root OS/production/infinity-matrix-workspace/root-control/system-radar/` |
| Sprachenprüfung | Remote `language-audit` | `Root OS/development/infinity-matrix-workspace/root-control/language-audit/LANGUAGE_AUDIT_DOKUMENTATION.md` | `Root OS/development/infinity-matrix-workspace/root-control/language-audit/` → `Root OS/production/infinity-matrix-workspace/root-control/language-audit/` |

### 4.2 Git-Regeln

- Git-Verbindungen werden ausschließlich in `development/` geführt. Jeder Bereich besitzt eine eigene Git-Verbindung und eine eigene MD-Dokumentation.
- Development-Änderungen werden auf Bereichsbranches bearbeitet und anschließend in den jeweiligen Release-Prozess übernommen.
- `production/`, `lama-bauwesen/wp-content/themes/lamaOS/` und alle Integrationsausgaben erhalten keine Git-Remotes, Branches, Hooks oder Arbeitsstände.
- Production-Dateien werden nicht manuell bearbeitet. Sie entstehen durch Build und enthalten `DOKUMENTATION.md`, `LOGIK.md` und `MANIFEST.json`.
- Bei jeder Änderung werden die eigene MD-Datei des Bereichs und die übergeordnete Masterdokumentation automatisch als aktuelle Clean-Version aktualisiert.
- Clean-Versionen enthalten keine alten Zustände, Diff-Abschnitte oder veralteten Verweise. Die Historie liegt in Git.
- Die Root-OS-Masterdokumentation verlinkt die MD-Dateien aller Bereiche; jede Bereichsdokumentation verlinkt zurück zur jeweiligen Masterdokumentation.
- Der Dokumentations-Prompt eines Bereichs muss alle MD-Dateien seines eigenen Bereichs berücksichtigen.

### 4.3 Eigenständige SCSS-/JS-Systeme

Jeder UI-Bereich besitzt in `development/` eigene Ordner `scss/` und `js/`:

- Lama OS Web
- Lama OS Portal
- Customizer
- Customization Settings Lama OS
- Root OS Komposition
- Infinity Matrix
- Customization Settings Root OS
- Root Control
- Server Monitor
- Visual Master
- Git Cockpit
- System Radar
- Sprachenprüfung

Die Builds werden bereichsweise ausgeführt:

1. SCSS des Bereichs kompilieren.
2. JS/TypeScript des Bereichs bündeln und transpilieren.
3. Customizer und Customization Settings des Bereichs einbinden.
4. Produktionsassets mit Version und Hash erzeugen.
5. Abhängigkeiten und Berechtigungen testen.
6. Nur die betroffenen Production-Bereiche aktualisieren.

Gemeinsame Verträge in `shared/` dürfen verwendet werden; vollständige SCSS-/JS-Oberflächenlogik darf nicht dupliziert werden.

## 5. Quellen- und Verbindungsmatrix

Die folgenden Bestandsbezüge stammen aus den bereitgestellten Dokumenten. Ihre tatsächliche Ordnerexistenz und Struktur müssen im Code-Audit bestätigt werden.

| Quelle oder Bereich | Direkter Bezug | Verbindungslogik |
|---|---|---|
| Hochgeladener Ebene-0-Prompt | Ziel: `Root OS/00_ROOT_OS_GERUEST_PROMPT.md` | Definiert die oberste Root-OS-Struktur und Prompt-Governance |
| Referenz-HTML | Ziel: `Root OS/reference/lama_infinity_matrix_root_os_bauspektren_switcher.html` | Liefert visuelle und interaktive Referenz für Shell, Switcher, Navigation und Design |
| Diese Architekturspezifikation | Ziel: `Root OS/infinity-matrix-root-os-architektur.md` | Wird von `ROOT_OS_DOKUMENTATION.md` verlinkt und trennt Lama OS und Root OS |
| `Lama-Bauwesen-WP` / Lama OS | `Lama OS/development/web/` → `Lama OS/production/web/` → `lama-bauwesen/wp-content/themes/lamaOS/` | WordPress- und Website-Integration bleibt vollständig unter `Projects/Lama-Bauwesen-WP/` |
| `LAMA-OS-THEME-DEV` | `Lama OS/development/customizer/` und `Lama OS/development/customization-settings/` | Liefert Theme, Tokens und Customizer-Logik an Lama OS |
| `lama-portal-module` | `Lama OS/development/portal/` und Server-APIs | Stellt Portal- und Mandantendienste bereit; Production in `Lama OS/production/portal/` |
| Infinity Matrix / bestehender Fach- und Rechenkern | `Root OS/development/infinity-matrix-workspace/infinity-matrix/` | Wird über typisierte Adapter und API-Verträge eingebunden; Production im Root-OS-Bereich |
| `lama-lbpr-visual-master` | Root OS `root-control/visual-master/` und `core/` für Shell-Mount | Stellt Visualisierungen on-demand bereit und verwendet die gemeinsame Shell |
| `lama-server-monitor` | Root OS `root-control/server-monitor/` und Lama-OS-Server | Liefert Metriken und Health-Status; nur im Operations-Kontext |
| `lama-system-radar` | Root OS `root-control/system-radar/` und Lama-OS-Server | Liefert Alarme und Signale mit rollenspezifischer Freigabe |
| `lama-git-cockpit` | Root OS `root-control/git-cockpit/` und serverseitige Git-/Build-Dienste | Zeigt Änderungs- und Build-Status; nur für berechtigte Betriebsbenutzer |
| Sprachen- und Stackprüfung | Root OS `root-control/language-audit/` | Prüft fehlende Stack-Sprachen und gegebenenfalls fehlende Übersetzungsdateien |
| `LAMA-SQL-SERVERS` | `Lama OS/development/server/sql/` | Datenzugriff ausschließlich serverseitig; keine direkte Datenbankverbindung aus Clients |
| Server-APIs und Rechenkern | `Lama OS/development/server/php/` und `Lama OS/development/server/python/` | Stellen Authentifizierung, Fachservices und Berechnungen über kontrollierte Verträge bereit |
| Bisheriger Serverbereich in der bisherigen Projects-Hierarchie | Bestehende Quelle; neue logische Anbindung unter `Lama OS/development/server/` | Keine separate neue Serverwurzel oberhalb der Projektwurzel |
| Desktop- und Mobile-Clients | Root-OS Production und Lama-OS-APIs | Verwenden dieselben Bereichsproduktionsobjekte und Server-Verträge |

### 5.1 Visuelle und funktionale Einheitlichkeit

- Alle Bereiche verwenden gemeinsame Design-Tokens aus den jeweiligen Customization-Settings-Bereichen.
- Root OS, Portal und Root Control verwenden dieselben Shell-, Navigation-, RBAC- und Mount-Muster.
- Bereichsspezifische SCSS-/JS-Systeme werden unabhängig kompiliert, müssen aber dasselbe visuelle Grundraster und dieselben Interaktionsregeln verwenden.
- Server Monitor, Visual Master, Git Cockpit, System Radar und Sprachenprüfung werden als Root-Control-Bereiche in die Root-OS-Oberfläche eingebunden.
- Vollbild zeigt nur den Inhalt des ausgewählten Moduls. Die Code-Ansicht bleibt ein separater, berechtigter Entwicklermodus.
- Sichtbare Bezeichnungen der Überwachung können individuell gewählt werden; technische Quellennamen bleiben in Dokumentation und Schnittstellen nachvollziehbar.
- Produktionsdokumentation beschreibt für jeden Bereich visuelle Hierarchie, Navigation, Datenfluss, RBAC und Build-Logik.

### 5.2 Lama OSX / Lama OS 2.0 – Customizer-Kontext und Sicherungskonzept

**Status:** Zielinformation und Anforderungsbeschreibung. Es ist keine bereits erfolgte Kopie oder Implementierung.

#### Customizer- und Kontextlogik

- Der aktive Lama-OS-/WordPress-Kontext wird erkannt: Dashboard, Seite, Content-Bereich, Sidebar und konkretes Feld.
- Sofern eine zugeordnete Customizer-Funktion existiert, ist ein direkter Sprung zum passenden WordPress-Customizer-Control möglich.
- Ein Rechtsklick-Kontextmenü kann verknüpfte Funktionen wie die Anpassung der Menüleiste anbieten. Es werden nur tatsächlich registrierte Funktionen für den jeweiligen Kontext angeboten.
- Dieselbe Kontextlogik ist für Root OS, Portal, Sidebar und Content-Ansichten sowie für Vorwärts- und Rückwärtsnavigation vorgesehen.
- Im WordPress geänderte Einstellungen bleiben der aktive, persistente Stand und werden von Lama OS und Root OS verwendet.
- Laufende Vorschauen verwenden CSS-Variablen. SCSS-Standardwerte werden über einen kontrollierten Build-/Settings-Prozess beim Speichern oder Deployment aktualisiert, nicht durch eine unkontrollierte SCSS-Neukompilierung im Browser.
- Geschützte Inhalte werden ohne gültige Anmeldung nicht geladen oder angezeigt.

#### Lama OSX / Lama OS 2.0 und Pfadverbindung

- `Lama OSX` ist der temporäre Integrationsname für eine Kopie von Lama OS. Der vorgesehene Zielpfad ist `Projects/Lama-Bauwesen-WP/lama-bauwesen/wp-content/themes/lamaOSX/`.
- `Lama OS 2.0` ist die später validierte Zielgeneration mit der neuen Struktur. Der Name kann nach erfolgreicher Validierung angepasst werden.
- Das bestehende Lama OS bleibt bis zur erfolgreich getesteten Integration unverändert.
- Das tatsächliche Kopieren, die Pfadanlage und die Umbenennung sind durch diese Dokumentation nicht ausgeführt, da die Theme-Quellen im Repository nicht vorliegen.

#### Sicherungskonzept

- Vor Beginn wird der letzte stabile Lama-OS-Stand als fester Git-Referenzpunkt geführt.
- Ab diesem Punkt werden Lama OS 2.0 und alle Verbindungen einheitlich mit der neuen Struktur entwickelt.
- Es werden keine zusätzlichen Zwischensicherungskopien angelegt. Geführt werden nur die letzte stabile Referenz und die normale Git-Historie.
- Obsolete lokale Sicherungskopien können nach erfolgreicher Verifizierung und separater Freigabe entfernt werden. Remote-Branches, Tags und die Git-Historie werden durch diese Spezifikation nicht gelöscht.
- Ab der Validierung gilt die verbesserte Lama-OS-2.0-Struktur als neuer Standard.

## 6. Bestandslogik, die nicht verloren geht

Die folgenden Punkte sind aus den Ausgangsdokumenten übernommene Anforderungen. Ihre technische Umsetzung und der tatsächliche Bestandsstand sind im Code-Audit zu prüfen.

- Die beschriebene WordPress-Customizer-Live-Bridge und die Runtime-Umschaltung zwischen WP- und Standalone-Modus bleiben über Adapter erhalten. Einstellungen werden über einen versionierten Settings-Dienst mit klarer Quelle und Konfliktregel geführt, nicht durch unkontrolliertes doppeltes Schreiben.
- Autoritative, GoBD-relevante kaufmännische Berechnungen bleiben deterministisch mit `Decimal`/BCMath im Calculation Kernel, einschließlich `calc_hash` und unveränderlichem `lineage_id` als UUIDv7. Browser-Berechnungen sind nur Vorschau.
- Der zentrale Schnittstellen-Bus mit `LamaApiGateway`, `LamaAuthGuard`, `MatrixBridgeService` und `LamaDbPool` wird über Server-Verträge angebunden.
- Die genannten Fachmodule M01–M19, vier Zonen, acht SQL-Domänen, 38 gemeinsamen Schlüssel, DIN 276, HOAI LP 1–9 und Stage-Gates bleiben als Domänen-, RBAC- und Audit-Anforderungen erhalten. Technische Quell-IDs sind nicht sichtbar; sichtbare Namen folgen dem kanonischen Register.
- Eine Zerlegung der vier Monolithen erfolgt nur hinter abwärtskompatiblen Re-Export-Fassaden. Es erfolgt keine Löschung oder inkompatible Änderung bestehender Dateien, Engines, Tabellen oder Routen.
- Die genannten Performance-Maßnahmen wie Route-Chunks, Dynamic Imports, Critical CSS, Web Worker, Virtual Scrolling, Prefetching und Caching beziehungsweise OPcache bleiben über Build- und Server-Adapter bestehen und werden gemessen.
- Die genannten SQL-Endpunkte MariaDB `:3306`, MySQL-Mirror `:3308`, PostgreSQL `:5432` und MySQL-Archiv `:3309` werden als zu prüfende Integrationsziele geführt. Ihre Existenz als laufende Services ist nicht bestätigt.

## 7. Modul-Zusammenführung und Portal-Integration

### 7.1 Wo die Module zusammengeführt werden

Die Modulzusammenführung erfolgt an drei klar getrennten Stellen:

1. **Bereichsmanifeste:** Jeder Bereich registriert seine Module in einem eigenen Manifest im Development-Bereich.
2. **Root-OS-Registry:** `Root OS/registry/masterReiterRegistry.*` aggregiert die autorisierten Modulreferenzen für Master-Reiter, Unterreiter und Spektren.
3. **Lama-OS-Portal:** `Lama OS/development/portal/` stellt Mandanten- und Benutzeransichten mit Mount-Slots für autorisierte Root-OS-Module bereit.

Es erfolgt keine Duplizierung der Modulquellen in Lama OS und Root OS.

### 7.2 Durchgängiger Modulfluss

```text
Root OS Development
Infinity Matrix Module und Root-OS-Komposition
        │ bereichsweiser Build
Root OS Production
Infinity Matrix Bundles und Registry
        │ autorisierte Modulbereitstellung über APIs
Lama OS Server
PHP, Python, SQL, Identität und RBAC
        │ freigegebene Module und Daten für Benutzer/Mandant
Lama OS Production
Web, Portal, Customizer und Customization Settings
        │ Mount in Portal-Slots
Registrierte Person mit zugeteilten Rechten
```

### 7.3 Portal-Regeln

- Das Portal liegt in `Lama OS/development/portal/` und `Lama OS/production/portal/`.
- Root OS liefert fachliche Module und Registry-Referenzen; Lama OS stellt die Portalansicht bereit.
- Die Server-RBAC prüft Benutzer, Mandant, Projekt, Spektrum und Modulrechte bei jeder geschützten Anfrage.
- Ein Mandant sieht nur Module, die für den eigenen Mandanten und die zugeteilte Rolle freigegeben sind.
- Das Portal verwendet eigene SCSS-/JS-Systeme und eigene Production-Assets.
- Root-OS-Module werden im Portal über Mount-Slots geladen, nicht durch Kopieren der Modulquellen.
- Ohne gültige Online-Session werden keine geschützten Module oder Daten geladen.

## 8. Master-Reiter, Spektren und fachliche Domänen

### 8.1 Kontexthierarchie

```text
Root OS
└── Bauspektrum (10 Slots)
    └── Master-Reiter (6 fachliche Bereiche)
        └── Unterreiter / Projekt-Reiter
            └── Modul-Slot mit View- und Input-Zone
```

Die vier internen Domänen werden zusätzlich im Modulregister verwendet, sind aber keine zusätzliche Navigationsebene.

### 8.2 Master-Reiter

Der Ebene-0-Prompt definiert folgende Master-Reiter und Unterreiter innerhalb der Root OS Shell:

| Bereich | Tab-ID | RBAC-Key | Unterreiter-Slots |
|---|---|---|---|
| Root OS übergeordnet | `__root_os__` | — | Übersicht; Bauspektren-Switcher (10 Spektren); Technischer Bereich; Mandanten & Gesellschaften; Freigaben & Regelwerk (`gov-matrix`); Status-Tags |
| Projekt-Arbeitsumfeld | `proj-workspace` | `mod-workspace` | Struktur & Zonen; LV-Controlling; PCS-Controlling; Rückwärtskalkulation; Ausschreibung & Vergabe; Lifecycle-Vergleich; Baustelleneinrichtung; Abrechnung |
| Bankgeschäfte & Finanzen | `root-banking` | `mod-banking` | Übersicht; Umsätze; EÜR & Bilanz; Budgets; Verträge; Überweisung |
| Steuern & ELSTER | `root-tax` | `mod-tax` | ELSTER-Brücke; Privat → Betrieb; Steuerspar-Automik; Personal & Angestellte; Fristen & Kalender |
| Kommunikation & Termine | `root-comms` | `mod-comms` | Posteingang; VOB-Vorgänge; Kalender & Fixtermine; Projekt-Matrix; Protokolle; Gesendet & Entwürfe |
| Lean | `root-lean` | `mod-lean` | Pull-Planung; Live-Gantt; BE-Gantt; Isolations-Modus; Netzplan; Bauphysik; VOB/B Claims; Merge-Center; Controlling/EVM; Audit & Regelwerk |
| Mentoring | `root-mentoring` | `mod-mentoring` | Cockpit Aktiv & Passiv; Aktives Mentoring; Passives Komplettsystem; Steuergestaltung & Varianten-Labor; Projekt-Integration; Wissens-Architektur; Umsetzungs-Roadmap & Compliance |

Die Root OS Shell ist die übergeordnete Orchestrierung und kein zusätzlicher sichtbarer Fachreiter. Die Unterreiter, Toolbar-Aktionen, Sidebar-Bäume und Farbkontexte werden deklarativ im `masterReiterRegistry` geführt.

### 8.3 Bauspektren-Switcher

Der Switcher enthält zehn Spektren als Routing- und Darstellungs-Slots. Ihre exakten Bezeichnungen, Farben und Interaktionen müssen mit der Referenz-HTML abgeglichen werden. Da diese HTML-Datei in der aktuellen Sitzung nicht bereitgestellt wurde, werden keine Spektrennamen erfunden.

### 8.4 Interne fachliche Domänen

Für den Modul-Katalog werden vier interne Domänen verwendet:

- Planung
- Ausführung
- Finanzen
- Governance

Diese Domänen gruppieren fachliche Module und ersetzen nicht die sechs Master-Reiter oder die zehn Spektren.

## 9. Kanonisches Modulregister

Jedes Modul hat eine einzige kanonische ID und einen eindeutigen Eintrag im kanonischen Modulregister. Bereichsmanifeste referenzieren diesen Eintrag, ohne Modulquellen zu duplizieren. Das Register ist die einzige Quelle für sichtbare Modulzuordnung und Ladelogik.

### 9.1 Benennung

- **Sichtbarer Name:** fachlich und verständlich, nach Aufgabe oder Inhalt.
- **Kanonische ID:** `infinity.<domäne>.<feature>`.
- **Domänen:** `planning`, `execution`, `finance`, `governance`.
- **Interne IDs:** werden nur für Verknüpfungen verwendet und sind nicht sichtbar.
- **Keine numerischen Modulnamen:** Numerische Kürzel werden nicht als Produkt- oder Modulbezeichnungen verwendet.

### 9.2 Felder eines Modul-Eintrags

| Feld | Bedeutung |
|---|---|
| `id` | Eindeutige kanonische Modul-ID |
| `displayName` | Sichtbarer, fachlicher Name |
| `domain` | Planung, Ausführung, Finanzen oder Governance |
| `sourceArea` | Herkunft aus Lama OS oder Root OS |
| `masterTab` | Zugehöriger der sechs Master-Reiter |
| `spectrum` | Zugehöriges Spektrum im Switcher |
| `entry` | Technischer Einstiegspunkt des Moduls |
| `styles` | Zugehörige SCSS-/CSS-Dateien |
| `dependencies` | Benötigte andere Module und Services |
| `permissions` | Erforderliche Rollen, Mandant, Projekt und Spektrum |
| `portal` | `true`, wenn das Modul im Benutzer- oder Mandantenportal erscheinen soll |
| `access` | `protected` für alle fachlichen Module; keine öffentliche Demo-Ausnahme im Standardbetrieb |
| `onlineOnly` | `true` für geschützte Module |
| `loadMode` | aktiv, passiv, on-demand oder deaktiviert |
| `views` | Inhalt, Vollbild und optional Code-Ansicht |
| `source` | Technische Herkunft für Integration und Tests |
| `build` | Zugehöriges Produktionsziel |

## 10. Ladelogik, View-/Input- und Navigationslogik

### 10.1 Ladezustände

| Zustand | Bedeutung |
|---|---|
| **aktiv** | Für die aktuelle Route und Berechtigung erforderlich; wird geladen und ausgeführt |
| **passiv** | Im Register vorhanden, aber nicht für die aktuelle Ansicht erforderlich; kein Code wird ausgeführt |
| **on-demand** | Wird durch Auswahl des Moduls oder einer Ansicht nachgeladen |
| **deaktiviert** | Für Rolle, Route, Mandant oder Spektrum nicht verfügbar |

### 10.2 Startsequenz Root OS

```text
Root OS Shell starten
    │
    ├── Shell und Routing laden
    ├── Ebene-0-Register und nicht sensible Metadaten laden
    ├── Online-Session und RBAC-Kontext prüfen
    ├── Mandant, Projekt und aktives Spektrum bestimmen
    ├── Customization Settings laden
    ├── aktive Module und Abhängigkeiten on-demand laden
    ├── View- und Input-Slots mounten
    └── Root Control nicht in öffentlichen Ansichten laden
```

### 10.3 Startsequenz Lama-OS-Portal

```text
Lama-OS-Portal starten
    │
    ├── Benutzer und Mandant vom Server bestimmen
    ├── RBAC und Spektrum prüfen
    ├── autorisierte Root-OS-Registry abfragen
    ├── freigegebene Module on-demand laden
    ├── Portal-Slots mit View und Input mounten
    └── keine geschützten Inhalte ohne gültige Session laden
```

### 10.4 Interaktive Verträge

- Sidebar, `ToolbarMiddle`, Mount-Slot und Pfadleiste verwenden denselben aktiven Kontext.
- View und Input sind getrennte Mount-Zonen; Fachmodule erhalten keine eigenen Shell-Kopien.
- Zurück-/Vorwärts-Navigation und Cross-Nav-Sprünge werden im History-Stack geführt und vor Ausführung mit RBAC geprüft.
- Clientseitige RBAC-Prüfungen steuern nur die Navigation. Die verbindliche Autorisierung erfolgt serverseitig bei jeder geschützten Anfrage.
- Vollbild zeigt nur den vollständigen Inhalt des ausgewählten Moduls und seine notwendigen Daten; andere Module werden nicht geladen.
- Die Code-Ansicht ist ein separater, berechtigter Entwicklermodus und darf keine Geheimnisse, beliebigen Serverdateien oder unberechtigten Code-Ausführungen offenlegen.

### 10.5 RBAC- und Spektrum-Isolation

- Gesperrte Master-Reiter, Unterbereiche und Spektren werden für nicht berechtigte Rollen vollständig ausgeblendet; zugehörige Cross-Nav-Sprünge werden blockiert.
- Innerhalb eines aktiven Spektrums sind für Nicht-Admins standardmäßig nur freigegebene projektbezogene und technische Bereiche sichtbar.
- Kaufmännische und firmeninterne Bereiche sind im Spektrum standardmäßig aus und erscheinen nur bei ausdrücklicher Admin-Freigabe.
- Die RBAC-Domänen für kaufmännische und firmeninterne Bereiche (`kaufm-geschaeftlich`, `kaufm-privat`, `mod-banking`, `mod-tax`, `mod-comms`) sowie für technische, projektbezogene und strategische Bereiche (`tech-projekte`, `tech-zuordnungen`, `tech-mandanten`, `mod-workspace`, `mod-lean`, `mod-mentoring`) werden im Registry und serverseitig durchgesetzt.

### 10.6 Performance-Anforderungen

- Selektives DOM-Patching statt Voll-Rerender bei Reiterwechseln.
- Lazy Mounting inaktiver Module und Unterreiter; inaktive Bereiche halten nur kompakten State.
- CSS Containment auf scrollbaren Containern und Animationen über `transform` und `opacity`.
- `requestAnimationFrame` für Hover-/Drag-Interaktionen und zentrale Event-Delegation mit passiven Scroll-/Wheel-/Touch-Listenern.
- Scroll-Position pro Kontext speichern und bei der Navigation wiederherstellen.
- Die im Prompt genannten Zielwerte von 60 fps beziehungsweise einem Frame-Budget unter 16 ms sind als Messziele zu testen, nicht als Garantie.

## 11. Programmiersprachen und plattformübergreifende Architektur

### 11.1 Empfohlene Sprach- und Stack-Aufteilung

| Bereich | Empfehlung |
|---|---|
| Root OS Shell, Modulregister, Navigation und gemeinsame Clients | **TypeScript** mit HTML/CSS/SCSS |
| Lama OS Web, Portal, Customizer und Customization Settings | **TypeScript/JavaScript** mit SCSS; PHP für WordPress-Integration |
| Vorhandene JavaScript-/MJS-Module | Über Adapter weiterverwenden; keine zwingende Umschreibung |
| Server-APIs, Authentifizierung, RBAC und WordPress-Integration | **PHP 8** |
| Vorhandene Rechen- und Fachengines | **Python** dort belassen, wo sie bereits existieren |
| Datenbanken und Migrationen | **SQL** |
| Desktop-native Hülle bei Tauri | **Rust** nur für die native Hülle, nicht für Fachlogik |
| Mobile native Plugins | Nur bei Bedarf; Fachmodule bleiben in TypeScript |
| Vorhandene Windows-Server-Skripte | **PowerShell** nur serverseitig und nach Audit |

**Empfehlung:** TypeScript ist die gemeinsame Anwendungssprache für Root OS und die plattformübergreifenden Clients. Lama OS verwendet seinen eigenen Web-/Portal-Stack. Vorhandene PHP-, Python- und SQL-Komponenten bleiben serverseitig unter Lama OS und werden über Verträge angebunden.

### 11.2 Plattform-Ziele

| Ziel | Empfohlene Technik | Gemeinsame Grundlage |
|---|---|---|
| Browser und `Lama-Bauwesen-WP` | Vorhandener Web-Stack über Lama OS und Root OS | Getrennte Production-Bereiche und Server-APIs |
| macOS | Tauri als native Desktop-Hülle; Bundle als `.app`/`.dmg` | TypeScript-Frontend und Server-APIs |
| Windows | Tauri als native Desktop-Hülle; Installer als `.exe` | TypeScript-Frontend und Server-APIs |
| Linux | Tauri als native Desktop-Hülle; Paketformate `.deb`, `.rpm` oder `.AppImage` je nach Build-Umgebung | TypeScript-Frontend und Server-APIs |
| Android | Capacitor als native Hülle | Derselbe TypeScript-Frontend-Code und dieselben APIs |
| iOS | Capacitor als native Hülle | Derselbe TypeScript-Frontend-Code und dieselben APIs |

Tauri und Capacitor sind Zielempfehlungen, keine in diesem Repository bereits vorhandenen Abhängigkeiten. Vor der Einführung wird der vorhandene Stack geprüft. Falls bereits Electron verwendet wird, kann Electron für Desktop die Alternative zu Tauri sein; es werden nicht ohne Audit mehrere Desktop-Stacks parallel eingeführt.

Module werden als TypeScript-Bundles, Manifeste und API-Adapter erzeugt. Android, iOS, macOS, Windows und Linux erhalten daraus ihre jeweiligen Paketformate; es werden nicht für jedes Modul separate native Anwendungen neu geschrieben.

### 11.3 Plattform-Verbindungsmodul

Das Root-OS-Plattform-Verbindungsmodul bündelt Shell, Registry, API-Client, Authentifizierungs-/RBAC-Adapter und Produktionsmanifeste als komplettes System. Es wird für Browser, macOS, Windows, Linux, Android und iOS aus denselben Bereichsproduktionsobjekten erzeugt. Die native Hülle bleibt plattformspezifisch; Fachlogik und Datenzugriff bleiben zentral über die Server-Verträge.

Das Modul wird im Bereich `Root OS/development/infinity-matrix-workspace/root-os/` mit der Git-Verbindung `root-os` und der MD-Datei `ROOT_OS_COMPOSITION_DOKUMENTATION.md` geführt. Seine Production liegt unter `Root OS/production/infinity-matrix-workspace/root-os/` ohne Git.

### 11.4 Sprachenprüfung

Der Bereich `language-audit` prüft:

- ob alle für die Module benötigten Programmiersprachen und Stack-Komponenten vorhanden sind,
- ob fehlende Übersetzungs- oder Sprachdateien vorhanden sind, sofern das System mehrsprachig ist,
- ob Builds, Module und Dokumentation vollständig auf dieselben Sprachen und Versionen verweisen.

Die Prüfung wird in Root Control sichtbar gemacht und in `LANGUAGE_AUDIT_DOKUMENTATION.md` beschrieben.

## 12. Online-Registrierung, Zugang und Offline-Verhalten

### 12.1 Serverseitige Zugangskontrolle

- Registrierung und Autorisierung laufen serverseitig über die Identitätsschnittstelle und den Lama-OS-Server, nicht innerhalb einer DMG- oder EXE-Datei.
- Die vorhandene Spezifikation sieht standardmäßig Registrierung nur auf Einladung und Projektzuweisung vor. Eine öffentliche Selbstregistrierung mit E-Mail-Verifizierung ist für den TradingView-ähnlichen Betrieb möglich, erfordert aber eine ausdrückliche Policy-Änderung.
- Ohne gültige Registrierung oder Anmeldung ist die App funktional gesperrt. Es werden keine fachlichen Module, Daten oder geschützten Inhalte geladen, zwischengespeichert oder angezeigt.
- Authentifizierung kann über einen vorhandenen Identity-Provider oder einen OIDC/OAuth2-kompatiblen Dienst erfolgen; die konkrete Implementierung hängt vom vorhandenen Backend ab.
- Server und APIs setzen Mandant, Projekt, Spektrum und RBAC durch. Clientseitige Ausblendungen sind nur Benutzeroberfläche und keine Sicherheitsgrenze.
- Zugriffstoken werden kurzlebig und sicher gespeichert, beispielsweise im Betriebssystem-Keychain oder Keystore. Keine Zugangsdaten oder sensiblen Tokens werden in DMG, EXE, Linux-Pakete, Android-/iOS-Pakete oder `localStorage` geschrieben.
- Nur nicht sensible UI-Präferenzen dürfen lokal persistiert werden. Identität, Sitzungen und Berechtigungen bleiben serverseitig maßgeblich.

### 12.2 Verhalten ohne Internet oder gültigen Zugang

```text
App oder Portal starten
    │
    ├── lokale Shell und Anmeldemaske anzeigen
    ├── Online-Session prüfen
    │   ├── keine Verbindung oder ungültige Session
    │   │   └── nur Anmeldemaske; kein aktiver Arbeitsbereich und keine Fachinhalte laden
    │   └── gültige Session
    │       ├── RBAC-Kontext vom Server holen
    │       ├── freigegebene Registry einblenden
    │       └── Module on-demand und über APIs laden
    └── keine direkte Datenbankverbindung aus der App
```

Die Installationsdatei kann lokal gestartet werden und ausschließlich eine Anmeldemaske anzeigen. Ohne gültige Registrierung oder Anmeldung gibt es keinen aktiven Arbeitsbereich und keine sichtbaren Fachinhalte. **Der geschützte Arbeitsbereich ist online-only: Ohne gültigen Online-Zugang werden keine geschützten Inhalte geladen und nicht aus einem lokalen Cache bereitgestellt.** Die App-Pakete enthalten keine geschützten Fachinhalte in DMG, EXE oder den Desktop-/Mobile-Paketen. Öffentliche Demo- oder Sandbox-Inhalte sind in dieser Zielarchitektur nicht vorgesehen.

## 13. Build und Auslieferung

Der Build-Prozess wird für jeden Bereich unabhängig ausgeführt:

1. TypeScript-/JavaScript-Quellen des Bereichs prüfen und transpilieren.
2. SCSS des Bereichs kompilieren.
3. Module des Bereichs nach Master-Reiter, Spektrum und Schicht bündeln.
4. JavaScript und CSS minifizieren und mit Hashes versionieren.
5. Laufzeit-Manifeste und Modulregister des Bereichs erzeugen.
6. Customizer und Customization Settings des Bereichs einbinden.
7. Die eigene MD-Datei des Bereichs als Clean-Version aktualisieren.
8. `DOKUMENTATION.md`, `LOGIK.md` und `MANIFEST.json` für den Produktionsbereich neu erzeugen.
9. Interaktions-, Berechtigungs- und Regressionstests ausführen.
10. Nur die Production-Ausgabe des betroffenen Bereichs ohne Git-Verbindung aktualisieren.
11. Web-Assets für Browser, Tauri und Capacitor bereitstellen.
12. Desktop- und Mobile-Pakete erst nach erfolgreicher Abnahme erzeugen.

Die Produktionsziele bleiben getrennt:

- Lama OS: `Lama OS/production/`
- Root OS: `Root OS/production/infinity-matrix-workspace/`
- WordPress-Integration: `lama-bauwesen/wp-content/themes/lamaOS/` ohne Git-Verbindung

Generierte Dateien werden nicht manuell verändert. Produktions- und Integrationsausgaben enthalten keine Git-Remotes, Branches oder Hooks. **Minified JavaScript (`*.min.js`) ist keine separate Programmiersprache „MinJS“.** Konkrete Build-Befehle werden erst nach Erkennen des vorhandenen Build-Systems festgelegt.

Änderungen an SCSS, JS oder Customization Settings lösen den Build des betroffenen Bereichs und aller abhängigen Portal- oder Root-OS-Bundles aus. Das Produktionsmanifest wird mit Settings-Version und Asset-Hash aktualisiert.

## 14. Prompt- und Dokumentationsverbindung

- Der Ebene-0-Prompt liegt als `Root OS/00_ROOT_OS_GERUEST_PROMPT.md` im Root-OS-Integrationswurzelverzeichnis.
- `Root OS/ROOT_OS_DOKUMENTATION.md` ist die übergeordnete Root-OS-Dokumentation und verlinkt diese Architekturspezifikation sowie die Detaildokumentation in `core/`, `registry/` und `slots/`.
- `Lama OS/LAMA_OS_DOKUMENTATION.md` ist die übergeordnete Lama-OS-Dokumentation und verlinkt Web, Portal, Customizer, Customization Settings und Server.
- Jeder Bereich besitzt eigene MD-Dateien; Detaildokumente liegen im eigenen Development-Bereich.
- Root Control und seine Unterbereiche Server Monitor, Visual Master, Git Cockpit, System Radar und Sprachenprüfung haben jeweils eigene MD-Dateien.
- Produktionsdokumentation wird als Clean-Version erzeugt und enthält keine Git-Verbindung.
- Detaildokumente erhalten ein hierarchisches Inhaltsverzeichnis mit Vorwärts-, Seitwärts- und Rückwärtslinks.
- Tiefere Prompts vertiefen die Struktur, ohne Ebene 0 zu widersprechen oder zu umgehen.
- Strukturelle Änderungen aktualisieren Detail- und Eltern-Dokumentation einschließlich Inhaltsverzeichnis und Links.
- Die Dokumentation wird als sauberer aktueller Stand geführt; die Historie liegt in Git.
- Die geforderte automatische Synchronisation der Dokumentation ist ein Umsetzungsauftrag und wird durch Tests und Prüfschritte verifiziert; sie wird durch dieses Dokument nicht als bereits vorhanden behauptet.

## 15. Integrationsreihenfolge

| Phase | Aufgabe | Abnahmekriterium |
|---|---|---|
| 0 | Bestandsaufnahme und Sicherung | Tatsächliche Projects-Pfade, Referenz-HTML, Git-Remotes, Build-System und Abhängigkeiten sind erfasst; Sicherung und Git-Hygiene sind vorhanden |
| 1 | Bereichstrennung | Lama OS und Root OS liegen unter `Projects/Lama-Bauwesen-WP/`; development und production sind getrennt; jeder Bereich hat eigene Git-/MD-Verbindungen |
| 2 | Ebene-0-Shell | `core/`, `registry/` und `slots/` sind implementiert; 0 % Fachinhalt, Fachmodule sind nur leere Mount-Slots |
| 3 | Verträge und Adapter | Bestehende Infinity-Matrix-, Lama-OS-, PHP-, Python- und SQL-Teile sowie die Customizer-Bridge sind über kontrollierte Schnittstellen erreichbar |
| 4 | Portal und Server | Lama-OS-Portal und Serveranbindung sind unter Lama OS verbunden; Mandanten- und Rollenfilter sind getestet |
| 5 | Root Control | Server Monitor, Visual Master, Git Cockpit, System Radar und Sprachenprüfung sind in Oberfläche und MD-Dokumentation enthalten |
| 6 | Master-Reiter und Spektren | Sechs Master-Reiter und zehn Spektren sind deklarativ verdrahtet; HTML-Parität ist nach Bereitstellung der Referenz geprüft |
| 7 | Ansichten und Build | Vollbild, Code-Ansicht, bereichsweise SCSS-/JS-Builds, Clean-Versionen und getrennte Produktionsoutputs ohne Git sind getestet |
| 8 | Zugang und Plattformen | Online-Registrierung, RBAC, Offline-Sperre sowie Web-, Desktop- und Mobile-Clients sind getestet |
| 9 | Betrieb und Abnahme | Root Control, Audit, Berechtigungen und Regressionstests sind grün |

Nach jeder Phase ist eine ausdrückliche Freigabe erforderlich, bevor die nächste Phase beginnt.

## 16. Abnahmekriterien

Die Zielarchitektur ist erst dann als umgesetzt zu betrachten, wenn:

- der Ebene-0-Prompt und die Referenz-HTML am kanonischen Root-OS-Integrationspfad liegen und verlinkt sind,
- Lama OS und Root OS eigene Development- und Production-Bereiche haben,
- alle neuen Zielordner liegen unter `Projects/Lama-Bauwesen-WP/`,
- development enthält bearbeitbare Quellen mit Git und MD; production und `lama-bauwesen/wp-content/themes/lamaOS/` enthalten ausschließlich Ausgaben ohne Git,
- jeder Produktionsbereich enthält `DOKUMENTATION.md`, `LOGIK.md` und `MANIFEST.json`,
- Lama-OS-Production wird automatisch in `lama-bauwesen/wp-content/themes/lamaOS/` deployiert, ohne doppelte Quellen,
- Root OS Production wird direkt und über das Portal aus denselben Bundles verwendet,
- projektbezogene Daten werden über APIs und Mandant-, Projekt- und Spektrum-Zuordnungen gespeichert und integriert,
- jeder Bereich besitzt eigene Git-Verbindung und eigene MD-Dateien als automatisch aktualisierte Clean-Version,
- Server Monitor, Visual Master, Git Cockpit, System Radar und Sprachenprüfung sind in Oberfläche und MD-Dokumentation enthalten,
- Root OS Shell, Root OS Backend und Lama OS eindeutig getrennt sind,
- alle tatsächlich vorhandenen Module im kanonischen Register erfasst sind,
- keine technischen Repository- oder Ordnernamen und keine numerischen Kürzel als sichtbare Modulnamen erscheinen,
- jeder UI-Bereich eigene SCSS-/JS-Quellen, Build-Ausgaben und MD-Dokumentation hat,
- die Git-Remotes der Bereiche im neuen Root-OS-Matrix-System dokumentiert sind,
- die gemeinsame Shell nur einmal in `core/` implementiert ist und `registry/` sowie `slots/` keine Shell-Kopien enthalten,
- aktive, passive und On-Demand-Module nachweisbar unterschiedlich behandelt werden,
- View und Input getrennt sind und Vollbild nur den Inhalt des ausgewählten Moduls zeigt,
- die Code-Ansicht berechtigt und sicher ist,
- SCSS und TypeScript bereichsweise reproduzierbar gebaut werden können und minifiziertes JavaScript interaktiv bleibt,
- Customizer und Customization Settings mit den Produktionsassets synchronisiert sind,
- das Lama-OS-Portal in Production enthalten ist und nur autorisierte Root-OS-Module für registrierte Personen und Mandanten zeigt,
- Datenbankzugriffe ausschließlich serverseitig unter Lama OS erfolgen,
- ohne gültige Registrierung oder Anmeldung kein aktiver Arbeitsbereich und keine Fachinhalte geladen oder lokal bereitgestellt werden,
- Web-, macOS-, Windows-, Linux-, Android- und iOS-Ziele dieselben Bereichsproduktionsobjekte und Server-Verträge verwenden,
- das Root-OS-Plattform-Verbindungsmodul für Browser, macOS, Windows, Linux, Android und iOS mit gemeinsamer Authentifizierungs-/RBAC-Logik bereitgestellt ist,
- Root Control getrennt von öffentlichen Fachansichten bleibt,
- die Dokumentationsverlinkung und Prompt-Hierarchie ohne Sackgassen funktionieren,
- Regressionstests keine Fehler zeigen.

## 17. Offene Eingaben und Annahmen

Folgende Punkte sind ausdrücklich offen und werden nicht als Tatsachen behauptet:

- Die referenzierte Datei `lama_infinity_matrix_root_os_bauspektren_switcher.html` wurde in dieser Sitzung nicht bereitgestellt. Visuelle Parität, genaue Spektrenbezeichnungen und interaktive Details müssen nach Bereitstellung geprüft werden.
- Im aktuellen Repository sind keine `Projects/`-Quelldateien vorhanden. Die genannten Projects-Pfade sind Ziel- und Integrationsbezüge; ihre tatsächliche Existenz und Struktur müssen im Code-Audit bestätigt werden.
- Der bereitgestellte Pfad `Projects/Lama-Bauwesen-WP/lama-bauwesen/wp-content/themes/lamaOS/` ist das verbindliche Integrationsziel; seine Existenz und Struktur im Repository müssen im Code-Audit bestätigt werden.
- Die Theme-Quellen für eine tatsächliche Kopie als `lamaOSX` oder `Lama OS 2.0` sind im Repository nicht vorhanden. Kopie, Pfadanlage und Löschung alter Sicherungen sind separate Umsetzungsschritte.
- Tauri und Capacitor sind Empfehlungen für die spätere Plattform-Auslieferung und keine bereits installierten Abhängigkeiten.
- Die Trennung zwischen Root OS Shell, Root OS Backend und Lama OS ist als konsistente Zielterminologie definiert und mit den vorhandenen Root-OS-, Lean- und Lama-OS-Spezifikationen abzustimmen.
- Die bestehende Regel „Registrierung nur auf Einladung“ bleibt die Standardannahme, bis eine andere Policy ausdrücklich beschlossen wird.
- Dieses Dokument erzeugt keine Apps, DMG-, EXE-, Linux-, Android- oder iOS-Pakete und ändert keine vorhandene Fachlogik.

## 18. Nächster sinnvoller Schritt

Der nächste Schritt ist eine code-basierte Bestandsaufnahme zusammen mit der Referenz-HTML und den Git-Remotes. Dabei werden die vorhandenen Lama-OS-, Portal-, Server- und Infinity-Matrix-Bereiche, ihre Einstiegspunkte, Abhängigkeiten, Sprachen und Build-Werkzeuge erfasst. Anschließend werden sie den definierten Bereichs-, Git-, Dokumentations- und Integrationspfaden zugeordnet. Erst danach kann die konkrete Implementierung beginnen.
