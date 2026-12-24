# Review-Report: Zweitprüfung zur Herausgabe von Credentials — 2026-12-24

**Review-Art:** Plan und Spezifikation — Nachprüfung der Korrekturen zu F-588 bis F-607
in Spezifikation, Architektur und [ADR-0001](../plan/adr/0001-modulschnitt.md), gegen Lastenheft,
Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `herausgabe-entwurf`, Basis `69434f4`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `52c5eda31555ebed9ad0c4756ce64b5f57904cdc1fda1b134d035349718dc8c7` |
| `spec/architecture.md` | `a13052b44ae41ff5efb6d195678e9e7de1f20032c05ee0b2c6b215a432f796d7` |
| `spec/specification.md` | `0107d43ba14be0ef579f233cd448d2fa8fb6d2c9bd3a008644a91714d17dc807` |

**Vertrag:** open-iam `061dc64fe`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-herausgabe-entwurf` und der Prüfauftrag samt der Entscheidung des Users zu Workloads
- `spec/lastenheft.md`; `AGENTS.md`
- Aus der Spezifikation LH-FA-07.a, die Teile zum Weg `PAM` aus LH-FA-18.a und LH-FA-18.b, `SPEC-006`, `SPEC-039`,
  `SPEC-044`, `SPEC-045`, `SPEC-051`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-588 | behoben | Übergaben enden als `FAILED`, die Lease bleibt eigens offen; `EXPOSURE_END` setzt sie auf `ENDED` |
| F-589 | behoben | Der Adapter prüft das Ende im Ziel; `BY_LEASE` gibt ihm Konto und Klasse. Die Abweichung trägt |
| F-590 | behoben | Restore Nr. 4 wartet auf späte Ausgaben. Rest: F-612 |
| F-591 | behoben | Prüfung und Festhalten sind eine unteilbare Einheit, auch bei `ISSUING` |
| F-592 | behoben | Es zählt je Empfänger. Die mitgezogene Änderung an `GRANT_END` ist richtig; Rest bei Verbrauchern: F-609 |
| F-593 | behoben | `GRANT_END` wartet nur auf Grants, die den Wert verwenden oder kennen lassen |
| F-594 | behoben | Geprüft werden `mode`, Nachweise und gescheiterte schützende Anlässe |
| F-595 | behoben | `SPEC-006` und LH-FA-18.b nennen `FIND` und `REVOKE`. Rest: F-616 |
| F-596 | teilweise | Workloads sind Empfänger mit geprüftem Nachweis. Die Begünstigung gilt nur in LH-FA-06.a: F-608 |
| F-597 | behoben | Fassung vom Beginn, sonst `maxEnvironmentAge`. Neuer Widerspruch: F-614 |
| F-598 | behoben | Verweis auf LH-FA-18.a |
| F-599 | behoben | Übergaben werden nachgebildet, `unknownHolders` ist neu. Reste: F-610, F-613 |
| F-600 | behoben | Zweck, Bindung, Grant und `requestId` stehen in Anforderung und `HandoverInfo` |
| F-601 | behoben | `ALL` ist auf Installation und Adapterinstanz begrenzt |
| F-602 | behoben | Eine berechtigte Person ordnet das Ende an. Hinweis: F-618 |
| F-603 | behoben | Frist, `complete = true` und Kennung in `exposures` sind genannt |
| F-604 | behoben | Beide sehen, wer den geltenden Wert kennen kann |
| F-605 | behoben | Schemas und `SPEC-003` stimmen überein |
| F-606 | behoben | PAM zeigt den Hinweis; bei einer Lease heißt Verdacht Widerruf |
| F-607 | behoben | Der Ablauf zeigt die zweite Prüfung und den Widerruf |

## Die Fragen des Auftrags

- **Neue Fehler durch die Korrekturen?** Ja: F-609 (a) durch „ein anderer“, F-610 durch `unknownHolders`, F-614 durch
  die Fassung vom Beginn.
- **Tragen die Änderungen auch ohne Herausgabe?** Ja. Ohne Herausgabe warten `GRANT_END` und `maxGrantWait` weiter auf
  Grants, die den Wert verwenden; die Erweiterungen in `SPEC-006` und LH-FA-18.b betreffen allein Leases. Offen ist nur
  der Verbraucher, der zugleich Empfänger ist (F-609).
- **Hat jeder Zustand einen Ausgang?** Im Regelfall ja. Ausnahmen: gescheiterter Ersatz (F-611), unvollständiges `find`
  nach einem Restore (F-612), Ausfall eines von mehreren Prozessen (F-615).
- **Workloads:** Nachweis und Gleichheit zweier Empfänger tragen. Zuordnung und Begünstigung greifen zu kurz (F-608),
  das Verhältnis zu Verbrauchern ist offen (F-609).
- **Kann eine Person über einen Workload denselben Wert erhalten?** Nicht über PAM: Für einen Workload fordert keine
  Person an, und er braucht einen eigenen Grant und Nachweis. Bei `EXCLUSIVE` zählt er als anderer. Wer ihn betreibt,
  kann den Wert dort lesen; das verhindert PAM nicht, und deshalb gelten die Zugeordneten als begünstigt.
- **Stimmen die Dokumente überein?** Architektur und ADR ja. In den Schemas bleiben Kleinigkeiten (F-617).

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| Absturz nach `issue`, Lease wird gefunden | `FAILED`, Lease offen bis `ENDED`, danach neue Anforderung: geht auf |
| Der Dienst löscht die beendete Lease | Adapter belegt das Ende im Ziel: geht auf |
| Ein Empfänger, zwei Grants, einer endet | Wechsel wartet, der neue Wert über den anderen Grant erfüllt den Anlass: geht auf |
| Ablösung von A durch B, `EXCLUSIVE` | Wechsel beginnt sofort: geht auf |
| Konto mit Verbraucher, `EXCLUSIVE` | Nie herausgegeben oder still geteilt: F-609 |
| Workload ist Verbraucher und Empfänger, Grant endet | Anlass bleibt offen: F-609 |
| Zugeordnete Person gibt einen Wechsel auf | Nicht erkannt: F-608 |
| Restore nach Herausgabe einer unbekannten höheren Generation | Kenntnis gilt zu früh als beendet: F-610 |
| Restore bei Übergabe in `ISSUING` | Zwei Regeln: F-613 |
| Regel zurückgezogen, Lease läuft | Fristen der alten Fassung: geht auf |
| Regel zurückgezogen vor dem Verbrauchen | Widerspruch: F-614 |
| Ersatz scheitert am Speicher | Kein weiterer Ersatz: F-611 |
| Stilllegung ohne Nachfolge, Lease offen | Grants enden, Widerruf, sonst eskalierte Exposition: geht auf |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-608 | MEDIUM | **Fehler: Wer einem Workload zugeordnet ist, gilt nur in LH-FA-06.a als begünstigt.** Der Satz steht im Absatz zur Herausgaberegel und gilt „im ganzen Verfahren“. LH-FA-07.a und LH-FA-18.a nutzen die Definition aus „Fehlen im Ziel feststellen“, und die kennt nur Grants, Sitzungen und Übergaben von Personen. Fall: P ist dem Workload W zugeordnet, der den Wert erhalten hat. Der Grant von W endet, der Wechsel scheitert. P gibt eine neue Wechselregel frei oder den Vorgang als eine der zwei nicht begünstigten Personen auf. Dazu kommt: Die Zuordnung hält PAM nur an der Übergabe fest, Stand Anforderung. Wer später zugeordnet wird oder wessen Workload noch nichts angefordert hat, ist auch in LH-FA-06.a nicht erkennbar, etwa beim Freigeben der Herausgaberegel zu einem beantragten Grant. | Entscheidung des Users zu F-596; `LH-FA-03`, `LH-QA-02`; `SPEC-039` | `spec/specification.md` · „Ist der Empfänger ein Workload, ist es jede Person, die ihm zugeordnet ist“ (Z. 54); `spec/specification.md` · „ebenso die Person einer offenen Sitzung oder Übergabe“ (Z. 960); `spec/specification.md` · „dem Workload beim Anfordern zugeordneten Personenkennungen“ (Z. 2846) | Den Satz in die Definition in LH-FA-18.a setzen: „Ist das Subjekt ein Workload, ist begünstigt, wer ihm jetzt oder nach einer festgehaltenen Übergabe zugeordnet ist.“ Die Anwendung liefert die jetzige Zuordnung zu jeder solchen Prüfung. Ist sie nicht lesbar, nimmt PAM die Handlung nicht an | Reichweite der Definition |
| F-609 | MEDIUM | **Fehler: Verhältnis zu Verbrauchern ist offen.** Ein Verbraucher der Wechselregel erhält jede Generation. (a) `EXCLUSIVE` stellt jetzt auf „ein anderer“ ab, nicht mehr auf „ein anderer Empfänger“. Zählt der Verbraucher, gibt PAM an einem Konto mit Verbraucher nie etwas heraus, denn er hat keinen Grant, der endet. Zählt er nicht, nutzen er und der Empfänger denselben Wert gemeinsam, ohne dass jemand das angenommen hat. (b) Ein Workload ist Verbraucher und zugleich Empfänger. Sein Grant endet, PAM wechselt, und er erhält den neuen Wert als Verbraucher. Danach ist `GRANT_END` nach dem Wortlaut nicht erfüllt, PAM wechselt noch einmal mit demselben Ergebnis, und der Anlass bleibt auf Dauer offen und eskaliert. Er sperrt dann auch jede Herausgabe an andere. | Entscheidung 5 des Users; `LH-FA-06`, `LH-FA-07` | `spec/specification.md` · „solange ein anderer die geltende Generation kennen kann“ (Z. 101); `spec/specification.md` · „wenn der Empfänger den neuen Wert nicht oder allein durch einen anderen gültigen Grant“ (Z. 280); `spec/specification.md` · „Ein **Verbraucher** ist ein System, das sich mit dem Credential anmeldet“ (Z. 218) | (a): „Ein Verbraucher der Wechselregel, der nicht selbst der Empfänger ist, zählt als anderer. Ein Konto mit Verbrauchern verlangt deshalb `SHARED`; die Begründung nennt sie.“ PAM weist `EXCLUSIVE` für ein solches Konto bei der Freigabe ab; kommt ein Verbraucher später hinzu, gilt `CREDENTIAL_IN_USE`. (b): „… allein durch einen anderen gültigen Grant oder als Verbraucher der Regel erhalten hat“ | Zwei Rollen, ein Wert |
| F-610 | MEDIUM | **Fehler: `unknownHolders` endet zu früh.** Jeder abgeschlossene Wechsel setzt es zurück, auch einer, dessen Wert schon vor dem Restore bestand. Fall: Die Sicherung kennt Generation 5. In der verlorenen Zeit wurde auf 6 gewechselt, 6 war schon geltend und wurde herausgegeben; an wen, ist nicht belegt. Nach dem Restore bildet PAM den Vorgang zu 6 nach und schließt ihn ab. Damit fällt `unknownHolders`, und auch `GRANT_END` gilt als erfüllt. Der Unbekannte kennt 6 aber weiter, und `EXCLUSIVE` gibt den Wert an den Nächsten heraus. | Entscheidung 8 des Users; `LH-FA-17`, `LH-FA-10`; `SPEC-051` | `spec/specification.md` · „Es endet mit dem abgeschlossenen Wechsel“ (Z. 179); `spec/specification.md` · „Ein abgeschlossener Wechsel setzt es zurück“ (Z. 2800); `spec/specification.md` · „bildet es ihn mit der `operationId` aus dem Speicher als `UNRESOLVED` nach“ (Z. 490) | Wie bei `COMPROMISE`: „Es endet erst mit einem abgeschlossenen Wechsel, dessen Wert nach dem Restore erzeugt wurde.“ Dasselbe in `SPEC-051` und in LH-FA-07.a, „Offene Anlässe“, für den Anlass `GRANT_END`, den der Restore geöffnet hat | Exposition verschwindet |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-611 | LOW | **Fehler.** Ein gescheiterter Ersatz verbraucht das Recht auf Ersatz. Zu jeder Übergabe gibt es höchstens einen; `SPEC-054` nimmt `FAILED` nicht aus. Fall: Der Ersatz ist genehmigt, der Speicher ist kurz nicht erreichbar, die neue Übergabe ist `FAILED`. Ein weiterer Ersatz ist unzulässig, und der Empfänger wartet auf einen Wechsel, den nichts auslöst. Offen ist auch, wo die Genehmigung steht, solange es die neue Übergabe noch nicht gibt. | `LH-FA-06` (autorisierter Ersatz); `SPEC-054` | `spec/specification.md` · „Zu jeder Übergabe gibt es höchstens einen Ersatz“ (Z. 2857); `spec/specification.md` · „Der Ersatz ist eine neue Übergabe mit neuer `requestId`“ (Z. 160) | „… höchstens einen Ersatz, der verbraucht oder offen ist.“ Dazu: Die Anforderung des Ersatzes nennt `replaces`; die Genehmigung nennt deren `requestId` und liegt vor dem Beschaffen des Werts vor. Nach `FAILED` verlangt ein neuer Versuch eine neue Genehmigung | Sackgasse |
| F-612 | LOW | **Fehler.** Restore Nr. 4 kann ohne Ausgang bleiben. Liefert `find` nie `complete = true`, etwa weil der Dienst abgebaut ist, schließt nichts den Abgleich ab, und die Bindung gibt auf Dauer auch keine verwalteten Credentials heraus. Außerdem fehlt, dass Nr. 3 und 4 nur für Klassen mit `issues` gelten; sonst wartet eine Bindung ohne dynamische Credentials auf `PROCESS_ENDED`. | `LH-FA-17` | `spec/specification.md` · „Bleibt es unvollständig, ist das unbekannte Exposition, und PAM eskaliert sie“ (Z. 186); `spec/specification.md` · „bis es abgeschlossen ist, gibt PAM an der betroffenen Bindung nichts heraus“ (Z. 172) | „Nr. 3 und 4 gelten je Klasse mit `issues`. Bleibt `find` unvollständig, schließen auch zwei nicht begünstigte Personen den Abgleich ab, mit `EXPOSURE_END` für Bindung und Klasse, sobald kein Aufruf mehr wirken kann.“ `SPEC-054` lässt diese Angabe in `exposures` schon zu | Kein Ausgang |
| F-613 | LOW | **Fehler.** Restore Nr. 3 sagt nicht, was für Übergaben gilt, die die Sicherung kennt. Fall: Sie steht dort in `ISSUING`, der Grant ist belegt. Nach „Neustart“ und „Unbekannte Ausgabe“ ist sie `FAILED`, und die Lease wird widerrufen. Nach Nr. 3 bleibt die Lease an einer nachgebildeten Übergabe in `UNCONFIRMED` bestehen. Ein belegter Grant belegt nicht, dass der Empfänger den Wert erhalten hat. | `LH-FA-17`, `LH-FA-12` | `spec/specification.md` · „Eine mit belegtem gültigem Grant hält es an einer nachgebildeten Übergabe fest“ (Z. 182) | „Kennt PAM die Übergabe, bleibt die Lease an ihr; ist sie `UNRESOLVED`, gilt ‚Unbekannte Ausgabe‘. Nur für eine unbekannte mit äußerem Nachweis von Übergabe und gültigem Grant bildet PAM eine nach. Jede andere Lease widerruft es.“ | Zwei Regeln für einen Fall |
| F-614 | LOW | **Fehler.** Zwei Aussagen zur zurückgezogenen Regel widersprechen sich. Für eine begonnene Übergabe gilt bis zu ihrem Ende die Fassung vom Beginn; nach Schritt 4 scheitert sie, wenn sich die Regel ändert. Fall: Die Regel wird zwischen Anforderung und Verbrauchen zurückgezogen. | Entscheidung 2 des Users; `SPEC-053` | `spec/specification.md` · „gilt bis zu deren Ende die Fassung, unter der sie begann“ (Z. 58); `spec/specification.md` · „Ändern sich zugleich Grant, Regel, Bindung, Stand des Credentials“ (Z. 84) | „Bis zum Verbrauchen muss die Fassung, unter der die Übergabe begann, die geltende sein. Danach gelten ihre Fristen für die Übergabe und ihre Lease weiter.“ | Widerspruch |
| F-615 | LOW | **Ergänzung.** Der Ausgang nach einem Absturz hängt am Neustart. Laufen mehrere Prozesse und fällt nur einer aus, setzt niemand seine Übergaben um: `DELIVERING` bleibt stehen, der Empfänger kann nichts mehr anfordern, und die Lease wird nicht widerrufen. Umgekehrt darf der Start eines Prozesses die laufende Übergabe eines anderen nicht zu `UNCONFIRMED` machen. | `LH-FA-17`, `LH-QA-04` | `spec/specification.md` · „**Neustart:** Eine Übergabe in `DELIVERING` ist danach `UNCONFIRMED`“ (Z. 169) | „Maßgeblich ist `deadline`, nicht der Neustart: Ist sie ohne Ergebnis vergangen, setzt jeder Prozess den Zustand so.“ `deadline` dafür schon in `CHECKING` setzen | Mehrere Prozesse |
| F-616 | LOW | **Ergänzung.** Belegt der Nachweis der neuen Adapterversion alte Leases nicht, soll PAM sie vor dem Austausch beenden. PAM erfährt vom Austausch aber erst beim Start mit der neuen Komposition; dann sperrt die Versionssperre auch den Widerruf. LH-FA-18.b, Schritt 1, nennt den Vergleich der Leases nicht. | `LH-FA-18`, `LH-FA-10` | `spec/specification.md` · „Belegt er das nicht, beendet PAM sie vor dem Austausch“ (Z. 2927); `spec/specification.md` · „Vorher vergleicht der Betreiber `configurationKeys` beider Versionen“ (Z. 1493) | In LH-FA-18.b, Schritt 1: „Belegt die neue Version `FIND` und `REVOKE` nicht für Leases der bisherigen, ordnet vorher eine berechtigte Person deren Ende an, und der Austausch wartet darauf. Sonst bleiben sie eskalierte Exposition.“ Der Satz in `SPEC-056` verweist darauf | Auslöser fehlt |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-617 | INFO | **Ergänzung.** Felder: Eine nachgebildete Übergabe kennt `requestId`, `policyId`, bei einem Workload auch `assignedPersons` und `proofValidUntil` nicht; alle sind Pflicht. `HandoverInfo` reicht mit `Recipient` die Personenkennungen eines Workloads an den Empfang weiter, der sie nicht braucht. „Je Rolle“ sollte „je Rolle einer Bindung“ heißen, denn zwei Bindungen können denselben Rollennamen führen. | `SPEC-054`, `SPEC-055`; `LH-QA-09` | `spec/specification.md` · „WORKLOAD { principal: PrincipalRef, assignedPersons: Set<Text>, proofValidUntil: Instant }“ (Z. 2836); `spec/specification.md` · „ein Empfänger hat je Rolle höchstens eine offene Lease“ (Z. 156) | Schema |
| F-618 | INFO | **Ergänzung.** Das Anhalten vor einer Nachfolge gibt es schon: Jede Ablösung beginnt mit `BINDING_RETIRING`, und dessen Ende ist geregelt. „bis die Nachfolge freigegeben oder verworfen ist“ lässt offen, was gilt, wenn noch keine vorgelegt ist. Klarer: „Mit `BINDING_RETIRING` gibt PAM dort nichts mehr heraus; danach ordnet eine berechtigte Person das Ende aller Leases an.“ | LH-FA-18.b | `spec/specification.md` · „Ab dann gibt PAM dort keine neuen aus, bis die Nachfolge freigegeben oder verworfen ist“ (Z. 192); `spec/specification.md` · „Beide beginnen mit der Freigabesperre `BINDING_RETIRING`“ (Z. 1528) | Doppelt geregelt |
| F-619 | INFO | **Ergänzung.** Für Workloads hat „einmal je Generation“ und „höchstens eine offene Lease je Rolle“ eine Folge, die ein Satz nennen sollte: Ein Dienst, der neu startet oder in mehreren Instanzen läuft, erhält den Wert nicht erneut, sondern braucht einen genehmigten Ersatz oder eine neue Lease nach dem Ende der alten. Ein dauerhaft laufender Dienst gehört als Verbraucher in die Wechselregel. | `LH-FA-06`, `LH-FA-07` | `spec/specification.md` · „Je Empfänger gibt PAM jede Generation eines verwalteten Credentials einmal heraus“ (Z. 153) | Folge nicht genannt |

## Fragen an den User

Keine. F-608 bis F-610 folgen aus Entscheidungen, die schon getroffen sind.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Nachweis eines Workloads | Aus vertrauenswürdigem Kontext, geprüft, mit Gültigkeit und Alter; wie in `LH-FA-01` verlangt |
| Ersatz für einen Workload | Zugeordnete sind ausgeschlossen |
| Änderung an `GRANT_END` für mehrere Grants | Kein Weg gefunden, auf dem ein Anlass zu Unrecht als erfüllt gilt, außer F-610 |
| Unteilbare Prüfung | Deckt Grant, Regel, Bindung, Credential und fremde Kenntnis |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen |

## Nicht geprüft

- Der Vertrag für Sitzungen; konkrete Credential-Dienste; ein Build.
- Stände von open-iam nach `061dc64fe`.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 3 |
| LOW | 6 |
| INFO | 3 |

## Verdikt

Von 20 Findings sind 19 behoben und eines teilweise. Vor dem Commit sind F-608 bis F-610 zu beheben, jeweils mit einem
bis drei Sätzen. Die LOW-Findings sollten mitgehen, F-617 bis F-619 sind freigestellt.
