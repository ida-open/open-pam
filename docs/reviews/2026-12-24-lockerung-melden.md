# Review-Report: Lockerung der Transportabsicherung melden — 2026-12-24

**Review-Art:** Plan — eng begrenzt auf „Lockerung melden“ und `TransportView` in `SPEC-005` sowie auf die Sätze zu
F-527 bis F-529 in „Mit Rest stilllegen“, gegen den Vertrag, das Lastenheft und die Hard Rules.

**Gegenstand** (Zweig `blf-abgleich-2764a9fac`, Basis `74c30b2`; `SPEC-005` uncommittet, die Sätze zu F-527 bis F-529
aus `433d443`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `3c339037c05b46ad58072dfe0bc2fc992d8c5d7da0d37b9295792ca2b4d22970` |

**Vertrag:** open-iam `2764a9fac`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-blf-abgleich-2764a9fac-drittpruefung` und der Prüfauftrag samt Entscheidung des Users
- `spec/lastenheft.md`; `AGENTS.md`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-527 | behoben | Das Warten endet auch mit `QUARANTINED` und mit dem Warten auf die Absicherung |
| F-528 | behoben | Festgehaltenes bleibt bei Neubeginn und Abbruch stehen; der Abbruch erfasst den Grundbedarf mit den Werten der letzten Freigabe |
| F-529 | nicht behoben | Der Satz folgt meinem Vorschlag, und der war falsch: F-531 |

## Die Fragen des Auftrags

- **Ist die Liste „Lockerer“ vollständig?** Für alles, was der Betreiber einstellen kann, ja: `SPEC-267` Nr. 11 kennt
  drei Werte, `SPEC-1005` Nr. 7 zwei, dazu Anker, Schlüssel und ausstellende Stellen. Ein bekannter Schlüssel an einer
  neuen Gegenstelle zählt als neu, weil der Stand die Gegenstelle führt. Eine Grenze fehlt: F-536.
- **Neustart?** Der Stand ist gespeichert; für neue Bindungen fehlt der erste: F-530.
- **Mehrere Instanzen?** Doppelte Meldung möglich: F-533.
- **Restore?** Nicht festgelegt: F-534. TLS-Werte kommen aus der Komposition; eine Lockerung aus der verlorenen Zeit
  meldet PAM erneut, das ist richtig.
- **Nachfolge?** Der Vergleich mit der abgelösten Bindung stimmt; doppelt geregelt: F-537.
- **Adapter ohne Connector?** Geht auf, weil PAM Anker und Abweichungen selbst aus `AdapterConnection` kennt.
  **Abgewiesene Adapter:** F-532.
- **Nennt die Meldung etwas Unzulässiges?** Nein. Anker und Schlüssel der Gegenstellen sind öffentlich, die Begründung
  ist eine Kennung ohne Freitext, und Referenzen auf Zugangsdaten kommen nicht vor.
- **Verlorene Meldungen?** Bei einem Absturz nein; durch den fehlenden ersten Stand ja: F-530.

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| Globales `rsaMinBits` von 3000 auf 2048, Bindung ohne eigenen Eintrag | Gemeldet |
| Strengerer Eintrag der Bindung entfällt, globaler Wert ist schwächer | Gemeldet, weil PAM wirksame Werte vergleicht |
| Bindung nach dem Start freigegeben, danach `OFF` mit Neustart | Nicht gemeldet: F-530 |
| Absturz zwischen Vergleich und Meldung | Nächster Start meldet: geht auf |
| Ungültige Übergabe von `sshEndpoints` | Vorige gilt weiter, keine Meldung: geht auf |
| Schlüssel entfernt, später wieder übergeben | Als neu gemeldet: geht auf |
| Adapter eine Zeit lang nicht eingebunden | Falsche Meldungen möglich: F-532 |
| Stilllegung bei dauerhaft abgelaufenem Zertifikat | Schleife ohne Ende: F-531 |
| Stilllegung bei dauerhaft abgeschaltetem Ziel | Neuer Auftrag in `QUARANTINED`, Schritt 3 folgt: geht auf |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-530 | MEDIUM | **Fehler, die Meldung bleibt aus.** Der Text nennt zwei Zeitpunkte, zu denen PAM den Stand festhält: nach einem Start und bei einer Übergabe von `sshEndpoints`. Das **Anlegen einer Bindung** fehlt: Der erste Satz verlangt einen Stand je Bindung, sagt aber nicht, wann er entsteht. Fall: Eine Bindung über TLS wird im laufenden Betrieb vorgelegt und mit `REQUIRE` freigegeben. Der Betreiber trägt danach `OFF` ein und startet neu. PAM hat für sie noch keinen Stand, also gibt es „nichts zu vergleichen“; `OFF` wird still zum ersten Stand. Der Verweis auf den Freigabeantrag hilft nicht, denn der zeigte `REQUIRE`. Betroffen ist jede neue Bindung bis zum nächsten Start, bei der ersten Lockerung nach der Freigabe. Genau diese soll nach der Entscheidung des Users gemeldet werden. | Entscheidung des Users zur Lockerung; `LH-QA-03`, `LH-FA-18` | `spec/specification.md` · „PAM vergleicht sie nach jedem Start, sobald der Bericht der Initialisierung vorliegt“ (Z. 1845); `spec/specification.md` · „Für eine Bindung ohne festgehaltenen Stand gibt es nichts zu vergleichen“ (Z. 1856) | „PAM hält den ersten Stand in der Transaktion fest, in der es die Bindung anlegt.“ Der Satz zur Bindung ohne Stand entfällt dann oder gilt allein für diesen ersten Stand | Erster Stand fehlt |
| F-531 | MEDIUM | **Fehler, Schleife ohne Ende.** Mein Vorschlag aus F-529 war falsch: Dass kein Auftrag mehr mit `TRANSPORT_NOT_SECURED` wartet, belegt keine gesicherte Verbindung. Fall: Das Zertifikat ist abgelaufen, alle Aufträge warten. Schritt 3 beendet den Bedarf. Die wartenden Aufträge sind damit überholt und enden; die neuen Entzüge tragen den Grund erst nach ihrem ersten Versuch. Bis dahin wartet kein Auftrag mit diesem Code. PAM hält die Verbindung für gesichert, erfasst Grundbedarf und Schutzmaßnahmen neu und beginnt Nr. 2 von vorn, obwohl das Zertifikat weiter abgelaufen ist. Beim nächsten Durchlauf geschieht dasselbe. Die Stilllegung erreicht die Sperre nicht, und Schutzmaßnahmen enden und beginnen im Wechsel. | `LH-FA-18`; Vertrag: `open-iam:SPEC-677` Nr. 2 b) und Nr. 9 f) | `spec/specification.md` · „Wieder gesichert ist sie, wenn kein Auftrag der Bindung mehr mit `TRANSPORT_NOT_SECURED` wartet“ (Z. 1410) | Einen Beleg verlangen: „Wieder gesichert ist sie, wenn nach dem letzten Ergebnis mit `TRANSPORT_NOT_SECURED` ein Aufruf eines Auftrags der Bindung das Ziel erreicht hat, etwa mit einer Bestätigung. Dass kein Auftrag mehr so wartet, genügt nicht.“ | Fehlen als Beleg gewertet |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-532 | LOW | **Ergänzung.** Was mit dem Stand geschieht, wenn der Adapter **nicht eingebunden** ist, steht nicht da. Fehlt er in der Komposition, hat PAM für ihn keine `AdapterConnection`. Als „keine Anker“ gelesen, meldet PAM den Trust Store der Plattform als Lockerung und bei der Rückkehr jeden Anker als neu. Bei einem abgewiesenen Adapter mit ungültigen Werten startet die Installation, und es gibt nichts Gültiges zu vergleichen. Wirksam ist in beiden Fällen keine Einstellung. | `LH-FA-18.a`; `SPEC-005` | `spec/specification.md` · „hält je nicht stillgelegter Bindung die zuletzt wirksame Einstellung“ (Z. 1843); `spec/specification.md` · „für einen abgewiesenen Adapter gilt dasselbe wie bei den Zeitgrenzen“ (Z. 1837) | Sagen: Ist der Adapter nicht eingebunden, bleibt der Stand stehen; PAM vergleicht, sobald er wieder eingebunden ist | Fall nicht geregelt |
| F-533 | LOW | **Ergänzung.** Bei **mehreren Instanzen von PAM** vergleicht jede nach ihrem Start. Starten zwei zugleich, können beide denselben alten Stand lesen und dieselbe Lockerung zweimal melden. Die Transaktion schützt vor dem Verlust, nicht vor der Doppelung. | `SPEC-005` | `spec/specification.md` · „PAM hält den neuen Stand in derselben Transaktion fest, in der es die Meldung dauerhaft vormerkt“ (Z. 1855) | Ergänzen: Die Transaktion liest und vergleicht den Stand unter einer Sperre; findet sie den neuen Stand schon vor, meldet sie nichts | Doppelte Meldung |
| F-534 | LOW | **Ergänzung.** Nach einem **Restore** entfallen die SSH-Einträge und werden danach neu übergeben. Ob der Stand mit entfällt, steht nicht da. Bleibt er aus der Sicherung stehen, gilt ein Schlüssel, der nach der Sicherung entfernt und jetzt versehentlich wieder übergeben wurde, als bekannt; niemand erfährt davon. Entfällt er, meldet PAM jeden Schlüssel jeder Bindung als neu. Das ist sicher, aber viel auf einmal. | `LH-FA-17`; `SPEC-005` | `spec/specification.md` · „damit kein entfernter Schlüssel zurückkehrt“ (Z. 1829); `spec/specification.md` · „und bei jeder Übergabe von `sshEndpoints` mit den neuen Werten“ (Z. 1845) | Festlegen: Die SSH-Schlüssel im Stand entfallen mit den Einträgen. Die Meldung nach der neuen Übergabe nennt den Restore und fasst je Adapterinstanz zusammen | Restore nicht geregelt |
| F-535 | LOW | **Ergänzung.** Der Inhalt der Meldung nennt bei Schlüsseln allein den Fingerabdruck. **Gegenstelle** und Art (Schlüssel oder ausstellende Stelle) stehen im Stand, aber nicht in der Meldung. Ohne sie kann die Person nicht beurteilen, wofür der neue Schlüssel gilt; eine ausstellende Stelle reicht viel weiter als ein einzelner Schlüssel. | `SPEC-005` | `spec/specification.md` · „bei Schlüsseln und Ankern der Fingerabdruck, bei einer Abweichung ihre Begründung“ (Z. 1853) | „bei Ankern der Fingerabdruck, bei SSH-Schlüsseln dazu Gegenstelle und Art“. Das Audit nennt die Gegenstelle schon | Inhalt unvollständig |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-536 | INFO | **Ergänzung.** Ändert sich der **Inhalt** des Trust Store der Plattform, etwa mit einem neuen Basis-Image, nimmt eine Bindung ohne eigene Anker andere Stellen an. PAM sieht das nicht. Es gehört als zweite Grenze neben die zu den SSH-Schlüsseln der BLF. | `open-iam:SPEC-678` Nr. 1 | `spec/specification.md` · „Trust Store der Plattform statt eigener Anker (`trustAnchors` leer)“ (Z. 1850) | Grenze nicht genannt |
| F-537 | INFO | **Ergänzung.** Die Nachfolge ist an zwei Stellen geregelt: LH-FA-18.b meldet beim Vorlegen jeden Unterschied, ohne Empfänger, `SPEC-005` jede Lockerung an die Freigebenden. Ein Verweis von der ersten auf die zweite Stelle verhindert zwei Meldungen zum selben Vorgang. | `LH-FA-18.b` | `spec/specification.md` · „PAM meldet beim Vorlegen, wenn die Werte beider Bindungen verschieden sind“ (Z. 1351); `spec/specification.md` · „Eine Nachfolgerin wird mit der abgelösten Bindung verglichen, sobald sie vorgelegt ist“ (Z. 1857) | Doppelt geregelt |

## Fragen an den User

1. Einen neuen SSH-Schlüssel, den der Betreiber allein in der Zuordnung der BLF hinterlegt, sieht PAM nicht. Er gilt
   aber für die Verbindung, über die die BLF schreibt. Die BLF auditiert die Übergabe nur mit der `bindingId`, nicht mit
   dem Schlüssel. Genügt die benannte Grenze, oder soll open-iam gefragt werden, ob es PAM eine solche Änderung
   nennen kann?

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Entscheidung des Users | Empfänger, Umfang, kein Halt und keine Bestätigung stehen im Text |
| Struktur `TransportView` | Alle verglichenen Werte sind geführt; `trustAnchors` leer heißt Trust Store der Plattform wie im Vertrag |
| Prüfwerte | Der Stand geht in keinen Prüfwert ein; eine Lockerung macht keine Freigabe hinfällig |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen; Zeilenlänge vom Gate geprüft |

## Nicht geprüft

- Alles außerhalb der genannten Stellen, außer wo eine Änderung darauf wirkt.
- Der Weg, auf dem eine Meldung die Personen erreicht; die Spezifikation legt ihn allgemein noch nicht fest.
- Die Umsetzung; es gibt noch keinen Code.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 2 |
| LOW | 4 |
| INFO | 2 |

## Verdikt

Vor dem Commit ist F-530 zu beheben; ein Satz genügt. F-531 steht schon in `433d443` und ist vor dem Merge zu beheben.
Die LOW-Findings sind je ein Satz und sollten mitgehen.
