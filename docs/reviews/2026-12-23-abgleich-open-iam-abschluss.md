# Review-Report: abgleich-open-iam, Abschluss — 2026-12-23

**Review-Art:** Plan — Prüfung der Korrekturen zu F-125 bis F-130 gegen Lastenheft und externen Vertrag.

**Gegenstand** (uncommittet, Basis `8d38813`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `fcde807ee5ba4568071b52f290566624c3d4ef33b2b6942027c9c3b03e4a4680` |
| `spec/architecture.md` | `7cc4502815a6606088faa2675a5cbc0783141590f87e12d7f861da19efb07695` |

Die Vorfassungen tragen die SHA-256 aus dem Report `2026-12-23-abgleich-open-iam-bestaetigung`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`
- Externer Vertrag open-iam `1ef8d8a37`
- Entscheidung des Auftraggebers: Kleine Teams können eine dritte Person brauchen. Das ist kein Finding.
- Neue Findings nur, soweit sie durch diese Diffs entstanden sind. Das Feld `verifizierbar` ist überall „nein“: Kein
  Gate prüft den Inhalt.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-125 | teilweise behoben | Für die Adapterinstanz behoben: nur geltende Beiträge seit der letzten Freigabe. Rest bei `contributors` der Bindung, siehe unten |
| F-126 | behoben | Nach einem Restore ist nur ausgeschlossen, wer am Abgleich beteiligt war |
| F-127 | behoben | Begünstigte sind von jeder Entscheidung über eine Abweichung ausgeschlossen. Folge: F-132 |
| F-128 | behoben | Als Grenze benannt, mit Bereinigung im Ziel als Ausgang |
| F-129 | behoben | Zwei benannte Personen für Übergabe und Nachtrag; `RESTORE_UNVERIFIED` bleibt je Bindung bis zum bestätigten Beleg. Folge: F-133 |
| F-130 | behoben | Die Zeile „Restore“ nennt `ARC-005` mit Adapterfreigaben, Bindungen und Sperren |

### Rest von F-125 — MEDIUM

- **Befund:** `contributors` der Bindung leert allein die Freigabe, und die Freigabe schließt jede Person darin aus. Die
  Menge wächst mit jeder Änderung an der Bindung; `evidence` ist ein Feld der Bindung.
- **Szenario:** Nachweise laufen nach `maxEvidenceAge` ab und werden reihum von allen Berechtigten erneuert. Eine
  Freigabe fällt in dieser Zeit nicht an. Danach steht jede Person in `contributors`: Niemand kann
  `CAPABILITY_NOT_EVIDENCED` bestätigen, und niemand kann die Freigabe erteilen, die die Menge leeren würde. Nach einem
  Versionswechsel stehen dann auch alle Entzüge.
- **Herkunft:** Der Satz stand schon in der vorigen Fassung. Der vorige Report hat ihn als Schließung von F-90 und F-104
  gewertet und diese Folge nicht genannt.
- **Quelle:** `LH-FA-10`, `LH-FA-18`
- **Pfad:** `spec/specification.md` · „Allein die Freigabe leert die Menge“
- **Klasse:** Zustand ohne Ausgang

## Neue Findings — MEDIUM

### F-131 — MEDIUM

- **Befund:** Zum geltenden Stand zählt je Art nur der jüngste Beitrag, bei der Konfiguration nur der zur betroffenen
  Fassung. Ein jüngerer Beitrag muss den älteren aber nicht ersetzen: `SECRETS` umfasst `secrets` und `probeSecrets`,
  und eine Fassung der Konfiguration kann Werte aus einer früheren, nie freigegebenen Fassung weiterführen.
- **Szenario 1:** Person A ordnet neue Schreibzugangsdaten (`secrets`) mit zu weiten Rechten zu. Person B wechselt
  danach nur `probeSecrets`. Es zählt allein der Beitrag von B. A bestätigt `ADAPTER_INSTANCE_CHANGED` und gibt damit
  die eigene Zuordnung frei; keine andere Person hat sie geprüft.
- **Szenario 2:** A schwächt in einem Entwurf eine Einstellung ab. B legt darauf eine Fassung an, die nur eine
  Zeitgrenze ändert. A bestätigt die Übernahme und damit die eigene Abschwächung.
- **Quelle:** `LH-FA-03`, `LH-FA-18`
- **Pfad:** `spec/specification.md` · „je Art `SUSPENSION` und `SECRETS` der jüngste Beitrag und der Beitrag zur“
- **Klasse:** Vier-Augen-Prinzip umgehbar

## Neue Findings — LOW

| ID | Kategorie | Befund | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-132 | LOW | Der Ausschluss Begünstigter gilt auch für `REMOVE_SURPLUS` und `END_MISSING`, die nur einschränken. Nutzen alle Berechtigten dieselbe Ressource, etwa eine gemeinsame Admin-Gruppe, kann niemand das Entfernen eines fremden Mitglieds entscheiden. Der Ausgang ist die Bereinigung im Ziel; er ist für diese Lage nicht genannt. | `LH-FA-10`, `LH-FA-14` | `spec/specification.md` · „Ausgeschlossen ist, wer durch einen Grant an der Ressource begünstigt ist“ | Schutz hält Einschränkung auf |
| F-133 | LOW | Ein Nachtrag des Adapterstands verlangt einen neuen Start. Offen ist, ob dieser den Restore erneut angibt. Falls ja, setzt PAM `RESTORE_UNVERIFIED` nach dem Wortlaut wieder an jeder Bindung, auch an schon belegten, und der ganze Abgleich beginnt von vorn. | `LH-FA-17` | `spec/specification.md` · „Ein Nachtrag verlangt dieselben zwei Personen und einen neuen Start“ | Ausgang eines Zustands nicht genannt |

## Durchgespielte Fälle

| Fall | Ergebnis |
|---|---|
| Alle Betreiber haben über Jahre Zugangsdaten zugeordnet | kein Ausschluss mehr über die Adapterinstanz; je Art zählt eine Person |
| Bestätigungen ohne spätere Freigabe | über die Adapterinstanz bleibt die Zahl der Ausgeschlossenen begrenzt; über die Bindung nicht (Rest von F-125) |
| Alter Entwurf der Konfiguration, erst nach einer Freigabe übernommen | der Autor bleibt ausgeschlossen („gleich wann“) |
| A sperrt die Instanz, B hebt die Sperre auf | B ist ausgeschlossen; A darf bestätigen, ohne den eigenen Beitrag freizugeben |
| Neue Bindung an einer lange bestehenden Instanz | Anlage und jüngste Beiträge zählen; begrenzt |
| Bindung ohne Beleg nach der Restore-Freigabe | behält ihre Sperre in PAM und hält ihre Erweiterungen auch in der BLF, da `RESTORE_RELEASE` nur die Restore-Sperre löst (`open-iam:SPEC-680` Nr. 3) |
| Beleg ist nie beizubringen | Eine erneute Freigabe beendet `RESTORE_UNVERIFIED` nicht; der Neuaufbau nach LH-FA-18.b bleibt als Ausgang |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/specification.md` · Schema `Contribution` gegen die Regel „Zweite Person“ | geprüft; Befund nur F-131 |
| `spec/specification.md` · Reste von `contributors` an der Adapterinstanz | geprüft, ohne Befund |
| `spec/specification.md` · Restore gegen `open-iam:SPEC-680` | geprüft; Befund nur F-133 |
| `spec/architecture.md` · Zeile „Restore“ gegen §3 und die Spezifikation | geprüft, ohne Befund |

## Summary

Gezählt sind die neuen Findings F-131 bis F-133. Der Rest von F-125 (MEDIUM) ist zusätzlich offen.

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 1 |
| LOW | 2 |
| INFO | 0 |

**Finding-Klassen dieses Laufs:** Vier-Augen-Prinzip umgehbar (nach F-127 erneut) · Zustand ohne Ausgang (Rest von
F-125) · Schutz hält Einschränkung auf (nach F-128 erneut) · Ausgang eines Zustands nicht genannt (nach F-129 erneut)

## Verdikt

**Merge-blockierend:** ja, für `spec/specification.md` wegen F-131 und des Rests von F-125. `spec/architecture.md` ist
ohne offenen Befund. Beide offenen Punkte betreffen dieselbe Frage: Welche Beiträge zählen, bis eine andere Person sie
geprüft hat.

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
