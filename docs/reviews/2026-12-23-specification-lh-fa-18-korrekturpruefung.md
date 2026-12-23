# Review-Report: specification-lh-fa-18, Korrekturprüfung — 2026-12-23

**Review-Art:** Plan — eng begrenzte Prüfung von Korrekturen an einem Spezifikationsentwurf gegen Lastenheft, externen
Vertrag und Hard Rules.

**Gegenstand:** uncommittete Änderungen an `spec/specification.md` zwischen dem Stand des Nachreviews (SHA-256
`ece01d10c266…`) und dem jetzigen Stand (SHA-256 `4fe690dda734…`). Unveränderter Text ist nur geprüft, soweit eine
Änderung ihn berührt.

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

- Kein Slice, keine ADR in diesem Repo. Vorgänger-Reports `2026-12-23-specification-lh-fa-18` (F-1 bis F-32) und
  `2026-12-23-specification-lh-fa-18-nachreview` (F-33 bis F-51).
- `spec/lastenheft.md`: `LH-FA-02`, `-03`, `-10` bis `-14`, `-18`, `LH-QA-02`, `-03`, `-05`, `-10`.
- `AGENTS.md`, `harness/conventions.md` (unverändert seit dem Nachreview).
- Externer Vertrag open-iam `2eb01bebb`: `open-iam:SPEC-674` bis `open-iam:SPEC-682`.
- Vorgegeben, nicht als Lücke gemeldet: die drei offenen Punkte in §6, der noch nicht verbindliche Vorschlag zur
  `SecretRef`, die Verträge des Wegs `PAM`, die Übernahme und das Verhalten nach Restore.

---

## Status von F-6 und F-33 bis F-51

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-6 | behoben | Bestätigen darf nur, wer nicht in `contributors` steht; die Bindung besteht dabei schon, ihre Einträge sind also vollständig |
| F-33 | behoben | Ein Feld behält den verifizierten Wert „nur, wenn eine gültige Freigabe ihn noch trägt“. Neu dazu: F-57, F-58 |
| F-34 | behoben | Die freigegebene Abbildung nennt je Bedingung die durchsetzende Bindung; für die anderen ist die Abhängigkeit zu belegen |
| F-35 | behoben | `contributors` sammelt alle Personen statt der letzten |
| F-36 | teilweise | Schritt 6 schließt `contributors` aus; Änderungen vor dem Anlegen der Bindung stehen dort nicht (F-52) |
| F-37 | behoben | Alle neun Werte von `AuthorityOperation` sind erfasst, `ADOPT` als `DENY` |
| F-38 | behoben | Wiederaufnahme, sobald der Nachweis zählt, „auch wenn andere Sperrgründe noch bestehen“; überholte Sollversion wird neu aufgezeichnet |
| F-39 | behoben | Schritt 6 nimmt offene Erweiterungen zurück und prüft jeden Grant erneut; Aktualisierung Schritt 4 verweist darauf. Neu dazu: F-54 |
| F-40 | behoben | `SPEC-024` sperrt den Adapter samt Umgebungsabfrage und Freigabe. Neu dazu: F-56 |
| F-41 | behoben | Die Rücknahme sperrt nur, wenn die betroffene Version eingebunden ist |
| F-42 | behoben | `BINDING_RETIRING` steht vor dem ersten Entzug |
| F-43 | behoben | `ReleaseCheck` und `DriftHandler` sind für den Regelfall beschrieben. Neu dazu: F-55 |
| F-44 | behoben | Schritt 7 und die Freigabesperre `OPERATING_LIMITS_MISSING` erfassen bestehende Bindungen |
| F-45 | behoben | `SPEC-007` verweist auf Schritt 1 |
| F-46 | behoben | Schritt 2 nennt nur noch das Sperren. Neu dazu: F-56 |
| F-47 | teilweise | `blockReason`, `blfVersion`, `resources` und `resolutionEvidence` ergänzt; für den Nachweis zu `presenceGrants`, `membersGrant` und `grants` gibt es weiter kein Feld. INFO |
| F-48 | teilweise | `maxClockSkew` wird jetzt verwendet; Reaktions- und Ausfallzeiten bleiben zur Klärung beim Planner. INFO |
| F-49 | offen | Bewusst zurückgestellt (Restore). INFO |
| F-50 | unverändert | Reichweite der Startsperre, ohne erwartete Aktion. INFO |
| F-51 | behoben | Anderer Endpunkt oder Verwaltungsbereich ist jetzt eine Ablösung |

## Neue Findings

Das Output-Schema steht in `.harness/skills/reviewer.md`. „Verifizierbar“ ist überall „nein“: Kein Gate prüft den Inhalt
der Spezifikation.

| ID | Kategorie | Befund | Quelle | Pfad | Verifizierbar | Klasse |
|---|---|---|---|---|---|---|
| F-52 | MEDIUM | `contributors` erfasst Änderungen an der Adapterinstanz nur in dann vorhandenen Bindungen; `AdapterInstance` und `SecretAssignment` halten keine Person fest. Szenario: A legt die Adapterinstanz samt Rollenabbildung an und ordnet die Zugangsdaten zu, B legt danach die erste Bindung vor, A gibt frei. A steht weder als vorlegende Person noch in `contributors` und gibt die eigene Konfiguration frei. | `LH-FA-03`, `LH-QA-02` | `spec/specification.md` · „trägt die Person in jede ihrer Bindungen ein“ | nein | Erneute Freigabe ohne Funktionstrennung |
| F-53 | MEDIUM | Ein Wechsel der `SecretRef` soll Entzüge weiterlaufen lassen. `revision` geht aber in `configDigest` ein, ein Nachweis zählt nur bei gleichem `configDigest`, und Entzüge laufen nur bei für die Konfiguration belegter Operation. Szenario: Nach einem Verdacht ordnet der Betreiber neue Zugangsdaten zu; alle Nachweise der Adapterinstanz zählen nicht mehr, und ein fälliger Rollenentzug bleibt bis zu neuen Nachweisen liegen, obwohl der Text seine Ausführung zusagt. | `LH-FA-10`, `open-iam:SPEC-677` Nr. 2 e) | `spec/specification.md` · „Entzüge laufen damit weiter“ | nein | Sperre verhindert Einschränkung |
| F-54 | MEDIUM | Schritt 6 zeichnet die Einschränkungen vor der Freigabe auf, prüft „danach“ jeden Grant nach Schritt 7 und ruft erst dann `approveBinding` auf. Schritt 7 verlangt eine `ACTIVE` Bindung; zu diesem Zeitpunkt ist sie `PROPOSED`. Szenario: Nach einer Aktualisierung besteht kein Grant die Prüfung, und alle bestehenden Zugriffe der Bindung werden nach ihrer Entzugsvorgabe behandelt. Außerdem enden vor der Freigabe aufgezeichnete Entzüge in `QUARANTINED`, sobald der Worker sie übernimmt; für die Wiederöffnung nach einer Adaptersperre nennt der Text dafür keine Wiederaufnahme. | `LH-FA-18` Boundary (Adapterwechsel), `LH-FA-10`, `open-iam:SPEC-677` Nr. 2 a) | `spec/specification.md` · „Danach prüft es jeden Grant der Bindung nach Schritt 7“ | nein | Vorbedingung im eigenen Ablauf nicht erfüllbar |
| F-55 | MEDIUM | `RESTORE` verlangt eine Entscheidung für „genau diese Abweichung“. `Drift` nennt nur Ressource, Sollversion, Feldnamen und zwei Wahrheitswerte, keine Werte oder Mitglieder; ob es dieselbe Abweichung ist, kann PAM nicht feststellen. Szenario: Eine Person entscheidet, das im Ziel fehlende Mitglied X wiederherzustellen; vor dem nächsten Bestandslauf wird dort notfallmäßig auch Administrator Y entfernt. Der Lauf meldet wieder nur `membersDiffer = true`, PAM antwortet `RESTORE`, und Y erhält das Recht ohne Entscheidung zurück. | `LH-FA-14`, `open-iam:SPEC-679` Nr. 1 | `spec/specification.md` · „liegt für genau diese Abweichung eine“ | nein | Schritt mit Vertragsdaten nicht umsetzbar |
| F-56 | MEDIUM | Nach gescheitertem Start sperrt der Betreiber einzelne Bindungen, ohne Adaptersperre. `BINDING_REOPEN` ist nur erlaubt, wenn die Behebung festgehalten ist; der einzige Ort dafür ist jetzt `SPEC-024`, `BlockReason` hat kein Feld. Szenario: Ein Adapter ist mit der neuen PAM-Version unverträglich, der Betreiber sperrt seine Bindungen und bindet später eine verträgliche Version ein; die Wiederöffnung wird verweigert, und die angehaltenen Entzüge der Bindung bleiben liegen. | `LH-FA-10`, `open-iam:SPEC-675` Nr. 5 b) | `spec/specification.md` · „sperrt dort zuerst die betroffenen Bindungen“ | nein | Zustand ohne Ausgang |
| F-57 | MEDIUM | Trägt keine gültige Freigabe den verifizierten oder einen engeren Wert, „entfällt der Feldwert“. Bei einem Ablaufzeitpunkt (`EARLIER_IS_NARROWER`) ist das Fehlen des Werts die weiteste Form, und die BLF führt das Entfernen als einschränkend aus. Szenario: Verifiziert ist Ablauf 10 Uhr aus dem widerrufenen Grant 1, Grant 2 mit Ablauf 18 Uhr ist noch nicht verifiziert; eine Sperre entfernt den Ablauf im Ziel, und bei einem Ausfall von PAM endet der Zugang um 18 Uhr nicht. Der Schlusssatz „Keine Regel stellt einen Wert oder Zugang her“ widerspricht dem, nennt aber keinen Ausgang. Kein HIGH, weil Grant 2 den Zugang bis 18 Uhr trägt und PAM ihn im Betrieb danach entzieht. | `LH-QA-05`, `LH-FA-11`, `open-iam:SPEC-677` Nr. 1 a) | `spec/specification.md` · „gibt es keinen, entfällt der Feldwert“ | nein | Fehlender Wert als engster behandelt |
| F-58 | LOW | Die Feldregel spricht von „einer“ tragenden Freigabe und dem „weitesten“ Wert; bei `SUBSET_IS_NARROWER` kann der verifizierte Wert allein aus mehreren Freigaben zusammen folgen, und der weiteste ist nicht eindeutig. Tragen zwei gültige Grants `{A}` und `{B}` das verifizierte Feld `{A, B}`, lässt die wörtliche Lesart eines der Rechte entfallen. | `LH-FA-11` Boundary | `spec/specification.md` · „der weiteste durch gültige Freigaben getragene Wert“ | nein | Regel für mengenwertige Felder nicht eindeutig |
| F-59 | INFO | Fehlt `maxEvidenceAge` oder ist die Zeitabweichung zu groß, zählt kein Nachweis. Damit kann neben der selbsttätig endenden Sperre `OPERATING_LIMITS_MISSING` auch `CAPABILITY_NOT_EVIDENCED` entstehen, die je Bindung eine Bestätigung verlangt; die Sperrtabelle ordnet den Fall nicht zu. | Maintainability | `spec/specification.md` · „Zeitabweichung `maxClockSkew` oder ist sie nicht bestimmbar“ | nein | Zwei Sperrgründe aus einer Ursache |

## Zitate gegen den externen Vertrag

| Geändertes oder berührtes Zitat | Ergebnis am Stand `2eb01bebb` |
|---|---|
| `open-iam:SPEC-674` Nr. 3, `AuthorityOperation` | stimmt, vollständig; `BINDING_REOPEN` verlangt dort die unabhängig festgestellte Behebung (F-56) |
| `ReleaseCheck` mit `RELEASED`, `SUPERSEDED`, `WITHDRAWN` | stimmt |
| `DriftHandler` und `open-iam:SPEC-679` Nr. 1 | Antworten stimmen; der Umfang von `Drift` trägt die Bedingung nicht (F-55) |
| `RESUME` und `ORDER_SUPERSEDED` nach `open-iam:SPEC-677` | stimmt |
| `blockBinding` liefert den Revisionsstand | stimmt, die Antwort ist die `TargetBinding` mit `version` |
| §6, Zuordnung der `SecretRef` durch den Betreiber | als fehlend dargestellt, nicht als geltend; `SPEC-005` nennt keinen open-iam-Beleg dafür |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/` · Schritt 1, Rücknahme einer Adapterfreigabe, `SPEC-007`, `SPEC-025`, `SPEC-026` | geprüft, ohne Befund |
| `spec/` · `ReleaseCheck` gegen „Kein `WITHDRAWN` wegen der Sperre“ | geprüft, ohne Befund |
| `spec/` · Bedingungen über mehrere Bindungen in Schritt 7 | geprüft, ohne Befund |
| `spec/` · `BINDING_RETIRING`: Beginn, Wirkung auf Entzüge, Abbruch | geprüft, ohne Befund |
| `spec/` · Bestätigung einer Sperre gegen `contributors` | geprüft, ohne Befund |
| `spec/` · Darstellung des noch nicht verbindlichen Vorschlags zur `SecretRef` | geprüft, zutreffend |
| `spec/` · keine ADR-, Slice- oder Wellen-Verweise; Vergabe von `SPEC-024` bis `SPEC-026` | geprüft, ohne Befund |

## Summary

Gezählt sind die neuen Findings F-52 bis F-59.

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 6 |
| LOW | 1 |
| INFO | 1 |

F-6 und F-33 bis F-51: 15 behoben, 3 teilweise (F-36, F-47, F-48), 1 offen und bewusst zurückgestellt (F-49), 1
unverändert ohne erwartete Aktion (F-50).

**Finding-Klassen dieses Laufs:** Erneute Freigabe ohne Funktionstrennung (nach F-6, F-35, F-36 erneut) · Sperre
verhindert Einschränkung (nach F-38 erneut) · Vorbedingung im eigenen Ablauf nicht erfüllbar · Schritt mit Vertragsdaten
nicht umsetzbar · Zustand ohne Ausgang · Fehlender Wert als engster behandelt · Regel für mengenwertige Felder nicht
eindeutig · Zwei Sperrgründe aus einer Ursache

## Verdikt

**Merge-blockierend:** ja. Das HIGH F-33 ist behoben, und kein neues ist entstanden. Sechs MEDIUM sind vorher zu klären:
F-52 lässt eine Selbstfreigabe zu, F-53, F-54 und F-56 betreffen Entzüge und bestehende Zugriffe, F-55 und F-57 können
Zugang ohne passende Freigabe herstellen.

**Übergabe:** Findings an den Implementer des Entwurfs; F-48 weiter an den Planner. Die DoD prüft dieser Report nicht.
