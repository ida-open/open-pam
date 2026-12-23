# Review-Report: Adaptersperre und offene Entzüge, Nachprüfung — 2026-12-23

**Review-Art:** Plan — Prüfung der Korrekturen zu F-212 bis F-219; geprüft ist der Diff und was er berührt.

**Gegenstand** (uncommittet, Basis `5d13816`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `1d471b7253ea6ed316246872823acd3751385a1c8be05a159b89700f5533cbc7` |

Die Vorfassung trägt die SHA-256 aus dem Report `2026-12-23-adaptersperre-offene-entzuege`. Die Architektur ist seitdem
unverändert.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`: `LH-FA-10`,
  `LH-FA-18`, `LH-QA-02`
- Externer Vertrag open-iam `e328a3b7f`: `open-iam:SPEC-674` Nr. 3, `open-iam:SPEC-675` Nr. 2 c), 5 und 7,
  `open-iam:SPEC-677` Nr. 2 und 5
- Laut Auftrag zu F-219 gewählt: Aufheben im Mandanten der Sperre, sonst Grund aus den Unterlagen des Betreibers; keine
  Sicht über Mandanten hinweg. Das ist kein Finding.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-212 | behoben | Nach dem Verwerfen durch eine Person erteilt PAM die Löschfreigabe nicht mehr von selbst; die Folge für die Stilllegung ist genannt |
| F-213 | behoben | Der Antrag bleibt gültig; Hinzugekommenes steht in `addedRemovals`. Folge: F-220 |
| F-214 | behoben | `BINDING_BLOCK` für die technische Identität, begrenzt auf festgehaltene Sperren; Grund ist allein Code und `blockId` |
| F-215 | behoben | Die Rücknahme gilt als Sperre des Betreibers, mit `blockId` und Ende |
| F-216 | behoben | Beide Angaben gelten bei jeder Nachfolge. Rest: F-221 |
| F-217 | behoben | Der Fall ohne Ausweg ist genannt |
| F-218 | behoben | Auch beim gewöhnlichen Start wird der Adapter nicht eingebunden, solange die übergebene Sperre offen ist |
| F-219 | behoben | Ort des Aufhebens und Inhalt der Audits sind festgelegt |

## Durchgespielte Abläufe

| Ablauf | Ergebnis |
|---|---|
| Entzug verworfen, danach Neustart, erneute Freigabe oder neuer Bedarf | trägt; erst nach neuem und wieder entfallenem Bedarf oder durch eine Person beginnt er neu |
| Entzug verworfen, danach Rückkehr zum früheren Zugang | trägt; eine Person stößt ihn erneut an |
| Aktualisierung mit neuer Fassung, Grant läuft vor der Freigabe ab | trägt; der Antrag bleibt gültig |
| Sperre in A, A wird inaktiv, Behebung in B, A kehrt zurück | trägt; A übernimmt die Behebung über dieselbe `blockId` |
| Rücknahme der Adapterfreigabe, Neustart ohne Eintrag in den Startdaten | trägt; der Adapter bleibt gesperrt, die Startdaten gelten als unvollständig |
| Sperre in PAM behoben, in den Startdaten noch offen | trägt; der Adapter bleibt bis zum nächsten Start mit geänderten Daten uneingebunden |

## Neue Findings — HIGH

Keine.

## Neue Findings — MEDIUM

Keine.

## Neue Findings — LOW

| ID | Kategorie | Befund | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-220 | LOW | Nach dem Stellen hinzugekommene Entzüge bestätigt nur die freigebende Person. Der Auftraggeber hatte entschieden, dass beide Personen offene Entzüge ausdrücklich bestätigen. Die Abweichung ist sachlich begründet und folgt dem Vorschlag zu F-213; sie erweitert keinen Zugang. | Entscheidung (3) des Auftraggebers, laut vorigem Auftrag | `spec/specification.md` · „fest; sie bestätigt diese allein“ | Dem Auftraggeber zur Kenntnis geben; im Text nichts ändern, wenn er zustimmt | Abweichung von einer Entscheidung |
| F-221 | LOW | „Offene Entzüge vor einem Wechsel“ nennt jetzt auch die Nachfolge, die Grenze unter „Wiederaufnahme von Entzügen“ nicht. Dort fehlt sie als Ursache und beim Fall ohne Ausweg, obwohl auch nach ihr die Rückkehr zum früheren Zugang nicht hilft. | `open-iam:SPEC-675` Nr. 7 c) | `spec/specification.md` · „und danach die Konfiguration oder der Zugang gewechselt“; „Nach einem Wechsel der Konfiguration bleibt bei“ | An beiden Stellen „oder eine Nachfolge freigegeben“ ergänzen | Aufzählung unvollständig |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/specification.md` · Recht `BINDING_BLOCK` gegen `open-iam:SPEC-674` Nr. 3 | geprüft, ohne Befund |
| `spec/specification.md` · erneute Löschfreigabe gegen `open-iam:SPEC-675` Nr. 2 c) | geprüft, ohne Befund |
| `spec/specification.md` · Rückweg Nr. 1 gegen `SPEC-024`, „Sperre des Betreibers“ | geprüft, ohne Befund |
| `spec/specification.md` · Restore Nr. 1 gegen das Nichteinbinden beim gewöhnlichen Start | geprüft, ohne Befund |

**Sensor:** `make gates` grün; `d-check` ohne Befund.

## Summary

Gezählt sind die neuen Findings F-220 und F-221.

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 2 |
| INFO | 0 |

F-212 bis F-219 sind behoben.

**Finding-Klassen dieses Laufs:** Abweichung von einer Entscheidung · Aufzählung unvollständig (nach F-203 erneut)

## Verdikt

**Merge-blockierend:** nein. Kein Befund ab MEDIUM ist offen.

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
