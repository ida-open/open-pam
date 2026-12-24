# Review-Report: Prüfung vor dem Merge zu Zugriffsvorgaben und Genehmigung — 2026-12-24

**Review-Art:** Spezifikation und Merge-Bereitschaft — die Änderungen zu F-738 bis F-741, zwei Entscheidungen des Users
und der Zweig als Ganzes, gegen Lastenheft, Entscheidungen und die Hard Rules.

**Gegenstand** (Zweig `grant-entwurf`, HEAD `d7755a5`, Merge-Basis und `main` `3c9eec0`, Arbeitsbaum sauber):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `cc62cd43d53c4c4bb5830ae4e8c82cca091475bb2740b0752fc37dec9e21b9b6` |
| `docs/plan/adr/README.md` | `ebb2583addcc9afeef5bf9345bd5f5110f8c27433ca7f49cc8ff11a6d4d77b24` |
| `spec/architecture.md` | `5d6db40c4fac815fd5dbc8143c1d7dfbc55c32fa875655458caa94d9513ff19c` |
| `spec/specification.md` | `913d5f846ab4097b247f742117844c1b2d13a7e37cb6de9bd9f942f67f536961` |

Alle Dateien waren zu Beginn und am Ende gleich. Macht man die fünf genannten Textstellen rückgängig, ergibt sich genau
der Stand der Drittprüfung (`0617de6d…`). Andere ungeprüfte Änderungen enthält die Spezifikation also nicht.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Die drei früheren Reports zu diesem Zweig, der Prüfauftrag, die Entscheidungen des Users, `AGENTS.md`
- `git diff main...grant-entwurf`, die Commit-Messages
- Aus der Spezifikation die geänderten Stellen, dazu LH-FA-09.a, `SPEC-051`, `SPEC-053`, `SPEC-065`, `SPEC-077`,
  `SPEC-078` und `SPEC-086`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-738 | behoben | Abstand und gemeinsame Ressource gelten auch mittelbar; drei kurze Grants hintereinander zählen zusammen |
| F-739 | behoben | `target` und `account` sind der `resourceKey`, `accountName` folgt `SPEC-065` |
| F-740 | im Kern behoben | Vorgelegte Fassungen werden `RETIRED`, der Stand der Notfallziele geht über. Rest: F-742 |
| F-741 | behoben | Grenze genannt, belegte Grants zählen, die Genehmigenden sehen den Hinweis |

## Die Fragen des Auftrags

- **Summe ohne Lücken:** Der Text trägt die Entscheidung. „Lücken zählen nicht“ steht ausdrücklich da, und kein Feld
  misst mehr anders.
- **Strengere Vorgaben für Konten aus der Abbildung:** Der Text trägt die Entscheidung. Wer die Abbildung freigibt und
  wer den Antrag genehmigt, sieht sie; „trifft zu“ bezieht sich nur auf die beantragten Ressourcen.
- **Zuordnung der Konten:** Passt. Herausgabe- und Wechselregeln nennen Konten mit demselben `resourceKey`, die
  Sitzungsregel löst `accountName` über `account` auf. Führt PAM ein Konto nicht als Ressource, bleibt es beim Namen,
  wie in LH-FA-08.a.
- **Übergang der Notfallziele:** Eine übertragene Sperre wirkt wie in `SPEC-086` vorgesehen: Sie endet erst mit einer
  nach der Entscheidung vorgelegten Regel. Offen ist F-742.

## Bereitschaft für den Merge

| Punkt | Ergebnis |
|---|---|
| Offene HIGH oder MEDIUM | Keine aus den drei früheren Reports |
| Commit-Messages | Alle drei nennen `LH-*` oder ADR, keine enthält eine Struktur-ID |
| ADR und Index | `Proposed`; der Index nennt dieselben Anforderungen wie die ADR |
| Dateien | Sieben: Spezifikation, Architektur, ADR, Index und drei Reports. Keine fremde |
| Reports | Unverändert so committet, wie ich sie geliefert habe |
| `spec/` | Kein Verweis auf ADR, Slice oder Welle in den neuen Zeilen |
| Basis | `main` steht auf der Merge-Basis, ein Konflikt ist ausgeschlossen |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-742 | LOW | **Fehler.** Der Übergang der Notfallziele lässt zwei Fälle offen. (a) Übertragen werden offene Auslösungen. Eine Auslösung in `CLEARED`, deren nachträgliche Prüfung aussteht, ist nicht mehr offen, steht in keiner Liste des Ziels und nennt es nur über ihre alte Regel. Fall: P hat ausgelöst, aufgeräumt ist, die Prüfung steht aus, dann folgt die Nachfolge. Für die neue Bindung gilt schon eine Notfallregel, die P nennt. Die Prüfung ergibt `NOT_JUSTIFIED`; die Sperre landet am alten Ziel, und P kann an der neuen Bindung weiter auslösen. Bis zur Prüfung darf P dort auch andere Regeln freigeben. (b) Besteht für die neue Ressource schon ein Stand, etwa aus einer Notfallregel, die vor dem Übergang vorlag, ist nicht gesagt, welcher gilt. Gewinnt der neue, ist ein Ziel `FREE`, an dem noch aufgeräumt wird. | `LH-FA-09`; LH-FA-09.a, „Nachträgliche Prüfung“ und „Andere Regeln“; `SPEC-086` | `spec/specification.md` · „den Stand ihrer Notfallziele samt offenen Auslösungen und Sperren“ (Z. 2263); `spec/specification.md` · „`openUses` nennt jede offene Auslösung, die auf das Ziel wirkt“ (Z. 3969) | In LH-FA-18.b: „… samt offenen und noch nicht geprüften Auslösungen und Sperren. Hat das neue Ziel schon einen Stand, führt PAM beide zusammen: Auslösungen und Sperren aus beiden, `FREE` nur, wenn beide es sind, dann mit dem späteren `freeSince`.“ Prüfergebnisse hängen an Regel und Fassung und brauchen keine eigene Regel | Notfallziel |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-743 | INFO | **Ergänzung.** Zu einer Kette zählen auch beendete Grants. Ob der Übergang sie mit überträgt, steht nicht da; blieben sie an der alten Bindung, hätten sie keine gemeinsame Ressource mehr mit neuen, und die Kette begänne nach jeder Nachfolge neu. Vorschlag: in LH-FA-02.a „auch beendete, solange sie zu einer Kette zählen können“. | Entscheidung des Users zur Höchstdauer | `spec/specification.md` · „Beendete hält es dafür mindestens so lange fest“ (Z. 4103); `spec/specification.md` · „ihre Grants, Abweichungen, Expositionen und“ (Z. 2262) | Kette |

## Fragen an den User

Keine.

## Nicht geprüft

- Stellen, die seit der Drittprüfung unverändert sind und die Änderungen nicht berühren.
- Der Stand von `main` auf `origin`; Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 1 |
| INFO | 1 |

## Verdikt

Bereit für den Merge nach `main`. F-742 verhindert ihn nicht: Der Fall braucht eine Nachfolge zwischen Aufräumen und
nachträglicher Prüfung. Er sollte bald behoben werden, mit zwei Sätzen vor dem Merge oder in der nächsten Änderung an
LH-FA-18.b. F-743 ist freigestellt.
