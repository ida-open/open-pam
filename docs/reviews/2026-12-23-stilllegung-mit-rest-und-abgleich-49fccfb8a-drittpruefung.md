# Review-Report: Stilllegung mit Rest und Abgleich mit open-iam 49fccfb8a, Drittprüfung — 2026-12-24

**Review-Art:** Plan — Prüfung der Korrekturen zu F-361 bis F-364 und der dafür neuen und geänderten Sätze.

**Gegenstand** (uncommittet, Zweig `blf-abgleich-49fccfb8a`, Basis `a49abe4`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `09ce06b7180af25632abd196db47d5348b2645533afb8000a1af53fd8eb38d8c` |
| `spec/architecture.md` | `4a44713e1cabf7f73ca8ee09044b7f7eb5813cdcdc0c84c4735594d23d4ee363` |

Vorfassung ist die aus dem Report `2026-12-23-stilllegung-mit-rest-und-abgleich-49fccfb8a-zweitpruefung`;
`spec/architecture.md` ist seitdem unverändert.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Externer Vertrag open-iam `49fccfb8a`: `open-iam:SPEC-675` Nr. 7 f)
- Entscheidungen des Auftraggebers: Beginnen darf eine nicht begünstigte Person (F-337), abbrechen eine Person mit
  `BINDING_BLOCK` (F-356). `PROCESS_ENDED` verlangt dieselbe Berechtigung wie „Fehlen im Ziel feststellen“ und zwei
  nicht begünstigte Personen (F-363).
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-361 (mit F-351) | behoben | Die beginnende Person steht in Nr. 1, `BINDING_RETIRING` gilt ab dem Beginn, `RESUME` ruht ab der letzten Prüfung, und Nr. 2 prüft nach dem Sperren noch einmal. Reste: F-365 bis F-367 |
| F-362 (mit F-355) | behoben | Die Sperre einer verlorenen Stilllegung wird nicht wieder gesetzt; der Fall der erhaltenen Sperre und das Ende nach „Neuaufbau“, Schritt 3, stehen da. Folgepunkt: F-368 |
| F-363 | behoben | Berechtigung nach der Entscheidung, „keine Feststellung des Fehlens“, `REFUTED` auch für `PROCESS_ENDED` |
| F-364 | behoben | Bei `UNREADABLE` nimmt PAM den Auftrag nicht an |

## Durchgespielte Abläufe

| Ablauf | Ergebnis |
|---|---|
| Beginn bei arbeitendem Adapter, neuer Grant während des Entziehens | `BINDING_RETIRING` lässt ihn nach Schritt 7 nicht zu: geht auf |
| Abbruch vor der Sperre | Ende über eine `CONFIRMATION`, die `BINDING_RETIRING` nennt: verträgt sich mit `SPEC-034`; Wortlaut F-365 |
| Abbruch nach der Sperre, danach `APPROVAL` | `BINDING_RETIRING` ist schon beendet. Dass eine `APPROVAL` sie nicht beenden kann, stört deshalb nicht; neue Zugriffe hält bis dahin `BLOCKED` an, und die Bindung wird ohne diese Sperre `ACTIVE`: geht auf. Tabelle: F-365 |
| Freigabe des Rückwegs ohne vorherigen Abbruch | Nicht ausgeschlossen: F-366 |
| Adapter kehrt vor der Sperre zurück | Zwei Regeln passen nicht zusammen: F-367 |
| Restore zwischen der Sperre und dem Ende der Bedarfe | Fortsetzen ab Nr. 3 lässt das Ende der Bedarfe aus: F-368 |
| Vorgang wirkt nach `PROCESS_ENDED` doch noch | Beide Feststellungen `REFUTED`, der Vorgang ist wieder ungeklärt: geht auf |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-365 | LOW | Zwei Stellen kennen das neue Ende von `BINDING_RETIRING` nicht. **Tabelle:** Sie nennt nur „Stilllegung oder Bestätigung des Abbruchs“. An einer gesperrten Bindung endet die Sperre aber mit dem Abbruch selbst, ohne Bestätigung. Wer nach der Tabelle umsetzt, behält sie bei; die folgende `APPROVAL` kann sie nicht beenden, und die Bindung ist danach `ACTIVE`, lässt aber keinen neuen Grant zu, bis eine zweite Freigabe folgt. **`SPEC-034`:** `endsHolds` darf sie nur für den „Abbruch der Ablösung“ nennen, nicht für den einer Stilllegung mit Rest vor der Sperre. | `LH-FA-18` | `spec/specification.md` · „Stilllegung oder Bestätigung des Abbruchs“ (Z. 331) und „ausdrücklich den Abbruch der Ablösung bestätigen“ (Z. 1552) | Tabelle: „Stilllegung oder Bestätigung des Abbruchs; an einer gesperrten Bindung der Abbruch selbst“. `SPEC-034`: „den Abbruch der Ablösung oder der Stilllegung mit Rest“ | Folgestelle nicht nachgezogen |
| F-366 | LOW | Nichts verbietet, die Bindung während einer offenen Stilllegung ohne Abbruch wieder freizugeben oder eine neue Nachfolgerin vorzulegen und freizugeben. Fall: Nach Nr. 2 sind die Schutzmaßnahmen beendet. Eine Person hält die Behebung fest, zwei geben den Rückweg frei. Die Bindung ist `ACTIVE`, die Schutzmaßnahmen fehlen, denn nur der Abbruch setzt sie wieder ein. Ein von Hand hinzugefügtes, verbotenes Mitglied wird dann nicht als solches entzogen. Neue Grants hält an der alten Bindung `BINDING_RETIRING` an, an einer Nachfolgerin nicht. | Entscheidung zu F-337; `LH-FA-10` | `spec/specification.md` · „sofort den Freigabeantrag für den Rückweg“ (Z. 1009) und „Eine berechtigte Person hält die Behebung mit Beleg“ (Z. 860) | Ergänzen: „Solange eine Stilllegung mit Rest offen ist, legt PAM weder die Bindung noch eine Nachfolgerin vor; beides verlangt erst den Abbruch.“ | Umgehung des Abbruchs |
| F-367 | LOW | Für die Zeit vor der Sperre passen je zwei Sätze nicht zusammen. **`RESUME`:** Nr. 1 schließt es ab der letzten Prüfung aus, „Wiederaufnahme von Entzügen“ nur an einer schon gesperrten Bindung. In der Lücke gilt dort weiter „nimmt PAM ihn wieder auf“. Die erneute Prüfung in Nr. 2 fängt das ab, aber nur mit einem Abbruch samt neuer Freigabe. **Rückkehr des Adapters:** Der Abbruch gilt, sobald der Adapter „vor der zweiten Bestätigung“ zurückkehrt. Kehrt er schon in Nr. 1 zurück, sagt Nr. 1 dagegen, dass PAM zuerst alle Zugriffe entzieht und weitermacht. | `open-iam:SPEC-675` Nr. 7 f) (2) | `spec/specification.md` · „außer an einer Bindung, die für „Mit Rest stilllegen““ (Z. 393), „Ab dieser Prüfung nimmt PAM an der Bindung keinen“ (Z. 972) und „Kehrt der Adapter vor der zweiten Bestätigung“ (Z. 1004) | In „Wiederaufnahme“: „ab der letzten Prüfung in Nr. 1 von „Mit Rest stilllegen“ bis zu deren Abbruch“. Im Abbruch: „Kehrt der Adapter nach dem Sperren und vor der zweiten Bestätigung zurück“ | Zwei Regeln für einen Fall |
| F-368 | LOW | Hat die Sperre einen Restore überstanden, setzt PAM „ab Nr. 3“ fort. **Ablauf:** Liegt die Sicherung zwischen dem Sperren und dem Ende der Bedarfe, leben Grants und Schutzmaßnahmen noch; Nr. 3 beendet sie nicht, und jede Bestätigung ist `BINDING_IN_USE`. **Person:** „beginnen oder abbrechen dürfte“ lässt auch jemanden fortsetzen, der nur abbrechen darf, also ohne `BINDING_ABANDON` oder als Begünstigter. Die zwei Bestätigungen schützen weiter, der Beginn nach F-337 verlangt aber mehr. | Entscheidung zu F-337; `open-iam:SPEC-675` Nr. 7 f) (2) | `spec/specification.md` · „entscheidet eine Person, die sie beginnen oder abbrechen dürfte“ (Z. 704) | „Fortsetzen mit der erneuten Prüfung in Nr. 2 darf, wer sie beginnen dürfte; abbrechen, wer sie abbrechen dürfte.“ | Wiedereinstieg unvollständig |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-369 | INFO | Bricht eine Person ab, während der Adapter noch nicht arbeitet, kann PAM den Freigabeantrag nicht „sofort“ stellen: Schritt 6 verlangt schon beim Stellen eine bestandene Eignungsprüfung, der Rückweg eine festgehaltene Behebung. Die Bindung bleibt bis dahin gesperrt; eine neue Stilllegung bleibt möglich. „sobald seine Voraussetzungen erfüllt sind“ wäre genau. | LH-FA-18.a, Schritt 6 | `spec/specification.md` · „sofort den Freigabeantrag für den Rückweg“ (Z. 1009) | Zeitpunkt ungenau |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `BINDING_RETIRING` gegen `SPEC-034` | Die Regel „`APPROVAL` beendet alles außer `BINDING_RETIRING`“ bleibt richtig; kein festsitzender Zustand, wenn der Abbruch vorausgeht |
| Vier-Augen-Prinzip beim Abbruch | Vor der Sperre über die `CONFIRMATION`, danach über die `APPROVAL`: Zugang kommt in beiden Fällen erst nach zwei Personen zurück |
| `PROCESS_ENDED` in LH-FA-18.a und `SPEC-039` | Stimmen überein und entsprechen der Entscheidung |
| Prüfung bei `UNION` | Kein neuer Fehler |
| `make gates` | Grün am geprüften Stand |

## Nicht geprüft

- Alles außerhalb der Korrekturen und ihrer unmittelbaren Bezüge.
- Die Umsetzung in der BLF; laut §6 steht sie aus.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 4 |
| INFO | 1 |

## Verdikt

Kein Finding hindert den Commit. F-365 und F-366 sollten trotzdem vorher hinein: Sie betreffen den neuen Abbruch, und
je ein Satz genügt. Eine neue Entscheidung des Auftraggebers ist nur nötig, wenn nach einem Restore auch jemand
fortsetzen soll, der die Stilllegung nicht beginnen dürfte (F-368).
