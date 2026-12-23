# ADR-0001: Modulschnitt mit eigener Provisionierungsanbindung

**Status:** Proposed

**Datum:** 2026-12-23

**Autor:** Claude (Architect)

**Bezug:** [`LH-QA-06`](../../../spec/lastenheft.md#lh-qa-06--architektur-und-unabhängigkeit),
[`LH-FA-12`](../../../spec/lastenheft.md#lh-fa-12--provisionierung-und-interaktive-operationen),
[`LH-FA-18`](../../../spec/lastenheft.md#lh-fa-18--produktunabhängige-integration),
[`LH-FA-19`](../../../spec/lastenheft.md#lh-fa-19--einbettung-und-komposition),
[`LH-QA-08`](../../../spec/lastenheft.md#lh-qa-08--adapterkonformität),
[`LH-RB-01`](../../../spec/lastenheft.md#lh-rb-01--plattform),
[`LH-RB-02`](../../../spec/lastenheft.md#lh-rb-02--generische-provisionierung)

**Schärft:** `ARC-001` bis `ARC-009` und `ARC-016` in
[architecture.md §1](../../../spec/architecture.md#1-komponenten-übersicht) und die Import-Regeln in
[architecture.md §2](../../../spec/architecture.md#2-schichten-und-constraints)

**Regeln:** Baseline-Regelwerk `modul-04-adrs.md` §Ziel-Form: ADR (MADR).

---

## Kontext

Open PAM hat noch keinen Code. Der Modulschnitt legt fest, was eine einbettende Anwendung, ein extern entwickelter
Adapter und die BLF-Provisionierung voneinander sehen. Vier Vorgaben bestimmen ihn:

- keine Pflichtabhängigkeit von IAM oder NET, keine Modulzyklen, kein Produktclient im fachlichen Kern und keine zweite
  Provisionierungsengine (`LH-QA-06`);
- Adapter entscheiden nicht über Genehmigungen, Konflikte oder Abschwächungen (`LH-FA-12`);
- ein unabhängig entwickelter Adapter ist allein mit veröffentlichten Verträgen und dem Testkit prüfbar (`LH-QA-08`);
- eine Zielbindung, die nur Fähigkeiten für Credentials oder Sitzungen verlangt, führt keinen Sollzustand über die BLF;
  auch ihr Bereich wird dort vorgelegt und auf Überschneidung geprüft (`LH-FA-18.a`).

**Annahme:** Die BLF veröffentlicht `blf-api` und `blf-provisioning-api` als getrennte Artefakte
(`open-iam:SPEC-674` Nr. 1). Ihr Provisionierungsvertrag ändert sich voraussichtlich noch; `spec/specification.md` §6
nennt offene Punkte.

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
3. **Typen der BLF-Provisionierung.** `open-pam-api` und der Kern verwenden deren Datentypen, etwa Ressourcenklasse und
   Verwaltungsbereich. Ports der BLF-Provisionierung ruft allein `open-pam-provisioning` auf und setzt allein dieses
   Modul um. Fähigkeiten definiert `open-pam-adapter-api`; `open-pam-api` nutzt dieselben Typen.
4. **Adapter** liegen außerhalb dieser Module. Sie verwenden `open-pam-adapter-api`, `blf-provisioning-api` und
   `blf-api`, nie `open-pam-api` oder `open-pam-core`. `open-pam-adapter-api` enthält nur Datentypen und
   Schnittstellen, keine Umsetzung, und bringt außer diesen beiden BLF-Modulen kein Framework-Modul mit.
5. **Komposition.** Die einbettende Anwendung fügt Kern, Provisionierungsanbindung, Adapter und die ausführende
   Bibliothek `blf-provisioning` ausdrücklich zusammen. Ohne `open-pam-provisioning` und `blf-provisioning` ist
   keine Bindung freigebbar, auch keine ohne BLF-Anteil.
6. **Tests.** `open-pam-testkit` prüft die PAM-Verträge eines Adapters. Die Vertragsfälle des Connectors liefert die BLF
   mit `blf-testing` (`open-iam:SPEC-682`). Den gleichzeitigen Betrieb mehrerer Adapter prüft Open PAM selbst.

## Verglichene Alternativen

| Option | Pro | Contra |
|---|---|---|
| A — Nichts festlegen, Schnitt mit dem ersten Code | Kein Aufwand vorab | Adapterverträge und Kern verwachsen; `LH-QA-06` ist erst spät prüfbar |
| B — Ein Modul mit Paketen | Einfachste Auslieferung | Ein Adapter sieht den ganzen Kern; Grenzen hängen an Disziplin statt am Build |
| C — Vier Module, Anbindung im Kern | Ein Modul und eine interne Schnittstelle weniger | Jede Änderung an Ports der BLF-Provisionierung erzwingt eine neue Fassung des Moduls mit den fachlichen Entscheidungen |
| D — Eine gemeinsame API für Anwendung und Adapter | Nur ein Vertragsartefakt | Adapter sehen Anträge und Genehmigungen; jede Änderung für Anwendungen bricht möglicherweise Adapter |
| **E — Fünf Module (gewählt)** | Grenzen im Build prüfbar; Vertragsänderungen der BLF treffen vor allem ein Modul | Ein Modul und eine interne Schnittstelle mehr; fünf Artefakte zu veröffentlichen |

## Konsequenzen

- Positiv: Adapterentwickler brauchen nur die beiden Verträge und deren Testkits, nicht den Kern.
- Positiv: Der Kern ist ohne BLF-Provisionierung und ohne Zielsystem testbar.
- Negativ: Ändern sich die Datentypen aus Nr. 3, trifft das auch beide PAM-APIs, den Kern und alle Adapter.
- Negativ: Die interne Schnittstelle zwischen Kern und Anbindung ist zu pflegen.
- Bindung: `open-iam:SPEC-674` Nr. 1 a) erlaubt einem Connector neben `blf-provisioning-api` ein Vertragsmodul seiner
  eigenen Fachdomäne. `open-pam-adapter-api` ist dieses Modul; über `AdapterInstanceLookup`
  ([`SPEC-005`](../../../spec/specification.md)) liest der Connector seine Konfiguration. Es darf deshalb weder eine
  Umsetzung noch eine fachliche Entscheidung enthalten und vom Framework nur von `blf-api` und `blf-provisioning-api`
  abhängen.
- Bindung: Ob ein Adapter zugelassen ist, beantwortet `open-pam-provisioning` der BLF (`open-iam:SPEC-674` Nr. 3 g)) mit
  der Entscheidung aus dem Kern. Diese Umsetzung ist kein Connector und braucht kein eigenes Modul. Die Schnittstelle
  zur Adapterquelle des Betreibers gehört zu `open-pam-api`; die einbettende Anwendung setzt sie um.
- **Zu klären:** Vertrag und Modul des geschützten Übergabepfads für Credentials im Klartext (`LH-FA-06`) sind nicht
  festgelegt. Er kann eine weitere Kante zwischen Anwendung und Adapter verlangen.
- Folgepflicht: Abhängigkeitsprüfung im Build, sobald Module angelegt sind.

## Fitness Function

Es gibt noch keinen Build; ein Make-Target entsteht mit den ersten Modulen.

| Tooling | Regel | Make-Target |
|---|---|---|
| Abhängigkeitsprüfung im Build | Zwischen Modulen nur die direkten Kanten der Tabelle oben; keine Zyklen; keine Kante auf IAM, NET oder Produktclients | — |
| Architekturprüfung auf Importe | Wo die Tabelle „Datentypen“ nennt, keine Ports; in `open-pam-adapter-api` keine Umsetzung | — |
| Unabhängiger Consumer-Test | Anwendung ohne IAM und NET; Testadapter allein gegen Adapterverträge und Testkits; mehrere Adapter gleichzeitig | — |

**Grenze:** Der Build von Open PAM erreicht extern entwickelte Adapter nicht. Dass sie weder `open-pam-api` noch
`open-pam-core` verwenden, prüft deren eigener Build.

## Re-Evaluierungs-Trigger

- Die BLF schneidet `blf-provisioning-api` anders oder veröffentlicht die Datentypen aus Nr. 3 getrennt.
- `open-iam:SPEC-674` Nr. 1 a) lässt ein Vertragsmodul der eigenen Fachdomäne nicht mehr oder nur enger zu.
- Der Vertrag des Übergabepfads für Credentials verlangt eine Kante, die die Tabelle nicht enthält.
- Die interne Schnittstelle zwischen Kern und Anbindung bildet die BLF-Verträge nur noch eins zu eins ab.

## Geschichte

| Datum | Ereignis | Verweis |
|---|---|---|
| 2026-12-23 | Proposed | — |

Nach `Accepted` wird diese Datei **nicht mehr inhaltlich überschrieben**. Spätere Korrekturen oder Schärfungen entstehen
als neue ADR mit `Supersedes` (Baseline-Regelwerk `modul-04-adrs.md` §Hard Rule für Accepted-ADRs).
