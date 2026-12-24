# Review-Report: Schlussprüfung zum Notfallzugriff — 2026-12-24

**Review-Art:** Spezifikation — Nachprüfung der Korrekturen zu F-688 bis F-693, des geänderten Umfangs von „Andere
Regeln“ und der Stellen, die sie berühren, gegen Lastenheft, Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `notfallzugriff-entwurf`, Basis `6c85f0b`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `dcb7db1ed89cec920bc04b9fd4812d5fadd16e2317f5461cdb27e1dc2cd7e807` |
| `spec/architecture.md` | `c741ab3a99fb8e9c5d89ed2d4e8bb1b28fabcbadce6f4ec441dee4f003a786a8` |
| `spec/specification.md` | `aed37932f528a009ce3c073c45a018d6814b348b4908dd3e7603714e6d533630` |

ADR und Architektur sind gegenüber der Zweitprüfung unverändert. Alle drei Dateien waren zu Beginn und am Ende gleich.

**Vertrag:** open-iam `061dc64fe`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-notfallzugriff-zweitpruefung`, der Prüfauftrag und die Entscheidungen des Users
- `spec/lastenheft.md`, LH-FA-09
- Aus der Spezifikation LH-FA-09.a, `SPEC-077` bis `SPEC-079`, `SPEC-085`, `SPEC-086` und die Stellen zu Notfallregeln
  in LH-FA-06.a, 07.a und 08.a
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-688 | behoben | Wiederholung je `maxEnvironmentAge`, Prüfung schon vor der Freigabe. Folgen: F-695, F-696 |
| F-689 | behoben | Nur der Bedarf aus der Auslösung muss entfallen sein; `CLEARED` in `SPEC-078` spricht vom Zugang „aus ihr“ und passt |
| F-690 | behoben | Nur eine geltende Notfallregel schließt aus; was früher freigegeben wurde, wird angezeigt |
| F-691 | im Kern behoben | Die `useId` wird zuerst dauerhaft festgehalten. Rest beim neuen Zustand: F-694 |
| F-692 | behoben | Mehrere Regeln je Ziel, die übrigen werden beim Freigeben gezeigt; keine alte Grenze mehr im Text |
| F-693 | behoben | `lastSequence` und `entryId` stehen vor dem Senden fest |

## Die Fragen des Auftrags

- **F-688, altes Ergebnis einer Vorlage:** Es öffnet keinen Zugang unsicher. Beim Auslösen prüft PAM Regel, Anmeldung,
  Voraussetzungen und Bindung neu, und der Ersatznachweis muss den echten Eintrag annehmen. Ein altes Ergebnis kann nur
  die Anzeige „bereit“ verfälschen; das deckt danach `testInterval` ab. Zu früh zählt eine Prüfung während der Nutzung
  (F-695).
- **F-689:** Trägt. Endet der andere Bedarf später, entzieht PAM das Recht mit ihm; das Notfallziel wartet nicht darauf.
- **F-690:** Trägt. Der Zeitraum vor der Freigabe ist durch die Anzeige abgedeckt.
- **F-691, der andere Prozess war schneller:** Dann gilt seine Auslösung, und PAM trägt keinen Fehlschlag nach. War der
  prüfende Prozess schneller, entsteht kein Grant; die Person löst erneut aus. Beides ist eindeutig. Offen ist nur, wie
  `FAILED` in den übrigen Feldern wirkt (F-694).
- **F-692:** Trägt. Stand und Sperren am Ziel gelten für jede Regel. Die Folge für das Freigeben steht in Frage 1.
- **F-693:** Trägt bei zwei Prozessen und nach einem Absturz: Der Eintrag steht samt Nummer fest, bevor PAM ihn sendet.
- **„Andere Regeln“:** Der Text entspricht jetzt der Entscheidung „dasselbe Konto“. Fehlt an einer Ressource die Angabe
  eines Zielkontos, ist sie selbst das Zielkonto (`SPEC-065`) und damit erfasst; eine Regel für die ganze Klasse auch.
  Die Verweise in LH-FA-06.a, 07.a und 08.a passen. Rest: F-697.

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-694 | LOW | **Fehler.** `FAILED` ist nicht überall nachgezogen. `openUses` nennt weiter jede Auslösung, die nicht `CLEARED` ist, und `FREE` verlangt eine leere Liste. `review` ist Pflicht und kennt keinen Wert für „entfällt“. Fall: PAM stürzt nach dem Ablegen des Nachweises ab und hält die `useId` als `FAILED` fest. Wörtlich umgesetzt bleibt sie in `openUses`, denn `CLEARED` wird sie nie; das Notfallziel wird nicht mehr `FREE`. Mit `review` = `PENDING` gilt sie zudem auf Dauer als nicht geprüft, und die Person bleibt vom Freigeben anderer Regeln ausgeschlossen. Nur der Zusatz „die auf das Ziel wirkt“ und der Satz zur entfallenden Prüfung sprechen dagegen. | `LH-FA-09`; `SPEC-078`, `SPEC-086` | `spec/specification.md` · „die auf das Ziel wirkt und nicht `CLEARED` ist“ (Z. 3725); `spec/specification.md` · „NOT_JUSTIFIED, reviewedBy: ActingPerson?, reviewedAt“ (Z. 3653) | In `SPEC-086` „nennt jede offene Auslösung, die auf das Ziel wirkt“. In `SPEC-078` `review` um `NOT_REQUIRED` ergänzen, nur bei `FAILED`. In „Nachträgliche Prüfung“ „Jede Auslösung außer einer mit `FAILED`“ | Neuer Zustand |
| F-695 | LOW | **Fehler.** Eine Prüfung während der Nutzung zählt als Prüfung nach der Nutzung. Bereit macht jede bestandene Prüfung „seit der letzten Auslösung“, und die Auslösung liegt am Anfang. Fall: Auslösung um 10 Uhr, die regelmäßige Prüfung besteht um 10:30 Uhr, um 11 Uhr endet der Notfall, danach wechselt PAM das Credential. Mit `FREE` ist der Weg sofort bereit, obwohl niemand ihn nach dem Wechsel geprüft hat. Unsicher wird dadurch kein Zugang, denn beim Auslösen prüft PAM neu; aber die verlangte Prüfung der Wiederherstellung fehlt, und ein defekter Weg fällt erst im nächsten Notfall auf. Dasselbe gilt für eine Vorlage, die während der Nutzung geprüft wurde. | `LH-FA-09` (Wiederherstellung des Notfallwegs geprüft) | `spec/specification.md` · „letzten Auslösung am Ziel einmal die Prüfung bestanden hat“ (Z. 908) | „… und seine geltende Fassung einmal die Prüfung bestanden hat, seit das Ziel zuletzt `FREE` wurde“; dafür in `SPEC-086` ein Feld `freeSince`. Eine Prüfung, die vorher begann, zählt nicht | Zeitpunkt der Prüfung |
| F-696 | LOW | **Fehler.** Jede Wiederholung enthält auch die Testnachricht und den Testeintrag. Scheitert die Prüfung länger, etwa weil bei `EXCLUSIVE` ein anderer den Wert mit gültigem Grant kennt, erhalten alle Empfänger je `maxEnvironmentAge` eine Testnachricht. Wer im Notfall reagieren soll, übersieht dann leicht die echte. Für eine Vorlage hat das kein Ende: Sie wird nie abgelehnt oder zurückgenommen, und eine einzelne Person löst es aus. Das geht auf meinen Vorschlag zu F-688 zurück, der die Nachricht nicht bedachte. | `LH-FA-09` (Benachrichtigung) | `spec/specification.md` · „zum Bestehen mindestens einmal je `maxEnvironmentAge` (`SPEC-018`)“ (Z. 909); `spec/specification.md` · „vollständiges `observe` des Vermittlers, Annahme eines Testeintrags“ (Z. 914) | „Eine Wiederholung prüft nur, was noch nicht bestanden ist, und zuletzt noch einmal alles außer Testnachricht und Testeintrag. Eine Vorlage prüft PAM einmal und danach, wenn eine berechtigte Person es verlangt.“ | Wiederholung |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-697 | INFO | **Ergänzung.** Der Ausschluss nach dem Ende einer Regel nennt nur das Zurückziehen. Gibt es stattdessen eine neue Fassung, die die Person nicht mehr nennt, ist ihre ungeprüfte Auslösung dem Wortlaut nach kein Hindernis mehr: Sie darf für das Ziel eine Herausgaberegel freigeben. Vorschlag: „Dasselbe gilt, solange eine Auslösung der Person am Notfallziel nicht geprüft ist, auch wenn keine geltende Regel sie mehr nennt.“ | Entscheidung des Users zu anderen Regeln | `spec/specification.md` · „Dasselbe gilt nach dem Zurückziehen der Notfallregel“ (Z. 824) | Neue Fassung |

## Fragen an den User

1. Darf eine Person, die eine Notfallregel als auslösend nennt, für dasselbe Konto eine **andere Notfallregel**
   freigeben, in der sie selbst nicht steht? Der Text erlaubt es; deine Entscheidung nennt nur Herausgabe, Sitzung und
   Wechsel. Zwei Personen könnten sich so gegenseitig freigeben: Jede legt eine Regel für sich vor, die andere gibt sie
   frei. Bisher war das nur bei verschiedener Art des Zugangs möglich. Mein Vorschlag: ausschließen, wie bei den anderen
   Regeln.
2. Das Zurückziehen einer Wechselregel durch eine auslösende Person legt der Koordinator schon vor. Mein Vorschlag
   bleibt: ausgeschlossen lassen.

## Nicht geprüft

- Stellen, die seit der Zweitprüfung unverändert sind und die Korrekturen nicht berühren.
- Stände von open-iam nach `061dc64fe`; konkrete Ablagen und Benachrichtigungswege; ein Build.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 3 |
| INFO | 1 |

## Verdikt

Bereit für den Commit auf diesem Zweig. F-694 bis F-696 sollten vor dem Merge nach `main` behoben sein, jeweils mit ein
bis drei Sätzen. F-697 ist freigestellt. Die Fragen an den User halten den Commit nicht auf, sollten aber vor dem Merge
beantwortet sein.
