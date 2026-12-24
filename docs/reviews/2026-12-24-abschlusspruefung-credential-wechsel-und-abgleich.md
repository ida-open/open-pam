# Review-Report: Abschlussprüfung Credential-Wechsel und Abgleich mit open-iam — 2026-12-24

**Review-Art:** Plan — Abschlussprüfung, begrenzt auf die Korrekturen zu F-453 bis F-462, gegen das Lastenheft, die Hard
Rules, die übrigen Stellen der Spezifikation und den Vertrag von open-iam.

**Gegenstand** (Arbeitsbaum, Zweig `blf-abgleich-b883ad207`, Basis `d01df83`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `fcdb988b6a2b71fe778d69727301651b9ec0c1fedcd92844c5cc0cbdbda90c37` |
| `spec/architecture.md` | `12513a7f242817461fa6a50bf8edf0f96c515343c9887bd8531c4d78a1a28f42` (unverändert) |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Die Reports `2026-12-24-credential-wechsel-achtpruefung` und `2026-12-24-abgleich-open-iam-b883ad207`
- Die Entscheidung des Users zu F-457, wie der Auftrag sie nennt
- `spec/lastenheft.md`, besonders `LH-FA-10` und `LH-FA-17`; `AGENTS.md`
- open-iam `b883ad207`, `SPEC-222` Nr. 5, `SPEC-428`, `SPEC-446`, `SPEC-677`, `SPEC-678` und `SPEC-680`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-453 | behoben | PAM eskaliert, es gilt „Abweichungen“; das entspricht dem Vertrag |
| F-454 | behoben | Das Schreibverbot ohne `keepsDisabled` gilt ausdrücklich weiter |
| F-455 | behoben | Bestandslauf nach Antwort oder `deadline`, ein weiterer nach `lateUntil`. Neue Folge: F-464 |
| F-456 | behoben | Alle drei Bedingungen für das Entfernen stehen da. Wortlaut: F-465 |
| F-457 | behoben | Wie entschieden: eine Person mit `RESTORE_RELEASE`, jede Bindung gilt als belegt |
| F-458 | behoben | `lastRestoreId` je Mandant |
| F-459 | behoben | Feststehender Ausgang gilt, Grenzen je Aufruf an das Ziel |
| F-460 | behoben | PAM prüft und meldet, die Installation startet |
| F-461 | behoben | Je Wert der größte der nicht stillgelegten Bindungen, auch der vorgelegten |
| F-462 | behoben | Wartende Entzüge sind Exposition, eigene Aufrufe haben ein Ende. Rest: F-466 |
| F-463 | vorgemerkt | Kein Text nötig, solange die Spezifikation von open-iam SSH nicht regelt |

## Freigabe durch eine Person

| Gegen | Ergebnis |
|---|---|
| „Restore“ Nr. 5 | Kein Widerspruch: Die andere Person bestätigt dort einen Abgleich, den es hier nicht gibt |
| `ProvisioningAuthority` | `RESTORE_RELEASE` ist „nur nach „Restore““ zulässig; der neue Absatz gehört dazu |
| `open-iam:SPEC-680` Nr. 3 | Verlangt eine Berechtigung, keine zweite Person |
| `LH-FA-17` | Der Mandant führt keinen Stand aus der Sicherung; es wird nichts aus zurückgesetzten Daten abgeleitet |
| Prüfung der Grants | Entfällt nicht: Vor dem Ende des letzten Sperrgrunds prüft PAM jeden Grant ohnehin |
| Wiederhergestellte Mandanten | Bleiben bei zwei Personen; die Menge nennt allein die BLF |

## Adapter kehrt nicht zurück

| Fall | Ergebnis |
|---|---|
| `change` hängt, vor oder nach dem Senden | Nach der Wartezeit `UNKNOWN`, dann „Ungeklärter Ausgang“, `check` entscheidet: geht auf |
| Der Adapter antwortet danach doch | Die Antwort zählt nicht; ein Erfolg zeigt sich über `check`: geht auf |
| `invalidate` hängt | `check` entscheidet, ein weiterer Aufruf auf Anordnung: geht auf |
| `lateUntil` liegt vor dem Ende der Wartezeit | Der Vorgang prüft erst nach `UNKNOWN` mit einem neuen `check`: geht auf |
| `check` oder Umgebungsabfrage hängt | Kein Ergebnis, Folgen wie bei `UNDETERMINED` und veralteter Lesung; Zeitpunkt: F-466 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-464 | LOW | **Fehler, geringe Wirkung, durch die Korrektur entstanden.** Ohne `keepsDisabled` beginnt der Bestandslauf jetzt sofort nach der Antwort. Dann läuft das Deaktivieren meist noch, und das Konto ist erwartungsgemäß aktiv. Fall: Der letzte Grant endet, `change` ist unterwegs und antwortet nach einer Sekunde; der Auftrag der BLF zum Deaktivieren hat noch nicht geschrieben. Der Bestandslauf zeigt das Konto aktiv, und PAM eskaliert. Auch der letzte Punkt eskaliert „ohne Einschränkung“, sobald PAM das sieht. Eine Abweichung ist das für die BLF nicht, solange der Auftrag offen ist. Der Lauf sagt zu diesem Zeitpunkt zudem nichts darüber, ob der Aufruf die Sperre später aufhebt. | `LH-FA-10`; `open-iam:SPEC-677` Nr. 7 | `spec/specification.md` · „einen Bestandslauf nach dessen Antwort, spätestens nach `deadline`“ (Z. 239); `spec/specification.md` · „Zeigt einer das Konto aktiv, eskaliert PAM, und es gilt „Abweichungen““ (Z. 240); `spec/specification.md` · „wartet das Prüfen nicht mehr, und PAM eskaliert ohne Einschränkung“ (Z. 253) | Den Bestandslauf beginnen, sobald die Antwort oder `deadline` erreicht **und** das Deaktivieren verifiziert ist. „Entgegen dem Sollzustand aktiv“ erst annehmen, wenn die BLF das Konto als deaktiviert verifiziert hatte; davor gilt die gewöhnliche Frist des Entzugs | Fehlalarm im Normalbetrieb |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-465 | INFO | **Ergänzung.** Durch den eingeschobenen Satz bezieht sich „dabei“ jetzt auf das Entfernen der Angabe statt auf den erneuten Start mit ihr. Außerdem hält unser Text die Angabe länger als open-iam; solange sie besteht, wird dort ein gelöschter Prüfpunkt des Restores erneut signiert (`open-iam:SPEC-428` Nr. 6). Das ist hinnehmbar, der Betreiber sollte es wissen. | `LH-FA-17` | `spec/specification.md` · „Der laufende Abgleich und schon beendete Sperren bleiben dabei bestehen“ (Z. 1011) | Bezug verschoben |
| F-466 | INFO | **Ergänzung.** Für einen Leseaufruf, der nicht zurückkehrt, fehlt der Zeitpunkt, ab dem er „kein Ergebnis“ liefert; für Schreibaufrufe steht er da. Ein Adapter, der hängt, könnte zudem noch nach `deadline` senden, obwohl der Vertrag es verbietet; `lateUntil` schützt dann nicht vor dem Überschreiben. open-iam nennt diese Grenze ausdrücklich, unser Text nicht. Belegt wird das Verbot durch das Testkit. | `LH-FA-12`; `SPEC-043` | `spec/specification.md` · „Leseaufruf liefert kein Ergebnis, und eine späte Antwort wertet PAM nicht“ (Z. 1641) | Grenze nicht genannt |

## Fragen an den User

Keine. Die Freigabe durch eine Person ist wie entschieden umgesetzt.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Größte Werte für die Umgebungsabfrage | Die Summe darf über der Lease liegen; die Abfrage ist kein Auftrag der BLF |
| Zitierte Nummern von open-iam in den Korrekturen | Stimmen |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle; Zeilen über 120 Zeichen nur in Tabellen und Code |

## Nicht geprüft

- Alles, was seit den beiden letzten Reports unverändert ist, außer wo eine Korrektur darauf wirkt.
- Die Umsetzung; es gibt noch keinen Code.
- Ein neuerer Stand von open-iam als `b883ad207`.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 1 |
| INFO | 2 |

F-453 bis F-462 sind behoben, F-463 ist vorgemerkt.

## Verdikt

Kein Finding steht dem Commit oder dem Merge entgegen. F-464 ist ein Satz und sollte mitgehen, weil der Fehlalarm im
gewöhnlichen Ablauf auftritt. F-465 und F-466 können entfallen. Eine weitere Prüfrunde ist dafür nicht nötig.
