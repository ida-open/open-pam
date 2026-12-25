# Review-Report: Nachprüfung zu Bereitstellung, Entzug und Sollzustand — 2026-12-25

**Review-Art:** Plan und Spezifikation — gezielte Nachprüfung zu F-792, F-793 und F-795 bis F-797, gegen Lastenheft,
Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `entzug-entwurf`, Basis `8255918`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `2533b0579e7e4941bf3257bdfee6f2b387c763a4c4582bc51ae67e5d3ecffeed` |
| `docs/plan/adr/README.md` | `41935de13c16cca75a5809b5bf1cfe03dbb26ad7c98a781f57f40c0f7f33d9a3` |
| `spec/architecture.md` | `4af5b689cb4fd1c45047125bb5fab992ea2c68210c1998a7421f10958810a644` |
| `spec/specification.md` | `013604d3e1e1a9116f027214667f623e1f2100cbdc457e90c444cb8368dafbf1` |

ADR, Index und Architektur sind seit der Zweitprüfung unverändert. Alle Dateien waren zu Beginn und am Ende gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag, `git diff HEAD` und der Report `2026-12-25-entzug-zweitpruefung.md`
- Die hinzugefügten Zeilen des Diffs, verglichen mit dem Stand der Zweitprüfung: Es gibt keine Änderungen außer den im
  Auftrag genannten
- Jede Stelle der Spezifikation, die Verlängerung, Kette oder `SUPERSEDED` nennt
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Stand der früheren Findings

| ID | Stand | Anmerkung |
|---|---|---|
| F-792 | behoben | Der alte Grant läuft bis zu seinem Ende; `SPEC-090` passt dazu. Folge für den Widerruf: F-798 |
| F-793 | behoben | Belegtes Fehlen der Rechte genügt, Überlebendes geht in den Entzug ein |
| F-794 | offen | Wartet auf den User; Einstufung bleibt LOW |
| F-795 | im Kern behoben | Anzeige steht da; wie PAM die alte Bindung erkennt: F-799 |
| F-796 | behoben | Der Konflikt lässt den Grant warten |
| F-797 | behoben | Frist und Belegtes gehen über; `dueBy` an der Maßnahme passt zum Text |

## Verlängerung an den übrigen Stellen

| Stelle | Ergebnis |
|---|---|
| LH-FA-03.a, Höchstdauer | Die Überschneidung zählt einmal, denn gezählt wird Zeit mit mindestens einem Grant: geht auf |
| LH-FA-03.a, Widerruf | F-798 |
| LH-FA-06.a, Leases | Alte endet mit dem alten Grant; neue erst danach: F-800 |
| LH-FA-07.a, `GRANT_END` | Wartet auf die Verlängerung als anderen gültigen Grant, höchstens `maxGrantWait`: geht auf |
| LH-FA-08.a, Sitzungen | Enden mit dem alten Grant, neue unter der Verlängerung: geht auf |
| LH-FA-11.a, gemeinsamer Teil | Beide Bedarfe tragen ihn; auch eine Rücknahme der Verlängerung nimmt ihn dem alten nicht: geht auf |
| LH-FA-15.a, Überprüfung | Jeder Grant wird einzeln überprüft; ohne Genehmigung zählt die Kette: geht auf, `END` wie F-798 |
| Verlängerung am Ende des alten nicht bereit | `EXPIRED`; eine schon begonnene läuft weiter und versucht es neu: geht auf |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-798 | LOW | **Fehler.** Während der Überschneidung wirkt ein Widerruf nur halb. Endet ein Grant durch Widerruf, endet auch jede noch nicht begonnene Verlängerung. Seit F-792 sind aber beide zugleich `ACTIVE`. Fall: Der alte Grant läuft bis 12 Uhr, die Verlängerung ab 11 Uhr. Ein Widerruf des alten um 10:59 Uhr beendet beide, um 11:01 Uhr nur den alten; der Empfänger behält denselben Zugang. PAM zeigt den anderen Grant zwar an, die widerrufende Person muss aber selbst daran denken. Dasselbe gilt für `END` nach LH-FA-15.a. | `LH-FA-10`; LH-FA-03.a, „Zurückziehen und Widerrufen“ | `spec/specification.md` · „`SUPERSEDED`, endet auch jede noch nicht begonnene Verlängerung“ (Z. 234); `spec/specification.md` · „Der alte Grant bleibt bis zu seinem eigenen Ende `ACTIVE`, auch wenn die Verlängerung schon begonnen“ (Z. 319) | „Ein Widerruf beendet auch eine begonnene Verlängerung.“ Nur für `REVOKED`: Gibt der Empfänger den alten Grant zurück, weil er schon unter der Verlängerung arbeitet, soll diese bleiben; bei den übrigen Gründen prüft PAM die Verlängerung ohnehin selbst | Widerruf |
| F-799 | LOW | **Fehler.** PAM kann nicht erkennen, welche Bindung „die alte“ eines Neuaufbaus ist. `replaces` gibt es nur bei einer Nachfolge; die neue Bindung wird sonst wie jede andere freigegeben. Fall: Eine Bindung ist mit Rest stillgelegt, Wochen später legt jemand für dasselbe Ziel eine neue vor. Die Sperre des Servers erscheint nur, wenn jemand den Zusammenhang kennt. Die Begrenzung auf die alte Bindung lässt also eine Lücke. | F-795; `SPEC-006` | `spec/specification.md` · „über; PAM zeigt beim Vorlegen und Freigeben der neuen Bindung jede Zugangssperre an Ressourcen der alten“ (Z. 1380) | „… jede bestehende Zugangssperre an Ressourcen anderer Bindungen, auch stillgelegter, mit demselben `targetSystemId` oder Endpunkt“. Beides kennt PAM. Es ist nur eine Anzeige; aufgehobene Sperren erscheinen nicht | Neuaufbau |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-800 | INFO | **Ergänzung.** Ohne Unterbrechung geht es bei einem dynamischen Credential nicht ganz: Je Rolle hat ein Empfänger höchstens eine offene Lease. Unter der Verlängerung bekommt er erst eine neue, wenn die alte beendet ist; bei Sitzungen gilt das mit `maxParallel = 1` ebenso. Vorschlag: im Absatz „Verlängerung“ nennen. Die Regel selbst sollte bleiben. | LH-FA-06.a, „Erneute Herausgabe“ | `spec/specification.md` · „ihr Beginn bricht keine Sitzung und keine Lease ab“ (Z. 320); `spec/specification.md` · „beendet und keine Lease daraus mehr offen ist; ein Empfänger hat je Rolle einer Bindung höchstens eine offene Lease“ (Z. 474) | Lease |

## Fragen an den User

Keine neuen. Offen ist die Frage zu F-794 aus der Zweitprüfung.

## Nicht geprüft

- Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).
- Absätze, die seit der Zweitprüfung unverändert sind, nur im Zusammenspiel.

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 2 |
| INFO | 1 |

## Verdikt

Bereit für den Commit. F-798 und F-799 sind je ein Satz und sollten vorher mitgehen; werden sie wie vorgeschlagen
umgesetzt, ist dafür keine weitere Prüfrunde nötig. F-794 darf offen bleiben, solange die Frage beim User liegt, und
sollte vor dem Merge entschieden sein. F-800 ist freigestellt.
