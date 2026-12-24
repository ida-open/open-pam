# Review-Report: Lockerung der Transportabsicherung melden, Nachprüfung — 2026-12-24

**Review-Art:** Plan — Nachprüfung, begrenzt auf die Korrekturen zu F-530 bis F-537, gegen den Vertrag, das Lastenheft
und die Hard Rules.

**Gegenstand** (uncommittet, Zweig `blf-abgleich-2764a9fac`, Basis `74c30b2`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `db22e9dd46b45522695931d01125be671a7e587c8fe7b8d5bbedff02dabbdcbd` |

**Vertrag:** open-iam `2764a9fac`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-lockerung-melden` und der Prüfauftrag
- `spec/lastenheft.md`; `AGENTS.md`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-530 | behoben | Der erste Stand entsteht mit der Bindung. Rest, wenn der Bericht noch fehlt: F-540 |
| F-531 | teilweise | Der genannte Fall ist behoben. Mein Vorschlag war erneut zu weit: Bei mehreren Gegenstellen bleibt die Schleife, F-538; das Merkmal ist nicht benannt, F-539 |
| F-532 | behoben | Der Stand bleibt stehen, verglichen wird nach der Rückkehr |
| F-533 | behoben | Sperren, dann lesen: Die zweite Instanz findet den neuen Stand vor |
| F-534 | behoben | Die Schlüssel entfallen auch im Stand; die Meldung ist je Adapterinstanz zusammengefasst |
| F-535 | behoben | Gegenstelle und Art stehen in der Meldung |
| F-536 | behoben | Als Grenze benannt |
| F-537 | behoben | Bei einer Lockerung geht nur eine Meldung hinaus. Rest bei den Zeitgrenzen: F-541 |

## Die Fragen des Auftrags

- **Kann PAM an den Sichten der BLF erkennen, dass ein Aufruf das Ziel erreicht hat?** Nicht unmittelbar. Mittelbar
  belegt es `inSync` an der Ressource: F-539.
- **Was gilt, wenn beim Anlegen der Bindung der Bericht noch fehlt?** Das steht nicht da. Die Folge ist höchstens eine
  falsche Meldung, keine verlorene: F-540.

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| Bindung im Betrieb freigegeben, danach `OFF` mit Neustart | Gemeldet: geht auf |
| Zwei Instanzen starten zugleich mit derselben Lockerung | Eine Meldung: geht auf |
| Adapter abgewiesen, später mit schwächerem Wert zurück | Nach der Rückkehr gemeldet: geht auf |
| Restore, danach Übergabe mit einem früher entfernten Schlüssel | Gemeldet, mit dem Restore als Anlass: geht auf |
| Stilllegung, eine Gegenstelle, Zertifikat dauerhaft abgelaufen | Kein Neubeginn, PAM sperrt: geht auf |
| Dasselbe, Zertifikat vor der Sperre erneuert | Neubeginn, danach laufen die Entzüge: geht auf |
| Stilllegung, zwei Gegenstellen, nur eine nicht gesichert | Schleife möglich: F-538 |
| Nachfolgerin ohne eigenen Anker und ohne eigene Zeitgrenze | Hinweis zur Zeitgrenze fehlt: F-541 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-538 | MEDIUM | **Fehler, Schleife bei mehreren Gegenstellen.** Es genügt, dass **ein** Aufruf **eines** Auftrags der Bindung das Ziel erreicht. Eine Zuordnung kann aber mehrere Gegenstellen nennen. Fall: Der Adapter erreicht Konten über A und Gruppen über B; allein das Zertifikat von B ist abgelaufen. Schritt 3 beendet den Bedarf. Der Entzug an B scheitert an der Absicherung, danach wird der Entzug an A bestätigt. PAM hält die Verbindung für gesichert, erfasst Grundbedarf und Schutzmaßnahmen neu und beginnt Nr. 2 von vorn. Das erzeugt an A wieder Aufträge, die gelingen, und an B wieder einen, der scheitert. Je nach Reihenfolge wiederholt sich das, solange B nicht gesichert ist: PAM sperrt nicht, und die Schutzmaßnahmen enden und beginnen im Wechsel. Der Satz folgt meinem Vorschlag aus F-531; ich habe dort nur eine Gegenstelle bedacht. | `LH-FA-18`; Vertrag: `open-iam:SPEC-357` Nr. 2 b), `open-iam:SPEC-677` Nr. 9 f) | `spec/specification.md` · „ein Aufruf eines Auftrags der Bindung das Ziel erreicht hat, etwa mit einer Bestätigung“ (Z. 1412) | Je Ressource statt je Bindung, mit dem Merkmal aus F-539: „Wieder gesichert ist sie, wenn die BLF jede Ressource, deren Auftrag mit `TRANSPORT_NOT_SECURED` gewartet hat, danach mit `inSync` meldet.“ Tritt das nicht ein, geht es mit Schritt 4 weiter; dabei geht nichts verloren, denn die Entzüge laufen nach der Behebung von selbst | Teil als Ganzes gewertet |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-539 | LOW | **Ergänzung.** PAM kann an den Sichten der BLF **nicht unmittelbar erkennen**, dass ein Aufruf das Ziel erreicht hat. `openOrders` nennt weder den Zeitpunkt des letzten Ergebnisses noch einen Erfolg, und ein bestätigter Auftrag verschwindet dort ebenso wie ein verworfener. `waitingSince` leer oder ein anderer Code genügt auch nicht: Eine Zeitüberschreitung beim Aufbau setzt beides, ohne dass das Ziel erreicht ist. Verlässlich ist `inSync`: Es ist nur wahr, wenn die BLF den Sollzustand gelesen und bestätigt hat und kein Auftrag offen ist. Wer das Verschwinden als Bestätigung liest, hat wieder den Fall aus F-531. | `open-iam:SPEC-675` Nr. 5 f) und Nr. 7, `open-iam:SPEC-677` Nr. 4 und Nr. 9 f) | `spec/specification.md` · „letzten Ergebnis mit `TRANSPORT_NOT_SECURED` ein Aufruf eines Auftrags der Bindung das Ziel erreicht hat“ (Z. 1412) | `inSync` als Merkmal nennen; der Satz zu F-538 enthält es | Merkmal nicht beobachtbar |
| F-540 | LOW | **Ergänzung.** Legt PAM eine Bindung an, **bevor der Bericht der Initialisierung vorliegt**, kennt es die globalen Werte nicht. `TransportView` verlangt aber einen Wert für jedes Feld. Nimmt PAM die Voreinstellung 3000 und nennt der Bericht danach global 2048, meldet es eine Lockerung, die es nie gab. Verloren geht nichts, denn der Vergleich nach dem Bericht berichtigt den Stand. Auch der Freigabeantrag zeigte bis dahin falsche Werte. | `SPEC-005` | `spec/specification.md` · „Den ersten Stand hält PAM in der Transaktion fest, in der es die Bindung anlegt“ (Z. 1860); `spec/specification.md` · „Vor der Übergabe beginnt PAM keinen eigenen Aufruf an ein Ziel und meldet, dass der Bericht fehlt“ (Z. 1807) | Den zweiten Satz erweitern: „Vor der Übergabe legt PAM keine Bindung an, beginnt keinen eigenen Aufruf an ein Ziel und meldet, dass der Bericht fehlt.“ | Randfall beim Start |
| F-541 | LOW | **Ergänzung.** Der Hinweis beim Vorlegen betrifft auch die **Zeitgrenzen**. Ist die Nachfolgerin lockerer abgesichert, geht „allein“ die Meldung nach „Lockerung melden“ hinaus, und die nennt keine Zeitgrenzen. Fall: Die alte Bindung hat eine eigene Grenze von 60 s und einen eigenen Anker, die neue keinen Eintrag. Gemeldet wird der Anker; dass nun 30 s gelten, erfährt niemand. | `LH-FA-18.b`; `SPEC-005` | `spec/specification.md` · „ist die neue lockerer abgesichert, geht dafür allein die Meldung nach „Lockerung melden“ (`SPEC-005`) hinaus“ (Z. 1352) | „Eine Lockerung meldet PAM dabei allein nach ‚Lockerung melden‘ (`SPEC-005`), jeden anderen Unterschied weiter hier.“ | Hinweis geht verloren |

## Findings — INFO

Keine.

## Fragen an den User

Keine neue. Die Frage zu SSH-Schlüsseln, die allein in der Zuordnung der BLF geändert werden, legt der Koordinator vor.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Erster Stand | Entsteht mit der Bindung, auch bei einer Nachfolgerin; ihr Vergleich mit der alten ersetzt ihn nicht |
| Grenze zu `OPERATOR_BINDING_CHANGE` | Stimmt mit `open-iam:SPEC-357` Nr. 3 überein: Das Ereignis nennt nur `bindingId` |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen; Zeilenlänge vom Gate geprüft |

## Nicht geprüft

- Alles außerhalb der Korrekturen, außer wo eine davon darauf wirkt.
- Die Umsetzung; es gibt noch keinen Code.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 1 |
| LOW | 3 |
| INFO | 0 |

## Verdikt

Vor dem Commit ist F-538 zu beheben; der vorgeschlagene Satz erledigt F-539 mit. F-540 und F-541 sind je ein Satz und
sollten mitgehen. „Lockerung melden“ ist sonst in Ordnung.
