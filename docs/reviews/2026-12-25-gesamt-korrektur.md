# Review-Report: Korrekturen aus der Gesamtprüfung — 2026-12-25

**Review-Art:** Plan und Spezifikation — Nachprüfung der Korrekturen zu F-1000 bis F-1009 und der vier Entscheidungen
des Users dazu.

**Gegenstand** (Zweig `gesamt-korrektur`, Basis `8168352`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `936456aecd6d03007c28f9964dd03834598157e888f3bdbc41c6508da9b6efd4` |
| `docs/plan/adr/README.md` | `f39ebd55b9d500e1f21df74d7107214e1132b9d1c16bdf80653003cdca1e2103` |
| `spec/architecture.md` | `6c38839570bb601a0f09f267f14f7ab795bac66ce7b5e585a93766e16c6507e8` |
| `spec/specification.md` | `c1cfd1a52ea6049eb797a0bc6aff2b7a3990bcb43eead5337852c2506b06fff3` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Vorgänger:** [Gesamtprüfung](2026-12-25-gesamtpruefung.md) ·
**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag mit den vier Entscheidungen und der ganze Unterschied zur Basis
- Die geänderten Absätze und ihre Bezüge in LH-FA-01.a bis LH-FA-05.a, LH-FA-09.a, LH-FA-10.a, LH-FA-14.a bis
  LH-FA-19.a; dazu `SPEC-063`, `SPEC-077`, `SPEC-086`, `SPEC-088`, `SPEC-090`, `SPEC-101` bis `SPEC-103`, `SPEC-117`,
  `SPEC-123` und `SPEC-136`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Bemerkung |
|---|---|---|
| F-1000 | behoben | `SPEC-088` verweist auf die Regeln für Mehr und Befunde. Zur neuen Regel „Erweiterte Rolle“: F-1010 bis F-1012 |
| F-1001 | behoben | Alle drei Handlungen stehen in der Liste. Zum Feld für die Erklärung: F-1014 |
| F-1002 | behoben | `SPEC-111` stimmt mit LH-FA-16.a überein |
| F-1003 | behoben | Ein Code in beiden Schritten; ein Wort: F-1016 |
| F-1004 | behoben | Frist an der Notfallregel, bei `PROVISIONED` die der Abbildung |
| F-1005 | behoben | [ADR-0001](../plan/adr/0001-modulschnitt.md) Nr. 5 und `ARC-001` nennen beide Anschlüsse |
| F-1006 | behoben | Der geplante Grant wartet; stellen zwei Personen eine andere Ressource fest, endet er nach LH-FA-01.a |
| F-1007 | behoben | Alle drei Kennungen ergänzt |
| F-1008 | behoben | |
| F-1009 | behoben | Fünf Arten ergänzt; das Merkmal `kind` der Metriken verweist auf `OperationKind` und zieht mit |

## Entscheidungen des Users

| Nr. | Umsetzung |
|---|---|
| 1 Erweiterte Rolle | Umgesetzt, aber PAM bemerkt den Hauptfall nicht: F-1010. Folge einer berichtigten Abbildung: F-1011 |
| 2 Notfall nach einem Restore | Umgesetzt und gleich mit LH-FA-09.a, „Restore“, und der Tabelle der Freigabesperren |
| 3 Freigabe einer Übernahme | Umgesetzt in LH-FA-18.a und `SPEC-037`; die engere Fassung steht an keiner Stelle mehr |
| 4 Zugangssperre aufheben | Text und Tabelle gleich; zwei Angaben hält PAM nicht fest: F-1013 |

## Findings

### HIGH

Keine.

### MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-1010 | MEDIUM | **Fehler.** PAM liest die Rolle nicht, bevor es sie vergibt. „Schritte“ Nr. 1 liest allein die Konten des Empfängers und bei `RELEASE` und `SESSION` das genutzte Konto oder die Rolle, nicht die Rolle eines Teils `PROVISIONED`. Fall: Die Rolle `DB_LESEN` hat im Ziel inzwischen `ADMIN` bekommen. Alice hat sie noch nicht; an ihrem Konto ist kein Mehr zu sehen, und PAM vergibt die Rolle. Vor der Meldung als bereit fällt das Mehr auf, der Grant ist aber begonnen und läuft ohne `RIGHTS_BOUNDED` weiter. Die Sperre greift erst beim nächsten Empfänger. Ein Bestandslauf kann die Erweiterung früher zeigen, liegt aber bis zu `maxInventoryAge` zurück. | Entscheidung 1; `LH-FA-05` | `spec/specification.md` · „**Lesen** der effektiven Rechte dieser Konten“ (Z. 515); `spec/specification.md` · „vergibt PAM sie nicht neu, auch ohne“ (Z. 532) | In „Erweiterte Rolle“ ergänzen: „PAM liest dafür die Rechte der Rolle selbst (`EFFECTIVE` mit `roles`, `SPEC-123`) beim Antrag, beim Entstehen und unmittelbar vor jeder Bereitstellung. Sind sie nicht lesbar, gilt die letzte Zeile der Tabelle.“ Der Vertrag nimmt Rollen schon an. Ist das Ziel der Bereitstellung eine Mitgliedschaft in einer Gruppe, muss `SPEC-123` sagen, dass `roles` auch Gruppen nennt; `holderKind` kennt sie | Regel ohne Erkennung |
| F-1011 | MEDIUM | **Fehler.** Ein wartender Grant kann nach einer berichtigten Abbildung mit Rechten beginnen, die niemand für ihn genehmigt hat. Er wartet, „bis Rolle oder Abbildung berichtigt ist“. Er hält aber die Fassung fest, mit der er genehmigt wurde. Fall: Die Rolle hat `ADMIN` hinzubekommen. Zwei Personen geben eine neue Fassung frei, die `ADMIN` in `conveys` nennt; die alte wird `SUPERSEDED`. Damit ist die Abbildung berichtigt, und der geplante Grant beginnt. Der Empfänger erhält `ADMIN`, die genehmigende Person hat es nie gesehen. Liest man es anders, wartet der Grant bis zu seinem Ende, ohne dass die Berichtigung ihm hilft. Für eine Notfallregel gilt dasselbe: Sie nennt eine feste Fassung der Abbildung. | `LH-FA-03`; LH-FA-03.a, „Genehmigen“: Die Entscheidung bindet den Digest samt Fassungen | `spec/specification.md` · „Abbildung berichtigt ist. Begonnene Grants“ (Z. 535); `spec/specification.md` · „Der Grant hält Fassung, Konten und Rollen fest, mit denen er genehmigt wurde“ (Z. 225) | Ergänzen: „Gemessen wird jeder Grant und jede Notfallregel an der Fassung, die sie nennen. Eine berichtigte Abbildung gilt nur für neue Anträge und eine neue Fassung der Notfallregel; ein geplanter Grant beginnt erst, wenn die Rolle selbst berichtigt ist, sonst endet er mit seinem Fenster.“ PAM zeigt das beim Freigeben der neuen Fassung, zusammen mit den betroffenen Grants | Genehmigung umgangen |

### LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-1012 | LOW | **Fehler.** Für einen begonnenen Grant, der die Rolle noch nicht oder nicht mehr hat, passen zwei Sätze nicht zusammen: PAM „vergibt sie nicht neu“, und „begonnene Grants laufen … weiter“. Fall: Ein Grant ist `ACTIVE`; PAM hat seine Teile nach `provisionWithin` oder wegen `WITHDRAW` zurückgenommen. Vor dem neuen Versuch wird die Rolle erweitert. Nach dem ersten Satz wartet er, nach dem zweiten vergibt PAM die Rolle erneut. Dasselbe gilt für `RESET_VALUE` und `RECREATE` und für einen gerade ausgelösten Notfall, dessen Recht noch nicht bereitgestellt ist. | Entscheidung 1; LH-FA-04.a, „Unvollständig“; LH-FA-19.a, „Wegfall“ | `spec/specification.md` · „Begonnene Grants laufen ohne die Bedingung weiter“ (Z. 535) | „Wer die Rolle durch einen laufenden Grant schon hat, behält sie ohne die Bedingung bis zu dessen Ende. Vor jeder ersten oder erneuten Vergabe, auch nach einer Rücknahme, wartet PAM wie bei einem geplanten Grant.“ | Grenzfall |
| F-1013 | LOW | **Fehler.** Zwei Angaben, die der neue Ausschluss braucht, hält PAM nicht fest, und für eine davon fehlt die Regel. (a) Wer einem Workload „beim Sperren“ zugeordnet war, steht in keinem Datensatz; `SPEC-054` und `SPEC-066` halten Zuordnungen nur an Übergaben und Zulassungen fest. (b) Welche Sperre einen Grant beendet hat, steht nicht da; `endReason` ist nur `BLOCKED`, und mehrere Sperren sind zulässig. (c) „Zuordnung nicht lesbar“ gilt nur für einen Workload, der begünstigt ist. Nach belegtem Entzug ist ein gesperrter das nicht mehr. Fall: P betreibt Workload W, W wird gesperrt. P gibt die Zuordnung ab, der Entzug ist belegt. P hebt die Sperre mit auf, und PAM kann es nicht erkennen; ist die Quelle nicht lesbar, ist auch die jetzige Zuordnung ohne Regel. | Entscheidung 4; LH-FA-18.a, „Zuordnung nicht lesbar“ | `spec/specification.md` · „zugeordnet ist oder es beim Sperren war“ (Z. 1631); `spec/specification.md` · „AccessBlock {“ (Z. 5796) | In `AccessBlock` ergänzen: `endedGrants: Set<UUID>` und `assignedPersons: Set<Text>?`, leer nur bei nicht lesbarer Zuordnung. In LH-FA-10.a: „Ist eine dieser Zuordnungen beim Aufheben nicht lesbar, nimmt PAM es nicht an (`WORKLOAD_ASSIGNMENT_UNREADABLE`). War sie es beim Sperren nicht, erklären beide Personen, nicht zugeordnet gewesen zu sein.“ Setzen darf daran nie scheitern | Regel ohne Feld |
| F-1014 | LOW | **Fehler.** Das Feld für die Erklärung ist weiter nötig, an beiden Typen. (a) `IdentityDecision`: Abgelehnt wird jetzt nur das *Bestätigen* einer geänderten Kennung. Die Feststellung „andere Ressource“ (`OTHER`) fällt bei nicht lesbarer Zuordnung unter „Jede andere“; dort hält PAM die Erklärung „an der Handlung und im Audit“ fest. (b) Fehlt nach einem Restore die Angabe der Begünstigten, ist die Zuordnung nicht „nicht lesbar“, sondern unbekannt; die neue Ablehnung greift nicht. Fall: Nach einem Absturz fehlt der Eintrag zum Grant von P an einem Server. P bestätigt den Grant einer anderen Person daran. PAM weiß nicht, dass P begünstigt ist, und verlangt nichts. | LH-FA-18.a, „Fehlen im Ziel feststellen“ und „Zuordnung nicht lesbar“; `SPEC-039` | `spec/specification.md` · „IdentityDecision { newIdentity: Text?“ (Z. 6169); `spec/specification.md` · „RecoveryDecision {“ (Z. 5961) | In `IdentityDecision` `declaredNotBenefiting: Boolean`, in `RecoveryDecision` dasselbe für die bestätigende Person. In LH-FA-17.a: „Ist der Zeitraum nicht gedeckt, können Grants fehlen; wer bestätigt, erklärt deshalb ausdrücklich, nicht begünstigt zu sein.“ Eine nicht lesbare Zuordnung führt weiter zur Ablehnung | Regel ohne Feld |

### INFO

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-1015 | INFO | **Ergänzung.** Die Liste der Hindernisse, die „keinen Grant beenden“, nennt die erweiterte Rolle ohne Einschränkung. Mit `RIGHTS_BOUNDED` beendet ein Mehr einen geplanten Grant aber. „Erweiterte Rolle“ grenzt das richtig ab, die Liste nicht. Zugang entsteht in keiner Lesart. | LH-FA-05.a | `spec/specification.md` · „eine im Ziel erweiterte Rolle (LH-FA-05.a)“ (Z. 255); `spec/specification.md` · „beendet ein Mehr den Grant“ (Z. 541) | „… ohne `RIGHTS_BOUNDED` eine im Ziel erweiterte Rolle …“ | Abgrenzung |
| F-1016 | INFO | **Ergänzung.** „Noch nicht bereit“ lässt den Grant aus, der bereit war und es nicht mehr ist (`IN_PROGRESS` nach dem Ausfall eines Teils). `SPEC-104` erfasst ihn. Fall: Ein Teil fällt aus, und die Anwendung erhält `CREDENTIAL_RELEASE_DENIED`. | LH-FA-04.a, „Unvollständig“; `SPEC-104` | `spec/specification.md` · „aber noch nicht bereit, ist es“ (Z. 626) | „noch“ streichen | Code |

## Geprüft, ohne Befund

| Gegenstand | Ergebnis |
|---|---|
| Erweiterte Rolle und LH-FA-14.a | Das Mehr bleibt ein Befund. Eine Hinnahme beendet dessen Eskalation, nicht die Sperre der Rolle; das folgt der Entscheidung |
| Erweiterte Rolle und „Abweichungen“ | Ohne Überschneidung: Dort geht es um Mitglieder und Werte einer verwalteten Ressource, hier um das, was die Rolle verschafft |
| Erweiterte Rolle und Verlängerung | Der laufende Grant bleibt bis zu seinem Ende. Die Verlängerung wartet, und der Zugang wird unterbrochen; LH-FA-04.a sieht das mit `EXPIRED` vor |
| Erweiterte Rolle und laufender Notfall | Eine Auslösung, deren Recht besteht, läuft weiter. Bereitschaft prüft PAM nur für neue; beim Auslösen prüft es alles neu |
| Geänderte Kennung als Hindernis | Offene Anträge bleiben `STALE`, Laufendes bleibt, Geplantes wartet höchstens bis zu seinem Ende. `ABSENT` folgt über „es gilt dasselbe“ |
| Frist im Notfall | Ein nicht bereiter Weg hat nichts herausgegeben; PAM eskaliert und beginnt mit der Bestätigung neu. Voraussetzungen ohne Warten lösen weiter nichts aus. Bei einer Nachfolge ist die Regel ohnehin neu freizugeben |
| Zu wenige Personen zum Aufheben | PAM zeigt es vor dem Sperren an, die Sperre wirkt trotzdem, und die Anwendung vergibt die Berechtigung an andere. Der größere Kreis der Ausgeschlossenen ändert daran nichts |
| Ablehnung bei Belegen nach einem Restore | Keine dauerhafte Blockade: Ein nicht bestätigter Grant des Workloads endet. Ist sein Entzug belegt oder festgestellt, ist der Workload nicht mehr begünstigt, und der Beleg für die Bindung ist wieder bestätigbar. Das Feststellen bleibt mit Erklärung möglich |
| Notfall nach einem Restore | Stimmt mit LH-FA-09.a, LH-FA-17.a und der Tabelle in LH-FA-18.a überein. Der Halbsatz „außer Notfällen“ in `SPEC-111` beschreibt nur die Wirkung der Lücke |
| [ADR-0001](../plan/adr/0001-modulschnitt.md) | `Proposed`, also änderbar; Verträge und Folgen stimmen mit LH-FA-19.a, LH-QA-05.a und `SPEC-144` überein |

## Fragen an den User

Keine neue. F-1011 folgt aus der Regel, dass eine Genehmigung an die Fassung der Abbildung gebunden ist.

## Nicht geprüft

Was seit der Gesamtprüfung unverändert ist, außer den genannten Bezügen. Der Text der Gesamtprüfung im Repo wurde nicht
mit der ursprünglichen Fassung verglichen.

## Summary

| Kategorie | Anzahl | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 0 | 0 | 0 |
| MEDIUM | 2 | 2 | 0 |
| LOW | 3 | 3 | 0 |
| INFO | 2 | 0 | 2 |

**Verdikt:** Noch nicht mergebar. Alle zehn früheren Findings sind behoben. Die neue Regel „Erweiterte Rolle“ braucht
F-1010 und F-1011, damit sie die Entscheidung des Users erfüllt; F-1012 bis F-1014 sollten in derselben Runde mitgehen.
