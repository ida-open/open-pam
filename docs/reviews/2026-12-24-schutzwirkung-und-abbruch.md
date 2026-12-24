# Review-Report: Schutzwirkung feststellen und Abbruch einer Ablösung — 2026-12-24

**Review-Art:** Plan — eng begrenzt auf „Eingetretene Schutzwirkung feststellen“, `EFFECT_CONFIRMED`, den Abbruch einer
Ablösung und die Sätze zu F-555 und F-556, gegen den Vertrag, das Lastenheft und die Hard Rules.

**Gegenstand** (Zweig `blf-abgleich-061dc64fe`, Basis `fbf97b4`; die Sätze zu F-555 und F-556 aus `f469529`, das Übrige
uncommittet):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `e475468a4ac8b88ddaa8f3a56491a1c23fc6b559bcbc605179b781080e546a65` |

**Vertrag:** open-iam `061dc64fe`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-blf-abgleich-061dc64fe-nachpruefung` und der Prüfauftrag samt den Entscheidungen des Users
- `spec/lastenheft.md`; `AGENTS.md`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-555 | behoben | Ohne Vergleichswert wird ein nicht leerer erster Wert gemeldet; nach abgeschlossener Nachfolge gilt die Regel für freigegebene Bindungen |
| F-556 | behoben | „Neuaufbau“ Schritt 3 zeigt jede festgehaltene Wirkung und führt sie als Exposition weiter |
| F-557 | behoben | `EFFECT_CONFIRMED` entspricht der Entscheidung des Users. Rest beim Widerlegen: F-559 |
| F-558 | behoben | Der Grundbedarf wird vor dem Ende des Anhaltens wieder erfasst. Rest bei festgehaltenen Wirkungen: F-560 |

## Die Fragen des Auftrags

- **Kann `EFFECT_CONFIRMED` eine Exposition beenden, die etwas anderes betrifft?** Nein. Beide Personen nennen dieselben
  Expositionen, und nur diese enden; ein offener Entzug an derselben Ressource bleibt. Die Prüfung der Art steht nur
  mittelbar da: F-563.
- **Trägt die Begrenzung beim Wiedererfassen?** Ja, für ihren Zweck. Bestätigte Werte gelten in der BLF ohne Bedarf
  weiter, allein nicht bestätigte lösen ein Entfernen aus. Ohne ausstehendes Entfernen verliert das Konto also nichts.
  Offen bleiben festgehaltene Wirkungen (F-560) und ein seltener Fall der Neuanlage (F-562).
- **Kann der Abbruch Zugang öffnen?** Nein. Grants entstehen nicht wieder, und der Grundbedarf nennt nur Werte, die eine
  Freigabe getragen hat.
- **Kann er eine spätere Stilllegung hindern oder eine Schleife auslösen?** Nein. Ein neuer Versuch beendet den
  Grundbedarf wieder nach denselben Regeln. Jeder Abbruch ist eine Entscheidung einer Person.
- **Passt es zum Abbruch einer Stilllegung mit Rest?** Im Grundsatz ja. Zwei Unterschiede: F-560 und F-561.

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| Betreiber setzt den früheren Ablauf von Hand, zwei Personen stellen es fest | Exposition endet: geht auf |
| Dasselbe, eine Person ist begünstigt | Abgewiesen: geht auf |
| Aufruf mit ungeklärtem Ausgang an der stillgelegten Bindung | Feststellung erst nach dem Ende des Bereichs: geht auf |
| Konto später von einer neuen Bindung übernommen und aktiviert | Feststellung fälschlich widerlegt: F-559 |
| Ablösung abgebrochen, Entfernen angehalten | Grundbedarf zuerst, Ablauf bleibt: geht auf |
| Ablösung abgebrochen, Ablauf im Ziel vorher gelöscht | Wirkung ohne Ende: F-560 |
| „Neuaufbau“, dann „Mit Rest stilllegen“, Sperre, Abbruch | Grundbedarf nicht erfasst: F-561 |
| Entzug einer Mitgliedschaft verworfen, dann Abbruch | Wird der Grundbedarf erfasst, läuft der Entzug erneut, kein Zugang: geht auf |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-559 | LOW | **Ergänzung.** Eine **eigene, neu freigegebene Änderung** kann eine richtige Feststellung widerlegen. Fall: Zwei Personen stellen fest, dass das Konto deaktiviert ist. Später übernimmt eine neue Bindung das Konto, und mit einer neuen Freigabe wird es wieder aktiviert oder erhält einen späteren Ablauf. PAM beobachtet „ein Fehlen der Wirkung“ und setzt beide Feststellungen auf `REFUTED`. Für den Zugang ist das geregelt: Er zählt nur, wenn PAM ihn nicht selbst neu bereitgestellt hat. Der letzte Satz nimmt allein eine Neuanlage aus. Außerdem steht nirgends, dass die Exposition nach dem Widerlegen wieder besteht. | `LH-FA-10`; `SPEC-039` | `spec/specification.md` · „bei `EFFECT_CONFIRMED` ein Fehlen der Wirkung“ (Z. 2255); `spec/specification.md` · „Eine eigene Neuanlage widerlegt sie nicht“ (Z. 2258); `spec/specification.md` · „ohne ihn selbst neu bereitgestellt zu haben, führt es ihn wieder als verbleibende Exposition“ (Z. 784) | In „Eingetretene Schutzwirkung feststellen“ ergänzen: „Beobachtet PAM später, dass die Wirkung fehlt, ohne sie mit einer neuen Freigabe selbst geändert zu haben, besteht die Exposition wieder.“ In `SPEC-039`: „Eine eigene Neuanlage oder neu freigegebene Änderung widerlegt sie nicht“ | Eigene Änderung als Widerlegung |
| F-560 | LOW | **Ergänzung.** Beim Abbruch der Ablösung bleibt offen, was aus einer **festgehaltenen, nicht bestätigten Wirkung** wird, wenn kein Entfernen mehr aussteht. Fall: Freigegeben ist der Ablauf 1. Januar, jemand hat den Ablauf im Ziel gelöscht. Das Entfernen ist nach dem Lesen `VERIFIED`, also erfasst PAM den Grundbedarf nicht wieder. Das Konto bleibt ohne Ablauf, und kein Bedarf verlangt ihn mehr. Bestätigen kann die BLF die Wirkung damit nie, und `EFFECT_CONFIRMED` gilt nur an stillgelegten Bindungen. Der Abbruch einer Stilllegung mit Rest sagt dagegen, dass Festgehaltenes bis zur Bestätigung stehen bleibt, und erfasst den Bedarf immer neu. | `LH-FA-10`, `LH-FA-18.b` | `spec/specification.md` · „steht an der Ressource deshalb das Entfernen eines Begrenzungsfelds aus, erfasst PAM ihn zuerst wieder“ (Z. 1510); `spec/specification.md` · „nicht bestätigte Wirkungen bleiben festgehalten, bis sie bestätigt sind“ (Z. 1465); `spec/specification.md` · „Ist an einer stillgelegten Bindung eine Schutzwirkung nicht bestätigt“ (Z. 787) | Die Bedingung erweitern: „… das Entfernen eines Begrenzungsfelds aus oder ist dort eine nicht bestätigte Wirkung festgehalten, …“, und ergänzen: „Festgehaltenes bleibt stehen, bis es bestätigt ist.“ | Festgehaltenes ohne Ende |
| F-561 | LOW | **Ergänzung.** Der Abbruch einer **Stilllegung mit Rest, die aus einem „Neuaufbau“ entstanden ist**, erfasst dem Wortlaut nach nicht jeden Grundbedarf. Schritt 3 hat ihn schon vorher entfallen lassen; an einer gesperrten Bindung setzt PAM aber nur „die nach Nr. 2 beendeten“ wieder ein. Fall: „Neuaufbau“ Schritt 3, `BINDING_IN_USE` wegen des angehaltenen Entfernens, Wechsel zu „Mit Rest stilllegen“, Sperre, Abbruch, neue Freigabe. Danach ist nichts mehr angehalten, und das Konto verliert seinen Ablauf, wie in F-558. Rechte trägt es nicht. | `LH-FA-18.b` | `spec/specification.md` · „PAM setzt die nach Nr. 2 beendeten Schutzmaßnahmen und den Grundbedarf wieder ein“ (Z. 1464) | „PAM setzt die nach Nr. 2 beendeten Schutzmaßnahmen und den Grundbedarf wieder ein, auch einen schon nach ‚Neuaufbau‘, Schritt 3, entfallenen, …“ | Zweiter Weg nicht erfasst |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-562 | INFO | **Ergänzung.** Die Begrenzung verhindert eine Neuanlage nicht ganz. Löscht jemand das Konto im Ziel, während das Entfernen in `HELD` steht, liest die BLF nicht mehr und PAM erfährt es nicht. Der wieder erfasste Grundbedarf verlangt dann die Anwesenheit, und nach dem Ende des Anhaltens legt die BLF das Konto neu an. Zugang entsteht nicht, denn es trägt keine Rechte und hat den freigegebenen Ablauf. Es genügt, das als Grenze zu nennen. | `open-iam:SPEC-675` Nr. 6, `open-iam:SPEC-677` Nr. 6 c) | `spec/specification.md` · „erfasst PAM ihn zuerst wieder, mit den Werten, die die letzte Freigabe verlangte; sonst verlöre“ (Z. 1511) | Grenze nicht genannt |
| F-563 | INFO | **Ergänzung.** `SPEC-039` sagt nicht, dass `exposures` bei `EFFECT_CONFIRMED` nur festgehaltene Schutzwirkungen nennen darf und dass PAM andere abweist. Aus dem Satz folgt es, weil er „Schutzwirkungen“ sagt. Ausdrücklich wäre es sicherer, denn die zweite Feststellung beendet, was dort steht. Auch der Neubeginn, wenn sich zwischen beiden an der Ressource etwas ändert, ist nur für `EXPOSURE_END` genannt. | `SPEC-039` | `spec/specification.md` · „sagt, dass die in `exposures` genannten Schutzwirkungen einer stillgelegten Bindung“ (Z. 2250); `spec/specification.md` · „Feststellungen ein neuer Entzug oder Zugang an der Ressource hinzu, beginnt es neu“ (Z. 2243) | Prüfung nur mittelbar |

## Fragen an den User

Keine.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Entscheidungen des Users | Beide stehen im Text: dieselben zwei Personen, Grundbedarf zuerst |
| Geltung nur an stillgelegten Bindungen | Richtig; an einer Bindung in Betrieb bestätigt die BLF die Wirkung selbst |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen; Zeilenlänge vom Gate geprüft |

## Nicht geprüft

- Alles außerhalb der genannten Stellen, außer wo eine Änderung darauf wirkt.
- Die Umsetzung in PAM und in open-iam; beide gibt es noch nicht.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 3 |
| INFO | 2 |

## Verdikt

Kein Fehler, der den Commit hindert. F-559 bis F-561 sind je ein bis zwei Sätze und sollten mitgehen; F-562 und F-563
sind freigestellt.
