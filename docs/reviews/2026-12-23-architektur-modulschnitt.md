# Review-Report: architektur-modulschnitt — 2026-12-23

**Review-Art:** Design — Prüfung eines ADR-Entwurfs und der Architektur-Sicht gegen Lastenheft, Spezifikation, externen
Vertrag und Hard Rules.

**Gegenstand** (uncommittet, Basis `8d38813`):

- `docs/plan/adr/0001-modulschnitt.md`, SHA-256
  `07e1c872feef4f496fa84c238cdae1aa3186257827772294ad8b6761ab9f007e`
- `docs/plan/adr/README.md`, SHA-256
  `92743b0a3e26b12650c3d38ad4c1ef3b95f08ce6ce856efbecddccea9bcfbc57`
- `spec/architecture.md`, SHA-256
  `95eb6568dcd37013d1a4c673a10c07a863835d7a67ce7e4a11a44f26bdc297e7`

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`
- `spec/specification.md` (uncommitteter Entwurf), SHA-256
  `e88e2da84030bd841d0be8717fddaf857d8eeecb8b97832f429e1a454a6d808c`. Der Abschnitt „Abweichungen“ mit F-68 bis F-71
  ruht; dass die Sicht diesen Ablauf auslässt, ist Absicht und kein Finding.
- `open-iam:SPEC-674` bis `open-iam:SPEC-682` am Stand `2eb01bebb`
- `AGENTS.md`, `harness/conventions.md`
- `v7.0.0` · `regelwerk/modul-03-spec.md` §Ziel-Form: Architektur-Sicht, `regelwerk/modul-04-adrs.md`,
  `regelwerk/grundlagen-referenz-richtung.md`

Die Nummern setzen die Reihe der Reports vom selben Tag fort. Das Feld `verifizierbar` steht nur hier: Es ist
bei jedem Finding „nein“, denn es gibt keinen Build, und kein Gate prüft den Inhalt dieser Dateien.

---

## Findings

### F-72 — MEDIUM

- **Befund:** `open-pam-api` darf nur `blf-api` verwenden, die Sicht verbietet ihm die BLF-Provisionierung
  ausdrücklich. Über dieses Modul legt die Anwendung aber Zielbindungen vor und zeigt der freigebenden Person die
  Ressourcenklassen vollständig an. `PamBinding` enthält `ResourceClass` und `BindingScope` aus `blf-provisioning-api`
  sowie `CapabilityUse`, das der Schnitt keinem Modul zuordnet und das auch Adapter brauchen.
- **Folge:** Die Verwaltungsschnittstelle für Bindungen lässt sich mit den Typen der Spezifikation nicht übersetzen.
  Es bleibt eine verbotene Kante oder ein zweiter, von Hand abgeglichener Typensatz, bei dem ein nicht übertragenes
  Merkmal wie `grants` der freigebenden Person nicht angezeigt wird.
- **Quelle:** `LH-FA-13`, `LH-FA-18`; `SPEC-006`; `LH-FA-18.a` Schritt 4
- **Pfad:** `spec/architecture.md` · „jedes andere PAM-Modul, BLF-Provisionierung“;
  `docs/plan/adr/0001-modulschnitt.md` · „Schnittstellen und Typen für die einbettende Anwendung“
- **Klasse:** Modulkante trägt den Vertrag nicht

### F-73 — MEDIUM

- **Befund:** Die Kantentabellen und der Text daneben widersprechen sich. Der Kern verwendet laut Text Datentypen aus
  `blf-provisioning-api`; seine Tabellenzeile erlaubt nur beide PAM-APIs und `blf-api`. `open-pam-provisioning` und
  `open-pam-adapter-api` führen keine Kante auf `blf-api`, obwohl die von ihnen umzusetzenden oder zu tragenden
  Verträge `Transaction`, `SecurityContext`, `TenantId`, `SecretRef` und `TypedValue` verwenden. Ob eine Kante
  transitiv mitgilt, sagt keine der Dateien.
- **Folge:** Die Fitness Function „Nur die Kanten der Tabelle oben“ meldet als Importprüfung den vorgesehenen Code,
  etwa jede Umsetzung von `ReleaseCheck.current(tx: Transaction, …)`. Nach `Accepted` verlangt die Berichtigung eine
  neue ADR.
- **Quelle:** `LH-QA-06`; `SPEC-005`, `SPEC-006`; `open-iam:SPEC-674` Nr. 3
- **Pfad:** `docs/plan/adr/0001-modulschnitt.md` · „Nur die Kanten der Tabelle oben“; `spec/architecture.md` ·
  „beide PAM-APIs, `blf-api`“
- **Klasse:** Regel und Tabelle nicht deckungsgleich

### F-74 — MEDIUM

- **Befund:** Der Ablauf zur Herausgabe zeigt den Klartext unmittelbar vom Adapter zur Anwendung, und §6 sagt zu, dass
  `ARC-006` nur Referenz, Gültigkeit und Status kennt. Zwischen beiden gibt es im Schnitt keinen gemeinsamen Vertrag:
  Die Anwendung sieht `open-pam-api`, der Adapter darf es nicht verwenden, und §1 zeigt keine Kante. Weder ADR noch
  Sicht nennen die Schnittstelle des Übergabepfads.
- **Folge:** Wird der Pfad über die vorhandenen Module gebaut, vermittelt ihn der Kern und hält dabei den Klartext,
  gegen die Zusage in §6. Tests mit markierten Secrets, die sich auf §6 stützen, prüfen `ARC-006` dann nicht.
- **Quelle:** `LH-FA-06`, `LH-QA-03`
- **Pfad:** `spec/architecture.md` · „Credential über den geschützten Übergabepfad“, „fließt allein vom Adapter“
- **Klasse:** Datenfluss ohne Schnittstelle

### F-75 — MEDIUM

- **Befund:** Vier funktionale Anforderungen haben in §1 keine zuständige Komponente: die Registrierung und
  Zuordnungsprüfung von Subjekten, Konten und Ressourcen (`LH-FA-01`), die Bewertung effektiver Rechte (`LH-FA-05`),
  Bestandsaufnahme und Behandlung von Abweichungen (`LH-FA-14`) und der Abgleich mit Nachweisen außerhalb des
  Restore-Bereichs (`LH-FA-17`). Die Zeile „Restore“ in §5 nennt als einzige keine Komponente.
- **Folge:** Ein Slice für diese Anforderungen kann keine `ARC-*` nennen. Die Sperre bei mehrdeutiger Zuordnung und der
  Abgleich verbrauchter Übergaben nach einem Restore fallen zwischen `ARC-003`, `ARC-004`, `ARC-005` und `ARC-006`
  durch, ohne dass die Lücke an der Sicht erkennbar wird.
- **Quelle:** `LH-FA-01`, `LH-FA-05`, `LH-FA-14`, `LH-FA-17`
- **Pfad:** `spec/architecture.md` · „Zugriffsvorgaben, Genehmigung, Funktionstrennung“, „Unsichere Schreibvorgänge
  bleiben gesperrt“
- **Klasse:** Anforderung ohne Komponente

### F-76 — MEDIUM

- **Befund:** Zwei Abläufe laufen gegen die Pfeile des Diagramms, ohne dass die Sicht das auflöst. `ARC-003` meldet
  Grant, Widerruf und Ablauf an `ARC-004`, `ARC-005` muss mit einer Freigabesperre neue Sollversionen durch `ARC-004`
  auslösen; abhängig ist jeweils nur `ARC-004` von den anderen. Die Sequenzen zeichnen die Meldung als Antwort ohne
  Aufruf. Die Umkehr über eine interne Schnittstelle nennt §2 nur für `ARC-008`.
- **Folge:** Beides muss in derselben Transaktion geschehen. Wer dem Diagramm folgt, holt den Widerruf später ab; dann
  beendet `ReleaseCheck` den alten Auftrag mit `WITHDRAWN`, ohne dass der Entzug schon aufgezeichnet ist. Wer den
  Aufruf direkt einbaut, erzeugt einen Zyklus zwischen den Komponenten.
- **Quelle:** `LH-FA-10`, `LH-FA-12`, `LH-QA-06`; `LH-FA-18.a` „Pflichten der Fachdomäne“ und „Wirkung einer
  Freigabesperre“
- **Pfad:** `spec/architecture.md` · „Access-->>Life: Widerruf oder Ablauf“, „Lifecycle --> Access“
- **Klasse:** Ablauf gegen Abhängigkeitsrichtung

### F-77 — MEDIUM

- **Befund:** Ist ein zwingender Auditnachweis nicht speicherbar, gibt laut §5 nur `ARC-003` nichts Neues frei.
  Bereitstellung (`ARC-004`) sowie Herausgabe und Sitzungen (`ARC-006`) auf Grund eines schon gültigen Grants nennt
  die Zeile nicht. Der Ablauf zur Herausgabe fragt `ARC-003` nur nach Grant, Empfänger und Zweck.
- **Folge:** Ein Grant wurde gestern genehmigt, heute fällt die Auditstrecke aus. Das Zeitfenster beginnt, Rechte
  werden bereitgestellt und ein Credential wird herausgegeben, ohne dass der zwingende Nachweis entsteht.
- **Quelle:** `LH-FA-16` Boundary (zusätzlicher Sicherheitsfall)
- **Pfad:** `spec/architecture.md` · „`ARC-007` meldet, `ARC-003` gibt nichts Neues frei“
- **Klasse:** Sperre erfasst nicht alle Wege

### F-78 — MEDIUM

- **Befund:** Die ADR sagt Adapterentwicklern zu, mit `open-pam-adapter-api` und Testkit auszukommen; das Testkit hängt
  allein von `open-pam-adapter-api` ab. Für einen Adapter mit Connector verlangt die BLF bestandene Fälle `PTC-CT-*`,
  und die liegen in `blf-testing`. Weder ADR noch Sicht nennen dieses Modul. Offen ist auch, wo der gleichzeitige
  Lauf mehrerer Adapter und Instanzen liegt: Er prüft den Kern, den das Testkit nicht sehen darf.
- **Folge:** Ein Adapter besteht das PAM-Testkit, seine Garantien zählen in der BLF trotzdem als `NONE`, und seine
  Operationen enden mit `CAPABILITY_MISSING`; oder das Testkit baut die BLF-Fälle nach und weicht von ihnen ab.
- **Quelle:** `LH-QA-08`, `LH-FA-18`; `open-iam:SPEC-678` Nr. 2, `open-iam:SPEC-682` Nr. 2
- **Pfad:** `docs/plan/adr/0001-modulschnitt.md` · „Adapterentwickler brauchen nur einen kleinen Vertrag und das
  Testkit“
- **Klasse:** Nachweis ohne Ort

### F-79 — MEDIUM

- **Befund:** An der Grenze `ARC-014` stehen innen nur „BLF, Adapter“. Nach `SPEC-005` löst PAM die lesenden
  Zugangsdaten der Umgebungsabfrage (`probeSecrets`) selbst auf, und die BLF kennt sie nicht. Die Komponente von Open
  PAM, die das tut, fehlt an der Grenze.
- **Folge:** Wer die Grenze auf Bedrohungen oder Tests mit markierten Secrets durchgeht, lässt den Weg über `ARC-005`
  aus; ein Wert in Fehlern oder Logs der Umgebungsabfrage bleibt ungeprüft.
- **Quelle:** `LH-QA-03`; `SPEC-005`, `SPEC-002`
- **Pfad:** `spec/architecture.md` · „Betreiber und Credential-Dienst“
- **Klasse:** Vertrauensgrenze unvollständig

### F-80 — LOW

- **Befund:** Das Diagramm in §1 zeigt für die Anwendung nur die Kante auf die Anwendungsschnittstelle, obwohl sie
  Kern, Provisionierungsanbindung und Adapter zusammenfügt. `ARC-014` und `ARC-015` fehlen darin, und für `ARC-015`
  ist nicht gesagt, über welches Modul der Status anderer Domänen eintrifft. Der Kasten „BLF-Provisionierung“ steht
  zugleich für `blf-provisioning-api` und für die ausführende Bibliothek.
- **Quelle:** `LH-FA-19`; Maintainability
- **Pfad:** `spec/architecture.md` · „App --> Api“
- **Klasse:** Regel und Tabelle nicht deckungsgleich

### F-81 — LOW

- **Befund:** Der Ablauf zu `LH-FA-04` zeigt, dass die BLF der Anbindung „verifiziert“ meldet. Unter den Verträgen der
  Fachdomäne in `open-iam:SPEC-674` bis `open-iam:SPEC-680` ist kein solcher Rückruf; der Auftragszustand ist über
  `OrderStore` zu lesen. Wer das Lesen anstößt, steht nirgends.
- **Quelle:** `LH-FA-04`, `LH-FA-19`; `open-iam:SPEC-674` Nr. 3
- **Pfad:** `spec/architecture.md` · „BLF-->>Prov: verifiziert“
- **Klasse:** Ablauf ohne Vertrag

### F-82 — LOW

- **Befund:** Der Ablauf zu `LH-FA-10` führt den Entzug dauerhafter Rechte und die Maßnahmen an Credentials und
  Sitzungen als `par`. Das Lastenheft verlangt die Ausführung nach Abhängigkeiten und autorisierten Schutzprioritäten.
- **Quelle:** `LH-FA-10`
- **Pfad:** `spec/architecture.md` · „par dauerhafte Rechte“
- **Klasse:** Ablauf vereinfacht eine Vorgabe

### F-83 — LOW

- **Befund:** In den Abläufen zu `LH-FA-04` und `LH-FA-06` prüft `ARC-005` die Bindung, ohne die Zielumgebung zu lesen.
  Für die Freigabe eines Grants verlangt die Spezifikation eine Lesung unmittelbar davor; sie gehört zum Normalfall.
- **Quelle:** `LH-FA-18.a` Schritt 7
- **Pfad:** `spec/architecture.md` · „Grant gegen jede Bindung prüfen“
- **Klasse:** Ablauf vereinfacht eine Vorgabe

### F-84 — LOW

- **Befund:** Option C wird schlechter dargestellt, als sie ist. Auch dort wäre der Kern mit nachgebildeten Ports aus
  `blf-provisioning-api` ohne die ausführende Bibliothek testbar. Dass Vertragsänderungen den Kern treffen, gilt für
  die Datentypen auch in Option E; das steht erst unter den Konsequenzen.
- **Quelle:** `v7.0.0` · `regelwerk/modul-04-adrs.md` §Ziel-Form: ADR (MADR)
- **Pfad:** `docs/plan/adr/0001-modulschnitt.md` · „der Kern ist nur mit BLF-Provisionierung testbar“
- **Klasse:** Alternative ungleich bewertet

### F-85 — LOW

- **Befund:** `ARC-005` trägt die Adapterprüfung. Sie vergleicht Kennung, Version und `targetKind` mit dem
  `ConnectorDescriptor`, den nur `TargetConnector.descriptor()` liefert, also ein Port, den der Kern nicht aufrufen
  darf. Dass `ARC-008` diesen Teil liefert und den geprüften Connector an die BLF weitergibt, steht nirgends.
- **Quelle:** `LH-FA-18.a` Schritt 2; `SPEC-001`; `open-iam:SPEC-678`
- **Pfad:** `spec/architecture.md` · „Ihre Ports ruft allein `ARC-008` auf“
- **Klasse:** Zuständigkeit nicht genannt

### F-86 — LOW

- **Befund:** Der Index nennt vier Bezüge, die ADR sieben; `LH-QA-08`, `LH-RB-01` und `LH-RB-02` fehlen.
- **Quelle:** `AGENTS.md` §5 Regel 3
- **Pfad:** `docs/plan/adr/README.md` · „Modulschnitt mit eigener Provisionierungsanbindung“
- **Klasse:** Index nicht deckungsgleich

### F-87 — INFO

- **Befund:** Die „interne Schnittstelle“ zwischen Kern und Anbindung liegt in einem anderen Modul als ihre Umsetzung.
  Sie ist damit im veröffentlichten Artefakt `open-pam-core` öffentlich sichtbar und fällt unter `LH-QA-07`. Die
  ADR nennt nur den Pflegeaufwand.
- **Quelle:** `LH-QA-07`
- **Pfad:** `docs/plan/adr/0001-modulschnitt.md` · „Die interne Schnittstelle zwischen Kern und Anbindung ist zu
  pflegen“
- **Klasse:** Konsequenz nicht genannt

### F-88 — INFO

- **Befund:** Nr. 4 der Entscheidung bindet Adapter in fremden Repositories; die Abhängigkeitsprüfung im eigenen Build
  erreicht sie nicht. Ebenso ist nicht genannt, wer die ausführende Bibliothek `blf-provisioning` einbindet.
- **Quelle:** `LH-FA-18`, `LH-RB-02`
- **Pfad:** `docs/plan/adr/0001-modulschnitt.md` · „Adapter** liegen außerhalb dieser Module“
- **Klasse:** Reichweite der Fitness Function

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `docs/plan/adr/` · Modulgraph der ADR und Komponentengraph der Sicht | geprüft, beide zyklenfrei |
| `docs/plan/adr/` · Kanten der ADR gegen §2 der Sicht | geprüft, untereinander gleich; Lücken nach F-73 |
| `docs/plan/adr/` · IAM, NET, Produktclients, zweite Engine | geprüft, ohne Befund |
| `docs/plan/adr/` · Zitate `open-iam:SPEC-674` Nr. 1 und Nr. 1 a) | geprüft, zutreffend |
| `docs/plan/adr/` · Klärung zu `AdapterInstanceLookup` | benannter offener Punkt, kein Finding |
| `docs/plan/adr/` · Alternativen, Fitness Function, Trigger, Status | Form geprüft, vorhanden |
| `spec/architecture.md` · ADR-Bezüge, Wellen, Slices, Historie | geprüft, ohne Befund |
| `spec/architecture.md` · Reihenfolge der Bindungsfreigabe | geprüft, ohne Befund |
| `spec/architecture.md` · `ReleaseCheck` über Anbindung und Kern | geprüft, ohne Befund |
| `spec/architecture.md` · Mandantengrenze, Isolation der Adapter | geprüft, ohne Befund |
| `spec/architecture.md` · fünf Mermaid-Blöcke | gelesen, plausibel; nicht gerendert |

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 8 |
| LOW | 7 |
| INFO | 2 |

**Finding-Klassen dieses Laufs:** Modulkante trägt den Vertrag nicht · Regel und Tabelle nicht deckungsgleich ·
Datenfluss ohne Schnittstelle · Anforderung ohne Komponente · Ablauf gegen Abhängigkeitsrichtung · Sperre erfasst nicht
alle Wege · Nachweis ohne Ort · Vertrauensgrenze unvollständig · Ablauf ohne Vertrag · Ablauf vereinfacht eine Vorgabe ·
Alternative ungleich bewertet · Zuständigkeit nicht genannt · Index nicht deckungsgleich · Konsequenz nicht genannt ·
Reichweite der Fitness Function

## Verdikt

**Merge-blockierend:** ja, wegen F-72 bis F-79. Die Aufteilung in fünf Module mit eigener Anbindung ist tragfähig und
erfüllt `LH-QA-06` dem Grunde nach. Vor `Accepted` sind F-72, F-73, F-74 und F-78 zu klären, weil sie die Kanten
betreffen, die danach nur eine neue ADR ändert. F-75, F-76, F-77 und F-79 betreffen allein die Sicht.

**Übergabe:** Findings an den Architect als Autor beider Entwürfe. Die DoD prüft dieser Report nicht.
