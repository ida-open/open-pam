# Review-Report: Übernahme und Abgleich mit open-iam ea94b71be, Bestätigung — 2026-12-23

**Review-Art:** Plan — Prüfung der Korrekturen zu F-251 bis F-255; geprüft sind allein die geänderten Stellen und was
sie unmittelbar berühren.

**Gegenstand** (uncommittet, Basis `9a51777`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `93e276e406094f583e3f81f9225f605a3ce04078695403acc48cd053376088a5` |

Die Vorfassung trägt die SHA-256 aus dem Report `2026-12-23-uebernahme-und-abgleich-ea94b71be-abschluss`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:** open-iam `ea94b71be`, `open-iam:SPEC-675` Nr. 2 c) und 5, `open-iam:SPEC-677` Nr. 1, 2 und 5;
`LH-FA-10`, `LH-FA-12`. Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-251 | behoben | „Gelingt er, ist bestätigt, was er entfernt hat“; nach `KEEP` bleibt die Ressource verbleibende Exposition |
| F-252 | behoben | Die Entscheidung endet, sobald eine Schutzmaßnahme die Ressource betrifft; PAM prüft das vor jedem aufgeschobenen Verwerfen |
| F-253 | behoben | `RELEASED` nur, solange der Antrag in `EXECUTING` steht und keiner seiner Aufträge verworfen ist |
| F-254 | behoben | Nr. 5 ist als Ausnahme genannt, und die Wiederaufnahme nimmt Übernahmen aus. Folge: F-256 |
| F-255 | behoben | Mit dem Verlust der Berechtigung endet die Entscheidung; PAM legt den Rest einer anderen Person vor |

## `WITHDRAWN` bei einem Freigabeantrag in `EXECUTING`

**Ergebnis:** vertretbar und widerspruchsfrei.

- **Vertrag:** `open-iam:SPEC-677` Nr. 2 c) kennt neben `RELEASED` nur das Ende: „sonst `RELEASE_WITHDRAWN`
  (`DISCARDED`)“. Ein Warten kann `ReleaseCheck` nicht ausdrücken. Weiterzuschreiben, während sich der Revisionsstand
  der Bindung ändert, wäre die schlechtere Wahl.
- **Folge:** Der Antrag wird `FAILED`, die Ressource bleibt fremd, und ein neuer Antrag ist möglich. Schon Geschriebenes
  ist nach der „Grenze“ verbleibende Exposition. Wirkt die Freigabe einer neuen Fassung, endete die Übernahme ohnehin am
  Revisionsstand. Unnötig ist der Abbruch nur, wenn die BLF die Freigabe ablehnt; er kostet dann einen neuen Antrag.
- **Kein Widerspruch zu „`ReleaseCheck` meldet wegen einer Freigabesperre nie `WITHDRAWN`“:** Grund ist hier der
  laufende Freigabeantrag, nicht die Sperre `BINDING_REVALIDATION`. Die Regel schützt laufende Entzüge verwalteter
  Ressourcen; die Antwort oben gilt „dafür“, also allein für Aufträge der Übernahme. An einer fremden Ressource kann die
  BLF ohne Übernahme ohnehin nichts entziehen, und der geschuldete Entzug bleibt geschuldet.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-256 | LOW | Nr. 5 ist jetzt eine Ausnahme von „kein Bedarf“, die übrigen Folgen des Verwerfens gelten dem Wortlaut nach aber mit: PAM hält die Entscheidung fest, nimmt an der Ressource nichts mehr auf und verwirft weitere Entzüge. Nur Nr. 2 nimmt sich davon aus. Fall: Eine Person verwirft einen gescheiterten Übernahmeauftrag, der einen geschuldeten Entzug trägt. Ein zweiter Antrag gelingt. Da kein neuer Bedarf entstanden ist, gilt die Entscheidung weiter, und ein späterer Entzug in `QUARANTINED` wird nicht wieder aufgenommen, sondern verworfen. Verifizierbar: nein. | `LH-FA-10`; `open-iam:SPEC-677` Nr. 5: „Lebt ein solcher Bedarf, bleiben sie geschuldet“ | `spec/specification.md` · „`RESUME` fort, solange der Antrag gilt, oder verwirft ihn.“ (Nr. 5, „Auftrag in `QUARANTINED`“) | In Nr. 5 ergänzen: „Auch das ist keine Entscheidung nach ‚Wiederaufnahme von Entzügen‘; geschuldete Entzüge bleiben geschuldet.“ | Ausnahme unvollständig |

## Findings — HIGH, MEDIUM, INFO

Keine.

**Nicht geprüft:** alles außerhalb der geänderten Stellen; Änderungen von open-iam nach `ea94b71be`; die DoD.

**Sensor:** `make gates` grün; `d-check` ohne Befund.

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 1 |
| INFO | 0 |

## Verdikt

**Merge-blockierend:** nein. F-251 bis F-255 sind behoben. F-256 ist mit einem Satz zu erledigen und braucht danach
keine weitere Prüfung durch den Reviewer.

**Übergabe:** Finding an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
