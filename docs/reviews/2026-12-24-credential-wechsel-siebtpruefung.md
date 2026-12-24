# Review-Report: Wechsel eines Credentials, siebte Nachprüfung — 2026-12-24

**Review-Art:** Plan — siebte Nachprüfung, begrenzt auf die Änderungen seit der sechsten, gegen das Lastenheft, die Hard
Rules, die übrigen Stellen der Spezifikation und die Entscheidungen des Users.

**Gegenstand** (uncommittet, Zweig `spec-passwortwechsel`, Basis `b4fb176`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `c8e89e4c16c1b725b1d5ddc85334c3982d0281d482ca0a15de0e0d510cb43283` |
| `spec/architecture.md` | `fbc14a51d6267a4e161077efc4cd3a19183092ce18e695119f243152a83de0cf` (unverändert) |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-credential-wechsel-sechstpruefung` und seine sechs Vorgänger
- Die Entscheidungen des Users, wie die Aufträge sie nennen
- `spec/lastenheft.md`, besonders `LH-FA-10` und `LH-QA-10`; `AGENTS.md`
- LH-FA-07.a, `SPEC-018`, `SPEC-043`, `SPEC-045`, `SPEC-051`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-444 | behoben | Schützende Anlässe werden einmal eskaliert, mit und ohne Vorgang, dazu jeder neue Verdacht. Rest zur Frist: F-452 |
| F-445 | behoben | Am verifiziert deaktivierten Konto schreibt PAM nur mit `keepsDisabled`. Reste: F-450, F-451 |
| F-446 | behoben | Schritt 4 gilt, die Ausnahme steht in „Offene Anlässe“ und `SPEC-051` |
| F-447 | behoben | Eskaliert wird erst, wenn der erste `check` das Ende der alten nicht zeigt |
| F-448 | behoben | Der Absatz unterscheidet `REPLACES` und `PARALLEL` |
| F-449 | behoben | Aufgeben ist ausdrücklich möglich, `SPEC-045` nennt das Verschieben von `dueBy` |

## Durchgespielte Fälle

| Fall | Ergebnis |
|---|---|
| Konto deaktiviert, mit `keepsDisabled`, `REPLACES` | Wert ersetzt, Prüfen nach dem Aktivieren, keine unnötige Eskalation: geht auf; Nachweis: F-451 |
| Konto deaktiviert, mit `keepsDisabled`, `PARALLEL` | Alter Wert gilt nach dem Aktivieren bis Schritt 7, gemeldet: geht auf |
| Konto deaktiviert, ohne `keepsDisabled` | Kein Schreiben, Beginn nach dem Aktivieren: geht auf |
| Deaktivieren und Wechsel zugleich, ohne `keepsDisabled` | F-450 |
| Verdacht am deaktivierten Konto, mit und ohne wartenden Vorgang | Je Verdacht eine Eskalation, danach sichtbar: geht auf; Zeitpunkt: F-452 |
| Ziel lehnt ab, früherer Aufruf ungeklärt | Schritt 4, nichts vernichtet: geht auf |
| Ziel lehnt ab, dann Aktivieren | Ein weiterer Beginn von selbst, danach Anordnung: geht auf |
| Aktivieren, erster `check` zeigt die alte nicht als beendet | Sofort eskaliert: geht auf |
| Regel zurückziehen oder stilllegen bei wartendem Vorgang | Aufgeben durch zwei Personen: geht auf |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-450 | MEDIUM | **Fehler, Rest von F-445.** Die Sperre für Schreibaufrufe ohne `keepsDisabled` gilt erst, wenn die BLF das Konto verifiziert als deaktiviert führt. Beim Ende des letzten Grants laufen aber beide Vorgänge zugleich: Die BLF deaktiviert, und `GRANT_END` beginnt sofort. Schritt 1 hält nur Aufträge an, die das Konto anlegen oder löschen, nicht solche, die es deaktivieren. Fall: PAM prüft, das Konto ist noch verifiziert aktiv; die BLF deaktiviert es und liest nach; danach kommt `change` am Ziel an und hebt die Sperre auf. Das Konto ist entgegen dem Sollzustand aktiv, und PAM bemerkt es erst im nächsten Bestandslauf. Der alte Wert ist ersetzt, andere Anmeldewege können wieder offen sein. | `LH-FA-10`, `LH-FA-07` | `spec/specification.md` · „Solange die BLF ein Konto verifiziert als deaktiviert führt“ (Z. 231); `spec/specification.md` · „weder eine Übernahme noch ein Auftrag, der es anlegt oder löscht“ (Z. 105) | Ohne `keepsDisabled` in Schritt 1 auch einen Auftrag ausschließen, der das Konto deaktiviert, und umgekehrt PAM einen solchen Auftrag erst annehmen lassen, wenn kein Schreibaufruf mehr wirken kann; oder ohne den Nachweis schon warten, sobald der Sollzustand die Deaktivierung verlangt, und nach einem noch laufenden Aufruf den Zustand des Kontos erneut lesen. Die Deaktivierung selbst soll der Wechsel dabei nicht aufhalten | Wettlauf zweier Vorgänge |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-451 | LOW | **Fehler im Wortlaut, durch die Korrektur entstanden.** `keepsDisabled` verlangt Nachweise für `CHANGE` und `INVALIDATE`. Bei `REPLACES` gibt es kein `invalidate`, und Schritt 1 verlangt `INVALIDATE` nur bei `PARALLEL`. Wörtlich gilt `keepsDisabled` bei `REPLACES` damit als falsch, und PAM schreibt erst nach dem Aktivieren. Gerade der Fall, für den der Absatz den Vorteil nennt, tritt nie ein; der alte Wert gilt beim Aktivieren noch. | `LH-FA-07`; `SPEC-043` | `spec/specification.md` · „Die Nachweise für `CHANGE` und `INVALIDATE` belegen es; ohne sie gilt es als falsch“ (Z. 2107); `spec/specification.md` · „Ist nachgewiesen, dass `CHANGE` und `INVALIDATE` ein deaktiviertes Konto deaktiviert lassen“ (Z. 234) | „bei `PARALLEL` auch `INVALIDATE`“ an beiden Stellen und beim Testkit | Bedingung zu weit |
| F-452 | LOW | **Fehler im Wortlaut, durch die Korrektur entstanden.** PAM eskaliert „einmal innerhalb der Frist“, zugleich verlängert sich „die Frist des Vorgangs“ um die Wartezeit, und `dueBy` verschiebt sich mit. Bezieht man beides auf dieselbe Frist, läuft sie während des Wartens nie ab, und die Eskalation wird nie fällig. `LH-FA-10` verlangt sie spätestens nach der festgelegten Frist. Gemeint ist erkennbar die Frist des Anlasses. | `LH-FA-10`; `SPEC-018`, `SPEC-051` | `spec/specification.md` · „eskaliert PAM ihn einmal innerhalb der Frist“ (Z. 242); `spec/specification.md` · „die Frist des Vorgangs verlängert sich um die Wartezeit“ (Z. 245) | „einmal, spätestens `maxEscalationTime` nach der Frist des Anlasses (`SPEC-051`, `dueBy`); diese verlängert sich nicht“ | Frist mehrdeutig |

## Findings — INFO

Keine.

## Fragen an den User

Keine. Die Änderungen treffen keine Personenentscheidung, die der User nicht getroffen hat.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `LH-FA-10` | Exposition bleibt geführt und sichtbar, kein Abschluss ohne Nachweis; Zeitpunkt der Eskalation: F-452 |
| `attempted` in `SPEC-051` gegen LH-FA-07.a | Stimmt überein |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle; Zeilen über 120 Zeichen nur in Tabellen und Code |

## Nicht geprüft

- Alles, was seit der sechsten Nachprüfung unverändert ist, außer wo eine Änderung darauf wirkt.
- Das Verhalten einzelner Zielsysteme an einem echten System.
- Die Umsetzung; es gibt noch keinen Code.
- Ein neuerer Stand von open-iam als `49fccfb8a`.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 1 |
| LOW | 2 |
| INFO | 0 |

Alle 6 geprüften früheren Findings sind behoben.

## Verdikt

F-450 ist vor dem Commit zu beheben. F-451 und F-452 sind je ein Halbsatz und sollten mitgehen, weil sie wörtlich
gelesen die gewollte Wirkung aufheben.
