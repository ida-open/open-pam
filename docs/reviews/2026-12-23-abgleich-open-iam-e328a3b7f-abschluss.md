# Review-Report: Abgleich mit open-iam, zweite Nachprüfung — 2026-12-23

**Review-Art:** Plan — Prüfung der Korrekturen zu F-190 bis F-198 gegen Lastenheft und externen Vertrag.

**Gegenstand** (uncommittet, Basis `1568888`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `6950ccda10abc3988942dd731eb7d158e79d87c04b8b306aad664f104b5b30e7` |
| `spec/architecture.md` | `8969e161c1afc65981aa5e4692038a2cdb27df5aa36ba738a7bf086d95e0a5c4` |

Die Vorfassungen tragen die SHA-256 aus dem Report `2026-12-23-abgleich-open-iam-nachpruefung`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`: `LH-FA-14`,
  `LH-FA-17`, `LH-FA-18`, `LH-QA-02`
- Externer Vertrag open-iam `e328a3b7f`: `open-iam:SPEC-357`, `open-iam:SPEC-428`, `open-iam:SPEC-446` Nr. 7,
  `open-iam:SPEC-675` Nr. 3, 5 und 7, `open-iam:SPEC-679` Nr. 1
- Neue Findings nur, soweit sie durch diesen Diff entstanden oder sichtbar geworden sind. Das Feld `verifizierbar` ist
  überall „nein“: Kein Gate prüft den Inhalt.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-190 | behoben | Die Sperre steht im Bestand jedes Mandanten und wird vor jedem Aufruf und jeder Freigabe gelesen. Folgen: F-199, F-200 |
| F-191 | behoben | Vergleich vor der ersten Lesung, Zeile in Schritt 9, Code in §4 |
| F-192 | behoben | Der Antrag nennt den Lauf, und „geklärt“ ist festgelegt. Ränder: F-202, F-203, F-204 |
| F-193 | behoben | Hinweis und Bestätigung vor der Vorlage. Rest: F-201 |
| F-194 | behoben | Beide Stellen beziehen sich auf die Vorlage vor dem Stellen |
| F-195 | behoben | `beforeExecution` deckt alle vier Fälle der Erkennung ab |
| F-196 | behoben | „keine Bindung ohne BLF-Anteil“; Schritt 6 verweist auf §6 |
| F-197 | behoben | `CONFIGURATION` setzt eine andere als die freigegebene Fassung voraus |
| F-198 | behoben | Zeile für `ARC-010` in §6 der Architektur |
| F-181 | behoben | mit F-192 |
| F-184 | behoben | mit F-190; für später angelegte Mandanten gilt F-199 |

## Durchgespielte Abläufe

| Ablauf | Ergebnis |
|---|---|
| Sperre im Betrieb, danach Neustart ohne Angabe des Betreibers | trägt für jeden bestehenden Mandanten |
| Sperre im Betrieb, zweiter Prozess | trägt; er liest den Bestand vor jedem Aufruf |
| Sperre im Betrieb, danach neuer Mandant | Lücke: F-199 |
| Rückweg, wenn auch der Betreiber die Sperre übergibt | bleibt gesperrt, aber zwei Aussagen zum Ende: F-200 |
| Endpunkt beim Start abweichend, später wieder richtig | trägt; keine Lesung, danach endet die Sperre selbsttätig |
| Zielinstanz fehlt beim Start | trägt; Entzüge der BLF laufen weiter |
| Wartende Bindung: Lauf nicht möglich | keine Sackgasse; `STATES_COVERED` oder zuerst ein Antrag mit `NO_HIDDEN_OBJECTS` |
| `NO_HIDDEN_OBJECTS` und `INVENTORY_CLEARED` zugleich nötig | kommt nicht vor; die erste gilt ohne, die zweite nur mit Wechsel des Standes |
| Aktualisierung mit unveränderter Fassung | trägt; kein Wechsel des Standes, deshalb keine der beiden Angaben nötig |
| Aktualisierung mit neuer Fassung | Der Lauf muss vor dem Austausch liegen: F-204 |
| Nachfolge mit anderem Adapter | trägt; offen ist, welcher Lauf und welcher Antrag zählt: F-202 |
| Neustart in `EXECUTING`, vorher nicht `ACTIVE`, anderer oder gleicher Inhalt | trägt in allen drei Fällen |
| Bindung wird zwischen `beforeExecution` und Aufruf gesperrt | trägt; die BLF weist ab, und die Erkennung sagt „nicht gewirkt“ |

## Neue Findings — HIGH

Keine.

## Neue Findings — MEDIUM

### F-199 — MEDIUM

- **Befund:** Eine im Betrieb angelegte Adaptersperre erreicht keinen Mandanten, der danach entsteht. `SPEC-024` sagt
  das Gelten in später angelegten Mandanten allein für die Sperre des Betreibers zu. Diese wirkt erst mit dem nächsten
  Start. PAM liest die Sperre aber nur aus dem Bestand des jeweiligen Mandanten.
- **Szenario:** Eine Person sperrt einen Adapter wegen Verdachts gegen seinen Code. Am nächsten Tag entsteht ohne
  Neustart ein neuer Mandant. Seine Zugangsdaten kann der Betreiber im Betrieb übergeben (`open-iam:SPEC-357` Nr. 1).
  In seinem Bestand steht keine Sperre. PAM ruft den Adapter auf, und zwei Personen geben eine Bindung frei. Der
  verdächtige Code läuft mit Schreibzugang. Hat der Betreiber die Sperre nicht ergänzt, hilft auch ein Neustart nicht.
- **Nebenbefund:** Woher PAM die Liste aller Mandanten nimmt, steht nirgends. In den gelesenen Auszügen des Vertrags
  bietet sie nur `TenantAdministrationPort` aus `open-iam-api` an.
- **Quelle:** `LH-FA-18`; `open-iam:SPEC-446` Nr. 7
- **Pfad:** `spec/specification.md` · „wiederholt das Anlegen, bis es in jedem gelungen ist“; „in einem später
  angelegten“
- **Vorschlag:** Vor dem ersten Aufruf eines Adapters und vor der ersten Freigabe in einem Mandanten übernimmt PAM jede
  offene Sperre aus den anderen Mandanten. Gelingt das nicht, gilt `PAM_ADAPTER_BLOCKED`. Dazu nennen, dass der
  Consumer PAM die Mandanten der Installation angibt.
- **Klasse:** Sperre erreicht nicht jeden Mandanten

## Neue Findings — LOW

| ID | Kategorie | Befund | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-200 | LOW | Der Rückweg sagt, mit der festgehaltenen Behebung ende die Adaptersperre. Nach `SPEC-024` endet sie erst, wenn auch die Sperre des Betreibers behoben ist. Wie diese endet, steht nicht da: Sie hat keinen Mandanten, also kann die Person die Behebung nicht an ihr festhalten. Die Freigabe scheitert dann ohne erkennbaren Grund bis zu einem Neustart mit geänderten Daten. | `SPEC-024` | `spec/specification.md` · „Damit endet die Adaptersperre; die Bindungen bleiben gesperrt“ | „Damit endet die Sperre in PAM; eine vom Betreiber übergebene endet, wenn er sie beim nächsten Start als behoben übergibt“ | Zwei Aussagen zum selben Ende |
| F-201 | LOW | Für den offenen Antrag, nach dessen Stellen neu vorgelegt wird, nennt derselbe Absatz zwei Folgen: „hinfällig“ (`STALE`) und „ersetzt“ (`SUPERSEDED`). `SPEC-034` kennt `SUPERSEDED` nur für einen durch einen neuen Antrag ersetzten; hier gibt es vielleicht nie einen neuen. | `SPEC-034` | `spec/specification.md` · „Antrag ist dann ersetzt“ | Einen Zustand wählen, etwa: Mit der gelungenen Vorlage ist er `SUPERSEDED`, auch wenn kein neuer folgt. `SPEC-034` anpassen | Zwei Aussagen zum selben Zustand |
| F-202 | LOW | „ein freigegebener Antrag“ sagt nicht, dass er zu derselben Bindung gehören muss. Wörtlich genügte die Bestätigung für eine andere Bindung. Bei einer Nachfolge ist offen, ob Antrag und Lauf der alten Bindung zählen; die neue hatte noch keinen Lauf. Eine erst nach dem Restore angelegte Bindung müsste ebenfalls bestätigen, obwohl sie kein Kennzeichen trägt. | `open-iam:SPEC-675` Nr. 3 b), 7 c) | `spec/specification.md` · „bis ein freigegebener Antrag nach diesem Restore“ | „Antrag für diese Bindung, bei einer Nachfolge auch für die abgelöste“; Lauf der abgelösten Bindung zulassen; nur für Bindungen, die beim Restore bestanden oder eine solche ablösen | Geltung nicht benannt |
| F-203 | LOW | Die BLF verlangt zu klären, was der Lauf meldet. Er meldet auch mehrdeutige Befunde und sperrt sie. `INVENTORY_CLEARED` nennt nur Abweichungen und fremde Objekte; ein mehrdeutiges Objekt bliebe beim Wechsel ungeklärt. | `open-iam:SPEC-679` Nr. 1; `open-iam:SPEC-675` Nr. 3 b) | `spec/specification.md` · „Abweichung aus ihm ist offen, und jedes gemeldete fremde Objekt“ | Ergänzen: „kein Befund aus ihm ist mehrdeutig“, mit Anzeige der gesperrten Ressourcen | Aufzählung unvollständig |
| F-204 | LOW | Für eine Bindung, die nicht `ACTIVE` ist, liefert die BLF keinen vollständigen Lauf. Nach dem Austausch der Version ist sie gesperrt. Fehlt der Lauf dann und fehlen die Nachweise für `STATES_COVERED`, lässt sich die neue Fassung nicht freigeben; Entzüge stehen, bis der Betreiber zur alten Version zurückkehrt. | `open-iam:SPEC-679` Nr. 1; `LH-FA-10` | `spec/specification.md` · „Vorher vergleicht der Betreiber `configurationKeys` beider Versionen“ | In Schritt 1 der Aktualisierung und bei der Nachfolge ergänzen: Nach einem Restore liegt der Lauf oder der Nachweis vor dem Austausch vor | Reihenfolge nicht benannt |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/specification.md` · Endpunktvergleich, Schritt 9 und §4 | geprüft, ohne Befund |
| `spec/specification.md` · `beforeExecution` gegen die Fälle in Schritt 6 und `open-iam:SPEC-675` Nr. 5 a) | geprüft, ohne Befund |
| `spec/specification.md` · Überschneidung der Werte von `restoreConfirmation` | geprüft, ohne Befund |
| `spec/specification.md` · Angaben zum Bestandslauf gegen `InventoryRun` | geprüft, ohne Befund außer F-203; die BLF liefert Kennung, Beginn, Zustand und Zahl der fremden Objekte |
| `spec/architecture.md` · Zeile für `ARC-010` | geprüft, ohne Befund |
| `docs/plan/adr/` · Modulschnitt, unverändert seit dem letzten Lauf | nicht erneut geprüft |

**Sensor:** `make gates` grün; `d-check` ohne Befund.

## Summary

Gezählt sind die neuen Findings F-199 bis F-204.

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 1 |
| LOW | 5 |
| INFO | 0 |

F-190 bis F-198 sowie F-181 und F-184 sind behoben.

**Finding-Klassen dieses Laufs:** Sperre erreicht nicht jeden Mandanten (F-199, verwandt mit F-190) · Zwei Aussagen zum
selben Ende oder Zustand (F-200, F-201) · übrige je einmal

## Verdikt

**Merge-blockierend:** ja, allein wegen F-199. Die übrigen neuen Regeln tragen. F-200 bis F-204 sind Klarstellungen von
je ein bis zwei Sätzen.

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
