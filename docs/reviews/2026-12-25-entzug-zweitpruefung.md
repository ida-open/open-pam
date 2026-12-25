# Review-Report: Zweitprüfung zu Bereitstellung, Entzug und Sollzustand — 2026-12-25

**Review-Art:** Plan und Spezifikation — Nachprüfung zu F-777 bis F-791, gegen Lastenheft, Entscheidungen des Users und
die Hard Rules.

**Gegenstand** (Zweig `entzug-entwurf`, Basis `8255918`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `2533b0579e7e4941bf3257bdfee6f2b387c763a4c4582bc51ae67e5d3ecffeed` |
| `docs/plan/adr/README.md` | `41935de13c16cca75a5809b5bf1cfe03dbb26ad7c98a781f57f40c0f7f33d9a3` |
| `spec/architecture.md` | `4af5b689cb4fd1c45047125bb5fab992ea2c68210c1998a7421f10958810a644` |
| `spec/specification.md` | `9f9e1eea009e778953162cea57431284cbda3246aa8e2fb81cd4721f1a40440e` |

ADR, Index und Architektur sind seit der ersten Prüfung unverändert. Alle Dateien waren zu Beginn und am Ende gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag mit den zwei neuen Entscheidungen, `git diff HEAD` und der Report `2026-12-25-entzug-entwurf.md`
- Aus der Spezifikation LH-FA-04.a, 10.a, 11.a, `SPEC-077`, `SPEC-078`, `SPEC-086`, `SPEC-088`, `SPEC-090`, `SPEC-101`
  bis `SPEC-107` und die berührten Stellen in LH-FA-02.a, 03.a, 06.a, 08.a, 09.a, 15.a, 18.a und 18.b
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Stand der früheren Findings

| ID | Stand | Anmerkung |
|---|---|---|
| F-777 | behoben | Ableitung nimmt `WITHDRAWING` und `WITHDRAWN` aus; Beleg, Frist und Eskalation wie beim Entzug. Überlebendes: F-793 |
| F-778 | behoben | Nur Prüfbares zählt, keine Ausgabe, Belegung hindert nur die einzelne Nutzung |
| F-779 | im Kern behoben | Kein Konflikt mit der Verlängerung mehr, Überschneidung genannt. Ende des alten Grants: F-792 |
| F-780 | behoben | Vorrang steht in LH-FA-02.a und LH-FA-10.a |
| F-781 | behoben | An allen drei Arten, leer nur mit Nachweis. Externe Nutzung: F-794 |
| F-782 | behoben | Übergang nennt Sperren und Entzüge. Neuaufbau: F-795 |
| F-783 | behoben | Umfang entspricht „begünstigt“ |
| F-784 | im Kern behoben | Vergleich mit überschneidenden Fenstern, Wiederholung beim Beginn. Rest: F-796 |
| F-785 | behoben | Strengstes gilt; Notfall wie entschieden; `CAPABILITY_RESTRICTED` geregelt |
| F-786 | behoben | Beide Übergänge stehen da; `readyAt` unterscheidet sie auch nach einem Absturz |
| F-787 | behoben | Meldung, Warnung und Ausweg genannt |
| F-788 | behoben | Wie entschieden, auch für die Vertretung |
| F-789 | behoben | Zu kurze Fenster werden abgewiesen |
| F-790 | behoben | Alle vier Stellen |
| F-791 | behoben | `combined` und Abweisung |

## Entscheidungen dieser Runde

| Nr. | Umsetzung |
|---|---|
| 1, laufender Notfall | Umgesetzt für Herausgabe und Sitzung; bei einem bereitgestellten Recht gilt die Abbildung |
| 2, Unfertiges einer gesperrten Person | Umgesetzt; ein schon entstandener Grant in `SCHEDULED` hat gewirkt und bleibt |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| Widerruf während einer Rücknahme | Mit dem Ende gilt allein der Entzug, in derselben Transaktion; der Bedarf ist schon entfallen: geht auf, Frist: F-797 |
| Absturz während Versuch oder Rücknahme | Stand, Beginn und Frist sind festgehalten: geht auf |
| Neuer Versuch, während die Rücknahme läuft | Beginnt erst nach dem Beleg: geht auf, Überlebendes: F-793 |
| `survivors` der Notfallregel und Bereitschaft | Nur was offen ist, hält das Ziel auf; wer freigibt, sieht es. Besser als mein Vorschlag, pauschal `UNKNOWN` anzunehmen |
| Bestand an Regeln | Es gibt noch keine Installation; das Feld ist Pflicht für jede neue Fassung |
| Entzugsvorgabe vor Neubewertung | Geht auf; eine neue Bedingung aus einer geänderten Vorgabe beendet den Grant weiterhin, denn das ist kein Wegfall |
| Ruhende Abbildung | Ihre Entzugsvorgabe gilt für bestehende Grants weiter; `endGrants` geht vor: geht auf |
| Konfliktprüfung und Kette | Mehrere Verlängerungen hintereinander überschneiden sich nur mit der nächsten: geht auf |
| Kurze Fenster, Zeitabweichung | Geht auf |
| Schemas, Codes, Architektur, ADR | Stimmen mit dem Text überein |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-792 | MEDIUM | **Fehler: Offen ist, wann die Verlängerung den alten Grant beendet, und davon hängt ab, ob der Zugang abbricht.** Beide Fenster sollen sich jetzt überschneiden. Der alte Grant endet mit `SUPERSEDED`, wenn die Verlängerung ihn ersetzt; geschieht das mit deren Beginn, beendet PAM seine Sitzungen und widerruft seine Leases, denn beides hängt am Ende des Grants. Fall: Ein Grant läuft bis 12 Uhr, die Verlängerung ab 11 Uhr. Um 11 Uhr bricht die laufende Sitzung ab, eine Stunde früher als ohne Verlängerung. Eine neue ist erst möglich, wenn die Verlängerung bereit ist. Scheitert deren Bereitstellung, fehlt der Zugang ganz, obwohl der alte Grant bis 12 Uhr genehmigt war. | LH-FA-03.a, „Verlängern“ (ohne Unterbrechung) | `spec/specification.md` · „`SUPERSEDED` nennt einen Grant, den seine Verlängerung ersetzt hat“ (Z. 4509); `spec/specification.md` · „`ACTIVE` ist. Bis dahin gilt das alte. Ohne Unterbrechung bleibt der Zugang deshalb nur, wenn sich beide Fenster“ (Z. 318) | „Der alte Grant bleibt bis zu seinem eigenen Ende `ACTIVE`; ist die Verlängerung dann bereit, endet er mit `SUPERSEDED`, sonst mit `EXPIRED`. Seine Sitzungen und Leases enden mit ihm, neue beginnen unter der Verlängerung.“ Der gemeinsame Teil bleibt durch beide Bedarfe bestehen, auch wenn die Bereitstellung der Verlängerung zurückgenommen wird. In der Kette zählt die Überschneidung schon einmal. Wer eine Sitzung ohne Abbruch braucht, öffnet rechtzeitig eine neue | Verlängerung |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-793 | LOW | **Fehler.** Für die Rücknahme gelten die Belege des Entzugs, also auch Überlebendes. Ein neuer Versuch beginnt erst, wenn sie belegt ist. Fall: Eine Rolle war bereitgestellt, der zweite Teil scheiterte. Für die Rolle steht `UNKNOWN` in `survivors`. Die Rolle ist entzogen, das Hindernis behoben, aber PAM beginnt nicht von selbst neu, bis zwei Personen etwas feststellen. Endet der Grant vorher, sagt der Text auch nicht, ob dieses Überlebende in den Entzug eingeht. | Entscheidung 1 der ersten Runde | `spec/specification.md` · „Der Grant bleibt gültig. Ist die Rücknahme belegt, beginnt PAM von selbst neu“ (Z. 298) | „Für den neuen Versuch genügt, dass das Fehlen der Rechte belegt ist. Überlebendes bleibt gemeldete Exposition und geht mit dem Ende des Grants in dessen Entzug ein.“ Schutz geht dabei nicht verloren, denn der Grant ist weiter gültig | Rücknahme |
| F-794 | LOW | **Fehler.** Bei einer gemeldeten externen Nutzung zählt Überlebendes nicht. Sie hat keinen Grant und damit keinen Entzug; mit dem Wechsel des genannten Kontos ist sie `CLEARED`. `survivors` der Notfallregel beschreibt nur den Weg über PAM. Fall: Jemand nutzt den Weg außerhalb von PAM und öffnet eine Sitzung. Das Passwort wird gewechselt, das Notfallziel ist wieder `FREE`, die Sitzung läuft weiter. | `LH-FA-10`; `SPEC-078` | `spec/specification.md` · „möglichen Wechsel, dass zwei Personen das Ende festgestellt haben“ (Z. 4294) | „Bei externer Nutzung gilt Überlebendes als `UNKNOWN`, außer der Weg außerhalb von PAM (`externalPath`) nennt es selbst. `CLEARED` verlangt dann auch dafür zwei Feststellungen.“ Das verzögert die Bereitschaft nur, wenn das Konto das Notfallziel ist; Frage 1 | Externe Nutzung |
| F-795 | LOW | **Fehler.** Ein Neuaufbau hebt die Sperre einer Ressource weiter unbemerkt auf. Er ist keine Nachfolge, nichts geht auf die neue Bindung über, und `ResourceRef` nennt die alte. Fall: Ein Server ist gesperrt, seine Bindung wird neu aufgebaut. Danach sind Anträge für ihn möglich, und niemand hat die Sperre gesehen. | Entscheidung 6 der ersten Runde | `spec/specification.md` · „**Neue Bindung freigeben** nach LH-FA-18.a. Eine stillgelegte Bindung zählt“ (Z. 2786); `spec/specification.md` · „Zugangssperren, offene Entzüge und die Bindungen in `survivors` gehen im Übergang auf die“ (Z. 1373) | PAM zeigt beim Vorlegen und Freigeben der neuen Bindung jede bestehende Zugangssperre an Ressourcen stillgelegter oder gerade abgelöster Bindungen derselben Zielinstanz. Von selbst übertragen kann es sie nicht, weil es hier keine Zuordnung gibt | Neuaufbau |
| F-796 | LOW | **Fehler.** Beim Beginn soll ein Grant mit einem Konflikt warten. LH-FA-02.a, „Beginn“ beendet ihn aber bei jeder nicht bestandenen Prüfung, die kein vorübergehendes Hindernis ist, und der Konflikt steht nicht in jener Liste. | LH-FA-02.a; `LH-FA-11` | `spec/specification.md` · „wartet er, und PAM wiederholt sie. Jede andere nicht bestandene Prüfung beendet ihn“ (Z. 102) | Dort ergänzen: „oder ein unvereinbarer Bedarf (LH-FA-11.a)“. Nicht in die Liste unter „Neubewertung“, denn ein laufender Grant ist davon nicht betroffen | Konflikt |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-797 | INFO | **Ergänzung.** Endet ein Grant während oder nach einer Rücknahme, übernimmt `SPEC-102`. Zwei Angaben fehlen: Die Frist begänne neu, sodass ein hängender Zugang bis zur doppelten `maxRevocationTime` nicht als überfällig gilt; und für ein schon zurückgenommenes Recht passt kein `notRequiredReason`. Vorschlag: Die offene Maßnahme behält ihr früheres `dueBy`, das belegt Zurückgenommene geht als `CONFIRMED` ein. | `SPEC-101`, `SPEC-102` | `spec/specification.md` · „seinem Ende gilt allein `SPEC-102`“ (Z. 4596) | Übergabe |

## Fragen an den User

1. **Externe Nutzung eines Notfallwegs (F-794).** Soll sie erst als aufgeräumt gelten, wenn auch für mögliche
   Sitzungen und Token zwei Personen das Ende festgestellt haben? Mein Vorschlag: ja, außer die Notfallregel belegt für
   diesen Weg, dass nichts überlebt. Ist das Konto zugleich das Notfallziel, ist der Weg so lange nicht bereit.

## Nicht geprüft

- Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 1 |
| LOW | 4 |
| INFO | 1 |

## Verdikt

Noch nicht bereit für den Commit, aber nah daran. F-792 ist vorher zu beheben und braucht keine neue Entscheidung.
F-793, F-795 und F-796 sind je ein bis zwei Sätze und sollten mitgehen, F-794 nach der Antwort des Users. F-797 ist
freigestellt. Danach genügt eine gezielte Nachprüfung der geänderten Absätze.
