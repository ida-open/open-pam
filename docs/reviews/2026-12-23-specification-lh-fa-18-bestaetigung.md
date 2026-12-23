# Review-Report: specification-lh-fa-18, Bestätigung — 2026-12-23

**Review-Art:** Plan — eng begrenzte Prüfung von Korrekturen an einem Spezifikationsentwurf gegen Lastenheft, externen
Vertrag und Hard Rules.

**Gegenstand:** uncommittete Änderungen an `spec/specification.md` zwischen dem Stand der Abschlussprüfung (SHA-256
`09690c79afe3…`) und dem jetzigen Stand (SHA-256
`8a02dedbf50cf7c0aaaa4f837affd4fe78d7b03458e55efe5cadda4b57b9b52f`)

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form** *(dieser Block bleibt stehen — er ist Norm, kein
> Ausfüll-Hinweis; die `<Platzhalter>` darin sind Formbeispiele)*. Dieser
> Report friert ein; was er zitiert, bewegt sich
> weiter. Deshalb: **Kennung, nicht Adresse** — `slice-<Kennung>` statt seines
> Lifecycle-Pfads, `make <target>` statt eines Links auf die Sensor-Datei, eine
> Baseline-Stelle als **Tag + Pfad in Inline-Code** statt als Link
> (`v<X.Y.Z>` · `regelwerk/<datei>.md` §<Abschnitt>). Der vendored Baum trägt
> genau einen Tag; der Sprung löscht den alten, und ein Link darauf färbt beim
> nächsten Bump ein Artefakt rot, das niemand mehr anfassen darf. Ein `pfad`-Feld
> auf den **geprüften Gegenstand** ist davon nicht betroffen — es zitiert den
> Stand des Laufs und darf ihn festhalten (`v<X.Y.Z>` ·
> `regelwerk/grundlagen-harness-dateien.md` §harness/README.md als
> Einstiegspunkt — diese Zeile ist selbst ein Beispiel der Form).

**Eingangs-Kontext:**

- Kein Slice, keine ADR in diesem Repo. Vorgänger-Reports vom selben Tag bis
  `2026-12-23-specification-lh-fa-18-abschlusspruefung`.
- `spec/lastenheft.md`: `LH-FA-10`, `-11`, `-14`. Externer Vertrag open-iam `2eb01bebb`: `open-iam:SPEC-674` bis
  `open-iam:SPEC-682`; Entwürfe dort sind keine Prüfgrundlage.
- Entscheidung des Auftraggebers zu F-60: Wird vor der Entscheidung ein Entzug fällig, enden alle Zugänge der Ressource.
  Der Verlust selbst ist kein Finding; geprüft ist die Regel gegen das Lastenheft.

---

## Status der Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-58 | behoben | „Schnittmenge dieser beiden Werte“ und „Vereinigung ihrer Werte“ sind eindeutig; bei `{A}` und `{B}` bleibt das verifizierte `{A, B}` |
| F-60 | behoben | Läuft der Grant von Z vor der Entscheidung ab, zeichnet PAM einen Sollzustand ohne Zugang auf. Das fehlende Y verhindert die Verifikation nicht und wird nicht wiederhergestellt. Neu dazu: F-63, F-64, F-65 |
| F-61 | behoben | Alle Grants werden in einem Schritt entschieden, keine Feststellung ist älter als `maxEnvironmentAge`, eine weitere Meldung setzt die Entscheidung zurück. Die Feststellung vom Montag trägt am Freitag nicht mehr |
| F-62 | behoben | Ohne `ORDER_DECISION` bleiben die Entzüge eskalierte Exposition, bis eine berechtigte Person sie wiederaufnimmt |

## Neue Findings

Das Output-Schema steht in `.harness/skills/reviewer.md`. „Verifizierbar“ ist überall „nein“: Kein Gate prüft den Inhalt
der Spezifikation.

| ID | Kategorie | Befund | Quelle | Pfad | Verifizierbar | Klasse |
|---|---|---|---|---|---|---|
| F-63 | MEDIUM | Die Übergangsregel widerspricht dem Wortlaut des Lastenhefts: „Entzug eines Bedarfs entfernt keine weiterhin autorisierten Rechte“, und Abweichungen werden „nach fachlich autorisierter Entscheidung behandelt“. Das Lastenheft erlaubt eine Übersteuerung nur als Sicherheitsmaßnahme „im ausdrücklich autorisierten Umfang“; als solche weist der Text die Regel nicht aus. Szenario: Der Grant von Z läuft planmäßig ab, während eine Abweichung offen ist; der gültige Grant von X endet ohne Entscheidung, und das Abnahmekriterium „der verbleibende autorisierte Bedarf bleibt erhalten“ ist nicht erfüllt. | `LH-FA-11` Boundary, `LH-FA-14` | `spec/specification.md` · „enden alle Grants, die an ihr Zugang tragen“ | nein | Entscheidung widerspricht Abnahmekriterium |
| F-64 | MEDIUM | Die Regel greift auch, wenn beim Eintragen nur eine Sollversion unverifiziert ist, ohne fälligen Entzug. Die BLF meldet Abweichungen vom bestätigten Sollzustand; ob sie Ressourcen mit laufendem Auftrag ausnimmt, sagt der Vertrag nicht, und der Text schließt es nicht aus. Szenario: PAM fügt M einer Gruppe hinzu; der Aufruf hat gewirkt, ist aber noch nicht verifiziert, als ein Bestandslauf die Gruppe liest. PAM erhält `membersDiffer = true` aus der eigenen Änderung und beendet alle Grants der Gruppe, obwohl niemand im Ziel eingegriffen hat. | `LH-FA-11`, `open-iam:SPEC-679` Nr. 1 | `spec/specification.md` · „beim Eintragen eine Sollversion noch“ | nein | Eigene laufende Änderung als Abweichung behandelt |
| F-65 | LOW | Enden alle Grants vor der Entscheidung oder wegen überbreiten Zugangs, nennt der Text nicht, wann die Ressource aus `drifted` ausgetragen wird; das bisherige Ende über einen vollständigen Bestandslauf ist entfallen. Bis dahin wird jeder neue Antrag mit `DRIFT_UNRESOLVED` abgewiesen, auf den der Text gerade verweist. Eine Entscheidung über null Grants ist als Ausgang denkbar, steht dort aber nicht. | `LH-FA-14` | `spec/specification.md` · „Wer den Zugang weiter braucht, stellt einen neuen Antrag“ | nein | Ausgang eines Zustands nicht genannt |
| F-66 | LOW | „Keinen Sollzustand, der Zugang enthält“ schließt wörtlich auch den Aufbau nach dem Start ein, der über dieselbe Schnittstelle alle lebenden Bedarfe übergibt. Ließe PAM die Bedarfe einer eingetragenen Ressource dort weg, wiche die Menge ab, und es entstünde für keine Ressource des Mandanten ein Vollständigkeitsbeleg. Die Pflicht „alle lebenden Bedarfe“ spricht dagegen; das Verhältnis beider Sätze ist nicht genannt. | `open-iam:SPEC-676` Nr. 1 a) (1) und (3) | `spec/specification.md` · „zeichnet PAM für sie keinen Sollzustand auf“ | nein | Zwei Regeln ohne Vorrang |
| F-67 | INFO | Die beschriebene Grenze trifft zu, ist aber nicht vollständig, siehe unten. | `LH-FA-14` | `spec/specification.md` · „zwischen Feststellung und Verifikation der neuen Sollversion“ | nein | Grenze unvollständig beschrieben |

## Bewertung der Grenze

Zutreffend: Ab der Feststellung sieht PAM eine Entfernung im Ziel erst wieder durch einen Bestandslauf; bis zur
Verifikation der neuen Sollversion kann der Zugang neu geschrieben werden.

Nicht genannt sind zwei Punkte:

- **Vor der ersten Meldung** besteht dasselbe Risiko. Wird Y im Ziel entfernt und vor dem nächsten Bestandslauf ein
  Entzug für Z fällig, steht die Ressource noch nicht in `drifted`, und PAM zeichnet `{X, Y}` auf.
- **Die Dauer** ist nur bis zur Entscheidung durch `maxEnvironmentAge` begrenzt. Danach reicht das Fenster bis zur
  Verifikation, bei nicht erreichbarem Ziel oder einem Auftrag in `QUARANTINED` also beliebig lange.

Beides war schon vor diesem Diff so und hängt am offenen Punkt in §6; deshalb INFO.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/` · Zusammenspiel mit Beginn und Ende der Freigabesperren | geprüft, ohne Befund; Schritt 7 verhindert eine Neuaufzeichnung über `DRIFT_UNRESOLVED` |
| `spec/` · „Nach erneuter Freigabe“ und `BINDING_REVALIDATION` bei offener Abweichung | geprüft, ohne Befund |
| `spec/` · `ReleaseCheck` nach Ende aller Grants | geprüft, ohne Befund |
| `spec/` · Ablösung und `BINDING_RETIRING` bei offener Abweichung | geprüft, ohne Befund |
| `spec/` · §6, vierter offener Punkt | geprüft, zutreffend; kein Entwurf als geltend dargestellt |

## Summary

Gezählt sind die neuen Findings F-63 bis F-67.

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 2 |
| LOW | 2 |
| INFO | 1 |

F-58, F-60, F-61 und F-62 sind behoben.

**Finding-Klassen dieses Laufs:** Entscheidung widerspricht Abnahmekriterium · Eigene laufende Änderung als Abweichung
behandelt · Ausgang eines Zustands nicht genannt · Zwei Regeln ohne Vorrang · Grenze unvollständig beschrieben

## Verdikt

**Merge-blockierend:** ja, wegen F-63 und F-64. F-63 stellt die Entscheidung des Auftraggebers nicht in Frage; bei
Konflikt gewinnt aber das Lastenheft, und die Spezifikation darf es nicht einschränken. F-64 löst die gewollte Regel
ohne den gewollten Anlass aus.

**Übergabe:** F-63 an den Planner und den Auftraggeber, weil es das Lastenheft berührt; F-64 bis F-67 an den Implementer
des Entwurfs. Die DoD prüft dieser Report nicht.
