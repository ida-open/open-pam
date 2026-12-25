# Review-Report: Nachprüfung zu Neustart und Restore — 2026-12-25

**Review-Art:** Plan und Spezifikation — gezielte Prüfung der Korrekturen zu F-866 bis F-876, gegen Lastenheft,
Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `restore-entwurf`, Basis `2901d30`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `534a5d37f4af80de43972327c14e0e001b4d89620d55cc83f1252a75847758d9` |
| `docs/plan/adr/README.md` | `c2e763235e334072139cb112a3d0c013d09f7a47c2673abe9aee8c552ebf3eed` |
| `spec/architecture.md` | `51601c53ec289a689fe798405f5654f4983be83301dfea3e0c31ef87dbefdffe` |
| `spec/specification.md` | `47c06ff2e6061b842c59f143c807a0e5d4b5162ac0c581f24f47aa6d8e821a77` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag, die [Zweitprüfung](2026-12-25-restore-entwurf-zweitpruefung.md) und ihre Grundlagen
- Aus der Spezifikation LH-FA-17.a ab „Schreiben“, `SPEC-116` bis `SPEC-121`, aus LH-FA-18.a „Ende“ einer
  Freigabesperre und `InitializationHoldCheck`
- Über die zwei Fragen des ersten Berichts hat der User noch nicht entschieden. Geprüft ist unter der Annahme, dass
  meine Vorschläge gelten.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Stand der früheren Findings

| ID | Stand | Anmerkung |
|---|---|---|
| F-866 | behoben | Beide Ursachen fallen erst nach dem Vergleich weg |
| F-867 | behoben | Mit Bestätigung der zwei Personen; bei angegebenem Restore: F-878 |
| F-868 | im Kern behoben | Prüfung vor dem neuen Abschnitt und Sperren stehen da; Deckung: F-877 |
| F-869 | behoben | Der erste Eintrag hält die Deckung fest, und sie zählt bei der Geltung mit |
| F-870 | behoben | Nur Geltung und Sperren werden ersetzt; nach dem Zurücksetzen wird der Rest nachgetragen |
| F-871 | behoben | Der jüngere Abschnitt entscheidet zuerst |
| F-872 | behoben | — |
| F-873 | behoben | Eigener Vergleich nach Start und nach dem Setzen der Ursache |
| F-874 | behoben | — |
| F-875 | behoben | — |
| F-876 | behoben | Wiederaufnahme: F-879; Schutz nach der Schlussmarke: F-880 |

## Ende von `RECOVERY_CHECK_PENDING`

| Fall | Ergebnis |
|---|---|
| Vergleich ohne Befund | Endet, sobald die BLF das Anhalten wegen jeder bestehenden Freigabesperre bestätigt hat: geht auf |
| `RESTORE_UNDECLARED` | Tritt an ihre Stelle und hält weiter an: geht auf |
| Restore angegeben | `RESTORE_UNVERIFIED` tritt an ihre Stelle, auch in Mandanten, die nach dem Restore angelegt sind |
| Zurückgesetztes Protokoll | Endet erst mit dem vollständigen Abschnitt: geht auf |
| Protokoll nicht lesbar | Bleibt, Entzüge laufen: geht auf |
| `RESTORE_UNVERIFIED` aus einem früheren Restore steht noch | Sie kann vor dem Vergleich enden, die Erweiterungen bleiben aber angehalten |
| Späterer Start eines zweiten Prozesses | Der erste darf sie nur mit einem danach begonnenen Vergleich beenden: geht auf |
| Ergebnis eines Vergleichs aus der Sicherung | Zählt nicht mehr |

## Übrige Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| Abschluss und neu gestartete Prozesse | Gilt weiter, bis der Betreiber ihn beendet: geht auf |
| Sicherung, die während des Abschlusses entstand | Nach dem Einspielen bleibt PAM abgeschlossen, bis der Restore angegeben ist: geht auf |
| Schutzmaßnahme nach der Schlussmarke | Ist sie übertragen, ist die Schlussmarke nicht mehr der letzte Eintrag; sonst zeigt PAM es an: geht auf; Aufwand F-880 |
| Deckung über mehrere Abschnitte | Geht auf, auch wenn der jüngere schon Bestätigungen nennt |
| Vollständiger Abschnitt | Verbrauch, Enden, Auslösungen, Verdacht und Feststellungen zählen weiter: geht auf |
| Aufbewahrung von Beginn, Vollständigkeit und Marken | Geht auf |
| `removeTenant` | Lässt keine Nummern zurück; die Kennung ist danach wieder verwendbar |
| Architektur und ADR | Unverändert und weiter richtig |
| LH-FA-17, LH-QA-04 | Erfüllt bis auf F-877; keine Erweiterung |

## Findings — HIGH

Keine.

## Findings — MEDIUM

F-877 ist ein Fehler.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-877 | MEDIUM | **Fehler.** Ein Protokoll, dem etwas fehlt oder das verändert ist, kann nach einem angegebenen Restore weiter als lückenlos gelten. Es belegt dann zwar keine Geltung. Ob der Zeitraum gedeckt ist, hängt aber allein an der Schlussmarke und der Erklärung des Betreibers, und gedeckt heißt auch, dass etwas unterblieben ist. Fall: Nach der Sicherung erhält Person P Generation 5. Jemand verändert diesen Eintrag. Der Betreiber schließt geordnet ab, spielt die Sicherung ein und erklärt den Abschluss. PAM erkennt den falschen Prüfwert, der Zeitraum bleibt aber gedeckt. `unknownHolders` entsteht nicht, und P kennt den Wert weiter. Ebenso gilt ein Notfallziel als ungenutzt; Auslösungen nennt der Satz über das, was trotzdem zählt, nicht. | `LH-FA-17`, Negative; LH-FA-06.a, „Restore“, Nr. 2; LH-FA-09.a, „Restore“, Nr. 3 | `spec/specification.md` · „In beiden Fällen belegt es keine“ (Z. 1864); `spec/specification.md` · „wenn der letzte Eintrag vor dem Restore eine Schlussmarke ist“ (Z. 1894) | „In beiden Fällen belegt es keine Geltung, und der Zeitraum ist nicht gedeckt. Enden, Verbrauch, Verdacht, Auslösungen, Sperren und Befunde, die es nennt, setzt PAM trotzdem.“ | Restore |

## Findings — LOW

Fehler sind F-878 und F-879, Ergänzung ist F-880.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-878 | LOW | **Fehler.** Nach einem angegebenen Restore mit beschädigtem Protokoll meldet PAM denselben Befund noch einmal. Ältere Abschnitte bleiben nur nach der Bestätigung durch zwei Personen außer Betracht, und die gibt es allein bei `RECOVERY_LOG_INVALID`. Fall: Der Abgleich ist abgeschlossen und die Restore-Sperre frei. Der nächste Vergleich vermisst im alten Abschnitt wieder, was der wiederhergestellte Stand als übertragen führt. Neues wartet, zwei weitere Personen bestätigen, und PAM beginnt noch einen Abschnitt. | F-867; Entscheidung 6 | `spec/specification.md` · „Danach vergleicht PAM ältere Abschnitte nicht mehr auf“ (Z. 1861); `spec/specification.md` · „der erste Eintrag des neuen hält den bestätigten Befund fest“ (Z. 1862) | „Das gilt auch nach `BOTH` bei einem angegebenen Restore; dort tritt der Abgleich samt Freigabe der Restore-Sperre an die Stelle der Bestätigung.“ | Abschnitt |
| F-879 | LOW | **Fehler.** Nach einem Abschluss hängt auch der Notfall am Protokoll. PAM nimmt erst nach einer gewöhnlichen Marke wieder Arbeit an; ausgenommen sind nur Entzüge und Schutzmaßnahmen. Fall: Nach einer Wartung beendet der Betreiber den Abschluss, das Protokoll ist gestört. Notfälle sind so lange ausgeschlossen, obwohl sie bei nicht beschreibbarem Protokoll sonst möglich sind. Nach einem Restore passt die Marke zudem nicht: Dort steht der neue Abschnitt vor jedem anderen Eintrag. | Entscheidung 2 | `spec/specification.md` · „Danach schreibt PAM zuerst eine gewöhnliche Marke und nimmt erst dann wieder Arbeit an“ (Z. 1828); `spec/specification.md` · „`restoreId` einmal einen neuen Abschnitt (`epoch`), vor jedem anderen Eintrag“ (Z. 1871) | „Beendet ihn der Betreiber, darf er ihn nicht mehr erklären. PAM schreibt zuerst eine gewöhnliche Marke; bis dahin gilt dasselbe wie bei `RECOVERY_LOG_UNAVAILABLE`. Nach einem Restore tritt der neue Abschnitt an ihre Stelle.“ | Abschluss |
| F-880 | LOW | **Ergänzung.** Ein einziger Entzug nach der Schlussmarke macht den Abschluss wertlos. Fall: Ein Entzug wiederholt sich, weil das Ziel gestört ist, oder ein Grant läuft in den Minuten vor dem Herunterfahren ab. Der Betreiber kann den Abschluss nicht mehr erklären, und nach dem Restore sind alle Zugänge einzeln zu bestätigen, obwohl alles übertragen sein kann. | F-847, F-876 | `spec/specification.md` · „läuft eine nach der Schlussmarke, darf der Betreiber den Abschluss nicht mehr erklären“ (Z. 1830) | „Läuft eine nach der Schlussmarke, überträgt PAM ihre Einträge und schreibt eine neue. Erklären darf der Betreiber den Abschluss nur, wenn seit der letzten Schlussmarke nichts gelaufen ist; PAM zeigt ihm das.“ Die Regel zur Deckung passt dazu schon, weil sie den letzten Eintrag nimmt | Abschluss |

## Findings — INFO

Keine.

## Fragen an den User

Neue Personenfragen gibt es nicht. Offen bleiben die zwei Fragen aus dem ersten Bericht, mit den Ergänzungen der
Zweitprüfung.

## Nicht geprüft

- Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 0 | 0 | 0 |
| MEDIUM | 1 | 1 | 0 |
| LOW | 3 | 2 | 1 |
| INFO | 0 | – | – |

## Verdikt

Die Korrekturen lösen die Fälle der Zweitprüfung. Vor dem Merge zu beheben ist F-877; dafür genügt ein Satz. F-878 bis
F-880 sind begrenzt und lassen sich in derselben Änderung erledigen. Eine weitere volle Prüfung ist nicht nötig, ein
kurzer Blick auf die geänderten Sätze genügt. Vorher braucht es die Entscheidung des Users zu den zwei offenen
Fragen.
