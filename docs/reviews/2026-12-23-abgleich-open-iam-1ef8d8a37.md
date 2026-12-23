# Review-Report: abgleich-open-iam-1ef8d8a37 — 2026-12-23

**Review-Art:** Plan und Design — Prüfung der Entwürfe gegen Lastenheft, externen Vertrag, frühere Findings und Hard
Rules.

**Gegenstand** (uncommittet, Basis `8d38813`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `8f5cdea3fa0dffa2c9bd32260c74cd460333827db81eacd08d128718740819ad` |
| `spec/architecture.md` | `2c42a58fe18c44f4075ed3fb983241433cb51360d5e4bd8a79ddfd47ae61b6df` |
| `docs/plan/adr/0001-modulschnitt.md` | `a979ca3bf9bfb13831cba7613edc54ded76549758206f46b422db2830becc9e3` |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`
- `open-iam:SPEC-674` bis `open-iam:SPEC-682` und `open-iam:SPEC-357` am Stand `1ef8d8a37`
- Vorfassungen der drei Dateien und die Reports `2026-12-23-architektur-und-konfiguration-nachreview` und
  `2026-12-23-specification-lh-fa-18-abweichungen`
- `AGENTS.md`. Kein Finding sind die zwei offenen Punkte in §6, die Verträge des Wegs `PAM` und der Übergabepfad für
  Klartext.

Das Feld `verifizierbar` ist bei jedem Finding „nein“: Kein Gate prüft den Inhalt dieser Dateien. Im Text steht „BLF“
für den Vertrag am Stand `1ef8d8a37`.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-68 | behoben | `ReleaseCheck` meldet wegen einer Freigabesperre nie `WITHDRAWN`; Erweiterungen warten in `HELD`. Dieselbe Folge entsteht auf anderem Weg neu, siehe F-99 |
| F-69 | behoben | Ein Auftrag stellt nichts Fehlendes wieder her (`open-iam:SPEC-677` Nr. 7 b) und c)) |
| F-70 | behoben | Kein Entzug wartet mehr auf eine Entscheidung; `RESUME` nach erneuter Freigabe gilt für alle Entzüge. Andere Ursachen der Quarantäne: F-103 |
| F-71 | behoben | Eine angehaltene Erweiterung bleibt in `HELD` und läuft nach dem Ende der Sperre |
| F-74 | behoben | Die ADR nennt den Übergabepfad unter „Zu klären“ und in den Triggern |
| F-80 | behoben | Alle Kanten der Tabelle stehen im Diagramm; der Weg des Status anderer Fachdomänen ist genannt. Neue Abweichung dazu: F-115 |
| F-84 | behoben | Das Contra zu C nennt jetzt nur Nachteile, die E nicht hat |
| F-89 | behoben | Befunde wirken nur auf Bindungen mit der gelesenen Fassung; die Lesung eines Entwurfs setzt keine Sperre |
| F-90 | teilweise | Die Übernahme vergleicht `submittedBy`; die Freigabe mit BLF-Anteil nicht, siehe F-104 |
| F-91 | behoben | Ohne BLF-Anteil legt die erneute Freigabe die geprüfte Fassung fest; mit BLF-Anteil ist der Wechsel vorher ausgeschlossen |
| F-92 | behoben | Nachweise der alten Fassung zählen für den begonnenen Vorgang und seine Entzüge weiter |
| F-93 | behoben | Gestrichelte Pfeile für Datenaustausch, mit Legende |
| F-94 | behoben | `blf-api` steht für Adapter in ADR Nr. 4 und Sicht §2 |
| F-95 | behoben | `approvedEnvironment` wird mitgesetzt, andere Sperrgründe bestehen fort, Tabelle und `SPEC-027` nennen die Übernahme |
| F-96 | behoben | Übernahme Nr. 1 prüft `IDENTIFYING`; `LH-FA-18.b` nennt den Anlass |
| F-97 | behoben | Eine Fassung bleibt erhalten, „solange sie die neueste ist“ |

## Zitate

Jedes `open-iam:`-Zitat der drei Dateien nennt eine Nummer, die am Stand `1ef8d8a37` besteht und den genannten
Gegenstand regelt. Keine Nummer ist falsch. Zwei Aussagen geben den zitierten Vertrag nicht richtig wieder:

- „`RESTRICT` entfernt nur Überzähliges und ändert einen Wert nur, wenn das verengt“: Ist kein Wert verlangt, entfernt
  `RESTRICT` den vorhandenen, auch wenn das erweitert (`open-iam:SPEC-677` Nr. 7 d)); siehe F-100.
- „Aufträge und Entzüge laufen deshalb auch bei einer Abweichung weiter“: `open-iam:SPEC-677` Nr. 7 e) und g) nennen
  zwei Ausnahmen; siehe F-116.

## Neue Findings — HIGH

### F-98 — HIGH

- **Befund:** Endet eine Freigabe, zeichnet PAM den Sollzustand „aus den verbleibenden Freigaben“ auf; die Sicht nennt
  das „Sollzustand ohne diesen Bedarf“. Entfällt damit der letzte Bedarf der Ressource, gelten ihre bestätigten Inhalte
  in der BLF weiter als verlangt (`open-iam:SPEC-677` Nr. 7 a)), und es entsteht kein Entzug. Ein Ende bringt allein
  die Behandlung nach `onLastDemand`; PAM legt weder diesen Wert noch `releaseRemoval` noch einen fortbestehenden
  Bedarf fest.
- **Szenario:** Der einzige Grant an einer Rolle läuft ab, die Klasse trägt `RETAIN`. Die BLF meldet die Ressource als
  verwaist, sendet nichts und führt keinen offenen Auftrag (`PRV-CT-102`: „kein Aufruf, `retireBinding` gelingt“). Das
  Mitglied behält den Zugang, `inSync` zeigt keine Abweichung. Beim Neuaufbau wird die Bindung danach `RETIRED` und
  schreibt nie wieder.
- **Quelle:** `LH-FA-04`, `LH-FA-10`
- **Pfad:** `spec/specification.md` · „Sollzustand aus den verbleibenden Freigaben neu auf“; `spec/architecture.md` ·
  „Sollzustand ohne diesen Bedarf“
- **Klasse:** Entzug gilt als erfüllt, obwohl Zugang besteht

### F-99 — HIGH

- **Befund:** Einen Entzug, der Zugang öffnen würde, zeichnet PAM nicht auf. Die geltende Sollversion beruht dann weiter
  auf der beendeten Freigabe. `ReleaseCheck` antwortet dafür `WITHDRAWN`, und die BLF verwirft jeden Auftrag dieser
  Sollversion, auch den einschränkenden.
- **Szenario:** A und B sind die einzigen Mitglieder eines Inhalts mit `LAST`. A wird widerrufen; der Auftrag wartet,
  weil das Ziel nicht antwortet. Inzwischen läuft B ab; dieser Entzug wird zurückgehalten. Der nächste Versuch für A
  endet als `DISCARDED` mit `RELEASE_WITHDRAWN`. A behält den Zugang, obwohl sein Entzug nichts öffnet, bis jemand das
  Ziel für B absichert.
- **Quelle:** `LH-FA-10`, `LH-FA-11`; `open-iam:SPEC-677` Nr. 2 c)
- **Pfad:** `spec/specification.md` · „sonst `WITHDRAWN`“, „zeichnet PAM ihn nicht auf“
- **Klasse:** Sperre verhindert Einschränkung

### F-100 — HIGH

- **Befund:** Die Prüfung „Entzug, der Zugang öffnet“ gilt nur für Entzüge, die PAM aufzeichnet. Die Antworten
  `RESTRICT` und `RESTORE` des `DriftHandler` prüfen `LAST`, `ALWAYS` und `RemovalClearance` nicht. Besteht
  gerade keine Sperre für Erweiterungen, hält die BLF eine solche Entfernung nur zurück, wenn der Sollzustand Einträge
  verlangt (`open-iam:SPEC-677` Nr. 7 g)).
- **Szenario:** Jemand setzt im Ziel von Hand einen Ablauf, den kein Bedarf verlangt; das Feld trägt `ALWAYS`. Mit
  `removeSurplus` antwortet PAM bei unbekannter Richtung `RESTRICT`, und die BLF entfernt den Ablauf: Der Zugang gilt
  unbefristet. Ebenso bei `LAST`: Der Betreiber sichert ein Ziel mit einem Platzhalter in der Liste ab, der letzte
  Eintrag wird entzogen, während ein anderer Bedarf die Ressource weiter verlangt, und nach der nächsten
  Bestandsaufnahme entfernt die BLF den Platzhalter als überzählig. Die leere Liste erlaubt allen den Zugang.
- **Quelle:** `LH-FA-14` Boundary (überbreite Rechte), `LH-FA-10`
- **Pfad:** `spec/specification.md` · „`RESTRICT` entfernt nur Überzähliges“, Zeile „Zusätzliches oder unbekannte
  Richtung“
- **Klasse:** Zugang ohne gültige Freigabe

## Neue Findings — MEDIUM

### F-101 — MEDIUM

- **Befund:** Die Vorgabewerte in Schritt 4 setzen `presenceGrants` und `absenceGrants` auf `true` und
  `memberRemovalGrants` und `removalGrants` auf `ALWAYS`. Die BLF verlangt für eine solche Klasse mindestens ein Feld
  mit `grants` oder Mitglieder mit `NEVER`, sonst `SCHEMA_VALIDATION_FAILED`.
- **Szenario:** Ein Betreiber legt eine Klasse ohne `NoAccessEffect` vor, wie Schritt 4 es vorsieht. Die BLF weist jede
  solche Vorlage ab; der beschriebene vorsichtige Weg führt nie zu einer Bindung.
- **Quelle:** `LH-FA-18`; `open-iam:SPEC-675` Nr. 1, `PRV-CT-93`
- **Pfad:** `spec/specification.md` · „Ohne Nachweis einer günstigeren Wirkung“
- **Klasse:** Vorgabe widerspricht externem Vertrag

### F-102 — MEDIUM

- **Befund:** Eine erweiternde Entfernung ist in der BLF ein erweiternder Auftrag und wartet in `HELD`, solange eine
  Ursache gesetzt ist. Der Text sagt dagegen, Entzüge liefen unter einer Freigabesperre weiter. Beim Neuaufbau endet
  `BINDING_RETIRING` erst mit der Stilllegung, und die verlangt, dass nichts offen ist.
- **Szenario:** Beim Neuaufbau wird das letzte Mitglied eines Inhalts mit `LAST` entzogen, die Absicherung liegt vor.
  Der Auftrag wartet auf das Ende der Sperre, `retireBinding` antwortet `BINDING_IN_USE`, weil der Auftrag offen ist.
  Der Zugang bleibt bestehen; nur der Abbruch der Ablösung löst die Lage. Unter jeder anderen Sperre mit Bestätigung
  wartet ein solcher Entzug ebenso.
- **Quelle:** `LH-FA-10`; `open-iam:SPEC-677` Nr. 1 b) und Nr. 6
- **Pfad:** `spec/specification.md` · „Zugriffe beenden“, „einschränkende und neutrale laufen weiter“;
  `spec/architecture.md` · „Entzüge laufen weiter“
- **Klasse:** Zustand ohne Ausgang

### F-103 — MEDIUM

- **Befund:** Die Wiederaufnahme aus `QUARANTINED` ist nur nach einer erneuten Freigabe und nach einem wieder zählenden
  Nachweis geregelt. Für erschöpfte Versuche fehlt sie. Außerhalb der erneuten Freigabe ist auch nicht gesagt, wer
  `RESUME` auslöst; die technische Identität hat `ORDER_DECISION` nicht.
- **Szenario:** Ein Ziel fällt länger aus, als die BLF wiederholt. Ein Entzug endet mit `RETRIES_EXHAUSTED` in
  `QUARANTINED`. Das Ziel kehrt zurück, die Sperre endet selbsttätig, der Sollzustand ändert sich nicht. Niemand nimmt
  den Entzug wieder auf; der Zugang bleibt, bis eine Person von sich aus handelt.
- **Quelle:** `LH-FA-10` Boundary (Ziel nicht erreichbar)
- **Pfad:** `spec/specification.md` · „wird er wiederaufgenommen, auch wenn andere Sperrgründe noch bestehen“
- **Klasse:** Entzug ohne Wiederaufnahme

### F-104 — MEDIUM

- **Befund:** Schritt 6 schließt nur die vorlegende Person und `contributors` der Bindung aus. Jede Bestätigung leert
  diese Menge. `submittedBy` prüft PAM nur bei der Übernahme und bei der erneuten Freigabe ohne BLF-Anteil.
- **Szenario:** A legt vorab die Nachweise für Version 2 eines Adapters vor. C bestätigt danach an derselben Bindung
  eine geänderte Zielumgebung und leert damit `contributors`. Nach dem Austausch legt B die Bindung mit BLF-Anteil
  erneut vor, und A gibt sie auf Grund der eigenen Nachweise frei.
- **Quelle:** `LH-FA-03`, `LH-QA-02`; Rest von F-90
- **Pfad:** `spec/specification.md` · „ist weder die vorlegende Person noch in `contributors` der Bindung“
- **Klasse:** Vier-Augen-Prinzip umgehbar

### F-105 — MEDIUM

- **Befund:** `PORT_NOT_CONFIGURED` endet selbsttätig, sobald der Adapter „mit freigegebener Version“ wieder eingebunden
  ist. Verglichen werden dabei Kennung und Version. Den Prüfwert des Artefakts hält weder die Bindung noch der Nachweis;
  er steht nur in der Adapterfreigabe, die eine einzelne Person erteilt.
- **Szenario:** Ein Adapter wird mit unveränderter Version neu gebaut und als `PAM_ADAPTER_NOT_APPROVED` abgewiesen.
  Eine Person legt eine Adapterfreigabe für den neuen Prüfwert an. Beim nächsten Start laufen alle Bindungen mit
  anderem Code weiter, ohne neue Nachweise und ohne zweite Person.
- **Quelle:** `LH-FA-18` („Sicherheitsrelevante Änderungen erfordern erneute Bewertung“); `SPEC-004`, `SPEC-006`
- **Pfad:** `spec/specification.md` · „Ist derselbe Adapter mit freigegebener Version wieder eingebunden“
- **Klasse:** Vier-Augen-Prinzip umgehbar

### F-106 — MEDIUM

- **Befund:** Eine Ablösung ist auch der Wechsel auf eine Version desselben Adapters mit anderen Klassen. Dafür ist der
  Austausch der Komposition nötig, denn es gibt je Adapter nur eine Version. Weder Nachfolge noch Neuaufbau nennen ihn
  oder seine Stelle im Ablauf. Die Aussage, die alte Bindung arbeite bis zur Freigabe weiter, trifft hier nicht zu: Nach
  dem Austausch trägt sie die Versionssperre.
- **Szenario:** Der Betreiber tauscht zuerst aus und beginnt dann den Neuaufbau. Schritt 1 kann nichts entziehen, weil
  die alte Bindung mit `CONNECTOR_VERSION_CHANGED` gesperrt ist. Mit den alten Klassen lässt sie sich unter der neuen
  Version nicht erneut freigeben. Fällige Entzüge stehen, bis er zurücktauscht und erneut freigeben lässt.
- **Quelle:** `LH-FA-10`, `LH-FA-18`; `open-iam:SPEC-675` Nr. 3 b)
- **Pfad:** `spec/specification.md` · „Die alte Bindung arbeitet bis zur Freigabe weiter“, „Alle Zugriffe der alten
  Bindung enden vorher“
- **Klasse:** Reihenfolge nicht festgelegt

### F-107 — MEDIUM

- **Befund:** `Drift` nennt bei Feldern nur Namen und Richtung. PAM kann daraus nicht bestimmen, welcher Grant betroffen
  ist, und `DriftRecord` nimmt die Feststellung der entscheidenden Person nicht auf. `END_MISSING`, die Bereitschaft
  eines Grants und die Regel „nichts nennt, was der Person nicht vorlag“ hängen aber davon ab.
- **Szenario:** Zwei Grants tragen je eine Rolle im selben Feld mit `UNION`; eine Rolle wird im Ziel entfernt. `Drift`
  meldet nur `LESS`. Mit `END_MISSING` endet entweder auch der unbetroffene Grant oder keiner. Bei `RESET_VALUE` ersetzt
  PAM einen Wert, der sich nach der Entscheidung erneut geändert hat, weil beide Meldungen gleich aussehen.
- **Quelle:** `LH-FA-11` Boundary, `LH-FA-14`; `open-iam:SPEC-679` Nr. 1
- **Pfad:** `spec/specification.md` · „Jeder Grant, dessen schon bestätigter Zugang fehlt“, „`Drift` nennt keine
  Feldwerte“
- **Klasse:** Entscheidung auf fehlenden Angaben

### F-108 — MEDIUM

- **Befund:** Den Restore regelt die Spezifikation nicht. Die BLF hält Erweiterungen nur zurück, wenn der Betreiber den
  Restore angibt; ohne Angabe entsteht keine Sperre. Die Sperren, die PAM beim Start setzt, enden selbsttätig, und
  Schritt 7 prüft keine Nachweise außerhalb des Restore-Bereichs. Wann `RESTORE_RELEASE` zulässig ist, steht nirgends.
  Die Sicht sagt dagegen zu, Unsicheres bleibe gesperrt.
- **Szenario:** Die Sicherung enthält einen Grant mit wartender Erweiterung; danach wurde er widerrufen. Nach dem
  Restore ohne Angabe gelingt die erste Lesung, PAM gibt die Erweiterungen frei, und der widerrufene Zugang entsteht.
- **Quelle:** `LH-FA-17` Boundary und Negative; `open-iam:SPEC-680` Nr. 1 und 2
- **Pfad:** `spec/specification.md` · „mit je einer eigenen Berechtigung für jede `AuthorityOperation`“;
  `spec/architecture.md` · Zeile „Restore“
- **Klasse:** Zugang ohne gültige Freigabe

### F-109 — MEDIUM

- **Befund:** Bleibt beim Neuaufbau ein Rest, ist die neue Bindung im selben Bereich nur mit gleicher `coordinationRef`
  freigebbar. Diese ist nach der ersten Vorlage unveränderlich. `SPEC-006` nennt sie jetzt nur bei Überschneidung nötig;
  wer sie weglässt, kann sie später nicht ergänzen.
- **Szenario:** Ein Adapter ohne Wiederholungsgarantie hinterlässt an einer Ressource eine Schreibsperre, deren Ausgang
  nicht klärbar ist. Der Ersatz verlangt andere Werte mit `IDENTIFYING`, also den Neuaufbau. Die alte Bindung bleibt
  wegen des Rests `BINDING_IN_USE`, die neue `BINDING_OVERLAP`. Der Bereich ist mit keinem anderen Adapter mehr
  verwaltbar.
- **Quelle:** `LH-FA-18`; `open-iam:SPEC-675` Nr. 3 a), Nr. 5 a)
- **Pfad:** `spec/specification.md` · „ist nur nötig, wenn sich Verwaltungsbereiche überschneiden“, „außer beide führen
  eine nachgewiesene Koordination“
- **Klasse:** Zustand ohne Ausgang

## Neue Findings — LOW und INFO

| ID | Kategorie | Befund | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-110 | LOW | `RESET_VALUE` führt zu `RESTORE`, und das entfernt auch Zusätzliches. Die Entscheidung nennt nur den Wert; vorhandene zusätzliche Mitglieder verschwinden ohne eigene Entscheidung. | `LH-FA-14` | `spec/specification.md` · „Zulässig nur, wenn sonst nichts fehlt“ | Wirkung nicht genannt |
| F-111 | LOW | Ob bei einer deaktivierten Ressource der Zugang ihrer Grants „fehlt“, ist offen. Je nach Lesart enden vor `RECREATE` alle Grants, oder alle alten Zugänge leben mit einer Entscheidung wieder auf. Ein neuer Grant kann verifiziert sein, obwohl die Ressource inaktiv ist. | `LH-FA-11`, `LH-FA-14` | `spec/specification.md` · „Eine fehlende oder deaktivierte Ressource“ | Begriff mehrdeutig |
| F-112 | LOW | `RemovalClearance` gilt für einen Entzug, nennt ihn aber nicht und hat kein Feld für den Verbrauch. Nach einer Nachfolge mit umbenannter Klasse passt `class` nicht mehr. | `SPEC-030` | `spec/specification.md` · „ist mit dessen Verifikation verbraucht“ | Regel ohne Feld |
| F-113 | LOW | `confirmationMaxAge` wird nur bei der Vorlage auf `maxEnvironmentAge` gesetzt. Ändert der Betreiber die Grenze später, gilt in der BLF die alte; die zugesagte Dauer des Fensters stimmt dann nicht. | `LH-QA-10`, `SPEC-018` | `spec/specification.md` · „mit `confirmationMaxAge` gleich `maxEnvironmentAge`“ | Folgeänderung nicht nachgezogen |
| F-114 | LOW | Gleichheit und Verschiedenheit der `accessId` prüft PAM nur bei der Freigabe. Nach einem Wechsel nimmt die Bestätigung jeden Wert an, auch den Zugang einer anderen Adapterinstanz. | `LH-FA-18`, `SPEC-005` | `spec/specification.md` · „sonst gibt PAM nicht frei“ | Prüfung nur an einer Stelle |
| F-115 | LOW | Nach §2 übergibt die Anwendung den Status anderer Fachdomänen über `ARC-001`. Diagramm und §6 zeigen den Austausch unmittelbar zwischen `ARC-004` und `ARC-015`. | `LH-QA-06` | `spec/architecture.md` · „Lifecycle -.-> Domains“ | Text und Diagramm nicht deckungsgleich |
| F-116 | LOW | Fehlt die Ressource, endet eine Erweiterung in `QUARANTINED` mit `DRIFT_DETECTED`; ebenso ein Entzug, der bei fehlendem anderem Mitglied den Inhalt leeren würde. Der Text sagt, beide liefen weiter, und nennt den Ausgang nicht. Unklar ist auch, ob „Danach“ den Bestandslauf nach der Entscheidung oder nach ihrer Verwendung meint. | `LH-FA-14` | `spec/specification.md` · „laufen deshalb auch bei einer Abweichung weiter“, „Danach beginnt PAM sofort einen Bestandslauf“ | Ausgang eines Zustands nicht genannt |
| F-117 | INFO | Nach einem Restore mit Angabe fehlt bis zur neuen Übergabe jede `accessId`. Liest PAM vorher, trägt jede Bindung mit BLF-Anteil `ADAPTER_INSTANCE_CHANGED` und braucht eine Bestätigung, auch wenn derselbe Zugang zurückkehrt. | `SPEC-005` | `spec/specification.md` · „oder fehlt die Zuordnung“ | Betriebsfolge |

## Durchgespielte Abläufe

| Ablauf | Ergebnis |
|---|---|
| Freigabesperre bei laufenden Aufträgen | trägt für einschränkende und erweiternde Aufträge; Befunde F-99, F-102 |
| Neustart | trägt; das Fenster bis zum Anhalten ist als Grenze genannt |
| Restore | trägt nicht, F-108 |
| Erneute Freigabe | trägt; Befunde F-103, F-104 |
| Wechsel und Fehlen der Zugangsdaten | trägt, auch bei unsichtbarem Zugang; Befund F-114 |
| Adapter fehlt | trägt in der BLF; Befund F-105 |
| Abweichung: Mitglied fehlt | trägt; `END_MISSING` ist aus `missingMembers` bestimmbar |
| Abweichung: Mitglied zusätzlich | Befund F-100 |
| Abweichung: Wert weicht ab | Befunde F-100, F-107, F-110 |
| Abweichung: Ressource fehlt oder ist deaktiviert | trägt mit `END_MISSING`, danach `RECREATE`; Befunde F-111, F-116 |
| Nachfolge samt Abbruch | trägt bei anderer Adapterkennung; Befund F-106 bei anderer Version |
| Neuaufbau mit Rest | Befunde F-98, F-102, F-109 |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/specification.md` · Reste der alten Fassung | geprüft: `drifted`, `fieldOrders`, `blfVersion`, `resources` und die Sicherheitsmaßnahme kommen nicht mehr vor |
| `spec/specification.md` · Codetabelle gegen Fließtext und Sperrtabelle | geprüft, ohne Befund |
| `spec/specification.md` · Felder der Schemas gegen ihre Verwendung | geprüft; Befund nur F-112 |
| `spec/specification.md` · Secrets und Mitgliedsnamen in Audit und Logs | geprüft, ohne Befund |
| `spec/specification.md` · §6, zwei offene Punkte | geprüft, am Stand `1ef8d8a37` zutreffend |
| `spec/architecture.md` · ADR-Bezüge, zeitliche Schicht, Modulkanten | geprüft, ohne Befund; Diagramme nicht gerendert |
| `docs/plan/adr/` · Tabelle gegen Sicht §2, Index, Bezüge | geprüft, deckungsgleich |

## Summary

Gezählt sind die neuen Findings F-98 bis F-117.

| Kategorie | Anzahl |
|---|---|
| HIGH | 3 |
| MEDIUM | 9 |
| LOW | 7 |
| INFO | 1 |

Von den 16 früheren Findings sind 15 behoben und eines teilweise behoben (F-90).

**Finding-Klassen dieses Laufs:** Entzug gilt als erfüllt, obwohl Zugang besteht · Sperre verhindert Einschränkung (nach
F-38, F-53, F-68, F-92 erneut) · Zugang ohne gültige Freigabe · Vorgabe widerspricht externem Vertrag · Zustand ohne
Ausgang (nach F-91 erneut) · Entzug ohne Wiederaufnahme (nach F-70 erneut) · Vier-Augen-Prinzip umgehbar (nach F-90
erneut) · Reihenfolge nicht festgelegt · Entscheidung auf fehlenden Angaben

## Verdikt

**Merge-blockierend:** ja, für `spec/specification.md` wegen F-98 bis F-109. Der Umbau auf `holdExtensions` und auf
Aufträge, die nur die eigene Änderung ausführen, trägt. Die drei HIGH entstehen an den Rändern: beim letzten Bedarf,
beim zurückgehaltenen Entzug und bei Entfernungen, die nicht PAM aufzeichnet.

**`spec/architecture.md`:** kein eigener Blocker; F-98, F-102 und F-108 berühren je eine Aussage der Sicht.

**`docs/plan/adr/0001-modulschnitt.md`:** kein Finding. Vor `Accepted` bleiben die dort genannten Klärungen.

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
