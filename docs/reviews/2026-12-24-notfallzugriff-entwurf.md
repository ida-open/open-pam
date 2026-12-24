# Review-Report: Entwurf zum Notfallzugriff — 2026-12-24

**Review-Art:** Plan und Spezifikation — Entwurf zu LH-FA-09 in Spezifikation, Architektur und
[ADR-0001](../plan/adr/0001-modulschnitt.md), gegen Lastenheft, Entscheidungen des Users, Verträge von open-iam und die
Hard Rules.

**Gegenstand** (Zweig `notfallzugriff-entwurf`, Basis `6c85f0b`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `cc21cab4b50ce0470fab8da6824a055baa9ac03b58d5aafd151a4926bff2a15e` |
| `spec/architecture.md` | `5b718f59db3fb00e67a8c8d42eb26254683dc92f9d0b9072c2754f867c5c1e7e` |
| `spec/specification.md` | `610e105ad914124ecf32066443d3f1eb4d51eed51c97fd9a2604dddfe3dbb907` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Vertrag:** open-iam `061dc64fe`, der in `SPEC-017` genannte Stand.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag mit neun Entscheidungen des Users; `AGENTS.md`
- `spec/lastenheft.md`, LH-FA-02, 03, 04, 09, 10, 15, 16 und 17
- Aus der Spezifikation LH-FA-09.a, `SPEC-077` bis `SPEC-084`, LH-FA-06.a, LH-FA-07.a, LH-FA-08.a und aus LH-FA-18.a
  „Prüfung je Grant“, „Restore“, „Fehlen im Ziel feststellen“ und „Zuordnung nicht lesbar“
- Aus open-iam `SPEC-442`, `SPEC-446` Nr. 7, `SPEC-675` Nr. 5 und `SPEC-679` Nr. 2
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Die Fragen des Auftrags

- **Lastenheft erfüllt, ohne Erweiterung?** Eine Erweiterung habe ich nicht gefunden. Umfang, Zeitfenster, Begründung,
  Mandanten- und Zielgrenzen und die Meldung der Exposition sind erfüllt. Lücken bestehen bei Benachrichtigung (F-679),
  regelmäßiger Prüfung (F-678), Ausfallabhängigkeiten (F-677), Bereitschaft (F-676), Restore (F-675) und den Regeln, die
  auslösende Personen ändern können (F-681).
- **Herausgabe- und Sitzungsregel:** Beide nennen keine Empfänger; der Notfall-Grant genügt. Bei Fristen und
  `maxAuthenticationAge` gilt jeweils der engere Wert, eine Kollision entsteht nicht. `exclusivePath` schließt eine
  Herausgabe weiter aus. Kennt ein anderer den Wert, scheitert `EXCLUSIVE` erst nach der Auslösung (F-678); bei `SHARED`
  wechselt PAM nach dem Notfall sofort und unterbricht andere, wie der Text sagt.
- **Ersatznachweis und open-iam:** PAM kann seinen eigenen Stand ohne Audit-Ereignis festhalten. Herausgabe und Sitzung
  sind bei Audit-Ausfall also möglich, solange die Datenhaltung läuft. `PROVISIONED` ist es nicht (F-677).
- **Unteilbarkeit:** Mit gewöhnlichem Audit trägt sie, auch bei zwei Prozessen. Mit der Ablage bleibt nach einem Absturz
  ein verwaister Eintrag, aber nie ein Zugang ohne Nachweis (F-683).
- **`pathState` in der Regel:** Eine neue Fassung während einer offenen Auslösung ist ausgeschlossen. Über eine zweite
  Regel lassen sich Sperre und Aufräumen umgehen (F-676), dazu F-682.
- **Benachrichtigung:** Ja, der Vertrag fehlt (F-679).
- **Meldung externer Nutzung:** Ja, ohne genanntes Konto sperrt sie den Weg auf Dauer (F-680). Mit Konto entspricht sie
  der Verdachtsmeldung, die schon heute eine Person allein abgeben darf.
- **Übereinstimmung:** Codes, Architektur und ADR passen bis auf F-679 und F-686. F-674 ist in `SPEC-039` und
  `SPEC-067` behoben.

## Umsetzung der Entscheidungen des Users

| Nr. | Entscheidung | Ergebnis |
|---|---|---|
| 1 | Notfallregel mit zwei Personen | umgesetzt; die übrigen Regeln des Zugangs siehe F-681 |
| 2 | Eine genannte Person, nur für sich | umgesetzt |
| 3 | Keine Sperre und keine Anmeldung entfällt | umgesetzt |
| 4 | Ersatzablage, sonst kein Zugang | umgesetzt für Herausgabe und Sitzung; F-677 |
| 5 | Gescheiterte Benachrichtigung | im Ablauf umgesetzt; Vertrag fehlt, F-679 |
| 6 | Keine Verlängerung | umgesetzt; über eine zweite Regel umgehbar, F-676 |
| 7 | Nachprüfung und Sperre | umgesetzt; Lücken F-675, F-676, F-682 |
| 8 | Nachprüfung und Test sperren nicht | umgesetzt |
| 9 | Weg außerhalb von PAM | umgesetzt mit Konto; ohne Konto F-680 |

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| Auslösen, Herausgabe, Ende, Wechsel, Prüfung | geht auf |
| Zwei Auslösungen desselben Wegs | Nur eine gelingt: geht auf |
| Zwei Regeln für dasselbe Konto | Zweiter Weg offen: F-676 |
| Herausgaberegel zurückgezogen, Weg `READY` | Grant ohne Zugang: F-678 |
| Audit fällt vor der Auslösung aus, Sitzung | Ersatznachweis, Zugang: geht auf |
| Audit fällt aus, `PROVISIONED` | Kein Recht, Weg `IN_USE`: F-677 |
| Ablage nimmt ein späteres Ereignis nicht an | Notfall endet, Entzug läuft: geht auf |
| Wechsel nach dem Notfall scheitert | Weg bleibt `RESTORING`, eskaliert: geht auf |
| Vermittler kehrt nach dem Notfall nicht zurück | Feststellung durch zwei Personen nach LH-FA-08.a: geht auf |
| Restore vor eine Zurückziehung | Regel gilt wieder: F-675 |
| Restore, Nutzung unbekannt | Gilt als genutzt, PAM räumt auf: geht auf |
| Externe Nutzung ohne Konto gemeldet | Kein Ausgang: F-680 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-675 | MEDIUM | **Fehler: Ein Restore belebt zurückgezogene Regeln und aufgehobene Sperren.** Nach einem Restore prüft PAM je Weg nur, ob er genutzt wurde, nicht, ob seine Regel noch gilt. Fall: Nach der Sicherung wird die Regel zurückgezogen, oder eine Person wird nach `NOT_JUSTIFIED` gesperrt. Der Restore bringt die Regel als `ACTIVE` und mit leerer Sperrliste zurück. Der Weg besteht die Prüfung, ist `READY`, und die Person löst aus. Anders als bei Herausgabe- und Sitzungsregel verlangt hier kein Grant mehr eine Genehmigung; die Regel allein öffnet den Zugang. Die Liste dessen, was Personen nach einem Restore abgleichen, nennt Notfallregeln nicht. | `LH-FA-17` (widerrufene Freigaben), `LH-FA-09` | `spec/specification.md` · „genügt eine bestandene Prüfung des Wegs“ (Z. 900); `spec/specification.md` · „PAM legt berechtigten Personen Bindungen samt Sperren“ (Z. 1692) | In „Restore“ ergänzen: „Vorher belegen äußere Nachweise, dass die Regel in dieser Fassung noch gilt und wen sie sperrt. Fehlt der Beleg, ist sie erst nach einer neuen Freigabe durch zwei Personen nutzbar.“ In LH-FA-18.a, „Restore“, Nr. 2 Notfallregeln, Auslösungen und Sperren nennen | Freigabe nach Restore |
| F-676 | MEDIUM | **Fehler: Stand und Sperre hängen an der Regel, nicht am Zugang.** Nichts verbietet zwei geltende Notfallregeln für denselben Zugang. Fall 1: A und B nennen dasselbe Konto und dieselbe Person. Sie löst über A aus, A ist `RESTORING`, das Credential gilt noch. B ist `READY`; bei `SHARED` oder einer Sitzung ist der Zugang sofort wieder offen. Fall 2: Nach `NOT_JUSTIFIED` ist sie für A gesperrt und nutzt B. Fall 3: Jemand zieht A während der Nutzung zurück, und die auslösende Person legt eine neue Regel mit anderer `policyId` vor; die Verbote gelten nur für „diese Regel“, und wer freigibt, sieht die Sperre nicht. | `LH-FA-09` (Bereitschaft erst nach bestätigter Wiederherstellung), Entscheidung 7 des Users | `spec/specification.md` · „gibt PAM keine neue Fassung ihrer Regel frei“ (Z. 811); `spec/specification.md` · „sperrt die Person für diesen Weg“ (Z. 887); `spec/specification.md` · „pathState: READY“ (Z. 3572) | Je Zugang (Bindung, Klasse, Ressource, Zielkonto, Art) höchstens eine geltende Notfallregel. `pathState`, `suspendedPersons` und die Prüfzeiten in einen eigenen Datensatz je Zugang, unabhängig von Regel und Fassung. `READY` verlangt, dass auch über einen anderen Weg zum selben Konto keine Auslösung offen ist | Umgehung |
| F-677 | MEDIUM | **Fehler: Bei Ausfall des Audits trägt der Ersatznachweis den Weg über die BLF nicht.** Der Text lässt für alle Ereignisse der Auslösung die Ablage genügen. Die BLF schreibt ihr eigenes Audit aber in derselben Transaktion wie jeden Übergang eines Auftrags (`open-iam:SPEC-679` Nr. 2); schlägt es fehl, scheitert der ganze Commit. Fall: Das Audit fällt aus, die Person löst einen `PROVISIONED`-Weg aus, der Nachweis liegt in der Ablage, der Weg ist `IN_USE`, aber kein Recht entsteht. Fällt das Audit während der Nutzung aus, kann die BLF das Recht auch nicht entziehen. Die Regel nennt bei den Abhängigkeiten nur den Ausfall der BLF. Für Herausgabe und Sitzung trägt der Weg: PAM kann seinen Stand über `ModuleWorkspace` ohne Audit-Ereignis festhalten (`open-iam:SPEC-446` Nr. 7 c)). | `LH-FA-09` (Ausfallabhängigkeiten sind dokumentiert) | `spec/specification.md` · „Solange das Audit ausfällt, gehen alle Ereignisse dieser Auslösung in die Ablage“ (Z. 852); `spec/specification.md` · „Ein Weg, dessen Recht die BLF erst bereitstellt, ist bei deren Ausfall nicht nutzbar“ (Z. 816) | „… ist bei deren Ausfall und bei Ausfall des Audits nicht nutzbar; PAM lehnt ihn dann vor dem Festhalten ab. Fällt das Audit während der Nutzung aus, wartet der Entzug über die BLF und ist eskalierte Exposition.“ Dazu: Scheitert das Festhalten mit Audit-Ereignis, legt PAM den Nachweis ab und hält seinen Stand danach ohne Ereignis fest; scheitert auch das, beginnt nichts | Zusage nicht haltbar |
| F-678 | MEDIUM | **Fehler: Die Prüfung vor der Auslösung sieht den Zugang selbst nicht an.** Schritt 2 prüft Regel, Person, Anmeldung, Weg und Bindung. Ob es eine geltende Herausgabe-, Sitzungs- und Wechselregel gibt, ob ein anderer den Wert kennt, ob die Aufzeichnung ausgefallen ist oder ein Verdacht offen ist, zeigt sich erst in Schritt 5. Dann ist der Weg schon `IN_USE`, muss aufgeräumt und neu geprüft werden und steht im Notfall nicht mehr bereit. Auch das Freigeben und die regelmäßige Prüfung nennen diese Regeln nicht; ein Weg kann `READY` sein, dessen Herausgaberegel zurückgezogen ist. | `LH-FA-09` (regelmäßig geprüft) | `spec/specification.md` · „Die Bindung ist nutzbar wie für einen genehmigten Grant“ (Z. 832); `spec/specification.md` · „Bindung und Nachweise, `check` des Credentials, vollständiges `observe`“ (Z. 877); `spec/specification.md` · „denn dabei prüft PAM ohnehin alles neu“ (Z. 879) | In Schritt 2, beim Freigeben und in der regelmäßigen Prüfung ergänzen: „Die Voraussetzungen des Zugangs nach LH-FA-06.a, Schritt 2 und 3, oder LH-FA-08.a, Schritt 2, sind erfüllt, soweit PAM sie ohne den Grant prüfen kann.“ Entsteht danach nachweislich kein Zugang, genügt für `READY` eine bestandene Prüfung ohne Wechsel | Weg verbraucht ohne Zugang |
| F-679 | MEDIUM | **Fehler: Für die Benachrichtigung fehlt der Vertrag.** PAM soll Empfänger benachrichtigen, Zustellung und Scheitern unterscheiden, wiederholen und eine Testnachricht zustellen. Weder die Spezifikation noch die ADR nennt eine Schnittstelle dafür; Architektur §4 zeigt nur einen Pfeil zur Anwendung. `NotificationState` hat Werte, die niemand liefert, und die regelmäßige Prüfung ist so nicht erfüllbar. | `LH-FA-09` (Benachrichtigung), `LH-FA-19` | `spec/specification.md` · „Annahme eines Testeintrags durch den Ersatznachweis und Zustellung einer Testnachricht“ (Z. 877); `spec/specification.md` · „NotificationState { recipient: PrincipalRef“ (Z. 3605); `spec/architecture.md` · „Empfänger der Regel benachrichtigen“ (Z. 414) | Neuer Vertrag in `open-pam-api`, etwa `PamEmergencyNotifier` mit `notify(message)` und dem Ergebnis `DELIVERED` oder `FAILED`. Festlegen: was `DELIVERED` heißt, gleiche Kennung bei Wiederholung, kein Geheimnis im Inhalt, Ausnahme und Zeitüberschreitung zählen als `FAILED`. Ohne Umsetzung gibt PAM keine Notfallregel frei. ADR Nr. 5 und Architektur §3 ergänzen | Vertrag fehlt |
| F-680 | MEDIUM | **Fehler: Eine Meldung externer Nutzung kann den Weg auf Dauer sperren.** Die Meldung erzeugt eine Auslösung in `ENDING`. Offen ist sie bis `CLEARED`, und das verlangt belegtes Ende und Wechsel. Ohne `account` kann PAM nichts wechseln, und nichts sagt, wer das Ende feststellt. Solange sie offen ist, gibt PAM auch keine neue Fassung frei, also auch keine, die das Konto nennt. Eine berechtigte Person kann den Weg so mit einer einzigen Meldung lahmlegen, auch versehentlich. Offen bleibt außerdem, ob die Meldung `pathState` überhaupt ändert, wenn das externe Konto ein anderes ist als das des Wegs, und wer gemeldet hat; `EmergencyUse` hält das nicht fest. | `LH-FA-09`, Entscheidung 9 des Users | `spec/specification.md` · „sie ist dann sofort `ENDING`“ (Z. 3610); `spec/specification.md` · „PAM nach einer gemeldeten Nutzung nichts wechseln und eskaliert das“ (Z. 3588); `spec/specification.md` · „behandelt PAM das genannte Konto wie bei einem Verdacht“ (Z. 819) | „Eine externe Nutzung ändert `pathState` nur, wenn das genannte Konto das des Wegs ist. Kann PAM nichts wechseln, ist sie `CLEARED`, sobald zwei nicht begünstigte Personen `EXPOSURE_END` feststellen (`SPEC-039`).“ Eine neue Fassung bleibt bei externer Nutzung zulässig. Feld `reportedBy` ergänzen; PAM benachrichtigt über jede Meldung alle in `notify` | Zustand ohne Ausgang, Missbrauch |
| F-681 | MEDIUM | **Fehler: Auslösende Personen dürfen die Regeln ihres Zugangs lockern.** „Begünstigt“ ist, wer einen gültigen oder beantragten Grant hat. Wer nur als auslösende Person genannt ist, hat vorher keinen. Fall: P ist genannt und gibt eine neue Fassung der Sitzungsregel desselben Kontos frei, ohne Aufzeichnung und mit längerer Dauer, oder eine Herausgaberegel mit `SHARED`. Danach löst P aus. Die Notfallregel selbst blieb unverändert, ihr Schutz nicht. | `LH-FA-09` (Auslösung ändert nicht die eigenen Notfallregeln), `LH-FA-03` (Änderungen an Genehmigungsregeln) | `spec/specification.md` · „einen gültigen oder beantragten Grant an der Ressource oder an dem Zugang, den die Exposition betrifft“ (Z. 1344); `spec/specification.md` · „ist weder in der Regel als auslösende Person genannt noch an der Ressource begünstigt“ (Z. 808) | Frage 1 an den User. Wenn ja, in der Definition ergänzen: „ebenso, wen eine geltende Notfallregel für die Ressource als auslösende Person nennt“. Das wirkt auf alle Handlungen, auch auf Feststellungen | Selbstbegünstigung |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-682 | LOW | **Fehler.** Zwischen `CLEARED` und dem Ende der nachträglichen Prüfung darf eine neue Fassung freigegeben werden. Entscheidet der Prüfer danach `NOT_JUSTIFIED`, gibt es die neue Freigabe schon, die die Sperre beenden soll. Offen ist, ob die Sperre dann für die neue Fassung gilt. | Entscheidung 7 des Users | `spec/specification.md` · „eine neue Fassung beginnt mit leerer Liste“ (Z. 3582); `spec/specification.md` · „bis zwei Personen eine neue Fassung der Regel freigegeben haben“ (Z. 887) | „Die Sperre gilt für die geltende Fassung, auch wenn die Auslösung unter einer früheren lief, und endet nur mit einer Freigabe nach der Entscheidung.“ Mit dem eigenen Datensatz aus F-676 folgt das von selbst | Reihenfolge |
| F-683 | LOW | **Ergänzung.** Der Ersatznachweis liegt außerhalb der Transaktion. Stürzt PAM nach `append` und vor dem eigenen Festhalten ab oder antwortet die Ablage zu spät, steht dort ein Beginn ohne Auslösung in PAM. Auch bei zwei gleichzeitigen Auslösungen schreibt die unterlegene zuerst. Den Hinweis, dass kein Grant entstand, kann nach einem Absturz niemand schreiben, denn PAM kennt die `useId` nicht mehr. | `LH-FA-09`, `LH-FA-16` | `spec/specification.md` · „Entsteht danach kein Grant, schreibt PAM auch das dorthin“ (Z. 851); `spec/specification.md` · „vergleicht Anzahl und Reihenfolge und eskaliert jede“ (Z. 855) | „Beim Start und beim Übertragen liest PAM die Ablage auch nach Einträgen ohne eigene Auslösung. Es entstand kein Grant; PAM trägt das nach und überträgt sie als gescheiterten Versuch.“ Nach einem Restore gilt stattdessen der Absatz „Restore“ | Absturz |
| F-684 | LOW | **Fehler.** `EmergencyAccess` beschreibt nicht jeden zugelassenen Zugang. (a) `RELEASE` nennt keine Rolle; ein dynamisches Credential hat aber kein Konto und keinen `resourceKey`, obwohl das Aufräumen Leases nennt. (b) `PROVISIONED` sagt nicht, welches Recht entsteht, etwa welche Rolle oder Mitgliedschaft; wer freigibt, sieht nur Operationen. (c) `rotateAfterSession` ist auch zulässig, wenn das Zielkonto kein verwaltetes Credential hat; dann wird der Weg nie `READY`. | `LH-FA-09` (Umfang), `LH-FA-02` | `spec/specification.md` · „EmergencyAccess = RELEASE“ (Z. 3575); `spec/specification.md` · „mit `rotateAfterSession` verlangt“ (Z. 869); `spec/specification.md` · „Jede Sitzung ist beendet, jede Lease widerrufen“ (Z. 866) | `RELEASE` mit Konto oder Rolle, `PROVISIONED` mit der Abbildung des Grants. `rotateAfterSession` nur mit geltender Wechselregel für das Zielkonto, sonst Abweisung beim Freigeben | Schema |
| F-685 | LOW | **Fehler.** Kleinere Lücken in den Schemas. (a) Der Testeintrag und eine Abweisung haben keine Auslösung, `EvidenceEntry` verlangt aber `useId`. (b) `notify` nennt Principals, `triggerPersons` Personen; dass mindestens ein Empfänger keine auslösende Person ist, kann PAM so nicht prüfen. (c) Eine leere Liste in `authentication` ist nicht ausgeschlossen; „eines davon genügt“ lässt dann offen, ob alles oder nichts genügt. | `SPEC-077`, `SPEC-079` | `spec/specification.md` · „useId: UUID, sequence: Long“ (Z. 3622); `spec/specification.md` · „`notify` enthält mindestens eine Person“ (Z. 3586); `spec/specification.md` · „`authentication` nennt die zulässigen Verfahren“ (Z. 3584) | (a) `useId` optional, dazu eine Art des Eintrags. (b) `notify` mit Principal und `personId`. (c) „ist nicht leer“ | Schema |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-686 | INFO | **Ergänzung.** Der Ablauf in Architektur §4 sichert zuerst den Nachweis und hält danach Auslösung und Grant fest. Nach der Spezifikation ist das mit dem gewöhnlichen Audit eine unteilbare Einheit; nur der Ersatznachweis geht voraus. | LH-FA-09.a, Schritt 3 | `spec/architecture.md` · „Auslösung und befristeten Grant festhalten“ (Z. 413) | Diagramm |
| F-687 | INFO | **Ergänzung.** Eine Notfallregel ist eine dauerhafte Ausnahmefreigabe. Das Lastenheft lässt deren regelmäßige Überprüfung zu; die Regel nennt dafür weder Frist noch Verantwortliche. Das kann mit der Ausarbeitung von `LH-FA-15` folgen. | `LH-FA-15` | `spec/specification.md` · „EmergencyPolicy { tenantId: TenantId“ (Z. 3566) | Rezertifizierung |

## Fragen an den User

1. Zu F-681: Darf eine Person, die eine Notfallregel als auslösende nennt, Herausgabe-, Sitzungs- oder Wechselregeln
   für dasselbe Konto freigeben? Mein Vorschlag: nein, sie gilt für diese Ressource als begünstigt. Folge: Bei wenigen
   Berechtigten kann es schwerer werden, zwei zulässige Personen zu finden.
2. Darf die Person, die eine Notfallregel vorgelegt oder freigegeben hat, deren Nutzung nachträglich prüfen? Der Entwurf
   erlaubt es, und die bisherige Entscheidung schließt nur auslösende Personen aus.
3. Darf, wer die Nutzung eines Wegs außerhalb von PAM gemeldet hat, diese Nutzung selbst nachträglich prüfen? Der
   Entwurf erlaubt es und hält nicht fest, wer gemeldet hat.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Freigabesperren und Bedingungen | Kein Satz hebt eine davon im Notfall auf |
| Zugang ohne Nachweis | Kein Weg gefunden |
| Ende des Notfalls | Frist, Person, Anordnung und Verlust der Berechtigung; Zurückziehen der Regel ändert es nicht |
| Geheimnisse | Weder in Ablage, Audit noch Benachrichtigung vorgesehen |
| Modulschnitt | Keine neue Kante nötig, auch nicht für den Vertrag aus F-679 |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen |

## Nicht geprüft

- Stände von open-iam nach `061dc64fe`; dort hat sich die Spezifikation inzwischen geändert.
- Konkrete Ablagen und Benachrichtigungswege; ein Build.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 7 |
| LOW | 4 |
| INFO | 2 |

## Verdikt

Noch nicht bereit für den Commit. Der Ablauf trägt: Nachweis vor Zugang, keine gelockerte Prüfung, Bereitschaft
erst nach belegtem Aufräumen. Vorher zu beheben sind F-675 bis F-680; F-681 wartet auf die Antwort zu Frage 1.
Die LOW-Findings sollten in derselben Runde mitgehen, F-686 und F-687 sind freigestellt.
