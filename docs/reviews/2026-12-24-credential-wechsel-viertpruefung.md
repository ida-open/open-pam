# Review-Report: Wechsel eines Credentials, vierte Nachprüfung — 2026-12-24

**Review-Art:** Plan — vierte Nachprüfung, begrenzt auf die Änderungen seit der dritten, gegen das Lastenheft, die Hard
Rules, die übrigen Stellen der Spezifikation und die Entscheidungen des Users.

**Gegenstand** (uncommittet, Zweig `spec-passwortwechsel`, Basis `b4fb176`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `5a2102041d6b3b4f8e96ad1eaa7f96e367786fa5526faca6184445797a20676e` |
| `spec/architecture.md` | `fbc14a51d6267a4e161077efc4cd3a19183092ce18e695119f243152a83de0cf` (unverändert) |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-credential-wechsel-drittpruefung` und seine drei Vorgänger
- Die Entscheidungen des Users, wie die Aufträge sie nennen
- `spec/lastenheft.md`, `AGENTS.md`
- LH-FA-07.a, LH-FA-18.a „Startpasswort“, `SPEC-018`, `SPEC-042` bis `SPEC-045`, `SPEC-051`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

„Rest“ nennt ein neues Finding an derselben Stelle.

| ID | Status | Begründung |
|---|---|---|
| F-425 | behoben | Eigener Abstand `retryInterval`, höchstens ein Viertel der kürzeren Frist. Rest: F-438 |
| F-426 | behoben | `check` von oben nach unten bestimmt die maßgebliche Generation vor dem Beenden der Vorgänge. Rest bei `UNDETERMINED`: F-435 |
| F-427 | behoben | `SPEC-044` nennt Abweisung und `CAPABILITY_NOT_EVIDENCED` |
| F-428 | behoben | Eine geltende Generation, die im Ziel nicht gilt, führt zu `CREDENTIAL_STATE_UNKNOWN`, vernichtet wird nichts |
| F-429 | behoben | Herausgabe nur, wenn der letzte `check` `VALID` zeigt |
| F-430 | behoben | Jede geltende Generation wird nachgeprüft. Neue Folge: F-436 |
| F-431 | behoben | `SPEC-051` verlangt jetzt auch, dass kein Vorgang offen ist |
| F-432 | behoben | „Startpasswort“ stellt auf den erfüllten Anlass ab |
| F-433 | behoben | `SPEC-043` nennt `operationId` und `deadline` für das Nachprüfen |
| F-434 | behoben | `UNDETERMINED` hindert den Abschluss ohne `endsAll` nicht |

## Restore: durchgespielte Fälle

Ausgang ist eine Sicherung, in der 5 gilt. „Vernichtet“ nennt, ob ein geltender Wert verloren geht.

| Fall | `PARALLEL` | `REPLACES` | Vernichtet |
|---|---|---|---|
| F-401: 6 im Speicher vernichtet, 5 gilt | 5 maßgeblich, bleibt `COMPLETED`; ein offener Vorgang zu 6 endet `FAILED` | wie links | nein |
| F-417, F-426: 6 gilt mit offenem Vorgang, 7 `INVALID` | 7 vernichtet, 6 fortgesetzt, 5 beendet, `COMPLETED` | wie links, ohne Beenden | nein |
| Wie oben, Vorgang zu 6 in PAM unbekannt | Wird nachgebildet, dann wie oben | wie links | nein |
| 7 gilt, offener Vorgang zu 6 | Zu 6 `ABANDONED`, 7 nachgebildet, `endsAll` beendet 5 und 6 | 7 nachgebildet, `COMPLETED` | nein |
| F-428: 7 im Speicher geltend, im Ziel `INVALID`, 6 gilt | Stand unbekannt, Anordnung, neuer Wechsel mit `endsAll` | wie links | nein |
| Alle `INVALID` | Stand unbekannt, Anordnung | wie links | nein |
| 7 `UNDETERMINED`, später `VALID` | Fortgesetzt, `COMPLETED` | wie links | nein |
| 7 `UNDETERMINED`, später `INVALID` | F-435: 5 kann ungemeldet weitergelten | F-435: `current` kann falsch bleiben | nein |
| 7 bleibt `UNDETERMINED` | Aufgeben durch zwei Personen, dann Anordnung | wie links | nein |
| Vorgang der maßgeblichen in PAM `FAILED` oder `ABANDONED` | Stand unbekannt, Anordnung | wie links | nein |
| Konto fehlt | Zeile „Konto fehlt“, danach `RETIRED` | wie links | nein |
| Speicher ohne Generation oder Vorgang in `PREPARING` | F-437 | F-437 | nein |

Jeder Fall außer F-435 und F-437 hat ein eindeutiges, erreichbares Ende. In keinem vernichtet PAM einen geltenden Wert,
weil es nur Generationen vernichten lässt, die `check` nach Ablauf der Wartezeit als `INVALID` gezeigt hat.

## Übrige Änderungen

| Ablauf | Ergebnis |
|---|---|
| `NOT_SENT` bei Verdacht | Mehrere Versuche vor Ablauf der Frist: geht auf; nach Änderung der Betriebsgrenzen: F-438 |
| Passwort von Hand geändert, nach dem Abschluss | Wird bemerkt: geht auf |
| Konto nach dem Abschluss deaktiviert, oder Prüfung einmal ohne Ergebnis | F-436 |
| Aufgegebener Aufruf wirkt nach dem nächsten Abschluss | Wird bemerkt und widerlegt: geht auf |
| Abweichende Kennung bei offenem Vorgang | Erst nach dem Aufgeben `RETIRED`: geht auf |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-435 | MEDIUM | Im Restore gilt eine Generation mit `UNDETERMINED` sofort als maßgeblich, auch wenn das Ergebnis nur vorübergehend ist. Fall wie in F-426: Die Sicherung kennt 5 und den offenen Vorgang zu 6; 6 gilt, 7 ist gescheitert und nicht vernichtet. Das Ziel ist beim `check` von 7 kurz nicht erreichbar. 7 wird maßgeblich, der Vorgang zu 6 endet `ABANDONED`. Der nächste `check` zeigt 7 als `INVALID`, der Vorgang zu 7 endet `FAILED`, und für 6 gibt es wieder keinen Vorgang. Kennt PAM den Vorgang zu 6 gar nicht, ist es ungünstiger: Nach der Tabelle ist der Stand nicht `CREDENTIAL_STATE_UNKNOWN`, weil 6 als alte Generation gilt. PAM führt weiter 5 als `current`, und bei `PARALLEL` meldet und beendet niemand 5. | `LH-FA-17`, `LH-FA-07`; `SPEC-051` | `spec/specification.md` · „abwärts, bis eine nicht `INVALID` ist“ (Z. 249); `spec/specification.md` · „zu niedrigeren enden als `ABANDONED`; eine Person braucht es dafür nicht“ (Z. 254); `spec/specification.md` · „ist das `CREDENTIAL_STATE_UNKNOWN` und wird sofort eskaliert“ (Z. 181) | Vorgänge erst beenden, nachbilden und Generationen vernichten, wenn eine Generation `VALID` ist. Bei `UNDETERMINED` ist der Stand `CREDENTIAL_STATE_UNKNOWN`, PAM hält an und wiederholt Nr. 3 je `retryInterval`; bleibt es dabei, gilt „Aufgeben“ durch zwei Personen, danach Nr. 5 | Vorläufiges Ergebnis endgültig behandelt |
| F-436 | MEDIUM | Weil PAM jetzt jede geltende Generation nachprüft, führt nach einem Abschluss auch `UNDETERMINED` zu `CREDENTIAL_STATE_UNKNOWN`: Der Absatz stellt auf „nicht mehr als `VALID`“ ab. `SPEC-043` verlangt `UNDETERMINED` für jedes gesperrte oder abgelaufene Konto. Fall: Die BLF deaktiviert ein Konto, weil kein Grant mehr besteht. Der nächste `check` meldet einen unbekannten Stand, PAM eskaliert, und eine Person soll wechseln, obwohl alles in Ordnung ist. Ebenso sperrt eine einzelne Zeitüberschreitung die Herausgabe bis zur nächsten Prüfung, die ohne offenen Vorgang erst nach `maxEnvironmentAge` fällig ist. | `LH-FA-07`, `LH-FA-11`; `SPEC-043`, `SPEC-048` | `spec/specification.md` · „Zeigt `check` sie nach dem ersten `VALID` nicht mehr als `VALID`“ (Z. 216); `spec/specification.md` · „dieselbe Beobachtung `CREDENTIAL_STATE_UNKNOWN`, und eine berechtigte Person ordnet einen neuen Wechsel an“ (Z. 220); `spec/specification.md` · „ein gesperrtes oder abgelaufenes Konto ist `UNDETERMINED`“ (Z. 2086) | Nach dem Abschluss nur `INVALID` als unbekannten Stand behandeln. Bei `UNDETERMINED` nichts herausgeben, je `retryInterval` erneut prüfen und melden, wenn es anhält; an einem von der BLF deaktivierten Konto nicht prüfen, bis es wieder aktiv ist | Fehlalarm im Normalbetrieb |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-437 | LOW | Der Restore sagt nichts zu fehlenden Teilen. (a) Der Speicher hat keine Generation, die nicht vernichtet ist, etwa weil der erste Vorgang noch in `PREPARING` war. „Jede `INVALID`“ trifft dann nur dem Wortlaut nach zu, der Vorgang endet, und der Anlass `INITIAL` braucht eine Person. (b) Ein offener Vorgang in `PREPARING` nennt eine Generation, die der Speicher nicht kennt: Nr. 2 meldet einen unbekannten Stand, Nr. 3 lässt sie vernichten, obwohl es keinen Wert gibt. (c) Die Regel wurde erst in der verlorenen Zeit freigegeben; dann fehlt die „jetzt geltende Regel“ zum Nachbilden. | `LH-FA-17`; `SPEC-042` | `spec/specification.md` · „Fehlt dort eine Generation, die PAM kennt, ist der Stand `CREDENTIAL_STATE_UNKNOWN`“ (Z. 246); `spec/specification.md` · „oder ist jede `INVALID`, ist der Stand“ (Z. 251); `spec/specification.md` · „mit dem Anlass `TAKEOVER`, der jetzt geltenden Regel“ (Z. 258) | (a) und (b): Eine Generation, die PAM nur aus einem Vorgang in `PREPARING` kennt, zählt nicht als fehlend; der Vorgang setzt mit `prepare` fort, wenn keine höhere besteht. (c): Ohne Regel ist der Stand `CREDENTIAL_STATE_UNKNOWN`, bis eine freigegeben ist | Restore-Randfälle |
| F-438 | LOW | Die Bedingung für `retryInterval` wird nur bei der Freigabe der Regel geprüft. Verkürzt der Betreiber danach `maxRevocationTime` von 4 Stunden auf 15 Minuten, bleibt eine Regel mit `retryInterval` von 1 Stunde in Kraft, und der Fall aus F-425 besteht wieder. | `LH-FA-10`, `LH-QA-10`; `SPEC-018` | `spec/specification.md` · „Er ist positiv und höchstens ein Viertel des kleineren Werts aus `completionTime` und `maxRevocationTime`“ (Z. 2126) | Im Betrieb den kleineren Wert aus `retryInterval` und einem Viertel der jetzt geltenden Fristen verwenden | Bedingung veraltet |

## Findings — INFO

Keine.

## Fragen an den User

Keine. Die Änderungen treffen keine Personenentscheidung, die der User nicht getroffen hat. Der Vorschlag zu F-435 nutzt
das schon entschiedene Aufgeben durch zwei Personen.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Verweise auf Restore-Nummern | „Aufgeben“ (Nr. 3) und `SPEC-042` (Nr. 2) zeigen auf die richtigen Schritte |
| Tabelle „Personen“ | Unverändert |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle; Zeilen über 120 Zeichen nur in Tabellen und Code |

## Nicht geprüft

- Alles, was seit der dritten Nachprüfung unverändert ist, außer wo eine Änderung darauf wirkt.
- Die Umsetzung; es gibt noch keinen Code.
- Ein neuerer Stand von open-iam als `49fccfb8a`.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 2 |
| LOW | 2 |
| INFO | 0 |

Alle 10 geprüften früheren Findings sind behoben.

## Verdikt

F-435 und F-436 sind vor dem Commit zu beheben; beide brauchen keine Entscheidung des Users. Die LOW-Findings sind
kleine Ergänzungen.
