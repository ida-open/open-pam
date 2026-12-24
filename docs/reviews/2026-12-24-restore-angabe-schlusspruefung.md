# Review-Report: Angabe eines Restores und Vergleich vor der Zuordnung, Schlussprüfung — 2026-12-24

**Review-Art:** Plan — Schlussprüfung, begrenzt auf die Korrekturen zu F-488 bis F-491, gegen das Lastenheft, die Hard
Rules, die übrigen Stellen der Spezifikation und den Vertrag von open-iam.

**Gegenstand** (uncommittet, Zweig `restore-angabe`, Basis `01de2d7`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `d70612c722d24dd2ddf04a595ef22e535b09789e0ac0376e90b982a4befee534` |
| `spec/architecture.md` | `f2749afa37d3d22228a798b8e3358df4d057f5e8411ecbe16c33369cb43c68d2` (unverändert) |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-restore-angabe-drittpruefung` und seine drei Vorgänger
- open-iam `b883ad207`, `SPEC-675` Nr. 3 b)
- `spec/lastenheft.md`, besonders `LH-FA-10` und `LH-FA-17`; `AGENTS.md`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-488 | behoben | Eine geänderte Nachfolge verlangt ein unbestimmtes Kennzeichen; `COMPLETE` ist sonst ausgeschlossen |
| F-489 | behoben | `STATES_COVERED` bleibt bis `INVENTORY_CLEARED` ausgeschlossen, `NO_HIDDEN_OBJECTS` so lange zulässig. Verwandter Fall: F-492 |
| F-490 | behoben | Wieder gesetzt wird mit dem Vergleich, also vor der Zuordnung; die Aufzeichnung nennt die `restoreId` |
| F-491 | behoben | Jede Antragsart ist genannt, `restoreMark` spielt keine Rolle mehr |

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| Nachfolge mit neuem Schlüssel, Nachweis nachgeliefert | Logeintrag nennt „unbestimmt“, `MARK_UNDETERMINED`, Zuordnung, Freigabe: geht auf |
| Dieselbe Nachfolge, kein Nachweis | `successionMissing`, `EVIDENCE_LOST`, `hiddenObjectsPossible`: geht auf |
| Verlorenes Kennzeichen, Vergleich sonst vollständig | Mit dem Vergleich wieder gesetzt, `COMPLETE` zum neuen Restore beendet es nicht: geht auf |
| Mehrere Wechsel nach `NO_HIDDEN_OBJECTS` | Jeder mit `INVENTORY_CLEARED` oder `NO_HIDDEN_OBJECTS`, auch über Nachfolgen: geht auf, keine Sackgasse |
| Weiterer Restore nach dem Ende durch `NO_HIDDEN_OBJECTS` | Die Sicherung führt den Antrag oder das noch stehende Kennzeichen; ist sie älter, zeigt es der Vergleich |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-492 | LOW | **Ergänzung; die Lücke bestand schon vorher.** Der Ausschluss von `STATES_COVERED` hängt an `hiddenObjectsPossible`. Bei `MARK_UNDETERMINED` wird es nicht gesetzt, obwohl auch dann ein Stand oder eine Ablösung im Logeintrag fehlen kann; verglichen werden muss dafür nichts. Bis zur Freigabe ist das unschädlich, weil die Bindung wartet. Fall: Zwei Personen bestätigen `NO_HIDDEN_OBJECTS` für D1, das Warten endet. Beim späteren Wechsel auf D3 bestätigen sie `STATES_COVERED`; dass D3 ein Objekt aus der Zeit nach der Sicherung nicht findet, fällt nicht auf. | `LH-FA-17`; `SPEC-034`, `SPEC-052` | `spec/specification.md` · „und nach dessen Ende durch `NO_HIDDEN_OBJECTS` bis zu einem freigegebenen Antrag mit `INVENTORY_CLEARED`“ (Z. 1976); `spec/specification.md` · „`MARK_UNDETERMINED` sagt, dass der Logeintrag das Kennzeichen als unbestimmt nennt“ (Z. 2184) | Den Ausschluss in `SPEC-034` und Nr. 4 auf Bindungen mit dem Ergebnis `MARK_UNDETERMINED` ausdehnen, ebenfalls bis `INVENTORY_CLEARED`; `NO_HIDDEN_OBJECTS` bleibt so lange zulässig | Zweites Ergebnis nicht erfasst |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-493 | INFO | **Ergänzung.** Drei Stellen folgen der Änderung noch nicht im Wortlaut. (a) `SPEC-006` nennt als Anlass zum Setzen nur `EVIDENCE_LOST` und `RECORD_LOST`, nicht `restoredHidden`. Treffen beide zusammen, sollte dort stehen, dass der Wert aus der Aufzeichnung als der frühere gilt. (b) „Zu früh zugeordnet“ nennt den fehlenden Stand und die fehlende Aufzeichnung, nicht ein wieder gesetztes Kennzeichen oder eine fehlende Ablösung; aus dem Übrigen ist es ableitbar. (c) In Nr. 4 kann „das Kennzeichen“ auch das der BLF meinen, wie im Absatz davor; gemeint ist `hiddenObjectsPossible`. | `LH-FA-17` | `spec/specification.md` · „mit einem Vergleich `EVIDENCE_LOST` oder `RECORD_LOST` (`SPEC-052`) auf dessen `restoreId`“ (Z. 1783); `spec/specification.md` · „Zeigt ein Vergleich einen fehlenden Stand oder fehlt die Aufzeichnung“ (Z. 1060); `spec/specification.md` · „nachdem `NO_HIDDEN_OBJECTS` das Kennzeichen beendet hat“ (Z. 1104) | Wortlaut |

## Fragen an den User

Keine neue. Die Frage, was gilt, wenn jede berechtigte Person begünstigt ist, liegt dem User vor.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Unbestimmtes Kennzeichen bei geänderten Klassennamen oder Schlüsseln | Stimmt mit `open-iam:SPEC-675` Nr. 3 b) |
| Entfernter Satz in Nr. 3 | Keine Lücke; Nr. 1 regelt dasselbe früher |
| Nr. 4 gegen `SPEC-034` | Kein Widerspruch |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle; Zeilen über 120 Zeichen nur in Tabellen und Code |

## Nicht geprüft

- Alles, was seit dem vorigen Report unverändert ist, außer wo eine Korrektur darauf wirkt.
- Die Umsetzung; es gibt noch keinen Code.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 1 |
| INFO | 1 |

## Verdikt

Kein Finding steht dem Commit entgegen. F-492 ist ein Halbsatz und kann mitgehen, F-493 kann entfallen. Eine weitere
Prüfrunde ist nicht nötig. Beantwortet der User die offene Frage, ist nur die Stelle „Grenze“ in Nr. 1 anzupassen.
