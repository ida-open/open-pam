# Review-Report: Abgleich mit open-iam 2764a9fac, zweite Nachprüfung — 2026-12-24

**Review-Art:** Plan — Nachprüfung, begrenzt auf die Korrekturen zu F-514 bis F-519, gegen den Vertrag, das Lastenheft,
die Hard Rules und die übrigen Stellen der Spezifikation.

**Gegenstand** (uncommittet, Zweig `blf-abgleich-2764a9fac`, Basis `a994a92`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `81d9e9bf217b23a19ba510330dfb1348e05439d2ddd929f547b02460706932ae` |

**Vertrag:** open-iam `2764a9fac`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-blf-abgleich-2764a9fac-nachpruefung` und der Prüfauftrag
- `spec/lastenheft.md`; `AGENTS.md`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-514 | behoben | Nur ein Wechsel der Lesung zählt; sonst sehen die Personen beides und dürfen bestätigen. Ein nicht genannter dritter Fall in F-526 |
| F-515 | teilweise | Der Weg ist angelegt, aber der verlangte Wert ist PAM nicht bekannt (F-520), und bei nicht gesicherter Verbindung sperrt die neue Regel den Ablauf unnötig (F-521) |
| F-516 | weitgehend behoben | Festgehalten, gezeigt und als Exposition geführt, nur nicht auf dem neuen kürzeren Weg: F-522 |
| F-517 | behoben | Andere Einstellungen zählen mit |
| F-518 | behoben, mit neuem Fehler | Der kürzere Weg stimmt; er übergeht aber unbestätigte Wirkungen: F-522 |
| F-519 | behoben | PAM ordnet den Auftrag der Bindung zu |

## Die Fragen des Auftrags zum Begrenzungsfeld

| Frage | Antwort |
|---|---|
| Hängt das Zurücksetzen selbst in `HELD`? | Wohl nicht, wenn das Ziel den Wert schon trägt; der Vertrag sagt es nicht ausdrücklich: F-523 |
| Kann es Zugang öffnen? | Nach bestätigtem Anhalten nicht, davor schon: F-524. Eine offene Verengung geht dabei verloren: F-525 |
| Das Ziel führt das Feld nicht | Nicht geregelt; Feld weglassen genügt: F-520 |
| Die Verbindung ist nicht gesichert | Unnötige Sackgasse: F-521 |
| Bleibt ein Ausweg? | Nur der Abbruch oder ein Adapter, der für alle seine Bindungen nicht mehr arbeitet |

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| Zertifikat abgelaufen, alle Begrenzungsfelder bestätigt | Bedarf endet, neuer Entzug wartet, PAM sperrt: geht auf |
| Zertifikat abgelaufen, ein Begrenzungsfeld nicht bestätigt | Bedarf endet nie: F-521 |
| Letzter Ablauf vom Ziel abgewiesen, früherer bestätigt | Geht mit dem zuletzt bestätigten Wert auf, vorbehaltlich F-523 |
| Nur eine Schutzwirkung offen | Fällt aus dem Ablauf: F-522 |
| Lesung scheiterte beim Sperren und gelingt jetzt | Abbruch: geht auf |
| Lesung gelang immer, nur der Weg der BLF scheitert | Personen sehen beides und bestätigen: geht auf |
| Eine Adapterinstanz, zwei Einstellungen, eine mit Zeitüberschreitung | Kein Ausfall, weil die andere liest: geht auf |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-520 | MEDIUM | **Fehler; mein Vorschlag zu F-515 war so nicht umsetzbar.** PAM soll das Begrenzungsfeld auf den **zuletzt im Ziel gelesenen** Wert setzen. Diesen Wert erfährt PAM nicht: `Drift` nennt nur Feldnamen und Richtung, die Bestandsliste und die Lesesicht nennen keine Werte. PAM sagt das selbst bei „Abweichungen“. Eine eigene Lesung einzelner Felder hat PAM nicht. Offen ist auch, was gilt, wenn das Ziel das Feld gar nicht führt, etwa wenn der erste Ablauf abgewiesen wurde. | `LH-FA-18`; `SPEC-030`; Vertrag: `open-iam:SPEC-679` Nr. 1 | `spec/specification.md` · „ist, auf den zuletzt im Ziel gelesenen und wartet auf die Bestätigung der BLF“ (Z. 1401); `spec/specification.md` · „`Drift` nennt bei Feldern nur Namen und Richtung“ (Z. 1178) | Den Wert nehmen, den die BLF für dieses Feld **zuletzt bestätigt** hat, also den der letzten Sollversion mit Auftrag in `VERIFIED`; PAM kennt ihn aus seiner Aufzeichnung. Gab es keinen, nennt der Grundbedarf das Feld nicht mehr; führt das Ziel es auch nicht, ist nichts zu entfernen. Hat jemand den Wert im Ziel von Hand geändert, gilt der schon genannte Ausweg | Wert nicht verfügbar |
| F-521 | MEDIUM | **Fehler, Sackgasse gerade im häufigsten Fall.** Bei **nicht gesicherter Verbindung** kann die BLF den Wert nicht bestätigen, und dann „endet der Bedarf nicht“. Fall: Das Zertifikat ist dauerhaft abgelaufen, der letzte Grant hatte kurz davor einen neuen Ablauf gesetzt, der noch nicht bestätigt ist. Es bleiben Abbruch und Warten; die Stilllegung gelingt erst, wenn der Betreiber den ganzen Adapter ausbindet oder jemand ihn sperrt. Beides trifft jede andere Bindung dieses Adapters. Nötig ist das nicht: Ohne Zurücksetzen scheitert das neue Entfernen schon beim Lesen, wartet nach Nr. 9 f) und gilt damit als nicht mehr ausführbar. Vor dieser Änderung ging der Fall auf. | `LH-FA-18`; Vertrag: `open-iam:SPEC-675` Nr. 7 f) (2), `open-iam:SPEC-677` Nr. 9 f) | `spec/specification.md` · „endet der Bedarf nicht: Es bleiben der Abbruch oder das Warten, bis die BLF den Wert bestätigt oder der Adapter“ (Z. 1403) | Das Zurücksetzen nur verlangen, wenn der Auftrag der Ressource **nicht** auf die Absicherung wartet. Wartet er darauf, endet der Bedarf ohne Zurücksetzen, und PAM sperrt, sobald auch der neue Auftrag so wartet. Gelingt die Verbindung vorher wieder, erfasst PAM den Grundbedarf mit dem zuletzt bestätigten Wert neu und beginnt Nr. 2 von vorn | Vorbedingung im falschen Fall verlangt |
| F-522 | MEDIUM | **Fehler.** Der kürzere Weg ohne Rest übergeht eine **unbestätigte Schutzwirkung**. „Bleibt danach nichts offen“ richtet sich nach der BLF. Fall: Offen ist allein das Deaktivieren eines Kontos durch eine Schutzmaßnahme, es wartet auf die Absicherung. Mit dem Ende der Maßnahme entfällt es in der BLF, und nichts ist mehr offen. PAM geht zu „Neuaufbau“, Schritt 3; dort legt eine Person allein still. Nr. 3 und Nr. 5 laufen nicht: Niemand bekommt die Wirkung gezeigt, und sie wird nicht als Exposition geführt, obwohl PAM sie vorher festgehalten hat. Das Konto bleibt aktiv. | `LH-FA-10`; Vertrag: `open-iam:SPEC-675` Nr. 2 b), `open-iam:SPEC-677` Nr. 7 a) | `spec/specification.md` · „Bleibt danach nichts offen, gilt statt der Sperre“ (Z. 1406); `spec/specification.md` · „jede nicht bestätigte Wirkung einer beendeten Schutzmaßnahme“ (Z. 1428) | „Bleibt danach nichts offen und ist jede festgehaltene Wirkung bestätigt, gilt …“. Sonst geht es mit Sperre, Nr. 3 und Nr. 4 weiter | Zwei Korrekturen greifen nicht ineinander |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-523 | LOW | **Ergänzung, vom Vertrag abhängig.** Ob das Zurücksetzen selbst in **`HELD`** hängen bleibt, ist nicht sicher. Der neue Auftrag gilt als Erweiterung, wenn das Feld als `grants` geführt wird. Trägt das Ziel den Wert schon, ist nichts zu schreiben, und das Anhalten verbietet nur den Schreibaufruf; danach würde er durch Lesen `VERIFIED`. Der Vertrag sagt aber nicht, dass außer für `iam` vor dem Übergang nach `HELD` gelesen wird, und für `iam` geht ein rein erlaubender Auftrag ohne Aufruf dorthin. Liest die BLF nicht zuerst, kommt die Bestätigung nie, und der Fall aus F-515 besteht weiter. | Vertrag: `open-iam:SPEC-677` Nr. 6 und Nr. 7 a), `PRV-CT-94`, `open-iam:SPEC-988` Nr. 4 | `spec/specification.md` · „wartet auf die Bestätigung der BLF; sonst entstünde“ (Z. 1401) | Bei open-iam klären (Frage 1). Bis dahin als Grenze nennen: Bleibt der Auftrag in `HELD`, gilt der Ausweg wie beim Scheitern | Verhalten im Vertrag offen |
| F-524 | LOW | **Fehler, geringe Wirkung.** „Vorher“ lässt offen, ob das Zurücksetzen vor oder nach dem **bestätigten Anhalten** geschieht. Nach dem Anhalten kann es keinen Zugang öffnen, denn eine Erweiterung würde zurückgehalten. Davor schon: Hat der Betreiber den Ablauf im Ziel von Hand verkürzt, schriebe die BLF den späteren, zuletzt bestätigten Wert zurück. | `LH-FA-10`; Vertrag: `open-iam:SPEC-677` Nr. 6 | `spec/specification.md` · „Vorher setzt PAM jedes Begrenzungsfeld“ (Z. 1400) | „Nach dem bestätigten Anhalten und vor dem Ende des Bedarfs setzt PAM …“ | Reihenfolge mehrdeutig |
| F-525 | LOW | **Ergänzung.** War der nicht bestätigte Wert eine **Verengung**, gibt das Zurücksetzen sie auf. Fall: Eine Freigabe verkürzt den Ablauf, das Ziel weist den Wert ab. Nach dem Zurücksetzen verlangt die BLF wieder den späteren Ablauf und zeigt keinen offenen Entzug mehr. Die Personen sehen im Rest zwar den Zugang, wenn sein Entzug offen ist, aber nicht, dass er länger gilt als freigegeben. | `LH-FA-10`; Vertrag: `open-iam:SPEC-677` Nr. 1 a) | `spec/specification.md` · „Vorher setzt PAM jedes Begrenzungsfeld“ (Z. 1400); `spec/specification.md` · „die endenden Schutzmaßnahmen samt ihren nicht bestätigten“ (Z. 1414) | Den aufgegebenen Wert wie eine unbestätigte Schutzwirkung festhalten, im Rest zeigen und nach Nr. 5 als Exposition führen | Aufgegebene Begrenzung unsichtbar |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-526 | INFO | **Ergänzung.** Ein dritter Fall fehlt: Beim Sperren scheiterte die Lesung aus einem anderen Grund, etwa Zeitüberschreitung, oder sie scheitert jetzt. Auch dann sagt sie über die Absicherung nichts. Gemeint ist wohl, dass die Personen dann bestätigen dürfen. Ein Halbsatz genügt: „In jedem anderen Fall sagt sie nichts“. | `LH-FA-18` | `spec/specification.md` · „sie schon beim Sperren, sagt sie über den Weg der BLF nichts“ (Z. 1425) | Fall nicht genannt |

## Fragen an den User

1. **Rückfrage an open-iam zu F-523:** Liest die Bibliothek außer für `iam` das Ziel, bevor sie einen erweiternden
   Auftrag nach `HELD` stellt, und wird er `VERIFIED`, wenn das Ziel den Sollzustand schon zeigt? Willst du das dort
   klären lassen? Einfacher wäre, wenn der Vertrag einen Auftrag in `HELD` bei der Stilllegung mit Rest als nicht mehr
   ausführbar zählte; dann entfiele das Zurücksetzen ganz.
2. Offen bleibt die Frage zur Lockerung der Absicherung nach der Freigabe.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Ausfall der Zielinstanz | Regel und Ausnahme für `TRANSPORT_NOT_SECURED` passen zusammen |
| Verlorene Lease | Zuordnung und Berechtigung klar |
| Abbruch | Der Verweis auf Nr. 4 ist eindeutig |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen; Zeilenlänge vom Gate geprüft |

## Nicht geprüft

- Alles, was seit dem vorigen Report unverändert ist, außer wo eine Korrektur darauf wirkt.
- Die Umsetzung; es gibt noch keinen Code.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 3 |
| LOW | 3 |
| INFO | 1 |

## Verdikt

Vor dem Commit sind F-520, F-521 und F-522 zu beheben, je mit ein bis zwei Sätzen in Nr. 2. F-524 bis F-526 sind
Halbsätze und sollten mitgehen. F-523 hindert den Commit nicht, wenn die Grenze genannt ist.
