# Review-Report: Stilllegung mit Rest und Abgleich mit open-iam 49fccfb8a — 2026-12-23

**Review-Art:** Plan — Prüfung der Änderungen an Spezifikation und Architektur gegen den Vertrag von open-iam, das
Lastenheft, die Hard Rules und die übrigen Stellen der Spezifikation.

**Gegenstand** (uncommittet, Zweig `blf-abgleich-49fccfb8a`, Basis `a49abe4`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `0e7956f3a5aa89a064070d3e9032be0a2f48b328c2edb34fdf553efb43e0cc2d` |
| `spec/architecture.md` | `991ef3364416853eeac1559260a928b152c48342ba862c967a7a54a6879e4af3` |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Externer Vertrag open-iam `49fccfb8a` und der Unterschied zu `494ad8051`: `open-iam:SPEC-674` Nr. 3,
  `open-iam:SPEC-675` Nr. 3, Nr. 5 und Nr. 7, `open-iam:SPEC-677` Nr. 1 bis 3, 5 und 7, `open-iam:SPEC-679` Nr. 1 bis 4,
  `open-iam:SPEC-681` und die Vertragsfälle `PRV-CT-177`, `PRV-CT-179`, `PRV-CT-202` und `PRV-CT-203`
- `spec/lastenheft.md`, `AGENTS.md`, die Reports zum Abgleich mit `494ad8051`
- Die festen Entscheidungen des Auftraggebers gelten. Wo der Text ihnen widerspricht, steht es am Finding.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Durchgespielte Abläufe

| Ablauf | Ergebnis |
|---|---|
| Adapter gesperrt, zwei zulässige Personen, kein ungeklärter Aufruf | Geht auf |
| Adapter kehrt zurück, bevor die zweite Person bestätigt | Wird abgewiesen; danach stehen die Entzüge: F-335 |
| Adapter kehrt nach der Stilllegung zurück | Bindung bleibt `RETIRED`: geht auf |
| Rest ändert sich in der BLF zwischen beiden Bestätigungen | Anderer `digest`, die erste ist `VOID`: geht auf |
| Rest ändert sich nur in PAM, es gibt zwei zulässige Personen | Hängt an der Reihenfolge: F-339 |
| Erste Person verliert die Berechtigung oder wird begünstigt | PAM verlangt zwei andere zulässige: geht auf |
| Absturz zwischen Festhalten und Aufruf | Wiederholung mit derselben `commandId`: geht auf; Rest nach der Stilllegung: F-344 |
| Zwei Personen mit verschiedenem `lateEffectsExcluded` | Der spätere Aufruf ersetzt den früheren, nichts wirkt: geht auf |
| Restore zwischen beiden Bestätigungen | Andere `restoreId`, die erste entfällt auch in der BLF: geht auf |
| Restore auf einen Stand vor der Stilllegung | Bindung und Aufträge bestehen wieder; der Abgleich nennt den Fall nicht: F-345 |
| Alter Aufruf wirkt, nachdem zwei Personen das Fehlen festgestellt haben | Zugang besteht unbemerkt: F-334 |
| Aufruf ohne Frist bei brauchbarem Adapter | Kein Ausweg nach dem Wortlaut: F-336 |
| Bindung ohne BLF-Anteil mit offenem Rest | Eine Person genügt: F-338 |
| Offene Vorgänge des Wegs `PAM` | Exposition bleibt; der Bereich wird trotzdem frei: F-341 |
| Verbotener Inhalt an fremder Ressource während der Übernahme | Entzug mit dem Abschluss, sonst Eskalation: geht auf |
| Verbotener Inhalt an eigener Ressource | Eigener Entzug neben der Übernahme: geht auf; steht er in `QUARANTINED`: F-347 |
| `WITHDRAWN` während dieses Entzugs | Übernahme endet, neue Sollversion, Entzug beginnt neu: geht auf |
| Auftrag mit `adoption` ohne Antrag in `EXECUTING` | Abgewiesen, `refusedAt` bleibt leer: geht auf |
| Listenfeld in einer Übernahme | Zwischenwert ist nicht gedeckt: F-340 |

## Findings — HIGH

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-334 | HIGH | Nach der Stilllegung endet die Exposition mit „Fehlen im Ziel feststellen“, auch wenn ein alter Aufruf noch wirken kann. Fall: Das Hinzufügen eines Mitglieds blieb ohne Antwort, der Grant endete, die Bindung ist mit Rest stillgelegt. Zwei Personen sehen im Ziel, dass das Mitglied fehlt; das stimmt in diesem Moment. PAM beendet die Exposition. Danach wirkt der alte Aufruf, und der Zugang besteht. Niemand liest diese Bindung mehr, PAM bemerkt es nicht. Vor der Stilllegung fängt das ein späteres Lesen der BLF auf. Für `confirmAbsence` schließt PAM einen offenen Aufruf aus, für `EXPOSURE_END` nicht. | `LH-FA-10`; `open-iam:SPEC-677` Nr. 3; `open-iam:SPEC-675` Nr. 7 f) (4) | `spec/specification.md` · „erst, wenn der Betreiber den Zugang im Ziel entfernt hat und“ (Z. 943) | Ergänzen: Ist an der Ressource ein Aufruf ungeklärt, zählt eine Feststellung erst, wenn sie nach dem Ende seiner Frist oder nach der Feststellung `lateEffectsExcluded` getroffen ist. Dasselbe in `SPEC-039` bei `EXPOSURE_END` | Exposition endet vor der letzten möglichen Wirkung |

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-335 | MEDIUM | Der Ablauf sperrt die Bindung, bevor PAM den Rest liest, und sagt nicht, was nach einem Abbruch gilt. Fall: Bindung gesperrt, erste Person hat bestätigt, dann wird die Adaptersperre aufgehoben. Die Stilllegung ist jetzt `BINDING_IN_USE`. Die Entzüge laufen aber auch nicht: Die eigene Sperre hält sie mit `BINDING_NOT_ACTIVE` an, bis ein neuer Freigabeantrag durch ist. „Nach dem Aufheben laufen wartende Aufträge von selbst weiter“ stimmt hier nicht. Zugänge bleiben länger bestehen als nötig. | `LH-FA-10`; `open-iam:SPEC-675` Nr. 5 a); `open-iam:SPEC-677` Nr. 2 a) 2. | `spec/specification.md` · „Eine berechtigte Person sperrt die Bindung mit `blockBinding`.“ (Z. 928) | Den Rest schon vor der Sperre lesen und nur sperren, wenn die Stilllegung danach möglich ist. Einen Absatz „Abbruch“: Kehrt der Adapter vorher zurück, folgt sofort „Rückweg einer gesperrten Bindung“, bis dahin sind die Entzüge eskalierte Exposition. Den Satz unter „Nach dem Aufheben“ entsprechend einschränken | Abbruchweg fehlt |
| F-336 | MEDIUM | PAM lässt den Weg nur zu, wenn der Adapter gesperrt, nicht freigegeben oder nicht eingebunden ist. Der Vertrag lässt ihn auch zu, wenn der Adapter aus anderem Grund nicht arbeiten kann und wenn der Entzug in `QUARANTINED` steht oder hinter einem Aufruf ohne Nachweis sicherer Fortsetzung wartet. Fall: Beim Neuaufbau mit arbeitendem Adapter blieb ein Aufruf ohne Antwort, und sein Ziel nennt keine Frist. `retireBinding` bleibt auf Dauer `BINDING_IN_USE`, Verwerfen klärt den Aufruf nicht, und „Mit Rest stilllegen“ gilt nach dem Wortlaut nicht. Ebenso bei einem Adapter, der sich nicht erzeugen lässt, bei fehlendem Nachweis und bei einer alten Bindung, die nach einem trotz Rest zugelassenen Austausch unter der Versionssperre steht. „Neuaufbau“, Schritt 3, und „Austausch der Komposition“ verweisen nicht auf den neuen Weg. | `open-iam:SPEC-675` Nr. 7 f) (2) | `spec/specification.md` · „**Mit Rest stilllegen:** Eine Bindung, deren gesperrter, nicht mehr freigegebener“ (Z. 922) | Die Voraussetzung wie im Vertrag fassen: kein ausstehender Entzug ist mehr ausführbar. Aus beiden Stellen dorthin verweisen. Dann auch: An einer dafür gesperrten Bindung nimmt PAM nichts mit `RESUME` wieder auf, sonst verlässt ein Auftrag `QUARANTINED`, gilt wieder als ausführbar und wartet wegen der Sperre ohne Ende | Voraussetzung enger als der Vertrag |
| F-337 | MEDIUM | Nr. 1 beendet alle Grants, Grundbedarfe und Schutzmaßnahmen, bevor die erste Person bestätigt. Wer das auslöst, steht nicht da. Fall: Eine Schutzmaßnahme verbietet einer Person ein Recht. Eine einzelne Person beginnt die Stilllegung, die Maßnahme endet. Die zweite Bestätigung bleibt aus, der Adapter kehrt zurück, die Bindung wird wieder freigegeben. Das Verbot fehlt jetzt, und ein neuer Grant kann das Recht zurückgeben. Der Vertrag verlangt das Ende der Schutzmaßnahmen vor `abandonBinding`; vermeiden lässt es sich nicht, aber festhalten. **Entscheidung des Auftraggebers:** Wer darf die Stilllegung beginnen, und genügt dafür eine Person? | `LH-FA-10`; `open-iam:SPEC-675` Nr. 7 f) (2) | `spec/specification.md` · „PAM beendet jeden Grant, jeden Grundbedarf und jede Schutzmaßnahme der Bindung“ (Z. 927) | Auslösende Person und Berechtigung nennen. PAM hält die beendeten Schutzmaßnahmen fest und setzt sie bei einem Abbruch wieder ein, bevor die Bindung freigegeben wird | Schutz endet vor der Entscheidung |
| F-338 | MEDIUM | Fest entschieden ist: Mit offenem Rest legen zwei Personen still, keine begünstigt. Bei einer Bindung ohne BLF-Anteil weist PAM die offenen Vorgänge „der Person“ aus, also einer, und schließt Begünstigte nicht aus. Fall: Die Person, deren altes Passwort noch gilt, legt die Bindung allein still; ihr Zugang bleibt. Ähnlich beim Neuaufbau: Eine Person verwirft einen Entzug in `QUARANTINED` und legt danach allein still. In beiden Fällen bleibt die Exposition eskaliert. **Entscheidung des Auftraggebers:** Gilt die Regel auch für diese beiden Wege? | Entscheidung des Auftraggebers; `LH-FA-10` | `spec/specification.md` · „ihre offenen Vorgänge weist PAM der Person vor der Stilllegung aus“ (Z. 918) und „Einen verworfenen zeigt PAM der Person vorher an“ (Z. 967) | Für die Bindung ohne BLF-Anteil zwei Bestätigungen nach `SPEC-041` verlangen, ohne `digest` und mit `retireBinding` statt `abandonBinding`. Zum verworfenen Rest die Entscheidung im Text nennen | Zwei-Personen-Regel mit Nebenweg |
| F-339 | MEDIUM | Zählt die erste Bestätigung nur in PAM nicht mehr, führt eine Reihenfolge in eine Abweisung. Fall: P1 hat bestätigt, die BLF nennt P1. Ein Vorgang des Wegs `PAM` endet; `exposures` ist anders, der `digest` gleich. P2 bestätigt neu, PAM hält das nur bei sich fest. P1 bestätigt als zweite, PAM ruft unter P1 auf, und die BLF antwortet `FOUR_EYES_VIOLATION`, weil P1 dort schon die erste ist. Beide Bestätigungen sind gültig, trotzdem wirkt nichts. Mit P1 zuerst geht es auf; der Text sagt das nicht. | `open-iam:SPEC-675` Nr. 7 f) (2) und (3) | `spec/specification.md` · „fest und ruft die BLF erst mit der einer anderen zulässigen Person auf“ (Z. 1553) | Ergänzen: Ist die Person, die die BLF nennt, selbst eine der beiden, ruft PAM unter der Identität der anderen auf. `SPEC-039` hat dieselbe Lücke | Zustand in zwei Systemen läuft auseinander |
| F-340 | MEDIUM | Ein Feld zu schreiben deckt die Freigabe nur bei genau dem gezeigten Wert. Bei einem Feld, dessen Einträge aus mehreren Bedarfen stammen (`UNION`), setzt die BLF andere Werte: im einschränkenden Auftrag den vorhandenen Stand ohne das Entfallende, noch ohne das Neue. Fall: Vorhanden ist `a`, verlangt `b`. Der erste Auftrag setzt eine leere Liste; gezeigt war „von `a` auf `b`“. PAM weist ab, und die Übernahme kommt nie zustande. Fügt jemand während der Übernahme den Eintrag `y` hinzu und folgt ein weiterer Auftrag für das Feld, enthält dessen Wert auch `y`; PAM setzt `refusedAt`, und die Übernahme scheitert, obwohl der Text zusagt, dass so ein Inhalt sie nicht aufhält. | `open-iam:SPEC-677` Nr. 7 b); `open-iam:SPEC-675` Nr. 5 c) (2), d) (4) | `spec/specification.md` · „ein Feld zu schreiben, wenn sie die Änderung auf diesen Wert ausweist oder ihn als bleibend zeigte“ (Z. 530) | Für solche Felder je Eintrag prüfen, wie bei Mitgliedern: Jeder hinzukommende gehört zum gezeigten Zielwert, jeder entfallende ist als entfallend oder geschuldet ausgewiesen, jeder andere bleibt unberührt. `SPEC-037` nennt dafür die bleibenden Einträge | Zwischenwert nicht gedeckt |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-341 | LOW | Die BLF kennt nur ihre eigenen Aufrufe. Ist allein ein Vorgang des Wegs `PAM` ungeklärt, gibt sie den Bereich sofort frei. Fall: Eine Rotation blieb ohne Antwort. Die neue Bindung setzt ein Passwort, danach wirkt die alte Rotation und überschreibt es. Heute tritt das nicht ein, weil die Verträge dieses Wegs fehlen und keine solche Bindung freigebbar ist. | `LH-FA-07`; `open-iam:SPEC-675` Nr. 7 f) (4) | `spec/specification.md` · „Ohne ungeklärten Aufruf ist er sofort frei“ (Z. 945) | PAM gibt im selben Bereich keine Bindung frei, solange ein ungeklärter Vorgang des Wegs `PAM` noch wirken kann; `lateEffectsExcluded` umfasst auch ihn | Aufruf außerhalb der BLF übersehen |
| F-342 | LOW | PAM soll vor der Bestätigung den Zeitpunkt zeigen, bis zu dem der Bereich belegt bleibt. `areaHeld` und `areaUntil` beschreiben nach dem Vertrag den belegten Bereich nach der Stilllegung; vorher nennt er die Zahl der Aufrufe und der Aufrufe ohne Frist (`unboundedCalls`). Außerdem steht nur indirekt da, dass der Bereich ohne Frist auf Dauer belegt bleibt. | `open-iam:SPEC-675` Nr. 7 f) (1) und (4) | `spec/specification.md` · „und dem Zeitpunkt, bis zu dem der Bereich belegt bleibt“ (Z. 931) | Vorher die ungeklärten Aufrufe zeigen und wie viele davon keine Frist haben, den Zeitpunkt erst nach der Stilllegung. In Nr. 5: „Fehlt eine Frist, bleibt er belegt, bis zwei Personen …“ | Angabe steht nicht zur Verfügung |
| F-343 | LOW | Offene Abweichungen (`DriftRecord`) kommen im Ablauf nicht vor. Ein Eintrag endet mit `inSync` oder wenn die BLF die Ressource nicht mehr führt. Nach der Stilllegung liest niemand mehr, an jeder dabei offenen Ressource bleibt `inSync` falsch, und die BLF führt die Ressource meist weiter. Fall: Ein fremdes Mitglied war gemeldet; der Betreiber entfernt es. Der Eintrag bleibt trotzdem eskaliert. Auch der gezeigte Rest nennt solche Inhalte nicht. | `open-iam:SPEC-675` Nr. 7 f) (3); `SPEC-030` | `spec/specification.md` · „Der Eintrag endet, wenn die BLF für die Ressource nach“ (Z. 739) | Unbekannte Expositionen im Rest mit anzeigen. Nach der Stilllegung endet ein Eintrag mit „Fehlen im Ziel feststellen“ | Eintrag ohne Ende |
| F-344 | LOW | Für einen Abbruch nennt `SPEC-041` nur den Fall, dass die BLF die Bindung schon als `RETIRED` zeigt. Bei der späteren Feststellung `lateEffectsExcluded` ist sie das ohnehin. Fall: Die Antwort `true` geht verloren, danach verliert die zweite Person ihre Berechtigung. PAM ruft nicht erneut auf; die Bestätigung bleibt `PENDING`, obwohl der Bereich frei ist. | `open-iam:SPEC-675` Nr. 7 f) (5) | `spec/specification.md` · „Nennt die BLF sie nach einem Abbruch schon so, holt PAM es nach.“ (Z. 1555) | Ergänzen: Nach der Stilllegung entscheidet `areaHeld`. Dabei festlegen, welchen Ausgang die Bestätigung bekommt, denn der Bereich kann auch durch Zeitablauf frei geworden sein | Verlorene Antwort |
| F-345 | LOW | Der Abgleich nach einem Restore nennt Stilllegungen und Feststellungen nicht. Fall: Der Restore liegt vor der Stilllegung. Die Bindung besteht wieder, belegt ihren Bereich und führt ihre alten Aufträge. Ein Zugang entsteht dadurch nicht, aber niemand erfährt, dass die Entscheidung zu wiederholen ist. | `open-iam:SPEC-682`, `PRV-CT-203` | `spec/specification.md` · „Credential-Generationen, Sitzungen, Übernahmen und aufgegebene Zuordnungen“ (Z. 658) | Stilllegungen mit Rest und Feststellungen aufnehmen. Eine verlorene Stilllegung beginnt nach der Freigabe der Restore-Sperre neu | Aufzählung unvollständig |
| F-346 | LOW | Schritt 6 sagt allgemein, dass eine nachgewiesene Koordination die Überschneidung zulässt. Gegen einen noch belegten Bereich gilt das nur für Bindungen, die bei der Stilllegung schon freigegeben waren, und ihre Nachfolgerinnen. Auch eine solche Nachfolgerin wird abgewiesen, wenn sie dort eine Klasse hinzunimmt. Der neue Abschnitt nennt nur die neue Bindung. | `open-iam:SPEC-675` Nr. 7 f) (4); `open-iam:SPEC-679` Nr. 3 | `spec/specification.md` · „Eine Überschneidung ohne nachgewiesene Koordination ist“ (Z. 223) | In Schritt 6 auf „Mit Rest stilllegen“, Nr. 5, verweisen und dort die Ausnahme für schon freigegebene Bindungen nennen | Ausnahme nur an einer Stelle |
| F-347 | LOW | PAM nimmt einen Entzug in `QUARANTINED` von selbst wieder auf, „außer bei einer Übernahme“. Der neue Entzug eines verbotenen Inhalts läuft neben einer Übernahme und gehört nicht zu ihr. Liest jemand die Ausnahme weit, bleibt er stehen, das verbotene Recht besteht fort, und die Erweiterung der Übernahme wartet auf ihn. | `open-iam:SPEC-675` Nr. 5 d) (4) | `spec/specification.md` · „ihn, außer bei einer Übernahme, unter seiner technischen Identität über `RESUME` wieder auf“ (Z. 388) | „außer einem Auftrag mit `adoption`, solange seine Übernahme offen ist“ | Ausnahme mehrdeutig |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-348 | INFO | `SPEC-041` nennt keinen Code für die Abweisung einer begünstigten Person; „Fehlen im Ziel feststellen“ nutzt dafür `FOUR_EYES_VIOLATION`, „Verlorene Kennung“ `ACCESS_DENIED`. Ebenso fehlt, dass dieselbe Person ihren Wert von `lateEffectsExcluded` ändern darf; der Vertrag behandelt das als neue erste Bestätigung, nicht als Verstoß. | `open-iam:SPEC-675` Nr. 7 f) (5) | `spec/specification.md` · „Dieselbe Person auf beiden Seiten ist `FOUR_EYES_VIOLATION` nach `SPEC-034`“ (Z. 1548) | Code nicht genannt |
| F-349 | INFO | Der Punkt „Kein anderer Weg“ regelt in einem Absatz von fast 40 Zeilen Zugehörigkeit, Deckung, weitere Aufträge, von Hand hinzugefügte Inhalte, Schutzmaßnahmen und `ReleaseCheck`. Mehrere Unterpunkte machten ihn leichter prüfbar; der Inhalt bliebe gleich. | Maintainability | `spec/specification.md` · „**Kein anderer Weg:** PAM bietet `adopt` nur so an“ (Z. 520) | Zu langer Absatz |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Feste Entscheidungen | Eingehalten, außer dem Nebenweg in F-338 |
| `adoption` und `OrderStore` | Unverändert mitgeführt, Vergleich mit der Freigabe allein bei wahr; stimmt mit dem Vertrag |
| `ReleaseCheck` | Er erhält Ressource und Sollversion, keinen Auftrag; die beschriebene Folge von `WITHDRAWN` stimmt |
| `DriftHandler` | `REPORT_ONLY` während der Übernahme stimmt mit dem Vertrag |
| Wiederherstellen eines bleibenden Feldwerts | Gedeckt und in `SPEC-037` festgehalten; geheime Felder sind ausgenommen. Rest: F-340 |
| Verwerfen, Letzter Bedarf, Verlorene Kennung, Nachfolge | Kein Widerspruch zur Stilllegung mit Rest |
| §4 | Kein neuer eigener Code nötig; `BINDING_IN_USE` und `BINDING_OVERLAP` gehören der BLF |
| §6 | Beide entfallenen offenen Punkte sind durch den Vertrag geregelt; kein Verweis auf sie blieb stehen |
| Übrige Vertragsänderungen | Die Art einer Anlage und die Zeile in `ResourceView` verlangen keine Änderung in PAM; Prozesse und Validierungen betreffen PAM nicht |
| `spec/architecture.md` | Ohne Befund: kein Zeitbezug, kein Verweis auf ADR oder Planung, stimmt mit der Spezifikation |
| `spec/lastenheft.md` | Unverändert; die Spezifikation erweitert es nicht |
| `make gates` | Grün am geprüften Stand |

## Nicht geprüft

- Die Umsetzung in der BLF; laut §6 steht sie aus.
- Teile des Vertrags zu Prozessen und Validierungen.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 1 |
| MEDIUM | 6 |
| LOW | 7 |
| INFO | 2 |

## Verdikt

Nicht bereit zum Commit. F-334 lässt einen Zugang unbemerkt bestehen und ist vorher zu beheben, ebenso F-335, F-336,
F-339 und F-340. F-337 und F-338 brauchen eine Entscheidung des Auftraggebers. Die LOW-Findings sind kleine Ergänzungen.
