# Review-Report: SecretProvider des Connectors und ADR-0001 — 2026-12-24

**Review-Art:** Plan und ADR — Nachprüfung der Korrekturen zu F-581 bis F-584 in Spezifikation, Architektur und
[ADR-0001](../plan/adr/0001-modulschnitt.md), gegen Vertrag, Lastenheft und die Hard Rules.

**Gegenstand** (Zweig `adr-0001-abgleich`, Basis `5b3d243`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `9f03d2cc12e3e3f86a4461a69dc1a08036eff10fd086b516c8be6ca6b5634085` |
| `spec/architecture.md` | `77fa1b7b7eb8f6b6124e526de60d901b5376a114a42fcba4b42567acdf92bcb7` |
| `spec/specification.md` | `e1c7e754c767b929938aca03ff11234ef6ffedfc11e799f00f83a72fb05ad878` |

**Vertrag:** open-iam `061dc64fe`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-adr-0001-schlusspruefung` und der Prüfauftrag samt der Entscheidung des Users
- `spec/lastenheft.md`; `AGENTS.md`; aus open-iam `SPEC-095` f), `SPEC-357` Nr. 2, `SPEC-674` Nr. 1, `SPEC-678` Nr. 1
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-581 | behoben | Der Connector erhält einen eigenen `SecretProvider` vom Betreiber, wie der User entschieden hat. Reste: F-585, F-586 |
| F-582 | behoben | `ARC-014` nennt den Adapter im Auftrag der BLF |
| F-583 | behoben | `probeSecrets` und die Zugänge des Adapters sind an `ARC-002`, in `SPEC-005` und in `SPEC-043` genannt |
| F-584 | behoben | Architektur und ADR sagen „bei einer Herausgabe“ |

## Die Fragen des Auftrags

- **Stimmt die Regelung mit dem Vertrag überein?** Ja. `SPEC-095` f) beschreibt einen Port, den die Anwendung umsetzt;
  eine auf einen Adapter beschränkte Umsetzung ist zulässig. Nach `SPEC-678` Nr. 1 enthält die `TargetSession` allein
  Referenzen, aufgelöst je Versuch. `SPEC-674` Nr. 1 a) bleibt gewahrt: Der `SecretProvider` kommt vom Betreiber und
  ist ein Typ aus `blf-api`; über das Vertragsmodul liest der Connector weiterhin kein Geheimnis.
- **Passt ADR Nr. 5 noch?** In der Sache ja. Der Wortlaut nennt nur einen von zwei Wegen (F-586).
- **Ist die ADR weiterhin annahmereif?** Ja. Den Halbsatz aus F-586 sollte sie vor der Annahme noch erhalten, weil sie
  danach unveränderlich ist.

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| Auftrag der BLF, Connector löst die Referenz der Session auf | Eigener `SecretProvider`, kein Wert über PAM: geht auf |
| Umgebungsabfrage und Wechsel | `SecretProvider` von PAM, nur für den laufenden Aufruf: geht auf |
| Adapter ohne Connector | Braucht nur den von PAM: geht auf |
| Adapter fragt nach der Referenz eines anderen Adapters | Beide lehnen ab, sofern der Betreiber richtig beschränkt: geht auf |
| Betreiber ordnet im Betrieb eine neue Referenz zu | Nur bei mitgeführter Beschränkung: F-585 |
| Neuer Wert hinter derselben Referenz | Wirkt ab dem nächsten Versuch: geht auf |
| Betreiber gibt dem Connector keinen `SecretProvider` | Fällt erst mit dem ersten Auftrag auf: F-586 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-585 | LOW | **Ergänzung.** Die Beschränkung muss **Änderungen im Betrieb folgen**. Der Betreiber kann einer Bindung jederzeit eine andere Referenz zuordnen, und Bindungen entstehen auch nach dem Start. Der `SecretProvider` wird aber nur beim Erzeugen übergeben. Fall: Er wird mit der Liste der Referenzen vom Start gebaut. Nach einem Wechsel der Referenz löst er die neue nicht auf, und jeder Auftrag der Bindung scheitert als `RETRYABLE`, auch jeder Entzug, bis die Anwendung neu startet. | `LH-FA-10`; `open-iam:SPEC-357` Nr. 2 b), `open-iam:SPEC-095` f) (2) | `spec/specification.md` · „Der Betreiber beschränkt ihn auf die Referenzen, die er den Bindungen dieses Adapters zugeordnet hat“ (Z. 1913); `spec/specification.md` · „`revision` steigt mit jedem Wechsel einer Referenz“ (Z. 1752) | In `SPEC-005` ergänzen: „Maßgeblich ist die Zuordnung zum Zeitpunkt der Auflösung, auch für später angelegte Bindungen und geänderte Referenzen.“ | Beschränkung veraltet |
| F-586 | LOW | **Ergänzung.** Es gibt jetzt zwei `SecretProvider`, die der Betreiber bereitstellt: einen für PAM, den PAM für seine eigenen Aufrufe begrenzt, und einen für den Connector. „Einbindung“ nennt nur den zweiten, ADR Nr. 5 nur „den `SecretProvider`“. Falsch ist die ADR nicht, denn gemeint ist der für PAM, und den anderen beschreibt sie in den Konsequenzen. Wer nur Nr. 5 liest, kann aber einen für beides halten. Offen ist auch, was gilt, wenn einer fehlt. Fall: Der für den Connector fehlt; die Anwendung startet, und erst die Aufträge scheitern. | `LH-FA-19`; `open-iam:SPEC-095` f) (2) | `spec/specification.md` · „Einem Adapter mit Connector gibt er beim Erzeugen auch den `SecretProvider` für die Aufträge der BLF“ (Z. 451); `spec/specification.md` · „Außerdem bindet er die `TransportSecurityFactory` der BLF ein“ (Z. 452); `docs/plan/adr/0001-modulschnitt.md` · „Außerdem bindet die Anwendung die Umsetzung der `TransportSecurityFactory`, den `SecretProvider`“ (Z. 87) | ADR Nr. 5: „den `SecretProvider` für Aufrufe von PAM“ und „Einem Adapter mit Connector gibt sie beim Erzeugen einen eigenen für die Aufträge der BLF.“ „Einbindung“: „Außerdem bindet er die `TransportSecurityFactory` der BLF und den `SecretProvider` für Aufrufe von PAM ein; fehlt eines davon, …“ Für den des Connectors: „Fehlt er, scheitern die Aufträge der BLF; PAM kann das beim Start nicht erkennen.“ | Zwei Wege, einer genannt |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-587 | INFO | **Ergänzung.** In Architektur §6 löst der Adapter „die Zugänge … über den Zugang auf, den ihm der Betreiber gibt“. Das Wort steht für zwei verschiedene Dinge, für Zugangsdaten und für den Weg zum Credential-Dienst. Klarer: „… löst der Adapter selbst beim Credential-Dienst auf, über den Anschluss, den ihm der Betreiber gibt; …“. | `ARC-014` | `spec/architecture.md` · „über den Zugang auf, den ihm der Betreiber gibt“ (Z. 390) | Ein Wort, zwei Bedeutungen |

## Fragen an den User

Keine.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Entscheidung des Users | Steht in Spezifikation und ADR gleich, samt der Grenze, dass PAM die Beschränkung nicht prüfen kann |
| Klartext in allen Dokumenten | Spezifikation, Architektur und ADR sagen für jeden Weg dasselbe; das Lastenheft steht nicht entgegen |
| Modulkanten | Keine neue Kante: `SecretProvider` und `SecretRef` liegen in `blf-api` |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen |

## Nicht geprüft

- Alles außerhalb der Korrekturen, außer wo eine Änderung darauf wirkt.
- Stände von open-iam nach `061dc64fe`; ein Build.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 2 |
| INFO | 1 |

## Verdikt

Kein Fehler, der den Commit hindert. F-585 und F-586 sind je ein bis drei Sätze und sollten mitgehen, in der ADR vor
der Annahme. F-587 ist freigestellt.
