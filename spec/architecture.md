# Architektur — Open PAM

**Status:** Aktiv. **Letzte Änderung:** 2026-12-25.

**Rolle:** Sicht-Stratum — *keine* eigenen Anforderungen, derivativ. Regeln:
Baseline-Regelwerk `modul-03-spec.md` §Ziel-Form: Architektur-Sicht.

**Hard Rule:** Diese Datei enthält *keine* Wellen, Slices, Commit-Hashes
oder Closure-Daten, **keine ADR-Bezüge** — die Sicht steht im
Stabilitäts-Rang über der ADR — und **keine Historie**: `Letzte Änderung`
oben ist ein Frische-Marker, kein Protokoll. Die zeitliche Schicht lebt in
`docs/plan/planning/in-progress/roadmap.md` und den späteren Closure-Notizen.
Baseline-Regelwerk `modul-03-spec.md` §Ziel-Form: Architektur-Sicht.

---

## 1. Komponenten-Übersicht

Regeln dieser Sektion: **Hier werden die `ARC-*` für Komponenten vergeben** —
eine Zeile je Kasten des Diagramms, damit es *eine* Stelle gibt. Die Kennung
ist eine Adresse, damit ein Slice sagen kann, welche Komponente er
berührt; sie ist **keine** Anforderung. Gezählt wird fortlaufend je Datei —
§3 setzt die Reihe fort, statt neu zu beginnen (Baseline-Regelwerk
`grundlagen-source-precedence.md` §ID-Schema als Klammer, §Vergabe).

Open PAM ist eine einbettbare Bibliothek. Sie entscheidet fachlich über privilegierte Zugriffe; die Durchsetzung liegt
in externen Zielsystemen, die Ausführung dauerhafter Sollzustände in der BLF-Provisionierung. Ein durchgezogener Pfeil
im Diagramm heißt „hängt ab von“, ein gestrichelter „tauscht zur Laufzeit Daten aus mit“.

```mermaid
flowchart TB
    App[Einbettende Anwendung]
    Adapter[Adapter]

    subgraph PAM[Open PAM]
        Api[Anwendungsschnittstelle]
        AdapterApi[Adapterverträge]
        subgraph Core[Fachlicher Kern]
            Lifecycle[Bereitstellung und Entzug]
            Interactive[Credentials und Sitzungen]
            Access[Zugriffssteuerung]
            Registry[Ressourcen und Bestand]
            Bindings[Adapter- und Bindungsverwaltung]
            Audit[Audit und Betriebssteuerung]
        end
        Prov[Provisionierungsanbindung]
        Testkit[Testkit]
    end

    Blf[BLF-Kern]
    BlfProvApi[Vertrag der BLF-Provisionierung]
    BlfProv[BLF-Provisionierung]
    Secrets[Zugangsdaten des Betreibers]
    Domains[Andere Fachdomänen]

    App --> Api
    App --> Core
    App --> Prov
    App --> Adapter
    App --> BlfProv
    Lifecycle --> Interactive
    Lifecycle --> Access
    Lifecycle --> Registry
    Lifecycle --> Bindings
    App -.-> Domains
    Interactive --> Access
    Interactive --> Registry
    Interactive --> Bindings
    Access --> Registry
    Registry --> Bindings
    Bindings -.-> Secrets
    Interactive -.-> Secrets
    Adapter -.-> Secrets
    Core --> Api
    Core --> AdapterApi
    Core --> Blf
    Core --> BlfProvApi
    Prov --> Core
    Prov --> Api
    Prov --> AdapterApi
    Prov --> Blf
    Prov --> BlfProvApi
    Testkit --> AdapterApi
    Testkit --> Blf
    Testkit --> BlfProvApi
    Adapter --> AdapterApi
    Adapter --> BlfProvApi
    Adapter --> Blf
    Api --> AdapterApi
    Api --> Blf
    Api --> BlfProvApi
    AdapterApi --> Blf
    AdapterApi --> BlfProvApi
    BlfProv --> BlfProvApi
    BlfProvApi --> Blf
```

Jede Komponente des Kerns nutzt `ARC-007`; das Diagramm lässt diese Pfeile weg. Die Kennungen folgen der Vergabe, nicht
der Lage im Diagramm.

**Meldungen gegen die Abhängigkeitsrichtung:** Endet ein Grant in `ARC-003`, entsteht eine Freigabesperre in `ARC-005`
oder führt eine Entscheidung über eine Abweichung in `ARC-016` zum Ende eines Grants, muss `ARC-004` in derselben
Transaktion handeln. Die auslösende Komponente nennt dafür eine interne Schnittstelle, `ARC-004` setzt sie um. Ebenso
nennt der Kern seinen Bedarf an Provisionierung, und `ARC-008` erfüllt ihn. So entsteht kein Zyklus.

Für das Einordnen eines Bestands braucht `ARC-016` gültige Grants und offene Entzüge aus `ARC-004` sowie Leases,
Sitzungen und den Stand der Credentials aus `ARC-006`. Auch dafür nennt es eine interne Schnittstelle, die beide
umsetzen.

Bei einer Freigabesperre hält `ARC-005` über `ARC-008` außerdem die Erweiterungen der Bindung in der BLF an. Das ist
eine eigene Transaktion und wird bis zum Erfolg wiederholt; Entzüge laufen weiter.

| ID | Komponente | Rolle |
|---|---|---|
| `ARC-001` | Anwendungsschnittstelle | Anträge, Entscheidungen, Grants, Verwaltung und Status für die Anwendung; Anschluss der Adapterquelle und des Credential-Speichers; Empfang herausgegebener Credentials; Abfrage der Personen, die einem Workload zugeordnet sind, der Mitgliedschaft in Gruppen und der Konten eines Empfängers im Ziel; Voraussetzungen anderer Fachdomänen; Ablage für Ersatznachweise und Benachrichtigung im Notfall; Zustellung von Eskalationen; Ansicht und Ausgabe von Nachweisen; Annahme der Ergebnisse der Kettenprüfung; Anschluss des Wiederherstellungsprotokolls, der Zeitquelle und der Meldung an den Betreiber; Betriebssicht |
| `ARC-002` | Adapterverträge | Profil, Umgebungsabfrage, Vorschauabfrage, Rechteabfrage, Verträge für Credentials und Sitzungen |
| `ARC-003` | Zugriffssteuerung | Zugriffsvorgaben, Genehmigung, Funktionstrennung, Rezertifizierung, Notfallzugriff, Zugangssperren |
| `ARC-004` | Bereitstellung und Entzug | Sollzustand aus gültigen Grants, Zeitfenster, Voraussetzungen anderer Fachdomänen, Gesamtstatus, Exposition |
| `ARC-005` | Adapter- und Bindungsverwaltung | Adapterprüfung, Instanzen, Konfiguration, Zielbindungen, Nachweise, Sperren |
| `ARC-006` | Credentials und Sitzungen | Herausgabe, Rotation, Widerruf; Sitzungen autorisieren, beobachten, beenden |
| `ARC-007` | Audit und Betriebssteuerung | Verkettete Nachweise samt Nachholen, Prüfen und Aufbewahren; Eskalation in Stufen; Betriebssicht je Mandant mit zulässigen Schritten; Betriebsgrenzen messen; Metriken, Logs und Spans; Wiederherstellungsprotokoll, Vergleich beim Start und Abgleich nach einem Restore |
| `ARC-008` | Provisionierungsanbindung | Übersetzt zwischen Kern und BLF-Provisionierung, entscheidet nicht |
| `ARC-009` | Testkit | Simuliertes Ziel und Vertragstests für die PAM-Verträge eines Adapters |
| `ARC-016` | Ressourcen und Bestand | Subjekte, Konten, Zuordnung; Registrierung von Ressourcen und Prüfung ihrer Kennung; effektive Rechte; Bestandsläufe und Befunde, Abweichungen und ihre Entscheidung; Übernahme vorhandener Ressourcen |

## 2. Schichten und Constraints

Regeln dieser Sektion: Welche ADR eine Layering-Regel verbindlich macht,
deklariert die ADR aufwärts in ihrem `Schärft:`-Feld — kein ADR-Bezug in dieser
Sicht (Baseline-Regelwerk `grundlagen-referenz-richtung.md` §Referenz-Richtung (SDP)).

Eine Schicht ist eine *Gruppierung* über Komponenten, keine eigene Sache:
Fällt sie mit einer Komponente zusammen, nennt die Zeile deren `ARC-*` aus §1;
umfasst sie mehrere, nennt sie alle. Jede Schicht ist ein Modul.

| Komponente(n) | Schicht (Modul) | Darf importieren | Darf NICHT importieren |
|---|---|---|---|
| `ARC-001` | `open-pam-api` | `blf-api`; Datentypen aus `ARC-002` und `blf-provisioning-api` | Kern, Anbindung, Testkit |
| `ARC-002` | `open-pam-adapter-api` | `blf-api`, `blf-provisioning-api` | jedes andere PAM-Modul |
| `ARC-003` bis `ARC-007`, `ARC-016` | `open-pam-core` | beide PAM-APIs, `blf-api`; Datentypen aus `blf-provisioning-api` | Anbindung, Testkit, Adapter |
| `ARC-008` | `open-pam-provisioning` | Kern, beide PAM-APIs, `blf-api`, `blf-provisioning-api` | Testkit, Adapter |
| `ARC-009` | `open-pam-testkit` | `open-pam-adapter-api`, `blf-api`, `blf-provisioning-api` | `open-pam-api`, Kern, Anbindung |

Für alle Schichten gilt (`LH-QA-06`):

- Keine hängt von Open IAM, Open NET oder einem Produktclient ab, und es gibt keine Zyklen.
- Ports der BLF-Provisionierung ruft von diesen Schichten allein `ARC-008` auf, und allein `ARC-008` setzt sie um.
  Ausgenommen ist `TargetConnector`: Ihn setzt der Adapter um, und `ARC-009` darf ihn für ein simuliertes Ziel umsetzen
  und im Test aufrufen. Den Deskriptor eines Connectors liest `ARC-008` aus der Beschreibung des Adapters und gibt ihn
  an die Adapterprüfung in `ARC-005`; nur einen geprüften Adapter bindet es in die BLF ein, erzeugt wird er erst nach
  der Zulassung. Den Auftragszustand liest `ARC-008` selbst, weil die BLF ihn nicht meldet.
- Eine Übernahme gibt `ARC-016` frei. `ARC-008` ruft sie auf und nimmt ihre Aufträge nur an, soweit
  die Freigabe von `ARC-016` sie deckt; ein anderer Weg zur Übernahme besteht nicht. Welche Aufträge zu ihr
  gehören, sagt die BLF; jeden anderen prüft `ARC-008` wie ohne Übernahme.
- Fähigkeiten und ihre Verwendung (`SPEC-003`, `SPEC-006`) sind Datentypen von `ARC-002`; `ARC-001` nutzt dieselben.
- Eigene Datensätze eines Mandanten hält der Kern allein über den Arbeitsbereich für externe Module aus `blf-api`
  (`open-iam:SPEC-446` Nr. 7); dieselbe Transaktion trägt die Aufzeichnung des Sollzustands. Daten der ganzen
  Installation hält PAM nicht: Freigaben und Sperren der Adapter liest `ARC-005` im Betrieb aus der Adapterquelle, die
  `ARC-010` anbindet; Zielinstanzen übergibt `ARC-010` bei jedem Start.
- Fragt die BLF, ob ein Adapter zugelassen ist, beantwortet das `ARC-008` mit der Entscheidung aus `ARC-005`. Vor der
  ersten Zulassung läuft kein Code des Adapters.
- Die internen Schnittstellen des Kerns gehören nicht zum öffentlichen Vertrag, auch wenn sie im Artefakt sichtbar sind.
- Bedarf und Status zwischen PAM und anderen Fachdomänen übersetzt die einbettende Anwendung an `ARC-001`; keine
  Schicht hängt von ihnen ab.
- Adapter gehören zu keiner Schicht. Sie verwenden `open-pam-adapter-api`, `blf-provisioning-api` und `blf-api`.
  `open-pam-adapter-api` ist das Vertragsmodul der Fachdomäne `pam` nach `open-iam:SPEC-674` Nr. 1 a): Es enthält nur
  Datentypen und Schnittstellen.

**Tests:** `ARC-009` prüft die PAM-Verträge eines Adapters, auch über gesicherte Verbindungen; die Umsetzung der
Transportabsicherung übergibt ihm das Testmodul des Adapters. Die Vertragsfälle seines Connectors liefert die BLF
(`open-iam:SPEC-682`); ein Adapter mit Connector besteht beide. Den gleichzeitigen Betrieb mehrerer Adapter und
Instanzen (`LH-QA-08`) prüft Open PAM mit eigenen Tests über Kern, Anbindung und Testadapter.

## 3. Externe Abhängigkeiten

Regeln dieser Sektion: Auch die Schnittstelle zu einem externen System trägt
eine `ARC-*` — die Kennung benennt den *Berührungspunkt*, nicht das fremde
System (Baseline-Regelwerk `grundlagen-source-precedence.md` §ID-Schema als Klammer).

| ID | System | Rolle | Substituierbarkeit |
|---|---|---|---|
| `ARC-010` | Einbettende Anwendung | Fügt Kern, Anbindung, Adapter und `blf-provisioning` zusammen; bindet Transportabsicherung, Zugangsdaten, Adapterquelle, Credential-Speicher, Ersatznachweis, Benachrichtigung, den Kanal für Eskalationen, die Zeitquelle, die Meldung überschrittener Grenzen an den Betreiber, das Wiederherstellungsprotokoll und wahlweise den Empfänger für Metriken, Logs und Spans ein; übergibt die Ergebnisse der Kettenprüfung; liefert den authentisierten Kontext | jede JVM-Anwendung |
| `ARC-011` | BLF-Kern | Datenhaltung, Transaktion, Autorisierung, Audit, deklarative Regeln | nein, Voraussetzung |
| `ARC-012` | BLF-Provisionierung | Aufträge, Wiederholung, Schreibsperre, Verifikation, Bestand; Überschneidung aller Bindungen | nein, Voraussetzung jeder Bindung |
| `ARC-013` | Adapter und Zielsystem | Setzt Vorgaben technisch durch und beobachtet ihre Wirkung | je Ziel, mehrere nebeneinander |
| `ARC-014` | Zugangsdaten des Betreibers | Löst Referenzen auf; erzeugt und bewahrt die Generationen gewechselter Credentials, ohne dass PAM Werte speichert | jeder geeignete Credential-Dienst |
| `ARC-015` | Andere Fachdomänen | Liefern Voraussetzungen einer gemeinsamen Freigabe, etwa Netzwerkzugang | optional |
| `ARC-017` | Vermittler | Authentisiert den Empfänger einer Sitzung, holt das Credential des Zielkontos selbst, verbindet, zeichnet auf und beendet | jeder geeignete Vermittler mit Adapter |

## 4. Sequenz-Diagramme

Die Diagramme zeigen den Normalfall. Abweisungen und Sperren regelt die Spezifikation.

### Use-Case: LH-FA-18 — Zielbindung freigeben

```mermaid
sequenceDiagram
    participant App as Anwendung
    participant Bind as Adapter- und Bindungsverwaltung
    participant Adapter
    participant Prov as Provisionierungsanbindung
    participant BLF as BLF-Provisionierung
    App->>Bind: Bindung vorlegen
    Bind->>Prov: Bindung vorlegen
    Prov->>BLF: proposeBinding
    Bind->>Adapter: Zielumgebung lesen
    Adapter-->>Bind: Merkmale
    Note over Bind,Prov: Der Deskriptor stammt aus der Beschreibung des Adapters, nicht aus seinem Code
    Bind->>Bind: Profil und Nachweise prüfen
    App->>Bind: Freigabeantrag vorbereiten (Person A)
    Bind->>Prov: Bindung für Person A erneut vorlegen
    Prov->>BLF: proposeBinding
    Note over BLF: Eine laufende Bindung gilt unverändert weiter
    Bind-->>App: Unterschiede zum letzten freigegebenen Stand
    App->>Bind: Freigabeantrag stellen (Person A)
    App->>Bind: Freigabeantrag ansehen (Person B)
    Bind-->>App: dieselben Unterschiede
    App->>Bind: diesen Antrag freigeben (Person B)
    Bind->>Bind: Personen und unveränderten Stand prüfen
    opt BLF führt eine vorgelegte Fassung
        Bind->>Prov: Freigabe weitergeben
        Prov->>BLF: approveBinding
        BLF->>BLF: Personen und Überschneidung prüfen
        BLF-->>Prov: ACTIVE
    end
    Bind-->>App: Bindung ACTIVE
```

### Use-Case: LH-FA-03 — Zugriff beantragen und genehmigen

```mermaid
sequenceDiagram
    participant App as Anwendung
    participant Access as Zugriffssteuerung
    participant Bind as Adapter- und Bindungsverwaltung
    participant Life as Bereitstellung und Entzug
    App->>Access: Antrag für einen Empfänger
    Access->>Access: zutreffende Vorgaben und Abbildung bestimmen
    Access->>App: Mitgliedschaft in Gruppen lesen
    App-->>Access: Mitglied
    Access->>Bind: Bedingungen durchsetzbar?
    Bind-->>Access: ja
    Access-->>App: Antrag offen
    loop bis alle nötigen Genehmigungen vorliegen
        App->>Access: andere, nicht begünstigte Person genehmigt genau diesen Inhalt
    end
    Access->>Access: alles erneut prüfen, Grant und Audit-Ereignis unteilbar festhalten
    Access->>Life: Grant ist gültig (interne Schnittstelle)
    opt Vorgabe, Abbildung oder Mitgliedschaft ändert sich
        Access->>Access: Grant neu bewerten
        Access->>Life: nicht mehr zulässig, entziehen
    end
    opt Person widerruft
        App->>Access: Widerruf
        Access->>Life: entziehen
    end
```

### Use-Case: LH-FA-04 — Befristeten Zugriff bereitstellen

```mermaid
sequenceDiagram
    participant App as Anwendung
    participant Access as Zugriffssteuerung
    participant Life as Bereitstellung und Entzug
    participant Bind as Adapter- und Bindungsverwaltung
    participant Prov as Provisionierungsanbindung
    participant BLF as BLF-Provisionierung
    participant Adapter
    App->>Access: Antrag, danach Genehmigung durch andere Person
    Access->>Life: Grant ist gültig (interne Schnittstelle)
    Life->>Bind: Grant gegen jede Bindung prüfen
    Bind->>Adapter: Zielumgebung unmittelbar vorher lesen
    Adapter-->>Bind: Merkmale
    Bind-->>Life: Bedingungen durchgesetzt
    Life->>Prov: Sollzustand, in derselben Transaktion
    Prov->>BLF: Bedarfe aufzeichnen
    BLF->>Prov: Freigabe noch gültig?
    Prov->>Life: Freigabe noch gültig?
    Life-->>Prov: ja
    Prov-->>BLF: RELEASED
    BLF->>Adapter: schreiben, danach lesen
    Adapter-->>BLF: Zustand im Ziel
    Prov->>BLF: Auftragszustand lesen
    BLF-->>Prov: verifiziert
    Prov->>Life: verifiziert
    alt alle Teile bestätigt
        Life-->>App: bereit
    else Frist der Abbildung verstrichen oder Teil gescheitert
        Life->>Prov: bereitgestellte Teile zurücknehmen
        Life-->>App: nicht bereit, Eskalation
        Note over Life: neuer Versuch nach Behebung, höchstens bis zum Ende des Grants
    end
```

### Use-Case: LH-FA-10 — Zugriff entziehen

```mermaid
sequenceDiagram
    participant App as Anwendung
    participant Access as Zugriffssteuerung
    participant Life as Bereitstellung und Entzug
    participant Inter as Credentials und Sitzungen
    participant Prov as Provisionierungsanbindung
    participant Adapter
    participant Audit as Audit und Betriebssteuerung
    opt Sicherheitsereignis
        App->>Access: Zugangssperre für Person, Workload oder Ressource
        Access->>Access: Anträge und Handlungen abweisen
    end
    Access->>Life: Widerruf, Ablauf oder Sperre, in derselben Transaktion
    Note over Life: Reihenfolge nach Abhängigkeiten und autorisierten Schutzprioritäten
    opt dauerhafte Rechte
        Life->>Prov: Sollzustand ohne diesen Zugang, Grundbedarf bleibt
        Prov-->>Life: verifiziert oder offen
    end
    opt Credentials und Sitzungen
        Life->>Inter: entwerten und beenden
        Inter->>Adapter: spezialisierte Operation
        Adapter-->>Inter: Ergebnis oder unbekannter Ausgang
        Inter-->>Life: bestätigt oder offen
    end
    alt alles bestätigt
        Life->>Audit: vollständig entzogen
    else etwas offen oder unbekannt
        Life->>Audit: verbleibende Exposition, Eskalation
    end
```

### Use-Case: LH-FA-06 — Credential herausgeben

```mermaid
sequenceDiagram
    participant App as Anwendung
    participant Inter as Credentials und Sitzungen
    participant Access as Zugriffssteuerung
    participant Bind as Adapter- und Bindungsverwaltung
    participant Store as Zugangsdaten des Betreibers
    participant Adapter
    App->>Inter: Empfänger fordert Herausgabe an
    Inter->>Access: Grant, Empfänger und Zweck gültig?
    Access-->>Inter: ja
    Inter->>Bind: Bindung nutzbar, Bedingungen durchgesetzt?
    Bind->>Adapter: Zielumgebung unmittelbar vorher lesen
    Adapter-->>Bind: Merkmale
    Bind-->>Inter: ja
    alt verwaltetes Credential
        Inter->>Store: Referenz auflösen
        Store-->>Inter: Wert
    else dynamisches Credential
        Inter->>Inter: Beginn der Ausgabe dauerhaft festhalten
        Inter->>Adapter: ausgeben, einmal
        Adapter-->>Inter: Lease und Wert
    end
    Inter->>Inter: erneut prüfen und zugleich als verbraucht festhalten, ohne Wert
    Inter->>App: Wert übergeben, einmal
    alt zugestellt
        App-->>Inter: bestätigt
    else unbekannter Ausgang
        Note over Inter: Wert gilt als bekannt, keine Wiederholung
        opt dynamisches Credential
            Inter->>Adapter: Lease widerrufen
        end
    end
```

### Use-Case: LH-FA-07 — Credential wechseln

```mermaid
sequenceDiagram
    participant App as Anwendung
    participant Inter as Credentials und Sitzungen
    participant Bind as Adapter- und Bindungsverwaltung
    participant Store as Zugangsdaten des Betreibers
    participant Adapter
    Note over Inter: Anlass, etwa Alter oder Ende eines Grants
    Inter->>Bind: Bindung nutzbar, Nachweise vorhanden?
    Bind-->>Inter: ja
    Inter->>Inter: Vorgang anlegen, Credential sperren
    Inter->>Store: neue Generation erzeugen und sichern
    Store-->>Inter: Referenz
    Inter->>Inter: Beginn des Aufrufs dauerhaft festhalten
    Inter->>Adapter: neue Generation im Ziel setzen, einmal
    Adapter->>Inter: Referenz auflösen
    Inter->>Store: Referenz auflösen
    Store-->>Inter: Wert
    Inter-->>Adapter: Wert, nur für diesen Aufruf
    Adapter-->>Inter: Ergebnis oder unbekannter Ausgang
    Inter->>Adapter: prüfen, ohne zu ändern
    Adapter-->>Inter: neue Generation gilt
    Inter->>Store: neue Generation als geltende führen
    Inter->>App: Verbraucher benachrichtigen, ohne Wert
    App-->>Inter: Bestätigung je Verbraucher
    opt Ziel lässt mehrere Generationen zu
        Inter->>Adapter: alte Generation beenden
    end
    Inter->>Adapter: prüfen, ohne zu ändern
    Adapter-->>Inter: neue gilt, alte nicht
    Inter->>Inter: Vorgang abgeschlossen
```

### Use-Case: LH-FA-08 — Sitzung vermitteln

```mermaid
sequenceDiagram
    participant App as Anwendung
    participant Inter as Credentials und Sitzungen
    participant Access as Zugriffssteuerung
    participant Bind as Adapter- und Bindungsverwaltung
    participant Adapter
    participant Mediator as Vermittler
    App->>Inter: Empfänger fordert Sitzung an
    Inter->>Access: Grant, Empfänger und Zweck gültig?
    Access-->>Inter: ja
    Inter->>Bind: Bindung nutzbar, Bedingungen durchgesetzt?
    Bind->>Adapter: Zielumgebung unmittelbar vorher lesen
    Adapter-->>Bind: Merkmale
    Bind-->>Inter: ja
    Inter->>Inter: erneut prüfen und zugleich Zulassung festhalten
    Inter->>Adapter: eine Sitzung zulassen, einmal
    Adapter->>Mediator: Zulassung für diese Identität
    Adapter-->>Inter: zugelassen oder unbekannter Ausgang
    alt Grant und Prüfungen gelten noch
        Inter-->>App: Ort der Anmeldung, kein Geheimnis
    else inzwischen entfallen
        Inter->>Adapter: Zulassung zurückziehen
    end
    Note over App,Mediator: Der Empfänger meldet sich selbst beim Vermittler an
    loop bis das Ende belegt ist
        Inter->>Adapter: Zulassungen und Sitzungen beobachten
        Adapter-->>Inter: Stand, Aufzeichnung
    end
    opt Grant endet, Aufzeichnung fällt aus oder Anordnung
        Inter->>Adapter: Zulassung zurückziehen, dann Sitzung beenden
        Note over Inter: Exposition, bis das Ende beobachtet ist
    end
```

### Use-Case: LH-FA-09 — Notfallzugriff

```mermaid
sequenceDiagram
    participant App as Anwendung
    participant Access as Zugriffssteuerung
    participant Bind as Adapter- und Bindungsverwaltung
    participant Audit as Audit und Betriebssteuerung
    participant Path as Bereitstellung, Credentials, Sitzungen
    App->>Access: berechtigte Person löst für sich selbst aus, mit Begründung
    Access->>Access: Notfallregel gilt, Weg bereit, Anmeldung genügt?
    Access->>Bind: Bindung nutzbar, Bedingungen durchgesetzt?
    Bind-->>Access: ja
    Access->>Path: Voraussetzungen des Zugangs erfüllt?
    Path-->>Access: ja
    alt Audit nimmt an
        Access->>Access: Auslösung, befristeten Grant und Audit-Ereignis unteilbar festhalten
    else Audit fällt aus
        Access->>Audit: Ersatznachweis verlangen
        Audit->>App: Ersatznachweis ablegen
        App-->>Audit: dauerhaft gespeichert
        Audit-->>Access: gesichert
        Access->>Access: Auslösung und befristeten Grant festhalten
    end
    Access->>App: Empfänger der Regel benachrichtigen
    Access->>Path: Zugang auf dem gewöhnlichen Weg herstellen
    Note over Access,Path: Ende durch Frist, Person oder Anordnung
    Access->>Path: entziehen, herausgegebenes Credential wechseln
    Path-->>Access: Ende belegt
    Access->>Access: Weg prüfen, erst danach wieder bereit
    App->>Access: unabhängige Person prüft die Auslösung nachträglich
```

### Use-Case: LH-FA-15 — Berechtigungen und Regeln überprüfen

```mermaid
sequenceDiagram
    participant App as Anwendung
    participant Access as Zugriffssteuerung
    participant Life as Bereitstellung und Entzug
    Access->>Access: Überprüfung nach Plan eröffnen
    Access-->>App: Objekt, Nutzung und Frist anzeigen
    alt zulässige Person bestätigt
        App->>Access: Bestätigung mit Begründung
        Access->>Access: Entscheidung und Audit-Ereignis unteilbar festhalten, Frist beginnt neu
    else Person beendet
        App->>Access: Beenden mit Begründung
        Access->>Access: Vorgabe oder Regel ruht, Wechselregel und Bindung gelten beanstandet weiter
        Access->>Life: Grant widerrufen, entziehen
    else niemand entscheidet rechtzeitig
        Access->>Access: Folge nach Plan ausführen
        Access->>Life: beendete Grants entziehen
        Access-->>App: Eskalation
    end
```

### Use-Case: LH-FA-16 — Nachweis festhalten und eskalieren

```mermaid
sequenceDiagram
    participant Core as Fachliche Komponente
    participant Audit as Audit und Betriebssteuerung
    participant BLF as BLF-Kern
    participant App as Anwendung
    Core->>Audit: Vorgang mit Auslösern
    Audit->>BLF: Nachweis und Ereignis in einer Transaktion
    alt gespeichert
        Audit-->>Core: Vorgang gilt
    else Audit fällt aus, Vorgang gibt Zugang
        Audit-->>Core: abgewiesen
    else Audit fällt aus, Vorgang beendet Zugang
        Audit->>BLF: Stand und vorgemerkter Nachweis ohne Ereignis
        Audit-->>Core: Vorgang gilt
        Note over Audit: nachholen, bevor Neues möglich ist
    end
    opt Störung oder überfällige Frist
        Audit->>App: Eskalation an die erste Stufe
        opt niemand nimmt sie rechtzeitig entgegen
            Audit->>App: Eskalation zusätzlich an die nächste Stufe
        end
    end
```

### Use-Case: LH-FA-17 — Start und Restore

```mermaid
sequenceDiagram
    participant Op as Betreiber
    participant Audit as Audit und Betriebssteuerung
    participant App as Anwendung
    participant Life as Bereitstellung und Entzug
    participant Bind as Adapter- und Bindungsverwaltung
    actor P1 as Erste Person
    actor P2 as Andere Person
    Audit->>Life: Entzüge und Schutz fortsetzen
    Audit->>App: Wiederherstellungsprotokoll lesen
    Audit->>Audit: mit dem eigenen Stand vergleichen
    alt stimmt überein, kein Restore angegeben
        Audit->>Life: übrige Vorgänge fortsetzen
    else Protokoll kennt mehr, kein Restore angegeben
        Audit->>Bind: Erweiterungen anhalten
        Audit-->>Op: Restore angeben
    else Restore angegeben
        Audit->>App: neuen Abschnitt des Protokolls beginnen
        Audit->>Life: belegte Enden und Sperren setzen, Unbelegtes beenden
        Audit->>P1: Unsicheres einzeln vorlegen
        P1->>Audit: bestätigen oder beenden
        P2->>Bind: Restore-Sperre freigeben
        Audit->>App: alles Geltende eintragen, Abschnitt vollständig
    end
```

### Use-Case: LH-FA-05 — Effektive Rechte prüfen

```mermaid
sequenceDiagram
    participant Life as Bereitstellung und Entzug
    participant Reg as Ressourcen und Bestand
    participant App as Anwendung
    participant Ad as Adapter
    actor G as Genehmigende Person
    Life->>Reg: Rechte des Empfängers prüfen
    Reg->>App: Konten des Empfängers im Ziel
    Reg->>Ad: effektive Rechte lesen
    Ad-->>Reg: Rechte, Wege, Vollständigkeit
    Reg-->>Life: kein Mehr, Mehr oder nicht nachgewiesen
    alt Begrenzung verlangt und nicht belegt
        Life-->>Life: nicht bereitstellen oder zurücknehmen
    else nicht verlangt
        Life-->>G: beim Antrag anzeigen
        Reg->>Reg: Mehr als Befund festhalten
    end
```

### Use-Case: LH-FA-14 — Bestand aufnehmen

```mermaid
sequenceDiagram
    participant Reg as Ressourcen und Bestand
    participant Prov as Provisionierungsanbindung
    participant Ad as Adapter
    participant Life as Bereitstellung und Entzug
    participant Audit as Audit und Betriebssteuerung
    actor P as Nicht begünstigte Person
    Reg->>Prov: Bestandslauf der BLF beginnen
    Prov-->>Reg: Abweichungen, Zahl fremder Objekte
    Reg->>Ad: privilegierte Konten und Rechte lesen
    Ad-->>Reg: Seiten, Vollständigkeit
    Reg->>Reg: einordnen
    Reg->>Life: Rechte beendeter Grants entziehen
    Reg->>Audit: Befunde melden und eskalieren
    P->>Reg: hinnehmen mit Begründung und Ende
    Note over Reg: Fremdes ändert PAM nicht
```

### Use-Case: LH-FA-01 — Ressource registrieren

```mermaid
sequenceDiagram
    actor P as Berechtigte Person
    participant Reg as Ressourcen und Bestand
    participant Bind as Adapter- und Bindungsverwaltung
    participant Src as BLF-Provisionierung oder Adapter
    participant Audit as Audit und Betriebssteuerung
    P->>Reg: Bindung, Klasse, Schlüssel, Art
    Reg->>Bind: Bindung freigegeben, Ressource im Bereich?
    Bind-->>Reg: ja
    Reg->>Src: stabile Kennung lesen
    Src-->>Reg: genau eine, mehrere oder nicht lesbar
    alt eindeutig, oder der Adapter bietet kein Lesen an
        Reg->>Audit: Registrierung festhalten
        Reg-->>P: registriert, belegt oder ohne belegte Kennung
    else mehrdeutig oder Lesen gescheitert
        Reg-->>P: abgewiesen
    end
    Note over Reg: gibt keinen Zugang, Kennung wird regelmäßig neu gelesen
```

### Use-Case: LH-FA-19 — Gemeinsam mit anderen Fachdomänen freigeben

```mermaid
sequenceDiagram
    participant Life as Bereitstellung und Entzug
    participant App as Anwendung
    participant Dom as Andere Fachdomäne
    participant Prov as Provisionierungsanbindung
    participant Cred as Credentials und Sitzungen
    Life->>App: Bedarf anmelden
    App->>Dom: in deren Vertrag übersetzen
    Note over Dom: entscheidet nach eigenen Regeln
    Life->>App: Stand abfragen
    App-->>Life: bestätigt, mit Zeitpunkt
    Life->>Prov: Teile bereitstellen, die Zugang geben
    Prov->>Life: verifiziert
    Life->>App: Stand erneut abfragen
    App-->>Life: bestätigt
    Life-->>App: bereit
    alt Voraussetzung fällt weg
        App-->>Life: Stand nicht mehr bestätigt
        Life-->>App: nicht mehr bereit, Eskalation
        Life->>Cred: nichts Neues, Bestehendes nach freigegebener Regel
        Life->>Prov: je nach Regel Rechte zurücknehmen
    else Grant endet
        Life->>Prov: eigene Rechte entziehen
        Life->>App: Bedarf abmelden
        Prov->>Life: Fehlen verifiziert
        App-->>Life: beendet oder von anderen weiter gebraucht
        Life-->>App: vollständig entzogen
    end
```

## 5. Fehlermodelle und Resilienz

| Fehlerquelle | Behandlung | Sichtbar als |
|---|---|---|
| Unbekannter Ausgang, dauerhafter Sollzustand | `ARC-012` sperrt die Ressource und gleicht ab | Auftragszustand, Exposition |
| Wechsel nicht prüfbar oder nicht abschließbar | `ARC-006` gibt den Vorgang erst auf, wenn zwei nicht begünstigte Personen ihn beenden; alle Generationen bleiben gesichert | unbekannter Stand, Exposition, Eskalation |
| Unbekannter Ausgang, Credential oder Sitzung | `ARC-006` klärt, wiederholt nicht automatisch | offener Vorgang, Exposition |
| Aufzeichnung oder Beobachtung von Sitzungen fällt aus | `ARC-006` lässt nichts Neues zu, was sie braucht, und begrenzt oder beendet laufende Sitzungen nach der vorab freigegebenen Regel | Exposition, Eskalation |
| Wechsel im Ziel gelungen, Verbraucher nicht umgestellt | `ARC-006` zeigt den Teilzustand je Verbraucher und folgt der vorab freigegebenen Regel; die alte Generation wird nie wieder eingesetzt | Teilzustand, Eskalation |
| Credential-Speicher nicht erreichbar | Vor dem Schreibaufruf beginnt `ARC-006` ihn nicht; danach wiederholt es das Umstellen im Speicher, und Verbraucher lesen solange die alte Generation | offener Vorgang, Teilzustand, Eskalation |
| Zielsystem nicht erreichbar | `ARC-005` sperrt neue Zugriffe, `ARC-004` führt offene Entzüge weiter | Freigabesperre, Eskalation |
| Umgebung oder Nachweis passt nicht mehr | `ARC-005` sperrt neue Zugriffe und hält Erweiterungen in der BLF an | Freigabesperre mit Code |
| Ziel weicht vom Sollzustand ab | `ARC-016` meldet und legt Entscheidungen vor; nichts wird von selbst wiederhergestellt | Abweichung, Eskalation |
| Empfänger darf im Ziel mehr als genehmigt, oder das ist nicht lesbar | `ARC-016` stellt es fest; ist die Begrenzung verlangt, stellt `ARC-004` nichts bereit und folgt bei einem laufenden Grant der Entzugsvorgabe | Befund, Eskalation, Code |
| Bestandslauf unvollständig oder überfällig | `ARC-016` schließt nichts aus Fehlendem und eskaliert; Grants mit verlangter Begrenzung entstehen nicht neu | Alter und Umfang des Bestands, Code |
| Ressource trägt eine andere Kennung als registriert | `ARC-016` meldet; `ARC-003` und `ARC-004` lassen nichts Neues zu, Laufendes bleibt bis zu seinem Ende oder Widerruf; zwei nicht begünstigte Personen entscheiden über die neue Kennung | Eskalation, Code |
| Nachweis des Aufrufers fehlt, ist abgelaufen oder passt nicht zum Empfänger | `ARC-001` weist ab, bevor ein Ziel aufgerufen wird | Code, Audit |
| Konto des Empfängers mehrdeutig oder nicht lesbar | `ARC-003` lässt keinen Grant entstehen, der ihm ein Recht gibt | Code |
| Ressource fremd oder im Ziel durch eine gleichnamige ersetzt | `ARC-012` schreibt nicht; `ARC-016` meldet und führt die Übernahme durch zwei Personen | Exposition, Eskalation |
| Kennung einer Ressource im Ziel verloren | `ARC-012` schreibt nicht; `ARC-016` meldet und zeigt einer berechtigten Person den erwarteten Wert | Exposition, Eskalation |
| Adapter unverträglich | `ARC-005` bindet ihn nicht ein; die Installation startet | Code der Adapterprüfung, Freigabesperre, offene Entzüge als Exposition |
| Adapter gesperrt oder nicht freigegeben | `ARC-005` und `ARC-012` rufen ihn nicht auf, auch nicht für Entzüge; nach dem Aufheben läuft die Arbeit weiter | Freigabesperre, Kennung der Sperre, Exposition |
| Adapter kehrt nicht zurück, Nachfolge hilft nicht oder ist nicht gewollt | `ARC-005` legt die Bindung mit offenem Rest still, wenn zwei nicht begünstigte Personen ihn bestätigen; `ARC-004` führt aufgegebene Entzüge weiter | Exposition, Eskalation, belegter Bereich |
| Adapter nicht erzeugbar oder anders als beschrieben | `ARC-005` und `ARC-012` rufen ihn nicht auf | Freigabesperre, Exposition |
| Adapterquelle nicht lesbar | Lesen und Entzüge laufen bis zur Frist des Betreibers weiter, alles andere schreibt nicht | Freigabesperre, danach Exposition |
| Zwingender Auditnachweis nicht speicherbar | `ARC-007` meldet und merkt Nachweise von Schutzmaßnahmen zum Nachholen vor; `ARC-003`, `ARC-004` und `ARC-006` beginnen nichts Neues, bis alle nachgeholt und Lücken geschlossen sind, außer in einem Notfall; Entzüge laufen weiter | Nachweislücke, Eskalation |
| Nachweis fehlt oder ist verändert | `ARC-007` zeigt den Vorgang als nicht belegt; Zugriffe laufen weiter, bis eine berechtigte Person sie sperrt; zwei Personen schließen den Befund | ungültiger Nachweis, Eskalation, Code |
| Eskalation bleibt ohne Reaktion | `ARC-007` meldet sie zusätzlich der nächsten Stufe; ohne einen festgelegten Empfänger entsteht außer im Notfall kein neuer Grant, und PAM gibt keine Regel und keine Bindung frei | Eskalation, Code |
| Audit fällt während oder vor einem Notfall aus | `ARC-007` schreibt in die vorab freigegebene Ersatzablage und überträgt später; ohne sie beginnt oder bleibt kein Notfallzugang | Nachweislücke, Eskalation |
| Zugang nach einem Notfall nicht nachweislich beendet | `ARC-003` hält jeden Notfallweg zu diesem Ziel gesperrt, `ARC-004` und `ARC-006` führen Entzug und Wechsel weiter | Weg nicht bereit, Exposition, Eskalation |
| Zeitlage unklar | `ARC-005` und `ARC-004` geben nichts Neues frei | Freigabesperre |
| Betriebsgrenze überschritten | `ARC-007` meldet Grenze und Messwert, bei Grenzen der ganzen Installation allein der Anwendung für den Betreiber; nichts wird gesperrt oder abgebrochen | Betriebssicht, Metrik, Eskalation oder Meldung, Code |
| Empfänger für Metriken, Logs und Spans fällt aus | Kein Vorgang wartet darauf oder ändert sich; Nachweise und Meldungen laufen getrennt davon | fehlende Messwerte beim Empfänger |
| Zugriffsvorgaben widersprechen sich | `ARC-003` meldet, nimmt keinen betroffenen Antrag an und gibt keinen betroffenen Grant neu frei; Schutzmaßnahmen laufen weiter | Konflikt, Code |
| Mitgliedschaft in einer Gruppe nicht lesbar | `ARC-003` lässt keinen neuen Grant entstehen; bestehende laufen bis zu ihrem Ende | Eskalation, Code |
| Überprüfung ohne Entscheidung abgelaufen | `ARC-003` beendet Grants und lässt Vorgaben und Regeln ruhen; Wechselregeln, Bindungen und nach Plan Notfallregeln gelten weiter | Eskalation, Code |
| Grant nur teilweise bereitgestellt | `ARC-004` gibt keine Nutzung frei, nimmt Teile mit Zugang nach der Frist zurück und beginnt nach Behebung neu | nicht bereit, Eskalation, Code |
| Voraussetzung einer anderen Fachdomäne fehlt oder fällt weg | `ARC-004` meldet nicht oder nicht mehr bereit, `ARC-006` lässt nichts Neues zu; Bestehendes folgt der vorab freigegebenen Regel | Gesamtstatus, Eskalation, Code |
| Stand einer Voraussetzung nicht lesbar | `ARC-004` verlässt sich bis zu deren Höchstalter auf die letzte Bestätigung, danach wie zuvor, aber Bestehendes bleibt | unbekannter Teil im Gesamtstatus, Eskalation |
| Andere Fachdomäne bestätigt das Ende nicht | `ARC-004` entzieht den eigenen Teil unabhängig davon und führt die Abmeldung weiter | Entzug ausstehend, Eskalation, Code |
| Bedarfe mehrerer Grants unvereinbar | `ARC-004` lässt den neuen Grant nicht zu; bestehende bleiben unverändert | Konflikt, Code |
| Entzug nicht vollständig belegt | `ARC-004` führt jede offene Maßnahme weiter; ein nicht beendbarer Rest endet nur durch zwei nicht begünstigte Personen | Exposition, Eskalation, Code |
| Neustart | `ARC-004` und `ARC-006` setzen zuerst Entzüge und Schutz fort; `ARC-007` vergleicht den eigenen Stand mit dem Wiederherstellungsprotokoll, erst danach folgen die übrigen offenen Vorgänge | Vorgangsstatus |
| Restore nicht angegeben | `ARC-007` erkennt ihn am Wiederherstellungsprotokoll; nichts Neues beginnt, offene Vorgänge ruhen außer Entzug und Schutz, und `ARC-005` hält Erweiterungen an, bis der Betreiber ihn angibt | Eskalation, Code |
| Wiederherstellungsprotokoll nicht beschreibbar oder zurückgesetzt | `ARC-007` meldet; nach der Frist des Betreibers oder bis zur Bestätigung durch zwei Personen entsteht nichts Neues | Eskalation, Code |
| Restore | `ARC-007` vergleicht mit dem Wiederherstellungsprotokoll; `ARC-005` gleicht Bindungen und Sperren, `ARC-004` Grants und Entzüge, `ARC-006` Übergaben, Generationen und Sitzungen mit äußeren Nachweisen ab; Unbelegtes endet oder bleibt gesperrt; Erweiterungen warten auf die Freigabe durch eine weitere Person | Freigabesperre, gesperrte Vorgänge |

## 6. Vertrauensgrenzen und Datenflüsse

Regeln dieser Sektion: Eine Vertrauensgrenze liegt dort, wo Daten oder Steuerung
von außen nach innen kreuzen. Sie sitzt an einer Schnittstelle und trägt deren
`ARC-*` aus §1 oder §3 — **keine neuen Kennungen**; ein Datenfluss ohne eigene
Schnittstelle steht bei den `ARC-*` seiner Endpunkte. **Keine Bedrohungen, kein
Minderungsstand**: Ihr Ausgang steht als `LH-*` mit Prüfung, als ADR oder als
Slice in `open/` (Baseline-Regelwerk `modul-04-adrs.md` §Bedrohung, Grenze,
Ausgang; `modul-03-spec.md` §Ziel-Form: Architektur-Sicht).

| Grenze | Außen | Innen | Was kreuzt |
|---|---|---|---|
| `ARC-001` | Personen und Workloads über die Anwendung | `ARC-003` bis `ARC-007`, `ARC-016` | Anträge, Entscheidungen, Mandant, authentisierte Subjektreferenz, die einem Workload zugeordneten Personen, Mitgliedschaften in Gruppen, Konten eines Empfängers im Ziel; nach außen bei einer Herausgabe einmalig der Wert für den Empfänger, bei einem Notfall Benachrichtigungen und, wenn das Audit ausfällt, der Ersatznachweis; Eskalationen und, nur mit eigener Berechtigung, Nachweise; Einträge des Wiederherstellungsprotokolls und zurück ihr Bestand |
| `ARC-002` | Adaptercode Dritter im selben Prozess | `ARC-005`, `ARC-006`, `ARC-016` | Profil, Umgebungsmerkmale, Vorschau vorhandener Ressourcen, Konten und effektive Rechte, Ergebnisse, Lease- und Sitzungsreferenzen; nach außen Aufrufe und die Werte, die der laufende Aufruf braucht: Zugänge des Adapters und bei einem Credential-Wechsel die gewechselten Credentials; nach innen der Wert eines dynamisch erzeugten Credentials |
| `ARC-010` | Betreiber über die Komposition | `ARC-005` | Zielinstanzen, Zeitgrenzen und Transporteinstellungen bei jedem Start, nach einem Restore dessen Angabe, bei Bedarf erneut, und die Zuordnung der Zugänge nach dem Vergleich der Stände; im Betrieb hinterlegte SSH-Schlüssel der Ziele, Adapterfreigaben und Adaptersperren aus der Adapterquelle |
| `ARC-013` | Zielsystem im Netz | Adapter | Istzustand und Bestätigungen; nach außen Schreibaufrufe |
| `ARC-008` | BLF-Provisionierung | `ARC-004`, `ARC-005`, `ARC-016` | Bedarfe und Bindungen; zurück Rückfragen, Auftragsergebnisse, Abweichungen |
| `ARC-014` | Betreiber und Credential-Dienst | `ARC-005`, `ARC-006`, BLF, Adapter | Referenzen und Zustand der Generationen; `ARC-005` löst nur lesende Zugänge der Umgebungs-, Vorschau- und Rechteabfrage für den laufenden Aufruf des Adapters auf, der Adapter im Auftrag der BLF die schreibenden dauerhafter Sollzustände, `ARC-006` die eines Credential-Wechsels für den laufenden Aufruf des Adapters und die eines herausgegebenen Credentials für die laufende Übergabe; Werte nur zum Aufruf |
| `ARC-015` | Andere Fachdomänen | `ARC-004`, über die Anwendung und `ARC-001` | Status geforderter Voraussetzungen; nach außen An- und Abmelden eines Bedarfs mit Empfänger, Ressourcen und Zeitfenster |
| `ARC-017` | Vermittler im Netz | Adapter | Stand von Zulassungen, Sitzungen und Aufzeichnung, Aufzeichnungsreferenzen; nach außen Zulassen, Zurückziehen und Beenden, nie das Credential des Zielkontos |

**Mandantengrenze:** Sie verläuft durch alle Komponenten. Jeder Vorgang trägt seinen Mandanten vom authentisierten
Kontext an `ARC-001` bis zur Adapterinstanz. Eine Adapterversion bedient mehrere Mandanten; ihre Trennung ist an
`ARC-002` logisch, nicht technisch isoliert.

**Klartext eines Credentials** kreuzt bei einem Wechsel die Grenzen vom Credential-Dienst zum Adapter und vom Adapter
zum Ziel. Der Kern löst die Referenz für den Adapter auf und reicht den Wert dabei nur an den laufenden Aufruf durch; er
speichert, verwendet und protokolliert ihn nicht. Ebenso reicht er die Zugänge durch, mit denen der Adapter Aufrufe von
PAM ausführt. Die Zugänge für Aufträge der BLF löst der Adapter selbst beim Credential-Dienst auf, über den Anschluss,
den ihm der Betreiber gibt; sie kreuzen den Kern nicht. Bei einer Herausgabe kommt der Klartext vom Credential-Dienst
oder, bei einem dynamischen Credential, vom Adapter in den Kern. Der Kern reicht ihn ebenso nur durch, einmal über
`ARC-001` an die Anwendung; sie stellt ihn dem Empfänger zu (`LH-FA-06`). Bei einer vermittelten Sitzung holt der
Vermittler das Credential des Zielkontos selbst beim Credential-Dienst; es kreuzt weder den Kern noch die Anwendung
(`LH-FA-08`). Im Fachmodell, in Aufträgen, Audit und Logs steht er nie (`LH-QA-03`).
