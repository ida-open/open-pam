# Review-Report: Zulassung und Abgleich mit open-iam 92d9e7616, Abschluss — 2026-12-23

**Review-Art:** Plan — Prüfung der Korrekturen zu F-278 bis F-287, der Reste F-258, F-260, F-261 und der Entscheidungen
zu F-265 und F-275; geprüft ist der Unterschied zur Vorfassung und was er berührt.

**Gegenstand** (uncommittet, Basis `7e07ffb`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `3b4b6cbcee05d9159ee270e339d36320769cb715ab708accefed66cc8eb737f7` |
| `spec/architecture.md` | `3370d3843351ae3a7f052a315a6a6c249c6cd05970cefe6eab554010b6ea66d1` |
| `docs/plan/adr/0001-modulschnitt.md` | `f397b1321e61a902b72d0e51b2c096b621a7e0fd06614c2ba5d78eb7c4e90306` |

Verglichen wurde mit der Fassung aus dem Report `2026-12-23-zulassung-und-abgleich-92d9e7616-nachpruefung`. Architektur
und ADR sind seitdem unverändert.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`
- Externer Vertrag open-iam `92d9e7616`: `open-iam:SPEC-674` Nr. 3, `open-iam:SPEC-675` Nr. 5 bis 7,
  `open-iam:SPEC-677` Nr. 1 und 2, `open-iam:SPEC-678` Nr. 1, `open-iam:SPEC-679` Nr. 2
- Entscheidungen des Auftraggebers, nicht Gegenstand der Prüfung: Die Exposition nach einem verworfenen Entzug endet
  erst nach der Feststellung durch zwei Personen; wer verworfen hat, darf eine davon sein. Wer durch einen Grant
  begünstigt ist, stellt das Fehlen nicht fest. Die früheren Entscheidungen gelten weiter.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-258 | behoben | Herkunft vor dem Erzeugen, Klasse und Herkunft des Objekts danach; was die Funktion des Consumers selbst ausführt, ist als Grenze genannt |
| F-260 | behoben | Mit F-280 |
| F-261 | behoben | Mit F-278; der nicht lösbare Rest steht in §6 |
| F-265 | umgesetzt | „Fehlen im Ziel feststellen“ verlangt zwei Personen; alle Stellen, an denen bisher eine genügte, verweisen darauf. Folge: F-288 |
| F-275 | umgesetzt | Begünstigte sind auf beiden Seiten ausgeschlossen, auch nach dem Ende des Grants, solange der Entzug nicht bestätigt ist. Folgen: F-288, F-290 |
| F-278 | behoben | Offene Vorgänge des Wegs `PAM` stehen im Antrag, werden von beiden Personen bestätigt und gehen als Exposition über; `PTC-CT-08` läuft nur am Testziel. Folge: F-294 |
| F-279 | teilweise | Der Antrag endet nach einer nachträglichen Abweisung, §6 führt die Übernahmeabsicht als offen. Die Abweisung wird aber nirgends dauerhaft festgehalten: F-289 |
| F-280 | behoben | `sourceRef` und `approvalId` tragen die Regel; ein verschwundener Eintrag ergibt `DENIED`. Folge: F-292 |
| F-281 | behoben | „ohne Eigentumsnachweis“ in der Grenze; nach einem Restore ist `ADOPTED_INCOMPLETE` möglich |
| F-282 | behoben | `entryClasses` im Profil, Prüfung nach dem Erzeugen in `SPEC-004` |
| F-283 | teilweise | Zuständigkeit und Ende je Prozess sind geregelt; die Datenstruktur dafür fehlt: F-291 |
| F-284 | behoben | Eine eigene Neuanlage widerlegt nicht; `REFUTED` folgt der Meldung `ABSENCE_REFUTED`, die es in `open-iam:SPEC-679` Nr. 2 gibt |
| F-285 | behoben | `UUID?`; eine fehlende Zugangskennung ist ein Hindernis |
| F-286 | behoben | Verweis auf Nr. 1; §6 fragt nur noch, ob der weitere Auftrag zur Übernahme gehört |
| F-287 | behoben | „Bei `BINDING_IN_USE` bleibt die Bindung bestehen“ |

## Findings — HIGH

Keine.

## Findings — MEDIUM

### F-288 — MEDIUM

- **Befund:** PAM und BLF können verschiedene erste Feststellungen führen. PAM verwirft die erste, wenn die Person
  inzwischen begünstigt ist oder andere `exposures` betroffen sind. In der BLF gilt sie weiter. PAM behandelt die
  nächste Person dann als erste und ruft `confirmAbsence` auf; für die BLF ist sie die zweite.
- **Fehlerfall:** A bestätigt, die BLF hält A fest. Danach beantragt A einen Grant an der Ressource; die
  `desiredVersion` ändert sich dadurch nicht. B stellt fest. PAM zählt A nicht mehr und hält B als neue erste fest, die
  BLF antwortet aber `true` und schließt den Entzug nach dem nächsten Lesen ab. Nur eine zulässige Person hat das Fehlen
  festgestellt.
- **Quelle:** Entscheidung zu F-275; `open-iam:SPEC-675` Nr. 6: „Sie entfällt mit einer neuen `desiredVersion`, einer
  Freigabe, einer Ablösung, einem Wechsel des Zugangs und dem Ende des Abwesenheitszweifels.“
- **Pfad:** `spec/specification.md` · „PAM prüft das bei jeder Feststellung und bei der zweiten für beide“ (Z. 431);
  „Die zweite zählt nur mit demselben `purpose`“ (Z. 1386)
- **Vorschlag:** Vor jedem Aufruf vergleicht PAM `absenceStatedBy` der BLF mit seiner eigenen gültigen ersten
  Feststellung. Nennt die BLF eine Person, deren Feststellung in PAM nicht mehr zählt, hält PAM die neue erste nur bei
  sich fest und ruft `confirmAbsence` erst mit der nächsten zulässigen Person auf. So stehen hinter jedem `true` zwei
  zulässige Feststellungen in PAM.
- **Verifizierbar:** nein · **Klasse:** Vier-Augen-Prinzip umgehbar

### F-289 — MEDIUM

- **Befund:** Rest von F-279. Das Ende der Übernahme hängt daran, dass PAM eine nachträgliche Abweisung kennt. Dafür
  gibt es weder ein Feld noch einen Zeitpunkt des Festhaltens. `OrderStore.create` hat keine Rückgabe und läuft in der
  Transaktion der BLF. PAM kann nur mit einer Ausnahme abweisen, und deren Rollback nimmt einen Vermerk in derselben
  Transaktion mit.
- **Fehlerfall:** PAM weist das ungedeckte Hinzufügen ab, die Transaktion wird zurückgerollt. Der Antrag steht weiter in
  `EXECUTING`, `ReleaseCheck` antwortet weiter `RELEASED`, und die BLF versucht es erneut: der hängende Zustand aus
  F-279. Umgekehrt zählt auch eine harmlose Abweisung, etwa wenn beim Wettlauf zweier Prozesse noch ein Auftrag
  derselben Art offen ist, und beendet eine richtige Übernahme.
- **Quelle:** `open-iam:SPEC-674` Nr. 3: „create(tx: Transaction, order: ProvisioningOrder)“
- **Pfad:** `spec/specification.md` · „einen abgewiesen, nachdem es schon einen angenommen hatte“ (Z. 508); „PAM hält
  das in derselben Transaktion fest“ (Z. 516); `AdoptionRequest` in `SPEC-037`
- **Vorschlag:** `AdoptionRequest` um `refusedAt: Instant?` ergänzen. PAM setzt es nach der Abweisung in einer eigenen
  Transaktion und prüft beim nächsten Versuch zuerst dieses Feld. Als Abweisung zählt allein eine Operation außerhalb
  der freigegebenen Unterschiede, nicht ein noch offener Auftrag derselben Art.
- **Verifizierbar:** nein · **Klasse:** Regel ohne Datenfeld

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-290 | LOW | „Begünstigt“ greift in zwei Fällen ins Leere. (1) Bei `EXPOSURE_END` ohne `resource`, etwa einer offenen Sitzung, gibt es kein „an der Ressource“; der Nutzer der Sitzung wäre nicht ausgeschlossen. Ohne `resource` fehlt der Feststellung auch der Mandant. (2) Nach einem Restore ist der Grant womöglich verloren; PAM kennt den Begünstigten nicht, und er kann das Fehlen des eigenen Zugangs feststellen. | Entscheidung zu F-275; `LH-FA-17` | `spec/specification.md` · „einen gültigen oder beantragten Grant an der Ressource“ (Z. 430); „`resource` ist nur“ (Z. 1394) | „an der Ressource oder an dem Zugang, den eine der `exposures` betrifft“; `tenantId` ergänzen. Nach einem Restore nennt der äußere Nachweis die Begünstigten; fehlt die Angabe, weist PAM die Personen darauf hin, und beide erklären ausdrücklich, nicht begünstigt zu sein | Ausschluss unvollständig |
| F-291 | LOW | Rest von F-283. Ein Befund je Prozess mit Erneuerung und Ablauf nach fünf Minuten hat keinen Träger: `Hold` kennt weder Prozess noch letzte Erneuerung, und `sourceRef` bleibt hier leer. Außerdem ist das Ergebnis der Herkunftsprüfung (`PAM_ADAPTER_NOT_APPROVED`) ebenso ein Befund je Prozess, steht aber nicht in der Regel. Fall: In Prozess A stammt die Klasse aus der falschen Datei, B ist in Ordnung und beendet die Sperre. | `SPEC-004`, `SPEC-006` | `spec/specification.md` · „stellt jeder Prozess für sich fest“ (Z. 1250); „Hold { code: ErrorCode, since: Instant, sourceRef: UUID? }“ (Z. 1122) | Eigene Struktur je Mandant oder Installation mit Prozesskennung, Adapterkennung, Code und letzter Erneuerung; `Hold` folgt daraus. Die Herkunftsprüfung aufnehmen | Regel ohne Datenfeld |
| F-292 | LOW | Zwei Ränder des verschwundenen Eintrags. (1) Eine Rücknahme gilt je Version, die Antwort `DENIED` nennt keine. Fall: Version 1 ist zurückgenommen, Version 2 freigegeben und eingebunden. Fehlt später der Eintrag zu 1, steht auch 2, und nach der Regel endet das erst mit einer neuen Freigabe für 1. (2) Vor dem ersten `ADMITTED` liest jeder Prozess alle aktiven Mandanten. Was gilt, wenn einer nicht lesbar ist oder das Lesen noch läuft, steht nicht da. | `SPEC-004` | `spec/specification.md` · „fehlt ihr aber eine Sperre oder Rücknahme, die PAM als nicht beendet“ (Z. 1233); „liest jeder Prozess in jedem aktiven Mandanten“ (Z. 1237) | Rücknahmen nur für die eingebundene Version werten und ihre Freigabesperre mit einer gültigen Freigabe einer anderen Version enden lassen. Bis alle gelesen sind, `UNAVAILABLE`, mit Meldung des Mandanten | Randfall offen |
| F-293 | LOW | Eine Stelle spricht weiter nur vom „Nachweis, dass sie im Ziel fehlt“, ohne zu sagen, wer ihn führt. Zusätzliche Mitglieder und Werte sind unbekannte Exposition. Fall: Die BLF führt die Ressource nicht mehr; eine Person trägt ihr Fehlen ein, und der Eintrag samt Exposition endet. | Entscheidung zu F-265; „Fehlen im Ziel feststellen“ | `spec/specification.md` · „Führt die BLF die Ressource nicht mehr, endet er mit dem Nachweis“ (Z. 653) | „… endet er, wenn PAM ihr Fehlen durch Lesen belegt oder „Fehlen im Ziel feststellen“ erfüllt ist“ | Regel nicht überall angewandt |
| F-294 | LOW | Die Ausnahme für offene Vorgänge gilt nur für einen gesperrten Adapter. Wird stattdessen seine Freigabe zurückgenommen, wird er ebenso nicht aufgerufen und kann nichts beenden; die Nachfolge scheitert dann wieder an Schritt 1. | `SPEC-024` | `spec/specification.md` · „Soll ein gesperrter Adapter nicht zurückkehren“ (Z. 821) | „gesperrter oder nicht mehr freigegebener Adapter“, auch in `SPEC-034` bei `openRemovals` | Fall fehlt |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-295 | INFO | Folge der Entscheidung zu F-275: Ein verworfener Entzug gilt auch nach zwei Feststellungen nie als bestätigt. Wer damals begünstigt war, bleibt an dieser Ressource deshalb auf Dauer ausgeschlossen. Das ist sicher, in kleinen Betrieben aber spürbar. Soll es enden, genügt: „dessen Entzug dort nicht bestätigt und dessen Exposition nicht beendet ist“. | `LH-FA-10` | `spec/specification.md` · „nicht bestätigt ist. PAM prüft das“ (Z. 431) | Folge einer Entscheidung |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Stellen, an denen eine Person allein eine Exposition beenden konnte | Verwerfen, Grenze der Übernahme, Ersetzte Ressource, Restore, Austausch trotz Rest, Neuaufbau und dauerhaft gesperrter Adapter verweisen auf die Regel. Ausnahme: F-293 |
| `END_MISSING` und `REMOVE_SURPLUS` durch eine Person | Beenden keine Exposition selbst; das folgt erst aus dem späteren Lesen |
| Antwort `DENIED` bei verschwundenem Eintrag | Mit `open-iam:SPEC-674` Nr. 3 g) vereinbar: Die Quelle wird bei jeder Frage gelesen, und keine frühere Zulassung wird wiederholt |
| Nachfolge mit offenen Vorgängen des Wegs `PAM` | `open-iam:SPEC-675` Nr. 7 b) nennt sie nicht als Hindernis; kein Widerspruch |
| Vorschlag von open-iam zur Übernahme | Weiter nicht als geltender Vertrag dargestellt |
| Architektur und Modulschnitt | Unverändert, kein Widerspruch zu den neuen Regeln |

## Nicht geprüft

- Unveränderte Teile der Spezifikation, soweit keine Korrektur sie berührt.
- Wie die BLF auf eine Ausnahme aus `OrderStore.create` reagiert: Der gelesene Vertrag nennt es nicht, und die Umsetzung
  steht aus.
- Stände von open-iam nach `92d9e7616`; der Vorschlag zur Übernahme liegt nur als Auskunft vor.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 2 |
| LOW | 5 |
| INFO | 1 |

Von 15 früheren Findings sind 11 behoben, 2 nach Entscheidung umgesetzt (F-265, F-275) und 2 teilweise behoben (F-279,
F-283).

## Verdikt

**Noch nicht freigeben.** F-288 und F-289 vorher beheben. F-288 lässt zu, dass ein Entzug mit nur einer zulässigen
Feststellung abgeschlossen wird; ohne F-289 wirkt die Korrektur zu F-279 nicht. Die LOW-Findings sind Ergänzungen
einzelner Sätze oder Felder.
