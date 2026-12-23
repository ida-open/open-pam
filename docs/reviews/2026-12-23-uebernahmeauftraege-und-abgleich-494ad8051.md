# Review-Report: Übernahmeaufträge und Abgleich mit open-iam 494ad8051 — 2026-12-23

**Review-Art:** Plan — Prüfung der Änderungen an Spezifikation und Architektur gegen den Vertrag von open-iam, das
Lastenheft, die Hard Rules und die übrigen Stellen der Spezifikation.

**Gegenstand** (uncommittet, Zweig `blf-abgleich-494ad8051`, Basis `7ac4868`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `6cf88364f0d2f04f976d11321d776d530e825fdb7090752231b886b1d0246262` |
| `spec/architecture.md` | `17e247294ecaf68fab078b14534673b29cfaa348e7cdf0fe840acaff368889d2` |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Externer Vertrag open-iam `494ad8051` und der Unterschied zu `92d9e7616`: `open-iam:SPEC-674` bis `open-iam:SPEC-682`,
  dazu die dortigen Entscheidungen zu Löschfreigabe, verlorener Kennung und Übernahmeaufträgen
- Auskunft von open-iam zum Wiederhinzufügen eines bleibenden Mitglieds, laut Auftrag bestätigt; der klarstellende Satz
  liegt dort noch nicht vor
- `spec/lastenheft.md`, `AGENTS.md`, Report `2026-12-23-zulassung-und-abgleich-92d9e7616-bestaetigung`
- Die festen Entscheidungen des Auftraggebers gelten und sind nicht Gegenstand der Prüfung.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-296 | ersetzt | Der ergänzte Satz ist nicht mehr da. An seiner Stelle steht: PAM zeigt jeden offenen Auftrag mit seinem Grund. Das trägt, weil die BLF beim Scheitern jetzt alle beendet. Rest zum gesperrten Adapter: F-312 |
| F-297 | ersetzt | Der ergänzte Satz ist nicht mehr da. `WRITE_LOCKED` ohne angenommenen Auftrag macht den Antrag hinfällig; ein Zustand ohne Ende bleibt nicht. Neue Nebenwirkung: F-307 |
| F-299 | erledigt | `ADOPTED_INCOMPLETE` ist entfallen; kein Rest davon in `spec/` |

## Durchgespielte Abläufe

| Ablauf | Ergebnis |
|---|---|
| Entzug und Erweiterung, beide gelingen | Geht auf |
| Abweisung schon bei der Aufnahme | Kein Auftrag, die alten bleiben, Antrag `STALE`: geht auf |
| Abweisung eines weiteren Auftrags | `refusedAt`, der lesende steht in `QUARANTINED`, Verwerfen beendet alles: geht auf |
| Verwerfen nach dem Entzug | Entzug bleibt, fremde Ressource bleibt fremd: geht auf; der Rest ist unscharf beschrieben (F-311) |
| Fremde Ressource mit altem wartendem Auftrag derselben Sollversion | Hängt davon ab, welche Aufträge zum Antrag zählen: F-304 |
| Aktivieren oder Deaktivieren in der Übernahme | Nach dem Wortlaut nicht gedeckt: F-303 |
| Bleibendes Mitglied von Hand entfernt | Bis zu zweimal wieder hinzugefügt, dann `QUARANTINED`: geht auf; Zählweise F-309 |
| Fremdes Mitglied von Hand hinzugefügt | Nicht entfernt; wie es weitergeht, fehlt: F-310 |
| Unbekannter Ausgang, danach Scheitern | Antrag endet, die Ressource bleibt gesperrt, bis die BLF den Ausgang durch Lesen klärt: F-311 |
| Neue Sollversion | Beendet alle Aufträge der Übernahme, auch in `HELD` und `QUARANTINED`: geht auf |
| Erneute Übernahme einer eigenen Ressource, letzter Bedarf entfällt dabei | Löschfreigabe bleibt nach dem Wortlaut aus: F-302 |
| Restore während der Übernahme | Antrag `STALE`, `ReleaseCheck` gibt nichts mehr frei: geht auf |
| Restore mit alter Löschfreigabe | Einer der beiden Auswege hält nicht: F-306 |
| Verlorene Kennung, Objekt zugleich umbenannt | Zugang kann fortbestehen: F-305 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-302 | MEDIUM | PAM erteilt die Löschfreigabe nur wieder, „wenn nach ihrem Ende der letzte Bedarf entfallen ist“. Fall: PAM übernimmt nach einer Ablösung eine eigene Ressource mit `onLastDemand = REMOVE` erneut. Währenddessen endet der letzte Grant. Das ist eine neue Sollversion und beendet die Übernahme; läuft gerade ein Auftrag, erst danach. Der Bedarf ist also **vor** dem Ende entfallen. Nach dem Wortlaut kommt nie eine Freigabe, und das Konto bleibt aktiv. Einige Sätze vorher steht das Gegenteil: PAM wiederholt sie, solange die Behandlung aussteht. | `open-iam:SPEC-675` Nr. 2 c), Nr. 5 d) (6); `LH-FA-10` | `spec/specification.md` · „PAM erteilt sie erst wieder, wenn nach ihrem Ende der letzte Bedarf entfallen ist“ (Z. 465) | „Nach ihrem Ende erteilt PAM sie wie sonst, sobald kein Bedarf mehr besteht, auch wenn der letzte schon während der Übernahme entfallen ist.“ | Zeitliche Bedingung schließt den Regelfall aus |
| F-303 | MEDIUM | Die Regel, welche Operation die Freigabe deckt, nennt Mitglieder und Felder, aber weder Aktivieren noch Deaktivieren. Die Vorschau zeigt beides (`activeChange`). Fall: Eine Schutzmaßnahme verlangt, ein fremdes Konto zu deaktivieren. Beide Personen haben das gesehen und freigegeben. Der `OrderStore` findet für `DISABLE` keine Deckung und weist ab; die Übernahme kommt nie zustande, und die Sperre erreicht das Konto nicht. Offen ist auch, was gilt, wenn jemand ein **unverändert gezeigtes** Feld von Hand ändert: Bei Mitgliedern ist „bleibt“ gedeckt, bei Feldern nicht. | `open-iam:SPEC-675` Nr. 5 c) (2); `SPEC-037` | `spec/specification.md` · „Ein Mitglied hinzuzufügen deckt sie“ (Z. 512) | Ergänzen: „zu aktivieren oder zu deaktivieren, wenn `activeChange` oder ein geschuldeter Entzug es ausweist“. Zum unveränderten Feld einen Satz: PAM weist ab, eine neue Vorschau ist nötig, oder es wird nach der Übernahme eine Abweichung | Aufzählung unvollständig |
| F-304 | MEDIUM | Der Text sagt nicht, wodurch ein Auftrag zu einem Antrag gehört; er nennt nur dessen Sollversion. Die Übernahme nutzt die aktuelle Sollversion, und die kann ein alter wartender Auftrag ebenfalls tragen. Fall: An einem fremden Konto steht ein Auftrag mit Sollversion 7 in `QUARANTINED`, der Antrag nennt auch 7. Mit der Aufnahme verwirft die BLF den alten. Zählt PAM ihn über die Sollversion mit, ist „einer seiner Aufträge verworfen“, `ReleaseCheck` antwortet `WITHDRAWN`, und die Übernahme scheitert sofort, bei jedem neuen Versuch wieder. Umgekehrt muss der `OrderStore` in `EXECUTING` die Aufträge einer neuen Sollversion annehmen, auch die neu abgeleiteten beim Scheitern; „nur Aufträge zu dessen Sollversion“ lässt sich als Abweisung lesen. | `open-iam:SPEC-675` Nr. 5 c) (2), d) (2) und (6) | `spec/specification.md` · „Sein `OrderStore` nimmt zu einem Antrag nur Aufträge zu dessen Sollversion an“ (Z. 510) | Ergänzen: „Zum Antrag gehören allein die Aufträge, die PAM während eines Aufrufs von `adopt` oder danach als dessen weitere angenommen hat; PAM hält den Bezug in derselben Transaktion fest. Ein früherer Auftrag und einer mit anderer Sollversion gehören nicht dazu und folgen den gewöhnlichen Regeln.“ | Zuordnung nicht festgelegt |
| F-305 | MEDIUM | „Im Ziel entfernen“ nennt nur das Objekt am bisherigen Platz. Fall: Jemand benennt das verwaltete Konto um und legt am alten Namen ein leeres an. Die BLF zeigt `identityUnproven`, nach einem Bestandslauf auch `previousFoundElsewhere`, und weist die Anzeige ab. Der Betreiber löscht das Objekt am alten Namen. Das nächste Lesen zeigt dort nichts, der Entzug gilt als erfüllt, und PAM beendet die Exposition. Das umbenannte Konto behält seinen Zugang. „Ersetzte Ressource“ verlangt für denselben Fall, das umbenannte zuerst zu löschen oder zu übernehmen. | `open-iam:SPEC-675` Nr. 4 e) und f), Nr. 6; `LH-FA-10` | `spec/specification.md` · „Der Betreiber löscht das Objekt im Ziel; das nächste Lesen zeigt sein Fehlen“ (Z. 590) | Ergänzen: „Vorher stellt eine Person nach einem vollständigen Bestandslauf fest, dass das bisherige Objekt nicht unter anderem Namen besteht. Zeigt die BLF `previousFoundElsewhere`, wird auch dieses gelöscht; bis dahin bleibt der Zugriff verbleibende Exposition.“ | Fortbestand unter anderem Namen |
| F-306 | MEDIUM | Nach einem Restore soll PAM eine nicht mehr geltende Löschfreigabe „mit `KEEP`“ beenden „oder“ den Auftrag verwerfen. Das Verwerfen allein hält nicht: Es beendet die Freigabe, aber nicht die ausstehende Behandlung. PAM erteilt die Freigabe dann nach „Letzter Bedarf“ selbst neu, und das Konto wird doch gelöscht. „Wiederaufnahme von Entzügen“ verlangt deshalb immer zuerst `KEEP`. Außerdem ist nur ein Auftrag in `QUARANTINED` verwerfbar, und bei einem Bedarf, der Abwesenheit verlangt, weist die BLF `KEEP` ab. Zweiter Mangel: Der Einschub trennt „Den Zugang der betroffenen Ressource“ von der verloren gegangenen Übernahme, auf die sich der Satz bezieht. Er liest sich jetzt, als gelte er für die Löschfreigabe. | `open-iam:SPEC-675` Nr. 2 c) (2) und (5); `open-iam:SPEC-677` Nr. 5 | `spec/specification.md` · „mit `KEEP` oder verwirft den Auftrag“ (Z. 623) | „… sonst beendet PAM sie unter ihrer Identität mit `KEEP`; einen Auftrag in `QUARANTINED` verwirft es danach. Verlangt ein Bedarf die Abwesenheit, entfällt zuerst dieser. PAM erteilt sie danach nicht von selbst neu.“ Den Einschub hinter „… entfernt ihn der Betreiber im Ziel“ setzen | Ausweg hält nicht |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-307 | LOW | Jedes `WRITE_LOCKED` ohne angenommenen Auftrag macht den Antrag hinfällig, auch ein vorübergehendes. Fall: PAM nimmt einen alten Entzug an der fremden Ressource nach jeder Lesung selbst mit `RESUME` wieder auf. Läuft er gerade beim Aufruf von `adopt`, müssen zwei Personen von vorn beginnen. | `open-iam:SPEC-675` Nr. 5 d) (2) | `spec/specification.md` · „Weist die BLF den Aufruf ab, auch mit `WRITE_LOCKED`“ (Z. 541) | Solange nur ein anderer Auftrag läuft, wartet PAM und ruft erneut auf; der Antrag wird erst hinfällig, wenn sein Inhalt nicht mehr stimmt. Während eines Antrags in `EXECUTING` kein `RESUME` an dieser Ressource | Unnötiger Neubeginn |
| F-308 | LOW | „trägt jeden geschuldeten“ gilt nach dem Vertrag nicht ausnahmslos. Ausgenommen sind ein Löschen oder Deaktivieren, das eine Löschfreigabe verlangt, und ein Entzug, den die BLF ohne Vollständigkeitsbeleg zurückhält. Fall: Kurz nach dem Start fehlt der Beleg. Beide Personen sehen den Entzug in der Vorschau, die Übernahme gelingt, und er ist trotzdem nicht ausgeführt. | `open-iam:SPEC-675` Nr. 5 d) (2) | `spec/specification.md` · „Kein Entzug geht dabei verloren“ (Z. 485) | Beide Ausnahmen nennen; ein zurückgehaltener Entzug bleibt verbleibende Exposition und steht so in der Vorschau | Ausnahme fehlt |
| F-309 | LOW | „denselben Inhalt zum dritten Mal“ sagt nicht, dass die Aufträge vom Beginn nicht zählen. Fall: Ein Mitglied wird entfernt und taucht zweimal wieder auf. Wer den ersten Entzug mitzählt, erwartet nach dem zweiten Auftauchen keinen Auftrag mehr; nach dem Vertrag entsteht noch einer. | `open-iam:SPEC-675` Nr. 5 d) (4) | `spec/specification.md` · „zum dritten Mal, legt die BLF keinen mehr an“ (Z. 520) | „Höchstens zwei weitere Aufträge mit demselben Inhalt; die vom Beginn der Übernahme zählen nicht mit.“ | Zählweise unklar |
| F-310 | LOW | Für ein von Hand hinzugefügtes Mitglied steht nur, dass seine Entfernung „eine neue“ Freigabe verlangt. Die Übernahme kann aber trotzdem gelingen, weil es keine Wirkung der Freigabe ist. Danach ist es eine gewöhnliche Abweichung, die auch `removeSurplus` oder eine Person allein entfernen darf. Der Satz widerspricht dem, wenn man ihn ohne zeitliche Grenze liest. | `open-iam:SPEC-675` Nr. 5 d) (5); `SPEC-030` | `spec/specification.md` · „deckt die Freigabe nicht; seine Entfernung verlangt eine neue“ (Z. 521) | „Es hindert den Abschluss nicht. Nach der Übernahme gilt es als Abweichung; bis dahin entfernt es nur eine neue Übernahme.“ | Grenze der Regel fehlt |
| F-311 | LOW | „Nach dem Scheitern“ lässt zwei Reste offen. (1) Was allein wegen der Freigabe entfallen sollte, etwa ein nie von PAM verlangtes Mitglied, ist danach nicht mehr zu entfernen; der Text spricht nur von neu abgeleiteten Entzügen. (2) Der Antrag ist jetzt auch mit einem Aufruf unbekannten Ausgangs `FAILED`. Als Exposition führt PAM aber nur „das Geschriebene“. Wirkt ein Hinzufügen erst nach dem Scheitern, fehlt es dort. | `open-iam:SPEC-675` Nr. 5 d) (6) | `spec/specification.md` · „**Nach dem Scheitern** bleibt ein ausgeführter Entzug bestehen“ (Z. 536); „führt PAM das Geschriebene“ (Z. 596) | (1) Satz ergänzen: Es bleibt an einer fremden Ressource unverändert und wird an einer eigenen zur Abweichung. (2) „das Geschriebene und jeden Aufruf mit unbekanntem Ausgang“ | Rest nicht genannt |
| F-312 | LOW | „Ist der Adapter nicht zugelassen oder nicht eingebunden, gilt §6“ führt ins Leere: Die Zeile dort nennt nur die Stilllegung einer Bindung. Für die Übernahme stimmt sie auch nicht ganz, denn eine neue Sollversion beendet deren wartende Aufträge ohne den Adapter. | `open-iam:SPEC-675` Nr. 5 d) (6) | `spec/specification.md` · „gilt §6“ (Z. 535) | „… warten die Aufträge, bis er wieder zugelassen ist oder eine neue Sollversion die Übernahme beendet; verwerfen lassen sie sich nicht (§6).“ | Verweis ohne Inhalt |
| F-313 | LOW | Bei `extensionsBlocked` ist nicht festgelegt, was `addedMembers`, `fieldChanges` und `activeChange` enthalten: alles Verlangte oder nur, was die Übernahme jetzt tut. „Bleibt“ ist definiert als Zielmenge ohne `addedMembers`. Lässt PAM die aufgeschobenen Mitglieder dort weg, zeigt es sie beiden Personen als schon vorhanden. | `SPEC-037`; `open-iam:SPEC-676` Nr. 3 | `spec/specification.md` · „`extensionsBlocked` sagt, dass die Übernahme allein Entzüge“ (Z. 1482) | Festlegen: Die Felder nennen weiter alle Unterschiede; PAM zeigt die erweiternden als „folgt nach dem Ende der Sperre“ | Bedeutung eines Felds offen |
| F-314 | LOW | Die Vorschau zeigt, ob ein Bedarf die Abwesenheit verlangt, aber nicht, was daraus folgt. Nach dem Vertrag braucht sein Löschen nach der Übernahme eine neue Freigabe. PAM erteilt sie nur nach dem letzten Bedarf und ohne Bedarfe zu nennen; für diesen Fall gibt es keinen Weg. Fall: Die Schutzmaßnahme bleibt dauerhaft `PROTECTIVE_MEASURE_BLOCKED`. | `open-iam:SPEC-675` Nr. 2 c) (1), Nr. 5 d) | `spec/specification.md` · „und ob ein Bedarf die Abwesenheit der Ressource verlangt“ (Z. 494) | Sagen, wer die Freigabe danach erteilt, oder dass PAM keinen Bedarf mit `ABSENT` bildet; dann entfällt auch `absenceDemanded` | Weg fehlt |
| F-315 | LOW | Der Satz zu den Berechtigungen nennt `ABSENCE_CONFIRM` und `OWNERSHIP_RELEASE` zweimal und schiebt zwei neue Regeln dazwischen; „nur ebenso“ und „niemandem“ sind kaum zuzuordnen. Der Anfang verlangt außerdem „eine eigene Berechtigung für jede `AuthorityOperation`“, während `REMOVAL_CONFIRM` niemand erhält. | Maintainability; `open-iam:SPEC-674` Nr. 3 | `spec/specification.md` · „`REMOVAL_CONFIRM` niemandem“ (Z. 55) | In Einzelsätze oder eine Liste je Operation auflösen; am Anfang „außer `REMOVAL_CONFIRM`, das PAM immer ablehnt“ | Satz überladen |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-316 | INFO | Die Schlussfolgerung zu `confirmRemoval` ist richtig. Der Vertrag bildet bei einer `coordinationRef` keinen Befund, ohne Befund ist der Aufruf `OBJECT_VERSION_CONFLICT`, und `SPEC-006` macht die Angabe zur Pflicht. Der Wunsch „Entzug durch eine, Löschen durch zwei Personen“ ist damit nicht umsetzbar, solange open-iam diese Ausnahme führt. Soll er bestehen bleiben, ist es eine Frage an open-iam und könnte in §6 stehen. | `open-iam:SPEC-675` Nr. 4 g) | `spec/specification.md` · „bietet PAM nicht an“ (Z. 592) | Vertragsgrenze |
| F-317 | INFO | Die erwartete Kennung bekommt eine Person allein angezeigt, auch eine begünstigte. Trägt sie den Wert an einem fremden Objekt ein, gilt es als eigenes, und auch Erweiterungen laufen. Das widerspricht keiner festen Entscheidung und ist im Vertrag so vorgesehen, dort mit Berechtigung und Audit. Ob Begünstigte ausgeschlossen sein sollen, entscheidet der Auftraggeber. | `open-iam:SPEC-675` Nr. 4 f) | `spec/specification.md` · „Eine Person mit der Berechtigung `IDENTITY_DISCLOSE`“ | Offene Entscheidung |
| F-318 | INFO | `ADOPTED` und `FAILED` können beide zutreffen: Die Übernahme gelingt, und vor der Auswertung durch PAM entsteht eine neue Sollversion. Ein „sonst“ vor `FAILED` stellt den Vorrang klar. | `SPEC-037` | `spec/specification.md` · „Er ist `FAILED`, wenn einer verworfen“ (Z. 1503) | Vorrang |
| F-319 | INFO | Voraussetzung 1 gilt „vor jedem Aufruf von `adopt`“, also auch vor einer Wiederholung. Dann laufen meist schon die eigenen Aufträge. „kein anderer Auftrag“ wäre genauer. Beim ungeklärten Ausgang ist PAM strenger als der Vertrag, der allein löschende, deaktivierende und dafür leerende Aufrufe nennt; das ist sicher, sperrt die Übernahme aber, solange die BLF einen Ausgang nicht klären kann. | `open-iam:SPEC-675` Nr. 5 d) | `spec/specification.md` · „An der Ressource ist keine andere Übernahme offen“ (Z. 478) | Genauigkeit |
| F-320 | INFO | Der klarstellende Satz und der Vertragsfall zum Wiederhinzufügen liegen bei open-iam noch nicht auf dem Hauptzweig. Der Text beruft sich auf Nr. 5 d) (4) am Stand `494ad8051`; dort steht die Lesart nicht ausdrücklich. Mit dem angekündigten Commit den Stand nachziehen und die Stelle erneut vergleichen. | Auskunft von open-iam | `spec/specification.md` · „wieder hinzu, das beide Personen als bleibend“ | Nachziehen |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Feste Entscheidungen | Kein Widerspruch: zwei Personen, Begünstigte geben nicht frei und stellen keine Abwesenheit fest, ein verworfener Entzug gilt nie als bestätigt, an die BLF geht die handelnde Person |
| Grenzen zum bleibenden Mitglied | Alle vier enthalten: nur bei geltendem Antrag und gleichen Ständen, Ende beim dritten Mal, kein Wiederhinzufügen unter der Erweiterungssperre, keine Entfernung nicht ausgewiesener Mitglieder |
| Ausfall der Adapterquelle | Die Ausnahme für eine schon eigene Ressource stimmt mit dem Vertrag überein |
| Personenvergleich der BLF (`SPEC-039`) | Stimmt mit dem Vertrag überein |
| §4 Fehler-Codes | Kein neuer eigener Code nötig; keine verwaisten Einträge |
| §6 Offene Punkte | Die gestrichene Zeile ist durch den Vertrag erledigt; die verbleibende gilt weiter |
| `SPEC-034`, `SPEC-036` | Kein Widerspruch zur Änderung |
| Verweise | „Übernahme …, Nr. 5“ stimmt; kein Rest von „Nr. 2 und Nr. 5“ oder `ADOPTED_INCOMPLETE` |
| Architektur | Kein Pfad zu Entscheidungen, Wellen oder Ständen; beide Änderungen passen zur Aufteilung der Komponenten |
| Übrige Änderungen im Vertrag | `openOrders` mit Grund und Zählern, Startfehler ohne `ConnectorAdmission`, Zähler nach `HELD`: kein weiterer Änderungsbedarf |

## Nicht geprüft

- Unveränderte Teile der Spezifikation, soweit keine Änderung sie berührt.
- Der noch nicht angenommene Vorschlag von open-iam zum Stilllegen mit unausführbarem Rest; laut Auftrag nicht
  übernommen.
- Die Umsetzung in der BLF; laut §6 steht sie aus.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 5 |
| LOW | 9 |
| INFO | 5 |

## Verdikt

**Aus Review-Sicht noch nicht freigebbar.** Der Abgleich trifft den Vertrag in den Hauptpunkten. F-302 bis F-306 sind
vor dem Commit zu klären: Zwei davon können Zugang bestehen lassen (F-302, F-305), zwei verhindern nach dem Wortlaut
zulässige Übernahmen (F-303, F-304), und einer löscht entgegen der Entscheidung (F-306). Alle lassen sich mit wenigen
Sätzen beheben. Danach genügt eine Prüfung der geänderten Stellen.
