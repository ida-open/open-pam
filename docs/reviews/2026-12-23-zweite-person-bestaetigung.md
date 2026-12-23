# Review-Report: zweite-person, Bestätigung — 2026-12-23

**Review-Art:** Plan — Prüfung der gemeinsamen Regel „Zweite Person“ und der Korrekturen zum Rest von F-125 und zu
F-131 bis F-133 gegen Lastenheft und externen Vertrag.

**Gegenstand** (uncommittet, Basis `8d38813`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `0d36da8b64957a5d3a271cffcbf3b9e56c84ee1d1f4f6f2d1fe38e5d039bcd66` |
| `spec/architecture.md` (unverändert) | `7cc4502815a6606088faa2675a5cbc0783141590f87e12d7f861da19efb07695` |

Die Vorfassung trägt die SHA-256 aus dem Report `2026-12-23-abgleich-open-iam-abschluss`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`
- Externer Vertrag open-iam `1ef8d8a37`
- Entscheidung des Auftraggebers: Kleine Teams können eine dritte Person brauchen. Das ist kein Finding.
- Neue Findings nur, soweit sie durch diesen Diff entstanden sind. Das Feld `verifizierbar` ist überall „nein“: Kein
  Gate prüft den Inhalt.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-125 (Rest) | behoben | Die Prüfung durch eine andere Person beendet jeden Beitrag einzeln; ist niemand mehr übrig, legt eine Person den Inhalt neu an |
| F-131 | behoben | `SECRETS` und `PROBE_SECRETS` sind getrennt; ein ungeprüfter Entwurf zählt über `buildsOn` weiter. Folge: F-134 |
| F-132 | behoben | `REMOVE_SURPLUS` und `END_MISSING` sind vom Ausschluss ausgenommen |
| F-133 | behoben | Der Start für einen Nachtrag gibt keinen Restore an; beendete Sperren bleiben beendet |

## Neue Findings — MEDIUM

### F-134 — MEDIUM

- **Befund:** Mit einem Stand gelten auch alle Stände als geprüft, auf denen er aufbaut. Geprüft hat die Person aber das
  Ergebnis. Was der spätere Stand berichtigt hat, gilt im früheren trotzdem als geprüft. Das widerspricht auch dem Satz,
  dass ein nicht verwendeter Entwurf ungeprüft bleibt.
- **Szenario:** A schwächt in Fassung 2 der Konfiguration eine Einstellung ab. B berichtigt das in Fassung 3, die auf 2
  aufbaut. C bestätigt die Übernahme von 3; damit ist auch 2 geprüft. A bestätigt danach die Übernahme von Fassung 2
  für eine Bindung ohne BLF-Anteil. Die Abschwächung wirkt, obwohl B sie verworfen und niemand sie freigegeben hat.
- **Bedingung:** Kein Satz beschränkt die Übernahme auf die neueste Fassung. Nachweise für Fassung 2 kann eine andere
  Person vorlegen.
- **Quelle:** `LH-FA-03`, `LH-FA-18`
- **Pfad:** `spec/specification.md` · „gelten auch die Stände als geprüft, auf denen er aufbaut“
- **Klasse:** Vier-Augen-Prinzip umgehbar

### F-135 — MEDIUM

- **Befund:** Eine Prüfung gilt für den Inhalt, nicht für die Bindung, an der er verwendet wird. Die Bestätigung umfasst
  aber Aussagen, die nur für eine Bindung gelten: dass das neue Konto die Rechte hat, unter denen deren Nachweise
  entstanden sind, und dass deren Nachweise für das neue Artefakt gelten.
- **Szenario:** A ordnet einer Adapterinstanz mit zwei Bindungen neue `secrets` zu. C bestätigt an Bindung X; damit ist
  der Beitrag geprüft. An Bindung Y mit anderem Bereich bestätigt A selbst. Im Bereich von Y fehlen dem Konto
  Leserechte. Auf dem Weg `PAM` erscheint ein bestehender Zugang danach als nicht vorhanden, und der Entzug gilt als
  erfüllt.
- **Weitere Lagen:** Eine Adapterfreigabe trägt keinen Mandanten. Eine Prüfung in einem Mandanten erlaubt der
  freigebenden Person die Bestätigung von `ADAPTER_ARTIFACT_CHANGED` in jedem anderen. Ebenso gilt die Behebung einer
  Adaptersperre nach der ersten freigegebenen Bindung für alle übrigen als geprüft.
- **Abgrenzung:** Die Vorfassung schloss A an Y bis zu deren nächster Freigabe aus.
- **Quelle:** `LH-FA-03`, `LH-FA-10`, `LH-FA-18`
- **Pfad:** `spec/specification.md` · „bis eine andere Person genau diesen Inhalt geprüft hat“, „`tenantId` fehlt allein
  bei einer Adapterfreigabe“
- **Klasse:** Vier-Augen-Prinzip umgehbar

## Neue Findings — LOW

| ID | Kategorie | Befund | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-136 | LOW | Nach einem Restore bestätigt „eine zweite Person“ einen nachgereichten Beleg. `ContentKind` nennt keine Art für ihn, und die eigene Abgrenzung für den Restore nennt nur die Freigabe. Ob die Person ausscheidet, die den Beleg beigebracht hat, folgt nicht eindeutig. | `LH-FA-17` | `spec/specification.md` · „bis eine zweite Person einen nachgereichten Beleg bestätigt“ | Regel erfasst Vorgang nicht eindeutig |
| F-137 | LOW | Offen ist, wer `buildsOn` setzt. Gibt die ändernde Person es selbst an und lässt es weg, gilt eine Fassung als vollständig neu, obwohl sie ungeprüfte Werte aus einem Entwurf übernimmt; dessen Autor kann sie dann freigeben. | `LH-FA-03` | `spec/specification.md` · „`buildsOn` nennt den Stand, von dem er übernommen ist“ | Vier-Augen-Prinzip umgehbar |

## Durchgespielte Szenarien

| Szenario | Ergebnis |
|---|---|
| F-90: C bestätigt eine andere Sperre, A übernimmt danach auf Grund eigener Nachweise | geschlossen; die Nachweise der neuen Fassung hat C nicht verwendet, sie zählen weiter |
| F-104: A legt Nachweise für Version 2 vor, C bestätigt unter Version 1, A gibt frei | geschlossen; aus demselben Grund |
| F-119: A gibt ein Artefakt frei und bestätigt danach jede Bindung | geschlossen, solange niemand sonst entschieden hat; danach F-135 |
| F-125: Alle Betreiber haben einmal Zugangsdaten zugeordnet | kein dauerhafter Ausschluss; nur die geltende, ungeprüfte Zuordnung zählt |
| F-125 (Rest): Nachweise reihum erneuert, keine Entscheidung dazwischen | Ausgang vorhanden; legt eine Person alle Nachweise neu vor, sind die übrigen frei |
| F-131, Szenario 1: A ändert `secrets`, B danach `probeSecrets` | geschlossen; getrennte Inhalte |
| F-131, Szenario 2: B baut auf dem Entwurf von A auf | geschlossen, wenn `buildsOn` gesetzt ist (F-137) |
| Zwei Personen, viele ungeprüfte Beiträge beider | Ausgang vorhanden; eine legt alles neu an, die andere entscheidet. Die Anlage der Instanz ist nicht wiederholbar, bindet aber nur eine Person |
| Erneute Vorlage einer geprüften Bindung | ein neuer Beitrag; die vorlegende Person bleibt ausgeschlossen, wie es auch die BLF verlangt |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Reste von `contributors` und `contributions` in Spezifikation, Architektur und ADR | geprüft, ohne Befund |
| `SPEC-034` · Kennung und Verweise | geprüft, ohne Befund |
| `spec/specification.md` · Nachtrag nach einem Restore gegen `open-iam:SPEC-680` | geprüft, ohne Befund |
| `spec/specification.md` · `REMOVE_SURPLUS` ohne Ausschluss gegen die Antworttabelle | geprüft, ohne Befund; Begrenzungsfelder bleiben durch `REPORT_ONLY` geschützt |

## Summary

Gezählt sind die neuen Findings F-134 bis F-137.

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 2 |
| LOW | 2 |
| INFO | 0 |

Alle vier geprüften früheren Findings sind behoben.

**Finding-Klassen dieses Laufs:** Vier-Augen-Prinzip umgehbar (nach F-131 erneut, dreimal) · Regel erfasst Vorgang nicht
eindeutig

## Verdikt

**Merge-blockierend:** ja, für `spec/specification.md` wegen F-134 und F-135. Die gemeinsame Regel schließt alle
früheren Szenarien und schließt niemanden mehr auf Dauer aus. Offen ist, wie weit eine einzelne Prüfung reicht: auf
frühere Stände und auf andere Bindungen.

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
