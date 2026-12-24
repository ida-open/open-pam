# Review-Report: Wechsel eines Credentials, dritte Nachprüfung — 2026-12-24

**Review-Art:** Plan — dritte Nachprüfung der Änderungen an Spezifikation und Architektur gegen das Lastenheft, die Hard
Rules, die übrigen Stellen der Spezifikation und die Entscheidungen des Users.

**Gegenstand** (uncommittet, Zweig `spec-passwortwechsel`, Basis `b4fb176`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `7352232784100a06dcdb341d85a71a178f0e8ca2eb0c83e6d080efb328b62e28` |
| `spec/architecture.md` | `fbc14a51d6267a4e161077efc4cd3a19183092ce18e695119f243152a83de0cf` |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Die drei Reports `2026-12-24-credential-wechsel`, `…-nachpruefung` und `…-zweitpruefung`
- Die Entscheidungen des Users, wie die Aufträge sie nennen
- `spec/lastenheft.md`, `AGENTS.md`, `harness/conventions.md`
- LH-FA-18.a, LH-FA-18.b, `SPEC-018`, `SPEC-039`, `SPEC-042` bis `SPEC-051`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

„Rest“ nennt ein neues Finding an derselben Stelle.

| ID | Status | Begründung |
|---|---|---|
| F-413 | behoben | `PROCESS_ENDED` beendet nur die Wartezeit, `PROCESS_ABANDONED` gibt auf; beide Stellen sagen dasselbe |
| F-414 | behoben | PAM weist die Regel ab, der Nachweis für `CHECK` belegt `others`. Rest: F-427 |
| F-415 | behoben | „Laufend nachprüfen“ gilt an jeder Bindung. Reste: F-425, F-430 |
| F-416 | behoben | Grenze ist das erste `VALID`, „Konto fehlt“ gilt in jedem Zustand. Rest: F-429 |
| F-417 | behoben | „Ein offener Vorgang“, und nach `FAILED` folgt die nächstniedrigere. Reste: F-426, F-428 |
| F-418 | behoben | Neue Fassung der Regel mit neuer Kennung; `SPEC-051` nennt den Fall. Rest: F-431 |
| F-419 | behoben | Abstand steht da, `invalidate` wird nach `NOT_SENT` von selbst wiederholt. Rest: F-425 |
| F-420 | behoben | Die Verzögerung beim Fortsetzen ist genannt |
| F-421 | behoben | Es zählt der erfüllte Anlass. Rest: F-432 |
| F-422 | behoben | `endsAll` und `UNKNOWN` enden mit dem nächsten Abschluss |
| F-423 | behoben | „nicht prüfbar oder nicht abschließbar“, „alle Generationen“ |
| F-424 | behoben | „Aufgeben“ nennt die Ausnahme nach einem Restore |

## Durchgespielte Abläufe

| Ablauf | Ergebnis |
|---|---|
| Ohne `lateEffectBound`, zwei Personen stellen `PROCESS_ENDED` fest | Ein neuer `check` entscheidet: geht auf |
| Aufgeben, während ein Aufruf noch wirken kann | Beide Feststellungen in einem Schritt: geht auf |
| Ziel mit mehreren Werten, weitere nicht auflistbar | Regel wird abgewiesen: geht auf; Ort und Code: F-427 |
| `NOT_SENT` bei Verdacht | F-425 |
| Aufgegebener Aufruf wirkt ohne BLF-Anteil doch noch | Bis zum nächsten Abschluss bemerkt: geht auf; danach: F-430 |
| Passwort von Hand geändert, zwischen `VALID` und `promote` | Bleibt `UNRESOLVED`: geht auf |
| Passwort von Hand geändert, nach `promote` | Bleibt `UNRESOLVED`; Herausgabe: F-429 |
| Konto während eines Vorgangs gelöscht | „Konto fehlt“ gilt in jedem Zustand: geht auf |
| Konto ohne BLF-Anteil ersetzt | Neue Fassung mit neuer Kennung: geht auf; Zeitpunkt von `RETIRED`: F-431 |
| `INITIAL` scheitert, `ORDERED` gelingt | Grant wird bereit: geht auf |
| Abschluss nach einem aufgegebenen Vorgang | `endsAll` und unbekannter Stand enden: geht auf |
| Restore, höhere Generation gilt | Geht auf |
| Restore, höhere `FAILED`, eigener Vorgang zur niedrigeren | F-426 |
| Restore, höhere im Speicher geltend, im Ziel ungültig | F-428 |

## `maxEnvironmentAge` je Stelle

| Stelle | Ergebnis |
|---|---|
| Schritt 4, `NOT_SENT` | Ohne schützenden Anlass brauchbar, sonst F-425 |
| Schritt 7, `NOT_SENT` | F-425 |
| Offener Vorgang, der auf ein Prüfergebnis wartet | F-425 |
| Nachprüfen nach dem Aufgeben und bei `foreignSince` | Passt |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-425 | MEDIUM | `maxEnvironmentAge` passt nicht als Abstand, wenn ein Verdacht oder ein Entzug offen ist. Der Wert begrenzt das Alter einer Lesung und steht in keinem Verhältnis zu `maxRevocationTime`. Fall: `maxEnvironmentAge` ist 24 Stunden, `maxRevocationTime` 15 Minuten. Bei `COMPROMISE` lässt sich eine Referenz zwei Sekunden lang nicht auflösen, `change` ist `NOT_SENT`. PAM darf erst nach 24 Stunden wieder aufrufen, obwohl nichts gesendet wurde; so lange gilt der gemeldete Wert. Dasselbe gilt für `invalidate`. Auch ein offener Vorgang, der auf ein Prüfergebnis wartet, braucht nach dem Wortlaut nur einmal in 24 Stunden geprüft zu werden. Den Wert hatte F-419 selbst als Beispiel genannt; für schützende Anlässe war das falsch. | `LH-FA-10`, `LH-QA-10`; `SPEC-018` | `spec/specification.md` · „und PAM darf nach erneuter Prüfung aufrufen, höchstens einmal je `maxEnvironmentAge`“ (Z. 118); `spec/specification.md` · „wiederholt PAM den Aufruf von selbst, höchstens einmal je `maxEnvironmentAge`“ (Z. 144); `spec/specification.md` · „PAM ruft `check` mindestens einmal je `maxEnvironmentAge`“ (Z. 220) | `maxEnvironmentAge` nur für das Nachprüfen ohne offenen Vorgang behalten. Für offene Vorgänge einen eigenen Abstand als Betriebsgrenze einführen oder verlangen, dass Versuche und Prüfungen vor `dueBy` mehrfach möglich sind | Abstand länger als die Frist |
| F-426 | MEDIUM | Nach einem Restore fehlt der Träger für die Schritte, wenn die maßgebliche Generation `FAILED` endet. Fall: `PARALLEL`, die Sicherung kennt 5 und einen offenen Vorgang zu 6. Danach wurde 6 abgeschlossen und 7 gescheitert, aber noch nicht vernichtet. PAM setzt den Vorgang zu 6 auf `ABANDONED`, weil 7 maßgeblich ist, und bildet 7 nach. 7 endet `FAILED`, 6 zeigt `VALID` und wird `current`. „Danach gelten“ die Schritte 5 bis 8, aber `promote`, `invalidate` und `COMPLETED` gehören zu einem Vorgang, und der zu 6 ist endgültig beendet. Gilt 5 noch, ist sie „noch zu beenden“, ohne dass jemand es tut. Weil ein Vorgang aufgegeben ist, bleibt der Stand außerdem `UNKNOWN`, bis eine Person einen weiteren Wechsel anordnet, obwohl 6 belegt gilt. | `LH-FA-17`, `LH-FA-07`; `SPEC-045`, `SPEC-051` | `spec/specification.md` · „Führt PAM selbst noch einen Vorgang zu einer niedrigeren, endet er als `ABANDONED`“ (Z. 247); `spec/specification.md` · „wird die nächstniedrigere maßgeblich, bis `check` eine als `VALID` zeigt; sie wird `current`“ (Z. 250); `spec/specification.md` · „also auch `promote` und das Beenden der alten“ (Z. 252) | Den eigenen Vorgang zu einer niedrigeren erst beenden, wenn eine höhere als `VALID` belegt ist, und bis dahin anhalten; dabei die Regel „höchstens ein offener“ in `SPEC-045` anpassen. Oder sagen, dass nach `FAILED` kein Schritt mehr von selbst folgt, der Stand unbekannt ist und eine Person einen Wechsel anordnet | Ablauf ohne Vorgang |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-427 | LOW | Die Abweisung der Regel steht nur unter „Grenze“. Wer die Regel umsetzt, liest `SPEC-044`; dort stehen die anderen Abweisungen (zweite Regel, `REPLACES` mit `KEEP_PREVIOUS`), diese nicht. Auch ein Fehler-Code fehlt. | `LH-FA-07`; `SPEC-044`, `SPEC-012` | `spec/specification.md` · „PAM weist die Freigabe einer Regel dafür ab“ (Z. 48); `spec/specification.md` · „eine zweite weist PAM bei der Freigabe ab“ (Z. 2106) | In `SPEC-044` ergänzen: Bei `PARALLEL` ohne zählenden Nachweis für `CHECK`, der `others` belegt, weist PAM die Freigabe mit `CAPABILITY_NOT_EVIDENCED` ab | Regel nicht am Suchort |
| F-428 | LOW | Nach einem Restore weiß PAM nicht, ob eine nachgebildete Generation schon einmal `VALID` war; die Tabelle „Ungeklärter Ausgang“ gilt aber nur bis dahin. Fall: 7 wurde in der verlorenen Zeit abgeschlossen und ist im Speicher `CURRENT`, danach änderte jemand das Passwort von Hand. `check` zeigt `INVALID`. Nach der Tabelle endet der Vorgang `FAILED`, und PAM lässt 7 vernichten. `SPEC-042` weist das für die geltende Generation ab, `pendingDestroy` wiederholt es ohne Ende, und `promote` einer niedrigeren ist ebenfalls `REJECTED`. | `LH-FA-17`; `SPEC-042`, `SPEC-051` | `spec/specification.md` · „die Tabelle gilt nur bis zum ersten `VALID`“ (Z. 216); `spec/specification.md` · „Die geltende Generation ist `REJECTED`“ (Z. 2025); `spec/specification.md` · „PAM wiederholt sie bis zum Erfolg“ (Z. 2173) | Eine Generation, die im Speicher `CURRENT` oder `PREVIOUS` ist, zählt als schon einmal `VALID`. Dann gilt „Neue Generation gilt nicht mehr“, und PAM vernichtet nichts | Restore-Randfall |
| F-429 | LOW | Gilt die neue Generation nach `promote` nicht mehr, darf PAM sie nach „Bezug zu Grants“ trotzdem herausgeben: Sie ist im Speicher geltend, und es besteht kein Verdacht. Der Vorgang ist nur `UNRESOLVED`, der Stand noch nicht `CREDENTIAL_STATE_UNKNOWN`. Fall: Jemand ändert das Passwort von Hand, während PAM auf Verbraucher wartet. Eine Person erhält einen Wert, den das Ziel ablehnt, und zählt danach als Empfänger. | `LH-FA-07`, `LH-FA-06` | `spec/specification.md` · „ist die neue Generation im Speicher geltend und besteht kein Verdacht, darf es diese herausgeben“ (Z. 231); `spec/specification.md` · „das Passwort im Ziel von Hand geändert hat, ist der Vorgang `UNRESOLVED`“ (Z. 215) | Herausgabe zusätzlich davon abhängig machen, dass der letzte `check` die Generation als `VALID` zeigt | Bedingung unvollständig |
| F-430 | LOW | Nach einem gewöhnlichen Abschluss sieht der Text keine Prüfung vor; nachgeprüft wird nur nach dem Aufgeben bis zum nächsten Abschluss, bei `foreignSince` und bei offenen Vorgängen. Die Regel „Nach dem Abschluss ist dieselbe Beobachtung `CREDENTIAL_STATE_UNKNOWN`“ hat damit keinen Auslöser. Ebenso bleibt unbemerkt, wenn ein aufgegebener Aufruf erst nach dem folgenden Abschluss wirkt. | `LH-FA-07`, `LH-FA-14` | `spec/specification.md` · „Nach dem Abschluss ist dieselbe Beobachtung `CREDENTIAL_STATE_UNKNOWN`“ (Z. 217); `spec/specification.md` · „ob die zuletzt geltende Generation noch gilt, bis ein späterer Wechsel abgeschlossen ist“ (Z. 209) | Jede geltende Generation laufend nachprüfen, oder mindestens vor jeder Herausgabe, und das unter „Laufend nachprüfen“ nennen | Regel ohne Auslöser |
| F-431 | LOW | `SPEC-051` und LH-FA-07.a nennen bei abweichender Kennung verschiedene Bedingungen für `RETIRED`. LH-FA-07.a verlangt, dass kein Vorgang offen ist, `SPEC-051` nur, dass kein Aufruf mehr wirken kann. Fall: `invalidate` ist `NOT_SENT` mit `CREDENTIAL_IDENTITY_MISMATCH`, der Vorgang wartet auf das Aufgeben, und kein Aufruf wirkt noch. Nach `SPEC-051` ist das Credential schon `RETIRED`, mit offenem Vorgang. | `LH-FA-13`; `SPEC-051` | `spec/specification.md` · „Sobald kein Vorgang offen ist, endet das alte Credential (`RETIRED`)“ (Z. 69); `spec/specification.md` · „wenn das Konto fehlt oder eine andere Kennung trägt und kein Aufruf mehr wirken kann“ (Z. 2170) | In `SPEC-051` „und kein Vorgang offen ist“ schreiben; nach „Stilllegung und Nachfolge“ schließt das wirkende Aufrufe ein | Zwei Bedingungen |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-432 | INFO | LH-FA-18.a, „Startpasswort“, macht die Bereitschaft weiter von „diesem Wechsel“ mit Anlass `INITIAL` abhängig. LH-FA-07.a stellt jetzt auf den erfüllten Anlass ab, gleich mit welchem Vorgang. | `LH-FA-07`, `LH-FA-18` | `spec/specification.md` · „Bis dieser Wechsel abgeschlossen ist (LH-FA-07.a, Anlass `INITIAL`)“ (Z. 466) | Wortlaut nicht nachgezogen |
| F-433 | INFO | Beim Nachprüfen ohne offenen Vorgang verlangt `RotationCall` eine `operationId` und eine `deadline`. Welche PAM dann übergibt, steht nicht da; naheliegend ist der letzte Vorgang des Credentials. | `SPEC-043` | `spec/specification.md` · „operationId: UUID, instance: InstanceView“ (Z. 2046) | Feld ohne Herkunft |
| F-434 | INFO | Schritt 8 sagt bei `UNDETERMINED` nur, dass PAM erneut prüft. Ohne `endsAll` ist `others` keine Bedingung des Abschlusses; der Satz lässt sich aber so lesen, dass der Vorgang so lange offen bleibt. | `LH-FA-07` | `spec/specification.md` · „Bei `UNDETERMINED` prüft PAM erneut“ (Z. 153) | Mehrdeutiger Satz |

## Fragen an den User

Keine. Die Änderungen treffen keine Personenentscheidung, die der User nicht getroffen hat.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `SPEC-039` gegen LH-FA-07.a | Beide Feststellungen haben an beiden Stellen dieselbe Bedeutung |
| Tabelle „Personen“ gegen die Entscheidungen | Unverändert richtig; der Satz darunter trifft jetzt zu |
| Umfang gegenüber `spec/lastenheft.md` | Der Entwurf erweitert es nicht |
| Klartext | Keine Struktur und kein Code trägt einen Wert |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle; Zeilen über 120 Zeichen nur in Tabellen und Code |

## Nicht geprüft

- Die Umsetzung; es gibt noch keinen Code.
- Die Entscheidungen des Users an ihrer Quelle; maßgeblich war die Aufzählung in den Aufträgen.
- Ein neuerer Stand von open-iam als `49fccfb8a`.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 2 |
| LOW | 5 |
| INFO | 3 |

Alle 12 geprüften früheren Findings sind behoben.

## Verdikt

F-425 und F-426 sind vor dem Commit zu beheben; beide brauchen keine Entscheidung des Users. Kein Finding meldet einen
falschen Erfolg. Die LOW-Findings sind kleine Ergänzungen, meist ein Satz.
