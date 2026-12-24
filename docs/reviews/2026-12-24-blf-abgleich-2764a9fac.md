# Review-Report: Abgleich mit open-iam 2764a9fac — 2026-12-24

**Review-Art:** Plan — Prüfung der Spezifikation und Architektur gegen den Vertrag, das Lastenheft und die Hard Rules.

**Gegenstand** (uncommittet, Zweig `blf-abgleich-2764a9fac`, Basis `a994a92`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `a0852e0f60b258914158c747817342c4ee7556870c8fef8daf8eec03b7ed41fd` |
| `spec/architecture.md` | `c180f5ac1562f538197c5b72245bcf4126e234abbba64145cffacc36e3bfa98f` |

**Vertrag:** open-iam `2764a9fac`, verglichen mit `b883ad207`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- `git diff HEAD` über beide Dateien und der Prüfauftrag
- `git diff b883ad207 2764a9fac -- spec` in open-iam
- `spec/lastenheft.md`; `AGENTS.md`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Vergleich mit dem Vertrag

| Änderung im Vertrag | Stand in open-pam |
|---|---|
| TLS je Zielbindung, Rangfolge, Anker, Prüfung beim Start | Übernommen und richtig; zur Herkunft der globalen Werte F-504 |
| SSH: hinterlegte Schlüssel, Abweichungen, Anmeldung | Übernommen; F-503, F-505, F-506, F-509 |
| Warten bei `TRANSPORT_NOT_SECURED` | Übernommen; F-502, F-507, F-511 |
| Schreiben nur innerhalb der Grenze, Pflicht zu `PTC-CT-28` | Übernommen und richtig |
| `PTC-CT-29`, `PTC-CT-30` | Genannt, ohne Folge: F-508 |
| Restore-Angabe erneut übergeben | War schon übernommen |
| Verlorene Lease (`SPEC-119` Nr. 3, `SPEC-1008`) | Übersehen: F-510 |
| Sicht der Aufträge: `waitingSince` und `reasonCode` unterscheiden belegtes und nicht gesichertes Ziel | Für Entzüge genutzt, für Erweiterungen nicht: F-506 |
| Zugangsdaten der Art `SSH_KEY` | Keine Anpassung nötig; PAM verwendet den Typ der BLF |
| `leaseOwner` als Kennung der Instanz, Sammel-Wiederaufnahme für `iam` | Ohne Bedeutung für PAM, außer im Log (F-510) |

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| Zertifikat abgelaufen, Entzug offen, später erneuert | Wartet, wird eskaliert, läuft von selbst weiter: geht auf |
| Zwei Bindungen einer Instanz mit verschiedener Einstellung, eine scheitert | Beide gesperrt: F-501 |
| Stilllegung mit Rest, kein Bedarf endet mehr | Geht auf (`PRV-CT-206`) |
| Stilllegung mit Rest, Grundbedarf oder Schutzmaßnahme endet erst nach der Sperre | Mögliche Sackgasse: F-502 |
| Bindung ohne BLF-Anteil, Absicherung scheitert dauerhaft | Stilllegung durch zwei Personen: geht auf |
| Passwortwechsel, Absicherung scheitert vor dem Senden | Wiederholung nach `retryInterval`: geht auf |
| Passwortwechsel, Absicherung scheitert nach dem Senden | Falscher Ausgang: F-503 |
| Prüfung nach gesendetem `change` ohne gesicherte Verbindung | `UNDETERMINED`, der Vorgang bleibt `UNRESOLVED`: geht auf |
| Nachfolge ohne eigenen Eintrag | Allgemeine Werte; reichen sie nicht, scheitert die Eignungsprüfung vor der Freigabe: geht auf |
| Restore mit SSH-Zielen | Geht auf, sobald der Betreiber wieder übergibt; Zeitpunkt offen: F-509 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-501 | MEDIUM | **Fehler.** Lesungen **je Einstellung** haben keinen eigenen Platz, und zwei Zeilen der Sperrtabelle wirken trotzdem auf die ganze Adapterinstanz. (a) `TRANSPORT_NOT_SECURED` hat nach `SPEC-002` die Ursache `UNKNOWN`. Damit greift neben der neuen Zeile auch die Zeile für `UNKNOWN` und sperrt mit `TARGET_ENVIRONMENT_UNREADABLE` jede Bindung der Instanz. Fall: B1 lässt RSA 2048 zu, B2 nicht, die Gegenstelle hat ein Zertifikat mit RSA 2048. B2 scheitert zu Recht, aber auch B1 erhält keine neuen Zugriffe. (b) `EnvironmentReading` nennt keine Einstellung, und `environment` hält je Fassung der Konfiguration nur eine Lesung. Die gelungene Lesung von B1 setzt damit `readAt` auch für B2, oder B2 überschreibt B1. (c) Meldet die Lesung mit der Einstellung von B1 ein geändertes Merkmal der Zielinstanz, trifft das nach der Tabelle alle Bindungen, nach `SPEC-005` nur die mit dieser Einstellung. | `LH-FA-18`; `SPEC-002`, `SPEC-005`; Vertrag: `open-iam:SPEC-678` Nr. 1 („TLS je Ziel“) | `spec/specification.md` · „nicht gesicherter Verbindung (`TRANSPORT_NOT_SECURED`)“ (Z. 1547); `spec/specification.md` · „`UNREADABLE` mit Ursache `UNKNOWN`“ (Z. 637); `spec/specification.md` · „EnvironmentReading { values: Map<Text, Text>, readAt: Instant }“ (Z. 1646); `spec/specification.md` · „Ergebnis und Zeitpunkt gelten allein für die Bindungen mit dieser Einstellung“ (Z. 1760) | Die Zeile für `UNKNOWN` um „außer mit Code `TRANSPORT_NOT_SECURED`“ ergänzen. Ergebnis und Zeitpunkt je Bindung oder je Einstellung festhalten. Sagen: Nur Gelingen, Scheitern und Alter gelten je Einstellung; ein abweichender Wert wirkt weiter nach der Reichweite des Merkmals | Neue Regel nicht bis zur Struktur durchgezogen |
| F-502 | MEDIUM | **Fehler, mögliche Sackgasse.** „Mit Rest stilllegen“ kann bei arbeitendem Adapter und nicht gesicherter Verbindung scheitern. Nr. 2 sperrt die Bindung zuerst und beendet **danach** Grundbedarf und Schutzmaßnahmen. Fall: Ein Entzug wartet mit `TRANSPORT_NOT_SECURED`. PAM sperrt und lässt den Grundbedarf entfallen. Die BLF leitet den Sollzustand neu ab; entsteht dabei eine neue Sollversion, ist der wartende Auftrag überholt. Der neue läuft unter der manuellen Sperre nie bis zur Prüfung der Verbindung und wartet deshalb nicht nach Nr. 9 f). Der Entzug gilt wieder als ausführbar, weil der Connector sonst brauchbar ist: `abandonBinding` ist `BINDING_IN_USE`, und das bleibt so, bis jemand abbricht. Der Vertrag bewahrt den Wartegrund nur für denselben Auftrag. Für Entzüge in `QUARANTINED` bestand das Problem schon vorher; mit einem abgelaufenen Zertifikat trifft es jede Bindung mit offenem Entzug. Dass der Wegfall eine neue Sollversion erzeugt, folgt aus dem Wortlaut, ein eigener Vertragsfall fehlt: `PRV-CT-206` prüft nur den Fall, in dem kein Bedarf mehr endet. | `LH-FA-18`; Vertrag: `open-iam:SPEC-675` Nr. 7 f) (2), `open-iam:SPEC-676` Nr. 1, `open-iam:SPEC-677` Nr. 2 b), Nr. 7 a) und Nr. 9 f) | `spec/specification.md` · „PAM sperrt die Bindung mit `blockBinding` unter der Identität der beginnenden Person“ (Z. 1391); `spec/specification.md` · „Danach beendet PAM jeden Grant, jeden Grundbedarf und jede Schutzmaßnahme der Bindung“ (Z. 1392); `spec/specification.md` · „`QUARANTINED`, solche, die auf die Transportabsicherung warten“ (Z. 1376) | Arbeitet der Adapter, beendet PAM Grundbedarf und Schutzmaßnahmen **vor** `blockBinding` und sperrt erst, wenn jeder dadurch entstandene Entzug wieder in `QUARANTINED` steht oder auf die Transportabsicherung wartet. Welche Schutzmaßnahmen enden, vorher festhalten, damit der Abbruch sie wieder einsetzt | Reihenfolge führt in eine Sackgasse |
| F-503 | MEDIUM | **Fehler.** Scheitert die Absicherung, soll ein schreibender Aufruf des Wegs `PAM` **immer** `NOT_SENT` sein. Die Absicherung kann aber nach dem Senden scheitern: Bei SSH wird der Schlüssel der Gegenstelle bei jedem erneuten Schlüsselaustausch geprüft, und ein Adapter kann für einen zweiten Schritt neu verbinden. Fall: `change` hat das neue Passwort gesendet, dann entfernt der Betreiber den Schlüssel, und der nächste Austausch scheitert. Mit `NOT_SENT` geht der Vorgang zurück nach `READY`. Bricht jemand ihn dort ab, lässt PAM die neue Generation vernichten, obwohl das Ziel sie vielleicht schon verwendet; das Konto ist dann ausgesperrt. `SPEC-043` verlangt bei jedem Zweifel `UNKNOWN`, und der Vertrag schränkt seine Regel mit „soweit kein anderer Ausgang vorgeht“ ein. | `LH-FA-07`; `SPEC-043`; Vertrag: `open-iam:SPEC-678` Nr. 1 („TLS je Ziel“, „SSH je Ziel“) | `spec/specification.md` · „`check` meldet `UNDETERMINED` und ein schreibender `NOT_SENT`“ (Z. 1761); `spec/specification.md` · „Jeder Zweifel, auch eine Zeitüberschreitung nach dem Absenden, ist `UNKNOWN`“ (Z. 2350) | Wie bei den Zeitgrenzen formulieren: `NOT_SENT` nur, wenn noch nichts vom Schreibaufruf gesendet sein kann, sonst `UNKNOWN`; ein schon feststehender Ausgang geht vor | Ausnahme fehlt |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-504 | LOW | **Ergänzung.** Woher PAM die **globalen Werte** hat, ist richtig erkannt, aber nicht vollständig. `tlsDeviations` steht in jedem Bericht und nennt mit `global` jeden Wert, der von der Voreinstellung abweicht, dazu das wirksame `ALLOW`. Es fehlen zwei Angaben. (a) Den Bericht erhält der Aufrufer von `initialize`, also die Komposition des Consumers. Dass sie ihn an PAM übergibt, steht nirgends; ohne Übergabe beginnt PAM keinen Aufruf, und niemand erfährt den Grund. (b) Ein Wert, der im Bericht fehlt, ist die Voreinstellung. PAM braucht sie, denn `TransportSettings` verlangt jeden Wert. Baut PAM sie fest ein, weicht es nach einer Änderung in der BLF ab. | `LH-FA-18`; Vertrag: `open-iam:SPEC-267` Nr. 1 a), Nr. 11 c) (2), f) und g), `open-iam:SPEC-428` Nr. 1 | `spec/specification.md` · „Die globalen Werte nimmt PAM aus dem Bericht der Initialisierung der BLF“ (Z. 1752) | Ergänzen: Die Komposition übergibt PAM den Bericht nach jedem Start; fehlt er, meldet PAM das. Fehlt darin ein Wert, gilt die Voreinstellung der eingebundenen BLF-Version (`SPEC-276`, `SPEC-277` und `SPEC-293` dort) | Übergabe nicht beschrieben |
| F-505 | LOW | **Ergänzung.** `sshEndpoints` hat **keine Regeln zur Gültigkeit**. Der Vertrag weist bei der Zuordnung einen leeren Eintrag, eine unzulässige Art, einen privaten Schlüssel und widersprechende Einträge derselben Gegenstelle ab und nennt im Fehler keinen Teil des Eintrags. Fall: Der Betreiber trägt versehentlich den privaten Schlüssel ein. Die BLF weist ihn ab, PAM speichert ihn und behält ihn auch in seinen Sicherungen. Auch ob PAM eine Änderung auditiert, steht nicht da; es ist die einzige Angabe, die ohne Neustart ändert, welcher Gegenstelle PAM Zugangsdaten sendet. | `LH-QA-03`; Vertrag: `open-iam:SPEC-357` Nr. 2 b), `open-iam:SPEC-1005` Nr. 3 | `spec/specification.md` · „sshEndpoints: List<SshEndpoint>“ (Z. 1644); `spec/specification.md` · „für PAM gleichlautend in `sshEndpoints`“ (Z. 1765) | Dieselben Prüfungen wie im Vertrag nennen: Eine ungültige Übergabe wird ganz abgewiesen, die vorige gilt weiter, der Fehler nennt keinen Teil des Eintrags. Jede Änderung wird mit Gegenstelle und Fingerabdruck auditiert | Eingabeprüfung fehlt |
| F-506 | LOW | **Ergänzung.** Weichen beide SSH-Angaben voneinander ab, erkennt PAM das nach dem Text nicht. Für eine Richtung stimmt das nicht: Nennt ein Auftrag der BLF `TRANSPORT_NOT_SECURED`, während die eigene Lesung mit derselben Einstellung gelingt, liegt der Unterschied beim Connector oder seiner Zuordnung. Fall: Der Betreiber ergänzt einen neuen Schlüssel nur bei PAM. Die Umgebungsabfrage gelingt, es entsteht keine Freigabesperre, PAM erteilt weiter Zugriffe, und jede Erweiterung wartet ohne Ende. Der Text behandelt das Warten nur für Entzüge. | `LH-FA-10`, `LH-FA-18`; Vertrag: `open-iam:SPEC-675` (Sicht der Aufträge), `open-iam:SPEC-677` Nr. 9 f) | `spec/specification.md` · „Weichen beide Angaben voneinander ab, erkennt PAM das nicht“ (Z. 1769); `spec/specification.md` · „PAM eskaliert ihn mit dem ersten Scheitern und nennt den Grund“ (Z. 725) | Zeigt `bindingResources` an einem Auftrag `TRANSPORT_NOT_SECURED`, setzt PAM die gleichnamige Freigabesperre auch dann, wenn die eigene Lesung gelingt, und nennt dem Betreiber die mögliche Abweichung. Sie endet, wenn kein Auftrag mehr so wartet. Als Grenze bleibt nur der bei einer Seite nicht entfernte Schlüssel | Erkennbarer Fall als nicht erkennbar beschrieben |
| F-507 | LOW | **Ergänzung.** Wird die Verbindung **während** einer Stilllegung mit Rest wieder gesichert, bemerkt das niemand. Nach der manuellen Sperre behält der Auftrag in der BLF seinen Wartegrund, auch wenn das Zertifikat erneuert ist. Fall: Zwischen beiden Bestätigungen erneuert der Betreiber das Zertifikat. Die BLF nimmt die zweite an, und Entzüge werden aufgegeben, die wieder liefen. Der Abbruch nennt nur die Rückkehr des Adapters. Auch zeigt die BLF in `connectorCode` hier keinen Grund, weil der Connector brauchbar ist; der Grund steht nur an den Aufträgen. | `LH-FA-10`, `LH-FA-18`; Vertrag: `open-iam:SPEC-675` Nr. 7 f) (1) und (2), `open-iam:SPEC-677` Nr. 9 f) | `spec/specification.md` · „Kehrt der Adapter nach dem Sperren und vor der zweiten Bestätigung zurück“ (Z. 1419); `spec/specification.md` · „und den Grund, warum der Adapter nicht arbeiten kann“ (Z. 1397) | Vor jeder Bestätigung liest PAM die Umgebung mit der Einstellung der Bindung. Gelingt das, zeigt PAM es, und die Bestätigungen verfallen wie bei der Rückkehr des Adapters. In Nr. 3 auch den Grund aus den Aufträgen zeigen | Ende des Hindernisses nicht geprüft |
| F-508 | LOW | **Ergänzung.** Welche Folge ein fehlender Nachweis `PTC-CT-29` oder `PTC-CT-30` hat, sagt weder der Vertrag noch PAM. Bei `PTC-CT-28` ist sie genannt. Fall: Ein Connector prüft bei einer zweiten Gegenstelle den Namen nicht. Der Lauf von `PTC-CT-29` fehlt, keine Operation gilt deshalb als nicht nachgewiesen, und die Bindung ist freigebbar. | `LH-QA-03`; `SPEC-006`; Vertrag: `open-iam:SPEC-678` Nr. 1 und Nr. 2, `open-iam:SPEC-682` | `spec/specification.md` · „Ein Connector mit TLS besteht `PTC-CT-29`, einer mit SSH `PTC-CT-30`“ (Z. 1780) | Sagen: Ohne bestandenen Fall für die verwendete Art der Verbindung besteht die Bindung die Eignungsprüfung nicht (`CAPABILITY_NOT_EVIDENCED`) | Pflicht ohne Folge |
| F-509 | LOW | **Ergänzung.** Die Regel für SSH-Schlüssel **nach einem Restore** steht nur in `SPEC-005`, nicht im Ablauf „Restore“. Offen ist auch, wann PAM die Einträge verwirft. Fall: Der Betreiber startet wegen eines nachgelieferten Nachweises noch einmal mit derselben Angabe. Verwirft PAM bei jedem Start mit der Angabe, sind die wieder übergebenen Schlüssel weg, und alle SSH-Ziele sind bis zur nächsten Übergabe gesperrt. | `LH-FA-17`; Vertrag: `open-iam:SPEC-428` Nr. 6 | `spec/specification.md` · „Nach einem Restore gelten die Einträge erst, wenn der Betreiber sie wieder übergibt“ (Z. 1767); `spec/specification.md` · „startet er mit der unveränderten Angabe des letzten Restores und dem Nachweis noch einmal“ (Z. 1022) | Sagen: Die Einträge entfallen je `restoreId` einmal. In „Restore“ Nr. 1 den Schritt nennen: Der Betreiber übergibt `sshEndpoints` sofort wieder; auf den Vergleich wartet das nicht, weil es allein lesende Abfragen und den Weg `PAM` betrifft | Regel nicht im Ablauf |
| F-510 | LOW | **Ergänzung, übersehen.** Der Vertrag meldet jetzt eine **verlorene Lease**: ein Logeintrag `WARN` mit `tenant_id`, `order_id` und Instanz, dazu der Zähler `blf.provisioning.lease.lost`. Kehrt der alte Aufruf zurück, nennt ein zweiter Eintrag `SENT_POSSIBLE` oder `NOT_SENT`. Das ist der einzige Hinweis auf den Fall, den PAM als Grenze beschreibt: Ein entzogener Zugang kann wieder da sein, obwohl der Entzug `VERIFIED` ist. PAM wartet dort nur auf den nächsten Bestandslauf. | `LH-FA-10`; Vertrag: `open-iam:SPEC-119` Nr. 3, `open-iam:SPEC-1008` | `spec/specification.md` · „das zeigt erst der nächste Bestandslauf oder ein erneutes Lesen“ (Z. 1732) | Ergänzen: Der Betreiber überwacht den Zähler. Bei `SENT_POSSIBLE`, und wenn nach einer verlorenen Lease kein zweiter Eintrag folgt, stößt er für die Bindung sofort einen Bestandslauf an. `SPEC-119` und `SPEC-1008` in `SPEC-017` aufnehmen | Meldung des Vertrags nicht genutzt |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-511 | INFO | **Fehler, ohne Wirkung.** Das Warten ohne Höchstzahl gilt nicht immer. Hat die Übernahme schon ein `PROCEED` erhalten oder ist ein früherer Aufruf ungeklärt, folgt der Auftrag der allgemeinen Regel und kann in `QUARANTINED` enden. PAM nimmt ihn dann über `RESUME` wieder auf; der Ablauf stimmt also, nur der Satz ist zu weit. | `open-iam:SPEC-677` Nr. 9 f) | `spec/specification.md` · „Der Auftrag wartet ohne Höchstzahl und läuft nach der Behebung ohne Entscheidung einer Person weiter“ (Z. 724) | Zu weit formuliert |
| F-512 | INFO | **Ergänzung.** Nachweise nach dem Stand `b883ad207` enthalten die neuen Teile von `PTC-CT-28` nicht. Mit dem neuen Stand gelten die betroffenen Operationen als nicht nachgewiesen, auch jeder Entzug, bis der Betreiber neue übergibt. Heute gibt es keine Installation. Für die Umsetzung heißt das: Die Nachweise werden vor dem Wechsel der BLF-Version neu erzeugt. | `open-iam:SPEC-678` Nr. 1 („Nachweis der Zeitgrenze“) | `spec/specification.md` · „Fehlt der Nachweis für eine Operation, gilt sie in der BLF als nicht nachgewiesen“ (Z. 1739) | Folge für ein Upgrade |
| F-513 | INFO | **Ergänzung.** Der Connector prüft die Grenze vor dem Senden mit einer Uhr, die nicht mit dem Prozess stehen bleibt. Auf dem Weg `PAM` ist `deadline` ein Zeitpunkt der Systemuhr; wird sie zurückgestellt, sendet der Adapter später als erlaubt, und PAM hält den Ausgang schon für `UNKNOWN`. Ein Satz genügt: Der Adapter misst ab dem Beginn des Aufrufs mit einer solchen Uhr. | `open-iam:SPEC-678` Nr. 1 | `spec/specification.md` · „Auf dem Weg `PAM` gilt dafür `deadline`“ (Z. 1723) | Art der Uhr offen |

## Fragen an den User

1. **Lockerung nach der Freigabe:** Der Betreiber kann nach der Freigabe einer Bindung die Absicherung lockern, etwa
   RSA 2048 zulassen, die Rückrufprüfung abschalten, die Anmeldung mit Passwort über SSH erlauben oder eine weitere
   ausstellende Stelle hinterlegen. Der Vertrag erlaubt das ohne neue Freigabe. PAM zeigt Abweichungen beiden Personen
   nur bei einem Freigabeantrag. Soll es dabei bleiben, oder soll PAM eine spätere Lockerung zumindest melden oder bis
   zu einer Bestätigung durch zwei Personen neue Zugriffe anhalten?
2. **Rückfrage an open-iam zu F-502:** Soll dort geklärt werden, ob ein Entzug auch dann als nicht mehr ausführbar gilt,
   wenn sein Auftrag erst unter der manuellen Sperre entstanden ist und der vorige auf die Transportabsicherung
   wartete? Der Vorschlag zu F-502 kommt ohne diese Klärung aus.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Übrige Zitate aus open-iam in beiden Dateien | Nummern und Buchstaben gelten am neuen Stand weiter; neu ist nur, was angehängt wurde |
| `tlsDeviations` bei jedem Start | Der Bericht trägt sie bei jeder Initialisierung; ein Verfahren über den Bericht ist möglich |
| Fehlende `TransportSecurityFactory` | Strenger als der Vertrag, der sie nur mit Connector verlangt; richtig, weil PAM sie selbst braucht |
| Bindung ohne BLF-Anteil eines Adapters mit Connector | Ihre Abweichungen berichtet und auditiert die BLF |
| Ausfall der Zielinstanz | `TRANSPORT_NOT_SECURED` löst ihn nicht aus; die betroffenen Bindungen sind trotzdem gesperrt |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen |

## Nicht geprüft

- Fälle und Regeln des Vertrags, die allein `iam` betreffen.
- Unveränderte Abschnitte der Spezifikation, außer wo die Änderung darauf wirkt.
- Die Umsetzung; es gibt noch keinen Code.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 3 |
| LOW | 7 |
| INFO | 3 |

## Verdikt

Vor dem Commit sind F-501, F-502 und F-503 zu beheben. Die LOW-Findings sind je ein bis zwei Sätze und sollten
mitgehen. Danach genügt eine Nachprüfung der geänderten Stellen.
