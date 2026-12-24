# Review-Report: Wechsel eines Credentials, Nachprüfung — 2026-12-24

**Review-Art:** Plan — Nachprüfung der überarbeiteten Änderungen an Spezifikation und Architektur gegen das Lastenheft,
die Hard Rules, die übrigen Stellen der Spezifikation und die Entscheidungen des Users.

**Gegenstand** (uncommittet, Zweig `spec-passwortwechsel`, Basis `b4fb176`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `6836af86de27c40de32f79ba2ab9d5e2b9287443a9ed880756768fa093b232ad` |
| `spec/architecture.md` | `81bbd6e88acfc42b65cecc5787255ec3d558884c808cafbe1e69e617a829f22e` |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Vorgänger-Report `2026-12-24-credential-wechsel` mit F-370 bis F-395
- Zehn Entscheidungen des Users zu Personen und Fristen, wie der Auftrag sie nennt
- `spec/lastenheft.md`, `AGENTS.md`, `harness/conventions.md`
- LH-FA-18.a, LH-FA-18.b, `SPEC-005`, `SPEC-006`, `SPEC-030`, `SPEC-034` und `SPEC-039`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der Findings F-370 bis F-395

| ID | Status | Begründung |
|---|---|---|
| F-370 | teilweise | Die Tabelle verlangt jetzt einen neu begonnenen `check` nach der Frist. Nach `APPLIED` entfällt die Frist ganz; dort besteht der Fehler weiter: F-396 |
| F-371 | behoben | `REJECTED` beendet nur, wenn es der einzige gesendete Aufruf ist |
| F-372 | behoben | Eigene Regel für `invalidate`, allein `check` entscheidet. Rest: F-398, F-410 |
| F-373 | behoben | Ein schützender Anlass übernimmt den offenen Vorgang samt Frist. Rest: F-402 |
| F-374 | behoben | Spätere Nachweise zählen für `CHECK` und `INVALIDATE`, dazu `ABANDONED`. Rest: F-398, F-409 |
| F-375 | behoben | `others` und `REPLACES` sind geregelt. Rest: F-398, F-407 |
| F-376 | behoben | `ACCOUNT_ABSENT` und Aufgeben |
| F-377 | behoben | `REJECTED` von `prepare` ist `FAILED`, Abbruch durch eine Person. Rest: F-404 |
| F-378 | behoben | Wie entschieden: Nur ein Verdacht hebt `KEEP_PREVIOUS` auf |
| F-379 | behoben | Es zählt der Zeitpunkt der Erzeugung |
| F-380 | teilweise | `SPEC-051` hält offene Anlässe, `ORDERED` ist der neue Anlass. Der Neubeginn bei Verdacht ist widersprüchlich: F-402 |
| F-381 | behoben | Ein Vorgang gilt als offen, solange einer seiner Aufrufe noch wirken kann |
| F-382 | teilweise | Reihenfolge und Nachbildung stehen da. Mehrere unbekannte Generationen: F-401 |
| F-383 | behoben | Warten ab dem Restore, fehlende Generation ist `CREDENTIAL_STATE_UNKNOWN` |
| F-384 | behoben | `maxGrantWait`, bis dahin eskalierte Exposition, wie entschieden |
| F-385 | behoben | Aufnahme über die Regel und `identify`. Rest: F-408 |
| F-386 | behoben | Eine Freigabesperre hält allein `change` an |
| F-387 | behoben | `lateUntil` zählt ab `deadline`, der Nachweis gilt auch für `INVALIDATE` |
| F-388 | behoben | Alle vier Randfälle sind geregelt oder ausgeschlossen |
| F-389 | behoben | `pendingDestroy` wird bis zum Erfolg wiederholt. `promote` = `REJECTED`: F-398 |
| F-390 | behoben | Die Credentials gehen über, `TAKEOVER` entfällt. Rest: F-409 |
| F-391 | behoben | Verdachtsmeldungen stehen im Abgleich nach „Restore“ |
| F-392 | behoben | `nextRef`, `SecretProvider` und `NOT_SENT` sind festgelegt. Rest: F-412 |
| F-393 | behoben | Klartextgrenze, Fehlerzeile und Pfeil sind ergänzt |
| F-394 | behoben | Die Grenze ist genannt, `profile` umfasst die Art |
| F-395 | behoben | Das Testkit nennt die Mindestfälle |

## Durchgespielte Abläufe

| Ablauf | Ergebnis |
|---|---|
| Normalfall, `REPLACES` und `PARALLEL` | Geht auf |
| `change` mit `APPLIED`, Ziel zeigt den Wert verzögert | Geltender Wert wird vernichtet: F-396 |
| `change` mit `UNKNOWN`, Wirkung kurz vor `lateUntil` | Neuer `check` danach: geht auf |
| Zwei Aufrufe mit derselben Generation, der zweite `REJECTED` | Bleibt `UNRESOLVED`: geht auf |
| Zwei Aufrufe, der zweite `NOT_SENT` | F-399 |
| Zwei Aufrufe, der zweite `APPLIED`, der erste noch offen | Beide sperren bis `lateUntil`: geht auf |
| `NOT_SENT` in Schleife | Kennung: F-400; andere Ursachen werden als überfällig gemeldet |
| Verdacht in `PREPARING` oder `READY` | Abbruch, neuer Wert, neuer Vorgang: geht auf |
| Verdacht in `CHANGING`, `CHECKING` oder `AWAITING_CONSUMERS` | Vorgang endet ohne Warten, dann der zweite: geht auf |
| Verdacht in `INVALIDATING` | F-410 |
| Verdacht in `UNRESOLVED`, Vorgang endet `FAILED` | F-402 |
| Verdacht ohne Vorgang oder nach `FAILED` | Neue Meldung löst einen Wechsel aus; Herausgabe: F-403 |
| Aufgeben mit unbestimmter Prüfung | Geht auf; der folgende Wechsel: F-397 |
| Aufgeben mit bestimmter Prüfung | Nicht möglich: F-398 |
| Feststellung `PROCESS_ENDED` widerlegt | F-405 |
| Verbraucher bleibt aus, `KEEP_PREVIOUS`, Ende eines Grants | Alte bleibt eskalierte Exposition, wie entschieden |
| Grant endet, ein anderer nutzt das Konto | Wartet höchstens `maxGrantWait`: geht auf |
| Absturz in jedem Zustand | Geht auf, auch vor `destroy` |
| Restore mit `lateEffectBound` | Geht auf bis auf F-401 |
| Restore ohne `lateEffectBound` | Je Credential zwei Personen, bis dahin steht auch der Wechsel bei Verdacht: aufwendig, aber sicher |
| Restore, Speicher nicht lesbar oder älter | Wartet oder `CREDENTIAL_STATE_UNKNOWN` mit Anordnung: geht auf |
| Aufnahme eines Kontos ohne BLF-Anteil | Geht auf; Felder: F-408 |
| Freigabesperre, Adaptersperre, neue Fassung oder Version mitten im Vorgang | Geht auf; Wortlaut in `SPEC-006`: F-409 |
| Stilllegung mit Rest, auch mit spätem Aufruf nach `COMPLETED` | Geht auf |
| Nachfolge mit offenem Vorgang | Geht auf, wenn die Regel zugleich freigegeben ist: F-409 |

## Findings — HIGH

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-396 | HIGH | Ein einzelner `change` mit `APPLIED` gilt sofort als einer, der nicht mehr wirken kann. Zeigt der `check` danach `INVALID`, greift die rechte Spalte der Tabelle ohne jede Frist: `FAILED` und Vernichten. Fall: Das Ziel bestätigt den Wechsel, der Wert ist aber erst nach einigen Sekunden an allen Knoten wirksam. `check` trifft einen Knoten mit dem alten Stand und meldet neu `INVALID`. PAM lässt die neue Generation vernichten. Danach gilt im Ziel genau dieser Wert, und niemand hat ihn mehr. Das verletzt auch die Grundsätze „Nichts Geltendes vernichten“ und „Erfolg nur durch Beobachtung“. | `LH-FA-07`, `LH-FA-12`, `LH-QA-04` | `spec/specification.md` · „Das gilt nicht für `NOT_SENT`, `REJECTED` und `APPLIED`“ (Z. 2077); `spec/specification.md` · „`FAILED`; PAM lässt die neue Generation vernichten.“ (Z. 166) | `APPLIED` erst ausnehmen, wenn `check` die Wirkung gezeigt hat. Bis dahin gilt `lateUntil` wie bei `UNKNOWN` | Antwort statt Beobachtung |
| F-397 | HIGH | Ein Wechsel kennt nur eine alte Generation. Nach `ABANDONED` und nach einem Restore können zwei bekannte noch gelten. Fall (`PARALLEL`): Generation 5 kennt der Empfänger eines beendeten Grants. Der Wechsel auf 6 ist umgestellt, `invalidate` für 5 bleibt unprüfbar, zwei Personen geben auf. Eine Person ordnet 7 an. `previous` ist 6; `invalidate` beendet nur 6, denn PAM kennt die alte, und es besteht kein Verdacht. `check` zeigt 7 `VALID`, 6 `INVALID`, `others = PRESENT`; das ist ausdrücklich kein Hindernis. Der Vorgang ist `COMPLETED`, `GRANT_END` gilt als erfüllt, und die Exposition endet, obwohl 5 weiter gilt. PAM lässt 5 außerdem im Speicher vernichten. | `LH-FA-07`, `LH-FA-10`, `LH-QA-04` | `spec/specification.md` · „Kennt PAM die alte Generation nicht oder besteht ein Verdacht, beendet der Aufruf jedes Credential“ (Z. 132); `spec/specification.md` · „Bei mehreren zählt die höchste; die übrigen gelten als alte“ (Z. 208) | Nach `ABANDONED`, bei `CREDENTIAL_STATE_UNKNOWN` und bei mehreren alten Generationen wie bei unbekannter alter verfahren: `invalidate` ohne `previous`, Abschluss nur mit `others = NONE` | Falscher Erfolg bei zwei alten Generationen |

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-398 | MEDIUM | Aufgeben ist nur möglich, wenn `check` kein Ergebnis zeigt oder nicht möglich ist. Mehrere offene Vorgänge zeigen eines und enden trotzdem nicht. Fall 1: Das Ziel lehnt `invalidate` dauerhaft ab; `check` zeigt neu und alt `VALID`. Fall 2: Der Speicher weist `promote` ab; `check` zeigt neu `VALID`. Fall 3: Jemand setzt das Passwort von Hand, während der Vorgang auf Verbraucher wartet; `check` zeigt neu `INVALID`. Dafür nennen die Schritte 7 und 8 keinen Zweig, und die Tabelle zum ungeklärten Ausgang spräche `FAILED` und Vernichten einer schon geltend geführten Generation aus. Fall 4: Für `INVALIDATE` fehlen Nachweise, `check` läuft; der Einleitungssatz lässt das Aufgeben zu, die Bedingung nicht. Der offene Vorgang verhindert jeden weiteren Wechsel, auch bei Verdacht gegen die neue Generation. | `LH-FA-07`, `LH-FA-10` | `spec/specification.md` · „Zeigt ein danach begonnener `check` kein Ergebnis oder ist er nicht möglich, ist der Vorgang `ABANDONED`“ (Z. 181); `spec/specification.md` · „Weist der Speicher ihn ab, weicht sein Stand ab“ (Z. 120) | Für jeden offenen Zustand nach `change` ein Ende nennen, auch mit bekanntem Prüfergebnis. Festlegen, was gilt, wenn die neue Generation nach `promote` nicht mehr `VALID` ist. Wer das Ende entscheidet, ist Frage 1 | Offener Vorgang ohne Ende |
| F-399 | MEDIUM | `NOT_SENT` setzt den Vorgang immer auf `READY` und erlaubt PAM, von selbst erneut aufzurufen, auch nach einem früheren ungeklärten Aufruf. Fall: Der erste `change` ist `UNKNOWN`. Eine Person ordnet die Fortsetzung an, die Referenz lässt sich nicht auflösen, Ergebnis `NOT_SENT`. Der Vorgang steht in `READY`: Die Tabelle zum ungeklärten Ausgang gilt nicht mehr, und PAM sendet den zweiten Aufruf ohne Person. | `LH-FA-12`, `LH-FA-07` (Negative) | `spec/specification.md` · „Der Vorgang steht wieder in `READY`; PAM darf nach erneuter Prüfung aufrufen“ (Z. 112) | Nach `READY` nur, wenn noch kein Aufruf gesendet ist; sonst zurück nach `UNRESOLVED`, und ein weiterer Versuch braucht wieder die Anordnung | Zustand verliert den früheren Aufruf |
| F-400 | MEDIUM | Eine abweichende Kennung ist `NOT_SENT`, also wiederholt PAM aus `READY` ohne Ende; eine Obergrenze oder Wartezeit fehlt für jede Ursache. Zugleich sagt „Aufnahme eines Kontos“, das Konto sei neu aufzunehmen, und `SPEC-050`, der Wechsel sei abgewiesen. Fall: Das Konto wurde gelöscht und gleichnamig neu angelegt. Der Vorgang bleibt offen und sperrt das Credential; wie die neue Aufnahme neben ihm und dem alten `ManagedCredential` beginnt, steht nicht da. | `LH-FA-01`, `LH-FA-07` | `spec/specification.md` · „sonst ist das Ergebnis `NOT_SENT` mit `CREDENTIAL_IDENTITY_MISMATCH`“ (Z. 2002); `spec/specification.md` · „und das Konto ist neu aufzunehmen“ (Z. 66) | Bei `CREDENTIAL_IDENTITY_MISMATCH` endet ein Vorgang ohne gesendeten Aufruf als `FAILED`, und das alte Credential wird abgeschlossen. Für die übrigen Ursachen Abstand oder Grenze der Wiederholung nennen | Endlose Wiederholung |
| F-401 | MEDIUM | Nach einem Restore zählt die höchste dem Speicher bekannte Generation, gleich in welchem Zustand. Fall: Sicherung mit 5; danach 6 abgeschlossen, 7 gescheitert und vernichtet. PAM bildet 7 nach. `check` verlangt für sie eine Referenz, die es nach dem Vernichten nicht gibt; 6, die geltende, zählt als alte. Der Vorgang bleibt `UNRESOLVED` oder endet mit `CREDENTIAL_STATE_UNKNOWN`, obwohl Speicher und Ziel 6 übereinstimmend zeigen. Kennt der Sicherungsstand außerdem einen eigenen offenen Vorgang, sind danach zwei offen; `SPEC-045` und `openOperation` lassen nur einen zu. | `LH-FA-17`, `LH-FA-07`; `SPEC-045`, `SPEC-051` | `spec/specification.md` · „bildet PAM ihren Vorgang mit der `operationId` aus dem Speicher als `UNRESOLVED` nach“ (Z. 206); `spec/specification.md` · „Je Credential ist höchstens ein Vorgang weder `COMPLETED` noch `FAILED` noch `ABANDONED`“ (Z. 2074) | Vernichtete Generationen auslassen und `CURRENT` und `CANDIDATE` unterscheiden. Sagen, was mit einem älteren offenen Vorgang geschieht, wenn eine höhere nachgebildet wird | Zustand im Speicher nicht ausgewertet |
| F-402 | MEDIUM | Ob nach einem gescheiterten Vorgang der Wechsel wegen Verdachts von selbst beginnt, ist widersprüchlich. Fall: Ein fälliger Wechsel ist `UNRESOLVED`, dann kommt ein Verdacht. Nach der Frist ist der Vorgang `FAILED`. „Anlass während eines Vorgangs“ sagt, danach folge sofort ein zweiter Wechsel. „Offene Anlässe“ sagt, nach einem gescheiterten beginne keiner von selbst. Nach dem zweiten Satz gilt das kompromittierte Credential weiter, bis eine Person anordnet, obwohl für den Verdacht noch gar kein Wechsel versucht wurde. | `LH-FA-10`, `LH-FA-07` | `spec/specification.md` · „Nach einem gescheiterten beginnt keiner von selbst“ (Z. 86); `spec/specification.md` · „folgt sofort danach ein zweiter Wechsel“ (Z. 154) | Die Sperre auf Anlässe beschränken, für die der gescheiterte Vorgang selbst begonnen war. Für einen erst danach oder währenddessen gemeldeten Verdacht beginnt PAM einmal von selbst | Zwei Regeln widersprechen sich |
| F-403 | MEDIUM | Ein offener Verdacht verhindert die Herausgabe nur während eines Vorgangs. Fall: Der Wechsel wegen Verdachts scheitert an einer Passwortregel, oder es gibt keine Wechselregel. Kein Vorgang ist offen, der Stand ist `KNOWN`. Nach dem Text darf PAM das als kompromittiert gemeldete Credential einem neuen Grant herausgeben. | `LH-FA-10` („keine neue Freigabe darf daraus abgeleitet werden“), `LH-FA-06` | `spec/specification.md` · „ist die neue Generation im Speicher geltend und besteht kein Verdacht, darf es diese herausgeben“ (Z. 193) | Solange `COMPROMISE` am Credential offen ist, gibt PAM es nicht heraus, mit und ohne Vorgang | Herausgabe trotz Verdachts |
| F-404 | MEDIUM | Der Text lässt Begünstigte bei vier Handlungen ausdrücklich zu und begründet das damit, dass kein alter Wert wieder gilt. Diese Abgrenzung hat der User für diese Handlungen nicht entschieden, und für den Abbruch trägt die Begründung nicht: Der alte Wert gilt dann weiter. Fall: As Grant ist beendet, A kennt das Passwort und hat die Berechtigung zum Abbrechen. A bricht den Vorgang `GRANT_END` vor dem Schreibaufruf ab. Von selbst beginnt kein neuer, A kann sich weiter anmelden, bis jemand anderes handelt. | `LH-FA-10`, `LH-FA-03` | `spec/specification.md` · „Begünstigte sind dabei nicht ausgeschlossen, weil niemand dadurch einen Wert erfährt und kein alter wieder gilt“ (Z. 227) | Entscheidung des Auftraggebers (Frage 2). Zumindest die Begründung für den Abbruch berichtigen | Personenentscheidung ohne Auftrag |
| F-405 | MEDIUM | Was nach einer widerlegten Feststellung `PROCESS_ENDED` gilt, ist doppelt und verschieden geregelt. `SPEC-039` sagt, der Vorgang gelte wieder als ungeklärt; LH-FA-07.a hält nur weitere Generationen an. Fall: Der Wechsel auf 6 ist aufgegeben, der auf 7 abgeschlossen, 6 ist im Speicher vernichtet. Danach wirkt der alte Aufruf und setzt 6. Nach `SPEC-039` ist der endgültig beendete Vorgang wieder offen. Im Ziel gilt ein Wert, den niemand hat, und PAM führt 7 als `KNOWN`. Dass jemand nach dem Abschluss noch prüft und die Wirkung bemerkt, steht nirgends. | `LH-FA-12`, `LH-QA-04`; `SPEC-039` | `spec/specification.md` · „Wird die Feststellung widerlegt, setzt PAM keine weitere Generation, bis zwei Personen neu festgestellt haben“ (Z. 184); `spec/specification.md` · „er gilt dann wieder als ungeklärt“ (Z. 1828) | Eine gemeinsame Regel: Zustand des alten Vorgangs, Stand des Credentials (`CREDENTIAL_STATE_UNKNOWN`) und Exposition. Festlegen, wann PAM nach einem Aufgeben noch prüft | Widerlegung ohne Folge |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-406 | LOW | Der Text führt weitere Entscheidungen von Personen ein, die weder der User getroffen hat noch der Absatz „Personen“ nennt: einen weiteren `invalidate` anordnen, einen abweichenden Speicher klären, und den Ausschluss von der Freigabe einer Regel, wenn die Person einem Verbraucher zugeordnet ist. Außerdem nimmt die Freigabe einer Regel ein vorhandenes Konto ohne BLF-Anteil auf und steht damit für dessen Übernahme. | `LH-FA-07`, `LH-FA-13` | `spec/specification.md` · „einen weiteren Aufruf ordnet eine berechtigte Person an“ (Z. 135); `spec/specification.md` · „eine berechtigte Person klärt es mit dem Betreiber“ (Z. 121); `spec/specification.md` · „und keinem Verbraucher zugeordnet“ (Z. 56) | Vom User bestätigen lassen (Frage 3) und im Absatz „Personen“ vollständig aufführen | Personenentscheidung ohne Auftrag |
| F-407 | LOW | Ein weiteres Credential meldet PAM nach dem Abschluss „als Abweichung“, bis es entfernt ist. `DriftRecord` verlangt aber den Typ `Drift` der BLF, und nach dem Abschluss ist kein weiterer `check` vorgesehen, der das Ende zeigt. Kann ein Ziel andere Credentials nicht auflisten, bleibt nach jedem Wechsel eine Meldung zu `UNDETERMINED` stehen, die niemand beenden kann. | `LH-FA-14`; `SPEC-030` | `spec/specification.md` · „PAM meldet es als Abweichung und eskaliert es“ (Z. 141) | Träger und Ende der Meldung festlegen, `UNDETERMINED` als Grenze der Bindung einmal ausweisen | Meldung ohne Ende |
| F-408 | LOW | Zur Aufnahme fehlen Angaben. Die beim Vorlegen gelesene Kennung, die die freigebende Person sieht, hat in `RotationPolicy` und `PolicyDecision` kein Feld. `identify` steht nicht unter den nachzuweisenden Operationen. `SPEC-005` nennt `probeSecrets` nur für Umgebungs- und Vorschauabfrage. Dass Begünstigte den Wert nicht sehen, passt nicht dazu, dass die vorlegende Person begünstigt sein darf, ohne dass der Text den Fall nennt. | `LH-FA-01`, `LH-FA-18`; `SPEC-005`, `SPEC-044` | `spec/specification.md` · „PAM liest seine Kennung beim Vorlegen, zeigt sie der freigebenden Person“ (Z. 64); `spec/specification.md` · „Die Operationen der Fähigkeit heißen `CHANGE`, `CHECK`, `INVALIDATE` und `REPEAT`“ (Z. 1999) | Die Kennung je Konto an der vorgelegten Fassung festhalten und vor der Freigabe erneut vergleichen; `identify` und `probeSecrets` in den beiden Strukturen nachziehen | Feld fehlt |
| F-409 | LOW | Zwei geänderte Regeln sind an der zweiten Stelle nicht nachgezogen. (a) Eine Nachfolge verlangt jetzt zugleich freigegebene Regeln mit demselben Speicher; LH-FA-18.b, „Nachfolge“, und der Freigabeantrag nennen diese Bedingung nicht. Bei einem dauerhaft gesperrten Adapter ist der genannte Ausweg „Neuaufbau“ nicht ausführbar. (b) In `SPEC-006` lässt der erste Punkt für `CHECK` und `INVALIDATE` die jetzt freigegebene Fassung zu, der dritte verlangt für einen begonnenen Vorgang weiter die vom Beginn. Wörtlich zählt ein neuer Nachweis dann doch nicht. | `LH-FA-18`; LH-FA-18.b; `SPEC-006`, `SPEC-034` | `spec/specification.md` · „und zugleich freigegeben sein; sonst bleibt der Neuaufbau“ (Z. 219); `spec/specification.md` · „für einen begonnenen Vorgang gleich der, unter der er begann“ (Z. 1587) | Die Bedingung in LH-FA-18.b und im Antrag nennen, für den gesperrten Adapter auf „Mit Rest stilllegen“ verweisen. Die Ausnahme auch im dritten Punkt ergänzen | Regel nur an einer Stelle geändert |
| F-410 | LOW | Kommt der Verdacht erst nach dem Aufruf von `invalidate`, ist nur die alte Generation beendet. Schritt 8 verlangt jetzt `others = NONE`, ein weiterer Aufruf braucht aber eine Anordnung. Fall: Vorgang in `INVALIDATING`, Verdacht, daneben gilt ein fremder Schlüssel. PAM wartet auf eine Person, obwohl bei Verdacht sonst alles sofort läuft; auch der zweite Wechsel wartet so lange. | `LH-FA-10` | `spec/specification.md` · „einen weiteren Aufruf ordnet eine berechtigte Person an“ (Z. 135) | Bei einem neu hinzugekommenen Verdacht den Aufruf ohne `previous` einmal von selbst zulassen | Verdacht wartet auf Anordnung |
| F-411 | LOW | „Zurückziehen verlangt dieselben zwei Personen“ liest sich so, als müssten es die beiden sein, die freigegeben haben. Verlässt eine das Unternehmen, wäre die Regel nicht mehr zurückziehbar. Entschieden ist: zwei Personen wie bei der Freigabe. | Entscheidung 10 des Users | `spec/specification.md` · „verlangt dieselben zwei Personen mit derselben Abgrenzung“ (Z. 59) | „verlangt ebenfalls zwei verschiedene Personen mit derselben Abgrenzung“ | Mehrdeutiger Wortlaut |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-412 | INFO | Der Adapter erhält beim Erzeugen einen `SecretProvider`, der nur „die Referenzen des gerade laufenden Aufrufs“ auflöst. Ein Adapter ist je Komposition ein Objekt und bedient mehrere Mandanten gleichzeitig; wie der Provider gleichzeitige Aufrufe trennt, sagt der Text nicht. | `LH-QA-02`, `LH-QA-03` | `spec/specification.md` · „der allein die Referenzen des gerade laufenden Aufrufs auflöst“ (Z. 2016) | Nebenläufigkeit nicht genannt |

## Fragen an den User

1. Ein Vorgang lässt sich prüfen, aber nicht abschließen, etwa weil das Ziel das Beenden der alten Generation dauerhaft
   ablehnt. Wer darf ihn beenden: zwei nicht begünstigte Personen wie bei einem unprüfbaren? (F-398)
2. Dürfen Begünstigte einen Vorgang abbrechen, ihn fortsetzen, das Ende der alten Generation anordnen und einen neuen
   Wechsel anordnen? Beim Abbruch bleibt ihr eigener Zugang länger gültig. (F-404)
3. Stimmen diese Festlegungen des Textes? (F-406)
   - Eine Person ordnet einen weiteren Versuch an, die alte Generation zu beenden.
   - Eine Person klärt mit dem Betreiber einen abweichenden Speicher.
   - Wer einem Verbraucher zugeordnet ist, darf die Regel nicht freigeben.
   - Mit der Freigabe der Regel ist ein vorhandenes Konto ohne BLF-Anteil aufgenommen; eine eigene Entscheidung wie bei
     der Übernahme gibt es nicht.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Entscheidungen 1 bis 9 des Users | Im Text umgesetzt; darüber hinausgehende Festlegungen: F-404, F-406 |
| Entscheidung 10 | Umgesetzt, Wortlaut mehrdeutig: F-411 |
| Umfang gegenüber `spec/lastenheft.md` | Der Entwurf erweitert es nicht |
| Klartext | Keine Struktur und kein Code trägt einen Wert; Referenzen stehen nicht im Audit |
| Zustände in Text, Tabelle und `SPEC-045` | Dieselben Namen; `ABANDONED` ist überall als Ende geführt außer in F-405 |
| `spec/architecture.md` | Ohne Befund |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle; Zeilen über 120 Zeichen nur in Tabellen und Code |
| `make gates` | Grün mit diesem Report |

## Nicht geprüft

- Die Umsetzung; es gibt noch keinen Code.
- Die Entscheidungen des Users an ihrer Quelle; maßgeblich war die Aufzählung im Auftrag.
- open-iam erneut; die zitierten Stellen sind gegenüber dem ersten Lauf unverändert.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 2 |
| MEDIUM | 8 |
| LOW | 6 |
| INFO | 1 |

Von den 26 früheren Findings sind 23 behoben und 3 teilweise.

## Verdikt

Nicht bereit zum Commit. F-396 kann weiterhin den einzigen geltenden Wert vernichten, F-397 meldet einen Entzug als
erfüllt, obwohl das alte Credential gilt. Beide sind vorher zu beheben, ebenso die MEDIUM-Findings. F-398 und F-404
hängen an den Fragen 1 und 2.
