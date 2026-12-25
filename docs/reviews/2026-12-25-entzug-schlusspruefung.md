# Review-Report: Schlussprüfung zu Bereitstellung, Entzug und Sollzustand — 2026-12-25

**Review-Art:** Plan und Spezifikation — Prüfung von F-794, F-798, F-799 und F-800 und des ganzen Zweigs vor dem Merge,
gegen Lastenheft, Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `entzug-entwurf`, HEAD `94e87ae`, Basis `main` `8255918`; die Spezifikation mit einer nicht
committeten Änderung zu F-794):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `2533b0579e7e4941bf3257bdfee6f2b387c763a4c4582bc51ae67e5d3ecffeed` |
| `docs/plan/adr/README.md` | `41935de13c16cca75a5809b5bf1cfe03dbb26ad7c98a781f57f40c0f7f33d9a3` |
| `spec/architecture.md` | `4af5b689cb4fd1c45047125bb5fab992ea2c68210c1998a7421f10958810a644` |
| `spec/specification.md` | `2c6eaacb9fbf7a9e886ed77654ad01acc426d11894bd3e7b079205d6969b0a82` |

ADR, Index und Architektur sind seit der Nachprüfung unverändert. Alle Dateien waren zu Beginn und am Ende gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag mit der Entscheidung zu F-794, `git diff HEAD`, `git diff main` und die Commits seit `8255918`
- Der Report `2026-12-25-entzug-nachpruefung.md`; die hinzugefügten Zeilen des Diffs, verglichen mit dessen Stand
- Aus der Spezifikation LH-FA-09.a, `SPEC-039`, `SPEC-077`, `SPEC-078`, `SPEC-086` und die Stellen zu F-798 bis F-800
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Stand der früheren Findings

| ID | Stand | Anmerkung |
|---|---|---|
| F-794 | im Kern behoben | Wie entschieden. Reste an den Rändern: F-801 bis F-803 |
| F-798 | behoben | Auch für eine Kette: Die beendete Verlängerung nimmt ihre eigene mit. Für `END` gilt es ebenso, denn PAM widerruft dort nach LH-FA-03.a |
| F-799 | behoben | Anzeige hängt an `targetSystemId` oder Endpunkt, beides ist PAM bekannt |
| F-800 | behoben | Lease und `maxParallel` sind genannt |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| „Aufräumen“, „Bereitschaft“, `SPEC-086` | Kein Widerspruch: Die Meldung steht in `openUses`, das Ziel wird erst mit `CLEARED` `FREE` |
| Neue Fassung der Regel nach der Meldung | Ohne Wirkung, es gilt die Fassung der Meldung: geht auf |
| Nachträgliche Prüfung | Unverändert; sie hält das Aufräumen nicht auf und umgekehrt |
| Restore | Verlorene Meldungen bildet PAM aus äußeren Nachweisen nach und schließt sie wie oben ab: geht auf |
| Mehrere Meldungen für dasselbe Konto | Ein Wechsel erfüllt alle, die vor dem neuen Wert gemeldet sind; das Ziel ist erst nach der letzten `FREE`: geht auf |
| Kein Feld für Überlebendes mit eigenem Ende | Entspricht der Entscheidung; die Folge ist nur eine nötige Feststellung |
| Widerruf der Verlängerung, solange der alte Grant läuft | Der alte bleibt, wie genehmigt, und wird angezeigt: zulässig |
| Rückgabe des alten Grants | Beendet eine begonnene Verlängerung nicht: wie vorgeschlagen |

## Zweig insgesamt

| Punkt | Ergebnis |
|---|---|
| Änderungen seit der Nachprüfung | Nur F-794 und F-798 bis F-800 |
| Commit-Messages | Alle drei nennen `LH-*` oder `ADR-*`, keine nennt `SPEC-*` oder `ARC-*` |
| Architektur und ADR Nr. 1 | Passen weiter; die ADR ist `Proposed`, der Index stimmt |
| Dateien | Spezifikation, Architektur, ADR, Index und drei Reports, diese unverändert; nichts Fremdes |
| Basis | `main` ist Vorfahre des Zweigs, also ohne Konflikt mergebar |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-801 | LOW | **Fehler.** Die Reihenfolge von Wechsel und Feststellung fehlt. Fall: Zwei Personen stellen um 10 Uhr fest, dass keine Sitzung mehr besteht. Um 10:30 Uhr öffnet jemand mit dem alten Passwort eine neue, um 11 Uhr ist es gewechselt. Beide Bedingungen sind erfüllt, die Nutzung ist `CLEARED`, die Sitzung läuft. PAM sieht sie nicht, also greift auch die Regel nicht, dass bei neuem Zugang neu zu beginnen ist. Bei Überlebendem nach LH-FA-10.a besteht dieselbe Lücke. | Entscheidung zu F-794; `LH-FA-10` | `spec/specification.md` · „wenn das Konto gewechselt ist und zwei verschiedene, nicht begünstigte Personen“ (Z. 1161); `spec/specification.md` · „zwei nicht begünstigte Personen das Ende feststellen (`EXPOSURE_END`, `SPEC-039`). Wer die Abbildung freigibt“ (Z. 1359) | In `SPEC-039` bei `EXPOSURE_END`: „Eine Feststellung zu Überlebendem zählt erst, wenn das Ende des Rechts oder der Wechsel des Credentials belegt ist, aus dem es entstand.“ Ohne möglichen Wechsel umfasst sie beides und bleibt sofort zulässig | Reihenfolge |
| F-802 | LOW | **Fehler.** Die Ausnahme hängt nicht am gemeldeten Konto. `noneEvidence` gilt für das Konto in `externalPath`; die Meldung nennt aber ein eigenes, das davon abweichen kann. Fall: Der belegte Weg nutzt Konto K1. Gemeldet wird unter derselben Regel die Nutzung von K2. K2 wird gewechselt, und die Feststellung entfällt, obwohl für K2 nichts belegt ist. | Entscheidung zu F-794; `SPEC-077` | `spec/specification.md` · „überlebt; es setzt `account` voraus“ (Z. 4290) | „Es zählt nur, wenn das gemeldete Konto dieses `account` ist.“ | Konto |
| F-803 | LOW | **Fehler.** Wer den Weg außerhalb von PAM genutzt hat, gilt nicht als begünstigt, denn dafür zählen Grant, Antrag, Sitzung und Übergabe in PAM. Fall: A nutzt den Weg, meldet es selbst und stellt danach mit B das Ende der eigenen Sitzungen fest. Bisher betraf das nur Meldungen ohne wechselbares Konto, jetzt fast jede. Außerdem sagt `SPEC-039` nicht, was `exposures` hier nennt; eine Übergabe oder Zulassung gibt es nicht. | Entscheidung zu F-794; LH-FA-18.a, „Fehlen im Ziel feststellen“ | `spec/specification.md` · „Je Person entsteht eine eigene Feststellung. `exposures` nennt die verbleibenden Expositionen“ (Z. 3539) | „Bei einer externen Nutzung nennt `exposures` deren `useId`; als begünstigt gilt auch die nutzende Person. Ist sie nicht bekannt, erklärt jede feststellende, es nicht gewesen zu sein.“ Mehrere Meldungen für dasselbe Konto lassen sich so in einer Feststellung nennen. Frage 1 | Personen |

## Fragen an den User

1. **Wer stellt das Ende nach einer externen Nutzung fest? (F-803)** Soll die Person ausgeschlossen sein, die den Weg
   genutzt hat? Mein Vorschlag: ja. Wer die Nutzung nur gemeldet hat, darf eine der beiden sein.

## Nicht geprüft

- Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 3 |
| INFO | 0 |

## Verdikt

Bereit für den Merge, sobald die Änderung zu F-794 und dieser Report committet sind; `94e87ae` allein enthält sie nicht.
F-801 und F-802 sind je ein Satz und sollten vorher mitgehen, F-803 nach der Antwort des Users. Keines der drei hält den
Merge auf. Werden sie wie vorgeschlagen umgesetzt, ist keine weitere Prüfrunde nötig.
