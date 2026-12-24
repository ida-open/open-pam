# Review-Report: Entwurf zur Herausgabe von Credentials — 2026-12-24

**Review-Art:** Plan und Spezifikation — Entwurf zu `LH-FA-06` in Spezifikation, Architektur und
[ADR-0001](../plan/adr/0001-modulschnitt.md), gegen Lastenheft, Vertrag, Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `herausgabe-entwurf`, Basis `69434f4`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `52c5eda31555ebed9ad0c4756ce64b5f57904cdc1fda1b134d035349718dc8c7` |
| `spec/architecture.md` | `fd89e4d85b9fd7a82c7f43088207adbddd542b8f68612ac39ab8b5fb2614ebbc` |
| `spec/specification.md` | `0c45a6855b4b1806367afad55fbbb51db94eae86e5a76e0fa0894cec319a1230` |

**Vertrag:** open-iam `061dc64fe`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag samt der acht Entscheidungen des Users
- `spec/lastenheft.md` (`LH-FA-01`, `02`, `04`, `06`, `07`, `10`, `11`, `12`, `16`, `17`, `LH-QA-02` bis `05`)
- `AGENTS.md`
- Aus der Spezifikation LH-FA-07.a, die Teile zum Weg `PAM` aus LH-FA-18.a und LH-FA-18.b, `SPEC-006`, `SPEC-018`,
  `SPEC-039`, `SPEC-042` bis `SPEC-045`, `SPEC-051`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Die Fragen des Auftrags

- **Erfüllt der Entwurf das Lastenheft, ohne es zu erweitern?** Im Kern ja; eine Erweiterung habe ich nicht gefunden.
  Offen sind nichtmenschliche Subjekte (F-596), die Bindung an Zweck und Ziel (F-600) und, für `LH-FA-17`, späte
  Ausgaben nach einem Restore (F-590).
- **Passt er zu LH-FA-07.a?** Meist. Nicht bei alleiniger Nutzung und `GRANT_END` (F-593) und bei Konten, deren Regel
  gilt, die PAM aber nicht wechseln kann (F-594). Wettläufe sind nicht geregelt (F-591).
- **Zustände ohne Ausgang, doppelte Ausgaben, Umgehungen, unbemerkte Expositionen?** Ja, je ein Fall: F-588; F-591;
  F-592; F-590. Der Absturz zwischen `issue` und Verbrauchen wird erkannt, führt aber in den Zustand aus F-588.
  Ersatzketten sind zulässig, jede Stufe mit eigener Genehmigung.
- **Passen LH-FA-18.a, LH-FA-18.b, `SPEC-006` und `SPEC-039`?** Bis auf die Nachweise für den Widerruf nach einer
  Aktualisierung (F-595), das Ende der Leases vor einer Nachfolge (F-602) und die Kennung in `exposures` (F-603).
- **Stimmen Schemas, Text, Codes, Architektur und ADR überein?** Weitgehend; Reste in F-605 und F-607.
- **Trägt der Modulschnitt ohne neue Kante?** Ja. Die ADR ist `Proposed`, die Änderung also zulässig.

## Umsetzung der Entscheidungen des Users

| Nr. | Entscheidung | Ergebnis |
|---|---|---|
| 1 | Klartext nur durchgereicht | umgesetzt, in allen drei Dokumenten gleich |
| 2 | Herausgaberegel mit zwei Personen, Zurückziehen durch eine | umgesetzt; „begünstigt“ ist zu eng (F-598) |
| 3 | Nur der Empfänger selbst | umgesetzt; Workloads offen (F-596) |
| 4 | Ersatz durch eine andere Person | umgehbar mit einem zweiten Grant (F-592) |
| 5 | Gemeinsame Nutzung nur mit Begründung | umgesetzt; bei alleiniger Nutzung F-591 und F-593 |
| 6 | Kein Herausgeben ohne Wechselmöglichkeit | nur zum Teil: Geprüft wird die Regel, nicht die Möglichkeit (F-594, F-604) |
| 7 | Dynamisch nur mit Widerruf | umgesetzt; Lücken beim Beleg (F-589) und nach einer Aktualisierung (F-595) |
| 8 | Restore: wechseln, Leases ohne Grant widerrufen | umgesetzt; späte Ausgaben fehlen (F-590) |

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| Verwaltet, Übergabe bestätigt, Grant endet | Kenntnis festgehalten, `GRANT_END`, Wechsel: geht auf |
| Absturz zwischen Verbrauchen und Bestätigung | `UNCONFIRMED`, Wert gilt als bekannt, Lease wird widerrufen: geht auf |
| Absturz zwischen `issue` und Verbrauchen | `UNRESOLVED`, Lease wird gefunden und widerrufen, Übergabe bleibt offen: F-588 |
| Dieselbe `requestId` noch einmal | Nur der Stand, kein Wert: geht auf |
| Zwei Empfänger zugleich, `EXCLUSIVE` | Beide können den Wert erhalten: F-591 |
| Ein Empfänger, zwei Grants | Zweite Ausgabe ohne Genehmigung: F-592 |
| Ablösung von A durch B, `EXCLUSIVE` | Der Wechsel wartet auf B: F-593 |
| Grant endet während `ISSUING` | Verbrauchen scheitert, Lease wird widerrufen; Endzustand fehlt: F-588 |
| Herausgabe der neuen Generation im laufenden Wechsel, danach Ende des Grants | `GRANT_END` bleibt offen, weil der Empfänger den neuen Wert kennt: geht auf |
| Lease läuft ab, der Dienst löscht sie | `ABSENT`, zwei Personen nötig: F-589 |
| Adapter wird aktualisiert, danach endet der Grant | Kein zählender Nachweis für `REVOKE`: F-595 |
| Restore, verwaltetes Credential, Empfänger unbekannt | Gilt als verbraucht, `GRANT_END`: geht auf |
| Restore, `issue` aus der verlorenen Zeit wirkt später | Unbemerkt: F-590 |
| Freigabesperre bei offener Lease | Widerruf läuft: geht auf |
| Audit lässt sich nicht sichern | Transaktion scheitert, kein Wert: geht auf |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-588 | MEDIUM | **Fehler: Zustände ohne Ausgang.** (a) Findet PAM nach unbekannter Ausgabe eine Lease, widerruft es sie; für die Übergabe nennt der Text keinen Endzustand, nur für „keine Lease“. (b) Dasselbe gilt, wenn `ISSUED` kam, aber das Verbrauchen scheitert oder das Ende zu spät liegt: Die Übergabe bleibt ohne Neustart in `ISSUING`. (c) Eine Lease in `MISSING` wird durch `EXPOSURE_END` nicht `ENDED`. Fall: Absturz nach `issue`, die Lease wird gefunden und beendet. Die Übergabe bleibt `UNRESOLVED`; Schritt 2 weist jede weitere Anforderung zu diesem Grant ab, und die Nachfolge der Bindung ist unmöglich. | `LH-FA-06`, `LH-FA-12`; `SPEC-054` | `spec/specification.md` · „Findet es eine, widerruft PAM sie, denn ihr Wert ist verloren oder in unbekannter Hand“ (Z. 112); `spec/specification.md` · „übergibt PAM den Wert nicht und widerruft die Lease“ (Z. 105); `spec/specification.md` · „Offen ist eine Übergabe, bis sie `DELIVERED`, `UNCONFIRMED` oder `FAILED` ist“ (Z. 158) | In (a) und (b): PAM hält die Lease an der Übergabe fest, und die Übergabe ist `FAILED`; die Lease bleibt offen bis zu ihrem belegten Ende. Lässt sich das nicht festhalten, gilt „Unbekannte Ausgabe“, auch ohne Neustart. (c): Die zweite Feststellung `EXPOSURE_END` setzt die Lease auf `ENDED`. Zugleich in „Erneute Herausgabe“ statt „`ENDED` oder `FAILED`“: „sobald die vorige Übergabe beendet und keine Lease daraus mehr offen ist“; sonst erlaubt `FAILED` eine zweite Lease neben der noch offenen | Kein Endzustand |
| F-589 | MEDIUM | **Fehler: Das Ende einer Lease ist bei vielen Diensten nicht belegbar.** Löscht der Credential-Dienst eine Lease mit Ablauf oder Widerruf, zeigt `find` sie danach nicht mehr. Sie ist `ABSENT`, und das ist ausdrücklich kein Beleg. Der Adapter könnte im Ziel nachsehen, bekommt mit `BY_LEASE` aber nur die `leaseId`, nicht das Konto. Fall: Ein Grant endet, `revoke` gelingt, der Dienst löscht den Eintrag. PAM meldet `CREDENTIAL_LEASE_MISSING`, eskaliert, und zwei Personen müssen das Ende feststellen, und zwar nach jeder einzelnen Ausgabe. | `LH-FA-10`, `LH-FA-06` (Lease fehlt) | `spec/specification.md` · „Ist sie `ABSENT`, ist das kein Beleg für ihr Ende“ (Z. 126); `spec/specification.md` · „BY_LEASE { leaseId: Text }“ (Z. 2840); `spec/specification.md` · „`ENDED` verlangt den Beleg, dass das Credential im Ziel nicht mehr gilt“ (Z. 2861) | `BY_LEASE { leaseId, operationId, class, account? }`. In `SPEC-056`: „Kennt der Dienst die Lease nicht mehr, prüft der Adapter im Ziel. Belegt er dort, dass das Credential nicht mehr gilt, meldet er sie als `ENDED`; sonst fehlt sie in der Liste.“ Der Nachweis für `FIND` belegt das nach Ablauf und nach Widerruf. Das Fehlen allein bleibt damit kein Beleg | Normalfall wird Ausnahmefall |
| F-590 | MEDIUM | **Fehler: Restore wartet nicht auf späte Ausgaben.** Beim Wechsel wartet PAM nach einem Restore, bis kein Aufruf aus der verlorenen Zeit mehr wirken kann. Für `issue` fehlt das. Fall: Kurz vor dem Restore geht ein `issue` hinaus; die Sicherung kennt es nicht. PAM liest mit `find` alle Leases, findet nichts Fremdes und gibt die Bindung frei. Danach entsteht die Lease. Niemand sucht noch nach ihr, und sie bleibt bis zu ihrem Ablauf unbemerkt gültig. | `LH-FA-17`, `LH-FA-12`, `LH-QA-04` | `spec/specification.md` · „PAM liest mit `find` alle Leases, die der Adapter für PAM ausgestellt hat“ (Z. 154); `spec/specification.md` · „verlorenen Zeit mehr wirken kann: `lateEffectBound` nach dem Restore“ (Z. 430) | PAM liest sofort und widerruft, was es findet. Danach wartet es wie LH-FA-07.a, „Restore“, Nr. 1: `lateEffectBound` nach dem Restore, ohne diese Frist bis `PROCESS_ENDED` für Bindung und Klasse. Erst ein danach begonnenes, vollständiges `find` beendet den Abgleich; bis dahin gibt PAM an der Bindung nichts heraus | Unbemerkte Exposition |
| F-591 | MEDIUM | **Fehler: Gleichzeitige Anforderungen sind nicht geregelt.** Schritt 4 wiederholt Prüfungen und schreibt in einer Transaktion, sagt aber nicht, dass beides gegen gleichzeitige Vorgänge geschützt ist. Fall 1, `EXCLUSIVE`: A und B fordern zugleich an. Beide Prüfungen sehen noch keine Kenntnis des anderen, beide Transaktionen gelingen, und beide erhalten den Wert. Fall 2, dynamisch: Ein Empfänger sendet zwei Anforderungen mit verschiedener `requestId`; beide erreichen `ISSUING`, und es entstehen zwei Leases. Fall 3: Zwischen Prüfung und Festhalten endet der Grant, wird ein Verdacht gemeldet oder beginnt ein Wechsel. | `LH-FA-06`, `LH-FA-12`, `LH-QA-04` | `spec/specification.md` · „PAM wiederholt die Prüfungen, die sich seit Schritt 2 geändert haben können“ (Z. 74); `spec/specification.md` · „PAM hält `ISSUING` mit `deadline` und `notAfter` dauerhaft fest“ (Z. 101); `spec/specification.md` · „zugleich hat ein Empfänger je Grant und Rolle höchstens eine Lease“ (Z. 134) | In Schritt 4: „Prüfung und Festhalten sind eine unteilbare Einheit. Ändern sich zugleich Grant, Regel, Bindung oder der Stand des Credentials (`SPEC-051`), scheitert sie.“ Dasselbe für das Festhalten von `ISSUING`, bezogen auf Empfänger, Grant und Rolle. In `SPEC-054`: je Empfänger, Grant und Konto oder Rolle höchstens eine nicht beendete Übergabe; eine zweite weist PAM ab | Wettlauf |
| F-592 | MEDIUM | **Fehler: Zweiter Grant umgeht die Genehmigung des Ersatzes.** „Einmal“ zählt je Grant, nicht je Empfänger. Fall: Eine Person hat zwei gültige Grants für dasselbe Konto. Die Übergabe zum ersten ist `UNCONFIRMED`. Sie fordert mit dem zweiten an und erhält dieselbe Generation noch einmal, ohne dass eine andere Person genehmigt und bestätigt, dass kein Verdacht besteht. `EXCLUSIVE` hält das nicht auf, weil es nur auf andere Empfänger sieht. | `LH-FA-06` (Boundary); Entscheidung 4 des Users | `spec/specification.md` · „Je Grant gibt PAM jede Generation eines verwalteten Credentials einmal heraus“ (Z. 132); `spec/specification.md` · „solange ein anderer Empfänger die geltende Generation kennen kann“ (Z. 89) | „Je Empfänger gibt PAM jede Generation einmal heraus, auch wenn er mehrere Grants für das Konto hat.“ `replaces` darf dann eine Übergabe zu einem anderen Grant desselben Empfängers nennen; der Ersatz gilt bis zum Ende des Grants, zu dem er angefordert ist | Umgehung |
| F-593 | MEDIUM | **Fehler: Bei alleiniger Nutzung wartet der Wechsel auf den, der auf ihn wartet.** `GRANT_END` wartet auf andere gültige Grants am selben Konto, höchstens `maxGrantWait`. Bei `EXCLUSIVE` kann deren Empfänger den Wert aber gar nicht erhalten, bevor gewechselt ist. Fall: Der Grant von A endet um 10 Uhr, B hat einen Grant von 10 bis 12 Uhr, `maxGrantWait` ist 4 Stunden. Der Wechsel wartet auf B, B erhält bis 12 Uhr `CREDENTIAL_IN_USE`, und sein genehmigter Zugang kommt nie zustande. Zugleich gilt der Wert, den A kennt, zwei Stunden länger als nötig. | `LH-FA-04`, `LH-FA-10`; `SPEC-044` | `spec/specification.md` · „wartet auf andere gültige Grants am selben Konto, höchstens `maxGrantWait`“ (Z. 234); `spec/specification.md` · „Der Weg wird frei, wenn dessen Grant endet und der Wechsel dazu abgeschlossen ist“ (Z. 90) | In der Tabelle der Anlässe und bei `maxGrantWait` in `SPEC-044`: „wartet auf andere gültige Grants, die den Wert verwenden oder deren Empfänger ihn kennen kann“. `DUE` stellt schon auf Grants ab, die den Wert verwenden. Wer ihn noch nicht hat, erhält nach dem Wechsel den neuen | Gegenseitiges Warten |
| F-594 | MEDIUM | **Fehler: Eine geltende Wechselregel heißt nicht, dass PAM wechseln kann.** Verlangt ist nur, dass eine Regel gilt. Fall 1: Nach einem Wechsel der Adapterversion passt sie nicht mehr zu `mode`. Nach `SPEC-044` beginnt dann nur noch ein Wechsel mit `COMPROMISE`; `GRANT_END` läuft nicht, die Herausgabe aber schon. Fall 2: Ein Wechsel nach `GRANT_END` ist gescheitert, der Anlass ist offen, und PAM beginnt nicht mehr von selbst. Bei `SHARED` gibt PAM denselben Wert weiter an neue Empfänger heraus. | Entscheidung 6 des Users; `LH-FA-10` | `spec/specification.md` · „Für das Konto gilt eine Wechselregel (`SPEC-044`), sonst ließe sich ein bekannter Wert nicht beenden“ (Z. 81); `spec/specification.md` · „beginnt unter ihr nur noch ein Wechsel mit `COMPROMISE`“ (Z. 2703) | Als Bedingung ergänzen: Die Regel passt zu `mode`, die Operationen, die ein Wechsel beim Beginn braucht, sind nachgewiesen (LH-FA-07.a, Schritt 1), und kein schützender Anlass ist offen, dessen Versuch gescheitert ist (`attempted`, kein offener Vorgang). Sonst `CREDENTIAL_RELEASE_DENIED`. Ein `GRANT_END`, der nur wartet, hindert nicht | Voraussetzung zu schwach |
| F-595 | MEDIUM | **Fehler: Nach einer Aktualisierung des Adapters fehlt die Grundlage für den Widerruf.** Eine offene Lease gilt als Vorgang des Wegs `PAM`. Nach `SPEC-006` zählen für ihn die Nachweise vom Beginn; die nennen aber die alte Adapterversion und zählen beim neuen Adapter nicht. Die Ausnahme für jetzt freigegebene Nachweise nennt nur `CHECK` und `INVALIDATE` eines Credential-Wechsels, ebenso LH-FA-18.b, Schritt 5. Fall: Eine Lease läuft 8 Stunden, dazwischen wird der Adapter aktualisiert. Der Grant endet, und `REVOKE` und `FIND` haben keinen zählenden Nachweis. Die Lease bleibt gültig, und auch ihr Ablauf ist nicht belegbar. | `LH-FA-10`, `LH-FA-18`; `SPEC-006` | `spec/specification.md` · „für `CHECK` und `INVALIDATE` eines Credential-Wechsels auch die jetzt freigegebenen“ (Z. 2167); `spec/specification.md` · „einem Credential-Wechsel sind Prüfen und Beenden der alten Generation auch mit den Nachweisen der neuen Version zulässig“ (Z. 1478); `spec/specification.md` · „Für beide gelten die Regeln der LH-FA-18.b zu Vorgängen des Wegs `PAM`“ (Z. 159) | Beide Ausnahmen auf `FIND` und `REVOKE` einer Lease erweitern. Beide erweitern keinen Zugang. Der Nachweis der neuen Version für `REVOKE` und `FIND` belegt auch Leases, die die vorige Version ausgegeben hat; sonst beendet PAM sie vor dem Austausch | Entzug blockiert |
| F-596 | MEDIUM | **Fehler: Nichtmenschliche Subjekte kommen nicht vor.** LH-FA-06 spricht vom berechtigten Subjekt, LH-FA-01 nennt ausdrücklich nichtmenschliche mit Workload-Nachweis, und `ARC-001` nennt Workloads. Der Entwurf definiert den Empfänger als Subjekt des Grants, verlangt dann aber eine handelnde Person und speichert ihn als `ActingPerson`, deren `personId` Pflicht ist. Fall: Ein Grant für einen Deployment-Dienst ist gültig; er fordert ein dynamisches Credential an, und PAM kann ihn nicht als Empfänger festhalten. Ausgeschlossen ist das auch nicht. | `LH-FA-01`, `LH-FA-06` | `spec/specification.md` · „Die handelnde Person ist selbst der Empfänger, nicht eine Vertretung“ (Z. 63); `spec/specification.md` · „**Empfänger** ist das Subjekt des Grants“ (Z. 33); `spec/specification.md` · „grantId: UUID, recipient: ActingPerson“ (Z. 2789) | Zuerst Frage 1 klären. Bei Ja: Empfänger als Person oder als Workload mit `PrincipalRef` führen; für einen Workload tritt der geprüfte Nachweis samt Gültigkeit an die Stelle der Anmeldung, und wer ihm zugeordnet ist, gilt als begünstigt, wie bei Verbrauchern in LH-FA-07.a. Bei Nein: als Grenze nennen und den Grant dafür schon bei der Prüfung abweisen | Subjektart fehlt |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-597 | LOW | **Fehler.** Welche Fassung der Regel gilt für eine schon ausgegebene Lease? Eine Person allein darf die Regel zurückziehen; danach gibt es keine geltende, aus der `retryInterval` folgt. Nach einem Restore kann die Regel ganz fehlen. Außerdem fehlt, was `SPEC-044` für ein später verkürztes `maxRevocationTime` sagt. | `LH-FA-10`; `SPEC-053` | `spec/specification.md` · „PAM wiederholt es mindestens einmal je `retryInterval`, bis `find`“ (Z. 120); `spec/specification.md` · „`retryInterval` ist höchstens ein Viertel von `maxRevocationTime`“ (Z. 2781) | „Es gilt die Fassung, unter der die Übergabe begann (`policyVersion`), auch nach ihrem Ende; ist sie nicht bekannt, `maxEnvironmentAge`. Im Betrieb gilt höchstens ein Viertel des jetzigen `maxRevocationTime`.“ | Fassung offen |
| F-598 | LOW | **Fehler.** „Begünstigt“ ist beim Freigeben enger als sonst: Es zählen nur gültige und beantragte Grants. Nach LH-FA-18.a zählt auch ein beendeter, dessen Entzug nicht bestätigt ist, und eine offene Übergabe. Für den Ersatz und die Tabelle fehlt jede Angabe. Fall: Der Grant einer Person ist beendet, der Wechsel steht noch aus, sie kennt den geltenden Wert und gibt die Regel frei. | Entscheidungen 2 und 4 des Users; `LH-FA-18` | `spec/specification.md` · „keinen gültigen oder beantragten Grant begünstigt, der unter die Regel fällt“ (Z. 53) | Wie in LH-FA-07.a: „‚Begünstigt‘ gilt wie unter ‚Fehlen im Ziel feststellen‘ (LH-FA-18.a).“ Beim Freigeben darauf verweisen | Zwei Definitionen |
| F-599 | LOW | **Ergänzung.** Nach einem Restore fehlen Einträge, auf die der Text aufbaut. (a) Ein Ersatz nennt mit `replaces` die vorige Übergabe; die verlorene gibt es nicht. (b) Eine Lease mit belegtem gültigem Grant bleibt bestehen, aber ohne Eintrag in PAM. Der Empfänger könnte eine zweite anfordern, und am Ende des Grants kennt PAM die erste nicht. (c) Für die „Kenntnis Unbekannter“ gibt es kein Feld. | `LH-FA-17`; `SPEC-054` | `spec/specification.md` · „Jede ohne belegten gültigen Grant widerruft es“ (Z. 154); `spec/specification.md` · „ein neuer Wert verlangt einen Ersatz oder einen abgeschlossenen Wechsel“ (Z. 151) | PAM bildet die verlorene Übergabe nach: bei einem Credential als verbraucht in `UNCONFIRMED`, bei einer Lease mit deren `operationId` und Kennung; lässt sich eine Lease keinem Grant zuordnen, widerruft es sie. Für (c) ein Feld oder die Exposition benennen, an der es steht | Nachbildung fehlt |
| F-600 | LOW | **Ergänzung.** Die Anforderung nennt keinen Zweck, obwohl Schritt 2 ihn prüft und `SPEC-054` ihn speichert. `HandoverInfo` nennt weder Zweck noch Ziel noch `requestId`. Fall: Eine Person fordert für zwei Ziele das Konto `admin` an; beide Werte kommen mit demselben Kontonamen an. Die Anwendung kann sie nur über ihren eigenen Aufruf unterscheiden. | `LH-FA-06` (Bindung, Schutz vor Verwechslung) | `spec/specification.md` · „nennt Grant und Konto oder Rolle. Eine schon bekannte“ (Z. 59); `spec/specification.md` · „HandoverInfo { operationId: UUID, recipient: ActingPerson, account: Text?“ (Z. 2815) | Schritt 1: „… nennt Grant, Konto oder Rolle und Zweck“. `HandoverInfo` um `requestId`, `grantId`, `purpose` und `bindingId` ergänzen und sagen, dass `account` auch bei einem verwalteten Credential gesetzt ist | Bindung unvollständig |
| F-601 | LOW | **Ergänzung.** `ALL` hat keinen festgelegten Umfang. Teilen sich zwei Adapterinstanzen, zwei Mandanten oder eine Test- und eine Produktivinstallation einen Credential-Dienst, kann der Adapter fremde Leases liefern. Nach einem Restore widerruft PAM jede ohne belegten Grant, also auch die fremden. | `LH-QA-02`, `LH-FA-19` | `spec/specification.md` · „LeaseQuery = BY_OPERATION { operationId: UUID }“ (Z. 2840); `spec/specification.md` · „PAM liest mit `find` alle Leases, die der Adapter für PAM ausgestellt hat“ (Z. 154) | „`ALL` liefert genau die Leases, die diese Adapterinstanz ausgegeben hat. Der Adapter hinterlegt dafür neben `operationId` eine Kennung von Installation und Adapterinstanz.“ PAM vergleicht sie mit den Übergaben aller Bindungen dieser Instanz, nicht nur einer | Umfang offen |
| F-602 | LOW | **Ergänzung.** Eine Nachfolge verlangt, dass alle Vorgänge des Wegs `PAM` beendet sind, also auch jede Lease. Nicht gesagt ist, wer sie beendet und dass bis dahin keine neue entsteht. An einer viel genutzten Bindung ist immer eine offen; dann bliebe nur der Neuaufbau. | `LH-FA-18` | `spec/specification.md` · „Offene Credential- und Sitzungsvorgänge der alten Bindung sind beendet und geklärt“ (Z. 1511) | In LH-FA-06.a: „Vor einer Nachfolge ordnet eine berechtigte Person das Ende der Leases an. Ab dann gibt PAM an der alten Bindung keine neuen aus, bis die Nachfolge freigegeben oder verworfen ist.“ Wer betroffen ist, zeigt PAM ihr vorher | Ablauf offen |
| F-603 | LOW | **Ergänzung.** „Unbekannte Ausgabe“ nennt keine Frist für die Eskalation, nur die Tabelle der Codes sagt „Klärung und Eskalation“. Dass „keine Lease“ ein vollständiges Ergebnis verlangt, steht nur in `SPEC-056`. Und anders als `SPEC-045` sagt `SPEC-054` nicht, welche Kennung `PROCESS_ENDED` und `EXPOSURE_END` nennen. | `LH-FA-10`; `SPEC-039`, `SPEC-045` | `spec/specification.md` · „Zeigt dann ein neu begonnenes `find` keine Lease, ist die Übergabe `FAILED`“ (Z. 115) | „Zeigt dann ein neu begonnenes `find` mit `complete = true` keine Lease, …“; Eskalation spätestens nach `maxEscalationTime`; in `SPEC-054`: `exposures` nennt die `operationId`, nach einem Restore ohne bekannten Vorgang Bindung und Klasse | Lücken im Verweis |
| F-604 | LOW | **Ergänzung.** Zwei Personen dürfen die Wechselregel zurückziehen, während Empfänger den geltenden Wert kennen. Sie sehen nur offene Anlässe; `GRANT_END` entsteht aber erst später und bleibt dann ohne Wechsel. Sichtbar wird das als Exposition, also erst danach. | Entscheidung 6 des Users; `LH-FA-07` | `spec/specification.md` · „denn danach wechselt PAM auch bei Verdacht nicht mehr. Beide sehen das und jeden offenen Anlass“ (Z. 215) | „… und wer den geltenden Wert kennen kann“ | Folge nicht angezeigt |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-605 | INFO | **Fehler.** Kleine Unstimmigkeiten der Schemas: Schritt 2 verlangt eine Stärke der Anmeldung nach Grant und Regel, die Regel kennt nur das Alter. `SPEC-003` nennt bei `CREDENTIAL_RELEASE` weiter „herausgeben oder vermitteln“, das Verfahren nimmt die Vermittlung aus. `ABSENT` steht in keinem Typ von `SPEC-056`, und dort fehlt, ob `LeaseCall.operationId` die der Übergabe ist. | `SPEC-003`, `SPEC-053`, `SPEC-056` | `spec/specification.md` · „Die Anmeldung erfüllt Stärke und Alter, die Grant und Regel verlangen“ (Z. 65); `spec/specification.md` · „Vorhandenes Credential herausgeben oder vermitteln (LH-FA-06)“ (Z. 1800) | Wortlaut |
| F-606 | INFO | **Ergänzung.** Beendet eine berechtigte Person eine Lease vorzeitig, etwa wegen eines Verdachts, kann der Empfänger mit gültigem Grant sofort eine neue anfordern. Das ist folgerichtig, sollte der Person aber angezeigt werden: Wer den Zugang beenden will, widerruft den Grant. Auch bei „Verdacht“ fehlt die Lease: `COMPROMISE` gibt es nur für verwaltete Credentials, für eine Lease heißt es Widerruf. | `LH-FA-10` | `spec/specification.md` · „Kann ein anderer den Wert erhalten haben, ist das ein Verdacht (`COMPROMISE`, LH-FA-07.a)“ (Z. 139) | Folge nicht genannt |
| F-607 | INFO | **Ergänzung.** Der Ablauf in der Architektur zeigt nur den Erfolg. Es fehlen die letzte Prüfung vor dem Verbrauchen und der Widerruf der Lease bei unbekanntem Ausgang, zwei Kernaussagen des Verfahrens. | `ARC-006` | `spec/architecture.md` · „Übergabe als verbraucht festhalten, ohne Wert“ (Z. 307); `spec/architecture.md` · „zugestellt oder unbekannter Ausgang“ (Z. 309) | Diagramm knapp |

## Fragen an den User

1. Sollen auch technische Subjekte, etwa ein Deployment-Dienst, mit eigenem Grant ein Credential erhalten können, oder
   ist die Herausgabe nur für Personen gedacht (F-596)? Das Lastenheft kennt beide Arten von Subjekten. Ein Ausschluss
   schränkt es ein und gehörte deshalb auch dorthin.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Einmaligkeit der Ausgabe und der Nutzung | Ausdrücklich unterschieden |
| Reihenfolge Festhalten, dann Übergeben | Durchgehend; kein Weg gibt einen Wert vor dem Verbrauch weiter |
| Harte Ablaufzusage | Verwaltet nur mit `ABSOLUTE_EXPIRY`, dynamisch mit `notAfter` und durchgesetztem `expiresAt` |
| Fehlende Lease | Löst nie eine neue Ausgabe aus |
| Deaktiviertes Konto, unbekannter Stand, offener Verdacht | Über den Verweis auf LH-FA-07.a abgedeckt |
| Abgeleitete Sitzungen und Token | Als eigene Exposition geführt |
| Modulkanten | Keine neue: `SecretValue` liegt in `blf-api`, beide Verträge in bestehenden Modulen |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen |

## Nicht geprüft

- Der Vertrag für Sitzungen und die Vermittlung ohne Offenlegung; beide regelt der Entwurf nicht.
- Stände von open-iam nach `061dc64fe`; konkrete Credential-Dienste; ein Build.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 9 |
| LOW | 8 |
| INFO | 3 |

## Verdikt

Noch nicht bereit für den Commit. Die Grundstruktur trägt: Verbrauch vor Übergabe, unbekannter Ausgang als Kenntnis,
kein erneutes `issue`. F-588 bis F-595 sind vorher zu beheben; jeder verlangt nur wenige Sätze oder Felder. F-596 hängt
an der Antwort des Users. Die LOW-Findings sollten in derselben Runde mitgehen, F-605 bis F-607 sind freigestellt.
