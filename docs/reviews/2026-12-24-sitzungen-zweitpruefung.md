# Review-Report: Zweitprüfung zu vermittelten Sitzungen — 2026-12-24

**Review-Art:** Plan und Spezifikation — Nachprüfung der Korrekturen zu F-636 bis F-650 in Spezifikation,
Architektur und [ADR-0001](../plan/adr/0001-modulschnitt.md), gegen Lastenheft, Entscheidungen des Users und die
Hard Rules.

**Gegenstand** (Zweig `sitzungen-entwurf`, Basis `98b0f63`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `3a1a830debe433ea14f4dd5b121b7dc36c355fc686b52a776bdba73c0686c573` |
| `spec/architecture.md` | `4edb73d8aaf3b4255223b67093377646fb36a850978c41b2c1a8643919f26e5f` |
| `spec/specification.md` | `5d1a61acf4a6c27f1f7d7c4530628f5780d9b315c778397127cabd39428a794c` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich. Die ADR ist gegenüber der ersten Prüfung unverändert.

**Vertrag:** open-iam `061dc64fe`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-sitzungen-entwurf`, der Prüfauftrag samt den genannten Abweichungen und die acht
  Entscheidungen des Users
- `spec/lastenheft.md`, LH-FA-08; `AGENTS.md`
- Aus der Spezifikation LH-FA-08.a, `SPEC-065` bis `SPEC-076` und die geänderten Stellen, dazu die Teile von LH-FA-06.a,
  LH-FA-07.a, LH-FA-18 und `SPEC-039`, auf die sie sich stützen
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-636 | im Kern behoben | „Ende einer Zulassung“ schließt `USED`, `CLOSED` und gelöschte Zulassungen. Reste: F-651, F-654 |
| F-637 | behoben | Erneute Prüfung in derselben Einheit wie `OPEN`, sonst `WITHDRAWING` und kein Ort; eine späte Antwort ändert nichts |
| F-638 | im Kern behoben | `NONE` zählt, `recordingRequired` steht an Zulassung und Aufruf. Rest: F-652 |
| F-639 | behoben | `RecordingHealth` je Klasse, auch ohne Sitzung; `RecordingOutage` übersteht einen Neustart und hat ein Ende |
| F-640 | behoben | Konten in Regel, Zulassung und Aufruf, Vergleich über alle Bindungen. Rest bei leerem `account`: F-659 |
| F-641 | behoben | Nur unter einer Regel mit `exclusivePath`; gilt auch für frühere Fassungen und wird bei jeder Herausgabe geprüft |
| F-642 | behoben | Früherer Empfänger und zugeordnete Personen sind ausgeschlossen; die Definition zählt offene Zulassungen |
| F-643 | zum Teil behoben | Abweichende Identität ist geregelt, abweichendes Konto nicht: F-658 |
| F-644 | im Kern behoben | `retention` ist Pflicht, `sessionId` darf fehlen. Reste: F-651, F-655 |
| F-645 | behoben | Bedingung für jede Zulassung und eigener Absatz mit Code. Offen ist nur der dauerhafte Ausfall: F-660 |
| F-646 | behoben | `foreignInstallation` an Zulassung und Sitzung, nie von selbst beendet |
| F-647 | behoben | Bestätigung ohne Empfänger ist möglich. `KEEP_PREVIOUS` trägt, bis auf F-653 |
| F-648 | behoben | Verwaltet oder je Sitzung erzeugt und danach ungültig |
| F-649 | behoben | Text in `SPEC-006` und Rückkehr der Aufzeichnung stehen |
| F-650 | behoben | `ARC-017` in §3 und §6, erneute Prüfung im Ablauf. Hinweis zu §5: F-663 |

## Die Abweichungen des Auftrags

- **F-636/F-644, „Ende einer Zulassung“ und `retention`:** Der Ansatz trägt. Weil `maxObservationGap` höchstens
  `retention` ist, bleibt im laufenden Betrieb keine Sitzung unbemerkt. Zu weit ist der letzte Satz (F-651), zu eng sind
  die Bedingung „als `OPEN` kannte“ (F-654) und die Lücke nach einem Absturz (F-655).
- **F-637, Ausnahme der geltenden Fassung:** Trägt. Sie passt zu „Bis `authorize`“ in der Sitzungsregel, und alle
  Prüfungen, die den Zugang selbst betreffen, laufen erneut.
- **F-639/F-649, Stand je Klasse und Rückkehr:** Trägt, auch nach Neustart und Restore. Offen ist nur, was gilt, wenn
  allein der Grant die Aufzeichnung verlangt (F-652).
- **F-640, Zielkonten:** Trägt. Das Verbot bei leerem `resourceKeys` ist richtig. Bei leerem `account` erkennt PAM eine
  spätere Überschneidung nicht (F-659).
- **F-645, Bedingung für jede Zulassung:** Trägt; auch die erste gelingt, weil PAM die Abfrage nachholt. `complete`
  braucht eine Erklärung (F-656).
- **F-646, `foreignInstallation`:** Trägt.
- **F-647, `KEEP_PREVIOUS` nicht verboten:** Mein Verbot ist nicht nötig. Der Vermittler kann bestätigen, sonst beendet
  eine Person die alte Generation. Der alleinige Weg muss aber jede noch gültige Generation betrachten (F-653).
- **F-650, `ARC-017`:** Eindeutig vergeben und in §3 und §6 gleich beschrieben.
- **Fristen:** `observationInterval` < `maxObservationGap` ≤ `retention` ist widerspruchsfrei. Sinkt `retention` mit
  einer neuen Adapterversion, entsteht im Zweifel `MISSING`, also nichts Unsicheres.

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| Zulassung unbenutzt, Vermittler löscht sie nach `OPEN` | `EXPIRED` oder `WITHDRAWN`: geht auf |
| Grant endet während `authorize`, Vermittler löscht nach `withdraw` | Kein Endzustand: F-654 |
| Sitzung regulär beendet, `retention` läuft ab | Wird `MISSING`: F-651 |
| Absturz nach dem Absenden, langer Ausfall | `FAILED` trotz möglicher Sitzung: F-655 |
| Rekorder fällt aus und kehrt innerhalb der Restzeit zurück | Sitzung läuft weiter, Lücke bleibt sichtbar: geht auf |
| Rekorder fällt ohne laufende Sitzung aus und kehrt zurück | Ausfall endet mit dem nächsten `observe`: geht auf |
| Nur der Grant verlangt die Aufzeichnung | Keine Vorgabe: F-652 |
| Wechsel mit `KEEP_PREVIOUS`, alter Wert bekannt | Zulassung trotz zweitem Weg: F-653 |
| Regel wird während `authorize` zurückgezogen | Zulassung gilt mit ihrer Fassung: geht auf |
| Vermittler wird abgebaut | Ausgang laufender Sitzungen unklar: F-660 |
| Restore, offene Zulassung ohne Eintrag | Klasse fehlt: F-657 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-651 | MEDIUM | **Fehler: Normal beendete Sitzungen werden zu fehlenden.** Der letzte Satz zum Ende einer Zulassung macht jede `USED` Zulassung, zu der `observe` keine Sitzung nennt, zu einer Sitzung `MISSING`. Nach Ablauf von `retention` nennt `observe` eine beendete Sitzung aber zulässig nicht mehr. Fall: Die Sitzung ist `ENDED` beobachtet, die Zeit läuft ab, die nächste Abfrage nennt sie nicht. Nach dem Wortlaut entsteht zu jeder regulär beendeten Sitzung später eine Exposition, die nur zwei Personen beenden. Sie zählt in `maxParallel` und sperrt bei 1 den Empfänger aus. Nach einem Restore trifft es auch alle längst beendeten Zulassungen, denn dort gilt jede in der Sicherung als verbraucht. | `LH-FA-08`; `SPEC-068` | `spec/specification.md` · „Dasselbe gilt für eine `USED` Zulassung, zu der `observe` keine Sitzung nennt“ (Z. 643); `spec/specification.md` · „auch eine beendete, solange `retention` läuft“ (Z. 3379); `spec/specification.md` · „Jede Zulassung in der Sicherung gilt als verbraucht“ (Z. 733) | „… zu der weder `observe` noch PAM selbst eine Sitzung kennt.“ Im Restore Nr. 1: „Jede Zulassung in der Sicherung, die nicht beendet ist, gilt als verbraucht …“ | Falsche Exposition |
| F-652 | MEDIUM | **Fehler: Verlangt nur der Grant die Aufzeichnung, fehlt die Folge eines Ausfalls.** Die Aufzeichnung kann der Grant oder die Regel verlangen. Was mit einer laufenden Sitzung geschieht, steht aber allein in `onRecordingLoss`, und das gibt es nur bei `REQUIRED`. Fall: Regel `NOT_REQUIRED`, Grant verlangt Aufzeichnung, Rekorder fällt aus. `recordingRequired` ist wahr, neue Zulassungen sind gesperrt, für die laufende Sitzung gibt es keine Vorgabe. Sie kann bis `notAfter` ohne Aufzeichnung weiterlaufen. | `LH-FA-08`, Entscheidung 4 des Users | `spec/specification.md` · „Verlangen Grant oder Regel eine Aufzeichnung“ (Z. 606); `spec/specification.md` · „nach `onRecordingLoss` der Regel: `TERMINATE` beendet sie sofort“ (Z. 692); `spec/specification.md` · „RecordingRule = NOT_REQUIRED“ (Z. 3250) | Ergänzen: „Verlangt nur der Grant die Aufzeichnung, gilt `TERMINATE`.“ Das folgt aus Entscheidung 4, denn eine Begründung für eine Restzeit liegt dann nicht vor | Zustand ohne Vorgabe |
| F-653 | MEDIUM | **Fehler: Der alleinige Weg prüft nur die geltende Generation.** Bei `PARALLEL` gilt nach dem Umstellen auch die alte weiter, bis zu `maxOverlap` und mit `KEEP_PREVIOUS` ohne Frist. Fall: Nach einem Restore steht `unknownHolders`, oder das Konto wurde mit bekanntem Passwort übernommen. PAM wechselt, der Vermittler bestätigt nicht. Die neue Generation kennt nur er, die Bedingung ist erfüllt, und PAM lässt zu. Der Unbekannte meldet sich mit der alten am Vermittler vorbei an. | `LH-FA-08` (alternative Zugriffswege), Entscheidung 8 des Users | `spec/specification.md` · „Niemand außer dem Vermittler kann die geltende Generation kennen“ (Z. 709); `spec/specification.md` · „mit `KEEP_PREVIOUS` nicht bestätigt, bleibt die alte gültig, bis er bestätigt“ (Z. 351) | „Niemand außer dem Vermittler kann eine Generation kennen, die im Ziel noch gelten kann, …“. `KEEP_PREVIOUS` muss dann nicht verboten werden: PAM lässt nur solange nicht zu, bis die alte endet | Umgehbarer Weg |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-654 | LOW | **Fehler.** Die Regel für gelöschte Zulassungen gilt nur, wenn PAM sie als `OPEN` kannte. Scheitert die erneute Prüfung nach `authorize`, geht die Zulassung von `AUTHORIZING` direkt nach `WITHDRAWING`; ebenso von `UNRESOLVED`. Löscht der Vermittler sie beim Zurückziehen, was er bei einer unbenutzten darf, sagt kein Satz, dass sie beendet ist. Sie bleibt nach dem Wortlaut Exposition und zählt in `maxParallel`. | `LH-FA-08`; `SPEC-066` | `spec/specification.md` · „obwohl PAM sie als `OPEN` kannte“ (Z. 640); `spec/specification.md` · „hält es `WITHDRAWING` mit der `admissionId` fest“ (Z. 624) | „Fehlt sie …, obwohl PAM ihre `admissionId` kennt, gilt sie als `CLOSED` …“ | Zustand ohne Ausgang |
| F-655 | LOW | **Fehler.** Bei der ungeklärten Zulassung zählt nur die Lücke zwischen zwei Abfragen nach dem Aufruf. Fall: PAM stürzt gleich nach dem Absenden ab und steht länger als `retention`. Die Sitzung beginnt und endet, der Vermittler vergisst sie. Danach zeigen alle Abfragen nichts, und die Zulassung wird `FAILED`, als sei nichts entstanden. | `LH-FA-08`, `LH-FA-16` | `spec/specification.md` · „dabei zwischen zwei vollständigen Abfragen seit dem Aufruf mehr als `retention`“ (Z. 654) | „lag seit dem Aufruf irgendwann mehr als `retention` ohne vollständige Abfrage, auch vor der ersten, …“ | Unbemerkte Sitzung |
| F-656 | LOW | **Ergänzung.** `complete` ist nirgends erklärt, trägt aber die Schlüsse auf Fehlen, Ausfall und Restore. Eine Abfrage `BY_OPERATION` kann für sich vollständig sein, ohne die Instanz zu zeigen. Zählte sie als „letztes vollständiges `observe` der Adapterinstanz“, blieben andere Sitzungen unbeobachtet, und PAM ließe weiter zu. | `SPEC-068` | `spec/specification.md` · „SessionQuery = BY_OPERATION“ (Z. 3338); `spec/specification.md` · „Das letzte vollständige `observe` der Adapterinstanz ist nicht älter“ (Z. 612) | In `SPEC-068`: „`complete` ist wahr, wenn die Antwort alles nennt, was `query` verlangt. Als vollständiges `observe` der Adapterinstanz zählt nur `ALL` mit `complete = true`.“ | Feld ohne Text |
| F-657 | LOW | **Fehler.** Nach einem Restore fehlen Angaben. (a) `AdmissionView` nennt keine Klasse, `withdraw` verlangt sie aber. Eine offene Zulassung, die PAM nicht mehr kennt, lässt sich bei mehreren Klassen nicht zurückziehen und keiner Klasse des Abgleichs zuordnen. (b) An einer nachgebildeten Zulassung ohne Regel ist kein `maxObservationGap` bestimmt, und wie `recordingRequired` und `purpose` zu füllen sind, bleibt offen. | `LH-FA-17`; `SPEC-066`, `SPEC-068` | `spec/specification.md` · „admissionId: Text, operationId: UUID?, foreignInstallation: Boolean, state: OPEN“ (Z. 3348); `spec/specification.md` · „`TERMINATE` an die von `onRecordingLoss`“ (Z. 3292) | (a) `class: Text`, `resourceKey: Text?` und `recipient: PrincipalRef?` in `AdmissionView`. (b) `maxEnvironmentAge` auch für `maxObservationGap`; `recordingRequired` ist wahr, wenn der belegte Grant es verlangt oder das nicht feststeht; `purpose` aus dem Grant | Restore, Schema |
| F-658 | LOW | **Fehler.** Meldet der Vermittler für eine eigene Zulassung ein anderes Zielkonto als das zugelassene, folgt nichts daraus. `accountName` steht in `SessionView`, verglichen wird nur die Identität. Fall: zugelassen ist `deploy`, beobachtet wird `root`; PAM führt die Sitzung als ordnungsgemäß. | `LH-FA-08` (gebunden an Ziel und Umfang) | `spec/specification.md` · „angemeldete Identität nicht der Empfänger ihrer Zulassung ist“ (Z. 716) | Ergänzen: „… oder deren Ressource oder Zielkonto von ihr abweicht“; ebenso in `SPEC-073` | Feld ohne Wirkung |
| F-659 | LOW | **Ergänzung.** Bei leerem `account` erkennt PAM eine Überschneidung mit einer Herausgaberegel nicht. Fall: Das Konto wird erst später als Ressource aufgenommen, oder wer vorlegt, lässt den Verweis weg. Danach lässt sich eine Herausgaberegel dafür freigeben, ohne dass der Vergleich anschlägt. Die Anzeige beim Freigeben hilft nur für den damaligen Stand. | Entscheidung 8 des Users; `SPEC-065` | `spec/specification.md` · „Ist es dort keine, bleibt das Feld leer“ (Z. 3258); `spec/specification.md` · „PAM vergleicht das über alle Bindungen des Mandanten“ (Z. 706) | Beim Freigeben jeder der beiden Regeln zeigt PAM Regeln mit `exclusivePath` und leerem `account` samt Kontonamen an, und wer freigibt, bestätigt, dass es ein anderes Konto ist | Unerkanntes Konto |
| F-660 | LOW | **Ergänzung.** Kehrt der Vermittler nicht zurück, endet die unbekannte Exposition laufender Sitzungen nach dem Text allein mit einem vollständigen `observe`. `MISSING`, wofür zwei Personen das Ende feststellen dürfen, setzt selbst eines voraus. Fall: Das Gateway wird abgebaut; die Sitzungen bleiben `ACTIVE`. Die Nachfolge auf einen anderen Adapter ordnet sie nur der neuen Bindung zu, deren Vermittler sie nicht kennt. | `LH-FA-08`, `LH-FA-10` | `spec/specification.md` · „Das endet mit dem nächsten vollständigen `observe`“ (Z. 677); `spec/specification.md` · „Das gilt auch nach einer Stilllegung oder Nachfolge“ (Z. 1215) | Ergänzen: „oder für eine einzelne Sitzung, wenn zwei nicht begünstigte Personen `EXPOSURE_END` feststellen; sie ist dann `ENDED`.“ Für eine offene Zulassung verlangt es zuvor `PROCESS_ENDED` | Ausgang fehlt |
| F-661 | LOW | **Ergänzung.** Geht die Antwort auf `authorize` verloren und findet PAM die Zulassung mit `observe`, wird sie `OPEN`. `connectAt` steht aber weder in `AdmissionView` noch in `SPEC-066`. Der Empfänger bekommt den Ort nicht, auch nicht mit derselben `requestId`, und bei `maxParallel` 1 bis `openUntil` auch keine neue Zulassung. | `LH-FA-08`; `SPEC-068` | `spec/specification.md` · „AUTHORIZED { admissionId: Text, connectAt: Text? }“ (Z. 3339); `spec/specification.md` · „liefert nur den Stand ihrer Zulassung“ (Z. 596) | `connectAt` in `SessionAdmission` und `AdmissionView`; der Stand nennt ihn, solange die Zulassung `OPEN` ist | Ort geht verloren |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-662 | INFO | **Ergänzung.** Gelten an einer Klasse mehrere Regeln, ist offen, wessen `maxObservationGap` den Ausfall der Aufzeichnung für die ganze Klasse bestimmt und wessen `observationInterval` für die Adapterinstanz. Außerdem sollte `from` einer Lücke der Zeitpunkt der letzten Beobachtung mit laufender Aufzeichnung sein, sonst dauert eine Restzeit nach `LIMIT` bis zu einem Abfrageabstand länger. Vorschlag: jeweils der kleinste Wert, und `from` so festlegen. | `SPEC-065`, `SPEC-067` | `spec/specification.md` · „RecordingGap { from: Instant“ (Z. 3306); `spec/specification.md` · „PAM kann den Stand des Dienstes oder einer solchen Sitzung länger“ (Z. 684) | Genauigkeit der Fristen |
| F-663 | INFO | **Ergänzung.** Kleine Lücken in Übersichten: `SPEC-073` nennt die abweichende Identität nicht. Architektur §5 hat keine Zeile für den Ausfall von Aufzeichnung oder Beobachtung. Die ADR nennt den Vermittler, ihr Feld `Schärft:` aber nicht `ARC-017`. | `LH-FA-08`; ADR Nr. 5 | `spec/specification.md` · „Beobachtete Sitzung ohne Zulassung von PAM“ (Z. 3460); `spec/architecture.md` · „Unbekannter Ausgang, Credential oder Sitzung“ (Z. 398); `docs/plan/adr/0001-modulschnitt.md` · „Den Vermittler spricht allein der Adapter an“ (Z. 148) | Übersichten |

## Fragen an den User

Keine. F-652 folgt aus Entscheidung 4, F-653 und F-659 aus Entscheidung 8.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Entscheidungen 1 bis 3 und 5 bis 7 | umgesetzt |
| Kein zweites `authorize`, kein Sollzustand | Auch die neuen Absätze eröffnen keine Sitzung |
| Personentabelle | Passt zum Text; Zurückziehen und Beenden bleiben auch Begünstigten möglich |
| Codes `SPEC-069` bis `SPEC-076` | Im Text verwendet, eindeutig vergeben |
| Architektur und ADR | Keine neue Kante; das Credential kreuzt weder Kern noch Anwendung |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen |

## Nicht geprüft

- Notfallzugriff (`LH-FA-09`), konkrete Vermittler, ein Build, Stände von open-iam nach `061dc64fe`.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 3 |
| LOW | 8 |
| INFO | 2 |

## Verdikt

Noch nicht bereit für den Commit. Die Korrekturen tragen, und keine der Abweichungen muss zurückgenommen werden. Vorher
zu beheben sind F-651 bis F-653, jeweils mit einem Satz. Die LOW-Findings sollten in derselben Runde mitgehen; F-662
und F-663 sind freigestellt.
