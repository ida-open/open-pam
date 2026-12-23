# Review-Report: Übernahme und Abgleich mit open-iam ea94b71be, Nachprüfung — 2026-12-23

**Review-Art:** Plan — Prüfung der Korrekturen zu F-222 bis F-238; geprüft ist der Unterschied zur Vorfassung und was
er berührt.

**Gegenstand** (uncommittet, Basis `9a51777`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `c3b9ed69f8e660982657d73101a0d361e8d1072b7086f425d2f7187a2d8b8fa2` |

Die Vorfassung trägt die SHA-256 aus dem Report `2026-12-23-uebernahme-und-abgleich-ea94b71be`. Die Architektur ist
seitdem unverändert.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`: `LH-FA-10`,
  `LH-FA-13`, `LH-FA-17`, `LH-FA-18`
- Externer Vertrag open-iam `ea94b71be`: `open-iam:SPEC-119` Nr. 3, `open-iam:SPEC-674` Nr. 3, `open-iam:SPEC-675`
  Nr. 2, 4, 5 und 7, `open-iam:SPEC-676` Nr. 1, `open-iam:SPEC-677` Nr. 1 bis 7, `open-iam:SPEC-679` Nr. 1,
  `open-iam:SPEC-680`, dazu die Vertragsfälle `PRV-CT-58`, `PRV-CT-158` und `PRV-CT-162` bis `PRV-CT-166`
- Feste Entscheidungen des Auftraggebers wie im ersten Report; F-236 bleibt laut Auftrag bewusst ohne Textänderung.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-222 | behoben | Zuerst `KEEP`, danach `DISCARD`; die Reihenfolge entspricht `PRV-CT-158`. Bei `RETAIN` steht nichts aus, `KEEP` entfällt also zu Recht; der unbekannte Ausgang ist ausgenommen. Folge: F-239 |
| F-223 | behoben | Der Grundbedarf entfällt je Ressource nach dem Verifizieren oder unmittelbar vor dem Verwerfen; die Ausnahme steht auch in LH-FA-18.a. Folge: F-239 |
| F-224 | behoben | Nur ein Auftrag je Antrag, nur in `EXECUTING`; das Scheitern steht in derselben Transaktion. Folge: F-240 |
| F-225 | behoben | Der Ausgang folgt aus Auftrag und Eigentumsnachweis. Folgen: F-241, F-243, F-244 |
| F-226 | behoben | Alle Voraussetzungen vor jedem Aufruf; `ReleaseCheck` nennt den Revisionsstand der Bindung; das Verhalten einer später entstehenden Sperre ist ausdrücklich geregelt |
| F-227 | behoben | `activeChange`, `owedRemovals` und `pendingTreatment`. Folge: F-245 |
| F-228 | behoben | PAM hält beide Angaben gleich nach dem Lauf mit der `runId` fest |
| F-229 | teilweise | Übernahmen und aufgegebene Zuordnungen stehen in Nr. 2; die Exposition einer verlorenen Übernahme fehlt weiter: F-242 |
| F-230 | behoben | Weiterer Bestandslauf, Code als Grund, Kennung aus der Vorschauabfrage; „zurückbenannt“ ist entfallen |
| F-231 | behoben | Eigener Absatz zur selbst gelöschten Ressource. Randfall: F-248 |
| F-232 | teilweise | Ausnahme genannt, „jeden Auftrag“; die Merkregel gilt dem Wortlaut nach weiter auch für die Ausnahme: F-247 |
| F-233 | behoben | Beide Bedeutungen von `approvedVersion` sind abgegrenzt |
| F-234 | behoben | Das Ende verlangt die Feststellung einer berechtigten Person mit Zeitpunkt |
| F-235 | behoben | Der Ausweg über den Betreiber und die Feststellung ist genannt |
| F-236 | angenommen | Keine Textänderung; der Auftraggeber wird informiert |
| F-237 | behoben | `replacementFinding` und `replacementFoundAt` sind Pflicht und werden der zweiten Person gezeigt |
| F-238 | behoben | Die fehlende Aufbewahrungsregel ist als offen benannt |

## Prüfung der genannten Schwerpunkte

| Schwerpunkt | Ergebnis |
|---|---|
| `KEEP` vor `DISCARD`, `RETAIN`, unbekannter Ausgang | Reihenfolge trägt; der Zustand der Aufträge danach fehlt: F-239 |
| Grundbedarf entfällt vor dem Verwerfen | richtig, weil die BLF sonst nichts aufgibt; gleiche Lücke: F-239 |
| Ausgang über den Auftrag im eigenen `OrderStore` | vereinbar mit `open-iam:SPEC-674` Nr. 3 a) und `open-iam:SPEC-675` Nr. 5 c) und d): Die BLF speichert `ADOPTED` nach der Verifikation, nicht mit der Antwort; die Wiederholung braucht es allein für den Rückgabebeleg |
| Zahl der Aufträge je Antrag | nicht vereinbar mit `open-iam:SPEC-677` Nr. 7 b): F-240 |
| `ReleaseCheck` an Sollversion und Revisionsstand | trägt; Quelle des Revisionsstands: F-249, entzogenes Recht: F-250 |
| Freigabesperre während der Ausführung | trägt; sie entspricht `open-iam:SPEC-677` Nr. 6 |
| Ersetzte Ressource, Schritte 1 bis 3 | tragen; ein spät gezeigtes altes Konto fehlt: F-243 |
| Festhalten von `findings` | trägt |

## Findings — MEDIUM

### F-239 — MEDIUM

- **Befund:** PAM soll nach `KEEP` „jeden Auftrag der Ressource, der noch einen Entzug trägt“ verwerfen. Eine Person
  kann aber nur einen Auftrag in `QUARANTINED` verwerfen, und `KEEP` erzeugt gerade einen neuen. Dasselbe gilt beim
  Neuaufbau, wenn der Grundbedarf „unmittelbar vorher“ entfällt. Dass PAM wartet und die Entscheidung bis dahin hält,
  steht nicht da.
- **Wortlaut der Quelle:** `open-iam:SPEC-119` Nr. 3: „`QUARANTINED → DISCARDED`: Verwerfen durch eine autorisierte,
  auditierte manuelle Entscheidung“; aus `PENDING` führt nur das Überholen, Löschen oder Entfernen dorthin.
  `open-iam:SPEC-675` Nr. 2 c) (5): „was unabhängig von der Behandlung noch zu entfernen ist, erhält einen Auftrag“.
  `PRV-CT-158`: „nach dem Entfall von e trägt ein neuer Auftrag a, `BINDING_IN_USE`, erst nach dessen `DISCARD` gelingt
  es.“
- **Szenario:** Neuaufbau, ein Mitglied lässt sich nicht entziehen. Die Person verwirft den Auftrag in `QUARANTINED`.
  PAM lässt den Grundbedarf entfallen, die BLF legt einen neuen Auftrag in `PENDING` an, und dessen Verwerfen wird
  abgewiesen. Später steht er in `QUARANTINED`, und die technische Identität nimmt ihn wieder auf. `retireBinding`
  bleibt `BINDING_IN_USE`. Stürzt PAM nach `KEEP` ab, ist die Behandlung schon aufgegeben, ohne dass feststeht, dass die
  Entscheidung gespeichert war.
- **Quelle:** `LH-FA-10`, `LH-FA-18`
- **Pfad:** `spec/specification.md` · „danach verwirft es jeden Auftrag der Ressource“ (Z. 367); „Will eine berechtigte
  Person einen nicht ausführbaren Entzug verwerfen“ (Z. 718)
- **Vorschlag:** PAM speichert die Entscheidung zuerst. Danach lässt es den Grundbedarf entfallen oder erklärt `KEEP`
  und verwirft unter derselben Person jeden Auftrag, sobald er in `QUARANTINED` steht, auch einen erst jetzt
  entstandenen und nach einem Neustart. Wird er vorher verifiziert, ist der Entzug bestätigt. `RESUME` ruht so lange.
- **Verifizierbar:** nein · **Klasse:** Reihenfolge nicht ausführbar

### F-240 — MEDIUM

- **Befund:** Der `OrderStore` nimmt „je Antrag genau einen Auftrag“ an. Eine Übernahme, die etwas entfernt und etwas
  hinzufügt, braucht in der BLF aber je Art einen. PAM setzt `RestoreHold` nicht um und erhält deshalb keinen
  gemischten Auftrag.
- **Wortlaut der Quelle:** `open-iam:SPEC-677` Nr. 7 b): „Eine Sollversion erhält einen Auftrag je Art, für die etwas
  hinzuzufügen oder zu entfernen ist.“ Nr. 1 d): „Eine Fachdomäne ohne `RestoreHold` […] bildet keinen“.
  `open-iam:SPEC-675` Nr. 5 d) spricht dagegen von „dem Auftrag“ und schließt nur einen „zweiten Übernahmeauftrag“ bei
  der Wiederholung aus. Ob das eine Ausnahme von Nr. 7 b) ist, sagt der Vertrag nicht.
- **Szenario:** Ein Konto hat die fremde Gruppe X und soll die Gruppe Y erhalten. Die BLF legt einen einschränkenden und
  einen erweiternden Auftrag an. PAM weist den zweiten ab, und die Transaktion von `adopt` scheitert jedes Mal. Entsteht
  der zweite erst im Vorab-Abgleich (Nr. 1 f)), bleibt die Übernahme nach dem Entfernen stehen. Gerade der übliche Fall,
  bisherige Rechte zu ersetzen, wäre nicht möglich.
- **Quelle:** `LH-FA-12`, `LH-FA-13`
- **Pfad:** `spec/specification.md` · „nimmt je Antrag genau einen Auftrag an“ (Z. 430)
- **Vorschlag:** Je Antrag eine Übernahme mit höchstens einem Auftrag je Art zur selben Sollversion zulassen, und keinen
  mehr, sobald einer verworfen ist. Gelungen ist sie, wenn alle verifiziert sind und `ADOPTED` besteht. Die Lesart mit
  open-iam klären.
- **Verifizierbar:** nein · **Klasse:** Aussage über den fremden Vertrag nicht gedeckt

### F-241 — MEDIUM

- **Befund:** Nach einem Restore klärt PAM einen Übernahmeantrag in `EXECUTING` „ebenso“, also über den Auftrag. Bei
  Freigabeanträgen ist er nach dem Restore hinfällig. Der wiederhergestellte Übernahmeauftrag läuft damit unter einer
  Freigabe weiter, die niemand gegen äußere Nachweise geprüft hat. Außerdem sagt der Satz davor in `SPEC-037`, die
  Hinfälligkeit nach einem Restore folge `SPEC-034`.
- **Wortlaut der Quelle:** `LH-FA-17`: „darf die Gültigkeit von Freigaben, Credential-Generationen oder
  Eigentumsnachweisen nicht allein aus zurückgesetzten Daten oder externem Istzustand abgeleitet werden“.
  `open-iam:SPEC-680` Nr. 2: „Ein neutraler Auftrag (SPEC-677 Nr. 1 c)) läuft.“
- **Szenario:** Die Sicherung enthält einen Antrag in `EXECUTING` mit wartendem Auftrag. Nach der Sicherung hat eine
  Person ihn als falsch verworfen. Nach dem Restore sind Sollversion und Revisionsstand wieder gleich, `ReleaseCheck`
  antwortet `RELEASED`. Verlangt die Übernahme nur neutrale Änderungen oder keine, hält die Restore-Sperre sie nicht an,
  und das Konto wird `ADOPTED`, bevor der Abgleich begonnen hat.
- **Pfad:** `spec/specification.md` · „Nach einem Restore klärt PAM einen Antrag in `EXECUTING` ebenso“ (Z. 1251)
- **Vorschlag:** `OrderStore` und `ReleaseCheck` verlangen zusätzlich die `restoreId` des Antrags. PAM vergleicht nach
  dem Restore einmal: Besteht der Nachweis `ADOPTED` schon, gilt er als gelungen und geht in den Abgleich; sonst ist der
  Antrag hinfällig, und der Auftrag endet mit `WITHDRAWN`.
- **Verifizierbar:** nein · **Klasse:** Freigabe gilt nach dem Restore ungeprüft

### F-242 — MEDIUM

- **Befund:** Rest von F-229. Ist eine Übernahme mit dem Restore verloren gegangen, „beginnt der Weg neu“. Dass PAM die
  dabei geschriebenen Rechte bis dahin als verbleibende Exposition führt, steht nicht da, und ohne lebenden Bedarf ist
  der Weg versperrt.
- **Szenario:** Nach der Sicherung übernimmt PAM ein Konto, gibt ihm Rechte und beginnt einen Grant. Nach dem Restore
  sind Übernahme und Grant fort, das Konto ist fremd. Kein Bedarf verlangt es, also „übernimmt PAM die neue nicht“. Die
  Rechte bleiben im Ziel, die BLF nennt das Konto nur in der Zahl `unmanagedHidden`, und kein Eintrag eskaliert sie.
- **Quelle:** `LH-FA-10`, `LH-FA-17`
- **Pfad:** `spec/specification.md` · „eine Übernahme oder das Aufgeben einer Zuordnung mit dem Restore verloren“
  (Z. 492)
- **Vorschlag:** Ergänzen: Zeigt der äußere Nachweis eine verlorene Übernahme, führt PAM das Konto als verbleibende
  Exposition, bis eine neue Übernahme gelungen ist oder eine berechtigte Person im Ziel festgestellt hat, dass der
  Zugang fehlt.
- **Verifizierbar:** nein · **Klasse:** Exposition nicht geführt

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-243 | LOW | Weist die BLF `adopt` eindeutig ab, ohne einen Auftrag anzulegen, fehlt jetzt die Folge; der frühere Satz dazu ist entfallen. `STALE` gilt nur, wenn PAM nicht mehr aufruft, und wann das ist, steht nur für eigene Abweichungen. Fall: Ein Bestandslauf zeigt das alte, umbenannte Konto erst nach dem Aufgeben. `adopt` ist dann `OBJECT_VERSION_CONFLICT` (`PRV-CT-165`), PAM prüft `previousFoundElsewhere` aber nur vor dem Aufgeben. Der Antrag bleibt in `EXECUTING`, ist nicht zurückziehbar und sperrt jeden weiteren. | `open-iam:SPEC-675` Nr. 4 e) (3) | `spec/specification.md` · „Hat PAM keinen Auftrag angenommen und ruft es“ (Z. 1250) | Eine eindeutige Abweisung ohne Auftrag macht den Antrag `STALE`, nur unbekannte Antworten und vorübergehende Fehler werden wiederholt. `previousFoundElsewhere` auch vor dem Stellen und Ausführen prüfen | Folge fehlt |
| F-244 | LOW | Steht der Übernahmeauftrag selbst in `QUARANTINED`, etwa mit `RETRIES_EXHAUSTED`, endet der Antrag erst mit dem Verwerfen. Wer das darf, ist offen: Er trägt Entzüge, ein Bedarf lebt, und die einzige Ausnahme in Nr. 2 meint Aufträge vor dem Antrag, weil die Ressource fremd oder die Anlage nicht nachgewiesen ist. Zugleich nimmt die technische Identität jeden einschränkenden wieder auf. Ein Entzug mit neuer Sollversion beendet einen Auftrag in `QUARANTINED` auch nicht: Das Überholen führt nur aus anderen Zuständen nach `DISCARDED`. | `open-iam:SPEC-119` Nr. 3 | `spec/specification.md` · „Maßgeblich ist der Auftrag, nicht die Antwort“ (Z. 433); „beendet die laufende Übernahme“ (Z. 438) | Das Verwerfen eines Übernahmeauftrags in `QUARANTINED` einer berechtigten Person erlauben; ist er überholt, setzt PAM den Antrag schon damit auf `FAILED`; kein `RESUME` durch die technische Identität | Ende nicht geregelt |
| F-245 | LOW | `owedRemovals` nennt „jeden Entzug, den die BLF an der Ressource noch schuldet“. Die Lesesicht liefert das nicht: `ResourceView` führt offene Aufträge nur mit Art und Zustand, und Mitgliedsnamen stehen „in keiner“ Lesesicht. Nach dem Verwerfen in Nr. 2 trägt auch kein offener Auftrag sie mehr. Eine leere Liste hieße dann fälschlich „nichts geschuldet“. | `open-iam:SPEC-675` Nr. 5; `open-iam:SPEC-679` Nr. 1 | `spec/specification.md` · „nennt jeden Entzug, den die BLF an der Ressource“ (Z. 1239) | Festlegen, dass PAM die Liste aus eigenen Aufzeichnungen und den Aufträgen im `OrderStore` bildet, und bei Lücken keinen Antrag annehmen. Mitglied und Feld unterscheidbar machen | Quelle fehlt |
| F-246 | LOW | Verwerfen verlangt jetzt zwei Berechtigungen der Person, `ORDER_DECISION` und `RELEASE_REMOVAL`. Die Pflichten der Fachdomäne nennen `RELEASE_REMOVAL` nur für die technische Identität. Hat die Person nur die erste, ist `KEEP` `ACCESS_DENIED`. `ProvisioningAuthority` erfährt außerdem nicht, ob `RELEASE` oder `KEEP` gemeint ist. | `open-iam:SPEC-674` Nr. 3; `open-iam:SPEC-675` Nr. 2 c) (5) | `spec/specification.md` · „unter der Identität derselben Person zuerst `KEEP`“ (Z. 366); „nur nach „Letzter Bedarf“ und“ (Z. 47) | Beide Berechtigungen nennen und vor dem ersten Schritt prüfen; `KEEP` durch eine Person nur aus „Wiederaufnahme von Entzügen“ zulassen | Berechtigung fehlt |
| F-247 | LOW | Rest von F-232. Nach der Ausnahme folgt ohne Einschränkung, PAM halte die Entscheidung fest „und stößt den Entzug danach nicht von selbst neu an“. Gilt das auch für das `DISCARD` vor einer Übernahme und wird der Antrag abgelehnt, ruht ein geschuldeter Entzug, obwohl niemand ihn aufgegeben hat. | `LH-FA-10` | `spec/specification.md` · „die Entscheidung je Ressource fest und stößt den Entzug“ (Z. 368) | „Das gilt nicht für das Verwerfen vor einer Übernahme; dort bleibt der Entzug geschuldet, und PAM verfolgt ihn weiter“ | Zwei Regeln widersprechen sich |
| F-250 | LOW | `ReleaseCheck` hängt allein an Sollversion und Revisionsstand. Verliert die freigebende Person nach der Aufnahme ihr Recht, sendet der Auftrag weiter. `PRV-CT-58` verlangt: „Auch entzogenes Freigaberecht nach Aufnahme verhindert den nächsten Versand.“ Fall: B gibt frei, wird kurz darauf wegen Missbrauchs gesperrt; ein wartender Auftrag schreibt danach noch alle Rechte. | `open-iam:SPEC-675` Nr. 5 c) (3); `open-iam:SPEC-682` `PRV-CT-58` | `spec/specification.md` · „solange Sollversion und Revisionsstand der Bindung“ (Z. 432) | `ReleaseCheck` prüft auch, ob beide Personen noch berechtigt sind; sonst `WITHDRAWN`, und der Antrag ist `FAILED` | Prüfung vor der Wirkung unvollständig |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-248 | INFO | „Die neue ist schlicht fremd“ gilt nicht immer: Trägt das Objekt das eigene Merkmal und ist `PTC-CT-20` bestanden, ist es eigen, und der noch nicht verifizierte Löschauftrag löscht es erneut. „In der Regel fremd“ genügt. | `open-iam:SPEC-675` Nr. 4 a) | `spec/specification.md` · „Die neue ist schlicht fremd“ (Z. 459) | Randfall |
| F-249 | INFO | `ReleaseCheck` erhält nur Transaktion, Mandant, Ressource und Sollversion. Den Revisionsstand der Bindung liest PAM also aus dem eigenen Bestand, der dem der BLF zwischen `approveBinding` und dessen Festhalten nachhängt. Einfacher Schutz: Solange ein Freigabeantrag der Bindung in `EXECUTING` steht, antwortet PAM für Übernahmen nicht `RELEASED`. | `open-iam:SPEC-674` Nr. 3 | `spec/specification.md` · „solange Sollversion und Revisionsstand der Bindung“ (Z. 432) | Quelle des Vergleichs |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/specification.md` · `KEEP` ohne Eigentumsnachweis, etwa nach dem Aufgeben einer Zuordnung | geprüft, ohne Befund; allein `RELEASE` verlangt ihn |
| `spec/specification.md` · Löschfreigabe nach `KEEP` und neuer Bedarf nach `KEEP` | geprüft, ohne Befund |
| `spec/specification.md` · `INVENTORY_CLEARED` gegen Restore Nr. 4 und die Dauer der Liste | geprüft, ohne Befund |
| `spec/specification.md` · `SPEC-037`: übrige neue Felder gegen „Ersetzte Ressource“ und „Vorschau“ | geprüft, ohne Befund |
| `spec/architecture.md` · Widerspruch zu den Korrekturen | geprüft, ohne Befund |
| Zwei Personen je Übernahme | geprüft, ohne Befund; auch durch die Korrekturen kein Weg daran vorbei |

**Nicht geprüft:** alles, was der erste Report als nicht geprüft nennt; die Fehlerantwort von `decide` auf einen Auftrag
außerhalb `QUARANTINED` (der Vertrag nennt für Fachdomänen außer `iam` an den gelesenen Stellen keine eigene); die DoD.

**Sensor:** `make gates` grün; `d-check` ohne Befund.

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 4 |
| LOW | 6 |
| INFO | 2 |

**Finding-Klassen dieses Laufs:** Reihenfolge nicht ausführbar (F-239, nach F-228 erneut) · Zwei Regeln widersprechen
sich (F-247, nach F-232 erneut) · übrige je einmal

## Verdikt

**Merge-blockierend:** ja, wegen F-239 bis F-242. F-222 ist behoben, und von 17 früheren Findings sind nur F-229 und
F-232 nicht ganz erledigt. Alle neuen lassen sich im Text beheben. F-240 braucht zusätzlich eine Klärung mit open-iam;
bis dahin trägt die vorgeschlagene Fassung beide Lesarten.

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
