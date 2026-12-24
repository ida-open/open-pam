# Review-Report: Stilllegung mit Rest und Abgleich mit open-iam 49fccfb8a, Zweitprüfung — 2026-12-24

**Review-Art:** Plan — Prüfung der Korrekturen zu F-350 bis F-360 und der dafür neuen und geänderten Sätze.

**Gegenstand** (uncommittet, Zweig `blf-abgleich-49fccfb8a`, Basis `a49abe4`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `5939c65b3642f801ca69c93eae241b0e28d06e21154099228b92b65351d49b66` |
| `spec/architecture.md` | `4a44713e1cabf7f73ca8ee09044b7f7eb5813cdcdc0c84c4735594d23d4ee363` |

Vorfassung ist die aus dem Report `2026-12-23-stilllegung-mit-rest-und-abgleich-49fccfb8a-nachpruefung`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Externer Vertrag open-iam `49fccfb8a`: `open-iam:SPEC-675` Nr. 2 b) und Nr. 7 f), `open-iam:SPEC-677` Nr. 1 f),
  Nr. 2 a), Nr. 3 und Nr. 7 a)
- Entscheidungen des Auftraggebers: Abbrechen darf eine Person mit `BINDING_BLOCK` (F-356). Eine Bindung mit offenem
  Rest darf auch ersatzlos stillgelegt werden, mit zwei nicht begünstigten Personen und nur, wenn kein Entzug mehr
  ausführbar ist (F-354).
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-350 | behoben | Jeder Weg hat sein eigenes Ende; `PROCESS_ENDED` gilt auch nach Stilllegung und Nachfolge und braucht keinen Aufruf der BLF. Reste: F-363 |
| F-351 | teilweise | Nr. 1 entzieht bei arbeitendem Adapter zuerst, ohne Sperre. Neue Zugriffe hält dabei nichts an: F-361 |
| F-352 | behoben | „an keiner Ressource und keinem Vorgang der Bindung“ |
| F-353 | behoben | Als Grund gestrichen; Nr. 1 nennt den Weg über Sperre oder Ausbau |
| F-354 | behoben | Entscheidung umgesetzt; der Vertrag stellt keine Bedingung zur Nachfolge |
| F-355 | teilweise | PAM sperrt nicht mehr; eine allgemeine Regel daneben verlangt es noch: F-362 |
| F-356 | behoben | Berechtigung, ausstehende Antwort und der Fall `RETIRED` sind geregelt |
| F-357 | behoben | Erneutes Lesen und Ausnahme für geheime Felder stehen da. Hinweis: F-364 |
| F-358 | behoben | Vier Arten; Schritt 4 verweist |
| F-359 | behoben | Alle drei Fürwörter ersetzt |
| F-360 | behoben | Als Grenze genannt |

## Durchgespielte Abläufe

| Ablauf | Ergebnis |
|---|---|
| Arbeitender Adapter, eine Ressource hinter einem Aufruf ohne Frist, zwanzig laufende Grants | Alle zwanzig werden zuerst entzogen: geht auf, solange kein neuer Grant entsteht (F-361) |
| Dasselbe mit Grundbedarfen | Ihr Ende unter der Sperre löst wegen `RETAIN` keine Behandlung aus: geht auf |
| Dasselbe mit Schutzmaßnahmen | Die Behandlung beginnt schon mit dem letzten Grant, nicht erst mit dem Ende der Maßnahme: geht auf |
| Nicht brauchbarer Adapter | Sperren, Bedarf beenden, bestätigen: geht auf |
| Ersatzlose Stilllegung ohne Nachfolge | Stimmt mit dem Vertrag |
| Ungeklärter Vorgang des Wegs `PAM` nach einer Nachfolge | `PROCESS_ENDED` durch zwei Personen, danach die Feststellung des Fehlens: geht auf |
| Derselbe nach Stilllegung einer Bindung mit BLF-Anteil | Exposition und Bereich enden ohne Aufruf der BLF: geht auf |
| Bindung ohne BLF-Anteil | `lateEffectsExcluded` ist falsch, `PROCESS_ENDED` gilt: `SPEC-041` und `SPEC-039` passen zusammen |
| Abbruch, während eine Antwort aussteht | PAM klärt sie zuerst: geht auf |
| Restore vor den Beginn der Stilllegung, Adapter wieder brauchbar | Zwei Regeln widersprechen sich, und das Ende fehlt: F-362 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-361 | MEDIUM | Bei arbeitendem Adapter beginnt die Stilllegung in Wahrheit schon in Nr. 1: Dort enden alle Zugriffe. Drei Dinge fehlen dafür. **Wer beginnt:** Berechtigung und Ausschluss der Begünstigten stehen erst in Nr. 2; nach dem Wortlaut kann Nr. 1 jeder auslösen. **Neue Zugriffe:** Die Sperre `BINDING_RETIRING` steht nur bei der Ablösung, nicht in den genannten Schritten 1 und 2. Fall: Während PAM entzieht, wird ein neuer Grant frei und bereitgestellt. Nr. 2 sperrt und beendet ihn; sein Entzug wäre ausführbar, die eigene Sperre hält ihn an, und `abandonBinding` ist `BINDING_IN_USE`. Das ist der Fall aus F-351. **Wiederaufnahme:** Zwischen Prüfung und Sperre kann PAM einen Auftrag aus `QUARANTINED` mit `RESUME` wieder aufnehmen. Unter der Sperre wartet er dann und gilt als ausführbar. In beiden Fällen bleibt nur der Abbruch mit neuer Freigabe. | Entscheidung zu F-337; `open-iam:SPEC-675` Nr. 7 f) (2) | `spec/specification.md` · „Kann der Adapter arbeiten, beendet PAM zuerst alle Zugriffe nach „Neuaufbau“, Schritte 1“ (Z. 963) | Die Bedingung an die beginnende Person vor Nr. 1 ziehen, sodass sie für den ganzen Ablauf gilt. Mit dem Beginn setzt PAM `BINDING_RETIRING`; der Abbruch beendet sie mit der erneuten Freigabe. PAM nimmt nach der letzten Prüfung in Nr. 1 nichts mehr mit `RESUME` auf und prüft nach dem Sperren noch einmal, bevor es Bedarfe beendet | Beginn nicht abgesichert |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-362 | LOW | Geht eine Stilllegung mit einem Restore verloren, ging auch ihre manuelle Sperre verloren. Der erste Satz desselben Schritts verlangt, jede verlorene Sperre wieder zu setzen; der neue Satz verlangt, dass die Entzüge laufen. Beides zugleich geht nicht. Umgekehrt kann der Restore zwischen Sperre und zweiter Bestätigung liegen; dann besteht die Sperre, und die Entzüge laufen nicht. Außerdem fehlt das Ende, wenn der Adapter wieder arbeitet und „Mit Rest stilllegen“ deshalb nicht mehr gilt. Eine Sackgasse ist es nicht: Neuaufbau, Schritt 3, und der Abbruch führen heraus, der Text sagt es nur nicht. | `LH-FA-17`; `LH-FA-10` | `spec/specification.md` · „alten Aufträgen wieder; ihre ausführbaren Entzüge laufen, und PAM zeigt den berechtigten Personen“ (Z. 699) | Ergänzen: Die für diese Stilllegung gesetzte Sperre setzt PAM nicht wieder; besteht sie noch, entscheiden die Personen zwischen Fortsetzen und Abbruch. Sind alle Entzüge gelaufen, legt eine Person die Bindung nach „Neuaufbau“, Schritt 3, still | Zwei Regeln für einen Fall |
| F-363 | LOW | Zu `PROCESS_ENDED` fehlen drei Angaben. **Berechtigung:** Der Text nennt zwei nicht begünstigte Personen, aber nicht, welche Berechtigung sie brauchen. **Wortlaut:** „zählt keine Feststellung“ schließt auch diese Feststellung selbst aus, solange der Vorgang ungeklärt ist; der Sinn folgt nur aus der Liste darunter. **Widerlegung:** Wirkt der Vorgang doch noch, setzt PAM nach `SPEC-039` nur `EXPOSURE_END` auf `REFUTED`. `PROCESS_ENDED` gilt weiter, und die nächste Feststellung des Fehlens zählt sofort, obwohl die Annahme falsch war. | `LH-FA-10` | `spec/specification.md` · „**`PROCESS_ENDED`** sagt, dass die in `exposures` genannten Vorgänge“ (Z. 1598) und „Solange ein Aufruf mit ungeklärtem Ausgang den Zugang noch herstellen kann, zählt keine“ (Z. 443) | Berechtigung nennen. „zählt keine Feststellung des Fehlens“. `REFUTED` auch für `PROCESS_ENDED`, wenn PAM eine spätere Wirkung des Vorgangs beobachtet | Neuer Zweck unvollständig |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-364 | INFO | Für einen nicht gezeigten Eintrag eines Felds mit `UNION` liest PAM vor der Annahme noch einmal. Was gilt, wenn dieses Lesen `UNREADABLE` ergibt, steht nicht da. Sicher ist die Abweisung; dann scheitert die Übernahme aber an einem kurzen Ausfall des Ziels. Ein Halbsatz genügt. | `SPEC-002`; `open-iam:SPEC-675` Nr. 5 d) (4) | `spec/specification.md` · „geschriebenen Wert stehen bleiben, wenn die Vorschauabfrage ihn unmittelbar vorher im Ziel zeigt“ (Z. 552) | Fehlerfall nicht genannt |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| „Fehlen im Ziel feststellen“ | Beide Wege haben ein erreichbares Ende; die Grenze ohne Frist ist genannt |
| `SPEC-041` | Kein Widerspruch zu `SPEC-039`; `lateEffectsExcluded` betrifft nur noch Aufrufe der BLF |
| „Dauerhaft gesperrter Adapter“ und Einleitung von „Mit Rest stilllegen“ | Gleiche Bedingungen, stimmen mit dem Vertrag |
| „Kein anderer Weg“ | Bezüge wiederhergestellt, kein neuer Fehler |
| Liste der Entscheidungsarten | Vollständig |
| `spec/architecture.md` | Neue Tabellenzeile stimmt mit der Spezifikation; kein Zeitbezug |
| `make gates` | Grün am geprüften Stand |

## Nicht geprüft

- Alles außerhalb der Korrekturen und ihrer unmittelbaren Bezüge.
- Die Umsetzung in der BLF; laut §6 steht sie aus.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 1 |
| LOW | 2 |
| INFO | 1 |

## Verdikt

Vor dem Commit ist F-361 zu beheben; zwei bis drei Sätze genügen. F-362 bis F-364 hindern ihn nicht. Zu F-363 fehlt eine
Entscheidung des Auftraggebers: welche Berechtigung `PROCESS_ENDED` verlangt.
