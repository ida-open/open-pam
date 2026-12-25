# Review-Report: Nachprüfung zu Ressourcen, Ausführungswegen und Zielbindung — 2026-12-25

**Review-Art:** Plan und Spezifikation — Nachprüfung zu LH-FA-01, LH-FA-12 und LH-FA-13, nach der
[Zweitprüfung](2026-12-25-grundlagen-entwurf-zweitpruefung.md). Geprüft sind die geänderten Stellen und ihre Folgen.

**Gegenstand** (Zweig `grundlagen-entwurf`, Basis `31fcee2`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `2d191409cf05ffb64f530b7b5fcadffd84ad1585f61eca84dcc1ccad99a233f5` |
| `docs/plan/adr/README.md` | `d37dd776127d7bcc7cab943763a7d89e5d3ce868d921bf70530d19c50b01d3ec` |
| `spec/architecture.md` | `0549619c72916a105c628d8660cea1a6176f18d8cc70e4a7f5304a7a390a4452` |
| `spec/specification.md` | `d0663361dc5b630f3c2278d097950da024a55606417a6b7707018e1e324f36f3` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag, `git diff HEAD`, beide vorigen Reports
- Aus der Spezifikation LH-FA-01.a, 12.a und 13.a, dazu LH-FA-06.a, 07.a, 08.a und 18.a, soweit sie Konto, Übernahme und
  Umgebung regeln; `SPEC-001`, 002, 005, 006, 034, 065 und 123
- Die drei Fragen des ersten Reports hat der User noch nicht entschieden; der Text folgt vorläufig den Empfehlungen.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der Findings aus der Zweitprüfung

| ID | Status | Anmerkung |
|---|---|---|
| F-969 | behoben | Passt zu Übernahme und Wechselregel; der Zeitpunkt der weiteren Entscheidung fehlt: F-977 |
| F-970 | behoben | Stimmt mit LH-FA-06.a, 07.a und 08.a überein |
| F-971 | behoben | |
| F-972 | behoben | |
| F-973 | umgesetzt wie vorgeschlagen, trägt aber nicht | Mein Vorschlag war falsch: F-976 |
| F-974 | behoben | Ohne Angabe gilt die Kennung als änderbar, das ist die sichere Seite |
| F-975 | behoben | |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| Anrechnung und Übernahme | Geht auf: Stellen darf eine begünstigte Person weiter, sie zählt nur nicht |
| Anrechnung und Wechselregel | Geht auf; der begünstigten vorlegenden Person zeigt PAM den Wert nach LH-FA-07.a ohnehin nicht |
| Konto statt Ressource | Geht auf: Herausgabe und Wechsel verlangen die Kennung des Kontos, die Sitzung nur bei verwaltetem Credential |
| `UNVERIFIED` und laufendes Prüfen | Geht auf: Diese Ressourcen sind ausgenommen |
| `accountRightsKey` und Umgebung | F-976 |
| Beenden und Begrenzen in LH-FA-12.a und LH-FA-13.a | Geht auf, auch für schützende Wechsel |
| Code `SPEC-139` | Passt |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-976 | MEDIUM | **Fehler.** Die Rechte des Adapterkontos passen nicht in die Umgebungsabfrage. Der Fehler geht auf meinen Vorschlag zu F-973 zurück. Erstens zählt ein Nachweis nur, wenn seine Umgebung genau der gelesenen gleicht. Fall 1: Der Betreiber nimmt dem Adapterkonto ein überflüssiges Recht. Der Wert ändert sich, alle Nachweise der Bindung zählen nicht mehr, sie trägt eine Freigabesperre, und auch Entzüge warten auf neue Nachweise. Eine Verbesserung legt so die Bindung lahm. Zweitens gilt ein Merkmal ohne Angabe für die ganze Zielinstanz. Fall 2: Zwei Adapterinstanzen arbeiten dort mit verschiedenen Konten; ihre Werte weichen dauernd voneinander ab und sperren sich gegenseitig. Drittens kann der Adapter den Wert nicht bilden: Die Abfrage bekommt nur die lesenden `probeSecrets`, nicht das Konto, mit dem er schreibt, und nicht Bereich und Umfang der Bindung. | Entscheidung 6: zu weite Rechte sind zulässig; `SPEC-002`, `SPEC-005`, `SPEC-006`; LH-FA-12.a, „Grenze des Adapters“ | `spec/specification.md` · „`accountRightsKey` nennt den Schlüssel aus `environmentKeys`, unter dem der Adapter die Rechte seines eigenen Kontos“ (Z. 3813) | Die Rechte nicht als Umgebungsmerkmal führen. Der Aufruf der Rechteabfrage (`SPEC-123`) trägt schon `secrets` und `scope`; dort eine weitere Art der Frage nach dem eigenen Konto ergänzen, mit `WITHIN`, `WIDER` oder `UNDETERMINED`. Ohne diese Abfrage ist `adapterAccount` `UNDETERMINED`. PAM liest neu, wenn es die Umgebung liest. Weicht das Ergebnis vom freigegebenen ab, meldet und eskaliert PAM das; es sperrt nichts und berührt keinen Nachweis. `accountRightsKey` und der Satz zur geänderten Zielumgebung in `SPEC-034` entfallen. | Korrektheit |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-977 | LOW | **Fehler.** Wann die weitere, nicht begünstigte Person entscheidet, steht nicht da. Fall: Eine begünstigte Person stellt den Übernahmeantrag, eine zweite gibt frei, und PAM ruft `adopt` auf. Die Registrierung ist noch `CHANGED`, also schreibt PAM nichts Erweiterndes, und die Übernahme bleibt halb ausgeführt. Stellt die weitere Person danach fest, dass es eine andere Ressource ist, ist sie schon übernommen. | Entscheidung 4; LH-FA-18.a, „Übernahme“ Nr. 5 | `spec/specification.md` · „verlangt. War die vorlegende oder antragstellende Person begünstigt, entscheidet zusätzlich eine weitere, nicht“ (Z. 100) | Die weitere Person entscheidet vor der Freigabe. Ohne ihre Entscheidung nimmt PAM die Freigabe der Übernahme oder der Regelfassung nicht an. | Präzision |

## Findings — INFO

Keine.

## Fragen an den User

Keine neuen. Die drei Fragen des ersten Reports (F-956, F-957, F-959) sind weiter offen.

## Nicht geprüft

- Unveränderte Abschnitte außerhalb der genannten Stellen; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 0 | 0 | 0 |
| MEDIUM | 1 | 1 | 0 |
| LOW | 1 | 1 | 0 |
| INFO | 0 | – | – |

## Verdikt

F-969 bis F-975 sind umgesetzt. Vor dem Merge zu beheben ist F-976; F-977 ist ein Satz. Danach genügt ein kurzes
Gegenlesen von `SPEC-001`, `SPEC-034`, `SPEC-123` und dieser Stelle in LH-FA-01.a. Offen bleiben die drei Antworten des
Users.
