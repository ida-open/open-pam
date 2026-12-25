# Review-Report: Gegenlesen zu Komposition und Gesamtstatus — 2026-12-25

**Review-Art:** Plan und Spezifikation — Gegenlesen des Entwurfs zu LH-FA-19 nach der Bearbeitung von F-948 bis F-951.
Vorgänger: [Nachprüfung](2026-12-25-komposition-entwurf-nachpruefung.md).

**Gegenstand** (Zweig `komposition-entwurf`, Basis `ed443cd`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `68c0054d0294e867dc0a55b17e406e6090ebd1c41399bc93dfc735f6df745215` |
| `docs/plan/adr/README.md` | `0f0a29f1acf984d949cf6f03f6df53866e94ddd0d384e15bde1d8a0c082d1e0d` |
| `spec/architecture.md` | `ce01479b85303dbc0ade7e6359ec9227db3e3d8df0df96a5b40a4885e5867776` |
| `spec/specification.md` | `5b7ec54b9f91402f59ea4cc68967eb796783c480c10a0f1518c3407aa49d4dbb` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich. Architektur und ADR sind seit der Nachprüfung unverändert.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag und der Report der Nachprüfung
- Aus der Spezifikation allein die genannten Stellen: LH-FA-10.a, „Ende während einer Rücknahme“; LH-FA-19.a,
  „Laufend prüfen“ und „Abmelden vor dem Ende“ bis „Nachfolge, Neustart, Restore“; `SPEC-101` und `SPEC-131`; dazu die
  Regeln zum Feststellen in `SPEC-039` und LH-FA-18.a
- Laut Auftrag hat der User die Fragen zu F-925, F-932 und F-947 im Sinn der Empfehlungen entschieden.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt.

---

## Stand F-948 bis F-951

| ID | Stand | Hinweis |
|---|---|---|
| F-948 | behoben | Belege von vor dem neuen Versuch zählen nicht; neu Bereitgestelltes bekommt eine eigene Maßnahme |
| F-949 | im Kern behoben | Rücknahme verdeckt den neuen Versuch nicht mehr; alte Bedarfe: F-952 |
| F-950 | im Kern behoben | Frist und weiteres Abfragen gehen auf; ungeklärtes Anmelden: F-953 |
| F-951 | behoben | Auch für einen Notfall ohne Warten richtig, denn dort löst „Wegfall“ kein `onLost` aus |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

Beide sind Fehler.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-952 | LOW | **Fehler.** Ein alter, abgemeldeter Bedarf kann `READY` weiter verhindern. Er bleibt in `prerequisites` stehen, bis sein Ende belegt ist, und `unknown` nennt jede Voraussetzung mit unbekanntem Stand. Fall: Nach einer Ablehnung stößt eine Person einen neuen Versuch an. Der neue Bedarf ist bestätigt, der Zugang nutzbar. Zum alten antwortet die Quelle mit `UNKNOWN`. Der Gesamtstatus zeigt `PARTIAL`, bis zwei Personen das Ende feststellen. | `LH-FA-19`: vollständig bereit; F-949 | `spec/specification.md` · „abgemeldete bleiben bis zum Beleg ihres Endes stehen“ (Z. 5383); „Unbekanntes verhindert `READY` und `WITHDRAWN`“ (Z. 3500) | „Für `READY` zählt je Voraussetzung allein der Bedarf des laufenden Versuchs; ein abgemeldeter steht in `openWithdrawal`.“ Für `WITHDRAWN` zählen weiter alle | Status |
| F-953 | LOW | **Fehler.** Blieb das Anmelden ohne Antwort, ist offen, ob zwei Personen das Ende feststellen dürfen. Nach `SPEC-039` nimmt PAM bei einem ungeklärten Aufruf keine Feststellung an; Auswege nennt LH-FA-18.a nur für die BLF und den Weg `PAM`. Fall: `require` endet mit einer Zeitüberschreitung, danach wird die Quelle ausgebaut. PAM kann den Aufruf nie klären, weist die Feststellung ab, und der Zugang bleibt für immer „Entzug ausstehend“. | Entscheidung 6 und die Entscheidung zu F-947 | `spec/specification.md` · „Kann die Quelle das Ende auf Dauer nicht belegen“ (Z. 3482); „Bei ungeklärtem Aufruf“ in `SPEC-039` | Im letzten Punkt von „Ende“ ergänzen: „Ein ungeklärtes `require` oder `release` hindert das nicht.“ Den Schutz gibt hier das Abfragen danach, das die Maßnahme wieder öffnet; in `SPEC-039` darauf verweisen | Feststellen |

## Findings — INFO

Keine.

## Fragen an den User

Keine.

## Nicht geprüft

- Alles außerhalb der genannten Stellen; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 0 | 0 | 0 |
| MEDIUM | 0 | 0 | 0 |
| LOW | 2 | 2 | 0 |
| INFO | 0 | – | – |

## Verdikt

F-948 und F-951 sind behoben, F-949 und F-950 im Kern. Dem Merge steht kein HIGH- oder MEDIUM-Finding entgegen. F-952
und F-953 lassen sich mit je einem Satz beheben; eine weitere Prüfung ist danach nicht nötig.
