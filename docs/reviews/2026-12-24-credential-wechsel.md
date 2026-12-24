# Review-Report: Wechsel eines Credentials — 2026-12-24

**Review-Art:** Plan — Prüfung der Änderungen an Spezifikation und Architektur gegen das Lastenheft, die Hard Rules, die
übrigen Stellen der Spezifikation und die zitierten Stellen von open-iam.

**Gegenstand** (uncommittet, Zweig `spec-passwortwechsel`, Basis `b4fb176`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `187783d0c7f4f6fa1e0a5c0308883799416d14212cce2634262083e8aff2c3d5` |
| `spec/architecture.md` | `813b2be479c7862d7a9ba1ba862167847514610e299c093568279af7fee3ce6c` |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, vor allem `LH-FA-07`, dazu `LH-FA-06`, `LH-FA-10`, `LH-FA-11`, `LH-FA-12`, `LH-FA-17`,
  `LH-FA-18`, `LH-QA-03`, `LH-QA-04` und `LH-QA-05`
- `AGENTS.md`, `harness/conventions.md`
- LH-FA-18.a und LH-FA-18.b sowie die Strukturen, die Vorgänge des Wegs `PAM` voraussetzen
- open-iam `49fccfb8a`: `open-iam:SPEC-095` f) und die Fundstellen zu `initialSecretClasses`
- Die vier Punkte unter „Offen“ in LH-FA-07.a sind bewusst offen und kein Finding.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Durchgespielte Abläufe

| Ablauf | Ergebnis |
|---|---|
| Normalfall, Ziel mit einem Wert | Geht auf, wenn die alte Generation gefahrlos prüfbar ist, sonst F-375 |
| Normalfall, Ziel mit mehreren Werten | Geht auf; Ausgang von `invalidate`: F-372; fremdes Credential: F-375 |
| Zeitüberschreitung, Wirkung vor der nächsten Prüfung | `check` zeigt die neue Generation: geht auf |
| Zeitüberschreitung, Wirkung zwischen letzter Prüfung und `lateUntil` | Geltender Wert wird vernichtet: F-370 |
| Folgewechsel, während ein alter Aufruf noch wirken kann | An derselben Bindung gesperrt: geht auf; nach Ablösung: F-381 |
| Fortsetzen mit `REPEAT` | Abweisung des zweiten Aufrufs: F-371 |
| Absturz in `PREPARING`, `READY`, `CHECKING`, `AWAITING_CONSUMERS` | Aufrufe wiederholbar: geht auf |
| Absturz in `CHANGING` | `UNRESOLVED`, dann Tabelle: geht auf bis auf F-370 |
| Absturz in `INVALIDATING` | Falsche Regel: F-372 |
| Absturz nach `COMPLETED` oder `FAILED`, vor `destroy` | Nacharbeit fehlt: F-389 |
| Verbraucher bleibt aus | Teilzustand gemeldet; mit `KEEP_PREVIOUS` bleibt der Vorgang offen: F-373 |
| Verdacht ohne laufenden Vorgang | Geht auf bis auf F-378 |
| Verdacht während eines laufenden Vorgangs | F-373, F-379 |
| Startpasswort (`INITIAL`), altes unbekannt | Geht auf, ohne das alte zu brauchen |
| Übernommenes Konto (`TAKEOVER`), altes unbekannt | Geht auf; bei `PARALLEL` beendet `invalidate` ohne `previous` alle anderen |
| Registriertes Konto ohne BLF-Anteil | Kein Beginn: F-385 |
| Ziel weist den Wert ab | Ziel unverändert, der Anlass hat keinen Träger: F-380 |
| Restore, Sicherung vor dem Schreibaufruf | `find` nennt die neue Generation, die Regeln überschneiden sich: F-382 |
| Restore, Sicherung nach dem Schreibaufruf | `UNRESOLVED`, Frist ab Restore: geht auf bis auf F-370 |
| Restore, Speicher nicht lesbar | Bleibt gesperrt, bis er wieder lesbar ist: geht auf |
| Restore, Speicher hat Generationen verloren | F-383 |
| Freigabesperre mitten im Vorgang | F-386 |
| Adaptersperre mitten im Vorgang | Kein Aufruf, Exposition; nach dem Aufheben geht es weiter |
| Neue Fassung der Konfiguration mitten im Vorgang | Vorgang endet mit seiner Fassung: geht auf |
| Neue Adapterversion oder Ablauf eines Nachweises mitten im Vorgang | F-374 |
| Stilllegung mit Rest, Vorgang offen | Geht auf nach LH-FA-18.b |
| Nachfolge mit anderem Speicher | F-390 |

## Findings — HIGH

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-370 | HIGH | Der Vorgang wird `FAILED`, ohne dass nach `lateUntil` noch einmal geprüft wird. Fall: `change` läuft in die Zeitüberschreitung, `lateUntil` ist 10:05. `check` um 10:04 zeigt neu `INVALID`, alt `VALID`. Um 10:04:30 wirkt der Aufruf. Um 10:05 gilt die Zeile als erfüllt, PAM setzt `FAILED` und lässt die neue Generation vernichten. Im Ziel gilt jetzt genau der vernichtete Wert, niemand kann sich mehr anmelden, und PAM hält die alte für geltend. Dasselbe gilt nach `PROCESS_ENDED` und in der Zeile darunter. | `LH-FA-07`, `LH-FA-12`, `LH-QA-04` | `spec/specification.md` · „Kann er nach `lateUntil` nicht mehr wirken, ist der Vorgang `FAILED`, und PAM verwirft die neue Generation“ (Z. 119) | Für beide Zeilen einen `check` verlangen, der nach `lateUntil` oder nach der zweiten Feststellung begonnen hat. Erst sein Ergebnis führt zu `FAILED` und `destroy` | Entscheidung auf einer Prüfung vor der letzten möglichen Wirkung |
| F-371 | HIGH | `REJECTED` beendet den Vorgang und verwirft die neue Generation, auch wenn ein früherer Aufruf desselben Vorgangs schon gewirkt hat oder noch wirken kann. Fall: Das erste `change` blieb ohne Antwort, hat aber gewirkt. Eine Person ordnet nach `REPEAT` ein zweites an. Das Ziel lehnt es ab, weil der Wert schon der geltende ist (Passworthistorie). `REJECTED` stimmt für diesen Aufruf. Schritt 4 setzt trotzdem `FAILED` und vernichtet den geltenden Wert. | `LH-FA-07`, `LH-QA-04`; `SPEC-043` | `spec/specification.md` · „und PAM lässt die neue Generation im Speicher verwerfen.“ (Z. 88) | Der Zweig gilt nur, wenn kein früherer Aufruf dieses Vorgangs ungeklärt ist. Sonst bleibt der Vorgang `UNRESOLVED`, und `check` entscheidet | Ergebnis eines Aufrufs gilt für den ganzen Vorgang |
| F-372 | HIGH | Für `invalidate` „gilt dasselbe wie in Schritt 4“; das passt weder bei `REJECTED` noch bei `UNKNOWN`. `REJECTED`: Der Vorgang wird `FAILED` und soll die neue, schon geltende Generation verwerfen; die alte gilt weiter, und der Vorgang ist endgültig beendet. `UNKNOWN`: Nach der Tabelle heißt neu `VALID` „Der Aufruf hat gewirkt; weiter mit Schritt 5“. Neu ist hier aber ohnehin `VALID`, über `invalidate` sagt das nichts. Fall: Verdacht, `PARALLEL`, `invalidate` ohne Antwort. PAM läuft über Schritt 5 wieder in Schritt 7 und ruft blind erneut auf. Nach `REJECTED` endet der Vorgang, und das kompromittierte Credential gilt weiter. | `LH-FA-07`, `LH-FA-10`, `LH-FA-12` | `spec/specification.md` · „Für den Ausgang von `invalidate` gilt dasselbe wie in Schritt 4“ (Z. 101); `spec/specification.md` · „Der Aufruf hat gewirkt; weiter mit Schritt 5“ (Z. 118) | Eigene Regel für `invalidate`: Maßgeblich sind `previous` und `others`. `REJECTED` lässt den Vorgang offen und die alte Generation als eskalierte Exposition stehen. Festlegen, wann ein weiterer Aufruf zulässig ist | Regel für einen anderen Aufruf übernommen |
| F-373 | HIGH | Ein Verdacht während eines laufenden Vorgangs wird nur vorgemerkt. Er beschleunigt nichts und hat keine Frist. Fall: Ein fälliger Wechsel (`DUE`, `PARALLEL`) steht in `AWAITING_CONSUMERS`, ein Verbraucher mit `KEEP_PREVIOUS` antwortet nie. Der Vorgang bleibt offen, solange niemand das Ende anordnet. Jetzt wird die alte Generation als kompromittiert gemeldet. Ein zweiter Vorgang entsteht nicht, die alte bleibt gültig. Weil der laufende den Anlass `DUE` trägt, gilt für ihn `completionTime` statt `maxRevocationTime`. Ebenso bei `GRANT_END`. Der offene Vorgang sperrt außerdem jede Herausgabe und die Nachfolge. | `LH-FA-10`, `LH-FA-07`; `SPEC-018` | `spec/specification.md` · „PAM merkt den Anlass vor.“ (Z. 79); `spec/specification.md` · „bei den letzten drei Anlässen länger als“ (Z. 155) | Ein vorgemerkter Anlass der letzten drei Arten macht den laufenden Vorgang ab sofort zu einem Entzug: kein Warten auf Verbraucher, `invalidate` sofort, Frist `maxRevocationTime` ab Entstehen des Anlasses. Danach folgt bei Bedarf der zweite Wechsel | Dringender Anlass hinter einem wartenden Vorgang |
| F-374 | HIGH | Ein begonnener Vorgang kann seine Nachweise verlieren, und neue zählen für ihn nie. `SPEC-006` lässt nur die beim Beginn freigegebenen zu, verlangt aber auch, dass sie nicht abgelaufen sind und die eingebundene Version nennen. Fall 1: Der Vorgang wartet Wochen auf einen Verbraucher oder auf `PROCESS_ENDED`, der Nachweis läuft ab; `invalidate` ist nie mehr zulässig. Fall 2: Die Adapterversion wechselt in `UNRESOLVED`; alte Nachweise nennen die falsche Version, neue waren beim Beginn nicht freigegeben. LH-FA-18.b, Schritt 5, sagt „sonst bleibt er gesperrt“. Fall 3: Nachfolge eines dauerhaft gesperrten Adapters mit offenem Vorgang. In allen Fällen verhindert der offene Vorgang jeden weiteren Wechsel, auch bei Verdacht. Auch „Fehlen im Ziel feststellen“ setzt ihn nicht auf `FAILED`. | `LH-FA-07`, `LH-FA-10`, `LH-FA-18`; `SPEC-006` | `spec/specification.md` · „für einen begonnenen Vorgang zählen die, die beim Beginn freigegeben waren“ (Z. 1516); `spec/specification.md` · „`evidence` und `configDigest` nennen die Nachweise und die Fassung, unter denen der Vorgang begann“ (Z. 1989) | Für `check` und `invalidate` eines begonnenen Vorgangs auch später freigegebene Nachweise derselben Fassung zulassen, nach Versionswechsel oder Nachfolge die der neuen. Einen Endzustand für einen Vorgang nennen, der nicht fortsetzbar ist und nachweislich nicht mehr wirken kann | Begonnener Vorgang ohne Ausweg |

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-375 | MEDIUM | Schritt 8 nennt nur den Erfolg. Was bei `others = PRESENT` oder `UNDETERMINED` oder bei alter Generation `VALID` oder `UNDETERMINED` folgt, fehlt. Fall 1 (`PARALLEL`): Jemand hat von Hand einen zweiten Schlüssel eingetragen. `invalidate` mit `previous` entfernt ihn nicht, der Vorgang wird nie `COMPLETED`. Fall 2 (`REPLACES`): Die alte Generation zu prüfen ist im Ziel ein Fehlversuch, der zur Kontosperre zählt. Der Adapter meldet dann nach `SPEC-043` `UNDETERMINED`, und der gewöhnliche Wechsel endet auf solchen Zielen nie. Für `others` leitet `SPEC-043` das Ergebnis aus `REPLACES` ab, für `previous` nicht. | `LH-FA-07`, `LH-FA-14` | `spec/specification.md` · „daneben gilt kein weiteres Credential derselben Art (`others = NONE`)“ (Z. 104); `spec/specification.md` · „ist es `NONE`, sobald `next` `VALID` ist“ (Z. 1938) | Einen Zweig für jedes andere Ergebnis nennen, samt Entscheidung über fremde Credentials. Bei nachgewiesenem `REPLACES` und `next = VALID` auch `previous` als `INVALID` gelten lassen, wenn der Nachweis für `CHANGE` das belegt | Prüfung ohne Nein-Zweig |
| F-376 | MEDIUM | `UNDETERMINED` bleibt ohne Ende `UNRESOLVED`, auch nach `lateUntil` und `PROCESS_ENDED`. Fall 1: `change` hat gewirkt, ein Verbraucher meldet sich weiter mit dem alten Passwort an, das Ziel sperrt das Konto. `check` ist `UNDETERMINED`, deshalb kein `promote`; der Speicher liefert weiter das alte, und der Verbraucher sperrt das Konto nach jedem Entsperren erneut. Fall 2: Das Konto wird während des Vorgangs gelöscht. Kein Credential ist mehr prüfbar; ein Vorgang in `READY` besteht Schritt 1 nie mehr, einer in `UNRESOLVED` endet nie. | `LH-FA-07`, `LH-QA-04` | `spec/specification.md` · „Bleibt `UNRESOLVED`“ (Z. 121) | Ein Ende nennen: Fehlt das Konto nachgelesen, endet der Vorgang. Bleibt die Prüfung nach dem Ende jeder möglichen Wirkung unbestimmt, ist ein weiterer Wechsel oder eine Feststellung im Ziel zulässig, ohne die neue Generation vorher zu vernichten | Zustand ohne Ende |
| F-377 | MEDIUM | Weist der Speicher `prepare` ab, bleibt der Vorgang in `PREPARING`; ein Ende oder ein Abbruch vor dem Schreibaufruf fehlt. Fall: Die Regel nennt ein `profile`, das der Speicher nicht kennt. `prepare` ist immer `REJECTED`. Der Betreiber gibt eine berichtigte Regel frei, für den begonnenen Vorgang zählt aber die alte Fassung. Der Vorgang sperrt das Credential, auch gegen einen Wechsel bei Verdacht. | `LH-FA-07`, `LH-FA-10` | `spec/specification.md` · „Gelingt er nicht, bleibt das Ziel unverändert (`CREDENTIAL_STORE_UNAVAILABLE`)“ (Z. 82) | `UNAVAILABLE` und `REJECTED` trennen: `REJECTED` beendet den Vorgang als `FAILED`. Einen Abbruch zulassen, solange kein Schreibaufruf festgehalten ist (Frage 3) | Kein Abbruch vor dem ersten Schreibaufruf |
| F-378 | MEDIUM | Schritt 6 und Schritt 7 widersprechen sich. Nach Schritt 6 wartet PAM bei `COMPROMISE`, `GRANT_END` und `TAKEOVER` auf keinen Verbraucher. Schritt 7 ruft `invalidate` ohne Ausnahme erst nach allen Bestätigungen oder `maxOverlap` auf und lässt bei `KEEP_PREVIOUS` die alte Generation gültig. Fall: Verdacht, `PARALLEL`, ein Verbraucher mit `KEEP_PREVIOUS` ist nicht erreichbar. Wer Schritt 7 folgt, lässt das kompromittierte Credential gelten. | `LH-FA-07`, `LH-FA-10` | `spec/specification.md` · „wartet PAM auf keinen Verbraucher“ (Z. 97); `spec/specification.md` · „Hat dann einer mit `KEEP_PREVIOUS` nicht bestätigt“ (Z. 100) | In Schritt 7 festlegen, ob `maxOverlap` und `KEEP_PREVIOUS` bei diesen Anlässen gelten, und es beim Freigeben der Regel anzeigen (Frage 2) | Zwei Schritte widersprechen sich |
| F-379 | MEDIUM | Ein Wechsel erfüllt jeden Anlass, der vor seinem Schreibaufruf entstand. Der neue Wert entsteht aber schon mit `prepare`. Fall: Ein fälliger Wechsel liegt in `READY` und wartet Tage wegen einer Freigabesperre. Dann wird gemeldet, dass Werte aus dem Speicher abgeflossen sind. PAM setzt den schon erzeugten, ebenfalls bekannten Wert, und der Verdacht gilt als erledigt. | `LH-FA-07`, `LH-FA-10` | `spec/specification.md` · „ein abgeschlossener Wechsel erfüllt nur Anlässe, die vor seinem Schreibaufruf entstanden sind“ (Z. 79) | Für `COMPROMISE` zählt nur ein Wechsel, dessen Wert nach dem Anlass erzeugt wurde; ein Vorgang vor dem Schreibaufruf endet dann, und ein neuer beginnt mit neuer Generation | Falscher Erfolg durch vorab erzeugten Wert |
| F-380 | MEDIUM | Nach `FAILED` ist nicht festgelegt, was mit dem Anlass geschieht. Nur eine Tabellenzeile sagt „der Anlass bleibt offen“. Eine Struktur für das Credential selbst mit geltender Generation, deren Alter, Sperre und offenen Anlässen fehlt; `pendingReasons` steht am beendeten Vorgang. Fall: Verdacht, das Ziel weist den Wert wegen einer Passwortregel ab, der Vorgang ist `FAILED`. Ob und wann ein neuer beginnt, steht nicht da, und das alte Passwort gilt. Umgekehrt kann ein automatischer Neubeginn dieselbe Abweisung endlos wiederholen. Für „ein weiterer Wechsel ist zulässig“ und „ein neuer Wechsel der Ausweg“ gibt es keinen passenden Anlass. | `LH-FA-07`, `LH-FA-10`; `SPEC-045` | `spec/specification.md` · „der Anlass bleibt offen“ (Z. 119); `spec/specification.md` · „Nach dem Abgleich ist ein neuer Wechsel der Ausweg“ (Z. 147) | Eine Struktur für das Credential aufnehmen, die offene Anlässe mit Zeitpunkt hält. Festlegen, wann PAM nach `FAILED` von selbst neu beginnt und wann eine Person entscheidet (Frage 4) | Offener Anlass ohne Träger |
| F-381 | MEDIUM | Ein mit `REPEAT` wiederholter Aufruf kann noch wirken, wenn der Vorgang schon `COMPLETED` ist. Für einen Folgewechsel desselben Credentials ist das geregelt, für Stilllegung und Nachfolge nicht: Offen ist dort nur ein Vorgang außer `COMPLETED` und `FAILED`, und LH-FA-18.b schützt den Bereich nur vor einem ungeklärten. Fall: Zwei Aufrufe, `check` zeigt die neue Generation, der Vorgang ist `COMPLETED`. Die Bindung wird abgelöst, die neue setzt eine weitere Generation. Danach wirkt der zweite alte Aufruf und setzt den früheren Wert wieder ein, der im Speicher schon vernichtet ist. | `LH-FA-07`, `LH-FA-18` | `spec/specification.md` · „Offen ist ein Vorgang in jedem Zustand außer `COMPLETED` und `FAILED`“ (Z. 150); `spec/specification.md` · „Solange er noch wirken kann, gibt PAM im selben Bereich keine neue Bindung frei“ (Z. 1148) | Für Stilllegung, Nachfolge und Freigabe im selben Bereich zählt auch ein beendeter Vorgang, solange einer seiner Aufrufe noch wirken kann | Verspäteter Aufruf nach dem Abschluss |
| F-382 | MEDIUM | Die Regeln nach einem Restore überschneiden sich und lassen Schritte aus. Fall: Sicherung mit Generation 5; danach setzte ein Vorgang 6, vor `promote` fiel PAM aus. Nach Punkt 1 übernimmt PAM 6 als geltende. Nach Punkt 2 ist derselbe Vorgang `UNRESOLVED`. Folgt PAM Punkt 1, fehlt `promote`: Der Speicher führt 5 weiter als `CURRENT`, Verbraucher lesen den alten Wert. Bei `PARALLEL` gilt 5 im Ziel weiter; „verbraucht“ beendet sie nicht. Für Punkt 2 fehlen im wiederhergestellten Stand Anlass, Regelfassung und Nachweise, die `SPEC-045` verlangt. | `LH-FA-17`, `LH-FA-07` | `spec/specification.md` · „Kennt der Speicher eine höhere Generation und nimmt das Ziel sie an, übernimmt PAM sie als geltende“ (Z. 142); `spec/specification.md` · „dessen Generation PAM nicht kennt, ist `UNRESOLVED`“ (Z. 144) | Eine Reihenfolge festlegen: erst klären, dann `promote`, dann die frühere im Ziel beenden, wie in den Schritten 5 bis 8. Sagen, mit welchem Anlass, welcher Regel und welchen Nachweisen PAM den verlorenen Vorgang nachbildet | Wiederaufnahme unvollständig |
| F-383 | MEDIUM | Hat auch der Speicher Generationen verloren, erkennt PAM einen noch laufenden Aufruf nicht. Fall: Sicherung mit Generation 5; kurz vor dem Ausfall ging `change` für 6 hinaus. Der Speicher wurde entgegen der Pflicht mit zurückgesetzt oder antwortet `ABSENT`. PAM kennt 6 nicht und hat nichts, was `UNRESOLVED` wäre. Ein neuer Wechsel setzt wieder eine 6. Danach wirkt der alte Aufruf und setzt einen Wert, den niemand mehr kennt. Der Text regelt nur einen nicht lesbaren Speicher; `ABSENT` und ein älterer Stand fehlen. Auch wird die Nummer wiederverwendet. | `LH-FA-17`, `LH-QA-04` | `spec/specification.md` · „Gilt keine bekannte Generation oder ist der Speicher nicht lesbar“ (Z. 146); `spec/specification.md` · „Die nächste Nummer liegt über jeder, die PAM oder der Speicher kennt“ (Z. 148) | Nach jedem Restore je Credential mindestens `lateEffectBound` ab dem Restore warten, ohne Frist bis `PROCESS_ENDED`. Nennt der Speicher weniger, als der Sicherungsstand kennt, ist das `CREDENTIAL_STATE_UNKNOWN`; die Regel für die nächste Nummer daran anpassen | Verlust beider Aufzeichnungen |
| F-384 | MEDIUM | `GRANT_END` wechselt ohne Rücksicht auf andere Grants am selben Konto; nur `DUE` wartet auf sie. Fall: A und B nutzen dasselbe Konto. As Grant endet um 10 Uhr, der Wechsel läuft sofort, B verliert mitten in einer genehmigten Arbeit den Zugang. Die Wechselregel hat kein Feld, das diesen Vorrang autorisiert oder anzeigt. | `LH-FA-11` („nur im ausdrücklich autorisierten Umfang andere Bedarfe übersteuern“) | `spec/specification.md` · „Ein Grant endet, dessen Empfänger den Wert kennen kann“ (Z. 59) | Entscheidung des Auftraggebers (Frage 1). Das Ergebnis gehört in die Regel und wird beim Freigeben angezeigt. Wartet der Wechsel, bleibt As Kenntnis eskalierte Exposition | Entzug trifft anderen Bedarf |
| F-385 | MEDIUM | Für ein vorhandenes Konto an einer Bindung ohne BLF-Anteil gibt es keinen ersten Anlass. `INITIAL` verlangt eine verifizierte Anlage, `TAKEOVER` eine Übernahme, beides läuft über die BLF; `DUE` braucht eine Generation, deren Alter PAM kennt. Auch woher PAM dort `targetIdentity` hat, steht nicht da: Es gibt keinen Connector und nicht zwingend eine Vorschauabfrage. Fall: Ein reiner Credential-Adapter wird eingebunden, der Betreiber registriert ein bestehendes Dienstkonto. PAM wechselt es nie, außer jemand meldet einen Verdacht. | `LH-FA-18` („Happy Path (externer Adapter)“), `LH-FA-01`, `LH-FA-07` | `spec/specification.md` · „Ein vorhandenes Konto ist übernommen“ (Z. 60); `spec/specification.md` · „`targetIdentity` ist die stabile Kennung des Kontos“ (Z. 1928) | Einen Anlass für die erste Aufnahme eines registrierten Kontos nennen und festlegen, wer die stabile Kennung liefert und prüft | Weg ohne Beginn |
| F-386 | MEDIUM | Welche Wirkung eine Freigabesperre auf einen schon begonnenen Vorgang hat, ist offen. Schritt 1 nennt Freigabesperren nicht, die Tabelle sagt für `DUE` und `INITIAL` nur „wartet“. Fall: Ein fälliger Wechsel mit `PARALLEL` hat die neue Generation gesetzt, dann entsteht eine Freigabesperre, die länger bleibt. Wartet auch `invalidate`, gilt die alte Generation über `maxOverlap` hinaus, obwohl dieser Aufruf nur einschränkt. | `LH-FA-07`, `LH-FA-10`; LH-FA-18.a, „Wirkung einer Freigabesperre“ | `spec/specification.md` · „wartet; die Überschreitung wird gemeldet“ (Z. 58) | In Schritt 1 je Aufruf festlegen: Eine Freigabesperre hält bei `INITIAL` und `DUE` allein `change` an; `check`, `promote` und `invalidate` laufen weiter | Sperre mitten im Vorgang |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-387 | LOW | `lateUntil` zählt ab dem Beginn des Aufrufs; festgehalten wird `CHANGING` vor dem Aufruf. Hält der Prozess danach an, geht der Aufruf später hinaus, und die Frist endet zu früh. `deadline` in `RotationCall` könnte das begrenzen, seine Bedeutung steht nirgends. Die Frist belegt zudem nur der Nachweis für `CHANGE`, sie gilt aber auch für `invalidate`. | `LH-QA-04`, `LH-QA-05` | `spec/specification.md` · „`lateUntil` ist der Beginn des Aufrufs zuzüglich“ (Z. 123); `spec/specification.md` · „`CHANGE` belegt `mode` und diese Frist“ (Z. 1925) | `deadline` festlegen: Danach beginnt der Adapter keinen Schreibaufruf mehr; `lateUntil` zählt ab `deadline`. Den Nachweis auf `INVALIDATE` ausdehnen | Beginn der Frist ungenau |
| F-388 | LOW | In der Wechselregel sind Randfälle offen. `latestAge` darf neben `maxAge` fehlen; dann wartet ein fälliger Wechsel bei sich ablösenden Grants ohne Ende. Der Beginn von `maxOverlap` ist nicht genannt; zählt er ab `change` und gelingt `promote` erst später, endet die alte Generation, bevor ein Verbraucher die neue lesen konnte. Wechselt eine neue Adapterversion von `PARALLEL` zu `REPLACES`, bleibt eine Regel mit `KEEP_PREVIOUS` in Kraft, die das Ziel nicht mehr hält. Was mit bestehenden Generationen geschieht, wenn eine neue Regelfassung einen anderen `storeId` nennt, fehlt. | `LH-FA-07`; `SPEC-044` | `spec/specification.md` · „ohne `maxAge` gibt es keinen fälligen Wechsel und kein `latestAge`“ (Z. 1956); `spec/specification.md` · „Bei `REPLACES` ist `maxOverlap` 0“ (Z. 1958) | `latestAge` mit `maxAge` zur Pflicht machen, `maxOverlap` ab gelungenem `promote` zählen, die Regel bei geändertem `mode` erneut prüfen, den Wechsel des Speichers regeln oder ausschließen | Randfälle der Regel |
| F-389 | LOW | `destroy` folgt erst nach dem Endzustand. Fällt PAM dazwischen aus oder ist der Speicher nicht erreichbar, holt es niemand nach; der Neustart regelt nur Vorgänge, die noch fortzusetzen sind. Ebenso fehlt, was nach `REJECTED` von `promote` gilt: Bei Verdacht und `PARALLEL` beginnt Schritt 7 dann nicht, und die alte Generation gilt weiter. | `LH-FA-06`, `LH-FA-07` | `spec/specification.md` · „Danach lässt PAM frühere Generationen im Speicher vernichten“ (Z. 105); `spec/specification.md` · „auch dieser Aufruf ist wiederholbar“ (Z. 91) | Ausstehendes `destroy` festhalten und bis zum Erfolg wiederholen. Für `promote` = `REJECTED` einen Zweig nennen; bei den letzten drei Anlässen `invalidate` nicht an `promote` hängen | Nacharbeit ohne Träger |
| F-390 | LOW | Nennt die Regel der neuen Bindung einen anderen Speicher, beginnt sie nach einer Nachfolge mit `TAKEOVER`, also sofort und ohne Rücksicht auf laufende Grants. LH-FA-18.b sagt für die Nachfolge zu: „Bestehende Zugriffe bleiben ohne Unterbrechung.“ | LH-FA-18.b; `LH-FA-11` | `spec/specification.md` · „sonst beginnt die neue mit dem Anlass `TAKEOVER`“ (Z. 152) | Die Unterbrechung dort als Ausnahme nennen und im Freigabeantrag anzeigen, oder den Wechsel auf laufende Grants warten lassen | Zusage an zweiter Stelle gebrochen |
| F-391 | LOW | Ein Verdacht, der nach der Sicherung gemeldet, aber noch nicht durch einen Wechsel erledigt war, geht mit dem Restore verloren. Der Speicher zeigt keine höhere geltende Generation, der Abgleich nennt den Fall nicht, und das kompromittierte Credential gilt wieder als in Ordnung. | `LH-FA-17`, `LH-FA-10` | `spec/specification.md` · „Credential-Generationen, Sitzungen, Übernahmen, aufgegebene Zuordnungen, Stilllegungen mit Rest und Feststellungen“ (Z. 831) | Offene Anlässe, vor allem `COMPROMISE`, in den Abgleich nach „Restore“, Nr. 2, aufnehmen | Aufzählung unvollständig |
| F-392 | LOW | Zum Weg der Referenzen fehlen Angaben. Schritt 3 hält die Referenz fest, `RotationOperation` hat dafür kein Feld. Wie der Adapter an `SecretProvider` kommt, steht nicht da; die Spezifikation nennt als Übergabe beim Erzeugen nur `AdapterInstanceLookup`. Nach dem zitierten Vertrag stehen Referenzen in der Bindung des Betreibers, die des Speichers entstehen aber im Betrieb. Scheitert `resolve` vor dem Schreibaufruf, ist nicht gesagt, ob das `REJECTED` oder `UNKNOWN` ist; als `UNKNOWN` ohne Frist brauchte ein nie gesendeter Aufruf zwei Personen. | `LH-QA-03`; `open-iam:SPEC-095` f) | `spec/specification.md` · „hält die Referenz fest“ (Z. 81); `spec/specification.md` · „Der Adapter löst die Referenzen über `SecretProvider` auf“ (Z. 1939) | Das Feld ergänzen oder auf `find` verweisen. Übergabe und Umfang von `SecretProvider` festlegen, sodass ein Adapter nur die Referenzen seines Aufrufs auflöst. Ein Fehler vor dem Absenden ist `REJECTED` | Übergabe der Referenz offen |
| F-393 | LOW | Die Architektur zieht den neuen Weg nicht überall nach. Der Absatz zum Klartext nennt nur die Grenze zwischen Adapter und Empfänger; beim Wechsel kreuzt der Wert auch die zwischen Speicher und Adapter und die zum Ziel. Die Fehlerzeile zum Speicher beschreibt nur den Ausfall vor dem Schreibaufruf, nicht den vor `promote`. Im Komponentendiagramm fehlt der Datenaustausch zwischen Adapter und Zugangsdaten, den das Sequenzdiagramm zeigt. | `LH-QA-03`; Maintainability | `spec/architecture.md` · „kreuzt die Grenze zwischen Adapter und Empfänger“ (Z. 380); `spec/architecture.md` · „`ARC-006` beginnt keinen Schreibaufruf im Ziel“ (Z. 340) | Absatz, Fehlerzeile und Diagramm ergänzen | Sicht unvollständig |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-394 | INFO | Der Einstieg nennt Passwort und Schlüssel, `profile` beschreibt aber nur Länge und Zeichen. Ziele, die ihr Credential selbst erzeugen, etwa für API-Schlüssel, passen nicht zu „Erst sichern, dann setzen“. Beides ist als Grenze nicht genannt. | `LH-FA-07` | `spec/specification.md` · „einer beim Betreiber benannten Vorschrift für Länge und Zeichen“ (Z. 1890) | Grenze nicht genannt |
| F-395 | INFO | Für die neuen Verträge sind noch keine Prüffälle beschrieben, vor allem negative: verspätete Wirkung, `REJECTED` bei wiederholtem Aufruf, Kontosperre durch `check`, markiertes Testsecret in Fehlern. Das Lastenheft verlangt solche Nachweise. | `LH-FA-18`, `LH-QA-03`, `LH-QA-04` | `spec/specification.md` · „Jeder schreibende Aufruf ändert höchstens einmal und wird im Adapter nicht wiederholt“ (Z. 1903) | Prüffälle ausstehend |

## Fragen an den User

Die vier Punkte unter „Offen“ bleiben unverändert offen. Zusätzlich fehlen dort diese Entscheidungen:

1. Darf das Ende eines Grants ein gemeinsam genutztes Konto sofort wechseln, obwohl ein anderer gültiger Grant den Wert
   gerade nutzt? Oder wartet der Wechsel, und wie lange höchstens? (F-384)
2. Heben ein Verdacht, das Ende eines Grants und eine Übernahme die Zusage `KEEP_PREVIOUS` eines Verbrauchers auf?
   (F-378)
3. Wer darf einen Vorgang vor dem ersten Schreibaufruf abbrechen, und genügt eine Person? (F-377)
4. Wer darf nach einem gescheiterten Wechsel oder bei unbekanntem Zustand einen neuen anordnen, der kein Verdacht ist?
   (F-380)
5. Wer darf einen Vorgang beenden, dessen Ausgang sich nicht prüfen lässt, und wie viele Personen sind dafür nötig?
   (F-374, F-376)
6. Wer darf eine geltende Wechselregel zurückziehen? Danach wechselt PAM das Credential nicht mehr, auch nicht bei
   Verdacht.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Umfang gegenüber `spec/lastenheft.md` | Der Entwurf erweitert es nicht; Speicher und Verbraucher bleiben extern |
| Kein Klartext in den Strukturen | `SPEC-042` bis `SPEC-045` und die Codes tragen keinen Wert; Audit nennt weder Wert noch Referenz |
| Kein Weg zurück | Kein Schritt setzt eine frühere Generation bewusst wieder ein; Ausnahme durch verspätete Wirkung: F-381 |
| Bezüge in LH-FA-18.a, `SPEC-001` und `SPEC-017` | Ohne Befund; `open-iam:SPEC-095` f) enthält `SecretRef` und `SecretProvider` |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle; Zeilen über 120 Zeichen nur in Tabellen und Code |
| Kennungen | `SPEC-042` bis `SPEC-050` sind neu und fortlaufend |
| `make gates` | Grün, vor und mit diesem Report |

## Nicht geprüft

- Die Umsetzung; es gibt noch keinen Code.
- open-iam über die genannten Stellen hinaus.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 5 |
| MEDIUM | 12 |
| LOW | 7 |
| INFO | 2 |

## Verdikt

Nicht bereit zum Commit. F-370 und F-371 können den einzigen geltenden Wert vernichten. F-372 und F-373 lassen ein
kompromittiertes Credential gültig, F-374 sperrt jeden weiteren Wechsel. Diese fünf sind vorher zu beheben, ebenso die
MEDIUM-Findings. F-377, F-378, F-380 und F-384 hängen an den Fragen 1 bis 4.
