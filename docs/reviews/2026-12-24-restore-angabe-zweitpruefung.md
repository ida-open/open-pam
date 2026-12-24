# Review-Report: Angabe eines Restores und Vergleich vor der Zuordnung, zweite Nachprüfung — 2026-12-24

**Review-Art:** Plan — zweite Nachprüfung, begrenzt auf die Korrekturen zu F-475 bis F-480, gegen das Lastenheft, die
Hard Rules, die übrigen Stellen der Spezifikation und den Vertrag von open-iam.

**Gegenstand** (uncommittet, Zweig `restore-angabe`, Basis `01de2d7`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `78aa600ad179414c337ec4bd2caac11115b1dd21db537ad3b725b9370d21c0dd` |
| `spec/architecture.md` | `f2749afa37d3d22228a798b8e3358df4d057f5e8411ecbe16c33369cb43c68d2` (unverändert) |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Die Reports `2026-12-24-restore-angabe` und `2026-12-24-restore-angabe-nachpruefung`
- open-iam `b883ad207`, besonders `SPEC-675` Nr. 3 b) und Nr. 5; zum Wortlaut der Angabe `ff26840c0`
- `spec/lastenheft.md`, besonders `LH-FA-10` und `LH-FA-17`; `AGENTS.md`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-475 | teilweise behoben | Ältere Stände zählen nicht mehr. `COMPLETE` bleibt bei gewechselter Adapterversion unerreichbar (F-481), und Stände einer Nachfolgerin fehlen (F-482) |
| F-476 | weitgehend behoben | `hiddenObjectsPossible` überdauert Nachfolge und weiteren Restore. Reste: F-484, F-485 |
| F-477 | behoben | `STATES_COVERED` ist ausgeschlossen. Neue Folge: F-483 |
| F-478 | behoben | `RECORD_LOST` ist genannt, kein späterer Vergleich beendet eine Exposition |
| F-479 | behoben | `STATES_MISSING` genügt für die Freigabe nicht |
| F-480 | behoben | Alle drei Angaben stehen da. Wortlaut: F-487 |

## `hiddenObjectsPossible` durchgespielt

| Fall | Ergebnis |
|---|---|
| Setzen mit `EVIDENCE_LOST` oder `RECORD_LOST` | Eindeutig |
| Nachweis taucht vor der Freigabe der Restore-Sperre auf, `COMPLETE` | Endet; bestehende Expositionen bleiben: geht auf |
| Nachweis taucht erst danach auf | Kein Stand wird mehr ergänzt; es endet mit dem Antrag: geht auf |
| `NO_HIDDEN_OBJECTS` an der geltenden Fassung | Beendet beide Kennzeichen: geht auf |
| `restoreMark` ist schon beendet | Antrag nicht verboten, aber nicht genannt, F-486 |
| Allein die Adapterversion wechselt | Kein Wechsel des Stands; danach Bestandslauf oder `NO_HIDDEN_OBJECTS`: geht auf |
| Nachfolge, alte Bindung arbeitet | Bestandslauf, `INVENTORY_CLEARED`: geht auf |
| Nachfolge oder neue Fassung, alte Bindung kann keinen Lauf ausführen | **Sackgasse,** F-483 |
| Weiterer Restore, Sicherung enthält das Kennzeichen | Bleibt; kann durch `COMPLETE` zum neuen Restore zu früh enden, F-484 |
| Weiterer Restore, Sicherung ist älter | Kann verloren gehen, F-485 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-481 | MEDIUM | **Fehler, bisher von mir übersehen.** In der BLF ist ein Stand das Paar aus `connectorId` und `configurationDigest`; die Version gehört nicht dazu, und der Logeintrag nennt sie nicht als Teil des Stands. Bei uns zählt sie: Aufzeichnung und `BindingStateRef` nennen sie, und zu vergleichen ist jeder danach freigegebene Stand. Fall: Nach der Sicherung wurde allein die Adapterversion aktualisiert und freigegeben. Die Aufzeichnung nennt die neue Version, der Logeintrag dasselbe Paar wie die Sicherung. Die Person findet den Stand nicht, und kein Nachweis kann ihn hinzufügen. Es bleibt `EVIDENCE_LOST`; PAM führt jeden Entzug als Exposition, obwohl nichts fehlt. | `LH-FA-17`, `LH-FA-10`; `open-iam:SPEC-675` Nr. 3 b) | `spec/specification.md` · „BindingStateRef { connectorId: Text, connectorVersion: Text, configDigest: Text }“ (Z. 2159); `spec/specification.md` · „jeder danach freigegebene und jeder aus einem früheren Restore, der noch offen war“ (Z. 1033) | `connectorVersion` aus `BindingStateRef` streichen und sagen: Verglichen werden Paare aus Adapterkennung und `configDigest`. In der Aufzeichnung darf die Version bleiben | Begriff weicht vom Vertrag ab |
| F-482 | MEDIUM | **Fehler.** Verglichen wird je Bindung, die Aufzeichnung nennt je Freigabe die Bindung. Eine **Nachfolgerin,** die erst nach der Sicherung freigegeben wurde, hat eine andere `bindingId` und besteht nach dem Restore nicht mehr; ihre Stände gehören aber zur wieder geltenden Vorgängerin. Fall: Die Sicherung führt A mit D1. Danach löste B mit D2 sie ab und legte Zugänge an; der Nachweis D1 nach D2 fehlt beim Start. Für A nennt die Aufzeichnung nur D1, der Vergleich ergibt `COMPLETE`, die Bindung wartet nicht. Ein Entzug gilt als bestätigt, obwohl der Zugang aus D2 noch besteht, und niemand sucht danach. Der Vertrag bezieht diese Stände ein, wenn der Nachweis vorliegt (`PRV-CT-105` (g)). | `LH-FA-10`, `LH-FA-17`; `open-iam:SPEC-675` Nr. 3 b) | `spec/specification.md` · „Zu vergleichen sind allein der Stand, den die Sicherung als“ (Z. 1032); `spec/specification.md` · „Diese nennt je Freigabe Bindung, Adapterkennung“ (Z. 1031) | Jeden Stand einbeziehen, der nach der Sicherung für diese Bindung **oder eine Bindung, die sie unmittelbar oder über mehrere Nachfolgen abgelöst hat,** freigegeben wurde. Die Aufzeichnung nennt dafür bei einer Nachfolge auch die abgelöste Bindung | Nachfolge nach der Sicherung fehlt |
| F-483 | MEDIUM | **Fehler, Sackgasse; sie folgt aus meinem Vorschlag zu F-477.** Vor dem Wechsel auf einen anderen Stand verlangt Nr. 4 `INVENTORY_CLEARED` oder `STATES_COVERED`; mit `hiddenObjectsPossible` bleibt nur das erste. Dafür muss die alte Bindung einen Bestandslauf ausführen können. Fall: Der Adapter der wiederhergestellten Bindung ist nicht mehr eingebunden, gesperrt oder trägt die Versionssperre. Ein Stand fehlt, der Nachweis für die Nachfolge selbst liegt aber vor. Kein Lauf ist möglich, `NO_HIDDEN_OBJECTS` ist beim Wechsel nicht vorgesehen, und die Nachfolge wird nicht freigegeben. Die Entzüge der alten Bindung laufen nie; es bleiben Neuaufbau oder „Mit Rest stilllegen“. | `LH-FA-10`, `LH-FA-18`; `SPEC-034` | `spec/specification.md` · „genügt `STATES_COVERED` nicht“ (Z. 1094); `spec/specification.md` · „Solange `hiddenObjectsPossible` an der Bindung steht, nimmt PAM diese Angabe nicht“ (Z. 1962); `spec/specification.md` · „weil danach die Versionssperre keinen Lauf mehr zulässt“ (Z. 1098) | Mit `hiddenObjectsPossible` beim Wechsel neben `INVENTORY_CLEARED` auch `NO_HIDDEN_OBJECTS` zulassen. Es passt: Zwei Personen bestätigen, dass der **freizugebende** Stand jedes Objekt findet, und stellen das im Ziel fest. `hiddenObjectsPossible` endet damit; das Kennzeichen der BLF bleibt wie bisher | Einziger Ausweg nicht erreichbar |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-484 | LOW | **Fehler, geringe Wirkung.** `hiddenObjectsPossible` sagt nicht, zu welchem Restore es gehört. Fall: Beim ersten Restore fehlte die Aufzeichnung. Beim zweiten ergibt der Vergleich erst `EVIDENCE_LOST`, nach dem gefundenen Nachweis `COMPLETE`. „Zu demselben Restore“ trifft auf den zweiten zu, das Kennzeichen endet, und die Ungewissheit aus dem ersten ist vergessen. | `LH-FA-17`; `SPEC-006`, `SPEC-052` | `spec/specification.md` · „oder mit einem späteren Vergleich `COMPLETE` zu demselben Restore“ (Z. 1774) | `COMPLETE` beendet es nur, wenn es vor diesem Restore nicht schon stand; dafür die `restoreId` des Restores festhalten, der es zuerst gesetzt hat, statt nur wahr oder falsch | Herkunft nicht unterscheidbar |
| F-485 | LOW | **Ergänzung.** Geht das Kennzeichen mit einem weiteren Restore verloren, weil die Sicherung älter ist, legt Nr. 2 zwar den wiederhergestellten Stand vor. Es fehlt aber, wogegen verglichen wird und was folgt: Die äußere Aufzeichnung nennt nur Freigaben, und Nr. 3 setzt nur verlorene Sperren wieder. Fall: Nach `RECORD_LOST` beginnt die Aufzeichnung neu; der zweite Restore geht auf eine Sicherung von vor dem Vergleich zurück. Der neue Vergleich kann `COMPLETE` ergeben. | `LH-FA-17` | `spec/specification.md` · „`hiddenObjectsPossible` (`SPEC-052`, `SPEC-006`) des wiederhergestellten Stands vor“ (Z. 1061); `spec/specification.md` · „Eine verlorene Sperre wird wieder gesetzt“ (Z. 1063) | In die Aufzeichnung auch Beginn und Ende von `hiddenObjectsPossible` aufnehmen und in Nr. 3 sagen: Ein verlorenes wird wieder gesetzt. Eine Aufzeichnung, die nicht bis zur Sicherung zurückreicht, zählt als fehlend | Verlust im Restore |
| F-486 | LOW | **Ergänzung.** Steht `hiddenObjectsPossible` noch, wenn `restoreMark` schon beendet ist, sagt der Text nicht, dass der Antrag trotzdem möglich ist. Das kommt vor: Zu früh zugeordnet, die Fassung mit `NO_HIDDEN_OBJECTS` freigegeben, erst danach verglichen mit `EVIDENCE_LOST`. Die BLF führt dann keine vorgelegte Fassung mehr, und PAM gibt allein frei. Verboten ist das nicht, also keine Sackgasse. Die Angaben zum Bestandslauf hält PAM aber nur fest, solange `restoreMark` steht oder ein Wechsel noch zu bestätigen ist; für `INVENTORY_CLEARED` können sie fehlen. | `SPEC-034`, `SPEC-006` | `spec/specification.md` · „hält sie mit der `runId` selbst fest, solange `restoreMark` steht oder ein Wechsel nach dem Restore noch zu bestätigen ist“ (Z. 1955); `spec/specification.md` · „Es endet mit einem freigegebenen Antrag, der `NO_HIDDEN_OBJECTS` oder `INVENTORY_CLEARED` bestätigt“ (Z. 1773) | In `SPEC-034` ergänzen: Beide Angaben sind auch ohne vorgelegte Fassung zulässig, solange `hiddenObjectsPossible` steht; so lange hält PAM auch die Angaben zum Lauf fest | Zulässigkeit nicht genannt |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-487 | INFO | **Ergänzung.** Zwei eingeschobene Sätze verschieben einen Bezug. „Das ergänzt die festgehaltenen Stände“ folgt jetzt auf die Prüfung der Audit-Kette, meint aber den erneuten Start. „Das gilt für Geänderte Konfiguration“ folgt auf den Satz zu `hiddenObjectsPossible`, meint aber die ganze Pflicht vor dem Wechsel. | `LH-FA-17` | `spec/specification.md` · „Das ergänzt die festgehaltenen Stände, solange“ (Z. 1018); `spec/specification.md` · „Das gilt für „Geänderte Konfiguration“, Aktualisierung mit neuer Fassung“ (Z. 1094) | Bezug verschoben |

## Fragen an den User

Keine neue. Offen ist die Frage aus dem vorigen Report, was gilt, wenn jede berechtigte Person begünstigt ist. Der Text
nennt die Folge der jetzigen Regel richtig als Grenze und nimmt die Antwort nicht vorweg.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Ausschluss älterer Stände | Stimmt mit dem Vertrag: Bei jedem Wechsel des Stands war der Nachweis verlangt |
| Entfernen über `removedBindingIds` | Stimmt mit `open-iam:SPEC-357` Nr. 2 |
| Prüfung der Audit-Kette vor dem erneuten Start | Stimmt mit `ff26840c0` |
| Alle Zuordnungen für `pam` zurückhalten | Zulässig, andere Fachdomänen sind nicht betroffen |
| Nr. 5 ohne die Worte zu nachgelieferten Nachweisen | Keine Lücke: `EVIDENCE_LOST` setzt voraus, dass es keinen gibt |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle; Zeilen über 120 Zeichen nur in Tabellen und Code |

## Nicht geprüft

- Alles, was seit dem vorigen Report unverändert ist, außer wo eine Korrektur darauf wirkt.
- Die Umsetzung; es gibt noch keinen Code.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 3 |
| LOW | 3 |
| INFO | 1 |

## Verdikt

Vor dem Commit sind F-481 bis F-483 zu beheben; jede Korrektur ist ein bis zwei Sätze. F-481 trifft den häufigsten Fall,
eine Aktualisierung des Adapters seit der Sicherung. F-484 bis F-486 sollten mitgehen, F-487 kann entfallen.
