# Review-Report: zweite-person, Vereinfachung — 2026-12-23

**Review-Art:** Plan — Prüfung der vereinfachten Regel und der Korrekturen zu F-138 bis F-141 gegen Lastenheft und
Entscheidungen.

**Gegenstand** (uncommittet, Basis `8d38813`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `1a099cd1844d62c753b4abf0515a020ff7a99c0afbfdc804374b679aa5b8bb8f` |

Geprüft sind die Regel „Zweite Person“ in LH-FA-18.a und `SPEC-034`. Die Vorfassung trägt die SHA-256 aus dem Report
`2026-12-23-zweite-person-abschluss`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`
- Entscheidungen des Auftraggebers, übermittelt mit dem Prüfauftrag: Kleine Teams können eine dritte Person brauchen.
  Wer eine Fassung geschrieben hat, darf genau diese nie selbst freigeben, auch wenn sie älter ist.
- Der einfachere Regelansatz stammt aus der Übergabe des vorigen Laufs dieses Reviewers. Dieser Lauf prüft ihn also
  nicht aus unabhängiger Sicht.
- Neue Findings nur, soweit sie durch diesen Diff entstanden sind. Das Feld `verifizierbar` ist überall „nein“: Kein
  Gate prüft den Inhalt.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-138 | teilweise behoben | Der Wertvergleich entfällt; kehrt eine Fassung bytegleich zurück, bleibt die Lücke, siehe F-142 |
| F-139 | behoben | Der nie geprüfte Entwurf schließt seinen Autor bei jedem späteren Stand aus |
| F-140 | behoben | Prüfungen stehen als `ContributionReview` je Mandant |
| F-141 | behoben | Kein Wertvergleich; Beiträge überdauern die Löschung der Fassung |

## Neue Findings — MEDIUM

### F-142 — MEDIUM

- **Befund:** Ob ein Stand „nie geprüft wurde“, richtet sich nach `contentVersion`, bei einer Konfiguration also nach
  dem Prüfwert der Bytes. Ein neuer Entwurf mit den Bytes einer früher geprüften Fassung gilt damit als schon geprüft.
- **Szenario:** Fassung 1 enthielt „Zertifikatsprüfung aus“, Fassung 2 schaltete sie ein; beide sind an der Bindung
  geprüft, 2 gilt. A schaltet sie wieder aus und ändert sonst nichts; der Entwurf hat den Prüfwert von Fassung 1. B
  legt darauf Fassung 4 an und ändert nur eine Zeitgrenze. A hat keinen nie geprüften Stand angelegt und auch nicht
  Fassung 4. A bestätigt die Übernahme und damit die eigene Abschwächung.
- **Quelle:** `LH-FA-03`, `LH-FA-18`; Rest von F-138
- **Pfad:** `spec/specification.md` · „der an dieser Bindung nie geprüft wurde“, „bei einer Konfiguration ihren
  Prüfwert“
- **Klasse:** Vier-Augen-Prinzip umgehbar

### F-143 — MEDIUM

- **Befund:** Hat eine Person einen Stand als eigenen vorgelegt, ist nur sie ausgeschlossen. Andere Personen, die
  denselben Stand angelegt haben, sind frei. `ownVersion` ist dabei an keinen Zeitpunkt gebunden.
- **Szenario:** B hat Fassung 1 mit einer schwachen Einstellung vor Jahren als eigene vorgelegt; sie wurde geprüft und
  durch Fassung 2 ersetzt. A stellt heute die Bytes von Fassung 1 wieder her und bestätigt die Übernahme selbst. Für
  diesen Stand ist allein B ausgeschlossen. Die Abschwächung wirkt durch A allein.
- **Quelle:** `LH-FA-03`; Entscheidung des Auftraggebers zum Autor einer Fassung
- **Pfad:** `spec/specification.md` · „ist wegen dieses Inhalts nur diese Person ausgeschlossen“
- **Klasse:** Vier-Augen-Prinzip umgehbar

## Neue Findings — LOW

| ID | Kategorie | Befund | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-144 | LOW | `contentVersion` ist nur für die Konfiguration bestimmt. Wird eine Bindung unverändert erneut vorgelegt, etwa nach einem Versionswechsel, kann das der geltende Stand sein; dann schließt die Vorlage niemanden aus, und die vorlegende Person gibt selbst frei. Mit BLF-Anteil weist die BLF das ab, ohne ihn nicht. | `LH-FA-03` | `spec/specification.md` · „`contentVersion` bezeichnet den genauen Stand“ | Regel erfasst Vorgang nicht eindeutig |

## Durchgespielte Szenarien

| Szenario | Ergebnis |
|---|---|
| F-90, F-104: eigene Nachweise nach fremder Bestätigung | geschlossen; der nicht verwendete Nachweis ist nie geprüft |
| F-119: Adapterfreigabe und Bestätigung durch dieselbe Person | geschlossen, je Bindung |
| F-125: Zugangsdaten oder Nachweise reihum durch alle | kein dauerhafter Ausschluss; nach einer Prüfung schließt der geltende Stand niemanden aus, sonst hilft die eigene Vorlage |
| F-131: `secrets`, danach `probeSecrets`; Fassung auf fremdem Entwurf | geschlossen, außer der Entwurf ist bytegleich zu einer geprüften Fassung (F-142) |
| F-134: verworfener Entwurf für sich allein übernommen | geschlossen |
| F-135: Bestätigung an X, danach selbst an Y | geschlossen |
| F-138: Wert kehrt zurück | geschlossen, wenn sich die Bytes unterscheiden; sonst F-142 |
| F-139: verworfener Wert in späterer Fassung | geschlossen |
| F-141: frühere Fassung gelöscht | geschlossen |
| Autor übernimmt seine früher geprüfte Fassung wieder | geschlossen, außer eine andere Person hat sie als eigene vorgelegt (F-143) |
| Nur zwei Personen, beide mit Entwürfen | Ausgang vorhanden; eine legt vor, die andere entscheidet. Die Anlage der Instanz ist nicht wiederholbar; dann legt deren Autor vor |
| Neue Bindung an alter Instanz | zunächst sind alle Autoren ausgeschlossen; Ausgang durch eigene Vorlage |

**Hinweis, nicht gezählt:** Eine Person, die eine ältere, früher geprüfte Fassung nicht geschrieben hat, darf sie allein
wieder übernehmen. Die Entscheidung des Auftraggebers betrifft nur Autoren; der Text folgt ihr darin.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Reste von `buildsOn`, `usedVersion` und `Review` | geprüft, ohne Befund |
| Trennung der Prüfungen je Mandant gegen `LH-QA-02` | geprüft, ohne Befund |
| Dauerhafter Ausschluss | geprüft, ohne Befund |

## Summary

Gezählt sind die neuen Findings F-142 bis F-144.

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 2 |
| LOW | 1 |
| INFO | 0 |

F-139 bis F-141 sind behoben, F-138 teilweise.

**Finding-Klassen dieses Laufs:** Vier-Augen-Prinzip umgehbar (nach F-138 und F-139 erneut, zweimal) · Regel erfasst
Vorgang nicht eindeutig (nach F-136 erneut)

## Verdikt

**Merge-blockierend:** ja, für `spec/specification.md` wegen F-142 und F-143. Die vereinfachte Regel trägt; beide Lücken
haben dieselbe Ursache: Prüfung und eigene Vorlage hängen am Inhalt des Stands, nicht am einzelnen Beitrag.

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
