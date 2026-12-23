# Review-Report: freigabeantrag, Bestätigung — 2026-12-23

**Review-Art:** Plan — Prüfung der Korrekturen zum Rest von F-149 und zu F-157 bis F-165 gegen Lastenheft und externen
Vertrag.

**Gegenstand** (uncommittet, Basis `8d38813`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `56ff5c342c79f703785c1489c970d40a42ce2938f595b51c8abfbbc3f805393a` |
| `spec/architecture.md` | `e73ac1235a3cf113b92662047bf2cff737ffe29dbf4546155546688a05ae60e0` |

Die Vorfassungen tragen die SHA-256 aus dem Report `2026-12-23-freigabeantrag`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`: `LH-FA-01`,
  `LH-FA-03`, `LH-FA-10`, `LH-FA-18`
- Externer Vertrag open-iam `1ef8d8a37`: `open-iam:SPEC-675` Nr. 3, 5 und 7, `open-iam:SPEC-677` Nr. 2 a) und Nr. 6
- `AGENTS.md` (Hard Rules)
- Neue Findings nur, soweit sie durch diese Diffs entstanden sind. Das Feld `verifizierbar` ist überall „nein“: Kein
  Gate prüft den Inhalt.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-149 | behoben | `resolutions` nennt bei einer Nachfolge auch die Behebungen an der abgelösten Bindung |
| F-157 | teilweise behoben | Das Stellen eines Antrags hält bei `ACTIVE` nichts mehr an. Die erneute Vorlage nach Schritt 4 tut es weiter, siehe F-166 |
| F-158 | behoben | Wie F-149; `bindingId` sagt, zu welcher der beiden Bindungen eine Behebung gehört |
| F-159 | behoben | In jedem Zustand außer `ACTIVE` legt PAM beim Stellen immer neu vor |
| F-160 | behoben | `configDigest` ist bei `APPROVAL` mit BLF-Anteil gleich der freigegebenen Fassung, sobald es eine gibt |
| F-161 | behoben | Die Ausnahme für einen Entzug ohne zählenden Nachweis steht bei der Regel |
| F-162 | behoben | `ActingPerson` hält Principal, Person und vertretene Person; Quelle ist das fachliche Subjekt nach `LH-FA-01` |
| F-163 | behoben | Zustand `SUPERSEDED`; ohne Berechtigung der antragstellenden Person ist der Antrag hinfällig |
| F-164 | behoben | `endsHolds` nennt alle Sperrgründe, die mit Bestätigung enden, und PAM zeigt jede bestehende Freigabesperre |
| F-165 | behoben | Die Sequenz zeigt die Unterschiede vor dem Stellen und beiden Personen, dazu die erneute Vorlage |

## Neue Findings — MEDIUM

### F-166 — MEDIUM

- **Befund:** Schritt 6 lässt die Vorlage in der BLF bei `ACTIVE` aus, Schritt 4 nicht. Er ruft `proposeBinding` bei
  jeder Vorlage einer Bindung mit BLF-Anteil auf. `SPEC-006` nennt den Weg, um `required` oder `removeSurplus` zu
  ändern, eine „erneute Vorlage“.
- **Szenario:** A legt eine laufende Bindung mit geändertem `removeSurplus` erneut vor. Nach Schritt 4 setzt
  `proposeBinding` sie in der BLF auf `PROPOSED`; ab da stehen alle ihre Entzüge, ohne dass eine zweite Person beteiligt
  war. Beim Stellen ist die Bindung dort nicht mehr `ACTIVE`, und der Weg, der Entzüge schützen soll, greift nicht.
  Lehnt B ab, bleibt es dabei, bis ein weiterer Antrag freigegeben ist. Ein in dieser Zeit entzogener Administrator
  behält seinen Zugang.
- **Einstufung:** Nicht HIGH, weil Schritt 6 die Absicht klar nennt und der Fehler nur beim Weg über Schritt 4 entsteht.
- **Quelle:** `LH-FA-10`, `LH-FA-18`; `open-iam:SPEC-675` Nr. 5 a); Rest von F-157
- **Pfad:** `spec/specification.md` · „Verlangt die Bindung eine Fähigkeit des Wegs `BLF`, legt PAM unter derselben“,
  „Eine erneute Vorlage ändert `required` und `removeSurplus`“
- **Klasse:** Schutz hält Einschränkung auf

## Neue Findings — LOW

| ID | Kategorie | Befund | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-167 | LOW | Ein geändertes `maxEnvironmentAge` gilt in der BLF „ab der nächsten Vorlage“. Für eine laufende Bindung gibt es nach Schritt 6 keine mehr, bis Version oder Sperre eine verlangt. Nach einer Verkürzung bleibt das Fenster, in dem die BLF ohne Bestätigung weiter erweitert, so lange beim alten Wert. | `LH-FA-18`; `open-iam:SPEC-677` Nr. 6 | `spec/specification.md` · „in der BLF ab der nächsten Vorlage“ | Aussage und Verfahren weichen ab |
| F-168 | LOW | Ist die Antwort auf `approveBinding` unbekannt, liest PAM den Stand. Was folgt, wenn die BLF schon `ACTIVE` meldet, steht nicht da. Der Revisionsstand weicht dann von `blfVersion` ab; nach der Prüfregel wäre der Antrag hinfällig, obwohl die BLF ihn ausgeführt hat. Bei einer Nachfolge ist die Vorgängerin dann schon `RETIRED`, und die Zuordnung ihrer Grants in PAM hängt an einem neuen Antrag. | `LH-QA-04`; `open-iam:SPEC-675` Nr. 7 c) | `spec/specification.md` · „Ist die Antwort unbekannt, liest PAM den Stand“ | Ausgang eines Zustands nicht genannt |

## Abgleich mit der BLF

| Lage | Ergebnis |
|---|---|
| `ACTIVE`, Änderung nur an PAM-Feldern, Antrag direkt gestellt | trägt; Zustand und Revisionsstand bleiben, Entzüge laufen |
| `ACTIVE`, Änderung über eine erneute Vorlage | offen (F-166) |
| `ACTIVE` beim Stellen, vor der Freigabe gesperrt | trägt; der Revisionsstand ändert sich, der Antrag ist hinfällig |
| Versionswechsel | trägt; die BLF sperrt, PAM legt mit der neuen Version unter der antragstellenden Person vor |
| Versionswechsel bei offenem Antrag | trägt; `connectorVersion` weicht ab, der neue Antrag legt neu vor |
| Manuelle Sperre | trägt; die BLF erhält den Sperrgrund, `BINDING_REOPEN` verlangt die festgehaltene Behebung |
| Nachfolge | trägt; vorgelegt wird nur die neue Bindung, die alte führt Entzüge bis zur Freigabe aus |
| Nachfolge, Revisionsstand der alten Bindung ändert sich | trägt; der Antrag ist hinfällig, der neue legt mit neuem `replaces` vor |
| Ablehnung, Rückzug oder Ersatz, wenn die BLF nicht `ACTIVE` war | trägt; Entzüge standen schon vorher, der nächste Antrag legt neu vor |
| Ablehnung bei `ACTIVE` | trägt; in der BLF ist nichts geschehen |
| Antwort auf `proposeBinding` unbekannt | trägt; erneutes Stellen liest den Stand und legt neu vor |
| Antwort auf `approveBinding` unbekannt | Folge nicht genannt (F-168) |

## `endsHolds` mit allen Sperrgründen

| Lage | Ergebnis |
|---|---|
| Mehrere Sperrgründe zugleich | ein Antrag beendet alle; Ausgang vorhanden |
| Eine Änderung soll nicht bestätigt werden, etwa neue Zugangsdaten | Ausgang vorhanden; der Betreiber macht sie rückgängig, danach ist der Antrag möglich. Bis dahin wartet auch ein neuer Nachweis |
| Adapterinstanz gesperrt, neuer Nachweis nötig | Ausgang vorhanden; nach dem Aufheben hält `ADAPTER_INSTANCE_CHANGED` Erweiterungen weiter an, bis der Antrag freigegeben ist |
| Ablösung begonnen, andere Bestätigung nötig | Ausgang vorhanden; `BINDING_RETIRING` bleibt ausgenommen |
| Neuer Sperrgrund bei offenem Antrag | der Antrag ist hinfällig, ein neuer nennt alle; kein Zustand ohne Ausgang |
| `CONFIGURATION` bei bestehenden Sperrgründen | beendet keinen; danach genügt eine `CONFIRMATION` |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `ActingPerson` gegen `LH-FA-01` und `LH-FA-03` | geprüft, ohne Befund |
| Tabelle der Antragsarten gegen Fließtext und Schema | geprüft, ohne Befund |
| `spec/architecture.md` · Sequenz und Hard Rule 3.4 | geprüft, ohne Befund |

## Summary

Gezählt sind die neuen Findings F-166 bis F-168.

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 1 |
| LOW | 2 |
| INFO | 0 |

F-149 und F-158 bis F-165 sind behoben, F-157 teilweise.

**Finding-Klassen dieses Laufs:** Schutz hält Einschränkung auf (nach F-157 erneut) · Aussage und Verfahren weichen ab
(nach F-161 erneut) · Ausgang eines Zustands nicht genannt

## Verdikt

**Merge-blockierend:** ja, für `spec/specification.md` allein wegen F-166. `spec/architecture.md` ist ohne offenen
Befund. Der gewählte Weg trägt gegenüber der BLF; offen ist nur, dass Schritt 4 ihn umgeht.

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
