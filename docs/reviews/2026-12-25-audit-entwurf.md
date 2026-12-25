# Review-Report: Entwurf zu Audit und Betriebssteuerung — 2026-12-25

**Review-Art:** Plan und Spezifikation — Entwurf zu LH-FA-16 in Spezifikation, Architektur und
[ADR-0001](../plan/adr/0001-modulschnitt.md), gegen Lastenheft, Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `audit-entwurf`, Basis `2e74ed2`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `c8fc86b685b9f44cee9fb663d177f820fa40aa38379df662248395493c683a7a` |
| `docs/plan/adr/README.md` | `cffb1e6360e418f15bd0043d689c21ab5bbd5dec32c3245d9d02e6022f475a67` |
| `spec/architecture.md` | `28b73485734f495568e4287688db0ceeb99a86dd550015aad3620dc5376c1d56` |
| `spec/specification.md` | `f043a7547dac38c71138bd96e9463958b476e2a131877c4fc17f6226901c56b9` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag mit den acht Entscheidungen des Users, `git diff HEAD`, `AGENTS.md`, aus `spec/lastenheft.md`
  LH-FA-16, LH-QA-03, 09, 10 und LH-RB-04
- Aus der Spezifikation die neuen Abschnitte und die berührten Stellen in LH-FA-02.a, 03.a, 07.a bis 10.a, 15.a und
  18.a, `SPEC-018`, `SPEC-039`, `SPEC-065`, `SPEC-078` und `SPEC-079`
- Aus open-iam am Stand `061dc64fe` SPEC-123, 191, 192, 301, 442, 446 Nr. 7, 481, 482, 676 Nr. 1, 677 Nr. 1 und 5 und
  679 Nr. 2
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Entscheidungen des Users

| Nr. | Umsetzung |
|---|---|
| 1 | Grundsatz umgesetzt; Ausweg F-806, übrige Handlungen F-807, Zurückziehen F-808, Widerruf über die BLF F-809 |
| 2 | Umgesetzt, aber Fehlalarme F-804, ungeschützte Nachweise F-805, Ausfall der Prüfung F-814 |
| 3 | Umgesetzt; unbekannte Beteiligte: F-820 |
| 4 | Umgesetzt; Prüfwert der Begründung: F-827 |
| 5 | Umgesetzt; Löschung des Mandanten: F-813 |
| 6 | Umgesetzt; Bindung an die Kette und Verlauf der Frist: F-804 |
| 7 | Umgesetzt; Umfang und Notfall: F-824 |
| 8 | In PAM umgesetzt, über die BLF umgehbar: F-811; Bedingung zu eng: F-812 |

## Lastenheft

| Anforderung | Ergebnis |
|---|---|
| LH-FA-16, Entscheidungskette nach dem Ende | Geht auf; beim Nachholen: F-816 |
| LH-FA-16, Auftrag in Quarantäne | Ursache und Schritte sichtbar; Lücke bei Aufträgen ohne Grant: F-812 |
| LH-FA-16, unberechtigter Betreiber | Abgewiesen und erfasst; Zähler: F-818 |
| LH-FA-16, Nachweis nicht speicherbar | Geht auf mit F-806 bis F-809 |
| LH-FA-16, unbemerkte Veränderung und Löschung | F-805, F-814 |
| LH-FA-16, Aufzeichnungen, Export, Löschung getrennt | F-822 |
| LH-QA-03 | Geht auf: kein Secret in Nachweis, Ereignis und Meldung |
| LH-QA-09, LH-RB-04 | Frist vor der Freigabe Pflicht: geht auf; Begründungen: F-815 |
| Erweiterung gegenüber dem Lastenheft | Keine |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| Ereignis und Nachweis in einer Transaktion | Geht auf: `execute` schreibt die Ereignisse als letzten Schritt |
| `recordId` aus dem Inhalt | Geht auf: UUID der Version 8 lässt 122 Bits frei; `nonce` verhindert das Erraten aus der Kennung |
| Schreiben ohne Ereignis, wenn nur das Audit ausfällt | Möglich: Ohne Aufruf von `audit` hängt `execute` nichts an die Kette |
| Schreiben in Rückrufen der BLF | Zulässig ohne eigenes Ereignis; Folge: F-805 |
| Zwei Prozesse, Absturz beim Nachholen | Eintrag und Nachweis wechseln in einer Transaktion: geht auf |
| Viele Abweisungen, erzwungener Ausfall | F-807 |
| Bestehendes ohne `evidenceRetention` | `OPERATING_LIMITS_MISSING`, Bestehendes läuft: entspricht Entscheidung 6; ohne Wert löscht PAM nichts |
| Freigabe der Restore-Sperre bei ausgefallenem Audit | Ermöglicht Erweiterungen, scheitert also: geht auf |
| Rezertifizierung | `END` wirkt, Bestätigen nicht: gleich; Frist: F-817 |
| `maxEscalationTime` und LH-FA-10.a | Vereinbar; Entgegennehmen beendet in beiden Texten nichts |
| Schleifen bei Meldungen | Keine: Eine gescheiterte Zustellung zeigt PAM der Anwendung an, statt sie zu eskalieren |
| „Länger bleibt …“ | Reicht von einem Vorgang nur zu seinen Ursachen, nicht zu allem, was daraus folgte: angemessen |
| Inhalte eines Übernahmeantrags | Löschen nach Ende und letztem möglichem Aufruf: geht auf |
| Architektur und ADR | Stimmen mit der Spezifikation überein; die ADR ist `Proposed`, der Index nennt `LH-FA-16` |
| `SPEC-017`, Codes, Historie | Stimmen; mit F-813 kommt `open-iam:SPEC-301` hinzu |
| Nutzende Person bei externer Nutzung (`4693db7`) | Entspricht der Entscheidung zu F-803; Text, Tabelle, `SPEC-039` und `SPEC-078` passen zusammen |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Fehler sind F-804 bis F-814, Ergänzung ist F-815.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-804 | MEDIUM | **Fehler.** Nachweis und Ereignis enden nicht zusammen. `evidenceRetention` darf nicht kürzer sein als die Aufbewahrung der Kette. Ohne `AUDIT_ARCHIVE_RETENTION` entfernt die BLF aber nie etwas; dann gibt es keinen zulässigen Wert. Auch sonst bleibt ein Ereignis oft länger: Die BLF entfernt nur in einem Lauf des Betreibers und nur vom Anfang der Kette. Fall: PAM löscht einen Nachweis nach Ablauf, sein Ereignis besteht noch. Die nächste Prüfung meldet `EVIDENCE_INVALID`, für jeden gelöschten einmal, und je zwei Personen müssen ihn schließen. Welche Frist für einen Nachweis galt, hält PAM nirgends fest. | Entscheidungen 5 und 6; `open-iam:SPEC-192`, `open-iam:SPEC-123`; `LH-QA-09` | `spec/specification.md` · „der Kette in der BLF. Ohne Angabe gibt PAM nichts frei“ (Z. 1665); `spec/specification.md` · „zu jedem eigenen Ereignis der unveränderte Nachweis besteht“ (Z. 1648) | Die Bindung an die Frist der BLF streichen. „PAM hält jeden Wert von `evidenceRetention` mit seinem Beginn fest. Das Löschen ist selbst ein Nachweis mit Ereignis, der jede gelöschte `evidenceId` nennt; er bleibt, solange eines ihrer Ereignisse besteht. Was er nennt, zählt nicht als fehlend.“ | Aufbewahrung |
| F-805 | MEDIUM | **Fehler.** Ein Teil der Nachweise ist nicht gegen unbemerkte Änderung geschützt. Bei `BLF_EVENT` steht im Ereignis der BLF nur die Korrelation, nicht die `evidenceId`. Fall: Wer Schreibzugriff auf die Tabellen von PAM hat, ändert einen solchen Nachweis und berechnet seine Kennung neu. Nichts fällt auf, denn PAM prüft nur zu eigenen Ereignissen. Ebenso bleibt ein nachträglich eingefügter Nachweis ohne Ereignis unbemerkt. | `LH-FA-16`, Schutz gegen unbemerkte Veränderung; Entscheidung 2 | `spec/specification.md` · „führt, belegt ihr Ereignis mit derselben Korrelation den Vorgang“ (Z. 1616); `spec/specification.md` · „Bei `BLF_EVENT` gibt es kein eigenes, und `correlationId` nennt“ (Z. 4810) | „Zu Nachweisen mit `BLF_EVENT` schreibt PAM danach in eigener Transaktion einen Nachweis mit eigenem Ereignis, der ihre `evidenceId` nennt; bis dahin sind sie als noch nicht gesichert vorgemerkt.“ Das allein hält nichts Neues auf. Außerdem prüft PAM umgekehrt, ob jeder Nachweis ein Ereignis hat, außer vorgemerkte und solche, deren Ereignis die BLF nach Ablauf entfernt hat | Manipulation |
| F-806 | MEDIUM | **Fehler.** Ein Nachweis, der sich nicht nachholen lässt, sperrt den Mandanten auf Dauer. Er wird als Lücke gemeldet, sein Eintrag endet aber nur mit dem Schreiben von Nachweis und Ereignis, und Neues ist erst möglich, wenn keiner mehr aussteht. Dass zwei Personen die Lücke schließen, ändert daran nichts. Ob eine Lücke ohne Eintrag, bei der PAM nicht weiß, ob etwas fehlt, Neues sperrt, ist offen. | Entscheidungen 1 und 3 | `spec/specification.md` · „Neues lässt es im Mandanten erst wieder zu“ (Z. 1637); `spec/specification.md` · „PAM entfernt einen Eintrag nur in der Transaktion“ (Z. 4827) | „Das Schließen einer Lücke entfernt auch die Einträge, die sie nennt; der Nachweis des Schließens tritt an ihre Stelle.“ Ob eine offene Lücke Neues sperrt: Frage 1 | Ausweg |
| F-807 | MEDIUM | **Fehler.** Bei ausgefallenem Audit ist nur geregelt, was Zugang ermöglicht und was ihn einschränkt. Alles andere fehlt: Nachweise oder eine Aufzeichnungsreferenz ansehen, ausgeben, `EXPOSURE_END` feststellen, einen Antrag stellen, Abweisungen. Fall 1: Zwei Personen stellen während des Ausfalls das Ende einer Exposition fest; danach ist ein Notfallziel wieder `FREE`. Fall 2: Jemand löst Tausende Abweisungen aus. Merkt PAM jede vor, bleibt der Mandant bis zum letzten Nachtrag gesperrt; merkt es sie nicht vor, fehlen sie. | Entscheidung 1; `LH-FA-16`, Negative | `spec/specification.md` · „auch das Freigeben einer Regel, das Bestätigen einer Überprüfung“ (Z. 1630); `spec/specification.md` · „Widerrufen, Beenden, Zurückziehen, Sperren und jeder Entzug werden wirksam“ (Z. 1632) | „Was weder Zugang beendet noch einschränkt, scheitert mit `AUDIT_UNAVAILABLE`, auch Anzeigen, Ausgeben und Feststellen. Zum Schutz zählt ein Credential-Wechsel mit schützendem Anlass. Abweisungen merkt PAM je Person und Code zusammengefasst vor; gelingt das nicht, antwortet es mit `AUDIT_UNAVAILABLE` statt des Codes.“ | Lücke |
| F-808 | MEDIUM | **Fehler.** Zurückziehen gilt bei ausgefallenem Audit als Schutz, außer es gilt danach eine andere Fassung. Anderswo zählen drei Fälle zu dem, was Zugang ermöglichen kann: das Zurückziehen einer Wechselregel, eines Überprüfungsplans und einer Zugriffsvorgabe, neben der noch eine andere, laxere zutrifft. Fall: Während des Ausfalls ziehen zwei Personen den Überprüfungsplan zurück; die Pflicht zur Überprüfung entfällt, bevor ein Nachweis gesichert ist. | Entscheidung 1; LH-FA-02.a, „Zurückziehen“; LH-FA-18.a, „Zuordnung nicht lesbar“ | `spec/specification.md` · „nicht darunter, wenn danach eine weitere Fassung gilt“ (Z. 1634); `spec/specification.md` · „eines Überprüfungsplans, das Bestätigen einer Überprüfung außer der einer Bindung“ (Z. 2180) | „Nicht darunter fällt das Zurückziehen einer Wechselregel, eines Überprüfungsplans und einer Vorgabe, wenn dafür nach LH-FA-02.a zwei Personen nötig sind, ebenso das Abbrechen eines Credential-Wechsels.“ | Widerspruch |
| F-809 | MEDIUM | **Fehler.** Ein Widerruf über die BLF scheitert bei ausgefallenem Audit ganz. PAM zeichnet den neuen Sollzustand in derselben Transaktion auf, in der die Freigabe endet. Die BLF schreibt ihr Ereignis in dieselbe Transaktion und in dieselbe Kette; fällt sie aus, schlägt auch das Ende des Grants fehl. Der Grant gilt weiter, und unter ihm bleiben etwa Sitzungen bestehen, die PAM selbst beenden könnte. | Entscheidung 1; LH-FA-18.a, „Pflichten der Fachdomäne“; `open-iam:SPEC-676` Nr. 1, `open-iam:SPEC-679` Nr. 2 | `spec/specification.md` · „nicht darunter, wenn danach eine weitere Fassung gilt. Ein Entzug über die BLF wartet“ (Z. 1634); `spec/specification.md` · „Freigabe, zeichnet PAM in derselben Transaktion den Sollzustand“ (Z. 1766) | „Scheitert daran die Aufzeichnung in der BLF, hält PAM das Ende des Grants ohne sie fest und holt sie nach, sobald das Audit wieder annimmt, vor jeder Erweiterung.“ Bei LH-FA-18.a auf diese Ausnahme verweisen | Transaktion |
| F-810 | MEDIUM | **Fehler.** Während des Nachholens gibt es für einen Notfall keinen Weg. Das Audit nimmt wieder an, also tritt der Ersatznachweis nicht ein; zugleich lässt PAM im Mandanten nichts Neues zu, solange etwas aussteht. Steht ein Nachtrag fest, bleibt der Notfallzugang so lange versperrt. Außerdem gehen Ereignisse einer Auslösung während des Ausfalls in die Ablage und nach Nr. 2 zugleich in die Vormerkung; dann entstehen beim Übertragen zwei Nachweise für einen Vorgang. | `LH-FA-09`; LH-FA-09.a, „Ersatznachweis“ | `spec/specification.md` · „Neues lässt es im Mandanten erst wieder zu“ (Z. 1637); `spec/specification.md` · „Er tritt ein, wenn das Audit das Ereignis nicht dauerhaft annimmt“ (Z. 1196) | „Eine Auslösung ist auch möglich, solange noch Nachweise ausstehen; nimmt das Audit ihr Ereignis an, braucht sie keinen Ersatznachweis. Ihre Ereignisse in der Ablage merkt PAM nicht zusätzlich vor.“ | Notfall |
| F-811 | MEDIUM | **Fehler.** Die Prüfung vor dem Fortsetzen lässt sich umgehen. `ORDER_DECISION` erlaubt PAM jeder Person mit der Berechtigung, ohne dass der Aufruf von PAM kommen muss; `ProvisioningAuthority` erfährt weder Entscheidung noch Art. Fall: Eine begünstigte Person ruft den Port der BLF unmittelbar mit `RESUME` auf, und ihr erweiternder Auftrag läuft. Ebenso umgeht `DISCARD` das Festhalten nach „Fehlende Ressource nach einem Wechsel“. | Entscheidung 8; `open-iam:SPEC-677` Nr. 5 | `spec/specification.md` · „Die folgenden erlaubt PAM nur für einen Aufruf, den es selbst nach seiner Prüfung“ (Z. 1750); `spec/specification.md` · „Fortsetzen darf auch keine Person, die durch den Auftrag begünstigt wird“ (Z. 1701) | In die Liste dort aufnehmen: „`ORDER_DECISION` für eine Person nach LH-FA-16.a, „Betriebssteuerung“, und „Fehlende Ressource nach einem Wechsel“;“ | Autorisierung |
| F-812 | MEDIUM | **Fehler.** Manche erweiternden Aufträge lassen sich nur verwerfen. Fortsetzen verlangt, dass ein Grant sie trägt. Ohne Grant sind aber der Grundbedarf, `RECREATE`, `RESET_VALUE`, eine Übernahme und jede erweiternde Entfernung nach dem letzten Entzug. Fall: Nach dem Ende des Grants entfernt PAM einen einschränkenden Wert, den nur dieser Grant verlangte; die BLF nennt das erweiternd (`ALWAYS`). Der Auftrag steht in `QUARANTINED`, und der Rest bleibt, bis jemand ihn verwirft. Neutrale Aufträge nennt die Tabelle nicht. | `LH-FA-16`, Boundary; `open-iam:SPEC-677` Nr. 1 b) und c) | `spec/specification.md` · „fortsetzen nur, solange ein Grant ihn trägt“ (Z. 1695) | „fortsetzen nur, solange `ReleaseCheck` für ihn `RELEASED` ergibt; ein neutraler Auftrag wie ein erweiternder“ | Zustand |
| F-813 | MEDIUM | **Fehler.** Löscht die BLF einen Mandanten, entfernt ihr Löschlauf alle Datensätze von PAM, auch Nachweise vor Ablauf. Die Kette der BLF bleibt dagegen bis zum Ende ihrer Frist, dann ohne die Einzelheiten. Ab der Anforderung des Löschens ist der Mandant gesperrt; ausgeben lässt sich dann nichts mehr, und PAM kann dort auch nichts beenden, vormerken oder eskalieren. Der Text kennt weder die Löschung noch den gesperrten Mandanten. | Entscheidung 5; `open-iam:SPEC-301` Nr. 5 und 6, `open-iam:SPEC-446` Nr. 3 i) und Nr. 7 a) | `spec/specification.md` · „Vor Ablauf löscht niemand einen Nachweis, auch nicht mit einer Berechtigung“ (Z. 1667) | Als Grenze nennen: „Löscht der Betreiber den Mandanten, entfernt die BLF auch die Nachweise. Vorher beendet er alle Zugänge und gibt die Nachweise aus; ab dem Sperren des Mandanten ist beides nicht mehr möglich.“ Frage 2 | Mandant |
| F-814 | MEDIUM | **Fehler.** Die eigene Prüfung hat weder ein Leserecht noch eine Folge, wenn sie ausfällt. Die Ereignisse der Kette liest nur `AuditQueryPort`, und der verlangt `audit.read`; die technische Identität von PAM hat das nach dem Text nicht. Fall: Das Recht fehlt oder das Lesen scheitert. Die Prüfung läuft nie, ein geänderter Nachweis bleibt unentdeckt, und niemand erfährt es. | Entscheidung 2; `open-iam:SPEC-481` Nr. 1; `LH-QA-09`, Manipulationserkennung | `spec/specification.md` · „PAM rechnet mindestens einmal je `evidenceCheckInterval`“ (Z. 1647) | „Dafür gibt der Betreiber der technischen Identität von PAM `audit.read`. Gelingt innerhalb von `evidenceCheckInterval` keine vollständige Prüfung, eskaliert PAM.“ Weil der Port keinen Filter hat, liest jeder Lauf die ganze Kette; das gehört in den Hinweis zum Wert in `SPEC-018` | Prüfung |
| F-815 | MEDIUM | **Ergänzung.** Begründungen und Aufzeichnungsreferenzen haben keine Löschregel. Beide stehen getrennt vom Nachweis, in Anträgen, Auslösungen, Überprüfungen und Sitzungen; gelöscht werden nur Nachweise. Fall: Eine Begründung mit Angaben zu einer Person ist nach Ablauf der Frist noch da, während der Nachweis dazu fehlt. | `LH-QA-09`, Datenminimierung und Löschung nach Frist; `LH-RB-04` | `spec/specification.md` · „Eine Begründung steht getrennt; der Nachweis nennt“ (Z. 4812); `spec/specification.md` · „`recordingRef` ist die Referenz im Aufzeichnungssystem, nie ein Inhalt“ (Z. 4305) | „Mit dem letzten Nachweis, der sie nennt, löscht PAM auch Begründung und Aufzeichnungsreferenz des Vorgangs. Was von dem Vorgang noch für eine Prüfung zählt, etwa für die gemeinsame Höchstdauer (LH-FA-03.a), bleibt ohne beide.“ | Datenschutz |

## Findings — LOW

Fehler sind F-816 bis F-824, Ergänzungen sind F-825 und F-826.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-816 | LOW | **Fehler.** Die Kette der Ursachen reißt beim Nachholen. Die `evidenceId` eines vorgemerkten Nachweises entsteht erst mit dem Nachtrag, weil `recordedAt` eingeht. Ein zweiter vorgemerkter, der aus ihm folgt, kann sie in `causedBy` nicht nennen. Ein Schutzvorgang während des Nachholens steht vor demselben Problem. | `LH-FA-16`, Happy Path | `spec/specification.md` · „schreibt; `recordedAt` und damit `evidenceId` setzt es dabei“ (Z. 4828) | „Bis dahin nennt `causedBy` die `sequence`; beim Nachtragen ersetzt PAM sie durch die `evidenceId`. Solange Einträge ausstehen, reiht PAM jeden weiteren Nachweis hinter ihnen ein, außer den einer Auslösung.“ | Korrelation |
| F-817 | LOW | **Fehler.** Die Zeit des Nachholens zählt nicht als Ausfall. Ausgefallen ist das Audit nur, solange nichts gespeichert wird; Bestätigungen einer Überprüfung bleiben aber bis zum letzten Nachtrag abgewiesen. Fall: Der Nachtrag dauert, die Verlängerung nach LH-FA-15.a, „Störung“, rechnet schon ab der Rückkehr des Audits, und der Grant endet, obwohl niemand bestätigen konnte. | LH-FA-15.a, „Störung“ | `spec/specification.md` · „Das Audit ist ausgefallen, wenn Nachweis und Ereignis“ (Z. 1627) | Bei „Störung“ ergänzen: „Zum Ausfall des Audits gehört die Zeit, bis alle Nachweise nachgetragen sind.“ | Frist |
| F-818 | LOW | **Fehler.** Zusammengefasste Abweisungen haben keinen Zwischenstand. Ein Nachweis wird nie geändert, `count` steht also erst am Ende fest; zugleich soll jede Abweisung festgehalten sein, bevor die Person den Code erfährt. Fall: PAM zählt im Speicher und stürzt ab; die Abweisungen seit der ersten fehlen. | `LH-FA-16`, Negative | `spec/specification.md` · „derselben Person kann es zusammenfassen, mit Anzahl“ (Z. 1620) | „Den laufenden Zähler hält PAM dauerhaft fest; den Nachweis schreibt es spätestens nach einer festen Zeit, auch nach einem Neustart.“ | Absturz |
| F-819 | LOW | **Fehler.** `Escalation` trägt nicht, was der Text verlangt. Es fehlen der Beginn der Stufe, der Stand der Zustellung und die `messageId` je Empfänger; nach einem Absturz ist unklar, wer schon benachrichtigt ist, wann die nächste Stufe folgt und welche Kennung eine Wiederholung trägt. Es fehlt auch die Frist. `code` ist Pflicht, viele Anlässe haben aber keinen, etwa `NOT_JUSTIFIED` oder ein fremdes Credential. Der Übergang von `ACKNOWLEDGED` zurück zu `OPEN` und ab wann `maxEscalationTime` zählt, stehen nicht da. | `LH-QA-04`; `LH-QA-09`, Eskalation | `spec/specification.md` · „als `FAILED`. Eine Wiederholung trägt dieselbe `messageId`“ (Z. 4845); `spec/specification.md` · „Besteht der Anlass nach `maxEscalationTime` noch, beginnt die Meldung von vorn“ (Z. 1682) | Ergänzen: `stageSince`, `deadline: Instant?`, `cause: Text?` und je Empfänger `{ messageId, stage, state, at }` nach dem Muster von `NotificationState`; `code` optional. „`ACKNOWLEDGED` wird `maxEscalationTime` nach `acknowledgedAt` wieder `OPEN` mit der ersten Stufe.“ | Schema |
| F-820 | LOW | **Fehler.** Wer eine Lücke schließen darf, ist oft nicht prüfbar. Gerade wenn der Nachweis fehlt, weiß PAM nicht, wer gehandelt hat oder begünstigt war. Im Fließtext heißt es zudem nur „nicht betroffen“, in der Tabelle begünstigt oder handelnd. | Entscheidung 3 | `spec/specification.md` · „zwei Personen mit Begründung, die von dem Vorgang nicht betroffen sind“ (Z. 1651) | Im Fließtext auf die Tabelle verweisen. „Kennt PAM die Beteiligten nicht, erklärt jede der beiden ausdrücklich, weder begünstigt zu sein noch gehandelt zu haben.“ | Personen |
| F-821 | LOW | **Fehler.** Das Fortsetzen eines erweiternden Auftrags fehlt in der Liste der Handlungen, die Zugang ermöglichen können. Ist die Zuordnung eines Workloads nicht lesbar, genügt deshalb die eigene Erklärung, nicht begünstigt zu sein. | Entscheidung 8; LH-FA-18.a, „Zuordnung nicht lesbar“ | `spec/specification.md` · „und das Anzeigen einer verlorenen oder erwarteten Kennung“ (Z. 2181) | Dort „das Fortsetzen eines erweiternden Auftrags (LH-FA-16.a)“ aufnehmen | Personen |
| F-822 | LOW | **Fehler.** Die Zusicherung zu Aufzeichnungen gibt es nicht. Der Text sagt, der Betreiber sichere mit der Sitzungsregel zu, dass Zugriff, Ausgabe und Löschung im anderen System getrennt autorisiert und auditiert sind. Weder LH-FA-08.a noch `SPEC-065` haben dafür eine Angabe; wer die Regel freigibt, sieht nichts davon. | `LH-FA-16`, Zugriff auf Aufzeichnungen, Export und Löschung | `spec/specification.md` · „getrennt autorisieren und auditieren; das sichert der Betreiber mit der Sitzungsregel zu“ (Z. 1660) | In `SPEC-065` `recordingProtection: Text?` mit Nachweis oder Verweis, Pflicht bei `REQUIRED`, der freigebenden Person angezeigt | Verweis |
| F-823 | LOW | **Fehler.** Nach einem Restore ist für das Audit nichts geregelt; der Verweis führt zu einer Liste, die nichts davon nennt. Verloren gehen Nachweise, Vormerkungen, offene Lücken, Befunde, Eskalationen und der Verlauf von `evidenceRetention` seit der Sicherung. Ob ein Nachweis fehlt, ist dann immer unklar, also entsteht nach „Lücke“ jedes Mal eine; das sagt der Text nicht. | `LH-FA-17`; LH-FA-18.a, „Restore“ | `spec/specification.md` · „Eingabe weist darauf hin. Nach einem Restore gilt LH-FA-18.a, „Restore““ (Z. 1719) | „Nach einem Restore hält PAM die Zeit seit der Sicherung als eine Lücke fest. Zwei Personen schließen sie mit dem Abgleich. Offene Anlässe eskaliert PAM neu.“ Dazu Lücken und Befunde in „Restore“ Nr. 2 aufnehmen. Hängt an Frage 1 | Restore |
| F-824 | LOW | **Fehler.** Ob ohne Empfänger auch ein Notfall ausgeschlossen ist, bleibt offen. „Gibt nichts frei“ lässt beides zu. Gleiches gilt für einen schon genehmigten Grant in `SCHEDULED` und für eine neue Herausgabe unter einem laufenden. | Entscheidung 7; `LH-FA-09` | `spec/specification.md` · „Ohne mindestens einen Empfänger, der eine Person ist“ (Z. 1684) | „Kein neuer Grant und keine Freigabe von Regel oder Bindung; genehmigte Grants beginnen und laufen.“ Zum Notfall: Frage 3 | Umfang |
| F-825 | LOW | **Ergänzung.** `SPEC-108` nennt den Zeichenvorrat nicht. Die BLF nimmt `recordType`, `transition` und `code` nur aus Großbuchstaben, Ziffern und Unterstrich bis 64 Zeichen an; anderes ist ein Programmfehler. Dann scheitert die Transaktion, und ein Tippfehler sieht aus wie ein ausgefallenes Audit. | `open-iam:SPEC-446` Nr. 7 c) | `spec/specification.md` · „Das Ereignis der BLF (`ModuleAuditEvent`) übernimmt“ (Z. 4809) | Den Zeichenvorrat nennen und dass `recordType` und `transition` aus einer festen Liste des Kerns stammen | Schema |
| F-826 | LOW | **Ergänzung.** Einen Befund der Kettenprüfung erfährt PAM nicht. Wer in der Datenbank das Ereignis und den Nachweis zusammen entfernt, fällt allein dort auf. Der Betreiber erhält das Ergebnis; PAM eskaliert nichts. | Entscheidung 2; `open-iam:SPEC-482` Nr. 2 und 8 | `spec/specification.md` · „zu jedem eigenen Ereignis der unveränderte Nachweis besteht“ (Z. 1648) | „Die Anwendung übergibt PAM das Ergebnis jedes Laufs; `MANIPULATION` ist für den betroffenen Bereich `EVIDENCE_INVALID`.“ Oder als Grenze nennen | Manipulation |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-827 | INFO | `nonce` und `reasonDigest` stehen im selben Nachweis. Wer Nachweise ohne Begründungen sieht oder ausgibt, kann eine kurze Begründung durch Probieren bestätigen. Es genügt, `reasonDigest` ohne die weitere Berechtigung nicht zu zeigen. | Entscheidung 4 | `spec/specification.md` · „ihren Prüfwert, gebildet mit `nonce`“ (Z. 4813) | Datenschutz |

## Fragen an den User

1. **Sperrt eine offene Lücke Neues? (F-806, F-823)** Gemeint ist ein Nachweis, der sich nicht nachholen lässt oder von
   dem PAM nicht weiß, ob er fehlt. Mein Vorschlag: ja, bis zwei Personen sie geschlossen haben, außer für einen
   Notfall. Ein veränderter oder später fehlender Nachweis hält weiter nichts auf (Entscheidung 2).
2. **Was gilt für Nachweise, wenn der Mandant gelöscht wird? (F-813)** Die BLF entfernt sie dann vor Ablauf. Mein
   Vorschlag: Das ist zulässig, und der Betreiber gibt sie vorher aus. Die Alternative wäre eine Änderung in open-iam.
3. **Ist ein Notfall ohne Empfänger für Eskalationen möglich? (F-824)** Mein Vorschlag: ja, denn die Notfallregel nennt
   eigene Empfänger, die PAM sofort benachrichtigt.

## Nicht geprüft

- Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 0 | 0 | 0 |
| MEDIUM | 12 | 11 | 1 |
| LOW | 11 | 9 | 2 |
| INFO | 1 | – | – |

## Verdikt

Der Aufbau trägt: Der Weg über `ModuleWorkspace` funktioniert, und die acht Entscheidungen sind erkennbar umgesetzt. Vor
dem Merge zu beheben sind die MEDIUM-Findings. Am wichtigsten sind F-804 (Fehlalarme nach dem Löschen), F-806 (Sperre
ohne Ausweg), F-809 (Widerruf scheitert mit dem Audit), F-810 (kein Notfall während des Nachholens) und F-811 (Prüfung
umgehbar). Danach ist eine Zweitprüfung nötig.
