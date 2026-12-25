# Review-Report: Gegenlesen zu Neustart und Restore — 2026-12-25

**Review-Art:** Plan und Spezifikation — kurze Prüfung der Umsetzung von F-877 bis F-880, gegen Lastenheft,
Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `restore-entwurf`, HEAD `dd85c64`, committet, Arbeitsstand zu Beginn sauber):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `534a5d37f4af80de43972327c14e0e001b4d89620d55cc83f1252a75847758d9` |
| `docs/plan/adr/README.md` | `c2e763235e334072139cb112a3d0c013d09f7a47c2673abe9aee8c552ebf3eed` |
| `spec/architecture.md` | `51601c53ec289a689fe798405f5654f4983be83301dfea3e0c31ef87dbefdffe` |
| `spec/specification.md` | `b64bc887711198802482ee72143061b953ee1b9405ce70a3ac31331e0cf3b3f4` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag, die [Nachprüfung](2026-12-25-restore-entwurf-nachpruefung.md) und ihre Grundlagen
- Aus der Spezifikation LH-FA-17.a, `SPEC-116`, `SPEC-117`, aus LH-FA-16.a „Restore“ und aus LH-FA-18.a
  „Welche Mandanten“, „Restore“ und `InitializationHoldCheck`
- Laut Auftrag hat der User die zwei Fragen des ersten Berichts nach den Vorschlägen entschieden, mit den Ergänzungen
  der Zweitprüfung.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Stand der früheren Findings

| ID | Stand | Anmerkung |
|---|---|---|
| F-877 | behoben | Nicht gedeckt, und die Liste nennt auch Auslösungen, Lücken und ungültige Nachweise |
| F-878 | behoben | Keine zweite Meldung; wer den Befund bestätigt: F-882 |
| F-879 | behoben | Notfälle warten nicht; nach einem Restore beginnt der neue Abschnitt |
| F-880 | behoben | Neue Schlussmarke, es gilt die letzte; Absturz davor: F-881 |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| Schutzmaßnahme während des Abschlusses, mehrere Prozesse | Geht auf: Die Vormerkung steht in der Datenhaltung, jeder Prozess kann sie übertragen und die neue Schlussmarke schreiben |
| Ein Prozess stürzt ab, die Datenhaltung bleibt | Geht auf: Ein anderer oder ein neu gestarteter überträgt |
| Die Datenhaltung geht vor der neuen Schlussmarke verloren | F-881 |
| `BOTH` und die zwei Personen | F-882 |
| Mandant, in dem eine Person für die Freigabe genügt | Kein Widerspruch: Er ist nach dem Restore angelegt, hat keinen neuen Abschnitt und kein `BOTH`. Ein beschädigtes Protokoll ist dort `RECOVERY_LOG_INVALID`, und zwei Personen bestätigen |
| „Neustart“ | Geht auf: Entzüge laufen vor dem Vergleich und im Abschluss |
| „Abschnitte des Protokolls“ und „Gedeckt“ | Geht auf: Bei `BOTH` nennt der erste Eintrag den vorigen Zeitraum als nicht gedeckt |
| `SPEC-116`, `FINAL_MARK` | Passt zum Text; es gilt die letzte |
| `SPEC-117` | `BOTH`: F-883 |
| `InitializationHoldCheck` | Geht auf: Bei angegebenem Restore hält `RESTORE_UNVERIFIED` weiter an |
| Die zwei Entscheidungen des Users | Umgesetzt |
| Architektur und ADR | Weiter richtig |

## Findings — HIGH

Keine.

## Findings — MEDIUM

F-881 ist ein Fehler.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-881 | MEDIUM | **Fehler.** Fällt die Datenhaltung während des Abschlusses aus, kann ein Widerruf unbemerkt fehlen. Schutzmaßnahmen laufen weiter. Dass die neue Schlussmarke noch fehlt, zeigt nur PAM selbst an, und das kann es dann nicht mehr. Im Protokoll steht als letzter Eintrag die alte Schlussmarke. Fall: PAM schließt um 10:00 Uhr ab, der Betreiber sieht die Schlussmarke, die Prozesse laufen noch. Um 10:03 Uhr widerruft eine Person einen Grant. Bevor der Eintrag übertragen ist, geht die Datenhaltung verloren. Der Betreiber hält den Abschluss für gültig, denn gearbeitet hat aus seiner Sicht danach nichts, und erklärt ihn. Der widerrufene Grant gilt ohne Bestätigung weiter. Dass ein Absturz den Zeitraum nie deckt, steht zwar da, aber nicht, dass es auch nach der Schlussmarke gilt. | `LH-FA-17`, Boundary; Entscheidung 3 | `spec/specification.md` · „Solange diese fehlt, darf der Betreiber den Abschluss nicht“ (Z. 1831); `spec/specification.md` · „Nach einem Absturz ist er nie gedeckt“ (Z. 1900) | Bei „Schlussmarke“: „Erklären darf ihn der Betreiber nur, wenn danach jeder Prozess geordnet geendet und der letzte dabei gemeldet hat, dass seit der letzten Schlussmarke nichts lief. Fällt vorher ein Prozess oder die Datenhaltung aus, gilt das als Absturz.“ Es genügt der letzte, weil Vormerkungen der anderen in der Datenhaltung stehen | Abschluss |

## Findings — LOW

Beide sind Fehler. F-883 stand schon im Stand der Nachprüfung und ist dort übersehen worden.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-882 | LOW | **Fehler.** Die Bestätigung durch zwei Personen ist bei `BOTH` nicht gesichert. Als bestätigt gilt der Befund mit der Freigabe der Restore-Sperre; das ist eine Handlung einer Person, und niemand muss ihr den Befund zeigen. Fall: PAM entscheidet beim Abgleich alles selbst, weil nichts belegt ist. Eine Person gibt frei und erfährt nicht, dass das Protokoll verändert war. Dass sie eine andere ist als die abgleichende, hilft nicht, wenn es keine gab. | Entscheidung 6; „Personen“, „Zurückgesetztes Protokoll bestätigen“ | `spec/specification.md` · „er gilt mit der Freigabe der Restore-Sperre als bestätigt, und PAM meldet ihn nicht erneut“ (Z. 1868) | „PAM nimmt den Befund in die Lücke nach dem Restore auf (LH-FA-16.a). Mit deren Schließen bestätigen ihn zwei verschiedene Personen.“ Diese Lücke entsteht nach jedem Restore, ist vor der Freigabe zu schließen und lässt Begünstigte zu, wie die Tabelle hier. Es entsteht kein zusätzlicher Schritt | Personen |
| F-883 | LOW | **Fehler.** `SPEC-117` knüpft die Folge von `BOTH` an das falsche Feld. `declaration` ist die Erklärung des Abschlusses, nicht die Angabe des Restores; nach einem Absturz fehlt sie auch bei angegebenem Restore. Fall: Absturz, angegebener Restore, verändertes Protokoll. Nach dem Schema gilt `RESTORE_UNDECLARED`, auch für Notfälle, und die Angabe kann es nicht mehr beenden, weil sie schon vorliegt. LH-FA-17.a meint die Angabe. `RecoveryCheck` hält nicht fest, zu welchem Restore ein Vergleich gehört. | LH-FA-17.a, „Beides“ | `spec/specification.md` · „`BOTH` hat ohne `declaration` die Folge von `RESTORE_UNDECLARED`“ (Z. 5191); `spec/specification.md` · „startedAt: Instant, endedAt: Instant?, declaration: RecoveryDeclaration?“ (Z. 5172) | `restoreId: Text?` in `RecoveryCheck` aufnehmen: „`BOTH` hat ohne `restoreId` die Folge von `RESTORE_UNDECLARED`“ | Schema |

## Findings — INFO

Keine.

## Fragen an den User

Keine. F-882 setzt die Entscheidung zu zwei Personen um und ändert sie nicht.

## Nicht geprüft

- Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 0 | 0 | 0 |
| MEDIUM | 1 | 1 | 0 |
| LOW | 2 | 2 | 0 |
| INFO | 0 | – | – |

## Verdikt

F-877 bis F-880 sind behoben. Vor dem Merge zu beheben ist F-881; F-882 und F-883 sind je ein Satz und gehören in
dieselbe Änderung. Werden die Vorschläge übernommen, ist keine weitere Prüfung nötig.
