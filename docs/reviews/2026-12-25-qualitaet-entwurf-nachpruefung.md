# Review-Report: Nachprüfung zu Zeitgrundlage und Betriebsgrenzen — 2026-12-25

**Review-Art:** Plan und Spezifikation — Nachprüfung zu LH-QA-05 und LH-QA-10 nach Umsetzung von F-993 bis F-996, nur
die geänderten Stellen und ihre unmittelbaren Bezüge.

**Gegenstand** (Zweig `qualitaet-entwurf`, Basis `70c73cf`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `4981ef70470b94441e3aa551666a612c6130994ccd8e0ecf13bcff3f6f578143` |
| `docs/plan/adr/README.md` | `f39ebd55b9d500e1f21df74d7107214e1132b9d1c16bdf80653003cdca1e2103` |
| `spec/architecture.md` | `8a2fbdea60ecd1e00e3a24c36682e81d9b728f3e01c8da4357b53902bef99821` |
| `spec/specification.md` | `f98d753e36d3a9eb98e730d9ffc5306d4837f6791d8ceba819357244018a8bf5` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Vorgänger:** [Zweitprüfung](2026-12-25-qualitaet-entwurf-zweitpruefung.md) ·
**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag und der Unterschied zum Stand der Zweitprüfung
- LH-QA-05.a, LH-QA-10.a, `SPEC-142`, `SPEC-144`; zum Vergleich LH-FA-07.a, 10.a und 18.a, `SPEC-024` und die Regeln
  der Architektur zu eigenen Datensätzen
- Aus open-iam `SPEC-446` Nr. 2, 3 und 7, nur zum Vergleich
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Bemerkung |
|---|---|---|
| F-993 | behoben | – |
| F-994 | teilweise | bei `maxResponseTime` erfährt der Betreiber das Ende nach einem Absturz nicht, bei `loadProfile` ist der Weg nicht möglich: F-997 |
| F-995 | behoben | zweite Frage nach 10 Sekunden |
| F-996 | behoben | – |

## Fragen des Auftrags

| Frage | Antwort |
|---|---|
| „Dauerhaft fest“ bei `loadProfile` | Nicht möglich. Tabellen eines externen Moduls sind mandantengebunden; eine ohne Mandant ist ein Programmfehler (`open-iam:SPEC-446` Nr. 2). Auch die eigene Architektur sagt, Daten der ganzen Installation halte PAM nicht. Mein Vorschlag zu F-994 war insoweit falsch. Es genügt, dass jeder Prozess selbst meldet: F-997 |
| `MeasureStart` bei wartenden Maßnahmen | Kein Finding. Wartet der Wechsel auf andere Grants, ist das Ende des letzten davon selbst ein Anlass mit eigenem `MeasureStart`; ein zu später Beginn fällt dort auf. Endet das Warten anders, etwa mit `maxGrantWait`, misst `maxStartDelay` den Beginn nicht mehr. Unbemerkt bleibt es trotzdem nicht: Der Entzug ist ab seinem Beginn nach `maxRevocationTime` überfällig, und PAM wiederholt die Eskalation, bis die Exposition endet (LH-FA-10.a) |
| Start mit `UNKNOWN` | Kein Finding. Der Prozess beginnt nichts Neues. Beim Start tragen alle Bindungen schon `TARGET_ENVIRONMENT_STALE`, und die BLF hält ihre Erweiterungen an. Diese Sperre endet nur, wenn alle Nachweise zählen, was bei unklarer Zeit nicht der Fall ist. Nach der zweiten Frage kommt `CLOCK_SKEW_EXCEEDED` hinzu |

---

## Findings

### HIGH

Keine.

### MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-997 | MEDIUM | **Fehler.** PAM soll eine Überschreitung von `loadProfile` dauerhaft und ohne Mandant festhalten. Dafür gibt es keinen Ort. Fall: Ein Implementer legt die nötige Tabelle ohne Mandant an; die BLF weist sie beim Binden der Ressourcen als Programmfehler ab, und die Installation startet nicht. Auch bei `maxResponseTime` bleibt eine Lücke: Stürzt der Prozess nach dem Beginn ab, ist die Überschreitung „mit ihm vorbei“, aber niemand sagt es dem Betreiber; bei ihm steht sie offen. | `open-iam:SPEC-446` Nr. 2; `spec/architecture.md` „Daten der ganzen Installation hält PAM nicht“ | `spec/specification.md` „PAM hält die Überschreitung dauerhaft fest“ (Z. 6223–6224) | Beide Grenzen gleich regeln, ohne Datensatz, mit `processId: UUID` als Pflicht: „Jeder Prozess meldet, was er selbst feststellt, bei `loadProfile` also jeder dieselbe Überschreitung; Beginn und Ende gelten allein für ihn. Solange sie besteht, wiederholt er die Meldung je Minute. Bleibt sie 5 Minuten aus, gilt sie als beendet; die Anwenderdokumentation nennt das. Überschritten ist eine Grenze, solange ein Prozess sie meldet.“ | Daten ohne Mandant |

### LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-998 | LOW | **Fehler.** `ClockReport` hat dieselbe Grenze: Ein Bestand über die ganze Installation ist nicht möglich, und der Text sagt nicht, dass die Meldung je Mandant steht. Bei `ProcessFinding` sagt `SPEC-024` es ausdrücklich („in jedem Mandanten mit betroffenen Bindungen“). Offen ist auch, dass die Meldung zusammen mit der Sperre entsteht. Fall: Ein Prozess setzt die Sperre und erst später die Meldung; ein anderer findet keine Meldung und hebt die Sperre auf. | `open-iam:SPEC-446` Nr. 2, `SPEC-024` | `spec/specification.md` „ist, erneuert er seine Meldung (`ClockReport`) mindestens einmal je Minute“ (Z. 6176) | „Mit der Sperre hält er in derselben Transaktion in jedem Mandanten mit Bindungen eine Meldung (`ClockReport`) fest und erneuert sie dort mindestens einmal je Minute.“ Danach: „Die Sperre endet in einem Mandanten, wenn dort keine Meldung mehr besteht.“ | Daten ohne Mandant |

### INFO

Keine.

---

## Fragen an den User

Keine neue. Offen bleibt die Frage zu F-984: Wer erfährt, dass eine Grenze der ganzen Installation überschritten ist?

## Nicht geprüft

Alles, was seit der Zweitprüfung unverändert ist, außer den genannten Bezügen.

## Summary

| Kategorie | Anzahl | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 0 | 0 | 0 |
| MEDIUM | 1 | 1 | 0 |
| LOW | 1 | 1 | 0 |
| INFO | 0 | 0 | 0 |

**Verdikt:** Noch nicht mergen. F-997 und F-998 beheben; die Entscheidung des Users zu F-984 steht aus.
