# Review-Report: Drittprüfung zur Herausgabe von Credentials — 2026-12-24

**Review-Art:** Plan und Spezifikation — Nachprüfung der Korrekturen zu F-608 bis F-619 in Spezifikation,
Architektur und [ADR-0001](../plan/adr/0001-modulschnitt.md), gegen Lastenheft, Entscheidungen des Users und die
Hard Rules.

**Gegenstand** (Zweig `herausgabe-entwurf`, Basis `69434f4`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `52c5eda31555ebed9ad0c4756ce64b5f57904cdc1fda1b134d035349718dc8c7` |
| `spec/architecture.md` | `a13052b44ae41ff5efb6d195678e9e7de1f20032c05ee0b2c6b215a432f796d7` |
| `spec/specification.md` | `ab9908ff614e94b9eab73e5e8c8020a6492fcbe455316c656b1effa6f98b7696` |

ADR und Architektur sind gegenüber der Zweitprüfung unverändert.

**Vertrag:** open-iam `061dc64fe`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-herausgabe-zweitpruefung` und der Prüfauftrag samt den genannten Abweichungen
- `spec/lastenheft.md`; `AGENTS.md`
- Aus der Spezifikation alle Stellen mit „begünstigt“, dazu LH-FA-07.a, „Restore“, und LH-FA-18.b, „Aktualisierung“
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-596 | behoben | Mit F-608 geschlossen; Rest F-622 |
| F-608 | behoben | Die Definition steht zentral in LH-FA-18.a; eine frühere Zuordnung zählt, solange der Wert gelten kann. Folge der strengen Prüfung: F-620; engere Stellen: F-622 |
| F-609 | behoben | Verbraucher zählen als andere, `GRANT_END` kennt den Verbraucher. Rest: F-624 |
| F-610 | behoben | `unknownHolders` und der Anlass enden erst mit einem nach dem Restore erzeugten Wert |
| F-611 | behoben | `ReplacementApproval` liegt vorher vor und bleibt nach einem Fehlschlag nutzbar. Neue Folge: F-621 |
| F-612 | behoben | Nr. 3 und 4 gelten je Klasse mit `issues`; zwei Personen können den Abgleich schließen |
| F-613 | behoben | Bekannte Übergaben behalten ihre Lease, `UNRESOLVED` folgt „Unbekannte Ausgabe“ |
| F-614 | behoben | Bis zum Verbrauchen gilt die geltende Fassung, danach laufen ihre Fristen weiter |
| F-615 | behoben | `deadline` ist maßgeblich, jeder Prozess setzt den Zustand, späte Antworten ändern ihn nicht |
| F-616 | behoben | LH-FA-18.b, Schritt 1, nennt Person und Reihenfolge. Rest: F-623 |
| F-617 | behoben | `reconstructed` erlaubt fehlende Felder; der Empfang erhält nur noch `PrincipalRef` |
| F-618 | behoben | `BINDING_RETIRING` ist genannt |
| F-619 | behoben | Folge für Workloads ist genannt |

## Die Fragen des Auftrags

- **Neue Fehler durch die Korrekturen?** Ja: F-620, F-621 und F-624.
- **Trägt die erweiterte Definition überall?** Ohne Workloads ändert sie nichts. Mit Workloads trägt sie an allen
  Stellen, die auf sie verweisen; drei Stellen verweisen nicht (F-622).
- **Kann „nicht lesbar“ einschränkende Handlungen blockieren?** Ja, vor allem den Vergleich nach einem Restore, an dem
  alle Entzüge der Bindung hängen (F-620). Nicht betroffen sind Handlungen, die Begünstigte ohnehin dürfen: Verdacht
  melden, Regel zurückziehen, Lease beenden, `REMOVE_SURPLUS`.
- **Tragen die Änderungen an `GRANT_END` mit LH-FA-07.a, „Restore“, Nr. 3 bis 5?** Ja. Der nachgebildete Vorgang
  schließt ab, der Anlass bleibt offen, und PAM beginnt den nächsten Wechsel. Bei `CREDENTIAL_STATE_UNKNOWN` erfüllt
  ihn der angeordnete, denn dessen Wert entsteht danach. Ein vor dem Restore gesicherter Wert erfüllt ihn nie.
- **Stimmen die Dokumente überein?** Ja, bis auf F-623 (b) und F-625.

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| Restore, nachgebildeter Wechsel zu einer schon herausgegebenen Generation | Kenntnis Unbekannter bleibt bis zum nächsten Wechsel: geht auf |
| Restore, Zuordnung eines Workloads nicht lesbar | Kein Vergleich, Entzüge warten: F-620 |
| Restore, Genehmigung war offen und ist inzwischen verbraucht | Zweite Ausgabe: F-621 |
| Ersatz scheitert am Speicher | Genehmigung bleibt nutzbar: geht auf |
| Ein Prozess fällt in `DELIVERING` aus, ein anderer läuft | Nach `deadline` `UNCONFIRMED`, Lease wird widerrufen: geht auf |
| `issue` antwortet nach `deadline` | Wert verworfen, Lease gesucht und beendet: geht auf |
| Workload ist Verbraucher und Empfänger, Grant endet | Ein Wechsel erfüllt den Anlass: geht auf |
| P wird dem Workload nach der Herausgabe entzogen | Bleibt begünstigt, solange der Wert gelten kann: geht auf |
| Aktualisierung ohne Nachweis für alte Leases | Neue Leases entstehen weiter: F-623 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-620 | MEDIUM | **Fehler: „Nicht lesbar“ hält auch Entzüge an.** Ist die jetzige Zuordnung eines Workloads nicht lesbar, nimmt PAM die Handlung nicht an. Die Definition gilt aber auch für Handlungen, die nur einschränken oder Entzüge erst ermöglichen. Fall: Nach einem Restore ist die Identitätsverwaltung der Anwendung noch nicht erreichbar, und ein Workload hat einen Grant an der Bindung. PAM nimmt keinen Vergleich der Stände an. `NO_COMPARER` schreibt es auch nicht, denn niemand ist als begünstigt erkannt. Der Betreiber darf die Zugänge nicht zuordnen, und alle Entzüge der BLF an der Bindung warten ohne Frist. Ebenso stehen „Mit Rest stilllegen“, das Aufgeben und der Abbruch eines Wechsels. Ist der Workload gelöscht und liefert die Quelle dazu nichts mehr, bleibt es dabei. | `LH-FA-10`, `LH-FA-17`, `LH-QA-04`; `SPEC-052` | `spec/specification.md` · „ist sie nicht lesbar, nimmt es die Handlung nicht an“ (Z. 978); `spec/specification.md` · „Fehlt eine Antwort, wartet die Zuordnung ohne Frist, und PAM eskaliert“ (Z. 1294); `spec/specification.md` · „`NO_COMPARER` schreibt PAM selbst, sobald jede Person“ (Z. 2620) | Nur dort ablehnen, wo die Handlung Zugang ermöglicht: Herausgabe- und Wechselregel freigeben, Ersatz genehmigen, verlorene Kennung anzeigen. Sonst wie bei fehlender Angabe nach einem Restore: „Ist sie nicht lesbar, zählen die an Übergaben festgehaltenen Zuordnungen; PAM weist darauf hin, und jede handelnde Person erklärt ausdrücklich, nicht begünstigt zu sein (`declaredNotBenefiting`).“ `SPEC-039` nennt das Feld bisher nur für den Restore und braucht den zweiten Fall. Dazu: Für einen Workload, den es nicht mehr gibt, ist die jetzige Zuordnung leer, nicht unlesbar | Entzüge blockiert |
| F-621 | MEDIUM | **Fehler: Eine verbrauchte Genehmigung lebt nach einem Restore wieder auf.** `ReplacementApproval` ist jetzt ein eigener Datensatz und wird mit der Sicherung zurückgesetzt. Fall: Die Sicherung enthält eine Genehmigung in `OPEN`. Danach wird der Ersatz ausgegeben, dann folgt der Restore. Die verlorene Übergabe bildet PAM als `UNCONFIRMED` nach; der Empfänger nennt die Genehmigung noch einmal und erhält denselben Wert erneut, ohne neue Entscheidung. Ist die Ausgabe des Ersatzes nicht belegt, fällt das niemandem auf. | `LH-FA-17` (verbrauchte Übergabe), Entscheidung 4 des Users | `spec/specification.md` · „Er erhält dieselbe Generation nur als Ersatz, eine neue nach einem abgeschlossenen Wechsel“ (Z. 186); `spec/specification.md` · „`ReplacementApproval` ist mit dem Verbrauchen des Ersatzes `USED`“ (Z. 2882) | In „Restore“ Nr. 1 ergänzen: „Jede Genehmigung eines Ersatzes in `OPEN` ist danach `EXPIRED`.“ Für Freigabeanträge gilt das schon (LH-FA-18.a, „Restore“, Nr. 3) | Einmaligkeit nach Restore |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-622 | LOW | **Fehler.** Drei Stellen beschreiben Begünstigte selbst und verweisen nicht auf die Definition: die Freigabe einer Übernahme, `SPEC-037` und `RESET_VALUE`/`RECREATE`. Sie nennen nur, wen ein Grant begünstigt. Ob das bei einem Workload die zugeordneten Personen meint, bleibt offen. Fall: P ist W zugeordnet, W hat einen Grant an dem Konto, und P gibt dessen Übernahme frei. | Entscheidung des Users zu F-596; `LH-FA-03` | `spec/specification.md` · „ausgeschlossen, wer durch einen gültigen oder beantragten Grant an dieser Ressource begünstigt ist“ (Z. 1073); `spec/specification.md` · „jede Person, die ein gültiger oder beantragter Grant an der Ressource begünstigt“ (Z. 2567); `spec/specification.md` · „Ausgeschlossen ist, wer durch einen Grant an der Ressource begünstigt ist“ (Z. 638) | In der Definition ergänzen: „Begünstigt ein Grant einen Workload, begünstigt er an jeder Stelle dieser Spezifikation auch die ihm zugeordneten Personen.“ Die drei Stellen bleiben dann unverändert | Engere Fassungen |
| F-623 | LOW | **Ergänzung.** Das Ende aller Leases vor einem Wechsel ist an zwei Stellen nicht zu Ende geführt. (a) Aktualisierung: Der Austausch wartet auf das Ende der Leases, aber nichts hält neue auf. Empfänger mit gültigem Grant fordern sofort wieder an, wie PAM selbst anzeigt. (b) Nachfolge: LH-FA-18.b sagt zu, dass bestehende Zugriffe ohne Unterbrechung bleiben; für Leases stimmt das nicht mehr. | `LH-FA-18` | `spec/specification.md` · „vorher eine berechtigte Person deren Ende an, und der Austausch wartet darauf“ (Z. 1512); `spec/specification.md` · „Bestehende Zugriffe bleiben ohne Unterbrechung“ (Z. 1544) | (a): „… zieht vorher eine berechtigte Person die Herausgaberegeln für dynamische Credentials zurück und ordnet das Ende der Leases an“. Das Zurückziehen beendet nur neue Herausgaben, und die Fristen laufen weiter. (b): „… ohne Unterbrechung, außer über dynamische Credentials: Deren Leases enden vorher (LH-FA-06.a).“ | Neue Leases, Zusage |
| F-624 | LOW | **Fehler.** Die Ausnahme für den Verbraucher, der selbst der Empfänger ist, lässt sich beim Freigeben nicht prüfen. Die Herausgaberegel nennt keine Empfänger; ob der Verbraucher später anfordert oder jemand anderes, ist dann offen. PAM müsste also jede oder keine solche Regel abweisen. | Entscheidung 5 des Users; `SPEC-053` | `spec/specification.md` · „PAM weist deshalb eine Regel mit `EXCLUSIVE` ab, die ein Konto mit einem solchen Verbraucher erfasst“ (Z. 104) | Einheitlich: „Ein Verbraucher der Wechselregel zählt immer als anderer. PAM weist eine Regel mit `EXCLUSIVE` ab, die ein Konto mit Verbrauchern erfasst.“ Wer Verbraucher und Empfänger zugleich ist, nutzt `SHARED`; `GRANT_END` deckt das schon ab | Nicht prüfbar |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-625 | INFO | **Ergänzung.** `ReplacementApproval` nennt als einziger neuer Datensatz keinen `tenantId`, und der Text sagt nicht, dass das Ende des Grants sie auf `EXPIRED` setzt, nur dass sie bis dahin gilt. | `SPEC-054`; `LH-QA-02` | `spec/specification.md` · „approvalId: UUID, replaces: UUID, grantId: UUID“ (Z. 2857) | Schema |

## Fragen an den User

Keine.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Frühere Zuordnung nur bei noch geltendem Wert | Trägt; ein beendeter Wert gibt niemandem mehr Zugang |
| Zustände der Übergabe | Jeder hat einen Ausgang, auch ohne Neustart |
| `HandoverInfo` mit `PrincipalRef` | Gibt keine Personenkennungen mehr weiter; `ActingPerson` enthält den Principal |
| `EXPOSURE_END` für Bindung und Klasse | Von `SPEC-054` gedeckt und erst zulässig, wenn kein Aufruf mehr wirken kann |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen |

## Nicht geprüft

- Der Vertrag für Sitzungen; konkrete Credential-Dienste; ein Build.
- Stände von open-iam nach `061dc64fe`.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 2 |
| LOW | 3 |
| INFO | 1 |

## Verdikt

F-608 bis F-619 und F-596 sind behoben. Vor dem Commit sind F-620 und F-621 zu beheben, zusammen wenige Sätze; F-622 bis
F-624 sollten mitgehen, F-625 ist freigestellt. Danach genügt eine kurze Prüfung dieser Stellen.
