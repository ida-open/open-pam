# Review-Report: Drittprüfung zu Zugriffsvorgaben und Genehmigung — 2026-12-24

**Review-Art:** Spezifikation — gezielte Nachprüfung der Korrekturen zu F-726 bis F-737 und ihrer Folgen, gegen
Lastenheft, Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `grant-entwurf`, Basis `3c9eec0`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `cc62cd43d53c4c4bb5830ae4e8c82cca091475bb2740b0752fc37dec9e21b9b6` |
| `docs/plan/adr/README.md` | `ebb2583addcc9afeef5bf9345bd5f5110f8c27433ca7f49cc8ff11a6d4d77b24` |
| `spec/architecture.md` | `5d6db40c4fac815fd5dbc8143c1d7dfbc55c32fa875655458caa94d9513ff19c` |
| `spec/specification.md` | `0617de6d540babb5b01921a7e57d3d8a3ec45964adc9fb0313b4e8ad6f964140` |

Nur die Spezifikation hat sich seit der Zweitprüfung geändert. Alle Dateien waren zu Beginn und am Ende gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-grant-zweitpruefung`, der Prüfauftrag und die Entscheidungen des Users
- Aus der Spezifikation LH-FA-02.a, LH-FA-03.a, `SPEC-087` bis `SPEC-096`, „Fehlen im Ziel feststellen“ samt den
  Stellen, die „begünstigt“ verwenden, und „Nachfolge“ in LH-FA-18.b
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-726 | behoben | Frühere und spätere Grants zählen, geprüft in derselben unteilbaren Einheit. Hinweis: F-738 |
| F-727 | behoben | Die Menge `access` muss gleich sein, in Text und `SPEC-088` |
| F-728 | behoben | Summe ohne Lücken, nie begonnene zählen nicht; `chainStart` ist entfallen. Die Antwort des Users steht aus |
| F-729 | behoben | Jede Fassung mit Grants wird in ihrem Zustand übersetzt, `approvedBy` bleibt. Hinweis: F-740 |
| F-730 | behoben | Workload, nicht feststellbare Zugehörigkeit und gleichzeitiges Zurückziehen sind geregelt |
| F-731 | behoben | `RequestConsent` entsteht vor dem Antrag durch den Empfänger selbst |
| F-732 | behoben | „Begünstigt“ umfasst die Teile, die Vorgaben dafür werden gezeigt. Hinweis: F-739 und Frage 2 |
| F-733 | behoben | Bei jedem Ende außer `EXPIRED` und `SUPERSEDED` |
| F-734 | behoben | Vorübergehendes Hindernis heißt warten, jede andere Prüfung beendet |
| F-735 | behoben | Beide Codes ergänzt |
| F-736 | behoben | Als Grenze ausgesprochen; das genügt |
| F-737 | behoben | Gesagt und beim Vorlegen angezeigt |

## Kette und Pause

Höchstdauer zehn Tage, Pause ein Tag.

| Fall | Ergebnis |
|---|---|
| Rückwärts beantragt: 21. bis 30., dann 11. bis 20. | Kette von zwanzig Tagen: abgewiesen |
| Zwei Anträge entstehen gleichzeitig | Der zweite sieht den ersten: geht auf |
| Drei kurze Grants hintereinander | Nur mit mittelbarer Kette abgewiesen: F-738 |
| Verlängerung überlappt den alten Grant und ersetzt ihn | Überlappung zählt einmal: geht auf |
| Grant vorzeitig beendet, neuer nach der Pause | Neue Kette: geht auf |
| Genehmigt, vor dem Beginn widerrufen | Zählt nicht: geht auf |
| Je eine Stunde an zwei Tagen | Zwei Stunden, keine Lücken: geht auf |
| Höchstdauer nachträglich gesenkt | Die spätesten enden zuerst, nicht begonnene also vor laufenden: geht auf |
| Alles verbraucht | Nach der Pause wieder möglich, niemand bleibt ausgesperrt |

## Erweiterte Bedeutung von „begünstigt“

Die Erweiterung passt zu den übrigen Abschnitten. Beim Freigeben von Herausgabe-, Wechsel- und Sitzungsregeln schließt
sie jetzt zu Recht Personen aus, die das Konto nur über einen Teil erhalten. Bei Übernahme, Abweichung, Feststellung und
Vergleich nach einem Restore steigt die Zahl der Ausgeschlossenen; die vorhandenen Auswege (`NO_COMPARER`, verbleibende
Exposition) decken auch den Fall, dass niemand übrig ist. Widerrufen, Melden und Zurückziehen bleiben für Begünstigte
zulässig. Offen ist nur, wie PAM Teile und Ressourcen vergleicht (F-739).

## Nachfolge gegenüber LH-FA-18.b

Der Ablauf passt. Eine zu weite Rolle hält die Nachfolge auf, auch bei „Dauerhaft gesperrter Adapter“, wo Entzüge auf
sie warten. Eine Sackgasse ist das nicht: Eine Person allein kann die Abbildung zurückziehen. `RETIRED` beendet keinen
Grant, weil er dann schon auf die übersetzte Fassung verweist. Reste: F-740.

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-738 | LOW | **Fehler.** Ob eine Kette auch mittelbar entsteht, lässt der Text offen: Zu ihr gehören Grants, „zwischen denen“ weniger als `cooldown` liegt. Fall: Höchstdauer zehn Tage, Pause ein Tag, Grants vom 1. bis 4. und 5. bis 8., beantragt wird der 9. bis 12. Zwischen dem ersten und dem dritten liegen vier Tage. Wer nur Paare vergleicht, zählt acht Tage und lässt ihn zu, und so weiter ohne Ende. Mit dem üblichen Sinn von „Kette“ sind es zwölf, und PAM weist ab. LOW, weil diese Lesart näher liegt. | Entscheidung 5 des Users; `LH-FA-04` | `spec/specification.md` · „zwischen denen weniger als `cooldown` der Vorgabe liegt“ (Z. 209) | „… auch mittelbar über einen anderen Grant der Kette.“ Das gilt auch für die gemeinsame Ressource: Grants für A, für A und B und für B bilden dann eine Kette. Wer nur B braucht und mit A nie zusammenhing, bleibt davon unberührt | Kette |
| F-739 | LOW | **Fehler.** „Begünstigt“ gilt jetzt auch an jeder Rolle und jedem Konto aus den Teilen. `target`, `account` und `accountName` sind aber freier Text, und nichts sagt, wie PAM sie einer Ressource zuordnet. Fall: Ein Grant für einen Server wirkt über die Mitgliedschaft in der Gruppe G. G ist zugleich eine verwaltete Ressource. Für sie wird eine Übernahme oder eine Zugriffsvorgabe freigegeben. Vergleicht PAM nur `ResourceRef`, erkennt es den Empfänger des Server-Grants nicht als begünstigt. | `LH-FA-03`, `LH-FA-11`; Rest von F-732 | `spec/specification.md` · „die er selbst oder ein Teil seiner Abbildung nennt“ (Z. 1631); `spec/specification.md` · „`target` ist die technische Rolle oder Mitgliedschaft“ (Z. 4028) | In `SPEC-088`: „Ist die Rolle, Mitgliedschaft oder das Konto eine Ressource von PAM, ist `target` oder `account` deren `resourceKey` in `bindingId` und `class`; für `accountName` gilt `SPEC-065`.“ Damit ist der Vergleich eindeutig | Zuordnung der Teile |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-740 | INFO | **Ergänzung.** Zwei Dinge fehlen noch im Übergang. Eine nur vorgelegte Fassung nennt weiter die alte Bindung; wird sie später freigegeben, ersetzt sie die übersetzte, und deren Grants enden. Und der Stand eines Notfallziels hängt an der alten Ressource, also auch eine offene Auslösung und Sperren. Vorschlag: „Vorgelegte Fassungen werden hinfällig.“ und in LH-FA-18.b `EmergencyTargetState` mit den Grants übertragen. | LH-FA-18.b, „Übergang“; `SPEC-086` | `spec/specification.md` · „geltende Fassung und jede, an der ein Grant hängt, in ihrem Zustand“ (Z. 125); `spec/specification.md` · „PAM ordnet ihre Grants, Abweichungen und Expositionen“ (Z. 2259) | Nachfolge |
| F-741 | INFO | **Ergänzung.** PAM bestimmt die Kette aus den festgehaltenen Grants. Nach einem Restore fehlen dort Grants, die nach der Sicherung entstanden und schon beendet sind; die Kette zählt dann zu wenig. Vorschlag: äußere Nachweise einbeziehen oder die Grenze nennen. | `LH-FA-17` | `spec/specification.md` · „Welche Grants eine Kette bilden, bestimmt PAM aus den festgehaltenen Grants“ (Z. 4097) | Restore |

## Fragen an den User

1. **Höchstdauer (weiter offen, F-728).** Zählt sie als Summe der Zeiten mit Zugang? Der Text folgt diesem Vorschlag.
2. **Vorgaben für Konten, die ein Grant nebenbei gibt (F-732).** Ein Antrag für einen Server kann über seine Abbildung
   auch ein Datenbankkonto geben. Für dieses Konto gilt vielleicht eine strengere Vorgabe. Der Text zeigt sie den
   genehmigenden Personen, wendet sie aber nicht an. Genügt das? Mein Vorschlag: ja, denn die Abbildung haben schon zwei
   Personen freigegeben, die diese Vorgabe gesehen haben. Strenger wäre, ihre Genehmigungen zusätzlich zu verlangen.

## Nicht geprüft

- Stellen, die seit der Zweitprüfung unverändert sind und die Korrekturen nicht berühren.
- Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 2 |
| INFO | 2 |

## Verdikt

Bereit für den Commit auf diesem Zweig. F-738 und F-739 sollten vor dem Merge nach `main` behoben sein, jeweils mit
einem Satz. F-740 und F-741 sind freigestellt. Beide Fragen an den User halten den Commit nicht auf, sollten aber vor
dem Merge beantwortet sein.
