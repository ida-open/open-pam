# Review-Report: Zweitprüfung zu Qualitätsanforderungen und Rahmenbedingungen — 2026-12-25

**Review-Art:** Plan und Spezifikation — Zweitprüfung zu LH-QA-01 bis LH-QA-10 und LH-RB-01 bis LH-RB-04 nach Umsetzung
von F-980 bis F-992, in Spezifikation, Architektur und [ADR-0001](../plan/adr/0001-modulschnitt.md).

**Gegenstand** (Zweig `qualitaet-entwurf`, Basis `70c73cf`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `4981ef70470b94441e3aa551666a612c6130994ccd8e0ecf13bcff3f6f578143` |
| `docs/plan/adr/README.md` | `f39ebd55b9d500e1f21df74d7107214e1132b9d1c16bdf80653003cdca1e2103` |
| `spec/architecture.md` | `32c30071b80d238465562fbf0406cf44fe03e35297d635e8fb7719a39d7d83f6` |
| `spec/specification.md` | `80dc2f6239bc074b1cdadd753dffca90922b01cc86e51f6379a2c736f246f1ca` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Vorgänger:** [Erste Prüfung](2026-12-25-qualitaet-entwurf.md) ·
**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag, `git diff HEAD` und sein Unterschied zum Stand der ersten Prüfung
- Aus der Spezifikation LH-QA-05.a, 09.a, 10.a und die Übersicht, `SPEC-018`, 142 bis 144; zum Vergleich LH-FA-03.a,
  10.a, 16.a, 17.a und 19.a, `SPEC-006`, 024, 090, 102 und 110
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Bemerkung |
|---|---|---|
| F-980 | behoben | gilt auch für das Wiederherstellungsprotokoll |
| F-981 | behoben | passt zu LH-FA-16.a und `SPEC-090`; mit dem Ende der Prüfung fällt auch der Empfänger weg |
| F-982 | behoben | siehe „Prüfpunkte“; ein einzelner Aussetzer sperrt noch alles: F-995 |
| F-983 | behoben | bei einem Wechsel, der auf andere Grants wartet, bleibt eine falsche Meldung: F-993 |
| F-984 | nach der Empfehlung umgesetzt | Die Entscheidung des Users steht aus. Lücke bei mehreren Prozessen: F-994 |
| F-985 | behoben | doppelte `maxClockSkew` |
| F-986 | behoben | `consumedAt` „nie zurückgesetzt“, Prüfwert der `requestId` |
| F-987 | behoben | `maxRevocationTime` allein nach LH-FA-10.a |
| F-988 | behoben | `names` |
| F-989 | behoben | `NONE` |
| F-990 | behoben | `OPERATING_LIMITS_MISSING` |
| F-991 | behoben | Regeln und Überprüfungspläne genannt |
| F-992 | behoben | – |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| Ende der Zeitsperre | Absturz: Ein anderer oder der neu gestartete Prozess entfernt die alte Meldung nach 5 Minuten eigener Beobachtung. Alle Prozesse unklar: Die Sperre bleibt, wie gewollt. Neustart mit neuer `processId`: Die alte Meldung läuft aus, die neue gilt für sich. Ein angehaltener Prozess setzt seine Meldung mit der nächsten Abfrage neu |
| Löschen nach Frist | Die Abfrage unmittelbar davor deckt auch einen Sprung zwischen zwei regelmäßigen Abfragen |
| Pflichtport | `PORT_NOT_CONFIGURED` für `PamOperatorNotice` passt zu LH-FA-19.a, „Betriebsbereit“ |
| Grenzen je Mandant | Betriebssicht, `LimitState` und Eskalation nennen nur noch `maxStartDelay`, `maxRevocationTime`, `maxEscalationTime` und `maxOutage`; Architektur, Zeile „Betriebsgrenze überschritten“, und ADR stimmen überein |

---

## Findings

### HIGH

Keine.

### MEDIUM

Keine.

### LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-993 | LOW | **Fehler.** PAM beginnt eine Maßnahme, sobald ihre Voraussetzung erfüllt ist. Ist die einzige nötige der Wechsel eines gemeinsam genutzten Passworts, wartet sie auf das Ende anderer Grants, und `MeasureStart` bleibt so lange offen. Fall: Zwei Personen kennen dasselbe Passwort (`SHARED`), der Grant der einen endet, der andere läuft noch einen Monat. Nach `maxStartDelay` meldet PAM, es habe zu spät begonnen, obwohl es nichts beginnen darf; die Verteilung `pam.revocation.start_delay` zeigt einen Monat. Die Exposition selbst ist über `maxRevocationTime` schon gemeldet. | LH-FA-10.a, „Maßnahmen“ | `spec/specification.md` „die erste nötige Maßnahme erteilt oder feststellt, dass“ (Z. 6208) | „…die erste nötige Maßnahme erteilt oder feststellt, dass keine nötig ist oder jede nötige noch auf ihre Voraussetzung wartet.“ | Messung ohne eigenes Zutun |
| F-994 | LOW | **Fehler.** `maxResponseTime` misst jeder Prozess für sich, das Lastprofil ermittelt jeder für die ganze Installation. `report` sagt nicht, welcher Prozess meldet. Fall: A und B sind beide zu langsam und melden den Beginn. A erholt sich und meldet `ended`; der Betreiber hält die Überschreitung für beendet, B ist weiter zu langsam. Stürzt ein Prozess nach dem Beginn ab, kommt nie ein Ende. Beim Lastprofil kommt jede Meldung doppelt. Außerdem fehlt eine Frist, nach der ein Aufruf als gescheitert gilt. | LH-QA-10 | `spec/specification.md` „PamOperatorNotice { report(limit: Text, allowed: Text, measured: Text, since: Instant, ended: Boolean) }“ (Z. 6204) | `processId: UUID?` ergänzen: „gesetzt bei `maxResponseTime`; endet der Prozess, gilt seine Meldung als beendet, und ein anderer meldet das, wie bei `ClockReport`. Eine Überschreitung von `loadProfile` hält PAM dauerhaft fest, und ein Prozess meldet sie für alle. Keine Antwort nach 3 Sekunden und jede Ausnahme gelten als gescheitert.“ | Zustand mehrerer Prozesse |
| F-995 | LOW | **Fehler.** Eine einzige Abfrage ohne Antwort in 3 Sekunden sperrt sofort alle Bindungen aller Mandanten. Bei der Adapterquelle verlangt `SPEC-024` zwei Fragen nacheinander, „damit ein einzelner Aussetzer keine Entzugsvorgabe auslöst“. Fall: Der Zeitdienst antwortet einmal nach 4 Sekunden. Jede Bindung ist bis zur nächsten Abfrage gesperrt, und Grants mit `onHold = END` und einer `holdTolerance` unter einer Minute enden endgültig, obwohl die Uhr stimmt. | LH-QA-05, `SPEC-024` | `spec/specification.md` „Keine Antwort nach 3 Sekunden, eine Ausnahme oder ein `checkedAt`“ (Z. 6171) | In `SPEC-142` ergänzen: „Bleibt eine Antwort aus, beginnt der Prozess nichts Neues; Sperre und Meldung setzt er erst, wenn auch die nächste Abfrage ohne Antwort bleibt. Eine gemeldete zu große Abweichung wirkt sofort.“ | Aussetzer mit endgültiger Folge |

### INFO

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-996 | INFO | **Ergänzung.** Die Liste dessen, was die einbettende Anwendung einbindet, nennt die Zeitquelle, aber nicht den neuen Pflichtvertrag für Meldungen an den Betreiber. Die ADR nennt beide. | `SPEC-144` | `spec/architecture.md` „den Kanal für Eskalationen, die Zeitquelle“ (Z. 182) | Aufzählung unvollständig |

---

## Fragen an den User

Keine neue. Offen bleibt Frage 1 der ersten Prüfung: Wer erfährt, dass eine Grenze der ganzen Installation überschritten
ist? Der Text folgt der Empfehlung (allein der Betreiber, ohne Stufen).

## Nicht geprüft

- Die Erfüllung einer DoD; das ist Aufgabe des Verifiers.
- Unveränderte Abschnitte außerhalb des Eingangs-Kontexts.

## Summary

| Kategorie | Anzahl | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 0 | 0 | 0 |
| MEDIUM | 0 | 0 | 0 |
| LOW | 3 | 3 | 0 |
| INFO | 1 | 0 | 1 |

**Verdikt:** Alle Findings der ersten Prüfung sind umgesetzt. Vor dem Merge steht die Entscheidung des Users zu F-984
aus; F-993 bis F-995 sollten mit behoben werden.
