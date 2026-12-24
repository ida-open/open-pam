# Review-Report: Angabe eines Restores und Vergleich vor der Zuordnung — 2026-12-24

**Review-Art:** Plan — Prüfung der Änderung an „Restore“ (LH-FA-18.a) gegen das Lastenheft, die Hard Rules, die übrigen
Stellen der Spezifikation, die Auskunft von open-iam und die Entscheidung des Users.

**Gegenstand** (uncommittet, Zweig `restore-angabe`, Basis `01de2d7`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `10dc56f7133cd84baa82525b1c385cf8330bb0803d19b760f1afe11282fb3e5b` |
| `spec/architecture.md` | `e56c16c7a6bde5922444512a2f184d2b6cb227f7e3e1318f502731c5313884d4` |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Die Auskunft von open-iam und die Entscheidung des Users, wie der Auftrag sie nennt; die Klarstellung in
  `open-iam:SPEC-428` Nr. 6 ist dort noch nicht committet
- open-iam `b883ad207`: `SPEC-357`, `SPEC-428` Nr. 6, `SPEC-675` Nr. 3 b) und Nr. 5, `SPEC-677` Nr. 2 a), `SPEC-680`
- `spec/lastenheft.md`, besonders `LH-FA-10` und `LH-FA-17`; `AGENTS.md`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

**Berichtigung:** F-456 verlangte, die Angabe bis zur Freigabe der Restore-Sperre zu halten. Das war falsch; nach der
Auskunft ist es nicht gewollt. Die Änderung nimmt es zu Recht zurück.

---

## Vergleich mit Auskunft und Vertrag

| Aussage | Ergebnis |
|---|---|
| Angabe entfernen, sobald jede Instanz `READY` ist und kein Prüfpunkt aussteht | Stimmt, `SPEC-428` Nr. 6 |
| Dieselbe Angabe noch einmal, auch nach Starts ohne sie | Stimmt mit der Auskunft; `SPEC-675` Nr. 3 b) steht nicht entgegen |
| Ergänzt wird bis zur Freigabe der Restore-Sperre | Stimmt, `SPEC-675` Nr. 3 b) |
| Ein erneuter Start hebt schon übergebene Zuordnungen nicht auf | Stimmt, `SPEC-428` Nr. 6 |
| Keine Zuordnung nach dem Restore, bis sie erneut übergeben ist | Stimmt, `SPEC-357` Nr. 3; `BINDING_VIOLATION`, kein Aufruf |
| Fehlender Nachweis beendet das Warten auch ohne die Angabe | Stimmt mit der Auskunft |
| Unbestimmtes Kennzeichen endet nur mit einer Freigabe | Stimmt, `SPEC-675` Nr. 3 b) |
| Eine Person vergleicht, eine andere gibt frei | Wie vom User entschieden; `SPEC-680` Nr. 3 verlangt keine zweite Person |

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| Alle Stände im Logeintrag | Vergleich, Zuordnung, Entzüge laufen: geht auf |
| Ein Stand fehlt, Nachweis vorhanden | Erneuter Start mit der Angabe, erneuter Vergleich, Zuordnung: geht auf |
| Ein Stand fehlt, kein Nachweis | **Sackgasse,** F-467 |
| Bindung nie freigegeben | Unbestimmt, kein Stand fehlt; Zuordnung, dann Freigabe: geht auf |
| Kennzeichen unbestimmt und ein Stand fehlt ohne Nachweis | **Sackgasse,** obwohl das Zurückhalten nichts schützt, F-467 |
| Zu früh zugeordnet, Stand fehlt | Meldung; Umfang der Exposition nicht bestimmbar, F-468 |
| Mehrere Mandanten | Je Mandant und Bindung getrennt: geht auf; später angelegte F-469 |
| Freigabe der Sperre vor dem letzten Vergleich | Nicht ausgeschlossen, F-471 |
| Keine äußere Aufzeichnung | Nicht geregelt, F-473 |

`accessId` taugt als Zeichen dafür, **dass** zugeordnet ist: Ohne Zuordnung ist es leer, auch nach einem Restore. Es
sagt nicht, **seit wann,** und weil derselbe Zugang seine Kennung behält, zeigt auch der Wert den Restore nicht.

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-467 | MEDIUM | **Fehler, Sackgasse.** Ohne Nachweis wartet die Zuordnung auf `NO_HIDDEN_OBJECTS`. Das ist nach `SPEC-034` eine Bestätigung im Freigabeantrag, und für jede Freigabe mit BLF-Anteil verlangt PAM eine Zugangskennung und keinen Befund, den die Freigabe nicht behebt. Ohne Zuordnung ist `accessId` leer, und die Bindung trägt `BINDING_VIOLATION`. Zuordnung und Freigabe warten also aufeinander. Fall: Nach dem Restore fehlt ein Stand, der Nachweis ist verloren. Der Betreiber darf nicht zuordnen, PAM gibt den Antrag nicht frei, und jeder Entzug der BLF an dieser Bindung ruht auf Dauer. Weil alle Bindungen einer Adapterinstanz dieselbe `accessId` haben müssen, ist auch für ihre übrigen keine Freigabe möglich. Die Sperre kommt allein von PAM: `approveBinding` verlangt in der BLF keine Zuordnung (`open-iam:SPEC-675` Nr. 5 b)). | `LH-FA-10`, `LH-FA-17`; `SPEC-005`, `SPEC-034` | `spec/specification.md` · „Gibt es keinen Nachweis, wartet die Zuordnung dieser Bindung, bis feststeht“ (Z. 1025); `spec/specification.md` · „PAM verlangt, dass `binding` keinen Befund nennt, den diese Freigabe nicht behebt, und mit BLF-Anteil eine Zugangskennung“ (Z. 559); `spec/specification.md` · „Pflicht bei jedem Antrag der Art `APPROVAL` mit vorgelegter Fassung, solange `restoreMark` steht“ (Z. 1916); `spec/specification.md` · „sonst gibt PAM weder frei noch bestätigt es“ (Z. 1640) | Die Zuordnung nicht an den Freigabeantrag binden. **Weg A:** Die Feststellung über das Ziel steht am Vergleich, danach wird zugeordnet und `NO_HIDDEN_OBJECTS` im Antrag bestätigt. **Weg B:** Das Fehlen des Nachweises wird festgehalten und zugeordnet; PAM führt jeden seit dem Restore bestätigten Entzug dieser Bindung als verbleibende Exposition. Welcher Weg gilt: Frage 1. Bei unbestimmtem Kennzeichen darf in jedem Fall sofort zugeordnet werden, denn die Bindung wartet, und kein Entzug wird vorher `VERIFIED` | Zwei Schritte warten aufeinander |
| F-468 | MEDIUM | **Fehler.** „Seit der Zuordnung“ kann PAM nicht bestimmen. Es kennt `accessId` nur aus der eigenen Lesung mit der Umgebungsabfrage, nicht den Zeitpunkt der Zuordnung. Fall: Der Betreiber ordnet um 10:00 zu, die BLF bestätigt um 10:01 einen Entzug, PAM liest um 10:05. Zählt PAM ab 10:05, bleibt dieser Entzug bestätigt, obwohl im Ziel noch ein Objekt mit dem Zugang bestehen kann; niemand sucht danach. | `LH-FA-10`, `LH-FA-17`; `SPEC-005` | `spec/specification.md` · „führt PAM jeden Entzug, der seit der Zuordnung bestätigt wurde, wieder als verbleibende Exposition“ (Z. 1033); `spec/specification.md` · „PAM liest `accessId` und die Befunde der BLF zur Bindung mit jeder Umgebungsabfrage“ (Z. 1641) | Alle Entzüge der BLF an dieser Bindung nehmen, deren Bestätigung nach dem ersten Start mit der Angabe dieses Restores liegt. Das ist nie zu wenig, weil die BLF davor nichts bestätigen konnte. Es gilt auch für Entzüge, die noch bestätigt werden, bevor der Nachweis nachgeliefert ist | Zeitpunkt nicht feststellbar |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-469 | LOW | **Fehler.** Der Vergleich gilt dem Wortlaut nach für jede Bindung mit BLF-Anteil. In einem Mandanten, der erst nach dem Restore angelegt ist, kennzeichnet die BLF keine Bindung, schreibt keinen Logeintrag und verwirft keine Zuordnung (`open-iam:SPEC-428` Nr. 6). Fall: Der Betreiber startet mit der Angabe noch einmal; PAM sieht dort Zuordnungen ohne festgehaltenen Vergleich und meldet jede als zu früh. Dasselbe trifft jede Bindung, die nach dem Restore neu entsteht. | `LH-FA-17` | `spec/specification.md` · „eine berechtigte Person je Bindung mit BLF-Anteil die Stände“ (Z. 1023); `spec/specification.md` · „Sieht es an einer Bindung ohne festgehaltenen Vergleich eine Zuordnung“ (Z. 1032); `spec/specification.md` · „Dort gibt es nichts abzugleichen, und jede Bindung gilt als belegt“ (Z. 1001) | Auf wiederhergestellte Mandanten und auf Bindungen begrenzen, die beim Restore bestanden und nicht stillgelegt waren; „Welche Mandanten“ ergänzen | Geltungsbereich zu weit |
| F-470 | LOW | **Ergänzung.** Für das Festgehaltene gibt es kein Feld, weder in `SPEC-006` noch anderswo. Ohne die `restoreId` gälte ein Vergleich aus einem früheren Restore auch für den nächsten, und PAM meldete eine zu frühe Zuordnung nicht. Für die Trennung der Personen in Nr. 5 braucht PAM außerdem jede Person, die verglichen hat, samt vertretener Person. | `LH-FA-17`; `SPEC-006`, `SPEC-034` | `spec/specification.md` · „PAM hält Person, Zeitpunkt, Bindung und Ergebnis fest“ (Z. 1026); `spec/specification.md` · „Wer verglichen hat, gibt die Restore-Sperre nicht frei (Nr. 5)“ (Z. 1036) | Eigener Datensatz je Mandant, Bindung und `restoreId` mit `ActingPerson`, Zeitpunkt, Ergebnis und fehlenden Ständen; ein erneuter Vergleich legt einen weiteren an. `FOUR_EYES_VIOLATION` für die Freigabe gegen jeden davon | Feld fehlt |
| F-471 | LOW | **Fehler, geringe Wirkung.** Nr. 5 verlangt vor der Freigabe der Restore-Sperre den Vergleich nicht ausdrücklich. Nach der Freigabe fügt ein nachgelieferter Nachweis keinen Stand mehr hinzu. Fall: Eine Bindung bleibt mit `RESTORE_UNVERIFIED` gesperrt und ist noch nicht verglichen, der übrige Mandant wird freigegeben. Zeigt der spätere Vergleich einen fehlenden Stand, lässt er sich mit einem Nachweis nicht mehr ergänzen, und die Bindung wartet seinetwegen nicht. | `LH-FA-17`; `open-iam:SPEC-675` Nr. 3 b) | `spec/specification.md` · „Ist alles entschieden, gibt eine andere Person frei“ (Z. 1079); `spec/specification.md` · „Das ergänzt die festgehaltenen Stände, solange die Restore-Sperre des Mandanten für PAM nicht freigegeben ist“ (Z. 1017) | In Nr. 5: Freigegeben wird erst, wenn für jede betroffene Bindung des Mandanten ein Vergleich festgehalten ist und jeder vorhandene Nachweis nachgeliefert wurde | Vorbedingung fehlt |
| F-472 | LOW | **Ergänzung.** Die Anwendung übergibt der BLF die vollständige Liste eines Mandanten nach jeder Initialisierung (`open-iam:SPEC-357` Nr. 1), auch die Bindungen von open-iam. Der Logeintrag entsteht erst bei der Initialisierung. Übergibt die Anwendung wie gewohnt, ist jede Zuordnung zu früh, bevor jemand vergleichen kann. Hält der Betreiber die ganze Liste zurück, ruhen auch die Entzüge von open-iam. Ist eine Zuordnung einmal übernommen, lässt sie sich nicht mehr weglassen, sondern nur über `removedBindingIds` entfernen (dort Nr. 2). | `LH-FA-17` | `spec/specification.md` · „so lange ruft sie das Ziel nicht auf“ (Z. 1022); `spec/specification.md` · „dann übergibt der Betreiber die Zuordnung“ (Z. 1027); `spec/specification.md` · „Verhindern kann PAM das nicht“ (Z. 1032) | Nennen: Schon vor dem ersten Start nimmt der Betreiber allein die Zuordnungen `DOMAIN_TARGET` für PAM aus der Liste und fügt jede nach ihrem Vergleich hinzu, auch bei Starts dazwischen. Eine zu früh übernommene entfernt er, bis verglichen ist | Handlung des Betreibers ungenau |
| F-473 | LOW | **Ergänzung.** Der Ablauf setzt eine äußere Aufzeichnung der freigegebenen Stände voraus, nennt ihren Inhalt aber nicht, und nach der Grenze am Ende sind Form und Ablage offen. Fehlt sie, lässt sich nicht sagen, ob ein Stand fehlt; der Text regelt nur den fehlenden Stand und den fehlenden Nachweis. Dann bleibt offen, ob zugeordnet werden darf, und die Entzüge ruhen. | `LH-FA-17` | `spec/specification.md` · „mit der Aufzeichnung außerhalb des Restore-Bereichs“ (Z. 1023); `spec/specification.md` · „Form und Ablage der äußeren Nachweise sind noch nicht festgelegt“ (Z. 1084) | Inhalt nennen: je Bindung und Freigabe Adapterkennung, Adapterversion, `configDigest` und Zeitpunkt. Ohne Aufzeichnung gilt dasselbe wie bei einem fehlenden Stand ohne Nachweis (F-467) | Fall nicht geregelt |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-474 | INFO | **Ergänzung.** Zwei Stellen passen nicht mehr ganz. Die Einleitung und Nr. 4 sagen ohne Einschränkung, dass Entzüge laufen; bis zur Zuordnung tun sie das nicht. `ARC-010` nennt die Angabe nur „beim Start danach“ und übergeht den erneuten Start mit ihr und die Zuordnung der Zugänge nach dem Vergleich. | `LH-FA-17` | `spec/specification.md` · „hält dann erweiternde Aufträge zurück; einschränkende laufen (`open-iam:SPEC-680`)“ (Z. 994); `spec/architecture.md` · „Angabe eines Restores beim Start danach“ (Z. 372) | Nachbarstellen |

## Fragen an den User

1. **Kein Nachweis für einen fehlenden Stand:** Soll die Zuordnung warten, bis im Ziel festgestellt ist, dass kein
   verborgenes Objekt besteht (Weg A), oder soll zugeordnet werden, und PAM führt die Entzüge dieser Bindung weiter als
   verbleibende Exposition (Weg B)? Bei A ruhen bis dahin alle Entzüge der Bindung. Bei B laufen sie und entfernen, was
   die BLF findet; bestätigt sind sie erst mit „Fehlen im Ziel feststellen“. Mein Vorschlag ist B.
2. **Nur bei Weg A:** Wer trifft diese Feststellung, die vergleichende Person allein oder zwei Personen? Die
   Entscheidung zum Vergleich deckt sie nicht ab; `NO_HIDDEN_OBJECTS` im Freigabeantrag bestätigen zwei.
3. **Vergleichende Person:** Darf sie durch einen Zugang an der Bindung begünstigt sein? Der Text schließt es nicht aus.
   Ein falscher Vergleich lässt einen Entzug als bestätigt gelten.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `INVENTORY_CLEARED` und `STATES_COVERED` (`SPEC-034`) | Bleiben mit dem erneuten Start stimmig; PAM hält das Laufergebnis selbst fest |
| `BINDING_VIOLATION` in `SPEC-005` | Wartende Entzüge als Exposition stehen dort gleich; das Ende tritt mit demselben Zugang von selbst ein |
| Credential-Restore (LH-FA-07.a) | Kein Widerspruch: Er läuft über die Zugänge des Wegs `PAM`, nicht über die Zuordnung in der BLF |
| Nr. 2 und Nr. 3 | Kein Widerspruch |
| Zitierte Nummern von open-iam | Stimmen |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle; Zeilen über 120 Zeichen nur in Tabellen und Code |

## Nicht geprüft

- Der künftige Wortlaut von `open-iam:SPEC-428` Nr. 6; nach dem Commit dort ist erneut abzugleichen.
- Alles, was gegenüber `01de2d7` unverändert ist, außer wo die Änderung darauf wirkt.
- Die Umsetzung; es gibt noch keinen Code.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 2 |
| LOW | 5 |
| INFO | 1 |

## Verdikt

Die Auskunft von open-iam ist richtig übernommen. Vor dem Commit sind F-467 und F-468 zu beheben; F-467 braucht zuerst
die Antwort auf Frage 1. F-469 bis F-471 sind kurze Korrekturen und sollten mitgehen, F-472 und F-473 machen den Ablauf
für den Betreiber ausführbar. F-474 kann entfallen.
