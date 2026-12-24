# Review-Report: Prüfung vor dem Merge des Notfallzugriffs — 2026-12-24

**Review-Art:** Spezifikation und Merge-Bereitschaft — Entscheidungen des Users zum Freigeben und Zurückziehen, die
Korrekturen zu F-694 bis F-697 und der Zweig als Ganzes, gegen Lastenheft, Entscheidungen und die Hard Rules.

**Gegenstand** (Zweig `notfallzugriff-entwurf`, HEAD `149786f`, Basis `main` `6c85f0b`; die Spezifikation mit einer
uncommitteten Änderung):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `dcb7db1ed89cec920bc04b9fd4812d5fadd16e2317f5461cdb27e1dc2cd7e807` |
| `spec/architecture.md` | `c741ab3a99fb8e9c5d89ed2d4e8bb1b28fabcbadce6f4ec441dee4f003a786a8` |
| `spec/specification.md` | `544f9781068a98a5d8476b0715b145334eda50e522a109772067cddcdebb3ca9` |

Alle drei Dateien waren zu Beginn und am Ende gleich.

**Vertrag:** open-iam `061dc64fe`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Die drei früheren Reports zum Notfallzugriff, der Prüfauftrag und die Entscheidungen des Users
- `git diff main...HEAD`, die uncommittete Änderung, die Commit-Messages, `AGENTS.md`, `spec/lastenheft.md` LH-FA-09
- Aus der Spezifikation LH-FA-09.a, `SPEC-077` bis `SPEC-079`, `SPEC-086` und die Wechselregel in LH-FA-07.a
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

Entscheidung 1: Wer in einer geltenden Notfallregel für dasselbe Konto als auslösende Person steht, gibt keine andere
Notfallregel dafür frei. Entscheidung 2: Auslösende Personen wirken nicht am Zurückziehen der Wechselregel mit.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-694 | behoben | `NOT_REQUIRED` nur bei `FAILED`, Ausnahme in der nachträglichen Prüfung, `openUses` nennt nur offene Auslösungen |
| F-695 | behoben | Es zählt nur eine Prüfung, die nach `freeSince` begann. Hinweis: F-701 |
| F-696 | behoben | Testeintrag und Testnachricht nur, solange sie nicht gelungen sind; eine Vorlage einmal, danach auf Verlangen |
| F-697 | behoben | Eine ungeprüfte Auslösung schließt aus, auch wenn keine Fassung die Person mehr nennt |

## Entscheidung 1: Umgehung durch Reihenfolge

R1 nennt A, R2 nennt B; beide sind vorgelegt.

| Reihenfolge | Ergebnis |
|---|---|
| B gibt R1 frei, danach will A R2 freigeben | A steht in der geltenden R1: abgelehnt |
| R1 gilt, A zieht sie zurück und gibt R2 frei | R2 gilt allein; für R1 darf B danach nicht freigeben: geht auf |
| Eine Regel nennt A und B | Braucht eine dritte Person: geht auf |
| Beide Freigaben gleichzeitig | Beide gelingen: F-698 |
| Neue Fassung derselben Regel ohne A, A gibt frei | Nicht eindeutig ausgeschlossen: F-699 |

## „Einmal vor der Freigabe geprüft“ und spätere Auslösung

Das passt. Die einmalige Prüfung gilt nur für die Vorlage. Wird das Ziel danach genutzt und wieder `FREE`, liegt sie vor
`freeSince` und zählt nicht mehr. Mit der Freigabe ist die Fassung geltend; ohne zählende Prüfung beginnt PAM sie von
selbst und wiederholt sie bis zum Bestehen. Eine Vorlage kann den Weg also nicht ungeprüft bereit machen.

## Bereitschaft für den Merge

| Punkt | Ergebnis |
|---|---|
| Offene HIGH oder MEDIUM | Keine. HIGH gab es nicht; F-675 bis F-681, F-688 und F-689 sind behoben |
| Commit-Messages | Alle drei nennen `LH-*` oder ADR, keine Struktur-ID |
| ADR | `Proposed`, auch im Index; dort fehlt `LH-FA-09` (F-702) |
| `spec/` | Kein Verweis auf ADR, Slice oder Welle in den neuen Zeilen |
| Basis | `main` steht auf der Merge-Basis, ein Konflikt ist ausgeschlossen |
| Arbeitsbaum | Die Änderung zu Entscheidung 1 und dieser Report sind noch nicht committet |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-698 | LOW | **Fehler.** Nacheinander lässt sich Entscheidung 1 nicht umgehen, gleichzeitig schon. Fall: A legt R1 vor, die A nennt; B legt R2 vor, die B nennt. A gibt R2 frei und B im selben Augenblick R1. Jede Freigabe sieht die andere Regel noch als `PROPOSED`, beide gelingen. Danach gelten zwei Regeln, die sich A und B gegenseitig freigegeben haben; nichts prüft das später. Es braucht zwei Personen, die sich absprechen, und einen engen Zeitpunkt, deshalb LOW. Dieselbe Lücke besteht zwischen einer Notfallregel und einer Herausgabe-, Sitzungs- oder Wechselregel; dort würde nur die Anzeige fehlen. | Entscheidung 1 des Users; `LH-FA-09` (vorab unabhängig autorisiert) | `spec/specification.md` · „ist weder in dieser noch in einer anderen geltenden Notfallregel für dasselbe Notfallziel“ (Z. 811) | „Prüfung und Freigabe sind je Notfallziel eine unteilbare Einheit; von zwei gleichzeitigen Freigaben sieht die zweite die erste.“ Mehr ist nicht nötig: Bei gegenseitiger Freigabe scheitert dann immer die zweite. Bloß vorgelegte Regeln sollen weiter nicht ausschließen (F-690) | Gleichzeitige Freigabe |
| F-699 | LOW | **Fehler.** Ob die bisherige Fassung derselben Regel zählt, ist offen: Der Text nennt „diese“ und eine „andere“ geltende Notfallregel. Fall: Fassung 1 gilt und nennt A und B. B legt Fassung 2 vor, die nur B nennt und `maxDuration` verlängert. A gibt sie frei, denn A steht nicht darin, und Fassung 1 ist keine andere Regel. Eine auslösende Person ändert damit die Notfallregel, unter der sie selbst auslösen darf. | `LH-FA-09` (Auslösung darf nicht die eigenen Notfallregeln ändern); Entscheidung 1 | `spec/specification.md` · „ist weder in dieser noch in einer anderen geltenden Notfallregel für dasselbe Notfallziel“ (Z. 811); `spec/specification.md` · „ebenso die auslösenden Personen dieser und jeder anderen geltenden Notfallregel“ (Z. 957) | „… weder in der vorgelegten Fassung noch in einer geltenden Notfallregel für dasselbe Notfallziel, auch nicht in der bisherigen Fassung derselben Regel, …“; die Tabelle ebenso | Neue Fassung |
| F-700 | LOW | **Fehler.** Nach Entscheidung 2 wirken auslösende Personen am Zurückziehen einer Wechselregel nicht mit. Der Text schließt sie nur als freigebende Person aus. Fall: A steht in der Notfallregel, legt das Zurückziehen der Wechselregel vor, und eine zweite Person gibt es frei. In LH-FA-07.a gilt „dieselbe Abgrenzung“ und in der Tabelle „wie beim Freigeben“, also ist Vorlegen erlaubt. Die zweite Person bleibt unabhängig, deshalb LOW. | Entscheidung 2 des Users | `spec/specification.md` · „auch nicht das Zurückziehen einer Wechselregel; vorlegen darf“ (Z. 824); `spec/specification.md` · „verlangt ebenfalls zwei verschiedene Personen mit derselben Abgrenzung“ (Z. 272) | In „Andere Regeln“: „vorlegen darf die Person eine Regel. Am Zurückziehen einer Wechselregel wirkt sie nicht mit, auch nicht als vorlegende.“ In LH-FA-07.a und dessen Tabelle beim Zurückziehen darauf verweisen | Zurückziehen |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-701 | INFO | **Ergänzung.** Zwei Zeitpunkte sind nicht festgelegt. `at` in `PathTest` kann Beginn oder Ende sein, die Bereitschaft fragt aber nach dem Beginn. Und nach einem Restore bleibt `freeSince` aus der Sicherung stehen, wenn das Ziel nachweislich nicht genutzt wurde; dann zählt auch eine Prüfung von vor dem Restore, obwohl danach die Prüfung des Wegs folgen soll. Vorschlag: „`at` ist der Beginn der Prüfung“ und „Ein abgeschlossener Abgleich nach einem Restore setzt `freeSince` neu.“ Unsicher wird dadurch kein Zugang, denn beim Auslösen prüft PAM neu. | `SPEC-086`; `LH-FA-09`, `LH-FA-17` | `spec/specification.md` · „PathTest { policyId: UUID, policyVersion: Long, at: Instant“ (Z. 3724); `spec/specification.md` · „Belegen die Nachweise lückenlos, dass das Ziel nicht genutzt wurde“ (Z. 948) | Zeitpunkte |
| F-702 | INFO | **Ergänzung.** Der ADR-Index führt zu ADR Nr. 1 die Anforderungen auf, `LH-FA-09` fehlt dort; die ADR selbst nennt sie seit diesem Zweig. Vorschlag: in der Zeile ergänzen. | `AGENTS.md` §5 Nr. 3 | `docs/plan/adr/README.md` · „`LH-QA-06`, `LH-FA-06`, `LH-FA-07`, `LH-FA-08`, `LH-FA-12`“ (Z. 9) | Index |

## Fragen an den User

Keine. F-698 bis F-700 setzen die getroffenen Entscheidungen und das Lastenheft um.

## Nicht geprüft

- Stellen, die seit der Schlussprüfung unverändert sind und die Korrekturen nicht berühren.
- Stände von open-iam nach `061dc64fe`; konkrete Ablagen und Benachrichtigungswege; ein Build.
- Der Stand von `main` auf `origin`. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 3 |
| INFO | 2 |

## Verdikt

Kein Finding verhindert den Merge. Vorher muss die uncommittete Änderung committet sein. F-698 bis F-700 sollten in
denselben Commit, denn sie schließen Lücken in den beiden Entscheidungen; es sind jeweils ein bis zwei Sätze. F-701 und
F-702 sind freigestellt.
