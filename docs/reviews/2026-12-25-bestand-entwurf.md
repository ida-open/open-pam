# Review-Report: Entwurf zu effektiven Rechten und Bestandsaufnahme — 2026-12-25

**Review-Art:** Plan und Spezifikation — Entwurf zu LH-FA-05 und LH-FA-14 in Spezifikation, Architektur und
[ADR-0001](../plan/adr/0001-modulschnitt.md), dazu die Umsetzung von F-881 bis F-883 (Commit `340681f`), gegen
Lastenheft, Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `bestand-entwurf`, Basis `1e83bc5`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `2a19c21a23b351aae525347c07465cc227bd16ad1e2bf58d0b62e726f5397cf2` |
| `docs/plan/adr/README.md` | `0f0a29f1acf984d949cf6f03f6df53866e94ddd0d384e15bde1d8a0c082d1e0d` |
| `spec/architecture.md` | `e4f68c9b60786c9f1d309afb9b431771a2c94b3137f1ee1be3565bae0e10d408` |
| `spec/specification.md` | `9b72359702956f54dadfaf59b9edcc23d22ad9a033274f2b09b286560c2b269c` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag mit den sechs Entscheidungen des Users, `git diff HEAD`, Commit `340681f`, `AGENTS.md`, aus
  `spec/lastenheft.md` LH-FA-05 und LH-FA-14
- Aus der Spezifikation die neuen Abschnitte; LH-FA-02.a, 03.a, 04.a, 10.a, 11.a und 18.a, soweit sie Prüfung,
  Neubewertung, Entzug und Abweichungen regeln; aus 06.a, 08.a, 09.a, 15.a, 16.a und 18.b die berührten Absätze;
  `SPEC-018`, `SPEC-030`, `SPEC-077`, `SPEC-087` bis `SPEC-090`, `SPEC-101` und `SPEC-116`
- Aus open-iam am Stand `061dc64fe` SPEC-679 Nr. 1
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Stand F-881 bis F-883

| ID | Stand | Hinweis |
|---|---|---|
| F-881 | behoben | Die Lücke nennt den Befund; zwei Personen schließen ihn |
| F-882 | behoben | Die Erklärung gilt nur nach geordnetem Ende jedes Prozesses, sonst wie ein Absturz |
| F-883 | behoben | `RecoveryCheck` nennt `restoreId`; `BOTH` ohne sie wirkt wie `RESTORE_UNDECLARED` |

## Entscheidungen des Users

| Nr. | Umsetzung |
|---|---|
| 1 | Umgesetzt; der Vergleich trägt noch nicht: F-884 bis F-886 |
| 2 | Umgesetzt; greift auch bei einem laufenden Entzug: F-889; Codes: F-896 |
| 3 | Umgesetzt; dauerhafte Meldungen: F-893, F-897 |
| 4 | Umgesetzt; zu weit wirkende Hinnahme F-891, Ausschluss der Begünstigten F-894, Abweichungen F-898 |
| 5 | Umgesetzt; trifft auch Bindungen, die nie vollständig lesbar sind: F-893 |
| 6 | Umgesetzt; Genehmigende: F-899 |

## Lastenheft

| Anforderung | Ergebnis |
|---|---|
| LH-FA-05, Happy Path | Geht für bereitgestellte Rechte auf; Herausgabe und Sitzung: F-885 |
| LH-FA-05, Boundary: vorhandene Rechte | Geht nicht in jedem Fall auf: F-884, F-890 |
| LH-FA-05, Negative: Grenze nicht erzwingbar | Geht auf (`GRANT_MAPPING_TOO_BROAD`, `GRANT_CONDITION_NOT_ENFORCED`) |
| LH-FA-05, Rolle kann sich selbst Rechte geben | Geht auf: `OBTAINABLE` zählt wie `HELD`, schon die Abbildung wird abgewiesen |
| LH-FA-05, Out-of-Scope | Eingehalten: Zusage nur für den Bereich der beteiligten Bindungen |
| LH-FA-14, Happy Path | Geht auf, wo der Adapter Rechte liest; zusammengefallene Befunde: F-891 |
| LH-FA-14, Boundary: unvollständiger Lauf | Geht auf |
| LH-FA-14, Negative: fremde Ressource | Geht auf |
| LH-FA-14, Boundary: überbreite Rechte | Geht auf: gemeldet; entfernt nur Eigenes oder nach Entscheidung |
| Keine Neuerzeugung von Sitzungen und Leases | Eingehalten |
| Erweiterung gegenüber dem Lastenheft | Keine |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| Rechte mehrerer Grants desselben Empfängers | Abziehen und `combined` gehen auf, sobald die Ressource zählt: F-884 |
| Grants verschiedener Empfänger am selben Konto | Ein Mehr ist dort richtig; das Teilen selbst verhindert F-887 |
| Selbst verschaffbare Rechte | Gehen auf |
| Rollen und Gruppen als Inhaber | Im Vertrag vorhanden, im Befund nicht: F-891 |
| Offene Entzüge | Im Bestand berücksichtigt, bei der Prüfung nicht: F-889 |
| Konten: mehrdeutig, geändert, nicht lesbar | F-887, F-888 |
| Arten und Reihenfolge | Eindeutig; eigene Objekte ohne Ressource F-892 |
| Teilausfall einer Quelle | Geht auf: Ein Befund endet nur mit vollständigem Lesen derselben Stelle |
| Freigabesperre | Hindert den Lauf der BLF nicht; nach einem Restore wartet er, wie der Text es sagt |
| `withheld` bei `coordinationRef` | Richtig beschrieben, aber nicht auswertbar: F-897 |
| Notfall-Grant ohne Abbildung | Bleibt nach LH-FA-10.a bis zum Ende, mit Eskalation; Soll fehlt: F-885, Hinweis F-902 |
| LH-FA-11.a | Kein Widerspruch |
| Wiederherstellungsprotokoll | Kein neuer Eintrag nötig: Läufe und Hinnahmen zählen nach einem Restore nicht; das Konto des Grants gehört in `targets` (F-888) |
| LH-FA-18.b | F-895 |
| Architektur | Kein Zyklus; Pfeil und Zugang: F-900 |
| ADR und Index | Stimmen mit der Spezifikation überein |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Fehler sind F-884 bis F-894, Ergänzung ist F-895.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-884 | MEDIUM | **Fehler.** Der Vergleich kennt die Ressource nicht. `conveys` ist eine Menge von Namen; `EffectiveRight` führt `resourceKey` getrennt, und `right` nutzt dieselben Namen. Fall: Der Grant gibt `ADMIN` an Datenbank 1. Der Empfänger hat von Hand `ADMIN` an Datenbank 2, an derselben Bindung. Nach dem Namen ist kein Mehr da, und PAM sagt mit `RIGHTS_BOUNDED` eine Begrenzung zu, die nicht besteht. Dasselbe gilt beim Abziehen anderer Grants. | `LH-FA-05`, Boundary; Entscheidung 1 | `spec/specification.md` · „`right` nutzt dieselben Namen wie `conveys` (`SPEC-088`). `OBTAINABLE`“ (Z. 5395); `spec/specification.md` · „mit dem, was die Teile des Grants verschaffen (`conveys`)“ (Z. 373) | `conveys` nennt je Recht auch, woran es gilt: an der Ressource des Grants, an einer genannten anderen oder im ganzen Bereich. Verglichen und abgezogen wird das Paar aus Recht und Ressource; ein Recht ohne `resourceKey` gilt im ganzen Bereich | Vergleich |
| F-885 | MEDIUM | **Fehler.** Für `RELEASE` und `SESSION` fehlt das Soll. `conveys` gibt es allein bei `PROVISIONED`; geprüft wird aber auch das genutzte Konto oder die Rolle. Fall: Ein Grant gibt das Credential eines Betriebskontos heraus. Jedes Recht des Kontos ist ein Mehr. Mit `RIGHTS_BOUNDED` ist der Grant nie möglich, ohne die Bedingung entsteht bei jedem ein Befund `EXCESSIVE`, der eskaliert. Eine Notfallregel mit diesen Wegen hat gar keine Abbildung, die etwas nennen könnte. | `LH-FA-05`, Happy Path; `SPEC-077` | `spec/specification.md` · „RELEASE { bindingId: Text, class: Text, account: Text?, role: Text?, survivors: Survivors }“ (Z. 4957); `spec/specification.md` · „das Konto oder die Rolle, die er nutzt“ (Z. 364); `spec/specification.md` · „`GRANT_CONDITION_NOT_ENFORCED`. **Audit:** PAM hält je Prüfung“ (Z. 393) | `conveys` auch an `RELEASE` und `SESSION`, bei der Notfallregel an `EmergencyAccess`; wer freigibt, sieht es. Bei einer Sitzung zählt, was der Vermittler nachweislich zulässt (`OPERATION_RESTRICTION`). Den Nachweis nach `RightsDecl` auch beim Freigeben der Notfallregel prüfen | Vergleich |
| F-886 | MEDIUM | **Fehler.** Welche Rechte ein Mehr sein können, steht nicht da. `LIST` liefert die aus `privileged`; für `EFFECTIVE` fehlt eine Aussage, und „effektiv“ ist jedes Recht. Fall: Jedes Konto darf sich über eine Standardgruppe anmelden und öffentliche Objekte lesen. Das nennt keine Abbildung. Mit `RIGHTS_BOUNDED` wird jeder Grant abgelehnt, ohne sie hat jeder Empfänger einen Befund. Liest ein Adapter dagegen nur Privilegiertes, weiß PAM nicht, dass etwas fehlt. | `LH-FA-05`, Happy Path; `LH-FA-14`: „privilegierte Konten, Rechte“ | `spec/specification.md` · „`LIST` liefert jedes Konto und jedes Recht aus `privileged` im Bereich“ (Z. 5397); `spec/specification.md` · „ist jedes Recht, das ein Konto im Ziel nutzen kann“ (Z. 340) | Eine Menge für beide Abfragen festlegen: Es zählt jedes Recht aus `privileged` und jedes, das eine Abbildung der Klasse in `conveys` nennt. Alles andere ist kein Mehr; wer die Bindung freigibt, sieht `privileged`. Frage 1 | Umfang |
| F-887 | MEDIUM | **Fehler.** Ein geteiltes Konto fällt beim Bereitstellen nicht auf. Verlangt ist allein, dass dem Empfänger genau ein Konto zugeordnet ist; ob es auch anderen gehört, prüft PAM nicht, obwohl `ownerOf` dafür `AMBIGUOUS` kennt. Fall: Alice und Bob ist je allein das Konto `ops` zugeordnet. Bob genehmigt den Antrag von Alice; PAM gibt `ops` das Recht, und Bob hat es auch, ohne Grant. | `LH-FA-03`, Funktionstrennung; `LH-FA-05` | `spec/specification.md` · „verlangt genau ein zugeordnetes Konto“ (Z. 359); `spec/specification.md` · „OwnerResult = OWNER { subject: SubjectRef }“ (Z. 5359) | „… verlangt genau ein zugeordnetes Konto, das allein ihm gehört.“ PAM fragt dafür auch `ownerOf`; bei `AMBIGUOUS`, `NOT_ASSIGNED` oder einem anderen Subjekt `TARGET_ACCOUNT_AMBIGUOUS`, bei `UNREADABLE` `TARGET_ACCOUNT_UNREADABLE` | Konten |
| F-888 | MEDIUM | **Fehler.** Das festgehaltene Konto hat kein Feld, und eine geänderte Zuordnung bleibt ohne Folge. `parts` nennt bei `PROVISIONED` nur die Rolle. „Bewertet PAM ihn neu“ führt ins Leere: LH-FA-02.a zählt die Zuordnung nicht zu dem, was zählt, und sagt nicht, wie oft PAM sie liest. Fall: Das Konto `a7` geht von Alice auf Bob über, Alice bekommt `a9`. Der Grant von Alice dürfte auch jetzt entstehen, bleibt also bestehen, und Bob nutzt das Recht an `a7`. Nach einem Restore fehlt das Konto im Eintrag des Protokolls. | `LH-FA-05`; `LH-FA-10`; `LH-FA-17` | `spec/specification.md` · „Der Grant hält die stabile Kennung des Kontos fest“ (Z. 362); `spec/specification.md` · „`parts` nennt die Teile mit den festgestellten Konten und Rollen“ (Z. 5040); `spec/specification.md` · „Es zählen Vorgaben, Mitgliedschaft und Bestehen des Empfängers“ (Z. 112) | Feld in `SPEC-090`: je Stelle in `parts` die `accountKey`; der Eintrag nach `SPEC-116` nennt sie in `account`. In LH-FA-02.a: PAM liest die Zuordnung beim Beginn und mindestens je `maxEnvironmentAge`. Gehört das festgehaltene Konto nicht mehr allein dem Empfänger, endet der Grant (`REASSESSED`); ist sie nicht lesbar, läuft er weiter, und PAM eskaliert, wie bei Gruppen | Konten |
| F-889 | MEDIUM | **Fehler.** Ein Recht, das PAM gerade entzieht, gilt als Mehr. Abgezogen werden nur gültige Grants; LH-FA-14.a kennt dagegen offene Entzüge. Fall: Alice hat zwei Grants, einen mit `RIGHTS_BOUNDED`. Der andere endet um 17:00, der Entzug braucht eine Minute. Liest PAM in dieser Minute, ist die Bedingung weggefallen, und mit `END` endet auch der zweite Grant. Beim Beginn eines Grants beendet dasselbe ihn, statt ihn warten zu lassen. | Entscheidung 2; LH-FA-02.a, „Beginn“ | `spec/specification.md` · „**Abziehen,** was andere gültige Grants desselben Empfängers erlauben“ (Z. 371); `spec/specification.md` · „gültigen Grants, Grundbedarf und offenen Entzügen“ (Z. 1537) | „Beruht ein Mehr allein auf einem Entzug, den PAM noch führt, wartet eine Bereitstellung, bis er belegt ist. Bei einem laufenden Grant gilt die Bedingung erst als weggefallen, wenn der Entzug `REVOCATION_INCOMPLETE` ist.“ Frage 2 | Vergleich |
| F-890 | MEDIUM | **Fehler.** Ein Mehr, das erst durch das Bereitstellen entsteht, führt in eine Schleife. Fall: Mit der neuen Rolle und einer fremden Gruppe zusammen darf der Empfänger mehr. Das Lesen vorher zeigt nichts. Danach zeigt es ein Mehr, PAM nimmt zurück. Damit ist das Mehr weg, das Hindernis also „behoben“, und PAM beginnt von selbst neu. So hat der Empfänger bis zum Ende des Grants immer wieder kurz das zu weite Recht. | `LH-FA-05`, Boundary; LH-FA-04.a, „Unvollständig“ | `spec/specification.md` · „Zeigt erst das Lesen vor der Meldung als bereit ein Mehr“ (Z. 382); `spec/specification.md` · „beginnt PAM von selbst neu, sobald das“ (Z. 301) | „Von selbst beginnt PAM danach nicht neu. Eine berechtigte Person stößt einen neuen Versuch an, wenn die Ursache im Ziel beseitigt ist.“ | Ablauf |
| F-891 | MEDIUM | **Fehler.** Zwei verschiedene Befunde können als einer gelten. Der Befund und sein Schlüssel nennen weder `resourceKey` noch einen Inhaber, der Rolle oder Gruppe ist. Fall 1: Ein fremdes Konto hat `ADMIN` direkt an zwei Datenbanken; Konto, Recht und Weg sind gleich, also gibt es nur einen Befund, und wer die erste hinnimmt, nimmt die zweite mit hin. Fall 2: Zwei fremde Gruppen mit demselben Recht, beide ohne `accountKey`. Auch wird ein hingenommener Befund `FOREIGN` nicht neu, wenn das Konto einem Empfänger mit Grant zugeordnet wird und die Art zu `EXCESSIVE` wechselt. | `LH-FA-14`, Happy Path; Entscheidung 4 | `spec/specification.md` · „Je Bindung, Klasse, Konto, Recht und Weg ist höchstens ein Befund“ (Z. 5419); `spec/specification.md` · „Ändert sich das Recht oder sein Weg, ist es ein neuer Befund“ (Z. 1557) | `RightsFinding` bekommt `holder`, `holderKind` und `resourceKey`, alle drei gehören zum Schlüssel. Dazu: „Ändert sich Art oder zugeordnetes Subjekt, endet die Hinnahme.“ | Schema |
| F-892 | MEDIUM | **Fehler.** Ein eigenes Objekt, das die BLF nicht führt, kann PAM nicht entziehen, und oft ist es gar nicht abgelaufen. Die Tabelle macht daraus `EXPIRED` mit „PAM entzieht“. Die BLF lehnt das Entfernen aber ab (`OWNERSHIP_MISSING`), und das Objekt kann zu einer anderen Bindung von PAM gehören; so steht es schon bei `INVENTORY_CLEARED`. Fall: Zwei koordinierte Bindungen teilen einen Bereich. Bindung A zeigt die gültige Rolle von B als abgelaufene Exposition, und der angekündigte Entzug kommt nie. | `open-iam:SPEC-679` Nr. 1 (`findings`); `SPEC-006` | `spec/specification.md` · „oder einer eigenen Bereitstellung ohne Bedarf“ (Z. 1543); `spec/specification.md` · „Bindung von PAM gehören, und die BLF räumt es nicht auf“ (Z. 3989) | Zuerst mit den Ressourcen aller Bindungen von PAM vergleichen; gehört es zu einer, ist es kein Befund. Sonst `EXPIRED` als Exposition: „Führt die BLF es nicht, entfernt es der Betreiber im Ziel; es endet nach „Fehlen im Ziel feststellen“ (LH-FA-18.a).“ | Einordnung |
| F-893 | MEDIUM | **Fehler.** An manchen freigegebenen Bindungen wird nie ein Lauf vollständig. Belegt der Nachweis der BLF für `inventory` nicht `COMPLETE`, endet dort jeder Lauf `INCOMPLETE`. PAM verlangt diesen Nachweis nicht. Fall: Der Adapter liest Rechte vollständig, der Connector den Bestand nur teilweise. PAM eskaliert `INVENTORY_OVERDUE` ohne Ende, und Grants mit `RIGHTS_BOUNDED` entstehen nie, obwohl die Begrenzung nachweisbar ist. | Entscheidungen 3 und 5; `open-iam:SPEC-679` Nr. 1 | `spec/specification.md` · „wenn jede für die Klasse vorhandene Quelle bis zum Ende gelesen hat“ (Z. 1530); `spec/specification.md` · „`COMPLETE` verlangt, dass keine Quelle `INCOMPLETE` ist“ (Z. 5421) | Ohne diesen Nachweis ist die Quelle `BLF` der Klasse `NOT_AVAILABLE`, mit Befund `UNOBSERVABLE`, und wer die Bindung freigibt, sieht es. Was der Lauf trotzdem nennt, zählt | Vollständigkeit |
| F-894 | MEDIUM | **Fehler.** Wer das Konto selbst nutzt, kann das eigene fremde Recht hinnehmen. Ausgeschlossen ist nur, wem das Konto zugeordnet ist. Bei `FOREIGN` ist der Regelfall aber `NOT_ASSIGNED`; dazu kommen `AMBIGUOUS`, `UNREADABLE` und Gruppen als Inhaber. „Zuordnung nicht lesbar“ in LH-FA-18.a hilft nicht, denn es gilt nur für Workloads. Fall: Carl hat sich von Hand ein Administratorkonto angelegt. PAM meldet es, und Carl nimmt es allein hin; die Eskalation schweigt bis `maxAcceptance`. | Entscheidung 4 | `spec/specification.md` · „begünstigt ist auch, wem das Konto des Befunds zugeordnet ist“ (Z. 1565); `spec/specification.md` · „und jedes gelesene Konto gilt als nicht zugeordnet“ (Z. 5367) | „Ist das Konto keinem einzelnen Subjekt zugeordnet oder die Zuordnung nicht lesbar, erklärt die hinnehmende Person ausdrücklich, es weder zu nutzen noch dadurch begünstigt zu sein; PAM hält das am Befund und im Audit fest und zeigt es bei der Eskalation danach.“ Dazu ein Feld in `RightsFinding` | Personen |
| F-895 | MEDIUM | **Ergänzung.** Für Befunde einer abgelösten oder stillgelegten Bindung gibt es kein Ende. Sie enden nur durch ein späteres Lesen derselben Stelle; an einer `RETIRED` Bindung läuft aber nichts mehr. Die Liste beim Übergang nennt Abweichungen und Expositionen, nicht Befunde. Fall: Nach einer Nachfolge eskaliert ein offener Befund `FOREIGN` der alten Bindung auf Dauer, und die neue meldet dasselbe Recht noch einmal. | LH-FA-18.b, „Übergang“ | `spec/specification.md` · „Abweichungen, Expositionen und den Stand ihrer Notfallziele samt Sperren“ (Z. 3157); `spec/specification.md` · „Ein offener Befund endet nur, wenn ein späterer Lauf“ (Z. 1534) | „Mit `RETIRED` enden die Befunde der Bindung; die beiden Personen sehen die offenen vorher. Ein Befund zu einem offenen Entzug bleibt als Exposition bei diesem. Eine Hinnahme geht nicht über; bei einer Nachfolge findet sie der erste Lauf der neuen Bindung neu.“ | Nachfolge |

## Findings — LOW

Fehler sind F-896 bis F-900, Ergänzung ist F-901.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-896 | LOW | **Fehler.** Die neuen Codes fehlen an den Stellen, die über Folgen entscheiden. Die Codetabelle sagt „kein Grant“, geprüft wird aber auch vor der Bereitstellung, wenn der Grant schon besteht. Nach „Beginn“ (LH-FA-02.a) wartet ein nicht feststellbares Ergebnis, ein Mehr beendet den Grant; ob das gewollt ist, steht nirgends. LH-FA-18.a, Schritt 6 lässt einen Grant nur mit zwei anderen Codes durchfallen, und LH-FA-10.a nennt für `onConditionLost` dieselben zwei. Schritt 7 verlangt je Bedingung die eine Bindung, die sie durchsetzt, `SPEC-087` für `RIGHTS_BOUNDED` jede. | Entscheidungen 1 und 2 | `spec/specification.md` · „Durchgefallen ist er nur mit `GRANT_CONDITION_NOT_ENFORCED` oder“ (Z. 2345); `spec/specification.md` · „(`GRANT_CONDITION_NOT_ENFORCED`, `CAPABILITY_RESTRICTED`; `onConditionLost`)“ (Z. 1379); `spec/specification.md` · „Die freigegebene Abbildung des Grants nennt je Bedingung die“ (Z. 2354) | `EFFECTIVE_RIGHTS_EXCESSIVE` und `EFFECTIVE_RIGHTS_UNPROVEN` in beiden Listen ergänzen, das zweite erst nach Ablauf von `maxInventoryAge`. In Schritt 7: „`RIGHTS_BOUNDED` setzt jede beteiligte Bindung selbst durch.“ In LH-FA-05.a: vor der Bereitstellung wartet `UNPROVEN`, `EXCESSIVE` beendet | Zusammenspiel |
| F-897 | LOW | **Fehler.** Die Regel zu `withheld` lässt sich nicht ausführen. Die BLF nennt nur eine Zahl, also kann PAM nicht feststellen, ob die Rechteabfrage dieselben Objekte nennt; `LIST` liefert ohnehin nur Privilegiertes, `withheld` zählt jedes fremde Objekt. So bleibt an fast jeder Bindung ein Befund `UNOBSERVABLE`. Ob PAM diese Art eskaliert, ist auch nicht klar: Entscheiden lässt sie sich nicht, und ohne Entscheidung wird eskaliert. | Entscheidung 3 | `spec/specification.md` · „Nennt die Rechteabfrage sie nicht, ist das ebenfalls `UNOBSERVABLE`“ (Z. 5423); `spec/specification.md` · „Ohne Entscheidung bleibt der Befund offen, und PAM eskaliert ihn“ (Z. 1560) | `UNOBSERVABLE` nur, wenn für die Klasse keine vollständige Rechteabfrage vorliegt; sonst zeigt PAM die Zahl an. Dazu: „Ein Befund `UNOBSERVABLE`, den die Personen beim Freigeben der Bindung sahen, wird gezeigt, nicht eskaliert; ein später entstandener schon.“ | Einordnung |
| F-898 | LOW | **Fehler.** Wo `DriftRecord` aufhört und ein Befund beginnt, ist offen. Fall: Von Hand kommt ein fremdes Mitglied in eine Rolle, die PAM verwaltet. Die BLF meldet ein zusätzliches Mitglied, die Rechteabfrage ein fremdes Recht des Kontos über diese Rolle. Als Befund ist es hinnehmbar, als Abweichung wird es eskaliert, bis es beseitigt ist. | Entscheidung 4; LH-FA-18.a, „Abweichungen“ | `spec/specification.md` · „führt PAM die Abweichung allein als `DriftRecord`“ (Z. 5420); `spec/specification.md` · „unbekannter Richtung sind unbekannte Exposition; PAM eskaliert sie, bis sie beseitigt sind“ (Z. 2937) | „Ein Recht, dessen Weg über eine verwaltete Ressource führt und dessen Mitgliedschaft oder Wert dort als `DriftRecord` geführt ist, ist kein eigener Befund; der `DriftRecord` nennt es.“ Ob es hinnehmbar ist: Frage 3 | Abgrenzung |
| F-899 | LOW | **Fehler.** Wer genehmigt, darf das Mehr nach einem Satz sehen, nach einem anderen nicht. LH-FA-05.a zeigt es jeder genehmigenden Person, „Ansehen“ nur Personen mit eigener Berechtigung. LH-FA-03.a, Schritt 3 zählt auf, was sie sieht, und nennt es nicht. Dasselbe gilt für offene Abweichungen in einer Überprüfung (LH-FA-15.a). | Entscheidungen 1 und 6 | `spec/specification.md` · „Konten, Rechte und Befunde zeigt PAM allein Personen mit einer eigenen Berechtigung dafür“ (Z. 1562); `spec/specification.md` · „bestehende Grants des Empfängers an denselben Ressourcen und frühere Ablehnungen“ (Z. 175) | In „Ansehen“: „Wer einen Antrag genehmigt, einen Grant prüft oder über den Befund entscheidet, sieht dafür, was diesen Vorgang betrifft.“ In LH-FA-03.a, Schritt 3 das Ergebnis der Prüfung und das Alter des Bestands ergänzen | Datenschutz |
| F-900 | LOW | **Fehler.** Zwei Stellen der Architektur passen nicht zum neuen Text. `ARC-006` setzt eine Schnittstelle von `ARC-016` um, hängt also davon ab; im Diagramm fehlt der Pfeil von „Credentials und Sitzungen“ zu „Ressourcen und Bestand“. Ein Zyklus entsteht nicht. In der Zeile `ARC-014` löst `ARC-005` nur Zugänge der Umgebungs- und Vorschauabfrage auf; `RightsCall` braucht ebenfalls einen. | `ARC-014`, `ARC-016`; `SPEC-123` | `spec/architecture.md` · „Auch dafür nennt es eine interne Schnittstelle, die beide umsetzen“ (Z. 106); `spec/architecture.md` · „löst nur lesende Zugänge der Umgebungs- und Vorschauabfrage für den laufenden Aufruf“ (Z. 649) | Pfeil `Interactive --> Registry` ergänzen; in `ARC-014` „Umgebungs-, Vorschau- und Rechteabfrage“ | Architektur |
| F-901 | LOW | **Ergänzung.** Geschlossene Befunde und alte Läufe löscht niemand. Ein Befund nennt Konto, Recht, zugeordnetes Subjekt und eine freie Begründung. LH-FA-16.a löscht Nachweise und Begründungen nach `evidenceRetention`, sagt aber nichts über Befunde. So bleibt auf Dauer gespeichert, wer früher welche Rechte hatte. | `LH-QA-03`; LH-FA-16.a, „Aufbewahren und Löschen“ | `spec/specification.md` · „Mit `acceptedUntil` wird der Befund wieder `OPEN`“ (Z. 5425) | In `SPEC-124`: „Einen Befund in `CLOSED` löscht PAM mit dem letzten Nachweis dazu (LH-FA-16.a), einen Lauf ebenso; der letzte vollständige je Bindung bleibt.“ | Datenschutz |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-902 | INFO | Verlangt eine Notfallregel `RIGHTS_BOUNDED`, ist sie genau dann nicht nutzbar, wenn das Ziel nicht lesbar oder der Bestand zu alt ist. Das folgt aus den Entscheidungen 1 und 5. Ein Hinweis beim Freigeben der Regel, wie beim Ausfall der BLF, macht es sichtbar. | LH-FA-09.a, „Abhängigkeiten“ | `spec/specification.md` · „Neue Grants mit `RIGHTS_BOUNDED` entstehen an dieser Bindung dann nicht“ (Z. 1527); `spec/specification.md` · „PAM zeigt das beim Freigeben an. Ist PAM selbst ausgefallen“ (Z. 1219) | Notfall |

## Fragen an den User

1. **Welche Rechte zählen als „mehr als genehmigt“? (F-886)** Mein Vorschlag: nur Rechte, die der Adapter als
   privilegiert nennt oder die eine Abbildung aufführt. Zählt jedes Recht, scheitert die Begrenzung schon an üblichen
   Grundrechten jedes Kontos. Der Preis: Was der Adapter nicht als privilegiert nennt, meldet PAM nicht.
2. **Darf ein Grant mit verlangter Begrenzung weiterlaufen, solange PAM ein anderes Recht desselben Empfängers noch
   entzieht? (F-889)** Mein Vorschlag: ja, höchstens bis `maxRevocationTime`; danach gilt die Entzugsvorgabe. Neue
   Grants warten so lange.
3. **Lässt sich auch ein zusätzliches Mitglied oder ein zusätzlicher Wert an einer von PAM verwalteten Ressource
   hinnehmen? (F-898)** Heute wird beides eskaliert, bis es beseitigt ist. Mein Vorschlag: dabei bleiben, denn dort kann
   PAM es nach einer Entscheidung selbst entfernen. Hinnehmbar ist dann nur, was außerhalb liegt.

## Nicht geprüft

- Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 0 | 0 | 0 |
| MEDIUM | 12 | 11 | 1 |
| LOW | 6 | 5 | 1 |
| INFO | 1 | – | – |

## Verdikt

Der Ansatz trägt: Nicht Lesbares gilt nie als sicher, Fremdes ändert PAM nicht, und die Bedingung greift nur, wo sie
verlangt ist. Vor dem Merge zu beheben sind die MEDIUM-Findings. Am wichtigsten sind F-884 (Begrenzung zugesagt, die
nicht besteht), F-887 und F-888 (Recht am Konto einer anderen Person), F-891 (Hinnahme deckt anderes mit ab) und F-894
(eigenes Recht hinnehmen). Danach ist eine Zweitprüfung nötig.
