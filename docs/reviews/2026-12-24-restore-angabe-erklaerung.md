# Review-Report: Erklärung, nicht vergleichen zu dürfen — 2026-12-24

**Review-Art:** Plan — Nachprüfung, begrenzt auf die Korrekturen zu F-494 bis F-496, gegen das Lastenheft, die Hard
Rules, die übrigen Stellen der Spezifikation und die Entscheidungen des Users.

**Gegenstand** (uncommittet, Zweig `restore-angabe`, Basis `70c4bd5`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `cd0e849711001999ecbf3d04590522bfd75317dfde75c50a49ea046901756414` |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-restore-angabe-vergleich-ohne-person`
- Die Entscheidung des Users, wie der Auftrag sie nennt: Die Erklärung jeder Person genügt, deren Begünstigung PAM nicht
  selbst erkennt; fehlt eine Antwort, wartet die Zuordnung ohne Frist
- `spec/lastenheft.md`, `LH-FA-10` und `LH-FA-17`; `AGENTS.md`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-494 | behoben | Der Anlass ist feststellbar: Daten von PAM oder eigene Erklärung. PAM fragt und eskaliert ohne Frist, wie entschieden |
| F-495 | behoben | `NO_COMPARER` entsteht nur ohne Vergleich zu diesem Restore oder bei geltendem `STATES_MISSING` |
| F-496 | behoben | Beide Bezüge sind klar |

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| Rücknahme vor `NO_COMPARER` | Die Bedingung ist nicht mehr erfüllt; die Person kann vergleichen: geht auf |
| Rücknahme nach `NO_COMPARER` | Der Eintrag bleibt, die Person holt den Vergleich nach: geht auf |
| Neue berechtigte Person vor `NO_COMPARER` | Auch sie muss begünstigt sein oder sich erklären: geht auf |
| Neue berechtigte Person danach | Kann den Vergleich nachholen, die Zuordnung bleibt: geht auf |
| Eine Person ohne Antwort verliert die Berechtigung | Sie zählt nicht mehr, der Eintrag entsteht: Ausweg, wenn jemand dauerhaft nicht antwortet |
| Weiterer Restore | Die Erklärung gilt nicht weiter, PAM fragt neu: geht auf |
| Mehrere Principals desselben Menschen | Eine Erklärung wirkt für die Person: geht auf |
| Vertretung | Nicht geregelt, F-497 |

**Vorteil durch eine falsche Erklärung:** Beim Vergleich keiner. Die Entzüge bleiben Exposition, und die Restore-Sperre
bleibt, bis jemand anderes oder die Person selbst nach der Rücknahme vergleicht. Wer sich erklärt statt zu vergleichen,
behält aber das Recht, am Ende die Restore-Sperre freizugeben, siehe Frage 1.

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-497 | LOW | **Ergänzung.** Bei **Vertretung** ist die Wirkung der Erklärung offen. Fall: A erklärt, begünstigt zu sein. V handelt in Vertretung von A und vergleicht. PAM nimmt „von dieser Person“ keinen Vergleich an; ob das auch gilt, wenn sie nur vertreten wird, steht nicht da. Dann käme ein Vergleich im Namen einer begünstigten Person zustande. Umgekehrt trägt `declaredBy` eine vertretene Person, obwohl jede nur für sich erklärt. Mehrere Principals desselben Menschen sind dagegen erfasst, weil die Regel die Person nennt. | `LH-FA-17`; `SPEC-034`, `SPEC-052` | `spec/specification.md` · „Jede gibt sie nur für sich ab“ (Z. 2200); `spec/specification.md` · „nimmt PAM von dieser Person keinen Vergleich dieser Bindung an“ (Z. 2201) | Sagen: Eine Erklärung in Vertretung nimmt PAM nicht an. Ein Vergleich ist auch dann ausgeschlossen, wenn die vertretene Person eine geltende Erklärung abgegeben hat; verglichen wird über `personId` und `representedPersonId` wie bei `FOUR_EYES_VIOLATION` | Vertretung nicht geregelt |
| F-498 | LOW | **Fehler, geringe Wirkung.** PAM fragt nur, „solange kein Vergleich vorliegt“; `NO_COMPARER` ist aber auch bei geltendem `STATES_MISSING` vorgesehen. Fall: Die einzige unbegünstigte Person hält `STATES_MISSING` fest und verliert danach die Berechtigung. Die übrigen haben verlorene Grants. PAM fragt sie nicht, niemand erklärt sich, und die Zuordnung wartet, ohne dass jemand den Grund erfährt. | `LH-FA-10`; `SPEC-052` | `spec/specification.md` · „Solange kein Vergleich vorliegt, fragt PAM jede berechtigte Person“ (Z. 1067); `spec/specification.md` · „der geltende `STATES_MISSING` ist“ (Z. 2205) | In Nr. 1 dieselbe Bedingung wie in `SPEC-052` nennen: solange es keinen Vergleich gibt oder der geltende `STATES_MISSING` ist und noch nicht zugeordnet wurde | Zwei Bedingungen weichen ab |
| F-499 | LOW | **Ergänzung.** Die Erklärung wirkt nur auf den Vergleich. Fall: A erklärt, an der Bindung begünstigt zu sein, weil der eigene Grant verloren ist. Später stellt A an derselben Bindung das Fehlen eines Zugangs fest und erklärt mit `declaredNotBenefiting`, nicht begünstigt zu sein. PAM kennt beide Aussagen und bemerkt den Widerspruch nicht; mit einer zweiten Person endet die Exposition. Zwingend ist der Widerspruch nicht, denn die Begünstigung kann eine andere Ressource betreffen. | `LH-FA-10`; `SPEC-039`, `SPEC-052` | `spec/specification.md` · „ist die Erklärung einer berechtigten Person, an dieser Bindung begünstigt zu sein“ (Z. 2199); `spec/specification.md` · „ist wahr, wenn die Person nach einem Restore ohne Angabe der Begünstigten erklärt hat“ (Z. 2044) | In „Fehlen im Ziel feststellen“ ergänzen: Steht eine Erklärung dieser Person an der Bindung, zeigt PAM sie ihr und der zweiten Person an und verlangt die ausdrückliche Angabe, dass sie diese Ressource nicht betrifft | Widersprechende Aussagen |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-500 | INFO | **Ergänzung.** Zwei Randfälle sind nur ableitbar. (a) Ist niemand berechtigt, trifft „jede berechtigte Person“ dem Wortlaut nach zu, und PAM schreibt `NO_COMPARER` sofort. Das ist sicher, weil die Restore-Sperre bleibt, sollte aber ausdrücklich dastehen. (b) Ob ein geltendes `NO_COMPARER` selbst als Vergleich zählt, ist an dieser Stelle offen. PAM sollte es je Restore nicht wiederholen, solange es gilt; sonst setzte es ein schon mit `NO_HIDDEN_OBJECTS` beendetes `hiddenObjectsPossible` erneut. | `SPEC-052` | `spec/specification.md` · „schreibt PAM selbst, sobald jede Person, die dann berechtigt ist“ (Z. 2203) | Randfall |

## Fragen an den User

1. **Freigabe durch eine begünstigte Person:** Nr. 5 verlangt für die Freigabe der Restore-Sperre nur eine andere
   Person als die vergleichende. Sie darf begünstigt sein, auch wenn sie das selbst erklärt hat. Das galt schon vor
   dieser Änderung. Soll es so bleiben, oder muss auch die freigebende Person unbegünstigt sein? Mit der Freigabe laufen
   die Erweiterungen des Mandanten wieder, auch solche für ihren eigenen Zugang. Dagegen spricht: Der Ausschluss gälte
   für jede Bindung des Mandanten, und es fände sich noch seltener jemand.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Entscheidung des Users | Umgesetzt, ohne Frist und mit Eskalation |
| `NO_COMPARER` nach einem anderen Ergebnis als `STATES_MISSING` | Ausgeschlossen |
| Nr. 1, Nr. 5 und `SPEC-052` | Kein Widerspruch zur Freigabe der Restore-Sperre |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle; Zeilen über 120 Zeichen nur in Tabellen und Code |

## Nicht geprüft

- Alles, was seit dem vorigen Report unverändert ist, außer wo eine Korrektur darauf wirkt.
- Die Umsetzung; es gibt noch keinen Code.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 3 |
| INFO | 1 |

## Verdikt

Kein Finding steht dem Commit entgegen. F-497 und F-498 sind je ein Satz und sollten mitgehen. F-499 und F-500 können
folgen. Eine weitere Prüfrunde ist nicht nötig, außer der User ändert mit Frage 1 die Regel in Nr. 5.
