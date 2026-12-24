# Review-Report: Abgleich mit open-iam 2764a9fac, Nachprüfung — 2026-12-24

**Review-Art:** Plan — Nachprüfung, begrenzt auf die Korrekturen zu F-501 bis F-513, gegen den Vertrag, das Lastenheft,
die Hard Rules und die übrigen Stellen der Spezifikation.

**Gegenstand** (uncommittet, Zweig `blf-abgleich-2764a9fac`, Basis `a994a92`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `f002b5c454760d4c71eba8f334f37d19285175e3f3d0f2b2ae0ab465b1d036eb` |
| `spec/architecture.md` | `c180f5ac1562f538197c5b72245bcf4126e234abbba64145cffacc36e3bfa98f` (wie im vorigen Report) |

**Vertrag:** open-iam `2764a9fac`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-blf-abgleich-2764a9fac` und der Prüfauftrag mit den beiden Abweichungen von seinen Vorschlägen
- Der Vergleich der geprüften Fassung mit der des vorigen Reports
- `spec/lastenheft.md`; `AGENTS.md`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-501 | behoben | Eigene Lesung je Bindung, Zeilen je Einstellung, abweichende Merkmale nach Reichweite; ein Rest beim Ausfall der Zielinstanz in F-517 |
| F-502 | behoben | Die neue Reihenfolge löst den gemeldeten Fall. Ein seltener Fall mit einem Auftrag in `HELD` bleibt offen: F-515 |
| F-503 | behoben | `UNKNOWN`, sobald etwas gesendet sein kann; ein feststehender Ausgang geht vor |
| F-504 | behoben | Übergabe durch die Komposition und Herkunft der Voreinstellungen sind genannt |
| F-505 | behoben | Prüfung, Abweisung als Ganzes und Audit entsprechen dem Vertrag |
| F-506 | behoben | Allein zu melden genügt, siehe unten |
| F-507 | behoben, mit neuem Fehler | Das Ende des Hindernisses wird geprüft, aber mit einer Lesung, die etwas anderes prüft: F-514 |
| F-508 | behoben | Ohne bestandenen Fall besteht die Bindung die Eignungsprüfung nicht |
| F-509 | behoben | Je `restoreId` einmal, im Ablauf genannt, unabhängig vom Vergleich |
| F-510 | behoben | Hinweis und Folge sind richtig; zur Zuordnung F-519 |
| F-511 | behoben | Beide Bedingungen des Vertrags stehen da |
| F-512 | behoben | Neue Nachweise kommen mit der neuen BLF-Version |
| F-513 | behoben | Art der Uhr genannt |

## Die beiden Abweichungen von den Vorschlägen

**F-502, Bedarf erst nach bestätigtem Anhalten beenden:** Das trägt, mit der Ausnahme in F-515.

- **Gemischter Auftrag:** Für PAM entsteht keiner. Der Vertrag bildet ihn nur für eine Fachdomäne mit `RestoreHold`, und
  PAM setzt das nicht um (LH-FA-18.a, „Übernahme einer vorhandenen Ressource“). Entzug und Erweiterung sind getrennt:
  Der Entzug läuft unter dem Anhalten, die Erweiterung geht nach `HELD`.
- **Eine Erweiterung in `HELD`** hindert die Stilllegung nicht, denn sie ist kein ausstehender Entzug. Anders ist es,
  wenn sie selbst etwas entfernt (F-515).
- **Ein neuer Entzug** wird vor der Sperre verifiziert oder erreicht `QUARANTINED` oder das Warten auf die Absicherung.
  Fällt der Adapter währenddessen aus, ist jeder Entzug nicht mehr ausführbar, und PAM kann sperren.
- **Das Anhalten ist nötig:** Ohne es stellte das Ende einer Schutzmaßnahme her, was ein noch lebender Bedarf verlangt.

**F-506, nur melden:** Das genügt. Ein Zugriff, dessen Erweiterung wartet, wird nicht als bereit ausgegeben, es öffnet
sich also nichts. Die Begründung ist nicht ganz gesichert: Der Vertrag prüft das Anhalten je Schreibaufruf, und ein
Auftrag, der schon beim Lesen scheitert, könnte seinen Grund behalten. Für die Entscheidung kommt es darauf nicht an.

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| Zertifikat abgelaufen, Stilllegung, Grundbedarf endet vor der Sperre | Neuer Entzug scheitert an der Absicherung und wartet, danach sperrt PAM: geht auf |
| Zertifikat zwischen den Bestätigungen erneuert | Lesung gelingt, Abbruch: geht auf |
| Nur der Weg der BLF ist nicht gesichert | Jede Bestätigung verfällt: F-514 |
| Letzter Ablauf nie bestätigt | Auftrag bleibt in `HELD`: F-515 |
| Abbruch vor der Sperre | Schutzmaßnahmen zuerst wieder erfasst, Anhalten endet erst danach: geht auf |
| Adapter fällt aus, nachdem der Bedarf beendet ist | Kein Entzug ist mehr ausführbar, PAM sperrt: geht auf |
| Zwei Bindungen einer Instanz, eine Absicherung scheitert | Nur diese ist gesperrt: geht auf |
| Erneuter Start mit derselben Restore-Angabe | SSH-Einträge bleiben: geht auf |
| Schlüsselaustausch scheitert nach gesendetem `change` | `UNKNOWN`, weiter mit „Ungeklärter Ausgang“: geht auf |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-514 | MEDIUM | **Fehler, mögliche Sackgasse; mein Vorschlag zu F-507 war falsch.** Gelingt vor einer Bestätigung die Lesung der Umgebung, gilt das wie die Rückkehr des Adapters, und die Bestätigungen verfallen. Diese Lesung verwendet aber `probeSecrets` und `sshEndpoints` von PAM, der wartende Entzug die Zugangsdaten und SSH-Schlüssel der BLF. Fall: Die Schreibzugangsdaten sind ein SSH-Schlüssel, den die Regeln der Absicherung nicht annehmen, die lesenden sind zulässig. Der Entzug wartet mit `TRANSPORT_NOT_SECURED`, die Umgebung ist immer lesbar. Jede Bestätigung verfällt, die Stilllegung kommt nie zustande, und nach dem Abbruch wartet derselbe Entzug wieder. Dasselbe gilt bei verschiedenen Angaben auf beiden Seiten, die `SPEC-005` selbst als möglichen Fall nennt. | `LH-FA-10`, `LH-FA-18`; Vertrag: `open-iam:SPEC-675` Nr. 7 f) (2), `open-iam:SPEC-678` Nr. 1 („SSH je Ziel“) | `spec/specification.md` · „liest PAM vor jeder Bestätigung die Umgebung mit der Einstellung der Bindung; gelingt das, gilt es wie die Rückkehr des Adapters“ (Z. 1416); `spec/specification.md` · „ist die Verbindung dann wieder gesichert oder bricht eine Person“ (Z. 1434); `spec/specification.md` · „während die eigene Lesung derselben Bindung gelingt“ (Z. 1803) | Nur ein **Wechsel** zählt: Scheiterte die Lesung beim Sperren und gelingt sie jetzt, gilt der Abbruch. Gelang sie schon beim Sperren, während der Entzug wartete, sagt sie nichts; dann zeigt PAM beides den Personen als Teil des Grunds, und sie dürfen bestätigen. Im Abbruch „ist die Verbindung dann wieder gesichert“ ebenso fassen | Prüfung misst den falschen Weg |
| F-515 | MEDIUM | **Fehler, seltene Sackgasse.** Unter dem Anhalten kann ein Auftrag entstehen, der einen Inhalt entfernt und doch als **Erweiterung** gilt: das Entfernen eines Begrenzungsfelds (`removalGrants = ALWAYS`). Er geht nach `HELD` und zählt dort auf Dauer als ausführbar; der Vertrag nimmt nur `QUARANTINED`, das Warten auf die Absicherung und den ungeklärten Aufruf aus. Fall: Der letzte Grant setzt einen neuen Ablauf, das Ziel weist den Wert ab, der Auftrag steht in `QUARANTINED`. Der Grundbedarf nennt diesen letzten Wert. Endet er, ist der nie bestätigte Wert zu entfernen, und damit, was das Ziel in diesem Feld führt. Der neue Auftrag wartet in `HELD`. PAM sperrt nie, und nach einer Sperre wäre `abandonBinding` `BINDING_IN_USE`. Das Anhalten zu lösen hilft nicht, denn dann fiele der alte Ablauf weg. Das folgt aus dem Wortlaut; einen Vertragsfall dafür gibt es nicht. | `LH-FA-18`; Vertrag: `open-iam:SPEC-675` Nr. 7 f) (2), `open-iam:SPEC-677` Nr. 1 b), Nr. 6 und Nr. 7 a), `open-iam:SPEC-679` Nr. 4 e) (1) | `spec/specification.md` · „PAM sperrt erst, wenn jeder von ihnen verifiziert oder nicht mehr ausführbar ist“ (Z. 1399); `spec/specification.md` · „der Grundbedarf den letzten Wert, aber nur, solange kein Grant die Ressource nutzt“ (Z. 799) | Vor dem Ende des Grundbedarfs setzt PAM jedes Begrenzungsfeld ohne bestätigten Wert auf den zuletzt im Ziel gelesenen und wartet, bis die BLF ihn bestätigt; danach gilt er weiter als verlangt, und nichts ist zu entfernen. Gelingt das nicht, bleibt der Abbruch | Erweiternde Entfernung nicht bedacht |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-516 | LOW | **Ergänzung.** Endet eine Schutzmaßnahme, deren Wirkung **noch nicht bestätigt** ist, kann ihr Entzug entfallen, statt zum Rest zu gehören. Fall: Eine Schutzmaßnahme deaktiviert ein Konto, der Auftrag wartet auf die Absicherung. PAM beendet Bedarf und Maßnahme. Für das Aktivsein gilt in der BLF danach allein die Behandlung nach dem letzten Bedarf, und bei `RETAIN` gibt es keine. Der Rest nennt das Konto dann nicht mehr als offen, obwohl es aktiv ist. Neu ist: Wird die Verbindung noch vor der Sperre gesichert, deaktiviert es auch niemand mehr. Der Verlust selbst bestand schon in der alten Reihenfolge. | `LH-FA-10`; Vertrag: `open-iam:SPEC-675` Nr. 2 b), `open-iam:SPEC-677` Nr. 7 a) | `spec/specification.md` · „PAM hält zuerst fest, welche Schutzmaßnahmen enden werden“ (Z. 1395); `spec/specification.md` · „die endenden Schutzmaßnahmen und den Grund“ (Z. 1408) | Auch festhalten, welche Wirkung jeder Maßnahme noch nicht bestätigt ist. PAM zeigt sie im Rest und führt sie nach der Stilllegung als eskalierte Exposition wie einen offenen Entzug | Unbestätigte Schutzwirkung verschwindet |
| F-517 | LOW | **Fehler, geringe Wirkung.** Die Regel zum **Ausfall der Zielinstanz** zählt noch je Adapterinstanz, nicht je Einstellung. Fall: Es gibt nur eine Adapterinstanz mit zwei Bindungen. Die Lesung mit der Einstellung von B2 läuft in eine kurze Zeitgrenze (`UNKNOWN`), die von B1 gelingt. PAM liest über „alle anderen Adapterinstanzen“, findet keine und kann den Ausfall feststellen, obwohl B1 das Ziel gerade gelesen hat. Dann sind wieder beide gesperrt. | `LH-FA-18`; `SPEC-005` | `spec/specification.md` · „PAM sofort über alle anderen Adapterinstanzen dieser Zielinstanz; liefert keine Instanz `READ`“ (Z. 656) | „über alle anderen Adapterinstanzen und Einstellungen dieser Zielinstanz; liefert keine Lesung `READ`“ | Regel nicht nachgezogen |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-518 | INFO | **Ergänzung.** Gelingen nach dem Ende des Bedarfs alle Entzüge, bleibt kein Rest. Nach dem Text sperrt PAM trotzdem und verlangt zwei Bestätigungen. Ein Halbsatz genügt: Dann gilt „Neuaufbau“, Schritt 3. | `LH-FA-18` | `spec/specification.md` · „PAM sperrt erst, wenn jeder von ihnen verifiziert“ (Z. 1399) | Kürzerer Weg |
| F-519 | INFO | **Ergänzung.** Der Logeintrag zur verlorenen Lease nennt Mandant und Auftrag, nicht die Bindung. Der Betreiber braucht für den Bestandslauf jemanden, der den Auftrag der Bindung zuordnet, etwa über die Sicht der Aufträge in PAM. | `open-iam:SPEC-119` Nr. 3 | `spec/specification.md` · „veranlasst er für die Bindung sofort einen Bestandslauf“ (Z. 1754) | Zuordnung fehlt |

## Fragen an den User

Keine neue. Offen ist Frage 1 des vorigen Reports (Lockerung der Absicherung nach der Freigabe); der Text dazu ist
unverändert.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `BindingReading` | Trägt Gelingen, Code und Zeitpunkt je Bindung; die Werte bleiben an Ziel- und Adapterinstanz |
| Prüfung der SSH-Einträge | Entspricht `open-iam:SPEC-357` Nr. 2 b) |
| Verlorene Lease | Bedeutung von `SENT_POSSIBLE` und eines fehlenden Eintrags richtig |
| `SPEC-017` | Nennt alle neu zitierten Kennungen |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen; Zeilenlänge vom Gate geprüft |

## Nicht geprüft

- Alles, was seit dem vorigen Report unverändert ist, außer wo eine Korrektur darauf wirkt.
- Die Umsetzung; es gibt noch keinen Code.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 2 |
| LOW | 2 |
| INFO | 2 |

## Verdikt

Alle 13 Findings sind in der Sache behoben. Vor dem Commit sind F-514 und F-515 zu beheben; beide betreffen allein „Mit
Rest stilllegen“. F-516 und F-517 sind je ein Satz und sollten mitgehen. Danach genügt ein Blick auf diese Sätze.
