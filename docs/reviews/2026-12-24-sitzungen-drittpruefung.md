# Review-Report: Drittprüfung zu vermittelten Sitzungen — 2026-12-24

**Review-Art:** Plan und Spezifikation — Nachprüfung der Korrekturen zu F-651 bis F-663 in Spezifikation,
Architektur und [ADR-0001](../plan/adr/0001-modulschnitt.md), gegen Lastenheft, Entscheidungen des Users und die
Hard Rules.

**Gegenstand** (Zweig `sitzungen-entwurf`, Basis `98b0f63`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `e5e194bf8ed35f7300f7050e8812e7f7f3d366afa3e5f7555e198ba04d5b800a` |
| `spec/architecture.md` | `ee0d4e953658cce5f0b2d88539d6b75a15fdbb5ef25f6273fa57162a01d1adbd` |
| `spec/specification.md` | `e799ef3621c9f18d75f2e23f5f4feb8d2104384e43dc6c8b23805d5767968858` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Vertrag:** open-iam `061dc64fe`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-sitzungen-zweitpruefung`, der Prüfauftrag und die acht Entscheidungen des Users
- `spec/lastenheft.md`, LH-FA-08; `AGENTS.md`
- Aus der Spezifikation LH-FA-08.a, `SPEC-065` bis `SPEC-076`, `SPEC-039`, `SPEC-053`, die Herausgaberegel in
  LH-FA-06.a sowie „Fehlen im Ziel feststellen“ und „Zuordnung nicht lesbar“ in LH-FA-18.a
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-651 | behoben | Gilt nur noch, wenn auch PAM keine Sitzung kennt; im Restore nur nicht beendete Zulassungen. Klarstellung: F-670 |
| F-652 | behoben | `TERMINATE` gilt auch, wenn nur der Grant die Aufzeichnung verlangt |
| F-653 | behoben | Jede Generation zählt, die im Ziel noch gelten kann, auch eine abgelöste |
| F-654 | behoben | Maßgeblich ist die bekannte `admissionId`, nicht mehr `OPEN` |
| F-655 | behoben | Die Zeit vor der ersten Abfrage zählt mit |
| F-656 | behoben | `complete` ist erklärt; für die Adapterinstanz zählt nur `ALL` |
| F-657 | behoben | `AdmissionView` nennt Klasse, Ressource und Empfänger; Ersatzwerte stehen. Neue Folge meines Vorschlags: F-666 |
| F-658 | behoben | Abweichende Ressource und abweichendes Zielkonto sind erfasst. Rest zum Vergleich: F-667 |
| F-659 | im Kern behoben | Anzeige und Bestätigung bei beiden Regeln. Rest: F-668 |
| F-660 | behoben | Ausgang für Sitzung und offene Zulassung. Rückkehr des Vermittlers: F-665 |
| F-661 | behoben | `connectAt` steht an Zulassung und `AdmissionView` |
| F-662 | behoben | Kleinster Wert und Beginn der Lücke sind festgelegt |
| F-663 | behoben | `SPEC-073`, Architektur §5 und `Schärft:` sind ergänzt |

## Die Fragen des Auftrags

- **„Ende einer Zulassung“, Restore Nr. 1, nachgebildete Zulassungen:** Kein unsicheres Ergebnis und kein Zustand ohne
  Ausgang; zwei Klarstellungen in F-670. Unabhängig vom Restore fehlt der Bezug auf den Beginn der Abfrage (F-664).
- **„Beobachtung fällt aus“:** Die Folge `PROCESS_ENDED`, dann `EXPOSURE_END` passt zu `SPEC-039` und zu „Fehlen im Ziel
  feststellen“, denn eine offene Zulassung kann bis dahin noch wirken. Sie gilt auch für `UNRESOLVED`. Kehrt der
  Vermittler zurück, fehlt die Folge für Zulassung und Sitzung (F-665).
- **Kleinster Wert der Fristen:** Trägt, auch mit zurückgezogenen Fassungen: Jede Regel hat den Abstand kleiner als die
  Lücke, also gilt das auch für die kleinsten Werte. Nur der Ersatzwert nach einem Restore bricht das (F-666).
- **Beginn der Lücke und Restzeit:** Trägt. Die Zeit seit der letzten belegten Aufzeichnung zählt mit; die Sitzung endet
  dadurch eher früher als später.
- **Bestätigung zu Konten ohne Ressource:** Sie gilt für beide Regeln. LH-FA-06.a sollte sie nennen und ein Schema sie
  festhalten (F-668).

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-664 | MEDIUM | **Fehler: Eine ältere Abfrage schließt eine gerade erteilte Zulassung.** Fehlt eine Zulassung in einem vollständigen `observe`, gilt sie als `CLOSED`. Der Satz verlangt nicht, dass die Abfrage nach dem Zulassen begann. Fall: Ein Prozess beginnt die regelmäßige Abfrage; der Vermittler stellt die Liste zusammen. Währenddessen erteilt ein anderer die Zulassung und hält `OPEN` fest. Dann trifft die Liste ohne sie ein. PAM führt die Zulassung als `WITHDRAWN`, beim Vermittler gilt sie weiter. Endet nun der Grant, zieht PAM sie nicht zurück, weil es sie nicht mehr offen führt, und der Empfänger kann bis `openUntil` noch eine Sitzung beginnen. Auch `maxParallel` zählt sie nicht. Der Fehler bestand schon in der zweiten Fassung; dort habe ich ihn übersehen. | `LH-FA-08`, `LH-FA-10` | `spec/specification.md` · „Fehlt sie in einem vollständigen `observe`, obwohl PAM ihre `admissionId` kennt“ (Z. 640); `spec/specification.md` · „Ist nach einem danach begonnenen `observe` die Zulassung nicht mehr offen“ (Z. 664) | Allgemein in `SPEC-068` oder „Beobachten“: „Aus dem Fehlen einer Zulassung oder Sitzung schließt PAM nur, wenn das `observe` begann, nachdem PAM sie festgehalten oder zuletzt beobachtet hatte.“ „Sitzung beenden“ Nr. 3 und „Ungeklärte Zulassung“ verlangen das schon | Wettlauf |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-665 | LOW | **Ergänzung.** Kehrt der Vermittler nach den Feststellungen doch zurück, ist nur die Exposition geregelt: `SPEC-039` setzt `REFUTED`, und PAM führt den Zugang wieder. Was mit Zulassung und Sitzung geschieht, fehlt. Fall: Zwei Personen haben das Ende festgestellt, das Gateway kommt zurück, die Sitzung läuft noch, der Grant ist längst beendet. Der Eintrag steht auf `ENDED`; von selbst beendet PAM sie nach dem Text nicht. | `LH-FA-08`, `LH-FA-10` | `spec/specification.md` · „sie ist dann `WITHDRAWN`“ (Z. 680); `spec/specification.md` · „PAM bei `EXPOSURE_END` den Zugang wieder beobachtet“ (Z. 2744) | Ergänzen: „Zeigt `observe` sie danach noch als offen oder laufend, sind die Feststellungen `REFUTED`; PAM zieht die Zulassung zurück und beendet die Sitzung.“ | Rückkehr des Vermittlers |
| F-666 | LOW | **Fehler.** An einer nachgebildeten Zulassung ohne Regel tritt `maxEnvironmentAge` an die Stelle beider Werte. Abstand und zulässige Lücke sind dann gleich, obwohl eine Regel den Abstand kleiner verlangt. Liest PAM genau im erlaubten Abstand, ist die Lücke schon bei der kleinsten Verzögerung überschritten. PAM meldet dann `SESSION_OBSERVATION_LOST`, und mit verlangter Aufzeichnung beendet `TERMINATE` eine berechtigte Sitzung. Das folgt aus meinem Vorschlag zu F-657. | `SPEC-066` | `spec/specification.md` · „`maxObservationGap` und `TERMINATE` an die von `onRecordingLoss`“ (Z. 3303); `spec/specification.md` · „kleiner als `maxObservationGap`; dieses ist nicht größer“ (Z. 3277) | „… treten ein Viertel von `maxEnvironmentAge` an die Stelle von `observationInterval` und `maxEnvironmentAge` an die von `maxObservationGap`“ | Fristen nach Restore |
| F-667 | LOW | **Fehler.** Der neue Vergleich des Zielkontos ist nicht eindeutig. An der Zulassung ist `accountName` leer, wenn die Ressource selbst das Konto ist. Ob `SessionView` dann auch leer ist oder den Anmeldenamen nennt, steht nirgends. Nennt der Adapter ihn, weicht jede ordnungsgemäße Sitzung ab, und mit `unknownSessions = TERMINATE` beendet PAM sie. Ebenso offen ist, ob ein nicht gemeldeter Wert eine Abweichung ist. | `SPEC-067`, `SPEC-068` | `spec/specification.md` · „ohne `accountName` ist es die Ressource selbst“ (Z. 3300); `spec/specification.md` · „Identität, Ressource oder Zielkonto von ihrer Zulassung abweicht“ (Z. 726) | In `SPEC-068`: „`accountName` fehlt in `SessionView`, wenn die Ressource selbst das Konto ist. Kann der Adapter Identität, Ressource oder Zielkonto nicht feststellen, nennt er das in `code`; das ist keine Abweichung, PAM meldet es aber.“ Alternativ deklariert ein solcher Adapter `SESSION_OBSERVATION` nicht | Vergleich |
| F-668 | LOW | **Ergänzung.** Die Bestätigung, dass Zielkonten ohne Ressource andere Konten sind, gilt nach dem Text für beide Regeln. LH-FA-06.a nennt sie aber nicht, und weder `SPEC-053` noch `SPEC-065` hält sie fest; später ist nicht belegbar, wer was bestätigt hat. Außerdem deckt sie nur den Stand beim Freigeben. Fall: Eine Herausgaberegel gilt mit leeren `resourceKeys` für alle Konten der Klasse, und das Konto wird danach übernommen. Dann erfasst sie es ohne neue Bestätigung. | Entscheidung 8 des Users; `LH-FA-16` | `spec/specification.md` · „wer freigibt, bestätigt, dass es andere sind“ (Z. 715); `spec/specification.md` · „Beide sehen, wer den Wert zugleich kennen kann und wie lange ein bekannter Wert“ (Z. 56); `spec/specification.md` · „alle verwalteten Credentials der Klasse in dieser Bindung“ (Z. 3096) | In LH-FA-06.a, „Herausgaberegel“, ein Verweis auf „Alleiniger Weg“. In `SPEC-053` und `SPEC-065` ein Feld `confirmedDistinct: List<Text>` mit den gezeigten Konten. Für ein später aufgenommenes Konto gibt PAM nichts heraus, bis eine Person, die die Regel freigeben dürfte, das für dieses Konto bestätigt | Nachweis, spätere Konten |
| F-669 | LOW | **Fehler.** Ist die Zuordnung eines Workloads nicht lesbar, zählen für Feststellungen nur die an Übergaben festgehaltenen Zuordnungen. Die Definition nennt inzwischen auch die an Zulassungen. Fall: Die Quelle ist nicht erreichbar, und jemand, der dem Workload bei der Zulassung zugeordnet war, stellt das Ende von dessen Sitzung fest. PAM kennt die Zuordnung, wertet sie aber nicht aus und verlässt sich auf die Erklärung. | `LH-FA-08`; `SPEC-066` | `spec/specification.md` · „Es zählen die an Übergaben festgehaltenen Zuordnungen“ (Z. 1240); `spec/specification.md` · „oder bei einer Zulassung, solange sie oder ihre Sitzung offen ist“ (Z. 1212) | „Es zählen die an Übergaben und Zulassungen festgehaltenen Zuordnungen.“ | Begünstigte |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-670 | INFO | **Ergänzung.** Zwei Klarstellungen zum Restore. (a) Nr. 1 macht eine offene Zulassung aus der Sicherung zu einer verbrauchten ohne Sitzung, also `MISSING`; „Ende einer Zulassung“ ergäbe bei einer Lücke bis `retention` dagegen `CLOSED`. Beides ist sicher, aber nur das zweite erspart zwei Personen eine Feststellung. (b) `deadline` ist an einer nachgebildeten Zulassung Pflicht, aber nicht bekannt; in `SPEC-054` ist das Feld optional. | `SPEC-066`; `LH-FA-17` | `spec/specification.md` · „Jede in der Sicherung nicht beendete Zulassung gilt als verbraucht“ (Z. 743); `spec/specification.md` · „requestedAt: Instant, deadline: Instant, openUntil“ (Z. 3292) | Restore |

## Fragen an den User

Keine.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Entscheidungen 1 bis 8 des Users | umgesetzt; zu 8 bleibt der Nachweis aus F-668 |
| Alleiniger Weg bei gewöhnlichem Wechsel | Blockiert nicht: Die alte Generation kennt dann nur der Vermittler |
| Ungeklärte Zulassung | Späte Antwort, Absturz und langer Ausfall gehen auf |
| Architektur und ADR | Stimmen mit der Spezifikation überein |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen |

## Nicht geprüft

- Notfallzugriff (`LH-FA-09`), konkrete Vermittler, ein Build, Stände von open-iam nach `061dc64fe`.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 1 |
| LOW | 5 |
| INFO | 1 |

## Verdikt

Bereit für den Commit auf diesem Zweig, sobald F-664 behoben ist; dafür genügt ein Satz. F-665 bis F-669 sind kleine
Ergänzungen und sollten vor dem Merge nach `main` erledigt sein. F-670 ist freigestellt.
