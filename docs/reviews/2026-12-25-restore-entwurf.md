# Review-Report: Entwurf zu Neustart und Restore — 2026-12-25

**Review-Art:** Plan und Spezifikation — Entwurf zu LH-FA-17 in Spezifikation, Architektur und
[ADR-0001](../plan/adr/0001-modulschnitt.md), dazu die Korrekturen zu F-842 bis F-846, gegen Lastenheft, Entscheidungen
des Users und die Hard Rules.

**Gegenstand** (Zweig `restore-entwurf`, Basis `2901d30`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `534a5d37f4af80de43972327c14e0e001b4d89620d55cc83f1252a75847758d9` |
| `docs/plan/adr/README.md` | `c2e763235e334072139cb112a3d0c013d09f7a47c2673abe9aee8c552ebf3eed` |
| `spec/architecture.md` | `6dfe2061b77349d39dabe79f160e6dfa02e4fbc9afdf93c075e6be5e0bde8834` |
| `spec/specification.md` | `7d7e09c01c877cea34f22d18dbb0bf3e9c5febce8e5c8885731aa0a65ded97a9` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag mit den sieben Entscheidungen des Users, `git diff HEAD`, `AGENTS.md`, aus `spec/lastenheft.md`
  LH-FA-17 und LH-QA-04
- Aus der Spezifikation die neuen Abschnitte, die Absätze „Restore“ der übrigen Verfahren, LH-FA-18.a, `SPEC-005`,
  `SPEC-018`, `SPEC-052`, `SPEC-054`, `SPEC-088`, `SPEC-090` und `SPEC-109`
- Aus open-iam am Stand `061dc64fe` SPEC-222 Nr. 5, 301, 428, 446 Nr. 7, 675, 677 Nr. 6 und 680; aus open-net
  LH-FA-11.a am Stand `d8c45e0`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Stand F-842 bis F-846

| ID | Stand | Hinweis |
|---|---|---|
| F-842 | behoben | Übersprungene Einträge halten nichts auf; Folgenachweise nennen die `gapId` |
| F-843 | behoben | `restoreId` an `EvidenceGap` unterscheidet die Lücke nach einem Restore |
| F-844 | behoben | `PendingRecording` erfasst Schutzmaßnahmen und geht jeder Erweiterung an der Ressource vor |
| F-845 | behoben | Ein unveränderter Befund wird nicht neu geöffnet |
| F-846 | wie entschieden | Begonnene Bereitstellung läuft weiter, außer nach einem Restore |

## Entscheidungen des Users

| Nr. | Umsetzung |
|---|---|
| 1 | Umgesetzt |
| 2 | Im Betrieb umgesetzt; beim Start F-851, Umfang F-859 |
| 3 | Umgesetzt; trifft mangels Schlussmarke nach jedem Restore zu: F-847; zu weit gefasst: F-854 |
| 4 | Umgesetzt; Übergabe im offenen Zeitraum: F-854 |
| 5 | Umgesetzt; Fehlalarm F-848, offene Vorgänge F-852, Fenster beim Start F-853 |
| 6 | Umgesetzt; Nummern F-849, verlorene Enden F-850, Notfall F-859 |
| 7 | Umgesetzt |

## Lastenheft

| Anforderung | Ergebnis |
|---|---|
| LH-FA-17, Happy Path | Geht auf; bei gestörtem Protokoll F-851 |
| LH-FA-17, Boundary: Restore vor vollzogenem Entzug | Geht nicht in jedem Fall auf: F-847, F-850, F-853 |
| LH-FA-17, Negative: Nachweise fehlen | Geht nach der Angabe auf; davor F-852 |
| LH-FA-17, verbrauchte Übergabe | Geht auf: Ohne Nachweis gilt sie als verbraucht, auch wenn der Eintrag nicht mehr übertragen wurde |
| LH-FA-17, Out-of-Scope | Eingehalten: Das Ziel belegt nie eine Freigabe |
| LH-QA-04 | F-848, F-852 |
| Erweiterung gegenüber dem Lastenheft | Keine |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| Einträge gegenüber den Absätzen „Restore“ | Credential, Notfall, Feststellungen, Übernahme und `hiddenObjectsPossible` gedeckt; Lücken F-855 bis F-857 und F-862 |
| Offene Anträge | Brauchen keinen Eintrag: Jeder ist nach dem Restore `STALE` |
| Gemeinsame Höchstdauer (LH-FA-03.a) | Beendete Grants stehen im Protokoll; ältere stehen schon in der Sicherung |
| Nummer erst beim Übertragen, Absturz vor dem Senden | Geht auf: Dieselbe `entryId` mit derselben Nummer ändert nichts |
| Zwei Übertragende nach einem Wechsel | Geht auf: Beide senden denselben Eintrag |
| `CONFLICT` | Als Auslöser des Vergleichs richtig; nach einem Restore Dauerzustand: F-849 |
| Wiederholte Restores | Tragen erst mit einem Abschnitt ab der Angabe: F-849, F-850 |
| Restore, seit dessen Sicherung nur Marken übertragen sind | Wird erkannt, weil auch Marken Nummern tragen |
| Protokoll und Datenhaltung gemeinsam zurückgesetzt | Nicht erkennbar; als Grenze genannt |
| Marke und laufende Transaktion | Sicher, solange die Marke vor dem Ende des letzten Prozesses liegt; mit Uhrabweichung nicht: F-847 |
| Ausgefallenes Audit | Vormerkung und Marke hängen nicht am Audit: geht auf |
| Nachgereichte Angabe | Die BLF nennt die Mandanten auch dann (`open-iam:SPEC-222` Nr. 5 a)) |
| Gesperrter Mandant | PAM vergleicht und überträgt nicht; nach dem Aufheben hält die alte Marke Neues auf. Erweiterungen der BLF: F-853 |
| Gelöschter Mandant | Das Löschprotokoll der BLF löscht ihn erneut; Einträge entfernt der Betreiber |
| Lücke nach LH-FA-16.a | Keine Blockade: Der Abgleich läuft trotz der Lücke; wer Zugänge bestätigt, darf sie mit schließen |
| open-net, LH-FA-11.a | Dort zweimaliger Vergleich, eigene Ursache ab dem Start und Übernahme je Bestätigung; hier fehlen die ersten beiden: F-848, F-853 |
| Aufbewahren | `maxBackupAge` zählt ab dem Ende: reicht für jede zulässige Sicherung |
| Architektur und ADR | Stimmen mit der Spezifikation überein; mit F-849 beginnt der Abschnitt im Ablauf früher; Komma: F-865 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Fehler sind F-847 bis F-856, Ergänzungen sind F-857 und F-858.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-847 | MEDIUM | **Fehler.** Die erste Zeile der Tabelle trifft praktisch nie zu. Die letzte Marke muss den Zeitraum bis zum Ende des letzten Prozesses decken. Marken entstehen aber nur in Abständen und immer vor diesem Ende; eine Schlussmarke beim Herunterfahren gibt es nicht. Fall 1: Der Betreiber fährt alles geordnet herunter und spielt die Sicherung ein. Trotzdem ist jeder Grant einzeln zu bestätigen, sonst endet er. Fall 2: Gedeckt wirkt der Zeitraum nur, wenn die Uhren abweichen. Ein Prozess, dessen Uhr zwei Minuten vorgeht, schreibt eine Marke; danach hält ein anderer einen Widerruf fest, der nicht mehr übertragen wird. Die Marke liegt nach dem angegebenen Ende, und der widerrufene Grant gilt weiter. | `LH-FA-17`, Boundary; Entscheidung 3 | `spec/specification.md` · „Geltung belegt, Prüfwert gleich, letzte Marke deckt den Zeitraum bis zum Ausfall“ (Z. 1845); `spec/specification.md` · „Wann der letzte Prozess vor dem Restore endete, gibt der Betreiber an“ (Z. 1851) | „Vor einem geordneten Ende lässt der Betreiber PAM abschließen: Es nimmt in keinem Prozess mehr eine Änderung an, überträgt alles und schreibt zuletzt eine Schlussmarke. Allein sie deckt den Zeitraum bis zum Ausfall, und nur, wenn der Betreiber angibt, dass danach kein Prozess mehr gearbeitet hat.“ Nach einem Absturz bleibt es bei der einzelnen Bestätigung; Frage 1 | Marke |
| F-848 | MEDIUM | **Fehler.** Der laufende Vergleich kann einen Restore melden, den es nicht gab. In welcher Reihenfolge PAM liest, steht nirgends. Fall: Prozess A liest den eigenen Stand. Prozess B vergibt eine Nummer und überträgt. A liest das Protokoll und findet einen Eintrag, den der gelesene Stand nicht kennt. Der Mandant steht mit `RESTORE_UNDECLARED`, auch für Notfälle, und das endet nur mit der Angabe eines Restores. Umgekehrt führt eine Übertragung zwischen beiden Lesungen zu `RECOVERY_LOG_INVALID`. | Entscheidung 5; `LH-QA-04`, konkurrierende Vorgänge | `spec/specification.md` · „und danach mindestens einmal je `maxRecoveryLogDelay`:“ (Z. 1830); `spec/specification.md` · „Kennt das Protokoll einen Eintrag, den der eigene Stand nicht vergeben hat“ (Z. 1832) | Wie in open-net, LH-FA-11.a, Schritt 3: „PAM liest zuerst, was der eigene Stand als übertragen führt, dann das ganze Protokoll, zuletzt alle vergebenen Nummern des eigenen Stands. Eine Abweichung zählt erst, wenn ein danach begonnener zweiter Vergleich sie bestätigt.“ Ab der ersten beginnt nichts Neues | Vergleich |
| F-849 | MEDIUM | **Fehler.** Der neue Abschnitt beginnt zu spät. Nach dem Restore vergibt der eigene Stand wieder Nummern, die im alten Abschnitt belegt sind. Bis zum Abschluss endet deshalb jede Übertragung mit `CONFLICT`, auch die einer Sperre oder eines Widerrufs während des Abgleichs. Zugleich kennt das Protokoll weiter Einträge, die der eigene Stand nicht vergeben hat. Fall: Der Restore ist angegeben, der nächste Vergleich meldet trotzdem `RESTORE_UNDECLARED`. Auch nach dem Abschluss bleiben die alten Einträge unbekannt; keine Regel nimmt sie aus. Was der Abschluss ist, steht nicht da. Dasselbe Nummernproblem hat ein zurückgesetztes Protokoll: Es führt dann weniger Nummern als der eigene Stand, die Zählung soll aber lückenlos sein. | `LH-FA-17`; Entscheidungen 5 und 6 | `spec/specification.md` · „Mit dem Abschluss beginnt PAM im Protokoll einen neuen Abschnitt“ (Z. 1858); `spec/specification.md` · „`sequence` zählt je Mandant und `epoch` lückenlos“ (Z. 5084) | „Mit der Angabe des Restores beginnt PAM je `restoreId` einmal einen neuen Abschnitt, vor jedem anderen Eintrag. Sein erster Eintrag nennt den alten, dessen letzte Nummer und Prüfwert. Beim Vergleich gelten Einträge bis dorthin als bekannt. Mit der Freigabe der Restore-Sperre trägt PAM alles Geltende ein und vermerkt den Abschnitt als vollständig; bis dahin belegt weiter auch der alte.“ Nach `RECOVERY_LOG_INVALID` ebenso, mit der Bestätigung der zwei Personen | Abschnitt |
| F-850 | MEDIUM | **Fehler.** Ein alter Abschnitt kann einen beendeten Zugang weiter belegen. In den neuen kommt nur, was gilt. Was ein älterer noch belegt, ist nicht geregelt. Fall: Ein Grant entsteht um 9 Uhr und wird um 11 Uhr widerrufen. Das Protokoll wird auf den Stand von 10 Uhr zurückgesetzt; zwei Personen bestätigen das, und PAM trägt alles Geltende neu ein, den Widerruf nicht. Später spielt der Betreiber die Sicherung von 10:30 Uhr ein. Der Beginn des Grants ist belegt, sein Ende nicht, und er gilt weiter. | `LH-FA-17`, Boundary; Entscheidungen 6 und 7 | `spec/specification.md` · „und alles Geltende neu einträgt. So bleiben Einträge“ (Z. 1859); `spec/specification.md` · „Neues wartet, bis zwei Personen das bestätigt haben und PAM alles Geltende neu“ (Z. 1837) | „Ist ein Abschnitt vollständig, belegt ein älterer keine Geltung mehr: Was der neue nicht als geltend nennt, ist beendet oder verbraucht. Enden, Verbrauch und Sperren aus älteren zählen weiter.“ Ein Aufheben gilt dabei als Ende der Sperre | Abschnitt |
| F-851 | MEDIUM | **Fehler.** Ist das Protokoll beim Start nicht lesbar, warten nach der Reihenfolge auch die Entzüge. Sie sind Nr. 2, der Vergleich ist Nr. 1, und jeder Prozess hält sich an die Folge. Fall: PAM startet neu, das Protokoll ist gestört. Der Ablauf eines Grants auf dem Weg `PAM` wird nicht ausgeführt, eine Sitzung nicht beendet. Außerdem beginnt bis zum Vergleich nichts Neues, während ein nicht erreichbares Protokoll sonst Notfälle und Schutzmaßnahmen zulässt. Für `LOG_UNAVAILABLE` nennt der Text beim Start keine Folge. | Entscheidung 2; `LH-FA-10`; Grundsatz „Entzüge zuerst“ | `spec/specification.md` · „dann eigenen Stand und Protokoll vergleichen (unten). Bis dahin beginnt nichts Neues“ (Z. 1823); `spec/specification.md` · „Offene Entzüge, Rücknahmen, Sperren und das Beenden von Sitzungen fortsetzen“ (Z. 1824) | „Auf den Vergleich warten Nr. 3 bis 5, nicht aber Entzüge und Schutzmaßnahmen. Ist das Protokoll nicht lesbar, wiederholt PAM den Vergleich und eskaliert.“ Für Notfälle: Frage 2 | Reihenfolge |
| F-852 | MEDIUM | **Fehler.** Bei einem erkannten, nicht angegebenen Restore laufen offene Vorgänge weiter. Angehalten sind nur Erweiterungen und Neues. Die Schutzschritte in den Absätzen „Restore“, etwa „Anhalten“ in LH-FA-07.a, gelten erst nach der Angabe. Fall: Die Sicherung führt einen Credential-Wechsel in `AWAITING_CONSUMERS`, der danach abgeschlossen und von einem weiteren abgelöst wurde. PAM setzt ihn fort und sendet `invalidate` nach dem alten Stand. Ebenso klärt es alte Ausgaben und Zulassungen und führt Fristen aus. | `LH-FA-17`, Negative; `LH-QA-04`, unsichere Wiederholung | `spec/specification.md` · „nichts Neues, auch keinen Notfall, und eskaliert, bis der Betreiber den Restore angibt“ (Z. 1834); `spec/specification.md` · „PAM gibt es nicht heraus und sendet weder `change` noch `invalidate`“ (Z. 805) | „Von den offenen Vorgängen laufen dann allein Entzüge und Sperren. `change`, `promote`, `invalidate`, `destroy`, `issue` und `authorize` ruhen, und keine Frist beendet oder vernichtet eine Generation, bis der Restore angegeben und abgeglichen ist.“ | Wiederaufnahme |
| F-853 | MEDIUM | **Fehler.** Die genannte Grenze lässt sich schließen, und so, wie der Text steht, ist das Fenster größer als nötig. Seit jedem Start hält die BLF die Erweiterungen jeder `ACTIVE` Bindung mit BLF-Anteil an (`InitializationHoldCheck`). Dieses Anhalten endet aber mit der Lesung der Zielumgebung, unabhängig vom Vergleich. Fall: Der Betreiber spielt eine Sicherung ein, ohne es anzugeben. Die Lesung gelingt, der Vergleich steht noch aus, etwa weil das Protokoll gestört ist. Ein erweiternder Auftrag aus der Sicherung läuft und stellt einen inzwischen entzogenen Zugang wieder her. | `LH-FA-17`, Boundary; Entscheidung 5 | `spec/specification.md` · „Bis zum Vergleich beim Start kann die BLF in diesem Fall schon freigegebene“ (Z. 1880); `spec/specification.md` · „Damit läuft nach einem Start keine Erweiterung, bevor PAM die“ (Z. 1938) | „PAM beendet das Anhalten nach einem Start erst, wenn auch der Vergleich ohne Befund ist; bei `RESTORE_UNDECLARED` setzt es vorher diese Ursache.“ open-net macht es mit `NET_START_CHECK` ebenso. Als Grenze bleibt allein ein vor dem Start gesendeter Aufruf | BLF |
| F-854 | MEDIUM | **Fehler.** Im Zeitraum ohne Marke genügt für jeden Gegenstand die Bestätigung einer Person. Für Regeln widerspricht das den Abschnitten: Ohne Beleg, dass die Fassung noch gilt, verlangen LH-FA-02.a und LH-FA-09.a die neue Freigabe durch zwei Personen. Fall: Eine Notfallregel wird kurz vor dem Ausfall zurückgezogen; der Eintrag fehlt. Eine Person bestätigt sie, und sie öffnet wieder allein den Zugang. Der Entscheid des Users spricht von jedem Zugang, nicht von Regeln. Auch eine Übergabe fällt in die Zeile; `SPEC-117` schließt `KEPT` dort zwar aus, aber „dort“ kann sich allein auf `UNPROVEN` beziehen. | Entscheidungen 3 und 4; LH-FA-02.a und LH-FA-09.a, „Restore“ | `spec/specification.md` · „gilt nur weiter, wenn eine Person es einzeln bestätigt“ (Z. 1846); `spec/specification.md` · „`ADMISSION` ist es dort nie zulässig“ (Z. 5114) | Zeile auf Grants begrenzen: „Ein Grant gilt nur weiter, wenn …; eine Regel, Vorgabe oder Abbildung ist neu freizugeben, eine Bindung braucht einen Beleg; eine Übergabe oder Zulassung gilt als verbraucht.“ In `SPEC-117`: „`KEPT` ist bei `HANDOVER` und `ADMISSION` nie zulässig“ | Personen |
| F-855 | MEDIUM | **Fehler.** Für eine Sperre, die nach der Sicherung gesetzt wurde, treffen zwei Zeilen zu, mit entgegengesetzter Folge. Sie ist belegt, also setzt PAM sie. Sie steht im Protokoll, aber nicht im wiederhergestellten Stand, also wird sie nicht wiederhergestellt. Fall: Eine Person ist nach der Sicherung gesperrt worden. Nach der letzten Zeile fehlt ihre Zugangssperre, und sie erhält nach der Freigabe neue Grants. Dasselbe gilt für Notfallauslösungen, belegte Übergaben zu einer Lease und einen Verdacht am Credential; LH-FA-09.a und LH-FA-06.a verlangen dafür das Nachbilden. | LH-FA-18.a, „Restore“, Nr. 3; LH-FA-06.a und LH-FA-09.a, „Restore“ | `spec/specification.md` · „wird nicht wiederhergestellt; ein Zugang, der daraus im Ziel bestehen kann“ (Z. 1849); `spec/specification.md` · „PAM stellt nach einem Restore nichts von selbst wieder her, was es nicht kennt“ (Z. 1788) | Letzte Zeile: „Geltung im Protokoll, aber nicht im wiederhergestellten Stand“. Dazu: „Sperren, Verdacht, Auslösungen und verbrauchte Übergaben bildet PAM aus dem Protokoll nach.“ Den Grundsatz auf Zugänge begrenzen. Der Eintrag einer Sperre nennt dafür Person oder Ressource und Umfang | Abgleich |
| F-856 | MEDIUM | **Fehler.** Ein Eintrag kann einen Grant mit mehreren Teilen nicht beschreiben. Ein Grant hat mehrere Ressourcen und Teile, jeder mit eigener Bindung, Klasse und Rolle oder Konto. `RecoveryEntry` nennt eine Bindung und eine Ressource; die Tabelle verlangt nur die Ressource, nicht das technische Ziel. Fall: Ein nach der Sicherung entstandener Grant gab eine Datenbankrolle und eine Gruppe. Nach dem Restore kennt PAM höchstens eines davon. Der andere Zugang besteht weiter und steht in keiner Exposition. | `LH-FA-17`; `SPEC-088`, `SPEC-090` | `spec/specification.md` · „Beginn der Geltung mit Empfänger, Ressource, Zeitfenster und Prüfwert“ (Z. 1801); `spec/specification.md` · „Kennt PAM aus dem Eintrag Bindung und Ressource, liest es sie im Ziel“ (Z. 1856) | Statt `bindingId` und `resource` eine Liste `targets { bindingId, class, resource, account?, role? }`; in der Tabelle „mit Empfänger, jedem Teil (Bindung, Klasse, Konto oder Rolle)“. Dazu der Empfänger als `SubjectRef`, weil `personIds` einen Workload nicht nennt | Schema |
| F-857 | MEDIUM | **Ergänzung.** Für Bindungen des Wegs `PAM` und für Adapterinstanzen gibt es keinen Eintrag. Die Zeile „Bindung“ verweist auf eine Regel, die allein für Bindungen mit BLF-Anteil gilt. LH-FA-18.a hält aber jede Bindung gesperrt, deren Stand oder der ihrer Adapterinstanz nicht belegt ist, und die Personen prüfen dort jeden Teil des Bereichs. Fall: Nach einem Restore ist keine Bindung aus dem Protokoll belegt; jede bleibt `RESTORE_UNVERIFIED`, bis Personen andere Belege beschaffen. Eine nach der Sicherung gesperrte Adapterinstanz fällt PAM nicht auf. | LH-FA-18.a, „Restore“, Nr. 2, 3 und 5; `SPEC-005` | `spec/specification.md` · „was LH-FA-18.a, „Erst vergleichen, dann Zugänge zuordnen“ verlangt; Stilllegung“ (Z. 1808); `spec/specification.md` · „deren eigener Stand oder der ihrer Adapterinstanz nicht belegt ist“ (Z. 2674) | Bindung: „jede Freigabe und Bestätigung mit Prüfwert über den freigegebenen Stand und den Bereich, für jede Bindung“. Neue Zeile und `kind` `INSTANCE`: Sperren und Aufheben, Wechsel von Konfiguration und Zugangsdaten mit `revision`, ohne `SecretRef` | Abdeckung |
| F-858 | MEDIUM | **Ergänzung.** Ein nach der Sicherung angelegter Mandant geht unbemerkt verloren. `read` verlangt einen Mandanten, und PAM fragt nur die, die der eigene Stand kennt. Fall: Für einen neuen Mandanten sind Grants bereitgestellt, dann folgt der Restore. Das Protokoll kennt alle, PAM meldet nichts, und die Zugänge bestehen ohne Frist. Legt die Anwendung ihn mit derselben Kennung neu an, nennt ihn die BLF nicht als wiederhergestellt; das Protokoll kennt aber Einträge, und der Vergleich meldet auf Dauer `RESTORE_UNDECLARED`. | `LH-FA-17`; `LH-QA-04` | `spec/specification.md` · „read(tenantId: TenantId, epoch: Int?, after: Long?, limit: Int): RecoveryPage“ (Z. 5066) | `tenants(installationId): Set<TenantId>` im Vertrag. „Kennt das Protokoll einen Mandanten, den die BLF nicht führt, meldet PAM das der Anwendung. Der Betreiber beendet dessen Zugänge und entfernt die Einträge, bevor die Kennung wieder verwendet wird.“ Eskalieren kann PAM dort nicht, weil ohne Mandant kein Empfänger besteht | Mandant |

## Findings — LOW

Fehler sind F-859 bis F-861, Ergänzungen sind F-862 und F-863.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-859 | LOW | **Fehler.** Was „nichts Neues“ umfasst, ist für die drei Codes nicht festgelegt. Offen ist, ob eine begonnene Bereitstellung und offene erweiternde Aufträge weiterlaufen und ob es neue Herausgaben und Sitzungen unter laufenden Grants betrifft; für eine Lücke im Audit steht das da. Bei `RECOVERY_LOG_INVALID` fehlt auch, ob ein Notfall möglich ist. Die Tabelle der Freigabesperren in LH-FA-18.a kennt `RESTORE_UNDECLARED` nicht; Ursache und Ende von `holdExtensions` fehlen damit. | Entscheidungen 2, 5 und 6; LH-FA-16.a, „Lücke“ | `spec/specification.md` · „alles übertragen ist (`RECOVERY_LOG_UNAVAILABLE`)“ (Z. 1818); `spec/specification.md` · „Neues wartet, bis zwei Personen bestätigen und PAM neu eingetragen hat“ (Z. 5208) | „Nichts Neues“ wie in LH-FA-16.a, „Ausfall“, Nr. 5 bestimmen: neue Grants, Herausgaben und Sitzungen warten, Begonnenes läuft weiter, außer bei `RESTORE_UNDECLARED`. In der Tabelle: Befund „Restore erkannt, nicht angegeben“, alle Bindungen, Ende mit der Angabe, dann `RESTORE_UNVERIFIED`. Notfall: Frage 2 | Umfang |
| F-860 | LOW | **Fehler.** Die Angabe, wann der letzte Prozess endete, hat keinen Weg zu PAM. `RestoreNotice` führt sie nicht; `restoredAt` ist der Abschluss der Wiederherstellung. Weder `RecoveryCheck` noch `RecoveryDecision` hält sie fest. Für den Fall, dass beides zutrifft oder unklar ist, kennt `result` keinen Wert. | `LH-FA-16`; `open-iam:SPEC-428` Nr. 1 | `spec/specification.md` · „Ohne Angabe gilt jeder Zeitraum nach der letzten Marke als offen“ (Z. 1851); `spec/specification.md` · „result: MATCHED“ (Z. 5099) | Eigene Angabe des Betreibers beim Start mit `restoreId` und Zeitpunkt, festgehalten im `RecoveryCheck`; ein weiterer Wert `BOTH` mit der Folge von `RESTORE_UNDECLARED`, bei dem das Protokoll nichts belegt | Schema |
| F-861 | LOW | **Fehler.** Welcher von mehreren Einträgen gilt, ist nicht immer bestimmbar. Die höchste `version` entscheidet, `version` ist aber optional. Fall: Ein Objekt ruht, wird wieder zugelassen und ruht erneut, alles in derselben Fassung. Ob es ruht, sagt das Protokoll nicht; die Nummer folgt der Übertragung, nicht der Änderung. | LH-FA-15.a, ruhende Objekte | `spec/specification.md` · „gleich in welcher Reihenfolge Einträge ankommen. Sonst“ (Z. 5088) | Ein Pflichtfeld `revision`, das je Gegenstand mit jeder Änderung in derselben Transaktion steigt; danach entscheidet es, nicht `version` | Schema |
| F-862 | LOW | **Ergänzung.** Der Tabelle fehlen Angaben, die andere Abschnitte abgleichen. Eine Übergabe nennt weder Empfänger noch Generation; damit bleibt nach LH-FA-06.a immer unbelegt, wer eine Generation kennt, und jedes Credential muss gewechselt werden. Offene Lücken und ungültige Nachweise (LH-FA-16.a) legt LH-FA-18.a zum Abgleich vor, das Protokoll kennt sie nicht. Fällt ein offener Befund weg, gilt ein beanstandeter Nachweis wieder als einwandfrei. | LH-FA-06.a, „Restore“, Nr. 2; LH-FA-18.a, „Restore“, Nr. 2 | `spec/specification.md` · „Verbrauch vor dem ersten Aufruf; belegtes Ende“ (Z. 1804); `spec/specification.md` · „Ist nicht belegt, wer eine Generation in der verlorenen Zeit erhalten hat“ (Z. 509) | Übergabe: „Verbrauch mit Empfänger, Generation oder Lease vor dem ersten Aufruf“. Neue Zeile: „Lücke und ungültiger Nachweis: Feststellen und Schließen“ | Abdeckung |
| F-863 | LOW | **Ergänzung.** Vor fremdem Lesen ist das Protokoll nicht geschützt. Es zeigt, wer wann auf welche Ressource privilegiert zugreifen darf und welche Personen gesperrt sind, und liegt außerhalb der Berechtigungen von PAM. Der Text verlangt nur Schutz gegen Änderung. | `LH-QA-03`; `LH-QA-09` | `spec/specification.md` · „sie gegen unbemerkte Änderung. Es enthält kein Credential, keine `SecretRef`“ (Z. 1794) | In `SPEC-116`: „Lesen und Entfernen darf allein PAM und, mit eigener Berechtigung und festgehalten, der Betreiber. Übertragung und Ablage sind verschlüsselt.“ | Datenschutz |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-864 | INFO | Eine Bestätigung mit neuer Frist steht jetzt im Protokoll. LH-FA-15.a eröffnet nach einem Restore trotzdem jede abgelaufene Überprüfung neu, weil Bestätigungen fehlen. Beides ist sicher, die Personen entscheiden aber doppelt. Entweder zählt eine belegte Bestätigung, oder der Eintrag kann entfallen. | LH-FA-15.a, „Restore“ | `spec/specification.md` · „Bestätigungen nach der Sicherung fehlen“ (Z. 1582); `spec/specification.md` · „Bestätigung mit neuer Frist“ (Z. 1803) | Aufwand |
| F-865 | INFO | In `ARC-010` fehlt ein Komma nach „Benachrichtigung“. | `ARC-010` | `spec/architecture.md` · „Benachrichtigung den Kanal für Eskalationen“ (Z. 176) | Text |

## Fragen an den User

1. **Soll nach jedem Absturz mit Restore jeder Zugang einzeln bestätigt werden? (F-847)** Das folgt aus Entscheidung 3,
   denn nach einem Absturz fehlt immer ein kurzer Zeitraum. Mein Vorschlag: ja. Nur nach einem geordneten Abschluss mit
   Schlussmarke entfällt es.
2. **Ist ein Notfall möglich, solange das Protokoll beim Start nicht lesbar oder als zurückgesetzt erkannt ist? (F-851,
   F-859)** Mein Vorschlag: in beiden Fällen ja, wie bei Entscheidung 2. Das Risiko: Ist die Datenhaltung unbemerkt
   zurückgesetzt, kann bis zum Vergleich eine inzwischen zurückgezogene Notfallregel wieder wirken.

## Nicht geprüft

- Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 0 | 0 | 0 |
| MEDIUM | 12 | 10 | 2 |
| LOW | 5 | 3 | 2 |
| INFO | 2 | – | – |

## Verdikt

Der Ansatz trägt: Unbelegtes endet, eine Übergabe wird nie wieder nutzbar, und Nummern vor dem Senden machen einen
Restore erkennbar. Vor dem Merge zu beheben sind die MEDIUM-Findings. Am wichtigsten sind F-849 (Abschnitt beginnt zu
spät), F-850 (alter Abschnitt belegt Beendetes), F-852 (offene Vorgänge laufen weiter), F-853 (Erweiterungen vor dem
Vergleich) und F-855 (Sperren nach der Sicherung). Danach ist eine Zweitprüfung nötig.
