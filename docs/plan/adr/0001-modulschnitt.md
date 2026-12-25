# ADR-0001: Modulschnitt mit eigener Provisionierungsanbindung

**Status:** Proposed

**Datum:** 2026-12-23

**Autor:** Claude (Architect)

**Bezug:** [`LH-QA-06`](../../../spec/lastenheft.md#lh-qa-06--architektur-und-unabhängigkeit),
[`LH-FA-01`](../../../spec/lastenheft.md#lh-fa-01--privilegierte-ressourcen-und-subjekte),
[`LH-FA-02`](../../../spec/lastenheft.md#lh-fa-02--privilegierte-zugriffsvorgaben),
[`LH-FA-03`](../../../spec/lastenheft.md#lh-fa-03--beantragung-und-genehmigung),
[`LH-FA-04`](../../../spec/lastenheft.md#lh-fa-04--just-in-time-access),
[`LH-FA-05`](../../../spec/lastenheft.md#lh-fa-05--just-enough-access),
[`LH-FA-06`](../../../spec/lastenheft.md#lh-fa-06--credential-verwaltung-und-herausgabe),
[`LH-FA-07`](../../../spec/lastenheft.md#lh-fa-07--credential-rotation),
[`LH-FA-08`](../../../spec/lastenheft.md#lh-fa-08--session-governance),
[`LH-FA-09`](../../../spec/lastenheft.md#lh-fa-09--notfallzugriff),
[`LH-FA-10`](../../../spec/lastenheft.md#lh-fa-10--entzug-und-verbleibende-exposition),
[`LH-FA-11`](../../../spec/lastenheft.md#lh-fa-11--sollzustand-und-gemeinsame-ressourcen),
[`LH-FA-12`](../../../spec/lastenheft.md#lh-fa-12--provisionierung-und-interaktive-operationen),
[`LH-FA-14`](../../../spec/lastenheft.md#lh-fa-14--bestandsaufnahme-und-drift),
[`LH-FA-15`](../../../spec/lastenheft.md#lh-fa-15--rezertifizierung),
[`LH-FA-16`](../../../spec/lastenheft.md#lh-fa-16--audit-und-betriebssteuerung),
[`LH-FA-17`](../../../spec/lastenheft.md#lh-fa-17--neustart-und-restore),
[`LH-FA-18`](../../../spec/lastenheft.md#lh-fa-18--produktunabhängige-integration),
[`LH-FA-19`](../../../spec/lastenheft.md#lh-fa-19--einbettung-und-komposition),
[`LH-QA-05`](../../../spec/lastenheft.md#lh-qa-05--zeitliche-sicherheitsgrenzen),
[`LH-QA-07`](../../../spec/lastenheft.md#lh-qa-07--veröffentlichungsqualität),
[`LH-QA-08`](../../../spec/lastenheft.md#lh-qa-08--adapterkonformität),
[`LH-QA-09`](../../../spec/lastenheft.md#lh-qa-09--beobachtbarkeit-und-datenschutz),
[`LH-QA-10`](../../../spec/lastenheft.md#lh-qa-10--betriebsgrenzen),
[`LH-RB-01`](../../../spec/lastenheft.md#lh-rb-01--plattform),
[`LH-RB-02`](../../../spec/lastenheft.md#lh-rb-02--generische-provisionierung)

**Schärft:** `ARC-001` bis `ARC-009` und `ARC-016` in
[architecture.md §1](../../../spec/architecture.md#1-komponenten-übersicht), die Import-Regeln in
[architecture.md §2](../../../spec/architecture.md#2-schichten-und-constraints), `ARC-010` und
`ARC-017` in [architecture.md §3](../../../spec/architecture.md#3-externe-abhängigkeiten) und der Weg
des Klartexts bei einem Wechsel in
[architecture.md §6](../../../spec/architecture.md#6-vertrauensgrenzen-und-datenflüsse)

**Regeln:** Baseline-Regelwerk `modul-04-adrs.md` §Ziel-Form: ADR (MADR).

---

## Kontext

Open PAM hat noch keinen Code. Der Modulschnitt legt fest, was eine einbettende Anwendung, ein extern entwickelter
Adapter und die BLF-Provisionierung voneinander sehen. Vier Vorgaben bestimmen ihn:

- keine Pflichtabhängigkeit von IAM oder NET, keine Modulzyklen, kein Produktclient im fachlichen Kern und keine zweite
  Provisionierungsengine (`LH-QA-06`);
- Adapter entscheiden nicht über Genehmigungen, Konflikte oder Abschwächungen (`LH-FA-12`);
- ein unabhängig entwickelter Adapter ist gegen das veröffentlichte Testkit prüfbar, ohne den Kern von Open PAM
  (`LH-QA-08`);
- eine Zielbindung, die nur Fähigkeiten für Credentials oder Sitzungen verlangt, führt keinen Sollzustand über die BLF;
  auch ihr Bereich wird dort vorgelegt und auf Überschneidung geprüft (`LH-FA-18.a`).

**Annahmen:**

- Die BLF veröffentlicht `blf-api` und `blf-provisioning-api` als getrennte Artefakte (`open-iam:SPEC-674` Nr. 1). Ihr
  Provisionierungsvertrag ist angenommen, aber noch nicht vollständig umgesetzt; welchen Stand Open PAM zugrunde legt
  und was das für die Freigabe von Bindungen heißt, sagt `spec/specification.md` §6.
- Ein eigenes Testmodul neben einem Adapter darf `blf-security` und das Testkit der Fachdomäne verwenden.
  `open-iam:SPEC-674` Nr. 1 a) begrenzt die Abhängigkeiten des Connectors und sagt zu einem solchen Modul nichts.
- Im Artefakt eines Connectors darf auch ein schreibender Vertrag der Fachdomäne liegen, etwa für den Wechsel von
  Credentials. `open-iam:SPEC-674` Nr. 1 a) nennt dort ausdrücklich nur eine lesende Abfrage.

## Entscheidung

Wir wählen **fünf Module mit einem eigenen Modul für die Anbindung an die BLF-Provisionierung**.

| Modul | Verantwortung | Erlaubte direkte Kanten |
|---|---|---|
| `open-pam-api` | Schnittstellen und Typen für die einbettende Anwendung | `blf-api`; Datentypen aus `open-pam-adapter-api` und `blf-provisioning-api` |
| `open-pam-adapter-api` | Verträge und Typen für Adapter | `blf-api`, `blf-provisioning-api` |
| `open-pam-core` | Fachliche Entscheidungen und Lebenszyklen | beide PAM-APIs, `blf-api`; Datentypen aus `blf-provisioning-api` |
| `open-pam-provisioning` | Übersetzung zwischen Kern und BLF-Provisionierung | `open-pam-core`, beide PAM-APIs, `blf-api`, `blf-provisioning-api` |
| `open-pam-testkit` | Simuliertes Ziel und Vertragstests für die PAM-Verträge | `open-pam-adapter-api`, `blf-api`, `blf-provisioning-api` |

1. **Richtung.** `open-pam-core` nennt den Bedarf an Provisionierung als eigene interne Schnittstelle;
   `open-pam-provisioning` setzt sie um. Der Kern hängt nicht von diesem Modul ab. Die Schnittstelle ist im Artefakt
   sichtbar, gehört aber nicht zum öffentlichen Vertrag.
2. **Fachliche Hoheit.** `open-pam-provisioning` setzt die Verträge um, über die die BLF bei PAM zurückfragt, und holt
   jede Antwort aus dem Kern. Es entscheidet nichts selbst.
3. **Typen und Ports der BLF.** `open-pam-api` und der Kern verwenden Datentypen der BLF-Provisionierung, etwa
   Ressourcenklasse, Verwaltungsbereich, Zeitgrenzen und Transporteinstellungen. Von den PAM-Modulen ruft allein
   `open-pam-provisioning` Ports der BLF-Provisionierung auf und setzt sie um. Ausgenommen ist `TargetConnector`: Ihn
   setzt der Adapter um, und `open-pam-testkit` darf ihn für ein simuliertes Ziel umsetzen und im Test aufrufen. Die
   Verträge der Transportabsicherung (`TransportSecurityFactory`, `TransportSecurity`, `SshSecurity`) liegen in
   `blf-api`; ihre Umsetzung in `blf-security` sieht kein PAM-Modul. Fähigkeiten definiert `open-pam-adapter-api`;
   `open-pam-api` nutzt dieselben Typen.
4. **Adapter** liegen außerhalb dieser Module. Sie verwenden `open-pam-adapter-api`, `blf-provisioning-api` und
   `blf-api`, nie `open-pam-api` oder `open-pam-core`. `open-pam-adapter-api` enthält nur Datentypen und
   Schnittstellen, keine Umsetzung, und bringt außer diesen beiden BLF-Modulen kein Framework-Modul mit.
5. **Komposition.** Die einbettende Anwendung fügt Kern, Provisionierungsanbindung, Adapter und die ausführende
   Bibliothek `blf-provisioning` ausdrücklich zusammen. Der Einstieg dafür liegt in `open-pam-core` und gehört zum
   öffentlichen Vertrag: Er nimmt je Adapter Beschreibung, Artefaktdatei und die Funktion an, die ihn erzeugt.
   `open-pam-api` nennt deshalb keine Schnittstelle aus `open-pam-adapter-api`. `open-pam-provisioning` hat einen
   eigenen öffentlichen Einstieg: Er nimmt den zusammengefügten Kern entgegen und liefert der Anwendung, was sie an
   `blf-provisioning` übergibt, etwa `ConnectorBinding` und die Zulassung der Adapter; danach erhält es die Ports der
   BLF-Provisionierung, die es aufruft. Die interne Schnittstelle aus Nr. 1 steht in keiner öffentlichen Signatur.
   Außerdem bindet die Anwendung die Umsetzung der `TransportSecurityFactory`, den `SecretProvider` für Aufrufe von PAM,
   die Adapterquelle und, für den Wechsel von Credentials, den Credential-Speicher und, für technische Dienste als
   Empfänger oder Verbraucher, die Abfrage der ihnen zugeordneten Personen ein, für Notfallregeln Ersatznachweis und
   Benachrichtigung, den Kanal für Eskalationen samt ihren Empfängern, das Wiederherstellungsprotokoll, die
   Zeitquelle, die Meldung überschrittener Grenzen an den Betreiber, für Vorgaben mit Gruppen die Abfrage der
   Mitgliedschaft, für Rechte an Konten der Empfänger die Abfrage dieser Konten und, für
   Voraussetzungen anderer Fachdomänen, je Quelle deren Anschluss, und übergibt PAM nach jedem Start den Bericht der
   Initialisierung der BLF. Einem Adapter mit Connector gibt sie beim Erzeugen einen eigenen `SecretProvider` für die
   Aufträge der BLF. Ohne `open-pam-provisioning` und `blf-provisioning` ist keine Bindung freigebbar, auch keine ohne
   BLF-Anteil; ohne diese beiden, `TransportSecurityFactory`, `SecretProvider` für Aufrufe von PAM, Adapterquelle,
   Zeitquelle oder Meldung an den Betreiber ist die Komposition nicht betriebsbereit.
6. **Tests.** `open-pam-testkit` prüft die PAM-Verträge eines Adapters, auch über gesicherte Verbindungen. Der Testlauf
   ist ein eigenes Testmodul neben dem Adapter: Es verwendet `open-pam-testkit`, `blf-testing` und, für die Umsetzung
   der `TransportSecurityFactory`, `blf-security`. Der Adapter selbst hängt davon nicht ab, und das Testkit kennt nur
   den Vertrag der Factory aus `blf-api`. Die Vertragsfälle des Connectors liefert die BLF mit `blf-testing`
   (`open-iam:SPEC-682`). Den gleichzeitigen Betrieb mehrerer Adapter prüft Open PAM selbst. Die Tabelle gilt für die
   ausgelieferten Module; Tests von Open PAM selbst dürfen weitere Module verwenden.

## Verglichene Alternativen

| Option | Pro | Contra |
|---|---|---|
| A — Nichts festlegen, Schnitt mit dem ersten Code | Kein Aufwand vorab | Adapterverträge und Kern verwachsen; `LH-QA-06` ist erst spät prüfbar |
| B — Ein Modul mit Paketen | Einfachste Auslieferung | Ein Adapter sieht den ganzen Kern; Grenzen hängen an Disziplin statt am Build |
| C — Vier Module, Anbindung im Kern | Ein Modul und eine interne Schnittstelle weniger | Jede Änderung an Ports der BLF-Provisionierung erzwingt eine neue Fassung des Moduls mit den fachlichen Entscheidungen |
| D — Eine gemeinsame API für Anwendung und Adapter | Nur ein Vertragsartefakt | Adapter sehen Anträge und Genehmigungen; jede Änderung für Anwendungen bricht möglicherweise Adapter |
| **E — Fünf Module (gewählt)** | Grenzen im Build prüfbar; Vertragsänderungen der BLF treffen vor allem ein Modul | Ein Modul und eine interne Schnittstelle mehr; fünf Artefakte zu veröffentlichen |

## Konsequenzen

- Positiv: Adapterentwickler brauchen nur die beiden Verträge und deren Testkits, im Testmodul dazu `blf-security`, nie
  den Kern.
- Positiv: Der Kern ist ohne BLF-Provisionierung und ohne Zielsystem testbar.
- Negativ: Ändern sich die Datentypen aus Nr. 3, trifft das auch beide PAM-APIs, den Kern und alle Adapter.
- Negativ: Die interne Schnittstelle zwischen Kern und Anbindung ist zu pflegen.
- Bindung: `open-iam:SPEC-674` Nr. 1 a) erlaubt einem Connector neben `blf-provisioning-api` ein Vertragsmodul seiner
  eigenen Fachdomäne. `open-pam-adapter-api` ist dieses Modul; über `AdapterInstanceLookup`
  ([`SPEC-005`](../../../spec/specification.md#spec-005--zielinstanz-adapterinstanz-und-zugangsdaten)) liest der
  Connector seine Konfiguration. Es darf deshalb weder eine Umsetzung noch eine fachliche Entscheidung enthalten und vom
  Framework nur von `blf-api` und `blf-provisioning-api` abhängen.
- Bindung: Zieladresse, Zugangsdaten, Verwaltungsumfang, Klassen und Operationen nimmt der Connector allein aus
  `TargetSession` und Auftrag (`open-iam:SPEC-674` Nr. 1 a)), Zeitgrenzen und Transporteinstellung aus der
  `TargetSession` (`open-iam:SPEC-678` Nr. 1), nichts davon über `open-pam-adapter-api`. Für Abfragen und
  Credential-Wechsel erhält der übrige Adapter seine Angaben von PAM (`InstanceView`,
  [`SPEC-005`](../../../spec/specification.md#spec-005--zielinstanz-adapterinstanz-und-zugangsdaten)). Die Referenzen
  der `TargetSession` löst der Connector über einen eigenen `SecretProvider` auf, den ihm der Betreiber beim Erzeugen
  gibt und auf die Zuordnungen dieses Adapters beschränkt; diese Werte laufen nicht über PAM.
- Bindung: Ob ein Adapter zugelassen ist, beantwortet `open-pam-provisioning` der BLF (`open-iam:SPEC-674` Nr. 3 g)) mit
  der Entscheidung aus dem Kern. Diese Umsetzung ist kein Connector und braucht kein eigenes Modul. Die Schnittstelle
  zur Adapterquelle des Betreibers gehört zu `open-pam-api`; die einbettende Anwendung setzt sie um.
- Bindung: Die Schnittstelle zum Credential-Speicher des Betreibers
  ([`SPEC-042`](../../../spec/specification.md#spec-042--credential-speicher)) gehört zu `open-pam-api`, der Vertrag für
  den Wechsel eines Credentials ([`SPEC-043`](../../../spec/specification.md#spec-043--wechselvertrag)) zu
  `open-pam-adapter-api`. Der Kern speichert, verwendet und protokolliert keinen Wert. Er setzt für Aufrufe von PAM den
  begrenzten `SecretProvider` des Adapters um und reicht den Wert darin nur an den laufenden Aufruf durch. Eine weitere
  Kante braucht der Wechsel nicht.
- Bindung: Der Empfangsvertrag, über den die Anwendung ein herausgegebenes Credential annimmt
  ([`SPEC-055`](../../../spec/specification.md#spec-055--empfangsvertrag)), und die Abfrage der Personen, die einem
  technischen Dienst zugeordnet sind ([`SPEC-063`](../../../spec/specification.md#spec-063--zuordnung-eines-workloads)),
  gehören zu `open-pam-api`, der Vertrag für dynamische Credentials und deren Widerruf
  ([`SPEC-056`](../../../spec/specification.md#spec-056--ausgabevertrag)) zu `open-pam-adapter-api`. Den Wert reicht der
  Kern vom Credential-Speicher oder vom Ausgabevertrag nur an den Empfangsvertrag durch; sein Typ `SecretValue` liegt in
  `blf-api`. Eine Kante zwischen Anwendung und Adapter braucht die Herausgabe nicht.
- Bindung: Die Verträge für vermittelte Sitzungen
  ([`SPEC-068`](../../../spec/specification.md#spec-068--sitzungsverträge)) gehören zu `open-pam-adapter-api`, je
  Fähigkeit eine eigene Schnittstelle. Den Vermittler spricht allein der Adapter an; eine weitere Kante brauchen sie
  nicht.
- Bindung: Der authentisierte Kontext
  ([`SPEC-135`](../../../spec/specification.md#spec-135--authentisierter-kontext)) gehört zu `open-pam-api`; der
  Sicherheitskontext und der Nachweis darin sind Typen aus `blf-api`. Die Registrierung von Ressourcen liegt im Kern und
  liest Kennungen über die vorhandenen Verträge der Adapter und die Provisionierungsanbindung. Eine weitere Kante
  braucht beides nicht.
- Bindung: Die Abfrage der Konten eines Empfängers
  ([`SPEC-122`](../../../spec/specification.md#spec-122--konten-eines-empfängers-im-ziel)) gehört zu `open-pam-api`, die
  Rechteabfrage ([`SPEC-123`](../../../spec/specification.md#spec-123--rechteabfrage)) zu `open-pam-adapter-api`.
  Vergleichen und Einordnen liegen im Kern.
- Bindung: Der Vertrag für Voraussetzungen anderer Fachdomänen
  ([`SPEC-130`](../../../spec/specification.md#spec-130--voraussetzung-außerhalb-von-pam)) gehört zu `open-pam-api`; die
  einbettende Anwendung übersetzt ihn in den Vertrag der jeweiligen Domäne. Kein PAM-Modul bekommt dadurch eine Kante
  auf IAM oder NET. Gesamtstatus und Maßnahmen liegen im Kern.
- Bindung: Das Wiederherstellungsprotokoll
  ([`SPEC-116`](../../../spec/specification.md#spec-116--wiederherstellungsprotokoll)) gehört zu `open-pam-api`; die
  einbettende Anwendung setzt es außerhalb des Restore-Bereichs um. Ohne es gibt PAM nichts frei. Schreiben und
  Vergleichen liegen im Kern; eine weitere Kante braucht er dafür nicht.
- Bindung: Der Kanal für Eskalationen ([`SPEC-110`](../../../spec/specification.md#spec-110--eskalation)) gehört zu
  `open-pam-api`; die einbettende Anwendung setzt ihn um. Ohne Empfänger entsteht kein neuer Grant. Ebenso gehört die
  Übergabe der Ergebnisse der Kettenprüfung
  ([`SPEC-115`](../../../spec/specification.md#spec-115--ergebnis-der-kettenprüfung)) zu `open-pam-api`. Nachweise hält
  der Kern über den Arbeitsbereich aus `blf-api`, der auch das Ereignis der Audit-Kette annimmt; eine weitere Kante
  braucht er dafür nicht.
- Bindung: Der Ersatznachweis ([`SPEC-079`](../../../spec/specification.md#spec-079--ersatznachweis)) und die
  Benachrichtigung ([`SPEC-085`](../../../spec/specification.md#spec-085--benachrichtigung-im-notfall)) für den
  Notfallzugriff gehören zu `open-pam-api`; die Anwendung setzt sie um. Der Notfallzugriff selbst liegt im Kern und
  nutzt die Wege für Herausgabe, Sitzung und Bereitstellung. Eine weitere Kante braucht er nicht.
- Bindung: Die Abfrage der Mitgliedschaft in Gruppen
  ([`SPEC-091`](../../../spec/specification.md#spec-091--gruppenmitgliedschaft)) gehört zu `open-pam-api`; die Anwendung
  setzt sie um. Vorgaben, Anträge, Grants, Überprüfungen, Entzüge und Zugangssperren liegen im Kern. Eine weitere Kante
  brauchen sie nicht.
- Bindung: Zeitquelle ([`SPEC-142`](../../../spec/specification.md#spec-142--zeitquelle)) und Betriebssicht
  ([`SPEC-143`](../../../spec/specification.md#spec-143--betriebssicht)) gehören zu `open-pam-api`, ebenso die Meldung
  an den Betreiber ([`SPEC-144`](../../../spec/specification.md#spec-144--messung-einer-grenze)); die einbettende
  Anwendung setzt Zeitquelle und Meldung um. Messen liegt im Kern. Metriken, Logs und Spans gehen über den
  Port aus `blf-api`; kein PAM-Modul bekommt eine Kante auf OpenTelemetry.
- Bindung: Die fünf Module erscheinen gemeinsam unter derselben Version. Öffentlich sind `open-pam-api`,
  `open-pam-adapter-api`, `open-pam-testkit` und die Einstiege, mit denen die Anwendung PAM zusammensetzt.
- Folgepflicht: Abhängigkeitsprüfung im Build, sobald Module angelegt sind.

## Fitness Function

Es gibt noch keinen Build; ein Make-Target entsteht mit den ersten Modulen.

| Tooling | Regel | Make-Target |
|---|---|---|
| Abhängigkeitsprüfung im Build | Zwischen Modulen nur die direkten Kanten der Tabelle oben; keine Zyklen; keine Kante auf IAM, NET oder Produktclients | — |
| Architekturprüfung auf Importe | Wo die Tabelle „Datentypen“ nennt, keine Ports und Schnittstellen; außer `open-pam-provisioning` ruft kein PAM-Modul Ports der BLF-Provisionierung auf oder setzt sie um, `open-pam-testkit` allein `TargetConnector`; in `open-pam-adapter-api` keine Umsetzung | — |
| Unabhängiger Consumer-Test | Anwendung ohne IAM und NET; Testadapter allein gegen Adapterverträge, sein Testmodul gegen die Testkits und `blf-security`; mehrere Adapter gleichzeitig | — |

**Grenze:** Der Build von Open PAM erreicht extern entwickelte Adapter nicht. Dass sie weder `open-pam-api` noch
`open-pam-core` verwenden, prüft deren eigener Build.

## Re-Evaluierungs-Trigger

- Die BLF schneidet `blf-provisioning-api` anders oder veröffentlicht die Datentypen aus Nr. 3 getrennt.
- `open-iam:SPEC-674` Nr. 1 a) lässt ein Vertragsmodul der eigenen Fachdomäne nicht mehr oder nur enger zu.
- `open-iam` lässt ein Testmodul mit `blf-security` oder einen schreibenden Vertrag der Fachdomäne im Artefakt eines
  Connectors nicht zu.
- Die interne Schnittstelle zwischen Kern und Anbindung bildet die BLF-Verträge nur noch eins zu eins ab.

## Geschichte

| Datum | Ereignis | Verweis |
|---|---|---|
| 2026-12-23 | Proposed | — |
| 2026-12-24 | Entwurf an die Spezifikation und open-iam `061dc64fe` angeglichen | — |

Nach `Accepted` wird diese Datei **nicht mehr inhaltlich überschrieben**. Spätere Korrekturen oder Schärfungen entstehen
als neue ADR mit `Supersedes` (Baseline-Regelwerk `modul-04-adrs.md` §Hard Rule für Accepted-ADRs).
