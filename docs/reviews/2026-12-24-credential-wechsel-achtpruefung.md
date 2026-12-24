# Review-Report: Wechsel eines Credentials, achte Nachprüfung — 2026-12-24

**Review-Art:** Plan — achte Nachprüfung, begrenzt auf die Änderungen seit der siebten, gegen das Lastenheft, die Hard
Rules, die übrigen Stellen der Spezifikation und den Vertragsstand von open-iam.

**Gegenstand** (uncommittet, Zweig `spec-passwortwechsel`, Basis `b4fb176`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `b3fbf508f96ea602af981d3d7ec18c5156a90209d509eb9f0a400a4e822cca20` |
| `spec/architecture.md` | `fbc14a51d6267a4e161077efc4cd3a19183092ce18e695119f243152a83de0cf` (unverändert) |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-credential-wechsel-siebtpruefung` und seine sieben Vorgänger
- `spec/lastenheft.md`, besonders `LH-FA-10`; `AGENTS.md`
- LH-FA-07.a, LH-FA-18.a „Abweichungen“, `SPEC-043`, `SPEC-045`, `SPEC-051`
- open-iam `49fccfb8a`, `SPEC-675` Nr. 2, `SPEC-677` Nr. 7 und `SPEC-679` Nr. 1
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-450 | behoben | PAM schreibt ohne Nachweis nicht mehr, sobald der Sollzustand das Deaktivieren verlangt; ein noch wirkender Aufruf wird nachgelesen. Reste: F-453 bis F-455 |
| F-451 | behoben | `INVALIDATE` zählt nur bei `PARALLEL`, an allen drei Stellen |
| F-452 | behoben | Es gilt die Frist des Anlasses, sie verlängert sich nicht |

## Durchgespielte Fälle

| Fall | Ergebnis |
|---|---|
| Letzter Grant endet, ohne `keepsDisabled`, noch nichts gesendet | PAM wartet ab dem Sollzustand: geht auf |
| Wie oben, `change` ist schon unterwegs | Deaktivieren läuft weiter, danach Bestandslauf: geht auf; ohne `lateEffectBound`: F-455 |
| Der Bestandslauf zeigt das Konto aktiv | Eskaliert; Berichtigung: F-453; weiteres Schreiben: F-454 |
| Mit `keepsDisabled`, `REPLACES`, ohne Nachweis für `INVALIDATE` | PAM schreibt sofort: geht auf |
| Mit `keepsDisabled`, `PARALLEL` | Beide Nachweise nötig: geht auf |
| Verdacht am deaktivierten Konto | Eskaliert spätestens `maxEscalationTime` nach der Frist des Anlasses: geht auf |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-453 | LOW | **Fehler, durch die Korrektur entstanden.** „berichtigt die BLF die Abweichung“ stimmt im Regelfall nicht. Ein Konto, das entgegen dem Sollzustand aktiv ist, ist eine Abweichung (`activeDiffers`); kein Auftrag ändert sie von selbst (`open-iam:SPEC-677` Nr. 7 c)). PAM antwortet nach „Abweichungen“ mit `RESTRICT` nur, wenn die Bindung `removeSurplus` erlaubt oder eine Person `REMOVE_SURPLUS` entscheidet, sonst mit `REPORT_ONLY`. Fall: `removeSurplus` ist nicht gesetzt, der Bestandslauf zeigt das Konto aktiv. Es bleibt aktiv, bis eine Person entscheidet. Weil PAM eskaliert, bleibt das nicht unbemerkt. | `LH-FA-10`, `LH-FA-14`; `open-iam:SPEC-677` Nr. 7 | `spec/specification.md` · „zeigt dieser das Konto aktiv, berichtigt die BLF die Abweichung, und PAM eskaliert“ (Z. 239); `spec/specification.md` · „Zusätzliches oder unbekannte Richtung, und die Bindung erlaubt es mit `removeSurplus`“ (Z. 1064) | „zeigt dieser das Konto aktiv, eskaliert PAM, und es gilt „Abweichungen““. Soll PAM von selbst wieder deaktivieren, wäre das eine neue Ausnahme dort | Zusage gegen den Vertrag |
| F-454 | LOW | **Fehler im Wortlaut, durch die Korrektur entstanden.** Der letzte Punkt hebt den ganzen Absatz auf, sobald PAM das Konto entgegen dem Sollzustand aktiv sieht. Genau das ist der gewöhnliche Zustand, während das Deaktivieren noch läuft, und der nach einer aufgehobenen Sperre. Wörtlich entfiele dann auch das Schreibverbot ohne `keepsDisabled`, und ein weiterer Aufruf könnte das erneute Deaktivieren wieder aufheben. Der erste Punkt sagt für die laufende Deaktivierung ausdrücklich das Gegenteil und geht als besondere Regel erkennbar vor. | `LH-FA-10` | `spec/specification.md` · „gilt dieser Absatz nicht, sobald PAM es sieht“ (Z. 253); `spec/specification.md` · „auch wenn die BLF es noch nicht verifiziert hat“ (Z. 237) | Im letzten Punkt nur das Warten beim Prüfen und die eingeschränkte Eskalation aufheben; das Schreibverbot ohne Nachweis gilt weiter | Zwei Punkte widersprechen sich |
| F-455 | LOW | **Fehler, geringe Wirkung.** Der Bestandslauf beginnt erst, wenn der frühere Aufruf nicht mehr wirken kann. Ohne `lateEffectBound` endet diese Zeit erst mit `PROCESS_ENDED` durch zwei Personen, auch nach `APPLIED`, weil `check` am deaktivierten Konto nichts zeigt. Fall: Ein Ziel ohne diese Frist, `change` ist `APPLIED` und hat die Sperre aufgehoben. Der besondere Bestandslauf bleibt aus, bis zwei Personen etwas feststellen, wozu sie nach dem Absatz keinen Anlass haben; es bleibt der regelmäßige. | `LH-FA-10`; `SPEC-045` | `spec/specification.md` · „beginnt PAM einen Bestandslauf, sobald er es nicht mehr kann“ (Z. 238) | Einen Bestandslauf schon nach der Antwort oder nach `deadline` beginnen und, wo bekannt, einen zweiten nach `lateUntil` | Auslöser kann ausbleiben |

## Findings — INFO

Keine.

## Fragen an den User

Keine. Nur wenn PAM ein so wieder aktives Konto ohne `removeSurplus` von selbst deaktivieren soll (F-453), wäre das eine
neue Entscheidung; der Vorschlag kommt ohne sie aus.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Eskalation gegen „Frist“, `SPEC-018` und `LH-FA-10` | Stimmt überein |
| `keepsDisabled` in LH-FA-07.a, `SPEC-043` und Testkit | Stimmt überein |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle; Zeilen über 120 Zeichen nur in Tabellen und Code |

## Nicht geprüft

- Alles, was seit der siebten Nachprüfung unverändert ist, außer wo eine Änderung darauf wirkt.
- Die Umsetzung; es gibt noch keinen Code.
- Ein neuerer Stand von open-iam als `49fccfb8a`.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 3 |
| INFO | 0 |

Alle 3 geprüften früheren Findings sind behoben.

## Verdikt

Kein Finding steht dem Commit entgegen. F-453 sollte trotzdem vorher berichtigt werden, weil der Satz dem Vertrag von
open-iam widerspricht. F-454 und F-455 sind je ein Satz.
