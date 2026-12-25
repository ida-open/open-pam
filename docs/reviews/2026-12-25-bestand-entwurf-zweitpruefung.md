# Review-Report: Zweitprüfung zu effektiven Rechten und Bestandsaufnahme — 2026-12-25

**Review-Art:** Plan und Spezifikation — Bearbeitung von F-884 bis F-902 aus
[2026-12-25-bestand-entwurf.md](2026-12-25-bestand-entwurf.md) in Spezifikation und Architektur, gegen Lastenheft,
Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `bestand-entwurf`, Basis `1e83bc5`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `2a19c21a23b351aae525347c07465cc227bd16ad1e2bf58d0b62e726f5397cf2` |
| `docs/plan/adr/README.md` | `0f0a29f1acf984d949cf6f03f6df53866e94ddd0d384e15bde1d8a0c082d1e0d` |
| `spec/architecture.md` | `f33c6d902c114b9d71feef63af739f2f55e4b5fc4cad25f063f2f542dabaeb4d` |
| `spec/specification.md` | `1a6a53e5aedc4be727c212c8af03f8ae5db39ce1d0143125647be1d711427289` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag, die sechs Entscheidungen des Users, `git diff HEAD`, der Report der Erstprüfung
- LH-FA-05.a, LH-FA-14.a, `SPEC-122` bis `SPEC-124`, `SPEC-077`, `SPEC-088` und `SPEC-090` vollständig; die geänderten
  Stellen in LH-FA-02.a, 03.a, 04.a, 10.a, 18.a, 18.b, `SPEC-116` und Architektur; LH-FA-11.a
- Die drei Fragen der Erstprüfung sind noch nicht entschieden. Geprüft ist die Umsetzung meiner Vorschläge dazu.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Stand F-884 bis F-902

| ID | Stand | Hinweis |
|---|---|---|
| F-884 | im Kern behoben | Recht und Stelle zählen zusammen; mehrere Ressourcen F-905, Deckung F-906 |
| F-885 | behoben | `conveys` an allen Teilen und an der Notfallregel |
| F-886 | teilweise behoben | Grundrechte kommen über `conveys` zurück: F-903; Namen: F-904 |
| F-887 | behoben | Beide Richtungen werden gefragt |
| F-888 | im Kern behoben | Feld, Takt und Folge stehen; Nachfolge F-907, Notfall F-910 |
| F-889 | im Kern behoben | Laufende Grants gehen auf; neue und begonnene F-909 |
| F-890 | behoben | Nach einem Mehr kein neuer Versuch von selbst |
| F-891 | behoben | Schlüssel, Art und Zuordnung erfasst |
| F-892 | behoben | Ende ohne Entzug: F-911 |
| F-893 | behoben | — |
| F-894 | behoben | Konto eines Workloads: F-912 |
| F-895 | behoben | Eigene Objekte ohne Entzug: F-911 |
| F-896 | behoben | Schritt 6 verweist auf die eine Liste in LH-FA-10.a |
| F-897 | behoben | — |
| F-898 | wie vorgeschlagen, Entscheidung offen | Abgrenzung ist eindeutig |
| F-899 | behoben | — |
| F-900 | behoben | — |
| F-901 | behoben | — |
| F-902 | behoben | — |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| Recht und Stelle bei mehreren Ressourcen, `CLASS`, `combined` | F-905 |
| `SCOPE` gegenüber einer Ressource | F-906 |
| Begrenzte Sitzung (`OPERATION_RESTRICTION`) | Geht auf: Die Begrenzung ist nachgewiesen, das Konto selbst zählt dann nicht |
| Laufender Entzug, Rücknahme, neuer Versuch | Laufender Grant geht auf; sonst F-909 |
| Neuer Versuch durch eine Person, Ursache besteht noch | Geht auf: Das Lesen vor der Bereitstellung beendet den Grant |
| Geänderte Zuordnung bei Verlängerung | Geht auf: Der neue Grant liest eigene `accounts`, der alte endet |
| Geänderte Zuordnung bei Nachfolge | F-907 |
| Nach einem Restore | Geht auf: Der Eintrag nennt das Konto |
| Ende und Schlüssel der Befunde | Eindeutig; Ende durch `LIST` F-903, Betriebskonten F-908, Stilllegung F-911 |
| Personenregel beim Hinnehmen | Geht auf, außer bei Workloads: F-912 |
| `UNOBSERVABLE` | Geht auf: gesehen heißt Anzeige, später entstanden Eskalation |
| Architektur | Pfeil und Zugang stehen; kein Zyklus |
| Erweiterung gegenüber dem Lastenheft | Keine |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Alle sechs sind Fehler.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-903 | MEDIUM | **Fehler.** Grundrechte zählen über den Umweg der Abbildungen doch als Mehr. Es zählt jedes Recht, das irgendeine Abbildung der Klasse in `conveys` nennt, und `conveys` nennt alles, was eine Rolle verschafft, also auch `CONNECT`. Fall 1: Eine neue Abbildung nennt `CONNECT`. Ab da ist `CONNECT` an jeder anderen Datenbank bei jedem Empfänger ein Mehr; laufende Grants mit `RIGHTS_BOUNDED` verlieren ihre Bedingung, und mit `END` enden sie. Fall 2: Ein solches Recht liefert nur `EFFECTIVE`, nicht `LIST`. Der nächste vollständige Lauf zeigt den Befund nicht und beendet ihn samt Hinnahme, die nächste Prüfung öffnet ihn neu. Die Regel stammt aus meinem Vorschlag zu F-886; er war falsch. | `LH-FA-05`, Happy Path; Frage 1 der Erstprüfung | `spec/specification.md` · „Abbildung der Klasse in `conveys` nennt. Übliche Grundrechte jedes Kontos sind kein Mehr“ (Z. 354); `spec/specification.md` · „`conveys` nennt alles, was sie im Ziel verschafft“ (Z. 5019); `spec/specification.md` · „und ihn nicht mehr zeigt“ (Z. 1557) | Als Mehr und als Befund zählt allein, was in `privileged` steht; `EFFECTIVE` und `LIST` liefern dieselbe Menge. Was eine Abbildung darüber hinaus nennt, begrenzt PAM nicht: Wer sie freigibt, sieht, welche ihrer Rechte nicht als privilegiert gelten. Damit entfällt auch F-904, Fall 1. Frage 1 | Umfang |
| F-904 | MEDIUM | **Fehler.** Einen unbekannten Namen kann der Adapter nicht melden, weil ihn niemand nennt: `RightsCall` enthält keine Namen aus `conveys`, und `RightsDecl` führt nur `privileged`. Fall 1: Eine Abbildung nennt `BACKUP`, der Adapter liest es nicht und weiß davon nichts. Die Antwort gilt als vollständig, und `BACKUP` an einer anderen Stelle bleibt unbemerkt. Fall 2: Die Abbildung schreibt `admin`, der Adapter liefert `ADMIN`. Dann ist das genehmigte Recht selbst ein Mehr. | `LH-FA-05`, Boundary | `spec/specification.md` · „kennt er einen dort genannten Namen nicht, steht das in `limits`“ (Z. 5448); `spec/specification.md` · „RightsQuery = EFFECTIVE { accountKeys: Set<Text>, roles: Set<Text> }“ (Z. 5429) | Den Satz zu `limits` streichen und beim Freigeben prüfen: `RightsDecl` nennt mit `known` alle Namen, die der Adapter liefern kann, `privileged` ist ein Teil davon. Eine Abbildung oder Notfallregel mit einem Namen außerhalb weist PAM bei `RIGHTS_BOUNDED` ab, sonst zeigt es ihn der freigebenden Person | Vertrag |
| F-905 | MEDIUM | **Fehler.** Bei mehreren Ressourcen ist `GRANT_RESOURCE` nicht eindeutig. Ein Grant hat eine Menge von Ressourcen, seine Teile kommen aus einer Abbildung je Ressource, nennen diese aber nicht. Fall: Der Grant erfasst Datenbank 1 mit `READ` und Datenbank 2 mit `ADMIN`, jeweils an `GRANT_RESOURCE`. Gilt das für alle Ressourcen des Grants, fällt ein von Hand gegebenes `ADMIN` an Datenbank 1 nicht auf. Mit einer Abbildung für `CLASS` ist es ebenso, und bei `combined` ist offen, welcher der beiden Grants gemeint ist. | `LH-FA-05`, Boundary; F-884 | `spec/specification.md` · „ConveyedRight { right: Text, at: GRANT_RESOURCE“ (Z. 5003); `spec/specification.md` · „`parts` nennt die Teile mit den festgestellten Konten und Rollen“ (Z. 5090) | „Beim Entstehen ersetzt PAM `GRANT_RESOURCE` in `parts` durch die Ressource, für die der Teil gilt; im Grant kommt es nicht vor.“ Zu `combined`: „`GRANT_RESOURCE` ist dort die Ressource, für die diese Abbildung gilt.“ | Vergleich |
| F-906 | MEDIUM | **Fehler.** Wann eine Stelle eine andere deckt, steht nicht da. Verglichen wird das Recht zusammen mit der Stelle. Fall 1: Die Abbildung gibt `ADMIN` im ganzen Bereich (`SCOPE`), der Adapter liefert `ADMIN` je Datenbank. Als Paar ist nichts gleich, also gilt jedes genehmigte Recht als Mehr. Fall 2: `EffectiveRight` nennt nur einen `resourceKey`, die Abbildung eine `ResourceRef` mit Klasse. Haben eine Rolle und eine Datenbank denselben Schlüssel, hält PAM sie für dieselbe Stelle. | `LH-FA-05`, Happy Path; F-884 | `spec/specification.md` · „Verglichen und abgezogen wird immer das Recht zusammen mit der Stelle, an der es gilt“ (Z. 384); `spec/specification.md` · „Ohne `resourceKey` gilt das Recht im ganzen Bereich“ (Z. 5445) | „Ein Recht an `SCOPE` deckt dasselbe Recht an jeder Stelle des Bereichs, eines an einer Ressource nur das an ihr.“ In `EffectiveRight` und `RightsFinding` statt `resourceKey` eine `resource: ResourceRef?`; ohne sie gilt das Recht im ganzen Bereich | Vergleich |
| F-907 | MEDIUM | **Fehler.** Eine Nachfolge kann alle Grants beenden. Der Grant behält seine `accountKey`; der neue Adapter kann dasselbe Konto aber unter einer anderen Kennung führen, was LH-FA-07.a für Credentials ausdrücklich vorsieht. Auch die Namen der Rechte können andere sein; die Übersetzung kennt nur Klassen, Felder und Schlüssel. Fall: Der alte Adapter nennt ein Konto mit seinem Pfad, der neue mit einer Sicherheitskennung. Nach dem Übergang nennt `accountsOf` das festgehaltene Konto nicht mehr, und jeder Grant endet mit `REASSESSED`; mit anderen Namen ist jedes genehmigte Recht ein Mehr. | LH-FA-18.b, „Übergang“; LH-FA-02.a, „Nachfolge einer Bindung“ | `spec/specification.md` · „Gehört das festgehaltene Konto nicht mehr allein dem Empfänger, endet der Grant“ (Z. 370); `spec/specification.md` · „außerdem die Verweise auf die Bindung und auf die übersetzten Fassungen“ (Z. 5086); `spec/specification.md` · „Nachfolge, wenn der Adapter dieselbe Kennung am Konto liest“ (Z. 876) | In LH-FA-18.b, Schritt 2 nennt `replaces` auch die Zuordnung der Namen in `conveys`. Die `accountKey` übersetzt PAM vor der Freigabe: Es liest für jeden Empfänger das Konto an der neuen Bindung, zeigt beide Kennungen und hält die neue im Übergang fest. Fehlt eine oder ist sie mehrdeutig, sieht die freigebende Person, welcher Grant endet. `SPEC-090` nennt `accounts` und `parts` unter dem, was sich ändert | Nachfolge |
| F-908 | MEDIUM | **Fehler.** Betriebskonten, die PAM herausgibt oder vermittelt, erscheinen als fremd, sobald gerade kein Grant gilt. `FOREIGN` ist jedes privilegierte Recht, das PAM weder bereitgestellt noch übernommen hat; ein Konto mit Wechselregel ist „aufgenommen“, nicht übernommen. Fall: PAM verwaltet das Passwort von `root`. Nachts gilt kein Grant, der Lauf meldet jedes Recht von `root` und eskaliert. Morgens deckt ein Grant die Rechte, der Befund endet samt Hinnahme, abends beginnt es neu. Das habe ich in der Erstprüfung übersehen. | `LH-FA-14`, „unterscheidet … fremdverwaltete“ | `spec/specification.md` · „ein privilegiertes Recht oder Konto, das PAM weder bereitgestellt noch übernommen hat“ (Z. 1569); `spec/specification.md` · „**Aufnahme eines Kontos:** PAM liest die stabile Kennung“ (Z. 677) | „Kein fremdes Recht ist, was eine geltende Abbildung oder Notfallregel an einem Konto oder einer Rolle ihrer Teile `RELEASE` oder `SESSION` in `conveys` nennt, auch wenn gerade kein Grant gilt. Was darüber hinausgeht, ist `FOREIGN`.“ | Einordnung |

## Findings — LOW

Alle vier sind Fehler.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-909 | LOW | **Fehler.** Beim laufenden Entzug passen drei Sätze nicht zusammen. Ein „neuer Grant“ soll warten; beim Entstehen gibt es aber keinen Zustand dafür, er entsteht mit der letzten Genehmigung oder gar nicht. Und endet ein anderer Grant desselben Empfängers, während PAM bereitstellt, nimmt PAM nach dem Punkt davor alles zurück und beginnt nicht von selbst neu, nach diesem wartet es. | F-889; LH-FA-03.a, Schritt 4 | `spec/specification.md` · „wartet ein neuer Grant und jede Bereitstellung, bis der Entzug belegt ist“ (Z. 401); `spec/specification.md` · „nimmt PAM bei beidem das Bereitgestellte zurück“ (Z. 398) | „Beruht ein Mehr allein auf einem Recht, das PAM gerade entzieht, entsteht der Grant trotzdem und wartet beim Beginn. Vor der Meldung als bereit wartet PAM auf den Beleg, ohne zurückzunehmen, höchstens bis `provisionWithin`; danach gilt „Unvollständig“, und PAM beginnt mit dem Beleg von selbst neu.“ | Ablauf |
| F-910 | LOW | **Fehler.** Für einen Notfall-Grant widersprechen sich zwei Stellen. Nach LH-FA-05.a endet jeder Grant, dessen Konto nicht mehr allein dem Empfänger gehört. Nach LH-FA-02.a zählen bei einem Notfall-Grant nur Abbildung und Schritt 6, und „Beenden“ in LH-FA-09.a nennt den Fall nicht. Fall: Während eines Notfalls geht das Konto auf eine andere Person über; ob das Recht dort bleibt, hängt davon ab, welche Stelle gilt. | F-888; LH-FA-09.a, „Beenden“ | `spec/specification.md` · „Bei einem Notfall-Grant zählen nur Abbildung und die Prüfung nach Schritt 6“ (Z. 124); `spec/specification.md` · „Der Notfall endet mit `maxDuration`, wenn die auslösende Person ihn beendet“ (Z. 1301) | In LH-FA-02.a „… nur die Zuordnung seiner Konten, Abbildung und …“ und in LH-FA-09.a denselben Grund ergänzen. Nicht lesbar beendet auch hier nichts | Notfall |
| F-911 | LOW | **Fehler.** Ein abgelaufenes eigenes Objekt ohne Entzug geht mit der Stilllegung verloren. „Eine Exposition bleibt bei ihrem Entzug“ trifft es nicht, denn die BLF führt es nicht, und es gibt keinen. Außerdem endet sein Befund nach der Feststellung durch zwei Personen nicht, weil er nur durch einen Lauf oder mit der Bindung endet; an einer nicht vollständig lesbaren Klasse bleibt er also stehen. | F-892, F-895; LH-FA-18.b, „Mit Rest stilllegen“, Nr. 5 | `spec/specification.md` · „Eine Exposition bleibt bei ihrem Entzug“ (Z. 1611); `spec/specification.md` · „entfernt es der Betreiber im Ziel, und es gilt“ (Z. 1567) | „Ein Befund `EXPIRED` ohne eigenen Entzug bleibt nach `RETIRED` als Exposition bestehen, bis „Fehlen im Ziel feststellen“ erfüllt ist; damit endet er auch an einer Bindung in Betrieb.“ | Nachfolge |
| F-912 | LOW | **Fehler.** Für das Konto eines Workloads fehlen die Personen dahinter. Begünstigt ist, „wem das Konto zugeordnet ist“, hier also der Workload. Dass er die ihm zugeordneten Personen begünstigt, sagt LH-FA-18.a nur für einen Grant. Fall: Ein Dienstkonto hat ein fremdes Administratorrecht. Eine Person, die den Dienst betreut, nimmt es ohne Erklärung hin. | Entscheidung 4; F-894 | `spec/specification.md` · „begünstigt ist auch, wem das Konto des Befunds zugeordnet ist“ (Z. 1598); `spec/specification.md` · „Begünstigt ein Grant einen technischen Dienst (Workload), begünstigt er an jeder Stelle“ (Z. 2563) | „… zugeordnet ist, bei einem Workload jede ihm zugeordnete Person (`SPEC-063`). Ist diese Zuordnung nicht lesbar, gilt dieselbe Erklärung.“ | Personen |

## Findings — INFO

Keine.

## Fragen an den User

1. **Welche Rechte zählen als „mehr als genehmigt“? (F-903)** Das ist Frage 1 der Erstprüfung mit geändertem
   Vorschlag: allein die Rechte, die der Adapter als privilegiert nennt. Der Preis: Führt eine Abbildung ein Recht auf,
   das der Adapter nicht so einstuft, fällt es an anderer Stelle nicht auf. Wer die Abbildung freigibt, sieht das.

Die Fragen 2 und 3 der Erstprüfung bleiben unverändert offen.

## Nicht geprüft

- Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 0 | 0 | 0 |
| MEDIUM | 6 | 6 | 0 |
| LOW | 4 | 4 | 0 |
| INFO | 0 | – | – |

## Verdikt

Die meisten Findings sind behoben, und der Vergleich nach Recht und Stelle ist der richtige Weg. Vor dem Merge zu
beheben sind die MEDIUM-Findings, zuerst F-903 (Grundrechte beenden Grants), F-905 (ein Mehr bleibt unbemerkt) und F-907
(Nachfolge beendet Grants). Danach genügt eine Nachprüfung der geänderten Stellen.
