# Review-Report: Übernahme und Abgleich mit open-iam ea94b71be, Abschlussprüfung — 2026-12-23

**Review-Art:** Plan — Prüfung der Korrekturen zu F-239 bis F-250; geprüft ist der Unterschied zur Nachprüfung und was
er berührt.

**Gegenstand** (uncommittet, Basis `9a51777`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `3e8ed9b9e99669996246683bdd98f205d01a3480818e7d3f5476905528c911d9` |

Die Vorfassung trägt die SHA-256 aus dem Report `2026-12-23-uebernahme-und-abgleich-ea94b71be-nachpruefung`. Die
Architektur ist seitdem unverändert.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`: `LH-FA-10`,
  `LH-FA-12`, `LH-FA-13`, `LH-FA-17`
- Externer Vertrag open-iam `ea94b71be`: `open-iam:SPEC-119` Nr. 3, `open-iam:SPEC-674` Nr. 3, `open-iam:SPEC-675`
  Nr. 2 c), 4 und 5, `open-iam:SPEC-676` Nr. 3, `open-iam:SPEC-677` Nr. 1 bis 7, `open-iam:SPEC-680`. Spätere Stände
  von open-iam sind laut Auftrag kein Maßstab.
- Feste Entscheidungen des Auftraggebers wie im ersten Report.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-239 | behoben | Die Entscheidung wird zuerst gespeichert, verworfen wird erst in `QUARANTINED`, auch nach einem Neustart; `RESUME` ruht. Folgen: F-251, F-252, F-255 |
| F-240 | behoben | Höchstens ein Auftrag je Art zur Sollversion des Antrags; Erfolg erst, wenn alle verifiziert sind. Folge: F-253 |
| F-241 | behoben | Ein Antrag in `EXECUTING` ist nach dem Restore hinfällig; `OrderStore` und `ReleaseCheck` verlangen die `restoreId` |
| F-242 | behoben | Exposition bis zur neuen Übernahme oder zur Feststellung im Ziel, auch ohne Bedarf |
| F-243 | behoben | Eindeutige Abweisung ohne Auftrag ergibt `STALE`; `previousFoundElsewhere` ist Voraussetzung und wird vor jedem Aufruf geprüft |
| F-244 | im Kern behoben | Ende bei überholter Sollversion und Zuständigkeit sind genannt; die ältere Regel schließt das Verwerfen aber noch aus: F-254 |
| F-245 | behoben | PAM bildet die Angabe aus eigenen Aufzeichnungen und nimmt bei Lücken keinen Antrag an |
| F-246 | behoben | Beide Berechtigungen sind genannt und werden vorher geprüft |
| F-247 | behoben | Nr. 2 der Übernahme nimmt ihr Verwerfen von der Entscheidung aus; die Entzüge laufen weiter |
| F-248 | behoben | „in der Regel fremd“ |
| F-249 | behoben | Kein `RELEASED`, solange ein Freigabeantrag der Bindung in `EXECUTING` steht |
| F-250 | behoben | `ReleaseCheck` prüft die Berechtigung beider Personen |

Der Rest von F-229 ist mit F-242 erledigt, der von F-232 mit F-247.

## Findings — MEDIUM

### F-251 — MEDIUM

- **Befund:** Zum Auftrag, den `KEEP` auslöst, sagt der Text: „Gelingt er, ist der Entzug bestätigt“. Das stimmt nur
  beim Wegfall eines Grundbedarfs. Nach `KEEP` trägt der Auftrag allein Mitglieder und Werte; die Ressource selbst
  bleibt stehen. `KEEP` verwendet PAM gerade dort, wo schon ihre Anwesenheit Zugang gibt.
- **Wortlaut der Quelle:** `open-iam:SPEC-675` Nr. 2 c) (5): „was unabhängig von der Behandlung noch zu entfernen ist,
  erhält einen Auftrag, was allein ihretwegen zu entfernen war, ist es nicht mehr“ und „Die Ressource wird danach wie
  bei `RETAIN` behandelt“.
- **Szenario:** Ein Konto mit `REMOVE` lässt sich nicht löschen, eine Mitgliedschaft ist noch zu entfernen. Die Person
  verwirft. PAM erklärt `KEEP`, der neue Auftrag entfernt die Mitgliedschaft und ist `VERIFIED`. PAM bestätigt den
  Entzug und beendet die Exposition. Das Konto ist weiter aktiv, die Anmeldung gelingt, und niemand verfolgt es mehr.
  Das widerspricht auch „Letzter Bedarf“: Entzogen ist erst, wenn Fehlen oder Deaktivierung nachgelesen ist.
- **Quelle:** `LH-FA-10`
- **Pfad:** `spec/specification.md` · „der erst noch läuft. Gelingt er, ist der Entzug“ (Z. 370)
- **Vorschlag:** „Gelingt er, ist bestätigt, was er entfernt hat; nach `KEEP` bleibt die Ressource selbst verbleibende
  Exposition.“ Der Satz geht auf die knappe Formulierung im Vorschlag zu F-239 zurück.
- **Verifizierbar:** nein · **Klasse:** Entzug zu früh bestätigt

### F-252 — MEDIUM

- **Befund:** Die gespeicherte Entscheidung wirkt jetzt über längere Zeit auf „jeden Auftrag der Ressource, der noch
  einen Entzug trägt“, und `RESUME` ruht. Sie endet mit einem neuen Bedarf oder durch eine Person, nicht mit einer neuen
  Schutzmaßnahme. Zu Beginn nennt der Text Bedarf und Schutzmaßnahme ausdrücklich getrennt.
- **Wortlaut der Quelle:** `open-iam:SPEC-677` Nr. 5: „Was eine lebende Schutzmaßnahme entzieht, gibt `DISCARD` nie auf
  […] Bleibt ein solcher Entzug nach der Entscheidung ohne offenen Auftrag, ist die Schutzmaßnahme
  `PROTECTIVE_MEASURE_BLOCKED`“.
- **Szenario:** Eine Person verwirft den nicht ausführbaren Löschauftrag eines Kontos. Eine Woche später wird dasselbe
  Konto als Schutzmaßnahme gesperrt. Das Ziel ist kurz gestört, der Sperrauftrag endet in `QUARANTINED`. PAM verwirft
  ihn aufgrund der alten Entscheidung oder nimmt ihn jedenfalls nicht wieder auf. Die Sperre bleibt aus, obwohl das Ziel
  wieder erreichbar ist.
- **Quelle:** `LH-FA-10`
- **Pfad:** `spec/specification.md` · „Entscheidung endet, sobald ein neuer Bedarf die Ressource verlangt“ (Z. 373)
- **Vorschlag:** „Die Entscheidung endet, sobald ein neuer Bedarf die Ressource verlangt, eine Schutzmaßnahme sie
  betrifft oder …“, und PAM prüft das vor jedem aufgeschobenen `DISCARD`.
- **Verifizierbar:** nein · **Klasse:** Entscheidung wirkt über ihren Anlass hinaus

### F-253 — MEDIUM

- **Befund:** Eine Übernahme kann jetzt zwei Aufträge haben. Wird der einschränkende verworfen, ist der Antrag `FAILED`.
  Der erweiternde besteht aber schon, und die Bedingungen für `ReleaseCheck` nennen den Zustand des Antrags nicht. Dass
  der `OrderStore` keinen weiteren annimmt, hilft bei einem schon angenommenen nicht.
- **Wortlaut der Quelle:** `open-iam:SPEC-677` Nr. 1: „Ein erweiternder oder neutraler Auftrag derselben Ressource und
  `desiredVersion` beginnt keinen Schreibaufruf, solange der einschränkende nicht `VERIFIED` oder `DISCARDED` ist.“
- **Szenario:** Die Übernahme entfernt Gruppe X und fügt Y hinzu. Das Ziel weist das Entfernen dauerhaft ab, und eine
  Person verwirft den Auftrag. Genau dadurch wird der erweiternde frei. Sollversion, Revisionsstand, `restoreId` und
  Berechtigungen stimmen, `ReleaseCheck` antwortet `RELEASED`, und das Konto erhält Y zusätzlich zu X, obwohl die
  Übernahme als gescheitert gilt.
- **Quelle:** `LH-FA-12`, `LH-FA-13`
- **Pfad:** `spec/specification.md` · „er zu diesem Antrag keinen weiteren an. `ReleaseCheck` antwortet“ (Z. 440)
- **Vorschlag:** `ReleaseCheck` verlangt zusätzlich, dass der Antrag in `EXECUTING` steht und keiner seiner Aufträge
  verworfen ist; sonst `WITHDRAWN`.
- **Verifizierbar:** nein · **Klasse:** Prüfung vor der Wirkung unvollständig

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-254 | LOW | Nr. 5 erlaubt einer Person, den Übernahmeauftrag in `QUARANTINED` zu verwerfen. „Wiederaufnahme von Entzügen“ lässt das Verwerfen bei lebendem Bedarf nicht zu, und „die einzige Ausnahme“ ist dort Nr. 2. Fall: Das Entfernen eines Mitglieds scheitert, ein Bedarf lebt. Nach der einen Regel lehnt PAM das Verwerfen ab, und der Antrag bleibt in `EXECUTING`. Ebenso verlangt „gleich aus welchem Grund“ die Wiederaufnahme, die Nr. 5 verbietet. | `LH-QA-04` | `spec/specification.md` · „Schutzmaßnahme die Ressource mehr betrifft; die einzige Ausnahme nennt“ (Z. 364); „setzt ihn mit“ (Z. 452) | „die Ausnahmen nennt …, Nr. 2 und Nr. 5“, und bei der Wiederaufnahme Übernahmeaufträge ausnehmen | Zwei Regeln widersprechen sich |
| F-255 | LOW | Das aufgeschobene Verwerfen läuft „unter derselben Identität“, die Berechtigung prüft PAM aber nur vorher. Fall: Die Person verlässt das Unternehmen, bevor der neue Auftrag in `QUARANTINED` steht. Die BLF weist `DISCARD` ab, `RESUME` ruht weiter, und die Stilllegung bleibt `BINDING_IN_USE`, ohne dass jemand davon erfährt. | `open-iam:SPEC-677` Nr. 5 | `spec/specification.md` · „bestätigt; sonst verwirft PAM ihn, sobald er in“ (Z. 371) | Ist die Person nicht mehr berechtigt, endet die Entscheidung, und PAM legt den Auftrag einer anderen berechtigten Person vor | Folge fehlt |

## Findings — INFO

Keine.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Reihenfolge Entscheidung, `KEEP` oder Wegfall des Grundbedarfs, `DISCARD` | geprüft, ohne Befund außer F-251, F-252 und F-255 |
| Höchstens ein Auftrag je Art gegen `open-iam:SPEC-677` Nr. 1 f) und 7 b) | geprüft, ohne Befund außer F-253; auch ein erst im Vorab-Abgleich entstehender Auftrag ist gedeckt |
| `ADOPTED`, `FAILED` und `STALE` in LH-FA-18.a und `SPEC-037` | geprüft, ohne Befund; ein verspäteter Aufruf legt nach `STALE` keinen Auftrag an |
| Restore: Regel in `SPEC-037` gegen `SPEC-034` und „Restore“ Nr. 3 | geprüft, ohne Befund |
| `owedRemovals` und `pendingTreatment` aus eigenen Aufzeichnungen | geprüft, ohne Befund; der `OrderStore` und die Bedarfe liegen bei PAM |
| `spec/architecture.md` gegen die Korrekturen | geprüft, ohne Befund |
| Zwei Personen je Übernahme | geprüft, ohne Befund |

**Nicht geprüft:** Änderungen von open-iam nach `ea94b71be`; alles, was die beiden früheren Reports als nicht geprüft
nennen; die DoD.

**Sensor:** `make gates` grün; `d-check` ohne Befund.

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 3 |
| LOW | 2 |
| INFO | 0 |

**Finding-Klassen dieses Laufs:** Zwei Regeln widersprechen sich (F-254, nach F-232 und F-247 zum dritten Mal) ·
Prüfung vor der Wirkung unvollständig (F-253, nach F-226 und F-250 zum dritten Mal) · übrige je einmal

## Verdikt

**Merge-blockierend:** ja, wegen F-251 bis F-253. Alle drei sind Folgen der letzten Korrekturen und mit je einem Satz zu
beheben; eine neue Entscheidung ist nicht nötig. Von F-239 bis F-250 ist nur zu F-244 ein Widerspruch übrig (F-254).

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
