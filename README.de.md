# Open PAM

[English](README.md) | **Deutsch**

Open PAM ist ein quelloffenes, einbettbares Framework für Privileged Access Governance, derzeit in der
Spezifikationsphase. Es soll privilegierte Zugriffe von Menschen und Workloads auf externe Ressourcen steuern:
befristete und sachlich begrenzte Rechte, den Lebenszyklus von Credentials, Sitzungen und Notfallzugriffe. Im
Mittelpunkt steht die Frage, wer wofür und wie lange privilegiert zugreifen darf. Secrets aufzubewahren oder Sitzungen
selbst zu vermitteln gehört nicht dazu. Geplant ist eine Bibliothek für Kotlin/JVM-Anwendungen; ein eigener Server ist
für den fachlichen Kern nicht nötig.

Open PAM gehört zu IDA (Identity Driven Architecture).

> **Stand: Spezifikationsphase. Es gibt noch keinen Code und kein Release.** Das Lastenheft liegt als Entwurf vor. Die
> Spezifikation ist für die Einbindung, Aktualisierung und Ablösung von Adaptern und für den Wechsel von Passwörtern und
> Schlüsseln ausgearbeitet, für die übrigen Anforderungen noch nicht. Alle Fähigkeiten unten beschreiben das Ziel. Die
> Projektdokumente sind auf Deutsch verfasst.

## Warum Open PAM?

Ein Administratorkonto zeigt, was jemand darf, aber oft nicht, wer es genehmigt hat, wofür und wie lange. Und ist ein
Recht entfernt, kann eine Sitzung noch laufen oder ein Credential noch gelten. Open PAM soll beide Lücken schließen:
Jede verwaltete privilegierte Berechtigung geht auf eine fachliche Entscheidung zurück, und ein Entzug gilt erst als
vollständig, wenn alle geforderten Maßnahmen nachgewiesen sind.

## Kerngedanke

1. **Freigeben:** Eine Berechtigung (AccessGrant) beschreibt Subjekt, Ressource, Privilegien, Zweck, Zeitfenster und
   Bedingungen wie MFA oder Sitzungsaufzeichnung. Sie wird beantragt und nach konfigurierbaren Regeln genehmigt.
2. **Ableiten:** Aus gültigen Berechtigungen entstehen eindeutige Vorgaben für die Zielsysteme. Die Genehmigung bleibt
   unabhängig vom eingesetzten Produkt.
3. **Umsetzen:** Austauschbare Adapter stellen Rechte, Credentials und Sitzungen über externe Systeme bereit.
   Durchgesetzt werden die Grenzen dort, nicht in Open PAM.
4. **Verifizieren:** Eine Genehmigung oder eine erfolgreiche API-Antwort beweist noch keinen wirksamen Zugriff.
   Bereitstellung und Entzug zählen erst, wenn sie im Zielsystem nachgewiesen sind.

Im Zweifel wird kein neuer Zugriff freigegeben: Kann ein Ziel eine geforderte Grenze nicht nachweislich durchsetzen,
etwa einen harten Ablauf, wird die Freigabe verweigert statt abgeschwächt.

## Was es können soll

- **Modell:** Identitäten, privilegierte Konten, Ressourcen, Privilegien und Zielbindungen als typisierte,
  mandantengebundene Objekte
- **Governance:** Anträge mit Genehmigung, Funktionstrennung, Widerruf und Rezertifizierung
- **Regeln:** deklarative, versionierte Kundenregeln; ausführbarer Kundencode wird abgewiesen
- **Just-in-Time und Just Enough Access:** Rechte nur im genehmigten Zeitfenster und Umfang
- **Credentials:** Herausgabe, Rotation und Widerruf über externe Credential-Dienste; Open PAM speichert nur Referenzen
  und nicht geheime Metadaten
- **Sitzungen:** Autorisierung, Beobachtung und, wo das Ziel es nachweislich kann, Aufzeichnung und Beendigung über
  externe Vermittler
- **Notfallzugriff:** vorab autorisierte Break-Glass-Wege mit begrenztem Umfang und nachträglicher unabhängiger Prüfung
- **Entzug:** Rechte, Credentials und Sitzungen getrennt betrachtet; was nicht nachweislich entzogen ist, wird als
  verbleibende Exposition gemeldet und eskaliert
- **Bestand und Drift:** Abweichungen erkennen; Fremdbestand melden, nicht eigenmächtig verändern
- **Audit und Betrieb:** nachvollziehbare Entscheidungskette ohne Secrets, sichere Wiederaufnahme nach einem Restore

Nicht dazu gehören ein eigener Secret Vault, ein Authentisierungsdienst, ein SSH- oder RDP-Proxy, ein Speicher für
Sitzungsaufzeichnungen sowie die vollständige Identitäts- oder Netzwerkverwaltung. Bereits kopierte Credentials kann
Open PAM nicht zurückholen. Umfang und Grenzen legt das [Lastenheft](spec/lastenheft.md) fest.

## Einordnung

- **BLF (Business Logic Framework):** die fachdomänenneutrale Grundlage. Open PAM setzt dessen generische
  Provisionierung voraus und baut keine eigene. Deren Vertrag ist festgelegt; ein veröffentlichtes Artefakt, das ihn
  vollständig umsetzt, steht noch aus. Bis dahin gibt Open PAM keine Zielbindung frei.
- **[Open IAM](https://github.com/ida-open/open-iam) und [Open NET](https://github.com/ida-open/open-net):** keine
  Abhängigkeiten. Eine Anwendung soll sie mit Open PAM kombinieren oder Open PAM allein nutzen können.
- **Zieladapter:** entstehen in eigenen Projekten gegen öffentliche Portverträge. Open PAM soll dafür ein Testkit
  liefern und das eigene Verhalten gegen simulierte Ziele nachweisen, aber keine Adapter für konkrete Produkte
  enthalten.

## Stand des Projekts

- Das [Lastenheft](spec/lastenheft.md) ist ein Entwurf (Version 0.1.0) und nicht abgenommen. Offen sind unter anderem
  die Referenzwerte für Lasttests und die Aufbewahrungsfristen.
- Die [Spezifikation](spec/specification.md) arbeitet zwei Themen aus: wie Adapter eingebunden, aktualisiert und
  abgelöst werden (`LH-FA-18`), und wie Passwörter und Schlüssel verwalteter Konten gewechselt werden (`LH-FA-07`). Die
  übrigen Anforderungen fehlen dort noch.
- Die [Architektur](spec/architecture.md) beschreibt Komponenten, Schichten, Abläufe und Fehlerverhalten.
- Der Modulschnitt liegt als [Vorschlag](docs/plan/adr/0001-modulschnitt.md) vor; angenommen ist noch keine
  Architekturentscheidung.
- Die [Roadmap](docs/plan/planning/in-progress/roadmap.md) ist noch eine unausgefüllte Vorlage.
- `make gates` prüft die benötigten Werkzeuge, die Dokumente und die Integrität der mitgelieferten Regeln und Vorlagen
  für den Entwicklungsprozess (`.harness/baseline/`). Gates für Code gibt es noch nicht.

## Mitarbeiten

Gebraucht wird Linux (x86_64 oder arm64) mit `bash` ab 4.0, `git`, GNU `make`, `sha256sum`, `curl` und `tar`. Die
folgenden Schritte brauchen kein Docker.

```bash
make dcheck-fetch    # holt das Prüfwerkzeug für die Dokumente, braucht einmalig Netz
make hooks-install   # aktiviert den commit-msg-Hook
make gates           # läuft ohne Netz
```

Jede Commit-Message muss die betroffene Anforderung oder Architekturentscheidung nennen, etwa `LH-FA-01` aus dem
Lastenheft; der Hook prüft, ob eine Kennung vorhanden ist. Regeln und Arbeitsweise stehen in
[`AGENTS.md`](AGENTS.md) und [`harness/README.md`](harness/README.md), alle Targets zeigt `make help`.

Beide README-Fassungen haben denselben Inhalt und werden gemeinsam geändert.

## Lizenz

[MIT](LICENSE)
