# Review-Report: Nachprüfung zu Audit und Betriebssteuerung — 2026-12-25

**Review-Art:** Plan und Spezifikation — gezielte Prüfung der Korrekturen zu F-828 bis F-841, gegen Lastenheft,
Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `audit-entwurf`, Basis `2e74ed2`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `54a1df6e838980186917bbca220fd22a95e66c6ecc51b87de31a03efcf0cd8d9` |
| `docs/plan/adr/README.md` | `cffb1e6360e418f15bd0043d689c21ab5bbd5dec32c3245d9d02e6022f475a67` |
| `spec/architecture.md` | `10521e2c7a790b0a5fc1e6954e758ce2789aa3336339d0a504d7597d6fab0c24` |
| `spec/specification.md` | `9edb712786b3b875bb54fb393cbada00ab2ca62ce790318456cf9da5bfb2645b` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag, `git diff HEAD` und der Report `2026-12-25-audit-zweitpruefung.md`
- Aus der Spezifikation LH-FA-16.a, `SPEC-065`, `SPEC-108` bis `SPEC-115` und LH-FA-18.a, „Restore“
- Aus open-iam am Stand `061dc64fe` SPEC-222 Nr. 4 und SPEC-676 Nr. 1
- F-829 und F-837 liegen dem User vor; geprüft ist nur, ob der Text die Vorschläge richtig umsetzt.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Stand der früheren Findings

| ID | Stand | Anmerkung |
|---|---|---|
| F-828 | behoben | Vergleich, Feststellungen und Anträge laufen; Rest in Nr. 4: F-842 |
| F-829 | umgesetzt, Entscheidung offen | Weg geht mit zwei Personen auf; Erkennen der Lücke: F-843 |
| F-830 | im Kern behoben | Vermerk und Aufbau tragen; Vorrang und Schutzmaßnahmen: F-844 |
| F-831 | behoben | Bezug auf übersprungene Einträge: F-842 |
| F-832 | behoben | — |
| F-833 | behoben | — |
| F-834 | behoben | — |
| F-835 | behoben | — |
| F-836 | behoben | Feld, Pflicht und Prüfung in LH-FA-08.a passen zusammen |
| F-837 | umgesetzt, Entscheidung offen | Gleich begrenzt wie die nicht lesbare Zuordnung |
| F-838 | behoben | — |
| F-839 | behoben | — |
| F-840 | behoben | — |
| F-841 | behoben | `SPEC-115`, `ARC-001`, `ARC-010` und ADR stimmen überein; geschlossene Befunde: F-845 |

## Der Weg nach einem Restore

| Fall | Ergebnis |
|---|---|
| Vergleich, Zuordnung, Entzüge | Laufen trotz der Lücke: geht auf |
| Abgleich, Schließen, Freigabe der Restore-Sperre | Feste Reihenfolge, keine Schleife: geht auf |
| Zwei Personen insgesamt | Genügen: Eine vergleicht, beide schließen, die andere gibt frei |
| Nur eine berechtigte Person | Lücke und Restore-Sperre bleiben; für die Sperre galt das schon vorher, Entzüge laufen |
| `NO_COMPARER` | Der Abgleich wird nicht fertig, die Lücke bleibt offen; auch das hielt schon die Restore-Sperre an |
| Mandant erst nach dem Restore angelegt | Keine Lücke, eine Person genügt weiter: geht auf |
| Mehrere Restores, wiederholter Start mit derselben Angabe | F-843 |

## Weitere Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| `ReleaseCheck` bei offenem `PendingRecording` | `SUPERSEDED`; der Entzug bleibt geschuldet: geht auf |
| Aufbau der Bedarfe | Der vorgemerkte zählt als entfallen, der Vollständigkeitsbeleg entsteht: geht auf |
| Rücknahme einer Teilbereitstellung | Erfasst: geht auf |
| Neuer Bedarf derselben Ressource | F-844 |
| Zugang trotz offener Lücke | Nur im Notfall, wie entschieden; begonnene Bereitstellung: F-846 |
| Feststellung macht ein Notfallziel wieder `FREE` | Zulässig: Zwei Personen, Nachweis gesichert |
| Letzte Genehmigung eines Antrags | Bleibt aus, weil damit der Grant entsteht: geht auf |
| Schemas, Codes, Architektur, ADR, Index | Stimmen überein |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

Alle sind Fehler.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-842 | LOW | **Fehler.** Nr. 4 und Nr. 5 widersprechen sich bei einem Nachweis, der sich nicht nachholen lässt. Er steht aus, bis die Lücke geschlossen ist. Nach Nr. 4 gilt so lange Nr. 2, die auch Anträge und Feststellungen ausschließt; nach Nr. 5 sind sie zulässig. Außerdem kann ein späterer Nachweis, der aus ihm folgt, seine `evidenceId` nie nennen, denn es entsteht keine. | Entscheidung zur offenen Lücke; F-828, F-831 | `spec/specification.md` · „Bis keiner mehr aussteht, gilt Nr. 2 im Mandanten weiter“ (Z. 1650) | In Nr. 4: „Bis keiner mehr aussteht, außer solchen, die eine Lücke nennt, gilt Nr. 2 …“. In `SPEC-109`: „Für einen übersprungenen nennt der Nachweis in `facts` die `gapId`.“ | Widerspruch |
| F-843 | LOW | **Fehler.** Einer Lücke ist nicht anzusehen, dass sie von einem Restore stammt. `EvidenceGap` hat keine `restoreId`. Fall 1: Der Betreiber startet mit derselben Angabe noch einmal, weil ein Nachweis fehlte; PAM kann nicht erkennen, dass die Lücke schon besteht oder geschlossen ist, und legt eine zweite an. Fall 2: Nach einem zweiten Restore bestehen mehrere Lücken; für welche die mildere Regel zu den Personen gilt, ist offen. Der Satz zur Erklärung bei unbekannten Beteiligten nimmt die Lücke nach einem Restore zudem nicht aus. | Entscheidung zur Lücke je Restore; LH-FA-18.a, „Restore“ Nr. 1 | `spec/specification.md` · „tenantId: TenantId, gapId: UUID, kind: MISSING“ (Z. 4891); `spec/specification.md` · „Kennt PAM bei einer Lücke oder einem ungültigen Nachweis die Beteiligten nicht“ (Z. 1756) | `restoreId: Text?` an `EvidenceGap`, je Mandant und Wert höchstens einmal; nur wo es steht, gilt die Regel unter „Restore“. Den Satz mit „außer nach einem Restore“ beginnen | Schema |
| F-844 | LOW | **Fehler.** Die nachzuholende Aufzeichnung hat keinen festen Vorrang. Der Text sagt „vor jeder Erweiterung“, `SPEC-109` dagegen, dass allein `MISSING_EVENT` Neues aufhält. Fall: Alle Nachweise sind nachgetragen, die Aufzeichnung an einer Ressource scheitert noch; ein neuer Grant für dieselbe Ressource wird schon aufgezeichnet, und der alte Bedarf gilt daneben weiter. Außerdem hält `PendingRecording` nur entfallene Bedarfe, keine neu gesetzte Schutzmaßnahme. | F-830; `open-iam:SPEC-676` Nr. 1 | `spec/specification.md` · „wieder annimmt, vor jeder Erweiterung. Beim Aufbau“ (Z. 1647); `spec/specification.md` · „Nachtragen ersetzt PAM sie durch deren `evidenceId`. Allein `MISSING_EVENT`“ (Z. 4901) | „`PendingRecording` hält Erweiterungen an derselben Ressource auf; die nächste Aufzeichnung dort nennt den Bedarf in `removed`.“ Dazu `kind: REMOVED` oder `PROTECTIVE` mit dem zu setzenden Bedarf | Reihenfolge |
| F-845 | LOW | **Fehler.** Ein geschlossener Befund entsteht mit der nächsten Prüfung neu. Ein geänderter Nachweis bleibt geändert, und eine beschädigte Kette meldet bei jedem Lauf wieder `MANIPULATION`. Fall: Zwei Personen schließen den Befund; nach `evidenceCheckInterval` ist er wieder da, mit Eskalation und zwei neuen Personen, auf Dauer. Neue Befunde gehen darin unter. | Entscheidungen 2 und 3; `LH-QA-09` | `spec/specification.md` · „Ein Befund `MANIPULATION` ist `EVIDENCE_INVALID`“ (Z. 4938) | „Für einen geschlossenen Befund entsteht kein neuer, solange er dasselbe betrifft: denselben Nachweis mit demselben Prüfwert oder denselben Befund der BLF mit gleichem Code und gleicher Stelle in der Kette. PAM zeigt ihn weiter an.“ | Wiederholung |
| F-846 | LOW | **Fehler.** Ob eine schon begonnene Bereitstellung bei offener Lücke weiterläuft, bleibt offen. Fall: Der Grant ist `ACTIVE`, sein Nachweis gesichert, der erweiternde Auftrag der BLF wartet noch. Dann entsteht die Lücke. Die BLF kennt sie nicht und führt den Auftrag aus, obwohl im Mandanten ausbleibt, was Zugang ermöglichen kann. Nach einem Restore hält ihn die Restore-Sperre, sonst nichts. | Entscheidung zur offenen Lücke: sie sperrt Neues | `spec/specification.md` · „was Zugang ermöglichen, verlängern oder erweitern kann. Alles andere ist zulässig“ (Z. 1655) | „Eine Bereitstellung, deren Beginn schon belegt ist, läuft weiter; eine neue Herausgabe oder Sitzung beginnt nicht.“ Frage 3 | Umfang |

## Fragen an den User

Offen sind weiter die Fragen zu F-829 und F-837 aus der Zweitprüfung. Neu:

3. **Läuft eine begonnene Bereitstellung bei offener Lücke weiter? (F-846)** Mein Vorschlag: ja, denn der Grant und sein
   Beginn sind schon belegt. Neue Grants, Herausgaben und Sitzungen warten.

## Nicht geprüft

- Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 5 |
| INFO | 0 |

## Verdikt

Bereit für den Commit, sobald der User zu F-829 und F-837 entschieden hat. F-842 bis F-845 sind je ein Satz oder Feld
und sollten mitgehen, F-846 nach der Antwort des Users. Folgt der Text dann den Vorschlägen, ist vor dem Commit keine
weitere Prüfrunde nötig.
