# Review-Report: Angabe eines Restores und Vergleich vor der Zuordnung, Nachprüfung — 2026-12-24

**Review-Art:** Plan — Nachprüfung, begrenzt auf die Korrekturen zu F-467 bis F-474, gegen das Lastenheft, die Hard
Rules, die übrigen Stellen der Spezifikation, den Vertrag von open-iam und die Entscheidungen des Users.

**Gegenstand** (uncommittet, Zweig `restore-angabe`, Basis `01de2d7`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `eee1a3ef9c2013710d60ca66e526fb9860e0c76c08a9d3fde5da4558ab47dcc1` |
| `spec/architecture.md` | `f2749afa37d3d22228a798b8e3358df4d057f5e8411ecbe16c33369cb43c68d2` |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-restore-angabe`
- Die Entscheidungen des Users, wie der Auftrag sie nennt: Weg B; die vergleichende Person ist nicht begünstigt
- open-iam `b883ad207` als übernommener Stand, dazu die Klarstellung `ff26840c0`
- `spec/lastenheft.md`, besonders `LH-FA-10` und `LH-FA-17`; `AGENTS.md`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-467 | behoben | Weg B: Ohne Nachweis wird zugeordnet, bei unbestimmtem Kennzeichen sofort. Reste: F-476, F-477 |
| F-468 | behoben | Es zählt der erste Start mit der Angabe dieses Restores |
| F-469 | behoben | Begrenzt auf wiederhergestellte Mandanten und Bindungen, die beim Restore bestanden |
| F-470 | behoben | `SPEC-052` mit `restoreId` und Personen; Freigabe durch eine vergleichende Person ist `FOUR_EYES_VIOLATION` |
| F-471 | weitgehend behoben | Der Vergleich ist Vorbedingung; auch `STATES_MISSING` genügt dem Wortlaut nach (F-479) |
| F-472 | behoben | Nur die Zuordnungen für `pam`, schon vor dem ersten Start. Rest: F-480 |
| F-473 | behoben | Inhalt der Aufzeichnung genannt, `RECORD_LOST` geregelt. Neue Folge: F-475 |
| F-474 | behoben | Einleitung, Nr. 4 und `ARC-010` angepasst |

## Abgleich mit `ff26840c0`

| Aussage dort | Bei uns |
|---|---|
| Die Angabe des **letzten** Restores, unverändert, auch nach Starts ohne sie | Stimmt |
| Ergänzen, solange die Restore-Sperre von Mandant und Fachdomäne nicht freigegeben ist | Stimmt |
| Danach unter derselben Bedingung wieder entfernen, nicht auf die Freigabe warten | Stimmt |
| Ein Nachweis, der das Warten beendet, wirkt auch ohne die Angabe | Stimmt |
| Verglichen werden die **seit der Sicherung** freigegebenen Stände | Fehlt, F-475 |
| Vor dem erneuten Start die Audit-Kette prüfen | Fehlt, F-480 |
| Epoche je Restore einmal (`SPEC-655`) | Betrifft die Entscheidungen der BLF, nicht diesen Ablauf |

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| `COMPLETE` | Zuordnung, Entzüge laufen; bei früher gewechseltem Stand nicht erreichbar (F-475) |
| `STATES_MISSING` | Nachweis, neuer Vergleich oder `EVIDENCE_LOST`: geht auf |
| `EVIDENCE_LOST`, `RECORD_LOST` | Zuordnung; Exposition endet mit zwei Personen, für neue Entzüge mit der Freigabe: geht auf, Reste F-476 bis F-478 |
| `MARK_UNDETERMINED` | Zuordnung; die Bindung wartet bis zur Freigabe, die jetzt möglich ist: geht auf |
| Bindung in `PROPOSED`, nie freigegeben | Unbestimmt; Zuordnung, dann erste Freigabe mit `NO_HIDDEN_OBJECTS`: geht auf |
| Bindung in `BLOCKED` | Trägt ein Kennzeichen und wird verglichen; Entzüge ruhen wegen der Sperre, nicht wegen des Vergleichs |
| Einzelne Zuordnungen fehlen in der Liste | Zulässig: Nach dem Restore gibt es keinen übernommenen Stand, gegen den die Liste vollständig sein müsste |
| Eine Bindung der Adapterinstanz ist noch nicht zugeordnet | Freigaben der übrigen warten auf dieselbe `accessId`; das endet mit dem Vergleich: geht auf |
| Zweiter Restore, Nachweis fehlt weiter | Neuer Vergleich findet den Stand über die Aufzeichnung; nach `RECORD_LOST` nicht, F-476 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-475 | MEDIUM | **Fehler, neu.** `COMPLETE` verlangt, dass der Logeintrag **jeden** Stand der Aufzeichnung nennt, und die Aufzeichnung nennt jede Freigabe der Bindung. Die BLF hält aber nur den zuletzt freigegebenen Stand der Sicherung fest, die eines schon bestehenden Kennzeichens und davon aus erreichbare **spätere**. Fall: Die Bindung lief erst mit D0, dann mit D1; die Sicherung enthält D1. Der Logeintrag nennt D1, D0 steht nur in der Aufzeichnung. Der Vergleich ergibt `STATES_MISSING`, und der vorhandene Nachweis D0 nach D1 ändert daran nichts, weil er keinen früheren Stand hinzufügt. `COMPLETE` ist nie erreichbar. Entweder ruhen die Entzüge, oder die Person weicht auf `EVIDENCE_LOST` aus, und PAM führt jeden Entzug der Bindung als Exposition. Das trifft jede Bindung, deren Adapterversion oder Konfiguration je gewechselt hat. open-iam vergleicht nur die seit der Sicherung freigegebenen (`ff26840c0`, `docs/user/betrieb-restore.md`). | `LH-FA-17`, `LH-FA-10`; `open-iam:SPEC-675` Nr. 3 b) | `spec/specification.md` · „`COMPLETE` heißt, der Logeintrag nennt jeden Stand der Aufzeichnung“ (Z. 2149); `spec/specification.md` · „Diese nennt je Freigabe Bindung, Adapterkennung“ (Z. 1029) | Nur Stände vergleichen, die nach dem Zeitpunkt der Sicherung freigegeben wurden, dazu offene aus einem früheren Restore (F-476). Frühere sind durch den Nachweis bei ihrer Ablösung gedeckt. Ist der Zeitpunkt der Sicherung unbekannt, zählt die Freigabe des Stands, den die Sicherung als geltend führt | Vergleichsmenge zu groß |
| F-476 | MEDIUM | **Fehler, neu.** Nach `EVIDENCE_LOST` oder `RECORD_LOST` führt PAM auch neue Entzüge als Exposition, bis `NO_HIDDEN_OBJECTS` freigegeben ist. Das Ergebnis hängt an `bindingId` und `restoreId` und geht deshalb in zwei Fällen verloren. (a) **Nachfolge:** Die neue Bindung übernimmt `restoreMark` und offene Expositionen, hat aber keinen Vergleich. Ein Entzug nach dem Übergang gilt mit der Bestätigung der BLF als erledigt, obwohl das verborgene Objekt noch bestehen kann. (b) **Weiterer Restore:** Ein früherer Vergleich zählt nicht. Fehlte die Aufzeichnung beim ersten und wurde sie danach neu begonnen, ergibt der zweite `COMPLETE`, und die Ungewissheit ist vergessen. | `LH-FA-10`, `LH-FA-17`; `SPEC-006`, `SPEC-052` | `spec/specification.md` · „Für neue Entzüge endet das mit einem freigegebenen Antrag, der `NO_HIDDEN_OBJECTS` bestätigt“ (Z. 1036); `spec/specification.md` · „einer zu einem früheren Restore zählt nicht“ (Z. 2148); `spec/specification.md` · „Bei einer Nachfolge übernimmt die neue Bindung `restoreMark` der alten“ (Z. 1760) | Ein eigenes Kennzeichen an `PamBinding` führen, etwa `hiddenObjectsPossible`: gesetzt mit `EVIDENCE_LOST` und `RECORD_LOST`, bei einer Nachfolge übernommen, von einem weiteren Restore nicht beendet. Es endet mit einem freigegebenen Antrag, der `NO_HIDDEN_OBJECTS` oder `INVENTORY_CLEARED` bestätigt | Wirkung geht verloren |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-477 | LOW | **Fehler.** `STATES_COVERED` verlangt Nachweise für jeden Stand, den **die BLF** festhält. Nach `EVIDENCE_LOST` oder `RECORD_LOST` fehlt dort gerade der unbekannte. Fall: Die Personen bestätigen beim Wechsel der Konfiguration `STATES_COVERED`; jede Angabe stimmt, das Objekt unter dem fehlenden Stand bleibt aber ungenannt. | `LH-FA-17`; `SPEC-034` | `spec/specification.md` · „`STATES_COVERED`: Für jeden Stand, den die BLF nach dem Restore festhält“ (Z. 1946); `spec/specification.md` · „bestätigt der Antrag `INVENTORY_CLEARED` oder `STATES_COVERED`“ (Z. 1084) | Nach diesen beiden Ergebnissen `STATES_COVERED` ausschließen, bis `NO_HIDDEN_OBJECTS` oder `INVENTORY_CLEARED` bestätigt ist | Ausweg deckt den Fall nicht |
| F-478 | LOW | **Fehler, geringe Wirkung.** Für schon bestätigte Entzüge ist nicht jeder Verlauf eindeutig. (a) Zu früh zugeordnet, dann `RECORD_LOST`: Der letzte Punkt nennt nur einen „fehlenden Stand“, und den zeigt dieses Ergebnis nicht. (b) `EVIDENCE_LOST`, der Nachweis findet sich später, der neue Vergleich ergibt `COMPLETE`: Weil der jüngste gilt, könnte PAM die inzwischen bestätigten Entzüge aus der Exposition nehmen. Das Nachliefern öffnet sie in der BLF aber nicht wieder. | `LH-FA-10`; `SPEC-052` | `spec/specification.md` · „Zeigt ein Vergleich einen fehlenden Stand, führt PAM jeden Entzug der BLF an dieser Bindung“ (Z. 1047); `spec/specification.md` · „Es gilt der jüngste mit der `restoreId` des letzten Restores“ (Z. 2147) | (a) `RECORD_LOST` dort ergänzen. (b) Sagen, dass ein späterer Vergleich keine Exposition beendet, sondern nur für Entzüge gilt, die danach bestätigt werden | Umfang nicht eindeutig |
| F-479 | LOW | **Fehler, geringe Wirkung.** Nr. 5 verlangt, dass „ein Vergleich festgehalten“ ist. Dem genügt auch `STATES_MISSING`. Fall: Der Nachweis ist nachgeliefert, der neue Vergleich steht aus, die Restore-Sperre wird freigegeben. Zeigt der Vergleich danach einen weiteren fehlenden Stand, lässt er sich nicht mehr ergänzen. | `LH-FA-17`; `SPEC-052` | `spec/specification.md` · „ein Vergleich festgehalten und jeder vorhandene Nachweis nachgeliefert“ (Z. 1093) | Verlangen, dass der geltende Vergleich jeder dieser Bindungen ein anderes Ergebnis als `STATES_MISSING` hat | Vorbedingung zu weit |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-480 | INFO | **Ergänzung.** Drei Angaben für den Betreiber fehlen. (a) Eine zu früh übernommene Zuordnung entfernt er mit ihrer Kennung in `removedBindingIds`; lässt er sie nur weg, weist die BLF die ganze Liste mit `OPERATOR_BINDING_INVALID` ab (`open-iam:SPEC-357` Nr. 2). (b) Vor einem erneuten Start mit der Angabe prüft er die Audit-Kette mit der letzten bekannten Nummer, weil der Start einen gelöschten Prüfpunkt erneut signiert (`ff26840c0`, `docs/user/betrieb-restore.md`). (c) „Beim Restore bestand“ meint die Bindungen der Sicherung; eine danach angelegte ist verloren und hat keinen Logeintrag. Welche es sind, weiß er vor dem ersten Start oft nicht; er kann alle Zuordnungen für `pam` zurückhalten und die übrigen danach sofort übergeben. | `LH-FA-17` | `spec/specification.md` · „und der Betreiber entfernt die Zuordnung, bis verglichen“ (Z. 1046); `spec/specification.md` · „auch nach Starts ohne sie, und entfernt sie danach wieder“ (Z. 1017); `spec/specification.md` · „die beim Restore bestand und nicht stillgelegt war“ (Z. 1022) | Handlung des Betreibers |

## Fragen an den User

1. **Niemand ohne Begünstigung verfügbar:** Ist jede berechtigte Person durch einen Zugang an der Bindung begünstigt,
   kann niemand vergleichen. Dann wird nicht zugeordnet, die Entzüge der BLF an dieser Bindung ruhen, und die
   Restore-Sperre des Mandanten bleibt bestehen. Soll das so bleiben, oder darf in diesem Fall wie bei fehlender
   Aufzeichnung zugeordnet werden, mit allen Entzügen als verbleibender Exposition? Mein Vorschlag ist das zweite, weil
   die Entzüge dann laufen und nichts zu früh als erledigt gilt.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Entscheidungen des Users | Weg B und die nicht begünstigte Person sind umgesetzt |
| Weiterführen als Exposition | Gilt ausdrücklich auch nach der Bestätigung durch die BLF; `EXPOSURE_END` passt für das Ende |
| `BINDING_VIOLATION` und Freigabe | Kein gegenseitiges Warten mehr |
| `ARC-010` | Nennt die erneute Angabe und die Zuordnung nach dem Vergleich |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle; Zeilen über 120 Zeichen nur in Tabellen und Code |

## Nicht geprüft

- Alles, was seit dem vorigen Report unverändert ist, außer wo eine Korrektur darauf wirkt.
- Die übrigen Änderungen in `ff26840c0`; übernommen bleibt `b883ad207`.
- Die Umsetzung; es gibt noch keinen Code.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 2 |
| LOW | 3 |
| INFO | 1 |

## Verdikt

Die Sackgasse aus F-467 ist beseitigt. Vor dem Commit sind F-475 und F-476 zu beheben; F-475 trifft jede Bindung, deren
Stand je gewechselt hat. F-477 bis F-479 sind je ein Satz und sollten mitgehen. F-480 kann entfallen.
