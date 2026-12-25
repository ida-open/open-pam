# Review-Report: Entwurf zu Qualitätsanforderungen und Rahmenbedingungen — 2026-12-25

**Review-Art:** Plan und Spezifikation — Entwurf zu LH-QA-01 bis LH-QA-10 und LH-RB-01 bis LH-RB-04 in Spezifikation,
Architektur und [ADR-0001](../plan/adr/0001-modulschnitt.md), gegen Lastenheft, Entscheidungen des Users und die Hard
Rules.

**Gegenstand** (Zweig `qualitaet-entwurf`, Basis `70c73cf`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `432c172c26a18a800ca14a3fde93bd2944049c40657ae99db6f3509f2cd918db` |
| `docs/plan/adr/README.md` | `f39ebd55b9d500e1f21df74d7107214e1132b9d1c16bdf80653003cdca1e2103` |
| `spec/architecture.md` | `24a8fa87994ad4609c0160c542b67933412c796ea5f425e92ac12b97aebaeaa6` |
| `spec/specification.md` | `7c6c75d79943c883e4d24825f178a03112e14bce2a3a0a32aba110e46a89494c` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag mit den vier Entscheidungen des Users, `git diff HEAD`, `AGENTS.md`, aus `spec/lastenheft.md` §4
- Aus der Spezifikation die neuen Abschnitte, dazu LH-FA-02.a, 03.a, 04.a, 06.a, 09.a, 10.a, 14.a, 15.a, 16.a, 17.a,
  18.a und 19.a, soweit sie Zeit, Fristen, Freigabesperren, Entzug, Eskalation, Aufbewahrung, Ansehen und
  Betriebsbereitschaft betreffen; `SPEC-018`, 039, 054, 090, 101, 102, 108 bis 110, 117, 135
- Aus open-iam `SPEC-455`, nur zum Vergleich
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Entscheidungen des Users

| Nr. | Umsetzung |
|---|---|
| 1 | Umgesetzt (`SPEC-146`) |
| 2 | Berechtigung umgesetzt; für die Namen fehlt das Feld (F-988), und die Sicht zeigt Zahlen anderer Mandanten (F-984) |
| 3 | Umgesetzt; ein Merkmal hat nicht für jede Exposition einen Wert (F-989) |
| 4 | Umgesetzt; gelöscht wird auch bei falscher Uhr (F-980), und „ohne Person“ nimmt einer Prüfung ihre Grundlage (F-981) |

## Lastenheft

| Anforderung | Ergebnis |
|---|---|
| LH-QA-01 | Prüfung für Regeln steht nur im Nachweis: F-991 |
| LH-QA-02 | Betriebssicht mit Werten der ganzen Installation: F-984 |
| LH-QA-03, 04, 06, 07, 08 | gedeckt |
| LH-QA-05 | F-980, F-982, F-985 |
| LH-QA-09 | F-980, F-981, F-988, F-989 |
| LH-QA-10 | F-983, F-984, F-987, F-990 |
| LH-RB-01 bis 03 | gedeckt |
| LH-RB-04 | dokumentierte Datenschutzvorgaben fehlen im Nachweis: F-992 |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| Zeitgrundlage | „Nach eigener Uhr“ stimmt mit LH-FA-04.a und 15.a überein. Ein Notfall beginnt bei unklarer Zeit nicht; das folgt schon aus LH-FA-09.a, „Grundsätze“. Offen: Löschen (F-980), Ende der Sperre bei mehreren Prozessen (F-982), Vergleich zweier Uhren (F-985) |
| Beginn und Ende der Messungen | Anlass und Beginn des Entzugs stehen nach LH-FA-10.a in derselben Transaktion; `MeasureStart` passt dazu und braucht kein Audit. Stillstand zählt mit. Offen: Ende ohne Maßnahme (F-983), Restore (F-987) |
| Teilrücknahme, Zugangssperre | Eine Sperre beendet jeden Grant für sich, also je Grant eine Messung. Eine Rücknahme hat ihre Frist in `SPEC-101`; `maxStartDelay` misst sie nicht, was die Tabelle auch nicht zusagt |
| Automatisches Löschen | Geltende Fassungen, offene Expositionen und Überprüfungen sind durch LH-FA-16.a geschützt. Lebt nach einem Restore Gelöschtes auf, ist seine Frist weiter abgelaufen, und PAM löscht es erneut. Offen: F-980, F-981, F-986 |
| Merkmale der Metriken | Genannte Typen und Werte bestehen; `pam.exposure.open` hat eine Lücke (F-989) |
| Logfelder | `binding_id` und `connector_id` nennen weder Konto noch Recht noch Person |
| Übersicht | Stellen vorhanden; F-991, F-992. „Tabellen ‚Personen‘ aller Abschnitte“ meint die vorhandenen |
| Pflichtports und Pflichtwerte | `PORT_NOT_CONFIGURED` für die Zeitquelle passt zu LH-FA-19.a, „Betriebsbereit“. Ein Notfall ohne Betriebsgrenzen ist schon nach LH-FA-09.a ausgeschlossen |
| Observability | Metriken, Logs und Spans passen zu `open-iam:SPEC-455` Nr. 1, 2, 4 und 5; der Port ist in `blf-api`, eine neue Kante entsteht nicht |

---

## Findings

### HIGH

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-980 | HIGH | **Fehler.** Bei unklarer Zeitlage regelt der Abschnitt nur Neues und Entzüge. Das Löschen nach Frist (LH-FA-16.a, LH-QA-09.a) ist keins von beiden und läuft weiter, obwohl es nicht umkehrbar ist. Fall: Die Uhr eines Prozesses springt nach einem Neustart um drei Jahre vor. Die Zeitquelle meldet `UNKNOWN`, nichts Neues beginnt, aber nach der eigenen Uhr ist `evidenceRetention` für jeden Nachweis abgelaufen. PAM löscht die Nachweise beendeter Vorgänge aller Mandanten samt Datensätzen, ebenso Einträge des Wiederherstellungsprotokolls nach `maxBackupAge`. Das verletzt „Vor Ablauf löscht niemand einen Nachweis“. | LH-QA-05, LH-QA-09, LH-FA-16.a | `spec/specification.md` „`CLOCK_SKEW_EXCEEDED`, und nichts Neues beginnt. Entzüge laufen weiter“ (Z. 3763) | Ergänzen: „Nach Ablauf einer Aufbewahrung löscht ein Prozess nur, wenn die Zeitquelle ihm unmittelbar davor eine zulässige Abweichung gemeldet hat.“ Die Abfrage unmittelbar davor deckt auch die Minute bis zur nächsten regelmäßigen ab. | Nicht umkehrbares bei unklarer Zeit |

### MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-981 | MEDIUM | **Fehler.** Was eine geltende Prüfung noch braucht, bleibt „ohne Person“. Die gemeinsame Höchstdauer zählt aber die Grants „desselben Empfängers“; ohne ihn gehört ein Grant zu keiner Kette. LH-FA-16.a nimmt nur Begründungen und Referenzen aus, und `SPEC-090` verlangt, beendete Grants so lange festzuhalten, wie sie zählen. Fall: Aufbewahrung 90 Tage, `cooldown` 30 Tage, `maxTotalDuration` 180 Tage. Eine Person reiht Grants ohne Pause aneinander. Ab Tag 90 fehlt den ältesten der Empfänger, die Kette erscheint nie länger als etwa 90 Tage, und die Höchstdauer greift nie. | LH-FA-03.a, `SPEC-090` | `spec/specification.md` „und was eine noch geltende Prüfung braucht, ohne Person“ (Z. 3812) | „…und was eine noch geltende Prüfung braucht, etwa Empfänger, Ressourcen, Operationen und Zeiten eines Grants für die gemeinsame Höchstdauer, aber keine Begründung und keine Aufzeichnungsreferenz. Endet die Prüfung, löscht PAM auch das.“ | Löschen gegen laufende Prüfung |
| F-982 | MEDIUM | **Fehler.** Jeder Prozess bewertet seine Uhr selbst, setzt die Freigabesperre aber für alle. Wann sie endet, ist bei mehreren Prozessen offen: `CLOCK_SKEW_EXCEEDED` endet „selbsttätig“, wenn der Befund nicht mehr besteht, und die Sperre sagt nicht, wessen Befund es war. Fall: Prozess A hat eine falsche Uhr, B eine richtige. Hebt B auf, weil sein Befund nicht besteht, setzt A sie nach spätestens einer Minute neu, ohne Ende, mit Nachweis und Protokolleintrag je Wechsel. Hebt B sie nicht auf und A stürzt ab, bleibt jede Bindung gesperrt. Grants mit `onHold = END` enden dann nach `holdTolerance`. | LH-QA-05, LH-FA-18.a, „Entstehen und Ende“ | `spec/specification.md` „beginnt er nichts Neues; Freigabesperren setzt er für alle“ (Z. 6162) | Ergänzen: „PAM hält fest, welche Prozesse sie melden. Sie endet, wenn jeder davon wieder eine zulässige Abweichung meldet, geordnet beendet ist oder seine Meldung 5 Minuten lang nicht erneuert hat. Das stellt nur ein Prozess mit klarer Zeitlage fest.“ | Zustand mehrerer Prozesse |
| F-983 | MEDIUM | **Fehler.** `MeasureStart` endet nur mit einer erteilten Maßnahme. Braucht ein Entzug keine, endet er nie. Fall: Ein Grant in `SCHEDULED` wird widerrufen, oder ein Recht bleibt, weil ein anderer Grant es verlangt (`OTHER_DEMAND`), und herausgegeben wurde nichts (`NOTHING_ISSUED`). Nach `maxStartDelay` meldet und eskaliert PAM jeden solchen Grant dauerhaft, obwohl der Entzug längst `REVOKED` ist. Zählt man dagegen das Verhindern von Neuem immer als erste Maßnahme, ist sie mit dem Ende selbst erteilt, und die Messung zeigt bei Widerruf und Sperre stets 0. | LH-QA-10, LH-FA-10.a, „Maßnahmen“ | `spec/specification.md` „Er endet mit der Transaktion, die die erste Maßnahme erteilt“ (Z. 6191) | „Er endet mit der Transaktion, die die erste nötige Maßnahme erteilt oder feststellt, dass keine nötig ist. `PREVENT_NEW` zählt nur, wenn eine offene Zulassung zurückzuziehen ist.“ In der Tabelle von LH-QA-10.a (Z. 3822) ebenso. | Zustand ohne Ende |
| F-984 | MEDIUM | **Fehler.** `loadProfile` gilt für die ganze Installation, `maxResponseTime` je Prozess. Eine Meldung (`SPEC-110`) gehört aber immer zu einem Mandanten und geht an dessen Empfänger; für diese Grenzen gibt es keinen. Zugleich zeigt die Betriebssicht je Mandant „jede Grenze mit Messwert“, also auch Zahlen aller anderen. Fall: Mandant A nutzt 1.900 von 2.000 Grants, B kommt mit 101 dazu. Entweder erreicht die vorgeschriebene Eskalation niemanden, oder die Empfänger von B erfahren die Auslastung der übrigen Mandanten. „Eine Sicht über mehrere Mandanten gibt es nicht“ gilt dann nicht. | LH-QA-02, LH-QA-10, `SPEC-110` | `spec/specification.md` „**Überschreitung:** PAM meldet und eskaliert sie“ (Z. 3834) | Siehe Frage 1. Nach der Empfehlung: „Überschreitungen von `loadProfile` und `maxResponseTime` meldet PAM der Anwendung für den Betreiber, ohne Mandanten zu nennen, und als Metrik. Die Betriebssicht zeigt zu ihnen weder Messwert noch Überschreitung.“ | Grenze ohne Empfänger |

### LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-985 | LOW | **Fehler.** Der Vergleich mit dem letzten festgehaltenen Zeitpunkt des Mandanten trifft auch den eines anderen Prozesses. Fall: `maxClockSkew` 5 s, A geht 3 s vor, B 3 s nach; beide sind zulässig. Schreibt A, liegt B 6 s dahinter, gilt als zurückgesprungen und sperrt bis zur nächsten Abfrage alle Bindungen. Beim nächsten Schreiben von A beginnt das von vorn. | LH-QA-05 | `spec/specification.md` „**Sprung zurück:** Geht die Uhr hinter den letzten festgehaltenen Zeitpunkt“ (Z. 3765) | „…um mehr als die doppelte `maxClockSkew` zurück“. So weit können zwei zulässige Uhren höchstens auseinanderliegen. | Vergleich zweier Uhren |
| F-986 | LOW | **Fehler.** PAM löscht Übergaben und Anträge mit dem letzten Nachweis. `SPEC-054` und die Zulassung sagen, `requestId` werde je Mandant nie wiederverwendet, und `consumedAt` werde nie gelöscht; beides setzt den Datensatz voraus. Fall: Ein Aufrufer wiederholt nach Ablauf der Aufbewahrung einen alten Antrag aus einer eigenen Sicherung. Statt des alten Stands entsteht ein neuer offener Antrag. Zugang entsteht so nicht ohne neue Prüfung. | LH-FA-03.a, LH-FA-06.a | `spec/specification.md` „`consumedAt` ist mit `DELIVERING` gesetzt und wird nie gelöscht“ (Z. 5067) | Dort: „wird nie zurückgesetzt“. In LH-QA-09.a ergänzen: „Von jeder `requestId` bleibt ein Prüfwert; ein Aufruf mit einer solchen wird abgewiesen.“ | Löschen gegen laufende Prüfung |
| F-987 | LOW | **Fehler.** Nach einem Restore beginnt „die Messung“ mit dessen Zeitpunkt, und die Tabelle umfasst auch `maxRevocationTime`. LH-FA-10.a rechnet dieselbe Frist ab dem ursprünglichen Beginn, und `dueBy` ist fest. Fall: Ein Entzug von 10:00 mit 5 min Frist, Restore um 10:20. LH-FA-10.a führt ihn als überfällig und eskaliert, die Betriebssicht zeigt die Grenze bis 10:25 als eingehalten. | LH-FA-10.a, „Neustart und Restore“ | `spec/specification.md` „Nach einem Restore beginnt die Messung mit dessen Zeitpunkt“ (Z. 3832) | Auf `maxStartDelay` und `maxOutage` beschränken: „Für `maxRevocationTime` gilt LH-FA-10.a.“ | Zwei Regeln für eine Frist |
| F-988 | LOW | **Fehler.** Die Betriebssicht zeigt Namen von Konten und Rechten mit der Berechtigung für den Bestand, `OperationItem` hat dafür aber kein Feld. Fall: Eine Person mit beiden Berechtigungen sieht eine offene Exposition nur als Kennung; Entscheidung 2 ist nicht umsetzbar. | Entscheidung 2, LH-FA-14.a | `spec/specification.md` „kind: OperationKind, subjectId: Text“ (Z. 6171) | `names: List<Text>?` ergänzen: „`names` nennt betroffene Konten und Rechte und fehlt ohne die Berechtigung für den Bestand.“ | Zusage ohne Feld |
| F-989 | LOW | **Fehler.** `measure` ist die Art einer Maßnahme. Es gibt Expositionen ohne Maßnahme: einen Befund `EXPIRED` ohne eigenen Entzug (LH-FA-14.a), die gemeldete externe Nutzung (LH-FA-09.a), eine nicht zugelassene Sitzung (LH-FA-08.a) und Zugänge, die nach einem Restore nur das Protokoll nennt. Fall: Das Alarmsystem des Betreibers sieht `pam.exposure.open` gleich 0, während solche Zugänge offen sind. | LH-QA-09 | `spec/specification.md` „**Werte der Merkmale:** `measure` ist `kind` einer Maßnahme (`SPEC-102`)“ (Z. 6384) | Ergänzen: „oder `NONE` für eine Exposition ohne Maßnahme“. | Wert fehlt |
| F-990 | LOW | **Ergänzung.** Die Bedingung `maxStartDelay` kleiner als `maxRevocationTime` hat keine Folge. `OPERATING_LIMITS_MISSING` gilt nur für fehlende und nicht positive Werte. Fall: Der Betreiber gibt 10 min und 5 min an; ob PAM freigibt, ist offen. | LH-QA-10 | `spec/specification.md` „`maxStartDelay` ist kleiner als `maxRevocationTime`“ (Z. 4397) | „Andernfalls gelten die Betriebsgrenzen als ungültig (`OPERATING_LIMITS_MISSING`).“ Die Tabelle in LH-FA-18.a nennt „oder sind ungültig“ bereits. | Bedingung ohne Folge |
| F-991 | LOW | **Fehler.** Die Übersicht verlangt den Nachweis auch für Regeln und verweist auf „Nur Daten“. Dort weist PAM Skripte, Ausdrücke und unbekannte Felder nur in Vorgaben und Abbildungen ab. Für Herausgabe-, Sitzungs-, Wechsel- und Notfallregeln und Überprüfungspläne steht es nirgends, obwohl LH-QA-01 Regeln nennt. Fall: Eine Sitzungsregel mit unbekanntem Feld wird angenommen; keine Festlegung ist verletzt, der Test schlägt fehl. | LH-QA-01 | `spec/specification.md` „**Nur Daten.** Vorgaben und Abbildungen bestehen aus typisierten Feldern“ (Z. 173) | „Vorgaben, Abbildungen, Regeln und Überprüfungspläne bestehen aus typisierten Feldern.“ | Übersicht sagt mehr als die Stelle |
| F-992 | LOW | **Ergänzung.** LH-RB-04 verlangt als Nachweis „dokumentierte Datenschutzvorgaben“. Die Übersicht nennt nur Lizenzen und die Frist. Fall: Ein Release besteht alle genannten Nachweise, ohne dass dem Betreiber dokumentiert ist, welche personenbezogenen Daten PAM hält und wann es sie löscht. | LH-RB-04 | `spec/specification.md` „Prüfung der Lizenzen; ohne Frist gibt PAM nichts frei“ (Z. 3864) | Ergänzen: „Anwenderdokumentation nennt, welche personenbezogenen Daten PAM hält, wer sie sieht und wann es sie löscht“. | Nachweis fehlt |

### INFO

Keine.

---

## Fragen an den User

1. **Wer erfährt, dass eine Grenze der ganzen Installation überschritten ist (F-984)?** Meldungen gehen heute immer an
   Empfänger eines Mandanten; `loadProfile` und `maxResponseTime` gehören keinem.
   - **Empfehlung:** allein der Betreiber, über die Anwendung und die Metrik. So verfährt PAM schon bei einem Mandanten,
     den die BLF nicht kennt. Preis: Es gibt keine Stufen; ob jemand reagiert, sichert PAM nicht.
   - **Sonst:** eigene Empfänger des Betreibers für die Installation, mit Stufen wie je Mandant. Preis: ein weiterer
     Plan, den jede Installation festlegen muss.

## Nicht geprüft

- Ob die geschätzten Werte in `SPEC-146` erreichbar sind; der User hat sie entschieden.
- Die Erfüllung einer DoD; das ist Aufgabe des Verifiers.
- Abschnitte außerhalb des Eingangs-Kontexts nur per Suche.

## Summary

| Kategorie | Anzahl | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 1 | 1 | 0 |
| MEDIUM | 4 | 4 | 0 |
| LOW | 8 | 6 | 2 |
| INFO | 0 | 0 | 0 |

**Verdikt:** Noch nicht mergen. F-980 vor allem anderen beheben, danach F-981 bis F-984; F-984 hängt an Frage 1.
