# Review-Report: Entwurf zu Bereitstellung, Entzug und Sollzustand — 2026-12-25

**Review-Art:** Plan und Spezifikation — Entwurf zu LH-FA-04, LH-FA-10 und LH-FA-11 in Spezifikation, Architektur und
[ADR-0001](../plan/adr/0001-modulschnitt.md), gegen Lastenheft, Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `entzug-entwurf`, Basis `8255918`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `2533b0579e7e4941bf3257bdfee6f2b387c763a4c4582bc51ae67e5d3ecffeed` |
| `docs/plan/adr/README.md` | `41935de13c16cca75a5809b5bf1cfe03dbb26ad7c98a781f57f40c0f7f33d9a3` |
| `spec/architecture.md` | `4af5b689cb4fd1c45047125bb5fab992ea2c68210c1998a7421f10958810a644` |
| `spec/specification.md` | `5d3662722445420754e55d20b02cc9a86d3247c353b361e40249ae71bf085b69` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag mit den acht Entscheidungen des Users, `git diff HEAD`, `AGENTS.md`, aus `spec/lastenheft.md`
  LH-FA-04, 05, 10, 11 und LH-QA-04, 05, 10
- Aus der Spezifikation die neuen Abschnitte, `SPEC-101` bis `SPEC-107` und die berührten Stellen in LH-FA-02.a, 03.a,
  06.a bis 09.a, 18.a und 18.b
- Aus open-iam die Löschfreigabe in SPEC-675 Nr. 2 c)
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Entscheidungen des Users

| Nr. | Umsetzung |
|---|---|
| 1 | Umgesetzt; Ableitung und Beleg der Rücknahme: F-777, Übergänge: F-786 |
| 2 | Umgesetzt; Verlängerung bei hartem Ende: F-779 |
| 3 | Umgesetzt; `maxGrantWait` wartet auf andere Grants und bleibt eskalierte Exposition, das ist kein Aufschub |
| 4 | Umgesetzt, aber von der Neubewertung überstimmt: F-780; Geltung: F-785 |
| 5 | Umgesetzt für bereitgestellte Rechte, nicht für Herausgaben: F-781 |
| 6 | Umgesetzt; Nachfolge: F-782, Aufheben: F-787 |
| 7 | Umgesetzt; Unfertiges: F-788 |
| 8 | Umgesetzt; Umfang: F-783 |

## Lastenheft

| Anforderung | Ergebnis |
|---|---|
| LH-FA-04, Beginn und Ausfall vor Ablauf | Geht auf; Bereitschaft: F-778 |
| LH-FA-04, hartes Ende nicht durchsetzbar | Grant entsteht nicht: geht auf |
| LH-FA-04, verspätete Wirkung und relative Laufzeit | Geht auf |
| LH-FA-05, vorhandene Rechte | Anzeige ja, Blockieren fehlt: F-791 |
| LH-FA-10, Widerruf, Ziel nicht erreichbar, Erfolg ohne Nachweis | Geht auf |
| LH-FA-10, abgeleitetes Token bleibt gültig | Nur für `PROVISIONED`: F-781 |
| LH-FA-10, vier Zustände, nicht nötige Maßnahmen begründet | Geht auf |
| LH-FA-11, gemeinsamer Bedarf und Wegfall eines Bedarfs | Geht auf |
| LH-FA-11, unvereinbare Vorgaben | Lücke bei künftigen Grants: F-784 |
| LH-QA-04, 05, 10 | Gehen auf; kurze Fenster: F-789 |
| Zugangssperre | Gedeckt: Das Lastenheft nennt Sicherheitsereignisse, das Verhindern neuer Zugriffe und Sicherheitsmaßnahmen im autorisierten Umfang. Dass die Person auch nicht mehr genehmigt, folgt aus Entscheidung 7 |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| Rücknahme und BLF | Ausführbar: PAM lässt den Bedarf entfallen, bei Klassen mit `REMOVE` mit Löschfreigabe; ein neuer Bedarf beendet diese |
| Sperre der Bindung während einer Rücknahme | Einschränkende Aufträge laufen weiter: geht auf |
| Beenden durch eine Sperre und noch nicht begonnene Verlängerung | Endet mit: geht auf |
| Neue Notfälle an einer gesperrten Ressource | Erst nach dem Wechsel der Credentials und dem Aufräumen möglich; das folgt aus LH-FA-07.a und 09.a |
| Andere Identität derselben Person | Die Sperre hängt an `personId`: geht auf |
| Workload der gesperrten Person | Wird angezeigt und einzeln gesperrt; sie selbst handelt nicht mehr für ihn |
| Zwei Prozesse, Absturz | Ende und Entzug in einer Transaktion, je Grant ein Entzug: geht auf |
| Restore | Entzüge und Sperren sind im Abgleich, eine verlorene Sperre wird wieder gesetzt: geht auf |
| „Zuordnung nicht lesbar“ | Satzfehler behoben, Aufheben aufgenommen |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-777 | MEDIUM | **Fehler: Die Rücknahme widerspricht der Ableitung des Sollzustands.** Nach „Unvollständig“ nimmt PAM Teile zurück, der Grant bleibt `ACTIVE`. Der Sollzustand ist aber die Vereinigung aller Bedarfe von Grants in `ACTIVE` und wird bei jeder Änderung vollständig neu abgeleitet. Fall: PAM nimmt eine Mitgliedschaft zurück; kurz darauf ändert sich ein anderer Grant an der Ressource, und die Ableitung stellt sie wieder her. Der Empfänger hat Zugang im Ziel, obwohl der Grant nicht bereit ist. Außerdem gibt es für die Rücknahme keinen Entzug: `SPEC-102` kennt nur Enden eines Grants. Scheitert sie, bleibt `WITHDRAWING` ohne Frist, Exposition und Eskalation. | Entscheidung 1; `LH-FA-11`, `LH-FA-10` | `spec/specification.md` · „Der Sollzustand einer Ressource ist die Vereinigung aller Bedarfe von Grants in `ACTIVE`“ (Z. 1365); `spec/specification.md` · „nimmt PAM die schon bereitgestellten Teile zurück, die Zugang geben“ (Z. 289) | „… aller Bedarfe von Grants in `ACTIVE`, deren Bereitstellung nicht `WITHDRAWING` oder `WITHDRAWN` ist; von diesen zählt nur, was keinen Zugang gibt, etwa Begrenzungen.“ Und: „Für die Rücknahme gelten Belege, `maxRevocationTime` und Eskalation wie für einen Entzug; bis zum Beleg ist sie verbleibende Exposition.“ PAM beginnt erst neu, wenn die Rücknahme belegt ist | Rücknahme |
| F-778 | MEDIUM | **Fehler: Ein Grant mit Herausgabe oder Sitzung wird nie bereit.** Für `RELEASE` und `SESSION` verlangt „Bestätigen“ alle Voraussetzungen aus LH-FA-06.a, Schritt 2 und 3, oder LH-FA-08.a, Schritt 2. Diese gibt es zum Teil erst bei einer Anforderung: Der Empfänger ist angemeldet und fordert selbst an. Schritt 2 verlangt selbst, dass der Grant bereit ist, und Schritt 3 beschafft den Wert, bei einem dynamischen Credential durch eine Ausgabe. Fall: Ein Grant nur für eine Sitzung beginnt um 9 Uhr, der Empfänger meldet sich um 10 Uhr an. Bis dahin gilt er als nicht bereit; nach `provisionWithin` nimmt PAM zurück und eskaliert. | `LH-FA-04`, `LH-FA-11` | `spec/specification.md` · „für `RELEASE` und `SESSION` sind die“ (Z. 284); `spec/specification.md` · „Grant ist gültig und bereit und erfasst Konto oder Rolle und Zweck“ (Z. 360) | „… sind die Voraussetzungen erfüllt, die PAM ohne Anforderung prüfen kann: Regel, Bindung, Nachweise, Bedingungen und bei einem verwalteten Credential sein Stand (LH-FA-07.a, ‚Bezug zu Grants‘). Eine Ausgabe löst das nicht aus. Belegung durch andere hindert die Bereitschaft nicht, nur die einzelne Nutzung.“ LH-FA-09.a, „Auslösen“ Nr. 2 grenzt es schon ähnlich ab | Bereit |
| F-779 | MEDIUM | **Fehler: Einen Grant mit hartem Ende kann man nicht ohne Unterbrechung verlängern.** (a) Verlangt ein Grant `ABSOLUTE_EXPIRY`, ist an derselben Ressource ein abweichendes Ende ein unvereinbarer Bedarf. Die Verlängerung hat immer ein anderes Ende; kennt das Ziel nur eines je Ressource, entsteht sie nie (`DEMAND_CONFLICT`). (b) Sonst setzt PAM das Ende erst neu, wenn der neue Grant `ACTIVE` ist, also `maxClockSkew` nach seinem Beginn. Das alte Ende im Ziel liegt `maxClockSkew` vor `notAfter`. Schließt das neue Fenster genau an, fehlt der Zugang rund zweimal `maxClockSkew`, und Sitzungen brechen ab. | LH-FA-03.a, „Verlängern“ (ohne Unterbrechung); `LH-FA-04` | `spec/specification.md` · „Ziel erst neu, wenn der neue Grant `ACTIVE` ist“ (Z. 307); `spec/specification.md` · „`ABSOLUTE_EXPIRY` verlangt. Verlangt es einer, ist ein abweichendes Ende ein unvereinbarer Bedarf“ (Z. 1376) | (a) „Das gilt nicht zwischen einem Grant und seiner Verlängerung; dort gilt ab ihrem Beginn das neue Ende.“ (b) Das Fenster der Verlängerung muss sich überschneiden: „Ohne Unterbrechung bleibt der Zugang nur, wenn die Verlängerung mindestens zweimal `maxClockSkew` vor dem Ende des alten beginnt; PAM zeigt das beim Antrag.“ In der Kette zählt die Überschneidung nur einmal. Das Ende vor dem Beginn zu verlängern wäre kürzer, bräche aber „Nichts vor dem Beginn“ | Verlängerung |
| F-780 | MEDIUM | **Fehler: Die Entzugsvorgabe und die Neubewertung widersprechen sich.** LH-FA-02.a sagt, dass Freigabesperren keinen Grant beenden; `onHold = END` beendet ihn. Umgekehrt bleibt ein Grant dort nur, wenn er so noch entstehen dürfte; ist eine Bedingung nicht durchsetzbar, endet er, obwohl `KEEP_ESCALATED` freigegeben ist. Fall: Die Aufzeichnung fällt weg, zwei Personen hatten Weiterlaufen mit Eskalation festgelegt. Am nächsten Tag ändert sich eine Vorgabe, die Neubewertung läuft, und alle Grants enden. Welche Regel gilt, hängt vom Zufall ab. | Entscheidung 4 | `spec/specification.md` · „Vorübergehende Hindernisse beenden keinen Grant: Freigabesperren“ (Z. 119); `spec/specification.md` · „Der Grant endet, oder der Zugang bleibt mit sofortiger“ (Z. 1282) | In LH-FA-02.a, „Neubewertung“: „Was bei einer Freigabesperre oder einer nicht mehr durchgesetzten Bedingung mit einem begonnenen Grant geschieht, bestimmt allein die Entzugsvorgabe (LH-FA-10.a).“ Für neue Grants und solche in `SCHEDULED` ändert sich nichts | Neubewertung |
| F-781 | MEDIUM | **Fehler: Was eine Herausgabe überlebt, fehlt, und PAM meldet den Entzug zu früh als vollständig.** `survivors` gibt es nur an `PROVISIONED`. Sitzungen und Token, die mit einem herausgegebenen Credential entstanden sind, überleben aber dessen Wechsel oder das Ende der Lease; LH-FA-06.a und 07.a verweisen dafür auf LH-FA-10. Fall: Ein Empfänger öffnet mit dem Passwort eine Datenbankverbindung. Der Grant endet, das Passwort ist gewechselt, jede Maßnahme bestätigt, der Entzug `REVOKED`. Die Verbindung läuft weiter. Genau diesen Fall nennt das Lastenheft. Dasselbe gilt für eine Sitzung, in der etwas gestartet wurde (LH-FA-08.a, „Grenze“). Eine leere Liste behauptet zudem ohne Nachweis, dass nichts überlebt. | `LH-FA-10` (abgeleitetes Token); Entscheidung 5 | `spec/specification.md` · „Je Teil `PROVISIONED` nennt sie, was das Ende des Rechts überleben kann“ (Z. 1286); `spec/specification.md` · „Sitzungen und Token, die mit dem Credential entstanden sind“ (Z. 447) | `survivors` an allen drei Arten von `MappingPart`, bei `RELEASE` und `SESSION` nur maßgeblich, wenn herausgegeben oder zugelassen wurde. Dazu eine Angabe `noneEvidence`: Eine leere Liste verlangt einen Nachweis, sonst gilt `UNKNOWN`. Bei Notfällen ohne Abbildung siehe F-785 | Überlebendes |
| F-782 | MEDIUM | **Fehler: Eine Nachfolge hebt die Sperre einer Ressource auf.** `RESOURCE` nennt eine Ressource der alten Bindung. Im Übergang ordnet PAM Grants, Expositionen und Notfallsperren der neuen zu, Zugangssperren nicht. Fall: Ein Server ist nach einem Sicherheitsereignis gesperrt. Seine Bindung wird abgelöst, die Ressource hat danach eine neue Kennung, und Anträge sind wieder möglich, ohne dass zwei Personen die Sperre aufgehoben haben. | Entscheidung 6; LH-FA-18.b, „Übergang“ | `spec/specification.md` · „den Stand ihrer Notfallziele samt Sperren, offenen und noch nicht nachträglich geprüften Auslösungen“ (Z. 2601); `spec/specification.md` · „BlockTarget = PERSON { personId: Text }“ (Z. 4580) | Zugangssperren und offene Entzüge samt den Bindungen in `survivors` in die Zuordnung im Übergang aufnehmen. Sperren an beiden Seiten bestehen nebeneinander; jede endet für sich | Nachfolge |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-783 | LOW | **Fehler.** Welche Grants die Sperre einer Ressource trifft, ist nicht bestimmt. Fall: Ein Administrationskonto ist kompromittiert und wird gesperrt. Grants für Server, deren Abbildung dieses Konto nur in einem Teil nennt, laufen weiter, wenn allein `resources` zählt. | `LH-FA-10`; LH-FA-18.a, „Fehlen im Ziel feststellen“ | `spec/specification.md` · „Jeder betroffene Grant endet, jeder offene Antrag wird `STALE`“ (Z. 1330) | „Betroffen ist jeder Grant oder Antrag, der die Ressource selbst oder in einem Teil seiner Abbildung nennt.“ Das ist derselbe Umfang wie bei „begünstigt“. Für einen Notfall zählt das Notfallziel ebenso | Umfang |
| F-784 | LOW | **Fehler.** Unvereinbare Bedarfe fallen nur beim Entstehen auf, verglichen mit bestehenden Grants. Der Sollzustand zählt aber nur `ACTIVE`. Fall: Zwei Grants für nächste Woche verlangen verschiedene Werte, beide sind `SCHEDULED`. Beim Beginn des zweiten besteht der Konflikt, der Grant ist aber schon entstanden. Umgekehrt sind verschiedene Werte in getrennten Fenstern kein Konflikt. | `LH-FA-11` (keine widersprüchliche Änderung) | `spec/specification.md` · „Verlangen zwei Grants verschiedene Werte desselben Felds, entsteht der neue nicht“ (Z. 1372) | Beim Entstehen gegen jeden Grant in `SCHEDULED` oder `ACTIVE` prüfen, dessen Fenster sich überschneidet. Beim Beginn wiederholen; ein Konflikt ist dann ein vorübergehendes Hindernis, und der Grant wartet eskaliert | Konflikt |
| F-785 | LOW | **Fehler.** Für welche Grants die Entzugsvorgabe gilt, ist nicht überall bestimmt. (a) Ein Grant kann mehrere Abbildungen haben, mit verschiedenen Angaben. (b) Ein Notfall-Grant für Herausgabe oder Sitzung hat keine Abbildung, also weder `provisionWithin` noch `revocation` noch `survivors`. (c) LH-FA-18.a, Schritt 6 verweist auch bei `CAPABILITY_RESTRICTED` auf die Entzugsvorgabe; dafür gibt es kein Feld. | Entscheidung 4; `SPEC-090` | `spec/specification.md` · „bestehender Zugriff nach seiner Entzugsvorgabe behandelt. Andere“ (Z. 1793); `spec/specification.md` · „kommen sie aus `EmergencyAccess` (`SPEC-077`), und `mappings` ist nur bei `PROVISIONED` gesetzt“ (Z. 4454) | (a) Das Strengste gilt: `END` vor Bleiben, die kürzeste Frist. (b) Ohne Abbildung bleibt der Zugang bis `maxDuration` mit Eskalation, und Überlebendes gilt als `UNKNOWN`; wer die Notfallregel freigibt, sieht das. Frage 1. (c) Wie `onConditionLost` behandeln | Geltung |
| F-786 | LOW | **Fehler.** Zwei Übergänge in `SPEC-101` fehlen. (a) Fällt ein bestätigter Teil nach `READY` aus, ist `provisionWithin` meist verstrichen. Nach dem Wortlaut nähme PAM dann alle Teile zurück, während der letzte Satz eine Person entscheiden lässt. (b) Nach einer Rücknahme wegen Zeitablauf beginnt PAM neu, sobald das Hindernis behoben ist. War das Ziel nur langsam, gibt es kein erkanntes Hindernis, und niemand stößt den neuen Versuch an. | Entscheidung 1; `SPEC-101` | `spec/specification.md` · „von dort beginnt PAM neu, solange der Grant“ (Z. 4547); `spec/specification.md` · „Fällt ein bestätigter Teil später aus, ist der Grant nicht mehr bereit“ (Z. 291) | (a) „`provisionWithin` gilt nur bis zur ersten Bereitschaft jedes Versuchs. Danach steht die Bereitstellung bis zur Entscheidung auf `IN_PROGRESS`, ohne Rücknahme.“ (b) „Ist kein Hindernis bekannt, versucht PAM es höchstens einmal je `maxEnvironmentAge` neu, oder eine berechtigte Person stößt es an.“ | Zustände |
| F-787 | LOW | **Fehler.** Das Aufheben einer Sperre kann unmöglich werden. Eine Person allein sperrt, aufheben müssen zwei nicht gesperrte. Fall: Eine Person sperrt irrtümlich oder in böser Absicht nacheinander alle, die aufheben dürfen. PAM warnt nicht, und der einzige Ausweg, dass die Anwendung anderen die Berechtigung gibt, steht nirgends. Ob die sperrende Person selbst mit aufheben darf, ist ebenfalls offen. | Entscheidung 6 | `spec/specification.md` · „Aufheben verlangt zwei verschiedene, nicht betroffene und nicht begünstigte Personen“ (Z. 1338) | „PAM meldet jede Sperre sofort über die Anwendung, auch den Personen, die sie aufheben dürfen, und zeigt vorher, wenn weniger als zwei bekannte übrig bleiben. Dann vergibt die Anwendung die Berechtigung an andere.“ Die sperrende Person zählt als eine der beiden, wenn sie nicht betroffen ist. Eine Begrenzung des Sperrens schlage ich nicht vor; sie verzögerte den Schutz | Aufheben |
| F-788 | LOW | **Fehler.** Was für Unfertiges der gesperrten Person gilt, fehlt. Frühere Genehmigungen bleiben gültig; offen sind einzelne Genehmigungen an einem noch offenen Antrag, vorgelegte Fassungen, gestellte Freigabeanträge und die erste von zwei Feststellungen. Auch eine Handlung in Vertretung der gesperrten Person ist nicht ausgeschlossen. Fall: Ein übernommenes Konto genehmigt als erste von zwei Personen und wird gesperrt. Die zweite genehmigt danach, und der Grant entsteht mit der fremden Genehmigung. | Entscheidung 7 | `spec/specification.md` · „Ihre früheren Genehmigungen bleiben gültig; PAM zeigt sie an“ (Z. 1335) | „Abgeschlossenes bleibt gültig. Was zur Wirkung noch eine weitere Person braucht, zählt nicht mehr und ist neu zu beginnen. Niemand handelt in Vertretung einer gesperrten Person (`representedPersonId`).“ Weil das Entscheidung 7 auslegt: Frage 2 | Unfertiges |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-789 | INFO | **Ergänzung.** Der Beginn verschiebt sich um `maxClockSkew` nach hinten, ein hartes Ende um `maxClockSkew` nach vorn. Ein Fenster bis zur doppelten Abweichung ist nie nutzbar. Vorschlag: einen solchen Antrag mit hartem Ende abweisen und die nutzbare Zeit anzeigen. | `LH-QA-05` | `spec/specification.md` · „also um `maxClockSkew` (`SPEC-018`) später nach der eigenen Uhr“ (Z. 269) | Zeit |
| F-790 | INFO | **Ergänzung.** Die Zugangssperre ist an anderen Stellen noch nicht genannt: `COMPROMISE` meldet in LH-FA-07.a nur eine Person, hier auch die Anwendung; LH-FA-09.a, „Auslösen“ Nr. 2 prüft sie nicht; `blockedBy` hält keine Vertretung fest; ob sie bei ausgefallenem Audit gesetzt werden kann, fehlt. Vorschlag: je ein Halbsatz, beim Audit wie beim Entzug (setzen ja, aufheben nein). | `LH-FA-16` | `spec/specification.md` · „Eine berechtigte Person meldet einen Verdacht“ (Z. 585); `spec/specification.md` · „blockedBy: PrincipalRef, blockedAt: Instant, state: ACTIVE“ (Z. 4577) | Verweise |
| F-791 | INFO | **Ergänzung.** Rechte, die erst durch mehrere Grants zusammen entstehen, soll die Abbildung nennen, `conveys` steht aber je Teil. Auch was PAM tut, wenn dadurch eine zugesagte Begrenzung nicht mehr hält, fehlt; das Lastenheft verlangt, sie zu blockieren. Vorschlag: „Hält die Begrenzung zusammen mit bestehenden Grants nicht, entsteht der neue nicht.“ | `LH-FA-05` (vorhandene Rechte) | `spec/specification.md` · „für Rechte, die erst durch mehrere Grants zusammen entstehen“ (Z. 1370) | Effektive Rechte |

## Fragen an den User

1. **Notfall ohne Abbildung (F-785).** Was geschieht mit einem laufenden Notfall über Herausgabe oder Sitzung, wenn eine
   Bedingung wegfällt oder die Bindung gesperrt wird? Mein Vorschlag: Er läuft bis zu seiner Höchstdauer weiter, und PAM
   eskaliert sofort. Sonst bräche der Zugang mitten im Einsatz ab.
2. **Unfertiges einer gesperrten Person (F-788).** Zählt eine Genehmigung, zu der eine zweite fehlt, nach der Sperre
   weiter? Mein Vorschlag: nein. Gültig bleibt nur, was schon gewirkt hat.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Codes `SPEC-104` bis `SPEC-107` | Stimmen mit dem Text überein |
| Architektur, ADR und Index | Passen zum Text; kein neuer Verweis auf ADR, Slice oder Welle in `spec/` |

## Nicht geprüft

- Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 6 |
| LOW | 6 |
| INFO | 3 |

## Verdikt

Noch nicht bereit für den Commit. Der Aufbau trägt; F-777 bis F-782 sind vorher zu beheben und brauchen keine neue
Entscheidung. Die LOW-Findings sollten in derselben Runde mitgehen, F-785 und F-788 nach den Antworten des Users. Die
INFO-Findings sind freigestellt.
