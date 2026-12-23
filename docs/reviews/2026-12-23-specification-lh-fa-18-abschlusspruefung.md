# Review-Report: specification-lh-fa-18, Abschlussprüfung — 2026-12-23

**Review-Art:** Plan — eng begrenzte Prüfung von Korrekturen an einem Spezifikationsentwurf gegen Lastenheft, externen
Vertrag und Hard Rules.

**Gegenstand:** uncommittete Änderungen an `spec/specification.md` zwischen dem Stand der Korrekturprüfung (SHA-256
`4fe690dda734…`) und dem jetzigen Stand (SHA-256
`09690c79afe3221baa6f250b0fbe550ab120fbb9e3020862062e5cd6bac8053e`)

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

- Kein Slice, keine ADR in diesem Repo. Vorgänger-Reports `2026-12-23-specification-lh-fa-18`,
  `2026-12-23-specification-lh-fa-18-nachreview` und `2026-12-23-specification-lh-fa-18-korrekturpruefung`.
- `spec/lastenheft.md`: `LH-FA-03`, `-10`, `-11`, `-14`, `-18`, `LH-QA-02`, `-05`, `-10`.
- Externer Vertrag open-iam `2eb01bebb`: `open-iam:SPEC-674` bis `open-iam:SPEC-682`. Die dortigen Entwürfe sind keine
  Prüfgrundlage.
- Entscheidung des Auftraggebers zu F-55: PAM stellt Abweichungen nur wieder her, wenn das allein verengt; ein
  verlorener Zugang verlangt einen neuen Antrag. Die Folge für die Bedienung ist kein Finding.

---

## Status der Findings

Jedes Szenario ist am jetzigen Text erneut durchgespielt.

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-36 | behoben | Mit F-52: Schritt 6 schließt jetzt auch Personen aus, die vor der ersten Vorlage an der Adapterinstanz gearbeitet haben |
| F-47 | behoben | `NoAccessEffect` als `subject` eines Nachweises; `BlockReason` trägt die Behebung |
| F-52 | behoben | `AdapterInstance` führt `contributors`, auch für Anlage und Zuordnung der Zugangsdaten; die erste Vorlage übernimmt sie. A erhält `FOUR_EYES_VIOLATION` |
| F-53 | behoben | `configDigest` enthält `revision` nicht mehr; Nachweise zählen weiter, der Entzug läuft und bleibt bis zur Bestätigung Exposition. Die Sperre folgt aus `approvedSecretRevision` |
| F-54 | behoben | Die Grants werden erst bei `ACTIVE` Bindung geprüft; nur zwei Codes gelten als Durchfallen. `BINDING_REVALIDATION` hält Erweiterungen bis dahin zurück, Entzüge in `QUARANTINED` werden wieder aufgenommen. Nebenpunkt: F-62 |
| F-55 | behoben | `RESTORE` gibt es nur noch bei einem Sollzustand ohne Zugang; das Szenario ist auf diesem Weg ausgeschlossen. Der neue Ablauf lässt eine ähnliche Wirkung über Neuaufzeichnungen offen: F-60, F-61 |
| F-56 | behoben | Die Behebung steht in `blockReason` jeder Bindung, auch der einzeln gesperrten; `BINDING_REOPEN` prüft sie dort |
| F-57 | behoben | Mit `absent = WIDEST` gilt der engere der beiden Werte: Der Ablauf 10 Uhr bleibt, bis Grant 2 nach der Sperre neu aufgezeichnet wird. Auch das Szenario aus F-33 stellt keinen weiteren Wert her, als Grant 2 trägt |
| F-58 | teilweise, LOW | Der von allen gültigen Freigaben „zusammen“ getragene Wert ist gemeint, `{A, B}` bliebe also. „Bei `SUBSET_IS_NARROWER` ist das ihre Schnittmenge“ lässt sich aber auch auf die Freigaben beziehen; dann entfielen bei `{A}` und `{B}` beide Rechte |
| F-59 | behoben | Eigene Sperre `CLOCK_SKEW_EXCEEDED`; `CAPABILITY_NOT_EVIDENCED` entsteht daneben ausdrücklich nicht, und Entzüge laufen weiter |

## Neue Findings

Das Output-Schema steht in `.harness/skills/reviewer.md`. „Verifizierbar“ ist überall „nein“: Kein Gate prüft den Inhalt
der Spezifikation.

| ID | Kategorie | Befund | Quelle | Pfad | Verifizierbar | Klasse |
|---|---|---|---|---|---|---|
| F-60 | MEDIUM | Während eine Entscheidung aussteht, laufen Entzüge weiter; der dafür neu aufgezeichnete Sollzustand enthält weiter den im Ziel fehlenden Zugang, denn nur nicht verifizierte Erweiterungen werden zurückgenommen. Szenario: In einer Gruppe mit X, Y und Z wird Y notfallmäßig im Ziel entfernt und die Abweichung gemeldet; vor der Entscheidung läuft der Grant von Z ab, und PAM zeichnet `{X, Y}` auf. Die BLF verifiziert den vollständigen Sollzustand: Fehlt Y, wird der Entzug von Z nicht `VERIFIED`; gleicht sie an, erhält Y das Recht ohne Entscheidung zurück. Welche der beiden Folgen eintritt, legt der Vertrag nicht eindeutig fest; der Text schließt keine aus. | `LH-FA-14`, `LH-FA-10`, `open-iam:SPEC-677` Nr. 4 | `spec/specification.md` · „offene Erweiterungen nimmt es zurück wie unter“ | nein | Neuaufzeichnung enthält ungeklärten Zugang |
| F-61 | MEDIUM | Die Feststellung, ein Zugang sei „vorhanden und richtig“, ist weder an einen Zeitpunkt noch an einen Bestandslauf gebunden, und eine neue Meldung für eine schon eingetragene Ressource setzt sie nicht zurück. Szenario: Y fehlt, die Person bestätigt X am Montag; am Mittwoch wird X notfallmäßig entfernt, und der Lauf meldet unverändert `membersDiffer = true`. Am Freitag wird Y entschieden, PAM zeichnet `{X}` auf und trägt die Ressource aus; der im Ziel entfernte Zugang von X steht damit wieder als freigegebener Sollzustand da und kann ohne Entscheidung neu geschrieben werden. | `LH-FA-14`, `open-iam:SPEC-679` Nr. 1 | `spec/specification.md` · „im Ziel als vorhanden und richtig festgestellt hat“ | nein | Entscheidung nicht an geprüften Stand gebunden |
| F-62 | INFO | Die Wiederaufnahme von Entzügen verlangt, dass die freigebende Person auch `ORDER_DECISION` hat. Ob ihre Freigabe sonst abgewiesen wird oder die Entzüge auf eine andere Person warten, sagt der Text nicht; sie bleiben dann eskalierte Exposition. | `LH-FA-10` | `spec/specification.md` · „sie braucht dafür die Berechtigung für `ORDER_DECISION`“ | nein | Ausgang bei fehlender Berechtigung offen |

## Entscheidung zu F-55 gegen das Lastenheft

| Aussage | Ergebnis |
|---|---|
| `LH-FA-14`: Behandlung nach fachlich autorisierter Entscheidung | eingehalten; je Grant entscheidet eine berechtigte Person. Lücken nur nach F-60 und F-61 |
| `LH-FA-14` Boundary (überbreite Rechte) | eingehalten; gemeldet, eingeschränkt nur bei Sollzustand ohne Zugang, sonst durch den Betreiber |
| `LH-FA-14`: fehlende Beobachtbarkeit ist keine fehlende Berechtigung | eingehalten; `Drift` allein beendet keinen Grant |
| `LH-FA-11` Boundary (verbleibender Bedarf) | eingehalten; Grants mit festgestelltem Zugang bleiben |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/` · Schritt 6 und „Nach erneuter Freigabe“ gegen `open-iam:SPEC-675` Nr. 5 b) und `open-iam:SPEC-677` Nr. 5 | geprüft, ohne Befund außer F-62 |
| `spec/` · Beginn und Ende von `BINDING_REVALIDATION`, auch bei abgewiesener Freigabe | geprüft, ohne Befund |
| `spec/` · Rückweg bei Adaptersperre, einzelner Sperre und Versionssperre | geprüft, ohne Befund |
| `spec/` · Wechsel der Zugangsdaten bis zur Bestätigung | geprüft, ohne Befund |
| `spec/` · `CLOCK_SKEW_EXCEEDED` und `OPERATING_LIMITS_MISSING` gegen Entzüge | geprüft, ohne Befund |
| `spec/` · Schemas `SPEC-005`, `SPEC-006` und Codes `SPEC-027` bis `SPEC-029` | geprüft, ohne Befund |
| `spec/` · geänderte `open-iam:`-Zitate; keine Entwürfe als geltend dargestellt | geprüft, ohne Befund |

## Summary

Gezählt sind die neuen Findings F-60 bis F-62.

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 2 |
| LOW | 0 |
| INFO | 1 |

Von den zehn geprüften Findings sind neun behoben und eines teilweise (F-58, LOW).

**Finding-Klassen dieses Laufs:** Neuaufzeichnung enthält ungeklärten Zugang · Entscheidung nicht an geprüften Stand
gebunden · Ausgang bei fehlender Berechtigung offen

## Verdikt

**Merge-blockierend:** ja, allein wegen F-60 und F-61. Beide betreffen den neuen Abschnitt „Abweichungen“ und können
einen notfallmäßig entfernten Zugang ohne Entscheidung zurückbringen. Alle sechs MEDIUM der Korrekturprüfung sind
behoben; F-58 und F-62 blockieren nicht.

**Übergabe:** Findings an den Implementer des Entwurfs. Die DoD prüft dieser Report nicht.
