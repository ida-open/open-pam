# Review-Report: Zweitprüfung zu Audit und Betriebssteuerung — 2026-12-25

**Review-Art:** Plan und Spezifikation — Zweitprüfung des Entwurfs zu LH-FA-16 in Spezifikation, Architektur und
[ADR-0001](../plan/adr/0001-modulschnitt.md), gegen Lastenheft, Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `audit-entwurf`, Basis `2e74ed2`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `ecb0b058d0d36522fd692631ad12ce3be540563f97c19323d79418b1d2041e9d` |
| `docs/plan/adr/README.md` | `cffb1e6360e418f15bd0043d689c21ab5bbd5dec32c3245d9d02e6022f475a67` |
| `spec/architecture.md` | `178eb30f2d95baa6273896c188b4429b08b7836a907e1fac55f73d00aeba03f0` |
| `spec/specification.md` | `5fb4863f48ea5c66ef8ecd2c7d96baf54995a8633f4599f9b18287ff0b86f5f4` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag mit den drei neuen Entscheidungen, `git diff HEAD` und der Report `2026-12-25-audit-entwurf.md`
- Aus der Spezifikation LH-FA-16.a, `SPEC-108` bis `SPEC-114` und die berührten Stellen in LH-FA-08.a, 09.a, 15.a, 18.a
  und 18.b
- Aus open-iam am Stand `061dc64fe` SPEC-446 Nr. 7, 482, 676 Nr. 1, 677 Nr. 1 und 5
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Stand der früheren Findings

| ID | Stand | Anmerkung |
|---|---|---|
| F-804 | behoben | Reste bei gesicherten Nachweisen und bei ruhenden Objekten: F-833, F-834 |
| F-805 | behoben | `secures` und `UNSECURED` tragen; Nummerierung: F-832 |
| F-806 | behoben | Schließen entfernt die Vormerkung; Umfang der Sperre: F-828 |
| F-807 | im Kern behoben | Meldungen fehlen: F-838 |
| F-808 | behoben | Gleich mit LH-FA-02.a und „Zuordnung nicht lesbar“ |
| F-809 | im Kern behoben | Dauerhafter Vermerk fehlt: F-830 |
| F-810 | im Kern behoben | Reihenfolge des Nachweises: F-831 |
| F-811 | im Kern behoben | Ein Fall fehlt in der Liste: F-835 |
| F-812 | behoben | Neutrale wie erweiternde Aufträge: stimmig |
| F-813 | behoben | Grenze und Pflicht genannt |
| F-814 | im Kern behoben | Ergebnis ohne Prüfung: F-839 |
| F-815 | behoben | Umfang von „Länger bleibt“: F-834 |
| F-816 | behoben | `causedBySequence` |
| F-817 | behoben | Folge bei langer Lücke: F-837 |
| F-818 | im Kern behoben | Ende des Zählers: F-840 |
| F-819 | behoben | Stufe, Zustellung, Frist und Neustart geregelt |
| F-820 | behoben | Folge nach einem Restore: F-829 |
| F-821 | behoben | — |
| F-822 | im Kern behoben | Aufzeichnung nur wegen des Grants: F-836 |
| F-823 | im Kern behoben | F-828 und F-829 |
| F-824 | behoben | Text, Code, Architektur und ADR gleich |
| F-825 | behoben | — |
| F-826 | im Kern behoben | Vertrag fehlt: F-841 |
| F-827 | behoben | — |

## Entscheidungen des Users

| Entscheidung | Umsetzung |
|---|---|
| Offene Lücke sperrt Neues, Schutz und Notfall bleiben | Umgesetzt, aber zu weit: F-828 |
| Auch nach jedem Restore | Umgesetzt; schließbar ist sie oft nicht: F-829 |
| Veränderter oder fehlender Nachweis hält nichts auf | Umgesetzt, `INVALID` sperrt nicht |
| Löschen eines Mandanten | Umgesetzt |
| Notfall ohne Empfänger für Eskalationen | Umgesetzt in Text, Code, Architektur und ADR |
| Die acht früheren | Weiter umgesetzt |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| Schließen einer Lücke, die selbst vorgemerkte Nachweise nennt | Eine Transaktion, eigener Nachweis tritt an ihre Stelle: geht auf |
| `ReleaseCheck` nach dem Ende ohne Aufzeichnung | `SUPERSEDED`, weil PAM eine neuere Änderung führt: geht auf |
| „Letzter Bedarf“ | Die Löschfreigabe folgt erst der nachgeholten Aufzeichnung: geht auf |
| Neuer Grant für dieselbe Ressource | Erst nach dem Nachholen möglich, beim Notfall holt PAM zuerst auf: geht auf |
| Eskalation nach Absturz | Zustellung vor dem Senden festgehalten, gleiche `messageId`: geht auf |
| Löschnachweis (`removed`) ohne Frist in der BLF | Bleibt auf Dauer, trägt aber nur Kennungen: zulässig |
| Gemeinsame Höchstdauer nach dem Löschen | Der Zeitraum bleibt ohne Begründung erhalten: geht auf |
| Architektur, ADR, Index, Codes, Historie | Stimmen mit dem Text überein, außer F-841 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Beide sind Fehler.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-828 | MEDIUM | **Fehler.** Eine offene Lücke hält auch auf, was keinen Zugang gibt. Nr. 2 gilt weiter und schließt Anträge und jedes Feststellen aus; zugelassen sind nur Anzeigen und das Schließen. Nach jedem Restore besteht eine Lücke, die mit dem Abgleich geschlossen werden soll. Der Abgleich braucht aber genau das Ausgeschlossene: den Vergleich der Stände, `PROCESS_ENDED`, `EXPOSURE_END`, nachgereichte Belege und Freigabeanträge. Fall: Der Vergleich lässt sich nicht festhalten, also ordnet der Betreiber keine Zugänge zu, und die Entzüge der BLF laufen nicht. Schließen die Personen die Lücke vorher, geschieht es ohne den Abgleich. | Entscheidung zu Frage 1: gesperrt ist Neues; LH-FA-18.a, „Restore“ Nr. 1 | `spec/specification.md` · „Nr. 2 gilt weiter, bis zwei Personen sie geschlossen haben“ (Z. 1649); `spec/specification.md` · „eine Lücke fest; zwei Personen schließen sie mit dem Abgleich“ (Z. 1750) | In Nr. 5: „Bis zwei Personen sie geschlossen haben, bleibt aus, was Zugang ermöglichen, verlängern oder erweitern kann. Alles andere ist zulässig, denn das Audit nimmt es an.“ Dazu im Absatz „Restore“: „Der Abgleich läuft trotz der Lücke; die Restore-Sperre gibt PAM erst nach dem Schließen frei. Die Lücke entsteht nur in wiederhergestellten Mandanten und je `restoreId` einmal.“ | Blockade |
| F-829 | MEDIUM | **Fehler.** Die Lücke nach einem Restore kann niemand schließen. Sie betrifft alles seit der Sicherung, und PAM kennt die Beteiligten nicht. Also muss jede der beiden Personen erklären, im ganzen Mandanten weder begünstigt zu sein noch in dieser Zeit gehandelt zu haben. Fall: Die Sicherung ist einen Tag alt, und jede berechtigte Person hat seither etwas genehmigt oder angezeigt. Niemand darf schließen, und Neues bleibt auf Dauer gesperrt. | Entscheidungen 1 und 3; Entscheidung zu Frage 1 | `spec/specification.md` · „Personen ausdrücklich, weder begünstigt zu sein noch gehandelt zu haben“ (Z. 1747) | Für die Lücke nach einem Restore eigene Regel, je nach Antwort auf Frage 1: „Hier genügt, dass die beiden verschieden sind und jede in der Zeit der Lücke eigene Handlungen und Vorteile angibt, soweit sie sie kennt; PAM hält das im Nachweis fest.“ | Personen |

## Findings — LOW

Fehler sind F-830 bis F-840, Ergänzung ist F-841.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-830 | LOW | **Fehler.** Das Ende eines Grants ohne Aufzeichnung in der BLF hat keinen dauerhaften Vermerk. Fall: PAM startet neu, bevor es sie nachgeholt hat. Beim Aufbau übergibt es seine lebenden Bedarfe; nennt es den beendeten nicht als entfallen, weicht der Stand der BLF ab, sie stellt keinen Vollständigkeitsbeleg aus und hält Entzüge zurück. Der Text nennt außerdem nur das Ende eines Grants, nicht die Rücknahme einer Teilbereitstellung und andere entfallene Bedarfe. | `open-iam:SPEC-676` Nr. 1 a) (3); LH-FA-04.a | `spec/specification.md` · „hält PAM das Ende des Grants ohne sie fest und holt sie nach“ (Z. 1643) | „… hält PAM das Ende des Bedarfs fest und merkt die Aufzeichnung dauerhaft vor. Beim Aufbau nach dem Start nennt es jeden so vorgemerkten Bedarf in `removed`.“ | Neustart |
| F-831 | LOW | **Fehler.** Beim Nachholen reiht sich jeder weitere Nachweis hinten ein, auch der einer Notfallauslösung. Nach „Notfall“ braucht sie dann keinen Ersatznachweis. Zusammen begänne ein Notfall ohne gesicherten Nachweis. Offen ist auch, ob ein Eintrag, den schon eine Lücke nennt, die folgenden aufhält; dann würde bis zum Schließen gar nichts mehr nachgetragen. | Grundsatz „Kein Zugang ohne Nachweis“; `LH-FA-09` | `spec/specification.md` · „weitere Nachweis reiht sich dahinter ein. Zähler von Abweisungen“ (Z. 1647) | „… reiht sich dahinter ein, außer dem einer Auslösung, der sofort gesichert wird. Einträge, die eine Lücke nennt, überspringt PAM.“ | Reihenfolge |
| F-832 | LOW | **Fehler.** Auch `UNSECURED` bekommt eine lückenlose Nummer je Mandant. Sie entsteht in Transaktionen der BLF, nachdem diese ihre Ressource gesperrt hat. PAM sperrt sonst umgekehrt: erst eigene Datensätze, dann über `record` die Ressource. Fall: Ein Widerruf und eine Antwort des `DriftHandler` warten aufeinander; beide werden wiederholt, unter Last immer wieder. | `open-iam:SPEC-446` Nr. 7 d) | `spec/specification.md` · „`sequence` zählt je Mandant lückenlos. PAM entfernt“ (Z. 4880) | `sequence` optional; „lückenlos nur bei `MISSING_EVENT`. `UNSECURED` trägt stattdessen seine `evidenceId` und braucht keine Reihenfolge.“ | Sperrreihenfolge |
| F-833 | LOW | **Fehler.** Ein sichernder Nachweis kann vor dem gesicherten gelöscht werden. „Länger bleibt …“ folgt nur den Ursachen, nicht `secures`. Fall: Ein Nachweis mit `BLF_EVENT` bleibt, weil sein Grant noch läuft; der Nachweis, der ihn sichert, ist abgelaufen und gelöscht. Die nächste Prüfung meldet den verbleibenden als ungesichert. | Entscheidung 5; F-804, F-805 | `spec/specification.md` · „eine ungeprüfte Auslösung oder ein offener Befund beruht, samt der Kette dorthin“ (Z. 1694) | „… samt der Kette dorthin und den Nachweisen, die sie in `secures` nennen“ | Aufbewahrung |
| F-834 | LOW | **Fehler.** Einiges, was später noch gebraucht wird, fehlt unter „Länger bleibt“. Ein ruhendes Objekt gilt nicht, wird aber bei der neuen Freigabe mit Person und Grund des Beendens gezeigt. Ebenso fehlen beanstandete Regeln, die Sperre nach `NOT_JUSTIFIED` und offene Vorgänge ohne Grant, etwa ein Credential-Wechsel oder eine Übernahme. Fall: Die Regel ruht länger als die Frist; Nachweis und Begründung sind gelöscht, und wer sie neu freigibt, sieht den Grund nicht mehr. | LH-FA-15.a, „Verspätete Entscheidung“; LH-FA-09.a, „Nachträgliche Prüfung“ | `spec/specification.md` · „Länger bleibt, worauf ein nicht beendeter Grant, eine geltende Fassung“ (Z. 1693) | „ein ruhendes oder beanstandetes Objekt, eine Sperre am Notfallziel und jeder andere offene Vorgang“ aufnehmen | Aufbewahrung |
| F-835 | LOW | **Fehler.** Zwei Stellen zu `ORDER_DECISION` passen nicht. Erstens verwirft auch bei „Neuaufbau“, Schritt 3, eine Person einen Entzug; die abschließende Liste nennt das nicht, PAM müsste es ablehnen, und die alte Bindung ließe sich nicht stilllegen. Zweitens sagt die Tabelle, einen einschränkenden Auftrag nehme PAM selbst wieder auf; bei einer Übernahme tut es das nie. | LH-FA-18.b, „Neuaufbau“; LH-FA-18.a, „Übernahme einer vorhandenen Ressource“ Nr. 5 | `spec/specification.md` · „`ORDER_DECISION` für eine Person nach „Fehlende Ressource nach einem Wechsel““ (Z. 1793); `spec/specification.md` · „Will eine berechtigte Person einen nicht ausführbaren Entzug verwerfen“ (Z. 2960) | In der Liste „Neuaufbau“ (LH-FA-18.b) ergänzen. Unter der Tabelle: „Für Aufträge einer offenen Übernahme gilt allein LH-FA-18.a, „Übernahme einer vorhandenen Ressource“, Nr. 5; Begünstigte setzen auch sie nicht fort.“ | Autorisierung |
| F-836 | LOW | **Fehler.** Der Beleg zum Schutz der Aufzeichnungen hängt an `REQUIRED`. Eine Aufzeichnung kann aber auch allein der Grant verlangen, unter einer Regel mit `NOT_REQUIRED`. Dann entstehen Aufzeichnungen, ohne dass jemand den Beleg genannt oder gesehen hat. | `LH-FA-16`, Aufzeichnungen; LH-FA-08.a, „Aufzeichnung“ | `spec/specification.md` · „`recordingProtection` nennt den Beleg, dass das System der Aufzeichnungen“ (Z. 4301) | Das Feld als `recordingProtection: Text?` an `SessionPolicy`: Pflicht bei `REQUIRED`; fehlt es, lässt PAM unter der Regel keine Sitzung zu, deren Grant eine Aufzeichnung verlangt | Umfang |
| F-837 | LOW | **Fehler.** Eine offene Lücke verlängert jede Überprüfung ohne Grenze. Fall: Niemand schließt die Lücke über Monate. Kein Grant endet mehr wegen einer ausgebliebenen Überprüfung, weil das Hindernis fortbesteht. Bei einer nicht lesbaren Zuordnung begrenzt der Text das; fehlt nur eine zulässige Person, läuft die Frist sogar ab. Eine nicht geschlossene Lücke ist derselbe Fall. | `LH-FA-15`; LH-FA-15.a, „Störung“ | `spec/specification.md` · „auch solange danach Nachweise ausstehen oder eine Lücke offen“ (Z. 1574) | „Wegen einer offenen Lücke endet die Frist spätestens `graceAfterOutage` nach dem ursprünglichen Ablauf“, wie bei der Zuordnung. Frage 2 | Frist |
| F-838 | LOW | **Fehler.** Bei ausgefallenem Audit fehlen Meldungen, die Schutz auslösen. Einen Verdacht oder die Nutzung eines Wegs außerhalb von PAM zu melden, steht weder unter „Schutz läuft“ noch bei den Ausnahmen; „alles andere bleibt aus“. Fall: Während des Ausfalls nutzt jemand den externen Notfallweg. Die Meldung wird abgewiesen, und das Konto wird erst nach der Rückkehr des Audits gewechselt. Auch das Entgegennehmen einer Eskalation ist dann nicht möglich; die Stufen laufen immer wieder durch. | Entscheidung 1; LH-FA-09.a, „Externe Nutzung“; LH-FA-07.a | `spec/specification.md` · „ein Credential-Wechsel mit schützendem Anlass und das Zurückziehen, soweit“ (Z. 1635) | In Nr. 1 aufnehmen: „das Melden eines Verdachts oder einer externen Nutzung“. Und: „Auch das Entgegennehmen einer Eskalation hält PAM fest und merkt es vor.“ | Lücke |
| F-839 | LOW | **Fehler.** Ein Ergebnis der Kettenprüfung zählt auch, wenn nichts geprüft wurde. Die BLF kennt `NOT_EXECUTED`, etwa wenn die Schlüssel zum Prüfen fehlen. Fall: Jeder Lauf endet so; PAM hat ein Ergebnis und eskaliert nicht. | Entscheidung 2; `open-iam:SPEC-482` Nr. 5 und 9 | `spec/specification.md` · „dieser Zeit keine vollständige Prüfung oder bleibt so lange ein Ergebnis zur Kette aus“ (Z. 1665) | „… bleibt so lange ein Ergebnis zur Kette aus, das `OK` oder `FINDINGS` ist“ | Prüfung |
| F-840 | LOW | **Fehler.** Der Zähler für Abweisungen hat kein Ende. Es fehlt, dass er mit dem Nachweis zurückgesetzt wird. Fall: PAM schreibt den Nachweis und stürzt ab; nach dem Neustart entsteht aus demselben Zähler ein zweiter mit denselben Abweisungen. | `LH-QA-04` | `spec/specification.md` · „Allein `MISSING_EVENT` hält Neues auf“ (Z. 4883) | „`RejectionCounter` endet in der Transaktion, die seinen Nachweis schreibt; die nächste Abweisung steht wieder für sich.“ | Absturz |
| F-841 | LOW | **Ergänzung.** Für die Übergabe der Prüfergebnisse gibt es keinen Vertrag. `SPEC-108` bis `SPEC-110` nennen keinen, und Architektur und ADR führen sie bei den Aufgaben der Anwendung nicht auf, anders als den Bericht der Initialisierung. | `LH-QA-09`, Manipulationserkennung; `LH-RB-01` | `spec/specification.md` · „Anwendung übergibt PAM jedes Ergebnis“ (Z. 1661) | Eine Operation in der Anwendungsschnittstelle mit `ChainVerification` aus `blf-api` nennen und sie bei `ARC-001`, `ARC-010` und in der ADR ergänzen | Vertrag |

## Fragen an den User

1. **Wer darf die Lücke nach einem Restore schließen? (F-829)** Mein Vorschlag: zwei verschiedene berechtigte Personen,
   auch wenn sie in der Zeit gehandelt haben oder begünstigt sind; sie geben das an, und PAM hält es fest. Für jede
   andere Lücke bleibt der Ausschluss.
2. **Wie lange verlängert eine offene Lücke eine Überprüfung? (F-837)** Mein Vorschlag: höchstens um
   `graceAfterOutage`. Danach endet der Grant wie bei jeder ausgebliebenen Entscheidung.

## Nicht geprüft

- Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 0 | 0 | 0 |
| MEDIUM | 2 | 2 | 0 |
| LOW | 12 | 11 | 1 |
| INFO | 0 | – | – |

## Verdikt

Noch nicht bereit für den Commit: F-828 und F-829 machen den Weg nach einem Restore unbrauchbar und sind vorher zu
beheben, F-829 nach der Antwort des Users. Die LOW-Findings sind fast alle ein Satz und sollten mitgehen. Danach genügt
eine Nachprüfung der geänderten Stellen.
