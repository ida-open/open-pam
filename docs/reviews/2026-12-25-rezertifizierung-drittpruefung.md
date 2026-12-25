# Review-Report: Drittprüfung des Entwurfs zur Rezertifizierung — 2026-12-25

**Review-Art:** Plan und Spezifikation — gezielte Nachprüfung zu F-763 bis F-771, gegen Lastenheft, Entscheidungen des
Users und die Hard Rules.

**Gegenstand** (Zweig `rezertifizierung-entwurf`, Basis `main` `b13605c`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `c0810f0da40710065cb76c1544f4397993667db62371abf3ff341da12c239bcf` |
| `docs/plan/adr/README.md` | `5c7393d4bd71fc9ab527240ddd8530efeabcd34b50e153e47e83666e5d2e7d77` |
| `spec/architecture.md` | `9996b94b2bfa99f4e3799d1feb5d5c7d7d30ddf3a34d3d449b562fe94c1c83dd` |
| `spec/specification.md` | `87a64cdd6b8647cf72f548bf6ea3fe0c645c56ab97610b43fe4ce93e86d045e1` |

ADR, Index und Architektur sind seit der Zweitprüfung unverändert. Alle Dateien waren zu Beginn und am Ende gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag mit den zwei neuen Entscheidungen, `git diff HEAD` und der Report
  `2026-12-25-rezertifizierung-zweitpruefung.md`
- Aus der Spezifikation LH-FA-15.a, `SPEC-097` bis `SPEC-100`, `SPEC-006`, `SPEC-034` und LH-FA-18.a, Schritte 4 und 6
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Stand der früheren Findings

| ID | Stand | Anmerkung |
|---|---|---|
| F-763 | behoben | Obergrenze steht da und entspricht der Entscheidung des Users |
| F-764 | behoben | Nur `APPROVAL` und `CONFIGURATION` zählen, Digest mit Ausnahmen. Hinweis: F-776 |
| F-765 | behoben | Laufender Notfall und Prüfungen des Wegs sind genannt |
| F-766 | behoben | Keine weitere Überprüfung, `END` nachholbar. Festhalten im Schema: F-774 |
| F-767 | behoben | Dieselbe Grenze wie beim Zurückziehen |
| F-768 | behoben | Auch für einen weiteren Plan; verlängern lässt sich die Frist so nicht |
| F-769 | behoben | Anzeige beim Vorlegen und Freigeben. Einzeln genannte Bindung: F-773 |
| F-770 | behoben | Wie entschieden. Welcher Antrag zählt: F-772; nicht lesbare Zuordnung: F-775 |
| F-771 | behoben | Begünstigte und vorlegende Person sind genannt |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| Bindung ohne BLF-Anteil und `blfVersion` | Geht auf. PAM legt auch sie bei der ersten Freigabe in der BLF vor, der Antrag nennt also `blfVersion`. Sie hat dort keine Klassen, die Ausnahmen sind leer |
| Spätere Anträge ohne `blfVersion` | Ändern die Ausnahmen nicht; der frühere Antrag bleibt maßgeblich: geht auf |
| Überfällige Notfallregel, dann `END` | Es gibt eine offene Überprüfung; die Regel ruht danach: geht auf |
| Überfällige Wechselregel oder Bindung, dann `END` | Beanstandet, keine weitere Überprüfung, Eskalation bis zum Zurückziehen, zur Stilllegung oder neuen Freigabe: geht auf |
| Überfällige Wechselregel, dann Bestätigung | In der neu eröffneten Überprüfung: geht auf |
| Störung, danach nicht lesbare Gruppe | Die Obergrenze gilt nur für das zweite Hindernis: geht auf |
| Text, Schemas, Codes und Personentabelle | Stimmen überein, bis auf F-774 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-772 | LOW | **Fehler.** Vom Bestätigen einer Bindung ist ausgeschlossen, wer den zuletzt freigegebenen Antrag gestellt hat. Das kann eine `CONFIRMATION` sein, die mit den Ausnahmen nichts zu tun hat. Fall: A beantragt die Freigabe mit Ausnahmen. Später stellt C eine `CONFIRMATION` für neue Nachweise, sie wird freigegeben. Jetzt darf A die eigenen Ausnahmen bestätigen, C dagegen nicht. Der Satz über die selbst vorgelegte Fassung hilft nicht sicher, weil eine Bindung in `SPEC-098` keine Fassung hat. | Entscheidung 2 dieser Runde; F-764 | `spec/specification.md` · „begünstigt; sie bestätigt jede Person, die der Plan nennt, außer der“ (Z. 1276) | Denselben Antrag nehmen, der auch für die Frist zählt: „außer der, die den zuletzt freigegebenen Antrag der Art `APPROVAL` oder `CONFIGURATION` gestellt hat“, dazu die des Antrags, aus dem die Ausnahmen stammen. Frage 1 | Antrag |
| F-773 | LOW | **Fehler.** Nach einer Nachfolge erfasst ein Plan die neue Bindung nicht, wenn er die alte einzeln nennt. Zugleich übersetzt PAM den Umfang der Pläne. Für eine Bindung ist die Zuordnung eindeutig, und ob der Eintrag sie über `bindingId` oder `objectId` nennt, sollte nichts ändern. Fall: Ein Plan nennt genau eine Bindung wegen ihrer Ausnahmen. Nach der Nachfolge überprüft sie niemand mehr, bis jemand auf die Anzeige hin den Plan ändert. | Entscheidung 4 der zweiten Runde; LH-FA-18.b, „Nachfolge“ | `spec/specification.md` · „neue Bindung, außer er nennt das alte Objekt einzeln“ (Z. 1329) | „… außer er nennt eine nicht übersetzte Regel einzeln. Nennt er die alte Bindung, tritt die neue an ihre Stelle.“ | Nachfolge |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-774 | INFO | **Ergänzung.** Wie PAM ein nachgeholtes `END` festhält, ist offen: Die Überprüfung ist `LAPSED`, eine neue entsteht nicht. Davon hängt ab, ob die Ausnahme für den Notfall noch gilt. Vorschlag: „Mit dem nachgeholten `END` wechselt die Überprüfung in `suspendedBy` von `LAPSED` zu `ENDED`.“ | `SPEC-098` | `spec/specification.md` · „darf eine prüfende Person `END` nachholen“ (Z. 1317) | Zustand |
| F-775 | INFO | **Ergänzung.** Nach „Zuordnung nicht lesbar“ lehnt PAM das Bestätigen einer Überprüfung ab, wenn ein an der Bindung begünstigter Workload keine lesbare Zuordnung hat. In LH-FA-15.a ist durch eine Bindung aber niemand begünstigt. Wörtlich genommen, wird die Bindung ohne Grund überfällig. Vorschlag: in der Liste „das Bestätigen einer Überprüfung, außer der einer Bindung“. | LH-FA-18.a; Entscheidung 2 dieser Runde | `spec/specification.md` · „und Zurückziehen eines Überprüfungsplans, das“ (Z. 1820) | Zuordnung |
| F-776 | INFO | **Ergänzung.** Die Ausnahmen zeigt PAM nur vollständig, wenn ein Plan die Bindung schon erfasst. Kommt der Plan kurz nach einer Freigabe ohne diese Anzeige, zählt sie trotzdem als Beginn der Frist; die erste Überprüfung kommt ein `interval` später. Vorschlag: die Ausnahmen immer vollständig zeigen. | F-764 | `spec/specification.md` · „die geltenden Ausnahmen vollständig, wenn ein Plan die Bindung erfasst“ (Z. 1248) | Bindung |

## Fragen an den User

1. **Welcher Antrag zählt beim Bestätigen einer Bindung? (F-772)** Entschieden ist: ausgeschlossen ist, wer den zuletzt
   freigegebenen Antrag gestellt hat. Soll dabei eine reine Bestätigung (`CONFIRMATION`) außer Betracht bleiben? Mein
   Vorschlag: ja. Sonst darf nach der nächsten Routinebestätigung bestätigen, wer die Ausnahmen beantragt hat.

## Nicht geprüft

- Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).
- Absätze, die seit der Zweitprüfung unverändert sind, nur im Zusammenspiel.

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 2 |
| INFO | 3 |

## Verdikt

Bereit für den Commit. F-772 und F-773 sind je ein Satz und sollten vorher mitgehen, F-772 nach der Antwort auf Frage 1.
Werden sie wie vorgeschlagen umgesetzt, ist keine weitere Prüfrunde nötig. Die INFO-Findings sind freigestellt.
