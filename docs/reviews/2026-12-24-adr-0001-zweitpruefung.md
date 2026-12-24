# Review-Report: ADR-0001 Modulschnitt, zweite Nachprüfung — 2026-12-24

**Review-Art:** ADR — zweite Nachprüfung von [ADR-0001](../plan/adr/0001-modulschnitt.md) und den Änderungen an der
Architektur zu F-569 und F-573 bis F-577, gegen Vertrag, Lastenheft, Spezifikation und die Hard Rules.

**Gegenstand** (Zweig `adr-0001-abgleich`, Basis `5b3d243`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `7febc3714e6926d5db8d32c05b9298d9c4c639a3d2a21dac8163420a58ee1938` |
| `spec/architecture.md` | `297ffdb060ecf657dca894c055610d1e677c552e0837ccb4559efe8652ee13ee` |
| `spec/specification.md` (Bezug, unverändert) | `ec570de8245a3b9df3db0a7eb6c11997f973c3968c215f788155400afffc0360` |

**Vertrag:** open-iam `061dc64fe`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-adr-0001-nachpruefung` und der Prüfauftrag samt den Entscheidungen des Users
- `spec/lastenheft.md`, `spec/specification.md`; `AGENTS.md`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-569 | behoben | `ARC-001`, `ARC-010` und „Tests“ sind nachgezogen und passen zur ADR |
| F-573 | behoben | ADR und Architektur §6 sagen im Text dasselbe, wie der User entschieden hat. Reste an anderen Stellen: F-578, F-579 |
| F-574 | behoben | Der Kontext entspricht `LH-QA-08` und passt zu Nr. 6 |
| F-575 | behoben | Eigener Einstieg von `open-pam-provisioning`. Kleine Ergänzung: F-580 |
| F-576 | behoben | Die Tabelle gilt für die ausgelieferten Module |
| F-577 | behoben | Der Übergabepfad ist für dynamische Credentials genannt |

## Die Fragen des Auftrags

- **Widerspricht in `spec/` noch etwas dem Durchreichen?** Ja, an zwei Orten: ein Grundsatz der Spezifikation (F-578)
  und in der Architektur die Tabelle in §6, der Ablauf zu `LH-FA-07` und das Diagramm in §1 (F-579). Das Lastenheft
  steht nicht entgegen.
- **Trägt Nr. 5 mit zwei öffentlichen Einstiegen?** Ja. `open-pam-provisioning` kennt den Kern, der Kern nicht dieses
  Modul; im Build entsteht kein Zyklus. Zur Laufzeit meldet sich die Anbindung über die sichtbare, aber interne
  Schnittstelle beim Kern an. Keine öffentliche Signatur muss sie nennen, weil der Einstieg der Anbindung nur den Kern
  selbst entgegennimmt.
- **Ist die ADR annahmereif?** Ja. F-578 und F-579 betreffen allein `spec/` und lassen sich auch danach ändern; die ADR
  selbst ist richtig.

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-578 | LOW | **Fehler im Wortlaut.** Die Spezifikation überschreibt einen Grundsatz mit „Kein Klartext in PAM“. Seit der Entscheidung des Users läuft der Klartext aber kurz durch den Kern. Der Text darunter meint Speichern und Führen, und `SPEC-043` verlangt den begrenzten `SecretProvider` von PAM. Wer nur den Grundsatz liest, weist dessen Umsetzung ab, denn die Spezifikation geht Architektur und ADR vor. | `LH-QA-03`; `SPEC-043` | `spec/specification.md` · „**Kein Klartext in PAM.** Der Speicher erzeugt den neuen Wert“ (Z. 37); `spec/specification.md` · „PAM übergibt dem Adapter beim Erzeugen einen `SecretProvider`“ (Z. 2491) | „**PAM hält keinen Klartext.** … PAM führt nur Referenz, Generation und Zustand. Der Adapter löst die Referenz unmittelbar vor dem Aufruf über den `SecretProvider` von PAM auf (`SPEC-043`) und behält den Wert nicht; PAM reicht ihn nur durch und speichert, verwendet und protokolliert ihn nicht.“ | Rest der alten Aussage |
| F-579 | LOW | **Fehler: Tabelle und Diagramme der Architektur zeigen noch den alten Weg.** Der neue Text in §6 sagt, der Kern löst die Referenz für den Adapter auf. Die Tabelle darüber sagt an `ARC-014`, das tue der Adapter, und beschränkt den Kern auf nur lesende Zugänge. Im Ablauf zu `LH-FA-07` fragt der Adapter den Credential-Dienst direkt, ebenso im Diagramm in §1. An der Grenze `ARC-002`, über die der Wert jetzt vom Kern zum Adapter geht, fehlt er. Die Wirkung ist begrenzt, weil der Text die Entscheidung klar nennt. | `LH-FA-07`; `ARC-002`, `ARC-006`, `ARC-014` | `spec/architecture.md` · „der Adapter die eines Credential-Wechsels; Werte nur zum Aufruf“ (Z. 377); `spec/architecture.md` · „Adapter->>Store: Referenz auflösen“ (Z. 321); `spec/architecture.md` · „Adapter -.-> Secrets“ (Z. 72); `spec/architecture.md` · „Vorschau vorhandener Ressourcen, Ergebnisse, Lease- und Sitzungsreferenzen“ (Z. 373) | `ARC-014`: „… `ARC-006` die eines Credential-Wechsels für den laufenden Aufruf des Adapters; …“. Ablauf: „Adapter fragt `Inter` nach der Referenz, `Inter` löst sie bei `Store` auf und reicht den Wert durch“. §1: den Pfeil vom Adapter zu den Zugangsdaten entfernen. `ARC-002`: „nach außen Aufrufe und, beim Wechsel, der Wert für den laufenden Aufruf“ | Alter Weg in Tabelle und Diagramm |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-580 | INFO | **Ergänzung.** Nr. 5 nennt nur eine Richtung: Die Anbindung liefert der Anwendung, was sie an `blf-provisioning` übergibt. Umgekehrt braucht `open-pam-provisioning` die Ports der BLF-Provisionierung, die es aufruft, und bekommt sie erst, wenn diese zusammengefügt ist. Ein Halbsatz genügt: „… und erhält danach deren Ports.“ Der Schnitt ändert sich dadurch nicht. | `LH-FA-19`; `open-iam:SPEC-678` Nr. 1 | `docs/plan/adr/0001-modulschnitt.md` · „Er nimmt den zusammengefügten Kern entgegen und liefert der Anwendung“ (Z. 84) | Rückrichtung fehlt |

## Fragen an den User

1. **Jetzt annehmen oder die Antwort von open-iam abwarten?** Die ADR ruht auf zwei unbestätigten Annahmen: dem
   Testmodul mit `blf-security` und dem schreibenden Vertrag im Artefakt eines Connectors. Lehnt open-iam das Testmodul
   ab, ist Nr. 6 nur noch über eine ablösende ADR zu ändern; der Schnitt aus fünf Modulen bliebe. Empfehlung: jetzt
   annehmen. Kommt die Antwort ohnehin in Kürze, ist Warten der günstigere Weg.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Entscheidung des Users zum Klartext | In ADR und Architektur §6 gleich: durchreichen, nicht speichern, verwenden oder protokollieren |
| `LH-QA-03` | Vereinbar: Der Wert geht nur an den laufenden, autorisierten Aufruf und in keine Ausgabe |
| Feld `Schärft` | Nennt jetzt §1, §2, §3 und §6; vollständig |
| Architektur ohne ADR, Welle oder Slice | Eingehalten |
| Status und Index | `Proposed`; der Index stimmt |

## Nicht geprüft

- Ein Build; Module gibt es noch nicht.
- Stände von open-iam nach `061dc64fe`.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 2 |
| INFO | 1 |

## Verdikt

Annahmereif. F-580 gehört, wenn gewünscht, vor die Annahme, weil die ADR danach unveränderlich ist. F-578 und F-579
sollten im selben Zug mitgehen, damit `spec/` die Entscheidung einheitlich beschreibt.
