# Review-Report: Adaptersperre und offene Entzüge — 2026-12-23

**Review-Art:** Plan — Prüfung der Ergänzungen gegen Lastenheft, Entscheidungen des Auftraggebers und externen Vertrag.

**Gegenstand** (uncommittet, Basis `5d13816`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `f30ee5ce5d4c3ae0bb301ddc0b798a5469d32295f5012c46a592cd8f8c15b671` |
| `spec/architecture.md` | `7ce8690afb8586afa9174af79d8d4efeb3f588a5125d39db8fb596e935f26dc5` |

Mitgeprüft sind die in `5d13816` enthaltenen Klarstellungen zu F-208 bis F-210. Deren Vorfassung trägt die SHA-256 aus
dem Report `2026-12-23-abgleich-open-iam-e328a3b7f-bestaetigung`; verglichen ist auch der Zwischenstand aus `-schluss`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`: `LH-FA-10`,
  `LH-FA-18`, `LH-QA-02`
- Externer Vertrag open-iam `e328a3b7f`: `open-iam:SPEC-674` Nr. 3, `open-iam:SPEC-675` Nr. 2 c), 5, 6 und 7,
  `open-iam:SPEC-677` Nr. 2, 4, 5 und 7
- Vier Entscheidungen des Auftraggebers, wie der Koordinator sie im Auftrag wiedergibt: (1) Berechtigung für die ganze
  Installation, (2) Startdaten, (3) offene Entzüge vor einem Wechsel, (4) Auswege
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-206 | behoben | Sperren und Aufheben verlangen eine Berechtigung, die allein der Betreiber vergibt. Folgen: F-214, F-215 |
| F-208 | behoben | Der Abgleich gilt auch „nach einem Start“ |
| F-209 | behoben | „in dem Mandanten, für den PAM abgleicht“ |
| F-210 | behoben | `blockId`, in allen Mandanten gleich; eine Behebung beendet nie eine spätere Sperre |
| F-211 | behoben | Die vier Felder bleiben in anderen Mandanten leer; `Resolution` und `blockReason` lassen das zu. Rest: F-219 |

## Umsetzung der Entscheidungen

| Entscheidung | Ergebnis |
|---|---|
| (1) Berechtigung für die ganze Installation, Sicht anderer Mandanten | umgesetzt; der Aufruf an die BLF in anderen Mandanten ist nicht abgedeckt: F-214 |
| (2) Sofort wirksam, Anzeige bis zur Übernahme, fehlende Startdaten | umgesetzt; Rand: F-218 |
| (3) Bestandslauf und Abschluss, keine harte Sperre, Bestätigung durch beide | umgesetzt; eine Regel macht den Antrag bei der Aktualisierung immer wieder hinfällig: F-213 |
| (4) Rückkehr und `DISCARD`, nie bestätigt | umgesetzt; das Verwerfen wird von einer anderen Regel aufgehoben: F-212 |

## Neue Findings — HIGH

Keine.

## Neue Findings — MEDIUM

### F-212 — MEDIUM

- **Befund:** „Verwerfen“ ist als Ausweg genannt, aber „Letzter Bedarf“ macht es rückgängig. Endet ein Auftrag dieser
  Behandlung durch eine Entscheidung, endet in der BLF auch die Löschfreigabe. Die Behandlung steht weiter aus. PAM
  erteilt die Freigabe dann ausdrücklich erneut, „auch nach … einem verworfenen Auftrag“, und die BLF leitet einen neuen
  Auftrag ab.
- **Szenario:** Ein Konto (`presenceGrants = true`) wurde von Hand gelöscht, danach wechselte die Konfiguration. Der
  Löschauftrag steht in `QUARANTINED`. Eine Person verwirft ihn. PAM erteilt sofort eine neue Löschfreigabe, der neue
  Auftrag endet wieder in `QUARANTINED`. Die Entscheidung der Person hat keine Wirkung; das wiederholt sich ohne Ende.
- **Quelle:** `LH-FA-10`; `open-iam:SPEC-675` Nr. 2 c) (2) und (3)
- **Pfad:** `spec/specification.md` · „auch nach einem Neustart oder einem verworfenen Auftrag“; „**Verwerfen** mit
  `DISCARD` durch eine berechtigte Person“
- **Vorschlag:** PAM hält das Verwerfen je Ressource fest und erteilt danach keine Löschfreigabe von selbst, bis ein
  neuer Bedarf entstanden und wieder entfallen ist oder eine Person den Entzug erneut anstößt. Dazu nennen, dass die
  Ressource in der BLF offen bleibt und eine Stilllegung der Bindung `BINDING_IN_USE` ist.
- **Klasse:** Zwei Regeln heben sich auf

### F-213 — MEDIUM

- **Befund:** Der Antrag wird hinfällig, sobald vor der Freigabe ein nicht genannter Entzug in `QUARANTINED` steht. Nach
  einem Austausch der Version führt die BLF aber jeden Auftrag der gesperrten Bindung nach `QUARANTINED`.
- **Szenario:** Aktualisierung mit neuer Fassung der Konfiguration. Die Bindung trägt die Versionssperre, und alle
  Entzüge stehen, bis sie freigegeben ist. Während die zweite Person prüft, läuft ein Grant ab. Sein Entzug geht nach
  `QUARANTINED`, der Antrag ist hinfällig, und beide müssen neu beginnen. Bei vielen befristeten Zugriffen wird der
  Antrag nie rechtzeitig frei, obwohl erst die Freigabe die Entzüge wieder laufen lässt. Das widerspricht dem Satz,
  dass offene Entzüge den Wechsel nicht verhindern.
- **Quelle:** `LH-FA-10`; `open-iam:SPEC-677` Nr. 2 a)
- **Pfad:** `spec/specification.md` · „Freigabe ein nicht genannter in `QUARANTINED` oder ist sein Ausgang unbekannt“
- **Vorschlag:** Neue Entzüge machen den Antrag nicht hinfällig. PAM zeigt sie der freigebenden Person unmittelbar vor
  der Entscheidung, hebt `QUARANTINED` und unbekannten Ausgang hervor und hält sie mit der Freigabe fest. Soll die
  Regel bleiben, dann nur für Ursachen, die nicht aus der Sperre der Bindung stammen.
- **Klasse:** Schutz hält Einschränkung auf

### F-214 — MEDIUM

- **Befund:** Eine Adaptersperre sperrt die Bindungen in jedem Mandanten über `blockBinding`. Die BLF fragt dafür
  `ProvisioningAuthority` mit `BINDING_BLOCK`. Wer das in den anderen Mandanten auslöst, steht nicht da. Die sperrende
  Person hat dort keine Berechtigung, und bei der technischen Identität zählt „Pflichten der Fachdomäne“ die Rechte auf,
  ohne `BINDING_BLOCK`. Offen ist auch, welchen Grund PAM übergibt; `blockBinding` verlangt einen.
- **Szenario:** Ein Adapter wird wegen Verdachts gesperrt. Im Mandanten der Person gelingt das, in den anderen lehnt
  `ProvisioningAuthority` ab. PAM ruft den Adapter nicht mehr auf, aber die BLF schreibt dort weiter über den
  verdächtigen Connector. Reicht PAM den Grund durch, steht er außerdem im Bestand fremder Mandanten.
- **Quelle:** `LH-FA-18`, `LH-QA-02`; `open-iam:SPEC-674` Nr. 3; `open-iam:SPEC-675` Nr. 5
- **Pfad:** `spec/specification.md` · „selbst arbeitet, keine Person; sie hat außerdem `READ`“
- **Vorschlag:** Der technischen Identität `BINDING_BLOCK` geben, aber nur zum Umsetzen einer Adaptersperre oder einer
  anderen in PAM schon festgehaltenen Sperre. Als Grund übergibt PAM in anderen Mandanten allein einen festen Text mit
  `PAM_ADAPTER_BLOCKED`.
- **Klasse:** Berechtigung fehlt

## Neue Findings — LOW

| ID | Kategorie | Befund | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-215 | LOW | Nimmt der Betreiber eine Adapterfreigabe zurück, sperrt PAM von selbst nach „Sperre des Adaptercodes“. Dort handelt keine Person, obwohl die Sperre jetzt eine Berechtigung, `reason` und `blockedBy` verlangt. Offen sind `source`, `blockId` und das Ende. | `SPEC-024` | `spec/specification.md` · „laufenden Betrieb den Adapter nach „Sperre des Adaptercodes““ | Festlegen: Die Rücknahme gilt als Handlung des Betreibers, PAM vergibt die `blockId` und zeigt sie an; Angabe, wodurch die Sperre endet | Auslöser ohne Regel |
| F-216 | LOW | `openRemovals` füllt PAM nur bei anderer Fassung oder anderem Zugang. In der BLF ist das Fehlen aber nach jeder Nachfolge mehrdeutig, auch mit derselben Adapterinstanz und gleicher Fassung. Die beiden Personen sehen die offenen Entzüge dann nicht. | `open-iam:SPEC-675` Nr. 7 c) | `spec/specification.md` · „füllt PAM, wenn `configDigest`, `secretRevision` oder `accessId`“ | Bei jeder Nachfolge füllen; in „Offene Entzüge vor einem Wechsel“ die Nachfolge nennen | Fall nicht erfasst |
| F-217 | LOW | „Zwei Auswege bestehen“ gilt für Klassen mit `presenceGrants = false` nach einem Wechsel der Konfiguration nicht. Ihr Grundbedarf schließt das Verwerfen aus, und er entfällt erst, wenn alle Entzüge verifiziert sind. | „Letzter Bedarf“; LH-FA-18.b, Neuaufbau Nr. 3 | `spec/specification.md` · „Bedarf, auch kein Grundbedarf, und keine Schutzmaßnahme“ | Den Fall ohne Ausweg ausdrücklich nennen und auf §6 verweisen | Aussage zu weit |
| F-218 | LOW | Eine beim Start übergebene Sperre ist vor `READY` bekannt. Nach einem Restore bindet PAM den Adapter dann nicht ein, beim gewöhnlichen Start steht das nicht da. Bis `blockBinding` gelingt, kann die BLF den Connector einer noch `ACTIVE` Bindung aufrufen. | „Restore“ Nr. 1; `SPEC-024` | `spec/specification.md` · „**Sperre des Betreibers:** Eine beim Start übergebene Sperre“ | Auch beim gewöhnlichen Start einen Adapter mit übergebener offener Sperre nicht einbinden, oder den Unterschied begründen | Vermeidbares Fenster |
| F-219 | LOW | Grund und Beleg stehen nur im Mandanten, in dem die Person handelte. Wer die Sperre in einem anderen aufhebt, sieht nicht, warum sie besteht. Offen ist außerdem, in welchem Audit Sperren und Aufheben stehen; ein Ereignis mit der Person in jedem Mandanten widerspräche der Beschränkung auf Tatsache und Zeitpunkt. | `LH-QA-02` | `spec/specification.md` · „auditiert. Wer nur für einen Mandanten berechtigt ist“ | Personen mit der Berechtigung für die ganze Installation sehen alle Felder; andere Mandanten auditieren die Übertragung unter der technischen Identität | Sicht nicht vollständig geregelt |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/specification.md` · Rückkehr zum früheren Zugang gegen `open-iam:SPEC-675` Nr. 6 | geprüft, ohne Befund |
| `spec/specification.md` · Ende einer Sperre nach `source`, Rückweg gegen `SPEC-024` | geprüft, ohne Befund |
| `spec/specification.md` · leere `resolvedBy` und `resolutionEvidence` in `SPEC-006`, `SPEC-034` und Rückweg Nr. 3 | geprüft, ohne Befund |
| `spec/specification.md` · `DISCARD` durch eine Person gegen `ORDER_DECISION` der technischen Identität | geprüft, ohne Befund |
| `spec/specification.md` · `changeInventory` neben `restoreInventory` | geprüft, ohne Befund; verschiedene Zwecke |
| `spec/architecture.md` · Zeile `ARC-010` | geprüft, ohne Befund |

**Sensor:** `make gates` grün; `d-check` ohne Befund.

## Summary

Gezählt sind die neuen Findings F-212 bis F-219.

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 3 |
| LOW | 5 |
| INFO | 0 |

F-206 und F-208 bis F-211 sind behoben.

**Finding-Klassen dieses Laufs:** Schutz hält Einschränkung auf (F-213, nach F-128 und F-132 erneut) · übrige je einmal

## Verdikt

**Merge-blockierend:** ja, wegen F-212 bis F-214. Die vier Entscheidungen sind im Text angekommen. Die drei Findings
entstehen dort, wo die neuen Regeln auf ältere treffen, und lassen sich ohne neue Entscheidung zum Umfang beheben.

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
