# Review-Report: Wechsel eines Credentials, sechste Nachprüfung — 2026-12-24

**Review-Art:** Plan — sechste Nachprüfung, begrenzt auf die Änderungen seit der fünften, gegen das Lastenheft, die Hard
Rules, die übrigen Stellen der Spezifikation und die Entscheidungen des Users.

**Gegenstand** (uncommittet, Zweig `spec-passwortwechsel`, Basis `b4fb176`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `1fcbc77107c56fdd1ad35292788bfb3b25f6416f0acd32ca969caefeb5a5e858` |
| `spec/architecture.md` | `fbc14a51d6267a4e161077efc4cd3a19183092ce18e695119f243152a83de0cf` (unverändert) |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-credential-wechsel-fuenftpruefung` und seine fünf Vorgänger
- Die Entscheidungen des Users, wie die Aufträge sie nennen
- `spec/lastenheft.md`, besonders `LH-FA-10`; `AGENTS.md`
- LH-FA-07.a, `SPEC-018`, `SPEC-043` bis `SPEC-045`, `SPEC-051`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-439 | behoben | Vorgang und Restore warten am deaktivierten Konto. Die Eskalation ganz auszusetzen war mein Vorschlag und geht zu weit: F-444 |
| F-440 | behoben | Der Fall ohne `VALID` und der Stand nach dem Aufgeben sind genannt |
| F-441 | behoben | Ohne je gesicherte Generation beginnt PAM für den Anlass neu |
| F-442 | behoben | Bei `REPLACES` genügt eine niedrigere mit `VALID` |
| F-443 | behoben | Es gelten die Werte der letzten Fassung |

## Deaktiviertes Konto: durchgespielte Fälle

| Fall | `PARALLEL` | `REPLACES` |
|---|---|---|
| Schritt 1 | Die BLF führt das Konto verifiziert, Schreiben ist zulässig: geht auf | wie links |
| `change` gelingt | Wartet; Nebenwirkung auf das Konto: F-445 | wie links |
| `change` abgelehnt | Beginnt nach dem Aktivieren erneut; Wortlaut: F-446 | wie links |
| `change` ohne Antwort | Bleibt `UNRESOLVED`, nach dem Aktivieren entscheidet `check`: geht auf | wie links |
| Letzter Grant endet, nächster aktiviert | Alter Wert gilt bis Schritt 7: gemeldet, F-448 | Alter Wert ersetzt; Eskalation unnötig: F-447 |
| Verdacht, kein Vorgang offen | Beginnt sofort, wartet ohne Eskalation: F-444 | wie links |
| Verdacht, Vorgang wartet schon | Eskaliert über den Anlass, nach dem Abschluss zweiter Wechsel: geht auf | wie links |
| Konto wird im Ziel von Hand aktiviert | Über die Abweichung im Bestandslauf bemerkt: geht auf | wie links |
| Restore Nr. 3 | Wartet bis zum Aktivieren, nichts vernichtet: geht auf | wie links |
| Konto wird nie wieder aktiviert | Aufgeben durch zwei Personen bleibt möglich: geht auf, F-449 | wie links |
| Konto ohne BLF-Anteil | Der Absatz gilt nicht, gewöhnliche Eskalation: geht auf | wie links |

**Herausgabe:** In keinem Fall gibt PAM vor einem `VALID` nach dem Aktivieren etwas heraus.

**Vernichten:** Ein geltender Wert geht nur bei wörtlicher Lesart von F-446 (b) verloren.

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-444 | MEDIUM | **Fehler, durch die Korrektur entstanden; den Vorschlag dazu hatte ich in F-439 gemacht.** Am deaktivierten Konto führt PAM die Exposition, eskaliert sie aber gar nicht, ohne zeitliche Grenze. `LH-FA-10` verlangt für weiterhin gültige Credentials Meldung und Eskalation spätestens nach der festgelegten Frist und lässt eine Sperre neuer Zugriffe nicht als Ersatz gelten. Das Lastenheft geht vor. Fall: Eine Person meldet einen Verdacht an einem deaktivierten Konto. PAM beginnt den Wechsel, `change` ist `APPLIED` oder `UNKNOWN`, und danach wird bis zum Aktivieren niemand mehr benachrichtigt, womöglich Monate. Wird derselbe Verdacht gemeldet, während schon ein Vorgang wartet, eskaliert er dagegen, weil „Frist“ für einen Anlass ohne begonnenen Vorgang weiterläuft. | `LH-FA-10`; Hard Rule „Lastenheft geht vor“ | `spec/specification.md` · „So lange läuft seine Frist nicht, PAM eskaliert ihn nicht, und niemand muss ihn aufgeben“ (Z. 237); `spec/specification.md` · „Das gilt auch für einen Anlass, zu dem kein Vorgang begonnen hat“ (Z. 305) | Bei einem schützenden Anlass eskaliert PAM innerhalb der gewöhnlichen Frist einmal, mit dem Hinweis „Konto deaktiviert, Abschluss nach dem Aktivieren“. Nur weitere Eskalationen und das Aufgeben entfallen. Ohne schützenden Anlass kann die Frist ruhen | Widerspruch zum Lastenheft |
| F-445 | MEDIUM | **Fehler, durch die Korrektur entstanden.** Der Absatz lässt `change` am deaktivierten Konto zu, ohne dass nachgewiesen ist, dass das Konto dabei deaktiviert bleibt. Fall: Unter Linux sperrt ein vorangestelltes Zeichen im Passwortfeld das Konto; setzt der Adapter ein neues Passwort, ersetzt er das ganze Feld und hebt die Sperre auf. Der Schutzwechsel nach dem letzten Grant aktiviert so das Konto, das die BLF gerade deaktiviert hat. Weil das Prüfen wartet, bemerkt PAM es erst mit dem nächsten Bestandslauf. Den neuen Wert kennt niemand, andere Anmeldewege des Kontos können aber wieder offen sein. | `LH-FA-07`, `LH-FA-10`, `LH-FA-13`; `SPEC-043` | `spec/specification.md` · „**Schreiben bleibt möglich.** Ein Vorgang beginnt und setzt den neuen Wert wie sonst“ (Z. 233); `spec/specification.md` · „`REPEAT` belegt, dass ein zweites `change` mit demselben Wert nichts anderes“ (Z. 2104) | In `SPEC-043` verlangen, dass der Nachweis für `CHANGE` und `INVALIDATE` belegt, dass ein deaktiviertes Konto deaktiviert bleibt, und das Testkit es prüfen lassen. Ohne diesen Nachweis beginnt PAM erst nach dem Aktivieren | Schreibaufruf mit Nebenwirkung |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-446 | LOW | **Fehler im Wortlaut.** Der Satz zur Ablehnung passt an drei Stellen nicht zum übrigen Text. (a) „Offene Anlässe“ lässt je Anlass nur einen Beginn von selbst zu, und `SPEC-051` setzt `attempted` nur nach einem Restore zurück. (b) Schritt 4 setzt `FAILED` nur, wenn kein früherer Aufruf ungeklärt ist; der neue Satz nennt diese Bedingung nicht. Fall: Der erste `change` ist `UNKNOWN`, das Fortsetzen wird abgelehnt. Wörtlich ist der Vorgang `FAILED` und die neue Generation wird vernichtet, obwohl der erste Aufruf sie gesetzt haben kann. (c) Der Anlass bleibt offen und wird nach „Offene Anlässe“ eskaliert; ob das bis zum Aktivieren gilt, steht nicht da. | `LH-FA-07`; `SPEC-051` | `spec/specification.md` · „Lehnt das Ziel das an einem deaktivierten Konto ab, ist er `FAILED`“ (Z. 234); `spec/specification.md` · „Für jeden Anlass beginnt PAM höchstens einmal von selbst“ (Z. 92); `spec/specification.md` · „Nach einem Restore setzt PAM es in den dort genannten Fällen zurück“ (Z. 2219) | „Lehnt das Ziel das ab, gilt Schritt 4“. Die Ausnahme in „Offene Anlässe“ und `SPEC-051` nennen. Für (c) wie F-444 | Ausnahme nicht nachgezogen |
| F-447 | LOW | **Fehler, geringe Wirkung.** Nach dem Aktivieren eskaliert PAM bei schützendem Anlass sofort, auch wenn der Wert längst ersetzt ist. Fall: `REPLACES`, `GRANT_END` hat am deaktivierten Konto geschrieben. Mit dem nächsten Grant wird das Konto aktiv, PAM eskaliert, und Sekunden später zeigt `check` `VALID`. Das geschieht bei jeder Wiederverwendung eines solchen Kontos. | `LH-FA-10` | `spec/specification.md` · „PAM eskaliert das bei einem schützenden Anlass sofort“ (Z. 241) | Erst eskalieren, wenn der erste `check` nach dem Aktivieren die alte Generation nicht als beendet zeigt | Fehlalarm im Normalbetrieb |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-448 | INFO | **Ergänzung.** Bei `PARALLEL` wirkt „möglichst schon ersetzt“ nicht: Schritt 7 verlangt ein gelungenes `promote`, und das setzt `VALID` voraus. Nach dem Aktivieren gilt der alte Wert deshalb weiter, bis die Verbraucher bestätigt haben, längstens `maxOverlap`, mit `KEEP_PREVIOUS` länger; bei Verdacht ohne diese Wartezeit. Das entspricht dem gewöhnlichen Ablauf und wird gemeldet, der Leser erwartet nach dem ersten Punkt aber etwas anderes. | `LH-FA-07` | `spec/specification.md` · „damit der alte beim nächsten Aktivieren möglichst schon ersetzt ist“ (Z. 233) | Folge nicht genannt |
| F-449 | INFO | **Ergänzung.** Ein wartender Vorgang ist offen und hindert damit das Zurückziehen der Regel und die gewöhnliche Stilllegung, auch wenn das Konto nie wieder aktiv wird. Das Aufgeben bleibt nach dem Text möglich; „niemand muss ihn aufgeben“ lässt das nur erkennen. Außerdem ist `dueBy` ein fester Zeitpunkt; dass PAM ihn um die Wartezeit verschiebt, steht nicht in `SPEC-045`. | `LH-FA-07`, `LH-FA-18`; `SPEC-045` | `spec/specification.md` · „Solange ein Vorgang offen ist, ist es unzulässig“ (Z. 62); `spec/specification.md` · „prüft PAM sofort, und die Frist läuft weiter“ (Z. 240) | Folge nicht genannt |

## Fragen an den User

Keine. Die Änderungen treffen keine Personenentscheidung, die der User nicht getroffen hat. Ob PAM am deaktivierten
Konto eskaliert, ist durch `LH-FA-10` schon entschieden.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Restore Nr. 3, neue Punkte | Widerspruchsfrei; leerer Speicher mit und ohne frühere Generation sind getrennt |
| Zurückgezogene Regel | Werte der letzten Fassung, passt zu `SPEC-044` |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle; Zeilen über 120 Zeichen nur in Tabellen und Code |

## Nicht geprüft

- Alles, was seit der fünften Nachprüfung unverändert ist, außer wo eine Änderung darauf wirkt.
- Das Verhalten einzelner Zielsysteme an einem echten System; das Linux-Beispiel in F-445 ist allgemeines Wissen.
- Die Umsetzung; es gibt noch keinen Code.
- Ein neuerer Stand von open-iam als `49fccfb8a`.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 2 |
| LOW | 2 |
| INFO | 2 |

Alle 5 geprüften früheren Findings sind behoben.

## Verdikt

F-444 und F-445 sind vor dem Commit zu beheben. F-446 und F-447 sind je ein bis zwei Sätze. F-448 und F-449 sind
Ergänzungen und können entfallen.
