# Spezifikation — Open PAM

**Bezug zum Lastenheft:** Diese Spezifikation präzisiert die in
`spec/lastenheft.md` formulierten Anforderungen (`LH-*`-IDs). Bei
Konflikt gewinnt das Lastenheft — präzisieren ja, erweitern nie.

**Rolle:** Technik-Stratum — fortschreibbar ohne Change Request; eine ADR darf
sie schärfen, das Lastenheft nicht. Regeln: Baseline-Regelwerk
`modul-03-spec.md` §Ziel-Form: Spezifikation.

**Fremde Kennungen** wie `open-iam:SPEC-675` folgen `harness/conventions.md` §Fremde Kennungen; ihr Stand steht in
`SPEC-017`.

---

## 1. Algorithmen und Datenflüsse

Regeln dieser Sektion: Tatsächlicher Code gehört in `src/`, nicht hierher.
ID-Schema `<PREFIX>-FA-<NN>.<Buchstabe>` für Verfeinerungen einzelner
Lastenheft-IDs (Baseline-Regelwerk `grundlagen-source-precedence.md`
§ID-Schema als Klammer). Was **keine** einzelne Lastenheft-ID verfeinert,
trägt eine `SPEC-<NNN>` — siehe §2 bis §7.

### LH-FA-18.a — Einbindung eines Adapters

Das Verfahren, mit dem ein Consumer einen extern entwickelten Adapter einbindet und eine Zielbindung bis zur Freigabe
führt und in Betrieb hält. Es verfeinert zugleich, wie die Nachweise nach LH-FA-13 geprüft werden.

**Vertragsschnitt:** Open PAM ist in der BLF-Provisionierung die Fachdomäne `pam`. Auftrag, Lease, Schreibsperre,
Verifikation, Eigentum, Bestand und Wiederaufnahme dauerhafter Sollzustände liegen dort (`open-iam:SPEC-675` bis
`open-iam:SPEC-679`); PAM definiert sie nicht erneut. Ein Adapter besteht aus:

- dem **PAM-Profil** (`SPEC-001`), immer;
- der **Umgebungsabfrage** (`SPEC-002`), immer;
- dem **Connector** nach `TargetConnector` (`open-iam:SPEC-678`), wenn er eine Fähigkeit des Wegs `BLF` aus `SPEC-003`
  anbietet;
- den **spezialisierten Verträgen** für die Fähigkeiten des Wegs `PAM` aus `SPEC-003`, die er anbietet.

Ein Adapter ohne dauerhafte Sollzustände liefert keinen Connector, ein Adapter ohne Sitzungsfähigkeiten keine
Sitzungsoperationen.

**Pflichten der Fachdomäne:** PAM setzt aus `blf-provisioning-api` um:

- `ProvisioningAuthority` (`open-iam:SPEC-674` Nr. 3) mit je einer eigenen Berechtigung für jede `AuthorityOperation`.
  `EXTENSION_HOLD`, `EXTENSION_RELEASE` und `ENVIRONMENT_CONFIRM` erhält allein die technische Identität, unter der PAM
  selbst arbeitet, keine Person; sie hat außerdem `READ`, `INVENTORY`, `RELEASE_REMOVAL` nur nach „Letzter Bedarf“ und
  `ORDER_DECISION`. PAM nutzt die letzte nur für `RESUME` einschränkender Aufträge und setzt diese Grenze vor dem Aufruf
  selbst durch, weil `ProvisioningAuthority` weder Entscheidung noch Auftragsart erfährt. `RESTORE_RELEASE` ist nur nach
  „Restore“ zulässig. `ADOPT` ist `DENY`, solange PAM keine Übernahme festlegt;
- den **Aufbau** der Bedarfe nach `open-iam:SPEC-676` Nr. 1 a) (1): Nach dem Start übergibt PAM je Mandant alle lebenden
  Bedarfe aus seinem eigenen Bestand in einer konsistenten Transaktion. Kann PAM Bedarfe nicht vollständig ermitteln,
  meldet es das nach Nr. 1 c). Ohne den daraus entstehenden Vollständigkeitsbeleg hält die BLF Entzüge ohne Auftrag
  zurück; PAM führt jeden davon betroffenen Zugriff als verbleibende Exposition;
- `ReleaseCheck`: `SUPERSEDED`, wenn PAM eine neuere Sollversion führt; `RELEASED`, solange jede Freigabe, auf der die
  Sollversion beruht, gültig ist; sonst `WITHDRAWN`. Endet eine Freigabe, zeichnet PAM in derselben Transaktion den
  Sollzustand aus den verbleibenden Freigaben neu auf, damit der Entzug nicht mit dem alten Auftrag endet. Stellt erst
  `ReleaseCheck` den Ablauf fest, holt PAM das unmittelbar nach;
- `DriftHandler` mit den Antworten nach „Abweichungen“.

**Freigabeantrag:** Nichts erweitert einen Zugang, bevor zwei verschiedene Personen denselben vollständigen Stand
gesehen und getragen haben. Freigabe, Bestätigung und Übernahme einer Konfiguration geschehen deshalb allein über einen
Antrag je Bindung (`SPEC-034`):

1. **Stellen.** Eine berechtigte Person stellt den Antrag. Er hält jeden Inhalt fest, auf dem die Entscheidung beruht,
   und ist danach unveränderlich. PAM zeigt ihr vorher die Unterschiede nach 2. Mit dem Antrag übernimmt sie die
   Verantwortung für den ganzen Inhalt, auch für Teile, die andere eingebracht haben.
2. **Anzeigen.** PAM zeigt beiden Personen jeden Unterschied zum letzten freigegebenen Stand der Bindung, ohne einen
   solchen den ganzen Inhalt. Dazu zeigt PAM jede bestehende Freigabesperre. Zu jedem Unterschied nennt PAM, wer ihn
   wann eingebracht hat, und hebt hervor, was die freigebende Person selbst eingebracht hat. Ist die einbringende Person
   nicht bekannt, sagt PAM das.
3. **Entscheiden.** Eine andere berechtigte Person gibt genau diesen Antrag frei oder lehnt ihn ab. Ist eine Person auf
   beiden Seiten beteiligt, gilt `FOUR_EYES_VIOLATION`. Wer einen Inhalt eingebracht hat, darf freigeben, wenn eine
   andere Person den Antrag gestellt hat.
4. **Prüfen.** Unmittelbar vor der Wirkung vergleicht PAM jeden festgehaltenen Inhalt mit dem tatsächlichen Stand.
   Weicht einer ab oder ist die antragstellende Person nicht mehr berechtigt, ist der Antrag hinfällig
   (`APPROVAL_REQUEST_STALE`), und es ist ein neuer nötig. Ein neuer Entwurf oder ein neuer Nachweis, den der Antrag
   nicht nennt, berührt ihn nicht.

- **Person** ist der Mensch hinter einem Principal. Zwei Principals desselben Menschen gelten als eine Person. Wer in
  Vertretung handelt, zählt als er selbst und als die vertretene Person. PAM bestimmt sie beim Stellen und beim
  Entscheiden über das fachliche Subjekt des Principals (LH-FA-01). Eine technische Identität oder ein Principal ohne
  bestimmbare Person kann weder stellen noch freigeben.
- **Je Bindung** ist höchstens ein Antrag offen; ein neuer ersetzt ihn. Anträge für mehrere Bindungen kann eine Person
  in einem Schritt stellen oder freigeben; PAM prüft und hält jeden einzeln fest.
- **Vorher wirkt nur, was nichts erweitert.** Sperren und Entzüge brauchen keinen Antrag, und ein offener Antrag hält
  keinen Entzug an. Fehlt einem Entzug aber ein zählender Nachweis, etwa nach einer Änderung im Ziel, wartet er auf
  einen Antrag mit neuem Nachweis und ist bis dahin verbleibende Exposition. Auch nach einem Wechsel der Zugangsdaten
  oder des Artefakts laufen Entzüge schon vor der Bestätigung weiter.

Für zwei Arten von Entscheidungen gilt statt des Antrags eine eigene Abgrenzung mit demselben Code:

- **Freigabe nach einem Restore und Bestätigung eines nachgereichten Belegs:** Ausgeschlossen ist allein, wer beim
  Abgleich entschieden oder einen Nachweis oder Beleg vorgelegt hat.
- **`RESET_VALUE` und `RECREATE`** bei einer Abweichung: Ausgeschlossen ist, wer durch einen Grant an der Ressource
  begünstigt ist oder es bei der Meldung der Abweichung war. `REMOVE_SURPLUS` und `END_MISSING` schränken nur ein und
  sind nicht betroffen.

**Eingabe:** die Adapter der Komposition, die Adapterfreigaben (`SPEC-004`), Zielinstanzen und Adapterinstanzen
(`SPEC-005`), Zielbindungen und Nachweise (`SPEC-006`) und die Betriebsgrenzen (`SPEC-018`). **Ausgabe:** je Zielbindung
der Zustand `ACTIVE` oder eine Abweisung mit Fehler-Code (§4). **Schritte:**

1. **Einbindung.** Der Consumer übergibt jeden Adapter ausdrücklich an die PAM-Komposition. Das Framework entdeckt
   Adapter nicht selbständig, etwa über Klassenpfad-Scan oder Service-Loader. In PAM kommt jede Adapterkennung
   (`connectorId`) genau einmal vor; verglichen wird die Kennung, nicht der Artefaktname. In einer gemeinsamen
   Komposition nennt der Consumer auch die Adapter der anderen Domänen. Dieselbe Kennung ist dort zulässig, wenn Version
   und Prüfwert des Artefakts gleich sind. Jeder andere Fall ist `PAM_ADAPTER_DUPLICATE`; die Komposition ist dann nicht
   betriebsbereit.
2. **Adapterprüfung.** PAM prüft jeden Adapter, bevor es seinen Connector an die BLF-Komposition weitergibt:
   - Herkunft, Version und der von PAM gemessene Prüfwert des Artefakts stimmen mit einer Adapterfreigabe (`SPEC-004`)
     überein;
   - `pamContractVersion` hat dieselbe Major-Version wie der PAM-Portvertrag der Installation und keine höhere
     Minor-Version, und die laufende PAM-Version liegt im Bereich `pamCompatibility`;
   - `targetKind` des Connectors ist gleich der Adapterkennung. Je Fachdomäne und `targetKind` bindet eine Anwendung
     höchstens eine Connector-Umsetzung ein; diese kann beliebig viele Zielsysteme und Mandanten bedienen
     (`open-iam:SPEC-678` Nr. 1). Mit eigenem `targetKind` je Adapter sind auch verschiedene Adapter für dasselbe
     Produkt nebeneinander einbindbar.

   Ein abgewiesener Adapter wird nicht eingebunden; die Installation startet, und andere Adapter bleiben nutzbar. Seine
   `ACTIVE` Bindungen erhalten die Freigabesperre `PORT_NOT_CONFIGURED`. Die BLF behält für sie Zustand und
   Revisionsstand und schreibt nicht (`open-iam:SPEC-675` Nr. 3 b)). Auch Entzüge laufen ohne den Adapter nicht; PAM
   führt sie als verbleibende Exposition und eskaliert sie. Ist derselbe Adapter mit freigegebener Version wieder
   eingebunden, laufen sie weiter. Weicht der Prüfwert seines Artefakts von `approvedArtifactDigest` der Bindung ab,
   tritt `ADAPTER_ARTIFACT_CHANGED` hinzu.

   Nimmt der Betreiber eine Adapterfreigabe zurück und ist die betroffene Version eingebunden, sperrt PAM noch im
   laufenden Betrieb den Adapter nach „Sperre des Adaptercodes“. Die Rücknahme für eine nicht eingebundene Version
   ändert an Bindungen nichts.
3. **Instanzen anlegen.** Eine Adapterinstanz verbindet genau einen Adapter, eine Zielinstanz und einen Mandanten mit
   eigener Konfiguration und eigenen, vom Betreiber zugeordneten Zugangsdaten. Mehrere Instanzen desselben Adapters und
   Instanzen verschiedener Adapter an derselben Zielinstanz sind zulässig. Der Adapter ist je Komposition ein Objekt;
   die Instanz ist seine Konfiguration und erreicht ihn je Aufruf über die Bindung (`SPEC-005`).
4. **Bindung vorlegen.** Eine Zielbindung (`SPEC-006`) nennt genau eine Adapterinstanz. Fehlt die Angabe, bezeichnet sie
   keine vorhandene Instanz oder gehört die Instanz einem anderen Mandanten, gilt `PAM_INSTANCE_MISMATCH`; PAM wählt
   keine Instanz aus. Verlangt die Bindung eine Fähigkeit des Wegs `BLF`, legt PAM unter derselben `bindingId` ein
   BLF-`TargetBinding` über `proposeBinding` vor (`open-iam:SPEC-675` Nr. 5), mit `confirmationMaxAge` gleich
   `maxEnvironmentAge` (`SPEC-018`). Eine Bindung, die in der BLF `ACTIVE` ist, legt PAM dort nie erneut vor, weil das
   ihre Entzüge anhielte; ihre Änderung beginnt mit dem Freigabeantrag (Schritt 6). `endpoint` ist der der Zielinstanz,
   `classes` sind die der Bindung. Die Ressourcenklassen schlägt das Profil vor. Wer freigibt, bekommt sie vollständig
   angezeigt und gibt sie mit der Bindung frei. Ohne Nachweis (`NoAccessEffect`, `SPEC-006`) sind `presenceGrants`,
   `membersGrant` und `grants` `true`; `narrowToWide` ordnet Werte nur, soweit ein Nachweis die Reihenfolge belegt.

   **Kein Entzug darf Zugang öffnen.** Bei manchen Zielen gilt eine leere Liste oder ein fehlender Wert als „für alle
   erlaubt“. PAM legt eine Klasse deshalb nur vor, wenn nachgewiesen ist, dass das Entfernen nichts öffnet; sonst ist
   die Bindung `REMOVAL_GRANTS_ACCESS`. Die Klasse trägt dann `absenceGrants = false`, `memberRemovalGrants = NEVER` und
   für jedes Feld mit `grants` `removalGrants = NEVER`. Ausgenommen sind **Begrenzungsfelder**, etwa ein Ablauf oder
   eine Liste gesperrter Operationen: Ihr Fehlen erweitert, sie tragen `ALWAYS`. Dafür ist nachgewiesen, dass ihre Werte
   selbst niemandem Zugang geben (`LIMIT`); eine Liste erlaubter Benutzer ist kein Begrenzungsfeld. PAM entfernt ihren
   Wert nur, wenn eine gültige Freigabe den Zugang ohne diese Begrenzung trägt.
5. **Eignungsprüfung.** PAM liest die Zielumgebung über die Umgebungsabfrage und prüft jede verlangte Fähigkeit je
   Ressourcenklasse und Operation gegen Profil und Nachweise (`SPEC-003`, `SPEC-006`). Für die Garantien des
   `ConnectorDescriptor` gelten zusätzlich die Nachweise nach `open-iam:SPEC-678` Nr. 2. Eine gesperrte Adapterinstanz
   und ein gesperrter Adapter (`SPEC-024`) bestehen die Prüfung nicht.
6. **Freigabe** über einen Freigabeantrag der Art `APPROVAL`. PAM verlangt beim Stellen und unmittelbar vor der Freigabe
   eine bestandene Eignungsprüfung mit dem Inhalt des Antrags und vollständige Betriebsgrenzen, sonst
   `OPERATING_LIMITS_MISSING`.
   - Mit BLF-Anteil liest PAM beim Stellen den Zustand über `binding`. Ist die Bindung dort nicht `ACTIVE`, legt PAM sie
     unter der Identität der antragstellenden Person erneut über `proposeBinding` vor; so vergleicht die BLF dieselben
     zwei Personen wie PAM. Entzüge standen dann schon vorher.
   - Ist sie dort `ACTIVE`, bleiben Vorlage und Freigabe in der BLF aus, damit Entzüge weiterlaufen. Der Antrag kann
     dann nur ändern, was allein PAM führt, etwa `required` oder `removeSurplus`. Ein anderer Umfang verlangt eine
     Ablösung (LH-FA-18.b).
   - PAM prüft jede Bindung, mit und ohne BLF-Anteil, auf Überschneidung mit allen anderen PAM-Bindungen der
     Installation. Es gelten die Regeln aus `open-iam:SPEC-675` Nr. 3 a); eine Überschneidung ohne nachgewiesene
     Koordination ist `BINDING_OVERLAP`. Freigaben für dieselbe Zielinstanz laufen nacheinander.
   - Vor der erneuten Freigabe einer Bindung setzt PAM die Freigabesperre `BINDING_REVALIDATION` mit ihrer Wirkung auf
     offene Aufträge. Erst danach wird die Bindung `ACTIVE`; „Nach erneuter Freigabe“ regelt die Prüfung ihrer Grants.
   - Mit BLF-Anteil verlangt PAM, dass `binding` eine Zugangskennung und außer behebbaren Sperrgründen dieser Freigabe
     keinen Befund nennt (`SPEC-005`). Ist die Bindung dort nicht schon `ACTIVE`, ruft PAM danach `approveBinding` mit
     dem Revisionsstand aus dem Antrag und unter der Identität der freigebenden Person auf. Lehnt die BLF ab, ist nichts
     freigegeben; der Antrag bleibt offen, solange sein Inhalt stimmt. Die Freigabe löscht die Umgebungsbestätigung der
     BLF; erweiternde Aufträge laufen erst, wenn PAM sie erneuert (Schritt 9). Die BLF prüft Vier-Augen-Prinzip,
     Connector-Identität und -Version sowie Überschneidungen über alle Fachdomänen. Sie vergleicht Endpunkt, Container
     und Klassen unabhängig von `targetKind`; zwei Adapter an derselben Zielinstanz brauchen deshalb nachweislich
     getrennte Bereiche oder eine nachgewiesene gemeinsame Koordination.
   - **Unbekannte Antwort der BLF:** Vor dem ersten Aufruf hält PAM die Entscheidung am Antrag fest (`EXECUTING`);
     `commandId` ist dessen `requestId`. Ab dann ist er weder zurückziehbar noch ersetzbar.
     - Vor jeder Wiederholung prüft PAM alles wie vor dem ersten Aufruf, auch Sperren von Adapter und Adapterinstanz.
       Besteht der Antrag die Prüfung, wiederholt PAM den Aufruf mit derselben `commandId`. Hat schon der erste gewirkt,
       liefert die BLF dessen Ergebnis (`open-iam:SPEC-443` Nr. 4).
     - Besteht er sie nicht oder wird die Wiederholung abgewiesen, wiederholt PAM nicht weiter und liest über `binding`,
       ob ein Aufruf gewirkt hat. Wenn nicht, ist der Antrag hinfällig. PAM liest dann weiter, bis die Bindung neu
       vorgelegt ist; ein verspätet wirkender Aufruf zählt wie ein erfolgreicher.
     - Hat ein Aufruf gewirkt, ist der Antrag ausgeführt, bei einer Nachfolge samt Übergang. Den Zustand der Bindung
       übernimmt PAM danach aus `binding`, nicht aus der wiederholten Antwort. Eine inzwischen entstandene Sperre setzt
       PAM sofort um, die des Adapters mit `blockBinding`.
     - Bis zur Klärung bleibt `BINDING_REVALIDATION` bestehen.
   - Ohne BLF-Anteil prüft PAM Vier-Augen-Prinzip und Version selbst.

   **Nach erneuter Freigabe:** Die Freigabe gilt zugleich als Bestätigung für alle Sperrgründe mit diesem Ende, die der
   Antrag nennt; `BINDING_RETIRING` kann er nicht nennen. Sobald die Bindung `ACTIVE` ist, gilt:
   - Entzüge der BLF, die in `QUARANTINED` stehen, nimmt PAM nach „Wiederaufnahme von Entzügen“ wieder auf.
   - PAM prüft jeden Grant der Bindung nach Schritt 7. Durchgefallen ist er nur mit `GRANT_CONDITION_NOT_ENFORCED` oder
     `CAPABILITY_RESTRICTED`; dann wird sein bestehender Zugriff nach seiner Entzugsvorgabe behandelt. Andere
     Freigabesperren bleiben dabei außer Betracht. Sind Zielumgebung, Betriebsgrenzen oder Zeit nicht feststellbar, wird
     die Prüfung nachgeholt.
   - `BINDING_REVALIDATION` endet, wenn jeder Grant geprüft ist.
7. **Prüfung je Grant.** Bevor PAM einen Grant für eine Bindung freigibt oder eine erweiternde Vorgabe dafür
   aufzeichnet, müssen alle Bedingungen gelten:
   - Die Bindung ist `ACTIVE` und trägt keine Freigabesperre.
   - Jede Bedingung des Grants, etwa MFA, Sitzungsaufzeichnung, absoluter Ablauf oder Verbot der Offenlegung, ist
     durchgesetzt, sonst `GRANT_CONDITION_NOT_ENFORCED`. Die freigegebene Abbildung des Grants nennt je Bedingung die
     Bindung, die sie durchsetzt. Dort steht sie als Fähigkeit für die betroffene Klasse und Operation in `required` und
     ist durch einen zählenden Nachweis belegt.
   - Nutzt der Grant mehrere Bindungen, ist für jede andere Bindung belegt, dass ihr Zugang nur zusammen mit der
     durchsetzenden nutzbar ist, etwa durch `EXCLUSIVE_SESSION_PATH` oder `NO_CREDENTIAL_DISCLOSURE`. Sonst muss sie die
     Bedingung selbst durchsetzen.
   - Die Zielumgebung wurde unmittelbar davor gelesen und entspricht der freigegebenen. Eine ältere Lesung genügt nicht.
   - Die Betriebsgrenzen sind vollständig, sonst `OPERATING_LIMITS_MISSING`.
   - Die Vorgabe verletzt keine Einschränkung des Profils, sonst `CAPABILITY_RESTRICTED`.
8. **Betrieb.** Jede Operation läuft über die Adapterinstanz ihrer Bindung und wird nie an eine andere umgeleitet.
   Benötigt ein Grant Fähigkeiten mehrerer Adapter, nutzt er mehrere Bindungen. Fähigkeiten des Wegs `PAM` laufen nicht
   als BLF-Auftrag, werden nicht automatisch wiederholt und beginnen nur bei `ACTIVE` Bindung. Stellen sie einen Zugang
   her oder erweitern sie ihn, darf außerdem keine Freigabesperre bestehen.
9. **Neubewertung.** PAM liest die Zielumgebung beim Start, bei jedem Bestands- und Driftlauf und sonst so oft, dass die
   letzte Lesung nie älter als `maxEnvironmentAge` und bei BLF-Anteil nie älter als `confirmationMaxAge` der Bindung
   ist. Ändert der Betreiber `maxEnvironmentAge`, gilt der neue Wert in PAM sofort, in der BLF ab der nächsten Vorlage.
   Bei einer laufenden Bindung hält PAM die Erweiterungen bis dahin selbst nach dem neuen Wert an; nur wenn PAM
   ausfällt, gilt in der BLF noch der alte. Befunde führen zu Freigabesperren nach folgender Tabelle. Ein Befund mit der
   Ursache oder Reichweite `INSTANCE` oder der Ursache `UNKNOWN` betrifft nur Bindungen, die die gelesene Fassung der
   Konfiguration nutzen. Eine Lesung mit einem Entwurf zählt allein für dessen Übernahme und setzt keine Sperre. Gelingt
   eine Lesung, entspricht sie der freigegebenen Umgebung und trägt eine Bindung mit BLF-Anteil keine Freigabesperre,
   meldet PAM der BLF den Zeitpunkt der Lesung über `confirmEnvironment`. Bleibt die Meldung länger als
   `confirmationMaxAge` aus, hält die BLF erweiternde Aufträge von selbst an (`open-iam:SPEC-677` Nr. 6).

| Befund | Freigabesperre für | Code | Ende |
|---|---|---|---|
| Adapter nicht eingebunden (Schritt 2) | Bindungen dieses Adapters | `PORT_NOT_CONFIGURED` | selbsttätig |
| Lesung fehlt seit dem Start oder ist zu alt | jede betroffene Bindung | `TARGET_ENVIRONMENT_STALE` | selbsttätig |
| `UNREADABLE` mit Ursache `UNKNOWN` | Bindungen der Adapterinstanz | `TARGET_ENVIRONMENT_UNREADABLE` | selbsttätig |
| `UNREADABLE` mit Ursache `INSTANCE` | Bindungen der Adapterinstanz | `ADAPTER_INSTANCE_UNAVAILABLE` | selbsttätig |
| Zuordnung der Zugangsdaten in der BLF fehlt | betroffene Bindung | `BINDING_VIOLATION` | selbsttätig |
| Ausfall der Zielinstanz | Bindungen der Zielinstanz | `TARGET_INSTANCE_UNAVAILABLE` | selbsttätig |
| Betriebsgrenzen fehlen oder sind ungültig | alle Bindungen | `OPERATING_LIMITS_MISSING` | selbsttätig |
| Zeitabweichung über `maxClockSkew` oder nicht bestimmbar | alle Bindungen | `CLOCK_SKEW_EXCEEDED` | selbsttätig |
| Erneute Freigabe oder Übernahme, Grants noch nicht geprüft | diese Bindung | `BINDING_REVALIDATION` | mit der Prüfung (Schritt 6) |
| Merkmal mit Reichweite `TARGET` weicht ab | Bindungen der Zielinstanz | `TARGET_ENVIRONMENT_CHANGED` | Bestätigung |
| Merkmal mit Reichweite `INSTANCE` weicht ab | Bindungen der Adapterinstanz | `TARGET_ENVIRONMENT_CHANGED` | Bestätigung |
| Instanz gesperrt oder Zugangsdaten geändert | Bindungen der Adapterinstanz | `ADAPTER_INSTANCE_CHANGED` | Bestätigung |
| Artefakt des Adapters geändert bei gleicher Version | Bindungen dieses Adapters | `ADAPTER_ARTIFACT_CHANGED` | Bestätigung |
| Restore angegeben | alle Bindungen | `RESTORE_UNVERIFIED` | mit dem Abgleich („Restore“) |
| Nachweis abgelaufen, zu alt oder nicht mehr passend | betroffene Bindung | `CAPABILITY_NOT_EVIDENCED` | Bestätigung |
| Ablösung begonnen (LH-FA-18.b) | abzulösende Bindung | `BINDING_RETIRING` | Stilllegung oder Bestätigung des Abbruchs |

**Ausfall der Zielinstanz:** Er steht fest, wenn eine Umgebungsabfrage die Ursache `TARGET` meldet. Bei `UNKNOWN` liest
PAM sofort über alle anderen Adapterinstanzen dieser Zielinstanz; liefert keine Instanz `READ`, gilt der Ausfall
ebenfalls als festgestellt.

**Entstehen und Ende:** Eine Freigabesperre steht allein an der Bindung. Ein Befund an Ziel- oder Adapterinstanz trägt
sie in jede dann betroffene Bindung ein; danach endet sie in jeder Bindung unabhängig von den anderen. Beim Start setzt
PAM `TARGET_ENVIRONMENT_STALE` für jede `ACTIVE` Bindung vor jeder anderen Arbeit. Bereits bestehende Sperren behalten
Code und Ende.

- **Selbsttätig** endet eine Sperre, wenn ihr Befund nicht mehr besteht, eine neue Lesung gelingt und der freigegebenen
  Umgebung entspricht und alle Nachweise zählen. Weicht die Lesung ab, tritt `TARGET_ENVIRONMENT_CHANGED` hinzu.
- **Mit Bestätigung** endet sie über einen Freigabeantrag der Art `CONFIRMATION`, der sie nennt, nach einer erneut
  bestandenen Eignungsprüfung. `approvedEnvironment`, `approvedSecretRevision`, `approvedAccessId`,
  `approvedArtifactDigest` und `approvedEvidence` nehmen die Werte des Antrags an; `approvedConfigDigest` ändert die
  Bestätigung nicht; ihn setzen allein die Freigabe und die Übernahme nach „Geänderte Konfiguration“. Nach einem Wechsel
  der Zugangsdaten umfasst die Bestätigung, dass das neue Konto mindestens die Rechte hat, unter denen die Nachweise
  entstanden sind, auch die Leserechte; die neue `accessId` erfüllt die Bedingungen aus `SPEC-005`, sonst gilt
  `PAM_INSTANCE_MISMATCH`. Nach einer Änderung des Artefakts umfasst sie, dass die Nachweise auch für das neue Artefakt
  gelten.

**Neue Nachweise** zählen erst, wenn ein Freigabeantrag sie nennt und freigegeben ist. Dafür genügt ein Antrag der Art
`CONFIRMATION` ohne Sperrgrund. Vor dem Ablauf eines Nachweises gestellt und freigegeben, verhindert er die Sperre
`CAPABILITY_NOT_EVIDENCED`.

Mehrere Sperrgründe bestehen nebeneinander, jeder endet für sich. Vor dem Ende des letzten prüft PAM jeden Grant der
Bindung erneut (Schritt 7, ohne die Bedingung zur Freigabesperre) und zeichnet den Sollzustand aus den dann gültigen
Freigaben auf, soweit er sich ändert.

**Wirkung einer Freigabesperre:**

- **Neue Zugriffe:** PAM erteilt für die Bindung keine neue Freigabe, beginnt keine erweiternde Operation des Wegs `PAM`
  und gibt keinen noch unvollständigen Grant als bereit aus. Bestehende Zugriffe werden nach ihrer Entzugsvorgabe
  behandelt (LH-FA-10).
- **Offene Aufträge der BLF:** PAM hält die Erweiterungen der Bindung über `holdExtensions` an, mit dem Code der Sperre
  als Ursache. Erweiternde Aufträge warten dann in `HELD`; einschränkende und neutrale laufen weiter
  (`open-iam:SPEC-677` Nr. 6). Die BLF-Bindung bleibt `ACTIVE`. `ReleaseCheck` meldet wegen einer Freigabesperre nie
  `WITHDRAWN`, denn das beendete auch den einschränkenden Auftrag derselben Sollversion.
- **Ende:** PAM entfernt eine Ursache über `releaseExtensions` erst, wenn die Sperre in PAM beendet ist; für die letzte
  steht der neu geprüfte Sollzustand dann schon fest. Beim Start gleicht PAM die Ursachen mit `holds` ab: Fehlende setzt
  es sofort, überzählige entfernt es auf demselben Weg.
- **Verengung, die die BLF erweiternd nennt,** etwa ein früherer Ablauf: Sie wartet mit. PAM führt den Unterschied als
  verbleibende Exposition und eskaliert ihn. Endet die Freigabe selbst, entzieht PAM den Zugang ganz.
- **Entzüge:** PAM zeichnet sie weiter auf. Die BLF führt sie nur aus, wenn die Operation für Connector-Version,
  Zielproduktversion und Konfiguration belegt ist; sonst endet der Auftrag mit `CAPABILITY_MISSING` in `QUARANTINED`
  (`open-iam:SPEC-677` Nr. 2 e)). Für den Weg `PAM` gilt dieselbe Voraussetzung. Ein nicht ausführbarer Entzug ist
  verbleibende Exposition und wird eskaliert.
- **Entzüge nach einem Wechsel der Zugangsdaten** laufen weiter. Sieht das neue Konto einen Zugang nicht, den das alte
  sah, gilt der Entzug dadurch nicht als erfüllt (`open-iam:SPEC-677` Nr. 4).
- **Grenze:** Die Sperre in PAM und das Anhalten in der BLF sind zwei Transaktionen. PAM wiederholt `holdExtensions`,
  bis es gelingt; dazwischen und durch einen schon freigegebenen Aufruf kann eine genehmigte Erweiterung noch wirken.
  Bleibt das Anhalten aus, endet das Fenster spätestens mit `confirmationMaxAge`. Einen so entstandenen Zugang behandelt
  PAM wie jeden bestehenden.

**Wiederaufnahme von Entzügen:** Steht ein einschränkender Auftrag in `QUARANTINED`, gleich aus welchem Grund, nimmt PAM
ihn unter seiner technischen Identität über `RESUME` wieder auf: sobald die Ursache behoben ist, nach jeder erneuten
Freigabe und sonst nach jeder gelungenen Lesung der Zielumgebung, höchstens einmal je `maxEnvironmentAge`. Andere
Freigabesperren hindern das nicht. Ist die Sollversion überholt, zeichnet PAM den Entzug neu auf. Bis zur Verifikation
bleibt er verbleibende Exposition und wird eskaliert. Schreibsperren und unbekannte Ausgänge bleiben unberührt. Über
andere Aufträge in `QUARANTINED` entscheidet eine berechtigte Person.

**Letzter Bedarf:** Entfällt der letzte Bedarf einer Ressource, gelten ihre bestätigten Inhalte in der BLF weiter als
verlangt (`open-iam:SPEC-677` Nr. 7 a)). PAM lässt den Zugang deshalb nie allein durch diesen Wegfall enden:

- **Anwesenheit gibt keinen Zugang** (`presenceGrants = false`): PAM führt je Ressource einen eigenen **Grundbedarf**,
  der nur ihre Anwesenheit verlangt. Endet der letzte Grant, enthält der Sollzustand weder Mitglieder noch Werte, die
  Zugang geben, und die BLF entzieht sie. Die Klasse trägt `onLastDemand = RETAIN`. Für Begrenzungsfelder nennt der
  Grundbedarf den letzten Wert, aber nur, solange kein Grant die Ressource nutzt.
- **Anwesenheit gibt Zugang** (`presenceGrants = true`): Einen Grundbedarf gibt es nicht. Die Klasse trägt `onLastDemand
  = REMOVE` mit freigegebenem `DELETE` oder `DISABLE` mit freigegebenem `DISABLE`, sonst gibt PAM die Bindung nicht frei
  (`CAPABILITY_NOT_DECLARED`). Wer die Bindung freigibt, autorisiert damit diese Behandlung. Bei `REMOVE` erteilt PAM
  die Löschvorgabe je Ressource über `releaseRemoval`, sobald sie bereitgestellt ist; fehlt sie beim Ende des letzten
  Grants, erteilt PAM sie, bevor der Bedarf entfällt.

Ein Zugang gilt erst als entzogen, wenn sein Fehlen oder die Deaktivierung der Ressource im Ziel nachgelesen ist. Eine
verwaiste Ressource ohne diesen Beleg ist verbleibende Exposition.

**Restore:** Der Betreiber gibt jeden Restore bei der Initialisierung an (`RestoreNotice`, `open-iam:SPEC-428`). Die BLF
hält dann erweiternde Aufträge zurück; einschränkende laufen (`open-iam:SPEC-680`). PAM setzt `RESTORE_UNVERIFIED` an
jeder Bindung und beginnt auf dem Weg `PAM` nichts außer Entzügen.

1. **Zuerst die Adapter.** Der Betreiber übergibt mit der Angabe des Restores den Stand der Adapterfreigaben und
   Adaptersperren. Eine berechtigte Person hat ihn gegen Nachweise außerhalb des Restore-Bereichs abgeglichen, eine
   andere hat ihn bestätigt; die Übergabe nennt beide. PAM bindet allein Adapter ein, die danach freigegeben und nicht
   gesperrt sind, und trägt fehlende Rücknahmen und Sperren nach. Für jeden anderen gilt `PORT_NOT_CONFIGURED`; seine
   Entzüge sind bis zum Nachtrag verbleibende Exposition. Ein Nachtrag verlangt ebenso zwei Personen und einen neuen
   Start. Dieser gibt keinen neuen Restore an; der laufende Abgleich und schon beendete Sperren bleiben bestehen.
2. PAM legt berechtigten Personen Bindungen samt Sperren, Sperren der Adapterinstanzen, Grants, Übergaben,
   Credential-Generationen und Sitzungen des wiederhergestellten Stands vor. Sie gleichen sie gegen Nachweise außerhalb
   des Restore-Bereichs ab (LH-FA-17). Der Istzustand des Ziels genügt nicht.
3. Eine verlorene Sperre wird wieder gesetzt; eine Bindung, deren eigener Stand oder der ihrer Adapterinstanz nicht
   belegt ist, behält `RESTORE_UNVERIFIED`, bis eine andere Person einen nachgereichten Beleg bestätigt. Jeder offene
   Freigabeantrag des wiederhergestellten Stands ist hinfällig. Ein Grant ohne solchen Nachweis endet; sein Zugang wird
   entzogen. Eine Übergabe ohne Nachweis gilt als verbraucht. Ein anderer Vorgang ohne Nachweis bleibt gesperrt.
4. Ist alles entschieden, gibt eine andere Person frei. PAM beendet `RESTORE_UNVERIFIED` an den belegten Bindungen nach
   Prüfung jedes Grants (Schritt 7), und die Person gibt die Restore-Sperre der BLF mit `RESTORE_RELEASE` frei. Vorher
   lehnt `ProvisioningAuthority` das ab.

**Grenze:** Einen Restore, den der Betreiber nicht angibt, erkennt PAM nicht zuverlässig; widerrufene Zugänge können
dann wieder entstehen. Form und Ablage der äußeren Nachweise sind noch nicht festgelegt.

**Abweichungen:** Ein Auftrag der BLF führt nur aus, was PAM geändert hat; er stellt nichts Fehlendes wieder her und
entfernt nichts Zusätzliches (`open-iam:SPEC-677` Nr. 7). Entzüge laufen deshalb auch bei einer Abweichung weiter,
Erweiterungen ebenso, solange die Ressource besteht. Fehlt sie, endet eine Erweiterung ohne Schreibaufruf in
`QUARANTINED` mit `DRIFT_DETECTED` und wartet auf die Entscheidung; ein Entzug gilt dann als erfüllt, weil das Fehlen
nachgelesen ist. PAM meldet jede Abweichung und führt sie als `DriftRecord` (`SPEC-030`). Zusätzliche Mitglieder und
Werte und solche mit unbekannter Richtung sind unbekannte Exposition; PAM eskaliert sie, bis sie beseitigt sind. Ein
Grant, dessen Zugang fehlt, gilt nicht als bereit. An einer fehlenden oder deaktivierten Ressource fehlt der Zugang
jedes Grants. `DriftHandler` antwortet in dieser Reihenfolge:

| Lage | Antwort |
|---|---|
| Ein Begrenzungsfeld weicht ab, für das kein Wert verlangt ist | `REPORT_ONLY` |
| Entscheidung `RESET_VALUE` oder `RECREATE` liegt vor und ist noch nicht verwendet | `RESTORE` |
| Ein Begrenzungsfeld zeigt Zusätzliches oder eine unbekannte Richtung | `REPORT_ONLY` |
| Zusätzliches oder unbekannte Richtung, und die Bindung erlaubt es mit `removeSurplus` oder die Entscheidung `REMOVE_SURPLUS` liegt vor | `RESTRICT` |
| Sonst | `REPORT_ONLY` |

`RESTRICT` entfernt Überzähliges, auch einen nicht verlangten Wert; einen verlangten Wert setzt es nur, wenn das
verengt. Beide Antworten können eine von Hand gesetzte Begrenzung aufheben. Ohne verlangten Wert bereinigt der Betreiber
sie deshalb im Ziel, oder ein Grant verlangt den Wert; mit verlangtem Wert ist `RESET_VALUE` nötig. `removeSurplus` wird
mit der Bindung freigegeben; ohne Angabe gilt `false`. Sonst entscheidet eine berechtigte Person (LH-FA-14):

- **`REMOVE_SURPLUS`:** Zusätzliches wird entfernt.
- **`END_MISSING`:** Jeder Grant, dessen schon bestätigter Zugang fehlt, endet; welche das sind, hält die Person in
  `affectedGrants` fest; PAM zeichnet den Sollzustand aus den verbleibenden Freigaben auf. Ein neuer Zugang verlangt
  einen neuen Antrag.
- **`RESET_VALUE`:** Ein abweichender Wert wird auf den Wert gesetzt, den die gültigen Freigaben tragen. Zulässig nur,
  wenn sonst nichts fehlt und die Ressource besteht und aktiv ist, weil `RESTORE` alles Fehlende wiederherstellt.
  Zusätzliches entfernt `RESTORE` mit; PAM weist die Person darauf hin, und die Entscheidung umfasst es.
- **`RECREATE`:** Eine fehlende oder deaktivierte Ressource entsteht wieder oder wird aktiviert. Zulässig nur, wenn ein
  gültiger Grant sie verlangt und kein gültiger Grant an ihr einen fehlenden, schon bestätigten Zugang hat; vorher ist
  also `END_MISSING` nötig. Zusätzliches an einer deaktivierten Ressource ist vorher zu entfernen.

`Drift` nennt bei Feldern nur Namen und Richtung. Die Person stellt deshalb den Zustand im Ziel fest und hält ihn mit
Zeitpunkt im Eintrag fest. PAM verwendet die Entscheidung nur, solange diese Feststellung nicht älter als
`maxEnvironmentAge` ist.

Eine Entscheidung gilt nur für eine Abweichung, die nichts nennt, was der Person nicht vorlag; sonst ersetzt ein neuer
Eintrag ohne Entscheidung den bisherigen. PAM prüft ihre Voraussetzungen beim Antworten erneut und verwendet
`RESET_VALUE` und `RECREATE` je einmal. Unmittelbar nach jeder Entscheidung beginnt PAM einen Bestandslauf; er legt die
Abweichung erneut vor, und PAM antwortet nach der Entscheidung. Der Eintrag endet, wenn die BLF für die Ressource nach
einem späteren Lesen `inSync` meldet.

Kein Zugang entsteht von selbst wieder. **Grenze:** Zeigt ein Begrenzungsfeld Zusätzliches oder eine unbekannte
Richtung, entfernt PAM auch anderes Zusätzliches derselben Ressource nicht von selbst, etwa ein fremdes Mitglied;
`RESET_VALUE` höbe zugleich die Begrenzung auf. Soll sie bleiben, bereinigt der Betreiber das Übrige im Ziel. PAM
bemerkt eine Änderung im Ziel erst mit dem nächsten Auftrag oder Bestandslauf. Ändert sich ein Feldwert zwischen
Feststellung und Antwort erneut, bemerkt PAM das nicht.

**Geänderte Konfiguration:** Jede Bindung nutzt die Fassung der Konfiguration, die für sie freigegeben ist (`SPEC-005`).
Eine neue Fassung der Adapterinstanz ist für sie ein Entwurf ohne Wirkung: Nachweise zählen weiter, und Entzüge laufen
mit der freigegebenen Fassung. Soll die Änderung einen laufenden Betrieb sofort anhalten, sperrt eine berechtigte Person
zusätzlich die Adapterinstanz. Die Übernahme geschieht je Bindung:

1. Die neue Fassung ändert keine Einstellung mit `IDENTIFYING`, sonst ist eine Ablösung nötig (LH-FA-18.b). Für sie
   liegen Nachweise vor, und die Eignungsprüfung (Schritt 5) ist mit ihr bestanden.
2. Ein Freigabeantrag der Art `CONFIGURATION` nennt die Fassung und ihre Nachweise und wird freigegeben.
3. Eine Transaktion setzt `BINDING_REVALIDATION`, `approvedConfigDigest`, `approvedEnvironment` und `approvedEvidence`
   mit den Werten des Antrags; danach prüft PAM jeden Grant wie nach einer erneuten Freigabe (Schritt 6).

Ein Vorgang des Wegs `PAM`, der schon begonnen hat, endet mit der Fassung, unter der er begann. Für ihn und die Entzüge,
die zu ihm gehören, etwa die Entwertung eines alten Credentials, zählen die Nachweise dieser Fassung weiter. Andere
Sperrgründe der Bindung bestehen nach der Übernahme fort. Eine geänderte Zeitgrenze gilt nur für neue Aufrufe und
verkürzt keine bestehende Sperre. Für Bindungen mit BLF-Anteil gibt es keine Übernahme, solange die BLF den Stand der
Konfiguration nicht an die Freigabe bindet (§6); auch eine erneute Freigabe behält dort die freigegebene Fassung. Ohne
BLF-Anteil legt eine erneute Freigabe (Schritt 6) die Fassung fest, die dabei geprüft wurde; für sie gelten die
Bedingungen aus 1 und 2.

**Sperre des Adaptercodes:** Unterbindet eine berechtigte Person jeden Aufruf über einen Adapter, etwa bei Verdacht
gegen seinen Code, legt PAM eine Adaptersperre an (`SPEC-024`). Ab dann ruft PAM den Adapter nicht mehr auf, auch nicht
seine Umgebungsabfrage, und gibt keine seiner Bindungen frei; beides ist `PAM_ADAPTER_BLOCKED`. Seine `ACTIVE` Bindungen
sperrt PAM, mit BLF-Anteil über `blockBinding`. Das hält auch Entzüge an; die betroffenen Zugriffe sind verbleibende
Exposition.

**Rückweg einer gesperrten Bindung,** gleich ob sie einzeln oder über ihren Adapter gesperrt wurde:

1. Eine berechtigte Person hält die Behebung mit Beleg in `blockReason` der Bindung fest. Bei einer Adaptersperre hält
   sie sie dort fest; PAM überträgt sie in `blockReason` jeder Bindung, die wegen dieser Adaptersperre gesperrt ist.
   Damit endet die Adaptersperre; die Bindungen bleiben gesperrt.
2. Die Bindung wird erneut vorgelegt (Schritt 4) und geprüft (Schritt 5). Den Revisionsstand liest PAM über `binding`.
3. Freigegeben wird über einen Freigabeantrag (Schritt 6), der die Behebung nennt. `ProvisioningAuthority` erlaubt dabei
   `BINDING_REOPEN` nur, wenn die Behebung in `blockReason` festgehalten ist und die freigebende Person die gesonderte
   Berechtigung dafür hat.

**Grenze:** Die Isolation zwischen Instanzen ist logisch; Adaptercode läuft im Prozess des Consumers. Überschneidungen
zwischen einer Bindung ohne BLF-Anteil und Bindungen anderer Fachdomänen erkennt weder PAM noch die BLF; die Abgrenzung
ist dort Pflicht des Betreibers. Die spezialisierten Verträge des Wegs `PAM` sind noch nicht festgelegt; bis dahin ist
keine Bindung freigebbar, die eine solche Fähigkeit verlangt. Für Bindungen mit BLF-Anteil gelten die offenen Punkte in
§6.

### LH-FA-18.b — Aktualisierung und Ablösung eines Adapters

**Aktualisierung** ist der Wechsel auf eine neue oder frühere Version desselben Adapters mit unveränderten
Ressourcenklassen. **Ablösung** ist der Wechsel auf einen Adapter mit anderer Adapterkennung oder auf eine Version, die
andere Ressourcenklassen verlangt. Ein anderer Endpunkt, ein anderer Verwaltungsbereich oder ein anderer Wert einer
Einstellung mit `IDENTIFYING` (`SPEC-001`) verlangt ebenfalls eine Ablösung; der Austausch der Komposition entfällt
dabei.

**Aktualisierung.** Eingabe ist eine Komposition mit geänderter `connectorVersion`. **Schritte:**

1. **Austausch.** Vorher vergleicht der Betreiber `configurationKeys` beider Versionen. Verlangt die neue einen anderen
   oder zusätzlichen Wert mit `IDENTIFYING`, ist es eine Ablösung. Verlangt sie andere Einstellungen mit `TECHNICAL`,
   ist die Aktualisierung für Bindungen mit BLF-Anteil ausgeschlossen, solange §6 den Stand der Konfiguration als offen
   führt. Sonst beendet der Betreiber alle Prozesse der Installation und startet sie mit der neuen Komposition
   (`open-iam:SPEC-675` Nr. 3 c)). Eine Komposition enthält je Adapterkennung eine Version; damit stellt der Austausch
   alle Adapterinstanzen gemeinsam um. Eine Komposition, die nur einen Teil der Adapterinstanzen umstellt, enthält zwei
   Versionen und wird mit `PAM_ADAPTER_DUPLICATE` abgewiesen; der Betreiber setzt den Betrieb mit der bisherigen fort.
2. **Versionssperre.** Die BLF sperrt jede `ACTIVE` Bindung mit abweichender freigegebener Version mit
   `CONNECTOR_VERSION_CHANGED`. Bindungen ohne BLF-Anteil sperrt PAM bei der Initialisierung mit demselben Code.
   Bindungen anderer Adapter bleiben `ACTIVE`.
3. **Bestandsaufnahme.** PAM stellt je gesperrter Bindung offene Aufträge, Schreibsperren und unbekannte Ausgänge der
   BLF über `bindingResources` sowie eigene offene Credential- und Sitzungsvorgänge zusammen und legt sie den Personen
   aus Schritt 4 vor. Dabei wird nichts aufgehoben und nicht ins Ziel geschrieben.
4. **Erneute Vorlage und Freigabe** derselben `bindingId` nach LH-FA-18.a, Schritte 4 bis 6, mit unverändertem Ziel,
   Bereich, Klassen und `coordinationRef` und dem über `binding` gelesenen Revisionsstand. Nachweise der vorigen Version
   zählen nicht. Weil sich die Durchsetzung geändert haben kann, gilt „Nach erneuter Freigabe“ aus LH-FA-18.a, Schritt
   6.
5. **Fortsetzung.** Für Aufträge der BLF gelten Vorab-Abgleich, `RESUME` und die Klärung unbekannter Ausgänge nach
   `open-iam:SPEC-677` Nr. 3 und 5. Ein offener Vorgang des Wegs `PAM`, etwa eine Rotation, wird nur fortgesetzt, wenn
   seine Zuordnung und die Nachweise beider Versionen die Fortsetzung gemeinsam tragen; sonst bleibt er gesperrt.

**Entzüge während der Versionssperre:** Auch Entzüge schreiben bis zur erneuten Freigabe nicht. Die BLF meldet sie als
unerledigt, Schutzmaßnahmen zusätzlich mit `PROTECTIVE_MEASURE_BLOCKED`; PAM führt jeden davon betroffenen Zugriff als
verbleibende Exposition und eskaliert ihn (LH-FA-10).

**Ablösung.** Sie verlangt eine neue Bindung mit eigener `bindingId` und geschieht auf einem von zwei Wegen:

- **Nachfolge:** Die neue Bindung übernimmt Ressourcen, Bedarfe, offene Aufträge und Sperren in der BLF
  (`open-iam:SPEC-675` Nr. 7). Zulässig, wenn beide Bindungen einen BLF-Anteil haben, Endpunkt, `container` und
  `coordinationRef` gleich sind und kein Wert mit `IDENTIFYING` wechselt. Bestehende Zugriffe bleiben ohne
  Unterbrechung.
- **Neuaufbau:** In jedem anderen Fall, oder wenn der Betreiber ihn wählt. Alle Zugriffe der alten Bindung enden vorher.

Beide beginnen mit der Freigabesperre `BINDING_RETIRING` an der alten Bindung; neue Zugriffe entstehen dort nicht mehr.

**Austausch der Komposition:** Hat die neue Bindung eine andere Adapterkennung, sind beide Adapter zugleich eingebunden;
der Betreiber entfernt den alten, sobald keine Bindung ihn mehr braucht. Bei einer anderen Version desselben Adapters
ist nur eine einbindbar (Schritt 1 der Aktualisierung):

- **Neuaufbau:** Der Austausch folgt erst nach der Stilllegung der alten Bindung (Schritt 3). Bleibt ein Rest, der sich
  nicht klären lässt, kann eine berechtigte Person den Austausch ausdrücklich zulassen. Die alte Bindung trägt danach
  die Versionssperre, ihre Entzüge stehen, und der Rest bleibt eskalierte Exposition, bis sein Fehlen im Ziel
  nachgewiesen ist. Andere Bindungen dieses Adapters durchlaufen die Aktualisierung; brauchen sie ebenfalls andere
  Klassen, werden sie vor dem Austausch neu aufgebaut oder folgen ihm als Nachfolge.
- **Nachfolge:** Nachweise, Zuordnung der Klassen und der Zugangsdaten liegen vor dem Austausch bereit. Vorlage und
  Freigabe folgen unmittelbar danach. Dazwischen trägt die alte Bindung die Versionssperre, und auch Entzüge warten;
  dafür gilt „Entzüge während der Versionssperre“.

**Nachfolge. Schritte:**

1. **Vorgänge des Wegs `PAM` abschließen.** Offene Credential- und Sitzungsvorgänge der alten Bindung sind beendet und
   geklärt; sonst bleibt nur der Neuaufbau.
2. **Vorlegen** nach LH-FA-18.a, Schritt 4. `replaces` nennt die alte Bindung mit ihrem über `binding` gelesenen
   Revisionsstand und die Zuordnung der Klassen, Felder und Schlüssel. Wer freigibt, bekommt sie vollständig angezeigt.
   Die alte Bindung führt Entzüge bis zur Freigabe weiter aus, außer sie trägt nach einem Austausch die Versionssperre.
3. **Prüfen und freigeben** nach LH-FA-18.a, Schritte 5 und 6. Die BLF verlangt zusätzlich den bestandenen Fall
   `PTC-CT-08` für die Umsetzungen beider Bindungen und die Zuordnung der Zugangsdaten zur neuen. PAM setzt
   `BINDING_REVALIDATION` an der neuen Bindung vor `approveBinding`. Lehnt die BLF mit `BINDING_IN_USE` ab, ändert sich
   nichts; der Betreiber klärt die offenen Ressourcen oder wählt den Neuaufbau.
4. **Übergang.** Mit der Freigabe ist die alte Bindung `RETIRED`. PAM ordnet ihre Grants, Abweichungen und Expositionen
   in einer Transaktion der neuen zu; bis dahin übersetzt die BLF Bedarfe, die noch die alte nennen. Danach gilt „Nach
   erneuter Freigabe“ aus LH-FA-18.a, Schritt 6. Ursachen, die beim Anhalten der alten Bindung entstanden sind, gehen
   auf die neue über; PAM entfernt sie nach dieser Prüfung.

**Neuaufbau. Schritte:**

1. **Zugriffe beenden.** PAM entzieht alle Zugriffe der alten Bindung und verifiziert den Entzug. Offene Vorgänge und
   unbekannte Ausgänge werden geklärt. Fortbestehender Bedarf wird nach Schritt 4 über die neue Bindung neu geprüft und
   bereitgestellt.
2. **Rest ausweisen.** Was sich nicht entziehen oder klären lässt, geht nicht auf die neue Bindung über. PAM führt es an
   seinem Grant als verbleibende Exposition und eskaliert es, bis das Fehlen des Zugriffs im Ziel nachgewiesen ist. Das
   Ende des Grants ändert daran nichts.
3. **Alte Bindung stilllegen.** PAM lässt die Grundbedarfe der alten Bindung entfallen, sobald alle Entzüge verifiziert
   sind. Eine berechtigte Person legt sie still, mit BLF-Anteil über `retireBinding`; danach ist sie `RETIRED`. Solange
   ein Rest besteht, ist das `BINDING_IN_USE`. Die Bindung bleibt dann bestehen, damit der Entzug weiterläuft, und der
   Adapter bleibt in seiner Version eingebunden, außer der Austausch ist trotz Rest zugelassen.
4. **Neue Bindung freigeben** nach LH-FA-18.a. Eine stillgelegte Bindung zählt bei der Überschneidung nicht. Ist die
   alte noch nicht stillgelegt, ist ein überschneidender Bereich `BINDING_OVERLAP`, außer beide führen eine
   nachgewiesene Koordination mit derselben `coordinationRef`. Sie ist nach der ersten Vorlage unveränderlich, deshalb
   verlangt `SPEC-006` sie von Anfang an.
5. **Bestand.** Verbleibende Ressourcen der alten Bindung, etwa Konten ohne Rechte, sind für die neue fremd und bleiben
   unverändert. Eine Übernahme je Ressource verlangt die Freigabebindung nach `open-iam:SPEC-675` Nr. 5 c); PAM legt sie
   noch nicht fest und bietet bis dahin keine Übernahme an.

**Abbruch:** Vor der Freigabe legt eine berechtigte Person die vorgelegte neue Bindung still. `BINDING_RETIRING` endet
dann mit Bestätigung; bereits entzogene Zugriffe entstehen dadurch nicht wieder.

**Grenze:** Die Versionssperre vergleicht die Texte von `connectorId` und `connectorVersion`. Ein neu gebautes Artefakt
mit unveränderter Version fällt über den gemessenen Prüfwert auf (`PAM_ADAPTER_NOT_APPROVED`). Die offenen Punkte in §6
schränken beide Verfahren für Bindungen mit BLF-Anteil ein.

---

## 2. Datenstrukturen und Schemas

Regeln dieser Sektion: Jede Struktur trägt eine `SPEC-<NNN>` — eine Adresse,
keine Anforderung (Baseline-Regelwerk `grundlagen-source-precedence.md`
§ID-Schema als Klammer). Gezählt wird fortlaufend je Datei, nicht je Sektion
(Baseline-Regelwerk `grundlagen-source-precedence.md` §Vergabe).

Die Schemas nennen Felder und Typen in der Notation der BLF-Spezifikation, keine Serialisierung.

### SPEC-001 — PAM-Profil eines Adapters

Das Profil ist Selbstauskunft und begründet allein keine Freigabe.

```text
PamAdapterProfile {
  connectorId: Text, connectorVersion: Text, pamContractVersion: Text, pamCompatibility: Text,
  capabilities: List<CapabilityDecl>, resourceClasses: List<ResourceClass>, environmentKeys: List<EnvironmentKey>,
  configurationKeys: List<ConfigurationKey>
}
CapabilityDecl { capability: Capability, class: Text, operations: Set<Text>, restrictions: List<Restriction> }
Restriction { field: Text, rule: UNSUPPORTED | ALLOWED_VALUES | MAX_SIZE, values: List<TypedValue>, max: Int? }
EnvironmentKey { name: Text, reach: TARGET | INSTANCE }
ConfigurationKey { name: Text, effect: TECHNICAL | IDENTIFYING }
```

- `connectorId` ist die Adapterkennung in der Form `<Maven-Gruppe>:<Name>`. Die Gruppe bindet sie an die Herkunft; der
  Name bleibt über alle Versionen gleich, auch bei geändertem Artefaktnamen.
- `connectorVersion` ist eine vollständige SemVer-2.0-Version. Liefert der Adapter einen Connector, sind beide Angaben
  textgleich mit denen seines `ConnectorDescriptor`.
- `pamContractVersion` hat die Form `Major.Minor`, `pamCompatibility` ist ein Versionsbereich, etwa `>=1.2.0 <2.0.0`.
- `resourceClasses` schlägt die Klassen nach `open-iam:SPEC-675` Nr. 1 vor; verbindlich werden sie mit der Freigabe der
  Bindung. Ohne Connector ist die Liste leer.
- `environmentKeys` nennt die Merkmale der Zielumgebung, die ein Nachweis binden muss: Produktversion, Edition und jede
  Einstellung, von der eine deklarierte Fähigkeit abhängt, etwa die Pflicht zur Aufzeichnung. `reach` sagt, ob ein
  Merkmal für die ganze Zielinstanz gilt oder nur für den Bereich einer Adapterinstanz, etwa einen Realm. Ohne Angabe
  gilt `TARGET`.
- `configurationKeys` nennt jede Einstellung, die der Adapter liest; PAM weist jede andere ab. `TECHNICAL` ist eine
  Einstellung, die nur die Arbeitsweise betrifft, etwa Zeitgrenze oder Seitengröße. `IDENTIFYING` ist eine, von der
  abhängt, welches Objekt oder Recht im Ziel gemeint ist, etwa die Schreibweise von Namen. Ohne Angabe gilt
  `IDENTIFYING`.
- `restrictions` schließt Formen aus, die der Adapter nicht unterstützt: `UNSUPPORTED` das Setzen des Felds,
  `ALLOWED_VALUES` jeden anderen Wert, `MAX_SIZE` eine größere Zahl von Werten oder Mitgliedern. PAM weist eine Vorgabe
  ab, die dagegen verstößt, und schwächt sie nicht ab. Eine Einschränkung, die sich so nicht ausdrücken lässt, darf der
  Adapter nicht als unterstützt deklarieren: Er lässt die betroffene Operation im Profil weg.

### SPEC-002 — Umgebungsabfrage

Liefert der Adapter. Sie liest allein und schreibt nie ins Ziel.

```text
PamEnvironmentProbe { environment(instance: InstanceView, probeSecrets: SecretRef): EnvironmentResult }
EnvironmentResult = READ { values: Map<Text, Text> }
                  | UNREADABLE { cause: TARGET | INSTANCE | UNKNOWN, code: ErrorCode }
```

`READ.values` enthält genau die Schlüssel aus `environmentKeys`; fehlt einer oder kommt einer hinzu, gilt das Ergebnis
als `UNREADABLE` mit `UNKNOWN`. Werte sind keine Secrets. `cause` ist:

- `TARGET`, wenn das Ziel sich selbst als nicht betriebsbereit meldet;
- `INSTANCE`, wenn das Ziel antwortet, aber Zugangsdaten, Rechte oder Konfiguration der Adapterinstanz abweist;
- `UNKNOWN` in jedem anderen Fall, auch bei Zeitüberschreitung, fehlender Verbindung und Fehlern im Adapter.

### SPEC-003 — Fähigkeiten

Der Weg `BLF` führt einen dauerhaften Sollzustand über die BLF-Provisionierung. Der Weg `PAM` nutzt einen
spezialisierten Vertrag ohne automatische Wiederholung (LH-FA-12).

| Fähigkeit | Bedeutung | Weg |
|---|---|---|
| `IDENTITY_MANAGEMENT` | Identitäten im Ziel verwalten | `BLF` |
| `RESOURCE_MANAGEMENT` | Privilegierte Ressourcen im Ziel verwalten | `BLF` |
| `ACCOUNT_MANAGEMENT` | Konten verwalten | `BLF` |
| `ROLE_MANAGEMENT` | Rollen und Rollenzuordnungen verwalten | `BLF` |
| `GRANT_MANAGEMENT` | Befristete Berechtigungen im Ziel verwalten | `BLF` |
| `RECONCILIATION` | Bestand vollständig lesen und abgleichen | `BLF` |
| `ABSOLUTE_EXPIRY` | Ziel setzt den Ablauf ohne Mitwirkung des Frameworks durch | Eigenschaft |
| `OPERATION_RESTRICTION` | Ziel begrenzt zulässige Operationen | Eigenschaft |
| `MFA_ENFORCEMENT` | Ziel erzwingt MFA | Eigenschaft |
| `NO_CREDENTIAL_DISCLOSURE` | Zugang ohne Offenlegung des Credentials | Eigenschaft |
| `SESSION_RECORDING` | Ziel erzwingt Aufzeichnung | Eigenschaft |
| `EXCLUSIVE_SESSION_PATH` | Zugang allein über die vermittelte Sitzung (LH-FA-08) | Eigenschaft |
| `CREDENTIAL_RELEASE` | Vorhandenes Credential herausgeben oder vermitteln (LH-FA-06) | `PAM` |
| `DYNAMIC_CREDENTIAL` | Kurzlebiges Credential ausgeben | `PAM` |
| `CREDENTIAL_ROTATION` | Credential-Generation wechseln | `PAM` |
| `CREDENTIAL_REVOCATION` | Credential oder Lease widerrufen | `PAM` |
| `SESSION_AUTHORIZATION` | Neue Sitzung autorisieren | `PAM` |
| `SESSION_OBSERVATION` | Sitzungen und ihren Status beobachten | `PAM` |
| `SESSION_TERMINATION` | Laufende Sitzung beenden | `PAM` |

Eine **Eigenschaft** hat keinen eigenen Aufruf. Sie wird für die Klasse und die Operationen nachgewiesen, deren Wirkung
sie begrenzt. Eine verlangte Fähigkeit, die im Profil für Klasse und Operation fehlt, ist `CAPABILITY_NOT_DECLARED`; ist
sie deklariert, aber ohne zählenden Nachweis, ist sie `CAPABILITY_NOT_EVIDENCED`. Keine Fähigkeit ersetzt eine andere.

### SPEC-004 — Adapterfreigabe

```text
AdapterApproval {
  connectorId: Text, connectorVersion: Text, origin: Text, artifactDigest: Text, approvedBy: PrincipalRef, at: Instant,
  withdrawnAt: Instant?
}
```

- `origin` nennt die Bezugsquelle des Artefakts, `artifactDigest` seinen SHA-256.
- PAM misst den Prüfwert beim Start selbst an der Artefaktdatei, aus der die Klassen des Adapters geladen sind. Ist
  keine eigene Artefaktdatei bestimmbar, etwa in einem zusammengefassten Archiv, ist der Adapter
  `PAM_ADAPTER_NOT_APPROVED`. Die Bezugsquelle übergibt der Consumer aus seinem Build.
- Eine zurückgenommene Freigabe (`withdrawnAt`) zählt nicht.
- Die Freigabe belegt Vertrauen in den Code. Sie ersetzt weder den Lauf des Testkits noch einen Nachweis nach
  `SPEC-006`.

**Grenze:** Die Messung erkennt ein ausgetauschtes Adapterartefakt. Sie erfasst weder dessen Abhängigkeiten noch eine
Änderung nach dem Start oder an PAM selbst; den Schutz der Auslieferung verantwortet der Betreiber.

### SPEC-005 — Zielinstanz, Adapterinstanz und Zugangsdaten

```text
PamTargetSystem { targetSystemId: Text, endpoint: Text, environment: Map<Text, EnvironmentReading> }
AdapterInstance {
  tenantId: TenantId, adapterInstanceId: Text, connectorId: Text, targetSystemId: Text,
  configurations: Map<Text, Bytes>, currentDigest: Text, suspended: Boolean,
  environment: Map<Text, EnvironmentReading>
}
SecretAssignment {
  tenantId: TenantId, adapterInstanceId: Text, secrets: SecretRef, probeSecrets: SecretRef, revision: Long
}
EnvironmentReading { values: Map<Text, Text>, readAt: Instant }
InstanceView {
  tenantId: TenantId, adapterInstanceId: Text, endpoint: Text, configuration: Map<Text, TypedValue>
}
ConfigurationView { adapterInstanceId: Text, configDigest: Text, content: Bytes }
AdapterInstanceLookup { forBinding(tenantId: TenantId, bindingId: Text): ConfigurationView? }
```

- `endpoint` ist normalisiert wie in `open-iam:SPEC-675` Nr. 3 a). Zwei Zielinstanzen mit demselben oder einem bekannten
  gleichbedeutenden Endpunkt sind unzulässig.
- **Unveränderlich** nach dem Anlegen sind `endpoint` sowie Mandant, Adapter und Zielinstanz einer Adapterinstanz. Ein
  anderer Endpunkt ist eine andere Zielinstanz und verlangt eine neue Adapterinstanz und eine neue Bindung.
- `environment` hält die letzte Lesung: an der Zielinstanz je Adapterkennung die Merkmale der Reichweite `TARGET`, an
  der Adapterinstanz je Fassung der Konfiguration die der Reichweite `INSTANCE`.
- `configurations` hält jede Fassung der Konfiguration als unveränderliche Bytes: ein JSON-Objekt aus Namen und Werten
  in der kanonischen Form nach RFC 8785 in UTF-8. Ihr Prüfwert (`configDigest`) ist der SHA-256 über genau diese Bytes.
  Eine Änderung legt eine neue Fassung an; `currentDigest` nennt die neueste. Die Zuordnung der Zugangsdaten geht in den
  Prüfwert nicht ein.
- **Aufbewahrung:** Eine Fassung bleibt erhalten, solange sie die neueste ist oder eine nicht stillgelegte Bindung, ein
  offener Freigabeantrag, ein offener Vorgang, eine offene Schreibsperre oder eine aufbewahrte Sicherung sie nennt. Wie
  lange Sicherungen aufbewahrt werden, gibt der Betreiber an; ohne Angabe löscht PAM keine Fassung.
- **Prüfung im Adapter:** Der Connector berechnet den Prüfwert beim Laden aus `content` neu. Weicht er von
  `configDigest` ab, greift er nicht auf das Ziel zu.
- Eine Konfiguration enthält weder Secrets noch Zieladresse, Verwaltungsumfang, Klassen oder Operationen.
- Einstellungen mit `IDENTIFYING` liegen fest, sobald eine Bindung der Adapterinstanz freigegeben ist. Ein anderer Wert
  verlangt eine neue Adapterinstanz und eine Ablösung (LH-FA-18.b).
- **Zugangsdaten** ordnet allein der Betreiber zu. Wer eine Bindung oder Adapterinstanz vorlegt oder ändert, kann sie
  nicht wählen. Eine Referenz steht in keinem Audit-Ereignis, Fehler oder Telemetriesignal.
  - `SecretAssignment` gilt für die Umgebungsabfrage und den Weg `PAM`. `revision` steigt mit jedem Wechsel einer
    Referenz, nicht mit einem neuen Wert hinter derselben Referenz.
  - Für den BLF-Anteil übergibt der Betreiber je Bindung zusätzlich eine Zuordnung `DOMAIN_TARGET` (`open-iam:SPEC-357`
    Nr. 2 b)) mit der Fachdomäne `pam`, `adapterType` gleich der Adapterkennung und `endpoints` samt `endpoint` der
    Zielinstanz. PAM kennt davon nur die Zugangskennung `accessId` aus `binding`.
  - Alle Bindungen einer Adapterinstanz mit BLF-Anteil haben dieselbe `accessId`, Bindungen verschiedener
    Adapterinstanzen verschiedene; sonst gibt PAM weder frei noch bestätigt es (`PAM_INSTANCE_MISMATCH`).
  - PAM liest `accessId` mit jeder Umgebungsabfrage. Weicht `accessId` oder `revision` vom freigegebenen Stand ab, trägt
    die Bindung `ADAPTER_INSTANCE_CHANGED`; Nachweise zählen weiter. Fehlt die Zuordnung, trägt sie `BINDING_VIOLATION`,
    bis derselbe Zugang wieder zugeordnet ist, etwa nach einem Restore. Solange warten auch Entzüge; PAM führt sie als
    verbleibende Exposition und eskaliert sie.
  - **Grenze:** Wer in der BLF zugeordnet hat, erfährt PAM nicht. Ein Freigabeantrag weist eine neue oder geänderte
    Zuordnung deshalb als Unterschied mit unbekannter Person aus. Bis zur nächsten Lesung arbeitet die BLF schon mit dem
    neuen Zugang.
- `probeSecrets` bezeichnet rein lesende Zugangsdaten für die Umgebungsabfrage. PAM löst sie selbst auf; die BLF kennt
  sie nicht. Alle Bindungen einer Adapterinstanz teilen sich deren Zugangsdaten. Keine zwei Adapterinstanzen verwenden
  dieselbe `SecretRef`, auch nicht in der BLF, und `secrets` und `probeSecrets` sind verschieden.
- PAM übergibt jedem Adapter bei der Komposition ein eigenes `AdapterInstanceLookup`. Es antwortet allein für `ACTIVE`
  Bindungen dieses Adapters, liefert die für die Bindung freigegebene Fassung und nie eine `SecretRef`. Zieladresse und
  Verwaltungsumfang erhält der Connector allein aus der `TargetSession`; `InstanceView` übergibt PAM nur der
  Umgebungsabfrage und den Verträgen des Wegs `PAM`. Die Schreibzugangsdaten erhält der Connector allein über die
  `TargetSession` der BLF, also erst nach der Freigabe.

### SPEC-006 — Zielbindung und Nachweis

```text
PamBinding {
  tenantId: TenantId, bindingId: Text, adapterInstanceId: Text, scope: BindingScope, coordinationRef: Text,
  classes: List<ResourceClass>, removeSurplus: Boolean, required: Set<CapabilityUse>, blfBacked: Boolean,
  replaces: BindingSuccession?, state: PROPOSED | ACTIVE | BLOCKED | RETIRED, approvedVersion: Text?,
  approvedArtifactDigest: Text?,
  approvedEnvironment: Map<Text, Text>?, approvedConfigDigest: Text?, approvedSecretRevision: Long?,
  approvedAccessId: UUID?, evidence: List<Evidence>, approvedEvidence: Set<Text>,
  approvedRequestId: Text?, blockReason: BlockReason?, holds: Set<Hold>, version: Long
}
CapabilityUse { capability: Capability, class: Text, operation: Text }
NoAccessEffect {
  class: Text, element: PRESENCE | MEMBERS | FIELD, field: Text?,
  effect: ADDITION | REMOVAL | ORDER | LIMIT
}
Evidence {
  evidenceId: Text, subject: CapabilityUse | NoAccessEffect, connectorId: Text, connectorVersion: Text, targetSystemId: Text,
  targetEnvironment: Map<Text, Text>, configDigest: Text, scope: BindingScope, source: Text,
  submittedBy: PrincipalRef, issuedAt: Instant, validUntil: Instant
}
Hold { code: ErrorCode, since: Instant }
BlockReason {
  code: ErrorCode, since: Instant, blockedBy: PrincipalRef?, resolvedBy: PrincipalRef?, resolvedAt: Instant?,
  resolutionEvidence: Text?
}
```

- `BindingScope`, `ResourceClass` und `BindingSuccession` sind die der BLF (`open-iam:SPEC-675` Nr. 1 und 3). Bei
  `blfBacked = true` hat `bindingId` deren Form und ist je Mandant über alle Fachdomänen eindeutig.
- `coordinationRef` ist Pflicht und je Verwaltungsbereich eindeutig. Der Name allein weist keine Koordination nach.
- `removeSurplus` erlaubt PAM, Zusätzliches im verwalteten Umfang ohne Einzelentscheidung zu entfernen (LH-FA-18.a,
  „Abweichungen“).
- `replaces` nennt bei einer Nachfolge die abgelöste Bindung (LH-FA-18.b). `RETIRED` ist endgültig: Die Bindung bleibt
  lesbar, schreibt nicht und trägt keine Freigabesperre.
- Bei `blfBacked = true` ist der Zustand des BLF-`TargetBinding` maßgeblich. `state` und `approvedVersion` halten dann
  den Stand der letzten Antwort der BLF; weist die BLF eine Operation wegen der Bindung ab, gilt deren Befund.
- Eine Freigabesperre gilt, solange `holds` nicht leer ist.
- `blockReason` hält den Grund für `BLOCKED` samt Behebung; mit `resolvedAt` sind `resolvedBy` und `resolutionEvidence`
  Pflicht.
- `NoAccessEffect` weist je Klasse und Element nach, dass eine Änderung keinen Zugang herstellt oder erweitert:
  - `ADDITION`: Nur damit darf `presenceGrants`, `membersGrant` oder `grants` `false` sein.
  - `REMOVAL`: Nur damit darf `absenceGrants` `false`, `memberRemovalGrants` oder `removalGrants` `NEVER` sein. Außer
    für Begrenzungsfelder ist er Bedingung der Vorlage (LH-FA-18.a, Schritt 4).
  - `ORDER`: Nur damit darf `narrowToWide` Werte ordnen.
  - `LIMIT`: Die Werte des Felds geben selbst niemandem Zugang, sie beschränken ihn nur. Nur damit ist es ein
    Begrenzungsfeld.
- `approvedArtifactDigest` ist der Prüfwert des Artefakts (`SPEC-004`) bei der letzten Freigabe oder Bestätigung.
- `approvedRequestId` nennt den zuletzt freigegebenen Antrag (`SPEC-034`), `approvedEvidence` die Nachweise, die er
  nennt. Nach der ersten Freigabe ändern sich `required` und `removeSurplus` allein durch einen freigegebenen Antrag der
  Art `APPROVAL`; bis dahin stehen die neuen Werte nur in ihm.
- Ein Nachweis ist nach der Vorlage unveränderlich; eine Berichtigung ist ein neuer Nachweis mit eigener `evidenceId`.
- Ein Nachweis zählt nur, wenn alle Bedingungen gelten:
  - Er steht in `approvedEvidence`. Bei der Prüfung eines Freigabeantrags zählen stattdessen genau die Nachweise, die er
    nennt, vor dem Antrag die dafür ausgewählten; für einen begonnenen Vorgang zählen die, die beim Beginn freigegeben
    waren;
  - `connectorId` und `connectorVersion` sind textgleich mit dem eingebundenen Adapter;
  - `targetSystemId` und `scope` sind gleich denen der Adapterinstanz und der Bindung, `configDigest` ist gleich
    `approvedConfigDigest`, bei Freigabe oder Übernahme gleich der dabei geprüften Fassung und für einen begonnenen
    Vorgang gleich der, unter der er begann;
  - `targetEnvironment` ist gleich der eben gelesenen Umgebung beider Reichweiten;
  - `validUntil` liegt in der Zukunft, und seit `issuedAt` ist höchstens `maxEvidenceAge` vergangen. Übersteigt die
    Zeitabweichung `maxClockSkew` oder ist sie nicht bestimmbar, zählt kein Nachweis (LH-QA-05).
- Fehlen Betriebsgrenzen oder ist die Zeit unklar, entsteht allein `OPERATING_LIMITS_MISSING` oder
  `CLOCK_SKEW_EXCEEDED`, nicht `CAPABILITY_NOT_EVIDENCED`. Ein Nachweis, der nur deshalb nicht zählt, trägt weiter
  Entzüge.
- `source` nennt den Testlauf oder das Nachweisdokument. Ein Lauf gegen ein simuliertes Ziel ist kein Nachweis für eine
  produktive Bindung (LH-QA-08).

### SPEC-018 — Betriebsgrenzen

Legt der Betreiber je Komposition fest (LH-QA-10). Das Framework setzt keine Vorgabewerte ein.

```text
OperatingLimits {
  maxRevocationTime: Duration, maxEscalationTime: Duration, maxClockSkew: Duration, maxEvidenceAge: Duration,
  maxEnvironmentAge: Duration, loadProfile: LoadProfile
}
LoadProfile { bindings: Int, activeGrants: Int, operationsPerMinute: Int }
```

Jeder Wert ist positiv. Fehlt einer oder ist er nicht positiv, gibt PAM keine Bindung und keinen Grant frei; für
bestehende Bindungen gilt die Freigabesperre `OPERATING_LIMITS_MISSING`.

### SPEC-024 — Adaptersperre

```text
AdapterBlock {
  connectorId: Text, reason: Text, blockedBy: PrincipalRef, since: Instant,
  resolvedBy: PrincipalRef?, resolvedAt: Instant?, resolutionEvidence: Text?
}
```

Sie gilt für alle Versionen des Adapters, bis `resolvedAt` gesetzt ist. Dafür sind `resolvedBy` und `resolutionEvidence`
Pflicht.

### SPEC-030 — Abweichung

```text
DriftRecord {
  tenantId: TenantId, bindingId: Text, resourceId: UUID, drift: Drift, reportedAt: Instant,
  observation: Text?, observedAt: Instant?, affectedGrants: Set<Text>,
  decision: DriftChoice?, decidedBy: PrincipalRef?, decidedAt: Instant?, usedAt: Instant?, closedAt: Instant?
}
DriftChoice = REMOVE_SURPLUS | END_MISSING | RESET_VALUE | RECREATE
```

- `Drift` ist der Typ der BLF (`open-iam:SPEC-679` Nr. 1). Je Ressource ist höchstens ein Eintrag offen. Nach
  `REMOVE_SURPLUS` und `END_MISSING` ist eine weitere Entscheidung zulässig; das Audit hält jede.
- `observation` hält, was die Person im Ziel festgestellt hat, und ist mit `observedAt` Pflicht für jede Entscheidung.
  `affectedGrants` nennt bei `END_MISSING` die Grants, deren Zugang fehlt.
- Namen von Mitgliedern und `observation` zeigt PAM allein der Person, die entscheiden darf. Sie stehen in keinem
  Audit-Ereignis, Fehler, Log, Trace und Metrikwert.

### SPEC-034 — Freigabeantrag

```text
ApprovalRequest {
  tenantId: TenantId, requestId: Text, bindingId: Text, kind: APPROVAL | CONFIRMATION | CONFIGURATION,
  content: ApprovalContent, requestedBy: ActingPerson, requestedAt: Instant,
  state: OPEN | EXECUTING | APPROVED | REJECTED | WITHDRAWN | SUPERSEDED | STALE, decidedBy: ActingPerson?, decidedAt: Instant?
}
ActingPerson { principal: PrincipalRef, personId: Text, representedPersonId: Text? }
ApprovalContent {
  scope: BindingScope, coordinationRef: Text, classes: List<ResourceClass>, removeSurplus: Boolean,
  required: Set<CapabilityUse>, replaces: BindingSuccession?, blfVersion: Long?,
  adapterInstanceId: Text, targetSystemId: Text, endpoint: Text,
  connectorId: Text, connectorVersion: Text, artifactDigest: Text, origin: Text,
  configDigest: Text, secretRevision: Long, accessId: UUID?,
  environment: Map<Text, Text>, evidence: Set<Text>, resolutions: List<Resolution>, endsHolds: Set<ErrorCode>
}
Resolution {
  subject: BINDING | ADAPTER | INSTANCE, bindingId: Text, resolvedBy: PrincipalRef, resolvedAt: Instant, resolutionEvidence: Text?
}
```

- Welche Werte eine Freigabe übernimmt, bestimmt `kind`. Was die Art nicht übernimmt, bleibt beim nächsten Antrag als
  Unterschied sichtbar:

| Art | Übernimmt | Beendet |
|---|---|---|
| `APPROVAL` | den ganzen Inhalt; mit BLF-Anteil bleibt die freigegebene Fassung der Konfiguration | Sperrgründe in `endsHolds` außer `BINDING_RETIRING` |
| `CONFIRMATION` | Umgebung, Zugangsdaten, Artefakt und Nachweise | Sperrgründe in `endsHolds` |
| `CONFIGURATION` | Fassung der Konfiguration, Umgebung und Nachweise | keinen |

- `blfVersion` ist der Revisionsstand der BLF-Bindung nach dem Stellen, also nach einer dabei nötigen Vorlage
  (LH-FA-18.a, Schritt 6); ohne BLF-Anteil fehlt er. Allein `APPROVAL` legt in der BLF vor.
- `configDigest` ist bei `CONFIRMATION` gleich `approvedConfigDigest`, bei `APPROVAL` mit BLF-Anteil ebenso, sobald eine
  Fassung freigegeben ist. Die Nachweise des Antrags gehören zu dieser Fassung.
- `endsHolds` füllt PAM bei `APPROVAL` und `CONFIRMATION` mit allen bestehenden Sperrgründen, die mit Bestätigung enden.
  `BINDING_RETIRING` nennt es nur, wenn eine `CONFIRMATION` ausdrücklich den Abbruch der Ablösung bestätigen soll. Bei
  `CONFIGURATION` ist es leer. Tritt vor der Freigabe ein weiterer solcher Sperrgrund hinzu, ist der Antrag hinfällig.
- `resolutions` nennt jede Behebung einer Sperre der Bindung, des Adapters oder der Adapterinstanz seit der letzten
  Freigabe der Bindung, ohne eine solche jede bisherige. Bei einer Nachfolge nennt sie außerdem jede Behebung an der
  abgelösten Bindung, ihrem Adapter und ihrer Adapterinstanz seit deren letzter Freigabe; `bindingId` sagt, zu welcher
  der beiden sie gehört. Das Aufheben von `suspended` zählt dazu. PAM füllt die Liste selbst; eine neue Sperre macht den
  Antrag hinfällig.
- Ein Antrag enthält weder Secret noch `SecretRef`. Zugangsdaten nennt er allein über `secretRevision` und `accessId`;
  PAM zeigt, dass sie gewechselt haben, nicht die Referenz.
- Wer einen Unterschied eingebracht hat, entnimmt PAM dem Audit. Diese Angabe dient der Anzeige und entscheidet nicht,
  wer freigeben darf.
- `FOUR_EYES_VIOLATION` gilt, sobald `personId` oder `representedPersonId` der einen Seite mit einer der beiden Angaben
  der anderen übereinstimmt.
- Offen im Sinne dieser Spezifikation ist ein Antrag in `OPEN` oder `EXECUTING`. `requestId` hat die Form einer
  `commandId` nach `open-iam:SPEC-443` Nr. 1.
- Die antragstellende Person kann einen Antrag in `OPEN` zurückziehen. Ein durch einen neuen ersetzter ist `SUPERSEDED`.
  Nur `OPEN` ist freigebbar. `EXECUTING` gilt zwischen der Entscheidung und dem Ergebnis der BLF; lehnt sie schon den
  ersten Aufruf eindeutig ab, ist der Antrag wieder `OPEN` und verlangt eine neue Entscheidung. Jeder andere Zustand ist
  endgültig, außer dass ein verspätet wirkender Aufruf `STALE` zu `APPROVED` macht.

## 3. Defaults und Konstanten

Regeln dieser Sektion: Die ADR, die einen Wert festlegt, deklariert das
aufwärts in ihrem `Schärft:`-Feld — kein ADR-Rückzeiger hier
(Baseline-Regelwerk `grundlagen-referenz-richtung.md` §Referenz-Richtung (SDP)).
Die `SPEC-<NNN>` ist das, was ihr `Schärft:`-Feld **benennt**; ohne sie kann
eine ADR nur den ganzen Abschnitt nennen. Der Link zeigt weiter auf die
Sektion — Kennungen in Tabellenzellen haben keinen eigenen Anker, und kein
Sensor bemerkt, wenn eine umbenannt wird.

Noch keine Festlegungen.

## 4. Fehler-Codes und Logging-Felder

Regeln dieser Sektion: Der Fehler-Code ist ein Laufzeit-Symbol, die
`SPEC-<NNN>` benennt die *Festlegung* darüber — beide stehen nebeneinander,
sonst hätte eine ADR, die die Fehlerbehandlung schärft, kein Ziel
(Baseline-Regelwerk `grundlagen-source-precedence.md` §ID-Schema als Klammer).

Die Codes ergänzen die der BLF-Provisionierung (`open-iam:SPEC-681`). Jede Abweisung und jede Freigabesperre wird
auditiert, ohne Konfigurationswerte und Zugangsdaten.

| ID | Code | Bedingung | Aktion |
|---|---|---|---|
| `SPEC-007` | `PAM_ADAPTER_DUPLICATE` | Kennung mehrfach, außer nach LH-FA-18.a, Schritt 1 | Nicht betriebsbereit |
| `SPEC-008` | `PAM_ADAPTER_NOT_APPROVED` | Keine gültige Adapterfreigabe (`SPEC-004`) | Adapter nicht eingebunden |
| `SPEC-009` | `PAM_CONTRACT_INCOMPATIBLE` | Profil fehlt, ungültig oder unverträglich | Adapter nicht eingebunden |
| `SPEC-010` | `PAM_INSTANCE_MISMATCH` | Adapterinstanz fehlt, unbekannt, mandantenfremd oder Zugang passt nicht zu ihr (`SPEC-005`) | Keine Freigabe |
| `SPEC-011` | `CAPABILITY_NOT_DECLARED` | Verlangte Fähigkeit fehlt im Profil | Keine Freigabe |
| `SPEC-012` | `CAPABILITY_NOT_EVIDENCED` | Kein zählender Nachweis (`SPEC-006`) | Keine Freigabe; im Betrieb Freigabesperre |
| `SPEC-013` | `TARGET_ENVIRONMENT_CHANGED` | Umgebung weicht von der freigegebenen ab | Freigabesperre |
| `SPEC-014` | `TARGET_ENVIRONMENT_UNREADABLE` | Umgebung aus unbekannter Ursache nicht lesbar | Keine Freigabe, Sperre |
| `SPEC-015` | `TARGET_INSTANCE_UNAVAILABLE` | Zielinstanz ausgefallen | Keine Freigabe, Sperre |
| `SPEC-016` | `ADAPTER_INSTANCE_UNAVAILABLE` | Ziel weist die Adapterinstanz ab | Keine Freigabe, Sperre |
| `SPEC-019` | `ADAPTER_INSTANCE_CHANGED` | Instanz gesperrt oder Zugangsdaten geändert | Freigabesperre |
| `SPEC-020` | `TARGET_ENVIRONMENT_STALE` | Lesung fehlt seit dem Start oder ist zu alt | Freigabesperre |
| `SPEC-021` | `GRANT_CONDITION_NOT_ENFORCED` | Bindung belegt eine Bedingung des Grants nicht | Grant abgewiesen |
| `SPEC-022` | `CAPABILITY_RESTRICTED` | Vorgabe verletzt eine Einschränkung (`SPEC-001`) | Vorgabe abgewiesen |
| `SPEC-023` | `OPERATING_LIMITS_MISSING` | Betriebsgrenzen unvollständig (`SPEC-018`) | Keine Freigabe, Sperre |
| `SPEC-025` | `PAM_ADAPTER_BLOCKED` | Adaptersperre besteht (`SPEC-024`) | Kein Aufruf, keine Freigabe |
| `SPEC-026` | `BINDING_RETIRING` | Ablösung der Bindung begonnen | Freigabesperre |
| `SPEC-027` | `BINDING_REVALIDATION` | Erneute Freigabe oder Übernahme, Grants noch nicht geprüft | Freigabesperre |
| `SPEC-028` | `DRIFT_UNRESOLVED` | Abweichung ist gemeldet und nicht beseitigt (`SPEC-030`) | Meldung und Eskalation |
| `SPEC-029` | `CLOCK_SKEW_EXCEEDED` | Zeitabweichung zu groß oder nicht bestimmbar | Keine Freigabe, Sperre |
| `SPEC-031` | `REMOVAL_GRANTS_ACCESS` | Kein Nachweis, dass ein Entzug nichts öffnet (LH-FA-18.a, Schritt 4) | Keine Vorlage |
| `SPEC-032` | `ADAPTER_ARTIFACT_CHANGED` | Artefakt weicht bei gleicher Version vom freigegebenen ab | Freigabesperre |
| `SPEC-033` | `RESTORE_UNVERIFIED` | Abgleich nach einem Restore steht aus | Freigabesperre |
| `SPEC-035` | `APPROVAL_REQUEST_STALE` | Inhalt des Freigabeantrags stimmt nicht mehr (`SPEC-034`) | Keine Freigabe, neuer Antrag |

## 5. Metriken und Tracing-Felder

Regeln dieser Sektion: verbindliche OTel-Felder pro Span
(Baseline-Regelwerk `modul-15-observability.md`).

Noch keine Festlegungen.

## 6. Externe Verträge

| ID | System | Version | Vertrag |
|---|---|---|---|
| `SPEC-017` | `blf-provisioning-api`, `blf-api` | open-iam `1ef8d8a37` | `open-iam:SPEC-674` bis `open-iam:SPEC-682`, `open-iam:SPEC-357`, `open-iam:SPEC-428`, `open-iam:SPEC-443` |

Der Stand ist der open-iam-Commit, gegen den diese Spezifikation geschrieben ist; Nummern und Abschnitte der zitierten
Kennungen gelten für ihn. Ein neuerer Stand wird vor Übernahme gegen alle `open-iam:`-Zitate dieser Datei gehalten. Ohne
kompatibles veröffentlichtes Artefakt führt PAM keinen Sollzustand produktiv aus (LH-RB-02).

**Offen im externen Vertrag:** Zwei Festlegungen, die Bindungen mit BLF-Anteil brauchen, enthält der Vertrag an diesem
Stand nicht. Bindungen ohne BLF-Anteil sind nicht betroffen.

| Fehlt | Folge für PAM |
|---|---|
| Stand der Konfiguration als Teil der Freigabe | Keine Übernahme einer geänderten Konfiguration |
| Connector darf ein Vertragsmodul der eigenen Fachdomäne nutzen (`open-iam:SPEC-674` Nr. 1 a)) | Kein Zugriff auf seine Konfiguration, daher keine produktive Freigabe |

## 7. Festlegungen der Harness-Werkzeuge

Regeln dieser Sektion: was ein Gate, ein Prüfer, ein Hook prüft und wie er an
seinen Randformen entscheidet. Setzt das Werkzeug genau eine Anforderung durch,
steht die Festlegung als deren Verfeinerung in §1, nicht hier. Eine Randform, die nach `Accepted` der Gate-ADR
auftaucht, wird dort fortgeschrieben, wo die Festlegung des Werkzeugs steht; womit das Werkzeug selbst gedeckt ist,
steht nicht hier, sondern bei ihm (Baseline-Regelwerk
`grundlagen-referenz-richtung.md` §Spec-Straten).

Noch keine Festlegungen.

## 8. Historie

Regeln dieser Sektion: **kein ADR- und kein Slice-Verweis.** Die Decken-Regel
gilt für alle drei Spec-Straten, auch hier — welche ADR eine Festlegung
schärft, deklariert die ADR aufwärts in ihrem `Schärft:`-Feld
(Baseline-Regelwerk `modul-03-spec.md` §Ziel-Form: Spezifikation).

| Datum | Änderung |
|---|---|
| 2026-12-23 | Einbindung, Aktualisierung und Ablösung von Adaptern auf der BLF-Provisionierung |
