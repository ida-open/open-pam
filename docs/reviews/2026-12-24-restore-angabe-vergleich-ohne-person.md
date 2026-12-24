# Review-Report: Vergleich nach einem Restore ohne vergleichende Person — 2026-12-24

**Review-Art:** Plan — Prüfung der Regel für den Fall, dass niemand vergleichen darf, und der Korrekturen zu F-492 und
F-493, gegen das Lastenheft, die Hard Rules, die übrigen Stellen der Spezifikation und die Entscheidung des Users.

**Gegenstand** (Zweig `restore-angabe`, Basis `70c4bd5`; die Korrekturen zu F-492 und F-493 stehen in `bb71ab2`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `f721dcde93f991b64eba65926a20d77fd8225fd8b783075aabf91586f42b142b` (uncommittet) |
| `spec/architecture.md` | `f2749afa37d3d22228a798b8e3358df4d057f5e8411ecbe16c33369cb43c68d2` (unverändert) |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-restore-angabe-schlusspruefung`
- Die Entscheidung des Users, wie der Auftrag sie nennt: Es wird trotzdem zugeordnet, die Entzüge bleiben Exposition,
  die Restore-Sperre bleibt, bis eine nicht begünstigte Person verglichen hat
- open-iam `b883ad207`, `SPEC-675` Nr. 3 b); `spec/lastenheft.md`, `LH-FA-10` und `LH-FA-17`; `AGENTS.md`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-492 | behoben | Ausschluss gilt nach `MARK_UNDETERMINED` in Nr. 4 und `SPEC-034`, auch über Nachfolgen; `NO_HIDDEN_OBJECTS` bleibt zulässig |
| F-493 | behoben | `restoredHidden`, „Zu früh zugeordnet“ und das gemeinte Kennzeichen stehen da |

## Nachgeholter Vergleich nach `NO_COMPARER`

Vorher steht `hiddenObjectsPossible`, und jeder Entzug seit dem ersten Start mit der Angabe ist Exposition.

| Ergebnis | `hiddenObjectsPossible` | Weiter |
|---|---|---|
| `COMPLETE` | Endet, wenn es zu diesem Restore gehört; ältere Expositionen bleiben | Freigabe möglich: geht auf |
| `STATES_MISSING` | Bleibt, neue Entzüge bleiben Exposition | Nachweis, erneuter Start, neuer Vergleich; die Zuordnung bleibt: geht auf |
| `EVIDENCE_LOST`, `RECORD_LOST` | Bleibt | Endet mit dem Antrag: geht auf |
| `MARK_UNDETERMINED` | Bleibt | Derselbe Antrag beendet es und das Warten: geht auf |
| Jedes Ergebnis mit `restoredHidden` | Der frühere Wert ersetzt den von `NO_COMPARER`; `COMPLETE` beendet ihn nicht | Endet mit dem Antrag: geht auf |

Der Nachweis lässt sich nachliefern, weil die Restore-Sperre so lange besteht. Eine bestätigte Entfernung bleibt in
jedem dieser Fälle Exposition, bis zwei nicht begünstigte Personen das Fehlen festgestellt haben.

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-494 | MEDIUM | **Fehler; die alte Sackgasse bleibt in einem Fall.** PAM soll `NO_COMPARER` selbst festhalten, auch wenn die Berechtigten nach verlorenen Grants nicht erklären **können,** unbegünstigt zu sein. Das sieht PAM nicht: Eine fehlende Erklärung heißt ebenso, dass noch niemand gehandelt hat. Fall: Der Restore verliert die Grants aller drei Berechtigten, und der äußere Nachweis nennt keine Begünstigten. Nach den Daten von PAM ist niemand begünstigt. Alle drei wissen es besser und vergleichen nicht. PAM schreibt keinen Eintrag, der Betreiber ordnet nicht zu, und die Entzüge ruhen. Genau das sollte die Entscheidung des Users verhindern. Schreibt PAM ihn umgekehrt sofort, wird der Vergleich übersprungen, bevor jemand handeln konnte. | `LH-FA-10`, `LH-FA-17`; `SPEC-039`, `SPEC-052` | `spec/specification.md` · „nach einem Restore ohne Angabe der Begünstigten nicht erklären kann, es nicht zu sein“ (Z. 1065); `spec/specification.md` · „schreibt PAM selbst, wenn keine berechtigte Person vergleichen darf“ (Z. 2193) | Einen feststellbaren Anlass nennen: Jede berechtigte Person ist nach den Daten von PAM oder nach dem äußeren Nachweis begünstigt oder hat selbst erklärt, die Erklärung nicht abgeben zu können. PAM fragt sie dazu und eskaliert, solange eine Antwort fehlt. Siehe Frage 1 | Anlass nicht feststellbar |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-495 | LOW | **Fehler, geringe Wirkung.** `NO_COMPARER` kann einen gültigen Vergleich verdrängen. Es gilt der jüngste Eintrag, und der Text begrenzt das Schreiben nicht auf Bindungen ohne Vergleich. Fall: Die einzige unbegünstigte Person vergleicht mit `COMPLETE` und erhält am nächsten Tag selbst einen Grant. Nun ist jede berechtigte Person begünstigt. Schreibt PAM `NO_COMPARER`, setzt es `hiddenObjectsPossible`, führt alle Entzüge als Exposition, und die Restore-Sperre lässt sich nicht freigeben, obwohl verglichen ist. Unsicher wird dadurch nichts. | `LH-FA-17`; `SPEC-052` | `spec/specification.md` · „der jüngste mit der `restoreId` des letzten Restores“ (Z. 2186); `spec/specification.md` · „schreibt PAM selbst, wenn keine berechtigte Person vergleichen darf“ (Z. 2193) | PAM schreibt `NO_COMPARER` nur, solange es zu diesem Restore keinen Vergleich gibt oder der geltende `STATES_MISSING` ist; dort hilft es, weil sonst nicht zugeordnet wird | Eintrag verdrängt Vergleich |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-496 | INFO | **Ergänzung.** Zwei Bezüge sind unklar. (a) „Bis dahin“ folgt auf „gleich mit welchem Ergebnis“ und liest sich, als genüge jeder nachgeholte Vergleich für die Freigabe. Nach Nr. 5 genügt `STATES_MISSING` nicht. Besser: „Die Restore-Sperre bleibt, bis ein Vergleich vorliegt, der nach Nr. 5 genügt.“ (b) „Zu früh zugeordnet“ stellt auf eine Bindung ohne festgehaltenen Vergleich ab. Dass `NO_COMPARER` dort genügt, sollte dastehen, sonst verlangt PAM vom Betreiber, die eben erlaubte Zuordnung wieder zu entfernen. | `LH-FA-17` | `spec/specification.md` · „Bis dahin bleibt die Restore-Sperre (Nr. 5)“ (Z. 1069); `spec/specification.md` · „Sieht es an einer solchen Bindung ohne festgehaltenen Vergleich eine Zugangskennung“ (Z. 1057) | Bezug unklar |

## Fragen an den User

1. **Verlorene Grants:** PAM kann dann nicht selbst erkennen, dass jede berechtigte Person begünstigt ist. Genügt es,
   wenn jede von ihnen erklärt, nicht vergleichen zu dürfen? Mein Vorschlag ist ja: Eine falsche Erklärung bringt
   keinen Vorteil, weil die Entzüge Exposition bleiben und die Restore-Sperre besteht. Antwortet eine Person nicht,
   eskaliert PAM, und die Zuordnung wartet. Soll sie stattdessen nach einer Frist erfolgen, müsste der User das
   entscheiden.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Entscheidung des Users | Zuordnung, Exposition und bleibende Restore-Sperre sind umgesetzt |
| Niemand ist überhaupt berechtigt | Erfasst: `SPEC-052` stellt darauf ab, dass keine berechtigte Person vergleichen darf |
| `comparedBy` leer | Allein bei `NO_COMPARER`; für `FOUR_EYES_VIOLATION` zählt der nachgeholte Vergleich |
| Weiterer Restore vor dem nachgeholten Vergleich | `hiddenObjectsPossible` bleibt oder wird nach der Aufzeichnung wieder gesetzt |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle; Zeilen über 120 Zeichen nur in Tabellen und Code |

## Nicht geprüft

- Alles, was seit dem vorigen Report unverändert ist, außer wo eine Änderung darauf wirkt.
- Die Umsetzung; es gibt noch keinen Code.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 1 |
| LOW | 1 |
| INFO | 1 |

## Verdikt

Vor dem Commit ist F-494 zu beheben; dafür ist Frage 1 zu klären. F-495 ist ein Halbsatz und sollte mitgehen,
F-496 auch, weil „Bis dahin“ sonst Nr. 5 zu widersprechen scheint. Die schon committeten Korrekturen sind in Ordnung.
