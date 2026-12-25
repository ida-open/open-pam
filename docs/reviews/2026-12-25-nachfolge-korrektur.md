# Review-Report: Korrektur zur Nachfolge einer Bindung — 2026-12-25

**Review-Art:** Spezifikation — gezielte Prüfung der Korrekturen zu F-742 und F-743 (LH-FA-18, LH-FA-09, LH-FA-03) und
ihrer Folgen, gegen Lastenheft, Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `nachfolge-korrektur`, Basis `main` `bbbe66c`, uncommittet, nur diese Datei geändert):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `617a176b31300cc6b050d63287ae5752dacaea90add178eefafc0a1f6040dbbf` |

Die Datei war zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-grant-vor-merge`, der Prüfauftrag, `git diff HEAD`, die Entscheidungen des Users
- Aus der Spezifikation „Nachfolge“ in LH-FA-18.b, LH-FA-09.a, LH-FA-02.a, LH-FA-03.a, `SPEC-077`, `SPEC-078`,
  `SPEC-086` und `SPEC-090`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-742 | behoben | Ungeprüfte Auslösungen gehen über, die Sperre landet am neuen Ziel, zwei Stände werden vorsichtig zusammengeführt. Folgen: F-744, F-745 |
| F-743 | behoben | Beendete Grants gehen mit über, solange sie zu einer Kette zählen können. Hinweis: F-746 |

## Durchgespielte Fälle

| Fall | Ergebnis |
|---|---|
| Altes Ziel `RESTORING`, neues `FREE` | `RESTORING`, bis die Liste leer ist: geht auf |
| Eines `IN_USE`, das andere `RESTORING` | `IN_USE`, nach dem Ende `RESTORING`, `FREE` erst nach allen Auslösungen: geht auf |
| Beide `FREE`, Prüfung des neuen Wegs älter als das spätere `freeSince` | Zählt nicht, PAM prüft neu: geht auf |
| Prüfergebnisse der alten Regeln am neuen Ziel | Hängen an Regel und Fassung, machen keinen anderen Weg bereit: geht auf |
| Auslösung geprüft als `NOT_JUSTIFIED` nach einem Übergang | Sperre am neuen Ziel: geht auf |
| Sperre besteht, Regel der neuen Bindung liegt schon vor | Sperre wirkt nicht: F-744 |
| Zwei Nachfolgen, Auslösung aufgeräumt, aber ungeprüft | Geht im zweiten Schritt verloren: F-745 |
| Zwei Nachfolgen, offene Auslösung oder Sperre | Stehen im Stand des Ziels und gehen beide Male über: geht auf |
| Zwei Nachfolgen, beendete Grants einer Kette | Tragen nach der ersten die neue Ressource: geht auf |
| Nachfolge kurz vor Ablauf der Höchstdauer | Kette läuft weiter: geht auf |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-744 | LOW | **Fehler: Vor dem Übergang wirken Sperren und Ausschlüsse des alten Ziels an der neuen Bindung nicht.** Regeln für die neue Bindung werden vor der Nachfolge freigegeben; für Wechselregeln ist das sogar Pflicht. Ihr Ziel gilt bis dahin als ein anderes. Fall 1: P ist am alten Ziel gesperrt. Danach wird eine Notfallregel für die neue Bindung vorgelegt, die P nennt. Wer sie freigibt, sieht die Sperre nicht. Nach dem Übergang bleibt sie erhalten, schließt P aber nicht aus, denn die Regel ist nach `since` vorgelegt. Fall 2: P steht in der Notfallregel der alten Bindung und gibt für dasselbe Konto die Wechselregel der neuen frei. LOW, weil es eine Nachfolge braucht und immer eine zweite Person mitwirkt. | Entscheidungen des Users zu Sperren und anderen Regeln; LH-FA-09.a, „Nachträgliche Prüfung“ (Wer freigibt, sieht die Sperre) | `spec/specification.md` · „Auslösungen, Sperren und Prüfergebnisse aus beiden“ (Z. 2272); `spec/specification.md` · „schließt die Person bei jeder Regel aus, deren `proposedAt` nicht nach `since` liegt“ (Z. 3982) | In „Übergang“: „Eine übertragene Sperre schließt die Person auch bei jeder Regel aus, die vor dem Übergang vorgelegt wurde.“ Dafür genügt es, `since` auf den Übergang zu setzen. Für andere Regeln: PAM zeigt beim Vorlegen der Nachfolge jede Regel der neuen Bindung, die eine Person freigegeben hat, die am alten Ziel ausgeschlossen wäre, so wie LH-FA-09.a es für früher freigegebene Regeln schon vorsieht | Vor dem Übergang |
| F-745 | LOW | **Fehler: Die Zuordnung der Auslösung zu ihrem Ziel fehlt im Schema.** `EmergencyUse` nennt kein Notfallziel. Solange die Auslösung offen ist, steht sie in `openUses`; danach führt nur noch ihre Regel zum Ziel, und die nennt die ursprüngliche Bindung. Fall: Bindung 1 geht auf 2 über, dann 2 auf 3. Eine aufgeräumte, noch nicht geprüfte Auslösung von Bindung 1 ist nach dem Schema bei Bindung 2 nicht zu finden und geht im zweiten Schritt nicht mit. `NOT_JUSTIFIED` sperrt dann am falschen Ziel, und der Ausschluss unter „Andere Regeln“ entfällt. | `LH-FA-09`; `SPEC-078`, `SPEC-086`; Rest von F-742 | `spec/specification.md` · „samt Sperren, offenen und noch nicht nachträglich geprüften“ (Z. 2265); `spec/specification.md` · „person: ActingPerson?, reason: Text?, drill: Boolean“ (Z. 3901) | `target: EmergencyTarget?` in `EmergencyUse`, leer nur bei externer Nutzung ohne genanntes Konto. Der Übergang ändert es mit. Dann tragen auch mehrere Nachfolgen hintereinander | Schema |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-746 | INFO | **Ergänzung.** Welche Verweise sich bei einem beendeten Grant ändern, ist offen. `SPEC-090` erlaubt bei einer Nachfolge die Bindung und die übersetzten Fassungen, und LH-FA-02.a übersetzt jede Fassung, „an der ein Grant hängt“. Wörtlich wären das auch alle Fassungen, die nur noch beendete Grants nennen. Für die Kette genügen die Ressourcen. Vorschlag: „Bei beendeten Grants ändern sich nur die Ressourcen; ihre Fassungen übersetzt PAM nicht.“ | `SPEC-090`; LH-FA-02.a, „Nachfolge einer Bindung“ | `spec/specification.md` · „Beendete Grants, die noch zu einer Kette zählen können“ (Z. 131); `spec/specification.md` · „bei einer Nachfolge außerdem die Verweise auf die Bindung“ (Z. 4102) | Beendete Grants |

## Fragen an den User

Keine. F-744 setzt bestehende Entscheidungen auch bei einer Nachfolge durch.

## Nicht geprüft

- Stellen, die die Änderung nicht berührt; Stände von open-iam nach `061dc64fe`; ein Build.
- Commit-Messages, weil noch nichts committet ist. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 2 |
| INFO | 1 |

## Verdikt

Bereit für den Commit und danach für den Merge nach `main`. Die Änderung verbessert den Stand und erzeugt keinen neuen
Fehler; F-744 und F-745 bestanden schon vorher. Beide sollten in denselben Zweig, denn erst mit F-745 trägt die
Korrektur zu F-742 auch bei mehreren Nachfolgen. F-746 ist freigestellt.
