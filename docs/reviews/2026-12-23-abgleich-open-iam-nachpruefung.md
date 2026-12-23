# Review-Report: Abgleich mit open-iam, Nachprüfung — 2026-12-23

**Review-Art:** Plan — Prüfung der Korrekturen zu F-176 bis F-189 gegen Lastenheft und externen Vertrag.

**Gegenstand** (uncommittet, Basis `1568888`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `fd1d344fa75920ab769b7ee4039a3c88e71c8595fd5f85cc6d02a064c09a02fe` |
| `spec/architecture.md` | `20fe73a9607f059cb5aba432b10df297d963eb38a12c38680adf1a435bef289d` |

Die Vorfassungen tragen die SHA-256 aus dem Report `2026-12-23-abgleich-open-iam-e328a3b7f`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`: `LH-FA-10`,
  `LH-FA-13`, `LH-FA-14`, `LH-FA-17`, `LH-FA-18`
- Externer Vertrag open-iam `e328a3b7f`: `open-iam:SPEC-428`, `open-iam:SPEC-446` Nr. 7, `open-iam:SPEC-675` Nr. 3, 5
  und 7
- Neue Findings nur, soweit sie durch diesen Diff entstanden oder sichtbar geworden sind. Das Feld `verifizierbar` ist
  überall „nein“: Kein Gate prüft den Inhalt.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-176 | behoben | Die Pflicht hängt an `restoreMark`, nicht an der letzten Freigabe; das Szenario mit D3 und danach `required` verlangt jetzt die Bestätigung |
| F-177 | behoben | Die Fälle sind geordnet; die noch stehende Vorlage geht vor, bei gleichem Inhalt gilt „nicht gewirkt“ |
| F-178 | behoben | Fehlt die Vorlage und trägt die geltende Fassung den Inhalt nicht, ist der Antrag hinfällig und ein neuer möglich |
| F-179 | behoben | Vorgelegte Fassung, `restoreMark` und die Kette der Nachweise `PTC-CT-08` sind genannt |
| F-180 | behoben | Jeder Start bis zur Freigabe der Restore-Sperre gibt dieselbe `restoreId` an |
| F-181 | teilweise | Die Pflicht steht da; ihre Erfüllung ist nicht prüfbar: F-192 |
| F-182 | behoben | Die Vorlage geht der Anzeige voraus, die Tabelle nennt `unguardedClasses`. Folgen: F-193, F-194 |
| F-183 | behoben | Als offener Punkt in §6 mit Folge geführt. Rest: F-196 |
| F-184 | teilweise | Der Betreiber übergibt die Daten; für eine im Betrieb angelegte Sperre reicht das nicht: F-190 |
| F-185 | behoben | Nr. 5 b) ist genannt |
| F-186 | behoben | `restoreId` am Antrag, mit Vergleich vor der Freigabe |
| F-187 | behoben | „auch solche, die erst nach der Sicherung galten“ |
| F-188 | behoben | Der Fall ohne tragende Freigabe steht als eigener Satz |
| F-189 | behoben | Als Grenze benannt |

## Durchgespielte Abläufe

| Ablauf | Ergebnis |
|---|---|
| `restoreMark` setzen, wartende und nicht wartende Bindung | trägt; auch ohne Warten ist die Bestätigung nötig, weil die Freigabe das Kennzeichen beendet |
| Nach dem Restore zuerst andere Fassung oder Version, danach `APPROVAL` | trägt; die zweite Freigabe verlangt die Bestätigung |
| Geändertes `maxEnvironmentAge` | trägt; die erste Freigabe beendet nichts, die zweite schon; eine Bestätigung mehr, aber keine zu wenig |
| Nachfolge, auch mit gleichem Adapter | trägt; `restoreMark` geht über und endet erst an der neuen Bindung |
| Weiterer Restore | trägt; der Vermerk wird neu gesetzt, alte Anträge fallen über die `restoreId` heraus |
| Freigabe hat gewirkt, PAM hält sie für unwirksam (gleicher Inhalt) | trägt; die nächste unveränderte Vorlage bleibt ohne vorgelegte Fassung und beendet `restoreMark` |
| Vorlage während `EXECUTING` | ausgeschlossen; ein Wettlauf ändert das Ergebnis der Erkennung nicht |
| Vorbereitung einer weiteren Person | stört einen offenen Antrag, keinen Entzug der laufenden Bindung: F-193 |
| Neustart mit Daten des Betreibers | Lücken bei Sperren und Endpunkten: F-190, F-191 |

## Neue Findings — HIGH

Keine.

## Neue Findings — MEDIUM

### F-190 — MEDIUM

- **Befund:** Eine Adaptersperre entsteht im Betrieb durch eine Person, PAM hat dafür aber keine Ablage. Nach §6 muss
  der Betreiber sie beim nächsten Start übergeben. Fehlt eine Freigabe, bleibt der Adapter draußen; fehlt eine Sperre,
  bindet PAM ihn ein und bemerkt es nicht. Auch andere Prozesse derselben Installation erfahren von ihr nichts.
- **Szenario:** Eine Person sperrt nachts einen Adapter wegen Verdachts gegen seinen Code. Ein Prozess startet
  automatisch neu, bevor der Betreiber seine Daten ergänzt. PAM bindet den Adapter ein und ruft seine Umgebungsabfrage
  auf. Bindungen, die noch nicht `ACTIVE` waren, können freigegeben werden; dann läuft der verdächtige Code mit
  Schreibzugang. Ein zweiter Prozess ruft ihn auch ohne Neustart weiter auf.
- **Abgrenzung:** Bindungen, die bei der Sperre `ACTIVE` waren, bleiben gesperrt, weil ihr Zustand gespeichert ist.
- **Quelle:** `LH-FA-18`; `open-iam:SPEC-446` Nr. 7
- **Pfad:** `spec/specification.md` · „bei jedem Start mit der Komposition, auch eine im Betrieb angelegte Sperre“
- **Vorschlag:** Die Sperre zusätzlich je Mandant festhalten. PAM liest sie nach `READY`, vor dem ersten eigenen Aufruf
  des Adapters und vor jeder Freigabe; es gilt die strengere Angabe. Das deckt auch mehrere Prozesse ab. Dass die BLF
  den Connector einer noch `ACTIVE` Bindung vorher aufrufen kann, als Grenze nennen.
- **Klasse:** Sperre geht beim Neustart verloren

### F-191 — MEDIUM

- **Befund:** Zielinstanzen übergibt jetzt der Betreiber bei jedem Start. `SPEC-005` erklärt `endpoint` für
  unveränderlich nach dem Anlegen, aber keine Regel vergleicht den übergebenen Wert mit dem freigegebenen. Auch die
  Tabelle der Befunde in Schritt 9 kennt diesen Fall nicht.
- **Szenario:** Beim Start steht für dieselbe `targetSystemId` versehentlich die Adresse des Testsystems. Die
  Umgebungsabfrage liest nun dieses, dessen Merkmale gleich sind. PAM bestätigt der BLF die Umgebung. Die BLF schreibt
  weiter an den freigegebenen Endpunkt, dessen Aufzeichnung inzwischen abgeschaltet ist. Erweiterungen laufen, obwohl
  das produktive Ziel nicht mehr geprüft wird.
- **Quelle:** `LH-FA-13` (Konfigurationsdrift), `LH-FA-18`
- **Pfad:** `spec/specification.md` · „**Unveränderlich** nach dem Anlegen sind `endpoint`“; §6 · „Adaptersperren und
  Zielinstanzen übergibt der Betreiber“
- **Vorschlag:** Vor der ersten Lesung nach jedem Start den übergebenen Endpunkt je Bindung mit dem freigegebenen
  vergleichen. Bei einer Abweichung oder einer fehlenden Zielinstanz keine Lesung und eine Freigabesperre.
- **Klasse:** Zusage ohne Prüfung

### F-192 — MEDIUM

- **Befund:** Vor dem Wechsel auf einen anderen Stand muss „jeder Fremdbestand geklärt“ sein. Wann er das ist, wer es
  entscheidet und wo es steht, fehlt. Einträge gibt es nur für Abweichungen (`SPEC-030`). Der Antrag nennt weder den
  Bestandslauf noch das Ergebnis; beide Personen sehen davon nichts.
- **Szenario:** Nach einem Restore meldet der Bestandslauf zwölf fremde Konten. Elf gehören anderen Verwaltern, eines
  entstand unter D2 und gibt noch Zugang. Streng gelesen ist kein Wechsel mehr möglich, weil PAM fremde Konten weder
  ändert noch übernimmt. Großzügig gelesen gibt jemand D3 frei; D3 zeigt das Konto nicht, und niemand erfährt davon.
- **Quelle:** `LH-FA-14`, `LH-FA-17`; `open-iam:SPEC-675` Nr. 3 b)
- **Pfad:** `spec/specification.md` · „Abweichung und jeder Fremdbestand ist geklärt“
- **Vorschlag:** Den Bestandslauf im Antrag nennen und beiden Personen sein Ergebnis zeigen. „Geklärt“ als Entscheidung
  einer berechtigten Person festlegen, etwa: gehört nicht zu PAM, oder im Ziel bereinigt.
- **Klasse:** Bedingung nicht prüfbar

## Neue Findings — LOW

| ID | Kategorie | Befund | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-193 | LOW | Schon das Ansehen der Unterschiede legt in der BLF neu vor und macht damit den offenen Antrag einer anderen Person hinfällig, auch wenn danach kein neuer gestellt wird. B kann ihn dann nicht mehr freigeben und erfährt den Grund nicht. Bei einer gesperrten Bindung verzögert das auch deren Entzüge. | `LH-FA-18`; „Freigabeantrag“, „Je Bindung“ | `spec/specification.md` · „nennt den Revisionsstand dieser Vorlage; eine spätere Vorlage macht ihn hinfällig“ | Bei offenem Antrag vor der Vorbereitung darauf hinweisen und ausdrücklich bestätigen lassen | Nebenwirkung nicht benannt |
| F-194 | LOW | `SPEC-034` nennt weiter die Fassung, „die nach dem Stellen in der BLF vorgelegt ist“; vorgelegt wird jetzt vorher. Ebenso gilt `confirmationMaxAge` „beim Stellen“, steht aber schon seit der Vorlage fest. | „Freigabeantrag“ Nr. 1 | `spec/specification.md` · „der Revisionsstand der Fassung, die nach dem Stellen“ | Beide Stellen auf die Vorlage vor dem Stellen beziehen | Veraltete Aussage |
| F-195 | LOW | Die Erkennung braucht den Zustand und den Inhalt der geltenden Fassung vor dem Aufruf. Kein Feld hält sie fest, und `state` übernimmt den Stand der letzten Antwort. Nach einem Neustart in `EXECUTING` ist nicht sicher bestimmbar, welcher Fall gilt. | `LH-FA-17` | `spec/specification.md` · „Die Bindung war vor dem Aufruf nicht `ACTIVE`“ | Mit dem Übergang nach `EXECUTING` am Antrag festhalten, welcher Fall gilt | Regel ohne Feld |
| F-196 | LOW | „solche Bindungen gibt es deshalb nicht frei“ lässt offen, ob jede Bindung ohne BLF-Anteil gemeint ist oder nur eine überschneidende, die PAM gerade nicht erkennt. Schritt 6 verlangt zugleich weiter die Prüfung gegen alle Bindungen der Installation und regelt die Freigabe ohne BLF-Anteil. | `LH-FA-13`, `LH-FA-18` | `spec/specification.md` · „solche Bindungen gibt es deshalb nicht frei“ | „PAM gibt deshalb keine Bindung ohne BLF-Anteil frei“; in Schritt 6 auf §6 verweisen | Missverständliche Aussage |
| F-197 | LOW | Ein Antrag der Art `CONFIGURATION` mit der schon freigegebenen Fassung ist nicht ausgeschlossen. Für die BLF ist sein Inhalt unverändert; seine Freigabe beendete das Kennzeichen, ohne dass `NO_HIDDEN_OBJECTS` verlangt wird. | `open-iam:SPEC-675` Nr. 3 b) | `spec/specification.md` · „Pflicht bei jedem Antrag der Art `APPROVAL` mit vorgelegter“ | `CONFIGURATION` nur für eine andere Fassung als die freigegebene zulassen | Randfall nicht ausgeschlossen |
| F-198 | LOW | Freigaben, Sperren und Zielinstanzen kreuzen jetzt bei jedem Start von `ARC-010` nach `ARC-005`. Die Tabelle der Vertrauensgrenzen nennt diesen Weg nicht. | `spec/architecture.md` §6, Regeln der Sektion | `spec/architecture.md` · „Installation übergibt `ARC-010` bei jedem Start“ | Zeile für `ARC-010` ergänzen | Grenze nicht benannt |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/specification.md` · Ende von `restoreMark` gegen `open-iam:SPEC-675` Nr. 3 b), 5 a) und 7 c) | geprüft, ohne Befund außer F-197 |
| `spec/specification.md` · Ausnahmen von `NO_HIDDEN_OBJECTS` | geprüft, ohne Befund; keine ausgenommene Freigabe beendet das Kennzeichen |
| `spec/specification.md` · neue Zitate zu `open-iam:SPEC-446` und `open-iam:SPEC-675` | geprüft, ohne Befund |
| `spec/architecture.md` · Sequenz „Zielbindung freigeben“ gegen Schritt 6 | geprüft, ohne Befund |
| `docs/plan/adr/` · Modulschnitt, unverändert | geprüft, ohne Befund |

**Sensor:** `make gates` grün; `d-check` ohne Befund.

## Summary

Gezählt sind die neuen Findings F-190 bis F-198.

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 3 |
| LOW | 6 |
| INFO | 0 |

Von F-176 bis F-189 sind zwölf behoben und zwei teilweise (F-181, F-184).

**Finding-Klassen dieses Laufs:** Regel ohne Feld (F-195, nach F-186 erneut) · Missverständliche Aussage (F-196, nach
F-187 und F-188 erneut) · Grenze nicht benannt (F-198, nach F-189 erneut) · übrige je einmal

## Verdikt

**Merge-blockierend:** ja, wegen F-190 bis F-192. Das HIGH-Finding F-176 ist behoben, und die Regeln zu `restoreMark`
und zur Erkennung einer gewirkten Freigabe tragen. F-190 und F-191 folgen aus der Übergabe durch den Betreiber.

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
