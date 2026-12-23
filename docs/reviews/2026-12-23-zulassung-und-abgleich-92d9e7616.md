# Review-Report: Zulassung der Adapter und Abgleich mit open-iam 92d9e7616 — 2026-12-23

**Review-Art:** Plan — Prüfung der Änderung gegen Lastenheft, Entscheidungen des Auftraggebers und externen Vertrag.

**Gegenstand** (uncommittet, Basis `7e07ffb`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `78994050ca1b8ee6576f16304c657380025bc61af3dadf0641613589f1454c4c` |
| `spec/architecture.md` | `e5b95f3949d6206f64934c57e0b26964e3a3c6b174ff74bda56b2a44901aa3b2` |
| `docs/plan/adr/0001-modulschnitt.md` | `855a24afc598f1074cffb9a29324fb9d100a168c73472a69fbb6909bd0a1e078` |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`:
  `LH-FA-01`, `LH-FA-10`, `LH-FA-13`, `LH-FA-14`, `LH-FA-17` bis `LH-FA-19`, `LH-QA-02`, `LH-QA-03`, `LH-QA-06`,
  `LH-QA-08`, `LH-RB-02`
- Externer Vertrag open-iam `92d9e7616`, satzweise verglichen mit `ea94b71be`: `open-iam:SPEC-202` Nr. 6,
  `open-iam:SPEC-674` bis `open-iam:SPEC-682`, geänderte Stellen in `open-iam:SPEC-428`
- Auskunft von open-iam, noch nicht im Vertragstext: vorläufig ein Übernahmeauftrag je Art; Bindungen ohne Klassen erst
  nach Auslieferung freigeben
- [ADR-0001](../plan/adr/0001-modulschnitt.md) (Proposed), `AGENTS.md` §3, `harness/conventions.md` §Fremde Kennungen
- Feste Entscheidungen des Auftraggebers laut Auftrag: Sperren durch eine Person, Aufheben durch zwei, danach laufen
  Aufträge von selbst weiter; Begünstigte geben keine Übernahme frei; Übernahme durch zwei Personen; offene Entzüge
  sperren keinen Wechsel; [ADR-0001](../plan/adr/0001-modulschnitt.md) bleibt Proposed. Risiken daraus stehen nur als
  INFO.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse. Ein
> `pfad`-Feld zitiert den Stand des Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

---

## Durchgespielte Abläufe

| Ablauf | Ergebnis |
|---|---|
| Sperre im Betrieb, Aufheben durch zwei Personen, Aufträge laufen weiter | trägt |
| Sperre, während ein Freigabeantrag in `EXECUTING` steht | alter Weg über `blockBinding`: F-257 |
| Sperre mit einer Person aufheben | über das Entfernen des Eintrags möglich: F-260 |
| Rücknahme der Freigabe, danach neue Freigabe derselben Version | trägt, solange die alte Freigabe in der Quelle steht: F-260 |
| Ausfall der Quelle, Frist, Neustart im Ausfall, letzte Antwort „gesperrt“ | trägt; Randangaben: F-268, F-273 |
| Restore mit unveränderter und mit zurückgesetzter Quelle | trägt |
| Mehrere Mandanten, auch gesperrte und später angelegte | trägt; die Quelle gilt für die Installation |
| Adapter bleibt dauerhaft gesperrt und soll ersetzt werden | Ausweg nicht genannt: F-261 |
| Falsches Artefakt oder abweichende Beschreibung | Code läuft vor der Prüfung: F-258; Folge in PAM fehlt: F-259 |
| Bindung ohne Klassen: Vorlage, Freigabe, unbekannte Antwort, Überschneidung | trägt |
| Bindung ohne Klassen: Versionswechsel | trägt; PAM sperrt und gibt allein frei, die BLF bleibt `ACTIVE` |
| Bindung ohne Klassen: Stilllegung im Neuaufbau | zwei Regeln widersprechen sich: F-262 |
| `confirmAbsence` durch zwei Personen, bei Grundbedarf und danach „Abweichungen“ | trägt über den Weg von PAM |
| `confirmAbsence` an PAM vorbei; Verwerfen statt Bestätigen | eine Person genügt: F-264, F-265 |
| Zwei Übernahmeaufträge, einer wird verworfen | Endzustand fehlt in einem Fall: F-266 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

### F-257 — MEDIUM

- **Befund:** Ein Rest des alten Entwurfs setzt eine Adaptersperre nach geklärter Freigabe weiter mit `blockBinding` um.
  Der neue Text sagt das Gegenteil: Die Bindungen bleiben `ACTIVE`.
- **Wortlaut der Quelle:** `open-iam:SPEC-677` Nr. 2 a) 6. (4): Der Auftrag „geht nach `RETRYABLE` mit der
  Höchstwartezeit nach SPEC-166, nie nach `QUARANTINED`“. Eine Sperre der Bindung sieht der Vertrag dafür nicht vor.
- **Szenario:** Während ein Antrag in `EXECUTING` steht, wird der Adapter gesperrt. Der Aufruf hat gewirkt, PAM sperrt
  die Bindung. Nach dem Aufheben laufen ihre Aufträge nicht von selbst weiter: Sie braucht `BINDING_REOPEN`, eine
  Behebung in `blockReason` und einen neuen Antrag. Auch Entzüge warten so lange. Das widerspricht der festen
  Entscheidung.
- **Pfad:** `spec/specification.md` · „PAM sofort um, die des Adapters mit `blockBinding`“ (Z. 254); dagegen „Seine
  Bindungen bleiben `ACTIVE` und tragen die“ (Z. 669)
- **Vorschlag:** Den Satz so fassen: Eine inzwischen entstandene Sperre der Bindung oder Adapterinstanz setzt PAM sofort
  um; für eine Adaptersperre gilt „Zulassung des Adapters“.
- **Klasse:** Rest des alten Entwurfs

### F-258 — MEDIUM

- **Befund:** Dass die Klassen aus der gemessenen Datei stammen, prüft PAM erst nach dem Erzeugen. Stammen sie aus einer
  anderen, ist deren Code dann schon gelaufen. Die Zulassung galt der gemessenen Datei, nicht der geladenen. „Vor der
  ersten Zulassung läuft kein Code des Adapters“ gilt in diesem Fall nicht.
- **Wortlaut der Quelle:** `open-iam:SPEC-678` Nr. 1: „`create` ruft die Bibliothek je Instanz bis zum ersten Erfolg,
  nie gleichzeitig, erst nach `ADMITTED`“; „Danach vergleicht sie `descriptor()` in allen Angaben mit den Daten.“ Die
  Herkunft der Klassen prüft die BLF nicht.
- **Szenario:** Im Klassenpfad liegt neben der freigegebenen Datei eine zweite Fassung mit denselben Klassennamen. PAM
  misst die freigegebene, die Quelle lässt sie zu, `create` führt Konstruktor und statische Initialisierung der anderen
  aus. Danach verweigert PAM den Aufruf, aber der nicht freigegebene Code war im Prozess aktiv.
- **Quelle:** `LH-FA-18` („Die Komposition prüft Herkunft, Integrität, Kompatibilität und Freigabe des Adaptercodes“)
- **Pfad:** `spec/specification.md` · „Nach dem Erzeugen prüft PAM, dass die Klassen des Adapters aus genau dieser
  Datei“ (Z. 947); „Vor der ersten Zulassung läuft kein Code des Adapters“ (Z. 666); ebenso `spec/architecture.md` (Z.
  150)
- **Vorschlag:** Die Beschreibung nennt die Einstiegsklassen. PAM bestimmt deren Herkunft nach der Zulassung und vor dem
  Erzeugen, ohne sie zu initialisieren, und erzeugt nur bei Übereinstimmung. Die Prüfung nach dem Erzeugen bleibt
  zusätzlich. Die BLF erhält als `create` die Funktion von PAM, die beides einschließt. Was über weitere Klassen und
  Abhängigkeiten offen bleibt, gehört in die Grenze von `SPEC-004`.
- **Klasse:** Prüfung nach der Wirkung

### F-259 — MEDIUM

- **Befund:** Weicht der erzeugte Adapter von seiner Beschreibung ab oder scheitert das Erzeugen, ruft die BLF ihn nicht
  auf. PAM nennt dafür weder Freigabesperre noch Code; Schritt 9 und §4 enthalten den Fall nicht. Für das Profil ist
  der Vergleich zudem nicht ausführbar: Kein Vertrag liefert das Profil aus dem erzeugten Adapter.
- **Wortlaut der Quelle:** `open-iam:SPEC-678` Nr. 1: „Bei einer Abweichung ruft sie den Connector in dieser Instanz
  nicht auf; Grund ist `DESCRIPTOR_MISMATCH`. Wirft `create` oder `descriptor()`, ist er `CONNECTOR_CREATION_FAILED`“;
  „In beiden Fällen gilt die Folge nach SPEC-677 Nr. 2 a) 6. (4) ohne `lockId`“.
- **Szenario:** Eine Adapterversion liegt mit einer Beschreibung vor, die eine Operation zu viel nennt. Quelle und
  Umgebungsabfrage melden keinen Fehler. PAM erteilt weiter Grants, während in der BLF jeder Auftrag, auch jeder
  Entzug, ohne Ende in `RETRYABLE` wartet.
- **Pfad:** `spec/specification.md` · „Weicht der erzeugte Adapter von ihr ab, wird er nicht aufgerufen“ (Z. 824);
  Tabelle in Schritt 9 (Z. 295)
- **Vorschlag:** Eine Zeile in Schritt 9 mit eigenem Code, etwa `PAM_ADAPTER_UNUSABLE`: Freigabesperre für alle
  Bindungen des Adapters, betroffene Entzüge als eskalierte Exposition. Ende bei einer Abweichung erst nach einem
  Neustart, bei gescheitertem Erzeugen mit dem nächsten Erfolg. Für das Profil entweder eine Methode zum Vergleich
  festlegen oder den Satz auf den Deskriptor begrenzen und das Testkit als einzigen Nachweis nennen.
- **Klasse:** Fremder Fehlerfall ohne Folge in PAM

### F-260 — MEDIUM

- **Befund:** Ob eine Sperre offen ist, schließt PAM allein aus den vorhandenen Einträgen. Verschwindet ein Eintrag,
  gibt es keine offene Sperre mehr, und der Adapter ist zugelassen. Ebenso gilt eine neue Freigabe mit einer Person,
  wenn die zurückgenommene nicht mehr in der Liste steht oder `withdrawnAt` geleert wurde. Die Pflichten der Quelle
  nennen Schutz und Aufbewahrung nur für Sperren und Aufhebungen, nicht für Freigaben und Rücknahmen.
- **Wortlaut der Quelle:** `open-iam:SPEC-202` Nr. 6: „schützt diese Angaben gegen unbemerkte Änderung und Löschung“.
  Eine bemerkte Löschung wirkt also trotzdem.
- **Szenario:** Eine Person mit Schreibzugriff auf die Quelle löscht die Sperre eines verdächtigen Adapters. Das
  Protokoll der Quelle hält das fest. PAM findet keine offene Sperre und eine gültige Freigabe, antwortet `ADMITTED`,
  und der Adapter erhält wieder Zugangsdaten. Zwei Personen waren nicht beteiligt.
- **Quelle:** Entscheidung des Auftraggebers zum Aufheben; `LH-QA-02`
- **Pfad:** `spec/specification.md` · „Sie führt je Sperre eine nie wiederverwendete Kennung, Person“ (Z. 1152); „Keine
  offene Sperre, gültige Freigabe“ (Z. 1165); „War für diese Kennung und Version schon eine Freigabe zurückgenommen“
  (Z. 951)
- **Vorschlag:** Pflicht der Quelle: Sperren, Freigaben und Rücknahmen werden nie entfernt oder zurückgeändert und
  gleich geschützt aufbewahrt. PAM behandelt einen Datensatz als unvollständig, also `UNAVAILABLE`, wenn eine Sperre
  oder Rücknahme fehlt, die es schon kannte; die vorige Abweisung gilt dann fort. Bekannte Kennungen hält PAM dafür je
  Mandant mit der Freigabesperre fest. Beendet ist auch dieser Fall erst durch eine Aufhebung mit zwei Personen.
- **Klasse:** Zwei-Personen-Regel umgehbar

### F-261 — MEDIUM

- **Befund:** Bleibt ein Adapter dauerhaft gesperrt, beschreibt der Text keinen Weg, seine offenen Entzüge
  abzuschließen und die Bindung stillzulegen. Verwerfen verlangt `QUARANTINED`, die Aufträge erreichen diesen Zustand
  aber nie. `confirmAbsence` braucht danach ein Lesen durch denselben Adapter. Auch `blockBinding` oder ein Neustart
  ohne ihn ändern daran nichts.
- **Wortlaut der Quelle:** `open-iam:SPEC-677` Nr. 2 a) sagt für fehlende Zulassung, fehlende Umsetzung und
  `BINDING_NOT_ACTIVE` jeweils `RETRYABLE` und „nie `QUARANTINED`“. `open-iam:SPEC-675` Nr. 7 e): „ist keine offen und
  keine Nachfolgerin vorgelegt, setzt es `RETIRED`“; „sonst ist es `BINDING_IN_USE` ohne Wirkung“.
- **Szenario:** Der Betreiber folgt seiner Pflicht, startet ohne den kompromittierten Adapter und wechselt die
  Zugangsdaten. Er will auf einen anderen Adapter wechseln. War ein Vorgang des Wegs `PAM` offen, ist die Nachfolge
  ausgeschlossen. Der Neuaufbau scheitert an der Stilllegung, und die neue Bindung ist ohne nachgewiesene Koordination
  `BINDING_OVERLAP`.
- **Quelle:** `LH-FA-10`, `LH-FA-18`
- **Pfad:** `spec/specification.md` · „Sicher ist die Installation erst, wenn sie ohne ihn neu gestartet ist“ (Z. 688);
  „Verwerfen lässt sich nur ein Auftrag in `QUARANTINED`“ (Z. 402); „sonst bleibt nur der Neuaufbau“ (Z. 766)
- **Vorschlag:** Den Fall in LH-FA-18.b nennen. Regelweg ist die Nachfolge auf einen anderen Adapter; sie übernimmt
  offene Aufträge und ruft den alten Adapter nicht auf. Offene Vorgänge des Wegs `PAM` gehen dabei nicht über, sondern
  bleiben am Grant eskalierte Exposition, wenn eine berechtigte Person das ausdrücklich bestätigt. Für Bindungen ohne
  zulässige Nachfolge in §6 als offenen Punkt führen: Verwerfen eines Auftrags, der wegen fehlender Zulassung wartet.
- **Klasse:** Zustand ohne Ausweg

### F-262 — MEDIUM

- **Befund:** Schritt 4 verlangt für jede Bindung ohne BLF-Anteil `retireBinding`. Der Neuaufbau nennt `retireBinding`
  nur für Bindungen mit BLF-Anteil. Das ist der unveränderte Text aus der Zeit, als die BLF die anderen nicht kannte.
- **Wortlaut der Quelle:** `open-iam:SPEC-675` Nr. 3 d): „Die Einträge bestehen, bis die Bindung `RETIRED` ist.“ Nr. 7
  a): „Die Fachdomäne legt die eine still und danach die andere vor.“
- **Szenario:** Eine Bindung ohne BLF-Anteil wird neu aufgebaut. Nach Schritt 3 legt PAM sie nur bei sich still. In der
  BLF bleibt sie `ACTIVE` und belegt den Bereich. Die neue Bindung ist `BINDING_OVERLAP`, ebenso jede andere in jedem
  Mandanten.
- **Pfad:** `spec/specification.md` · „Eine berechtigte Person legt sie still, mit BLF-Anteil über `retireBinding`“
  (Z. 789 f.); dagegen „Sperre und Stilllegung `blockBinding` und `retireBinding` wie bei jeder anderen“ (Z. 165)
- **Vorschlag:** Die Einschränkung auf den BLF-Anteil streichen. Dazu: Ohne BLF-Anteil prüft PAM vorher selbst, dass
  kein nicht zugelassener Rest besteht, und meldet sonst `BINDING_IN_USE`; `RETIRED` gilt in PAM erst nach dem Erfolg in
  der BLF.
- **Klasse:** Unveränderter Absatz durch neuen Vertrag falsch

### F-263 — MEDIUM

- **Befund:** Architektur und ADR behandeln eine Bindung ohne BLF-Anteil weiter als unabhängig von der BLF. Nach der
  Spezifikation legt PAM auch sie vor, lässt sie dort freigeben und nutzt sie nur, solange die BLF sie `ACTIVE` zeigt.
- **Wortlaut der Quelle:** `open-iam:SPEC-675` Nr. 3: „Die Fachdomäne nutzt den Bereich allein, solange `binding` sie in
  `ACTIVE` zeigt.“
- **Szenario:** Eine Anwendung mit einem reinen Sitzungsadapter bindet nach der ADR weder `open-pam-provisioning` noch
  `blf-provisioning` ein, weil nur Bindungen mit BLF-Anteil sie brauchen. Dort ist keine Bindung freigebbar, oder die
  Umsetzung lässt die Prüfung auf Überschneidung weg, weil das Diagramm sie nicht zeigt.
- **Pfad:**
  - `spec/architecture.md` · „opt mit BLF-Anteil“ um beide Aufrufe von `proposeBinding` (Z. 191, 200); „Personen,
    unveränderten Stand und Überschneidung prüfen“ (Z. 210); „nein, Voraussetzung mit BLF-Anteil“ (Z. 172)
  - `docs/plan/adr/0001-modulschnitt.md` · „eine Zielbindung kommt ohne BLF-Anteil aus“ (Z. 34); „Ohne
    `open-pam-provisioning` ist keine Bindung mit BLF-Anteil freigebbar“ (Z. 65); „auch eine Anwendung ohne BLF-Anteil
    bindet die Anbindung ein“ als Nachteil von C (Z. 76)
- **Vorschlag:** Im Diagramm beide `opt` um `proposeBinding` entfernen und die Überschneidung der BLF zuordnen;
  `ARC-012` als Voraussetzung jeder Bindung nennen. In der ADR die drei Stellen anpassen und prüfen, ob die Wahl
  zwischen C und E ohne diesen Nachteil noch begründet ist; der andere genannte Nachteil von C bleibt. Der Status bleibt
  Proposed.
- **Klasse:** Unveränderter Absatz durch neuen Vertrag falsch

### F-264 — MEDIUM

- **Befund:** `ABSENCE_CONFIRM` erlaubt PAM jeder berechtigten Person. Die Einschränkung auf Aufrufe, die PAM selbst
  ausführt, gilt nur für Vorlage, Freigabe und Übernahme. Zwei Principals desselben Menschen erkennt aber nur PAM.
  Außerdem fehlt eine Struktur für die beiden Feststellungen und der Umgang mit einer unbekannten Antwort. Ohne die
  Einschränkung lässt sich auch eine Bindung ohne Klassen an PAM vorbei stilllegen.
- **Wortlaut der Quelle:** `open-iam:SPEC-675` Nr. 6: „`FOUR_EYES_VIOLATION`, wenn die geltende erste Bestätigung von
  derselben Person stammt“; die Lesesicht nennt sie als `absenceStatedBy: PrincipalRef?`. Eine Regel für mehrere
  Principals eines Menschen enthält dieser Stand nicht; sie ist bei open-iam nur vorgeschlagen. Zu Bindungen ohne
  Klassen, Nr. 3: „Sie beendet ihre Zugriffe, bevor sie die Bindung stilllegt oder einen Teil aufgibt; die Bibliothek
  prüft das nicht.“
- **Szenario:** Eine Administratorin mit persönlichem und administrativem Konto ruft `confirmAbsence` über den Port der
  BLF zweimal auf. `ProvisioningAuthority` erlaubt beides, die BLF sieht zwei Principals. Das nächste `ABSENT` schließt
  den Entzug ab, obwohl das Konto unter anderem Namen besteht.
- **Quelle:** `LH-FA-01`, `LH-QA-02`; „Person“ in LH-FA-18.a
- **Pfad:** `spec/specification.md` · „`ABSENCE_CONFIRM` und `OWNERSHIP_RELEASE` nur einer“ (Z. 53); „PAM hält jede
  Feststellung mit Person und Zeitpunkt fest“ (Z. 389 f.)
- **Vorschlag:** `ABSENCE_CONFIRM`, `OWNERSHIP_RELEASE` und bei Bindungen ohne Klassen `BINDING_RETIRE` nur für einen
  Aufruf erlauben, den PAM selbst nach seiner Prüfung ausführt. Eine kleine Struktur mit `ActingPerson`, Zeitpunkt,
  `desiredVersion`, Fassung, `accessId` und `commandId` je Feststellung festlegen; bei unbekannter Antwort dieselbe
  `commandId` wiederholen.
- **Klasse:** Zwei-Personen-Regel umgehbar

### F-265 — MEDIUM

- **Befund:** Für dieselbe Aussage, dass der Zugang im Ziel fehlt, verlangt das Bestätigen zwei Personen, der Weg über
  `DISCARD` nur eine. Dieselbe Person darf verwerfen und danach die Exposition durch ihre Feststellung beenden.
- **Wortlaut der Quelle:** `open-iam:SPEC-675` Nr. 6: „Der Aufruf einer anderen Person liefert `true`“; „erst dieses
  Lesen erfüllt einen Entzug“. `DISCARD` gibt nach `open-iam:SPEC-677` Nr. 5 auf und belegt nichts.
- **Szenario:** Ein Konto soll nach dem letzten Bedarf gelöscht werden, der Auftrag steht in `QUARANTINED`. Wer selbst
  Zugang über dieses Konto hat und die Berechtigungen besitzt, verwirft den Entzug und stellt fest, das Konto fehle. PAM
  schließt die Exposition. Das Konto besteht weiter, und nichts eskaliert mehr.
- **Quelle:** `LH-FA-10` („Eine verbleibende oder unbekannte Exposition verhindert diese Bestätigung“)
- **Pfad:** `spec/specification.md` · „Das endet erst, wenn eine berechtigte Person im“ (Z. 412); gleich gebaut in Z.
  527 und Z. 552
- **Vorschlag:** Das Ende dieser Exposition verlangt zwei verschiedene Personen nach der Regel „Person“, unabhängig von
  `DISCARD`; wo `absenceUnconfirmed` gilt, geht `confirmAbsence` vor. Das Verwerfen selbst bleibt bei einer Person. Der
  Entzug gilt auch danach nicht als bestätigt.
- **Klasse:** Zwei-Personen-Regel umgehbar

### F-266 — MEDIUM

- **Befund:** Mit mehreren Aufträgen je Übernahme fehlt ein Endzustand. `ADOPTED` verlangt, dass alle verifiziert sind,
  `FAILED`, dass der Eigentumsnachweis nicht besteht. Besteht der Nachweis und ist ein Auftrag verworfen, trifft keines
  zu. §6 sagt dagegen, dass jedes Scheitern einen neuen Antrag verlangt.
- **Wortlaut der Quelle:** `open-iam:SPEC-675` Nr. 5 d): „Nach vollständiger Verifikation durch Lesen speichert die
  Bibliothek `ADOPTED`“. Ob das je Auftrag oder erst nach allen geschieht, klärt open-iam noch.
- **Szenario:** Der einschränkende Auftrag ist verifiziert, und die BLF speichert den Nachweis schon dann. Den
  erweiternden verwirft eine Person. Der Antrag bleibt für immer in `EXECUTING`. Ein neuer ist nicht zulässig, weil je
  Ressource nur einer offen sein darf, und wäre auch falsch, weil die Ressource nicht mehr fremd ist.
- **Pfad:** `spec/specification.md` · „und kein Aufruf mehr offen ist, ohne dass der Nachweis besteht“ (Z. 1332); „Ist
  einer verworfen, ohne dass der Nachweis“ (Z. 487); „scheitert einer, ist ein neuer Antrag nötig“ (Z. 1416)
- **Vorschlag:** Den Fall festlegen, ohne den Vertrag vorwegzunehmen: Besteht der Nachweis, ist kein Auftrag und kein
  Aufruf offen und einer verworfen, endet der Antrag mit einem eigenen Ergebnis, etwa `ADOPTED` mit einem Kennzeichen
  für die unvollständige Übernahme. Die Ressource gilt als verwaltet, Fehlendes und Zusätzliches folgt „Abweichungen“,
  kein Grant gilt dadurch als bereit. §6 entsprechend anpassen.
- **Klasse:** Endzustand fehlt

## Findings — LOW

| ID | Befund | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|
| F-267 | Die Überschrift von `SPEC-030` steht doppelt in einer Zeile. Ihr Anker ändert sich, ein Link auf den Abschnitt liefe ins Leere. Das Gate meldet es nicht. | Maintainability; Stand `7e07ffb` war richtig | `spec/specification.md` · „### SPEC-030 — Abweichung### SPEC-030“ (Z. 1176) | Den zweiten Teil entfernen | Einarbeitungsfehler |
| F-268 | Im Ausfall der Quelle nennt der Text nur Erweiterungen als angehalten. Nach dem Vertrag beginnen auch neutrale Aufträge keinen Schreibaufruf, und eine Übernahme sendet nichts, auch nichts Einschränkendes. „einschränkende und neutrale laufen weiter“ (Z. 353) stimmt in diesem Fall nicht. Dass Entzüge nach der Frist Exposition sind, steht nur in der Architektur. | `open-iam:SPEC-677` Nr. 2 a) 6. (3): „Ein erweiternder und ein neutraler Auftrag beginnen keinen Schreibaufruf“; „der einer Übernahme sendet nichts“ | `spec/specification.md` · „Erweiterungen laufen nie“ (Z. 673); `spec/architecture.md` (Z. 313) | Neutrale Aufträge und Übernahmen ergänzen; Entzüge, die nicht laufen, als eskalierte Exposition nennen | Aufzählung unvollständig |
| F-269 | Die Regel „Sieht das neue Konto einen Zugang nicht“ nennt nur den Wechsel der Zugangsdaten. Sie gilt jetzt auch für eine andere Adapterversion und nicht bei bestätigter Abwesenheit. | `open-iam:SPEC-677` Nr. 4: „zählt eine andere `connectorVersion` derselben `connectorId` als die freigegebene wie ein anderer Zugang. Sie gilt nicht, solange die Abwesenheit der Ressource nach SPEC-675 Nr. 6 von zwei Personen bestätigt ist“ | `spec/specification.md` · „**Entzüge nach einem Wechsel der Zugangsdaten** laufen weiter“ (Z. 367) | Version und Ausnahme ergänzen; für die Version auf die Versionssperre bis zur Freigabe verweisen | Unveränderter Absatz durch neuen Vertrag falsch |
| F-270 | Die Hindernisse für das Bestätigen sind unvollständig: Es fehlen ein Auftrag in `IN_PROGRESS` oder `RECONCILING` und eine offene Übernahme. Die zweite Person bekäme `WRITE_LOCKED` ohne Erklärung. | `open-iam:SPEC-675` Nr. 6: „ein Auftrag der Ressource in `IN_PROGRESS` oder `RECONCILING` steht oder eine Übernahmeabsicht offen ist“ | `spec/specification.md` · „Ein Bestätigen ist nicht möglich, solange die Bindung nicht“ (Z. 416) | Beide ergänzen; PAM prüft sie vor der ersten Feststellung | Aufzählung unvollständig |
| F-271 | Taucht die Ressource nach einer Bestätigung wieder auf und besteht kein Bedarf mehr, nennt der Text nur Exposition. Die BLF entfernt dann nichts ohne neue Löschfreigabe. Ob PAM sie nach „Letzter Bedarf“ von selbst erteilt, bleibt offen; der bisherige Status des Entzugs ebenso. | `open-iam:SPEC-675` Nr. 6: „die Bibliothek entfernt an ihr sonst nichts. Eine beendete Löschfreigabe lebt nicht auf.“ | `spec/specification.md` · „ist die Bestätigung widerlegt, und PAM führt den Zugriff“ (Z. 395) | Festlegen: PAM nimmt den Status zurück, eskaliert und erteilt bei `REMOVE` und `DISABLE` die Freigabe nach „Letzter Bedarf“ erneut, außer eine Person hatte den Entzug verworfen | Folge nicht benannt |
| F-272 | Zeigt die BLF eine Bindung ohne Klassen nicht `ACTIVE`, ist auch kein Entzug zulässig. Freigabesperre, Code und Exposition dafür fehlen in Schritt 9. Nach einem Restore ist außerdem unklar, was gilt, wenn nur ein Teil des Bereichs nicht mehr gilt; PAM ändert Teile nie. | `open-iam:SPEC-675` Nr. 3: „legt eine nicht mehr geltende still oder gibt den Teil mit einer neuen Fassung auf“ | `spec/specification.md` · „`binding` die Bindung unmittelbar vor dem Vorgang als `ACTIVE` zeigt“ (Z. 164); „eine nicht mehr geltende legt PAM vorher still“ (Z. 569) | Zustand als eskalierte Exposition und Sperre neuer Zugriffe nennen; gilt ein Teil nicht mehr, legt PAM die ganze Bindung still und baut sie neu auf | Fall nicht erfasst |
| F-273 | PAM wartet 5 Sekunden auf die Quelle, die BLF 5 Sekunden auf PAM. Die Frist der BLF läuft zuerst ab. Solange PAM die Frage nicht beendet, gilt jede weitere sofort als nicht lesbar. Eine hängende Abfrage für einen Adapter hält so auch die Erweiterungen aller anderen Adapter von PAM an. | `open-iam:SPEC-674` Nr. 3 g): „Solange die Umsetzung eine so abgelaufene Frage nicht beendet hat, stellt die Instanz dieser Umsetzung keine weitere“ | `spec/specification.md` · „Keine Antwort nach 5 Sekunden, Fehler oder unvollständiger“ (Z. 1164) | Eine kürzere eigene Frist nennen und dass PAM danach antwortet, auch wenn die Abfrage noch läuft; deren späte Antwort bleibt ohne Wirkung | Frist nicht abgestimmt |
| F-274 | Zwei Dokumente setzen noch einen bei der Komposition vorhandenen Adapter voraus: `ARC-008` liest den Deskriptor eines Connectors und reicht nur einen geprüften weiter, und PAM übergibt `AdapterInstanceLookup` bei der Komposition. Der Adapter entsteht jetzt erst nach der Zulassung. | `open-iam:SPEC-678` Nr. 1: „Jede Prüfung vor dem ersten Aufruf verwendet allein sie“, gemeint sind die beigelegten Daten | `spec/architecture.md` · „Auch den Deskriptor eines“ (Z. 140), „Den Deskriptor eines Connectors liefert“ (Z. 197); `spec/specification.md` · „PAM übergibt jedem Adapter bei der Komposition“ (Z. 1029) | Auf die Beschreibung als Daten und `DeferredConnector` umstellen; `AdapterInstanceLookup` beim Erzeugen übergeben | Unveränderter Absatz durch neuen Vertrag falsch |

## Findings — INFO

| ID | Hinweis | Pfad |
|---|---|---|
| F-275 | Von der Übernahme, `RESET_VALUE` und `RECREATE` sind Begünstigte ausgeschlossen, vom Bestätigen der Abwesenheit nicht. Zwei Personen bleiben nötig, eine davon darf aber die sein, deren Zugang als entzogen gelten soll. Ob das gewollt ist, entscheidet der Auftraggeber. | `spec/specification.md` · „**Abwesenheit bestätigen** durch zwei Personen“ (Z. 388) |
| F-276 | PAM fragt mindestens einmal je Minute. Eine einzelne Zeitüberschreitung setzt `PAM_ADMISSION_UNAVAILABLE` an allen Bindungen des Adapters, und eine Freigabesperre löst für bestehende Zugriffe die Entzugsvorgabe aus. Eine unzuverlässige Quelle kann so je nach Vorgabe Zugriffe in allen Mandanten beenden. | `spec/specification.md` · „PAM fragt außerdem mindestens einmal je Minute“ (Z. 1171) |
| F-277 | Folge der festen Entscheidungen: Eine Person allein kann über eine Sperre auch alle Entzüge eines Adapters in der ganzen Installation anhalten; das ist als Exposition sichtbar. Nach dem Aufheben gibt niemand die Bindungen einzeln frei, auch wenn der Adapter vor der Sperre falsch geschrieben hat. Ein Bestandslauf nach dem Aufheben machte solche Folgen sichtbar, ohne etwas anzuhalten. | `spec/specification.md` · „**Nach dem Aufheben** laufen wartende Aufträge“ (Z. 681) |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/specification.md` · Zulassung gegen `open-iam:SPEC-674` Nr. 3 g) und `open-iam:SPEC-677` Nr. 2 a) 6.: `DENIED` mit und ohne Kennung, Zeitpunkt der Fragen, Messung der Frist, Neustart im Ausfall, Fortgelten einer Abweisung | geprüft, ohne Befund außer F-268, F-273 |
| `spec/specification.md` · Weiterlaufen der Entzüge trotz Freigabesperre, Ende nach dem Aufheben | geprüft, ohne Befund außer F-257 |
| `spec/specification.md` · Umgebungs- und Vorschauabfrage, Messen des Prüfwerts, Prüfung der Beschreibung ohne Code | geprüft, ohne Befund; Erzeugen: F-258 |
| `spec/specification.md` · Adapterquelle nach einem Restore, `open-iam:SPEC-675` Nr. 3 c) | geprüft, ohne Befund |
| `spec/specification.md` · Personenbezug in anderen Mandanten, `LH-QA-02`, `LH-QA-03` | geprüft, ohne Befund |
| `spec/specification.md` · leere Felder, Überschneidung, Koordination und fehlende Nachfolge einer Bindung ohne Klassen | geprüft, ohne Befund |
| `spec/specification.md` · `unprovenOperations` gegen `open-iam:SPEC-675` Nr. 3 und 5 b), `open-iam:SPEC-677` Nr. 2 e) | geprüft, ohne Befund |
| `spec/specification.md` · Fehlen nach einem Versionswechsel in „Abweichungen“, „Offene Entzüge vor einem Wechsel“ und `SPEC-034` | geprüft, ohne Befund; Rest: F-269 |
| `spec/specification.md` · belegtes Ziel gegen `open-iam:SPEC-677` Nr. 9 e) | geprüft, ohne Befund |
| `spec/specification.md` · ein Auftrag je Art, einschränkender zuerst, gegen die Auskunft von open-iam | geprüft, ohne Befund; als offen in §6 geführt; Endzustand: F-266 |
| `spec/specification.md` · §6 „Noch nicht umgesetzt“ gegen die Auskunft zu Bindungen ohne Klassen | geprüft, ohne Befund |
| `spec/specification.md` · Reste von Startdaten, `source`, `inStartData`, Sperre je Mandant | geprüft, ohne Befund außer F-257 |
| Inhalte der nur vorgeschlagenen Entscheidung 0200 von open-iam | nicht als geltend gefunden |
| `spec/architecture.md` · Hard Rule 3.4, Importregeln, Fehlermodelle, Vertrauensgrenzen | geprüft, ohne Befund außer F-263, F-268, F-274 |
| `docs/plan/adr/` · neue Bindung zur Zulassung in [ADR-0001](../plan/adr/0001-modulschnitt.md), Status Proposed | geprüft, ohne Befund; ältere Sätze: F-263 |
| `spec/lastenheft.md` · Erweiterung durch die Änderung | geprüft, ohne Befund |

**Nicht geprüft:** die ADR-Texte in open-iam, außer dem Status von 0195 bis 0201 und der Entscheidung von 0200;
`open-iam:SPEC-357`, `open-iam:SPEC-443` und `open-iam:SPEC-446` nur auf Änderungen
zwischen beiden Ständen (keine gefunden), nicht erneut im Volltext; `open-iam:SPEC-428` nur in den geänderten Stellen;
`open-iam:SPEC-682` nur in den neuen Vertragsfällen; Regeln allein für `iam`; Commits von open-iam nach `92d9e7616`;
`LH-FA-02` bis `LH-FA-09`, `LH-FA-11`, `LH-FA-12`, `LH-FA-15`, `LH-FA-16` und die übrigen `LH-QA-*`; technische
Umsetzbarkeit in der JVM, etwa die Herkunft von Klassen; die DoD.

**Sensor:** `make gates` grün; `d-check` ohne Befund.

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 10 |
| LOW | 8 |
| INFO | 3 |

**Finding-Klassen dieses Laufs:** Unveränderter Absatz durch neuen Vertrag falsch (F-262, F-263, F-269, F-274) ·
Zwei-Personen-Regel umgehbar (F-260, F-264, F-265) · Aufzählung unvollständig (F-268, F-270; in früheren Läufen schon
F-221, F-229) · übrige je einmal

## Verdikt

**Merge-blockierend:** ja, wegen F-257 bis F-266. Der Entwurf der Zulassung trägt im Kern: Sperre, Ausfall, Neustart,
Restore und mehrere Mandanten sind geregelt. Offen sind drei Wege, auf denen eine Person genügt, wo zwei verlangt sind,
das Erzeugen des Adapters vor der Prüfung seiner Herkunft, der dauerhaft gesperrte Adapter und Sätze, die der neue
Vertrag überholt hat. F-265 verlangt eine Entscheidung des Auftraggebers, ob das Ende dieser Exposition zwei Personen
braucht; die übrigen lassen sich ohne neue Entscheidung zum Umfang beheben.

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
