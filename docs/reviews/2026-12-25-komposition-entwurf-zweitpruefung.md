# Review-Report: Zweitprüfung zu Komposition und Gesamtstatus — 2026-12-25

**Review-Art:** Plan und Spezifikation — Zweitprüfung des Entwurfs zu LH-FA-19 nach der Bearbeitung von F-925 bis F-938,
gegen Lastenheft, Entscheidungen des Users und die Hard Rules. Vorgänger:
[Erstprüfung](2026-12-25-komposition-entwurf.md).

**Gegenstand** (Zweig `komposition-entwurf`, Basis `ed443cd`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `68c0054d0294e867dc0a55b17e406e6090ebd1c41399bc93dfc735f6df745215` |
| `docs/plan/adr/README.md` | `0f0a29f1acf984d949cf6f03f6df53866e94ddd0d384e15bde1d8a0c082d1e0d` |
| `spec/architecture.md` | `ce01479b85303dbc0ade7e6359ec9227db3e3d8df0df96a5b40a4885e5867776` |
| `spec/specification.md` | `3ad662a56c8499c41a6436d4d803177141847cef5723d88606611fcbd973b883` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag, `git diff HEAD`, der Report der Erstprüfung, `AGENTS.md`
- Aus der Spezifikation LH-FA-19.a, `SPEC-077`, `SPEC-101`, `SPEC-102`, `SPEC-130` und `SPEC-131`; aus LH-FA-02.a, 03.a,
  04.a, 07.a, 09.a, 10.a, 16.a, 17.a und 18.a die berührten Absätze
- **Annahme:** Die beiden Fragen der Erstprüfung (F-925, F-932) hat der User noch nicht entschieden. Geprüft ist der
  Text so, wie er dem jeweiligen Vorschlag folgt.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Stand F-925 bis F-938

| ID | Stand | Hinweis |
|---|---|---|
| F-925 | behoben, Entscheidung offen | Anmelden mit dem Entstehen, Bedarf bleibt nach `provisionWithin`; Ablehnung ohne Meldung: F-942 |
| F-926 | behoben | Ausnahme steht an Bereitstellen, Bereitschaft, Nutzung und `onLost` |
| F-927 | behoben | Die Regel legt `required` und `onLost` selbst fest |
| F-928 | behoben | Eigener Absatz; Entscheidung 3 bleibt gewahrt |
| F-929 | behoben | `maxAge` muss größer als `observationInterval` sein |
| F-930 | im Kern behoben | Wechsel bei mehreren Grants: F-939; Grenzen der Rücknahme: F-945, F-946 |
| F-931 | im Kern behoben | Zwei Bedarfe desselben Grants: F-943 |
| F-932 | behoben, Entscheidung offen | Mein Vorschlag wirkt bei Begünstigten zu weit: F-940 |
| F-933 | behoben | — |
| F-934 | behoben | — |
| F-935 | im Kern behoben | Dauerhaft unbekannter Bedarf: F-947 |
| F-936 | behoben | — |
| F-937 | behoben | — |
| F-938 | behoben | — |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| Bedarf eines wartenden Grants | Geht auf: Vor dem Fenster steht der Stand auf ausstehend, `provisionWithin` zählt erst ab dem Versuch |
| Vorzeitiges Ende eines wartenden Grants | Geht auf: Der Entzug besteht aus der Abmeldung, `WITHDRAWN` folgt erst mit deren Beleg |
| `GRANT_END` bei weiter geltendem Grant | Geht mit einem Grant auf; mit mehreren F-939 |
| Ausnahme „allein durch einen anderen gültigen Grant“ | Geht auf: Der eigene Grant gibt den neuen Wert erst nach belegter Rücknahme heraus |
| Spätere Neubereitstellung | F-942, F-945 |
| `REVOKED` und `WITHDRAWN` nebeneinander | Eindeutig: `ownRevocation` zeigt den eigenen Teil, `WITHDRAWN` verlangt alles; nach einer Feststellung F-944 |
| Notfallregel mit Abbildung | Geht auf: Jede Voraussetzung ist genannt, sonst nicht freigebbar |
| Restore mit neuer und alter `needId` | Geht mit einem Bedarf je Grant auf; mit zweien F-943 |
| Audit-Ausfall | Kein Widerspruch: Das Anmelden wartet, das Abmelden läuft |
| Architektur und ADR | Stimmen mit der Spezifikation überein |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Beide sind Fehler.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-939 | MEDIUM | **Fehler.** Fällt eine Voraussetzung für mehrere Grants am selben Konto weg, wartet jeder Wechsel auf die anderen. Ein zurückgenommener Grant ist weiter gültig, und sein Empfänger kennt den Wert. Fall: Alice und Bob nutzen dasselbe Betriebskonto, beide Grants brauchen dieselbe Netzwerkfreigabe mit `WITHDRAW`. Sie fällt weg. Der Wechsel für Alice wartet auf den Grant von Bob und umgekehrt, bis `maxGrantWait`. So lange melden sich beide mit dem alten Passwort direkt am Ziel an, obwohl niemand mehr Zugang haben soll. | Entscheidung 2; `LH-FA-10` | `spec/specification.md` · „höchstens `maxGrantWait`; nach einem Notfall sofort“ (Z. 705); „Wechsel, der auf andere Grants wartet, stellt PAM“ (Z. 3451) | In der Zeile `GRANT_END`: „wartet auf andere gültige Grants, deren Zugang PAM nicht selbst gerade zurücknimmt oder zurückgenommen hat (`WITHDRAWING`, `WITHDRAWN`), …“. Der eine Wechsel erfüllt dann den Anlass aller zurückgenommenen Grants | Wechsel |
| F-940 | MEDIUM | **Fehler.** Der Empfänger darf das Ende seiner eigenen Voraussetzung mit feststellen. Für die Frage, wer begünstigt ist, zählt jetzt allein der eigene Entzug. Ist der belegt, gilt der Empfänger nicht mehr als begünstigt. Fall: Der Grant von Alice endet, PAM hat alles entzogen, die Netzwerkfreigabe ist noch offen, und deren Quelle ist ausgebaut. Alice stellt mit einer zweiten Person fest, dass die Freigabe beendet ist, obwohl sie ihr noch nützt. Das folgt aus meinem Vorschlag zu F-932; er war dafür zu weit gefasst. | Entscheidung 6: zwei nicht begünstigte Personen | `spec/specification.md` · „der Frage, wer begünstigt ist“ (Z. 3475); „beendeten, dessen Entzug dort nicht bestätigt“ (Z. 2584) | Ergänzen: „Beim Feststellen des Endes einer Voraussetzung gilt als begünstigt, wer durch den Grant begünstigt war, gleich wie weit der eigene Entzug ist.“ | Personen |

## Findings — LOW

Alle sieben sind Fehler. F-944 bestand schon im ersten Entwurf; ich hatte ihn übersehen.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-941 | LOW | **Fehler.** Laufend abgefragt wird nur für einen bereiten Grant. Nimmt PAM die Bereitmeldung zurück, endet nach dem Text auch das Abfragen. Fall: Die Quelle ist kurz gestört, der Grant ist nicht mehr bereit, Sitzungen laufen weiter. Danach fällt die Voraussetzung wirklich weg. Kommt keine Meldung `changed`, erfährt PAM es nicht, und `END` greift nie. Ebenso merkt es nicht, dass die Voraussetzung wieder besteht. | Entscheidung 2; `LH-FA-19`, Boundary | `spec/specification.md` · „PAM fragt jede Voraussetzung eines bereiten Grants“ (Z. 3440) | „PAM fragt jeden angemeldeten Bedarf und jede offene Abmeldung mindestens einmal je `maxAge` ab, bei einem bereiten Grant so oft, dass …“ | Ablauf |
| F-942 | LOW | **Fehler.** Beendet die andere Domäne eine Freigabe endgültig, kommt der Zugang nach `WITHDRAW` nie zurück. Der Bedarf bleibt angemeldet, steht aber auf `ENDED`; neue Bedarfe gibt es nur nach einer Ablehnung. Fall: Dort widerruft jemand die Freigabe und genehmigt sie später neu. Dafür braucht es einen neuen Bedarf, den PAM nicht anmeldet. Bei einer endgültigen Ablehnung sagt der Text außerdem nicht, dass PAM eskaliert, obwohl nun eine Person handeln muss; vor dem Fenster fiele das erst beim Beginn auf. | Entscheidung 2 | `spec/specification.md` · „Grant und Bedarf bleiben; besteht“ (Z. 3450); „meldet PAM jeden Bedarf des Grants ab und beginnt“ (Z. 3437) | „Steht der Bedarf nach `WITHDRAW` auf `FAILED` oder `ENDED`, gilt dasselbe wie bei einer endgültigen Ablehnung.“ Dort ergänzen: „eskaliert sofort, auch vor dem Beginn des Fensters“ | Ablauf |
| F-943 | LOW | **Fehler.** Nennt die Quelle nach einem Restore zwei Bedarfe für denselben Grant, ist nicht erkennbar, welcher gilt. Eine Kennung hat keine Reihenfolge, und `KnownNeed` nennt keinen Zeitpunkt. Fall: Nach einer Ablehnung gab es einen zweiten Versuch; der erste Bedarf wird dort noch beendet. PAM übernimmt den ersten und meldet den zweiten, bestätigten ab. | `LH-FA-17` | `spec/specification.md` · „übernimmt es für einen geltenden Grant den Bedarf“ (Z. 3506); „KnownNeed { needId: UUID“ (Z. 5699) | `KnownNeed` um `requiredAt` und `released` ergänzen: „PAM übernimmt je `reference` den zuletzt angemeldeten, nicht abgemeldeten Bedarf.“ Gibt es keinen, gilt es wie eine endgültige Ablehnung | Restore |
| F-944 | LOW | **Fehler.** Nach einer Feststellung wird der Zugang nie „vollständig entzogen“. Der Entzug ist dann `REVOKED`, der Stand der Voraussetzung bleibt aber unbekannt, und Unbekanntes verhindert `WITHDRAWN`. Fall: Die Quelle ist ausgebaut, zwei Personen stellen das Ende fest. Der Status bleibt trotzdem auf Dauer „Entzug ausstehend“. | Entscheidungen 4 und 6 | `spec/specification.md` · „Unbekanntes verhindert `READY` und `WITHDRAWN`“ (Z. 3491) | „Ein Teil oder eine Voraussetzung, deren Ende zwei Personen festgestellt haben, zählt nicht als unbekannt.“ | Status |
| F-945 | LOW | **Fehler.** Manche Rücknahme nach `WITHDRAW` lässt sich nie belegen, und dann stellt PAM nie neu bereit. LH-FA-04.a sagt dagegen, dass Überlebendes einen neuen Versuch nicht aufhält. Fall: Für das Konto gilt keine Wechselregel, oder die Abbildung nennt etwas nicht Beendbares. Die Freigabe fällt eine Minute aus. Danach bleibt der Zugang bis zum Ende des Grants gesperrt, obwohl derselbe Empfänger den alten Wert ohnehin kennt. | Entscheidung 2: zurücknehmen, nicht beenden | `spec/specification.md` · „Wechsel, der auf andere Grants wartet, stellt PAM“ (Z. 3451); „Überlebendes hält einen neuen Versuch nicht auf“ (Z. 302) | „Was sich nicht beenden oder ohne Wechselregel nicht wechseln lässt, hält den neuen Versuch nicht auf; es bleibt Exposition.“ Wer `WITHDRAW` freigibt, sieht das | Wegfall |
| F-946 | LOW | **Fehler.** Die Maßnahmen einer Rücknahme haben kein Feld. `Provisioning` führt nur Teile und Voraussetzungen; seit `WITHDRAW` gehören auch Sitzungen, Leases, Überlebendes und Wechsel dazu, je mit Beleg und Frist. `Revocation` passt nicht, denn sie nennt einen Endegrund. Fall: PAM startet während der Rücknahme neu und weiß nicht, welche Maßnahme schon belegt ist und wann sie fällig war. Der spätere Entzug soll genau das übernehmen. | `LH-FA-17`; LH-FA-10.a, „Ende während einer Rücknahme“ | `spec/specification.md` · „hardExpiry: Boolean, parts: List&lt;PartState&gt;“ (Z. 5359); „Der Entzug übernimmt deren offene Maßnahmen“ (Z. 1498) | `withdrawal: List<RevocationMeasure>` in `Provisioning`, nur während und nach einer Rücknahme besetzt, auch mit einer Abmeldung vor dem Ende | Schema |
| F-947 | LOW | **Fehler.** Weiß die andere Domäne nach eigener Auskunft nicht mehr, ob zum Bedarf etwas besteht, bleibt der Entzug für immer offen. Fall: Sie ist aus einer Sicherung wiederhergestellt und kennt den Bedarf nicht; `status` antwortet mit `UNKNOWN`. Die Quelle ist eingebunden, also trifft der einzige Satz zum Feststellen nicht zu. PAM eskaliert ohne Ende. | Entscheidung 6 | `spec/specification.md` · „Ist die Quelle dauerhaft ausgebaut“ (Z. 3477); „sonst mit `UNKNOWN`. `REJECTED` bei“ (Z. 5717) | „Kann die Quelle das Ende auf Dauer nicht belegen, etwa weil sie ausgebaut ist oder den Bedarf nicht mehr kennt, stellen zwei …“ Frage 1 | Personen |

## Findings — INFO

Keine.

## Fragen an den User

Die beiden Fragen der Erstprüfung (F-925, F-932) sind weiter offen. Neu ist:

1. **Dürfen zwei nicht begünstigte Personen das Ende auch feststellen, wenn die andere Domäne noch da ist, den Bedarf
   aber nicht mehr kennt? (F-947)** Mein Vorschlag: ja. Sonst bleibt der Zugang für immer „Entzug ausstehend“. Der
   Preis: Die beiden müssen im Ziel selbst nachsehen, denn von der anderen Domäne kommt kein Beleg.

## Nicht geprüft

- Stände von open-iam nach `061dc64fe` und von open-net nach `fca4b4c`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 0 | 0 | 0 |
| MEDIUM | 2 | 2 | 0 |
| LOW | 7 | 7 | 0 |
| INFO | 0 | – | – |

## Verdikt

Alle vierzehn Findings der Erstprüfung sind behoben oder im Kern behoben. Vor dem Merge zu beheben sind F-939 (altes
Passwort gilt weiter, weil Grants aufeinander warten) und F-940 (Begünstigte stellen das Ende mit fest). Von den
LOW-Findings betreffen F-941 und F-944 den Schutz und den Status am stärksten. Danach genügt eine kurze Nachprüfung.
