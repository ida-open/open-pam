# Review-Report: Übernahmeaufträge und Abgleich mit open-iam 494ad8051, Abschluss — 2026-12-23

**Review-Art:** Plan — Prüfung der Korrekturen zu F-321 bis F-327 und F-329; geprüft sind die dafür geänderten Sätze und
ihre unmittelbaren Bezüge.

**Gegenstand** (uncommittet, Zweig `blf-abgleich-494ad8051`, Basis `7ac4868`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `e6e06bd971ea02821826e2bea463639d4d5c1fdfa50d8cb326d8f21502af0c5a` |

Vorfassung ist die aus dem Report `2026-12-23-uebernahmeauftraege-und-abgleich-494ad8051-nachpruefung`. Die Architektur
ist seit dem ersten Report unverändert.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; der Anker ist das Zitat.

**Eingangs-Kontext:**

- Externer Vertrag open-iam `494ad8051`: `open-iam:SPEC-674` Nr. 3, `open-iam:SPEC-675` Nr. 2 c) und Nr. 5 d),
  `open-iam:SPEC-677` Nr. 1 e), Nr. 5 und Nr. 7, `open-iam:SPEC-679` Nr. 1
- F-317 und F-328 liegen beim Auftraggeber und sind hier nicht bewertet.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-321 | behoben | Erste Zeile der Tabelle in „Abweichungen“ und §6. Das nimmt nichts vorweg: Jeder spätere Bestandslauf legt die Abweichung erneut vor, eine Entscheidung bleibt bis dahin unverwendet |
| F-322 | behoben | Beginn und Ende der strengen Regel stehen da; davor und danach gilt die gewöhnliche. Kleine Unschärfe: F-330 |
| F-323 | behoben | Kein `RESUME` nur noch an einer fremden Ressource; an einer eigenen gehen Entzüge vor |
| F-324 | behoben | Erneutes Lesen vor jedem Aufruf, solange kein Auftrag angenommen ist |
| F-325 | behoben | Schritt 5 nimmt die beiden Fälle aus und verweist auf das Warten |
| F-326 | behoben | Der Bezug von „einen davon“ stimmt wieder; beide Ausnahmen haben ihre eigene Folge. Hinweis: F-331 |
| F-327 | behoben | Es wird nichts verworfen. `KEEP` überholt den alten Auftrag nach `open-iam:SPEC-675` Nr. 2 c) (5); der Hinweis auf `RESUME` fehlt zu Recht, weil „Wiederaufnahme von Entzügen“ ihn schon abdeckt |
| F-328 | offen | Entscheidung des Auftraggebers |
| F-329 | behoben | „was zuerst festgeschrieben ist“ genügt. Der Einwand zu `refusedAt` trifft zu: Es setzt einen angenommenen Auftrag voraus, und dann ist das Zurückziehen schon ausgeschlossen |

Damit sind auch die Reste von F-304, F-307 und F-308 behoben, außer F-328. F-310 bleibt bewusst offen und ist bis zur
Antwort von open-iam sicher geregelt. F-317 liegt beim Auftraggeber, F-320 folgt mit dem Commit von open-iam.

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-330 | LOW | Die strenge Regel gilt „für diese Ressource“, nicht für die Sollversion des Antrags. Fall: Ein Grant endet, während ein Auftrag der Übernahme noch läuft. Der neue Entzug hat eine neue Sollversion. Fragte die BLF jetzt nach ihm, bekäme er nach dem Wortlaut nicht `RELEASED` und würde verworfen. Heute tritt das nicht ein, weil die BLF mit dem neuen Auftrag wartet, bis der alte beendet ist, und dann auch die Übernahme endet. Der Text verlässt sich darauf, ohne es zu sagen. | `open-iam:SPEC-677` Nr. 1 e); `open-iam:SPEC-675` Nr. 5 d) (6) | `spec/specification.md` · „antwortet `ReleaseCheck` für diese Ressource nur `RELEASED`“ | „für diese Ressource und die Sollversion des Antrags“; für eine neuere gilt die gewöhnliche Regel | Geltungsbereich zu weit |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-331 | INFO | Die Vorschau zeigt einen zurückgehaltenen Entzug als „nicht enthalten“. Der Antrag hält das nicht fest; `owedRemovals` nennt nur die Entzüge. Die zweite Person soll aber dieselbe Vorschau sehen. Eine eigene Angabe, etwa `withheldRemovals`, schließt das. | `SPEC-037` | `spec/specification.md` · „die Vorschau zeigt ihn als „nicht enthalten““ | Angabe fehlt im Schema |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Tabelle in „Abweichungen“ | Die Reihenfolge stimmt; die neue Zeile geht auch `RESET_VALUE` und `RECREATE` vor und verbraucht deren einmalige Verwendung nicht |
| Warten und Zurückziehen | Keine neue Sackgasse außer F-328 |
| Restore und „Letzter Bedarf“ | Kein Widerspruch |

## Nicht geprüft

- Alles außerhalb der genannten Korrekturen und ihrer unmittelbaren Bezüge.
- Die Umsetzung in der BLF; laut §6 steht sie aus.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 1 |
| INFO | 1 |

## Verdikt

**Aus Review-Sicht freigebbar; nichts hindert den Commit.** F-330 und F-331 sind kleine Ergänzungen und können mit
hinein oder später folgen. Die Antworten zu F-317 und F-328 und der Commit von open-iam zu F-310 und F-320 ziehen eigene
Änderungen nach sich.
