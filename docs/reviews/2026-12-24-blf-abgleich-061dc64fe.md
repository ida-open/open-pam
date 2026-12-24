# Review-Report: Abgleich mit open-iam 061dc64fe — 2026-12-24

**Review-Art:** Plan — eng begrenzt auf „Mit Rest stilllegen“, „Lockerung melden“ und `SPEC-017`, gegen den Vertrag, das
Lastenheft und die Hard Rules.

**Gegenstand** (uncommittet, Zweig `blf-abgleich-061dc64fe`, Basis `4dbe080`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `cbe482fd427e0c6c26c9f0d28f3684afb0235916dbe952d469a17b45e4211f30` |

**Vertrag:** open-iam `061dc64fe`, verglichen mit `2764a9fac`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Die Reports `2026-12-24-blf-abgleich-2764a9fac` und `2026-12-24-lockerung-melden` samt Nachprüfungen; der Prüfauftrag
- `spec/lastenheft.md`; `AGENTS.md`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-515 | weiter behoben | Der Bedarf endet erst, wenn die BLF das Anhalten bestätigt hat |
| F-516 | weiter behoben | Nicht bestätigte Schutzwirkungen hält PAM vorher fest |
| F-522 | weiter behoben | Der kurze Weg verlangt jede festgehaltene Wirkung als bestätigt |
| F-525 | teilweise | Der engere Wert wird in Nr. 2 festgehalten; Nr. 5 nimmt ihn wieder aus, und über „Neuaufbau“ fehlt er: F-548, F-549 |
| F-542 | entfallen | Es gibt keine Wiederholung mehr, der Grundbedarf wird nicht zurückgesetzt |
| F-543 | weiter behoben | Der Hinweis auf den Abbruch steht in Nr. 3 |

## Die Fragen des Auftrags

- **Trägt die Kürzung?** Ja. `open-iam:SPEC-675` Nr. 7 f) (2) nimmt das Entfernen mit `ALWAYS` aus, mit und ohne Auftrag
  und auch unter der manuellen Sperre. Fälle, die weiter hindern, entstehen bei PAM nicht zusätzlich: `LAST` legt PAM
  nicht vor, und jeder andere Entzug hinderte schon vorher. Eine Sackgasse oder Schleife gibt es nicht mehr, und Zugang
  entsteht auf keinem Weg.
- **Ist `BINDING_RETIRING` überall als Ursache gesetzt?** Ja. Als Freigabesperre setzt PAM sie über `holdExtensions` und
  wiederholt das, bis es gelingt, auch wenn der Adapter nicht arbeitet. Beim Start setzt der Abgleich eine fehlende
  zuerst. Die BLF behält sie über Neustart und manuelle Sperre. Die Prüfung vor der Bestätigung nennt das falsche Feld:
  F-547.
- **Endet sie beim Abbruch richtig?** Ja. Ungesperrt endet sie erst, wenn der Grundbedarf wieder erfasst ist, das
  angehaltene Entfernen ist dann überholt. Gesperrt hält die Sperre bis zur neuen Freigabe alles an.
- **Passen „Neuaufbau“ Schritt 3 und die übrigen Stellen?** `retireBinding` bleibt bei einem angehaltenen Entfernen
  `BINDING_IN_USE`; der Verweis auf „Mit Rest stilllegen“ löst das. Ein Hinweis geht dabei verloren: F-549.
- **`blfSshTrust`?** Der Grundfall stimmt. Nachfolge: F-546. Restore: F-550. Mehrere Instanzen: F-551. Leerer Wert:
  F-552.
- **Gelten die übrigen Zitate weiter?** Ja. Zwischen beiden Ständen ändert open-iam nur SPEC-241, SPEC-675 Nr. 5 und
  Nr. 7 f), SPEC-677 Nr. 6 c) und Testfälle in SPEC-682. Keine Nummer hat sich verschoben.

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| Ablauf vom Ziel abgewiesen, Adapter arbeitet, Bedarf endet | Entfernen angehalten, Sperre, zwei Personen: geht auf |
| Dasselbe, Adapter arbeitet nicht | Erst Sperre, dann Bedarf beendet, Ausnahme gilt auch dort: geht auf |
| Neustart zwischen den beiden Bestätigungen | Ursache steht in der BLF weiter: geht auf |
| Zertifikat während der Stilllegung erneuert, vor der Sperre | Entzüge laufen, das Entfernen bleibt angehalten: geht auf |
| Ein Mitglied ist noch zu entfernen, Auftrag in `RETRYABLE` | PAM sperrt nicht, bis er endet: geht auf |
| Abbruch vor der Sperre | Grundbedarf zuerst, dann Ende der Ursache: geht auf |
| Engerer Ablauf nicht bestätigt, Stilllegung | Nr. 2 und Nr. 5 widersprechen sich: F-548 |
| Schlüssel allein in der BLF ergänzt, Bindung freigegeben | Mit der nächsten Umgebungsabfrage gemeldet: geht auf |
| Nachfolgerin mit anderen SSH-Einträgen in der BLF | Nie gemeldet: F-546 |
| Zuordnung entfernt und unverändert wieder übergeben | Keine Meldung: geht auf |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-546 | MEDIUM | **Fehler, die Meldung bleibt aus.** Bei einer **Nachfolge** erfährt niemand von geänderten SSH-Einträgen der BLF. PAM vergleicht die Nachfolgerin, „sobald sie vorgelegt ist“. Ihre Zuordnung in der BLF ist dann oft noch nicht übergeben, `accessId` ist leer, und PAM vergleicht nicht. Kommt der Wert später, ist er der erste einer noch nie freigegebenen Bindung, und PAM hält ihn ohne Meldung fest. Fall: Der Betreiber trägt für die neue `bindingId` allein in der BLF eine zusätzliche ausstellende Stelle ein. Der Freigabeantrag zeigt nur einen Prüfwert, der nichts über einen Unterschied sagt. Danach ändert sich der Wert nicht mehr; die Meldung kommt nie. Der Vergleich ist möglich: Der Prüfwert enthält Mandant, Fachdomäne und Einträge, nicht die `bindingId`, und ist bei gleichen Einträgen gleich. | Entscheidung des Users zur Lockerung; `LH-FA-18.b`; Vertrag: `open-iam:SPEC-675` Nr. 5 f) | `spec/specification.md` · „Den ersten Wert hält PAM ohne Meldung fest, solange die Bindung noch nie freigegeben war“ (Z. 1872); `spec/specification.md` · „Eine Nachfolgerin wird mit der abgelösten Bindung verglichen, sobald sie vorgelegt ist“ (Z. 1857) | Ergänzen: „Bei einer Nachfolgerin vergleicht PAM den ersten Wert mit dem letzten der abgelösten Bindung und meldet einen Unterschied.“ | Erster Wert verdeckt Änderung |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-547 | LOW | **Fehler, falsche Sicht.** PAM soll die Ursache vor jeder Bestätigung „an `holds`“ prüfen. `holds` ist in PAM das Feld der eigenen Bindung; dort steht `BINDING_RETIRING` immer. In der BLF nennt `holds` nur die Gründe eines Auftrags, etwa `BINDING_HOLD`, nicht die Ursache. Wörtlich umgesetzt fällt eine in der BLF fehlende Ursache nicht auf, und die Bestätigung scheitert mit `BINDING_IN_USE`. Zugang entsteht dabei nicht. | Vertrag: `open-iam:SPEC-675` Nr. 5, `open-iam:SPEC-677` Nr. 6 | `spec/specification.md` · „PAM prüft sie vor jeder Bestätigung an `holds` und setzt sie erneut, wenn sie fehlt“ (Z. 1411) | „… an `extensionHold.causes` aus `binding` …“ | Falsches Feld |
| F-548 | LOW | **Fehler, Widerspruch.** Nr. 2 zählt einen engeren, nicht bestätigten Wert zu den nicht bestätigten Schutzwirkungen. Nr. 5 führt als Exposition nur die Wirkung „einer beendeten Schutzmaßnahme“ und sagt dann, ein stehen gebliebenes Begrenzungsfeld sei für sich keine. Fall: Freigegeben ist der Ablauf 1. Januar, im Ziel steht der 1. März. Nach Nr. 2 ist das Exposition, nach Nr. 5 nicht. Außerdem bezieht sich „Sie endet erst“ jetzt dem Satzbau nach auf das Begrenzungsfeld statt auf die Exposition. | `LH-FA-10`, `LH-FA-18` | `spec/specification.md` · „Dazu zählt auch der verlangte Wert eines Begrenzungsfelds, der enger als der bestätigte“ (Z. 1398); `spec/specification.md` · „stehen bleibt, ist für sich keine: Es gibt niemandem Zugang (`LIMIT`). Sie endet erst“ (Z. 1436) | In Nr. 5 „jede nach Nr. 2 festgehaltene, nicht bestätigte Wirkung“ schreiben und den neuen Satz ans Ende stellen: „Bleibt sonst der Wert eines Begrenzungsfelds stehen, ist das keine Exposition, denn er gibt niemandem Zugang (`LIMIT`).“ | Zwei Aussagen zum selben Fall |
| F-549 | LOW | **Ergänzung.** Über **„Neuaufbau“** geht der engere Wert verloren. Schritt 3 lässt den Grundbedarf entfallen, sobald die Entzüge verifiziert sind; ein nicht bestätigter engerer Ablauf ist kein Entzug und hindert das nicht. Sein Entfernen wartet dann in `HELD`, `retireBinding` ist `BINDING_IN_USE`, und PAM wechselt zu „Mit Rest stilllegen“. Dort hält Nr. 2 den **verlangten** Wert fest, aber es verlangt ihn niemand mehr. Eine Sackgasse ist das nicht, und das Konto trägt keine Rechte mehr; nur der Hinweis fehlt. | `LH-FA-10`, `LH-FA-18.b` | `spec/specification.md` · „PAM lässt den Grundbedarf einer Ressource entfallen, sobald ihre Entzüge verifiziert sind“ (Z. 1482); `spec/specification.md` · „Dazu zählt auch der verlangte Wert eines Begrenzungsfelds“ (Z. 1398) | In Nr. 2: „der zuletzt verlangte Wert“, und in „Neuaufbau“, Schritt 3: PAM hält ihn vor dem Entfall ebenso fest | Zeitpunkt des Festhaltens |
| F-550 | LOW | **Ergänzung.** Nach einem **Restore** behält PAM den Wert aus der Sicherung. Hat der Betreiber einen Schlüssel nach der Sicherung entfernt und übergibt er der BLF jetzt versehentlich die alte Liste, ist der Prüfwert gleich, und PAM meldet nichts. Für die eigenen `sshEndpoints` ist genau dieser Fall geregelt. Dessen Meldung nennt den Schlüssel nur, wenn der Betreiber ihn auch PAM übergibt. | `LH-FA-17`; `SPEC-005` | `spec/specification.md` · „vergleicht PAM nicht und behält den letzten Wert, auch nach einem Restore“ (Z. 1870); `spec/specification.md` · „auch ein Schlüssel auf, der vorher schon entfernt war“ (Z. 1863) | Nach einem Restore den ersten nicht leeren Wert einer schon freigegebenen Bindung immer melden, mit dem Restore als Anlass, zusammengefasst mit der Meldung zu `sshEndpoints` | Rückkehr eines Schlüssels |
| F-551 | LOW | **Ergänzung.** Bei **mehreren Instanzen** sperrt die Transaktion den gespeicherten Stand und liest ihn dann; für den Wert aus der BLF steht das nicht da. Fall: Instanz A liest den alten Wert. Instanz B liest den neuen, hält ihn fest und meldet. Danach vergleicht A ihren alten Wert mit dem neuen Stand, meldet eine Änderung und schreibt den alten zurück; die nächste Lesung meldet erneut. Aus einer Änderung werden drei Meldungen. | `SPEC-005` | `spec/specification.md` · „Diese Transaktion sperrt den Stand der Bindung und liest ihn erst dann“ (Z. 1855) | Ergänzen: „`peerTrust.ssh` liest PAM erst nach dem Sperren.“ | Veralteter Wert |
| F-552 | LOW | **Ergänzung.** Ein leeres `blfSshTrust` heißt zweierlei: noch nie gelesen oder gelesen und ohne SSH-Einträge. Eine Bindung allein über TLS hat immer einen leeren Wert. Nach der Freigabe kann er als „erster Wert“ gelten, den PAM „danach“ meldet, und zwar bei jeder Lesung. Ebenso leert die BLF den Wert mit der Stilllegung, auch bei der abgelösten Bindung einer Nachfolge; liest PAM sie, bevor es selbst `RETIRED` setzt, meldet es eine Änderung, die keine ist. | Vertrag: `open-iam:SPEC-675` Nr. 5 f) | `spec/specification.md` · „Einen geänderten Wert meldet es auf demselben Weg, auch wenn er leer geworden ist“ (Z. 1866); `spec/specification.md` · „blfSshTrust: Text?, recordedAt: Instant“ (Z. 1686) | Ergänzen: „Zweimal leer ist keine Änderung. Nennt die BLF die Bindung `RETIRED`, vergleicht PAM nicht.“ | Falsche Meldung |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-553 | INFO | **Ergänzung.** Eine Änderung allein in der BLF bemerkt PAM erst mit der nächsten Umgebungsabfrage, denn von der Übergabe an die BLF erfährt es nichts. Ruht die Abfrage, etwa bei einem gesperrten oder abgewiesenen Adapter, dauert es länger. Der Vertrag empfiehlt, nach jeder Übergabe zu lesen. Die Grenze sollte die Verzögerung nennen, weil „sofort“ sonst mehr verspricht. | `SPEC-005` | `spec/specification.md` · „nach jedem Start, nach jeder Übergabe von `sshEndpoints` und mit jeder Umgebungsabfrage“ (Z. 1866) | Verzögerung nicht genannt |
| F-554 | INFO | **Ergänzung.** Die Grenze unter „Verschiedene Angaben“ ist teilweise überholt: Entfernt der Betreiber einen Schlüssel nur in der BLF, meldet PAM jetzt eine Änderung. Mehr ist möglich: Der Vertrag legt die Berechnung des Prüfwerts offen. PAM könnte ihn aus den eigenen `sshEndpoints` bilden und mit `peerTrust.ssh` vergleichen; bei gleichlautenden Angaben sind beide gleich. Dann erkennt PAM jede Abweichung zwischen den beiden Seiten. | `open-iam:SPEC-675` Nr. 5 f) | `spec/specification.md` · „Hat er einen Schlüssel nur auf einer Seite entfernt, erkennt PAM das nicht“ (Z. 1831) | Grenze überholt |

## Fragen an den User

Keine.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Löschen und Deaktivieren nach dem letzten Bedarf | Hindern weiter; PAM erteilt die Löschfreigabe schon nach „Letzter Bedarf“ |
| `peerTrust.tls` | Zu Recht nicht verwendet, PAM übergibt die Anker selbst |
| Ausgabe des Prüfwerts | Nennt weder Schlüssel noch Adresse; in Meldung und Audit unbedenklich |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen; Zeilenlänge vom Gate geprüft |

## Nicht geprüft

- Alles außerhalb der genannten Stellen, außer wo eine Änderung darauf wirkt.
- Die Umsetzung in PAM und in open-iam; beide gibt es noch nicht.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 1 |
| LOW | 6 |
| INFO | 2 |

## Verdikt

Die Kürzung trägt. Vor dem Commit ist F-546 zu beheben; ein Satz genügt. F-547 und F-548 sind Fehler mit kleiner Wirkung
und sollten mitgehen, die übrigen LOW-Findings sind je ein Satz.
