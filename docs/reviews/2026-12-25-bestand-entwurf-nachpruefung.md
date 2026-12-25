# Review-Report: Nachprüfung zu effektiven Rechten und Bestandsaufnahme — 2026-12-25

**Review-Art:** Plan und Spezifikation — Bearbeitung von F-903 bis F-912 aus
[2026-12-25-bestand-entwurf-zweitpruefung.md](2026-12-25-bestand-entwurf-zweitpruefung.md) in der Spezifikation, gegen
Lastenheft, Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `bestand-entwurf`, Basis `1e83bc5`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `2a19c21a23b351aae525347c07465cc227bd16ad1e2bf58d0b62e726f5397cf2` |
| `docs/plan/adr/README.md` | `0f0a29f1acf984d949cf6f03f6df53866e94ddd0d384e15bde1d8a0c082d1e0d` |
| `spec/architecture.md` | `f33c6d902c114b9d71feef63af739f2f55e4b5fc4cad25f063f2f542dabaeb4d` |
| `spec/specification.md` | `4dda0f76d1a33ddba968beb1c2de52f11ee0853ba86bdb27bd3bfb4151bf86f7` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag, die Entscheidungen des Users, der Report der Zweitprüfung
- LH-FA-02.a („Neubewertung“, „Nachfolge einer Bindung“), 05.a, 09.a („Beenden“), 14.a, 18.b (Nachfolge), `SPEC-034`,
  `SPEC-077`, `SPEC-088`, `SPEC-090`, `SPEC-116` und `SPEC-122` bis `SPEC-124`; aus LH-FA-07.a und 17.a die berührten
  Absätze
- Aus open-iam am Stand `061dc64fe` `BindingSuccession`, `ClassSuccession` und `PTC-CT-08`
- Die drei Fragen sind noch nicht entschieden. Geprüft ist die Umsetzung meiner Vorschläge, zu Frage 1 der geänderte.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Stand F-903 bis F-912

| ID | Stand | Hinweis |
|---|---|---|
| F-903 | behoben | Es zählt allein `privileged`; `EFFECTIVE` und `LIST` liefern dieselbe Menge |
| F-904 | behoben | `known` wird beim Freigeben geprüft; bei einer Nachfolge F-916 |
| F-905 | behoben | Im Grant steht die konkrete Ressource |
| F-906 | behoben | Deckung und `ResourceRef` sind eindeutig |
| F-907 | teilweise behoben | Der Weg über `succession` trägt; Rest F-913 bis F-916 |
| F-908 | im Kern behoben | Wechsel der Art: F-917 |
| F-909 | behoben | LH-FA-04.a verweist für den neuen Versuch auf LH-FA-05.a |
| F-910 | behoben | Komma: F-920 |
| F-911 | behoben | — |
| F-912 | behoben | — |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| `succession` neben `replaces` | Richtig getrennt: `BindingSuccession` ist ein Typ der BLF ohne Platz dafür |
| „Übergang“ in LH-FA-18.b | F-913 bis F-915 |
| LH-FA-06.a | Kein Widerspruch: Offene Übergaben und Leases sind vor der Nachfolge beendet |
| LH-FA-07.a | Kein Widerspruch: Die Kennung des verwalteten Credentials ist von `accounts` unabhängig |
| Adapter ohne `RIGHTS_OBSERVATION`: `conveys` | Sinnvoll: Es beschreibt die Abbildung; PAM zeigt die Namen als unbekannt |
| … `known` | Entfällt mit `RightsDecl`; `RIGHTS_BOUNDED` ist dort ohnehin nicht möglich |
| … `accounts` | Sinnvoll und nötig für den Entzug; Stabilität: F-918 |
| … Nachfolge | Nach dem Wortlaut gesperrt: F-916 |
| Fehlendes Konto bei der Nachfolge | Grant endet; der Entzug geht auf die neue Bindung über. Kann sie ihn nicht belegen, gilt „Fehlen im Ziel feststellen“ |
| `SPEC-116`, `targets` | Nennt das Konto; nach einer Nachfolge fehlt der Eintrag: F-919 |
| Neue Grants während der Nachfolge | Entstehen nicht (`BINDING_RETIRING`); endende: F-915 |
| Erweiterung gegenüber dem Lastenheft | Keine |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Alle vier sind Fehler und betreffen die Nachfolge einer Bindung.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-913 | MEDIUM | **Fehler.** Die Übersetzung der Konten kann zwei verschiedene Konten für dasselbe halten. PAM liest für den Empfänger das Konto an der neuen Bindung und setzt es an die Stelle des festgehaltenen. Ob dieses ihm noch gehört, prüft es dabei nicht. Fall: Alice ist kurz vorher von `a7` auf `a9` umgezogen, `a7` hat jetzt Bob. PAM trägt `a7` zu `a9` ein. Der Grant gilt danach für `a9`; das Recht an `a7` besteht weiter, Bob nutzt es, und kein Entzug nennt es. | `LH-FA-10`; F-888, F-907 | `spec/specification.md` · „PAM liest deshalb vor der Freigabe für jeden Empfänger das Konto an der neuen Bindung“ (Z. 420); `spec/specification.md` · „ordnet jedem Namen in `conveys` und jeder Kennung in `accounts` der alten Bindung die der neuen zu“ (Z. 4055) | „PAM fragt unmittelbar nacheinander an beiden Bindungen. Übersetzt wird nur, wenn das festgehaltene Konto an der alten noch allein dem Empfänger gehört und er an der neuen genau eines hat; sonst endet der Grant mit dem Übergang.“ `SPEC-122` ruft den alten Adapter nicht auf, das geht also auch, wenn er gesperrt ist | Nachfolge |
| F-914 | MEDIUM | **Fehler.** Bei einem Recht, das die BLF bereitstellt, ist nicht gesagt, was die neue Kennung im Bedarf bewirkt. Die BLF übersetzt bei einer Ablösung nur Klassen, Felder und Schlüssel; Mitglieder bleiben, und `PTC-CT-08` verlangt, dass der neue Adapter dieselben liest. PAM leitet den Sollzustand aber bei jeder Änderung neu aus den Grants ab. Fall: Der Grant nennt nach dem Übergang die neue Kennung, und PAM nimmt sie als Mitglied. Dann verlangt der nächste Auftrag ein neues Mitglied und entfernt das alte, obwohl beide dasselbe Konto sind; der Zugang fällt aus, oder der Auftrag scheitert. | `open-iam:SPEC-675` (`ClassSuccession`), `PTC-CT-08`; LH-FA-11.a, „Ableiten“ | `spec/specification.md` · „sowie die Namen und Kennungen in `parts` und `accounts`“ (Z. 5107); `spec/specification.md` · „leitet ihn bei jeder Änderung vollständig neu ab, nie aus dem Istzustand“ (Z. 1520) | In `SPEC-034`: „`accounts` gilt für `SPEC-122` und `SPEC-123`. Das Mitglied, unter dem ein Bedarf das Konto nennt, bleibt bei einer Nachfolge gleich; das belegt `PTC-CT-08`.“ In `GrantAccount` das Mitglied neben der `accountKey` festhalten, wenn beide verschieden sein können | Nachfolge |
| F-915 | MEDIUM | **Fehler.** Ein endender Grant kann die Freigabe der Nachfolge verhindern. `succession` gehört zum Inhalt des Antrags, und PAM vergleicht unmittelbar vor der Wirkung jeden Inhalt mit dem tatsächlichen Stand. Für offene Entzüge gibt es dafür eine Ausnahme, hier nicht. Fall: Zwischen Stellen und Freigabe endet einer von 200 Grants, oder eine Zuordnung ändert sich. Der Antrag ist `STALE`, der nächste ebenso. Beim gesperrten Adapter warten so lange alle Entzüge. | LH-FA-18.a, Schritt 6, „Prüfen“; LH-FA-18.b | `spec/specification.md` · „`succession` steht nur bei einer Nachfolge“ (Z. 4054); `spec/specification.md` · „Weicht einer ab oder ist die antragstellende Person nicht mehr berechtigt“ (Z. 2215) | „Erfasst sind die Konten nicht beendeter Grants. Endet einer oder ändert sich eine Zuordnung bis zur Freigabe, bleibt der Antrag gültig: PAM liest unmittelbar vorher neu, zeigt der freigebenden Person jede Abweichung und jeden Grant, der dadurch endet, und hält beides mit der Freigabe fest.“ | Nachfolge |
| F-916 | MEDIUM | **Fehler.** Die Regel für Rechtenamen sperrt Nachfolgen, die möglich sein müssen. Fall 1: Der neue Adapter bietet `RIGHTS_OBSERVATION` nicht an. Dann führt er keine Namen, zu keinem Namen aus `conveys` gibt es also einen neuen, und die Nachfolge ist nicht freigebbar, auch wenn kein Grant `RIGHTS_BOUNDED` verlangt. Für einen dauerhaft gesperrten Adapter ist sie aber der Regelweg. Fall 2: Der Name steht nur in einer Notfallregel. Diese übersetzt PAM nicht, und eine Abbildung zum Zurückziehen gibt es nicht. Außerdem ist die Zuordnung nur eins zu eins und ohne Klasse: `ADMIN` kann in zwei Klassen anders heißen, und ein altes Recht kann zweien entsprechen. | Entscheidung 3; F-904; LH-FA-18.b, „Dauerhaft gesperrter Adapter“ | `spec/specification.md` · „Fehlt ein Name aus `conveys`, ist die Nachfolge nicht freigebbar“ (Z. 4055); `spec/specification.md` · „Herausgabe-, Sitzungs- und Notfallregeln übersetzt PAM nicht“ (Z. 141) | Wie beim Freigeben einer Abbildung: „Fehlt eine Zuordnung oder kennt der neue Adapter den Namen nicht (`known`), bleibt er unverändert, und PAM zeigt es. Nur bei einer Abbildung mit `RIGHTS_BOUNDED` ist die Nachfolge dann nicht freigebbar, bis sie zurückgezogen ist.“ Erfasst sind übersetzte Abbildungen und laufende Grants. Als Typ `rights: List<RightSuccession { class: Text, from: Text, to: Set<Text> }>` | Nachfolge |

## Findings — LOW

Alle vier sind Fehler.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-917 | LOW | **Fehler.** An einem Betriebskonto wechselt ein Befund mit jedem Grant die Art, und die Hinnahme endet jedes Mal. Was über `conveys` hinausgeht, ist `FOREIGN`; gilt gerade ein Grant, trifft auch `EXCESSIVE` zu und geht vor. Fall: Ein zusätzliches Recht von `root` ist bis Monatsende hingenommen. Morgens beginnt ein Grant, die Art wechselt, die Hinnahme endet, und PAM eskaliert wieder. | Entscheidung 4; F-908 | `spec/specification.md` · „Was darüber hinausgeht, ist `FOREIGN`“ (Z. 1588); `spec/specification.md` · „Ändert sich die Art oder wem das Konto zugeordnet ist, endet die Hinnahme“ (Z. 1602) | „Was darüber hinausgeht, ist an diesen Konten und Rollen immer `FOREIGN`, auch während ein Grant gilt.“ Die Prüfung eines Grants mit `RIGHTS_BOUNDED` bleibt davon unberührt | Einordnung |
| F-918 | LOW | **Fehler.** Ob Kontokennungen stabil sind, steht allein in `RightsDecl`, und die gibt es nur mit `RIGHTS_OBSERVATION`. Fall: Ein Adapter ohne Rechteabfrage stellt Rechte bereit, und sein Ziel vergibt nur Namen, die es später neu vergibt. Niemand sagt das; PAM hält den Namen als stabile Kennung fest und erkennt eine Neuvergabe nicht. | Entscheidung 3; `SPEC-122` | `spec/specification.md` · „nennt der Adapter das in `RightsDecl`, und die Zuordnung gilt dort als nicht lesbar“ (Z. 5432) | Die Angabe je Klasse ins Profil neben `rights` legen, unabhängig von `RIGHTS_OBSERVATION`. Fehlt sie, zeigt PAM das beim Freigeben der Bindung | Vertrag |
| F-919 | LOW | **Fehler.** Nach einer Nachfolge passt der Prüfwert im Wiederherstellungsprotokoll nicht mehr zum Grant. Der Übergang ändert Bindung, `parts` und `accounts`; einen Eintrag dafür nennt die Tabelle in LH-FA-17.a nicht, nur Beginn und vorzeitiges Ende. Fall: Nachfolge im März, Sicherung im April, Restore im Mai. Der wiederhergestellte Grant weicht vom Eintrag ab, gilt als nicht belegt und endet; ebenso jede übersetzte Abbildung. Das galt für die Bindung schon vorher, ich habe es dort übersehen. | `LH-FA-17`; `SPEC-116` | `spec/specification.md` · „Beginn der Geltung mit Empfänger, Zeitfenster, Prüfwert und jedem Teil“ (Z. 2001); `spec/specification.md` · „Nicht belegt, oder der Prüfwert weicht ab“ (Z. 2095) | In der Tabelle bei Grant und bei Vorgabe, Abbildung und Plan: „Übergang bei einer Nachfolge mit neuem Prüfwert, bei einem Grant auch mit den neuen Teilen“ | Restore |
| F-920 | LOW | **Fehler.** In „Beenden“ fehlt nach „anordnet“ das Komma; ohne es ist der Satz mit den Gründen für das Ende schwer zu lesen. | LH-FA-09.a | `spec/specification.md` · „das anordnet die Person ihre Berechtigung verliert“ (Z. 1311) | „… das anordnet, die Person ihre Berechtigung verliert oder …“ | Text |

## Findings — INFO

Keine.

## Fragen an den User

Keine neuen. Offen sind weiter die drei Fragen aus Erst- und Zweitprüfung.

## Nicht geprüft

- Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 0 | 0 | 0 |
| MEDIUM | 4 | 4 | 0 |
| LOW | 4 | 4 | 0 |
| INFO | 0 | – | – |

## Verdikt

Der Vergleich der Rechte, der Ablauf beim Bereitstellen und die Regeln für Befunde tragen jetzt. Offen ist allein die
Nachfolge einer Bindung: Zuerst F-913 (Recht bleibt am Konto einer anderen Person), dann F-914 bis F-916. Danach genügt
ein Gegenlesen dieser Stellen.
