# Review-Report: Übernahmeaufträge und Abgleich mit open-iam 494ad8051, Bestätigung — 2026-12-23

**Review-Art:** Plan — Prüfung der Änderungen zu F-317, F-328, F-330 und F-331 und ihrer unmittelbaren Bezüge.

**Gegenstand** (Zweig `blf-abgleich-494ad8051`):

| Datei | Stand | SHA-256 |
|---|---|---|
| `spec/specification.md` | `7bad561`, mit F-330 und F-331 | `59db8757178f4540fe710feaeb8672dacf48ba471a46cf8224fdea6daf57cf16` |
| `spec/specification.md` | Arbeitsbaum, dazu F-317 und F-328 | `f9d999e095120821083f2cc395f486c5a9a5f9dd50c56a6b307fe33783849252` |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; der Anker ist das Zitat.

**Eingangs-Kontext:**

- Entscheidungen des Auftraggebers: Begünstigte bekommen den erwarteten Kennungswert nicht angezeigt (F-317). Einen
  wartenden Übernahmeantrag darf jede Person zurückziehen, die Übernahmen stellen oder freigeben darf; eine genügt
  (F-328).
- Externer Vertrag open-iam `494ad8051`: `open-iam:SPEC-675` Nr. 4 f)
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-317 | behoben | „Verlorene Kennung“ schließt Begünstigte aus; PAM prüft vor dem Aufruf, weil die BLF eine Begünstigung nicht kennt. Rest für den Fall nach einem Restore: F-332 |
| F-328 | behoben | Schritt 5 und `SPEC-037` nennen denselben Personenkreis. `OPEN` und `EXECUTING` ohne angenommenen Auftrag sind erfasst, `withdrawnBy` und `withdrawnAt` halten die Handlung fest |
| F-330 | behoben | Die strenge Regel gilt „für diese Ressource und die Sollversion des Antrags“; für einen Auftrag mit neuerer Sollversion gilt die gewöhnliche |
| F-331 | behoben | `withheldRemovals` in `AdoptionContent`, beiden Personen als „nicht enthalten“ gezeigt |

**Zur Definition von „begünstigt“:** Der Verweis auf „Fehlen im Ziel feststellen“ ist richtig gewählt. Diese Fassung
erfasst auch beendete Grants mit unbestätigtem Entzug und offene Sitzungen und Übergaben. Gerade um solche Entzüge geht
es bei einer verlorenen Kennung. Die engere Fassung aus der Übernahme, Schritt 4, hätte sie ausgelassen.

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-332 | LOW | Offen bleibt, was gilt, wenn PAM die Begünstigung nicht feststellen kann. Die verwiesene Stelle regelt das nur für „beide Personen“ einer Feststellung, die Anzeige hat aber nur eine. Fall: Ein Restore hat Grants verloren, und der äußere Nachweis nennt die Begünstigten nicht. Eine Person mit `IDENTITY_DISCLOSE`, die ein verlorener Grant begünstigt, fragt den Wert ab. PAM findet keinen Grant und zeigt ihn ihr ohne Hinweis. Ebenso offen ist ein Principal ohne bestimmbare Person. LOW, weil der Fall selten ist und auch die Erklärung nur auf der Aussage der Person beruht. | Entscheidung zu F-317; LH-FA-18.a „Fehlen im Ziel feststellen“ | `spec/specification.md` · „Wer nach „Fehlen im Ziel feststellen“ an dieser Ressource begünstigt ist, bekommt den Wert nicht“ | Ergänzen: „Fehlt nach einem Restore die Angabe der Begünstigten, erklärt die Person vorher ausdrücklich, nicht begünstigt zu sein; PAM hält die Erklärung im Audit fest. Ohne bestimmbare Person zeigt PAM den Wert nicht.“ | Verweis deckt Sonderfall nicht |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-333 | INFO | „Bis dahin“ steht jetzt nach dem Satz über Entzüge an einer eigenen Ressource und hat dort keinen klaren Bezug. `SPEC-037` ist eindeutig. Klarer wäre „Solange PAM keinen Auftrag angenommen hat, kann ihn jede Person zurückziehen, …“. | `SPEC-037` | `spec/specification.md` · „Bis dahin kann ihn jede Person zurückziehen“ | Unklarer Bezug |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `ProvisioningAuthority` | Kein Änderungsbedarf: `IDENTITY_DISCLOSE` ist nur für einen Aufruf erlaubt, den PAM nach eigener Prüfung ausführt, und verweist auf „Verlorene Kennung“ |
| Sackgasse durch den Ausschluss | Keine neue: „Im Ziel entfernen“ bleibt. Fehlen auch dafür zwei nicht begünstigte Personen, bleibt die Exposition bestehen und eskaliert; das sagt „Fehlen im Ziel feststellen“ schon |
| Verhältnis zu `SPEC-034` | Die Abweichung steht ausdrücklich in `SPEC-037` und gilt nur für Übernahmeanträge; der Freigabeantrag je Bindung bleibt unverändert |
| Zurückziehen durch Begünstigte | Unbedenklich: Es gibt keinen Zugang, und geschuldete Entzüge laufen auf dem gewöhnlichen Weg |
| Wettlauf mit der Annahme | Eindeutig; ein verspäteter Aufruf findet einen zurückgezogenen Antrag und bekommt keinen Auftrag |
| Vertretung und technische Identitäten beim Zurückziehen | `withdrawnBy` ist eine `ActingPerson` wie bei den übrigen Entscheidungen |

## Nicht geprüft

- Erfüllung der DoD; das ist Sache des Verifiers.
- Teile der Spezifikation ohne Bezug zu den vier Findings.
- `make gates` ist in diesem Lauf nicht ausgeführt.

## Summary

| Schwere | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 1 |
| INFO | 1 |

## Verdikt

F-317, F-328, F-330 und F-331 sind behoben. Kein Finding hindert den Commit; F-332 sollte wegen der Entscheidung zu
F-317 noch mit hinein. F-310, F-316 und F-320 behalten den Stand aus dem vorigen Report.
