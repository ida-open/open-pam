# Review-Report: Zweitprüfung zum Notfallzugriff — 2026-12-24

**Review-Art:** Plan und Spezifikation — Nachprüfung der Korrekturen zu F-675 bis F-686 in Spezifikation, Architektur
und [ADR-0001](../plan/adr/0001-modulschnitt.md), gegen Lastenheft, Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `notfallzugriff-entwurf`, Basis `6c85f0b`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `dcb7db1ed89cec920bc04b9fd4812d5fadd16e2317f5461cdb27e1dc2cd7e807` |
| `spec/architecture.md` | `c741ab3a99fb8e9c5d89ed2d4e8bb1b28fabcbadce6f4ec441dee4f003a786a8` |
| `spec/specification.md` | `19846f6d7e76086fab9ccfaba03129e0e48e0d9add98cf3ea79d45d3ebe53596` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Vertrag:** open-iam `061dc64fe`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-notfallzugriff-entwurf`, der Prüfauftrag, die neun früheren und die drei neuen Entscheidungen
  des Users
- `spec/lastenheft.md`, LH-FA-09, 10 und 17; `AGENTS.md`
- Aus der Spezifikation LH-FA-09.a, `SPEC-077` bis `SPEC-086` und die geänderten Stellen in LH-FA-06.a, 07.a, 08.a und
  18.a
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-675 | behoben | Regel und Sperren brauchen einen äußeren Beleg, sonst eine neue Freigabe; LH-FA-18.a nennt beide |
| F-676 | behoben | Stand, Prüfungen und Sperren hängen am Notfallziel; eine zweite Regel umgeht sie nicht. Folgen: F-688, F-692 |
| F-677 | behoben | `PROVISIONED` wird bei Ausfall des Audits vor dem Festhalten abgelehnt, der wartende Entzug ist genannt |
| F-678 | behoben | Voraussetzungen beim Freigeben, beim Auslösen und in der regelmäßigen Prüfung |
| F-679 | behoben | `SPEC-085` mit klarer Bedeutung von `DELIVERED`; ADR und Architektur nennen den Vertrag |
| F-680 | behoben | Ausgang über `EXPOSURE_END`, Wirkung nur am Notfallziel, `reportedBy`, Benachrichtigung |
| F-681 | behoben | Eigener Absatz „Andere Regeln“ nach Entscheidung 1. Umfang: F-690 und Frage 1 |
| F-682 | behoben | Eine vor der Entscheidung vorgelegte Fassung hebt die Sperre nicht auf |
| F-683 | behoben | Verwaiste Einträge werden gelesen und nachgetragen. Rest bei mehreren Prozessen: F-691 |
| F-684 | behoben | Rolle und Abbildung sind benannt; `rotateAfterSession` nur mit Wechselregel |
| F-685 | behoben | `entryId` und `kind`, `personId` am Empfänger, Liste nicht leer |
| F-686 | behoben | Das Diagramm trennt gewöhnliches Audit und Ablage |
| F-687 | offen, gewollt | Folgt mit `LH-FA-15` |

## Die Fragen des Auftrags

- **Mehrere Wege, neue Fassung, externe Nutzung, Restore:** Die berechnete Bereitschaft trägt, und ein Zustand ohne
  Ausgang entsteht nur bei weiter benötigten Rechten (F-689). Eine externe Nutzung während einer Auslösung führt zu
  zwei Einträgen in `openUses`; `FREE` folgt erst nach beiden. Nach einem Restore räumt PAM im Zweifel auf.
- **Erste Prüfung bei `EXCLUSIVE` oder fremdem Grant:** Dass sie scheitert, ist richtig, denn die Herausgabe scheiterte
  auch. Es fehlt die baldige Wiederholung (F-688).
- **`PROVISIONED`:** Bereitschaft und Ziel passen. Gewöhnliche Grants anderer Personen stören nur das Aufräumen (F-689).
- **„Andere Regeln“:** Eindeutig bei leeren `resourceKeys`, über Bindungen hinweg und für Rollen, denn das Notfallziel
  ist unabhängig von der Bindung bestimmt. An drei Stellen geht der Absatz über die Entscheidung hinaus: vorgelegte
  Regeln (F-690), die Ressource, über die der Weg führt, und das Zurückziehen einer Wechselregel (Frage 1).
- **Ersatznachweis:** Trägt nach einem Absturz und bei `PROVISIONED`. Offen sind zwei gleichzeitige Prozesse (F-691) und
  die Vergabe von `sequence` (F-693).
- **Übereinstimmung:** Schemas, Codes, Architektur und ADR passen zueinander.

## Umsetzung der neuen Entscheidungen des Users

| Nr. | Entscheidung | Ergebnis |
|---|---|---|
| 1 | Auslösende Personen geben keine anderen Regeln frei | umgesetzt, teils weiter gefasst; Feststellungen bleiben unberührt |
| 2 | Vorlegende und freigebende Person darf prüfen | umgesetzt |
| 3 | Meldende Person prüft externe Nutzung nicht | umgesetzt, `reportedBy` hält sie fest |

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| Herausgabe und Sitzung zum selben Konto, eine ausgelöst | Beide Wege gesperrt bis `FREE` und Prüfung: geht auf |
| Neue Fassung, erste Prüfung scheitert | Weg fehlt lange: F-688 |
| `NOT_JUSTIFIED`, neue Fassung war schon vorgelegt | Sperre bleibt: geht auf |
| Regel während der Nutzung zurückgezogen, neue vorgelegt | Freigabe erst nach `CLEARED`: geht auf |
| `PROVISIONED`, zweiter Grant für dasselbe Recht | Ziel bleibt `RESTORING`: F-689 |
| Externe Nutzung ohne Konto | Zwei Personen stellen das Ende fest: geht auf |
| Absturz nach dem Ablegen, ein Prozess | Als gescheitert nachgetragen: geht auf |
| Dasselbe, zweiter Prozess startet gleichzeitig | Falscher Nachtrag möglich: F-691 |
| Zurückgezogene Regel nach Restore | Ohne Beleg nicht nutzbar: geht auf |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-688 | MEDIUM | **Fehler: Nach einer gescheiterten ersten Prüfung bleibt der Weg unnötig lange gesperrt.** Bereit ist ein Weg erst nach einer bestandenen Prüfung seit Freigabe und letzter Auslösung. PAM beginnt sie einmal von selbst; danach sagt nur `testInterval`, wann die nächste folgt. Fall 1: Bei `EXCLUSIVE` kennt gerade ein anderer mit gültigem Grant den Wert, oder der Benachrichtigungskanal ist kurz gestört. Die Prüfung scheitert. Eine Stunde später wäre alles in Ordnung, die nächste Prüfung folgt aber erst nach Wochen. Fall 2: Der Weg ist bereit, dann wird eine neue Fassung freigegeben. Die bisherige gilt nicht mehr, die neue besteht ihre erste Prüfung nicht; ein bis dahin nutzbarer Weg fehlt im Notfall. | `LH-FA-09` (Notfallwege sind verfügbar und geprüft) | `spec/specification.md` · „PAM beginnt diese Prüfung jeweils von selbst“ (Z. 905); `spec/specification.md` · „PAM prüft jeden Weg mindestens einmal je `testInterval`“ (Z. 908) | „Scheitert sie, wiederholt PAM sie mindestens einmal je `maxEnvironmentAge`, bis sie bestanden ist; auch eine berechtigte Person kann sie anstoßen.“ Für eine neue Fassung zusätzlich: PAM prüft sie schon vor der Freigabe und zeigt das Ergebnis, sodass wer freigibt weiß, ob der Weg danach bereit ist | Bereitschaft |
| F-689 | MEDIUM | **Fehler: Ein weiter benötigtes Recht hält das Notfallziel auf Dauer gesperrt.** Beim Aufräumen muss jedes bereitgestellte Recht entzogen sein. Verlangt ein gewöhnlicher Grant oder ein Grundbedarf dasselbe Feld oder Mitglied, lässt die BLF es zu Recht stehen. Fall: P löst `PROVISIONED` für eine Gruppe aus und erhält während des Notfalls einen genehmigten Grant für dasselbe Recht. Der Notfall endet, die Mitgliedschaft bleibt, das Ziel steht auf `RESTORING`, bis der andere Grant endet. Solange ist jeder Notfallweg zu dieser Ressource gesperrt, auch für andere Personen, und PAM eskaliert einen Entzug, der nicht geschuldet ist. | `LH-FA-09`, `LH-FA-10` | `spec/specification.md` · „und jedes bereitgestellte Recht entzogen“ (Z. 894); `spec/specification.md` · „Jede Sitzung ist beendet, jede Lease widerrufen“ (Z. 894) | „… und jedes bereitgestellte Recht entzogen, soweit es kein anderer gültiger Grant, Grundbedarf oder keine Schutzmaßnahme verlangt; PAM hält fest, was deshalb bestehen bleibt.“ `CLEARED` in `SPEC-078` ebenso | `PROVISIONED` |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-690 | LOW | **Fehler.** Schon eine nur vorgelegte Notfallregel schließt die in ihr genannten Personen vom Freigeben anderer Regeln aus. Eine Vorlage hat keinen anderen Ausgang als die Freigabe; `EmergencyPolicy` kennt weder Ablehnung noch Rücknahme. Fall: Jemand legt eine Regel vor, die alle übrigen Berechtigten als auslösende Personen nennt. Danach kann niemand mehr eine Herausgabe-, Sitzungs- oder Wechselregel für das Ziel freigeben, auch keine, auf die ein Entzug wartet. | Entscheidung 1 des Users; `LH-FA-10` | `spec/specification.md` · „Wen eine vorgelegte oder geltende Notfallregel als auslösende Person nennt“ (Z. 822); `spec/specification.md` · „proposedBy: ActingPerson, proposedAt: Instant“ (Z. 3614) | Nur die geltende Regel ausschließen lassen. Was eine auslösende Person schon vorher freigegeben hat, zeigt PAM beim Freigeben der Notfallregel bereits an; das deckt den Fall davor. Alternativ eine Vorlage zurücknehmen und ablehnen lassen | Blockade durch Vorlage |
| F-691 | LOW | **Fehler.** Beim Start gilt jeder Eintrag der Ablage ohne eigene Auslösung als gescheitert. Laufen mehrere Prozesse, kann er zu einer Auslösung gehören, die gerade entsteht. Fall: A hat den Nachweis abgelegt und hält gleich seinen Stand fest; B startet, findet nichts und trägt „kein Grant“ ein. Danach gelingt A. Der Nachweis widerspricht dann einem tatsächlichen Zugang. | `LH-FA-09`, `LH-FA-16` | `spec/specification.md` · „Zu ihnen entstand kein Grant; PAM trägt das nach“ (Z. 882); `spec/specification.md` · „hält seinen eigenen Stand danach ohne Audit-Ereignis fest“ (Z. 873) | „PAM hält die `useId` zuerst dauerhaft als gescheitert fest; eine Auslösung mit dieser `useId` kann danach nicht mehr entstehen.“ Beide Schritte schließen sich dann in der Datenhaltung gegenseitig aus | Zwei Prozesse |
| F-692 | LOW | **Ergänzung.** Je Notfallziel und Art des Zugangs ist nur noch eine Regel zulässig. Zwei verschiedene Rechte an derselben Ressource oder zwei Personenkreise mit unterschiedlichem Umfang für dasselbe Konto lassen sich damit nicht trennen; es bleibt eine gemeinsame, weitere Regel. Für den Schutz ist die Grenze nicht mehr nötig, denn Stand und Sperren hängen am Ziel. | `LH-FA-09` (auf den erforderlichen Umfang begrenzt) | `spec/specification.md` · „Je Notfallziel und Art des Zugangs gilt höchstens eine Regel“ (Z. 3636) | Mehrere Regeln je Ziel zulassen und wer freigibt, die übrigen zeigen; die Begriffsbestimmung entsprechend anpassen. Mein Vorschlag zu F-676 enthielt die Grenze noch, bevor es den Datensatz je Ziel gab | Umfang |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-693 | INFO | **Ergänzung.** Mehrere Prozesse schreiben Ereignisse derselben Auslösung in die Ablage, etwa Entzug und Benachrichtigung. Wer `sequence` vergibt und was nach einem Absturz zwischen Vergabe und `append` geschieht, steht nirgends. Vorschlag: PAM vergibt sie mit dem Eintrag in seiner Datenhaltung und wiederholt ein fehlendes `append` mit derselben `entryId`. | `SPEC-079` | `spec/specification.md` · „`sequence` zählt je Auslösung lückenlos“ (Z. 3681) | Reihenfolge |

## Fragen an den User

1. Eine auslösende Person darf nach deiner Entscheidung für dasselbe Konto keine anderen Regeln freigeben. Der Text
   schließt sie zusätzlich in zwei Fällen aus: bei Regeln für die Ressource, über die eine Sitzung führt, auch wenn sie
   ein anderes Zielkonto betreffen, und als eine der beiden Personen beim Zurückziehen einer Wechselregel. Soll das so
   gelten? Mein Vorschlag: ja für das Zurückziehen, denn danach könnte das Notfallkonto nicht mehr gewechselt werden;
   bei der Ressource nur, wenn die Regel das Notfallziel als Zielkonto nennt.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Umgehung über andere Regel, Fassung oder Art des Zugangs | Kein Weg mehr gefunden |
| Zugang ohne Nachweis oder ohne bestandene Prüfung | Kein Weg gefunden |
| Benachrichtigung | Vertrag, Zustände und Arten der Nachricht passen zum Text |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen |

## Nicht geprüft

- Stände von open-iam nach `061dc64fe`; konkrete Ablagen und Benachrichtigungswege; ein Build.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 2 |
| LOW | 3 |
| INFO | 1 |

## Verdikt

Noch nicht bereit für den Commit, aber nah daran. F-688 und F-689 sind vorher zu beheben, jeweils mit ein bis zwei
Sätzen. F-690 bis F-692 sollten in derselben Runde mitgehen. F-693 ist freigestellt. Frage 1 hält den Commit nicht auf,
sollte aber vor dem Merge nach `main` beantwortet sein.
