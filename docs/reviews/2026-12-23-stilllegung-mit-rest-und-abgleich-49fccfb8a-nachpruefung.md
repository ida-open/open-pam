# Review-Report: Stilllegung mit Rest und Abgleich mit open-iam 49fccfb8a, Nachprüfung — 2026-12-23

**Review-Art:** Plan — Prüfung der Korrekturen zu F-334 bis F-349 und der dafür neuen und geänderten Sätze.

**Gegenstand** (uncommittet, Zweig `blf-abgleich-49fccfb8a`, Basis `a49abe4`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `4e6d798c9512479c8fbe7e5a3c2966175c558caf564a073f97e84ae9eb115e0d` |
| `spec/architecture.md` | `991ef3364416853eeac1559260a928b152c48342ba862c967a7a54a6879e4af3` |

Vorfassung ist die aus dem Report `2026-12-23-stilllegung-mit-rest-und-abgleich-49fccfb8a`. Die Architektur ist seither
unverändert.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Externer Vertrag open-iam `49fccfb8a`: `open-iam:SPEC-675` Nr. 5 d), Nr. 7 e) und f), `open-iam:SPEC-677` Nr. 1 f),
  Nr. 2 a), Nr. 3 und Nr. 7, `open-iam:SPEC-678` Nr. 1, `open-iam:SPEC-679` Nr. 2 und 4
- Entscheidungen des Auftraggebers zu F-337 (eine nicht begünstigte Person beginnt und darf auch bestätigen; ein Abbruch
  stellt die Schutzmaßnahmen wieder her) und F-338 (ohne BLF-Anteil zwei Personen; nach verworfenen Entzügen eine)
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-334 | teilweise | Für Aufrufe der BLF behoben, auch nach der Stilllegung über `areaHeld`. Für Vorgänge des Wegs `PAM` nicht: F-350 |
| F-335 | behoben | Nr. 1 liest vor der Sperre, der Abbruch ist beschrieben, „Nach dem Aufheben“ ist eingeschränkt. Folgepunkt: F-351 |
| F-336 | behoben | Die Voraussetzung folgt dem Vertrag, die Verweise und der Ausschluss von `RESUME` stehen da. Folgepunkte: F-351, F-353, F-354 |
| F-337 | behoben | Entscheidung umgesetzt; Reste: F-352, F-356 |
| F-338 | behoben | Beide Teile der Entscheidung umgesetzt. Rest an zwei älteren Stellen: F-358 |
| F-339 | behoben | `SPEC-041` und `SPEC-039` rufen unter der Identität der anderen Person auf |
| F-340 | behoben | Die Prüfung je Eintrag deckt die Zwischenstände, auch bei `LAST` und `ALWAYS`. Rest: F-357 |
| F-341 | teilweise | Der Bereich bleibt in PAM belegt; das Ende ist nicht in jedem Fall erreichbar: F-350 |
| F-342 | behoben | `unboundedCalls` vorher, `areaUntil` nachher; der Fall ohne Frist steht da |
| F-343 | behoben | Abweichungen stehen im Rest und enden nach Nr. 5 |
| F-344 | behoben | Der Ausgang folgt dem Audit der BLF |
| F-345 | behoben | Aufgenommen. Folgepunkt: F-355 |
| F-346 | behoben | Schritt 6 verweist, Nr. 6 nennt die Ausnahme. Die Abweisung einer Nachfolgerin, die dort eine Klasse hinzunimmt, zeigt die BLF ohnehin |
| F-347 | behoben | Die Ausnahme hängt an `adoption` |
| F-348 | behoben | Code und Wechsel des eigenen Werts stehen in `SPEC-041` |
| F-349 | behoben | Kein Inhalt verloren; zwei Fürwörter haben ihren Bezug verloren: F-359 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-350 | MEDIUM | Die Regel zum ungeklärten Aufruf passt nicht für Vorgänge des Wegs `PAM`. **Zu früh:** Nach der Stilllegung gilt sie, bis `areaHeld` falsch ist. Die BLF kennt diese Vorgänge nicht und nennt den Bereich sofort frei; zwei Personen beenden die Exposition, danach wirkt die alte Rotation. **Nie:** Nach einer Nachfolge ordnet PAM einen ungeklärten Vorgang der neuen Bindung zu, bis er „nach Fehlen im Ziel feststellen“ geklärt ist. Genau diese Feststellung zählt jetzt nicht, solange er ungeklärt ist, und `lateEffectsExcluded` gibt es nur bei einer Stilllegung mit Rest. **Ebenso nie:** Eine Bindung mit BLF-Anteil ist stillgelegt, nur ein Vorgang des Wegs `PAM` ist noch offen. PAM hält den Bereich belegt; `abandonBinding` ist aber `BINDING_NOT_ACTIVE`, weil er in der BLF frei ist. Eine Bestätigung ohne Aufruf lässt `SPEC-041` nur ohne BLF-Anteil zu. Heute tritt keiner der Fälle ein, weil die Verträge dieses Wegs fehlen. | `LH-FA-10`; `open-iam:SPEC-675` Nr. 7 f) (2) und (5) | `spec/specification.md` · „Feststellung, denn er kann den Zugang noch herstellen“ (Z. 441) und „Bestätigung mit `lateEffectsExcluded` gilt dort allein in PAM, ohne Aufruf.“ (Z. 1610) | Für Vorgänge des Wegs `PAM` eine eigene Bedingung: Eine Feststellung zählt erst, wenn der Vorgang geklärt ist oder zwei nicht begünstigte Personen festgestellt haben, dass er nicht mehr wirken kann. Das gilt auch nach einer Nachfolge. Ist der Bereich in der BLF schon frei, hält PAM diese Feststellung ohne Aufruf fest, mit und ohne BLF-Anteil | Vorgang außerhalb der BLF übersehen |
| F-351 | MEDIUM | Bei arbeitendem Adapter führt der Ablauf in eine Blockade. Nr. 1 verlangt nur, dass kein **vorhandener** Entzug ausführbar ist. Nr. 2 sperrt und beendet danach alle Grants. Fall: Eine Ressource hängt an einem Aufruf ohne Frist, zwanzig andere haben laufende Grants. Nr. 1 ist erfüllt. Nach Nr. 2 entstehen zwanzig neue Entzüge, die der Adapter ausführen könnte, aber die eigene Sperre hält sie an. `abandonBinding` ist deshalb `BINDING_IN_USE`, und alle zwanzig Zugänge bestehen weiter, bis der Rückweg freigegeben ist. Ist der Adapter nicht brauchbar, tritt das nicht ein. | `LH-FA-10`; `open-iam:SPEC-675` Nr. 7 f) (2); `open-iam:SPEC-677` Nr. 2 a) 2. | `spec/specification.md` · „bevor es etwas ändert, und beginnt nur, wenn kein“ (Z. 947) | Ergänzen: Arbeitet der Adapter, endet zuerst jeder Bedarf nach „Neuaufbau“, Schritte 1 und 2, ohne Sperre; PAM sperrt erst, wenn danach kein Entzug mehr ausführbar ist. Nur bei nicht brauchbarem Adapter bleibt es bei der Reihenfolge aus Nr. 2 | Prüfung vor der eigenen Wirkung |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-352 | LOW | Wer beginnt, darf „am Rest“ nicht begünstigt sein. Zu diesem Zeitpunkt umfasst der Rest nur, was schon offen ist. Fall: Eine Person hat einen gültigen Grant an einer anderen Ressource der Bindung. Sie beginnt; ihr Grant endet, sein Entzug bleibt aus, und ihr Zugang besteht. Bestätigen darf sie danach nicht mehr. | Entscheidung zu F-337 | `spec/specification.md` · „**Sperren und Bedarf beenden.** Eine Person mit den Berechtigungen“ (Z. 951) | „die an keiner Ressource und keinem Vorgang der Bindung begünstigt ist“ | Prüfmenge zu klein |
| F-353 | LOW | „nicht erzeugbar“ steht unter den Gründen, aus denen kein Entzug mehr ausführbar ist. Nach dem Vertrag macht bei der Zulassung allein `DENIED` den Adapter unbrauchbar; ein gescheitertes Erzeugen folgt derselben Prüfung mit der Antwort `ADMITTED`. `abandonBinding` kann dann `BINDING_IN_USE` sein. Der erste Report hatte diesen Fall selbst so vorgeschlagen. | `open-iam:SPEC-675` Nr. 7 f) (2); `open-iam:SPEC-678` Nr. 1 | `spec/specification.md` · „freigegeben, nicht eingebunden oder nicht erzeugbar ist“ (Z. 942) | „nicht erzeugbar“ streichen und sagen: Einen solchen Adapter sperrt der Betreiber vorher in der Adapterquelle oder bindet ihn nicht mehr ein. Bei open-iam nachfragen | Grund vom Vertrag nicht gedeckt |
| F-354 | LOW | „wenn keine Nachfolge zulässig“ ist bei arbeitendem Adapter unklar. Fall: Der Betreiber will eine Bindung ersatzlos aufgeben, ein Aufruf ohne Frist hindert `retireBinding`. Eine Nachfolge auf denselben Adapter wäre formal zulässig, nähme den Aufruf aber nur mit. Nach dem Wortlaut ist die Stilllegung dann ausgeschlossen. Der Vertrag stellt diese Bedingung nicht. | `open-iam:SPEC-675` Nr. 7 f) (2) | `spec/specification.md` · „**Mit Rest stilllegen:** Eine Bindung mit BLF-Anteil lässt sich auch mit offenen Aufträgen“ (Z. 939) | Ergänzen: „oder eine Nachfolge das Hindernis nicht beseitigt oder die Bindung ersatzlos enden soll“ | Bedingung strenger als nötig |
| F-355 | LOW | Nach einem Restore sperrt PAM eine Bindung, deren Stilllegung verloren ging. Fall: Der Adapter ist inzwischen wieder zugelassen. Die alten Entzüge könnten jetzt laufen, doch die Sperre hält sie an, und „Mit Rest stilllegen“ beginnt nicht, weil sie ausführbar wären. Es bleibt der Rückweg. Auch fehlt, unter wessen Identität PAM sperrt; die technische darf nur eine in PAM schon festgehaltene Sperre umsetzen. | `LH-FA-17`; `LH-FA-10` | `spec/specification.md` · „alten Aufträgen wieder; PAM sperrt sie, und nach“ (Z. 687) | Nicht sperren; `RESTORE_UNVERIFIED` hält Erweiterungen schon an. Können die Entzüge laufen, laufen sie, und danach genügt `retireBinding`; sonst beginnt eine Person „Mit Rest stilllegen“ neu | Sperre hält ausführbaren Entzug an |
| F-356 | LOW | Beim Abbruch fehlt zweierlei. „Eine berechtigte Person“ nennt keine Berechtigung. Und ein Aufruf der zweiten Bestätigung kann noch ohne Antwort sein: Bricht jetzt jemand ab, kann die Bindung schon `RETIRED` sein; die Schutzmaßnahmen lassen sich dann nicht mehr einsetzen (`BINDING_NOT_ACTIVE`). | `open-iam:SPEC-675` Nr. 7 f) (3) | `spec/specification.md` · „**Abbruch einer Stilllegung mit Rest:** Kehrt der Adapter vor der zweiten Bestätigung zurück“ (Z. 979) | Berechtigung nennen, etwa `BINDING_BLOCK`. Vor dem Abbruch klärt PAM jede Bestätigung in `PENDING`; nennt die BLF die Bindung `RETIRED`, ist ein Abbruch nicht mehr möglich | Wettlauf nicht geregelt |
| F-357 | LOW | „ein anderer schon vorhandener darf … stehen bleiben“: Der Auftrag nennt nur den geschriebenen Wert, nicht den gelesenen Stand. Woran PAM erkennt, dass ein nicht gezeigter Eintrag schon vorhanden ist und nicht erst mit diesem Auftrag entsteht, steht nicht da. Für ein geheimes Feld ist die Prüfung je Eintrag nicht möglich, weil PAM seine Werte nicht zeigt. | `open-iam:SPEC-677` Nr. 1 f), Nr. 7 a) und b) | `spec/specification.md` · „jeder entfallende ist als entfallend oder geschuldet ausgewiesen, und ein anderer schon vorhandener darf im“ (Z. 541) | Ergänzen: Einen nicht gezeigten Eintrag belegt PAM durch erneutes Lesen über die Vorschauabfrage; sonst weist es ab, ohne `refusedAt` zu setzen. Geheime Felder ausnehmen: für sie gilt allein, ob die Vorschau das Schreiben ausweist | Prüfgrundlage fehlt |
| F-358 | LOW | Zwei ältere Stellen passen nicht mehr. „Für drei Arten von Entscheidungen“ zählt die Stilllegung mit Rest nicht mit; dort fehlt also eine Entscheidung mit zwei Personen und demselben Code. Und zur Bindung ohne BLF-Anteil steht weiter ohne Ausnahme, dass PAM vor der Stilllegung alle Zugriffe beendet. | Maintainability | `spec/specification.md` · „Für drei Arten von Entscheidungen gilt statt eines Antrags“ (Z. 110) und „vor der Stilllegung beendet PAM alle Zugriffe, weil die BLF das nicht prüft“ (Z. 175) | Vierte Art ergänzen: Stilllegung mit Rest, keine Person begünstigt. In Schritt 4 „außer nach „Bindung ohne BLF-Anteil mit Rest“ (LH-FA-18.b)“ | Folgestelle nicht nachgezogen |
| F-359 | LOW | Durch die Aufteilung in Unterpunkte stehen Fürwörter ohne Bezug: „Sein `OrderStore`“ und „Es prüft jeden Auftrag“ unter „Annahme“, „nimmt er zu diesem Antrag keinen weiteren an“ unter „Reihenfolge“. Dort liest es sich, als sei der Auftrag gemeint. | Maintainability | `spec/specification.md` · „**Annahme:** Sein `OrderStore` nimmt zu einem Antrag nur Aufträge“ (Z. 533) | „Der `OrderStore` von PAM nimmt …“, „PAM prüft jeden Auftrag einzeln“, „nimmt PAM zu diesem Antrag keinen weiteren an“ | Unklarer Bezug |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-360 | INFO | An einer laufenden Bindung kann eine Exposition jetzt auf Dauer offen bleiben: Hat ein Aufruf keine Frist, klärt ihn kein Lesen, und keine Feststellung zählt. Das ist richtig, weil er noch wirken kann. Der einzige Ausweg ist die Stilllegung der ganzen Bindung mit `lateEffectsExcluded`. Ein Satz als Grenze wäre hilfreich. | `open-iam:SPEC-677` Nr. 3 c) | `spec/specification.md` · „Fehlen zwei Personen, die nicht begünstigt sind, bleibt sie bestehen.“ (Z. 446) | Grenze nicht genannt |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Exposition nach der Stilllegung, Aufruf der BLF | Endet erreichbar: nach der Frist oder nach der Feststellung beider Personen, danach neue Feststellungen |
| Bestätigen, Nr. 4, und `SPEC-041` | Reihenfolge der Personen, geänderter Rest, verlorene Antwort und Wechsel des Werts gehen auf |
| Schutzmaßnahmen an der gesperrten Bindung | Lassen sich beim Abbruch wieder erfassen; der Vertrag weist Bedarfe nur bei `RETIRED` ab |
| Bindung ohne BLF-Anteil mit Rest | `retireBinding` ist auch an der gesperrten Bindung zulässig; Ablauf geht auf, außer F-350 |
| Neuaufbau, Schritt 3 | Entspricht der Entscheidung zu F-338 |
| Deckung bei `UNION` | Stimmt mit `open-iam:SPEC-677` Nr. 1 f) und Nr. 7 b) |
| Unterpunkte von „Kein anderer Weg“ | Vollständig gegenüber der Vorfassung; Bezüge siehe F-359 |
| `spec/architecture.md` | Unverändert, kein Widerspruch |
| `make gates` | Grün am geprüften Stand |

## Nicht geprüft

- Alles außerhalb der Korrekturen und ihrer unmittelbaren Bezüge.
- Die Umsetzung in der BLF; laut §6 steht sie aus.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 2 |
| LOW | 8 |
| INFO | 1 |

## Verdikt

Noch nicht bereit zum Commit: F-351 blockiert Entzüge, die laufen könnten, und F-350 lässt F-334 für den Weg `PAM`
offen. Beide sind mit wenigen Sätzen behebbar. Die LOW-Findings hindern den Commit nicht; F-352 sollte wegen der
Entscheidung des Auftraggebers mitgehen.
