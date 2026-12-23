# Review-Report: freigabeantrag — 2026-12-23

**Review-Art:** Plan — Prüfung des Freigabeantrags, der die Regel „Zweite Person“ ersetzt, gegen Lastenheft,
Entscheidungen und externen Vertrag.

**Gegenstand** (uncommittet, Basis `8d38813`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `f9cb19a1b1b9faccc706abbdbcaf6bfcc73f2ba4c78941f0927be85b353532e4` |
| `spec/architecture.md` | `75f4ca94be4f5f79f699320f6ad4342181c7b31758b75dca159cb5290c0e22da` |

Die Vorfassung der Spezifikation trägt die SHA-256 aus dem Report `2026-12-23-zweite-person-zweitpruefung`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`: `LH-FA-03`,
  `LH-FA-10`, `LH-FA-18`, `LH-QA-02`
- Externer Vertrag open-iam `1ef8d8a37`: `open-iam:SPEC-675` Nr. 3, 5 und 7, `open-iam:SPEC-677` Nr. 2 a)
- `AGENTS.md` (Hard Rules)
- Entscheidung des Auftraggebers aus dem Prüfauftrag: Eine Person stellt den Antrag und verantwortet den ganzen Inhalt,
  eine andere gibt genau ihn frei, auch wenn sie Teile davon eingebracht hat. Das ersetzt die frühere Entscheidung zum
  Autor einer Fassung. Restore, `RESET_VALUE` und `RECREATE` haben eine eigene Abgrenzung.
- Neue Findings nur, soweit sie durch diese Diffs entstanden sind oder die Diffs ihr Ziel verfehlen. Das Feld
  `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-145 | behoben | Ausgeschlossen ist nur, wer den Antrag gestellt hat; frühere Vorlagen zählen nicht |
| F-146 | behoben | Ein Nachweis zählt nur, wenn er in `approvedEvidence` steht |
| F-147 | behoben | Verglichen wird der ganze Inhalt mit dem letzten freigegebenen Stand der Bindung; ein eigener Stand je Entwurf entfällt |
| F-148 | behoben | Antrag und Anzeige gelten je Bindung; `ownVersion` entfällt |
| F-149 | teilweise behoben | `ApprovalContent` legt den Inhalt fest, und `resolutions` nennt auch die Behebung einer Adaptersperre. Bei einer Nachfolge fehlt die Behebung an der Vorgängerin, siehe F-158 |
| F-150 | behoben | Der Antrag nennt Zielinstanz und `endpoint` |
| F-151 | behoben | `evidenceId` |
| F-152 | behoben | Der Vergleich von Referenzen entfällt; es zählen `secretRevision` und `accessId` |
| F-153 | behoben | Ohne freigegebenen Stand zeigt PAM den ganzen Inhalt |
| F-154 | behoben | „Person“ ist bestimmt, auch bei mehreren Principals, Vertretung und technischer Identität. Folge: F-162 |
| F-155 | behoben | Eine neue oder geänderte Zuordnung erscheint mit unbekannter Person, auch bei der ersten Freigabe |
| F-156 | behoben | Die Ausnahme für Entzüge steht bei der Regel |

## Neue Findings — HIGH

### F-157 — HIGH

- **Befund:** Das Stellen eines Antrags der Art `APPROVAL` legt die Bindung in der BLF erneut vor. `proposeBinding`
  setzt sie dort auf `PROPOSED`; in diesem Zustand schreibt die BLF nicht, auch keine Entzüge (`open-iam:SPEC-675`
  Nr. 5 a), `open-iam:SPEC-677` Nr. 2 a)). Für eine Bindung, die bis dahin `ACTIVE` war, nennt der Text diese Folge
  nicht, und für einen abgelehnten, zurückgezogenen oder hinfälligen Antrag nennt er keinen Rückweg.
- **Szenario:** Eine Bindung mit BLF-Anteil ist `ACTIVE`; vorgelegt hatte sie B. A stellt einen Antrag, um
  `removeSurplus` zu ändern. Ab diesem Moment stehen alle Entzüge der Bindung, ohne dass eine zweite Person beteiligt
  war. B lehnt ab. Der Antrag ist beendet, die Bindung bleibt in der BLF aber `PROPOSED`. Ein in dieser Zeit entzogener
  Administrator behält seinen Zugang, bis zwei Personen einen weiteren Antrag mit bestandener Eignungsprüfung
  durchbringen.
- **Widerspruch:** `SPEC-006` sagt, bis zur Freigabe stünden neue Werte „allein im Antrag“. Die Regel sagt, Entzüge
  bräuchten keinen Antrag.
- **Quelle:** `LH-FA-10`, `LH-FA-18`; `open-iam:SPEC-675` Nr. 5
- **Pfad:** `spec/specification.md` · „Mit BLF-Anteil legt PAM die Bindung beim Stellen unter der Identität“
- **Klasse:** Schutz hält Einschränkung auf

## Neue Findings — MEDIUM

### F-158 — MEDIUM

- **Befund:** `resolutions` nennt Behebungen an der Bindung, ihrem Adapter und ihrer Adapterinstanz. Bei einer Nachfolge
  ist das die neue Bindung. Eine Behebung an der gesperrten Vorgängerin nennt der Antrag nicht, obwohl die Freigabe
  auch deren Sperre aufhebt (`open-iam:SPEC-675` Nr. 7 b)).
- **Szenario:** C sperrt Bindung X wegen Missbrauchs. A hält eine unzutreffende Behebung in `blockReason` von X fest und
  stellt den Antrag für die Nachfolgerin Y. B sieht den ganzen Inhalt von Y, aber keinen Hinweis auf Sperre und Behebung
  von X. B hat die Berechtigung für `BINDING_REOPEN` und gibt frei. Bestehende Zugriffe und offene Aufträge von X laufen
  unter Y weiter, und die Behebung hat allein A getragen.
- **Quelle:** `LH-FA-03`, `LH-FA-18`; Rest von F-149
- **Pfad:** `spec/specification.md` · „`resolutions` nennt jede Behebung einer Sperre der Bindung“
- **Klasse:** Vier-Augen-Prinzip umgehbar

## Neue Findings — LOW

| ID | Kategorie | Befund | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-159 | LOW | PAM legt beim Stellen nur dann erneut vor, wenn die BLF eine andere Person führt. Nötig ist es auch bei derselben Person, wenn die BLF-Bindung `ACTIVE` ist, die Version des Connectors seit der Vorlage gewechselt hat oder sich bei einer Nachfolge der Revisionsstand der Vorgängerin geändert hat. `approveBinding` scheitert dann, bis jemand nach Schritt 4 neu vorlegt. | `open-iam:SPEC-675` Nr. 5 b), Nr. 7 b) | `spec/specification.md` · „wenn die BLF eine andere Person als vorlegende führt“ | Ablauf passt nicht zum externen Vertrag |
| F-160 | LOW | Welche Fassung ein Antrag `APPROVAL` mit BLF-Anteil in `configDigest` nennt, ist nur für `CONFIRMATION` bestimmt. Nennt er einen neueren Entwurf, werden dessen Nachweise übernommen, die Fassung aber nicht; danach zählt kein Nachweis. Offen ist auch, dass die erste Freigabe die Fassung festlegt. | `LH-FA-18` | `spec/specification.md` · „mit BLF-Anteil bleibt die freigegebene Fassung der Konfiguration“ | Regel erfasst Vorgang nicht eindeutig |
| F-161 | LOW | Ein Entzug, dem nach einer Änderung im Ziel der passende Nachweis fehlt, wartet jetzt auf einen freigegebenen Antrag. Die Regel sagt ohne Ausnahme, Entzüge bräuchten keinen. | `LH-FA-10` | `spec/specification.md` · „Sperren und Entzüge brauchen keinen Antrag“ | Aussage und Verfahren weichen ab |
| F-162 | LOW | Wer vertritt, zählt auch als die vertretene Person. `requestedBy` und `decidedBy` halten aber nur einen `PrincipalRef`; die vertretene Person ist bei der Entscheidung nicht mehr bestimmbar. Woher PAM die Person zu einem Principal kennt, steht ebenfalls nicht da. | `LH-FA-03`, `LH-QA-02` | `spec/specification.md` · „requestedBy: PrincipalRef, requestedAt: Instant“ | Regel nicht umsetzbar |
| F-163 | LOW | Zwei Lagen eines offenen Antrags sind offen: welchen Zustand er erhält, wenn ein neuer ihn ersetzt, und ob er freigebbar bleibt, wenn die antragstellende Person ihre Berechtigung verloren hat. | `LH-FA-03` | `spec/specification.md` · „ist höchstens ein Antrag offen; ein neuer ersetzt ihn“ | Regel erfasst Vorgang nicht eindeutig |
| F-164 | LOW | `CONFIRMATION` übernimmt Umgebung, Zugangsdaten und Artefakt auch dann, wenn `endsHolds` die zugehörige Sperre nicht nennt. Die Sperre besteht fort, der nächste Antrag zeigt ihren Anlass aber nicht mehr als Unterschied. | `LH-FA-18` | `spec/specification.md` · „Umgebung, Zugangsdaten, Artefakt und Nachweise“ | Regel erfasst Vorgang nicht eindeutig |
| F-165 | LOW | Die Sequenz zeigt die Unterschiede erst nach dem Stellen und nur einmal; die Spezifikation verlangt sie vor dem Stellen und für beide Personen. Die erneute Vorlage in der BLF beim Stellen fehlt. | `LH-FA-18` | `spec/architecture.md` · „Unterschiede zum letzten freigegebenen Stand“ | Sicht und Spezifikation weichen ab |

## Durchgespielte Szenarien

| Szenario | Ergebnis |
|---|---|
| Aktualisierung zum dritten Mal, jede Person hat schon vorgelegt | Ausgang vorhanden; eine Person stellt, eine andere gibt frei |
| Eigener Nachweis kurz vor Ablauf des alten | geschlossen; er zählt erst nach der Freigabe |
| Nachweis, Entwurf oder Zugangsdaten nach dem Stellen geändert | nicht genannte Inhalte wirken nicht; genannte machen den Antrag hinfällig |
| Dieselbe Sperre entsteht nach dem Stellen erneut | geschlossen; ihr geänderter Anlass oder die neue Sperre macht den Antrag hinfällig |
| Zwei Personen, eine vertritt die andere | Ausgang vorhanden; beide handeln als sie selbst |
| Antwort auf `approveBinding` unbekannt | geschlossen; PAM liest den Stand über `binding` |
| Gesperrte Bindung oder Versionssperre, erneute Vorlage durch eine dritte Person | trägt; die BLF erhält ihre Sperrgründe, und Entzüge standen schon vorher |
| Antrag für eine laufende Bindung mit BLF-Anteil | offen (F-157) |
| Nachfolge einer gesperrten Bindung | offen (F-158) |
| Abbruch einer Ablösung | trägt; `CONFIRMATION` kann `BINDING_RETIRING` nennen |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Reste von „zweite Person“, `Contribution`, `ownVersion`, `proposedBy` und `approvedBy` der Bindung | geprüft, ohne Befund |
| `SPEC-035` und `FOUR_EYES_VIOLATION` gegen den Fließtext | geprüft, ohne Befund |
| Freigabeantrag gegen `LH-FA-03`, Selbstgenehmigung und Vertretung | geprüft; Befunde nur F-162 und F-163 |
| Abgrenzung für Restore, `RESET_VALUE` und `RECREATE` | geprüft, ohne Befund |
| `spec/architecture.md` · Hard Rule 3.4 im geänderten Teil | geprüft, ohne Befund |

## Summary

Gezählt sind die neuen Findings F-157 bis F-165.

| Kategorie | Anzahl |
|---|---|
| HIGH | 1 |
| MEDIUM | 1 |
| LOW | 7 |
| INFO | 0 |

Von F-145 bis F-156 sind elf behoben, F-149 teilweise.

**Finding-Klassen dieses Laufs:** Schutz hält Einschränkung auf · Vier-Augen-Prinzip umgehbar · Regel erfasst Vorgang
nicht eindeutig · Ablauf passt nicht zum externen Vertrag · Aussage und Verfahren weichen ab · Regel nicht umsetzbar ·
Sicht und Spezifikation weichen ab

## Verdikt

**Merge-blockierend:** ja, für `spec/specification.md` wegen F-157 und F-158. `spec/architecture.md` trägt nur F-165
(LOW). Der Freigabeantrag selbst trägt: Er löst die Umgehungen und Ausschlüsse der vorigen Regel. F-157 liegt an der
Verbindung zur BLF, F-158 an einer fehlenden Angabe im Antrag.

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
