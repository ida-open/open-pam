# Review-Report: specification-lh-fa-18, Abweichungen — 2026-12-23

**Review-Art:** Plan — eng begrenzte Prüfung von Korrekturen an einem Spezifikationsentwurf gegen Lastenheft, externen
Vertrag und Hard Rules.

**Gegenstand:** uncommittete Änderungen an `spec/specification.md` zwischen dem Stand der Bestätigung (SHA-256
`8a02dedbf50c…`) und dem jetzigen Stand (SHA-256
`e88e2da84030bd841d0be8717fddaf857d8eeecb8b97832f429e1a454a6d808c`)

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

- Kein Slice, keine ADR in diesem Repo. Vorgänger-Reports vom selben Tag bis
  `2026-12-23-specification-lh-fa-18-bestaetigung`.
- `spec/lastenheft.md`: `LH-FA-10`, `-11`, `-12`, `-14`. Externer Vertrag open-iam `2eb01bebb`: `open-iam:SPEC-674` bis
  `open-iam:SPEC-682`.
- Entscheidung des Auftraggebers: PAM beendet keinen Grant automatisch; ein fälliger Entzug an einer Ressource mit
  offener Abweichung wartet als eskalierte Exposition auf eine Person. Die Wartezeit ist kein Finding.

---

## Status der Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-60 | bleibt behoben | Läuft der Grant von Z ab, wird der Entzug angehalten und kein neuer Sollzustand aufgezeichnet; Y wird dadurch nicht wiederhergestellt. Die Entscheidung zeichnet nur `{X}` auf. Für schon bestehende Aufträge gilt F-69 |
| F-61 | bleibt behoben | Entscheidung in einem Schritt, Feststellung nicht älter als `maxEnvironmentAge`, Neubeginn bei weiterer Meldung |
| F-63 | behoben | „Kein Grant endet allein wegen der Abweichung“; der Grant von X bleibt, wenn der von Z abläuft. Alle Zugänge beendet nur eine berechtigte Person ausdrücklich |
| F-64 | behoben | Die Meldung aus der eigenen Änderung beendet keinen Grant; der Auftrag läuft zu Ende, und ein danach begonnener vollständiger Bestandslauf ohne Abweichung trägt die Ressource aus. Nebenfolge: F-71 |
| F-65 | behoben | „Ende“ nennt drei Fälle, auch nach der Sicherheitsmaßnahme und ohne Entscheidung |
| F-66 | behoben | Der Aufbau ist ausgenommen und übergibt auch Bedarfe mit angehaltenem Entzug; der Vollständigkeitsbeleg entsteht |
| F-67 | behoben | Die Grenze nennt die Zeit vor der ersten Meldung und die längere Dauer bei nicht erreichbarem Ziel oder `QUARANTINED` |

## Abschnitt „Abweichungen“ gegen das Lastenheft

| Anforderung | Ergebnis |
|---|---|
| `LH-FA-10`: verbleibende Exposition melden und eskalieren, Wiederaufnahme kontrolliert | eingehalten für den angehaltenen Entzug: sofort eskaliert, kein Status als entzogen. Nicht eingehalten für die Sicherheitsmaßnahme nach F-68 und F-70 |
| `LH-FA-11`: Entzug eines Bedarfs entfernt keine weiterhin autorisierten Rechte | eingehalten |
| `LH-FA-11`: Übersteuerung nur im ausdrücklich autorisierten Umfang | eingehalten; eigene Berechtigung, ausdrückliche Handlung, auf die Ressource begrenzt |
| `LH-FA-14`: Behandlung nach fachlich autorisierter Entscheidung | eingehalten für Entscheidung und Neuaufzeichnung; nicht für Aufträge, die nach der Meldung noch schreiben (F-69) |
| `LH-FA-14` Boundary (überbreite Rechte) | eingehalten; gemeldet, eingeschränkt durch Sicherheitsmaßnahme oder Betreiber |

## Neue Findings

Das Output-Schema steht in `.harness/skills/reviewer.md`. „Verifizierbar“ ist überall „nein“: Kein Gate prüft den Inhalt
der Spezifikation.

| ID | Kategorie | Befund | Quelle | Pfad | Verifizierbar | Klasse |
|---|---|---|---|---|---|---|
| F-68 | HIGH | Beginnt eine Freigabesperre, solange eine Sollversion einer eingetragenen Ressource nicht verifiziert ist, meldet `ReleaseCheck` `WITHDRAWN`, und die enthaltenen Entzüge gelten als angehalten. Eine Ausnahme für die Sicherheitsmaßnahme fehlt; ihre Ressource bleibt bis zur Verifikation eingetragen. Szenario: Eine Person beendet wegen eines überbreiten Zugangs alle Zugänge der Ressource; vor dem Schreibaufruf startet PAM neu und setzt für jede `ACTIVE` Bindung `TARGET_ENVIRONMENT_STALE`. Der Auftrag endet als `DISCARDED`, und alle Zugänge bestehen trotz der ausdrücklichen Maßnahme weiter, bis erneut jemand handelt. | `LH-FA-10`, `LH-FA-11` | `spec/specification.md` · „Darin enthaltene Entzüge gelten als angehalten“ | nein | Sperre verhindert Einschränkung |
| F-69 | MEDIUM | Nach der Meldung läuft ein laufender Auftrag zu Ende; nur `QUARANTINED` gilt als beendet, also auch ein noch nicht gesendeter Auftrag in `PENDING` oder `RETRYABLE` als laufend. Szenario: Y wird im Ziel notfallmäßig entfernt und die Abweichung gemeldet; der Auftrag für `{X, Y, M}` wartet noch auf seinen nächsten Versuch, schreibt danach und stellt Y wieder her, obwohl PAM die Abweichung kennt und niemand entschieden hat. Die Grenze nennt den Fall, das Lastenheft nimmt ihn nicht aus; unter einer Freigabesperre beendet derselbe Text solche Aufträge. | `LH-FA-14`, `LH-FA-12` | `spec/specification.md` · „Ein laufender Auftrag läuft zu Ende“ | nein | Bekannte Abweichung ohne Entscheidung überschrieben |
| F-70 | MEDIUM | Ein Auftrag in `QUARANTINED` wird vor der Entscheidung nicht wiederaufgenommen, auch nicht der einer Sicherheitsmaßnahme; Schritt 6 verlangt nach erneuter Freigabe dagegen `RESUME` für alle Entzüge. Szenario: Die Bindung ist wegen eines Versionswechsels gesperrt, eine Person beendet alle Zugänge der Ressource, der Auftrag endet in `QUARANTINED`. Nach der erneuten Freigabe bleibt er dort liegen; eine Entscheidung steht nicht mehr an, weil alle Grants beendet sind, und die Zugänge bestehen im Ziel fort. | `LH-FA-10` | `spec/specification.md` · „wird vor der Entscheidung nicht wiederaufgenommen“ | nein | Entzug ohne Wiederaufnahme |
| F-71 | LOW | Endet der Eintrag ohne Entscheidung, holt PAM nur angehaltene Entzüge nach. Eine genehmigte Erweiterung, deren Auftrag eine Freigabesperre in dieser Zeit mit `WITHDRAWN` beendet hat, wird nicht neu aufgezeichnet, wenn die Sperre vor dem Eintrag endet; der Grant bleibt gültig, aber nie bereitgestellt. | `LH-FA-11` | `spec/specification.md` · „PAM holt angehaltene Entzüge dann sofort nach“ | nein | Ausgang eines Zustands nicht genannt |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/` · `ReleaseCheck` bei Ablauf eines Grants an einer eingetragenen Ressource | geprüft, ohne Befund |
| `spec/` · Aufbau nach dem Start gegen `open-iam:SPEC-676` Nr. 1 a) | geprüft, ohne Befund |
| `spec/` · Ende der letzten Freigabesperre bei offener Abweichung | geprüft; Befund nur F-71 |
| `spec/` · `BINDING_REVALIDATION` und Prüfung der Grants nach Schritt 6 | geprüft; Befund nur F-70 |
| `spec/` · Ablösung: nicht ausführbare Entzüge gehen in „Rest ausweisen“ ein | geprüft, ohne Befund |
| `spec/` · `SPEC-028` und §6, vierter offener Punkt | geprüft, zutreffend |

## Summary

Gezählt sind die neuen Findings F-68 bis F-71.

| Kategorie | Anzahl |
|---|---|
| HIGH | 1 |
| MEDIUM | 2 |
| LOW | 1 |
| INFO | 0 |

F-63 bis F-67 sind behoben, F-60 und F-61 bleiben es.

**Finding-Klassen dieses Laufs:** Sperre verhindert Einschränkung (nach F-38, F-53 erneut) · Bekannte Abweichung ohne
Entscheidung überschrieben · Entzug ohne Wiederaufnahme · Ausgang eines Zustands nicht genannt (nach F-65 erneut)

## Verdikt

**Merge-blockierend:** ja, wegen F-68, dazu F-69 und F-70. Die neue Grundregel selbst entspricht `LH-FA-10`, `LH-FA-11`
und `LH-FA-14`. F-68 und F-70 entstehen, weil die Regeln für wartende Entzüge auch die Sicherheitsmaßnahme erfassen, die
gerade nicht warten soll.

**Übergabe:** Findings an den Implementer des Entwurfs. Die Klasse „Sperre verhindert Einschränkung“ ist zum dritten Mal
aufgetreten und gehört damit in die Pflege des Skills. Die DoD prüft dieser Report nicht.
