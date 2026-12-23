# Review-Report: Übernahme vorhandener Ressourcen und Abgleich mit open-iam ea94b71be — 2026-12-23

**Review-Art:** Plan — Prüfung der Änderung gegen Lastenheft, Entscheidungen des Auftraggebers und externen Vertrag.

**Gegenstand** (uncommittet, Basis `9a51777`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `4c32629c7279524904e75ba77dd9b13fdf79029edba674ef5bd2b74744beff13` |
| `spec/architecture.md` | `b8df486745f53cebb11e01f971e730abd1d1974c2f914f8b9d01c57f8b7d49d7` |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`:
  `LH-FA-01`, `LH-FA-03`, `LH-FA-10` bis `LH-FA-14`, `LH-FA-17`, `LH-FA-18`, `LH-QA-02` bis `LH-QA-10`
- Externer Vertrag open-iam `ea94b71be`, verglichen mit `e328a3b7f`: `open-iam:SPEC-674` bis `open-iam:SPEC-680`,
  Unterschiede in `open-iam:SPEC-681` und `open-iam:SPEC-682`, dazu `open-iam:SPEC-443`
- [ADR-0001](../plan/adr/0001-modulschnitt.md) (Proposed), `AGENTS.md` §3, `harness/conventions.md` §Fremde Kennungen
- Feste Entscheidungen des Auftraggebers laut Auftrag: zwei Personen je Übernahme; bei ersetzter Ressource gibt die
  erste Person die Zuordnung auf, die zweite übernimmt; an die BLF geht die handelnde Person; offene Entzüge sperren
  keinen Wechsel; [ADR-0001](../plan/adr/0001-modulschnitt.md) bleibt Proposed. Risiken daraus stehen nur als INFO.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

---

## Durchgespielte Abläufe

| Ablauf | Ergebnis |
|---|---|
| Übernahme ohne Störung, auch nach fehlendem Nachweis für das Anlegen | trägt |
| Konto wird zwischen Freigabe und Schreiben ersetzt | trägt; die BLF vergleicht `targetIdentity` vor jedem Aufruf |
| Dieselbe Person auf beiden Seiten, auch nach dem Aufgeben | trägt; kein Weg an den zwei Personen vorbei gefunden |
| Unbekannte Antwort oder Neustart, freigebende Person verliert ihr Recht | Ausgang bleibt offen: F-225 |
| Person verwirft den Übernahmeauftrag, während PAM wiederholt | die Übernahme beginnt neu: F-224 |
| Freigabesperre zwischen Stellen und Ausführen | die Übernahme kann trotzdem gelingen: F-226 |
| Erneute Freigabe der Bindung während der Übernahme | nicht geregelt: F-225, F-226 |
| Gesperrtes Konto wird ersetzt, danach Übernahme | das Deaktivieren hat keinen Platz im Antrag: F-227 |
| Entzug während der Übernahme, letzter Bedarf entfällt | Exposition bleibt sichtbar, der Ausweg fehlt: F-235 |
| Restore mit Übernahme nach der Sicherung | geht im Abgleich unter: F-229 |
| Freigabe der Bindung mit unbekannter Antwort, Vergleich über `approvedVersion`, auch bei Nachfolge und Restore | trägt |
| Entzug verworfen, danach Stilllegung | keine Exposition geht verloren, aber die Stilllegung gelingt nicht: F-222, F-223 |

## Findings — HIGH

### F-222 — HIGH

- **Befund:** Der Text sagt, ein verworfener Entzug sei in der BLF aufgegeben und hindere die Stilllegung nicht mehr.
  Für die Fälle, in denen PAM das Verwerfen zulässt, stimmt das nicht. PAM lässt es nur ohne Grundbedarf zu, also bei
  `presenceGrants = true`. Dort ist `onLastDemand` immer `REMOVE` oder `DISABLE`, und offen ist die **Behandlung** der
  verwaisten Ressource. Diese gibt `DISCARD` nicht auf. Beenden könnte sie `KEEP`, aber das verwendet PAM nicht.
- **Wortlaut der Quelle:** `open-iam:SPEC-677` Nr. 5: „`DISCARD` gibt die Mitglieder, Einträge und Feldwerte auf […] Bei
  einer Ressource nach SPEC-679 Nr. 4 e) gibt es außerdem die Behandlung auf, die der Auftrag ausführt; sonst endet
  diese allein nach SPEC-675 Nr. 2 b) und c).“ `open-iam:SPEC-675` Nr. 7: „**Offen** ist eine Ressource mit […], wenn
  sie verwaist ist, ausstehender Behandlung nach `DISABLE` oder `REMOVE` […] außer nach `KEEP`“.
  Der Vertragsfall `PRV-CT-158` prüft genau das: „Nach `DISCARD` des Entzugs von a steht das Löschen aus, nach `KEEP`
  gelingt `retireBinding`.“ Allein bei `RETAIN` genügt das Verwerfen. `PRV-CT-166` verlangt bei einer aufgegebenen
  Zuordnung ebenfalls `BINDING_IN_USE`, „bis `KEEP` und das Verwerfen des Entzugs nichts mehr ausstehen lassen“.
- **Szenario:** Neuaufbau. Ein Konto mit `REMOVE` wurde von Hand gelöscht, danach wechselte der Zugang; sein Fehlen ist
  mehrdeutig. Eine Person verwirft den Löschauftrag. PAM zeigt ihr den Rest an und ruft `retireBinding`. Die BLF
  antwortet dauerhaft `BINDING_IN_USE`, und die neue Bindung ist `BINDING_OVERLAP`. Dasselbe gilt nach
  `releaseOwnership` ohne lebenden Bedarf: Die Behandlung „steht weiter aus“ (`open-iam:SPEC-675` Nr. 4 e) (2)).
- **Quelle:** `LH-FA-10`, `LH-FA-18`; `open-iam:SPEC-675` Nr. 2 c), 4 e), 7; `open-iam:SPEC-677` Nr. 5
- **Pfad:** `spec/specification.md` · „bestätigt. In der BLF ist er damit aufgegeben“ (Z. 366); „ein Rest besteht, der
  nicht verworfen ist“ (Z. 694); „keine Löschfreigabe. `KEEP` verwendet PAM nicht.“ (Z. 390)
- **Vorschlag:** PAM erklärt nach dem Verwerfen durch eine Person `KEEP`, sofern die Behandlung aussteht, und führt die
  Exposition selbst weiter. Dafür die Aussage zu `KEEP` und die Berechtigung `RELEASE_REMOVAL` anpassen. Ohne `KEEP`
  müssen die beiden geänderten Sätze zurück auf „hindert die Stilllegung weiter“.
- **Verifizierbar:** nein · **Klasse:** Aussage über den fremden Vertrag falsch

## Findings — MEDIUM

### F-223 — MEDIUM

- **Befund:** Schritt 3 des Neuaufbaus lässt die Grundbedarfe erst entfallen, „sobald alle Entzüge verifiziert sind“.
  Ein verworfener Entzug wird nie verifiziert. Damit bleiben die Grundbedarfe stehen, und ein lebender Bedarf hindert
  die Stilllegung. Der nächste Satz sagt das Gegenteil.
- **Szenario:** Eine Bindung führt eine Klasse mit und eine ohne Zugang durch Anwesenheit. Ein Entzug der ersten ist
  verworfen. Die Grundbedarfe der zweiten bleiben, `retireBinding` ist `BINDING_IN_USE`. Bei
  `presenceGrants = false` ist es ein Kreis: Verwerfen verlangt, dass kein Grundbedarf besteht, und der entfällt erst
  nach dem Verifizieren.
- **Quelle:** `LH-FA-18`; `open-iam:SPEC-675` Nr. 7 e): „Hat keine Ressource der Bindung einen lebenden Bedarf“
- **Pfad:** `spec/specification.md` · „entfallen, sobald alle Entzüge verifiziert“ (Z. 692)
- **Vorschlag:** „sobald jeder Entzug verifiziert oder verworfen ist“, und im Neuaufbau den Grundbedarf einer Ressource
  entfallen lassen, wenn eine Person ihren Rest verwirft. Der Satz zum fehlenden Ausweg (Z. 370) ist dann einzugrenzen.
- **Verifizierbar:** nein · **Klasse:** Zwei Regeln heben sich auf

### F-224 — MEDIUM

- **Befund:** PAM wiederholt `adopt`, bis der Auftrag „endgültig beendet“ ist. Beendet ihn jemand zwischen zwei
  Wiederholungen, legt die nächste einen neuen Auftrag an. Dass zu einem Antrag nur ein Vorgang entstehen darf, steht
  nicht da.
- **Wortlaut der Quelle:** `open-iam:SPEC-675` Nr. 5 d): Der Aufruf „übernimmt ausschließlich die gleiche noch offene
  Absicht“; nach dem Verwerfen gibt es keine offene. `open-iam:SPEC-443` Nr. 5: „Endet die Operation mit einem
  Fehlercode, entsteht keine Aufzeichnung; ein neuer Aufruf mit derselben Kennung wird vollständig neu geprüft“.
- **Szenario:** Die Übernahme steht in `QUARANTINED`. Eine Person verwirft sie, weil das Konto falsch ist. PAM hat den
  Zustand kurz davor gelesen und wiederholt `adopt`. Antrag und Sollversion gelten noch, der `OrderStore` nimmt den
  Auftrag an, und das Konto wird gegen die Entscheidung übernommen.
- **Quelle:** `LH-FA-12`, `LH-QA-04`
- **Pfad:** `spec/specification.md` · „antwortet die BLF mit `WRITE_LOCKED`; PAM wiederholt“ (Z. 420); „dafür nur
  `RELEASED`“ (Z. 422)
- **Vorschlag:** Der `OrderStore` hält den Bezug zum Antrag in derselben Transaktion fest und lehnt nach dem Ende einer
  Übernahme jede weitere zum selben Antrag ab. Ein `DISCARD` setzt den Antrag in derselben Transaktion auf `FAILED`.
- **Verifizierbar:** nein · **Klasse:** Wiederholung hebt eine Entscheidung auf

### F-225 — MEDIUM

- **Befund:** Den Ausgang einer Übernahme erfährt PAM nur über die Antwort auf den wiederholten Aufruf. Dafür muss die
  freigebende Person noch berechtigt sein, und Soll- und Bindungsrevision müssen noch stimmen. Ein Weg über das Lesen
  fehlt, anders als bei der Freigabe einer Bindung. Auch für einen Antrag in `EXECUTING` nach einem Restore ist nichts
  gesagt.
- **Wortlaut der Quelle:** `open-iam:SPEC-675` Nr. 5 d): „ein neuer Aufruf derselben Ressource autorisiert und prüft
  erneut“; „allein die regulär berechtigte Wiederholung“ erhält den Beleg. Nr. 5 c) (1) vergleicht „die aktuelle
  Soll-/Bindungsrevision“.
- **Szenario:** Person B gibt frei, die Übernahme läuft, B verliert ihre Berechtigung oder die Bindung erhält eine neue
  Fassung. Die BLF verifiziert und führt das Konto als `ADOPTED`. Jede Wiederholung wird abgewiesen. Der Antrag bleibt
  in `EXECUTING`, sperrt jeden weiteren für diese Ressource, und PAM hält das Konto weiter für fremd.
- **Quelle:** `LH-QA-04`, `LH-FA-17`
- **Pfad:** `spec/specification.md` · „`ADOPTED` setzt voraus, dass die BLF die verifizierte Übernahme“ (Z. 1211)
- **Vorschlag:** Den Ausgang über `resource` klären: `ownership` mit `proof = ADOPTED` heißt gelungen; ohne Nachweis und
  ohne offenen Auftrag heißt es gescheitert. Dieselbe Regel einmal nach einem Restore anwenden, danach ist der Antrag
  hinfällig.
- **Verifizierbar:** nein · **Klasse:** Ausgang nicht feststellbar

### F-226 — MEDIUM

- **Befund:** Die Voraussetzungen aus Nr. 1 prüft PAM nur beim Annehmen des Antrags. Vor dem Ausführen vergleicht Nr. 5
  allein Kennung, Unterschiede, Sollversion und Revisionsstand, nicht aber Freigabesperre und Nachweise. Nach dem Aufruf
  hängt `ReleaseCheck` an „Antrag und Sollversion“; der Revisionsstand der Bindung fehlt dort.
- **Wortlaut der Quelle:** `open-iam:SPEC-677` Nr. 6: „ein einschränkender und ein neutraler laufen“, auch unter
  `BINDING_HOLD`. `open-iam:SPEC-675` Nr. 5 c): Die Freigabe „bezieht sich auf dieselbe Ressource, Zielbindung und
  Bindungsrevision“.
- **Szenario:** (a) Nach dem Stellen ändert sich die Zielumgebung, die Bindung trägt `TARGET_ENVIRONMENT_CHANGED`. Die
  zweite Person gibt frei. Die Übernahme entfernt nur Mitglieder oder ändert nichts; das Anhalten greift nicht, und das
  Konto ist trotz Freigabesperre übernommen. (b) Die Bindung wird während der Übernahme gesperrt und später mit neuer
  Fassung freigegeben. Der wartende Auftrag läuft dann mit einer Übernahmefreigabe für den alten Stand weiter.
- **Quelle:** `LH-FA-12`, `LH-FA-13`
- **Pfad:** `spec/specification.md` · „5. **Ausführen.** Unmittelbar danach liest PAM erneut.“ (Z. 417);
  „`RELEASED`, solange Antrag und Sollversion gelten.“ (Z. 423)
- **Vorschlag:** In Nr. 5 alle Voraussetzungen aus Nr. 1 erneut prüfen, auch vor jeder Wiederholung. `ReleaseCheck`
  zusätzlich an `bindingVersion` binden; bei Abweichung endet die Übernahme, und ein neuer Antrag ist nötig.
- **Verifizierbar:** nein · **Klasse:** Prüfung vor der Wirkung unvollständig

### F-227 — MEDIUM

- **Befund:** Nach „Ersetzte Ressource“ weist die Vorschau jeden noch geschuldeten Entzug aus. `AdoptionContent` hat
  dafür kein Feld: `enables` gibt es, ein Deaktivieren nicht, ebenso wenig eine ausstehende Behandlung. Der `OrderStore`
  nimmt aber nur Operationen an, die in den freigegebenen Unterschieden liegen.
- **Wortlaut der Quelle:** `open-iam:SPEC-675` Nr. 4 e) (3): „Die Vorschau weist auch jeden noch geschuldeten Entzug
  aus, einschließlich eines Deaktivierens, und die ausstehende Behandlung nach `DISABLE` oder `REMOVE`.“
- **Szenario:** Ein Konto ist durch eine Schutzmaßnahme gesperrt und wird im Ziel durch ein aktives gleichen Namens
  ersetzt. Die Übernahme müsste es deaktivieren. Diese Operation steht nicht im Antrag. PAM lehnt den Auftrag ab, und
  die Sperre wird nie wirksam; oder es nimmt ihn an, und beide Personen haben die Wirkung nicht gesehen.
- **Quelle:** `LH-FA-10`, `LH-FA-13`
- **Pfad:** `spec/specification.md` · „removedMembers: Set<Text>, enables: Boolean“ (Z. 1195); „Vorschau weist auch
  jeden noch geschuldeten Entzug aus“ (Z. 438)
- **Vorschlag:** `enables` durch `activeChange: NONE | ENABLE | DISABLE` ersetzen und eine Angabe für geschuldete
  Entzüge und die ausstehende Behandlung ergänzen; Nr. 3 der Übernahme entsprechend erweitern.
- **Verifizierbar:** nein · **Klasse:** Schema trägt die Regel nicht

### F-228 — MEDIUM

- **Befund:** `INVENTORY_CLEARED` braucht jetzt die Liste aus `findings`, und PAM entnimmt sie erst „beim Stellen“. Die
  BLF löscht sie aber bei jedem Start mit `RestoreNotice`, und PAM verlangt diese Angabe bei jedem Start bis zur
  Freigabe der Restore-Sperre. Nach einem Austausch der Komposition ist kein neuer Lauf möglich.
- **Wortlaut der Quelle:** `open-iam:SPEC-679` Nr. 1: „Jede Liste entfällt spätestens `INVENTORY_FINDING_RETENTION` nach
  `endedAt`, mit `RETIRED` der Bindung und mit `RestoreNotice` in `applyRestore`.“ Ist die Bindung nicht `ACTIVE`, endet
  ein Lauf `INCOMPLETE`.
- **Szenario:** Nach einem Restore läuft der Bestandslauf wie verlangt vor dem Austausch. Der Betreiber startet mit der
  neuen Adapterversion und derselben `restoreId`. Die Liste ist `EXPIRED`, die Bindung trägt die Versionssperre, ein
  neuer Lauf endet unvollständig. Der Antrag ist nicht stellbar, außer mit `STATES_COVERED` oder nach einem Rückbau der
  Komposition. Dasselbe tritt ein, wenn die Frist (Vorgabe 30 Tage) abläuft.
- **Quelle:** `LH-FA-17`, `LH-FA-18`
- **Pfad:** `spec/specification.md` · „entnimmt PAM beim Stellen `findings`“ (Z. 1140); „vor, weil danach die
  Versionssperre keinen Lauf mehr zulässt“ (Z. 482)
- **Vorschlag:** PAM liest `findings` unmittelbar nach dem Ende jedes vollständigen Laufs nach einem Restore und hält
  die beiden Angaben selbst fest; der Antrag übernimmt sie von dort.
- **Verifizierbar:** nein · **Klasse:** Reihenfolge nicht ausführbar

### F-229 — MEDIUM

- **Befund:** Der Abgleich nach einem Restore nennt Bindungen, Sperren, Grants, Übergaben, Credential-Generationen und
  Sitzungen, aber weder Übernahmen noch aufgegebene Zuordnungen. Das Lastenheft verlangt den Abgleich ausdrücklich auch
  für Eigentumsnachweise.
- **Wortlaut der Quelle:** `LH-FA-17`: „darf die Gültigkeit von Freigaben, Credential-Generationen oder
  Eigentumsnachweisen nicht allein aus zurückgesetzten Daten oder externem Istzustand abgeleitet werden“.
- **Szenario:** Nach der Sicherung übernimmt PAM ein Konto und schreibt Rechte. Der Restore setzt beides zurück. Das
  Konto gilt wieder als fremd und zählt nur in `unmanagedHidden`. Endet der Grant, kann PAM die Rechte nicht entziehen.
  Beim Abgleich legt PAM die verlorene Übernahme niemandem vor, und die Restore-Sperre wird freigegeben, ohne dass die
  Exposition geführt ist.
- **Pfad:** `spec/specification.md` · „2. PAM legt berechtigten Personen Bindungen samt Sperren“ (Z. 461)
- **Vorschlag:** Übernahmen und aufgegebene Zuordnungen in Nr. 2 aufnehmen. Eine Übernahme nach der Sicherung wird als
  Exposition geführt, bis sie erneut durchgeführt oder im Ziel bereinigt ist.
- **Verifizierbar:** nein · **Klasse:** Aufzählung unvollständig

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-230 | LOW | Die Bedingungen von `releaseOwnership` fehlen teilweise. Der Umbenennungsbefund endet erst, wenn ein **späterer** vollständiger Lauf das alte Objekt nicht mehr zeigt oder eine andere Ressource es führt; bis dahin ist der Aufruf `OBJECT_VERSION_CONFLICT`. Wer das alte Konto löscht und sofort aufgibt, scheitert also. „Zurückbenannt“ geht nicht, solange das neue den Namen belegt. `causeCode` ist ein Code aus höchstens 64 Großbuchstaben, Ziffern und Unterstrichen; ein freier „Grund“ ist `SCHEMA_VALIDATION_FAILED`. Die Kennung nennt `resource` nicht, sie stammt nur aus der Vorschauabfrage. | `open-iam:SPEC-675` Nr. 4 e), 5 f); `open-iam:SPEC-677` Nr. 6 a) | `spec/specification.md` · „gelöscht oder zurückbenannt, oder PAM übernimmt sie“ (Z. 434); „und nennt Grund und Kennung der neuen Ressource“ (Z. 435) | Zweiten Bestandslauf nennen; „zurückbenannt“ nur zusammen mit dem Entfernen des neuen Kontos; Grund in PAM festhalten und der BLF einen festen Code geben; Kennung aus der Vorschauabfrage | Vertragsbedingung fehlt |
| F-231 | LOW | „zeigt die BLF das mit `identityChanged`“ gilt nicht, wenn PAM das Konto selbst gelöscht hat und danach ein gleichnamiges erscheint. Es ist dann fremd, der Löschauftrag endet mit `OWNERSHIP_MISSING`, und `releaseOwnership` ist „dafür nicht nötig“. Wer dem Ablauf folgt, erhält `OBJECT_VERSION_CONFLICT`. | `open-iam:SPEC-675` Nr. 4 a) und e) | `spec/specification.md` · „die BLF das mit `identityChanged`“ (Z. 428) | Den Fall nennen: Auftrag verwerfen, das neue Konto bleibt fremd oder wird direkt übernommen | Fall nicht erfasst |
| F-232 | LOW | Nr. 2 der Übernahme erlaubt `DISCARD` bei lebendem Bedarf, „Wiederaufnahme von Entzügen“ lässt es „nur“ ohne Bedarf zu und hält danach fest, den Entzug nicht von selbst neu anzustoßen. Wendet PAM diese Folge an und scheitert die Übernahme, ruht ein geschuldeter Entzug. Außerdem können je Art ein einschränkender und ein erweiternder Auftrag warten, nicht nur „ein Auftrag“. | `LH-FA-10`; `open-iam:SPEC-677` Nr. 1 und 5 | `spec/specification.md` · „PAM lässt es nur zu, wenn kein“ (Z. 363); „Steht für die Ressource ein Auftrag in“ (Z. 405) | An der ersten Stelle die Ausnahme nennen und die Merkregel dafür ausschließen; „jeder Auftrag“ statt „ein Auftrag“ | Zwei Regeln widersprechen sich |
| F-233 | LOW | `approvedVersion` hat jetzt zwei Bedeutungen: in `PamBinding` ein Text, in `binding` der BLF die Revision der freigegebenen Vorlage. `SPEC-006` sagt, das Feld halte „den Stand der letzten Antwort der BLF“. Eine Umsetzung kann deshalb die Revision in das falsche Feld übernehmen. | Maintainability; `open-iam:SPEC-675` Nr. 5 f) | `spec/specification.md` · „`state` und `approvedVersion` halten dann“ (Z. 967) | Das Feld von PAM umbenennen, etwa `approvedConnectorVersion`, oder die Abgrenzung in `SPEC-006` nennen | Name doppelt belegt |
| F-234 | LOW | Nach der Stilllegung führt PAM einen verworfenen Entzug weiter, „bis sein Fehlen im Ziel nachgewiesen ist“. Wie das geht, steht nicht da: Zu einer Bindung in `RETIRED` läuft kein Bestandslauf, und die Vorschauabfrage „dient allein der Vorschau“. Die Exposition bleibt so auch dann offen, wenn das Konto längst fehlt oder die neue Bindung es übernommen hat. | `LH-FA-10`; `open-iam:SPEC-679` Nr. 1 | `spec/specification.md` · „Stilllegung, bis sein Fehlen im Ziel nachgewiesen ist“ (Z. 368) | Festlegen, wer den Nachweis mit Beleg festhält, und dass eine verifizierte Übernahme durch die neue Bindung genügt | Ende nicht geregelt |
| F-235 | LOW | Endet der letzte Grant, während eine Übernahme schon Rechte geschrieben hat, ist der Auftrag überholt und die Ressource fremd. PAM kann die selbst geschriebenen Rechte nicht entziehen, und eine neue Übernahme verlangt einen lebenden Bedarf. Die Grenze nennt die Exposition, aber keinen Ausweg. | `LH-FA-10`, `LH-FA-12`; `open-iam:SPEC-677` Nr. 2 b) und e) | `spec/specification.md` · „Endet eine Übernahme nach einem Teil ihrer Änderungen“ (Z. 444) | Ergänzen: Der Betreiber bereinigt das Geschriebene im Ziel; PAM nennt ihm, was es war | Ausweg fehlt |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-236 | INFO | Risiko der Entscheidung „zwei Personen“: Die freigebende Person darf durch einen Grant an der Ressource begünstigt sein. Bei `RESET_VALUE` und `RECREATE` schließt PAM Begünstigte aus, obwohl die Wirkung ähnlich ist. Der Grant selbst ist getrennt genehmigt. | `LH-FA-03` | `spec/specification.md` · „ausgeschlossen von der Freigabe sind“ (Z. 1207) | Funktionstrennung |
| F-237 | INFO | Risiko der Entscheidung zur ersetzten Ressource: Das Aufgeben wirkt sofort und durch eine Person. Besteht das alte Konto umbenannt fort, führt die BLF dessen Entzüge nicht mehr aus und meldet sie nicht mehr. Dass es fehlt, beruht allein auf der Feststellung dieser Person; die zweite sieht sie laut `SPEC-037` nicht. Es hülfe, sie in den Antrag aufzunehmen. | `open-iam:SPEC-675` Nr. 4 e) | `spec/specification.md` · „PAM hält sie und ihre Feststellung fest“ (Z. 436) | Risiko einer Entscheidung |
| F-238 | INFO | Ein Übernahmeantrag hält Werte und Mitgliedsnamen fremder Konten unveränderlich fest. Die BLF leert solche Angaben nach Abschluss oder Löschen (`open-iam:SPEC-679` Nr. 4). Eine Aufbewahrungsregel in PAM fehlt noch. | `LH-QA-09`, `LH-RB-04` | `spec/specification.md` · „Mitglieder und Werte zeigt PAM allein den Personen“ (Z. 1215) | Aufbewahrung offen |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/specification.md` · Vergleich von `approvedVersion` mit `blfVersion` gegen `open-iam:SPEC-675` Nr. 5 f) | geprüft, ohne Befund |
| `spec/specification.md` · „Nichts Unbeteiligtes ändern“, „Startpasswort“, `initialSecretClasses` gegen `open-iam:SPEC-675` Nr. 3 und `open-iam:SPEC-678` | geprüft, ohne Befund |
| `spec/specification.md` · Felder, die das Ziel nicht vergleichbar liefert (`SPEC-001`) | geprüft, ohne Befund |
| `spec/specification.md` · `SPEC-036` gegen `open-iam:SPEC-674` Nr. 1 a) | geprüft, ohne Befund |
| `spec/specification.md` · `unmanagedOwn` und `unmanagedHidden` gegen `findings` | Bedeutung ohne Befund; Zeitpunkt: F-228 |
| `spec/specification.md` · §4, §6, verbliebene Bezüge auf `beforeExecution` oder den alten Stand | geprüft, ohne Befund; Inhalte der noch nicht angenommenen ADRs von open-iam nicht als geltend gefunden |
| `spec/architecture.md` · alle geänderten Zeilen, Rollen von `ARC-008` und `ARC-016`, Importregeln, Hard Rule 3.4 | geprüft, ohne Befund |
| `spec/lastenheft.md` · Erweiterung durch die Übernahme | geprüft, ohne Befund; `LH-FA-13` erlaubt eine ausdrücklich autorisierte Übernahme |
| `docs/plan/adr/` · [ADR-0001](../plan/adr/0001-modulschnitt.md) | geprüft, keine Änderung nötig; die Vorschauabfrage ist eine Schnittstelle in `open-pam-adapter-api` |

**Nicht geprüft:** die ADR-Texte in open-iam selbst; `open-iam:SPEC-357`, `open-iam:SPEC-428` und `open-iam:SPEC-446`
nur darauf, ob sie sich zwischen beiden Ständen geändert haben (kein Unterschied gefunden), nicht erneut im Volltext;
`open-iam:SPEC-682` nur in den geänderten Vertragsfällen; Regeln, die allein für die Fachdomäne `iam` gelten;
Commits von open-iam nach `ea94b71be`; `LH-FA-02`, `LH-FA-04` bis `LH-FA-09`, `LH-FA-15`, `LH-FA-16` und `LH-FA-19`;
`harness/README.md`; die DoD.

**Sensor:** `make gates` grün; `d-check` ohne Befund.

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 1 |
| MEDIUM | 7 |
| LOW | 6 |
| INFO | 3 |

**Finding-Klassen dieses Laufs:** Zwei Regeln heben sich auf (F-223, nach F-212 erneut) · Aufzählung unvollständig
(F-229, nach F-221 erneut) · übrige je einmal

## Verdikt

**Merge-blockierend:** ja, wegen F-222 bis F-229. Die zwei Personen sind nicht umgehbar, und die Klärung über
`approvedVersion` trägt. Offen sind der Weg nach dem Verwerfen und die Randfälle der Übernahme. F-222 verlangt eine
Festlegung, ob PAM `KEEP` verwendet; die übrigen lassen sich ohne neue Entscheidung zum Umfang beheben.

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
