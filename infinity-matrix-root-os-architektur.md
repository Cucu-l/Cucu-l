# Root OS – Architektur-, Integrations- und Auslieferungsspezifikation

> **Status:** Zielarchitektur für Strukturierung und spätere Implementierung
>
> **Grundlage:** Hochgeladener Ebene-0-Prompt `antigravity-prompt-lama-bauwesen-wp-root-os-geruest.md`
>
> **Abgrenzung:** Dieses Dokument definiert Struktur, Schnittstellen und Auslieferungslogik. Es behauptet keine bereits erfolgte Code-Integration und erzeugt keine Apps oder Programme.

## 1. Ziel und leitende Entscheidungen

Diese Spezifikation verbindet die vorhandenen fachlichen und technischen Bauteile zu einer durchgängigen Struktur:

- Der Ebene-0-Prompt wird zuerst angewendet und definiert Systemverfassung, Integrationspfad und Shell-Grundstruktur.
- Diese Architekturspezifikation ergänzt die Struktur um Development-/Production-Trennung, Bestandsanbindungen, Build und plattformübergreifende Auslieferung.
- Root OS Shell stellt Routing, Modulregister, Navigation und Mount-Slots.
- Infinity Matrix enthält die fachlichen Module und Rechenkern-Anbindungen.
- Customization Settings enthält Design-Tokens und Einstellungen.
- Root Control enthält Überwachung, Signale, Git- und Build-Status.
- Server und Datenbanken bleiben serverseitig und werden nicht direkt aus Clients aufgerufen.
- Web, Desktop und mobile Apps verwenden dieselben fachlichen Verträge und Produktionsobjekte.

**Kernaussage:** Root OS Shell und die gemeinsamen Clients werden in TypeScript umgesetzt. PHP 8, Python und SQL bleiben serverseitig. Tauri ist das empfohlene Desktop-Ziel für macOS und Windows, Capacitor das empfohlene mobile Ziel für Android und iOS. Geschützte Inhalte werden nur mit gültiger Online-Session geladen.

### 1.1 Quellen und Vorrang

| Vorrang | Quelle | Verbindliche Aufgabe |
|---|---|---|
| 1 | Hochgeladener Ebene-0-Prompt `antigravity-prompt-lama-bauwesen-wp-root-os-geruest.md` | Systemverfassung, Integrationspfad, Shell-Grundstruktur, RBAC-Grundsätze und Prompt-Hierarchie |
| 2 | Referenz-HTML `lama_infinity_matrix_root_os_bauspektren_switcher.html` | Verbindliche Referenz für visuelle und interaktive Details des Shell-Gerüsts |
| 3 | Diese Architekturspezifikation | Ergänzt Development-/Production-Struktur, Bestandsanbindungen, Build und plattformübergreifende Auslieferung |
| 4 | Vorhandene Root-OS-, Lean- und Infinity-Matrix-Dokumente | Fachregeln, RBAC, Onboarding, Audit, Rechenkern und Statuslogik über definierte Schnittstellen |

**Konfliktregel:** Der Ebene-0-Prompt ist die Verfassung für Struktur und Systemregeln. Die Referenz-HTML ist die Referenz für visuelle und interaktive Details. Diese Spezifikation ergänzt, ohne die Verfassung zu ersetzen. Ein Widerspruch wird nicht stillschweigend aufgelöst, sondern als ausdrückliche Änderung der Ebene-0-Verfassung behandelt.

## 2. Begriffliche Klarstellung

Die Begriffe werden getrennt verwendet, damit Shell, Backend, Website und Fachmodule nicht vermischt werden:

| Begriff | Bedeutung in dieser Spezifikation |
|---|---|
| **Root OS** | Übergeordnete logische Systemebene aus Shell, Backend und Integrationen |
| **Root OS Shell** | Orchestrierung im Ordner `Projects/Lama-Bauwesen-WP/Root OS/`: Routing, Modulregister, Navigation, Mount-Slots und clientseitige Darstellung |
| **Root OS Backend** | Serverseitige Durchsetzung von Regeln, Berechtigungen, Speicherung, Versionierung und Audit |
| **Lama OS** | Vorhandene Website-/Frontend-Integration für Information, Registrierung, Einwilligung und Anzeige |
| **Infinity Matrix** | Fachmodule, Rechenkern und Integrationsadapter; nicht mit der Shell gleichzusetzen |
| **Customization Settings** | Design-Tokens, Theme und Einstellungen; keine Fachlogik |
| **Root Control** | Betrieb, Überwachung, Signale, Git- und Build-Status; nur für berechtigte Betriebsbenutzer |
| **Server / Data** | Serverseitige APIs, Authentifizierung, Fachservices, Rechenkern und Datenzugriffe außerhalb des öffentlichen Web-Roots |

Die sichtbare Produktbezeichnung bleibt **Infinity Matrix**. Technische Integrationsnamen bleiben in Pfaden und Schnittstellen erhalten, werden aber nicht als neue sichtbare Modulnamen verwendet.

## 3. Kanonische Zielhierarchie

Die folgende Struktur ist ein Zielentwurf. Sie ist nicht als bestehender Ordnerbestand zu verstehen.

```text
Projects/
├── Lama-Bauwesen-WP/
│   └── Root OS/
│       ├── 00_ROOT_OS_GERUEST_PROMPT.md
│       ├── ROOT_OS_DOKUMENTATION.md
│       ├── infinity-matrix-root-os-architektur.md
│       ├── reference/
│       │   └── lama_infinity_matrix_root_os_bauspektren_switcher.html
│       ├── core/
│       │   ├── RootOsShell.*
│       │   ├── CORE_DOKUMENTATION.md
│       │   └── Shell-Controller
│       ├── registry/
│       │   ├── masterReiterRegistry.*
│       │   └── REGISTRY_DOKUMENTATION.md
│       ├── slots/
│       │   ├── ModuleSlot.*
│       │   └── SLOTS_DOKUMENTATION.md
│       ├── index.*
│       ├── development/
│       │   └── infinity-matrix-workspace/
│       │       ├── root-os/
│       │       ├── infinity-matrix/
│       │       ├── customization-settings/
│       │       ├── root-control/
│       │       └── shared/
│       └── production/
│           └── infinity-matrix-workspace/
│               ├── root-os/
│               ├── infinity-matrix/
│               ├── customization-settings/
│               ├── root-control/
│               └── shared/
├── Lama Infinity Matrix/
└── Root-OS-Server/
    ├── php/
    ├── python/
    ├── sql/
    └── runtime/
```

Der Baum beschreibt die Zielintegration neuer Shell- und Workspace-Strukturen. Vorhandene Repositories werden nicht verschoben oder kopiert; ihre Anbindung erfolgt über Adapter, Manifeste und APIs.

### 3.1 Hierarchieregeln

- `Projects/Lama-Bauwesen-WP/Root OS/` ist die kanonische Integrationswurzel für den Ebene-0-Prompt.
- `infinity-matrix-workspace/` ist nur eine Unterebene innerhalb von `development/` und `production/`, nicht die oberste Wurzel.
- Die Dateien `00_ROOT_OS_GERUEST_PROMPT.md`, `ROOT_OS_DOKUMENTATION.md`, `reference/`, `core/`, `registry/`, `slots/` und `index.*` bleiben am Integrationswurzelverzeichnis.
- `core/` enthält die gemeinsame Root OS Shell-Engine genau einmal.
- `development/infinity-matrix-workspace/root-os/` enthält nur die Root-OS-spezifische Komposition und den Bootstrap und verwendet `core/`; es entsteht keine zweite allgemeine Shell-Engine.
- `development/infinity-matrix-workspace/` enthält ausschließlich bearbeitbare Quellen für Fachmodule, Einstellungen, Betrieb und gemeinsame Verträge.
- `production/infinity-matrix-workspace/root-os/` ist das Ergebnis der Generierung aus `core/` und der Root-OS-spezifischen Komposition.
- `production/infinity-matrix-workspace/` enthält generierte Endprodukte und wird nicht manuell bearbeitet.
- `Root-OS-Server/` liegt außerhalb des öffentlichen Web-Roots. Servercode, Datenbankskripte und Laufzeitdaten werden nicht mit den Browser-Assets ausgeliefert.
- Root OS Shell, Infinity Matrix, Customization Settings und Root Control haben getrennte Quell- und Produktionsziele.
- `development/` und `production/` sind zusätzliche Workspace- und Build-Ebenen. Sie ersetzen `core/`, `registry/` oder `slots/` nicht.

## 4. Verbindungsgrafik und Quellenmatrix

### 4.1 Durchgängige Verbindung

```text
Ebene-0-Prompt und Referenz-HTML
        │
        ▼
Root OS Shell in core/
        │
        ▼
Registry und Slots
6 Master-Reiter · 10 Spektrum-Slots · View-/Input-Trennung
        │
        ▼
Development Workspace
Root-OS-spezifische Komposition · Infinity Matrix · Customization Settings
Root Control · gemeinsame Verträge
        │
        ▼
Production Workspace
generierte Shell-, Modul-, Settings- und Control-Artefakte
        │
        ▼
Browser · Tauri für macOS/Windows · Capacitor für Android/iOS
        │
        ▼
Root OS Backend und Root-OS-Server mit APIs, RBAC und Daten
```

### 4.2 Quellen- und Verbindungsmatrix

Die folgenden Bestandsbezüge stammen aus den bereitgestellten Dokumenten. Ihre tatsächliche Ordnerexistenz und Struktur müssen im Code-Audit bestätigt werden.

| Quelle oder Bereich | Direkter Bezug | Verbindungslogik |
|---|---|---|
| Hochgeladener Ebene-0-Prompt `antigravity-prompt-lama-bauwesen-wp-root-os-geruest.md` | Ziel: `Projects/Lama-Bauwesen-WP/Root OS/00_ROOT_OS_GERUEST_PROMPT.md` | Definiert die oberste Struktur- und Prompt-Governance; tiefere Prompts dürfen sie nicht aushebeln |
| Referenz-HTML | Ziel: `Projects/Lama-Bauwesen-WP/Root OS/reference/lama_infinity_matrix_root_os_bauspektren_switcher.html` | Liefert visuelle und interaktive Referenz für Shell, Switcher, Navigation und Design |
| Diese Architekturspezifikation | Ziel: `Projects/Lama-Bauwesen-WP/Root OS/infinity-matrix-root-os-architektur.md` | Soll von `ROOT_OS_DOKUMENTATION.md` verlinkt werden und ergänzt die Ebene-0-Verfassung |
| Root OS Shell | `core/` und `development/infinity-matrix-workspace/root-os/` → `production/infinity-matrix-workspace/root-os/` | Gemeinsame Engine und Root-OS-spezifische Komposition werden zu einem Produktionsbundle verbunden |
| Infinity Matrix | Vorhandener Fach-/Rechenkern → `development/infinity-matrix-workspace/infinity-matrix/` | Wird über typisierte Adapter und API-Verträge eingebunden; keine Kopie der Engines |
| `Lama-Bauwesen-WP` / Lama OS | `Root OS/index.*` | Mountet die Shell in der Website und übernimmt Registrierung, Information und Einwilligung |
| `LAMA-OS-THEME-DEV` | Ziel: `development/infinity-matrix-workspace/customization-settings/` | Liefert Tokens und Einstellungen an Shell und Module; keine Fachberechnungen |
| `lama-portal-module` | Ziel: Root OS Backend und deklarative Registry/RBAC | Stellt Portal- und Mandantendienste über kontrollierte APIs bereit |
| `lama-lbpr-visual-master` | Ziel: `core/` und der Visual-Zone von `slots/` | Stellt Visualisierungen on-demand bereit und verwendet die gemeinsame Shell |
| `lama-server-monitor` | Ziel: `development/infinity-matrix-workspace/root-control/` und serverseitige Monitoring-Agents | Liefert Metriken und Health-Status; nur im Operations-Kontext |
| `lama-system-radar` | Ziel: `development/infinity-matrix-workspace/root-control/` und serverseitige Signal-Dienste | Liefert Alarme und Signale mit rollenspezifischer Freigabe |
| `lama-git-cockpit` | Ziel: `development/infinity-matrix-workspace/root-control/` und serverseitige Git-/Build-Dienste | Zeigt Änderungs- und Build-Status; nur für berechtigte Betriebsbenutzer |
| `LAMA-SQL-SERVERS` | Ziel: `Root-OS-Server/sql/` und serverseitige Daten-APIs | Datenzugriff ausschließlich serverseitig; keine direkte Datenbankverbindung aus Clients |
| Server-APIs und Rechenkern | `Root-OS-Server/php/` und `Root-OS-Server/python/` | Stellen Authentifizierung, Fachservices und Berechnungen über kontrollierte Verträge bereit |
| Desktop- und Mobile-Clients | `production/infinity-matrix-workspace/` | Verwenden dieselben Produktionsobjekte und dieselben Server-Verträge |

### 4.3 Bestandslogik, die nicht verloren geht

Die folgenden Punkte sind aus den Ausgangsdokumenten übernommene Anforderungen. Ihre technische Umsetzung und der tatsächliche Bestandsstand sind im Code-Audit zu prüfen.

- Die in den Ausgangsdokumenten beschriebene WordPress-Customizer-Live-Bridge und die Runtime-Umschaltung zwischen WP- und Standalone-Modus bleiben über Adapter erhalten. Einstellungen werden über einen versionierten Settings-Dienst mit klarer Quelle und Konfliktregel geführt, nicht durch unkontrolliertes doppeltes Schreiben.
- Autoritative, GoBD-relevante kaufmännische Berechnungen bleiben deterministisch mit `Decimal`/BCMath im Calculation Kernel, einschließlich `calc_hash` und unveränderlichem `lineage_id` als UUIDv7. Browser-Berechnungen sind nur Vorschau.
- Der zentrale Schnittstellen-Bus mit `LamaApiGateway`, `LamaAuthGuard`, `MatrixBridgeService` und `LamaDbPool` wird über Server-Verträge angebunden.
- Die in den Ausgangsdokumenten genannten Fachmodule M01–M19, vier Zonen, acht SQL-Domänen, 38 gemeinsamen Schlüssel, DIN 276, HOAI LP 1–9 und Stage-Gates bleiben als Domänen-, RBAC- und Audit-Anforderungen erhalten. Ihre tatsächlichen Definitionen sind im Code-Audit zu prüfen; technische Quell-IDs sind nicht sichtbar, sichtbare Namen folgen dem kanonischen Register.
- Vier Monolithen werden ausschließlich hinter abwärtskompatiblen Re-Export-Fassaden zerlegt. Es erfolgt keine Löschung oder inkompatible Änderung bestehender Dateien, Engines, Tabellen oder Routen.
- Die in den Ausgangsdokumenten genannten Performance-Maßnahmen wie Route-Chunks, Dynamic Imports, Critical CSS, Web Worker, Virtual Scrolling, Prefetching und Caching beziehungsweise OPcache bleiben über Build- und Server-Adapter bestehen und werden gemessen.
- Die dort genannten SQL-Endpunkte MariaDB `:3306`, MySQL-Mirror `:3308`, PostgreSQL `:5432` und MySQL-Archiv `:3309` werden als zu prüfende Integrationsziele geführt. Ihre Existenz als laufende Services ist nicht bestätigt.

## 5. Master-Reiter, Spektren und fachliche Domänen

### 5.1 Kontexthierarchie

Die empfohlene Kontextkette lautet:

```text
Root OS
└── Bauspektrum (10 Slots)
    └── Master-Reiter (6 fachliche Bereiche)
        └── Unterreiter / Projekt-Reiter
            └── Modul-Slot mit View- und Input-Zone
```

Die vier internen Domänen werden zusätzlich im Modulregister verwendet, sind aber keine zusätzliche Navigationsebene.

### 5.2 Master-Reiter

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

### 5.3 Bauspektren-Switcher

Der Switcher enthält zehn Spektren als Routing- und Darstellungs-Slots. Ihre exakten Bezeichnungen, Farben und Interaktionen müssen mit der Referenz-HTML abgeglichen werden. Da diese HTML-Datei in der aktuellen Sitzung nicht bereitgestellt wurde, werden keine Spektrennamen erfunden.

### 5.4 Interne fachliche Domänen

Für den Modul-Katalog werden vier interne Domänen verwendet:

- Planung
- Ausführung
- Finanzen
- Governance

Diese Domänen gruppieren fachliche Module und ersetzen nicht die sechs Master-Reiter oder die zehn Spektren.

## 6. Kanonisches Modulregister

Jedes Modul wird genau einmal im Modulregister geführt. Das Register ist die einzige Quelle für sichtbare Modulzuordnung und Ladelogik.

### 6.1 Benennung

- **Sichtbarer Name:** fachlich und verständlich, nach Aufgabe oder Inhalt.
- **Kanonische ID:** `infinity.<domäne>.<feature>`.
- **Domänen:** `planning`, `execution`, `finance`, `governance`.
- **Interne IDs:** werden nur für Verknüpfungen verwendet und sind nicht sichtbar.
- **Keine numerischen Modulnamen:** Numerische Kürzel werden nicht als Produkt- oder Modulbezeichnungen verwendet.

### 6.2 Felder eines Modul-Eintrags

| Feld | Bedeutung |
|---|---|
| `id` | Eindeutige kanonische Modul-ID |
| `displayName` | Sichtbarer, fachlicher Name |
| `domain` | Planung, Ausführung, Finanzen oder Governance |
| `masterTab` | Zugehöriger der sechs Master-Reiter |
| `spectrum` | Zugehöriges Spektrum im Switcher |
| `entry` | Technischer Einstiegspunkt des Moduls |
| `styles` | Zugehörige SCSS-/CSS-Dateien |
| `dependencies` | Benötigte andere Module und Services |
| `permissions` | Erforderliche Rollen, Mandant, Projekt und Spektrum |
| `access` | `protected` als Standard oder `public-demo` als ausdrückliche Ausnahme |
| `onlineOnly` | `true` für geschützte Module |
| `loadMode` | aktiv, passiv, on-demand oder deaktiviert |
| `views` | Inhalt, Vollbild und optional Code-Ansicht |
| `source` | Technische Herkunft für Integration und Tests |
| `build` | Zugehöriges Produktionsziel |

## 7. Ladelogik, View-/Input- und Navigationslogik

### 7.1 Ladezustände

| Zustand | Bedeutung |
|---|---|
| **aktiv** | Für die aktuelle Route und Berechtigung erforderlich; wird geladen und ausgeführt |
| **passiv** | Im Register vorhanden, aber nicht für die aktuelle Ansicht erforderlich; kein Code wird ausgeführt |
| **on-demand** | Wird durch Auswahl des Moduls oder einer Ansicht nachgeladen |
| **deaktiviert** | Für Rolle, Route, Mandant oder Spektrum nicht verfügbar |

### 7.2 Startsequenz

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

Ohne gültige Online-Session werden keine geschützten Module oder geschützten Daten nachgeladen. Die Shell kann einen Anmeldungs- oder Sperrbildschirm anzeigen.

### 7.3 Modulöffnen

```text
Modul auswählen
    │
    ├── Berechtigung und Spektrum prüfen
    ├── bereits registriertes Modul verwenden oder on-demand laden
    ├── ausschließlich dieses Modul und seine Abhängigkeiten laden
    └── in Visual- und Input-Slot darstellen
```

### 7.4 Interaktive Verträge

- Sidebar, `ToolbarMiddle`, Mount-Slot und Pfadleiste verwenden denselben aktiven Kontext.
- View und Input sind getrennte Mount-Zonen; Fachmodule erhalten keine eigenen Shell-Kopien.
- Zurück-/Vorwärts-Navigation und Cross-Nav-Sprünge werden im History-Stack geführt und vor Ausführung mit RBAC geprüft.
- Clientseitige RBAC-Prüfungen steuern nur die Navigation. Die verbindliche Autorisierung erfolgt serverseitig bei jeder geschützten Anfrage.
- Vollbild zeigt nur den vollständigen Inhalt des ausgewählten Moduls und seine notwendigen Daten; andere Module werden nicht geladen.
- Die Code-Ansicht ist ein separater, berechtigter Entwicklermodus und darf keine Geheimnisse, beliebigen Serverdateien oder unberechtigten Code-Ausführungen offenlegen.

### 7.5 RBAC- und Spektrum-Isolation

- Gesperrte Master-Reiter, Unterbereiche und Spektren werden für nicht berechtigte Rollen vollständig ausgeblendet; zugehörige Cross-Nav-Sprünge werden blockiert.
- Innerhalb eines aktiven Spektrums sind für Nicht-Admins standardmäßig nur freigegebene projektbezogene und technische Bereiche sichtbar.
- Kaufmännische und firmeninterne Bereiche sind im Spektrum standardmäßig aus und erscheinen nur bei ausdrücklicher Admin-Freigabe.
- Die RBAC-Domänen für kaufmännische und firmeninterne Bereiche (`kaufm-geschaeftlich`, `kaufm-privat`, `mod-banking`, `mod-tax`, `mod-comms`) sowie für technische, projektbezogene und strategische Bereiche (`tech-projekte`, `tech-zuordnungen`, `tech-mandanten`, `mod-workspace`, `mod-lean`, `mod-mentoring`) werden im Registry und serverseitig durchgesetzt.

### 7.6 Performance-Anforderungen

- Selektives DOM-Patching statt Voll-Rerender bei Reiterwechseln.
- Lazy Mounting inaktiver Module und Unterreiter; inaktive Bereiche halten nur kompakten State.
- CSS Containment auf scrollbaren Containern und Animationen über `transform` und `opacity`.
- `requestAnimationFrame` für Hover-/Drag-Interaktionen und zentrale Event-Delegation mit passiven Scroll-/Wheel-/Touch-Listenern.
- Scroll-Position pro Kontext speichern und bei der Navigation wiederherstellen.
- Die im Prompt genannten Zielwerte von 60 fps beziehungsweise einem Frame-Budget unter 16 ms sind als Messziele zu testen, nicht als Garantie.

## 8. Programmiersprachen und plattformübergreifende Architektur

### 8.1 Empfohlene Sprach- und Stack-Aufteilung

| Bereich | Empfehlung |
|---|---|
| Root OS Shell, Modulregister, Navigation und gemeinsame Clients | **TypeScript** mit HTML/CSS/SCSS |
| Vorhandene JavaScript-/MJS-Module | Über Adapter weiterverwenden; keine zwingende Umschreibung |
| Server-APIs, Authentifizierung, RBAC und WordPress-Integration | **PHP 8** |
| Vorhandene Rechen- und Fachengines | **Python** dort belassen, wo sie bereits existieren |
| Datenbanken und Migrationen | **SQL** |
| Desktop-native Hülle bei Tauri | **Rust** nur für die native Hülle, nicht für Fachlogik |
| Mobile native Plugins | Nur bei Bedarf; Fachmodule bleiben in TypeScript |
| Vorhandene Windows-Server-Skripte | **PowerShell** nur serverseitig und nach Audit |

**Empfehlung:** TypeScript ist die gemeinsame Anwendungssprache für Root OS und die plattformübergreifenden Clients. Vorhandene PHP-, Python- und SQL-Komponenten bleiben serverseitig und werden über Verträge angebunden. Es wird nicht alles in eine einzige Sprache umgeschrieben.

### 8.2 Plattform-Ziele

| Ziel | Empfohlene Technik | Gemeinsame Grundlage |
|---|---|---|
| Browser und `Lama-Bauwesen-WP` | Vorhandener Web-Stack über `index.*` | Root OS Shell und Produktionsobjekte |
| macOS | Tauri als native Desktop-Hülle; Bundle als `.app`/`.dmg` | TypeScript-Frontend und Server-APIs |
| Windows | Tauri als native Desktop-Hülle; Installer als `.exe` | TypeScript-Frontend und Server-APIs |
| Android | Capacitor als native Hülle | Derselbe TypeScript-Frontend-Code und dieselben APIs |
| iOS | Capacitor als native Hülle | Derselbe TypeScript-Frontend-Code und dieselben APIs |

Tauri und Capacitor sind Zielempfehlungen, keine in diesem Repository bereits vorhandenen Abhängigkeiten. Vor der Einführung wird der vorhandene Stack geprüft. Falls bereits Electron verwendet wird, kann Electron für Desktop die Alternative zu Tauri sein; es werden nicht ohne Audit mehrere Desktop-Stacks parallel eingeführt.

Module werden als TypeScript-Bundles, Manifeste und API-Adapter erzeugt. Android, iOS, macOS und Windows erhalten daraus ihre jeweiligen Paketformate; es werden nicht für jedes Modul separate native Anwendungen neu geschrieben.

## 9. Online-Registrierung, Zugang und Offline-Verhalten

### 9.1 Serverseitige Zugangskontrolle

- Registrierung und Autorisierung laufen serverseitig über die Identitätsschnittstelle und Root OS Backend, nicht innerhalb einer DMG- oder EXE-Datei.
- Die vorhandene Spezifikation sieht standardmäßig Registrierung nur auf Einladung und Projektzuweisung vor. Eine öffentliche Selbstregistrierung erfordert eine ausdrückliche Änderung dieser Policy.
- Authentifizierung kann über einen vorhandenen Identity-Provider oder einen OIDC/OAuth2-kompatiblen Dienst erfolgen; die konkrete Implementierung hängt vom vorhandenen Backend ab.
- Server und APIs setzen Mandant, Projekt, Spektrum und RBAC durch. Clientseitige Ausblendungen sind nur Benutzeroberfläche und keine Sicherheitsgrenze.
- Zugriffstoken werden kurzlebig und sicher gespeichert, beispielsweise im Betriebssystem-Keychain oder Keystore. Keine Zugangsdaten oder sensiblen Tokens werden in DMG, EXE, Android-/iOS-Pakete oder `localStorage` geschrieben.
- Nur nicht sensible UI-Präferenzen dürfen lokal persistiert werden. Identität, Sitzungen und Berechtigungen bleiben serverseitig maßgeblich.

### 9.2 Verhalten ohne Internet oder gültigen Zugang

```text
App starten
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

## 10. Build und Auslieferung

Der Build-Prozess folgt diesen Schritten:

1. TypeScript-/JavaScript-Quellen prüfen und transpilieren.
2. SCSS kompilieren.
3. Module nach Master-Reiter, Spektrum und Schicht bündeln.
4. JavaScript und CSS minifizieren und mit Hashes versionieren.
5. Laufzeit-Manifeste und Modulregister erzeugen.
6. Interaktions-, Berechtigungs- und Regressionstests ausführen.
7. Web-Assets für Browser, Tauri und Capacitor bereitstellen.
8. Desktop- und Mobile-Pakete erst nach erfolgreicher Abnahme erzeugen.

Die Web-Ausgabe liegt im kanonischen Integrationspfad `Projects/Lama-Bauwesen-WP/Root OS/production/infinity-matrix-workspace/`. Generierte Dateien werden nicht manuell verändert. **Minified JavaScript (`*.min.js`) ist keine separate Programmiersprache „MinJS“.** Konkrete Build-Befehle werden erst nach Erkennen des vorhandenen Build-Systems festgelegt.

## 11. Prompt- und Dokumentationsverbindung

- Der Ebene-0-Prompt liegt als `00_ROOT_OS_GERUEST_PROMPT.md` im Integrationswurzelverzeichnis.
- `ROOT_OS_DOKUMENTATION.md` ist die übergeordnete Dokumentation und soll diese Architekturspezifikation sowie die Detaildokumentation in `core/`, `registry/` und `slots/` verlinken.
- Detaildokumente erhalten ein hierarchisches Inhaltsverzeichnis mit Vorwärts-, Seitwärts- und Rückwärtslinks.
- Tiefere Prompts vertiefen die Struktur, ohne Ebene 0 zu widersprechen oder zu umgehen.
- Strukturelle Änderungen aktualisieren Detail- und Eltern-Dokumentation einschließlich Inhaltsverzeichnis und Links.
- Die Dokumentation wird als sauberer aktueller Stand geführt; die Historie liegt in Git.
- Die geforderte automatische Synchronisation der Dokumentation ist ein Umsetzungsauftrag und wird durch Tests und Prüfschritte verifiziert; sie wird durch dieses Dokument nicht als bereits vorhanden behauptet.

## 12. Integrationsreihenfolge

| Phase | Aufgabe | Abnahmekriterium |
|---|---|---|
| 0 | Bestandsaufnahme und Sicherung | Tatsächliche Projects-Pfade, Referenz-HTML, Build-System und Abhängigkeiten sind erfasst; Sicherung und Git-Hygiene sind vorhanden |
| 1 | Ebene-0-Shell | `core/`, `registry/` und `slots/` sind implementiert; 0 % Fachinhalt, Fachmodule sind nur leere Mount-Slots |
| 2 | Verträge und Adapter | Vorhandene Infinity-Matrix-, PHP-, Python- und SQL-Teile sowie die Customizer-Bridge sind über kontrollierte Schnittstellen erreichbar |
| 3 | Master-Reiter und Spektren | Sechs Master-Reiter und zehn Spektren sind deklarativ verdrahtet; HTML-Parität ist nach Bereitstellung der Referenz geprüft |
| 4 | Ansichten und Build | Vollbild, Code-Ansicht, SCSS, Minification und Produktionsoutput sind getestet |
| 5 | Zugang und Plattformen | Online-Registrierung, RBAC, Offline-Sperre sowie Web-, Desktop- und Mobile-Clients sind getestet |
| 6 | Betrieb und Abnahme | Root Control, Audit, Berechtigungen und Regressionstests sind grün |

Nach jeder Phase ist eine ausdrückliche Freigabe erforderlich, bevor die nächste Phase beginnt.

## 13. Abnahmekriterien

Die Zielarchitektur ist erst dann als umgesetzt zu betrachten, wenn:

- der Ebene-0-Prompt und die Referenz-HTML am kanonischen Integrationspfad liegen und verlinkt sind,
- Root OS Shell, Root OS Backend und Lama OS eindeutig getrennt sind,
- alle tatsächlich vorhandenen Module im kanonischen Register erfasst sind,
- keine technischen Repository- oder Ordnernamen und keine numerischen Kürzel als sichtbare Modulnamen erscheinen,
- Root OS Shell, Infinity Matrix, Customization Settings und Root Control getrennte Quell- und Produktionsziele haben,
- die gemeinsame Shell nur einmal in `core/` implementiert ist und `registry/` sowie `slots/` keine Shell-Kopien enthalten,
- aktive, passive und On-Demand-Module nachweisbar unterschiedlich behandelt werden,
- View und Input getrennt sind und Vollbild nur den Inhalt des ausgewählten Moduls zeigt,
- die Code-Ansicht berechtigt und sicher ist,
- SCSS und TypeScript reproduzierbar gebaut werden können und minifiziertes JavaScript interaktiv bleibt,
- Datenbankzugriffe ausschließlich serverseitig erfolgen,
- ohne gültige Online-Session keine geschützten Inhalte geladen oder lokal bereitgestellt werden,
- Web-, macOS-, Windows-, Android- und iOS-Ziele dieselben Produktionsobjekte und Server-Verträge verwenden,
- Root Control getrennt von öffentlichen Fachansichten bleibt,
- die Dokumentationsverlinkung und Prompt-Hierarchie ohne Sackgassen funktionieren,
- Regressionstests keine Fehler zeigen.

## 14. Offene Eingaben und Annahmen

Folgende Punkte sind ausdrücklich offen und werden nicht als Tatsachen behauptet:

- Die referenzierte Datei `lama_infinity_matrix_root_os_bauspektren_switcher.html` wurde in dieser Sitzung nicht bereitgestellt. Visuelle Parität, genaue Spektrenbezeichnungen und interaktive Details müssen nach Bereitstellung geprüft werden.
- Im aktuellen Repository sind keine `Projects/`-Quelldateien vorhanden. Die genannten Projects-Pfade sind Ziel- und Integrationsbezüge; ihre tatsächliche Existenz und Struktur müssen im Code-Audit bestätigt werden.
- Tauri und Capacitor sind Empfehlungen für die spätere Plattform-Auslieferung und keine bereits installierten Abhängigkeiten.
- Die Trennung zwischen Root OS Shell, Root OS Backend und Lama OS ist als konsistente Zielterminologie definiert und mit den vorhandenen Root-OS- und Lean-Spezifikationen abzustimmen.
- Die bestehende Regel „Registrierung nur auf Einladung“ bleibt die Standardannahme, bis eine andere Policy ausdrücklich beschlossen wird.
- Dieses Dokument erzeugt keine Apps, DMG-, EXE-, Android- oder iOS-Pakete und ändert keine vorhandene Fachlogik.

## 15. Nächster sinnvoller Schritt

Der nächste Schritt ist eine code-basierte Bestandsaufnahme zusammen mit der Referenz-HTML. Dabei werden die vorhandenen Module, Einstiegspunkte, Abhängigkeiten, Sprachen und Build-Werkzeuge erfasst. Anschließend werden sie dem kanonischen Register und den definierten Integrationspfaden zugeordnet. Erst danach kann die konkrete Implementierung beginnen.
