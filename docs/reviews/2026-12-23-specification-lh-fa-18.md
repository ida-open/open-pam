# Review-Report: specification-lh-fa-18 — 2026-12-23

**Review-Art:** Plan — Prüfung eines Spezifikationsentwurfs gegen Lastenheft, externen Vertrag und Hard Rules.

**Gegenstand:** uncommitteter Diff gegen `8d38813` in `spec/specification.md` (`LH-FA-18.a`, `LH-FA-18.b`, `SPEC-001`
bis `SPEC-017`; SHA-256 `825e3d90c889…`) und `harness/conventions.md` (§Fremde Kennungen; SHA-256 `4f8b160ee538…`)

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form** *(dieser Block bleibt stehen — er ist Norm, kein
> Ausfüll-Hinweis; die `<Platzhalter>` darin sind Formbeispiele)*. Dieser
> Report friert ein; was er zitiert, bewegt sich
> weiter. Deshalb: **Kennung, nicht Adresse** — `slice-<Kennung>` statt seines
> Lifecycle-Pfads, `make <target>` statt eines Links auf die Sensor-Datei, eine
> Baseline-Stelle als **Tag + Pfad in Inline-Code** statt als Link
> (`v<X.Y.Z>` · `regelwerk/<datei>.md` §<Abschnitt>). Der vendored Baum trägt
> genau einen Tag; der Sprung löscht den alten, und ein Link darauf färbt beim
> nächsten Bump ein Artefakt rot, das niemand mehr anfassen darf. Ein `pfad`-Feld
> auf den **geprüften Gegenstand** ist davon nicht betroffen — es zitiert den
> Stand des Laufs und darf ihn festhalten (`v<X.Y.Z>` ·
> `regelwerk/grundlagen-harness-dateien.md` §harness/README.md als
> Einstiegspunkt — diese Zeile ist selbst ein Beispiel der Form).

**Eingangs-Kontext:**

- Kein Slice, keine ADR in diesem Repo.
- `spec/lastenheft.md`: `LH-FA-18` und `LH-FA-13` mit allen Kriterien, dazu `LH-FA-02`, `-03`, `-06` bis `-08`, `-10`
  bis `-12`, `-14`, `-17`, `-19`, `LH-QA-02`, `-03`, `-05`, `-08`, `-10`, `LH-RB-02`, Glossar.
- `AGENTS.md` §3 und §5, `harness/conventions.md`.
- Externer Vertrag open-iam `2eb01bebb`: `open-iam:SPEC-674` bis `open-iam:SPEC-682`, dazu `open-iam:SPEC-119`,
  `-141`, `-428`. Mit (BLF) sind unten diese Abschnitte gemeint.
- Vorgegeben, nicht als Finding gemeldet: Die BLF kann Zielbindungen weder stilllegen, übergeben noch lesen und
  Ressourcen oder Aufträge nicht je Bindung auflisten; die spezialisierten Verträge des Wegs `PAM` sind offen. Geprüft
  ist, ob der Entwurf das zutreffend darstellt (F-13, F-14).

---

## Findings

Das Output-Schema steht in `.harness/skills/reviewer.md`. „Verifizierbar“ ist überall „nein“: Kein Gate prüft den Inhalt
der Spezifikation.

| ID | Kategorie | Befund | Quelle | Pfad | Verifizierbar | Klasse |
|---|---|---|---|---|---|---|
| F-1 | HIGH | Die Eignungsprüfung läuft nur bei Freigabe der Zielbindung. Kein Schritt hält die Bedingungen eines Grants gegen die nachgewiesenen Fähigkeiten seiner Bindung, und die Umgebung wird danach nur beim Start und bei Bestands- und Driftläufen gelesen, ohne festgelegten Abstand. Szenario: Ein Grant verlangt MFA, `required` der Bindung nennt `MFA_ENFORCEMENT` nicht, und nichts weist ihn ab; oder die Aufzeichnung wird um 10 Uhr abgeschaltet, und um 10:05 Uhr entsteht eine neue Freigabe. | `LH-FA-13` Negative (Konfigurationsdrift), `LH-FA-02` Negative (fehlende Durchsetzung), `LH-FA-18` Negative | `spec/specification.md` · „PAM liest die Zielumgebung beim Start und bei jedem Bestands- und Driftlauf erneut“ | nein | Sicherheitsprüfung an der Bindung statt an der neuen Freigabe |
| F-2 | HIGH | Der Entwurf sagt zu, dass Entzüge unter jeder Freigabesperre weiterlaufen, „soweit das Ziel erreichbar ist“. Die BLF führt eine Operation nur aus, wenn sie für Connector-Version, Zielproduktversion und Konfiguration belegt ist, sonst `CAPABILITY_MISSING` und `QUARANTINED` (SPEC-677 Nr. 2 e), SPEC-678 Nr. 2, `PRV-CT-37` (BLF)). Szenario: Das Ziel wird aktualisiert, oder ein Nachweis läuft ab; genau bei `TARGET_ENVIRONMENT_CHANGED` und `CAPABILITY_NOT_EVIDENCED` fehlt der Beleg auch für `REMOVE_MEMBER`, der Entzug bleibt liegen und wird nicht als Exposition geführt. | `LH-FA-10`, `LH-FA-13` | `spec/specification.md` · „Einschränkende Operationen, also Entzug, Widerruf und Beendigung, laufen weiter“ | nein | Zusage widerspricht externem Vertrag |
| F-3 | HIGH | Die Sperre nimmt Aufträge nach der Art `EXTENDING` zurück. Die BLF führt darunter jedes Setzen oder Ändern eines Felds mit `grants`, auch ein verengendes; einschränkend ist nur das Entfernen eines Feldwerts (SPEC-677 Nr. 1 a) und b) (BLF)). Szenario: Eine Rolle wird von „Administrator“ auf „Leser“ gesetzt, oder ein Ablauf wird vorgezogen; eine Umgebungsabweichung nimmt den offenen Auftrag aus dem Sollzustand, und das weitere Recht bleibt bestehen, ohne als Exposition zu erscheinen. | `LH-FA-10`, `LH-FA-13` | `spec/specification.md` · „PAM in derselben Transaktion eine neue Sollversion ohne die noch nicht verifizierte Erweiterung auf“ | nein | Sperre an Größe gebunden, die Entzug und Erweiterung nicht trennt |
| F-4 | MEDIUM | Eine Sperre „endet je Bindung“, gilt aber zugleich, solange `holds` der Zielinstanz nicht leer ist, und wann ein Befund dort „behoben“ ist, steht nicht fest. Szenario: Nach einem dauerhaften Produktupdate bleiben alle bestätigten Bindungen gesperrt; endet der Befund erst mit der letzten Bestätigung, hält eine nicht mehr nachweisbare Bindung alle übrigen fest. | `LH-FA-18`, Maintainability | `spec/specification.md` · „die Instanz führt den Befund, bis er behoben ist“ | nein | Sperre ohne vollständigen Ausgang |
| F-5 | MEDIUM | Die Startsperre endet ohne Bestätigung, trägt aber denselben Code wie `UNREADABLE` im Betrieb, das eine Bestätigung verlangt; `Hold` hält nur Code und Zeitpunkt. Szenario: Ein Neustart macht beide ununterscheidbar, und die nächste gelungene Lesung hebt auch die bestätigungspflichtige Sperre auf. | `LH-FA-13`, `LH-FA-17` | `spec/specification.md` · „Umgebung seit dem Start noch nicht gelesen“ | nein | Zwei Sperrgründe mit verschiedenem Ausgang unter einem Code |
| F-6 | MEDIUM | Das Ende einer Sperre übernimmt neue Werte für `approvedEnvironment` und `approvedConfigDigest` auf Bestätigung „einer berechtigten Person“; die Trennung aus Schritt 6 gilt dort nicht. Szenario: Ein Betreiber ändert die Konfiguration einer Adapterinstanz, etwa die Rollenabbildung, und bestätigt sie selbst; die geänderte Bindung ist ohne zweite Person produktiv. | `LH-FA-03`, `LH-QA-02` | `spec/specification.md` · „auditierte Bestätigung einer berechtigten Person“ | nein | Erneute Freigabe ohne Funktionstrennung |
| F-7 | MEDIUM | Weder `configDigest` noch `approvedEnvironment` noch `Evidence` erfassen `endpoint`, `targetSystemId` oder die Adapterinstanz. Szenario: `endpoint` der Zielinstanz wird geändert; alle Vergleiche bleiben gleich, eine Bindung ohne BLF-Anteil arbeitet gegen ein anderes Ziel, und eine mit BLF-Anteil behält dort den alten Endpunkt. | `LH-FA-13`, `LH-FA-18` | `spec/specification.md` · „`configDigest` ist ihr Prüfwert samt Namen beider `SecretRef`“ | nein | Gebundene Voraussetzung ohne Erkennung ihrer Änderung |
| F-8 | MEDIUM | Die Umgebung wird mit der Konfiguration einer Adapterinstanz gelesen, aber je Adapterkennung an der Zielinstanz gehalten, und jede Abweichung sperrt alle Bindungen der Zielinstanz. Szenario: Zwei Instanzen eines Adapters bedienen zwei Realms eines Ziels; die Werte überschreiben sich, und eine Änderung im Realm von Mandant A sperrt Mandant B. | `LH-FA-18` Negative (Instanzisolation) | `spec/specification.md` · „`environment` hält je Adapterkennung die zuletzt gelesenen Werte“ | nein | Reichweite einer Sperre nicht an ihre Ursache gebunden |
| F-9 | MEDIUM | `TARGET_INSTANCE_UNAVAILABLE` verlangt einen nachweislichen Ausfall, die Umgebungsabfrage liefert aber nur `READ` oder `UNREADABLE` mit freiem Code; ein Kriterium für den Ausfall der Ziel- oder der Adapterinstanz fehlt. Szenario: Das Ziel fällt aus, gelesen hat es erst Instanz 1; Instanz 2 erteilt an demselben Ziel weiter Freigaben. | `LH-FA-18` (Ausfall einer Zielinstanz wirkt auf alle ihre Zielbindungen) | `spec/specification.md` · „UNREADABLE { code: ErrorCode }“ (`SPEC-002`) | nein | Auslöser ohne Kriterium |
| F-10 | MEDIUM | Unter der Sperre antwortet PAM auf jede Abweichung mit `REPORT_ONLY`, auch auf zu weite Rechte. `Drift` nennt nur Feldnamen und zwei Wahrheitswerte (SPEC-679 Nr. 1 (BLF)), daraus ist nicht erkennbar, ob ein Zugang offen ist. Szenario: Ein entzogenes Mitglied wird extern wieder hinzugefügt; PAM entfernt es nicht und kann die verlangte Exposition nicht von einer harmlosen Abweichung trennen. | `LH-FA-14` Boundary (überbreite Rechte), `LH-FA-10` | `spec/specification.md` · „Eine Abweichung, die einen Zugang offen lässt, ist verbleibende“ | nein | Sperre verhindert Einschränkung |
| F-11 | MEDIUM | „Nicht verifiziert“ wird wie „nicht wirksam“ behandelt. Ein schon gesendeter Aufruf wirkt trotz neuer Sollversion; bei unbekanntem Ausgang sperrt die BLF auch den Entzug (SPEC-677 Nr. 1 e) und Nr. 3 (BLF)). Szenario: `CREATE` eines privilegierten Kontos hat gewirkt, die Sollversion verliert den Bedarf; das Konto ist verwaist und wird ohne `RemovalRelease` nicht entfernt, der Entwurf nennt es nicht als Exposition. | `LH-FA-12`, `LH-FA-10` | `spec/specification.md` · „Der offene Auftrag endet damit als `ORDER_SUPERSEDED`“ | nein | Gesendeter Aufruf nicht berücksichtigt |
| F-12 | MEDIUM | Ein abgewiesener Adapter mit einer `ACTIVE` Bindung hält die ganze Installation an, auch wenn die Bindung keinen BLF-Anteil hat und kein externer Vertrag das verlangt; ein Ausgang fehlt. Szenario: Die Freigabe eines kompromittierten Adapters wird zurückgenommen oder ein PAM-Update verlässt `pamCompatibility`; nach dem Neustart läuft kein Entzug irgendeines Adapters, und `blockBinding` verlangt eine laufende Installation. | `LH-FA-18` (Sperre wirkt nur auf deren Zielbindungen), `LH-FA-19` | `spec/specification.md` · „Mit einer `ACTIVE` Bindung ist die Komposition nicht betriebsbereit“ | nein | Teilausfall sperrt die ganze Installation |
| F-13 | MEDIUM | Die Leselücke der BLF ist zutreffend benannt, ihre Folge aber nur für die Ablösung. Ohne Revisionsstand ist Schritt 4 auch bei jeder neuen oder früheren Version nicht ausführbar; außerdem kann `state` die BLF-Bindung nicht „spiegeln“ (`SPEC-006`). Szenario: Ein Betreiber folgt dem Verfahren für ein Update; alle Bindungen des Adapters bleiben samt Entzügen gesperrt, auch nach Rückkehr zur alten Version. | `LH-FA-18` (Versionswechsel), `LH-FA-10` | `spec/specification.md` · „Bis die BLF das regelt, ist die Ablösung durch einen anderen Adapter nur mit“ | nein | Folge einer bekannten Vertragslücke unvollständig |
| F-14 | MEDIUM | Der genannte Ausweg über eine gemeinsame `coordinationRef` setzt voraus, dass schon die alte Bindung sie trägt; bei erneuter Vorlage ist das Feld unveränderlich (SPEC-675 Nr. 5 a) (BLF)), in `PamBinding` ist es optional. Szenario: Eine ohne `coordinationRef` freigegebene Bindung ist nie ablösbar, und das zeigt sich erst nach dem Austausch als `BINDING_OVERLAP`. | `LH-FA-18` (Adapterwechsel) | `spec/specification.md` · „gemeinsame `coordinationRef` ist sie `BINDING_OVERLAP`“ | nein | Folge einer bekannten Vertragslücke unvollständig |
| F-15 | MEDIUM | Die erneute Vorlage verlangt unveränderte Klassen; für eine neue Version desselben Adapters mit geänderten Klassen fehlt ein Weg. Szenario: Version 2 teilt eine Klasse auf; dieselbe Bindung ist nicht vorlegbar, eine neue überschneidet sich mit der alten, und „Anderer Adapter“ gilt nur bei anderer Adapterkennung. | `LH-FA-18` Boundary (Adapterwechsel ändert Fähigkeiten) | `spec/specification.md` · „mit unverändertem Ziel, Bereich, Klassen und `coordinationRef`“ | nein | Verfahren ohne Ausgang für zugelassenen Fall |
| F-16 | MEDIUM | Bei der Ablösung werden nur offene Entzüge und Vorgänge abgeschlossen; laufende, verifizierte Grants der alten Bindung kommen nicht vor. Szenario: Ein Grant endet nach dem Austausch und vor der Einzelübernahme; die alte Bindung ist gesperrt, für die neue ist das Recht fremd, niemand entzieht es, und der Entwurf führt es nicht als Exposition. | `LH-FA-10`, `LH-FA-18` | `spec/specification.md` · „Der Bestand der alten Bindung ist für die neue fremd“ | nein | Bestehender Zugang beim Wechsel ohne Zuständigkeit |
| F-17 | MEDIUM | Bindungen ohne BLF-Anteil werden gegen alle PAM-Bindungen geprüft, Bindungen mit BLF-Anteil nur durch die BLF, die jene nicht kennt. Szenario: Erst wird eine Rotationsbindung ohne BLF-Anteil freigegeben, dann eine Kontenbindung auf demselben Bereich; keine Prüfung meldet die Überschneidung. Wirksam wird das, sobald der Weg `PAM` freigebbar ist; die Grenze im Text nennt nur andere Fachdomänen. | `LH-FA-13` Negative | `spec/specification.md` · „Ohne BLF-Anteil prüft PAM Vier-Augen-Prinzip und Version selbst“ | nein | Prüfung von der Reihenfolge der Freigaben abhängig |
| F-18 | MEDIUM | `proposeBinding` verlangt je Klasse eine `ResourceClass` mit `keyFields`, `fields`, `operations`, `presenceGrants`, `membersGrant` und `onLastDemand` (SPEC-675 Nr. 1 und 3 (BLF)). Kein Schema und kein Schritt nennt deren Herkunft oder Freigabe. Szenario: Ein Adapter gibt `membersGrant = false` für eine privilegierte Gruppe an; das Hinzufügen gilt als `NEUTRAL` und läuft unter Freigabe- und Restore-Sperre weiter. | `LH-FA-13`, `LH-FA-17` | `spec/specification.md` · „BLF-`TargetBinding` über `proposeBinding` vor“ | nein | Pflichtangabe des externen Vertrags ohne Quelle |
| F-19 | MEDIUM | Der Connector nimmt die Zugangsdaten aus der `TargetSession`, die die BLF bildet. Weder `TargetBinding` noch ein Port für Nicht-IAM-Domänen trägt eine `SecretRef` (SPEC-675 Nr. 3, SPEC-678 Nr. 1 (BLF)), und der Entwurf sagt nicht, wie `secrets` der Adapterinstanz dorthin gelangt; unter den offenen Punkten steht das nicht. Szenario: Zwei Instanzen eines Adapters sind freigegeben, die BLF kann ihre Zugangsdaten aber nicht je Instanz bestimmen. | `LH-FA-18` (eigene technische Zugangsdaten) | `spec/specification.md` · „die Zugangsdaten nimmt er aus der `TargetSession`“ | nein | Fähigkeit im externen Vertrag vorausgesetzt, dort nicht vorhanden |
| F-20 | MEDIUM | Vor der Freigabe soll der Adapter nie `secrets` erhalten, `AdapterInstanceLookup` liefert ihm aber die ganze `AdapterInstance` samt dieser Referenz, für jeden Mandanten, jede Bindung und jeden Zustand. Szenario: Ein neu eingebundener Adapter ruft `forBinding` für eine Bindung in `PROPOSED` oder die eines anderen Adapters auf und erhält deren Konfiguration und Schreibreferenz. | `LH-QA-02`, `LH-QA-03` | `spec/specification.md` · „der Adapter nur diese, nie `secrets`“ | nein | Schema widerspricht eigener Zusage |
| F-21 | MEDIUM | Die BLF führt einen Entzug nur mit Vollständigkeitsbeleg aus, der allein aus einem gebundenen Aufbau der Fachdomäne entsteht (SPEC-676 Nr. 1 a) und e) (BLF)). Der Entwurf nennt diese Pflicht nicht, sagt aber laufende und neu entstehende Einschränkungen zu. Szenario: PAM erfasst Bedarfe ohne Aufbau; jeder Entzug wird als „gefolgert“ zurückgehalten, und es entsteht kein Auftrag. | `LH-FA-10`, `LH-FA-11` | `spec/specification.md` · „ausstehende Einschränkungen entstehen aus der neuen Sollversion“ | nein | Voraussetzung des externen Vertrags nicht übernommen |
| F-22 | MEDIUM | Der Rückweg aus `blockBinding` fehlt: Die BLF verlangt Neuvorlage und `BINDING_REOPEN` über den `ProvisioningAuthority` der Fachdomäne; ohne ihn ist jede Bindungsoperation `DENY` (SPEC-674 Nr. 3, SPEC-675 Nr. 5 b) (BLF)). Der Entwurf nennt weder ihn noch den Ausgang aus `BLOCKED`. Szenario: Der Verdacht gegen den Adaptercode ist ausgeräumt, die gewöhnliche Freigabe endet mit `BINDING_NOT_ACTIVE`, und Entzüge bleiben angehalten. | `LH-FA-18`, `LH-FA-10` | `spec/specification.md` · „`blockBinding` hält auch Entzüge an; PAM verwendet es im Betrieb nur“ | nein | Sperre ohne vollständigen Ausgang |
| F-23 | MEDIUM | Die Freigabe verlangt die Betriebsgrenzen nach `LH-QA-10`, aber kein Schema hält sie, kein Code nennt ihr Fehlen, und `Evidence` hat kein Ausstellungsdatum. Szenario: Ein drei Jahre alter Nachweis mit `validUntil` im Jahr 2099 zählt, obwohl die Komposition höchstens 90 Tage zulässt. | `LH-QA-10` (maximale Nachweisalter), `LH-FA-13` | `spec/specification.md` · „die festgelegten Betriebsgrenzen nach LH-QA-10“ | nein | Prüfregel ohne prüfbare Angabe |
| F-24 | MEDIUM | Der verglichene Prüfwert stammt aus dem Build des Consumers; das tatsächlich geladene Artefakt prüft niemand. Szenario: Die Adapterdatei wird nach dem Build im Auslieferungsstand ersetzt; gemeldeter Prüfwert und Freigabe stimmen überein, und fremder Code läuft mit den Zugangsdaten. | `LH-FA-18` („Die Komposition prüft Herkunft, Integrität …“) | `spec/specification.md` · „es misst geladenen Code nicht selbst nach“ | nein | Integritätsprüfung nur gegen Selbstauskunft |
| F-25 | MEDIUM | `restrictions` ist freier Text, PAM soll danach aber abweisen. Szenario: „keine verschachtelten Rollen“ kann PAM nicht auswerten; die Vorgabe wird freigegeben und scheitert erst am Connector oder wird dort anders gelesen. | `LH-FA-18` (Abweisung nicht unterstützter Fähigkeiten), `LH-FA-05` | `spec/specification.md` · „`restrictions` nennt nicht unterstützte Formen“ | nein | Prüfregel ohne Vergleichsrelation |
| F-26 | MEDIUM | Jede Adapterkennung darf in einer gemeinsamen Komposition nur einmal vorkommen, auch über Domänen hinweg. Das Lastenheft verbietet zwei Versionen, nicht dieselbe Version in zwei Domänen; die BLF bindet je `(domainId, targetKind)`. Szenario: Ein Adapter setzt in gleicher Version Verträge von PAM und NET um; die zulässige Komposition ist `PAM_ADAPTER_DUPLICATE` und startet nicht. | `LH-FA-18` („genau eine Version eingebunden“), `LH-FA-19` | `spec/specification.md` · „Eine zweite Umsetzung mit derselben Kennung ist“ | nein | Anforderung enger übernommen als formuliert |
| F-27 | LOW | „Instanzen“ meint in einem Schritt erst Prozesse der Installation, dann Adapterinstanzen. Als Prozess gelesen ist die Aussage falsch: Ein einzeln aktualisierter Prozess hat nur eine Version, erhält kein `PAM_ADAPTER_DUPLICATE`, und die BLF sperrt beim Start alle Bindungen des Adapters. | Glossar „Adapterinstanz“ (`spec/lastenheft.md` §6) | `spec/specification.md` · „Eine Umstellung einzelner Instanzen weist PAM mit“ | nein | Ein Begriff für zwei Gegenstände |
| F-28 | LOW | PAM führt Aufträge nur aus `RecordResult`. Ein Auftrag aus `RESTORE` und einer aus `adopt` erscheinen dort nicht (SPEC-679 Nr. 1, SPEC-675 Nr. 5 d) (BLF)) und fehlen in der Bestandsaufnahme, solange PAM sie nicht über die Ressource ermittelt. | `open-iam:SPEC-679` Nr. 1 | `spec/specification.md` · „deshalb die `resourceId` und `orderId` aus jedem `RecordResult`“ | nein | Eigener Index deckt nicht alle Quellen |
| F-29 | INFO | `SPEC-003` hat keine Fähigkeit für die Herausgabe oder Vermittlung eines vorhandenen, nicht dynamischen Credentials (`LH-FA-06`) und keine für den Ausschluss direkter Zugriffswege (`LH-FA-08`). Beides gehört vermutlich zu den offenen spezialisierten Verträgen; zuständig ist der Planner. | `LH-FA-06`, `LH-FA-08` | `spec/specification.md` · „Kurzlebiges Credential ausgeben“ | nein | Fähigkeitsliste gegen Lastenheft |
| F-30 | INFO | Die Übernahme nach SPEC-675 Nr. 5 c) (BLF) verlangt von einer Nicht-IAM-Domäne eine vorgeschaltete `adopt`-Umsetzung, einen eigenen `OrderStore`-Adapter und einen Freigabedatensatz. Der Vertragsschnitt des Entwurfs sieht nichts davon vor. | `open-iam:SPEC-675` | `spec/specification.md` · „nur je Ressource nach `open-iam:SPEC-675` Nr. 5 c)“ | nein | Umfang eines Verweises |
| F-31 | INFO | open-iam steht bei `f796b7657`; `open-iam:SPEC-674` bis `open-iam:SPEC-682` sind seit `2eb01bebb` textgleich. | `SPEC-017` | `spec/specification.md` · „open-iam `2eb01bebb`“ | nein | Externer Vertrag, Stand geprüft |
| F-32 | INFO | `spec/architecture.md` ist noch die Vorlage; es gibt keine `ARC-*` für die Grenze zu Adapter, Ziel und BLF. Die Regel des Skills zu Bedrohungen an Vertrauensgrenzen war deshalb nicht anwendbar. Auch der Skill selbst trägt noch Platzhalter statt repo-spezifischer HIGH-Regeln. | `.harness/skills/reviewer.md` §Klassifikation | `spec/architecture.md` · „Architektur — <Projektname>“ | nein | Prüfgrundlage unvollständig |

## Zitate gegen den externen Vertrag

| Zitat im Entwurf | Ergebnis am Stand `2eb01bebb` |
|---|---|
| SPEC-675 Nr. 3 a), b), c) | Nummer und Inhalt stimmen |
| SPEC-675 Nr. 5, Nr. 5 a), Nr. 5 c) | stimmen; Folgen unvollständig übernommen (F-14, F-22, F-30) |
| SPEC-676 Nr. 1 | `RecordResult` stimmt; Vollständigkeitsbeleg fehlt (F-21) |
| SPEC-677 Nr. 1 | Nummer stimmt; Umfang von `EXTENDING` weiter als angenommen (F-3) |
| SPEC-677 Nr. 3 und 5 | stimmen |
| SPEC-678, Nr. 1 und Nr. 2 | stimmen; Folge für Entzüge nicht übernommen (F-2) |
| SPEC-679 Nr. 1 | stimmt |
| SPEC-681 | stimmt |
| `ReleaseCheck` unterscheidet Auftragsarten nicht | stimmt (SPEC-674 Nr. 3, SPEC-677 Nr. 2 c)) |
| `PROTECTIVE_MEASURE_BLOCKED` nur für Schutzmaßnahmen | stimmt (SPEC-677 Nr. 2 a), `PRV-CT-35`) |
| Keine Operation liest eine `TargetBinding` oder legt sie still | stimmt; Folgen siehe F-13, F-14 |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/` · eine Connector-Umsetzung je Fachdomäne und `targetKind`, mehrere Zielsysteme und Mandanten | geprüft, ohne Befund |
| `spec/` · Zuordnung: keine, unbekannte oder mandantenfremde Instanz, keine automatische Wahl | geprüft, ohne Befund |
| `spec/` · keine Umleitung an eine andere Instanz; Grant über mehrere Bindungen | geprüft, ohne Befund |
| `spec/` · Versionsparallelität und Teilumstellung innerhalb einer Komposition | geprüft, ohne Befund |
| `spec/` · offener Rotationsvorgang ohne sichere Zuordnung bleibt gesperrt | geprüft, ohne Befund |
| `spec/` · Fähigkeitsliste gegen die Aufzählung in `LH-FA-18` | geprüft, vollständig |
| `spec/` · keine ADR-, Slice- oder Wellen-Verweise; Historie; Vergabe der `SPEC-*` fortlaufend | geprüft, ohne Befund |
| `harness/` · `harness/conventions.md` §Fremde Kennungen | geprüft, ohne Befund |

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 3 |
| MEDIUM | 23 |
| LOW | 2 |
| INFO | 4 |

**Finding-Klassen dieses Laufs:** Sicherheitsprüfung an der Bindung statt an der neuen Freigabe · Zusage widerspricht
externem Vertrag · Sperre an Größe gebunden, die Entzug und Erweiterung nicht trennt · Sperre ohne vollständigen
Ausgang (F-4, F-22) · Zwei Sperrgründe mit verschiedenem Ausgang unter einem Code · Erneute Freigabe ohne
Funktionstrennung · Gebundene Voraussetzung ohne Erkennung ihrer Änderung · Reichweite einer Sperre nicht an ihre
Ursache gebunden · Auslöser ohne Kriterium · Sperre verhindert Einschränkung · Gesendeter Aufruf nicht berücksichtigt ·
Teilausfall sperrt die ganze Installation · Folge einer bekannten Vertragslücke unvollständig (F-13, F-14) · Verfahren
ohne Ausgang für zugelassenen Fall · Bestehender Zugang beim Wechsel ohne Zuständigkeit · Prüfung von der Reihenfolge
der Freigaben abhängig · Pflichtangabe des externen Vertrags ohne Quelle · Fähigkeit im externen Vertrag vorausgesetzt,
dort nicht vorhanden · Schema widerspricht eigener Zusage · Voraussetzung des externen Vertrags nicht übernommen ·
Prüfregel ohne prüfbare Angabe · Integritätsprüfung nur gegen Selbstauskunft · Prüfregel ohne Vergleichsrelation ·
Anforderung enger übernommen als formuliert · Ein Begriff für zwei Gegenstände · Eigener Index deckt nicht alle Quellen

## Verdikt

**Merge-blockierend:** ja. F-1 bis F-3 betreffen den Sicherheitspfad: Neue Freigaben entstehen ohne aktuelle Prüfung,
und Entzüge oder Verengungen bleiben unter der Freigabesperre liegen. Dazu kommen die MEDIUM-Befunde.

**Übergabe:** Findings an den Implementer des Entwurfs. F-19 ist nach diesem Lauf eine weitere Lücke im BLF-Vertrag
neben den schon weitergeleiteten; ob sie an open-iam geht, entscheidet der Architect mit diesem Report als
Übergabe-Artefakt. Die DoD prüft dieser Report nicht.
