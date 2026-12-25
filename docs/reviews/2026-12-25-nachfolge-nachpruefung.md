# Review-Report: Nachprüfung zur Nachfolge einer Bindung — 2026-12-25

**Review-Art:** Spezifikation — kurze Nachprüfung der Korrekturen zu F-744 bis F-746 (LH-FA-18, LH-FA-09, LH-FA-03),
gegen Lastenheft, Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `nachfolge-korrektur`, Basis `main` `bbbe66c`, uncommittet, nur diese Datei geändert):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `a8470d75bd14c97d17a638c8f1bca3dd55c6e48b0fe5ef9faad636a5af657e5d` |

Die Datei war zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-25-nachfolge-korrektur`, der Prüfauftrag, `git diff HEAD`, die Entscheidungen des Users
- Aus der Spezifikation „Nachfolge“ in LH-FA-18.b, LH-FA-02.a, LH-FA-09.a, `SPEC-078` und `SPEC-086`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-744 | im Kern behoben | Eine übertragene Sperre greift auch bei vorher vorgelegten Regeln; andere Regeln werden angezeigt. Die Ausnahme reicht zu weit: F-747. Hinweis: F-748 |
| F-745 | behoben | `target` steht in `SPEC-078` und geht bei jeder Nachfolge mit |
| F-746 | behoben | Bei beendeten Grants ändern sich nur die Ressourcen |

## Durchgespielte Fälle

| Fall | Ergebnis |
|---|---|
| Sperre, dann Regel der neuen Bindung, dann Übergang | Die Sperre gilt ab dem Übergang, P ist ausgeschlossen: geht auf |
| Sperre, neue Zulassung über denselben Weg, Übergang | P bleibt zugelassen: wie beabsichtigt |
| Sperre, Zulassung über einen anderen, engeren Weg, Übergang | P ist auch über den weiteren Weg zugelassen: F-747 |
| Neue Zulassung später zurückgezogen, Übergang | Die Ausnahme gilt trotzdem: F-747 |
| Übergang, danach `NOT_JUSTIFIED` | Sperre am neuen Ziel ab der Entscheidung: geht auf |
| Zwei Nachfolgen ohne neue Zulassung | `since` rückt jedes Mal vor: geht auf |
| Zwei Nachfolgen mit neuer Zulassung vor der ersten | Die Ausnahme setzt sich fort: F-747 |
| Zwei Nachfolgen, aufgeräumte, ungeprüfte Auslösung | `target` führt sie mit: geht auf |
| Auslösung in `FAILED` | Ziel aus der Regel bekannt, keine Prüfung nötig: geht auf |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-747 | LOW | **Fehler: Die Ausnahme lässt eine gesperrte Person über Wege zu, die niemand mit Blick auf die Sperre freigegeben hat.** Wieder zugelassen wird eine Person nach LH-FA-09.a je Weg: Jede andere Regel bleibt für sie gesperrt. Die Ausnahme gilt dagegen für das ganze Ziel, sobald irgendeine Regel die Person wieder nennt. Fall: P wird am 1. gesperrt. Am 5. geben zwei Personen P für eine eng begrenzte Sitzung wieder frei; die Herausgabe des Passworts bleibt gesperrt. Am 8. wird für die neue Bindung eine Notfallregel zur Herausgabe freigegeben, die P nennt; die Freigebenden sehen keine Sperre. Am 10. folgt die Nachfolge. Wegen der Sitzungsregel bleibt `since` beim 1., und P kann das Passwort auslösen. Bei einer weiteren Nachfolge zählt diese Regel dann selbst als neue Zulassung. Es genügt auch eine Regel, die inzwischen zurückgezogen ist. | Entscheidung 7 des Users zum Notfallzugriff (für den Weg gesperrt, bis zwei Personen neu freigeben); LH-FA-09.a, „Nachträgliche Prüfung“ | `spec/specification.md` · „Das gilt nicht, wenn eine nach der Sperre vorgelegte und freigegebene Regel des“ (Z. 2275); `spec/specification.md` · „Über einen Weg darf sie erst wieder“ (Z. 1168) | Die Ausnahme streichen. Jede übertragene Sperre gilt dann ab dem Übergang, auch bei mehreren Nachfolgen und in jeder Reihenfolge. Preis: Eine schon wieder zugelassene Person braucht nach dem Übergang eine neue Fassung mit zwei Personen, die die Sperre sehen; andere auslösende Personen sind nicht betroffen. PAM sollte das beim Vorlegen der Nachfolge ankündigen. Eine Ausnahme je Weg ließe sich mit einem einzigen `since` nicht ausdrücken | Ausnahme |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-748 | INFO | **Ergänzung.** Angezeigt werden Regeln nach „Andere Regeln“, also Herausgabe-, Sitzungs- und Wechselregeln. Eine Notfallregel der neuen Bindung, die eine auslösende Person der alten freigegeben hat, fehlt in der Anzeige; das schließt LH-FA-09.a unter „Notfallregel“ aus. Vorschlag: beide Absätze nennen und die Anzeige bei der Freigabe der Nachfolge wiederholen, weil dazwischen Regeln hinzukommen können. | Entscheidung des Users zu Notfallregeln für dasselbe Konto | `spec/specification.md` · „die eine Person freigegeben hat, die das für das Notfallziel der alten“ (Z. 2260) | Anzeige |

## Fragen an den User

Keine. Ohne die Ausnahme folgt der Text der bestehenden Entscheidung.

## Nicht geprüft

- Stellen, die die Änderung nicht berührt; Stände von open-iam nach `061dc64fe`; ein Build.
- Commit-Messages, weil noch nichts committet ist. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 1 |
| INFO | 1 |

## Verdikt

Bereit für den Commit und danach für den Merge nach `main`, am besten nach dem Streichen der Ausnahme (F-747): Sie ist
neu in dieser Änderung, und ein Satz weniger behebt sie. Danach ist keine weitere Prüfung nötig, wenn sonst nichts
geändert wird. F-748 ist freigestellt.
