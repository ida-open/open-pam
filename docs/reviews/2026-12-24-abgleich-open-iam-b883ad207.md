# Review-Report: Abgleich mit open-iam b883ad207 — 2026-12-24

**Review-Art:** Plan — Prüfung der Änderungen an Spezifikation und Architektur gegen den Vertrag von open-iam, das
Lastenheft, die Hard Rules und die übrigen Stellen der Spezifikation.

**Gegenstand** (uncommittet, Zweig `blf-abgleich-b883ad207`, Basis `d52d43e`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `ce9d9121856a09ab5b584c5e7bb258945628255ba149de9e4a70e8073d4ba214` |
| `spec/architecture.md` | `12513a7f242817461fa6a50bf8edf0f96c515343c9887bd8531c4d78a1a28f42` |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- open-iam `b883ad207` und `49fccfb8a`, je `spec/specification.md`; vom Lastenheft nur der Unterschied beider Stände
- `spec/lastenheft.md`, `AGENTS.md`
- Die Zustimmung des Users, dass PAMs eigene Aufrufe an den Adapter dieselben Zeitgrenzen bekommen, laut Auftrag
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Vergleich der zitierten Abschnitte

Verglichen ist der ganze Text jedes in `SPEC-017` genannten Abschnitts.

| Abschnitt in open-iam | Unterschied | Bei uns |
|---|---|---|
| `SPEC-095`, `SPEC-202`, `SPEC-357`, `SPEC-443` | keiner | Zitate gelten weiter |
| `SPEC-674` bis `SPEC-677`, `SPEC-679` bis `SPEC-681` | keiner | Zitate gelten weiter |
| `SPEC-164` | Summe beider Zeitgrenzen kleiner als die Lease | Übernommen |
| `SPEC-428` Nr. 1 | `restoredTenants` in `applyRestore` | Übernommen, Nummer stimmt |
| `SPEC-428` Nr. 6 | Später angelegte Mandanten, je `restoreId` einmal, Ende der Angabe | Übernommen bis auf das Ende der Angabe: F-456 |
| `SPEC-446` Nr. 7 e) | `lastRestoreId` nach `position` | Ohne Wirkung auf uns; Geltungsbereich: F-458 |
| `SPEC-678` Nr. 1 | Zeitgrenze, `ConnectorBinding`, `ConnectorTimeouts`, `BindingTimeouts` | Übernommen bis auf F-459 und F-462 |
| `SPEC-682` | `PRV-CT-204` und `PTC-CT-28` neu, `PRV-CT-05` und `PRV-CT-104` ergänzt | `PTC-CT-28` übernommen, übrige betreffen die BLF |

## Aussagen gegen den Vertrag

| Aussage bei uns | Ergebnis |
|---|---|
| Typen, Felder, `TargetSession.timeouts`, `ConnectorBinding` | Stimmt |
| Ein Wert für alle Bindungen, Abweichung je Bindung, auch später angelegte | Stimmt |
| Wert nicht größer als null, Summe gegen die Lease, doppelte Einträge, Codes | Stimmt |
| Änderung erst nach Neustart, kein Eingang in den Prüfwert | Folgt aus der Komposition; stimmt |
| Bei einer Ablösung gilt der Eintrag der Vorgängerin nicht | Stimmt |
| Wiederhergestellte Mandanten nennt die BLF, Sperren in jedem Mandanten | Stimmt |

## Zusammenspiel

| Stelle | Ergebnis |
|---|---|
| `deadline` und `lateEffectBound` (`SPEC-043`) | Kein Widerspruch: `deadline` begrenzt das Senden, die Zeitgrenze das Warten auf Antwort |
| `check`, `identify`, Vorschauabfrage beim Ablauf | Stimmt mit `SPEC-043`, `SPEC-036` und `SPEC-002` überein |
| `change` beim Ablauf | F-459 |
| Umgebungsabfrage | F-461 |
| Start mit abgewiesenem Adapter | F-460 |
| Restore in später angelegtem Mandanten | Sperre entsteht und endet: geht auf; Personen: F-457; Antrag: F-458 |
| Credential-Wechsel nach dem Restore | Auf wiederhergestellte Mandanten begrenzt: geht auf |
| Nachfolge | Werte vorher unter der neuen `bindingId`, Neustart, Meldung bei Abweichung: geht auf |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-456 | LOW | **Fehler: Text und Vertrag widersprechen sich, die Änderung fehlt bei uns.** open-iam sagt jetzt: Der Betreiber entfernt die Restore-Angabe, sobald jede Instanz `READY` ist und kein Prüfpunkt mehr aussteht; einen ausstehenden Prüfpunkt holt nur eine Instanz mit dieser Angabe nach (`open-iam:SPEC-428` Nr. 6, `open-iam:SPEC-222` Nr. 5 g)). Unser Text verlangt die Angabe bis zur Freigabe der Restore-Sperre. Beide Enden fallen auseinander. Fall 1: Der Betreiber folgt open-iam und entfernt sie nach dem ersten Start; nachgelieferte Nachweise `PTC-CT-08` zählen dann nicht mehr. Fall 2: Er folgt uns und entfernt sie mit der Freigabe, während der Signaturschlüssel noch fehlt; der Prüfpunkt bleibt aus, und die Lücke im Audit ist dauerhaft nicht belegt. | `LH-FA-17`; `open-iam:SPEC-428` Nr. 6 | `spec/specification.md` · „Jeder Start bis zur Freigabe der Restore-Sperre (Nr. 5) gibt denselben Restore mit derselben `restoreId` an“ (Z. 1006) | „bis die Restore-Sperre jedes Mandanten freigegeben ist und kein Prüfpunkt der BLF mehr aussteht“, mit Verweis auf `open-iam:SPEC-428` Nr. 6. Der Widerspruch besteht auch innerhalb von open-iam (dort `SPEC-675` Nr. 3 b)); ihn anzusprechen entscheidet der User | Vertragsänderung nicht übernommen |
| F-457 | LOW | **Fehler im Wortlaut.** Für einen später angelegten Mandanten bleibt „nur die Freigabe nach Nr. 5“. Nr. 5 setzt aber voraus, dass Personen abgeglichen haben und danach „eine andere“ freigibt. Dort hat niemand abgeglichen; unklar ist, ob eine Person genügt oder zwei nötig sind. Offen bleibt auch, was in Nr. 5 dort noch zu prüfen ist, denn „belegte Bindungen“ und die Prüfung der Bindungen ohne BLF-Anteil gehören zum Abgleich. Bis zur Freigabe sind Erweiterungen in diesem Mandanten gesperrt. | `LH-FA-17` | `spec/specification.md` · „und es bleibt nur die Freigabe nach Nr. 5“ (Z. 999); `spec/specification.md` · „Ist alles entschieden, gibt eine andere Person frei“ (Z. 1050) | Für diesen Mandanten eigens sagen, wer freigibt und dass jede Bindung als belegt gilt. Die Zahl der Personen ist eine Frage an den User | Verweis passt nicht |
| F-458 | LOW | **Fehler im Wortlaut.** `restoreId` am Freigabeantrag ist „die des letzten angegebenen Restores“. Die BLF führt sie je Mandant (`lastRestoreId`, dort nur mit `AUDIT_RESTORE`, also nicht für später angelegte Mandanten). Fall: Der Betreiber reicht die Angabe erst beim zweiten Start nach. Ein inzwischen angelegter Mandant hat einen offenen Antrag mit leerer `restoreId`. Wörtlich weicht sie jetzt ab, und der Antrag ist hinfällig, obwohl der neue Absatz das ausschließt. | `LH-FA-17`; `SPEC-034`, `open-iam:SPEC-446` Nr. 7 e) | `spec/specification.md` · „`restoreId` ist die des letzten angegebenen Restores beim Stellen“ (Z. 1906); `spec/specification.md` · „Allein bei ihnen macht PAM Anträge hinfällig“ (Z. 996) | „des letzten für den Mandanten erfassten Restores (`lastRestoreId`)“ | Geltungsbereich fehlt |
| F-459 | LOW | **Fehler, geringe Wirkung.** Beim Ablauf fehlen zwei Regeln von open-iam. (a) Steht der Ausgang mit dem empfangenen Teil fest, gilt er; das Ablaufen beim Freigeben einer Sperre oder Verwerfen eines Entwurfs ändert ihn nicht. Unser Text macht jeden gesendeten Aufruf zu `UNKNOWN`. Fall: Das Ziel bestätigt `change` und verstummt danach. Nach `PTC-CT-28` (e) gilt der festgestellte Ausgang, nach unserem Text `UNKNOWN`; das Testkit soll aber „dieselben Fälle“ prüfen. (b) Die Grenzen gelten je Zielaufruf, nicht je Aufruf des Adapters. Ein `change` mit mehreren Zielaufrufen darf länger dauern; das steht nicht da. | `LH-FA-12`; `open-iam:SPEC-678` Nr. 1, `open-iam:SPEC-682` Nr. 2 | `spec/specification.md` · „ist ein schreibender Aufruf `UNKNOWN`, sobald etwas davon gesendet sein kann, sonst `NOT_SENT`“ (Z. 1629); `spec/specification.md` · „`request` den Aufruf danach“ (Z. 1620) | „Steht der Ausgang mit dem empfangenen Teil fest, gilt er; sonst …“ und „je Aufruf an das Ziel“ ergänzen | Regel unvollständig übernommen |
| F-460 | LOW | **Fehler: zwei Aussagen zum Start.** „sonst startet die Anwendung nicht“ gilt für jeden Wert. Ein in Schritt 2 abgewiesener Adapter wird aber gar nicht an die BLF weitergegeben, sie prüft seine Werte also nicht; PAM prüft nach dem Text nur Adapter ohne Connector. Fall: Ein abgewiesener Adapter trägt `request` gleich null. Die Installation startet, wie Schritt 2 es verlangt. Nach der Behebung scheitert der nächste Start an einem Wert, den niemand gemeldet hat. | `LH-FA-18` | `spec/specification.md` · „Für einen Adapter ohne Connector prüft PAM dasselbe mit denselben Codes“ (Z. 1634); `spec/specification.md` · „Ein abgewiesener Adapter wird nicht eingebunden; die Installation startet“ (Z. 461) | Sagen, dass PAM die Werte eines abgewiesenen Adapters prüft und einen Fehler nur meldet, der Start aber gelingt | Lücke zwischen zwei Regeln |
| F-461 | LOW | **Fehler, geringe Wirkung.** Die Umgebungsabfrage erhält immer die allgemeinen Werte des Adapters. Fall: Ein einzelnes langsames Ziel braucht 60 s, `timeouts` nennt 30 s, der Betreiber trägt für die Bindung 90 s ein. Die Abfrage an diesem Ziel läuft trotzdem nach 30 s ab, das Ergebnis ist `UNREADABLE`, und die Bindung wird nie freigegeben. Ausweg ist nur, die allgemeinen Werte für alle zu erhöhen; der Eintrag je Bindung hilft gerade dort nicht, wofür er gedacht ist. | `LH-FA-18`; `SPEC-002` | `spec/specification.md` · „Die Umgebungsabfrage gilt der Adapterinstanz, nicht einer Bindung, und erhält `timeouts`“ (Z. 1628) | Die größten Werte der nicht stillgelegten Bindungen der Adapterinstanz verwenden, ohne eine solche `timeouts`; bei der Prüfung vor einer Freigabe die Werte dieser Bindung | Eintrag wirkt nicht überall |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-462 | INFO | **Ergänzung.** open-iam nennt eine Folge, die unsere Exposition betrifft: Hält ein Connector die Zeitgrenze nicht ein, bricht die Bibliothek ihn nicht ab, und bis zum Ablauf der Lease wartet jeder jüngere Auftrag der Ressource, auch ein Entzug. Für PAMs eigene Aufrufe steht ebenfalls nicht da, was geschieht, wenn der Adapter gar nicht zurückkehrt. | `LH-FA-10`; `open-iam:SPEC-678` Nr. 1 | `spec/specification.md` · „Kein Adapter baut einen Wert fest ein oder merkt sich einen aus einem früheren Aufruf“ (Z. 1626) | Folge nicht genannt |
| F-463 | INFO | **Ergänzung, nicht Teil der Spezifikation von open-iam.** Das Lastenheft 0.130.0 in `b883ad207` regelt erstmals SSH zu Zielsystemen (`LH-FA-15` e)): vorab hinterlegter Schlüssel der Gegenstelle, nie von selbst übernommen, Passwort-Anmeldung nur als Abweichung. Unsere Spezifikation nennt SSH nicht. Für Adapter zu Linux-Zielen wird das wichtig, sobald open-iam den Vertrag dazu festlegt. | `LH-FA-18`; open-iam `LH-FA-15` e) | `spec/specification.md` · „Der Stand ist der open-iam-Commit, gegen den diese Spezifikation geschrieben ist“ (Z. 2340) | Vormerkung |

## Fragen an den User

1. **Freigabe in einem erst nach dem Restore angelegten Mandanten (F-457):** Genügt dort eine berechtigte Person, oder
   sollen es zwei sein? Es gibt nichts abzugleichen; die Sperre entsteht nur, weil sie in jedem Mandanten entsteht. Der
   Text legt das heute nicht fest.

Sonst trifft der Text keine Personenentscheidung, die der User nicht getroffen hat.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Umfang gegenüber `spec/lastenheft.md` | Die Änderung erweitert es nicht |
| `spec/architecture.md` | Zeile zu `ARC-010` stimmt, kein Verweis auf ADR, Slice oder Welle |
| Reste der früheren Regel „Zeitgrenze ist eine Einstellung“ | Keine gefunden |
| Hard Rules in `spec/` | Zeilen über 120 Zeichen nur in Tabellen und Code |

## Nicht geprüft

- Der neuere HEAD von open-iam; er war nicht Teil des Auftrags.
- Abschnitte von open-iam, die unsere Spezifikation nicht zitiert, außer `SPEC-119` Nr. 3 und `SPEC-222` Nr. 5.
- Die Umsetzung; es gibt noch keinen Code.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 6 |
| INFO | 2 |

## Verdikt

Der Abgleich trifft den Vertrag. Kein Finding steht dem Commit entgegen. F-456 sollte vorher mit, weil dort eine
Änderung von open-iam fehlt; F-457 braucht eine Antwort des Users. Die übrigen LOW-Findings sind je ein bis zwei
Sätze.
