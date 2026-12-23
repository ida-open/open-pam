# Review-Report: abgleich-open-iam, Bestätigung — 2026-12-23

**Review-Art:** Plan — Prüfung der Korrekturen zu F-118 bis F-124 und der Reste von F-100 und F-105 gegen Lastenheft
und externen Vertrag.

**Gegenstand** (uncommittet, Basis `8d38813`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `27eef0e3901092716995ae325eb10123790ce83f132e5d75169750ca8ba0771c` |
| `spec/architecture.md` (unverändert) | `0587db325aadc392ae115f5e396cda5545807710738062913cdc33abb0f835c5` |
| `docs/plan/adr/0001-modulschnitt.md` (unverändert) | `a979ca3bf9bfb13831cba7613edc54ded76549758206f46b422db2830becc9e3` |

Die Vorfassung trägt die SHA-256 aus dem Report `2026-12-23-abgleich-open-iam-korrekturpruefung`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`
- Externer Vertrag open-iam `1ef8d8a37`
- Entscheidung des Auftraggebers: Kleine Teams können durch die Regel „Zweite Person“ eine dritte Person brauchen. Das
  ist kein Finding.
- Neue Findings nur, soweit sie durch diesen Diff entstanden sind. Das Feld `verifizierbar` ist überall „nein“: Kein
  Gate prüft den Inhalt.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-100 | behoben | Die dritte Tabellenzeile hält `RESTRICT` von jedem Begrenzungsfeld mit Zusätzlichem fern |
| F-105 | behoben | Der Prüfwert steht an der Bindung, und die Bestätigung verlangt eine andere Person als die Adapterfreigabe |
| F-118 | behoben | Adapterfreigaben und Adaptersperren vor der Einbindung, Bindungen und Instanzsperren im Abgleich |
| F-119 | behoben | `approvedBy` der Adapterfreigabe zählt als Beitrag |
| F-120 | behoben | Wie F-100; `RESET_VALUE` bleibt als ausdrückliche Entscheidung. Folgen: F-127, F-128 |
| F-121 | behoben | Ein Begrenzungsfeld verlangt den Nachweis `LIMIT`; eine Liste erlaubter Benutzer ist ausgeschlossen |
| F-122 | behoben | Austausch trotz Rest mit ausdrücklicher Zulassung; Weg für andere Bindungen mit geänderten Klassen genannt |
| F-123 | behoben | PAM setzt die Grenze für `ORDER_DECISION` vor dem Aufruf selbst durch |
| F-124 | behoben | `onLastDemand = RETAIN` bei `presenceGrants = false`; die Stilllegung ist damit möglich |

## Neue Findings — MEDIUM

### F-125 — MEDIUM

- **Befund:** Die Regel schließt jede Person aus, die in `contributors` der Adapterinstanz steht. Diese Menge wird nach
  `SPEC-005` nie geleert. Sie galt bisher nur für die Übernahme und die erste Vorlage; jetzt gilt sie für jede Freigabe
  und Bestätigung jeder Bindung der Instanz.
- **Szenario:** Fünf Betreiber wechseln sich beim Wechsel der Zugangsdaten ab. Nach dem fünften Wechsel hat jeder
  einmal zugeordnet. `ADAPTER_INSTANCE_CHANGED` kann keiner mehr bestätigen, auch wer zuletzt vor Jahren beteiligt war.
  Nach der nächsten Aktualisierung kann auch niemand freigeben; dann stehen unter der Versionssperre alle Entzüge.
- **Abgrenzung:** Das geht über die akzeptierte dritte Person hinaus, denn die Menge wächst mit der Zeit und jede
  Teamgröße läuft leer.
- **Quelle:** `LH-FA-10`, `LH-FA-18`
- **Pfad:** `spec/specification.md` · „oder ihrer Adapterinstanz steht“, „Die Menge wird nie geleert“
- **Klasse:** Zustand ohne Ausgang

### F-126 — MEDIUM

- **Befund:** Die Regel gilt auch für die Freigabe nach einem Restore. Diese beruht auf allen Bindungen,
  Adapterinstanzen und Adapterfreigaben des Mandanten. Nach dem Wortlaut ist damit jede Person ausgeschlossen, die
  irgendeine davon vorgelegt, geändert oder freigegeben hat, dazu jede, die beim Abgleich entschieden hat.
- **Szenario:** Ein Mandant hat zwanzig Bindungen, die alle Berechtigten nach und nach vorgelegt haben. Nach einem
  Restore ist niemand mehr als zweite Person zulässig. `RESTORE_UNVERIFIED` und die Restore-Sperre der BLF bleiben
  bestehen; kein neuer Zugriff ist mehr möglich.
- **Quelle:** `LH-FA-17`; `open-iam:SPEC-680` Nr. 3
- **Pfad:** `spec/specification.md` · „und Freigabe nach einem Restore“, „Ist alles entschieden, gibt eine zweite Person
  frei“
- **Klasse:** Zustand ohne Ausgang

### F-127 — MEDIUM

- **Befund:** `RESET_VALUE` umfasst jetzt auch das Entfernen von Zusätzlichem und damit einer von Hand gesetzten
  Begrenzung. Die Regel „Zweite Person“ erfasst Entscheidungen über Abweichungen nicht, und auch die begünstigte Person
  ist nicht ausgeschlossen.
- **Szenario:** Die Sicherheitsabteilung sperrt im Notfall im Ziel eine Operation für ein Konto. Die Person, die dieses
  Konto über einen Grant nutzt, hat zugleich die Berechtigung für Abweichungen. Sie wählt `RESET_VALUE` und hebt die
  Sperre gegen sich selbst auf.
- **Quelle:** `LH-FA-03` („Funktionstrennung umfasst auch Begünstigte“), `LH-FA-14`
- **Pfad:** `spec/specification.md` · „und die Entscheidung umfasst es“, „Sonst entscheidet eine berechtigte Person“
- **Klasse:** Vier-Augen-Prinzip umgehbar

## Neue Findings — LOW

| ID | Kategorie | Befund | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-128 | LOW | Zeigt ein Begrenzungsfeld Zusätzliches, lautet die Antwort für die ganze Ressource `REPORT_ONLY`. Auch ein zusätzliches Mitglied bleibt dann trotz `removeSurplus` oder `REMOVE_SURPLUS`. In PAM entfernt es nur `RESET_VALUE`, und das hebt zugleich die Begrenzung auf; sonst bleibt die Bereinigung im Ziel. | `LH-FA-14` | `spec/specification.md` · „Ein Begrenzungsfeld zeigt Zusätzliches oder eine unbekannte Richtung“ | Schutz hält Einschränkung auf |
| F-129 | LOW | Den Stand der Adapter übergibt der Betreiber bei der Initialisierung, ohne dass eine Person genannt ist; ob sie später als zweite Person ausscheidet, ist nicht prüfbar. Ein Nachtrag nach der Freigabe hebt `PORT_NOT_CONFIGURED` ohne zweite Person auf. Offen ist auch, mit welcher Sperre eine Bindung ohne belegten Stand „gesperrt“ bleibt und wie sie endet. | `LH-FA-17` | `spec/specification.md` · „Der Betreiber übergibt mit der Angabe des Restores“, „bleibt gesperrt“ | Ausgang eines Zustands nicht genannt |
| F-130 | LOW | Die Zeile „Restore“ nennt nur `ARC-004` und `ARC-006`. Den Abgleich von Adapterfreigaben, Bindungen und ihren Sperren führt nach der Spezifikation die Adapter- und Bindungsverwaltung (`ARC-005`). | `LH-FA-17` | `spec/architecture.md` · Zeile „Restore“ | Folgeänderung nicht nachgezogen |

## Regel „Zweite Person“ — Abdeckung

| Vorgang | Ergebnis |
|---|---|
| Erste Freigabe, erneute Freigabe, Rückweg | erfasst; Befund F-125 |
| Bestätigung einer Sperre, auch Abbruch der Ablösung | erfasst; Befund F-125 |
| Übernahme einer Konfiguration | erfasst |
| Nachfolge samt Zuordnung der Klassen | erfasst |
| Freigabe nach einem Restore | erfasst, aber zu weit; Befund F-126 |
| Zuordnung der Zugangsdaten in der BLF | nicht prüfbar; steht unverändert als Grenze |
| Austausch trotz Rest | nicht erfasst; kein Zugang entsteht dadurch, kein Befund |
| Entscheidungen über Abweichungen | nicht erfasst; Befund F-127 |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/specification.md` · `contributors` nach einer Bestätigung oder Übernahme | geprüft; der Weg aus F-90 und F-104 ist geschlossen |
| `spec/specification.md` · Schema `NoAccessEffect` mit `LIMIT` gegen Schritt 4 | geprüft, ohne Befund |
| `spec/specification.md` · `RETAIN` und Stilllegung gegen `open-iam:SPEC-675` Nr. 7 e) | geprüft, ohne Befund |
| `spec/architecture.md` gegen den neuen Text | geprüft; Befund nur F-130 |
| `docs/plan/adr/0001-modulschnitt.md` gegen den neuen Text | geprüft, ohne Befund |

## Summary

Gezählt sind die neuen Findings F-125 bis F-130.

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 3 |
| LOW | 3 |
| INFO | 0 |

Alle neun geprüften früheren Findings sind behoben.

**Finding-Klassen dieses Laufs:** Zustand ohne Ausgang (nach F-109, F-122 erneut) · Vier-Augen-Prinzip umgehbar (nach
F-119 erneut) · Schutz hält Einschränkung auf · Folgeänderung nicht nachgezogen

## Verdikt

**Merge-blockierend:** ja, für `spec/specification.md` wegen F-125 bis F-127. Die gemeinsame Regel schließt die bisher
gefundenen Umgehungen bei Freigabe und Bestätigung. Offen ist ihre Reichweite: Sie schließt auf Dauer zu viele Personen
aus und lässt die Entscheidung über Abweichungen aus.

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
