# Gesamtprüfung der Spezifikation von Open PAM auf Widersprüche

**Stand:** Zweig `main`, HEAD `870b128`. **Rolle:** Reviewer. **Datum:** 2026-12-25.
**Ergebnis:** 0 HIGH, 2 MEDIUM, 6 LOW, 2 INFO; 4 Fragen an den User.

Zeilenangaben ohne Datei meinen `spec/specification.md`.

## Findings

### F-1000 — MEDIUM — Ein fremdes Zusatzrecht: neue Grants gesperrt oder zulässig

- **Stelle A:** `SPEC-088`, Z. 5573-5575: „Bei `RELEASE` und `SESSION` nennt `conveys`, was das Konto, die Rolle oder
  die vermittelte Sitzung erlaubt. Weicht das Gelesene davon ab, gilt ‚Abweichungen‘ (LH-FA-18.a), und PAM gibt keinen
  neuen Grant mit ihr frei.“
- **Stelle B:** LH-FA-05.a, Z. 494-495: „Ohne diese Bedingung prüft PAM dasselbe …, lehnt wegen eines Mehrs aber nicht
  ab“; Tabelle Z. 527: „Mehr gefunden … zulässig; wer genehmigt, sieht es, und es ist ein Befund“.
- **Stelle C:** LH-FA-14.a, Z. 1806-1809: Was an diesen Konten über `conveys` hinausgeht, ist „immer `FOREIGN`“. Darüber
  wird nach „Entscheiden“ befunden (bereinigen, übernehmen, hinnehmen), nicht nach „Abweichungen“, denn die gelten für
  verwaltete Ressourcen (Z. 1810-1812).
- **Fall:** Das Betriebskonto `root` hat ein von Hand vergebenes Zusatzrecht. Eine Person hat den Befund bis Monatsende
  hingenommen, keine Vorgabe verlangt `RIGHTS_BOUNDED`. Nach B entsteht der nächste Grant, nach A ist die Abbildung für
  jeden Grant gesperrt, und A verweist auf ein Verfahren, das für dieses Konto keinen Eintrag führt. Es gibt dann keinen
  Weg, die Sperre durch eine Entscheidung zu beenden.
- **User-Entscheidung:** A weicht ab von „Strenge Begrenzung nur, wenn Vorgabe, Antrag oder Notfallregel sie verlangt;
  sonst Anzeige und Meldung“.
- **Widerlegungsversuch:** `GRANT_MAPPING_TOO_BROAD` (Z. 218) sperrt eine zu weite *Rolle*, erklärt also höchstens den
  Fall `PROVISIONED`, nicht den für Konten bei `RELEASE` und `SESSION`. Der Satz in A stammt aus Commit `edc6d93`, also
  aus der Zeit vor LH-FA-05.a und LH-FA-14.a (`e1e882b`).
- **Vorschlag:** Den letzten Satz ersetzen: „Weicht das Gelesene davon ab, gelten LH-FA-05.a und LH-FA-14.a.“ Ob eine
  nachträglich erweiterte technische Rolle bei `PROVISIONED` sperren soll, ist Frage 1.

### F-1001 — MEDIUM — „Zuordnung nicht lesbar“ lässt Handlungen zu, die Zugang ermöglichen

- **Stelle A:** LH-FA-18.a, Z. 2827-2833: „**Sie kann Zugang ermöglichen:** PAM nimmt sie nicht an … Das sind …“,
  danach eine abschließende Liste. Z. 2834-2836: „**Jede andere** … jede handelnde Person erklärt ausdrücklich, nicht
  begünstigt zu sein.“
- **Stelle B:** Handlungen, die Zugang ermöglichen, Begünstigte ausschließen und in der Liste fehlen:
  - geänderte Kennung bestätigen, Z. 152 („zwei verschiedene | ausgeschlossen“). Damit „gilt die Registrierung … weiter“
    (Z. 104), und neue Grants sind wieder möglich;
  - Grant bei nicht gedecktem Zeitraum einzeln bestätigen, Z. 2348 („ausgeschlossen“). Ohne die Bestätigung endet er;
  - anderen Beleg bestätigen, Z. 2349 („dürfen vorlegen, nicht bestätigen“), soweit er die Geltung belegt.
- **Fall:** Workload W hat einen Grant, P betreibt W. Nach einem Absturz mit Restore ist der Zeitraum nicht gedeckt, und
  die Quelle der Zuordnungen antwortet nicht. P bestätigt den Grant von W mit einer bloßen Erklärung. Ein kurz vor dem
  Absturz widerrufener Zugang lebt wieder auf, freigegeben von einer begünstigten Person.
- **User-Entscheidung:** „Zuordnung nicht lesbar: ablehnen, was Zugang ermöglichen kann; sonst Erklärung“.
- **Ergänzend:** Bleibt es bei der Erklärung, fehlt das Feld dafür. `IdentityDecision` (`SPEC-136`, Z. 6150) und
  `RecoveryDecision` (`SPEC-117`, Z. 5942) haben kein `declaredNotBenefiting`, das `SPEC-039` und `SPEC-124` führen.
- **Widerlegungsversuch:** Keiner der beiden Abschnitte regelt den Fall selbst. Die gleiche Lücke wurde für das
  Fortsetzen eines Auftrags (F-821) durch Aufnahme in die Liste behoben.
- **Vorschlag:** In die Liste aufnehmen: „das Bestätigen einer geänderten Kennung (LH-FA-01.a), das Bestätigen eines
  Grants oder eines anderen Belegs für eine Geltung nach einem Restore (LH-FA-17.a)“. Die Feststellung „andere
  Ressource“ und ein Beleg für ein Ende bleiben mit Erklärung möglich; dafür in beiden Typen
  `declaredNotBenefiting: Boolean` ergänzen. Folge: Ist die Quelle dauerhaft nicht eingebunden, endet ein solcher Grant.

### F-1002 — LOW — `AUDIT_UNAVAILABLE` sperrt bei offener Lücke mehr als der Abschnitt

- **Stelle A:** `SPEC-111`, Z. 6341: „Nur Schutzmaßnahmen und Notfälle, bis alles nachgeholt und jede Lücke geschlossen
  ist“.
- **Stelle B:** LH-FA-16.a, „Ausfall“ Nr. 5, Z. 2074-2079: Bei einer Lücke bleibt nur aus, „was Zugang ermöglichen,
  verlängern oder erweitern kann“; begonnene Bereitstellung läuft weiter, „Alles andere ist zulässig, auch Anträge,
  Feststellungen und Vergleiche“.
- **Fall:** Nach einem Restore ist die Lücke offen. Wer die Codetabelle umsetzt, weist den Vergleich der Stände ab. Ohne
  ihn wird der Abgleich nicht fertig, und ohne Abgleich wird die Lücke nicht geschlossen (Z. 2191). Genau dieser Kreis
  war F-828; im Abschnitt ist er behoben, in der Tabelle nicht.
- **Vorschlag:** „Nur Schutzmaßnahmen und Notfälle, bis alles nachgeholt ist; danach bis zum Schließen jeder Lücke
  nichts, was Zugang ermöglicht; Eskalation“.

### F-1003 — LOW — Zwei Codes für denselben Fall „Grant nicht bereit“

- **Stelle A:** LH-FA-04.a, Z. 410-412: „Vorher gibt PAM kein Credential heraus und lässt keine Sitzung zu
  (`GRANT_NOT_READY`)“; `SPEC-104`, Z. 6337.
- **Stelle B:** LH-FA-06.a, Z. 615-616: „Der Grant ist gültig und bereit … (`CREDENTIAL_RELEASE_DENIED`)“; LH-FA-08.a,
  Z. 1149-1150: „dieselben Bedingungen wie in LH-FA-06.a, Schritt 2 (`SESSION_DENIED`)“.
- **Fall:** Der Empfänger fordert eine Minute nach Beginn an, während die Bereitstellung läuft. Eine Umsetzung meldet
  „noch nicht bereit“, die andere „verweigert“; die Anwendung bricht ab, statt es erneut zu versuchen.
- **Vorschlag:** In beiden Schritten ergänzen: „Ist er gültig, aber nicht bereit, ist es `GRANT_NOT_READY`.“ Der eigene
  Code in LH-FA-19.a (`PREREQUISITE_UNCONFIRMED`) bleibt davon unberührt.

### F-1004 — LOW — Notfall ohne Abbildung hat keine Frist für „Unvollständig“

- **Stelle A:** LH-FA-19.a, Z. 3649-3651: „Ist eine Voraussetzung `provisionWithin` nach Beginn eines Versuchs nicht
  bestätigt, gilt ‚Unvollständig‘ … und eskaliert“; `SPEC-101`, Z. 5743: „`dueBy` dieser zuzüglich `provisionWithin`“.
- **Stelle B:** `provisionWithin` steht allein in der Abbildung (`SPEC-088`, Z. 5547). Ein Notfall-Grant hat eine
  Abbildung „nur bei `PROVISIONED`“ (`SPEC-090`); `EmergencyPolicy` (`SPEC-077`) führt `prerequisites`, aber keine
  solche Frist.
- **Fall:** Ein Notfallweg `SESSION` wartet auf eine Netzwerkfreigabe (`required`). Die andere Domäne bleibt bei
  `PENDING`. Keine Frist läuft ab, PAM eskaliert nicht, und die auslösende Person wartet bis `maxDuration`.
- **Widerlegungsversuch:** „Vorübergehend ausstehend“ eskaliert nur *nach* einer Bestätigung, „Nicht lesbar“ nur ohne
  Antwort, eine Ablehnung nur bei `REJECTED` oder `FAILED`. Keine Stelle erfasst den Fall. F-785 hat dieselbe Lücke
  genannt; behoben ist sie dort für Entzugsvorgabe und Überlebendes.
- **Vorschlag:** `provisionWithin: Duration?` in `EmergencyPolicy`, Pflicht außer bei `PROVISIONED`. Einen Ersatzwert
  setzt das Framework nach `SPEC-077` nicht ein.

### F-1005 — LOW — ADR-0001 nennt nicht alle Verträge, ohne die PAM nicht betriebsbereit ist

- **Stelle A:** `docs/plan/adr/0001-modulschnitt.md`, Entscheidung Nr. 5, Z. 112-113: „ohne diese beiden,
  `TransportSecurityFactory`, `SecretProvider` für Aufrufe von PAM oder Adapterquelle ist die Komposition nicht
  betriebsbereit“. Die Aufzählung davor, was die Anwendung einbindet, nennt Zeitquelle und Betreibermeldung nicht.
- **Stelle B:** LH-QA-05.a, Z. 3760-3761: Ohne Zeitquelle ist „die Komposition nicht betriebsbereit“; `SPEC-144`,
  Z. 6220: dasselbe für `PamOperatorNotice`.
- **Ergänzend:** `spec/architecture.md`, Z. 115: Die Rolle von `ARC-001` nennt beide Anschlüsse nicht, obwohl sie nach
  der ADR zu `open-pam-api` gehören; `ARC-010` (Z. 182) nennt sie.
- **Fall:** Wer den Einstieg nach der ADR baut, startet ohne Zeitquelle und meldet sich betriebsbereit; Fristen laufen
  dann nach einer ungeprüften Uhr.
- **Vorschlag:** In Nr. 5 beide in die Aufzählung und in den letzten Satz aufnehmen, ebenso in die Zeile `ARC-001`. Die
  ADR ist `Proposed`, die Änderung also zulässig.

### F-1006 — LOW, unsicher — Geplanter Grant bei geänderter Kennung: warten oder enden

- **Stelle A:** LH-FA-02.a, „Beginn“, Z. 234-237: Ein Grant wartet bei nicht Feststellbarem, einem vorübergehenden
  Hindernis nach „Neubewertung“ oder unvereinbarem Bedarf. „Jede andere nicht bestandene Prüfung beendet ihn.“ Die Liste
  der Hindernisse (Z. 254-255) nennt die geänderte Kennung nicht.
- **Stelle B:** LH-FA-01.a, Z. 104-105: Mit der Bestätigung „gilt die Registrierung … weiter“; erst wenn es eine andere
  Ressource ist, „enden … ihre Grants mit ihr“. PAM liest die Kennung auch vor dem Beginn (Z. 84-85).
- **Fall:** Ein genehmigter Grant beginnt um 09:00, die Kennung ist seit 08:50 `CHANGED`. Nach A endet er um 09:00. Um
  09:10 bestätigen zwei Personen, dass es dieselbe Ressource ist; nach B hätte er weiter bestanden.
- **Unsicher,** weil B ausdrücklich nur laufende Grants und offene Anträge behandelt. Die sichere Folge gilt in beiden
  Lesarten: Es entsteht kein Zugang.
- **Vorschlag:** In Z. 254-255 „eine geänderte Kennung, über die noch nicht entschieden ist (LH-FA-01.a)“ aufnehmen.

### F-1007 — LOW — `SPEC-017` nennt nicht alle zitierten Verträge der BLF

- **Stelle A:** §6, `SPEC-017`, Z. 6434: Die Liste enthält `open-iam:SPEC-042`, `open-iam:SPEC-455` und
  `open-iam:SPEC-547` nicht.
- **Stelle B:** Zitiert sind sie in `SPEC-135` (Z. 6128-6129), in §4 (Z. 6366) und in §5 (Z. 6388).
- **Fall:** Ein Abgleich mit einem neuen open-iam-Stand geht nach der Liste vor, wie frühere Abgleiche in
  `docs/reviews/`. Eine Änderung am Sicherheitskontext bleibt unbemerkt. Abgemildert, weil Z. 6437 den Abgleich „gegen
  alle `open-iam:`-Zitate dieser Datei“ verlangt.
- **Vorschlag:** Die drei Kennungen ergänzen. Alle drei bestehen im Stand `061dc64fe`.

### F-1008 — INFO — Aufzählung der festgelegten Verträge des Wegs `PAM` ist überholt

- **Stelle A:** LH-FA-18.a, „Grenze“, Z. 3346-3349: Festgelegt sind die Verträge für `CREDENTIAL_ROTATION`,
  `DYNAMIC_CREDENTIAL`, `CREDENTIAL_REVOCATION` und Sitzungen.
- **Stelle B:** `SPEC-003`, Z. 4005 führt `RIGHTS_OBSERVATION` mit dem Weg `PAM`; `SPEC-123` legt den Vertrag fest.
- **Fall:** Wer nach A geht, hält die Rechteabfrage für noch offen und bietet `RIGHTS_BOUNDED` nicht an.
- **Vorschlag:** „`RIGHTS_OBSERVATION` (`SPEC-123`)“ ergänzen.

### F-1009 — INFO, unsicher — Die Betriebssicht hat nicht für jeden wartenden Vorgang eine Art

- **Stelle A:** LH-FA-16.a, Z. 2150: „PAM zeigt jeden Vorgang, der wartet, scheitert oder ungeklärt ist“.
- **Stelle B:** `SPEC-143`, Z. 6192-6193: `OperationKind` hat keine Art für eine offene Übernahme, einen Freigabeantrag
  in `EXECUTING`, eine Abweichung, eine geänderte Kennung oder eine überfällige Überprüfung.
- **Fall:** Eine Übernahme hängt mit unbekanntem Ausgang. Die Sicht kann sie nicht als eigenen Vorgang melden.
- **Unsicher,** weil die meisten dieser Fälle über `ESCALATION` oder `BINDING_HOLD` mittelbar erscheinen.
- **Vorschlag:** `TAKEOVER`, `APPROVAL`, `DRIFT`, `RESOURCE_IDENTITY` und `REVIEW` ergänzen.

## Fragen an den User

1. **Soll eine nachträglich erweiterte technische Rolle neue Grants sperren?** (zu F-1000) Beim Freigeben weist PAM eine
   zu weite Rolle ab (`GRANT_MAPPING_TOO_BROAD`, Z. 218). Wird sie danach im Ziel erweitert, sperrt `SPEC-088` neue
   Grants, LH-FA-05.a lässt sie ohne `RIGHTS_BOUNDED` zu. **Empfehlung:** Bei `PROVISIONED` sperren, weil PAM sonst
   selbst mehr verschafft als genehmigt; bei `RELEASE` und `SESSION` nur anzeigen und melden. **Folge bei Ja:** Neue
   Grants warten auf eine berichtigte Rolle oder Abbildung. **Bei Nein:** Allein Anzeige und Befund.
2. **Ist nach einem angegebenen Restore ein Notfall möglich, bevor die Restore-Sperre frei ist?** LH-FA-16.a, Z. 2081,
   sagt: „auch möglich, solange … eine Lücke offen ist“; Ihre Entscheidung nennt die Lücke „auch nach jedem Restore“.
   `RESTORE_UNVERIFIED` liegt aber an jeder Bindung (Z. 2681, 3067) und endet erst nach dem Schließen der Lücke
   (Z. 2189-2190). Freigabesperren entfallen im Notfall nie (Z. 1349-1350), und nach Z. 1498 ist zunächst kein Weg
   bereit. Tatsächlich ist also keiner möglich. **Empfehlung:** Dabei bleiben und bei Z. 2081 ergänzen: „nach einem
   Restore erst, wenn die Restore-Sperre frei ist (LH-FA-18.a)“. **Folge:** Für die Zeit des Abgleichs hilft nur ein Weg
   außerhalb von PAM; die Dokumentation muss das nennen. **Alternative:** Einzelne Notfallwege vorab freigeben; dann
   kann
   eine nach der Sicherung zurückgezogene Regel wieder wirken, sofern ihre Geltung nicht zuvor belegt ist.
3. **Wer ist bei der Freigabe einer Übernahme begünstigt?** Z. 2919-2920 und `SPEC-037` (Z. 4759-4761) schließen nur
   aus,
   wen „ein gültiger oder beantragter Grant“ begünstigt. Die allgemeine Bestimmung (Z. 2797-2800) erfasst auch einen
   beendeten Grant mit nicht bestätigtem Entzug und eine offene Sitzung oder Übergabe. **Fall:** Der Entzug von P ist
   offen, P ist noch Mitglied. P gibt die Übernahme frei, bei der dieses Mitglied zu behandeln ist. **Empfehlung:** Die
   allgemeine Bestimmung auch hier. **Folge:** Selten ist eine dritte Person nötig.
4. **Wer darf eine Zugangssperre nicht aufheben?** Z. 1619 sagt „nicht betroffene und nicht begünstigte“ Personen, die
   Tabelle (Z. 1649) „ausgeschlossen, ebenso die gesperrte Person“. „Betroffen“ ist nirgends bestimmt. **Fall:** Eine
   Ressource ist gesperrt, der Entzug von P ist belegt. P ist damit nicht mehr begünstigt, war aber Empfänger eines
   durch die Sperre beendeten Grants. Nach dem Text womöglich ausgeschlossen, nach der Tabelle nicht. Dasselbe gilt für
   Personen hinter einem gesperrten Workload. **Empfehlung:** Ausschließen, wessen Grant die Sperre beendet hat, und die
   Personen eines gesperrten Workloads; beides in Text und Tabelle. **Folge:** Der Kreis wird kleiner; dass die
   Anwendung
   die Berechtigung an andere vergeben kann, steht schon in Z. 1621-1623. **Alternative:** „nicht gesperrt, nicht
   begünstigt“, wie bisher entschieden; dann „nicht betroffene“ durch „nicht gesperrte“ ersetzen.

## Geprüft und verworfen

- **Verbleibende Exposition bei geänderter Kennung:** Z. 3011 und 3035 führen auch laufenden Zugang so, obwohl Z. 1529
  ein verlangtes Ende voraussetzt. Keine falsche Folge gefunden; PAM eskaliert in beiden Lesarten.
- **Enden eines Notfalls:** Z. 1447-1449 nennt nicht jedes Ende, etwa die Zugangssperre. Die anderen Stellen regeln ihre
  Fälle selbst und widersprechen nicht.
- **Zustimmung des Empfängers (`RequestConsent`) und Registrierungen nach einem Restore:** Sie stehen nicht im
  Wiederherstellungsprotokoll. Ein Antrag verlangt trotzdem Genehmigung, und jede Kennung wird neu gelesen (Z. 143-144).
- **Codes ohne Eintrag in §4,** etwa `BINDING_IN_USE`, `WRITE_LOCKED` und `CAPABILITY_MISSING`: Sie bestehen im Stand
  `061dc64fe` der BLF.
- **`PAM_CONTRACT_INCOMPATIBLE` und `DRIFT_UNRESOLVED`:** Sie stehen nur in §4, dort aber mit Bedingung und Aktion.

## Umfang

**Vollständig gelesen:** `spec/lastenheft.md`, `spec/specification.md`, `spec/architecture.md`,
`docs/plan/adr/0001-modulschnitt.md`, `docs/plan/adr/README.md` und die Notizen zu den Entscheidungen des Users.

**Mit Suchbefehlen geprüft:** Jede zitierte eigene `SPEC`-Nummer ist vergeben, jede zitierte `open-iam:SPEC`-Nummer
besteht im Stand `061dc64fe`. Zitierte Absatzüberschriften bestehen; geprüft ist das Vorkommen als Überschrift, nicht
bei jedem Verweis der genannte Abschnitt. In `docs/reviews/` habe ich nur nach den Themen der Findings gesucht.

**Nicht geprüft:** ob die Spezifikation den Inhalt der Verträge der BLF richtig wiedergibt; die Reports in
`docs/reviews/` im Ganzen; Roadmap, READMEs und Harness; ob jedes Feld der Schemas gesetzt und ausgewertet wird
(beim Lesen beachtet, nicht Feld für Feld nachgewiesen). `make gates` lief nicht, weil sich im Repo nichts geändert hat.

**Abgelehnte Befehle:** keine.
