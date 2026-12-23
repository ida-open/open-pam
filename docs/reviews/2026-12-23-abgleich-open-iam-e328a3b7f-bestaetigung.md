# Review-Report: Abgleich mit open-iam `e328a3b7f`, Bestätigung — 2026-12-23

**Review-Art:** Plan — Prüfung der Korrekturen zu F-199 bis F-204 gegen Lastenheft und externen Vertrag.

**Gegenstand** (uncommittet, Basis `1568888`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `809cc3a0866c09c1ffa2240b7bde1253c14152785e8210fcbc2aec14c56d7ac8` |

Die Vorfassung trägt die SHA-256 aus dem Report `2026-12-23-abgleich-open-iam-e328a3b7f-abschluss`. Architektur und ADR
zum Modulschnitt sind seitdem unverändert.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`: `LH-FA-18`,
  `LH-QA-02`
- Externer Vertrag open-iam `e328a3b7f`: `open-iam:SPEC-301`, `open-iam:SPEC-305`, `open-iam:SPEC-446` Nr. 7,
  `open-iam:SPEC-675` Nr. 3, 5 und 7, `open-iam:SPEC-679` Nr. 1
- Neue Findings nur, soweit sie durch diesen Diff entstanden oder sichtbar geworden sind. Das Feld `verifizierbar` ist
  überall „nein“: Kein Gate prüft den Inhalt.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-199 | behoben | Vor dem Entstehen einer Adapterinstanz übernimmt PAM offene Sperren; die Anwendung liefert die Mandanten. Folge: F-205 |
| F-200 | behoben | „in PAM“; das Ende der Sperre des Betreibers ist genannt |
| F-201 | behoben | `SUPERSEDED` an beiden Stellen, auch ohne neuen Antrag |
| F-202 | behoben | „dieser Bindung“; Lauf und Anträge der alten Bindung zählen. Rest: F-207 |
| F-203 | behoben | Mehrdeutige Befunde sind genannt |
| F-204 | behoben | Lauf oder Nachweis liegt vor dem Austausch vor, mit Grund |

## Durchgespielte Abläufe

| Ablauf | Ergebnis |
|---|---|
| Sperre in A, danach neuer Mandant B | trägt; B übernimmt sie vor der ersten Adapterinstanz |
| Sperre in A, Adapterinstanz in B entsteht gleichzeitig | trägt; entweder liest B die Sperre, oder PAM trägt sie nach |
| Absturz, bevor die Sperre in jedem Mandanten steht | trägt; die Sperre in A bleibt offen, PAM wiederholt das Anlegen |
| Ein anderer Mandant ist gesperrt oder in Löschung | Lücke: F-205 |
| Wechsel der Fassung nach einem Restore, wartende Bindung | trägt über `STATES_COVERED` oder zuerst `NO_HIDDEN_OBJECTS` |
| Nachfolge mit `STATES_COVERED`, danach weitere Fassung | nach dem Wortlaut ohne Pflicht: F-207 |

## Neue Findings — HIGH

Keine.

## Neue Findings — MEDIUM

### F-205 — MEDIUM

- **Befund:** Eine Adapterinstanz entsteht nur, wenn PAM die Sperren in allen anderen Mandanten lesen kann. In einem
  gesperrten Mandanten geht das nie: `ModuleWorkspace.execute` weist jeden Aufruf ab, solange der Mandant nicht `ACTIVE`
  ist. Aus demselben Grund erhält ein gesperrter Mandant eine neue Sperre erst nach seiner Rückkehr. Ob PAM sie dort vor
  dem ersten Aufruf des Adapters einträgt, ist nicht zugesagt.
- **Szenario 1:** Mandant C ist zur Löschung vorgemerkt; das dauert in der Vorgabe 30 Tage (`open-iam:SPEC-305`). So
  lange kann kein anderer Mandant eine Adapterinstanz anlegen, auch wenn nie ein Adapter gesperrt war. Ein nur
  gesperrter Mandant blockiert alle anderen ohne zeitliche Grenze.
- **Szenario 2:** Während C gesperrt ist, wird ein Adapter in allen aktiven Mandanten gesperrt. C kehrt zurück. Bis zur
  nächsten Wiederholung steht dort keine Sperre, und PAM ruft den verdächtigen Adapter auf.
- **Quelle:** `LH-FA-18`; `open-iam:SPEC-446` Nr. 7 a); `open-iam:SPEC-301` Nr. 6
- **Pfad:** `spec/specification.md` · „Lässt sich einer nicht lesen, entsteht die Adapterinstanz nicht“
- **Vorschlag:** Gelesen werden nur aktive Mandanten; ein gesperrter hindert nicht. Kehrt ein Mandant zurück, gleicht
  PAM seine Sperren mit den anderen ab, bevor es dort einen Adapter aufruft oder eine Bindung freigibt. Als Grenze
  nennen: Eine Sperre, die bisher nur in einem inzwischen gesperrten Mandanten steht, wirkt in den anderen erst nach
  dessen Rückkehr oder durch die Angabe des Betreibers.
- **Klasse:** Ein Mandant hält andere auf

## Neue Findings — LOW

| ID | Kategorie | Befund | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-206 | LOW | Eine Person aus einem Mandanten sperrt den Adapter für alle und hält damit auch deren Entzüge an; ebenso hält sie die Behebung für alle fest. Eine Berechtigung über den eigenen Mandanten hinaus ist nicht verlangt. Zudem stehen ihr Principal und ihr Grund danach im Bestand aller anderen Mandanten. | `LH-QA-02` | `spec/specification.md` · „PAM legt sie zuerst im Mandanten der sperrenden Person an“ | Für Sperre und Behebung eine eigene Berechtigung für die ganze Installation verlangen; in anderen Mandanten statt Person und Grund nur zeigen, dass die Sperre installationsweit gilt | Wirkung über Mandanten nicht geregelt |
| F-207 | LOW | Die Pflicht gilt nur für Bindungen, die beim Restore schon bestanden. Eine Nachfolgerin entsteht danach, übernimmt aber das Kennzeichen. Wurde sie mit `STATES_COVERED` freigegeben, verlangt der Wortlaut bei ihrer nächsten Fassung nichts mehr. Solange das Kennzeichen steht, weist die BLF ungedeckte Stände selbst ab; das begrenzt den Schaden. | `open-iam:SPEC-675` Nr. 3 b), 5 b), 7 c) | `spec/specification.md` · „Nachfolge jeder Bindung, die beim Restore schon“ | „… die beim Restore schon bestand oder eine solche abgelöst hat, auch über mehrere Nachfolgen“ | Geltung nicht vollständig |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/specification.md` · Zustände des Freigabeantrags, Schritt 6 gegen `SPEC-034` | geprüft, ohne Befund |
| `spec/specification.md` · Rückweg gegen `SPEC-024` | geprüft, ohne Befund außer F-206 |
| `spec/specification.md` · „danach die Versionssperre keinen Lauf mehr“ gegen `open-iam:SPEC-679` Nr. 1 | geprüft, ohne Befund |

**Sensor:** `make gates` grün; `d-check` ohne Befund.

## Summary

Gezählt sind die neuen Findings F-205 bis F-207.

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 1 |
| LOW | 2 |
| INFO | 0 |

F-199 bis F-204 sind behoben.

**Finding-Klassen dieses Laufs:** Ein Mandant hält andere auf · Wirkung über Mandanten nicht geregelt · Geltung nicht
vollständig (F-207, nach F-202 erneut)

## Verdikt

**Merge-blockierend:** ja, allein wegen F-205. Drei der letzten Findings (F-190, F-199, F-205) betreffen dieselbe
Ursache: Eine Angabe für die ganze Installation liegt je Mandant. Der Abgleich mit dem Vertrag selbst ist ohne offenen
Befund ab MEDIUM.

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
