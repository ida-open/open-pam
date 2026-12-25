# Review-Report: Nachprüfung der Korrekturen aus der Gesamtprüfung — 2026-12-25

**Review-Art:** Plan und Spezifikation — Nachprüfung zu F-1010 bis F-1016.

**Gegenstand** (Zweig `gesamt-korrektur`, Basis `8168352`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `936456aecd6d03007c28f9964dd03834598157e888f3bdbc41c6508da9b6efd4` |
| `docs/plan/adr/README.md` | `f39ebd55b9d500e1f21df74d7107214e1132b9d1c16bdf80653003cdca1e2103` |
| `spec/architecture.md` | `6c38839570bb601a0f09f267f14f7ab795bac66ce7b5e585a93766e16c6507e8` |
| `spec/specification.md` | `0000f3c1be5414f3c09ca5bb14bea3a5cf53122a4e444808c2420b27bd2df446` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Vorgänger:** [Korrekturen aus der Gesamtprüfung](2026-12-25-gesamt-korrektur.md) ·
**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag und die geänderten Stellen in LH-FA-02.a, LH-FA-05.a, LH-FA-06.a, LH-FA-10.a, LH-FA-17.a, LH-FA-18.a,
  `SPEC-103`, `SPEC-117`, `SPEC-123` und `SPEC-136`
- Zum Vergleich LH-FA-01.a, LH-FA-04.a, LH-FA-16.a, „Restore“ in LH-FA-18.a, `SPEC-039`, `SPEC-063`, `SPEC-096` und
  `SPEC-116`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Bemerkung |
|---|---|---|
| F-1010 | behoben | PAM liest die Rolle selbst, auch vor jeder erneuten Bereitstellung. Zur gescheiterten Lesung: F-1017 |
| F-1011 | behoben | Gemessen wird an der genannten Fassung. `SPEC-096` sagt es noch anders: F-1018 |
| F-1012 | behoben | Erste und erneute Vergabe warten, auch bei einem ausgelösten Notfall |
| F-1013 | behoben | Eigenes Feld für die nicht lesbare Zuordnung ist richtig: So bleiben die gelesenen Personen auch dann ausgeschlossen. Ränder: F-1019, F-1020 |
| F-1014 | behoben | Beide Felder, Regel in LH-FA-17.a, „als dieselbe Ressource“ in der Liste |
| F-1015 | behoben | |
| F-1016 | behoben | |

## Besondere Prüfpunkte

| Frage | Ergebnis |
|---|---|
| Bleibt `PROVISIONED` ohne `RIGHTS_OBSERVATION` möglich? | Ja, ohne `RIGHTS_BOUNDED`. Ohne die Fähigkeit ist die Rolle nicht lesbar, und die letzte Zeile der Tabelle lässt den Grant zu; wer genehmigt, sieht „nicht nachgewiesen“. Das folgt der Entscheidung, dass Ziele ohne lesbare Rechte anbindbar sind. Mit `RIGHTS_BOUNDED` ist schon die Abbildung nicht freigebbar |
| Passt das Lesen zu Schritt 1 und `SPEC-123`? | Ja. Schritt 1 liest die Konten, die neue Regel die Rolle. `roles` nennt auch Gruppen und solche ohne Mitglied |
| Endet ein wartender Grant sicher? | Ja. In `SCHEDULED` endet er mit `EXPIRED`, nach einer Rücknahme mit `notAfter`, ein Notfall spätestens nach `maxDuration`. Ein begonnener eskaliert dazwischen nach `provisionWithin`. Mit `RIGHTS_BOUNDED` endet ein geplanter beim Beginn, weil die Rolle dort nicht als Hindernis zählt |
| Sind die Felder eindeutig? | `assignmentUnread` und `declaredNotAssigned`: ja. `declaredNotBenefiting` in `RecoveryDecision` gilt für die bestätigende Person, bei einem Grant also `statedBy`, bei einem anderen Beleg `confirmedBy`. `endedGrants`: F-1020 |

## Findings

### HIGH

Keine.

### MEDIUM

Keine.

### LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-1017 | LOW | **Fehler.** Eine gescheiterte Lesung hebt die Sperre einer Rolle auf, die PAM schon als erweitert kennt. Bei „nicht lesbar“ gilt die letzte Zeile der Tabelle, also „zulässig“. Fall: Die Rolle hat `ADMIN` dazubekommen, PAM lehnt Anträge ab. Am nächsten Tag scheitert die Rechteabfrage, etwa weil dem Adapter ein Leserecht fehlt. PAM nimmt den nächsten Antrag an und vergibt die Rolle; auch ein Notfallweg ist wieder bereit. Für wartende Grants widerspricht das „Berichtigen“. LOW, weil dafür beides zusammentreffen muss und wer genehmigt, „nicht nachgewiesen“ sieht. | Entscheidung 1: gesperrt, bis Rolle oder Abbildung berichtigt ist | `spec/specification.md` · „Sind sie nicht lesbar, gilt“ (Abschnitt „Erweiterte Rolle“, „Lesen“) | „Hat PAM die Erweiterung schon gelesen, gilt sie weiter, bis eine vollständige Lesung sie nicht mehr zeigt. Sonst gilt, wenn die Rechte nicht lesbar sind, die letzte Zeile der Tabelle.“ | Ausfall öffnet |
| F-1018 | LOW | **Fehler.** Die Codetabelle nennt noch die alte Bedingung. Danach endet die Sperre auch für einen wartenden Grant, sobald die Abbildung berichtigt ist; nach „Berichtigen“ hilft ihm nur eine berichtigte Rolle. Fall: Wer nach der Tabelle umsetzt, lässt den wartenden Grant mit dem Recht beginnen, das niemand für ihn genehmigt hat (F-1011). | LH-FA-05.a, „Berichtigen“ | `spec/specification.md` · „bis sie oder die Abbildung berichtigt ist“ (Z. 6380) | „Abbildung abgewiesen; Rolle wird nicht vergeben, solange sie mehr verschafft als die Fassung der Abbildung, die Antrag, Grant oder Notfallregel nennt; Eskalation“ | Code weicht vom Abschnitt ab |
| F-1019 | LOW | **Fehler.** Nach einem Restore fehlen einer wiederhergestellten Zugangssperre die neuen Angaben. Das Protokoll nennt zu einer Sperre „Person oder Ressource und Umfang“, zu einem Grant das Ende, aber nicht die Sperre. Fall: Nach der Sicherung wird eine Ressource gesperrt, der Grant von P endet. Dann folgt ein Restore. PAM setzt die Sperre wieder, `endedGrants` und `assignedPersons` sind leer und `assignmentUnread` falsch. Ist der Entzug belegt, hebt P sie mit auf, ohne etwas zu erklären. | Entscheidung 4; LH-FA-17.a, „Abgleich nach einem Restore“; `SPEC-116` | `spec/specification.md` · „Setzen und Aufheben jeder Zugangssperre“ (Z. 2256); `spec/specification.md` · „`personIds` nennt Begünstigte und Gesperrte“ (`SPEC-116`) | Der Eintrag einer Zugangssperre nennt in `personIds` auch die Empfänger der beendeten Grants und `assignedPersons`, in `facts`, ob `assignmentUnread` gilt. PAM übernimmt sie beim Nachbilden als Ausgeschlossene. Fehlt der Eintrag oder ist er unvollständig, erklären beide Personen, dass keiner ihrer Grants durch die Sperre endete und sie nicht zugeordnet waren | Restore |
| F-1020 | LOW | **Fehler.** `endedGrants` erfasst auch Grants, die eine längst aufgehobene Sperre beendet hat; „eine andere Sperre desselben Ziels“ ist nicht auf bestehende begrenzt. Fall: Vor einem Jahr endete der Grant von P durch eine Sperre, die danach aufgehoben wurde. Heute wird dieselbe Ressource wieder gesperrt. P hat damit nichts zu tun, darf aber nicht aufheben. An einer oft gesperrten Ressource wächst der Kreis der Ausgeschlossenen mit jeder Sperre. | Entscheidung 4: „wessen Grant durch sie endete“; LH-FA-10.a, „Zugangssperre“ | `spec/specification.md` · „der bei ihrem Setzen schon durch eine andere Sperre“ (Z. 5826) | „… oder der durch eine andere Sperre desselben Ziels beendet war, die beim Setzen noch bestand“ | Ausschluss zu weit |

### INFO

Keine.

## Fragen an den User

Keine neue.

## Nicht geprüft

Was seit der vorigen Prüfung unverändert ist, außer den genannten Bezügen.

## Summary

| Kategorie | Anzahl | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 0 | 0 | 0 |
| MEDIUM | 0 | 0 | 0 |
| LOW | 4 | 4 | 0 |
| INFO | 0 | 0 | 0 |

**Verdikt:** Mergebar, sobald F-1017 bis F-1020 eingearbeitet sind. Jedes ist mit ein bis zwei Sätzen erledigt; werden
sie wie vorgeschlagen übernommen, ist keine weitere Prüfrunde nötig.
