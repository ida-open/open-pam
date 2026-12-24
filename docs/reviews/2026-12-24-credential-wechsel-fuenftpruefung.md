# Review-Report: Wechsel eines Credentials, fünfte Nachprüfung — 2026-12-24

**Review-Art:** Plan — fünfte Nachprüfung, begrenzt auf die Änderungen seit der vierten, gegen das Lastenheft, die Hard
Rules, die übrigen Stellen der Spezifikation und die Entscheidungen des Users.

**Gegenstand** (uncommittet, Zweig `spec-passwortwechsel`, Basis `b4fb176`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `af2a543fd0c95ba15cee4a1c1cfd0b48b7ba064e9e8a5997dc7c12fa46965c2d` |
| `spec/architecture.md` | `fbc14a51d6267a4e161077efc4cd3a19183092ce18e695119f243152a83de0cf` (unverändert) |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-credential-wechsel-viertpruefung` und seine vier Vorgänger
- Die Entscheidungen des Users, wie die Aufträge sie nennen
- `spec/lastenheft.md`, `AGENTS.md`
- LH-FA-07.a, LH-FA-18.a zum Ende des letzten Bedarfs, `SPEC-043` bis `SPEC-045`, `SPEC-051`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-435 | behoben | Bis eine Generation `VALID` ist und keine höhere `UNDETERMINED`, ruht jeder Vorgang; danach Aufgeben durch zwei Personen. Rest im Wortlaut: F-440 |
| F-436 | behoben | Nach dem Abschluss ist nur `INVALID` ein unbekannter Stand, gesperrte Konten sind ausgenommen. Dieselbe Lage bei offenem Vorgang: F-439 |
| F-437 | behoben | Leerer Speicher, nicht gesicherte Generation und fehlende Regel sind geregelt. Folge für neue Credentials: F-441 |
| F-438 | behoben | Im Betrieb gilt höchstens ein Viertel des neuen Werts |

## Restore: durchgespielte Fälle

| Fall | `PARALLEL` | `REPLACES` |
|---|---|---|
| F-426: 6 gilt mit offenem Vorgang, 7 `INVALID` | 7 vernichtet, 6 fortgesetzt, 5 beendet: geht auf | 7 vernichtet, 6 fortgesetzt: geht auf |
| F-428: 7 im Speicher geltend, im Ziel `INVALID`, 6 gilt | Nichts vernichtet, Stand unbekannt, Anordnung: geht auf | wie links |
| F-435: 7 `UNDETERMINED`, dann `INVALID`, 6 gilt | Alles ruht, dann wie F-426: geht auf | wie links |
| Wie oben, Vorgang zu 6 in PAM unbekannt | Erst danach nachgebildet, 5 wird beendet: geht auf | geht auf |
| F-435: 7 bleibt `UNDETERMINED` | Zwei Personen, dann Anordnung mit `endsAll`: geht auf | geht auf; oft unnötig: F-442 |
| Nur eine Generation, `UNDETERMINED` | F-440 | F-440 |
| Konto nach der BLF gesperrt | F-439 | F-439 |
| F-437: Vorgang in `PREPARING`, 5 gilt | Endet `FAILED`, Anlass beginnt noch einmal: geht auf | wie links |
| F-437: keine Generation im Speicher | Anordnung: geht auf; bei neuen Credentials unnötig: F-441 | wie links |
| F-437: keine geltende Regel | Unbekannt bis zur Freigabe, dann nachgebildet: geht auf | wie links |

In keinem Fall vernichtet PAM einen geltenden Wert.

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-439 | MEDIUM | **Bestehende Lücke, nicht durch die Korrekturen entstanden; in den früheren Prüfungen nicht erkannt.** Die Ausnahme für gesperrte Konten gilt nur für das Nachprüfen, nicht für einen offenen Vorgang und nicht für den Restore. Fall: Die Regel für das Ende des letzten Bedarfs ist `DISABLE`. Der letzte Grant endet, die BLF deaktiviert das Konto, und `GRANT_END` beginnt sofort. `change` gelingt, `check` zeigt am gesperrten Konto nach `SPEC-043` immer `UNDETERMINED`. Der Vorgang bleibt `UNRESOLVED`, wird überfällig und eskaliert, und als Ausweg bleiben zwei Personen, obwohl alles gelungen ist. Das trifft jedes Konto mit dieser Regel bei jedem letzten Grant. Im Restore eskaliert PAM aus demselben Grund jedes gesperrte Konto. Es gibt keinen falschen Erfolg, und nach dem Aktivieren läuft der Vorgang weiter. | `LH-FA-07`, `LH-FA-10`; `SPEC-043` | `spec/specification.md` · „Ausgenommen ist ein Konto, das nach dem Sollzustand der BLF gesperrt ist oder fehlt“ (Z. 225); `spec/specification.md` · „ein gesperrtes oder abgelaufenes Konto ist `UNDETERMINED`“ (Z. 2097); `spec/specification.md` · „Einen offenen Vorgang, der auf ein Prüfergebnis wartet, prüft es mindestens einmal je `retryInterval`“ (Z. 226) | Solange die BLF das Konto verifiziert als gesperrt führt, wartet ein Vorgang mit `UNDETERMINED` ohne Eskalation und ohne Aufgeben, ebenso Restore Nr. 3. Nach dem Aktivieren prüft PAM zuerst und gibt erst danach heraus. Der alte Wert bleibt bis dahin als Exposition geführt | Normalfall endet in Eskalation |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-440 | LOW | Restore Nr. 3 deckt dem Wortlaut nach nicht ab, dass keine Generation `VALID` ist und mindestens eine `UNDETERMINED`. Fall: Es gibt nur 5, und das Ziel ist nicht erreichbar. „Eine höhere“ passt nicht, weil keine maßgebliche feststeht; „Keine ist `VALID`, weil jede `INVALID` ist“ passt auch nicht. Gemeint ist erkennbar die Wiederholung. Offen ist außerdem der Stand nach dem Aufgeben, wenn kein Vorgang offen war: Nr. 5 setzt `CREDENTIAL_STATE_UNKNOWN` voraus. | `LH-FA-17` | `spec/specification.md` · „**Eine höhere ist `UNDETERMINED`:**“ (Z. 254); `spec/specification.md` · „Damit enden alle offenen Vorgänge des Credentials als `ABANDONED`, und es gilt Nr. 5“ (Z. 256) | „Eine höhere ist `UNDETERMINED`, oder keine ist `VALID` und mindestens eine `UNDETERMINED`“. Beim Aufgeben „der Stand ist `CREDENTIAL_STATE_UNKNOWN`“ ergänzen | Wortlaut unvollständig |
| F-441 | LOW | **Durch die Korrektur entstanden.** Hat der Speicher keine Generation, ist der Stand nach einem Restore immer `CREDENTIAL_STATE_UNKNOWN`. Das trifft auch ein Credential, für das PAM noch nie eine gesichert hat. Fall: Ein Konto ist kurz vor der Sicherung aufgenommen, `INITIAL` oder `TAKEOVER` ist offen und noch nicht begonnen. Nach dem Restore beginnt PAM ihn nicht von selbst, sondern eine Person muss einen Wechsel anordnen, obwohl nichts abweicht. | `LH-FA-17`, `LH-FA-18` | `spec/specification.md` · „oder der Speicher keine hat“ (Z. 257); `spec/specification.md` · „Für einen, dessen Vorgang hier endet, darf PAM noch einmal von selbst beginnen“ (Z. 265) | Kennt auch PAM keine gesicherte Generation, ist der Stand nicht unbekannt; ein Vorgang in `PREPARING` endet, und PAM beginnt den Anlass von selbst | Unnötige Anordnung |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-442 | INFO | **Ergänzung.** Bei nachgewiesenem `REPLACES` hält das Ziel genau einen Wert. Zeigt `check` 6 als `VALID`, gilt 7 nicht, auch wenn der Adapter 7 nur als `UNDETERMINED` meldet, etwa weil ein Fehlversuch zur Kontosperre zählt. PAM könnte dann ohne zwei Personen fortfahren. | `SPEC-043` | `spec/specification.md` · „folgt aus `next = VALID`, dass `previous` `INVALID` und `others` `NONE` ist“ (Z. 2101) | Vereinfachung möglich |
| F-443 | INFO | **Ergänzung.** Ist die Regel nach einem Abschluss zurückgezogen, fehlen für das erneute Prüfen bei `UNDETERMINED` `retryInterval` und `completionTime`. Der Restore nennt für diesen Fall `maxEnvironmentAge`. | `SPEC-044` | `spec/specification.md` · „`retryInterval` erneut und eskaliert, wenn es nach `completionTime` anhält“ (Z. 222) | Wert ohne Regel |

## Fragen an den User

Keine. Die Änderungen treffen keine Personenentscheidung, die der User nicht getroffen hat.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `attempted` in `SPEC-051` gegen Restore Nr. 3 | Stimmt überein |
| `PROCESS_ABANDONED` mit `credentialId` in `SPEC-045` | Passt zum Aufgeben ohne bekannten Vorgang |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle; Zeilen über 120 Zeichen nur in Tabellen und Code |

## Nicht geprüft

- Alles, was seit der vierten Nachprüfung unverändert ist, außer wo eine Änderung darauf wirkt.
- Die Umsetzung; es gibt noch keinen Code.
- Ein neuerer Stand von open-iam als `49fccfb8a`.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 1 |
| LOW | 2 |
| INFO | 2 |

Alle 4 geprüften früheren Findings sind behoben.

## Verdikt

F-439 ist vor dem Commit zu beheben, weil es den gewöhnlichen Ablauf trifft. F-440 und F-441 sind je ein Satz. F-442 und
F-443 sind Ergänzungen und können entfallen.
