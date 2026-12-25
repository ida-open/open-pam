# Review-Report: Gegenlesen zu Ressourcen und Zielbindung — 2026-12-25

**Review-Art:** Plan und Spezifikation — Gegenlesen der Korrekturen zu F-976 und F-977 nach der
[Nachprüfung](2026-12-25-grundlagen-entwurf-nachpruefung.md) und ihrer unmittelbaren Bezüge.

**Gegenstand** (Zweig `grundlagen-entwurf`, Basis `31fcee2`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `2d191409cf05ffb64f530b7b5fcadffd84ad1585f61eca84dcc1ccad99a233f5` |
| `docs/plan/adr/README.md` | `d37dd776127d7bcc7cab943763a7d89e5d3ce868d921bf70530d19c50b01d3ec` |
| `spec/architecture.md` | `0549619c72916a105c628d8660cea1a6176f18d8cc70e4a7f5304a7a390a4452` |
| `spec/specification.md` | `1ab579e83b0d7738ac8e2e84013bd9b4259db3cede066b6a5ca35fc2ca15d3ce` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag und die Reports zu diesem Entwurf
- Aus der Spezifikation LH-FA-01.a, „Kennung geändert“, LH-FA-13.a, „Technischer Zugang“, `SPEC-001`, `SPEC-034` und
  `SPEC-123`, dazu `SPEC-003`, `SPEC-005`, `SPEC-006` und LH-FA-18.a, soweit sie Operationen, `required`, Nachweise und
  Zugangsdaten regeln
- Die drei Fragen des ersten Reports hat der User noch nicht entschieden.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der Findings aus der Nachprüfung

| ID | Status | Anmerkung |
|---|---|---|
| F-976 | behoben | Kein Merkmal der Umgebung mehr, keine Sperre, kein Nachweis berührt; Reichweite F-978 und F-979 |
| F-977 | behoben | |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| `OWN_ACCOUNT` und `SPEC-003` | Geht auf: eine Operation von `RIGHTS_OBSERVATION`, je Klasse deklariert |
| `OWN_ACCOUNT` und `required` | Geht auf: Ohne Eintrag in `required` hindert ein fehlender Nachweis keine Freigabe |
| `OWN_ACCOUNT` und Nachweise nach `SPEC-006` | Geht auf: Vor der ersten Freigabe zählen die für den Antrag ausgewählten; läuft der Nachweis ab, wird das Ergebnis `UNDETERMINED` und gemeldet |
| Bestandslauf und `RIGHTS_BOUNDED` | Unberührt |
| Übernehmen mit `CONFIRMATION` und `CONFIGURATION` | Geht auf |
| Weitere Entscheidung vor der Freigabe | Geht auf für Übernahme und Wechselregel; sie liegt nach `changedAt` und zählt nach `SPEC-136` |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-978 | MEDIUM | **Fehler.** `adapterAccount` erfasst nur eines von zwei Konten. Mit `secrets` arbeitet der Adapter auf dem Weg `PAM`. Auf dem Weg `BLF` schreibt der Connector mit eigenen Zugangsdaten, die der Betreiber der BLF übergibt; PAM kennt davon nur `accessId`, und beide Referenzen sind verschieden. Fall: Das Konto für den Weg `PAM` ist eng begrenzt, das Konto der BLF, das Konten und Rollen anlegt, ist im Ziel Administrator. Beide Personen sehen `WITHIN` und geben frei. | Entscheidung 6: Beide Personen sehen zu weite Rechte; `SPEC-005`, „Zugangsdaten“ | `spec/specification.md` · „`adapterAccount` sagt, ob die Rechte des Kontos, mit dem der Adapter im Ziel arbeitet, im Bereich und Umfang der“ (Z. 4399) | Das Ergebnis je Weg zeigen. Für den Weg `PAM` gilt `OWN_ACCOUNT`. Hat die Bindung einen BLF-Anteil, zeigt PAM für das Konto der BLF immer „nicht feststellbar“, weil es dessen Zugangsdaten nicht kennt. Das erfüllt die Entscheidung, die den nicht lesbaren Fall ausdrücklich zulässt. | Korrektheit |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-979 | LOW | **Fehler.** `OWN_ACCOUNT` fragt nur nach Rechten an Objekten der jeweiligen Klasse. Rechte an Objekten, die zu keiner Klasse der Bindung gehören, kommen in keiner Antwort vor. Fall: Die Bindung verwaltet Rollen, das Konto darf außerdem Netzwerkfreigaben ändern. Jede Klasse ergibt `WITHIN`, und so steht es im Antrag. | Entscheidung 6 | `spec/specification.md` · „arbeitet: ob seine Rechte an Objekten der Klasse über `scope` und die Klassen und Felder in `classes` hinausreichen“ (Z. 5883) | „an Objekten der Klasse“ streichen: Gefragt ist nach allen Rechten des Kontos im Ziel, die über `scope` und `classes` hinausgehen. Kann der Adapter nicht alle lesen, ist die Antwort `UNDETERMINED` oder, wenn er schon weitere kennt, `WIDER`. | Präzision |

## Findings — INFO

Keine.

## Fragen an den User

Keine neuen. Die drei Fragen des ersten Reports (F-956, F-957, F-959) sind weiter offen.

## Nicht geprüft

- Alles außerhalb der genannten Stellen; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 0 | 0 | 0 |
| MEDIUM | 1 | 1 | 0 |
| LOW | 1 | 1 | 0 |
| INFO | 0 | – | – |

## Verdikt

F-976 und F-977 sind behoben, und `OWN_ACCOUNT` passt als freiwillige Operation zu den bestehenden Regeln. Vor dem Merge
zu beheben ist F-978, weil beide Personen sonst eine falsche Entwarnung sehen; F-979 ist ein Halbsatz. Beides betrifft
nur `SPEC-034` und `SPEC-123`. Offen bleiben die drei Antworten des Users.
