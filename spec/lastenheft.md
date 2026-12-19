# Lastenheft — Open PAM

**Version:** 0.1.0  
**Status:** Draft  
**Autor:** IDA (Entwurf zur Abstimmung), **Datum:** 2026-12-12.

## 1. Zweck und Geltungsbereich

Open PAM ist ein quelloffenes, einbettbares Framework für Privileged Access Governance im Rahmen von IDA — Identity
Driven Architecture. Es steuert privilegierte Zugriffe menschlicher und nichtmenschlicher Subjekte auf externe
Ressourcen einschließlich zeitlich und sachlich begrenzter Rechte, Credential-Lebenszyklen, Sitzungen und
Notfallzugriffen.

Open PAM ist eine Governance- und Steuerungsebene, kein eigener Secret Vault, Authentisierungsdienst oder Session-Proxy.
Die tatsächliche Durchsetzung erfolgt in geeigneten externen Systemen. Zusagen gelten nur für nachweislich beherrschte
Verwaltungsbereiche und Fähigkeiten. Open PAM setzt auf BLF einschließlich fachdomänenunabhängiger Provisionierung auf;
deren Verfügbarkeit ist eine externe Voraussetzung. Open IAM und Open NET sind optional komponierbar, aber keine
Pflichtabhängigkeiten. Produktspezifische Adapter können in unabhängigen Repositories entstehen. Open PAM besitzt die
fachliche Hoheit über die von ihm verwalteten privilegierten Berechtigungen; externe Systeme übernehmen die technische
Durchsetzung. Das fachliche Modell ist unabhängig von deren Objektmodellen. Die Freigabe einer Zielbindung setzt
nachgewiesene Eignung voraus; die Veröffentlichung des Frameworks setzt keine konkreten Produktadapter voraus.

## 2. Stakeholder

| Stakeholder                                  | Rolle                      | Erwartung                                         |
| -------------------------------------------- | -------------------------- | ------------------------------------------------- |
| Administratoren und Workload-Verantwortliche | Bedarfsträger              | Kontrollierter, zeitgerechter Zugriff             |
| Ressourcenverantwortliche                    | Genehmiger                 | Zweckgebundene minimale Rechte                    |
| Informationssicherheit                       | Richtlinienverantwortliche | Funktionstrennung, Entzug, Expositionskontrolle   |
| Notfall- und Plattformbetrieb                | Betreiber                  | Sichere Wiederaufnahme und Notfallwege            |
| Auditoren und Datenschutzverantwortliche     | Prüfer                     | Nachvollziehbarkeit und Datenminimierung          |
| Integratoren                                 | Entwickler                 | Stabile öffentliche Ports und unabhängige Adapter |

## 3. Funktionale Anforderungen

### LH-FA-01 — Privilegierte Ressourcen und Subjekte

**Beschreibung:** Das Framework verwaltet typisierte, mandantengebundene Referenzen auf menschliche und nichtmenschliche
Subjekte, privilegierte Konten, Zielressourcen und Berechtigungen. Stabile Kennungen und eindeutige Zuordnungen sind
Voraussetzung für schreibende Zugriffe. Secrets sind keine gewöhnlichen Objektattribute. Die authentisierte
Subjektreferenz muss aus einem vertrauenswürdigen Authentisierungskontext stammen und eindeutig an Mandant, Zielkonto
und Zugriffsvorgang gebunden sein. Für nichtmenschliche Subjekte sind Workload-Nachweise und deren Gültigkeit zu prüfen;
selbst behauptete Identitäten genügen nicht. Das fachliche Modell unterscheidet mindestens privilegierte Identitäten
(PrivilegedIdentity), Identitätsgruppen, verwaltete Ressourcen (ManagedResource), Ressourcengruppen, privilegierte
Konten (PrivilegedAccount), Privilegien (Privilege), Zugriffsvorgaben (AccessPolicy), konkrete Berechtigungen
(AccessGrant), Anträge (AccessRequest), beobachtete Sitzungen (AccessSession), Credential-Vorgaben (CredentialPolicy),
Credential-Lease-Referenzen (CredentialLease), Zielsysteme (PamTargetSystem) und Zielbindungen. Effektive Berechtigungen
werden als beobachtete oder nachgewiesene Aussagen mit Geltungsbereich, Herkunft und Aktualität geführt. Diese Begriffe
beschreiben fachliche Konzepte, keine vorgeschriebenen Klassen oder Persistenzobjekte. Konten können dauerhaft bestehen
oder bedarfsbezogen erzeugt werden. Externe Kennungen und produktspezifische Abbildungen bleiben von der fachlichen
Identität getrennt.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein Betreiber registriert ein privilegiertes Konto mit eindeutiger Zielreferenz. Wenn: die
  Registrierung oder Zuordnungsprüfung erfolgt. Dann: das Konto ist seinem Verwaltungsbereich zugeordnet.
- **Boundary:** Gegeben: die externe Kennung ändert sich. Wenn: die Registrierung oder Zuordnungsprüfung erfolgt. Dann:
  die Zuordnung wird vor weiteren Änderungen überprüft.
- **Negative:** Gegeben: die Zuordnung ist mehrdeutig. Wenn: die Registrierung oder Zuordnungsprüfung erfolgt. Dann:
  kein privilegierter Zugriff wird freigegeben.
- **Boundary (zusätzlicher Sicherheitsfall):** Gegeben: Ein Aufrufer verwendet die Referenz eines anderen Subjekts ohne
  dessen gültigen Nachweis. Wenn: die Registrierung oder Zuordnungsprüfung erfolgt. Dann: die Autorisierung wird
  verweigert und kein Zielzugriff begonnen.

- **Boundary (Produktwechsel):** Gegeben: Ein fachliches Subjekt und eine Ressource werden auf zwei unterschiedliche
  Zielmodelle abgebildet. Wenn: die zweite Abbildung freigegeben wird. Dann: die fachlichen Kennungen und Bedeutungen
  bleiben erhalten; externe Kennungen bleiben je Ziel unterscheidbar.

**Out-of-Scope:** Vollständige Identitätsverwaltung.

---

### LH-FA-02 — Privilegierte Zugriffsvorgaben

**Beschreibung:** Zugriffsvorgaben beschreiben Subjekt, Ressource, zulässige Operationen, Zweck, Zeitfenster und
erforderliche Nachweise. Kundenspezifische Regeln und Abbildungen sind deklarativ, typisiert, versioniert und vor
Nutzung validiert. Ohne eindeutige gültige Freigabe wird kein neuer privilegierter Zugriff autorisiert. Vorgaben
bestimmen erforderliche Authentisierungsstärke und Aktualität der Nachweise; fehlen erforderliche Nachweise oder ist
deren Gültigkeit unklar, wird keine neue Freigabe erteilt. Änderungen von Regeln, Zielabbildungen oder Risikobedingungen
lösen eine Neubewertung betroffener Freigaben aus. Der AccessGrant ist die zentrale fachliche Berechtigung und Grundlage
der Ableitung technischer Zugriffsrechte. Er bezeichnet Subjekt, Ressource, gegebenenfalls Konto oder autorisierte
Kontenauswahl, Privilegien, Zweck, absolutes Gültigkeitsfenster, Bedingungen und Freigabeversion. Bedingungen können
insbesondere MFA, Sitzungsaufzeichnung und das Verbot der Credential-Offenlegung verlangen. Ein Grant enthält keine
Secrets und setzt kein konkretes Zielprodukt voraus. Genehmigter Grant, technisch bereitgestellte Rechte und effektiver
Zugriff sind getrennt zu bewerten; eine Genehmigung oder erfolgreiche API-Antwort beweist keine effektive Berechtigung.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: eine gültige Vorgabe wird freigegeben. Wenn: die Validierung oder Auswertung der
  Zugriffsvorgabe erfolgt. Dann: nur ihr Umfang wird autorisiert.
- **Boundary:** Gegeben: Vorgaben widersprechen sich. Wenn: die Validierung oder Auswertung der Zugriffsvorgabe erfolgt.
  Dann: der Konflikt wird gemeldet; nur eindeutig autorisierte Schutzmaßnahmen bleiben möglich.
- **Negative:** Gegeben: eine Vorgabe enthält ausführbaren Kundencode. Wenn: die Validierung oder Auswertung der
  Zugriffsvorgabe erfolgt. Dann: sie wird abgewiesen.
- **Boundary (zusätzlicher Sicherheitsfall):** Gegeben: Eine erforderliche erneute Authentisierung fehlt. Wenn: die
  Validierung oder Auswertung der Zugriffsvorgabe erfolgt. Dann: keine neue Zugriffserlaubnis entsteht.

- **Negative (fehlende Durchsetzung):** Gegeben: Ein Grant verlangt MFA und verbietet Credential-Offenlegung, aber die
  Zielbindung kann eine Bedingung nicht nachweisen. Wenn: die Bereitstellung geprüft wird. Dann: kein neuer Zugriff wird
  unter abgeschwächten Bedingungen freigegeben.

**Out-of-Scope:** Beliebige Kundenskripte.

---

### LH-FA-03 — Beantragung und Genehmigung

**Beschreibung:** Privilegierte Zugriffe können beantragt, genehmigt, abgelehnt und widerrufen werden. Genehmigungen
binden die konkrete Version und den Umfang der Vorgabe. Funktionstrennung verhindert Selbstgenehmigung
genehmigungspflichtiger Anträge; Änderungen mit erweitertem Risiko benötigen erneute Freigabe. Funktionstrennung umfasst
auch Begünstigte, delegierte Genehmiger und Änderungen an Genehmigungsregeln; Delegation darf keine Selbstgenehmigung
ermöglichen. Genehmigung allein ist keine Ausführungsberechtigung.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: eine unabhängige berechtigte Person genehmigt einen Antrag. Wenn: die
  Genehmigungsentscheidung erfolgt. Dann: die Entscheidung ist nachvollziehbar und zeitlich begrenzt.
- **Boundary:** Gegeben: der Umfang wird nach Genehmigung erweitert. Wenn: die Genehmigungsentscheidung erfolgt. Dann:
  die Erweiterung bleibt bis zur erneuten Freigabe unwirksam.
- **Negative:** Gegeben: ein Antragsteller genehmigt seinen eigenen genehmigungspflichtigen Antrag. Wenn: die
  Genehmigungsentscheidung erfolgt. Dann: die Genehmigung wird abgewiesen.
- **Boundary (zusätzlicher Sicherheitsfall):** Gegeben: Ein Begünstigter versucht über eine Delegation die eigene
  Freigabe zu genehmigen. Wenn: die Genehmigungsentscheidung erfolgt. Dann: die Entscheidung wird abgewiesen.

**Out-of-Scope:** Vorgabe eines festen organisationsweiten Genehmigungsprozesses.

---

### LH-FA-04 — Just-in-Time Access

**Beschreibung:** Privilegierte Rechte werden nur innerhalb eines autorisierten Zeitfensters bereitgestellt. Beginn und
Ablauf werden auch bei Neustart berücksichtigt. Für zugesicherte harte Ablaufgrenzen muss das Ziel selbst oder ein
nachweislich wirksamer Vermittler den Ablauf erzwingen; ein lokaler Timer allein genügt nicht. Bei fehlender Fähigkeit
wird die entsprechende Zusage nicht freigegeben. Zeitfenster haben einen eindeutigen Beginn und ein Ende; verspätete
Bereitstellung verlängert das Ende nicht. Verlängerungen erfordern eine gültige neue Entscheidung und dürfen abgelaufene
Zugänge nicht reaktivieren. Harte Ablaufzusagen umfassen ausdrücklich die geforderten Rechte, Credentials und Sitzungen;
Zeitunsicherheit wird berücksichtigt. Native absolute Ablaufzeiten oder gleichwertig nachgewiesene externe Durchsetzung
sind von relativen Credential- oder Sitzungs-TTLs zu unterscheiden. Bei einer harten Ablaufzusage darf eine kurz vor
Ende begonnene Sitzung oder ausgestellte Berechtigung die absolute Grenze nicht überschreiten, soweit sie von der Zusage
umfasst ist.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: ein genehmigtes Zeitfenster beginnt. Wenn: die Bereitstellung oder Ablaufprüfung erfolgt.
  Dann: die erforderlichen Rechte werden bereitgestellt und verifiziert.
- **Boundary:** Gegeben: das Framework fällt vor Ablauf aus. Wenn: die Bereitstellung oder Ablaufprüfung erfolgt. Dann:
  eine zugesicherte harte Ablaufgrenze bleibt wirksam.
- **Negative:** Gegeben: das Ziel kann eine geforderte harte Ablaufgrenze nicht durchsetzen. Wenn: die Bereitstellung
  oder Ablaufprüfung erfolgt. Dann: der Zugriff wird nicht unter dieser Zusage freigegeben.
- **Boundary (zusätzlicher Sicherheitsfall):** Gegeben: Eine Bereitstellung wird erst nach Ende des genehmigten Fensters
  wirksam. Wenn: die Bereitstellung oder Ablaufprüfung erfolgt. Dann: keine neue Nutzung wird autorisiert; die
  verspätete Wirkung wird als Exposition behandelt und entzogen.

- **Boundary (relative TTL):** Gegeben: Ein Grant endet um 10 Uhr und eine Sitzung wird um 9:55 Uhr mit einer relativen
  TTL von zwei Stunden angefordert. Wenn: die Sitzung autorisiert wird. Dann: die wirksame Laufzeit endet spätestens an
  der zugesicherten absoluten Grenze oder die Sitzung wird verweigert.

**Out-of-Scope:** Pauschale Ablaufgarantien für ungeeignete Zielsysteme.

---

### LH-FA-05 — Just Enough Access

**Beschreibung:** Privilegien werden auf den genehmigten Ressourcen- und Operationsumfang begrenzt. Effektive Rechte und
bekannte additive Berechtigungen werden im nachweisbaren Umfang berücksichtigt. Nicht durchsetzbare Einschränkungen
dürfen nicht stillschweigend abgeschwächt werden. Die Bewertung berücksichtigt im nachgewiesenen Umfang auch
Gruppenvererbung, Rollenübernahme, Delegation und Möglichkeiten zur Änderung eigener Rechte. Kann eine geforderte
Begrenzung wegen indirekter Eskalationspfade nicht nachgewiesen werden, wird die Freigabe verweigert.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: eine eingeschränkte administrative Operation ist genehmigt. Wenn: die Prüfung der effektiven
  Rechte erfolgt. Dann: nur der nachweisbar erlaubte Umfang wird bereitgestellt.
- **Boundary:** Gegeben: vorhandene Rechte erweitern den effektiven Zugriff. Wenn: die Prüfung der effektiven Rechte
  erfolgt. Dann: die Abweichung wird gemeldet und eine nicht erfüllbare Zusage blockiert.
- **Negative:** Gegeben: ein Adapter kann die geforderte Operationsgrenze nicht erzwingen. Wenn: die Prüfung der
  effektiven Rechte erfolgt. Dann: keine breitere Freigabe wird erzeugt.
- **Boundary (zusätzlicher Sicherheitsfall):** Gegeben: Eine erlaubte Rolle kann sich selbst weitergehende Rechte
  zuweisen. Wenn: die Prüfung der effektiven Rechte erfolgt. Dann: eine Freigabe mit zugesicherter sachlicher Begrenzung
  wird verweigert.

**Out-of-Scope:** Globale Garantie über unbekannte Rechte und Zugriffswege.

---

### LH-FA-06 — Credential-Verwaltung und Herausgabe

**Beschreibung:** Zugangsdaten werden über vertrauenswürdige externe Credential-Dienste verwaltet. Das Framework
speichert Referenzen und nicht geheime Metadaten. Herausgabe oder Vermittlung erfordert eine aktuelle zweckgebundene
Autorisierung; bevorzugt werden kurzlebige oder nicht offengelegte Credentials. Klartext darf nur über einen
ausdrücklich autorisierten geschützten Übergabepfad verarbeitet werden, niemals in Aufträgen, Audit, Logs oder
Ereignissen. Unbekannte Ausgänge einer Herausgabe werden nicht blind wiederholt. Herausgabe bindet Empfänger, Zweck,
Ziel und Gültigkeit; Übergaben sind gegen Wiederholung und Verwechslung zu schützen. Einmaligkeit der Ausgabe ist von
Einmaligkeit der Nutzung zu unterscheiden. Gemeinsam genutzte oder kopierbare Credentials sind nur bei ausdrücklich
akzeptierter Exposition zulässig; Rückgabe allein gilt nicht als Entwertung. Klartext ist auf die erforderliche
Lebensdauer im Übergabepfad zu begrenzen, einschließlich Schutz vor Diagnoseausgaben und Caches. Externe
Credential-Dienste können dynamische Konten und Credentials erzeugen. Open PAM führt ausschließlich erforderliche nicht
geheime Referenzen, Lease-Kennungen, Gültigkeit und beobachtete Zustände; die Ausgabe selbst ist kein gewöhnlicher
Sollzustandsabgleich. Eine beobachtete fehlende Lease darf keine automatische erneute Ausgabe auslösen.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: ein berechtigtes Subjekt fordert ein kurzlebiges Credential an. Wenn: die
  Credential-Anforderung oder Übergabeprüfung erfolgt. Dann: es erhält den autorisierten Zugang über den geschützten
  Pfad.
- **Boundary:** Gegeben: die Herausgabe endet mit unbekanntem Ausgang. Wenn: die Credential-Anforderung oder
  Übergabeprüfung erfolgt. Dann: eine erneute Herausgabe erfolgt nur nach sicherer Klärung oder autorisiertem Ersatz.
- **Negative:** Gegeben: ein unberechtigtes Subjekt fordert ein Credential an. Wenn: die Credential-Anforderung oder
  Übergabeprüfung erfolgt. Dann: kein Secret wird offengelegt.
- **Boundary (zusätzlicher Sicherheitsfall):** Gegeben: Eine bereits verbrauchte einmalige Übergabe wird erneut
  angefordert. Wenn: die Credential-Anforderung oder Übergabeprüfung erfolgt. Dann: kein weiterer Klartext wird über
  dieselbe Übergabe ausgegeben.

- **Negative (Lease fehlt):** Gegeben: Eine zuvor ausgegebene dynamische Lease ist nicht mehr beobachtbar. Wenn: ein
  Soll-Ist-Abgleich läuft. Dann: keine neue Credential-Ausgabe wird allein aufgrund der fehlenden Lease ausgelöst.

**Out-of-Scope:** Eigener Secret Vault oder Garantie des Rückrufs bereits kopierter Secrets.

---

### LH-FA-07 — Credential Rotation

**Beschreibung:** Rotation und Widerruf werden nach autorisierten Vorgaben gesteuert. Abhängige Verbraucher,
Teilwirkungen, unbekannte Ausgänge und die Gültigkeit alter Credentials werden berücksichtigt. Erfolg setzt
nachgewiesenen neuen Zustand und, soweit gefordert, Ungültigkeit des alten Credentials voraus. Kompensation darf keine
unautorisierten alten Zugänge wiederherstellen. Konkurrierende Rotationen derselben Credential-Generation sind zu
koordinieren. Die zulässige Überlappung alter und neuer Generationen, Verbraucherbestätigung und Behandlung nicht
erreichbarer Verbraucher werden vorab autorisiert. Eine alte Generation darf nicht allein aufgrund einer lokalen
Rückmeldung als ungültig gelten.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: eine Rotation wird fällig. Wenn: die Rotationsverarbeitung erfolgt. Dann: der neue Zustand
  und geforderte Entwertung werden verifiziert.
- **Boundary:** Gegeben: die Rotation gelingt am Ziel, aber die Aktualisierung eines Verbrauchers scheitert. Wenn: die
  Rotationsverarbeitung erfolgt. Dann: der Teilzustand wird gemeldet und kontrolliert behandelt.
- **Negative:** Gegeben: eine Wiederholung könnte ein gültiges Credential unkontrolliert ersetzen. Wenn: die
  Rotationsverarbeitung erfolgt. Dann: sie wird bis zur sicheren Klärung gesperrt.
- **Boundary (zusätzlicher Sicherheitsfall):** Gegeben: Zwei Rotationsvorgänge betreffen dieselbe Generation. Wenn: die
  Rotationsverarbeitung erfolgt. Dann: keine unkoordinierte zweite Rotation wird begonnen; der maßgebliche Zustand wird
  abgeglichen.

**Out-of-Scope:** Eigenständige kryptografische Schlüsselverwaltung.

---

### LH-FA-08 — Session Governance

**Beschreibung:** Privilegierte Sitzungen werden über geeignete externe Vermittler autorisiert, referenziert und
hinsichtlich Beginn, Ende und Status beobachtet. Geforderte Sitzungsbeschränkung, Aufzeichnung und Beendigung setzen
nachgewiesene Fähigkeiten voraus. Aufzeichnungsausfälle werden gemäß vorab freigegebener Vorgabe behandelt; eine
verpflichtende Aufzeichnung darf nicht stillschweigend entfallen. Sitzungsfreigaben sind an Subjekt, Ziel, Umfang und
Gültigkeit gebunden und gegen Wiederverwendung zu schützen. Wenn eine vermittelte oder aufgezeichnete Sitzung zwingend
ist, müssen alternative Zugriffswege im zugesagten Umfang ausgeschlossen sein. Bei Ausfall verpflichtender Aufzeichnung
werden neue Sitzungen gesperrt und laufende Sitzungen gemäß autorisierter Schutzvorgabe begrenzt oder beendet; fehlende
Bestätigung gilt als Exposition. AccessSession bezeichnet eine beobachtete Sitzung und keinen automatisch
wiederherzustellenden Sollzustand. Beobachtung, Autorisierung einer neuen Sitzung und Kontrolle laufender Sitzungen sind
getrennte Fähigkeiten. Ein Adapter ohne Sitzungsfunktionen muss keine wirkungslosen Sitzungsoperationen anbieten.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: eine genehmigte Sitzung wird vermittelt. Wenn: die Sitzungsautorisierung oder Statusprüfung
  erfolgt. Dann: Sitzungsreferenz und Status sind nachvollziehbar.
- **Boundary:** Gegeben: eine verpflichtende Aufzeichnung fällt aus. Wenn: die Sitzungsautorisierung oder Statusprüfung
  erfolgt. Dann: die definierte Schutzmaßnahme wird ausgelöst und ihr Ergebnis beobachtet.
- **Negative:** Gegeben: eine Sitzung wird ohne gültige Freigabe angefordert. Wenn: die Sitzungsautorisierung oder
  Statusprüfung erfolgt. Dann: keine Sitzung wird autorisiert.
- **Boundary (zusätzlicher Sicherheitsfall):** Gegeben: Eine verpflichtend vermittelte Sitzung kann über einen direkten
  Zugang umgangen werden. Wenn: die Sitzungsautorisierung oder Statusprüfung erfolgt. Dann: die entsprechende
  Sicherheitszusage wird nicht freigegeben.

- **Negative (Sitzungsdrift):** Gegeben: Eine zuvor beobachtete Sitzung ist beendet. Wenn: ein Abgleich erfolgt. Dann:
  die Sitzung wird nicht automatisch neu eröffnet.

**Out-of-Scope:** Eigener SSH-/RDP-Proxy und eigene Medienaufzeichnung.

---

### LH-FA-09 — Notfallzugriff

**Beschreibung:** Notfallzugriffe folgen ausdrücklich autorisierten Break-Glass-Vorgaben mit begrenztem Umfang,
Zeitfenster, Begründung, Benachrichtigung und nachträglicher unabhängiger Prüfung. Ausfallabhängigkeiten und verfügbare
Notfallwege sind dokumentiert. Ein Notfall hebt Mandanten- und Zielgrenzen nicht auf. Notfallwege werden vorab
unabhängig autorisiert, regelmäßig geprüft und auf den erforderlichen Umfang begrenzt. Auslösung darf nicht die eigenen
Notfallregeln ändern. Nach Nutzung werden betroffene Credentials und Rechte gemäß Vorgabe entwertet oder rotiert und die
Wiederherstellung des Notfallwegs geprüft. Bei Ausfall der normalen Auditstrecke ist ein vorab freigegebener geschützter
Nachweis erforderlich; fehlende Nachweise werden eskaliert.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: ein berechtigter Notfallzugriff wird ausgelöst. Wenn: die Notfallauslösung oder
  Notfallprüfung erfolgt. Dann: Umfang, Grund und Ablauf sind nachvollziehbar.
- **Boundary:** Gegeben: ein regulärer Genehmigungsdienst ist nicht verfügbar. Wenn: die Notfallauslösung oder
  Notfallprüfung erfolgt. Dann: nur der vorab autorisierte Notfallweg ist nutzbar.
- **Negative:** Gegeben: ein Subjekt versucht einen nicht vorgesehenen Notfallweg. Wenn: die Notfallauslösung oder
  Notfallprüfung erfolgt. Dann: der Zugriff wird verweigert.
- **Boundary (zusätzlicher Sicherheitsfall):** Gegeben: Ein Notfallzugang wurde benutzt und sein Credential ist
  weiterhin gültig. Wenn: die Notfallauslösung oder Notfallprüfung erfolgt. Dann: die verbleibende Exposition wird
  gemeldet; der Notfallweg gilt erst nach bestätigter Wiederherstellung als erneut bereit.

**Out-of-Scope:** Unkontrollierter universeller Notfallzugang.

---

### LH-FA-10 — Entzug und verbleibende Exposition

**Beschreibung:** Widerruf, Ablauf und Sicherheitsereignisse lösen kontrollierten Entzug aus. Berechtigungen,
Credentials und laufende Sitzungen werden getrennt betrachtet. Der Entzug gilt erst im jeweils zugesagten Umfang als
bestätigt. Nicht beendete Sitzungen, weiterhin gültige Credentials oder nicht verifizierte Rechte werden als
verbleibende Exposition gemeldet und eskaliert; keine neue Freigabe darf daraus abgeleitet werden. Entzug berücksichtigt
im nachweisbaren Umfang abgeleitete Tokens, Delegationen, laufende Sitzungen und bereits ausgegebene Credentials. Der
Status unterscheidet Entzug angefordert, teilweise bestätigt, vollständig bestätigt und unbekannt; Eskalation erfolgt
spätestens nach der festgelegten Frist. Eine Sperre neuer Zugriffe ersetzt keinen Nachweis des Entzugs bestehender
Zugriffe. Der fachliche Entzug umfasst je nach Policy das Verhindern neuer Zugriffe, Beenden laufender Sitzungen,
Widerrufen von Credentials und Leases, Rotation bekannter Credentials sowie Verifikation und Audit. Die Schritte sind
einzeln beobachtbar und werden entsprechend ihren Abhängigkeiten und autorisierten Schutzprioritäten ausgeführt.
Vollständig entzogen (REVOKED) bedeutet, dass alle geforderten Maßnahmen verifiziert sind; nicht erforderliche Maßnahmen
werden begründet als solche ausgewiesen. Eine verbleibende oder unbekannte Exposition verhindert diese Bestätigung.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: eine Freigabe wird widerrufen. Wenn: die Entzugsverarbeitung erfolgt. Dann: die
  erforderlichen Entzugsmaßnahmen werden ausgeführt und verifiziert.
- **Boundary:** Gegeben: das Ziel ist beim Entzug nicht erreichbar. Wenn: die Entzugsverarbeitung erfolgt. Dann: die
  verbleibende Exposition wird sichtbar und Wiederaufnahme kontrolliert.
- **Negative:** Gegeben: ein Connector meldet Erfolg ohne erforderlichen Nachweis. Wenn: die Entzugsverarbeitung
  erfolgt. Dann: der Entzug wird nicht als bestätigt ausgewiesen.
- **Boundary (zusätzlicher Sicherheitsfall):** Gegeben: Das ursprüngliche Credential ist entwertet, ein abgeleitetes
  Token bleibt gültig. Wenn: die Entzugsverarbeitung erfolgt. Dann: der vollständige Entzug wird nicht bestätigt und die
  Exposition eskaliert.

- **Boundary (mehrstufiger Entzug):** Gegeben: Die Rollenzuordnung ist entfernt, aber eine gefordert zu beendende
  Sitzung läuft weiter. Wenn: der Entzugsstatus ermittelt wird. Dann: der Grant wird nicht als vollständig entzogen
  ausgewiesen; die Exposition wird gemeldet und eskaliert.

**Out-of-Scope:** Garantie sofortiger Beendigung aller externen Zugriffswege.

---

### LH-FA-11 — Sollzustand und gemeinsame Ressourcen

**Beschreibung:** Dauerhafte oder befristete Zielvorgaben werden aus gültigen Bedarfen eindeutig abgeleitet. Mehrere
Bedarfe können dieselbe Ressource benötigen. Entzug eines Bedarfs entfernt keine weiterhin autorisierten Rechte;
Konflikte werden fachlich entschieden. Sicherheitsmaßnahmen dürfen nur im ausdrücklich autorisierten Umfang andere
Bedarfe übersteuern. Ein AccessGrant kann über deklarative, freigegebene Abbildungen mehrere Zielressourcen und
Zielbindungen benötigen, beispielsweise eine Sitzungsberechtigung und eine Credential-Vorgabe. Die fachliche Genehmigung
bleibt produktunabhängig. Gemeinsame technische Rollen und Konten dürfen keine zusätzlichen, nicht autorisierten Rechte
vermitteln. Mehrere Zielwirkungen werden getrennt verifiziert; ein Teilzustand darf nicht als vollständig bereit gelten.
Unsichere Zwischenzustände verhindern die Nutzungsfreigabe; Kompensation ist nur bei fachlicher Autorisierung und
nachgewiesener technischer Sicherheit zulässig.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: zwei genehmigte Bedarfe benötigen eine Rolle. Wenn: die Sollzustandsableitung erfolgt. Dann:
  eine konsistente Zielvorgabe entsteht.
- **Boundary:** Gegeben: ein Bedarf entfällt. Wenn: die Sollzustandsableitung erfolgt. Dann: der verbleibende
  autorisierte Bedarf bleibt erhalten.
- **Negative:** Gegeben: unvereinbare Vorgaben sind nicht auflösbar. Wenn: die Sollzustandsableitung erfolgt. Dann:
  keine widersprüchliche Änderung wird begonnen.

- **Boundary (mehrere Zielbindungen):** Gegeben: Ein Grant benötigt eine Sitzungsberechtigung und ein dynamisches
  Credential. Wenn: nur eine der erforderlichen Voraussetzungen bestätigt ist. Dann: der Grant wird nicht als
  vollständig bereit gemeldet und der Zugriff nicht freigegeben.
- **Negative (gemeinsame Rolle):** Gegeben: Eine gemeinsam genutzte technische Rolle würde einem Subjekt zusätzliche
  Ressourcen zugänglich machen. Wenn: die Abbildung validiert wird. Dann: die Abbildung wird abgewiesen, sofern keine
  gleichwertige sichere Begrenzung nachgewiesen ist.

**Out-of-Scope:** Fachliche Konfliktentscheidung durch die generische Engine.

---

### LH-FA-12 — Provisionierung und interaktive Operationen

**Beschreibung:** Sollzustandsabgleich nutzt die generische BLF-Provisionierung. Zeitkritische, interaktive oder nicht
sicher wiederholbare PAM-Operationen verwenden dafür geeignete dokumentierte Verträge. Fachliche Änderung und dauerhafte
Auftragsabsicht werden konsistent gespeichert. Externe Wirkungen sind getrennt; vor weiteren Schreiboperationen werden
aktuelle Freigaben und Zielgrenzen geprüft. Bereits abgesendete Aufrufe mit unbekanntem Ausgang werden abgeglichen;
unsichere Fortsetzung wird gesperrt. Interaktive Operationen besitzen eine eindeutige Vorgangsbindung und einen
nachvollziehbaren Ausgang; Wiederholung nach unklarem Ausgang ist nur bei nachgewiesener Sicherheit oder ausdrücklich
autorisiertem Ersatz zulässig. Vor jedem neuen externen Aufruf werden aktuelle Ausführungsberechtigung, Gültigkeit und
Zielgrenzen geprüft. Bereits abgesendete Aufrufe sind nicht garantiert abbrechbar; verspätete unerlaubte Wirkungen
werden erkannt, gemeldet und soweit sicher möglich entzogen. Die generische BLF-Provisionierung bleibt für dauerhafte
Sollzustände, Auftragsverarbeitung, Wiederholung, externe Kennungszuordnung, Eigentumsnachweis, Verifikation und
Fehlerbehandlung maßgeblich. Open PAM stellt die fachliche Ableitung und ergänzende öffentliche Verträge für
Fähigkeiten, Credential-Ausgabe, Credential-Lebenszyklus sowie Sitzungsbeobachtung und -kontrolle bereit. Es
implementiert keine zweite generische Provisionierungsengine. Adapter übersetzen autorisierte Vorgaben in technische
Operationen und beobachten deren Wirkung; sie entscheiden nicht über fachliche Genehmigungen, Konfliktprioritäten oder
Abschwächungen. Spezialisierte Operationen nutzen gemeinsame BLF-Mechanismen soweit deren Verträge geeignet sind, ohne
unsichere Wiederholung zu erzwingen.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: ein autorisierter Sollzustand wird verarbeitet. Wenn: die Auftrags- oder interaktive
  Verarbeitung erfolgt. Dann: der verwaltete Zustand wird durch Lesen verifiziert.
- **Boundary:** Gegeben: ein Schreibaufruf wirkt verspätet oder teilweise. Wenn: die Auftrags- oder interaktive
  Verarbeitung erfolgt. Dann: kein falscher Erfolg wird gemeldet und weitere Schritte werden kontrolliert.
- **Negative:** Gegeben: eine Freigabe wurde vor einem weiteren Schreibaufruf entzogen. Wenn: die Auftrags- oder
  interaktive Verarbeitung erfolgt. Dann: der weitere Aufruf wird nicht begonnen.
- **Boundary (zusätzlicher Sicherheitsfall):** Gegeben: Eine Credential-Ausgabe endet mit unbekanntem Ausgang und
  derselbe Vorgang wird erneut eingereicht. Wenn: die Auftrags- oder interaktive Verarbeitung erfolgt. Dann: keine
  blinde erneute Ausgabe erfolgt; der Vorgang bleibt bis zur sicheren Klärung gesperrt.

- **Happy Path (Vertragsgrenze):** Gegeben: Ein Adapter unterstützt dauerhafte Rollenzuordnungen und einmalige
  Credential-Ausgabe. Wenn: beide Vorgänge ausgeführt werden. Dann: die Rollenzuordnung nutzt den generischen Abgleich;
  die Ausgabe nutzt den geeigneten spezialisierten Vertrag ohne automatische Wiederholung.

**Out-of-Scope:** Systemübergreifende ACID- oder pauschale Exactly-once-Garantien.

---

### LH-FA-13 — Zielbindungen und Fremdbestand

**Beschreibung:** Zielbindungen beschränken Mandant, Ziel, Verwaltungsumfang, technische Rechte und Fähigkeiten.
Eigentumsnachweis und Änderungsumfang werden getrennt geprüft. Unkoordinierte überlappende Schreibbereiche auch
verschiedener Installationen sind unzulässig; nicht nachweisbar abgegrenzte Bereiche werden nicht schreibend
freigegeben. Fremdbestand bleibt unverändert, sofern keine ausdrücklich autorisierte Übernahme erfolgt. Fähigkeiten
werden je Zielbindung und Operation kontextbezogen beurteilt, einschließlich Produktversion, Edition, Protokoll,
Ressourcenklasse, Konfiguration, Verwaltungsumfang und tatsächlicher Durchsetzung. Deklaration allein genügt nicht. Die
Nachweise besitzen einen bestimmten Geltungsbereich und eine festgelegte Gültigkeit; sicherheitsrelevante Änderungen
oder fehlende Aktualität sperren betroffene neue Freigaben bis zur Neubewertung. Bekannte bestehende Expositionen werden
gemäß Entzugsvorgabe behandelt.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: eine verwaltete Ressource wird eindeutig erkannt. Wenn: die Prüfung der Zielbindung erfolgt.
  Dann: nur freigegebene Teile werden geändert.
- **Boundary:** Gegeben: eine fremde Ressource wird entdeckt. Wenn: die Prüfung der Zielbindung erfolgt. Dann: sie wird
  gemeldet und bleibt unverändert.
- **Negative:** Gegeben: zwei Bindungen beanspruchen unkoordiniert denselben Bereich. Wenn: die Prüfung der Zielbindung
  erfolgt. Dann: die schreibende Freigabe wird verweigert.

- **Negative (Konfigurationsdrift):** Gegeben: Ein Adapter deklariert Sitzungsaufzeichnung, die konkrete
  Zielkonfiguration erzwingt sie jedoch nicht mehr. Wenn: die Fähigkeit für eine neue Freigabe geprüft wird. Dann: die
  Freigabe wird verweigert und betroffene bestehende Zugriffe werden bewertet.

**Out-of-Scope:** Unbeschränkte administrative Zielzugänge.

---

### LH-FA-14 — Bestandsaufnahme und Drift

**Beschreibung:** Privilegierte Konten, Rechte und verfügbare Credential- und Sitzungsmetadaten werden innerhalb des
zugesagten lesbaren Umfangs erfasst. Unvollständige Läufe werden gekennzeichnet. Abweichungen werden erkannt und nach
fachlich autorisierter Entscheidung behandelt. Fehlende Beobachtbarkeit darf nicht als sicherer Zustand gelten. Der
Abgleich unterscheidet fehlende, abgelaufene, zu weitreichende, fremdverwaltete und nicht sicher beobachtbare Rechte.
Effektive Berechtigungen werden innerhalb nachgewiesener Grenzen einschließlich bekannter indirekter und additiver
Rechte bewertet. Fehlende Beobachtbarkeit wird nicht mit fehlender Berechtigung gleichgesetzt. Abweichungen bei
Sitzungen und Credential-Leases führen nicht automatisch zur Neuerzeugung.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: ein extern hinzugefügtes privilegiertes Recht wird gelesen. Wenn: die Bestandsabgleich
  erfolgt. Dann: die Abweichung wird gemeldet.
- **Boundary:** Gegeben: ein Inventarlauf ist unvollständig. Wenn: die Bestandsabgleich erfolgt. Dann: fehlende Objekte
  werden nicht als gelöscht gewertet.
- **Negative:** Gegeben: eine fremde Ressource weicht ab. Wenn: die Bestandsabgleich erfolgt. Dann: keine eigenmächtige
  Änderung erfolgt.

- **Boundary (überbreite Rechte):** Gegeben: Die technische Zuordnung besteht, vermittelt aber mehr Rechte als der Grant
  erlaubt. Wenn: der effektive Zugriff abgeglichen wird. Dann: die Abweichung wird gemeldet und nur im autorisierten
  Umfang sicher eingeschränkt.

**Out-of-Scope:** Vollständige Erkennung nicht lesbarer Zielbestände.

---

### LH-FA-15 — Rezertifizierung

**Beschreibung:** Privilegierte Berechtigungen und dauerhafte Ausnahmefreigaben können regelmäßig überprüft werden.
Verantwortliche, Fristen, Entscheidungen und Folgen ausbleibender Entscheidungen sind deklarativ festgelegt. Eine
ausbleibende Entscheidung gilt nicht als neue Genehmigung.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: ein Prüfer bestätigt eine gültige Berechtigung. Wenn: die Rezertifizierungsentscheidung
  erfolgt. Dann: die Entscheidung wird auditiert.
- **Boundary:** Gegeben: die Prüffrist verstreicht. Wenn: die Rezertifizierungsentscheidung erfolgt. Dann: die vorab
  autorisierte Behandlung wird ausgelöst.
- **Negative:** Gegeben: ein nicht berechtigter Prüfer entscheidet. Wenn: die Rezertifizierungsentscheidung erfolgt.
  Dann: die Entscheidung wird abgewiesen.

**Out-of-Scope:** Festlegung eines universellen Prüfintervalls.

---

### LH-FA-16 — Audit und Betriebssteuerung

**Beschreibung:** Anträge, Entscheidungen, Credential- und Sitzungsereignisse, Zieländerungen, Fehler, manuelle
Wiederaufnahme und verbleibende Exposition sind mandantengebunden korrelierbar. Auditdaten sind vor unbefugtem Zugriff
und Änderung geschützt; Secrets und Sitzungsinhalte werden nicht in gewöhnliche Auditdaten übernommen.
Aufzeichnungsreferenzen unterliegen eigener Autorisierung. Auditnachweise müssen gegen unbemerkte Veränderung und
unbefugte Löschung geschützt sein. Zugriff auf Aufzeichnungen, Export und Löschung werden getrennt autorisiert und
auditiert. Aufzeichnungen können selbst vertrauliche Daten enthalten und unterliegen eigenem Schutz. Kann ein zwingender
Nachweis nicht dauerhaft gesichert werden, werden neue betroffene Zugriffe gesperrt; autorisierte Schutzmaßnahmen
bleiben möglich und Nachweislücken werden eskaliert.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: ein privilegierter Zugriff wird beendet. Wenn: die Audit- oder Betriebsoperation erfolgt.
  Dann: die Entscheidungskette ist nachvollziehbar.
- **Boundary:** Gegeben: ein Auftrag endet in Quarantäne. Wenn: die Audit- oder Betriebsoperation erfolgt. Dann: Ursache
  und zulässige Betriebsmaßnahmen sind sichtbar.
- **Negative:** Gegeben: ein unberechtigter Betreiber fordert Auditdaten oder Wiederaufnahme an. Wenn: die Audit- oder
  Betriebsoperation erfolgt. Dann: der Zugriff wird abgewiesen und nachvollziehbar erfasst.
- **Boundary (zusätzlicher Sicherheitsfall):** Gegeben: Ein zwingender Auditnachweis kann nicht dauerhaft gesichert
  werden. Wenn: die Audit- oder Betriebsoperation erfolgt. Dann: keine neue betroffene privilegierte Freigabe erfolgt;
  die Nachweislücke wird gemeldet.

**Out-of-Scope:** Eigene Speicherung von Sitzungsaufzeichnungen.

---

### LH-FA-17 — Neustart und Restore

**Beschreibung:** Offene Vorgänge werden nach Neustart kontrolliert aufgenommen. Nach Restore darf die Gültigkeit von
Freigaben, Credential-Generationen oder Eigentumsnachweisen nicht allein aus zurückgesetzten Daten oder externem
Istzustand abgeleitet werden. Erforderliche Nachweise außerhalb des Restore-Bereichs werden berücksichtigt; unsichere
schreibende Wiederaufnahme bleibt gesperrt. Nach Restore werden auch verbrauchte Übergaben, widerrufene Freigaben,
Credential-Generationen und bereits beendete Sitzungen gegen maßgebliche Nachweise außerhalb des Restore-Bereichs
abgeglichen. Ein Restore darf keine einmalige Übergabe erneut nutzbar machen.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: ein Worker startet neu. Wenn: die Wiederaufnahmeprüfung erfolgt. Dann: offene Vorgänge werden
  sicher abgeglichen.
- **Boundary:** Gegeben: ein Restore liegt vor einem bereits vollzogenen Entzug. Wenn: die Wiederaufnahmeprüfung
  erfolgt. Dann: die alte Freigabe wird nicht unzulässig wieder eingerichtet.
- **Negative:** Gegeben: maßgebliche Nachweise fehlen. Wenn: die Wiederaufnahmeprüfung erfolgt. Dann: betroffene
  Schreiboperationen bleiben gesperrt.
- **Boundary (zusätzlicher Sicherheitsfall):** Gegeben: Eine bereits verbrauchte Übergabe erscheint nach Restore als
  unverbraucht. Wenn: die Wiederaufnahmeprüfung erfolgt. Dann: keine erneute Ausgabe erfolgt.

**Out-of-Scope:** Rekonstruktion fachlicher Freigaben allein aus Zielzuständen.

---

### LH-FA-18 — Produktunabhängige Integration

**Beschreibung:** Öffentliche produktneutrale Ports und wiederverwendbare Contract-Tests ermöglichen unabhängig
entwickelte und veröffentlichte Adapter. Fähigkeiten, Grenzen, Versionen und konkrete Zielkonfiguration werden vor
produktiver Freigabe nachgewiesen. Sicherheitsrelevante Änderungen erfordern erneute Bewertung. Adaptercode ist
vertrauenswürdiger Bestandteil der Komposition, keine Sandbox. Framework-Releases setzen keine konkreten Produktadapter
voraus. Die Komposition prüft Herkunft, Integrität, Kompatibilität und Freigabe des Adaptercodes sowie die konkrete
Zielkonfiguration. Ein Adapterwechsel übernimmt offene Vorgänge nur bei nachgewiesener sicherer Zuordnung und
kompatiblen Nachweisen; andernfalls bleiben betroffene Vorgänge gesperrt. Contract-Tests ersetzen keinen
Vertrauensnachweis für ausführbaren Adaptercode. Die öffentlichen Verträge ermöglichen unabhängig entwickelte Adapter
für unterschiedliche Fähigkeitsprofile, insbesondere Identitäts-, Ressourcen-, Konto- und Rollenverwaltung,
Grant-Verwaltung, absolute Ablaufdurchsetzung, Sitzungsbeobachtung, Aufzeichnung, Beendigung, Credential-Rotation,
dynamische Credentials, Widerruf, Operationsbegrenzung und Abgleich. Nicht jede Fähigkeit ist für jeden Adapter
verpflichtend; nicht unterstützte erforderliche Fähigkeiten führen zur Abweisung statt zu wirkungslosen
Implementierungen. Eine Komposition betreibt mehrere unterschiedliche Adapter und mehrere Instanzen desselben Adapters
gleichzeitig. Eine Adapterinstanz bedient genau eine Zielinstanz für genau einen Mandanten mit eigener Konfiguration und
eigenen technischen Zugangsdaten; Instanzen verschiedener Adapter dürfen dieselbe Zielinstanz bedienen. Jede Zielbindung
ist ausdrücklich genau einer Adapterinstanz zugeordnet; die Zuordnung wird nicht aus Fähigkeiten oder Zielmerkmalen
abgeleitet. Benötigt ein Grant Fähigkeiten mehrerer Adapter, nutzt er mehrere Zielbindungen. Fehlt die Zuordnung, ist
sie nicht eindeutig oder gehören Adapterinstanz und Zielbindung zu verschiedenen Mandanten, wird die Zielbindung nicht
freigegeben. Fähigkeiten werden je Zielbindung und Operation nachgewiesen. Ausfall, Sperre oder Drift einer
Adapterinstanz wirken nur auf deren Zielbindungen; Ausfall oder Drift einer Zielinstanz wirken auf alle Zielbindungen
dieser Zielinstanz. Operationen werden nicht an eine andere Instanz umgeleitet. Diese Isolation ist logisch; die
Erschöpfung gemeinsamer Ressourcen der Komposition durch Adaptercode ist nicht abgedeckt. Ein Adapter wird über eine
versionsunabhängige, an seine Herkunft gebundene Adapterkennung bestimmt. Von einem Adapter ist in einer Komposition
genau eine Version eingebunden, auch in gemeinsamen Kompositionen mit anderen Domänen; ein Versionswechsel stellt alle
Instanzen dieses Adapters gemeinsam um und folgt den Regeln des Adapterwechsels. Das veröffentlichte Testkit (Technology
Compatibility Kit, TCK) erlaubt externen Adapterprojekten, die für ihre deklarierten Fähigkeiten einschlägigen
gemeinsamen Verträge reproduzierbar zu prüfen. Produktspezifische API-Abbildungen, unterstützte Versionen und reale
Integrationsnachweise liegen bei den Adapterprojekten. Simulierte Ziele belegen Framework-Verhalten, nicht die
tatsächliche Durchsetzung in einem realen Produkt.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: ein unabhängiger konformer Adapter wird eingebunden. Wenn: die Adapterfreigabe oder
  Kompatibilitätsprüfung erfolgt. Dann: die zugesagte Funktion ist ohne Änderung des Frameworks nutzbar.
- **Boundary:** Gegeben: ein Adapterwechsel ändert Fähigkeiten. Wenn: die Adapterfreigabe oder Kompatibilitätsprüfung
  erfolgt. Dann: betroffene Freigaben werden vor weiterer Ausführung erneut bewertet.
- **Negative:** Gegeben: eine erforderliche Fähigkeit ist nicht nachgewiesen. Wenn: die Adapterfreigabe oder
  Kompatibilitätsprüfung erfolgt. Dann: keine entsprechende produktive Freigabe erfolgt.
- **Boundary (zusätzlicher Sicherheitsfall):** Gegeben: Ein Adapterwechsel lässt die Zuordnung eines offenen
  Rotationsvorgangs nicht sicher nachweisen. Wenn: die Adapterfreigabe oder Kompatibilitätsprüfung erfolgt. Dann: keine
  automatische Fortsetzung erfolgt.

- **Happy Path (externer Adapter):** Gegeben: Ein unabhängig entwickelter Credential-Adapter erfüllt die einschlägigen
  Verträge ohne Sitzungsfähigkeiten. Wenn: er mit dem veröffentlichten Testkit geprüft und eingebunden wird. Dann: die
  unterstützten Operationen sind ohne Änderung des Frameworks nutzbar; Sitzungsoperationen werden nicht als unterstützt
  ausgewiesen.
- **Negative (unbelegte Fähigkeit):** Gegeben: Ein Adapter deklariert eine zwingend erforderliche Fähigkeit ohne
  geeigneten Nachweis. Wenn: die produktive Zielbindung freigegeben werden soll. Dann: die betroffene Freigabe wird
  verweigert.
- **Happy Path (Parallelbetrieb):** Gegeben: Vier Adapterinstanzen eines Mandanten sind eingebunden: zwei Instanzen
  desselben Credential-Adapters für die getrennten Zielinstanzen A und B, eine Instanz eines Sitzungsadapters für
  Zielinstanz A und eine Instanz eines weiteren Credential-Adapters für Zielinstanz C. Wenn: Operationen für
  Zielbindungen aller vier Instanzen gleichzeitig ausgeführt werden. Dann: jede Operation wirkt ausschließlich über die
  Instanz ihrer Zielbindung.
- **Negative (Instanzisolation):** Gegeben: Eine Adapterinstanz fällt aus, wird gesperrt oder driftet; ihre Zielinstanz
  bleibt intakt. Wenn: Operationen für Zielbindungen dieser und anderer Instanzen anstehen. Dann: neue Freigaben werden
  nur für Zielbindungen dieser Adapterinstanz verweigert und deren bestehende Zugriffe gemäß Entzugsvorgabe behandelt;
  Zielbindungen anderer Adapterinstanzen, auch auf derselben Zielinstanz, bleiben unberührt, und keine Operation wird an
  eine andere Instanz umgeleitet.
- **Boundary (Zielinstanz):** Gegeben: Eine Zielinstanz, die von zwei Adapterinstanzen bedient wird, driftet. Wenn: neue
  Freigaben geprüft werden. Dann: sie werden für die Zielbindungen beider Adapterinstanzen verweigert; Zielbindungen
  anderer Zielinstanzen bleiben unberührt.
- **Negative (Zuordnung):** Gegeben: Einer Zielbindung ist keine, mehr als eine oder eine mandantenfremde Adapterinstanz
  zugeordnet. Wenn: die Zielbindung freigegeben werden soll. Dann: die Freigabe wird verweigert; es wird keine Instanz
  automatisch gewählt.
- **Negative (Versionsparallelität):** Gegeben: Zwei Versionen eines Adapters mit derselben Adapterkennung sollen in
  einer Komposition eingebunden werden, auch unter abweichendem Artefaktnamen. Wenn: die Kompositionsprüfung erfolgt.
  Dann: die Komposition wird nicht als betriebsbereit ausgewiesen.
- **Negative (Teilumstellung):** Gegeben: Zwei Instanzen eines Adapters sind eingebunden. Wenn: eine neue Version nur
  für eine der beiden Instanzen aktiviert werden soll. Dann: die Umstellung wird abgewiesen; beide Instanzen behalten
  die bisherige Version.

**Out-of-Scope:** Entwicklung und produktspezifische Zertifizierung konkreter Adapter; Isolation gegen
Erschöpfung gemeinsamer Ressourcen der Komposition durch Adaptercode.

---

### LH-FA-19 — Einbettung und Komposition

**Beschreibung:** Open PAM ist als JVM-Bibliothek ohne IAM- oder NET-spezifische Pflichtabhängigkeiten nutzbar. Es
verwendet veröffentlichte BLF-Fähigkeiten und generische Provisionierung; gemeinsame Kompositionen koordinieren Domänen
über dokumentierte Verträge. Eine domänenübergreifende Freigabe wird erst nach Bestätigung aller geforderten
Voraussetzungen als bereit gemeldet; Teilfehler und Entzug bleiben sichtbar. Der Gesamtstatus unterscheidet angefordert,
teilweise bereitgestellt, vollständig bereit, Entzug ausstehend und vollständig entzogen sowie unbekannte Teilzustände.
Eine Bereitmeldung setzt aktuelle Bestätigung aller geforderten Teilvoraussetzungen voraus. Teilfehler führen nur zu
ausdrücklich autorisierten und sicher ausführbaren Kompensationen; fehlgeschlagene Entzüge bleiben sichtbar.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: eine Anwendung bindet PAM ohne IAM und NET ein. Wenn: die Kompositions- und Statusprüfung
  erfolgt. Dann: ein privilegierter Zugriff ist über geeignete Adapter steuerbar.
- **Boundary:** Gegeben: eine gemeinsame Komposition benötigt zusätzlich Netzwerkfreigabe. Wenn: die Kompositions- und
  Statusprüfung erfolgt. Dann: der Zugriff wird erst nach bestätigten Voraussetzungen bereit gemeldet.
- **Negative:** Gegeben: eine erforderliche BLF-Fähigkeit fehlt. Wenn: die Kompositions- und Statusprüfung erfolgt.
  Dann: die betroffene Komposition wird nicht als betriebsbereit ausgewiesen.
- **Boundary (zusätzlicher Sicherheitsfall):** Gegeben: Eine benötigte Netzwerkfreigabe wird nach Bereitmeldung
  entzogen. Wenn: die Kompositions- und Statusprüfung erfolgt. Dann: die Bereitmeldung wird zurückgenommen und die
  autorisierte Schutzmaßnahme ausgelöst.

**Out-of-Scope:** Duplizierung der generischen BLF-Provisionierung.

## 4. Nichtfunktionale Anforderungen und Randbedingungen

### LH-QA-01 — Deklarative Kundenlogik

- **Anforderung:** Keine ausführbaren Kundenskripte in Regeln, Abbildungen oder Entscheidungen.
- **Messmethode:** Negative Tests mit Skripten und ungültigen Ausdrücken; keine Ausführung oder Zielwirkung.

### LH-QA-02 — Mandantentrennung und Autorisierung

- **Anforderung:** Alle fachlichen und technischen Zugriffe sind mandantengebunden und autorisiert; technische
  Identitäten sind dediziert und minimal berechtigt.
- **Messmethode:** Negative Mandanten-, Rechte- und Selbstgenehmigungstests.

### LH-QA-03 — Secret-Schutz

- **Anforderung:** Geschützte Transporte und Secret-Referenzen; keine Secrets in Persistenz des Fachmodells, Aufträgen,
  Logs, Audit, Ereignissen oder Fehlerantworten. Klartextverarbeitung ist auf den autorisierten Übergabepfad begrenzt.
- **Messmethode:** Tests mit markierten Testsecrets einschließlich Fehlerpfaden, Redaction, Zugriffsschutz, Wiederholung
  von Übergaben und Prüfung von Diagnoseausgaben; kein Testsecret außerhalb des autorisierten Übergabepfads.

### LH-QA-04 — Resilienz

- **Anforderung:** Unbekannte Ausgänge, Teilwirkungen, konkurrierende Vorgänge, Lease-Verlust und Restore werden ohne
  falsche Erfolgsmeldung oder unsichere Wiederholung behandelt.
- **Messmethode:** Reproduzierbare Fehlereinjektion einschließlich verspäteter Wirkung, konkurrierender Rotation,
  unbekannter Credential-Ausgabe und fehlender Nachweise.

### LH-QA-05 — Zeitliche Sicherheitsgrenzen

- **Anforderung:** Zeitfenster verwenden eine vertrauenswürdige Zeitgrundlage. Bei unklarer Zeitlage keine neue
  zeitkritische Freigabe; zugesicherte harte Ablaufgrenzen sind auch bei Framework-Ausfall nachzuweisen.
- **Messmethode:** Tests mit Zeitabweichung, Neustart, Ausfall und Ablauf an geeigneten Zieladaptern.

### LH-QA-06 — Architektur und Unabhängigkeit

- **Anforderung:** Keine IAM-/NET-Pflichtabhängigkeit, keine Modulzyklen, keine Produktclients im fachlichen Kern. Keine
  zweite generische Provisionierungsengine; fachliche PAM-Entscheidungen bleiben außerhalb generischer BLF-Mechanismen
  und produktspezifischer Adapter.
- **Messmethode:** Abhängigkeitsprüfung und unabhängiger Consumer-Test.

### LH-QA-07 — Veröffentlichungsqualität

- **Anforderung:** Versionierte unveränderliche Bibliotheken mit dokumentierten APIs, kompatiblen BLF-Abhängigkeiten,
  Lizenz- und SBOM-Nachweisen.
- **Messmethode:** Maven-/Gradle-Consumer-, API-, Metadaten- und SBOM-Prüfung.

### LH-QA-08 — Adapterkonformität

- **Anforderung:** Framework-Nachweis durch simulierte PAM-Ziele und reproduzierbare Contract-Tests; reale Sicherheits-
  und Integrationsnachweise je externem Adapter und freigegebener Zielkonfiguration. Der Framework-Nachweis umfasst den
  gleichzeitigen Betrieb mehrerer Adapter und Adapterinstanzen. Simulation allein ist kein produktiver
  Sicherheitsnachweis.
- **Messmethode:** Unabhängig entwickelter Testadapter gegen das veröffentlichte TCK, positive und negative Tests je
  Fähigkeitsprofil, ein Lauf mit mindestens zwei unterschiedlichen Adaptern und zwei Instanzen desselben Adapters
  gleichzeitig sowie produktspezifische Nachweise vor produktiver Freigabe. Framework-Release und produktive
  Zielbindung sind getrennte Nachweise.

### LH-QA-09 — Beobachtbarkeit und Datenschutz

- **Anforderung:** Auftragszustände, Exposition, Fehler und Fristüberschreitungen sind sichtbar. Audit- und
  Aufzeichnungsmetadaten unterliegen Zugriffsschutz, Datenminimierung und festgelegten Aufbewahrungsregeln.
- **Messmethode:** Tests für Eskalation, Zugriffsschutz, Manipulationserkennung, Nachweisausfall, Löschung nach Frist
  und Redaction.

### LH-QA-10 — Betriebsgrenzen

- **Anforderung:** Für produktive Freigabe sind messbare Lastprofile, Reaktionszeiten, Entzugs- und Eskalationsfristen
  sowie zulässige Ausfallzeiten festgelegt. Je produktiver Komposition sind maximale Entzugs- und Eskalationsfristen,
  zulässige Zeitabweichung, maximale Nachweisalter und Lastprofil als positive messbare Werte vor Freigabe festzulegen.
  Ohne Werte keine produktive Freigabe. Die verbindlichen Framework-Referenzwerte für Release-Lasttests bleiben vor
  Annahme durch den Auftraggeber festzulegen; keine universelle Echtzeitgarantie.
- **Messmethode:** Last- und Ausfalltests gegen die festgelegten Grenzwerte; Überschreitungen werden gemeldet.

### LH-RB-01 — Plattform

- **Art:** technisch
- **Vorgabe:** Kotlin/JVM und veröffentlichte BLF-Artefakte; kein verpflichtender Server, Broker oder Cluster für den
  fachlichen Kern.
- **Nachweis:** Unabhängiger In-Process-Consumer-Test.

### LH-RB-02 — Generische Provisionierung

- **Art:** technisch
- **Vorgabe:** Kompatible veröffentlichte BLF-Provisionierung ist Voraussetzung für produktive Sollzustandsausführung.
- **Nachweis:** Abhängigkeitsgraph und Contract-Tests.

### LH-RB-03 — Externe Systeme

- **Art:** technisch
- **Vorgabe:** Dokumentierte Schnittstellen, nachgewiesene Fähigkeiten und vertrauenswürdige Adapter; keine konkreten
  Produkte als Framework-Release-Voraussetzung.
- **Nachweis:** Adapterkonformität und Freigabenachweis je produktiver Zielbindung.

### LH-RB-04 — Lizenz und Datenschutz

- **Art:** rechtlich
- **Vorgabe:** Open PAM wird unter der MIT-Lizenz veröffentlicht. Aufbewahrungsfristen sind vor produktiver Nutzung
  festzulegen.
- **Nachweis:** Lizenzprüfung und dokumentierte Datenschutzvorgaben.

## 5. Globale Out-of-Scope-Punkte

- Eigener Secret Vault, Authentisierungsdienst, SSH-/RDP-Proxy oder Aufzeichnungsspeicher.
- Vollständige IAM- oder Netzwerkverwaltung.
- Entwicklung konkreter Produktadapter und deren produktspezifische Zertifizierung.
- Globale Garantien über unbekannte Zugriffswege oder bereits kopierte Credentials.
- Systemübergreifende Atomarität und pauschale Exactly-once-Garantien.
- Duplizierung der generischen BLF-Provisionierung.

## 6. Glossar

| Begriff                 | Bedeutung im Lastenheft                                                                       |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| PAM                     | Privileged Access Management                                                                  |
| BLF                     | Business Logic Framework                                                                      |
| JIT                     | Just-in-Time Access: zeitlich begrenzter privilegierter Zugriff                               |
| JEA                     | Just Enough Access: sachlich begrenzter privilegierter Zugriff                                |
| Credential              | Zugangsnachweis, etwa Passwort, Token oder Schlüssel                                          |
| AccessGrant             | Fachlich autorisierte privilegierte Berechtigung; kein Nachweis ihrer technischen Wirksamkeit |
| EffectiveAccess         | Beobachtete oder nachgewiesene effektive Rechte mit Umfang und Aktualität                     |
| CredentialLease         | Nicht geheime Referenz auf eine zeitlich begrenzte Credential-Berechtigung                    |
| Capability              | Kontextbezogen nachgewiesene technische Fähigkeit einer Zielbindung                           |
| TCK                     | Wiederverwendbares Testkit zum Nachweis öffentlicher Adapterverträge                          |
| Rotation                | Kontrollierter Wechsel eines Credentials                                                      |
| Session                 | Privilegierte Sitzung in einem externen System                                                |
| Break Glass             | Vorab geregelter Notfallzugriff                                                               |
| Zielbindung             | Autorisierte Verbindung mit begrenztem Verwaltungsumfang                                      |
| Zielinstanz             | Betriebene Ausprägung eines Zielsystems (PamTargetSystem), etwa ein bestimmter Cluster        |
| Adapterinstanz          | Konfigurierte Ausprägung eines Adapters für genau eine Zielinstanz und einen Mandanten        |
| Adapterkennung          | Versionsunabhängige, an die Herkunft gebundene Identität eines Adapters                       |
| Komposition             | Zusammenstellung von Open PAM, BLF-Fähigkeiten, Adapterinstanzen, optional weiteren Domänen   |
| Drift                   | Abweichung des beobachteten Zustands von der Vorgabe                                          |
| Verbleibende Exposition | Nicht nachweislich entzogener privilegierter Zugriff                                          |
| Quarantäne              | Zustand, der unsichere automatische Fortsetzung verhindert                                    |

## 7. Historie

| Version | Datum      | Änderung                     | Verweis |
| ------- | ---------- | ---------------------------- | ------- |
| 0.1.0   | 2026-12-12 | Initialer fachlicher Entwurf | —       |
