# Review-Report: freigabeantrag, unbekannte Antwort der BLF — 2026-12-23

**Review-Art:** Plan — Prüfung der Korrekturen zu F-169 bis F-171 gegen Lastenheft und externen Vertrag.

**Gegenstand** (uncommittet, Basis `8d38813`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `b0300f4e8c00c64d88f05da653e4c16285685a0db8412ff7b3463cdfb8e2a2ee` |
| `spec/architecture.md` (unverändert) | `e73ac1235a3cf113b92662047bf2cff737ffe29dbf4546155546688a05ae60e0` |

Geprüft sind der Unterpunkt „Unbekannte Antwort der BLF“ in LH-FA-18.a, Schritt 6, und der Zustand `EXECUTING` in
`SPEC-034`. Die Vorfassung trägt die SHA-256 aus dem Report `2026-12-23-freigabeantrag-abschluss`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`: `LH-FA-10`,
  `LH-FA-17`, `LH-FA-18`, `LH-QA-04`
- Externer Vertrag open-iam `1ef8d8a37`: `open-iam:SPEC-443`, `open-iam:SPEC-675` Nr. 5 und 7
- `AGENTS.md` (Hard Rules)
- Neue Findings nur, soweit sie durch diesen Diff entstanden sind. Das Feld `verifizierbar` ist überall „nein“: Kein
  Gate prüft den Inhalt.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-169 | behoben | Vor jeder Wiederholung prüft PAM alles wie vor dem ersten Aufruf; zurückziehen lässt sich der Antrag ab `EXECUTING` nicht mehr |
| F-170 | behoben | Den Zustand übernimmt PAM aus `binding`, nicht aus der wiederholten Antwort |
| F-171 | behoben | `commandId` ist die `requestId`; die Entscheidung steht vor dem ersten Aufruf am Antrag |

## Durchgespielte Übergänge

| Lage | Ergebnis |
|---|---|
| Absturz nach `EXECUTING`, vor dem ersten Aufruf | trägt; PAM prüft und ruft auf |
| Absturz nach der Wirkung, vor dem Festhalten in PAM | trägt; `blfVersion` weicht ab, PAM liest `binding` und führt den Antrag als ausgeführt |
| Absturz beim Übergang einer Nachfolge | trägt; der Übergang gehört zur Ausführung, und die BLF übersetzt bis dahin Bedarfe der alten Bindung |
| Erster Aufruf wirkt verspätet, noch keine neue Vorlage | trägt; aus `STALE` wird `APPROVED` |
| Erster Aufruf trifft nach einer neuen Vorlage ein | trägt; der Revisionsstand ist erhöht, die BLF weist ihn ab |
| Erster Aufruf wirkt zwischen Lesen und neuer Vorlage | trägt; `proposeBinding` scheitert am Revisionsstand, die Bindung bleibt `ACTIVE` |
| Adapter gesperrt, erster Aufruf ohne Wirkung | trägt; keine Wiederholung, der Antrag ist hinfällig |
| Adapter gesperrt, erster Aufruf hat gewirkt oder wirkt verspätet | trägt; PAM sperrt die Bindung mit `blockBinding`, sobald es das liest |
| Bindung einzeln gesperrt, während der Aufruf aussteht | trägt; der Revisionsstand ändert sich, ein späterer Aufruf wirkt nicht |
| Zugangsdaten oder Umgebung in dieser Zeit geändert | trägt; PAM übernimmt nur die freigegebenen Werte, die nächste Lesung setzt die Sperre |
| Ziel vorübergehend nicht lesbar, Eignungsprüfung scheitert | der Antrag wird hinfällig; Ausgang durch einen neuen Antrag |
| Freigebende Person nicht mehr berechtigt | trägt; PAM klärt über `binding` |
| BLF dauerhaft nicht erreichbar | `EXECUTING` bleibt bestehen; ohne BLF ist ohnehin keine Freigabe möglich. Danach klärt PAM den Antrag |

Eine Lage ohne Ausgang ergibt sich nicht. Entzüge standen in jeder dieser Lagen schon vor dem Antrag, weil der Aufruf
nur bei einer nicht `ACTIVE` Bindung vorkommt.

## Neue Findings — LOW und INFO

| ID | Kategorie | Befund | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-172 | LOW | Nach Schritt 6 führt eine abgewiesene Wiederholung ohne Wirkung zu `STALE`. `SPEC-034` sagt für jede Ablehnung im Zustand `EXECUTING`, der Antrag sei wieder `OPEN`. Folgt man `SPEC-034`, ist er zurückziehbar, während der erste Aufruf noch verspätet wirken kann. | `LH-QA-04` | `spec/specification.md` · „lehnt sie ab, ist der“ | Aussage und Verfahren weichen ab |
| F-173 | LOW | Woran PAM in `binding` erkennt, dass ein Aufruf gewirkt hat, steht nicht da. `ACTIVE` genügt nicht: Eine freigegebene und danach gesperrte Bindung ist `BLOCKED`, ebenso eine nie freigegebene, die jemand gesperrt hat. | `LH-QA-04`; `open-iam:SPEC-675` Nr. 5 | `spec/specification.md` · „ob ein Aufruf gewirkt hat“ | Regel erfasst Vorgang nicht eindeutig |
| F-174 | LOW | Drei Regeln gelten für „offene“ Anträge und nennen `EXECUTING` nicht: Nach einem Restore ist jeder offene hinfällig, die Aufbewahrung schützt die Fassung eines offenen, und je Bindung ist höchstens einer offen. Zählt `EXECUTING` nicht dazu, wiederholt PAM nach einem Restore eine alte Freigabe; `RESTORE_UNVERIFIED` hält dabei nur Erweiterungen an. | `LH-FA-17`, `LH-QA-04` | `spec/specification.md` · „Freigabeantrag des wiederhergestellten Stands ist hinfällig“ | Regel erfasst Vorgang nicht eindeutig |
| F-175 | INFO | Als `commandId` muss `requestId` 1 bis 128 Zeichen aus `[A-Za-z0-9_.:-]` haben. `SPEC-034` führt sie als `Text` ohne Form. | `open-iam:SPEC-443` Nr. 1 | `spec/specification.md` · „`commandId` ist dessen `requestId`“ | Form eines Felds nicht festgelegt |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `EXECUTING` gegen Anträge ohne Aufruf der BLF (`CONFIRMATION`, `CONFIGURATION`, `ACTIVE`, ohne BLF-Anteil) | geprüft, ohne Befund; dort genügt eine Transaktion in PAM |
| Dieselbe `commandId` nach einer Ablehnung und neuer Entscheidung | geprüft, ohne Befund; eine Ablehnung wird nicht aufgezeichnet, und die Kennung gilt je Principal |
| `spec/architecture.md` gegen den geänderten Schritt | geprüft, ohne Befund; die Sequenz zeigt den Normalfall |

## Summary

Gezählt sind die neuen Findings F-172 bis F-175.

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 3 |
| INFO | 1 |

F-169 bis F-171 sind behoben.

**Finding-Klassen dieses Laufs:** Aussage und Verfahren weichen ab (nach F-170 erneut) · Regel erfasst Vorgang nicht
eindeutig · Form eines Felds nicht festgelegt

## Verdikt

**Merge-blockierend:** nein. Aus den Läufen zur Regel „Zweite Person“ und zum Freigabeantrag ist kein Finding ab MEDIUM
mehr offen.

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
