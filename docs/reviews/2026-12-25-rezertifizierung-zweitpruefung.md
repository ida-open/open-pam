# Review-Report: Zweitprüfung des Entwurfs zur Rezertifizierung — 2026-12-25

**Review-Art:** Plan und Spezifikation — Nachprüfung zu F-749 bis F-762, gegen Lastenheft, Entscheidungen des Users und
die Hard Rules.

**Gegenstand** (Zweig `rezertifizierung-entwurf`, Basis `main` `b13605c`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `c0810f0da40710065cb76c1544f4397993667db62371abf3ff341da12c239bcf` |
| `docs/plan/adr/README.md` | `5c7393d4bd71fc9ab527240ddd8530efeabcd34b50e153e47e83666e5d2e7d77` |
| `spec/architecture.md` | `9996b94b2bfa99f4e3799d1feb5d5c7d7d30ddf3a34d3d449b562fe94c1c83dd` |
| `spec/specification.md` | `ae01cabcd3863d15a7559eb6c357d71162eccf6189bdfa6baeaba9e891c593c9` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag mit den vier neuen Entscheidungen, `git diff HEAD` und der Report
  `2026-12-25-rezertifizierung-entwurf.md`
- Aus der Spezifikation LH-FA-15.a, `SPEC-097` bis `SPEC-100`, `SPEC-006`, `SPEC-034`, `SPEC-091` und die berührten
  Stellen in LH-FA-02.a, 03.a, 06.a, 08.a, 09.a, 18.a und 18.b
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Stand der früheren Findings

| ID | Stand | Anmerkung |
|---|---|---|
| F-749 | behoben | „Ruhen“ ist eindeutig, die vier Abschnitte verweisen darauf. Rest an der Grenze zu Laufendem: F-767 |
| F-750 | im Kern behoben | Ausnahme für den Notfall steht da. Rest: F-765 |
| F-751 | im Kern behoben | `graceAfterOutage` ist besser als mein Vorschlag, weil der Plan die Dauer selbst nennt. Rest: F-763 |
| F-752 | behoben | Pläne, Fristen, Überprüfungen und Ruhen gehen über. Einträge mit `objectId`: F-769 |
| F-753 | behoben | `endGrants` auch bei `END`; `contested` samt Eskalation. Weiterer Verlauf: F-766 |
| F-754 | behoben | Mit dem Ablauf entsteht sofort eine neue Überprüfung |
| F-755 | behoben | `dueAt` bleibt oder wird früher; Folge meines Vorschlags: F-768 |
| F-756 | behoben | Gruppen „nicht feststellbar“, nicht lesbar geregelt |
| F-757 | behoben | Liste ergänzt, fehlender Beleg wird angezeigt |
| F-758 | behoben | Grund sichtbar, alte Vorlage zählt nicht |
| F-759 | behoben | `REVIEW_LAPSED` |
| F-760 | behoben | Letzte Bestätigung in der Kette zählt |
| F-761 | behoben | Meldung an `notify` |
| F-762 | im Kern behoben | `BINDING` als Art. Maßgeblicher Antrag: F-764, Begünstigte: F-770 |

## Entscheidungen dieser Runde

| Nr. | Umsetzung |
|---|---|
| 1, Notfallweg | Umgesetzt; laufender Notfall und Bereitschaft: F-765 |
| 2, Nachfrist | Umgesetzt; bei nicht lesbarer Zuordnung ohne Grenze: F-763 |
| 3, Ausschlüsse | Umgesetzt; bei Bindungen unbestimmt: F-770 |
| 4, Bindungen | Umgesetzt; Frist und Digest: F-764 |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| Ruhende Vorgabe: Zurückziehen, gegenseitige Freigabe, Neubewertung, `SCHEDULED` | Gilt dort weiter: geht auf |
| Verlängerung unter ruhender Vorgabe | Neuer Antrag, also abgewiesen: geht auf |
| Neue Notfallregel, während eine nötige Regel ruht | Nicht freigebbar, weil sie eine geltende verlangt: geht auf |
| Nachfrist bei wiederholten Ausfällen von PAM oder Audit | Jeder Ausfall gibt höchstens `graceAfterOutage`: geht auf |
| Nachfrist bei mehreren Plänen | Die kürzeste gilt: geht auf |
| Nachfrist und Restore | Überprüfung entsteht neu mit `decideWithin`, eine alte Nachfrist zählt nicht: geht auf |
| Ausschlüsse und Entscheidung 4 der ersten Runde | Wer genehmigt oder freigegeben hat, erfüllte die Ausschlüsse damals; ausgeschlossen ist er nur, wenn sich das geändert hat: kein Widerspruch |
| Bestätigung zählt für „Gegenseitige Freigabe“ | Schließt das wechselseitige Bestätigen: geht auf |
| Bindung ohne BLF-Anteil | Hat ebenfalls einen Freigabeantrag; Ausnahmen wie F-764 |
| Nachfolge einer beanstandeten Bindung | Die alte ist stillgelegt, die neue neu freigegeben: geht auf; Anzeige F-769 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-763 | MEDIUM | **Fehler: Die Nachfrist kann unbegrenzt laufen.** Eine nicht lesbare Mitgliedschaft oder Zuordnung zählt als Hindernis, sobald PAM deshalb eine Bestätigung abgewiesen hat, und endet erst, wenn sie wieder lesbar ist. Fall: Die Gruppenquelle liefert dauerhaft `UNREADABLE`. Eine Person versucht einmal zu bestätigen und wird abgewiesen. Danach läuft die Frist nie ab: Die Herausgaberegel gilt über Monate ungeprüft weiter, statt zu ruhen. Das gilt auch, wenn eine andere, einzeln genannte Person jederzeit bestätigen könnte, und auch, wenn die abgewiesene Person gar nicht zur Gruppe gehört, denn das ist gerade nicht feststellbar. | Entscheidung 2 dieser Runde (kurze Nachfrist); `LH-FA-15` | `spec/specification.md` · „Zuordnung, wenn PAM deshalb eine Bestätigung dieses Objekts abgewiesen hat“ (Z. 1328); `spec/specification.md` · „wieder lesen kann.“ (Z. 1329) | Für dieses Hindernis eine Obergrenze: „Wegen einer nicht lesbaren Mitgliedschaft oder Zuordnung endet die Frist spätestens `graceAfterOutage` nach dem ursprünglichen Ablauf.“ Bei Ausfall von PAM oder Audit und unklarer Zeit bleibt es beim Ende des Hindernisses, denn dort kann niemand bestätigen. Frage 1 | Nachfrist |
| F-764 | MEDIUM | **Fehler: Eine Routinebestätigung erneuert die Frist einer Bindung, ohne dass jemand die Ausnahmen sieht.** Maßgeblich ist der Antrag in `approvedRequestId`, also der zuletzt freigegebene jeder Art. Eine `CONFIRMATION` übernimmt die Ausnahmen nicht. Legt PAM in der BLF nichts vor, sind `unguardedClasses` und `unprovenOperations` im Antrag leer, auch bei `APPROVAL`, wenn nur `required` wechselt. Angezeigt werden nur Unterschiede. Fall: Nachweise werden alle drei Monate mit einer `CONFIRMATION` erneuert, `interval` ist ein halbes Jahr. Die Ausnahmen werden nie überprüft. Dieselbe `CONFIRMATION` beendet auch eine Beanstandung nach `END`, falls sie als neue Freigabe zählt. | Entscheidung 4 dieser Runde; `SPEC-034` | `spec/specification.md` · „des Antrags, den `approvedRequestId` nennt (`SPEC-006`, `SPEC-034`), samt den Ausnahmen“ (Z. 4331); `spec/specification.md` · „Führt die BLF keine vorgelegte Fassung, ist dort nichts freizugeben, und alle vier Angaben sind leer“ (Z. 3215) | „Die Frist und eine Beanstandung enden nur mit einer Freigabe der Art `APPROVAL` oder `CONFIGURATION`, bei der PAM beiden Personen die geltenden Ausnahmen vollständig zeigt.“ Der Digest umfasst den geltenden Stand der Bindung mit den Ausnahmen aus dem letzten freigegebenen Antrag, der `blfVersion` nennt. Ändert ihn eine `CONFIRMATION`, ist eine Entscheidung `REVIEW_STALE`, die Überprüfung bleibt aber offen | Bindung |
| F-765 | MEDIUM | **Fehler: Die Ausnahme für den Notfall trägt an zwei Stellen nicht.** (a) Sie gilt für die Nutzung, `endGrants` aber für alle bestehenden Grants. Fall: Während eines Notfalls über ein bereitgestelltes Recht läuft die Überprüfung der Abbildung ab, der Plan nennt `endGrants`. Der Notfall-Grant endet mitten im Einsatz. (b) Sie gilt für Auslösungen, nicht für die Prüfung der Bereitschaft. Fall: Der Weg wurde genutzt und ist wieder `FREE`. Die folgende Prüfung verlangt die Voraussetzungen des Zugangs, die ruhende Regel gilt dafür nicht, und der Weg wird nie wieder bereit. | Entscheidung 1 dieser Runde; `LH-FA-09` | `spec/specification.md` · „bleibt sie für Auslösungen einer geltenden, nicht ruhenden Notfallregel nutzbar“ (Z. 1302); `spec/specification.md` · „Bestehende Grants, auch in `SCHEDULED`, enden mit `endGrants`“ (Z. 1297) | (a) „`endGrants` beendet nach einer ausgebliebenen Entscheidung keinen Notfall-Grant.“ (b) „… für Auslösungen und für die Prüfungen des Wegs“. Eskaliert wird weiter nur die Nutzung | Notfall |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-766 | LOW | **Fehler.** Was nach dem Ruhen oder der Beanstandung mit der Überprüfung geschieht, ist offen. `interval` zählt ab der letzten Bestätigung und ist schon abgelaufen. Fall 1: Nach `END` einer Wechselregel eröffnet PAM deshalb sofort die nächste Überprüfung, eine andere Person bestätigt, und die Beanstandung ist womöglich erledigt, ohne dass zwei Personen gehandelt haben. Fall 2: Eine mangels Entscheidung ruhende Herausgaberegel bleibt für den Notfall nutzbar. Stellt eine prüfende Person danach Missbrauch fest, gibt es keine offene Überprüfung für ihr `END`. | Entscheidung 7 der ersten Runde; `SPEC-098` | `spec/specification.md` · „und PAM eröffnet mit dem Ablauf sofort eine neue Überprüfung“ (Z. 1288); `spec/specification.md` · „`suspendedBy` nennt die Überprüfung“ (Z. 4326) | „Für ein ruhendes oder beanstandetes Objekt eröffnet PAM keine Überprüfung. Ruht es mangels Entscheidung, darf eine prüfende Person `END` nachholen; dann entfällt die Ausnahme für den Notfall.“ | Verlauf |
| F-767 | LOW | **Fehler.** „Laufende bleiben“ ist weiter als beim Zurückziehen. Dort muss die Fassung bis zum Verbrauchen und bis `authorize` die geltende sein. Fall: Eine prüfende Person beendet eine Herausgaberegel wegen Missbrauchs. Eine angeforderte, noch nicht verbrauchte Übergabe zählt als laufend, und PAM gibt den Wert danach noch heraus. | LH-FA-06.a, „Herausgaberegel“; LH-FA-08.a | `spec/specification.md` · „Keine neue Herausgabe oder Sitzung beginnt, auch nicht unter einem bestehenden Grant“ (Z. 1299); `spec/specification.md` · „Bis zum Verbrauchen muss die Fassung, unter der eine Übergabe“ (Z. 296) | „Laufend ist eine Übergabe ab dem Verbrauchen und eine Sitzung ab `authorize`, wie beim Zurückziehen.“ | Laufendes |
| F-768 | LOW | **Fehler.** Eine neue Fassung des Plans kann eine offene Überprüfung sofort ablaufen lassen. Das folgt aus meinem Vorschlag zu F-755. Fall: Die Überprüfung ist seit zehn Tagen offen, `decideWithin` sinkt von 30 auf fünf Tage. Das frühere `dueAt` liegt schon zurück; mit der Freigabe enden Grants und ruhen Regeln, ohne dass die prüfenden Personen die kürzere Frist kannten. Dasselbe gilt für einen weiteren Plan mit kürzerer Frist. | `LH-FA-15` | `spec/specification.md` · „Eine offene Überprüfung behält dabei ihr `dueAt` oder bekommt ein früheres“ (Z. 1233) | „… oder bekommt ein früheres, frühestens das neue `decideWithin` nach der Freigabe.“ Verlängern kann das die Frist nicht, weil das alte `dueAt` die Obergrenze bleibt | Geänderter Plan |
| F-769 | LOW | **Fehler.** Regeln, die PAM bei einer Nachfolge nicht übersetzt, soll der Plan ab ihrer Freigabe erfassen. Nennt er sie über `objectId`, geht das nicht, denn die neue Regel hat eine andere Kennung. Fall: Ein Plan nennt genau eine Notfallregel. Nach der Nachfolge erfasst er nichts mehr. Auch dass die alte Regel ruhte und warum, sieht niemand, der die neue freigibt; so lebt eine beendete Regel unter neuer Bindung wieder auf. | LH-FA-18.b, „Nachfolge“; Entscheidung 8 der ersten Runde | `spec/specification.md` · „beginnen nicht neu. Die neue Bindung und Regeln, die PAM nicht übersetzt“ (Z. 1318); `spec/specification.md` · „ReviewScope { kind: ReviewObjectKind“ (Z. 4293) | PAM zeigt beim Vorlegen und Freigeben der Nachfolge jeden Plan, dessen Einträge danach nichts mehr erfassen, und jede Regel der alten Bindung, die ruht oder beanstandet ist, samt Grund. Es bleibt bei der Anzeige, wie bei Regeln, die eine auslösende Person freigab | Nachfolge |
| F-770 | LOW | **Fehler.** Wer durch eine Bindung begünstigt ist, steht nirgends. Für Vorgabe und Abbildung sagt der Text es; die Freigabe einer Bindung schließt nur die antragstellende Person aus. Fall: Jede Person mit einem Grant an irgendeiner Ressource der Bindung wäre ausgeschlossen, oder niemand. Davon hängt ab, wer bestätigen und wer den Plan freigeben darf. | Entscheidung 3 beider Runden | `spec/specification.md` · „Bestätigen darf nicht, wer durch das Objekt begünstigt ist“ (Z. 1266); `spec/specification.md` · „Eine andere berechtigte Person gibt genau diesen Antrag frei oder lehnt ihn ab“ (Z. 1417) | Festlegen, Frage 2. Mein Vorschlag: nur dieselben Ausschlüsse wie bei der Freigabe der Bindung, also die antragstellende Person | Begünstigte |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-771 | INFO | **Ergänzung.** Der Satz, wer durch eine Vorgabe oder Abbildung begünstigt ist, steht in LH-FA-15.a nicht mehr; für Vorgaben ergibt es sich aus LH-FA-02.a. Offen ist auch, ob die Person bestätigen darf, die die geltende Fassung nur vorgelegt hat. Nach den Ausschlüssen beim Freigeben darf sie es nicht. Vorschlag: beides in einem Halbsatz nennen. | Entscheidung 3 dieser Runde | `spec/specification.md` · „Außerdem gelten dieselben Ausschlüsse wie beim Freigeben des Objekts oder“ (Z. 1268) | Ausschlüsse |

## Fragen an den User

1. **Obergrenze der Nachfrist (F-763).** Soll die Nachfrist bei einer nicht lesbaren Gruppe oder Zuordnung auch dann
   enden, wenn sie weiter nicht lesbar ist? Mein Vorschlag: ja, spätestens `graceAfterOutage` nach dem ursprünglichen
   Ablauf. Danach tritt die Folge des Plans ein; Notfallwege bleiben nach Ihrer Entscheidung 1 nutzbar.
2. **Wer darf eine Bindung bestätigen? (F-770)** Soll nur ausgeschlossen sein, wer den Freigabeantrag gestellt hat, wie
   bei der Freigabe, oder jede Person mit einem Zugang über die Bindung? Mein Vorschlag: nur die antragstellende, denn
   sonst fehlen oft zulässige Personen, und die Bindung selbst gibt niemandem Zugang.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Codes `SPEC-099`, `SPEC-100` und `REVIEW_LAPSED` | Stimmen mit dem Text überein |
| Architektur, ADR und Index | Passen; kein Verweis auf ADR, Slice oder Welle in `spec/` |
| Restore-Liste und LH-FA-18.b, „Übergang“ | Nennen Pläne, Überprüfungen und Ruhen |

## Nicht geprüft

- Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 3 |
| LOW | 5 |
| INFO | 1 |

## Verdikt

Noch nicht bereit für den Commit. F-763 bis F-765 sind vorher zu beheben; F-763 braucht zuerst die Antwort auf Frage 1.
Die LOW-Findings sind kleine Ergänzungen und sollten mitgehen, F-770 nach der Antwort auf Frage 2. Eine gezielte
Nachprüfung der geänderten Absätze genügt danach.
