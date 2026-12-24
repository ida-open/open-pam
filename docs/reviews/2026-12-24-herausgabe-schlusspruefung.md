# Review-Report: Schlussprüfung zur Herausgabe von Credentials — 2026-12-24

**Review-Art:** Plan und Spezifikation — kurze Nachprüfung der Korrekturen zu F-620 bis F-625 in der Spezifikation vor
dem Commit, gegen Lastenheft, Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `herausgabe-entwurf`, Basis `69434f4`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `52c5eda31555ebed9ad0c4756ce64b5f57904cdc1fda1b134d035349718dc8c7` |
| `spec/architecture.md` | `a13052b44ae41ff5efb6d195678e9e7de1f20032c05ee0b2c6b215a432f796d7` |
| `spec/specification.md` | `956123786b35da857e8fee277fc1cf777702c0bfd4bd68f73ac320be9ebf9d85` |

ADR und Architektur sind gegenüber der Drittprüfung unverändert.

**Vertrag:** open-iam `061dc64fe`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-herausgabe-drittpruefung` und der Prüfauftrag samt der Entscheidung des Users zu F-620
- `spec/lastenheft.md`; `AGENTS.md`; alle Stellen der Spezifikation mit „begünstigt“
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-620 | behoben | Vergleich, Stilllegung und Feststellungen laufen mit Erklärung weiter; `SPEC-039` nennt den zweiten Fall. Reste: F-626, F-627 |
| F-621 | behoben | Genehmigungen in `OPEN` sind nach einem Restore `EXPIRED` |
| F-622 | behoben | Der allgemeine Satz erfasst auch die drei Stellen, die nicht auf die Definition verweisen |
| F-623 | behoben | Die Regeln werden vorher zurückgezogen, laufende Leases behalten ihre Fristen; die Nachfolge nennt die Ausnahme |
| F-624 | behoben | Verbraucher zählen immer als andere; mit `GRANT_END` für Verbraucher verträglich |
| F-625 | behoben | `tenantId` und der Verfall mit dem Ende des Grants sind ergänzt |

## Zuordnung der Handlungen zu den beiden Gruppen

| Handlung, von der Begünstigte ausgeschlossen sind | Gruppe | Bewertung |
|---|---|---|
| Herausgaberegel und Wechselregel freigeben | ablehnen | richtig; Folge für Entzüge F-626 |
| Ersatz genehmigen, Übernahme freigeben | ablehnen | richtig |
| `RESET_VALUE`, `RECREATE` | ablehnen | richtig: Beide stellen Zugang her, und kein Entzug hängt daran |
| Kennung anzeigen, beim Vorlegen der Wechselregel und bei verlorener Kennung | ablehnen | richtig; Folge F-626 |
| Abbruch eines Wechsels, Wechselregel zurückziehen | erklären | verlängert Zugang: F-627 |
| Wechsel aufgeben, `PROCESS_ENDED` | erklären | richtig; der Wert bleibt eskalierte Exposition |
| `EXPOSURE_END`, `BLF_CONFIRMATION`, `EFFECT_CONFIRMED` | erklären | richtig; zwei Personen, widerlegbar |
| Vergleich der Stände nach einem Restore | erklären | richtig; Entzüge der BLF laufen weiter |
| Mit Rest stilllegen, Bereich früher freigeben | erklären | richtig; `SPEC-041` führt das Feld |

## Die Fragen des Auftrags

- **Behoben, ohne neue Fehler?** Ja, bis auf eine zu weite Zusage (F-626).
- **Kann noch ein Entzug hängen bleiben?** Nur, wenn er eine neue Wechselregel oder das Wiedereintragen einer Kennung
  braucht, und dann sichtbar als eskalierte Exposition (F-626). Der Fall aus F-620 nach einem Restore ist gelöst.
- **`RESET_VALUE` und `RECREATE` in der ersten Gruppe?** In der Sache richtig.
- **Bereit für den Commit?** Ja.

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-626 | LOW | **Fehler.** „So hält eine nicht erreichbare Quelle keinen Entzug auf“ stimmt nicht ausnahmslos. Zwei Handlungen der ersten Gruppe können Voraussetzung eines Entzugs sein. (a) Nach einem Grant-Ende fehlt eine passende Wechselregel, etwa nach einem Restore oder nach geändertem `mode`; ohne Freigabe einer neuen wechselt PAM nicht. (b) Bei verlorener Kennung laufen Entzüge erst weiter, wenn eine Person den angezeigten Wert wieder einträgt. Die Einteilung selbst entspricht der Entscheidung des Users und ist richtig; nur die Zusage ist zu weit. | `LH-FA-10` | `spec/specification.md` · „So hält eine nicht erreichbare Quelle keinen Entzug auf“ (Z. 1008); `spec/specification.md` · „Ohne sie wechselt PAM nicht; ein Anlass, der einen Zugang beenden soll, ist dann verbleibende Exposition“ (Z. 257) | Den Satz ersetzen: „So hält eine nicht erreichbare Quelle keine dieser Handlungen auf. Hängt ein Entzug von einer Handlung der ersten Gruppe ab, etwa von einer neuen Wechselregel, bleibt er eskalierte Exposition, bis die Zuordnung lesbar ist oder der Zugang im Ziel beendet und sein Fehlen festgestellt ist.“ | Zusage zu weit |
| F-627 | LOW | **Ergänzung.** Zwei Handlungen der zweiten Gruppe schränken nicht ein, sondern lassen einen bekannten Wert länger gelten: der Abbruch eines Wechsels vor dem ersten `change` und das Zurückziehen einer Wechselregel. Den Abbruch macht eine Person allein. Fall: Der Grant eines Workloads endet, PAM beginnt den Wechsel, die Zuordnung ist nicht lesbar. P ist neu zugeordnet, erklärt falsch und bricht ab. Der alte Wert gilt weiter; der Anlass bleibt offen und wird eskaliert, aber PAM beginnt nicht mehr von selbst. Lehnt PAM beide Handlungen ab, bleibt kein Entzug hängen, der Wechsel läuft einfach weiter. | `LH-FA-10`; Entscheidung des Users zu F-620 | `spec/specification.md` · „Solange kein `change` gesendet ist, kann eine berechtigte, nicht begünstigte Person den Vorgang abbrechen“ (Z. 379); `spec/specification.md` · „**Zurückziehen** verlangt ebenfalls zwei verschiedene Personen mit derselben Abgrenzung“ (Z. 264) | Nach Antwort auf Frage 1: erste Gruppe „Sie kann Zugang ermöglichen oder verlängern“ nennen und beide Handlungen dort aufführen | Einordnung |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-628 | INFO | **Ergänzung.** PAM liest die Zuordnung von Personen zu einem Workload jetzt bei jeder Prüfung über die Anwendung. In der Architektur nennt die Grenze `ARC-001` diese Angabe nicht, und kein Abschnitt der Spezifikation beschreibt die Abfrage mit ihren Ergebnissen „gelesen“, „Workload gibt es nicht“ und „nicht lesbar“. Der Unterschied zwischen den beiden letzten entscheidet jetzt. | `ARC-001`; `LH-FA-01` | `spec/specification.md` · „Die jetzige Zuordnung liest PAM bei jeder solchen Prüfung über die Anwendung“ (Z. 980); `spec/architecture.md` · „Anträge, Entscheidungen, Mandant, authentisierte Subjektreferenz; nach außen bei einer Herausgabe“ (Z. 390) | Anschluss nicht beschrieben |

## Fragen an den User

1. Soll PAM bei nicht lesbarer Zuordnung auch den Abbruch eines Wechsels und das Zurückziehen einer Wechselregel
   ablehnen (F-627)? Nach der bisherigen Entscheidung genügt dafür die Erklärung. Beide lassen einen bekannten Wert
   länger gelten; eine Ablehnung hielte keinen Entzug auf.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Gelöschter Workload | Zuordnung ist leer; festgehaltene Zuordnungen zählen weiter |
| Restore ohne Angabe der Begünstigten und nicht lesbare Zuordnung zugleich | Eine Erklärung, dasselbe Feld |
| `NO_COMPARER` | Bleibt erreichbar, weil PAM weiter jede berechtigte Person fragt |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen |

## Nicht geprüft

- Alles außerhalb der Korrekturen, außer wo eine Änderung darauf wirkt.
- Stände von open-iam nach `061dc64fe`; ein Build.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 2 |
| INFO | 1 |

## Verdikt

Bereit für den Commit. F-626 ist ein Satz und sollte mitgehen. F-627 hängt an der Antwort des Users und kann folgen;
F-628 ist freigestellt.
