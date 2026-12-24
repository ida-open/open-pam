# Review-Report: Angabe eines Restores und Vergleich vor der Zuordnung, dritte Nachprüfung — 2026-12-24

**Review-Art:** Plan — dritte Nachprüfung, begrenzt auf die Korrekturen zu F-481 bis F-487, gegen das Lastenheft, die
Hard Rules, die übrigen Stellen der Spezifikation und den Vertrag von open-iam.

**Gegenstand** (uncommittet, Zweig `restore-angabe`, Basis `01de2d7`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `8ebdd4df9f987b71c4929402196a67dceae5039c67a86c7c3fdd15b2cca5eff7` |
| `spec/architecture.md` | `f2749afa37d3d22228a798b8e3358df4d057f5e8411ecbe16c33369cb43c68d2` (unverändert) |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-restore-angabe-zweitpruefung` und seine beiden Vorgänger
- open-iam `b883ad207`, `SPEC-675` Nr. 3 b), Nr. 5 und Nr. 7
- `spec/lastenheft.md`, besonders `LH-FA-10` und `LH-FA-17`; `AGENTS.md`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-481 | behoben | Ein Stand ist das Paar aus Adapterkennung und `configDigest`, wie im Vertrag |
| F-482 | weitgehend behoben | Stände von Nachfolgerinnen zählen. Rest bei geändertem Schlüssel: F-488 |
| F-483 | behoben | `NO_HIDDEN_OBJECTS` trägt den Wechsel. Neue Folge: F-489 |
| F-484 | behoben | Das Feld hält den Restore, der es zuerst gesetzt hat; nur ein `COMPLETE` dazu beendet es |
| F-485 | weitgehend behoben | Aufzeichnung und Nr. 3 ergänzt. Reihenfolge: F-490 |
| F-486 | behoben | Beide Angaben sind ausdrücklich zulässig, die Angaben zum Lauf bleiben. Wortlaut: F-491 |
| F-487 | behoben | Beide Bezüge stimmen |

## Nach einem Wechsel mit `NO_HIDDEN_OBJECTS`

| Frage | Ergebnis |
|---|---|
| `hiddenObjectsPossible` | Endet mit der Freigabe, bei einer Nachfolge an der neuen Bindung |
| `restoreMark` | Bleibt, weil die Fassung nicht der geltenden gleicht; das entspricht dem Kennzeichen der BLF |
| Nächster Antrag `APPROVAL` mit unveränderter Fassung | Verlangt wieder `NO_HIDDEN_OBJECTS` und beendet dann `restoreMark`: geht auf |
| Wartet die Bindung mit dem neuen Stand | Nur wegen eines festgehaltenen Stands ohne Nachweis; derselbe Antrag beendet es: geht auf |
| Pflicht vor dem nächsten Wechsel | Besteht weiter bis `INVENTORY_CLEARED`, aber `STATES_COVERED` ist zu früh wieder zulässig, F-489 |
| Nr. 4 gegen `SPEC-034` | Kein Widerspruch in der Sache, zwei Stellen zu eng lesbar, F-491 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-488 | MEDIUM | **Fehler.** Eine Nachfolge kann Klassennamen oder Schlüssel ändern und dabei Adapterkennung und `configDigest` behalten. Verglichen werden aber nur diese Paare. Die BLF nennt ihr Kennzeichen in diesem Fall unbestimmt, „auch wenn beide Stände gleich sind“, jedoch nur, wenn der Nachweis der Ablösung beim Start vorliegt. Fall: Die Sicherung führt A mit D1. Danach löste B mit demselben D1 und anderem Schlüssel sie ab und legte Zugänge an; der Nachweis fehlt beim Start. Die Aufzeichnung nennt D1, der Logeintrag auch, der Vergleich ergibt `COMPLETE`. Die Bindung wartet nicht, und ein Entzug gilt als bestätigt, obwohl das Objekt unter dem neuen Schlüssel noch besteht. | `LH-FA-10`, `LH-FA-17`; `open-iam:SPEC-675` Nr. 3 b) | `spec/specification.md` · „ist hier das Paar aus Adapterkennung und `configDigest`“ (Z. 1034); `spec/specification.md` · „`COMPLETE` heißt, der Logeintrag nennt jeden nach LH-FA-18.a zu vergleichenden Stand“ (Z. 2173) | Die Aufzeichnung nennt bei einer Nachfolge auch, ob sie Klassennamen oder Schlüssel geändert hat. Gab es nach der Sicherung eine solche, muss der Logeintrag das Kennzeichen als unbestimmt nennen; sonst fehlt der Nachweis, und es gilt dasselbe wie bei einem fehlenden Stand | Änderung ohne neuen Stand |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-489 | LOW | **Fehler, geringe Wirkung.** Trägt `NO_HIDDEN_OBJECTS` einen Wechsel, endet `hiddenObjectsPossible`, die Pflicht vor weiteren Wechseln aber nicht. Für den nächsten ist damit `STATES_COVERED` wieder zulässig, obwohl der unbekannte Stand im Logeintrag weiter fehlt. Fall: D2 ging verloren. Zwei Personen bestätigen, dass D3 jedes Objekt findet, auch eines aus D2. Beim Wechsel auf D4 bestätigen sie `STATES_COVERED`; dass D4 die Objekte aus D2 nicht findet, fällt nicht auf. Dasselbe gilt nach `NO_HIDDEN_OBJECTS` an der unveränderten Fassung. | `LH-FA-17`; `SPEC-034`, `SPEC-006` | `spec/specification.md` · „Solange `hiddenObjectsPossible` steht, genügt `STATES_COVERED` nicht“ (Z. 1098); `spec/specification.md` · „Solange `hiddenObjectsPossible` an der Bindung steht, nimmt PAM diese Angabe nicht an“ (Z. 1971) | Solange die Pflicht vor dem Wechsel besteht, `STATES_COVERED` für jede Bindung ausschließen, an der `hiddenObjectsPossible` seit dem Restore stand und durch `NO_HIDDEN_OBJECTS` endete. Für jeden dieser Wechsel bleiben `INVENTORY_CLEARED` und `NO_HIDDEN_OBJECTS` zulässig, damit keine neue Sackgasse entsteht. Endete es durch `COMPLETE`, darf `STATES_COVERED` wieder gelten | Bestätigung gilt nur für einen Stand |
| F-490 | LOW | **Fehler, geringe Wirkung.** Ein verlorenes `hiddenObjectsPossible` wird erst in Nr. 3 wieder gesetzt, zugeordnet wird schon nach dem Vergleich in Nr. 1. Fall: Nach dem ersten Restore beginnt die Aufzeichnung neu, dann entsteht eine Sicherung, erst danach hält der Vergleich `RECORD_LOST` fest. Ein zweiter Restore auf diese Sicherung ergibt `COMPLETE`; bis Nr. 3 erledigt ist, gelten bestätigte Entzüge als erledigt, und ob sie danach wieder Exposition werden, steht nicht da. Außerdem nennt die Aufzeichnung den Restore nicht, den das Feld halten muss. | `LH-FA-10`, `LH-FA-17` | `spec/specification.md` · „dazu Beginn und Ende jedes `hiddenObjectsPossible`“ (Z. 1032); `spec/specification.md` · „verlorenes `hiddenObjectsPossible`, das nach der Aufzeichnung noch stand“ (Z. 1067) | Das Kennzeichen mit dem Vergleich in Nr. 1 wieder setzen, also vor der Zuordnung, und in Nr. 3 darauf verweisen. Die Aufzeichnung nennt zu Beginn auch die `restoreId` | Reihenfolge |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-491 | INFO | **Ergänzung.** Zwei Stellen in `SPEC-034` lassen sich enger lesen als Nr. 4. (a) „Auch dort zulässig“ steht im Satz zu `APPROVAL`; „Geänderte Konfiguration“ stellt aber einen Antrag der Art `CONFIGURATION`. (b) „Solange es steht“ könnte heißen, dass `INVENTORY_CLEARED` nach dem Ende von `restoreMark` sonst unzulässig ist. Nr. 4 verlangt es beim Wechsel unabhängig davon. | `LH-FA-17` | `spec/specification.md` · „ist die Angabe auch dort zulässig“ (Z. 1956); `spec/specification.md` · „sind sie und `INVENTORY_CLEARED` außerdem ohne vorgelegte Fassung“ (Z. 1957) | Wortlaut zu eng |

## Fragen an den User

Keine neue. Die Frage, was gilt, wenn jede berechtigte Person begünstigt ist, liegt dem User vor.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Weiterer Restore, Kennzeichen steht schon | Der frühere Wert bleibt; ein `COMPLETE` zum neuen Restore beendet es nicht |
| Verlorene Nachfolge mit Kennzeichen | Geht an die wieder geltende Bindung |
| Aufzeichnung reicht nicht bis zur Sicherung | Gilt als fehlend, also `RECORD_LOST`: sichere Seite |
| Unbestimmtes Kennzeichen und fehlende Aufzeichnung zugleich | Die Bindung wartet, bis `NO_HIDDEN_OBJECTS` freigegeben ist: nichts gilt zu früh als bestätigt |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle; Zeilen über 120 Zeichen nur in Tabellen und Code |

## Nicht geprüft

- Alles, was seit dem vorigen Report unverändert ist, außer wo eine Korrektur darauf wirkt.
- Die Umsetzung; es gibt noch keinen Code.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 1 |
| LOW | 2 |
| INFO | 1 |

## Verdikt

Vor dem Commit ist F-488 zu beheben; dafür genügen zwei Sätze. F-489 und F-490 sollten mitgehen, F-491 kann entfallen.
Danach genügt ein Blick auf diese Stellen, keine weitere Prüfrunde.
