# Review-Report: Abgleich mit open-iam 061dc64fe, Nachprüfung — 2026-12-24

**Review-Art:** Plan — Nachprüfung, begrenzt auf die Korrekturen zu F-546 bis F-554, gegen den Vertrag, das Lastenheft
und die Hard Rules.

**Gegenstand** (uncommittet, Zweig `blf-abgleich-061dc64fe`, Basis `4dbe080`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `92eb6c6d2f0a1a3ed62646f0cbdb6e522957a09a76db30d62549704ec2d38f58` |

**Vertrag:** open-iam `061dc64fe`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-blf-abgleich-061dc64fe` und der Prüfauftrag
- `spec/lastenheft.md`; `AGENTS.md`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-546 | behoben | Der erste Wert der Nachfolgerin wird mit dem der abgelösten Bindung verglichen. Rest ohne Vergleichswert: F-555 |
| F-547 | behoben | `extensionHold.causes` ist das richtige Feld |
| F-548 | behoben | Nr. 2, Nr. 3 und Nr. 5 nennen dieselbe Wirkung; der Bezug von „Sie endet erst“ stimmt wieder. Zum Ende dieser Exposition: F-557 |
| F-549 | weitgehend behoben | Der Wert wird rechtzeitig festgehalten. Anzeigen und Weiterführen fehlen auf einem Weg: F-556 |
| F-550 | behoben | Der Wert entfällt, der nächste wird gemeldet. Das ist einfacher als mein Vorschlag und deckt denselben Fall |
| F-551 | behoben | Gelesen wird erst nach dem Sperren |
| F-552 | behoben | Zweimal leer und `RETIRED` sind geregelt |
| F-553 | behoben | Die Verzögerung steht in der Grenze |
| F-554 | behoben | Die überholte Grenze ist berichtigt; den Prüfwert nicht selbst zu berechnen, ist vertretbar |

## Die Fragen des Auftrags

- **Restore während einer Ablösung?** Für die alte, freigegebene Bindung geregelt: Der nächste Wert wird gemeldet. Für
  die Nachfolgerin fehlt der Vergleichswert: F-555.
- **Kein Wert für die alte Bindung festgehalten?** Derselbe Fall. Hat die alte dagegen einen leeren Wert, weil sie keine
  SSH-Einträge hat, ist der Vergleich eindeutig, und ein nicht leerer Wert wird gemeldet.
- **Zeigt „Neuaufbau“ Schritt 3 den festgehaltenen Wert und führt ihn weiter?** Nur über den Wechsel zu „Mit Rest
  stilllegen“, nicht beim direkten `retireBinding`: F-556.
- **Sind die beiden Abweichungen richtig?** Ja, beide.

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| Nachfolgerin, Zuordnung kommt nach dem Vorlegen, zusätzliche Stelle | Unterschied gemeldet: geht auf |
| Nachfolgerin mit gleichen Einträgen | Prüfwert gleich, keine Meldung: geht auf |
| Restore, `accessId` erst leer, dann neue Übergabe mit altem Schlüssel | Gemeldet mit dem Restore als Anlass: geht auf |
| Restore an einer Bindung allein über TLS | Leerer erster Wert, keine Meldung: geht auf |
| Restore während einer Ablösung | Nachfolgerin offen: F-555 |
| Engerer Ablauf abgewiesen, „Neuaufbau“, Entfernen angehalten | Wechsel zu „Mit Rest stilllegen“, Wert wird gezeigt: geht auf |
| Engerer Ablauf offen, Feld im Ziel gelöscht, „Neuaufbau“ | Stillgelegt ohne Hinweis: F-556 |
| Zwei Instanzen lesen nacheinander | Nur eine Meldung: geht auf |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-555 | LOW | **Ergänzung.** Hat die abgelöste Bindung **keinen Vergleichswert**, ist das Verhalten offen. (a) Restore während einer Ablösung: Beide Werte entfallen. Liest PAM die Nachfolgerin zuerst, gibt es nichts zu vergleichen, und weil sie nie freigegeben war, liegt stilles Festhalten nahe. Die Meldung zur alten Bindung deckt eine Stelle nicht ab, die der Betreiber allein bei der neuen eingetragen hat. (b) Restore nach abgeschlossener Nachfolge: „stattdessen“ verlangt den Vergleich mit einer Bindung, die `RETIRED` ist und keinen Stand mehr hat; der Absatz zum Restore verlangt eine Meldung. Gemeint ist Letzteres, der Wortlaut lässt beides zu. | `LH-FA-17`, `LH-FA-18.b`; `SPEC-005` | `spec/specification.md` · „Bei einer Nachfolgerin vergleicht PAM ihn stattdessen mit dem letzten der abgelösten Bindung“ (Z. 1877); `spec/specification.md` · „bei einer schon freigegebenen Bindung meldet PAM ihn mit dem Restore als Anlass“ (Z. 1880) | „Bei einer noch nicht freigegebenen Nachfolgerin vergleicht PAM ihn stattdessen …; ist für die abgelöste keiner festgehalten, meldet PAM ihn, wenn er nicht leer ist.“ | Fall ohne Vergleichswert |
| F-556 | LOW | **Ergänzung.** „Neuaufbau“, Schritt 3, **hält den engeren Wert fest, zeigt ihn aber nicht** und führt ihn nicht weiter, wenn die Stilllegung dort gelingt. Meist gelingt sie nicht, denn das angehaltene Entfernen ist `BINDING_IN_USE`; dann zeigt „Mit Rest stilllegen“ ihn. Sie gelingt aber, wenn das Ziel das Feld nicht mehr führt. Fall: Freigegeben ist der Ablauf 1. Januar, jemand hat den Ablauf im Ziel ganz gelöscht. Das Entfernen ist nach dem Lesen sofort `VERIFIED`, `retireBinding` gelingt mit einer Person, und das Konto bleibt ohne Ablauf. Niemand erfährt es, obwohl PAM den Wert festgehalten hat. | `LH-FA-10`, `LH-FA-18.b`; Vertrag: `open-iam:SPEC-677` Nr. 6 c) | `spec/specification.md` · „hält es vorher fest wie „Mit Rest stilllegen“ Nr. 2“ (Z. 1483); `spec/specification.md` · „Einen verworfenen zeigt PAM der Person vorher an; er hindert die Stilllegung nicht und bleibt Exposition“ (Z. 1488) | Den zweiten Satz erweitern: „Einen verworfenen und jede festgehaltene, nicht bestätigte Wirkung zeigt PAM der Person vorher an; sie hindern die Stilllegung nicht und bleiben Exposition.“ | Festgehaltenes nicht gezeigt |
| F-557 | LOW | **Ergänzung.** Die Exposition aus einem engeren Wert hat **kein passendes Ende**. Sie endet erst, wenn der Zugang im Ziel entfernt und sein Fehlen festgestellt ist. Setzt der Betreiber den Ablauf von Hand auf den 1. Januar, ist die Wirkung erreicht, das Konto besteht aber weiter, und ein Fehlen lässt sich nicht feststellen. Die Exposition bleibt eskaliert, bis das Konto entfernt ist oder abläuft. Das ist sicher, aber ein Dauerbefund ohne Grund. | `LH-FA-10` | `spec/specification.md` · „jede nach Nr. 2 festgehaltene, nicht bestätigte Wirkung, jede offene Abweichung“ (Z. 1434); `spec/specification.md` · „Sie endet erst, wenn der Betreiber den Zugang im Ziel entfernt hat“ (Z. 1435) | In Nr. 5 ergänzen: „Bei einer nicht bestätigten Wirkung genügt es, dass die beiden Personen feststellen, dass sie im Ziel eingetreten ist.“ | Ende nicht passend |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-558 | INFO | **Ergänzung, schon vorher vorhanden.** Bricht eine Person eine Ablösung ab, nachdem „Neuaufbau“ Schritt 3 den Grundbedarf entfallen ließ, endet das Anhalten mit der Bestätigung. Ein angehaltenes Entfernen eines Begrenzungsfelds läuft dann, und das Konto verliert seinen Ablauf, ohne dass eine Freigabe das trägt. Rechte trägt es nicht mehr. Der Abbruch einer Stilllegung mit Rest erfasst den Grundbedarf vorher wieder; der Abbruch der Ablösung sagt das nicht. | `LH-FA-18.a`, Schritt 4; `LH-FA-18.b` | `spec/specification.md` · „dann mit Bestätigung; bereits entzogene Zugriffe entstehen dadurch nicht wieder“ (Z. 1502); `spec/specification.md` · „Wert nur, wenn eine gültige Freigabe den Zugang ohne diese Begrenzung trägt“ (Z. 508) | Abbruch ohne Grundbedarf |

## Fragen an den User

Keine.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Sperren vor dem Lesen | Die BLF läuft in derselben Anwendung; das Lesen ruft kein Ziel auf und hält die Sperre nur kurz |
| Neuer Zugang durch die Korrekturen | Keiner |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen; Zeilenlänge vom Gate geprüft |

## Nicht geprüft

- Alles außerhalb der Korrekturen, außer wo eine davon darauf wirkt.
- Die Umsetzung in PAM und in open-iam; beide gibt es noch nicht.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 3 |
| INFO | 1 |

## Verdikt

Kein Fehler, der den Commit hindert. F-555 bis F-557 sind je ein Satz und sollten mitgehen. F-558 bestand schon vorher
und kann getrennt behandelt werden.
