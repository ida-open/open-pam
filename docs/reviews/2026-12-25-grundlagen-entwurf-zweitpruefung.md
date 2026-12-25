# Review-Report: Zweitprüfung zu Ressourcen, Ausführungswegen und Zielbindung — 2026-12-25

**Review-Art:** Plan und Spezifikation — Zweitprüfung zu LH-FA-01, LH-FA-12 und LH-FA-13 in Spezifikation, Architektur
und [ADR-0001](../plan/adr/0001-modulschnitt.md), nach dem [ersten Report](2026-12-25-grundlagen-entwurf.md).

**Gegenstand** (Zweig `grundlagen-entwurf`, Basis `31fcee2`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `2d191409cf05ffb64f530b7b5fcadffd84ad1585f61eca84dcc1ccad99a233f5` |
| `docs/plan/adr/README.md` | `d37dd776127d7bcc7cab943763a7d89e5d3ce868d921bf70530d19c50b01d3ec` |
| `spec/architecture.md` | `0549619c72916a105c628d8660cea1a6176f18d8cc70e4a7f5304a7a390a4452` |
| `spec/specification.md` | `16164401192609de6cf550159c88bedfa21aa8a4664aa664e8f2c9a2f653f5f6` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag, `git diff HEAD`, der erste Report, `AGENTS.md` und LH-FA-01, 12 und 13 aus `spec/lastenheft.md`
- Aus der Spezifikation die neuen und geänderten Abschnitte, dazu LH-FA-07.a, 16.a und 18.a, soweit sie Personen,
  Aufnahme, Übernahme, ersetzte Ressourcen und Kettenprüfung regeln; `SPEC-001`, 002, 034, 036, 043, 065, 087, 088, 115
  und 123
- Drei Punkte stehen vorläufig nach der Empfehlung des ersten Reports im Text. Der User hat sie noch nicht entschieden.
  Dieser Report prüft dort nur, ob der Text in sich stimmt.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der Findings aus der Erstprüfung

| ID | Status | Anmerkung |
|---|---|---|
| F-954 | behoben | Beenden und Begrenzen läuft; was weder erweitert noch begrenzt, ist offen: F-971 |
| F-955 | behoben | Jedes gescheiterte Lesen weist ab; die Verträge melden „mehrere“ |
| F-956 | umgesetzt, Entscheidung offen | In sich stimmig für Konten; trifft auch Ressourcen, die kein Konto sind: F-970 |
| F-957 | umgesetzt, Entscheidung offen | Ausnahme und eigenes Löschen passen zusammen; Lesen vor dem Beginn: F-972 |
| F-958 | behoben | Beide Seiten der Abgrenzung stehen in den genannten Abschnitten |
| F-959 | umgesetzt, Entscheidung offen | Rückweg vorhanden; woran PAM die Art der Kennung erkennt: F-974 |
| F-960 | behoben | Siehe Prüfpunkt „Identität der Anwendung“ |
| F-961 | behoben, mit neuem Fehler | Die Anrechnung lässt eine begünstigte Person mitzählen: F-969 |
| F-962 | behoben | `changedAt` trennt alte Entscheidungen ab |
| F-963 | behoben | Fall ohne lesbare alte Quelle: F-974 |
| F-964 | behoben | |
| F-965 | teilweise | Das Feld steht, die Quelle fehlt: F-973 |
| F-966 | behoben | |
| F-967 | behoben | |
| F-968 | behoben | |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| Ausnahme „Noch anzulegen“ | Kein Umgehen möglich: Ein vorhandenes fremdes Objekt überschreibt die BLF nicht, und Zugang gibt es erst nach dem Registrieren |
| Ausnahme „Keine Ressource von PAM“ | Geht auf mit `SPEC-053`, `SPEC-065` und `SPEC-088` |
| Abweisen bei gescheitertem Lesen | Geht auf; die Ablehnung nennt den Code und ist wiederholbar |
| `UNVERIFIED` und Sitzung | F-970 |
| Herstellen und Beenden in LH-FA-12.a und LH-FA-13.a | F-971; `revoke`, `terminate` und schützende Wechsel laufen |
| „Von PAM gelöscht“ | Geht auf; ein später gleichnamiges Objekt ist fremd wie in LH-FA-18.a. Hinweis F-975 |
| „Wieder die alte“ | Geht auf bei `CHANGED` und `ABSENT`; ein `RETIRED` Credential lebt dadurch nicht auf. F-974 |
| Identität der Anwendung | Geht auf. Ausdrücklich zugewiesen sind nur das Setzen einer Zugangssperre und `SPEC-115`. Ein Ergebnis der Kettenprüfung öffnet nichts: Einen ungültigen Nachweis schließen zwei Personen |
| `adapterAccount` | F-973 |
| `authentication` bei Workloads | Geht auf: Nennt die Vorgabe kein Nachweisprofil, bekommt ein Workload nichts |
| `changedAt` | Geht auf, auch bei einer weiteren Abweichung und bei `ABSENT` |
| Codes in `SPEC-036`, `SPEC-043`, `SPEC-123` und §4 | Gehen auf |
| Lastenheft | Alle Kriterien der drei Anforderungen gehen auf; keine Erweiterung |
| Architektur und ADR | Passen zum Text; keine neue Kante |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Beide sind Fehler.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-969 | MEDIUM | **Fehler.** Die Freigabe einer Übernahme oder Regelfassung zählt als Entscheidung über die Kennung. Vorlegen oder stellen darf dort aber auch eine begünstigte Person; nur die freigebende darf es nicht sein. Fall: Eine Person mit Grant auf ein Konto löscht es im Ziel und legt es unter demselben Namen neu an. Sie legt selbst die neue Fassung der Wechselregel vor, eine zweite gibt sie frei. Damit ist die neue Kennung bestätigt, obwohl nur eine nicht begünstigte Person geprüft hat, und ihre Grants laufen am neuen Konto weiter. Die zweite Person sieht dabei auch nicht alte und neue Kennung samt Vorgaben, Regeln und Grants. | Entscheidung 4: zwei verschiedene, nicht begünstigte Personen; LH-FA-07.a, „Personen“; LH-FA-18.a, „Übernahme“ Nr. 4 | `spec/specification.md` · „Fassung der Regel frei, die die neue Kennung zeigt, zählt das zugleich hier“ (Z. 95) | Die Freigabe zählt nur für Personen, die nicht begünstigt sind und beim Vorlegen oder Freigeben dasselbe gesehen haben wie bei der eigenen Entscheidung. War die vorlegende oder stellende begünstigt, entscheidet zusätzlich eine weitere, nicht begünstigte Person. Ausdrücklich sagen, dass die Freigabe als `SAME` zählt, die Registrierung also weitergilt. | Sicherheit |
| F-970 | MEDIUM | **Fehler.** Bei `UNVERIFIED` zählt die Kennung der Ressource, die Begründung betrifft aber das Konto. Ressource und Konto sind oft verschieden: `RELEASE` und `SESSION` nennen das Konto eigens. Fall: Ein Server hat keine lesbare Kennung, das Administratorkonto darauf schon. PAM verwaltet das Passwort des Kontos und kann es wechseln. Trotzdem sind die Herausgabe und sogar die vermittelte Sitzung mit diesem Credential gesperrt, solange der Server die Ressource des Grants ist. Umgekehrt sagt der Text nichts für einen lesbaren Server mit einem Konto, das `UNVERIFIED` ist. | Entscheidung 2; `SPEC-065`, `SPEC-088` | `spec/specification.md` · „Möglich ist dann allein eine vermittelte Sitzung mit einem Credential, das PAM nicht verwaltet“ (Z. 76) | Für Herausgabe, Wechsel und Sitzung mit verwaltetem Credential das Konto verlangen, dessen Credential genutzt wird: Es darf nicht `UNVERIFIED` sein. Ist nur die Ressource des Grants `UNVERIFIED`, sind Herausgabe und Sitzung zulässig, Schreiben an ihr nicht; wer freigibt, sieht es. Das berührt Frage 1 des ersten Reports nicht, die nur das Konto meint. | Korrektheit |

## Findings — LOW

F-973 und F-974 sind Ergänzungen, die anderen Fehler.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-971 | LOW | **Fehler.** Schreiben, das Zugang weder erweitert noch begrenzt, fällt in LH-FA-12.a und LH-FA-13.a unter keine Regel. Beispiele sind ein fälliger Wechsel (`DUE`) und ein neutraler Auftrag. Fall: Nach der Zusammenfassung verlangt eine neutrale Änderung an einer fremden Ressource weder Eigentum noch Umfang. Die Einzelabschnitte verhindern das, die Übersicht sagt es nicht. | `LH-FA-13`: nur freigegebene Teile werden geändert; LH-FA-07.a, „Anlässe“ | `spec/specification.md` · „**Vor jedem Schreiben, das im Ziel etwas herstellt oder erweitert,** müssen alle Prüfungen bestehen“ (Z. 1723); „Stellt der Aufruf Zugang her oder erweitert er ihn, gelten Grant oder Regel“ (Z. 1699) | Umdrehen: Alle Prüfungen gelten für jedes Schreiben, außer für das, was Zugang nur beendet oder begrenzt, einschließlich der schützenden Wechsel. | Präzision |
| F-972 | LOW | **Fehler.** Vor dem Beginn eines Grants liest PAM die Kennung; kann es das nicht, entsteht nichts Neues. Für eine Ressource, die erst mit diesem Grant angelegt wird, gibt es noch keine. Fall: Wörtlich genommen beginnt der Grant nie, der sie anlegen würde. Außerdem ist bei Klassen mit `presenceGrants = true` schon das Anlegen der Zugang; „erst danach“ stimmt dort nicht. | `LH-FA-01`; Ausnahme „Noch anzulegen“ | `spec/specification.md` · „danach mit der neuen. PAM liest die Kennung vor jeder Freigabe eines Grants, vor seinem Beginn und mindestens einmal je“ (Z. 82); „sieht, dass sie noch nicht besteht. PAM registriert sie nach verifizierter Anlage, und erst danach ist ein Zugang zu“ (Z. 54) | Das Prüfen auf registrierte Ressourcen beschränken. „Erst danach“ durch „erst danach gilt der Grant als bereit“ ersetzen. | Präzision |
| F-973 | LOW | **Ergänzung.** `adapterAccount` hat noch keine Quelle. `SPEC-001` hat kein Feld, das ein Merkmal dafür benennt. `environmentKeys` meint Einstellungen, von denen eine Fähigkeit abhängt, und `SPEC-002` liefert nur Text ohne festgelegte Form. Das Ergebnis ist deshalb immer `UNDETERMINED`. Auch die Tabelle der Antragsarten nennt das Feld nicht. Fall: Ein neues Konto mit zu weiten Rechten wird mit `CONFIRMATION` bestätigt. Beide sehen es als Unterschied, übernommen wird es nicht, und jeder spätere Antrag zeigt es wieder als neu. | Entscheidung 6; `SPEC-001`, `SPEC-002` | `spec/specification.md` · „Bindung bleiben. PAM entnimmt es der Umgebungsabfrage (`SPEC-002`), wenn das Profil dafür ein Merkmal nennt“ (Z. 4392) | Im Profil ein optionales Feld, das einen der `environmentKeys` als dieses Merkmal benennt, und dort die Form des Werts: innerhalb oder die Namen der weiteren Rechte. Bei `CONFIRMATION` und `CONFIGURATION` mit der Umgebung übernehmen. Eine spätere Änderung der Rechte fällt dann als geänderte Zielumgebung auf. | Vollständigkeit |
| F-974 | LOW | **Ergänzung.** Zwei Fälle beim Vergleichen sind offen. Erstens steht nirgends, ob ein Ziel die Kennung selbst vergibt oder ob sie in einem änderbaren Feld steht. Bei einer Ressource ohne BLF-Anteil kann PAM „Wieder die alte“ deshalb nicht entscheiden. Zweitens verlangt ein Wechsel der Quelle das Lesen mit der alten. Nach einer Aktualisierung des Adapters ist die womöglich weg; dann gibt es keinen Weg weiter. | `LH-FA-01`, Boundary; Entscheidung 4 | `spec/specification.md` · „Zeigt die Ressource wieder genau die registrierte Kennung und vergibt das Ziel diese selbst“ (Z. 104); „wechselt sie, liest es unmittelbar vorher mit der alten und“ (Z. 81) | Der Adapter nennt im Profil die Klassen, deren Kennung das Ziel selbst vergibt; ohne Angabe gilt sie als änderbar. Ist die alte Quelle nicht mehr lesbar, gilt die Kennung als geändert, und zwei Personen entscheiden wie sonst. | Vollständigkeit |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-975 | INFO | Nach „Von PAM gelöscht“ trägt die neue Registrierung dieselbe fachliche Kennung, unter „Registrierung beenden“ wird sie nie neu vergeben. Gemeint ist wohl: nie an eine andere Ressource. | `LH-FA-01` | `spec/specification.md` · „Die fachliche Kennung wird nie neu vergeben“ (Z. 134) | Präzision |

## Fragen an den User

Keine neuen. Die drei Fragen aus dem ersten Report (F-956, F-957, F-959) sind weiter offen; der Text setzt die
Empfehlungen in sich stimmig um, bis auf F-970, F-972 und F-974.

## Nicht geprüft

- Stände von open-iam nach `061dc64fe` im Einzelnen; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 0 | 0 | 0 |
| MEDIUM | 2 | 2 | 0 |
| LOW | 4 | 2 | 2 |
| INFO | 1 | – | – |

## Verdikt

Beide HIGH-Findings sind behoben. Vor dem Merge zu beheben sind F-969 (eine begünstigte Person zählt bei der neuen
Kennung mit) und F-970 (die Sperre trifft die Ressource statt des Kontos). Außerdem braucht es vorher die drei
Antworten des Users. Danach genügt eine Nachprüfung der geänderten Stellen.
