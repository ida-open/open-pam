# Review-Report: ADR-0001 Modulschnitt, Nachprüfung — 2026-12-24

**Review-Art:** ADR — Nachprüfung von [ADR-0001](../plan/adr/0001-modulschnitt.md) zu F-564 bis F-572, gegen Vertrag,
Lastenheft, Spezifikation, Architektur und die Hard Rules.

**Gegenstand** (Zweig `adr-0001-abgleich`, Basis `5b3d243`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `500c0aa72e09f88208d203ef66833726fff9547bcae192e72ac87dec08e22127` |
| `spec/architecture.md` (Bezug, seit dem Vorreport unverändert) | `c3a914070a8ad59d63ed5c16936b3a45ce563d8f718558f0d559e5312d6f874d` |

**Vertrag:** open-iam `061dc64fe`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-adr-0001-abgleich` und der Prüfauftrag samt den bewussten Abweichungen
- `spec/lastenheft.md`, `spec/specification.md`, `spec/architecture.md`; `AGENTS.md`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-564 | behoben | Eigenes Testmodul mit `blf-security`; Annahme und Trigger stehen da. Rest im Kontext: F-574 |
| F-565 | behoben | Der Einstieg der Komposition liegt im Kern. Die Abweichung trägt. Rest: F-575 |
| F-566 | in der ADR behoben | Der Ort steht fest, die Aussage stimmt mit `SPEC-043`. Sie widerspricht jetzt Architektur §6: F-573 |
| F-567 | behoben | `SecretProvider`, Bericht der Initialisierung und fehlende Adapterquelle sind genannt |
| F-568 | behoben | Aufzählung und Quellen stimmen mit `open-iam:SPEC-674` und `open-iam:SPEC-678` überein |
| F-569 | teilweise | `Schärft` nennt `ARC-010`. Die übrigen Stellen der Architektur sind eine Lücke, kein Widerspruch |
| F-570 | behoben | Annahme im Kontext und Trigger |
| F-571 | behoben | Beide Verträge sind genannt. Rest: F-577 |
| F-572 | behoben | Links und Geschichte stimmen |

## Die Fragen des Auftrags

- **Trägt der Einstieg der Komposition im Kern?** Ja. Der Kern hat die Kante auf `open-pam-adapter-api`, die Architektur
  zeigt „Anwendung nach Kern“, und §6 lässt die Angaben des Betreibers schon heute direkt zu `ARC-005` gehen. `LH-FA-19`
  verlangt kein bestimmtes Modul. Nr. 1 steht nicht entgegen, wenn der Einstieg die interne Schnittstelle nicht nennt
  (F-575). Adapter sehen den Kern weiterhin nicht.
- **Widerspricht die ADR der Architektur ohne die weiteren Stellen zu F-569?** Nein, das ist nur eine Lücke. `ARC-001`,
  `ARC-010` und „Tests“ sagen nichts Gegenteiliges, und §2 und §6 nennen die Adapterquelle an `ARC-010` bereits. Ein
  Widerspruch besteht an anderer Stelle, in §6 beim Klartext (F-573).
- **Passen Kontext, Nr. 6, Konsequenzen und Fitness Function zusammen?** Nr. 6, Konsequenzen und Fitness Function ja,
  der Kontext nicht (F-574).
- **Ist der `SecretProvider` im Kern mit „nie den Kern“ vereinbar?** Nein (F-573). Für die nur lesenden Zugänge sagt §6
  dagegen selbst, dass `ARC-005` sie auflöst.

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-573 | MEDIUM | **Fehler: ADR und Architektur widersprechen sich beim Klartext.** Nach der ADR reicht der Kern den Wert im `SecretProvider` an den laufenden Aufruf durch. Architektur §6 sagt, der Klartext kreuzt bei einem Wechsel „nie den Kern“. Beides zugleich geht nicht: Die Umsetzung von PAM ruft `resolve` beim `SecretProvider` des Betreibers auf und gibt den Wert zurück, er liegt also kurz im Kern. Fall: Der Implementer folgt der ADR, und das Review weist den Code mit der höherrangigen Architektur ab. Den Satz der ADR habe ich in F-566 selbst vorgeschlagen und §6 dabei nicht geprüft. Das Lastenheft verbietet das Durchreichen nicht; es untersagt Secrets in Persistenz, Aufträgen, Logs, Audit, Ereignissen und Fehlern. | `LH-QA-03`; `SPEC-043`; `ARC-014` | `docs/plan/adr/0001-modulschnitt.md` · „reicht den Wert darin nur an den laufenden Aufruf durch“ (Z. 126); `spec/architecture.md` · „zum Ziel, nie den Kern“ (Z. 384) | Architektur §6 berichtigen: „… vom Credential-Dienst zum Adapter und vom Adapter zum Ziel. Der Kern reicht ihn dabei nur an den laufenden Aufruf durch; er speichert, verwendet und protokolliert ihn nicht.“ Dazu `Schärft` um architecture.md §6 ergänzen. Entscheidung: Frage 1 | Vertrauensgrenze |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-574 | LOW | **Fehler im Wortlaut.** Der Kontext nennt als Vorgabe, ein Adapter sei „allein mit veröffentlichten Verträgen und dem Testkit“ prüfbar. Nr. 6, Konsequenzen und Fitness Function verlangen jetzt zusätzlich `blf-security`; diese drei passen zueinander. `LH-QA-08` sagt nicht „allein“, sondern verlangt einen unabhängig entwickelten Testadapter gegen das veröffentlichte Testkit. Die Vorgabe ist also enger als das Lastenheft, und die Entscheidung verfehlt sie. | `LH-QA-08` | `docs/plan/adr/0001-modulschnitt.md` · „ein unabhängig entwickelter Adapter ist allein mit veröffentlichten Verträgen und dem Testkit prüfbar“ (Z. 37) | „ein unabhängig entwickelter Adapter ist gegen das veröffentlichte Testkit prüfbar, ohne den Kern von Open PAM (`LH-QA-08`)“ | Vorgabe zu eng |
| F-575 | LOW | **Ergänzung.** Der öffentliche Einstieg im Kern nimmt auch `open-pam-provisioning` auf, sagt Nr. 5 aber nicht. Der Typ dafür ist nach Nr. 1 die interne Schnittstelle, und die gehört nicht zum öffentlichen Vertrag. Eine öffentliche Signatur, die sie nennt, bindet sie trotzdem. Offen ist auch, woher die Anwendung `ConnectorBinding` und `ConnectorAdmission` für die BLF bekommt; der Kern darf sie nicht liefern, weil er nur Datentypen der BLF-Provisionierung verwendet. | `LH-FA-19`; `open-iam:SPEC-678` Nr. 1 | `docs/plan/adr/0001-modulschnitt.md` · „Der Einstieg dafür liegt in `open-pam-core` und gehört zum“ (Z. 79); `docs/plan/adr/0001-modulschnitt.md` · „sichtbar, gehört aber nicht zum öffentlichen Vertrag“ (Z. 65) | Nr. 5 ergänzen: „Auch `open-pam-provisioning` hat einen öffentlichen Einstieg: Er nimmt den Kern entgegen, verbindet sich mit dessen interner Schnittstelle und liefert der Anwendung, was sie in die BLF einbindet.“ So nennt keine öffentliche Signatur die interne Schnittstelle | Zweiter Einstieg fehlt |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-576 | INFO | **Ergänzung.** Nicht gesagt ist, ob die Kantenregel auch für Tests von Open PAM selbst gilt. Der gleichzeitige Betrieb mehrerer Adapter braucht Kern, Anbindung, `blf-provisioning`, einen Testadapter und eine Umsetzung der `TransportSecurityFactory`. Ein Satz genügt: „Die Tabelle gilt für die Hauptquellen; Testaufbauten von Open PAM liegen außerhalb der fünf Module und dürfen `blf-security` und `blf-provisioning` verwenden.“ | `LH-QA-08` | `docs/plan/adr/0001-modulschnitt.md` · „Den gleichzeitigen Betrieb mehrerer Adapter prüft Open PAM selbst“ (Z. 90); `docs/plan/adr/0001-modulschnitt.md` · „Zwischen Modulen nur die direkten Kanten der Tabelle oben“ (Z. 139) | Geltung für Tests |
| F-577 | INFO | **Ergänzung.** Die Verträge für dynamische Credentials „brauchen keine“ weitere Kante. Das stimmt für den Vertrag selbst. Auch ein dynamisches Credential muss aber den Empfänger erreichen und nutzt dafür den noch offenen Übergabepfad. Klarer: „brauchen neben dem Übergabepfad keine“. | `LH-FA-06`; `SPEC-003` | `docs/plan/adr/0001-modulschnitt.md` · „sie gehören voraussichtlich zu `open-pam-adapter-api` und brauchen keine“ (Z. 130) | Bezug unklar |

## Fragen an den User

1. **Darf der Klartext bei einem Wechsel kurz durch den Kern laufen?** Er wird dort weder gespeichert noch verwendet.
   - (a) Ja: Architektur §6 wird berichtigt. Empfehlung, denn `SPEC-043` verlangt den begrenzten `SecretProvider`, und
     Adapter und PAM laufen ohnehin im selben Prozess.
   - (b) Nein: Der Adapter erhält den `SecretProvider` des Betreibers direkt. Dann entfällt die Begrenzung auf den
     laufenden Aufruf, und `SPEC-043` ist zu ändern.
2. **Sollen `ARC-001`, `ARC-010` und der Absatz „Tests“ jetzt nachgezogen werden?** Für die Annahme ist es nicht nötig.
   Empfehlung: zusammen mit Frage 1 erledigen, weil §6 ohnehin zu ändern ist.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Tabelle und Architektur §2 | Gleich; die engere Importregel „keine Ports und Schnittstellen“ ist mit allen genannten Typen erfüllbar |
| Annahmen zu open-iam | Als Annahmen kenntlich, je mit Trigger; der Schnitt bleibt auch, wenn eine nicht zutrifft |
| MADR-Form, Status, Index, Links | In Ordnung; Status `Proposed`, der Index braucht keine Änderung |

## Nicht geprüft

- Ein Build; Module gibt es noch nicht.
- Stände von open-iam nach `061dc64fe`.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 1 |
| LOW | 2 |
| INFO | 2 |

## Verdikt

Annahmereif, sobald F-573 entschieden und in ADR und Architektur gleich beschrieben ist. F-574 und F-575 sind je ein
bis zwei Sätze und sollten vor der Annahme mitgehen; F-576 und F-577 sind freigestellt.
