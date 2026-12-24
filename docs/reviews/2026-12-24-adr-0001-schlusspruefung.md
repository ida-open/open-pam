# Review-Report: ADR-0001 Modulschnitt, Schlussprüfung — 2026-12-24

**Review-Art:** ADR — Schlussprüfung zu [ADR-0001](../plan/adr/0001-modulschnitt.md), eng begrenzt auf die Korrekturen
zu F-578 bis F-580 und den Weg des Klartexts in allen Dokumenten.

**Gegenstand** (Zweig `adr-0001-abgleich`, Basis `5b3d243`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `c6dd56902d0eb8e25af246a95eba759d2f362e380b68ac9e5ed2744bda7e5171` |
| `spec/architecture.md` | `f5ba1f1b02b5b56be2b1bd818e18a443b5e6f545999dde4e5bde554a0cc0882a` |
| `spec/specification.md` | `783bffc5f06dce6d996f5bbff54f83033087c3a59c0ea4d6218eb7e44409b5e4` |

**Vertrag:** open-iam `061dc64fe`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-adr-0001-zweitpruefung` und der Prüfauftrag samt der Freigabe des Users zum Wortlaut
- `spec/lastenheft.md`; `AGENTS.md`; aus open-iam `SPEC-678` Nr. 1, `SPEC-095` f) und der Datenfluss `DF-30`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-578 | behoben | Der Grundsatz sagt, was PAM nicht tut, und nennt das Durchreichen als autorisierten Weg |
| F-579 | behoben | `ARC-002`, `ARC-014` und der Ablauf stimmen für den Wechsel. Der Pfeil in §1 bleibt zu Recht; mein Vorschlag, ihn zu entfernen, war falsch. Reste: F-582, F-583 |
| F-580 | behoben | Nr. 5 nennt die Rückrichtung der Ports |

## Die Fragen des Auftrags

- **Stimmt die Begründung für den Pfeil „Adapter -.-> Secrets“?** Ja. Die `TargetSession` trägt allein Referenzen, und
  open-iam beschreibt den Weg als „Connector → Port `SecretProvider` → Secret-Verwaltung“ (`DF-30`). Der Pfeil bleibt.
  Dabei fällt aber auf, dass PAM nirgends sagt, welchen `SecretProvider` der Connector erhält (F-581).
- **Sagen alle Dokumente zum Klartext dasselbe?** Für den Wechsel ja. Für die anderen Wege nicht ganz: siehe Tabelle.

## Wege des Klartexts

| Weg | Wer löst auf | Ergebnis |
|---|---|---|
| Neues und altes Credential beim Wechsel | Kern für den laufenden Aufruf | Spezifikation, Architektur und ADR gleich |
| Eigener Zugang des Adapters beim Wechsel (`secrets`) | ebenso | In `SPEC-043` geregelt, an `ARC-002` nicht genannt: F-583 |
| Lesende Zugänge (`probeSecrets`) | ebenso | Wortlaut ungenau: F-583 |
| Schreibende Zugänge der `TargetSession` | Connector | Herkunft des `SecretProvider` fehlt: F-581; Architektur nennt die BLF: F-582 |
| Herausgabe an einen Empfänger | offen | Überall als offen benannt; Bezeichnung: F-584 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-581 | MEDIUM | **Fehler: Der Connector kann seine Zugangsdaten mit dem beschriebenen `SecretProvider` nicht auflösen.** Die `TargetSession` enthält allein Referenzen, und der Connector löst sie über den Port `SecretProvider` auf. PAM übergibt dem Adapter beim Erzeugen aber nur einen, der eine Referenz auflöst, solange ein Aufruf läuft, dem **PAM** sie übergeben hat. Die Referenzen der `TargetSession` stammen von der BLF. Dass der Connector einen anderen erhält, steht in keinem Dokument. Fall: Ein Adapter verwendet den, den ihm PAM gibt. Jeder Auftrag der BLF scheitert dann als `RETRYABLE`, auch jeder Entzug. Der Fehler bestand schon vor diesen Korrekturen. | `LH-FA-10`, `LH-FA-12`; `open-iam:SPEC-678` Nr. 1, `open-iam:SPEC-095` f) (2) | `spec/specification.md` · „PAM übergibt dem Adapter beim Erzeugen einen `SecretProvider`“ (Z. 2493); `spec/specification.md` · „solange ein Aufruf läuft, dem PAM genau sie übergeben hat“ (Z. 2494); `spec/specification.md` · „Schreibzugangsdaten erhält der Connector allein über die `TargetSession` der BLF“ (Z. 1917) | In `SPEC-005` ergänzen: „Die Referenzen der `TargetSession` löst der Connector über einen eigenen `SecretProvider` auf, den ihm der Betreiber beim Erzeugen gibt. Er löst allein Referenzen aus den Zuordnungen dieses Adapters auf; Werte daraus laufen nicht über PAM.“ In `SPEC-043` klarstellen, dass der begrenzte für den übrigen Adapter gilt. Siehe Frage 1 | Auflösung nicht festgelegt |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-582 | LOW | **Fehler.** An `ARC-014` steht, die BLF löse die schreibenden Zugänge dauerhafter Sollzustände auf. Nach dem Vertrag reicht sie in der `TargetSession` nur Referenzen weiter; aufgelöst werden sie vom Connector, also vom Adapter. Das passt auch nicht zum Pfeil vom Adapter zu den Zugangsdaten in §1, der gerade deshalb bleibt. | `open-iam:SPEC-678` Nr. 1; `ARC-014` | `spec/architecture.md` · „die BLF die schreibenden dauerhafter Sollzustände“ (Z. 380); `spec/architecture.md` · „Adapter -.-> Secrets“ (Z. 72) | „… der Adapter im Auftrag der BLF die schreibenden dauerhafter Sollzustände, …“ | Falsche Komponente |
| F-583 | LOW | **Ergänzung.** Für die nur lesenden Zugänge (`probeSecrets`) und den eigenen Zugang des Adapters beim Wechsel (`secrets`) ist der Weg nicht so klar wie für das gewechselte Credential. Umgebungs- und Vorschauabfrage erhalten nur eine Referenz; der Wert läuft also auch hier über den Kern zum Adapter. `ARC-002` nennt ihn aber allein beim Wechsel, und `SPEC-005` sagt „PAM löst sie selbst auf“, was nach Verwenden durch PAM klingt. | `LH-QA-03`; `SPEC-002`, `SPEC-005`, `SPEC-036`, `SPEC-043` | `spec/specification.md` · „PAM löst sie selbst auf; die BLF kennt sie nicht“ (Z. 1908); `spec/architecture.md` · „nach außen Aufrufe und bei einem Credential-Wechsel der Wert für den laufenden Aufruf“ (Z. 376) | `ARC-002`: „nach außen Aufrufe und die Werte, die der laufende Aufruf braucht, lesende Zugänge und bei einem Credential-Wechsel auch die gewechselten Credentials“. `SPEC-005`: „PAM löst sie für den laufenden Aufruf des Adapters auf und reicht den Wert nur durch (`SPEC-043`); …“ | Andere Wege nicht genannt |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-584 | INFO | **Ergänzung.** Seit der Korrektur gibt es zwei Übergabepfade: den festgelegten des Wechsels und den offenen der Herausgabe. Architektur §6 und „Zu klären“ in der ADR sagen nur „des geschützten Übergabepfads“. Der Zusatz „bei einer Herausgabe“ macht es eindeutig; in der ADR geht das nur vor der Annahme. | `LH-FA-06` | `docs/plan/adr/0001-modulschnitt.md` · „Nicht festgelegt sind Vertrag und Modul des geschützten Übergabepfads“ (Z. 134); `spec/architecture.md` · „sind noch nicht festgelegt (`LH-FA-06`)“ (Z. 390) | Zwei Pfade, ein Name |

## Fragen an den User

1. **Woher erhält der Connector den `SecretProvider` für die Aufträge der BLF?** PAM kann ihn nicht begrenzen, weil es
   die Referenzen der BLF nicht kennt.
   - (a) Der Betreiber gibt ihn dem Adapter beim Erzeugen, beschränkt auf die Zuordnungen dieses Adapters. Empfehlung:
     Kein Wert läuft zusätzlich über PAM, und ein Adapter erreicht keine fremden Zugänge.
   - (b) Der Adapter erhält den vollen `SecretProvider` des Betreibers. Das ist einfacher, aber jeder Adapter könnte
     dann jede Referenz auflösen, die er kennt.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Grundsatz in LH-FA-07.a und Lastenheft | Vereinbar: `LH-FA-06` und `LH-QA-03` verlangen einen autorisierten, begrenzten Weg ohne Ausgabe |
| Ablauf zu `LH-FA-07` | Referenz und Wert laufen richtig über `ARC-006`; der Weg gilt sinngemäß auch für Prüfen und Beenden |
| ADR Nr. 5 | Rückrichtung richtig, kein Zyklus im Build |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen |

## Nicht geprüft

- Alles außerhalb der Korrekturen und des Wegs des Klartexts.
- Stände von open-iam nach `061dc64fe`; ein Build.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 1 |
| LOW | 2 |
| INFO | 1 |

## Verdikt

Die Korrekturen sind richtig und können committet werden. Die ADR ist weiter annahmereif: F-581 bis F-583 betreffen
allein `spec/`, und beide Antworten auf Frage 1 passen zu ihrem Wortlaut. F-581 ist ein älterer Fehler der Spezifikation
und sollte bald behoben werden. F-584 geht in der ADR nur vor der Annahme.
