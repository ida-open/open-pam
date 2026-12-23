# Review-Report: specification-lh-fa-18, Nachreview — 2026-12-23

**Review-Art:** Plan — Nachprüfung eines überarbeiteten Spezifikationsentwurfs gegen Lastenheft, externen Vertrag und
Hard Rules.

**Gegenstand:** uncommitteter Diff gegen `8d38813` in `spec/specification.md` (`LH-FA-18.a`, `LH-FA-18.b`, `SPEC-001`
bis `SPEC-023`, §6; SHA-256 `ece01d10c266…`) und `harness/conventions.md` (§Fremde Kennungen; SHA-256 `4f8b160ee538…`,
unverändert seit dem Vorgänger-Lauf)

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form** *(dieser Block bleibt stehen — er ist Norm, kein
> Ausfüll-Hinweis; die `<Platzhalter>` darin sind Formbeispiele)*. Dieser
> Report friert ein; was er zitiert, bewegt sich
> weiter. Deshalb: **Kennung, nicht Adresse** — `slice-<Kennung>` statt seines
> Lifecycle-Pfads, `make <target>` statt eines Links auf die Sensor-Datei, eine
> Baseline-Stelle als **Tag + Pfad in Inline-Code** statt als Link
> (`v<X.Y.Z>` · `regelwerk/<datei>.md` §<Abschnitt>). Der vendored Baum trägt
> genau einen Tag; der Sprung löscht den alten, und ein Link darauf färbt beim
> nächsten Bump ein Artefakt rot, das niemand mehr anfassen darf. Ein `pfad`-Feld
> auf den **geprüften Gegenstand** ist davon nicht betroffen — es zitiert den
> Stand des Laufs und darf ihn festhalten (`v<X.Y.Z>` ·
> `regelwerk/grundlagen-harness-dateien.md` §harness/README.md als
> Einstiegspunkt — diese Zeile ist selbst ein Beispiel der Form).

**Eingangs-Kontext:**

- Kein Slice, keine ADR in diesem Repo. Vorgänger-Report `2026-12-23-specification-lh-fa-18` mit F-1 bis F-32 und die
  dort geprüfte Fassung.
- `spec/lastenheft.md` vollständig, vor allem `LH-FA-18`, `LH-FA-13`, `LH-FA-02`, `-03`, `-10` bis `-12`, `-14`, `-17`,
  `LH-QA-02`, `-05`, `-08`, `-10`.
- `AGENTS.md` §3 und §5, `harness/conventions.md`.
- Externer Vertrag open-iam `2eb01bebb`: `open-iam:SPEC-674` bis `open-iam:SPEC-682`, dazu `open-iam:SPEC-428`.
- Vorgegeben, nicht als Lücke gemeldet: die drei offenen Punkte des BLF-Vertrags in §6, die offenen spezialisierten
  Verträge des Wegs `PAM` und die noch nicht festgelegte Übernahme. Geprüft ist nur ihre Darstellung.

---

## Status der Findings F-1 bis F-32

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-1 | behoben | Schritt 7 prüft je Grant Bedingungen, Nachweise und eine unmittelbar davor gelesene Umgebung; Schritt 9 begrenzt das Alter über `maxEnvironmentAge`. Neu dazu: F-34 |
| F-2 | behoben | „Entzüge“ nennt `CAPABILITY_MISSING`, `QUARANTINED`, Exposition und Eskalation. Neu dazu: F-38 |
| F-3 | behoben | „Offene Aufträge“ entscheidet nach fachlicher Wirkung über `fieldOrders`; Verengungen laufen weiter. Neu dazu: F-33 |
| F-4 | behoben | „Eine Freigabesperre steht allein an der Bindung“; die Schemas der Ziel- und Adapterinstanz führen keine `holds` mehr |
| F-5 | behoben | Eigener Code `TARGET_ENVIRONMENT_STALE`; „Bereits bestehende Sperren behalten Code und Ende“ |
| F-6 | teilweise | Die Regel verlangt jetzt eine andere Person; das Schema hält aber nur die letzte Änderung (F-35), und die Freigabe in Schritt 6 kennt die Regel nicht (F-36) |
| F-7 | behoben | `endpoint` und die Bezüge der Adapterinstanz sind unveränderlich; `Evidence` trägt `targetSystemId` |
| F-8 | behoben | `reach` trennt `TARGET` und `INSTANCE`; Lesungen stehen getrennt an Ziel- und Adapterinstanz |
| F-9 | behoben | `cause` mit drei Werten; „Ausfall der Zielinstanz“ nennt das Kriterium samt Rückfrage über andere Instanzen |
| F-10 | behoben | `RESTORE`, wenn der Sollzustand keinen Zugang enthält; sonst gilt jede Abweichung an Zugängen als unbekannte Exposition |
| F-11 | behoben | „Schon gesendete Aufrufe“ führt die Exposition bis zur Verifikation, auch für eine verwaiste Ressource |
| F-12 | behoben | Ohne BLF-Anteil startet die Installation; für den BLF-Anteil ist der Ausgang beschrieben. Neu dazu: F-41 |
| F-13 | behoben | §6 nennt die Folge für jede Aktualisierung und die Rückkehr; `state` hält nur die letzte Antwort. Widerspruch an anderer Stelle: F-46 |
| F-14 | behoben | `coordinationRef` ist in `SPEC-006` Pflicht; Ablösung Schritt 4 begründet es |
| F-15 | behoben | Geänderte Ressourcenklassen sind als Ablösung definiert |
| F-16 | behoben | Ablösung Schritte 1 und 2: alle Zugriffe entziehen, Rest als Exposition am Grant. Neu dazu: F-42 |
| F-17 | behoben | Schritt 6: PAM prüft jede Bindung, mit und ohne BLF-Anteil, gegen alle PAM-Bindungen, nacheinander je Zielinstanz |
| F-18 | behoben | `resourceClasses` im Profil, vollständige Anzeige und Freigabe in Schritt 4, `true` als Vorgabe |
| F-19 | behoben | In §6 als offener Punkt mit der Folge „keine produktive Freigabe“ dargestellt; die Lücke selbst liegt bei open-iam |
| F-20 | behoben | `InstanceView` ohne `SecretRef`; das Lookup antwortet nur für `ACTIVE` Bindungen des eigenen Adapters |
| F-21 | behoben | „Pflichten der Fachdomäne“ nennt Aufbau, Meldung unvollständiger Ermittlung und die Folge ohne Beleg |
| F-22 | behoben | „Sperre des Adaptercodes“ beschreibt den Rückweg mit `BINDING_REOPEN`. Neu dazu: F-37, F-40 |
| F-23 | behoben | `SPEC-018`, `SPEC-023`, `issuedAt` und `maxEvidenceAge`. Neu dazu: F-44, F-48 |
| F-24 | behoben | PAM misst die Artefaktdatei beim Start selbst; die Grenze ist genannt |
| F-25 | behoben | `Restriction` mit auswertbaren Regeln und `CAPABILITY_RESTRICTED` |
| F-26 | behoben | Dieselbe Kennung ist domänenübergreifend bei gleicher Version und gleichem Prüfwert zulässig. Rest in der Codetabelle: F-45 |
| F-27 | behoben | Der Text trennt „Prozesse der Installation“ und „Adapterinstanzen“ |
| F-28 | behoben | Index über `resourceId` aus `RecordResult` und Übernahme; Aufträge je Ressource über `OrderStore.byResource` |
| F-29 | behoben | `CREDENTIAL_RELEASE` und `EXCLUSIVE_SESSION_PATH` ergänzt |
| F-30 | behoben | Übernahme ausdrücklich nicht angeboten, bis die Freigabebindung festgelegt ist |
| F-31 | nicht Sache des Reviews | Nur Hinweis; `open-iam:SPEC-674` bis `open-iam:SPEC-682` sind bei open-iam `f796b7657` weiter textgleich |
| F-32 | offen, nicht Sache dieses Diffs | `spec/architecture.md` und die Platzhalter des Skills sind unverändert |

## Neue Findings

Das Output-Schema steht in `.harness/skills/reviewer.md`. „Verifizierbar“ ist überall „nein“: Kein Gate prüft den Inhalt
der Spezifikation.

| ID | Kategorie | Befund | Quelle | Pfad | Verifizierbar | Klasse |
|---|---|---|---|---|---|---|
| F-33 | HIGH | Unter einer Freigabesperre kehrt ein Feld zum zuletzt verifizierten Wert zurück, ohne Prüfung, ob dafür noch eine Freigabe gilt. Szenario: Grant 1 („Leser“, verifiziert) ist widerrufen, Grant 2 setzt dasselbe Feld auf „Administrator“ und ist noch nicht verifiziert; die Sperre zeichnet wieder „Leser“ auf. Der Widerruf von Grant 1 geht verloren, das Recht besteht für die Dauer der Sperre ohne Freigabe, und der Text führt es nicht als Exposition, weil die Richtung bestimmbar ist. | `LH-FA-10`, `LH-FA-11` | `spec/specification.md` · „für ein Feld gilt wieder der zuletzt verifizierte Wert“ | nein | Sperre stellt entzogenen Zugang wieder her |
| F-34 | MEDIUM | Schritt 7 verlangt jede Bedingung des Grants in `required` der Bindung; für einen Grant über mehrere Bindungen ist nicht gesagt, welche Bindung welche Bedingung trägt. Szenario: Ein Grant mit Pflicht zur Aufzeichnung nutzt einen Credential-Adapter ohne Sitzungsfähigkeiten und einen Sitzungsadapter; die Credential-Bindung kann `SESSION_RECORDING` nicht belegen, und der Grant ist immer `GRANT_CONDITION_NOT_ENFORCED`. | `LH-FA-11` Boundary (mehrere Zielbindungen), `LH-FA-18` | `spec/specification.md` · „Jede Bedingung des Grants, etwa MFA, Sitzungsaufzeichnung“ | nein | Prüfung je Bindung für bindungsübergreifende Bedingung |
| F-35 | MEDIUM | Wer eine Sperre bestätigt, darf Konfiguration, Instanzsperre und Nachweise nicht geändert haben; `changedBy` hält aber nur die Person der letzten Änderung, auch von `suspended`. Szenario: A ändert die Rollenabbildung, B setzt danach `suspended` und hebt es auf; `changedBy` ist B, und A bestätigt die eigene Änderung. | `LH-FA-03`, `LH-QA-02` | `spec/specification.md` · „`changedBy` ist die Person der letzten Änderung“ | nein | Erneute Freigabe ohne Funktionstrennung |
| F-36 | MEDIUM | Die Freigabe in Schritt 6 trennt nur vorlegende und freigebende Person, nicht die Person, die Konfiguration oder Nachweise geliefert hat; im Betrieb gilt die strengere Regel. Szenario: B legt die Bindung vor, A ändert danach die Konfiguration der Adapterinstanz, reicht die Nachweise ein und gibt frei; niemand außer A hat die Konfiguration geprüft. | `LH-FA-03`, `LH-QA-02` | `spec/specification.md` · „Eine andere Person als die vorlegende gibt frei“ | nein | Erneute Freigabe ohne Funktionstrennung |
| F-37 | MEDIUM | Die Pflichtliste nennt für `ProvisioningAuthority` nur Vorlage, Freigabe, Sperre und Wiederöffnung. Der Text nutzt auch `RESUME`, Bestandsläufe und Löschvorgaben; sie verlangen `ORDER_DECISION`, `INVENTORY` und `RELEASE_REMOVAL`, die Freigabe nach einem Restore `RESTORE_RELEASE`. Szenario: Eine Umsetzung nach dieser Liste lehnt die übrigen Werte ab; ein Entzug in `QUARANTINED` ist nie wiederaufnehmbar. | `open-iam:SPEC-674` Nr. 3, `LH-FA-10` | `spec/specification.md` · „mit den Berechtigungen für Vorlage, Freigabe, Sperre und“ | nein | Voraussetzung des externen Vertrags nicht übernommen |
| F-38 | MEDIUM | Ein mangels Beleg angehaltener Entzug wird erst nach neuem Nachweis und Ende der Sperre wiederaufgenommen, obwohl eine Freigabesperre Entzüge sonst nicht hemmt. Szenario: Der Nachweis für `REMOVE_MEMBER` liegt wieder vor, eine Sperre `ADAPTER_INSTANCE_CHANGED` wartet aber noch auf Bestätigung; der ausführbare Entzug bleibt liegen. Mit dem Sperrende entsteht außerdem eine neue Sollversion, sodass `RESUME` des alten Auftrags mit `ORDER_SUPERSEDED` enden kann. | `LH-FA-10`, `open-iam:SPEC-677` Nr. 2 b) | `spec/specification.md` · „Nach neuem Nachweis und Ende der Sperre wird er wiederaufgenommen“ | nein | Sperre verhindert Einschränkung |
| F-39 | MEDIUM | Nach Aktualisierung laufen offene BLF-Aufträge mit Vorab-Abgleich und `RESUME` weiter; eine erneute Prüfung je Grant nach Schritt 7 nennt weder die Fortsetzung noch der Rückweg aus der Sperre des Adaptercodes. `required` gehört nicht zu den Angaben, die unverändert bleiben müssen. Szenario: Version 2 erzwingt MFA nicht mehr, die Bindung wird ohne `MFA_ENFORCEMENT` neu freigegeben, und ein offener erweiternder Auftrag eines Grants mit MFA-Pflicht läuft an. Die Startsperre deckt das nur zufällig ab, weil sie `ACTIVE` Bindungen betrifft. | `LH-FA-18` Boundary (Adapterwechsel ändert Fähigkeiten), `LH-FA-02` Negative | `spec/specification.md` · „Für Aufträge der BLF gelten Vorab-Abgleich, `RESUME`“ | nein | Fortsetzung ohne erneute Prüfung der Freigabe |
| F-40 | MEDIUM | Die Sperre des Adaptercodes soll jeden Aufruf unterbinden, sperrt aber nur vorhandene Bindungen; am Adapter gibt es keinen Sperrzustand. Szenario: Nach einem Verdacht ruft PAM die Umgebungsabfrage des Adapters weiter auf, etwa als Rückfrage bei `UNKNOWN` einer anderen Instanz, und eine noch vorgelegte Bindung desselben Adapters wird freigegeben und erhält Schreibzugangsdaten. | `LH-FA-18`, `LH-QA-02` | `spec/specification.md` · „Unterbindet eine berechtigte Person jeden Aufruf über einen Adapter“ | nein | Sperre deckt nicht alle Aufrufwege |
| F-41 | MEDIUM | Eine Adapterfreigabe gilt für eine Version und einen Prüfwert; ihre Rücknahme sperrt aber alle Bindungen des Adapters. Szenario: Nach dem Wechsel auf Version 2 nimmt der Betreiber die Freigabe von Version 1 zurück; alle Bindungen der freigegebenen Version 2 werden gesperrt, und ihre Entzüge stehen still. | `LH-FA-10`, `LH-FA-18` | `spec/specification.md` · „Nimmt er eine Adapterfreigabe zurück, sperrt PAM noch im laufenden Betrieb“ | nein | Reichweite einer Sperre nicht an ihre Ursache gebunden |
| F-42 | MEDIUM | Die Ablösung entzieht zuerst alle Zugriffe und sperrt die alte Bindung erst zwei Schritte später; dazwischen verhindert nichts neue Freigaben auf ihr, und kein Code der Sperrtabelle passt. Szenario: Während der Entzüge wird ein neuer Grant bereitgestellt; danach hält `blockBinding` auch dessen Entzug an, und der Zugriff bleibt über den Austausch hinaus bestehen. | `LH-FA-10`, `LH-FA-18` | `spec/specification.md` · „Vor dem Austausch entzieht PAM alle Zugriffe der alten Bindung“ | nein | Entzug ohne vorherigen Stopp neuer Zugriffe |
| F-43 | MEDIUM | `ReleaseCheck` und `DriftHandler` sind „nach den Regeln unten“ umzusetzen; die Regeln unten gelten nur unter einer Freigabesperre. Szenario: Ohne Sperre antwortet eine Umsetzung stets mit `RESTORE`; ein im Ziel notfallmäßig entferntes Administratorrecht wird ohne Prüfung je Grant wiederhergestellt, weil `RESTORE` keine Vorgabe aufzeichnet und Schritt 7 nicht greift. | `LH-FA-14`, `LH-FA-12` Negative | `spec/specification.md` · „`ReleaseCheck` und `DriftHandler` nach den Regeln unten“ | nein | Verwiesene Regel fehlt für den Regelfall |
| F-44 | MEDIUM | Fehlende Betriebsgrenzen verhindern nur die Freigabe neuer Bindungen; Schritt 7 prüft sie nicht. Szenario: Eine neue Komposition startet ohne `OperatingLimits`; bestehende `ACTIVE` Bindungen erteilen weiter Grants, und das zulässige Alter von Umgebung und Nachweisen ist nicht bestimmbar. | `LH-QA-10` („Ohne Werte keine produktive Freigabe“) | `spec/specification.md` · „Fehlt einer oder ist er nicht positiv, gibt PAM keine Bindung frei“ | nein | Sicherheitsprüfung an der Bindung statt an der neuen Freigabe |
| F-45 | LOW | Die Bedingung von `SPEC-007` nennt mehrfache Kennung und zweite Version, nicht den Fall gleicher Version mit abweichendem Prüfwert in einer anderen Domäne, den Schritt 1 demselben Code zuordnet. | `LH-FA-18.a` Schritt 1 | `spec/specification.md` · „Kennung in PAM mehrfach oder in zweiter Version“ | nein | Codetabelle enger als Verfahren |
| F-46 | LOW | Schritt 2 nennt nach gescheitertem Start die Aktualisierung des Adapters als Ausweg; §6 untersagt sie für `ACTIVE` Bindungen mit BLF-Anteil, und genau diese lassen den Start scheitern. Übrig bleibt nur das Sperren. | `spec/specification.md` §6 | `spec/specification.md` · „sperrt oder aktualisiert dort zuerst den Adapter“ | nein | Zwei Stellen mit widersprechender Anweisung |
| F-47 | INFO | Mehrere Schritte brauchen Angaben ohne Feld im Schema: Sperrgrund und festgehaltene Behebung einer Bindung, Revisionsstand der BLF, Index der `resourceId`, Nachweis für `presenceGrants = false`. Bei Bindungen ohne BLF-Anteil ist damit eine Sperre wegen Verdachts nicht von einer Versionssperre unterscheidbar; wirksam wird das erst mit den Verträgen des Wegs `PAM`. | Maintainability | `spec/specification.md` · „hält die Behebung des Sperrgrunds mit Beleg fest“ | nein | Schritt setzt Angabe ohne Schema voraus |
| F-48 | INFO | `LH-QA-10` nennt im ersten Satz auch Reaktionszeiten und zulässige Ausfallzeiten; `OperatingLimits` folgt nur der Aufzählung je Komposition im zweiten. `maxClockSkew` ist festgelegt, aber keine Regel verwendet es. Ob der erste Satz je Komposition gilt, klärt der Planner. | `LH-QA-10` | `spec/specification.md` · „maxRevocationTime: Duration, maxEscalationTime: Duration, maxClockSkew: Duration“ | nein | Anforderung enger übernommen als formuliert |
| F-49 | INFO | Zum Restore steht nichts: Zurückgenommene Adapterfreigaben, manuelle Sperren und Freigabesperren können mit dem Sicherungsstand verschwinden, und eine Verengung über ein Feld mit `grants` ist unter der Restore-Sperre `HELD` (`open-iam:SPEC-680` Nr. 2). Das gehört zur späteren Verfeinerung von `LH-FA-17`. | `LH-FA-17` | `spec/specification.md` · „Eine zurückgenommene Freigabe (`withdrawnAt`) zählt nicht“ | nein | Späterer Regelungsbedarf |
| F-50 | INFO | Die Startsperre gilt für jede `ACTIVE` Bindung, auch wenn bei mehreren Prozessen nur einer neu startet; jeder Start nimmt dann laufende Erweiterungen der ganzen Installation zurück. Das ist sicher, kostet aber Verfügbarkeit. | Maintainability | `spec/specification.md` · „PAM `TARGET_ENVIRONMENT_STALE` für jede `ACTIVE` Bindung“ | nein | Reichweite der Startsperre |
| F-51 | INFO | Ein anderer Endpunkt verlangt eine neue Bindung, aber weder Aktualisierung noch Ablösung umfasst diesen Fall nach ihrer Definition; dasselbe gilt für einen geänderten Bereich. | `LH-FA-18.b` | `spec/specification.md` · „anderer Endpunkt ist eine andere Zielinstanz“ | nein | Verfahren ohne Ausgang für zugelassenen Fall |

## Zitate gegen den externen Vertrag

| Zitat im Entwurf | Ergebnis am Stand `2eb01bebb` |
|---|---|
| `open-iam:SPEC-674` Nr. 3 | stimmt (`ProvisioningAuthority`, `OrderStore.byResource`); Umfang der Berechtigungen unvollständig übernommen (F-37) |
| `open-iam:SPEC-675` Nr. 1, Nr. 2 b) | stimmen |
| `open-iam:SPEC-675` Nr. 3 a), b), c) | stimmen; gesperrte Bindungen verhindern den Start nicht, weil b) nur aktive nennt |
| `open-iam:SPEC-675` Nr. 5, a), c) | stimmen, auch die Unveränderlichkeit von Ziel, Klassen und `coordinationRef` |
| `open-iam:SPEC-676` Nr. 1 a) (1), c) | stimmen |
| `open-iam:SPEC-677` Nr. 1 b), Nr. 2 e), Nr. 3 und 5 | stimmen |
| `open-iam:SPEC-678`, Nr. 1 und 2 | stimmen |
| `open-iam:SPEC-679` Nr. 1, `open-iam:SPEC-681` | stimmen |
| §6, `SecretRef` zur `TargetBinding` | zutreffend: `TargetSession` trägt `secrets`, die Bindung keine Referenz |
| §6, Lesen einer `TargetBinding` | zutreffend: Der Driving Port kennt keine Leseoperation |
| §6, Stilllegen oder Übergeben | zutreffend: Die Überschneidungsprüfung umfasst alle Bindungen der Installation |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/` · Schritte 1 und 3, Zuordnung und Mandant in Schritt 4 | geprüft, ohne Befund |
| `spec/` · Entstehen, Nebeneinander und Ende der Freigabesperren nach Tabelle | geprüft; Ausgang für jede Zeile vorhanden, Befunde nur F-35 und F-38 |
| `spec/` · Reichweite von Ziel- und Adapterinstanz gegen die Kriterien Instanzisolation und Zielinstanz | geprüft, ohne Befund |
| `spec/` · Startsperre vor dem Worker, gegen `open-iam:SPEC-428` Nr. 3 | geprüft, ausführbar |
| `spec/` · `SPEC-001` bis `SPEC-004` | geprüft, ohne Befund |
| `spec/` · Darstellung der vorgegebenen offenen Punkte | geprüft, zutreffend bis auf F-46 |
| `spec/` · keine ADR-, Slice- oder Wellen-Verweise; Vergabe der `SPEC-*`; Historie | geprüft, ohne Befund |
| `harness/` · `harness/conventions.md` §Fremde Kennungen | geprüft, ohne Befund |

## Summary

Gezählt sind die neuen Findings F-33 bis F-51.

| Kategorie | Anzahl |
|---|---|
| HIGH | 1 |
| MEDIUM | 11 |
| LOW | 2 |
| INFO | 5 |

F-1 bis F-32: 29 behoben, 1 teilweise (F-6), 1 offen außerhalb dieses Diffs (F-32), 1 nicht Sache des Reviews (F-31).

**Finding-Klassen dieses Laufs:** Sperre stellt entzogenen Zugang wieder her · Prüfung je Bindung für
bindungsübergreifende Bedingung · Erneute Freigabe ohne Funktionstrennung (F-35, F-36) · Voraussetzung des externen
Vertrags nicht übernommen · Sperre verhindert Einschränkung · Fortsetzung ohne erneute Prüfung der Freigabe · Sperre
deckt nicht alle Aufrufwege · Reichweite einer Sperre nicht an ihre Ursache gebunden · Entzug ohne vorherigen Stopp
neuer Zugriffe · Verwiesene Regel fehlt für den Regelfall · Sicherheitsprüfung an der Bindung statt an der neuen
Freigabe · Codetabelle enger als Verfahren · Zwei Stellen mit widersprechender Anweisung · Schritt setzt Angabe ohne
Schema voraus · Anforderung enger übernommen als formuliert · Späterer Regelungsbedarf · Reichweite der Startsperre ·
Verfahren ohne Ausgang für zugelassenen Fall

## Verdikt

**Merge-blockierend:** ja. F-33 lässt eine Freigabesperre einen widerrufenen Zugang wieder in den Sollzustand aufnehmen.
Dazu kommen elf MEDIUM-Befunde, vor allem an der Funktionstrennung (F-35, F-36) und an Entzügen (F-37, F-38, F-41,
F-42). Die drei HIGH-Findings des Vorgänger-Laufs sind behoben.

**Übergabe:** Findings an den Implementer des Entwurfs; F-48 zur Klärung an den Planner. Die DoD prüft dieser Report
nicht.
