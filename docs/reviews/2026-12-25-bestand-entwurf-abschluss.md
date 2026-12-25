# Review-Report: Abschluss zu effektiven Rechten und Bestandsaufnahme — 2026-12-25

**Review-Art:** Plan und Spezifikation — Bearbeitung von F-921 bis F-924 aus
[2026-12-25-bestand-entwurf-gegenlesen.md](2026-12-25-bestand-entwurf-gegenlesen.md) in der Spezifikation.

**Gegenstand** (Zweig `bestand-entwurf`, Commit `afa91c0`, Arbeitsbaum ohne Änderungen):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `2a19c21a23b351aae525347c07465cc227bd16ad1e2bf58d0b62e726f5397cf2` |
| `docs/plan/adr/README.md` | `0f0a29f1acf984d949cf6f03f6df53866e94ddd0d384e15bde1d8a0c082d1e0d` |
| `spec/architecture.md` | `f33c6d902c114b9d71feef63af739f2f55e4b5fc4cad25f063f2f542dabaeb4d` |
| `spec/specification.md` | `68ba8c28de89b477e5c690c84cba9b9c43782c2527333e1771d7d57b5e4a56c0` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

**Eingangs-Kontext:**

- Der Prüfauftrag und der Report des Gegenlesens
- `SPEC-001` (`stableAccountKeys`), `SPEC-034` (`ApprovalRequest`, `succession`), `SPEC-116`, `SPEC-122` und LH-FA-05.a,
  „Nachfolge einer Bindung“; dazu aus dem Gegenlesen LH-FA-18.a, Schritt 6, LH-FA-18.b und LH-FA-17.a
- Nach Angabe des Auftrags hat der User die drei Fragen im Sinn der Empfehlungen entschieden, Frage 1 in der geänderten
  Fassung.

---

## Stand F-921 bis F-924

| ID | Stand | Hinweis |
|---|---|---|
| F-921 | behoben | Ein festgehaltenes Konto bleibt ohne das alte Profil abfragbar; an der neuen Bindung zählt die Angabe wie sonst |
| F-922 | behoben | Beide Felder stehen im Antrag, und der Übergang nutzt allein sie |
| F-923 | behoben | Gemeint ist die Klasse des Teils; der eigene Wortlaut ist eindeutig und auf der sicheren Seite |
| F-924 | behoben | `SET` ersetzt Teile und Prüfwert und bestätigt nichts |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| Zuordnung ändert sich zwischen Entscheidung und nachgeholtem Übergang | Geht auf: Der Übergang nutzt die alten Angaben; das nächste Lesen beendet den Grant, und der Entzug trifft das richtige Konto |
| Neue Version nennt die Klasse nicht in `stableAccountKeys` | Geht auf: Der Grant endet mit dem Übergang, und die freigebende Person sieht das vorher |
| Aktualisierung ohne Nachfolge | Geht auf: Für laufende Grants fragt PAM weiter |
| `SET` an einem Grant | Keine Verwechslung mit einer Sperre: Den Gegenstand bestimmt `kind` |
| Antrag ohne Nachfolge | `successionAccounts` fehlt, `endedGrants` ist leer |

## Findings

Keine.

## Fragen an den User

Keine.

## Nicht geprüft

- Der übrige Text seit dem Gegenlesen: Gelesen sind nur die genannten Stellen und was sie unmittelbar berühren.
- Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 0 |
| INFO | 0 |

## Verdikt

Alle vier Findings sind behoben, neue Fehler sind nicht entstanden. Aus Sicht des Reviews steht dem Merge nichts
entgegen.
