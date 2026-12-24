# Review-Report: Abschluss zu vermittelten Sitzungen vor dem Merge — 2026-12-24

**Review-Art:** Spezifikation und Merge-Bereitschaft — Nachprüfung der Korrekturen zu F-671 bis F-673 und des Zweigs
`sitzungen-entwurf` gegen `main`.

**Gegenstand:** `git diff main...HEAD`, `98b0f63` bis `d9e6175`, Arbeitsbaum zu Beginn sauber.

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `e5e194bf8ed35f7300f7050e8812e7f7f3d366afa3e5f7555e198ba04d5b800a` |
| `spec/architecture.md` | `ee0d4e953658cce5f0b2d88539d6b75a15fdbb5ef25f6273fa57162a01d1adbd` |
| `spec/specification.md` | `8fb9e49bf6d7328496aab6b8b85103dc38ae496b69d35ba2b2d5ef07fdde9753` |

ADR und Architektur sind gegenüber der Schlussprüfung unverändert.

**Vertrag:** open-iam `061dc64fe`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Die vier Reports zu Sitzungen vom 2026-12-24 und der Prüfauftrag; `AGENTS.md`
- Aus der Spezifikation „Fehlende Sitzung“, „Beobachtung fällt aus“, „Alleiniger Weg“, `SPEC-039`, `SPEC-053`,
  `SPEC-065`, `SPEC-067` und `SPEC-068`
- Commit-Messages des Zweigs, Status und Index der ADR
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-671 | behoben | Ohne Feststellungen wieder `ACTIVE` oder `TERMINATING`; der Satz zur Rückkehr gilt nur noch nach festgestelltem Ende |
| F-672 | behoben | `undetermined` steht je Sitzung und trennt „nicht feststellbar“ von „Ressource selbst“ |
| F-673 | behoben | `DistinctAccount` nennt Bindung, Ressource und Namen; `SPEC-053` verweist auf `SPEC-065` |

## Die Fragen des Auftrags

- **`MISSING` ohne `sessionId`:** Passt. PAM findet die Sitzung über ihre `operationId` wieder und übernimmt dann die
  gemeldete `sessionId`. War der Grant inzwischen beendet, ist sie `TERMINATING`.
- **`SPEC-039`:** Passt. Nach zwei Feststellungen gilt `REFUTED`, und PAM beendet die Sitzung; ohne sie bleibt eine
  berechtigte Sitzung bestehen. Ein Randfall steht in F-674.

## Bereitschaft für den Merge

| Prüfung | Ergebnis |
|---|---|
| HIGH aus den vier Reports | keine vergeben |
| MEDIUM aus den vier Reports | alle zehn behoben: F-636 bis F-641, F-651 bis F-653, F-664 |
| LOW aus den vier Reports | alle behoben |
| Basis | `main` steht auf der Abzweigung `98b0f63`; kein Konflikt möglich |
| Umfang | Spezifikation, Architektur, ADR und vier Reports; nichts Fremdes |
| Commit-Messages | Alle drei nennen `LH-*` oder ADR, keine nennt `SPEC-*` oder `ARC-*` |
| ADR Nr. 1 | weiter `Proposed`, auch im Index |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

Keine.

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-674 | INFO | **Ergänzung.** Zwei Einzelheiten zu `MISSING`. (a) Stellen zwei Personen das Ende einer Sitzung ohne `sessionId` fest, ist sie `ENDED` und hat weiter keine; `SPEC-067` erlaubt das Fehlen nur im Zustand `MISSING`. (b) Wird die Sitzung nach nur einer Feststellung wieder sichtbar, sollte auch diese eine `REFUTED` sein, damit sie bei einem späteren `MISSING` nicht mitzählt; `SPEC-039` spricht nur von beiden. | `SPEC-039`, `SPEC-067` | `spec/specification.md` · „`sessionId` fehlt nur bei einer Sitzung `MISSING`“ (Z. 3342); `spec/specification.md` · „`REFUTED` setzt PAM an beiden“ (Z. 2752) | Randfall |

## Fragen an den User

Keine.

## Nicht geprüft

- Stellen, die seit der Schlussprüfung unverändert sind; ein Build; Stände von open-iam nach `061dc64fe`.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 0 |
| INFO | 1 |

## Verdikt

Bereit für den Merge nach `main`. F-674 ist freigestellt und hält den Merge nicht auf.
