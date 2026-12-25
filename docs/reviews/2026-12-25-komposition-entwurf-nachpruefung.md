# Review-Report: Nachprüfung zu Komposition und Gesamtstatus — 2026-12-25

**Review-Art:** Plan und Spezifikation — Nachprüfung des Entwurfs zu LH-FA-19 nach der Bearbeitung von F-939 bis F-947,
gegen Lastenheft, Entscheidungen des Users und die Hard Rules. Vorgänger:
[Zweitprüfung](2026-12-25-komposition-entwurf-zweitpruefung.md).

**Gegenstand** (Zweig `komposition-entwurf`, Basis `ed443cd`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `68c0054d0294e867dc0a55b17e406e6090ebd1c41399bc93dfc735f6df745215` |
| `docs/plan/adr/README.md` | `0f0a29f1acf984d949cf6f03f6df53866e94ddd0d384e15bde1d8a0c082d1e0d` |
| `spec/architecture.md` | `ce01479b85303dbc0ade7e6359ec9227db3e3d8df0df96a5b40a4885e5867776` |
| `spec/specification.md` | `b8a3eb33f4be7a62ea7fbed60ce39f1dc8c787c01f890ed1b25e70ce66957391` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich. Architektur und ADR sind seit der Zweitprüfung unverändert.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag und der Report der Zweitprüfung
- Aus der Spezifikation LH-FA-19.a ab „Unvollständig“, `SPEC-101`, `SPEC-102` und `SPEC-130`; aus LH-FA-04.a, 07.a und
  10.a die Absätze zu Rücknahme, Anlässen und Ende während einer Rücknahme
- **Annahme:** Über die drei Fragen zu F-925, F-932 und F-947 hat der User noch nicht entschieden. Geprüft ist der Text
  so, wie er dem jeweiligen Vorschlag folgt.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Stand F-939 bis F-947

| ID | Stand | Hinweis |
|---|---|---|
| F-939 | behoben | Zurückgenommene Grants halten den Wechsel nicht mehr auf |
| F-940 | behoben | Begünstigt bleibt, wer es durch den Grant war |
| F-941 | behoben | — |
| F-942 | behoben | — |
| F-943 | im Kern behoben | Kein Bedarf mehr bei bestehendem Zugang: F-951 |
| F-944 | behoben | — |
| F-945 | behoben | — |
| F-946 | im Kern behoben | Verhalten bei einem neuen Versuch: F-948, F-949 |
| F-947 | behoben, Entscheidung offen | Vorübergehender Ausfall: F-950 |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| `GRANT_END` eines zurückgenommenen Grants neben einem normal laufenden dritten | Geht auf: Der Wechsel wartet auf den dritten höchstens `maxGrantWait`; bis dahin ist es eskalierte Exposition |
| `withdrawal` beim Ende während einer Rücknahme | Geht auf: offene Maßnahmen mit Frist, belegte als `CONFIRMED` |
| `withdrawal` bei einem neuen Versuch und dem Ende danach | F-948, F-949 |
| „Auf Dauer nicht belegen“ gegenüber einem kurzen Ausfall | F-950 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Ein Fehler.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-948 | MEDIUM | **Fehler.** Nach einem neuen Versuch kann ein alter Beleg als Beleg für das Ende gelten. `withdrawal` nennt jede Maßnahme mit Beleg, und nichts sagt, was damit beim neuen Versuch geschieht; am Ende übernimmt der Entzug die Maßnahmen. Fall: Mit `WITHDRAW` nimmt PAM um 10:00 ein Recht zurück und belegt das. Um 11:00 stellt es dasselbe Recht neu bereit. Um 17:00 endet der Grant. Der Entzug übernimmt die Maßnahme von 10:00 als `CONFIRMED`, gilt als `REVOKED`, und das Recht bleibt im Ziel. | `LH-FA-10`; LH-FA-10.a, „Nur Belege zählen“ | `spec/specification.md` · „Mit dem Ende des Grants übernimmt der Entzug die Maßnahmen“ (Z. 5383); „und, was schon belegt ist, als `CONFIRMED`“ (Z. 1499) | In `SPEC-101`: „Mit dem Beginn eines neuen Versuchs entfallen die belegten Maßnahmen; offene bleiben. Was PAM seither bereitgestellt oder herausgegeben hat, bekommt im Entzug eine eigene Maßnahme.“ | Rücknahme |

## Findings — LOW

Alle drei sind Fehler.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-949 | LOW | **Fehler.** Ein wieder bereiter Zugang zeigt weiter „Entzug ausstehend“. Eine offene Abmeldung oder Überlebendes hält den neuen Versuch nicht auf, die Rücknahme gilt aber als laufend, und ihre Zeile steht vor `READY`. Fall: Etwas nicht Beendbares bleibt nach `WITHDRAW` offen. Der Zugang ist danach wieder voll bereit und wird genutzt; der Gesamtstatus steht bis zum Ende des Grants auf `WITHDRAWAL_PENDING`. | `LH-FA-19`: vollständig bereit und Entzug ausstehend unterscheiden | `spec/specification.md` · „Der Grant ist beendet, oder eine Rücknahme läuft“ (Z. 3491); „neuen Versuch hält sie nicht auf“ (Z. 3468) | „Mit dem Beginn eines neuen Versuchs zählt für den Status dieser; was von der Rücknahme offen ist, zeigt PAM daneben und eskaliert es weiter.“ Dafür in `AccessStatus` ein Feld mit den offenen Maßnahmen | Status |
| F-950 | LOW | **Fehler.** Wann „auf Dauer“ gilt, ist offen, und nach der Feststellung hört PAM nichts mehr. Es fragt nur offene Abmeldungen ab; eine festgestellte ist nicht mehr offen. Fall: Die Quelle ist zwei Stunden gestört, und `release` kam nie an. Zwei Personen sehen nach und stellen das Ende fest. Danach führt die andere Domäne ein noch ausstehendes `require` aus und öffnet die Freigabe. PAM zeigt den Zugang weiter als vollständig entzogen. | Entscheidung 6; LH-FA-18.a, „Fehlen im Ziel feststellen“: keine Feststellung, solange ein Aufruf noch wirken kann | `spec/specification.md` · „Kann die Quelle das Ende auf Dauer nicht belegen“ (Z. 3481); „jede offene Abmeldung mindestens einmal je“ (Z. 3441) | „Zulässig ist das erst nach `maxRevocationTime`. Solange die Quelle eingebunden ist, wiederholt PAM `release` und die Abfrage auch danach, bis sie das Ende bestätigt; meldet sie, dass der Bedarf noch besteht oder wirkt, ist die Maßnahme wieder `OPEN`.“ | Feststellen |
| F-951 | LOW | **Fehler.** Führt die Quelle nach einem Restore keinen Bedarf mehr, bleibt bestehender Zugang ohne die festgelegte Folge. Eine endgültige Ablehnung ist für einen Grant gedacht, der noch keinen Zugang hat; sie nimmt nichts zurück. Fall: Nach der Sicherung wurde die Netzwerkfreigabe beendet. Der Grant gilt nach dem Abgleich weiter, sein Recht besteht im Ziel, und `onLost` ist `END`. PAM eskaliert nur, und das Recht bleibt bis zum Ende des Grants. | Entscheidung 2; `LH-FA-17` | `spec/specification.md` · „Gibt es keinen, gilt dasselbe wie bei einer endgültigen“ (Z. 3513) | „Gibt es keinen, gilt bei einem Grant mit bereitgestelltem Zugang „Wegfall“, sonst dasselbe wie bei einer endgültigen Ablehnung.“ | Restore |

## Findings — INFO

Keine.

## Fragen an den User

Keine neuen. Offen sind weiter die Fragen zu F-925, F-932 und F-947.

## Nicht geprüft

- Stände von open-iam nach `061dc64fe` und von open-net nach `fca4b4c`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 0 | 0 | 0 |
| MEDIUM | 1 | 1 | 0 |
| LOW | 3 | 3 | 0 |
| INFO | 0 | – | – |

## Verdikt

F-939 bis F-947 sind behoben oder im Kern behoben. Vor dem Merge zu beheben ist F-948, weil sonst ein Recht
nach dem Ende bestehen bleiben und als entzogen gelten kann. Danach genügt ein Gegenlesen der geänderten Stellen.
Für den Merge fehlen außerdem die drei Entscheidungen des Users.
