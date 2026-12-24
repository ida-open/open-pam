# Review-Report: Wechsel eines Credentials, zweite Nachprüfung — 2026-12-24

**Review-Art:** Plan — zweite Nachprüfung der Änderungen an Spezifikation und Architektur gegen das Lastenheft, die Hard
Rules, die übrigen Stellen der Spezifikation und die Entscheidungen des Users.

**Gegenstand** (uncommittet, Zweig `spec-passwortwechsel`, Basis `b4fb176`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `5d7beb471a979b5a26f3a6f30e6923e124ee827879d06d93d2691103c44beb21` |
| `spec/architecture.md` | `81bbd6e88acfc42b65cecc5787255ec3d558884c808cafbe1e69e617a829f22e` |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Die Reports `2026-12-24-credential-wechsel` und `2026-12-24-credential-wechsel-nachpruefung`
- Sechs neue und zehn frühere Entscheidungen des Users, wie die Aufträge sie nennen
- `spec/lastenheft.md`, `AGENTS.md`, `harness/conventions.md`
- LH-FA-18.a, LH-FA-18.b, `SPEC-005`, `SPEC-006` und `SPEC-039`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

F-370, F-380 und F-382 waren nach der ersten Nachprüfung teilweise behoben, die übrigen aus F-370 bis F-395 ganz. „Rest“
nennt ein neues Finding an derselben Stelle.

| ID | Status | Begründung |
|---|---|---|
| F-370 | behoben | `lateUntil` gilt auch nach `APPLIED`, danach entscheidet ein neuer `check` |
| F-380 | behoben | `attempted` je Anlass, höchstens ein Beginn von selbst |
| F-382 | behoben | Reihenfolge, Nachbildung und niedrigere Vorgänge sind geregelt. Rest: F-417 |
| F-396 | behoben | `APPLIED` ist erst ausgenommen, wenn `check` die Wirkung gezeigt hat |
| F-397 | behoben | `endsAll` beendet jede andere und verlangt `others = NONE`. Reste: F-414, F-422 |
| F-398 | behoben | Aufgeben gilt auch mit Prüfergebnis, die drei Fälle sind genannt. Reste: F-413, F-416 |
| F-399 | behoben | Nach einem gesendeten Aufruf bleibt der Vorgang `UNRESOLVED` und braucht die Anordnung |
| F-400 | behoben | Abweichende Kennung beendet einen Vorgang ohne gesendeten Aufruf. Reste: F-418, F-419 |
| F-401 | behoben | Vernichtete Generationen zählen nicht, ein niedrigerer Vorgang endet. Rest: F-417 |
| F-402 | behoben | Ein während des Vorgangs gemeldeter Verdacht löst einmal von selbst einen Wechsel aus |
| F-403 | behoben | Bei offenem Verdacht keine Herausgabe, auch ohne Vorgang |
| F-404 | behoben | Wie entschieden: Begünstigte sind nur beim Abbruch ausgeschlossen. Begründung: F-420 |
| F-405 | behoben | `SPEC-039` und LH-FA-07.a sagen dasselbe, der Vorgang bleibt `ABANDONED`. Rest: F-415 |
| F-406 | behoben | Alle Handlungen stehen in der Tabelle und sind entschieden |
| F-407 | behoben | `foreignSince` trägt die Meldung, `check` beendet sie. Rest: F-415 |
| F-408 | behoben | `identities`, `IDENTIFY` und `SPEC-005` sind nachgezogen |
| F-409 | behoben | Bedingung in LH-FA-18.b, Ausweg bei gesperrtem Adapter und Ausnahme in `SPEC-006` stehen da |
| F-410 | behoben | PAM ruft `invalidate` einmal von selbst mit `endsAll` auf |
| F-411 | behoben | „ebenfalls zwei verschiedene Personen“ |
| F-412 | behoben | Der `SecretProvider` ist je Aufruf begrenzt |

## Erreichbares Ende je Zustand

| Zustand | Ende |
|---|---|
| `PREPARING` | `READY`, `FAILED` bei Abweisung, Abbruch durch eine Person: geht auf |
| `READY` | `CHANGING`, `FAILED` bei abweichender Kennung, Abbruch: geht auf; Abstand der Versuche: F-419 |
| `CHANGING` | Antwort, sonst nach Zeitüberschreitung oder Neustart `UNRESOLVED`: geht auf |
| `CHECKING` nach `change` | Schritt 6, `UNRESOLVED` oder Aufgeben bei abgewiesenem `promote`: geht auf bis auf F-416 |
| `AWAITING_CONSUMERS` | Bestätigung, `maxOverlap`, Anordnung oder Verdacht: geht auf |
| `INVALIDATING` | `check`, weiterer Versuch auf Anordnung oder Aufgeben: geht auf; `NOT_SENT`: F-419 |
| `CHECKING` vor dem Abschluss | `COMPLETED`; mit `endsAll` an manchen Zielen nur Aufgeben: F-414 |
| `UNRESOLVED` | Schritt 5, `FAILED` oder Aufgeben: geht auf; Wirkung von `PROCESS_ENDED`: F-413 |
| `COMPLETED`, `FAILED`, `ABANDONED` | Endgültig; offene Anlässe und Exposition stehen am Credential |

## Durchgespielte Abläufe

| Ablauf | Ergebnis |
|---|---|
| `APPLIED`, Ziel zeigt den Wert verzögert | Bleibt `UNRESOLVED` bis `lateUntil`: geht auf |
| Ohne `lateEffectBound`, zwei Personen stellen `PROCESS_ENDED` fest | F-413 |
| Ziel lehnt das Beenden der alten Generation dauerhaft ab | Aufgeben, danach Wechsel mit `endsAll`: geht auf |
| Speicher weist `promote` ab | Klären, sonst Aufgeben; die nächste Generation liegt höher: geht auf |
| Passwort von Hand geändert, vor und nach dem Abschluss | Aufgeben oder neue Anordnung: geht auf; zwischen `VALID` und `promote`: F-416 |
| Aufgeben, dann wirkt der alte Aufruf | Widerlegt, Stand unbekannt, neue Feststellung: geht auf mit BLF-Anteil, sonst F-415 |
| Zweiter Aufruf `NOT_SENT` nach `UNKNOWN` | Bleibt `UNRESOLVED`: geht auf |
| Verdacht in `INVALIDATING` | Ein weiterer Aufruf von selbst, dann zweiter Wechsel: geht auf |
| Verdacht, laufender Vorgang endet `FAILED` | Zweiter Wechsel von selbst: geht auf |
| Verdacht, der eigene Wechsel scheitert | Anlass offen, eskaliert, keine Herausgabe, Anordnung: geht auf |
| `INITIAL` scheitert, `ORDERED` gelingt | F-421 |
| Ziel mit mehreren Werten, weitere nicht auflistbar | F-414 |
| Konto ersetzt, mit und ohne BLF-Anteil | Kein Schreiben; Neuaufnahme ohne BLF-Anteil: F-418 |
| Restore mit gescheiterter höherer Generation | Vernichtet: geht auf; noch nicht vernichtet: F-417 |
| Restore mit eigenem offenem Vorgang zu einer niedrigeren | Endet, nur einer bleibt offen: geht auf |
| Nachfolge ohne passende Wechselregel, auch bei gesperrtem Adapter | Neuaufbau oder Stilllegung mit Rest: geht auf |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-413 | MEDIUM | `SPEC-039` sagt, `PROCESS_ENDED` schließe das Aufgeben ein. LH-FA-07.a braucht `PROCESS_ENDED` aber auch ohne Aufgeben: als Ende der Wartezeit ohne `lateEffectBound`, nach einem Restore und nach `COMPLETED` mit wiederholtem Aufruf. Fall: Ein Ziel nennt keine Frist, `change` ist `UNKNOWN`. Zwei Personen stellen `PROCESS_ENDED` fest, damit ein neuer `check` entscheiden kann. Nach der Tabelle führt dieser zu Schritt 5 oder `FAILED`. Nach `SPEC-039` ist der Vorgang mit der Feststellung schon aufgegeben: Stand unbekannt, keine Herausgabe, neuer Wechsel nur auf Anordnung, obwohl der Wechsel gelungen sein kann. | `LH-FA-07`; `SPEC-039` | `spec/specification.md` · „`PROCESS_ENDED` für denselben Vorgang schließt sie ein“ (Z. 1874); `spec/specification.md` · „endet die Zeit erst, wenn zwei nicht begünstigte Personen `PROCESS_ENDED` feststellen“ (Z. 181) | Aufgeben immer mit `PROCESS_ABANDONED` festhalten, bei Bedarf in einem Schritt zusammen mit `PROCESS_ENDED`. `PROCESS_ENDED` allein beendet nur die Wartezeit, danach entscheidet `check` | Feststellung mit zwei Bedeutungen |
| F-414 | MEDIUM | Mit `endsAll` verlangt der Abschluss `others = NONE`. Kann ein Ziel mit mehreren Werten weitere Credentials nicht zeigen, ist `others` immer `UNDETERMINED`. Der Text nennt das eine Grenze der Bindung, aber nur für den Fall ohne `endsAll`. Fall: `INITIAL` oder `TAKEOVER` an so einem Ziel, die alte Generation ist unbekannt. Der Vorgang schließt nie ab, zwei Personen geben ihn auf, der nächste trägt deshalb wieder `endsAll` und schließt ebenso wenig ab. Der Stand bleibt `CREDENTIAL_STATE_UNKNOWN`, das Credential wird nie herausgegeben und kein Grant bereit. Dasselbe nach jedem Verdacht. | `LH-FA-07`, `LH-FA-18` | `spec/specification.md` · „Mit `endsAll` verlangt es außerdem `others = NONE`“ (Z. 147); `spec/specification.md` · „Kann das Ziel weitere Credentials nicht zeigen (`UNDETERMINED`), ist das eine Grenze der Bindung“ (Z. 150) | Für `PARALLEL` mit dem Nachweis für `CHECK` verlangen, dass `others` bestimmbar ist, sonst die Regel nicht freigeben. Oder festlegen, dass der Nachweis für `INVALIDATE` ohne `previous` an seine Stelle tritt | Abschluss an manchen Zielen unmöglich |
| F-415 | MEDIUM | Die laufende Prüfung nach einem Abschluss oder Aufgeben hängt am Bestandslauf. Den führt die BLF; an einer Bindung ohne BLF-Anteil hat sie keine Klassen und keinen Bestand. Fall: Ein aufgegebener Aufruf wirkt an einem Dienstkonto ohne BLF-Anteil doch noch. Kein Lauf prüft die geltende Generation, `PROCESS_ENDED` wird nie widerlegt, und PAM führt einen falschen Stand. Ebenso endet `foreignSince` dort nie, auch wenn das fremde Credential entfernt ist. | `LH-FA-07`, `LH-FA-14`, `LH-QA-04` | `spec/specification.md` · „PAM prüft bei jedem Bestandslauf, ob die zuletzt geltende Generation noch gilt“ (Z. 204); `spec/specification.md` · „eskaliert es und prüft bei jedem Bestandslauf erneut“ (Z. 149) | Die Prüfung an die Lesung der Zielumgebung oder eine eigene Frist binden, die für jede Bindung gilt | Prüfung ohne Auslöser |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-416 | LOW | Zwischen der Tabelle zum ungeklärten Ausgang und „Neue Generation gilt nicht mehr“ bleiben Lücken. Die Tabelle gilt nur bis zum ersten `VALID`, der andere Absatz erst nach gelungenem `promote`. Ist `promote` noch offen und zeigt `check` `INVALID`, gilt keine von beiden. Wird das Konto nach `promote` gelöscht, etwa mit dem letzten Grant, gilt die Zeile „Konto fehlt“ nicht mehr; für einen Vorgang, der sich von selbst erledigt hat, braucht es dann zwei Personen. | `LH-FA-07`; `SPEC-051` | `spec/specification.md` · „die Tabelle gilt nur bis zum ersten `VALID`“ (Z. 211); `spec/specification.md` · „Zeigt `check` sie nach gelungenem `promote` nicht mehr als `VALID`“ (Z. 209) | Beide Absätze am selben Zeitpunkt trennen, am ersten `VALID`. „Konto fehlt“ in jedem Zustand gleich behandeln | Grenze zweier Regeln |
| F-417 | LOW | Nr. 3 des Restores ist an zwei Stellen ungenau. (a) „Ein Vorgang zur maßgeblichen Generation ist `UNRESOLVED`“ träfe wörtlich auch einen schon abgeschlossenen, also den Normalfall nach jedem Restore. (b) Sicherung mit 5; danach 6 abgeschlossen, 7 gescheitert, aber noch nicht vernichtet. Maßgeblich ist 7, sie endet `FAILED`. Dass danach 6 an der Reihe ist und `current` von 5 auf 6 wechselt, steht nicht da; bei `PARALLEL` bliebe auch offen, ob 5 noch zu beenden ist. | `LH-FA-17`, `LH-FA-07` | `spec/specification.md` · „Ein Vorgang zur maßgeblichen Generation ist `UNRESOLVED`“ (Z. 239); `spec/specification.md` · „Maßgeblich ist die höchste der übrigen, jede niedrigere gilt als alte“ (Z. 237) | „Ein offener Vorgang“ schreiben. Endet die maßgebliche `FAILED`, wird die nächstniedrigere maßgeblich, bis eine gilt oder keine bleibt | Restore-Randfall |
| F-418 | LOW | Nach einer abweichenden Kennung endet das alte Credential und „das Konto wird als neues aufgenommen“. Für ein Konto ohne BLF-Anteil fehlt, wodurch. Von selbst darf es nicht geschehen, denn hinter dem Namen kann ein fremdes Konto stehen; nach „Aufnahme“ geschieht es nur mit der Freigabe einer Regel. `SPEC-051` nennt für `RETIRED` zudem nur das fehlende Konto und die Stilllegung, nicht diesen Fall. | `LH-FA-13`, `LH-FA-01`; `SPEC-051` | `spec/specification.md` · „wird als neues aufgenommen, bei BLF-Anteil nach „Ersetzte Ressource““ (Z. 69); `spec/specification.md` · „`RETIRED` ist es, wenn das Konto fehlt und kein Aufruf mehr wirken kann“ (Z. 2156) | Ohne BLF-Anteil eine neu freigegebene Fassung der Regel mit der neuen Kennung verlangen. Den Fall in `SPEC-051` ergänzen | Auslöser fehlt |
| F-419 | LOW | `NOT_SENT` ist nicht vollständig geregelt. (a) Der nächste Versuch folgt „frühestens mit der nächsten Lesung der Zielumgebung“; Schritt 1 verlangt aber vor jedem Schreibaufruf eine neue Lesung, die PAM selbst auslöst. Die Grenze bremst damit nichts. (b) Schritt 7 nennt für `invalidate` `REJECTED`, `UNKNOWN` und `APPLIED`, nicht `NOT_SENT`. Ließ sich nur eine Referenz kurz nicht auflösen, wartet der Entzug nach dem Wortlaut auf eine Person oder der Fall ist offen. | `LH-FA-12`, `LH-FA-10` | `spec/specification.md` · „frühestens mit der nächsten Lesung der Zielumgebung“ (Z. 116); `spec/specification.md` · „gleich ob der Aufruf `REJECTED`, `UNKNOWN` oder `APPLIED` meldete“ (Z. 142) | Einen Abstand nennen, etwa `maxEnvironmentAge`. Für `invalidate` nach `NOT_SENT` die Wiederholung von selbst zulassen | Ergebnis nicht behandelt |
| F-420 | LOW | Der Satz unter der Tabelle „Personen“ stimmt nicht für jede Zeile. Beim Fortsetzen mit derselben Generation gilt der alte Wert unter Umständen doch länger. Fall: Der Vorgang `GRANT_END` ist `UNRESOLVED`, der erste Aufruf hat nicht gewirkt. A, deren Grant endete, ordnet kurz vor `lateUntil` einen weiteren an. Die Zeit beginnt neu, ohne `lateEffectBound` endet sie erst mit zwei Personen; so lange beginnt kein anderer Wechsel. Dass Begünstigte fortsetzen dürfen, hat der User entschieden; nur die Begründung trägt nicht. | Entscheidung 2 des Users; Maintainability | `spec/specification.md` · „Wo Begünstigte zulässig sind, erfährt niemand dadurch einen Wert, und kein alter gilt länger“ (Z. 272) | Den Satz einschränken: Beim Fortsetzen kann sich der Folgewechsel verzögern; der alte Wert bleibt so lange eskalierte Exposition | Begründung zu weit |
| F-421 | LOW | Ein Grant mit nutzbarem Credential ist bereit, „wenn der Wechsel `INITIAL` `COMPLETED` ist“. Fall: Der erste Vorgang scheitert an einer Passwortregel, eine Person ordnet einen neuen an, und dieser gelingt. Er trägt den Anlass `ORDERED`; ein Vorgang `INITIAL` ist nie `COMPLETED`. Wörtlich wird der Grant nie bereit. Dasselbe gilt, wenn ein Verdacht den ersten Vorgang ersetzt. | `LH-FA-07`, `LH-FA-11` | `spec/specification.md` · „ist er erst bereit, wenn der Wechsel `INITIAL` `COMPLETED` ist“ (Z. 220) | „wenn der Anlass `INITIAL` erfüllt ist“; ebenso in LH-FA-18.a, „Startpasswort“, prüfen | Zustand am Vorgang statt am Anlass |
| F-422 | LOW | Wie lange ein aufgegebener Vorgang nachwirkt, ist offen. „Ein früherer Vorgang ist aufgegeben“ hat kein Ende: Auch nach einem späteren Abschluss mit `others = NONE` trüge jeder weitere Wechsel `endsAll` und beendete ungefragt neu hinzugekommene Schlüssel. Umgekehrt endet `UNKNOWN` nach `SPEC-051` schon, wenn Speicher und `check` übereinstimmen; nach einem Aufgeben wegen abgelehntem `invalidate` ist das sofort der Fall, obwohl die alte Generation noch gilt. | `LH-FA-07`; `SPEC-051` | `spec/specification.md` · „ein früherer Vorgang ist aufgegeben oder mehrere alte können noch gelten“ (Z. 140); `spec/specification.md` · „oder wenn Speicher und `check` wieder denselben Stand zeigen“ (Z. 2154) | Auf einen aufgegebenen Vorgang beschränken, dem kein abgeschlossener folgte. In `SPEC-051` den Stand nach einem Aufgeben erst mit einem Abschluss enden lassen | Dauer eines Zustands offen |
| F-423 | LOW | Die Architektur beschreibt das Aufgeben noch in der früheren Fassung: nur bei nicht prüfbarem Ausgang und mit zwei Generationen. | Entscheidung 1 des Users; Maintainability | `spec/architecture.md` · „Ausgang eines Wechsels nicht prüfbar“ (Z. 339); `spec/architecture.md` · „beide Generationen bleiben gesichert“ (Z. 339) | „nicht prüfbar oder nicht abschließbar“ und „alle Generationen“ | Sicht nicht nachgezogen |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-424 | INFO | Nach einem Restore setzt PAM einen eigenen Vorgang zu einer niedrigeren Generation von selbst auf `ABANDONED`. Sonst verlangt das zwei nicht begünstigte Personen. Der Schritt ist unschädlich, weil die Wartezeit aus Nr. 1 vorüber ist und nichts vernichtet wird; die Ausnahme steht aber weder unter „Aufgeben“ noch in der Tabelle „Personen“. | Entscheidung 1 des Users | `spec/specification.md` · „endet er als `ABANDONED`; seine offenen Anlässe bleiben am Credential“ (Z. 238) | Ausnahme nicht genannt |

## Fragen an den User

Keine. Der Text trifft keine Personenentscheidung, die der User nicht getroffen hat; F-424 nennt einen Schritt, den PAM
nach einem Restore ohne Person ausführt.

## Personen-Tabelle gegen die Entscheidungen

| Zeile | Ergebnis |
|---|---|
| Regel freigeben und zurückziehen | Stimmt, samt Ausschluss von Verbrauchern und Aufnahme ohne BLF-Anteil |
| Verdacht melden | Stimmt |
| Abbrechen | Stimmt, Begünstigte ausgeschlossen |
| Fortsetzen | Stimmt; die Begründung darunter nicht: F-420 |
| Ende der alten Generation, auch weiterer Versuch | Stimmt; der Satz darunter trifft zu |
| Neuen Wechsel anordnen | Stimmt; der Satz darunter trifft zu |
| Abweichenden Speicher klären | Stimmt; der Satz darunter trifft zu |
| Aufgeben und `PROCESS_ENDED` | Stimmt |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Zustände und Felder in Text, Tabellen und Strukturen | Stimmen überein, außer F-413, F-418 und F-422 |
| Umfang gegenüber `spec/lastenheft.md` | Der Entwurf erweitert es nicht |
| Klartext | Keine Struktur und kein Code trägt einen Wert; Referenzen und Kennungen stehen nicht im Audit |
| `spec/architecture.md` | Unverändert seit der ersten Nachprüfung; F-423 |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle; Zeilen über 120 Zeichen nur in Tabellen und Code |
| `make gates` | Grün mit diesem Report |

## Nicht geprüft

- Die Umsetzung; es gibt noch keinen Code.
- Die Entscheidungen des Users an ihrer Quelle; maßgeblich war die Aufzählung in den Aufträgen.
- Ein neuerer Stand von open-iam als `49fccfb8a`.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 3 |
| LOW | 8 |
| INFO | 1 |

Alle 20 geprüften früheren Findings sind behoben.

## Verdikt

Kein Finding vernichtet einen geltenden Wert oder meldet einen falschen Erfolg. F-413 bis F-415 sind vor dem Commit zu
beheben; keines braucht eine Entscheidung des Users. Die LOW-Findings sind kleine Ergänzungen.
