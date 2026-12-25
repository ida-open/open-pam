# Review-Report: Entwurf zu Komposition und Gesamtstatus — 2026-12-25

**Review-Art:** Plan und Spezifikation — Entwurf zu LH-FA-19 in Spezifikation, Architektur und
[ADR-0001](../plan/adr/0001-modulschnitt.md), gegen Lastenheft, Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `komposition-entwurf`, Basis `ed443cd`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `f48a15d8391b82e4a27c20c78d8d9279dcc2b0414e8c0fcb877cc120344f8111` |
| `docs/plan/adr/README.md` | `0f0a29f1acf984d949cf6f03f6df53866e94ddd0d384e15bde1d8a0c082d1e0d` |
| `spec/architecture.md` | `dad650003e76b4ea90d5cd91db966dd16cda182bda373a807f89755f0aa22834` |
| `spec/specification.md` | `ef4a275f7353b54f997e9ce8f84b2cdbf1f18ae37ae60140d780f2788df35076` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag mit den sechs Entscheidungen des Users, `git diff HEAD`, `AGENTS.md`, aus `spec/lastenheft.md`
  LH-FA-04, 10, 12, 17 und 19, LH-QA-06 und LH-QA-10
- Aus der Spezifikation die neuen und geänderten Abschnitte, dazu LH-FA-02.a, 03.a, 04.a, 07.a, 09.a, 10.a, 11.a, 16.a,
  17.a, 18.a und 18.b, soweit sie Beginn, Rücknahme, Entzug, Aufräumen, Audit-Ausfall, Abgleich und Nachfolge regeln;
  `SPEC-039`, `SPEC-116` und §6
- Aus open-net am Stand `fca4b4c` LH-FA-05.b, LH-FA-09.a, SPEC-081 und SPEC-117, nur zum Vergleich
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Entscheidungen des Users

| Nr. | Umsetzung |
|---|---|
| 1 | Umgesetzt; der Zeitpunkt der Anmeldung lässt der anderen Domäne keine Zeit: F-925 |
| 2 | Umgesetzt; der Wegfall wird zu früh angenommen (F-928), `WITHDRAW` nimmt nicht alles zurück (F-930) |
| 3 | Umgesetzt; bei seltenem Lesen dauernd ausgelöst: F-929 |
| 4 | Umgesetzt und getrennt gezeigt; andere Abschnitte warten aber mit: F-932 |
| 5 | Nicht wirksam: Nutzung gesperrt (F-926), Voraussetzungen der Abbildung (F-927) |
| 6 | Umgesetzt; Bedarf, den die andere Seite nicht kennt: F-935 |

## Lastenheft

| Anforderung | Ergebnis |
|---|---|
| LH-FA-19, Happy Path: PAM allein | Geht auf |
| LH-FA-19, Boundary: Netzwerkfreigabe nötig | Zu früh wird nie bereit gemeldet; oft wird der Zugang aber gar nicht bereit: F-925, F-929 |
| LH-FA-19, Negative: BLF-Fähigkeit fehlt | Zusage vorhanden, das Erkennen fehlt: F-936 |
| LH-FA-19, Boundary: Freigabe später entzogen | Geht auf; löst auch ohne Entzug aus: F-928 |
| LH-FA-19, Zustände des Gesamtstatus | Alle vorhanden, Reihenfolge eindeutig; Abmeldung vor dem Ende: F-933 |
| LH-FA-19, nur autorisierte Kompensation | Eingehalten |
| LH-FA-04 und LH-FA-10 | Gehen auf bis auf F-930 und F-932 |
| LH-FA-12, Nachfolge | Kein Widerspruch: Eine Nachfolge behält den Endpunkt, der Bedarf passt also weiter |
| LH-FA-17 | F-931 |
| LH-QA-06: keine Kante auf andere Domänen | Eingehalten, in Vertrag, Architektur und ADR |
| LH-QA-10 | Unklares gilt nie als bestätigt; F-928 wertet es zu streng |
| Erweiterung gegenüber dem Lastenheft | Keine |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| Status bei Rücknahme und neuem Versuch | Geht auf; Abmeldung F-933, Hinweis F-938 |
| Status bei noch nicht begonnenem Grant | Geht auf; mit früher Anmeldung anzupassen (F-925) |
| Status bei Verlängerung | Zwei Grants, zwei Status; `RETAINED` belegt das Ende des alten Bedarfs |
| Verlängerung ohne Lücke | Jeder Grant hat seinen eigenen Bedarf; die Lücke entsteht durch F-925 und F-928 |
| Status im Notfall | `PARTIAL` geht auf, die Nutzung nicht: F-926 |
| `REVOKED` und alles, was darauf wartet | F-932; Zugangssperren und Credential-Wechsel hängen nicht daran |
| LH-FA-11.a bei `WITHDRAW` | Geht auf: Nur was keinen Zugang gibt, zählt weiter |
| LH-FA-02.a, Neubewertung | Kein Widerspruch: Eine ausgebaute Quelle ist nicht lesbar, Bestehendes bleibt |
| LH-FA-03.a und LH-FA-15.a | Kein Widerspruch |
| LH-FA-16.a, Ausfall | Geht auf: Anmelden wartet, Abmelden läuft wie ein Entzug mit Vormerkung |
| LH-FA-17.a, Protokoll | Kein eigener Eintrag nötig, wenn `needs` den Grant nennt; nicht lesbare Liste: F-931 |
| Abbildbarkeit auf open-net | Geht auf für `CONFIRMED`, `ENDING`, `ENDED` und `RETAINED`; F-928 und F-929 treffen dessen Stand |
| Architektur | Kein Zyklus; Ablauf F-937 |
| ADR und Index | Index nennt LH-FA-19 schon; ADR: F-936 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Alle acht sind Fehler.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-925 | MEDIUM | **Fehler.** PAM meldet den Bedarf erst an, wenn das Fenster schon läuft, und zieht ihn nach `provisionWithin` wieder zurück. In der anderen Domäne muss aber erst jemand genehmigen. Fall: Fenster 09:00 bis 17:00, `provisionWithin` 15 Minuten. Der Antrag dort entsteht um 09:00, die Genehmigung käme um 10:00. Um 09:15 zieht PAM ihn zurück und beginnt später mit neuer Kennung, also mit einem neuen Antrag, der wieder verfällt. Der Zugang wird nie bereit. Auch eine Verlängerung hat eine Lücke, wenn die neue Genehmigung länger braucht als die Überschneidung. Nach einer Ablehnung stellt PAM denselben Antrag immer wieder. | `LH-FA-19`, Boundary (Netzwerkfreigabe); Entscheidung 1 | `spec/specification.md` · „Mit dem Beginn eines Versuchs zeichnet PAM“ (Z. 3416); „PAM meldet jeden Bedarf wieder ab“ (Z. 3426); „beginnt PAM von selbst neu, sobald das“ (Z. 303) | Mit dem Entstehen des Grants anmelden; `notBefore` und `notAfter` begrenzen die Wirkung. Nach `provisionWithin` nimmt PAM nur die eigenen Teile zurück und eskaliert; ein noch offener Bedarf bleibt angemeldet, und der neue Versuch beginnt mit seiner Bestätigung. Abmelden bei endgültiger Ablehnung und am Ende des Grants. Nach einer Ablehnung beginnt PAM nicht von selbst neu; eine Person stößt es an. Ein nie begonnener Grant ist dann erst `WITHDRAWN`, wenn auch sein Bedarf beendet ist. Frage 1 | Ablauf |
| F-926 | MEDIUM | **Fehler.** Ein Notfall ohne Warten ist bereitgestellt, aber nicht nutzbar. „Nutzen“ verlangt jede Bestätigung, ebenso `READY` in `SPEC-101` und der Grundsatz in LH-FA-04.a; `required` nimmt keine der Stellen aus. Fall: Die Regel sagt, dass der Weg nicht auf die Netzwerkfreigabe wartet. Die Person löst aus, und jede Herausgabe und Sitzung scheitert mit `PREREQUISITE_UNCONFIRMED`. Kommt die Voraussetzung und fällt später weg, beendet `onLost` mit `END` den Notfall sogar, obwohl er ohne sie beginnen durfte. | Entscheidung 5; `LH-FA-09` | `spec/specification.md` · „Jede Herausgabe und jede Zulassung verlangt“ (Z. 3423); „`READY` verlangt `CONFIRMED` für jeden Teil“ (Z. 5340) | „Eine Voraussetzung mit `required` falsch hindert weder Bereitstellen, Bereitschaft noch Nutzung und löst weder ‚Unvollständig‘ noch `onLost` aus; fehlt sie oder fällt sie weg, zeigt PAM das und eskaliert.“ In LH-FA-04.a und `SPEC-101` „jede wartende Voraussetzung“. `READY` im Gesamtstatus verlangt weiter alle; so bleibt er `PARTIAL` | Notfall |
| F-927 | MEDIUM | **Fehler.** Bei einem Notfall mit `PROVISIONED` können zwei Personen das Warten nicht abwählen. Die Voraussetzungen der Abbildung kommen hinzu, und dort ist `required` immer wahr. Fall: Die Notfallregel nutzt dieselbe Abbildung wie der gewöhnliche Zugang, und die nennt eine Netzwerkfreigabe. Die andere Domäne ist ausgefallen. Der Notfall wartet bis zu seinem Ende, auch wenn die Regel dieselbe Voraussetzung mit `required` falsch nennt. | Entscheidung 5 | `spec/specification.md` · „Bei `PROVISIONED` kommen die der Abbildung“ (Z. 4987); „in einer Abbildung immer wahr“ (Z. 5685) | „Bei `PROVISIONED` nennt die Regel jede Voraussetzung der Abbildung und legt `required` und `onLost` für den Notfall selbst fest; fehlt eine, ist die Fassung nicht freigebbar.“ Eine geänderte Abbildung verlangt ohnehin eine neue Fassung der Regel | Notfall |
| F-928 | MEDIUM | **Fehler.** Ein kurzes Ausstehen gilt als nachgewiesener Wegfall. Nach einer Bestätigung zählen `PENDING` und `PARTIAL` als `LOST`, obwohl derselbe Satz „nachweislich nicht mehr besteht“ verlangt. Fall: Jemand anders bekommt eine Freigabe an derselben Firewall-Ressource. Deren Stand ist kurz ausstehend, bis die neue Fassung nachgelesen ist; die Freigabe für PAM hat sich nicht geändert. Mit `END` enden dadurch alle Grants, die diese Ressource brauchen. Auch eine Verlängerung löst das am noch laufenden Grant aus. | Entscheidungen 2 und 3; `LH-QA-10` | `spec/specification.md` · „nach einer Bestätigung zählen auch“ (Z. 5678) | Als Wegfall zählen `LOST`, `FAILED` und `ENDED`. Bei `PENDING` und `PARTIAL` nimmt PAM die Bereitmeldung sofort zurück und lässt nichts Neues zu; Bestehendes bleibt, und nach `maxAge` eskaliert PAM wie bei „Nicht lesbar“. Die Quelle meldet `LOST`, sobald sie weiß, dass die Wirkung fehlt | Wegfall |
| F-929 | MEDIUM | **Fehler.** `maxAge` lässt sich nicht einhalten, wenn die andere Domäne seltener liest. `observedAt` ist der Zeitpunkt des Lesens im Ziel; eine Abfrage durch PAM löst kein Lesen aus. Fall: Die andere Domäne liest eine unveränderte Freigabe einmal je Stunde nach, zwei Personen geben `maxAge` 15 Minuten frei. Nach 15 Minuten ist jede Antwort `UNKNOWN`: Der Grant ist drei Viertel jeder Stunde nicht bereit, und PAM eskaliert jedes Mal. Beim Freigeben sieht das niemand. | `LH-FA-19`: aktuelle Bestätigung; Entscheidung 3 | `spec/specification.md` · „dass ihre Bestätigung nie älter als“ (Z. 3429); „liegt er in der Zukunft oder ist er älter“ (Z. 5676) | Die Quelle nennt, wie alt eine Beobachtung bei ihr höchstens wird (`observationInterval` in `PamPrerequisiteSource`). Ist `maxAge` nicht größer, ist die Fassung nicht freigebbar; wer freigibt, sieht beide Werte | Vertrag |
| F-930 | MEDIUM | **Fehler.** `WITHDRAW` nimmt einen Zugang nicht ganz zurück. Es beendet Sitzungen und Leases und nimmt Teile zurück; anders als bei „Unvollständig“ war der Grant aber schon in Nutzung. Fall: Der Empfänger kennt das Passwort eines Betriebskontos. Die Voraussetzung fällt weg, PAM beendet die Sitzung, und er meldet sich mit dem Passwort direkt am Ziel wieder an, bis der Grant endet. `GRANT_END` entsteht erst dann, und Überlebendes ist nicht genannt. Ob der Bedarf dabei angemeldet bleibt, sagt der Text auch nicht; ohne ihn kann die Voraussetzung nie wieder bestehen. | Entscheidung 2; `LH-FA-10` | `spec/specification.md` · „nimmt die Teile zurück, die Zugang geben. Der Grant bleibt“ (Z. 3438); „`WITHDRAWN` gilt nach „Unvollständig““ (Z. 5347) | „`WITHDRAW`: PAM nimmt den Zugang mit den Maßnahmen 1 bis 4 aus LH-FA-10.a zurück, auch Überlebendes und bekannte Credentials; der Bedarf bleibt angemeldet.“ In LH-FA-07.a den Anlass `GRANT_END` auch dafür öffnen. In `SPEC-101` gilt `WITHDRAWN` auch nach `WITHDRAW`. Solange ein Wechsel auf andere Grants wartet, ist die Rücknahme nicht belegt | Wegfall |
| F-931 | MEDIUM | **Fehler.** Nach einem Restore kann PAM die Bedarfe nicht richtig zuordnen. `needs` liefert nur Kennungen, keinen Grant, und der Text sagt nicht, dass zuerst die Grants abgeglichen werden. Fall 1: Nach der Sicherung begann ein neuer Versuch mit neuer Kennung. Der Grant gilt weiter, PAM kennt aber nur die alte. Die neue meldet es ab, die alte ist beendet; mit `END` endet der gültige Grant. Fall 2: Ein Grant wartet noch auf seine einzelne Bestätigung. PAM meldet seinen Bedarf vorher ab, und danach fehlt die Voraussetzung. Ist die Liste nicht lesbar, weiß PAM auch nicht, welchem Zugang es die Exposition zuordnen soll. | `LH-FA-17`; LH-FA-17.a, „Abgleich nach einem Restore“ | `spec/specification.md` · „und meldet jeden ab, zu dem kein“ (Z. 3479); „NEEDS { needIds: Set&lt;UUID&gt; }“ (Z. 5670) | `needs` nennt je Bedarf `needId`, `grantId` und `reference`. „Nach dem Abgleich der Grants übernimmt PAM für einen geltenden Grant den Bedarf, den die Quelle nennt; alle übrigen meldet es ab. Bis dahin meldet es nur Bedarfe von Grants ab, deren Ende belegt ist.“ Bei nicht lesbarer Liste je Quelle eskalieren und das Lesen wiederholen | Restore |
| F-932 | MEDIUM | **Fehler.** Der offene Rest der anderen Domäne hält auch den Notfallweg in PAM auf. Eine nicht belegte Abmeldung ist nach LH-FA-10.a Exposition, und das Aufräumen verlangt, dass keine besteht. Fall: Eine Person nutzt den Notfallweg, danach ist die andere Domäne einen Tag gestört. Die eigenen Rechte sind entzogen, das Passwort ist gewechselt, trotzdem bleibt das Ziel `RESTORING`, und niemand kann den Weg auslösen. Eine Feststellung hilft nicht, denn sie ist nur bei dauerhaft ausgebauter Quelle zulässig. | Entscheidung 4: der eigene Entzug läuft unabhängig; `LH-FA-09` | `spec/specification.md` · „verbleibende oder unbekannte Exposition aus der“ (Z. 1325); „Ist die Quelle dauerhaft ausgebaut, stellen zwei“ (Z. 3455) | „Wo ein anderer Abschnitt auf einen belegten Entzug wartet, zählt allein der eigene ohne `END_PREREQUISITE`, auch beim Aufräumen, bei Begünstigten und bei einem neuen Versuch.“ PAM zeigt den fremden Rest beim Auslösen. Frage 2 | Entzug |

## Findings — LOW

Alle fünf sind Fehler.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-933 | LOW | **Fehler.** Für das Abmelden während eines laufenden Grants sind Frist und Status nicht klar. `END_PREREQUISITE` gibt es erst mit dem Entzug am Ende. Fall: PAM meldet nach „Unvollständig“ ab, die Quelle bestätigt das Ende nicht. Der Grant läuft noch 30 Tage. Zählt das nicht als Rücknahme, zeigt der Status „angefordert“, und niemand erfährt, dass die Freigabe noch offen ist. | `LH-FA-19`: fehlgeschlagene Entzüge bleiben sichtbar | `spec/specification.md` · „Mehr macht es nicht“ (Z. 3426); „abgemeldete bleiben bis zum Beleg ihres Endes stehen“ (Z. 5344) | „Eine Abmeldung ist Teil der Rücknahme: Frist, Eskalation (`PREREQUISITE_NOT_RELEASED`) und Status `WITHDRAWAL_PENDING` gelten auch vor dem Ende des Grants; mit dessen Ende geht sie in den Entzug über.“ Einen neuen Versuch hält sie nicht auf | Status |
| F-934 | LOW | **Fehler.** Wann zwei Abbildungen „dieselbe“ Voraussetzung nennen, ist nicht festgelegt. `name` ist nur je Abbildung eindeutig. Fall: Zwei Abbildungen nennen je „Netzfreigabe“, aber mit verschiedener `reference`. Fasst PAM sie nach dem Namen zusammen, wird eine der Freigaben nie angefordert. | `LH-FA-19`: alle geforderten Voraussetzungen | `spec/specification.md` · „nennen zwei dieselbe, gilt“ (Z. 3411) | „Dieselbe ist sie bei gleicher `sourceId` und `reference`.“ PAM meldet dafür einen Bedarf an und zeigt beide Namen | Schema |
| F-935 | LOW | **Fehler.** Für eine Kennung, die die andere Domäne nicht kennt, fehlt die Antwort, und `REJECTED` hat bei `release` keine Bedeutung. Fall: Ein `require` kam nie an, danach endet der Grant. Die Quelle weist `release` ab, weil sie den Bedarf nicht kennt. PAM wiederholt und eskaliert ohne Ende; feststellen dürfen zwei Personen nur bei dauerhaft ausgebauter Quelle. | Entscheidung 6; `SPEC-130` | `spec/specification.md` · „Jede Ausnahme und jede Zeitüberschreitung ist `UNKNOWN`. PAM“ (Z. 5682) | „`release` nimmt auch eine unbekannte Kennung an und merkt sie sich. Weiß die andere Domäne sicher, dass zu ihr nichts besteht, antwortet `status` mit `ENDED`, sonst mit `UNKNOWN`. `REJECTED` bei `release` zählt als offen.“ | Vertrag |
| F-936 | LOW | **Fehler.** Woran PAM eine fehlende Fähigkeit der BLF erkennt, steht weder in LH-FA-19.a noch in §6. Außerdem weicht die ADR ab: Dort ist ohne `open-pam-provisioning` und `blf-provisioning` nur keine Bindung freigebbar, hier ist die Komposition nicht betriebsbereit. Fall: Das eingebundene Artefakt setzt die Zielbindung ohne Klassen noch nicht um. PAM meldet betriebsbereit, und erst die Freigabe scheitert. | `LH-FA-19`, Negative; `LH-RB-02` | `spec/specification.md` · „mit den nötigen Fähigkeiten (§6)“ (Z. 3404) | „`open-pam-provisioning` nennt die Versionen von `blf-provisioning`, die jede nötige Fähigkeit umsetzen; eine andere oder nicht feststellbare Version zählt als fehlend.“ In der ADR beide Module in den Halbsatz zu „nicht betriebsbereit“ aufnehmen | Betriebsbereit |
| F-937 | LOW | **Fehler.** Der Ablauf in der Architektur meldet „vollständig entzogen“, ohne dass der eigene Entzug bestätigt ist; die Antwort der Provisionierungsanbindung fehlt. Beim Wegfall geht nur ein Pfeil an Credentials und Sitzungen, obwohl `END` und `WITHDRAW` auch bereitgestellte Rechte zurücknehmen. | Entscheidung 4; `LH-FA-10` | `spec/architecture.md` · „Life-&gt;&gt;Prov: eigene Rechte entziehen“ (Z. 618); „Life-&gt;&gt;Cred: nichts Neues“ (Z. 616) | Vor der letzten Meldung die Antwort „Fehlen verifiziert“ der Provisionierungsanbindung ergänzen; beim Wegfall auch einen Pfeil an sie, „je nach Regel zurücknehmen“ | Architektur |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-938 | INFO | Nach einer belegten Rücknahme mit weiter geltendem Grant zeigt der Gesamtstatus `REQUESTED`, wenn kein Teil mehr bestätigt ist. Das passt, denn PAM will den Zugang wieder herstellen. Es sieht aber aus wie ein neuer Zugang; `code` in `SPEC-131` sollte dann den Grund nennen. | `LH-FA-19`, Gesamtstatus | `spec/specification.md` · „`WITHDRAWN` gilt nach „Unvollständig““ (Z. 5347) | Status |

## Fragen an den User

1. **Darf PAM den Bedarf schon anmelden, wenn der Grant genehmigt ist, also vor dem Beginn des Fensters? (F-925)**
   Mein Vorschlag: ja, mit dem Zeitfenster darin. Dann hat die andere Domäne Zeit zu genehmigen, und wirken soll die
   Freigabe erst ab dem Beginn. Der Preis: Sie erfährt früher, wer wann Zugang bekommt, und genehmigt manchmal etwas,
   das dann nicht beginnt.
2. **Soll ein Notfallweg wieder bereit sein, wenn PAM alles Eigene belegt entzogen hat, die andere Domäne ihr Ende aber
   noch nicht bestätigt? (F-932)** Mein Vorschlag: ja, mit Anzeige und Eskalation. Sonst sperrt eine Störung der anderen
   Domäne den Notfallweg. Der Preis: Bei der nächsten Auslösung kann die alte Freigabe dort noch offen sein.

## Nicht geprüft

- Stände von open-iam nach `061dc64fe` und von open-net nach `fca4b4c`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 0 | 0 | 0 |
| MEDIUM | 8 | 8 | 0 |
| LOW | 5 | 5 | 0 |
| INFO | 1 | – | – |

## Verdikt

Der Ansatz trägt: PAM bleibt ohne Kante auf andere Domänen, meldet nichts ohne aktuelle Bestätigung als bereit und
entzieht unabhängig. Vor dem Merge zu beheben sind die MEDIUM-Findings. Am wichtigsten sind F-925 (der Zugang wird nie
bereit), F-926 und F-927 (Notfall trotz Entscheidung nicht nutzbar), F-928 (Grants enden ohne Wegfall) und F-930
(Zugang bleibt trotz Rücknahme). Danach ist eine Zweitprüfung nötig.
