# Root OS und Lama OS – Entwicklung, Integration und Auslieferung

> **Status:** Zielarchitektur für Strukturierung und spätere Implementierung
>
> **Grundlage:** Hochgeladener Ebene-0-Prompt `antigravity-prompt-lama-bauwesen-wp-root-os-geruest.md`
>
> **Abgrenzung:** Dieses Dokument definiert Struktur, Schnittstellen und Auslieferung. Es behauptet keine bereits erfolgte Code-Integration und erzeugt keine Apps oder Programme.

## 1. Leitmodell

Diese Spezifikation verwendet ein durchgängiges Modell mit drei klar getrennten Ebenen:

1. **Eine Entwicklungsumgebung** mit eigenen Grundpfeilern, Gruppen, Logiken, Git-Verbindungen und MD-Dateien.
2. **Integration in WordPress und Root OS**, insbesondere über `wp-content/themes/` für Lama OS und über `Projects/Lama-Bauwesen-WP/Root OS/` für das neue Root-OS-System.
3. **Production-Ausgabe** mit getrennten Ergebnissen für Lama OS und Root OS. Produktionsordner erhalten keine Git-Verbindungen, aber generierte saubere hierarchische Dokumentation und Logik.

Root OS bleibt die übergeordnete fachliche Systemebene. Die Entwicklungsumgebung ist der technische Arbeitsbereich, in dem alle Bereiche gepflegt werden.

### 1.1 Verbindliche Grundregeln

- Es gibt nur eine Entwicklungsumgebung. Sie wird in eigenständige Grundpfeiler und Gruppen aufgeteilt.
- Jeder Bereich besitzt in der Entwicklungsumgebung eine eigene Git-Verbindung und eine eigene MD-Dokumentation.
- Änderungen aktualisieren Git und MD-Dateien des betroffenen Bereichs automatisch als **Clean-Version**.
- Eine Clean-Version beschreibt ausschließlich den aktuellen vollständigen Stand. Sie enthält keine alten Zustände, Diff-Abschnitte oder veralteten Verweise. Die Historie liegt in Git.
- Produktions- und Ausgabeordner erhalten keine Git-Remotes, Branches, Hooks oder Arbeitsstände.
- Jeder Produktionsbereich enthält generierte Dateien für hierarchische Beschreibung, Logik und Modul-/Asset-Zuordnung.
- Lama OS wird über `wp-content/themes/` in WordPress integriert.
- Root OS wird über `Projects/Lama-Bauwesen-WP/Root OS/` integriert.
- Server, Portal, Web, Customizer und Customizer Settings sind eigenständige Grundpfeiler.
- Server Monitor, Visual Master, Git Cockpit, System Radar und Sprachenprüfung sind eigenständige Bereiche unter Root Control.
- Alle Bereiche verwenden gemeinsame Design-Tokens und dieselben Interaktionsmuster, behalten aber eigene SCSS-/JS-Systeme.

### 1.2 Quellen und Vorrang

| Vorrang | Quelle | Verbindliche Aufgabe |
|---|---|---|
| 1 | Hochgeladener Ebene-0-Prompt `antigravity-prompt-lama-bauwesen-wp-root-os-geruest.md` | Root-OS-Systemverfassung, Integrationspfad, Shell-Grundstruktur, RBAC und Prompt-Hierarchie |
| 2 | Referenz-HTML `lama_infinity_matrix_root_os_bauspektren_switcher.html` | Visuelle und interaktive Referenz für das Gerüst der Root OS Shell |
| 3 | Diese Architekturspezifikation | Entwicklungsumgebung, Grundpfeiler, Git-/MD-Regeln, WordPress-Integration und Production-Ausgabe |
| 4 | Vorhandene Root-OS-, Lean-, Lama-OS- und Infinity-Matrix-Dokumente | Fachregeln, Onboarding, Audit, Rechenkern und Statuslogik über definierte Schnittstellen |

**Konfliktregel:** Der Ebene-0-Prompt ist die Verfassung für Root OS. Die Referenz-HTML ist die Referenz für visuelle und interaktive Details. Diese Spezifikation ergänzt beide, ohne die Verfassung zu ersetzen.

## 2. Begriffliche Klarstellung

| Begriff | Bedeutung |
|---|---|
| **Entwicklungsumgebung** | Ein gemeinsamer Arbeitsbereich mit allen Grundpfeilern und ihren eigenen Git-/MD-Verbindungen |
| **Grundpfeiler** | Eigenständige fachliche oder technische Gruppe wie Web, Portal, Customizer, Customizer Settings, Server, Root OS oder Root Control |
| **Integration** | Kontrollierte Verbindung zwischen Entwicklung, WordPress, Root OS und Server |
| **Production** | Generierte Ausgabe für Web, Portal, Customizer, Settings, Server-Deployment, Root OS und Root Control |
| **Clean-Version** | Aktueller vollständiger Dokumentationsstand ohne historische Alttexte oder veraltete Verweise |
| **Lama OS** | WordPress-/Website-Ebene mit Web, Portal, Customizer, Customizer Settings und Serveranbindung |
| **Root OS** | Neues Infinity-Matrix-System mit Shell, Registry, Slots, Modulen und Root Control |
| **Portal** | Benutzer- und Mandantenportal innerhalb von Lama OS; zeigt nur autorisierte Root-OS-Module |
| **Root Control** | Server Monitor, Visual Master, Git Cockpit, System Radar und Sprachenprüfung |

## 3. Eine Entwicklungsumgebung mit Grundpfeilern

Die im Gespräch genannte Entwicklungsumgebung `Projects/Lama OS-Film-Dev/` ist der vorgesehene Zielpfad. Die genaue Schreibweise und Existenz müssen im Audit bestätigt werden.

```text
Projects/Lama OS-Film-Dev/
├── lama-os/
│   ├── web/
│   │   ├── scss/
│   │   ├── js/
│   │   └── WEB_DOKUMENTATION.md
│   ├── portal/
│   │   ├── scss/
│   │   ├── js/
│   │   └── PORTAL_DOKUMENTATION.md
│   ├── customizer/
│   │   ├── scss/
│   │   ├── js/
│   │   └── CUSTOMIZER_DOKUMENTATION.md
│   ├── customizer-settings/
│   │   ├── scss/
│   │   ├── js/
│   │   └── CUSTOMIZER_SETTINGS_DOKUMENTATION.md
│   └── server/
│       ├── php/
│       ├── python/
│       ├── sql/
│       ├── runtime/
│       └── SERVER_DOKUMENTATION.md
├── root-os/
│   ├── 00_ROOT_OS_GERUEST_PROMPT.md
│   ├── ROOT_OS_DOKUMENTATION.md
│   ├── core/
│   │   ├── RootOsShell.*
│   │   ├── Shell-Controller
│   │   └── CORE_DOKUMENTATION.md
│   ├── registry/
│   │   ├── masterReiterRegistry.*
│   │   └── REGISTRY_DOKUMENTATION.md
│   ├── slots/
│   │   ├── ModuleSlot.*
│   │   └── SLOTS_DOKUMENTATION.md
│   ├── index.*
│   ├── infinity-matrix/
│   │   ├── scss/
│   │   ├── js/
│   │   └── INFINITY_MATRIX_DOKUMENTATION.md
│   ├── customization-settings/
│   │   ├── scss/
│   │   ├── js/
│   │   └── ROOT_OS_CUSTOMIZATION_SETTINGS_DOKUMENTATION.md
│   └── root-control/
│       ├── ROOT_CONTROL_DOKUMENTATION.md
│       ├── server-monitor/
│       │   ├── scss/
│       │   ├── js/
│       │   └── SERVER_MONITOR_DOKUMENTATION.md
│       ├── visual-master/
│       │   ├── scss/
│       │   ├── js/
│       │   └── VISUAL_MASTER_DOKUMENTATION.md
│       ├── git-cockpit/
│       │   ├── scss/
│       │   ├── js/
│       │   └── GIT_COCKPIT_DOKUMENTATION.md
│       ├── system-radar/
│       │   ├── scss/
│       │   ├── js/
│       │   └── SYSTEM_RADAR_DOKUMENTATION.md
│       └── language-audit/
│           ├── scss/
│           ├── js/
│           └── LANGUAGE_AUDIT_DOKUMENTATION.md
└── shared/
    ├── contracts/
    └── SHARED_DOKUMENTATION.md
```

### 3.1 Grundpfeiler und ihre Aufgabe

| Grundpfeiler | Aufgabe |
|---|---|
| **Web** | WordPress-/Website-Oberfläche und Theme-Quellen für `wp-content/themes/` |
| **Portal** | Benutzer- und Mandantenansichten mit autorisierten Root-OS-Modulen |
| **Customizer** | WordPress-Customizer-Logik und Customizer-Oberfläche |
| **Customizer Settings** | Getrennte Tokens, Theme-Einstellungen und Settings-Verwaltung |
| **Server** | PHP-, Python-, SQL- und Runtime-Komponenten für APIs, RBAC und Daten |
| **Root OS Shell** | Routing, Registry, Slots, Navigation und Mount-Punkte |
| **Infinity Matrix** | Fachliche Module und Rechenkern |
| **Root OS Customization Settings** | Root-OS-spezifische Design-Tokens und Einstellungen |
| **Root Control** | Überwachung, Modulvisualisierung, Git-/Build-Status, Signale und Vollständigkeitsprüfung |
| **Shared** | Nur gemeinsame Verträge und Typen, keine doppelte Oberflächenlogik |

Customizer und Customizer Settings sind zwei verschiedene Grundpfeiler. **Customization Settings** bezeichnet die Design-Tokens und Theme-Einstellungen; für Root OS existiert ein eigener Bereich `root-os/customization-settings/`.

## 4. Git- und MD-Verbindungen für jeden Bereich

Die folgenden Remote-Namen sind Zielbezeichnungen. Die tatsächlichen Repository-URLs werden aus dem Bestandsaudit übernommen und nicht erfunden.

| Bereich | Git-Verbindung in der Entwicklung | Eigenständige MD-Datei |
|---|---|---|
| Lama OS Web | `lama-os-web` | `lama-os/web/WEB_DOKUMENTATION.md` |
| Lama OS Portal | `lama-os-portal` | `lama-os/portal/PORTAL_DOKUMENTATION.md` |
| Customizer | `lama-os-customizer` | `lama-os/customizer/CUSTOMIZER_DOKUMENTATION.md` |
| Customizer Settings | `lama-os-customizer-settings` | `lama-os/customizer-settings/CUSTOMIZER_SETTINGS_DOKUMENTATION.md` |
| Server | `lama-os-server` | `lama-os/server/SERVER_DOKUMENTATION.md` |
| Root OS Shell | `root-os` | `root-os/ROOT_OS_DOKUMENTATION.md` sowie Core-, Registry- und Slot-Dokumente |
| Infinity Matrix | `infinity-matrix` | `root-os/infinity-matrix/INFINITY_MATRIX_DOKUMENTATION.md` |
| Root OS Customization Settings | `root-os-customization-settings` | `root-os/customization-settings/ROOT_OS_CUSTOMIZATION_SETTINGS_DOKUMENTATION.md` |
| Root Control | `root-control` | `root-os/root-control/ROOT_CONTROL_DOKUMENTATION.md` |
| Server Monitor | `server-monitor` | `root-os/root-control/server-monitor/SERVER_MONITOR_DOKUMENTATION.md` |
| Visual Master | `visual-master` | `root-os/root-control/visual-master/VISUAL_MASTER_DOKUMENTATION.md` |
| Git Cockpit | `git-cockpit` | `root-os/root-control/git-cockpit/GIT_COCKPIT_DOKUMENTATION.md` |
| System Radar | `system-radar` | `root-os/root-control/system-radar/SYSTEM_RADAR_DOKUMENTATION.md` |
| Sprachenprüfung | `language-audit` | `root-os/root-control/language-audit/LANGUAGE_AUDIT_DOKUMENTATION.md` |

### 4.1 Automatische Clean-Version-Aktualisierung

Bei einer Änderung in einem Bereich gilt:

1. Die Änderung wird im eigenen Git-Bereich des Bereichs erfasst.
2. Die eigene MD-Datei des Bereichs wird aktualisiert.
3. Das hierarchische Inhaltsverzeichnis und alle Links werden mitgeführt.
4. Die übergeordnete Masterdokumentation wird automatisch synchronisiert.
5. Die betroffene Produktionsdokumentation wird als Clean-Version neu erzeugt.
6. Abhängige Module, Portale und Bundles werden neu gebaut.
7. Die Git-Historie bleibt in der Entwicklungsumgebung nachvollziehbar.

**Wichtig:** Alle MD-Dateien werden als vollständige aktuelle Clean-Version geführt. Es gibt keine alten Versionstexte, Diff-Beschreibungen oder veralteten Verweise in den MD-Dateien.

## 5. Integration und Production ohne Git

Die folgende Matrix zeigt, wo jeder Bereich integriert wird und wo sein Ergebnis ausgegeben wird.

| Bereich | Integration oder Production-Ziel | Git in der Ausgabe | Enthaltene Ergebnisdateien |
|---|---|---|---|
| Lama OS Web | `Projects/Lama-Bauwesen-WP/wp-content/themes/<lama-os-theme>/` | Nein | Theme-Dateien, kompiliertes CSS, JS, `DOKUMENTATION.md`, `LOGIK.md`, `MANIFEST.json` |
| Lama OS Portal | `Projects/Lama-Bauwesen-WP/production/lama-os/portal/` | Nein | Portal-Assets, autorisierte Modul-Mounts, `DOKUMENTATION.md`, `LOGIK.md`, `MANIFEST.json` |
| Customizer | `Projects/Lama-Bauwesen-WP/wp-content/themes/<lama-os-theme>/customizer/` | Nein | Customizer-Logik und Assets, `DOKUMENTATION.md`, `LOGIK.md` |
| Customizer Settings | `Projects/Lama-Bauwesen-WP/wp-content/themes/<lama-os-theme>/customization-settings/` | Nein | Tokens, Settings, kompiliertes CSS/JS, `DOKUMENTATION.md`, `LOGIK.md` |
| Server | `Projects/Lama-Bauwesen-WP/production/server/deployment/` | Nein | Nur Deployment-Artefakte, Server-Dokumentation und Logik; keine öffentlichen Serverquellen |
| Root OS Shell | `Projects/Lama-Bauwesen-WP/Root OS/` | Nein in der Integrationsausgabe | Saubere Integrationskopie von Prompt, Dokumentation, `core/`, `registry/`, `slots/` und `index.*` |
| Infinity Matrix | `Projects/Lama-Bauwesen-WP/Root OS/production/infinity-matrix-workspace/infinity-matrix/` | Nein | Modul-Bundles, Manifeste, `DOKUMENTATION.md`, `LOGIK.md` |
| Root OS Customization Settings | `Projects/Lama-Bauwesen-WP/Root OS/production/infinity-matrix-workspace/customization-settings/` | Nein | Tokens, Settings, Assets, `DOKUMENTATION.md`, `LOGIK.md` |
| Root Control | `Projects/Lama-Bauwesen-WP/Root OS/production/infinity-matrix-workspace/root-control/` | Nein | Server Monitor, Visual Master, Git Cockpit, System Radar, Sprachenprüfung samt Dokumentation und Logik |
| Shared Verträge | `Projects/Lama-Bauwesen-WP/production/shared/contracts/` | Nein | Generierte Verträge und Types, `SHARED_DOKUMENTATION.md` |

**Wichtige Regeln:**

- Jeder Produktionsbereich erhält mindestens `DOKUMENTATION.md`, `LOGIK.md` und `MANIFEST.json`. Die Tabelle nennt die zusätzlichen bereichsspezifischen Dateien. Diese Dateien dienen der Nachverfolgung und Untersuchung, ohne Git in der Ausgabe zu erzeugen.
- Der Platzhalter `<lama-os-theme>` wird durch den tatsächlichen WordPress-Theme-Ordner im `wp-content/themes/`-Bereich ersetzt. Der konkrete Theme-Name wird im Audit bestätigt.
- Die Root-OS-Integrationsausgabe ist eine saubere Kopie der Entwicklung. Git bleibt ausschließlich in der Entwicklungsumgebung.
- Produktionsordner enthalten keine Git-Remotes, Branches, Hooks oder Arbeitsstände.
- Produktionsordner enthalten dennoch vollständige hierarchische Beschreibung und Logik über `DOKUMENTATION.md`, `LOGIK.md` und `MANIFEST.json`.
- Serverquellen werden nicht öffentlich ausgeliefert. Nur kontrollierte Deployment-Artefakte werden erzeugt.

## 6. Quellen- und Verbindungsmatrix

Die folgenden Bestandsbezüge stammen aus den bereitgestellten Dokumenten. Ihre tatsächliche Ordnerexistenz und Struktur müssen im Code-Audit bestätigt werden.

| Quelle oder Bereich | Entwicklungsumgebung | Integration oder Production |
|---|---|---|
| `Lama-Bauwesen-WP` / Lama OS | `lama-os/web/` | `wp-content/themes/<lama-os-theme>/` |
| Genannter Bestandsordner `Lama OS-Film-Dev` | Mögliche Entwicklungsumgebung; Pfad im Audit zu bestätigen | Keine separate Production-Wurzel |
| `LAMA-OS-THEME-DEV` | `lama-os/customizer/` und `lama-os/customizer-settings/` | WordPress-Theme und Settings-Ausgabe |
| `lama-portal-module` | `lama-os/portal/` und `lama-os/server/` | `production/lama-os/portal/` |
| Infinity Matrix / Fach- und Rechenkern | `root-os/infinity-matrix/` | `Root OS/production/infinity-matrix-workspace/infinity-matrix/` |
| `lama-lbpr-visual-master` | `root-os/root-control/visual-master/` | `Root OS/production/infinity-matrix-workspace/root-control/visual-master/` |
| `lama-server-monitor` | `root-os/root-control/server-monitor/` und `lama-os/server/` | Root-Control-Production und Server-Deployment |
| `lama-git-cockpit` | `root-os/root-control/git-cockpit/` | Root-Control-Production |
| `lama-system-radar` | `root-os/root-control/system-radar/` | Root-Control-Production |
| Sprachen- und Stackprüfung | `root-os/root-control/language-audit/` | Root-Control-Production |
| `LAMA-SQL-SERVERS` | `lama-os/server/sql/` | Server-Deployment, keine direkte Client-Datenbankverbindung |
| Server-APIs und Rechenkern | `lama-os/server/php/` und `lama-os/server/python/` | Kontrollierte APIs für Lama OS und Root OS |
| Bisheriger Serverbereich in der bisherigen Projects-Hierarchie | Neue logische Anbindung unter `lama-os/server/` | Keine separate neue Serverwurzel oberhalb der Projektwurzel |

## 7. Bestandslogik, die nicht verloren geht

Die folgenden Punkte sind aus den Ausgangsdokumenten übernommene Anforderungen. Ihre technische Umsetzung und der tatsächliche Bestandsstand sind im Code-Audit zu prüfen.

- Die beschriebene WordPress-Customizer-Live-Bridge und die Runtime-Umschaltung zwischen WP- und Standalone-Modus bleiben über Adapter erhalten. Einstellungen werden über einen versionierten Settings-Dienst mit klarer Quelle und Konfliktregel geführt.
- Autoritative, GoBD-relevante kaufmännische Berechnungen bleiben deterministisch mit `Decimal`/BCMath im Calculation Kernel, einschließlich `calc_hash` und unveränderlichem `lineage_id` als UUIDv7. Browser-Berechnungen sind nur Vorschau.
- Der zentrale Schnittstellen-Bus mit `LamaApiGateway`, `LamaAuthGuard`, `MatrixBridgeService` und `LamaDbPool` wird über Server-Verträge angebunden.
- Die genannten Fachmodule M01–M19, vier Zonen, acht SQL-Domänen, 38 gemeinsamen Schlüssel, DIN 276, HOAI LP 1–9 und Stage-Gates bleiben als Domänen-, RBAC- und Audit-Anforderungen erhalten. Technische Quell-IDs sind nicht sichtbar; sichtbare Namen folgen dem kanonischen Register.
- Eine Zerlegung der vier Monolithen erfolgt nur hinter abwärtskompatiblen Re-Export-Fassaden. Es erfolgt keine Löschung oder inkompatible Änderung bestehender Dateien, Engines, Tabellen oder Routen.
- Die genannten Performance-Maßnahmen wie Route-Chunks, Dynamic Imports, Critical CSS, Web Worker, Virtual Scrolling, Prefetching und Caching beziehungsweise OPcache bleiben über Build- und Server-Adapter bestehen und werden gemessen.
- Die genannten SQL-Endpunkte MariaDB `:3306`, MySQL-Mirror `:3308`, PostgreSQL `:5432` und MySQL-Archiv `:3309` werden als zu prüfende Integrationsziele geführt. Ihre Existenz als laufende Services ist nicht bestätigt.

## 8. Modul-Zusammenführung und Portal-Integration

### 8.1 Wo die Module zusammengeführt werden

Die Modulzusammenführung erfolgt an drei klar getrennten Stellen:

1. **Bereichsmanifeste:** Jeder Bereich registriert seine Module in einem eigenen Manifest in der Entwicklungsumgebung.
2. **Root-OS-Registry:** `root-os/registry/masterReiterRegistry.*` aggregiert die autorisierten Modulreferenzen für Master-Reiter, Unterreiter und Spektren.
3. **Lama-OS-Portal:** `lama-os/portal/` stellt Mandanten- und Benutzeransichten mit Mount-Slots für autorisierte Root-OS-Module bereit.

Es erfolgt keine Duplizierung der Modulquellen zwischen Lama OS und Root OS.

### 8.2 Durchgängiger Modulfluss

```text
Entwicklungsumgebung
Root OS und Infinity Matrix
        │ bereichsweiser Build
Root OS Production
Infinity Matrix Bundles und Registry
        │ autorisierte Modulbereitstellung über APIs
Lama OS Server
PHP, Python, SQL, Identität und RBAC
        │ freigegebene Module und Daten für Benutzer/Mandant
Lama OS Production
Web, Portal, Customizer und Customizer Settings
        │ Mount in Portal-Slots
Registrierte Person mit zugeteilten Rechten
```

### 8.3 Portal-Regeln

- Das Portal liegt in `lama-os/portal/` und `production/lama-os/portal/`.
- Root OS liefert fachliche Module und Registry-Referenzen; Lama OS stellt die Portalansicht bereit.
- Die Server-RBAC prüft Benutzer, Mandant, Projekt, Spektrum und Modulrechte bei jeder geschützten Anfrage.
- Ein Mandant sieht nur Module, die für den eigenen Mandanten und die zugeteilte Rolle freigegeben sind.
- Das Portal verwendet eigene SCSS-/JS-Systeme und eigene Production-Assets.
- Root-OS-Module werden im Portal über Mount-Slots geladen, nicht durch Kopieren der Modulquellen.
- Ohne gültige Online-Session werden keine geschützten Module oder Daten geladen.

## 9. Visuelle und funktionale Einheitlichkeit

- Alle Grundpfeiler verwenden dieselben Design-Tokens aus den jeweiligen Customization-Settings-Bereichen.
- Root OS, Portal und Root Control verwenden dieselben Shell-, Navigation-, RBAC- und Mount-Muster.
- Bereichsspezifische SCSS-/JS-Systeme werden unabhängig kompiliert, müssen aber dasselbe visuelle Grundraster und dieselben Interaktionsregeln verwenden.
- Server Monitor, Visual Master, Git Cockpit, System Radar und Sprachenprüfung werden als Root-Control-Bereiche in die Root-OS-Oberfläche eingebunden.
- Vollbild zeigt nur den Inhalt des ausgewählten Moduls. Die Code-Ansicht bleibt ein separater, berechtigter Entwicklermodus.
- Die sichtbaren Bezeichnungen der Überwachung können individuell gewählt werden; technische Quellennamen bleiben in Dokumentation und Schnittstellen nachvollziehbar.
- Produktionsdokumentation beschreibt für jeden Bereich visuelle Hierarchie, Navigation, Datenfluss, RBAC und Build-Logik.

## 10. Master-Reiter, Spektren und fachliche Domänen

### 10.1 Kontexthierarchie

```text
Root OS
└── Bauspektrum (10 Slots)
    └── Master-Reiter (6 fachliche Bereiche)
        └── Unterreiter / Projekt-Reiter
            └── Modul-Slot mit View- und Input-Zone
```

Die vier internen Domänen werden zusätzlich im Modulregister verwendet, sind aber keine zusätzliche Navigationsebene.

### 10.2 Master-Reiter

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

### 10.3 Bauspektren-Switcher

Der Switcher enthält zehn Spektren als Routing- und Darstellungs-Slots. Ihre exakten Bezeichnungen, Farben und Interaktionen müssen mit der Referenz-HTML abgeglichen werden. Da diese HTML-Datei in der aktuellen Sitzung nicht bereitgestellt wurde, werden keine Spektrennamen erfunden.

### 10.4 Interne fachliche Domänen

Für den Modul-Katalog werden vier interne Domänen verwendet:

- Planung
- Ausführung
- Finanzen
- Governance

Diese Domänen gruppieren fachliche Module und ersetzen nicht die sechs Master-Reiter oder die zehn Spektren.

## 11. Kanonisches Modulregister

Jedes Modul hat eine einzige kanonische ID und einen eindeutigen Eintrag im kanonischen Modulregister. Bereichsmanifeste referenzieren diesen Eintrag, ohne Modulquellen zu duplizieren. Das Register ist die einzige Quelle für sichtbare Modulzuordnung und Ladelogik.

### 11.1 Benennung

- **Sichtbarer Name:** fachlich und verständlich, nach Aufgabe oder Inhalt.
- **Kanonische ID:** `infinity.<domäne>.<feature>`.
- **Domänen:** `planning`, `execution`, `finance`, `governance`.
- **Interne IDs:** werden nur für Verknüpfungen verwendet und sind nicht sichtbar.
- **Keine numerischen Modulnamen:** Numerische Kürzel werden nicht als Produkt- oder Modulbezeichnungen verwendet.

### 11.2 Felder eines Modul-Eintrags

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
| `access` | `protected` als Standard oder `public-demo` als ausdrückliche Ausnahme |
| `onlineOnly` | `true` für geschützte Module |
| `loadMode` | aktiv, passiv, on-demand oder deaktiviert |
| `views` | Inhalt, Vollbild und optional Code-Ansicht |
| `source` | Technische Herkunft für Integration und Tests |
| `build` | Zugehöriges Produktionsziel |

## 12. Ladelogik, View-/Input- und Navigationslogik

### 12.1 Ladezustände

| Zustand | Bedeutung |
|---|---|
| **aktiv** | Für die aktuelle Route und Berechtigung erforderlich; wird geladen und ausgeführt |
| **passiv** | Im Register vorhanden, aber nicht für die aktuelle Ansicht erforderlich; kein Code wird ausgeführt |
| **on-demand** | Wird durch Auswahl des Moduls oder einer Ansicht nachgeladen |
| **deaktiviert** | Für Rolle, Route, Mandant oder Spektrum nicht verfügbar |

### 12.2 Startsequenz Root OS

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

### 12.3 Startsequenz Lama-OS-Portal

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

### 12.4 Interaktive Verträge

- Sidebar, `ToolbarMiddle`, Mount-Slot und Pfadleiste verwenden denselben aktiven Kontext.
- View und Input sind getrennte Mount-Zonen; Fachmodule erhalten keine eigenen Shell-Kopien.
- Zurück-/Vorwärts-Navigation und Cross-Nav-Sprünge werden im History-Stack geführt und vor Ausführung mit RBAC geprüft.
- Clientseitige RBAC-Prüfungen steuern nur die Navigation. Die verbindliche Autorisierung erfolgt serverseitig bei jeder geschützten Anfrage.
- Vollbild zeigt nur den vollständigen Inhalt des ausgewählten Moduls und seine notwendigen Daten; andere Module werden nicht geladen.
- Die Code-Ansicht ist ein separater, berechtigter Entwicklermodus und darf keine Geheimnisse, beliebigen Serverdateien oder unberechtigten Code-Ausführungen offenlegen.

### 12.5 RBAC- und Spektrum-Isolation

- Gesperrte Master-Reiter, Unterbereiche und Spektren werden für nicht berechtigte Rollen vollständig ausgeblendet; zugehörige Cross-Nav-Sprünge werden blockiert.
- Innerhalb eines aktiven Spektrums sind für Nicht-Admins standardmäßig nur freigegebene projektbezogene und technische Bereiche sichtbar.
- Kaufmännische und firmeninterne Bereiche sind im Spektrum standardmäßig aus und erscheinen nur bei ausdrücklicher Admin-Freigabe.
- Die RBAC-Domänen für kaufmännische und firmeninterne Bereiche (`kaufm-geschaeftlich`, `kaufm-privat`, `mod-banking`, `mod-tax`, `mod-comms`) sowie für technische, projektbezogene und strategische Bereiche (`tech-projekte`, `tech-zuordnungen`, `tech-mandanten`, `mod-workspace`, `mod-lean`, `mod-mentoring`) werden im Registry und serverseitig durchgesetzt.

### 12.6 Performance-Anforderungen

- Selektives DOM-Patching statt Voll-Rerender bei Reiterwechseln.
- Lazy Mounting inaktiver Module und Unterreiter; inaktive Bereiche halten nur kompakten State.
- CSS Containment auf scrollbaren Containern und Animationen über `transform` und `opacity`.
- `requestAnimationFrame` für Hover-/Drag-Interaktionen und zentrale Event-Delegation mit passiven Scroll-/Wheel-/Touch-Listenern.
- Scroll-Position pro Kontext speichern und bei der Navigation wiederherstellen.
- Die im Prompt genannten Zielwerte von 60 fps beziehungsweise einem Frame-Budget unter 16 ms sind als Messziele zu testen, nicht als Garantie.

## 13. Programmiersprachen und plattformübergreifende Architektur

### 13.1 Empfohlene Sprach- und Stack-Aufteilung

| Bereich | Empfehlung |
|---|---|
| Root OS Shell, Modulregister, Navigation und gemeinsame Clients | **TypeScript** mit HTML/CSS/SCSS |
| Lama OS Web, Portal, Customizer und Customizer Settings | **TypeScript/JavaScript** mit SCSS; PHP für WordPress-Integration |
| Vorhandene JavaScript-/MJS-Module | Über Adapter weiterverwenden; keine zwingende Umschreibung |
| Server-APIs, Authentifizierung, RBAC und WordPress-Integration | **PHP 8** |
| Vorhandene Rechen- und Fachengines | **Python** dort belassen, wo sie bereits existieren |
| Datenbanken und Migrationen | **SQL** |
| Desktop-native Hülle bei Tauri | **Rust** nur für die native Hülle, nicht für Fachlogik |
| Mobile native Plugins | Nur bei Bedarf; Fachmodule bleiben in TypeScript |
| Vorhandene Windows-Server-Skripte | **PowerShell** nur serverseitig und nach Audit |

**Empfehlung:** TypeScript ist die gemeinsame Anwendungssprache für Root OS und die plattformübergreifenden Clients. Lama OS verwendet seinen eigenen Web-/Portal-Stack. Vorhandene PHP-, Python- und SQL-Komponenten bleiben serverseitig unter Lama OS und werden über Verträge angebunden.

### 13.2 Plattform-Ziele

| Ziel | Empfohlene Technik | Gemeinsame Grundlage |
|---|---|---|
| Browser und `Lama-Bauwesen-WP` | Vorhandener Web-Stack über Lama OS und Root OS | Getrennte Production-Bereiche und Server-APIs |
| macOS | Tauri als native Desktop-Hülle; Bundle als `.app`/`.dmg` | TypeScript-Frontend und Server-APIs |
| Windows | Tauri als native Desktop-Hülle; Installer als `.exe` | TypeScript-Frontend und Server-APIs |
| Android | Capacitor als native Hülle | Derselbe TypeScript-Frontend-Code und dieselben APIs |
| iOS | Capacitor als native Hülle | Derselbe TypeScript-Frontend-Code und dieselben APIs |

Tauri und Capacitor sind Zielempfehlungen, keine in diesem Repository bereits vorhandenen Abhängigkeiten. Vor der Einführung wird der vorhandene Stack geprüft. Falls bereits Electron verwendet wird, kann Electron für Desktop die Alternative zu Tauri sein; es werden nicht ohne Audit mehrere Desktop-Stacks parallel eingeführt.

### 13.3 Sprachenprüfung

Der Bereich `language-audit` prüft:

- ob alle für die Module benötigten Programmiersprachen und Stack-Komponenten vorhanden sind,
- ob fehlende Übersetzungs- oder Sprachdateien vorhanden sind, sofern das System mehrsprachig ist,
- ob Builds, Module und Dokumentation vollständig auf dieselben Sprachen und Versionen verweisen.

Die Prüfung wird in Root Control sichtbar gemacht und in der Root-Control-Dokumentation beschrieben.

## 14. Online-Registrierung, Zugang und Offline-Verhalten

### 14.1 Serverseitige Zugangskontrolle

- Registrierung und Autorisierung laufen serverseitig über die Identitätsschnittstelle und den Lama-OS-Server, nicht innerhalb einer DMG- oder EXE-Datei.
- Die vorhandene Spezifikation sieht standardmäßig Registrierung nur auf Einladung und Projektzuweisung vor. Eine öffentliche Selbstregistrierung erfordert eine ausdrückliche Änderung dieser Policy.
- Authentifizierung kann über einen vorhandenen Identity-Provider oder einen OIDC/OAuth2-kompatiblen Dienst erfolgen; die konkrete Implementierung hängt vom vorhandenen Backend ab.
- Server und APIs setzen Mandant, Projekt, Spektrum und RBAC durch. Clientseitige Ausblendungen sind nur Benutzeroberfläche und keine Sicherheitsgrenze.
- Zugriffstoken werden kurzlebig und sicher gespeichert, beispielsweise im Betriebssystem-Keychain oder Keystore. Keine Zugangsdaten oder sensiblen Tokens werden in DMG, EXE, Android-/iOS-Pakete oder `localStorage` geschrieben.
- Nur nicht sensible UI-Präferenzen dürfen lokal persistiert werden. Identität, Sitzungen und Berechtigungen bleiben serverseitig maßgeblich.

### 14.2 Verhalten ohne Internet oder gültigen Zugang

```text
App oder Portal starten
    │
    ├── lokale Shell und Anmeldemaske anzeigen
    ├── Online-Session prüfen
    │   ├── keine Verbindung oder ungültige Session
    │   │   └── Sperrbildschirm; keine geschützten Module oder Daten laden
    │   └── gültige Session
    │       ├── RBAC-Kontext vom Server holen
    │       ├── freigegebene Registry einblenden
    │       └── Module on-demand und über APIs laden
    └── keine direkte Datenbankverbindung aus der App
```

Die Installationsdatei kann lokal gestartet werden und eine Anmeldemaske anzeigen. **Der geschützte Arbeitsbereich ist online-only: Ohne gültigen Online-Zugang werden keine geschützten Inhalte geladen und nicht aus einem lokalen Cache bereitgestellt.** Dadurch werden keine geschützten Fachinhalte in DMG oder EXE eingebettet. Öffentliche Demo- oder Sandbox-Inhalte können nur als ausdrücklich definierte Ausnahme offline verfügbar sein.

## 15. Build, Clean-Version und Auslieferung

Der Build-Prozess wird für jeden Bereich unabhängig ausgeführt:

1. Quellen des Bereichs in der Entwicklungsumgebung prüfen.
2. SCSS des Bereichs kompilieren.
3. JS/TypeScript des Bereichs bündeln und transpilieren.
4. Customizer und Customizer Settings des Bereichs einbinden.
5. JavaScript und CSS minifizieren und mit Hashes versionieren.
6. Laufzeit-Manifeste und Modulreferenzen des Bereichs erzeugen.
7. Die eigene MD-Datei des Bereichs als Clean-Version aktualisieren.
8. `DOKUMENTATION.md`, `LOGIK.md` und `MANIFEST.json` für den Produktionsbereich neu erzeugen.
9. Interaktions-, Berechtigungs- und Regressionstests ausführen.
10. Nur die Production-Ausgabe des betroffenen Bereichs aktualisieren.
11. Web-Assets für Browser, Tauri und Capacitor bereitstellen.
12. Desktop- und Mobile-Pakete erst nach erfolgreicher Abnahme erzeugen.

Die Produktionsziele bleiben getrennt:

- Lama OS Web, Portal, Customizer und Customizer Settings: jeweils eigene Ausgabe unter `Projects/Lama-Bauwesen-WP/`
- Root OS: `Projects/Lama-Bauwesen-WP/Root OS/production/infinity-matrix-workspace/`
- Server: `Projects/Lama-Bauwesen-WP/production/server/deployment/`

Generierte Dateien werden nicht manuell verändert. **Minified JavaScript (`*.min.js`) ist keine separate Programmiersprache „MinJS“.** Konkrete Build-Befehle werden erst nach Erkennen des vorhandenen Build-Systems festgelegt.

Änderungen an SCSS, JS, Customizer oder Customization Settings lösen den Build des betroffenen Bereichs und aller abhängigen Portal- oder Root-OS-Bundles aus. Das Produktionsmanifest wird mit Settings-Version und Asset-Hash aktualisiert.

## 16. Prompt- und Dokumentationsverbindung

- Der Ebene-0-Prompt liegt in der Entwicklungsumgebung als `root-os/00_ROOT_OS_GERUEST_PROMPT.md` und wird als saubere Integrationskopie nach `Projects/Lama-Bauwesen-WP/Root OS/00_ROOT_OS_GERUEST_PROMPT.md` übertragen.
- `root-os/ROOT_OS_DOKUMENTATION.md` ist die übergeordnete Root-OS-Dokumentation und verlinkt die Detaildokumentation in `core/`, `registry/` und `slots/`.
- `lama-os/web/WEB_DOKUMENTATION.md`, `lama-os/portal/PORTAL_DOKUMENTATION.md`, `lama-os/customizer/CUSTOMIZER_DOKUMENTATION.md`, `lama-os/customizer-settings/CUSTOMIZER_SETTINGS_DOKUMENTATION.md` und `lama-os/server/SERVER_DOKUMENTATION.md` sind eigenständige Lama-OS-Dokumente.
- Root Control und seine Unterbereiche haben jeweils eigene MD-Dateien und werden in die Root-OS-Masterdokumentation eingebunden.
- Detaildokumente erhalten ein hierarchisches Inhaltsverzeichnis mit Vorwärts-, Seitwärts- und Rückwärtslinks.
- Tiefere Prompts vertiefen die Struktur, ohne Ebene 0 zu widersprechen oder zu umgehen.
- Strukturelle Änderungen aktualisieren Detail- und Eltern-Dokumentation einschließlich Inhaltsverzeichnis und Links.
- Die Dokumentation wird als sauberer aktueller Stand geführt; die Historie liegt ausschließlich in den Git-Bereichen der Entwicklungsumgebung.
- Die geforderte automatische Synchronisation der Dokumentation ist ein Umsetzungsauftrag und wird durch Tests und Prüfschritte verifiziert; sie wird durch dieses Dokument nicht als bereits vorhanden behauptet.

## 17. Integrationsreihenfolge

| Phase | Aufgabe | Abnahmekriterium |
|---|---|---|
| 0 | Bestandsaufnahme und Sicherung | Entwicklungspfad, WordPress-Theme-Pfad, Referenz-HTML, Git-Remotes, Build-System und Abhängigkeiten sind erfasst |
| 1 | Eine Entwicklungsumgebung | Alle Grundpfeiler und ihre eigenen Git-/MD-Verbindungen sind definiert |
| 2 | Ebene-0-Shell | `core/`, `registry/` und `slots/` sind implementiert; 0 % Fachinhalt, Fachmodule sind nur leere Mount-Slots |
| 3 | Verträge und Adapter | Bestehende Infinity-Matrix-, Lama-OS-, PHP-, Python- und SQL-Teile sowie die Customizer-Bridge sind über kontrollierte Schnittstellen erreichbar |
| 4 | Portal und Server | Lama-OS-Portal und Serveranbindung sind verbunden; Mandanten- und Rollenfilter sind getestet |
| 5 | Root Control | Server Monitor, Visual Master, Git Cockpit, System Radar und Sprachenprüfung sind in der Oberfläche und Dokumentation enthalten |
| 6 | Master-Reiter und Spektren | Sechs Master-Reiter und zehn Spektren sind deklarativ verdrahtet; HTML-Parität ist nach Bereitstellung der Referenz geprüft |
| 7 | Ansichten und Build | Vollbild, Code-Ansicht, bereichsweise SCSS-/JS-Builds, Clean-Versionen und getrennte Produktionsoutputs sind getestet |
| 8 | Zugang und Plattformen | Online-Registrierung, RBAC, Offline-Sperre sowie Web-, Desktop- und Mobile-Clients sind getestet |
| 9 | Betrieb und Abnahme | Root Control, Audit, Berechtigungen und Regressionstests sind grün |

Nach jeder Phase ist eine ausdrückliche Freigabe erforderlich, bevor die nächste Phase beginnt.

## 18. Abnahmekriterien

Die Zielarchitektur ist erst dann als umgesetzt zu betrachten, wenn:

- es eine gemeinsame Entwicklungsumgebung mit eigenen Grundpfeilern gibt,
- Lama OS über `wp-content/themes/` integriert ist,
- Root OS über `Projects/Lama-Bauwesen-WP/Root OS/` integriert ist,
- jeder Bereich in der Entwicklung eigene Git-Verbindung und eigene MD-Dateien hat,
- MD-Dateien als aktuelle Clean-Versionen ohne historische Alttexte geführt werden,
- Produktions- und Ausgabeordner keine Git-Verbindungen enthalten,
- jeder Produktionsbereich hierarchische Dokumentation, Logik und ein Manifest enthält,
- Root OS Shell, Root OS Backend und Lama OS eindeutig getrennt sind,
- alle tatsächlich vorhandenen Module im kanonischen Register erfasst sind,
- keine technischen Repository- oder Ordnernamen und keine numerischen Kürzel als sichtbare Modulnamen erscheinen,
- jeder UI-Bereich eigene SCSS-/JS-Quellen und Build-Ausgaben hat,
- die gemeinsame Shell nur einmal in `core/` implementiert ist und `registry/` sowie `slots/` keine Shell-Kopien enthalten,
- aktive, passive und On-Demand-Module nachweisbar unterschiedlich behandelt werden,
- View und Input getrennt sind und Vollbild nur den Inhalt des ausgewählten Moduls zeigt,
- die Code-Ansicht berechtigt und sicher ist,
- SCSS und TypeScript bereichsweise reproduzierbar gebaut werden können und minifiziertes JavaScript interaktiv bleibt,
- Customizer und Customizer Settings mit den Produktionsassets synchronisiert sind,
- das Lama-OS-Portal in Production enthalten ist und nur autorisierte Root-OS-Module für registrierte Personen und Mandanten zeigt,
- Server Monitor, Visual Master, Git Cockpit, System Radar und Sprachenprüfung in Oberfläche und MD-Dokumentation enthalten sind,
- Datenbankzugriffe ausschließlich serverseitig unter Lama OS erfolgen,
- ohne gültige Online-Session keine geschützten Inhalte geladen oder lokal bereitgestellt werden,
- Web-, macOS-, Windows-, Android- und iOS-Ziele dieselben Bereichsproduktionsobjekte und Server-Verträge verwenden,
- Root Control getrennt von öffentlichen Fachansichten bleibt,
- die Dokumentationsverlinkung und Prompt-Hierarchie ohne Sackgassen funktionieren,
- Regressionstests keine Fehler zeigen.

## 19. Offene Eingaben und Annahmen

Folgende Punkte sind ausdrücklich offen und werden nicht als Tatsachen behauptet:

- Die referenzierte Datei `lama_infinity_matrix_root_os_bauspektren_switcher.html` wurde in dieser Sitzung nicht bereitgestellt. Visuelle Parität, genaue Spektrenbezeichnungen und interaktive Details müssen nach Bereitstellung geprüft werden.
- Im aktuellen Repository sind keine `Projects/`-Quelldateien vorhanden. Die genannten Projects-Pfade sind Ziel- und Integrationsbezüge; ihre tatsächliche Existenz und Struktur müssen im Code-Audit bestätigt werden.
- Der im Gespräch genannte Ordner `Lama OS-Film-Dev` ist als Entwicklungsumgebung vorgesehen, aber Schreibweise und Existenz müssen verifiziert werden.
- Der konkrete WordPress-Theme-Ordner unter `wp-content/themes/` muss im Audit bestätigt werden.
- Falls eine weitere ergänzende MD-Datei gemeint ist, die in dieser Nachricht nicht verlinkt wurde, muss sie noch bereitgestellt werden. Bis dahin bleibt der bereits hochgeladene Ebene-0-Prompt die Grundlage.
- Tauri und Capacitor sind Empfehlungen für die spätere Plattform-Auslieferung und keine bereits installierten Abhängigkeiten.
- Die Trennung zwischen Root OS Shell, Root OS Backend und Lama OS ist als konsistente Zielterminologie definiert und mit den vorhandenen Root-OS-, Lean- und Lama-OS-Spezifikationen abzustimmen.
- Die bestehende Regel „Registrierung nur auf Einladung“ bleibt die Standardannahme, bis eine andere Policy ausdrücklich beschlossen wird.
- Dieses Dokument erzeugt keine Apps, DMG-, EXE-, Android- oder iOS-Pakete und ändert keine vorhandene Fachlogik.

## 20. Nächster sinnvoller Schritt

Der nächste Schritt ist eine code-basierte Bestandsaufnahme zusammen mit der Referenz-HTML, dem WordPress-Theme-Pfad und den Git-Remotes. Dabei werden die vorhandenen Lama-OS-, Portal-, Server-, Root-OS- und Root-Control-Bereiche, ihre Einstiegspunkte, Abhängigkeiten, Sprachen und Build-Werkzeuge erfasst. Anschließend werden sie den definierten Grundpfeilern, Git-/MD-Verbindungen und Integrationspfaden zugeordnet. Erst danach kann die konkrete Implementierung beginnen.
