# Review-Report: Abschluss des Zweigs zur Herausgabe — 2026-12-24

**Review-Art:** Plan und ADR — kurze Prüfung der Korrekturen zu F-629 bis F-633 vor dem Merge in Spezifikation und
[ADR-0001](../plan/adr/0001-modulschnitt.md), gegen Lastenheft, Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `herausgabe-entwurf`, Stand `18961b0`; die ADR ist darüber hinaus geändert und uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `b37bbe94170ea65ceb3ff27fcf1f3b960546eb8afc1af582941557493ad2b2e1` |
| `spec/architecture.md` | `d689a5c2f6288d726e323afda8fa268cf767ab97296e23b0731481a51466e091` |
| `spec/specification.md` | `c4f34cc0572bce001335b69de0159704fcb57f5e2b704e93b494e4b9e1917e1d` |

**Vertrag:** open-iam `061dc64fe`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-herausgabe-zuordnung` und der Prüfauftrag; `git show 287f4ec` und `git diff HEAD`
- `spec/lastenheft.md`; `AGENTS.md`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-629 | behoben | LH-FA-07.a fragt mit dem `principal` des Verbrauchers und regelt „nicht lesbar“ und „unbekannt“ getrennt |
| F-630 | behoben | `SPEC-063` nennt die dauerhafte Folge und die Meldung beim Start |
| F-631 | behoben | ADR Nr. 5 und die Konsequenzen nennen die Abfrage und ihr Modul |
| F-632 | behoben | „Grenze“ nennt die wartende Nachfolge |
| F-633 | behoben | Neuer Code `WORKLOAD_ASSIGNMENT_UNREADABLE` (`SPEC-064`) |

## Die Fragen des Auftrags

- **Neue Fehler?** Keine; zwei kleine Ergänzungen (F-634, F-635).
- **Bereit für den Merge?** Ja, sobald die Änderung der ADR committet ist. In den sechs Reports zur Herausgabe, diesen
  eingeschlossen, ist kein HIGH entstanden, und jedes MEDIUM ist behoben. `main` enthält keinen Commit, der im Zweig
  fehlt. Alle Commits nennen die Anforderungs-IDs, und die ADR ist `Proposed`, ihre Änderung also zulässig.

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

Keine.

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-634 | INFO | **Ergänzung.** Zwei Lücken bei den Codes. Ist ein Verbraucher unbekannt, lehnt PAM das Freigeben der Wechselregel ab, nennt aber keinen Code; `WORKLOAD_ASSIGNMENT_UNREADABLE` passt nicht, denn die Quelle hat geantwortet. Und `SPEC-064` verweist allein auf LH-FA-18.a, obwohl LH-FA-07.a denselben Code für Verbraucher nutzt. | `LH-FA-16`; `SPEC-064` | `spec/specification.md` · „Ist der Verbraucher unbekannt, lehnt es nur das Freigeben ab“ (Z. 266); `spec/specification.md` · „und die Handlung kann Zugang ermöglichen oder verlängern (LH-FA-18.a)“ (Z. 3075) | Code unvollständig |
| F-635 | INFO | **Ergänzung.** In der ADR steht „zwischen beiden“ jetzt hinter drei Verträgen. Gemeint sind Empfangs- und Ausgabevertrag; über die Abfrage der Personen läuft kein Wert. Klarer: „Den Wert reicht der Kern vom Credential-Speicher oder vom Ausgabevertrag nur an den Empfangsvertrag durch“. | `LH-QA-03` | `docs/plan/adr/0001-modulschnitt.md` · „Den Wert reicht der Kern zwischen beiden nur durch“ (Z. 143) | Bezug unklar |

## Fragen an den User

Keine.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Verbraucher und Workloads mit Grant | Dieselbe Abfrage, dieselbe Ablehnung bei „nicht lesbar“ |
| Unbekannter Verbraucher | Regel lässt sich nicht neu freigeben, aber zurückziehen: keine Sackgasse |
| Modulkanten | Keine neue |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen |

## Nicht geprüft

- Der Zweig als Ganzes noch einmal; die Aussage zum Merge stützt sich auf die Reports der früheren Runden.
- Stände von open-iam nach `061dc64fe`; ein Build.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 0 |
| INFO | 2 |

## Verdikt

Bereit für den Merge nach `main`, nachdem die ADR committet ist. F-634 und F-635 sind freigestellt.
