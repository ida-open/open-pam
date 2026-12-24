# Review-Report: Zweitprüfung zu Zugriffsvorgaben und Genehmigung — 2026-12-24

**Review-Art:** Plan und Spezifikation — Nachprüfung der Korrekturen zu F-703 bis F-725 und ihrer Folgen, gegen
Lastenheft, Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `grant-entwurf`, Basis `3c9eec0`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `cc62cd43d53c4c4bb5830ae4e8c82cca091475bb2740b0752fc37dec9e21b9b6` |
| `docs/plan/adr/README.md` | `ebb2583addcc9afeef5bf9345bd5f5110f8c27433ca7f49cc8ff11a6d4d77b24` |
| `spec/architecture.md` | `5d6db40c4fac815fd5dbc8143c1d7dfbc55c32fa875655458caa94d9513ff19c` |
| `spec/specification.md` | `33d89ed2d84a75282cc81e08065d953ef389a5eedfeb37351aa06ad4eb068c35` |

ADR, Index und Architektur sind seit der ersten Prüfung unverändert. Alle Dateien waren zu Beginn und am Ende gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-grant-entwurf`, der Prüfauftrag, die neun früheren und die sechs neuen Entscheidungen des Users
- Aus der Spezifikation LH-FA-02.a, LH-FA-03.a, `SPEC-087` bis `SPEC-096` und die Stellen in LH-FA-06.a, 08.a, 09.a,
  18.a und 18.b, die auf Grants aufbauen
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-703 | behoben | Zwei Personen, sobald danach eine andere Vorgabe dieselbe Ressource und Operation trifft. Wettlauf: F-730 |
| F-704 | behoben | „Trifft zu“ und „deckt“ sind getrennt; eine zusätzliche Ressource verdrängt nichts mehr |
| F-705 | im Kern behoben | `access` ist eine Menge, `parts` stehen im Grant. Rest: F-727 |
| F-706 | behoben | Vorübergehende Hindernisse sind aufgezählt und beenden nichts |
| F-707 | behoben | Jede neue Fassung löst die Neubewertung aus; `SUPERSEDED` bleibt zulässig, solange die Prüfungen bestehen |
| F-708 | im Kern behoben | PAM erkennt die Kette selbst, mit Pause. Rest: F-726, F-728 |
| F-709 | behoben | Nicht begonnene Verlängerungen enden mit. Weitere Endgründe: F-733 |
| F-710 | im Kern behoben | Übersetzung im Übergang; die Abweichung vom Vorschlag trägt. Rest: F-729 |
| F-711 | behoben | Entscheidung 2 ist umgesetzt; `countsFor` hält den Stand der Entscheidung fest |
| F-712 | behoben | `purposes` in der Vorgabe, `justification` im Antrag |
| F-713 | behoben | `excludeHolders` folgt „begünstigt“; der gleichzeitige Fall ist erledigt |
| F-714 | behoben | Es zählt nur die Zuordnung des Empfängers |
| F-715 | behoben | Nachweis auch für fehlende Vorgaben; Liste in LH-FA-18.a ergänzt |
| F-716 | behoben | Der Grant hält je Vorgabe eine Liste, jede ist zu erfüllen |
| F-717 | behoben | Auf genannte Vertretungen begrenzt, Grenze ausgesprochen |
| F-718 | behoben | Gruppen nur mit Personen, Empfänger für Abbildungen bestimmt, nicht lesbar heißt abgelehnt |
| F-719 | behoben | Eigener Absatz „Beginn“. Hinweis: F-734 |
| F-720 | behoben | Ohne Angabe ist die Ressource das Konto; bei `CLASS` kein festes Konto |
| F-721 | behoben | Alle vier Stellen; `RELEASE_DYNAMIC` geht in `RELEASE` mit Rolle auf |
| F-722 | behoben | Sofortige Meldung und Nennung des Grundes. Zustimmung: F-731 |
| F-723 | behoben | `RETURNED` und `ACCESS_MISSING` |
| F-724 | behoben | Zuordnung zu `MFA_ENFORCEMENT` und Bedeutung genannt |
| F-725 | teilweise | Workload geregelt; das Ende einer Person bleibt offen: F-736 |

## Die Fragen des Auftrags

- **Mehrere Ressourcen, verschiedene Vorgaben:** Ein vernünftiger Antrag bleibt möglich. Deckt keine Vorgabe alles,
  stellt der Empfänger je Ressource einen Antrag. Ein Konflikt entsteht nur, wenn dieselbe Ressource und Operation
  unvereinbar geregelt ist; das folgt aus Entscheidung 6 und fällt beim Freigeben auf.
- **Kette und Pause:** Auf Dauer ausgesperrt wird niemand; nach der Pause beginnt eine neue Kette, und abgewiesene
  Anträge verlängern sie nicht. Der Notfall-Grant zählt in keiner Kette, das passt. Es bleiben eine Umgehung (F-726) und
  zwei Messweisen (F-728).
- **Gegenseitige Freigabe:** Der Text entspricht Entscheidung 4 und geht nicht darüber hinaus. Die Fälle:

| Fall | Ergebnis |
|---|---|
| Beide Vorgaben mit Genehmigung, dann setzt B die für A auf null | B ist Empfänger, A hat jene freigegeben: abgelehnt |
| Dasselbe, eine dritte Person setzt auf null | Zulässig: Sie ist unabhängig, also nicht gegenseitig |
| Kreis aus drei Personen | Zulässig; die Entscheidung nennt nur zwei |
| Beide gleichzeitig | Die zweite sieht die erste: abgelehnt |
| Über einen Workload oder eine nicht lesbare Gruppe | Offen: F-730 |
| Nach einer Nachfolge | `approvedBy` geht verloren: F-729 |

- **`access` und `parts`:** LH-FA-06.a und LH-FA-08.a prüfen gegen Konto, Rolle und Zielkonto, und beides hält der Grant
  jetzt fest. Der Notfallweg passt in allen vier Arten. Offen sind F-727 und F-732.
- **Abweichung zu F-710:** Trägt. Empfänger, Umfang und Genehmigungen ändern sich nicht, also braucht die Übersetzung
  keine zusätzlichen Ausschlüsse.

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-726 | MEDIUM | **Fehler: Die Höchstdauer lässt sich umgehen, indem man rückwärts beantragt.** Ein neuer Grant übernimmt den `chainStart` eines anderen, wenn er früher als `cooldown` nach dessen Ende beginnt. Geprüft wird nur der neue Grant, nie der schon bestehende spätere. Fall: Höchstdauer zehn Tage. P beantragt zuerst den 21. bis 30., danach den 11. bis 20., danach den 1. bis 10. Der jeweils neue beginnt vor dem Ende des späteren und übernimmt dessen `chainStart`, der sogar nach seinem eigenen Beginn liegt; sein `notAfter` hält jede Grenze ein. P hat dreißig Tage ohne Pause. Verlangt die Vorgabe keine Genehmigung, sieht es vorher niemand. | Entscheidung 5 des Users und Entscheidung 3 dieser Runde; `LH-FA-04` | `spec/specification.md` · „übernimmt er dessen frühesten `chainStart`, auch wenn der“ (Z. 192); `spec/specification.md` · „`chainStart` ist der Beginn des ersten Grants einer Verlängerungskette“ (Z. 4064) | „Zur Kette gehören alle Grants, die über Abstände unter `cooldown` zusammenhängen, frühere wie spätere, auch noch nicht begonnene. Ein Grant entsteht nur, wenn die ganze Kette mit ihm die Höchstdauer einhält.“ PAM prüft das beim Entstehen in derselben unteilbaren Einheit; sonst gelingt dasselbe mit zwei gleichzeitigen Anträgen. `chainStart` ist dann nur noch Anzeige oder entfällt | Kette |
| F-727 | MEDIUM | **Fehler: Offen ist, ob eine Abbildung mit mehr Wegen einen Antrag mit weniger deckt.** Je Menge `access` gibt es eine Abbildung, aber der Text sagt nicht, dass die Mengen gleich sein müssen; er verlangt nur, dass eine Abbildung den Antrag „deckt“. Fall: Die Vorgabe erlaubt nur `SESSION`, P beantragt `SESSION`. Vorhanden ist nur eine Abbildung mit `SESSION` und `RELEASE`. Nach dem üblichen Sinn von „deckt“ passt sie. Der Grant übernimmt ihre `parts` samt `RELEASE`, und LH-FA-06.a gibt das Passwort heraus, denn der Grant erfasst das Konto. | `LH-FA-05`, `LH-FA-11`; Rest von F-705 | `spec/specification.md` · „Eine freigegebene Abbildung deckt den Antrag, und jede Bedingung ist durchsetzbar“ (Z. 148); `spec/specification.md` · „Je Ressource, Operation und Menge `access` gilt höchstens eine Abbildung“ (Z. 4000) | „Eine Abbildung gilt für einen Antrag nur, wenn ihre Menge `access` gleich der des Antrags ist.“ Das passt zur Eindeutigkeit je Menge und zu LH-FA-11: Sitzung und Credential stehen dann in einer Abbildung mit beiden Wegen, deren Teile an verschiedenen Bindungen liegen dürfen | Abbildung |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-728 | LOW | **Fehler.** Text und Schema messen die Höchstdauer verschieden. „Dauern zusammen“ ist die Summe, `chainStart` misst vom ersten Beginn bis zum letzten Ende, also mit Lücken. Fall: Höchstdauer acht Stunden, Pause ein Tag. P arbeitet am Montag von 9 bis 10 Uhr und braucht am Dienstag von 9 bis 10 Uhr noch einmal Zugang. Nach der Summe sind es zwei Stunden, nach dem Schema 25, und PAM weist ab. Auch ein Grant, der widerrufen wurde, bevor er begann, zählt dem Wortlaut nach mit. | Entscheidung 5 des Users | `spec/specification.md` · „Alle Grants einer Kette dauern zusammen höchstens“ (Z. 190); `spec/specification.md` · „`notAfter` liegt höchstens `maxTotalDuration`“ (Z. 4064) | Eine Messung wählen, Frage 1. Mein Vorschlag: die Summe der Zeiten, in denen mindestens ein Grant der Kette gilt oder genehmigt ist; vorzeitig beendete zählen bis zu ihrem Ende, nie begonnene nicht | Messung |
| F-729 | LOW | **Fehler.** Die Übersetzung bei einer Nachfolge ist an drei Stellen unvollständig. (a) Der Grant nennt die Fassung der Abbildung; nach `SPEC-090` ändern sich nur Verweise auf die Bindung. Er verweist also weiter auf die alte Fassung, deren Zustand nicht gesagt ist; ist sie `RETIRED`, endet er. (b) Alte Fassungen in `SUPERSEDED`, an denen noch Grants hängen, sind nicht erwähnt. (c) `approvedBy` der neuen Fassung wäre die Person, die die Nachfolge freigibt; damit verliert „Gegenseitige Freigabe“, wer die Vorgabe inhaltlich freigegeben hat. | LH-FA-18.b, „Nachfolge“; Entscheidung 4 | `spec/specification.md` · „LH-FA-18.b) nach derselben Zuordnung der Klassen und Schlüssel“ (Z. 117); `spec/specification.md` · „bei einer Nachfolge außerdem die Verweise auf die Bindung“ (Z. 4057) | „Übersetzt wird jede Fassung, an der ein Grant hängt, in ihrem Zustand; Grants verweisen danach auf die übersetzte. `approvedBy` bleibt.“ Dass eine Rolle am neuen Adapter nicht mehr verschafft, prüft PAM dabei erneut (`GRANT_MAPPING_TOO_BROAD`) | Nachfolge |
| F-730 | LOW | **Fehler.** Beim Freigeben und Zurückziehen bleiben drei Fälle offen. (a) Gegenseitige Freigabe: Ob die andere Person Empfänger ist, kann an einer nicht lesbaren Gruppe hängen; geregelt ist nur die Mitgliedschaft der freigebenden. (b) Ob dort auch ein zugeordneter Workload zählt, steht nur beim allgemeinen Ausschluss. Fall: B gibt eine Vorgabe ohne Genehmigung für A frei, A eine für den Workload von B. (c) Eine Person zieht die strenge Vorgabe allein zurück, während eine laxere gerade freigegeben wird. Deren Freigebende sah die strenge noch, das Zurückziehen sieht die laxere nicht. | Entscheidungen 1 und 4 dieser Runde | `spec/specification.md` · „zu deren Empfängern die Person gehört, die jene freigegeben hat“ (Z. 55); `spec/specification.md` · „Prüfung und Freigabe sind je Ressource eine unteilbare“ (Z. 56) | (a) Nicht lesbar heißt auch hier abgelehnt. (b) „Empfänger ist jeweils auch, wer es über eine Gruppe oder einen zugeordneten Workload ist.“ (c) Die unteilbare Einheit je Ressource auch für das Zurückziehen | Freigebende Person |
| F-731 | LOW | **Fehler.** Die Zustimmung nach einem zurückgezogenen Antrag hat keinen Ort. PAM nimmt den neuen Antrag erst an, wenn der Empfänger zugestimmt hat; festgehalten wird sie aber in `recipientConsent` dieses Antrags, den es noch nicht gibt. Trägt ihn die beantragende Person ein, bestätigt sie sich selbst. Als Handlung fehlt die Zustimmung in „Personen“. | Entscheidung 5 dieser Runde; `SPEC-089` | `spec/specification.md` · „erst wieder einen an, wenn er zugestimmt hat“ (Z. 142); `spec/specification.md` · „`recipientConsent` hält die Zustimmung des Empfängers fest“ (Z. 4032) | Der Empfänger stimmt selbst in seinem authentisierten Kontext zu, für die beantragende Person und die Ressource; PAM hält das eigenständig fest, und es gilt für einen Antrag. `recipientConsent` übernimmt es dann. Zeile in der Tabelle ergänzen: der Empfänger selbst | Zustimmung |
| F-732 | LOW | **Fehler.** Teile einer Abbildung dürfen an anderen Bindungen und Konten liegen als die beantragte Ressource. Der übrige Text sieht nur `resources`. Fall: Ein Grant für einen Server enthält auch die Herausgabe des Datenbankkontos X. (a) „Begünstigt“ meint einen Grant an der Ressource; der Empfänger dürfte die Wechsel- oder Herausgaberegel für X freigeben. (b) Eine strenge Vorgabe für X trifft auf den Antrag nicht zu, und niemand bekommt sie angezeigt. | `LH-FA-05`, `LH-FA-11`; LH-FA-18.a, „Fehlen im Ziel feststellen“ | `spec/specification.md` · „`parts` nennt die Teile mit den festgestellten Konten und Rollen“ (Z. 4058); `spec/specification.md` · „mindestens einer der Operationen nennt. Fenster, Weg des Zugangs“ (Z. 66) | (a) „Ein Grant oder Antrag begünstigt an jeder Ressource, jedem Konto und jeder Rolle, die er selbst oder einer seiner Teile nennt.“ (b) Wer die Abbildung freigibt und wer den Antrag genehmigt, sieht die Vorgaben für jedes solche Konto | Teile |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-733 | INFO | **Ergänzung.** Eine nicht begonnene Verlängerung endet nur nach Widerruf oder Neubewertung. Nach Rückgabe und nach `ACCESS_MISSING` bliebe sie bestehen, obwohl LH-FA-18.a danach einen neuen Antrag verlangt. Vorschlag: bei jedem Ende außer `EXPIRED` und `SUPERSEDED`. | LH-FA-18.a, `END_MISSING` | `spec/specification.md` · „Endet ein Grant durch Widerruf oder Neubewertung, endet auch jede“ (Z. 200) | Verlängerung |
| F-734 | INFO | **Ergänzung.** Beim Beginn wartet ein Grant, wenn sich eine Prüfung nicht feststellen lässt. Eine Freigabesperre ist aber festgestellt und nicht bestanden. Vorschlag: „Er wartet auch bei jedem vorübergehenden Hindernis nach ‚Neubewertung‘; jede andere nicht bestandene Prüfung beendet ihn.“ | `LH-FA-04` | `spec/specification.md` · „Lässt
sich eine nicht feststellen, wartet er“ (Z. 95) | Beginn |
| F-735 | INFO | **Ergänzung.** Zwei Codes nennen nicht alle Fälle: `ACCESS_REQUEST_DENIED` auch bei Pause, Höchstdauer und fehlender Zustimmung, `GROUP_MEMBERSHIP_UNREADABLE` auch beim Freigeben einer Vorgabe. | `SPEC-092`, `SPEC-095` | `spec/specification.md` · „Keine geltende Vorgabe deckt den Antrag, oder Zweck, Anmeldung oder Vertretung genügen nicht“ (Z. 4156); `spec/specification.md` · „Kein neuer Grant; Eskalation“ (Z. 4159) | Codes |
| F-736 | INFO | **Ergänzung.** Die Neubewertung beginnt auch, wenn der Empfänger nicht mehr besteht. Für einen Workload liefert das `SPEC-063`, für eine einzeln genannte Person kein Vertrag. Vorschlag: Die Anwendung meldet das Ende einer Person, oder der Text nennt die Grenze. | `LH-FA-01`; Rest von F-725 | `spec/specification.md` · „sein Empfänger nicht mehr besteht oder eine Bindung“ (Z. 100) | Empfänger |
| F-737 | INFO | **Ergänzung.** Herausgabe-, Sitzungs- und Notfallregeln nennen ebenfalls die Bindung, werden bei einer Nachfolge aber nicht übersetzt; die Notfallregel verweist zudem auf eine Fassung der Abbildung. Grants laufen weiter, ihre Herausgaben und Sitzungen aber erst nach neuen Regeln. Vorschlag: in „Nachfolge einer Bindung“ sagen und beim Vorlegen anzeigen, wie bei Wechselregeln. | LH-FA-18.b, „Nachfolge“ | `spec/specification.md` · „frei; wer das darf, richtet sich allein nach der Nachfolge“ (Z. 119) | Nachfolge |

## Fragen an den User

1. **Wie zählt die gemeinsame Höchstdauer (F-728)?** Entweder als Summe der Zeiten mit Zugang oder vom ersten Beginn bis
   zum letzten Ende, Lücken eingeschlossen. Mein Vorschlag: als Summe. Sonst verbraucht eine Stunde am Montag und eine
   am Dienstag schon mehr als einen Tag.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Entscheidungen 1 bis 6 dieser Runde | Umgesetzt, mit den Resten in F-726, F-728, F-730 und F-731 |
| Architektur, ADR und Index | Passen weiter zum Text |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den neuen Abschnitten |

## Nicht geprüft

- LH-FA-04, 05, 10, 11 und 15 haben noch kein eigenes Verfahren.
- Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 2 |
| LOW | 5 |
| INFO | 5 |

## Verdikt

Noch nicht bereit für den Commit, aber nah daran. F-726 und F-727 sind vorher zu beheben, jeweils mit ein bis zwei
Sätzen. F-728 hängt mit F-726 zusammen und braucht die Antwort auf Frage 1. F-729 bis F-732 sollten in derselben Runde
mitgehen. F-733 bis F-737 sind freigestellt.
