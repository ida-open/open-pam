# Review-Report: zweite-person, Abschluss — 2026-12-23

**Review-Art:** Plan — Prüfung der Korrekturen zu F-134 bis F-137 gegen Lastenheft und externen Vertrag.

**Gegenstand** (uncommittet, Basis `8d38813`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `376d232cefc926879170e35c5e4fc9520950ae6f443f1fa7923b745e3001689c` |

Geprüft sind die Regel „Zweite Person“ in LH-FA-18.a und `SPEC-034`. Die Vorfassung trägt die SHA-256 aus dem Report
`2026-12-23-zweite-person-bestaetigung`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`
- Entscheidung des Auftraggebers: Kleine Teams können eine dritte Person brauchen. Das ist kein Finding.
- Neue Findings nur, soweit sie durch diesen Diff entstanden sind. Das Feld `verifizierbar` ist überall „nein“: Kein
  Gate prüft den Inhalt.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-134 | behoben | Geprüft ist nur `usedVersion`; ein früherer Stand bleibt für sich allein ungeprüft. Folge: F-139 |
| F-135 | behoben | `Review` gilt je Bindung und Mandant; das erfasst auch Adapterfreigabe und Behebung |
| F-136 | behoben | Die Abgrenzung für den Restore nennt den nachgereichten Beleg |
| F-137 | behoben | PAM ermittelt `buildsOn` selbst. Folge: F-138 |

## Neue Findings — MEDIUM

### F-138 — MEDIUM

- **Befund:** PAM trägt für einen übernommenen Wert den Stand ein, der ihn zuerst enthielt, nicht den, der ihn zuletzt
  gesetzt hat. Kehrt ein Wert zurück, fehlt der Beitrag der Person, die ihn wieder gesetzt hat.
- **Szenario:** Fassung 1 enthielt „Zertifikatsprüfung aus“, Fassung 2 schaltete sie ein; beide sind an der Bindung
  geprüft. A schaltet sie im Entwurf 3 wieder aus. B legt darauf Fassung 4 an und ändert nur eine Zeitgrenze.
  `buildsOn` nennt für den Wert Fassung 1, nicht 3. Der Beitrag von A zählt für Fassung 4 nicht, und A bestätigt die
  Übernahme der eigenen Abschwächung. Bei Einstellungen mit zwei Werten ist jede zweite Änderung so eine Rückkehr.
- **Quelle:** `LH-FA-03`, `LH-FA-18`
- **Pfad:** `spec/specification.md` · „trägt es den Stand ein, der ihn zuerst enthielt“
- **Klasse:** Vier-Augen-Prinzip umgehbar

### F-139 — MEDIUM

- **Befund:** Ein als Teil von `usedVersion` geprüfter Beitrag zählt auch für alle Stände nicht mehr, die darauf
  aufbauen. Ein späterer Stand kann aber einen Wert enthalten, den `usedVersion` verworfen hatte.
- **Szenario:** A schwächt im Entwurf 2 eine Einstellung ab. B berichtigt sie in Fassung 3 und setzt eine neue
  Zeitgrenze. C prüft Fassung 3. D legt Fassung 4 auf Grundlage von Entwurf 2 an und übernimmt die Zeitgrenze aus 3.
  Fassung 4 baut damit auch auf 3 auf, und der Beitrag von A zählt nicht mehr. A bestätigt die Übernahme; die
  Abschwächung wirkt, obwohl C sie nie als Teil eines verwendeten Stands geprüft hat.
- **Quelle:** `LH-FA-03`, `LH-FA-18`
- **Pfad:** `spec/specification.md` · „nur für `usedVersion` und Stände nicht mehr, die darauf aufbauen“
- **Klasse:** Vier-Augen-Prinzip umgehbar

## Neue Findings — LOW

| ID | Kategorie | Befund | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-140 | LOW | Der Beitrag einer Adapterfreigabe trägt keinen Mandanten, seine `reviews` halten aber Mandant, Bindung und Person aus allen Mandanten in einem Datensatz. Wer davon was lesen darf, steht nicht da. | `LH-QA-02` | `spec/specification.md` · „`tenantId` fehlt allein bei einer Adapterfreigabe“ | Mandantentrennung nicht geregelt |
| F-141 | LOW | PAM vergleicht mit früheren Ständen. Eine nicht mehr benötigte Fassung darf nach der Aufbewahrungsregel gelöscht sein; ein daraus übernommener Wert gilt dann als neu, und der frühere Beitrag zählt nicht. | `LH-FA-03` | `spec/specification.md` · „Für jeden Wert, der mit dem eines früheren Stands“ | Vier-Augen-Prinzip umgehbar |

## Durchgespielte Szenarien

| Szenario | Ergebnis |
|---|---|
| F-90, F-104: eigene Nachweise nach fremder Bestätigung | geschlossen; ein nicht verwendeter Nachweis bleibt ungeprüft |
| F-119: Adapterfreigabe und Bestätigung durch dieselbe Person | geschlossen, jetzt je Bindung und Mandant |
| F-125: Zugangsdaten oder Nachweise reihum durch alle | kein dauerhafter Ausschluss; Ausgang durch eigene Vorlage |
| F-131: `secrets`, danach `probeSecrets`; Fassung auf fremdem Entwurf | geschlossen, außer der Wert kehrt zurück (F-138) |
| F-134: verworfener Entwurf für sich allein übernommen | geschlossen |
| F-135: Bestätigung an X, danach selbst an Y | geschlossen |
| Mehrere Entwürfe verschiedener Personen, dann einer übernommen | alle Autoren enthaltener Werte zählen, außer in F-138 und F-139 |
| Viele Bindungen einer Adapterinstanz | eine Person entscheidet in einem Schritt; PAM prüft jede einzeln |
| Neue Bindung an alter Instanz, alle Berechtigten haben Werte beigetragen | Ausgang vorhanden; eine Person legt den Stand als eigenen vor |
| Nur zwei Personen, beide mit Beiträgen | Ausgang vorhanden; eine legt alles als eigenen Stand vor, die andere entscheidet |
| Eine Person legt den Stand als eigenen vor und entscheidet selbst | ausgeschlossen; ihr Beitrag zählt |

**Hinweis, nicht gezählt:** Der Autor einer früher geprüften, später ersetzten Fassung kann sie an derselben Bindung
allein wieder übernehmen, weil sein Beitrag dort als geprüft gilt. Das war vor diesem Diff ebenso; ob die Rückkehr eine
neue Prüfung durch eine andere Person verlangt, sagt der Text nicht.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Schema `Contribution` und `Review` gegen den Regeltext | geprüft; Befunde nur F-138 bis F-141 |
| Reste von `reviewedBy` und `reviewedAt` | geprüft, ohne Befund |
| Abgrenzung für den Restore | geprüft, ohne Befund |

## Summary

Gezählt sind die neuen Findings F-138 bis F-141.

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 2 |
| LOW | 2 |
| INFO | 0 |

Alle vier geprüften früheren Findings sind behoben.

**Finding-Klassen dieses Laufs:** Vier-Augen-Prinzip umgehbar (nach F-134 und F-135 erneut, dreimal) ·
Mandantentrennung nicht geregelt

## Verdikt

**Merge-blockierend:** ja, für `spec/specification.md` wegen F-138 und F-139. Beide entstehen, weil die Herkunft eines
Werts aus Ständen erschlossen wird. Dauerhaft ausgeschlossen ist niemand mehr.

**Steering-Hinweis:** Die Klasse „Vier-Augen-Prinzip umgehbar“ tritt seit F-90 in fast jedem Lauf neu auf, zuletzt
jeweils durch die Korrektur des vorigen Befunds.

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
