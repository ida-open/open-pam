# ADR-Index — Open PAM

> **Derivativ:** Quelle der Wahrheit sind die ADR-Dateien; dieser Index ist
> eine Bequemlichkeits-Sicht — bei jeder neuen ADR und bei jeder Statusänderung
> mitziehen.

| ID | Titel | Status | Bezug |
|---|---|---|---|
| [0001](0001-modulschnitt.md) | Modulschnitt mit eigener Provisionierungsanbindung | Proposed | `LH-QA-06`, `LH-FA-01`, `LH-FA-02`, `LH-FA-03`, `LH-FA-04`, `LH-FA-05`, `LH-FA-06`, `LH-FA-07`, `LH-FA-08`, `LH-FA-09`, `LH-FA-10`, `LH-FA-11`, `LH-FA-12`, `LH-FA-14`, `LH-FA-15`, `LH-FA-16`, `LH-FA-17`, `LH-FA-18`, `LH-FA-19`, `LH-QA-05`, `LH-QA-07`, `LH-QA-08`, `LH-QA-09`, `LH-QA-10`, `LH-RB-01`, `LH-RB-02` |

## Konventionen

- ADRs sind nach `Accepted` **immutable** (siehe Baseline-Regelwerk `modul-04-adrs.md`).
- Schärfungen entstehen als neue ADR mit `Supersedes`.
- Bei `Accepted`: diesen Index aktualisieren (Status).
- Jede ADR deklariert im `**Schärft:**`-Feld *aufwärts*, welche Spec-Stelle
  sie verbindlich macht (Baseline-Regelwerk `grundlagen-referenz-richtung.md` §Referenz-Richtung (SDP)) —
  als Kennung (`SPEC-*`, `ARC-*`, `LH-FA-*.<Buchstabe>`), ersatzweise als
  Abschnitt, wo die Sektion keine Kennungen vergibt.
  Prozess-ADRs ohne Spec-Stratum tragen `—`; die ADR eines Gates, dessen
  Werkzeug festlegt, was es prüft, schärft dessen Spec-Stelle.
