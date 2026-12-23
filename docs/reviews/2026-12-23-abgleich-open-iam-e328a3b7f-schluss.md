# Review-Report: Abgleich mit open-iam `e328a3b7f`, Schluss — 2026-12-23

**Review-Art:** Plan — Kurzprüfung der Korrekturen zu F-205 bis F-207; geprüft ist nur dieser Diff.

**Gegenstand** (uncommittet, Basis `1568888`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `34fe8d20c9dab2576295fe85026d51974c51e9eba8d64272378a237be7c581ec` |

Die Vorfassung trägt die SHA-256 aus dem Report `2026-12-23-abgleich-open-iam-e328a3b7f-bestaetigung`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`: `LH-FA-18`,
  `LH-QA-02`
- Externer Vertrag open-iam `e328a3b7f`: `open-iam:SPEC-301` Nr. 6, `open-iam:SPEC-446` Nr. 7
- Laut Auftrag legt der Koordinator die Frage der installationsweiten Berechtigung aus F-206 dem Auftraggeber vor.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-205 | behoben | „Ein nicht aktiver Mandant hält keinen anderen auf“; Abgleich nach der Rückkehr und Grenze sind genannt. Ränder: F-208, F-209, F-210 |
| F-206 | teilweise, offen | Sperrende Person und Grund bleiben verborgen; für die Behebung gilt F-211. Die Frage der Berechtigung ist nicht entschieden |
| F-207 | behoben | „oder eine solche abgelöst hat, auch über mehrere Nachfolgen“ |

## Neue Findings — HIGH

Keine.

## Neue Findings — MEDIUM

Keine.

## Neue Findings — LOW

| ID | Kategorie | Befund | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-208 | LOW | Der Abgleich hängt daran, dass PAM die Rückkehr eines Mandanten bemerkt. Kehrt er zurück, während PAM nicht läuft, sieht PAM beim Start nur einen aktiven Mandanten. Die Umgebungsabfrage kann dann vor der Wiederholung des Anlegens laufen. | `LH-FA-18` | `spec/specification.md` · „in einem wieder aktiv gewordenen Mandanten einen“ | Den Abgleich auch nach jedem Start verlangen, je Mandant vor dem ersten Aufruf eines Adapters | Auslöser nicht sicher erkennbar |
| F-209 | LOW | „dort“ bezieht sich dem Satz nach auf den Mandanten, der sich nicht lesen lässt. Gemeint ist wohl der, für den PAM abgleicht. Nach dem Wortlaut wäre der Adapter gerade dort nicht gesperrt, wo die Auskunft fehlt. | `SPEC-024` | `spec/specification.md` · „bleibt der Adapter dort bis zum“ | „bleibt der Adapter in dem Mandanten gesperrt, für den PAM abgleicht“ | Missverständliche Aussage |
| F-210 | LOW | PAM übernimmt jetzt auch behobene Sperren. `AdapterBlock` hat keine Kennung, und keine Regel sagt, welche Einträge zweier Mandanten dieselbe Sperre sind. Wurde ein Adapter behoben und später erneut gesperrt, darf die alte Behebung die neue Sperre nicht beenden; das steht nicht da. | `SPEC-024` | `spec/specification.md` · „übernimmt offene und behobene“ | Feld `blockId` ergänzen, in allen Mandanten gleich; eine Behebung gilt nur für die Sperre mit derselben Kennung | Zuordnung ohne Kennung |
| F-211 | LOW | Verborgen bleiben nur sperrende Person und Grund. `resolvedBy` und `resolutionEvidence` stehen weiter in jedem Mandanten, und der Freigabeantrag zeigt sie über `resolutions` auch dort an. Der Beleg kann den Grund nennen. | `LH-QA-02`; `SPEC-034` | `spec/specification.md` · „In anderen Mandanten zeigt PAM weder die sperrende“ | Festlegen, was andere Mandanten von der Behebung sehen, etwa nur Zeitpunkt und dass sie festgehalten ist; `resolutions` für `ADAPTER` anpassen. Mit der offenen Frage aus F-206 entscheiden | Schutz unvollständig |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/specification.md` · Restore Nr. 4, Geltung über Nachfolgen | geprüft, ohne Befund |
| `spec/specification.md` · Zustand der Mandanten gegen `open-iam:SPEC-301` Nr. 6 und `open-iam:SPEC-446` Nr. 7 a) | geprüft, ohne Befund |
| `spec/specification.md` · Grenze in `SPEC-024` gegen „Sperre des Adaptercodes“ | geprüft, ohne Befund |

**Sensor:** `make gates` grün; `d-check` ohne Befund.

## Summary

Gezählt sind die neuen Findings F-208 bis F-211.

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 4 |
| INFO | 0 |

**Finding-Klassen dieses Laufs:** je einmal; „Missverständliche Aussage“ (F-209) nach F-196 erneut.

## Verdikt

**Merge-blockierend:** nein. Kein Befund ab MEDIUM ist offen. Offen bleiben die vier LOW und die Entscheidung des
Auftraggebers zur Berechtigung aus F-206.

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
