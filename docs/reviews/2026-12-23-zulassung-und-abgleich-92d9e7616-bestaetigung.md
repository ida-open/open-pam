# Review-Report: Zulassung und Abgleich mit open-iam 92d9e7616, Bestätigung — 2026-12-23

**Review-Art:** Plan — Prüfung der Korrekturen zu F-288 bis F-294 samt der Reste von F-279 und F-283 und der Ergänzung
zu Aufträgen einer gescheiterten Übernahme; geprüft ist der Unterschied zur Vorfassung und was er berührt.

**Gegenstand** (uncommittet, Basis `7e07ffb`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `4157143508f80d4525ba7d24dc3e237b4f0d266a9943d64440cf89391149cd04` |

Verglichen wurde mit der Fassung aus dem Report `2026-12-23-zulassung-und-abgleich-92d9e7616-abschluss`. Architektur
und ADR sind seitdem unverändert.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Externer Vertrag open-iam `92d9e7616`: `open-iam:SPEC-675` Nr. 5 bis 7, `open-iam:SPEC-677` Nr. 1, 2, 5 und 9
- Auskunft von open-iam zur Abweisung während einer Übernahme und zu dauerhaft wartenden Aufträgen, laut Auftrag ein
  nicht angenommener Entwurf
- Die festen Entscheidungen des Auftraggebers gelten weiter und sind nicht Gegenstand der Prüfung.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-279 | behoben | Mit F-289; das Ende der Übernahmeabsicht steht in §6 |
| F-283 | behoben | Mit F-291 |
| F-288 | behoben | PAM liest `absenceStatedBy` vor jedem Aufruf und ruft die BLF erst auf, wenn hinter `true` zwei zulässige Feststellungen stehen; auch der Rückfall auf `false` ist geregelt |
| F-289 | behoben | `refusedAt` in eigener Transaktion, gesetzt vor der Abweisung; andere Abweisungen beenden nichts |
| F-290 | behoben | Zugang ohne Ressource, Sitzung, Übergabe und verlorene Grants sind erfasst; `tenantId` und `declaredNotBenefiting` ergänzt |
| F-291 | behoben | `ProcessFinding` trägt Prozess, Code und Erneuerung; die Klassenherkunft gehört dazu |
| F-292 | behoben | Nur die eingebundene Version zählt; bis alle Mandanten gelesen sind, gilt `UNAVAILABLE` |
| F-293 | behoben | Lesen durch PAM oder „Fehlen im Ziel feststellen“ |
| F-294 | behoben | „gesperrter oder nicht mehr freigegebener Adapter“, auch in `SPEC-034` |

## Aufträge einer gescheiterten Übernahme

Geprüft gegen `92d9e7616`. Nach dem Scheitern antwortet `ReleaseCheck` `WITHDRAWN`, bei neuer Sollversion `SUPERSEDED`.

| Zustand des Auftrags | Wie er endet | Ergebnis |
|---|---|---|
| `QUARANTINED` | Eine berechtigte Person verwirft ihn (`open-iam:SPEC-677` Nr. 5) | Geht auf |
| `RETRYABLE`, Ursache behoben | Die nächste Prüfung vor dem Schreiben ergibt `RELEASE_WITHDRAWN` und `DISCARDED` (Nr. 2 c)) | Geht auf, ohne Zutun |
| `RETRYABLE`, Ziel belegt | Der Connector bricht ab, bevor die Prüfung sicher erreicht ist; der Auftrag wartet, bis das Ziel frei ist (Nr. 9 e)) | Endet von selbst, aber ohne Frist: F-296 |
| `RETRYABLE`, Adapter nicht zugelassen oder nicht eingebunden | Die Zulassung wird vor der Freigabe geprüft (Nr. 2 a) 6. vor c)); er wartet weiter | Bekannte Lücke, §6. Eine neue Übernahme wäre wegen der Freigabesperre ohnehin unzulässig |
| `HELD` | Nach dem Ende der Sperre wie `RETRYABLE` | Geht auf |
| Kein Auftrag mehr offen, Absicht offen | Im Vertrag nicht geregelt | F-297 |

Mit dem Entwurf von open-iam geht der Text ebenfalls auf: Der betroffene Auftrag steht dann in `QUARANTINED`, wird
verworfen, und danach folgen neue Vorschau und neuer Antrag. Der Text gibt den Entwurf nicht als geltend aus und baut
für dauerhaft wartende Aufträge nichts Eigenes.

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-296 | LOW | Der Text nennt für offene Aufträge einer gescheiterten Übernahme nur das Verwerfen aus `QUARANTINED`. Fall: Das Ziel ist tagelang durch die Änderung eines anderen belegt. Der Auftrag wartet in `RETRYABLE`, lässt sich nicht verwerfen, und Schritt 1 lässt keinen neuen Antrag zu. Die Person sieht den Auftrag, erfährt aber nicht, worauf sie wartet. | `open-iam:SPEC-677` Nr. 5, Nr. 9 e) | `spec/specification.md` · „zeigt dann jeden noch offenen Auftrag der gescheiterten an“ (Z. 520) | Ergänzen: „Ein wartender endet mit der nächsten Prüfung vor dem Schreiben, weil `ReleaseCheck` ihn nicht mehr freigibt; PAM nennt den Grund des Wartens. Ist der Adapter nicht zugelassen, gilt §6.“ | Folge nicht genannt |
| F-297 | LOW | Schritt 1 prüft offene Aufträge, nicht die offene Übernahmeabsicht. Fall an `92d9e7616`: Der letzte Auftrag ist verifiziert, PAM weist den weiteren ab, der Antrag ist gescheitert. Kein Auftrag ist offen, also nimmt PAM einen neuen Antrag an. `adopt` antwortet `WRITE_LOCKED`; das „zählt nicht dazu“, und der neue Antrag bleibt in `EXECUTING`. Nach dem Entwurf von open-iam tritt der Fall nicht ein. | `open-iam:SPEC-675` Nr. 5 d): „Ein abweichender Aufruf während offener Wirkung ist ebenfalls `WRITE_LOCKED`.“ | `spec/specification.md` · „Kein Auftrag einer früheren Übernahme“ (Z. 475); „`WRITE_LOCKED` zählt nicht dazu“ (Z. 525) | `WRITE_LOCKED` ohne einen zu diesem Antrag angenommenen und ohne laufenden Auftrag als Hindernis einer früheren Übernahme melden und den Antrag `STALE` setzen. Mit der Annahme des Entwurfs erneut prüfen | Zustand ohne Ende, Vertrag offen |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-298 | INFO | Hinweis für die Umsetzung: PAM setzt `refusedAt` in einer eigenen Transaktion, während die der BLF noch offen ist. Hält diese schon eine Zeile des Antrags, etwa weil im selben Schritt ein anderer Auftrag angenommen wurde, wartet PAM auf sich selbst. Der angenommene Auftrag darf die Zeile daher nicht sperren, oder `refusedAt` liegt in einem eigenen Datensatz. | `SPEC-037` | `spec/specification.md` · „PAM setzt es in einer eigenen Transaktion“ (Z. 1455) | Umsetzung |
| F-299 | INFO | Ähnliche Namen, gegenteilige Bedeutung: Unser `ADOPTED_INCOMPLETE` heißt „mit Eigentumsnachweis, aber unvollständig“. Im Entwurf von open-iam heißt `ADOPTION_INCOMPLETE` „ohne `ADOPTED` beendet“, bei uns also `FAILED`. Bei der Annahme des Entwurfs abgrenzen oder umbenennen. | Auskunft von open-iam | `spec/specification.md` · „unvollständig (`ADOPTED_INCOMPLETE`)“ (Z. 522) | Verwechslung |
| F-300 | INFO | Zwei Folgen von F-292. (1) `Hold.sourceRef` nennt die `approvalId`, nicht die Version. Fehlt der Eintrag nach einem Neustart, weiß PAM nur mittelbar, ob er die eingebundene Version betraf; im Zweifel gilt `DENIED`. (2) Ist nach einem Neustart ein einziger Mandant nicht lesbar, läuft in keinem etwas, auch kein Entzug. Beides ist sicher, das Zweite gehört in die Betriebsdokumentation. | `SPEC-024` | `spec/specification.md` · „Bis alle gelesen sind, antwortet er `UNAVAILABLE`“ (Z. 1244) | Folge |
| F-301 | INFO | Zählt die erste Feststellung von A nur wegen geänderter `exposures` nicht mehr und stellt A nach B erneut fest, sind in PAM zwei zulässige Personen beisammen, die BLF antwortet aber `FOUR_EYES_VIOLATION`, weil ihre erste schon von A stammt. Eine dritte Person oder ein erneuter Aufruf durch B löst das. PAM kann den Hinweis gleich mit ausgeben. | `open-iam:SPEC-675` Nr. 6 | `spec/specification.md` · „ruft die BLF erst mit der darauf folgenden einer“ (Z. 1407) | Randfall |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Geänderte Sätze untereinander | Kein Widerspruch. Schritt 1 und Schritt 2 der Übernahme trennen Aufträge einer früheren Übernahme von solchen, die nur wegen der fremden Ressource warten |
| `RESUME` nach dem Scheitern | Ausgeschlossen, weil es nur zulässig ist, solange der Antrag gilt |
| Architektur, Modulschnitt | Unverändert, von den Änderungen nicht berührt |

## Nicht geprüft

- Unveränderte Teile der Spezifikation, soweit keine Korrektur sie berührt.
- Der Entwurf von open-iam an der Quelle; er liegt nur als Auskunft vor. Stände nach `92d9e7616` sind nicht abgeglichen.
- Die Umsetzung in der BLF; laut §6 steht sie aus.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 2 |
| INFO | 4 |

F-288 bis F-294 und die Reste von F-279 und F-283 sind behoben.

## Verdikt

**Aus Review-Sicht freigebbar.** F-296 und F-297 sind kleine Ergänzungen und können jetzt oder mit der Annahme des
Entwurfs von open-iam folgen. Danach sind die Regeln zur Übernahme erneut gegen den angenommenen Text zu halten.
