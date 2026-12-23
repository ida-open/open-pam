# Review-Report: zweite-person, Zweitprüfung — 2026-12-23

**Review-Art:** Plan — unabhängige Prüfung der Regel „Zweite Person“ gegen Lastenheft und Entscheidungen.

**Gegenstand** (uncommittet, Basis `8d38813`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `359877bc552146d444267c14eb008ff4514c8e849c838d69747e076a3c76e77d` |

Geprüft sind die Regel „Zweite Person“ in LH-FA-18.a, `SPEC-034` und alle Stellen, die auf sie verweisen.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`: `LH-FA-03`,
  `LH-FA-10`, `LH-FA-18`, `LH-QA-02`
- Externer Vertrag open-iam `1ef8d8a37`, nur `FOUR_EYES_VIOLATION` in `open-iam:SPEC-681`
- `AGENTS.md` (Hard Rules)
- Entscheidungen des Auftraggebers aus dem Prüfauftrag: Der Autor einer Fassung gibt genau diese nie selbst frei, auch
  wenn sie älter ist. Prüfungen gelten je Bindung. Eine dritte Person kann nötig sein, und die Regel darf mehr Personen
  ausschließen als nötig, solange ein Ausgang bleibt. Restore, `RESET_VALUE` und `RECREATE` haben eine eigene
  Abgrenzung.
- Die früheren Reports zur Regel wurden erst nach der eigenen Prüfung gelesen.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-138 | behoben | Es gibt keinen Wertvergleich mehr; der Entwurf, der den Wert zurückholt, ist ein eigener, nie geprüfter Stand |
| F-142 | teilweise behoben | Bei einer Bindung geschlossen; bei mehreren Bindungen einer Instanz bleibt die Lücke, siehe F-147 |
| F-143 | behoben | Der Ausschluss wegen eines inhaltsgleichen Stands gilt auch bei eigener Vorlage. Folge: F-145 |
| F-144 | behoben | Jede erneute Vorlage einer Bindung ist ein neuer Stand. Folge: F-145 |

## Neue Findings — HIGH

### F-145 — HIGH

- **Befund:** Der Ausschluss wegen eines inhaltsgleichen Stands endet nie, und auch die eigene Vorlage hebt ihn nicht
  auf. Einige Inhalte lassen sich aber nicht anders fassen: die unveränderte Bindung bei einer Aktualisierung, das
  Aufheben von `suspended` und die Freigabe desselben Artefakts.
- **Szenario 1, Aktualisierung:** Nach jedem Versionswechsel wird dieselbe Bindung unverändert erneut vorgelegt. A hat
  sie bei der Einbindung vorgelegt, B bei Version 2, C bei Version 3. Ab dann sind alle drei als Autoren eines
  inhaltsgleichen Stands ausgeschlossen, bei dieser und jeder späteren Version. Bei zwei Personen genügt es, dass jede
  einmal vorgelegt hat. Bis zur Freigabe besteht die Versionssperre, und alle Entzüge der Bindung stehen.
- **Szenario 2, Instanzsperre:** Das Aufheben von `suspended` hat immer denselben Inhalt. Hat jede berechtigte Person
  es einmal getan, kann niemand mehr `ADAPTER_INSTANCE_CHANGED` bestätigen. Eine gesperrte Bindung dieser Instanz
  bekommt auch keine Freigabe mehr; ihre Entzüge stehen.
- **Szenario 3, Adapterfreigabe:** A gibt ein Artefakt frei und nimmt die Freigabe irrtümlich zurück; das sperrt den
  Adapter und hält die Entzüge an. B gibt dasselbe Artefakt wieder frei. Beide sind für jede Bindung ausgeschlossen. In
  einem Zweierteam endet das erst mit einem neu gebauten Artefakt.
- **Ausgang:** Der Text nennt keinen. Der Neuaufbau verlangt vorher den Entzug, der hier steht. Eine sachlich unnötige
  Änderung an `required` oder `removeSurplus` ergäbe einen anderen Prüfwert, aber nur bei der Bindung.
- **Abgrenzung:** Die Entscheidung des Auftraggebers zum Autor einer Fassung setzt voraus, dass ein Ausgang bleibt.
- **Quelle:** `LH-FA-10`, `LH-FA-18`
- **Pfad:** `spec/specification.md` · „der Ausschluss wegen desselben oder eines inhaltsgleichen Stands bleibt“, „Eine
  erneut vorgelegte Bindung ist also“
- **Klasse:** Zustand ohne Ausgang

### F-146 — HIGH

- **Befund:** Ein Nachweis zählt ohne jede Entscheidung einer zweiten Person. Die Bedingungen in `SPEC-006` verlangen
  keine Prüfung, und die Regel greift nur bei einer Freigabe, Bestätigung oder Übernahme.
- **Szenario:** An einer `ACTIVE` Bindung läuft der geprüfte Nachweis für `MFA_ENFORCEMENT` bald ab. A legt vorher einen
  eigenen vor, dessen Testlauf es nie gab. Er passt zu Version, Umgebung und Konfiguration und zählt sofort. Beim
  Ablauf des alten Nachweises entsteht deshalb kein `CAPABILITY_NOT_EVIDENCED`, und niemand muss bestätigen. PAM erteilt
  weiter Grants mit der Bedingung MFA, obwohl allein A sie belegt hat. A kann das vor jedem Ablauf wiederholen.
- **Quelle:** `LH-FA-03`, `LH-FA-18`
- **Pfad:** `spec/specification.md` · „Ein Nachweis zählt nur, wenn alle Bedingungen gelten“
- **Klasse:** Vier-Augen-Prinzip umgehbar

## Neue Findings — MEDIUM

### F-147 — MEDIUM

- **Befund:** Eine Konfiguration, die der „geltenden“ gleicht, ergibt keinen neuen Stand. Geltend ist ein Stand aber je
  Bindung, während Fassungen je Adapterinstanz entstehen. Zugleich sagt die Regel, jede Anlage sei ein eigener Stand,
  auch bei gleichem Inhalt.
- **Szenario:** A hat Fassung 1 mit „Zertifikatsprüfung aus“ angelegt. Sie gilt an Bindung X. An Y sind Fassung 1 und 2
  geprüft, und Fassung 2 mit eingeschalteter Prüfung gilt. A stellt die Bytes von Fassung 1 wieder her. Weil sie an X
  gilt, entsteht kein Stand. B ändert darauf nur eine Zeitgrenze. A hat keinen ungeprüften Stand, und der Stand von B
  hat einen anderen Prüfwert. A bestätigt ihn an Y und damit die eigene Abschwächung; B hat sie nicht bemerkt.
- **Quelle:** `LH-FA-03`, `LH-FA-18`; Rest von F-142
- **Pfad:** `spec/specification.md` · „Gleicht eine neue Konfiguration Byte für Byte der geltenden“
- **Klasse:** Vier-Augen-Prinzip umgehbar

### F-148 — MEDIUM

- **Befund:** Bei der eigenen Vorlage zeigt PAM die Unterschiede „zum geltenden Stand“, der je Bindung verschieden sein
  kann. `ownVersion` gilt dagegen für den Stand insgesamt und nennt keine Bindung.
- **Szenario:** A legt Fassung 2 mit einer Abschwächung an. C prüft sie an Bindung X, einem Testbereich; an der
  produktiven Bindung Y gilt weiter Fassung 1. B ändert auf Grundlage von 2 eine Zeitgrenze und legt das als eigene
  Fassung 3 vor. PAM zeigt B den Unterschied zu X, also nur die Zeitgrenze. An Y schließt Fassung 2 wegen `ownVersion`
  niemanden mehr aus. A bestätigt dort Fassung 3 und damit die eigene Abschwächung, die an Y niemand sonst gesehen hat.
- **Quelle:** `LH-FA-03`, `LH-FA-18`; Entscheidung des Auftraggebers zur Prüfung je Bindung
- **Pfad:** `spec/specification.md` · „PAM zeigt vorher jeden“, „`ownVersion` ist wahr, wenn die Person“
- **Klasse:** Vier-Augen-Prinzip umgehbar

### F-149 — MEDIUM

- **Befund:** Der Text legt nicht fest, welche Inhalte welche Entscheidung „verwendet“. Bei der Behebung einer
  Adaptersperre führt das zu einer Lücke: PAM überträgt sie nur in Bindungen, die wegen dieser Sperre gesperrt sind.
- **Szenario:** C sperrt einen Adapter wegen Verdachts gegen seinen Code. B hat an ihm eine neue Bindung vorgelegt, sie
  ist `PROPOSED`. A hält eine unzutreffende Behebung fest, und die Adaptersperre endet. A gibt die neue Bindung frei.
  Ihr `blockReason` ist leer, also fehlt dort ein Beitrag von A. Der verdächtige Code erhält Schreibzugang, und die
  Behebung hat niemand sonst geprüft.
- **Quelle:** `LH-FA-03`, `LH-FA-18`
- **Pfad:** `spec/specification.md` · „auf dem eine solche Entscheidung beruht“, „PAM überträgt sie in `blockReason`
  jeder Bindung“
- **Klasse:** Regel erfasst Vorgang nicht eindeutig

### F-150 — MEDIUM

- **Befund:** Das Anlegen einer Zielinstanz ist kein Beitrag. `ContentKind` nennt nur die Adapterinstanz, obwohl der
  `endpoint` der Zielinstanz bestimmt, wohin die Zugangsdaten gehen.
- **Szenario:** A legt die Zielinstanz „prod-db“ mit einem eigenen Endpunkt an. B legt dazu Adapterinstanz und Bindung
  an und nennt dabei nur die Kennung der Zielinstanz; kein Satz verlangt, B den Endpunkt zu zeigen. A gibt frei. Ohne
  BLF-Anteil gehen die Zugangsdaten an den Endpunkt von A, und niemand sonst hat ihn geprüft.
- **Bedingung:** Mit BLF-Anteil nennt auch die Zuordnung des Betreibers den Endpunkt. Bindungen ohne BLF-Anteil sind
  freigebbar, sobald die Verträge des Wegs `PAM` festgelegt sind.
- **Quelle:** `LH-FA-03`, `LH-FA-18`
- **Pfad:** `spec/specification.md` · „`content` und `contentId` nennen, wozu beigetragen wurde“
- **Klasse:** Vier-Augen-Prinzip umgehbar

## Neue Findings — LOW und INFO

| ID | Kategorie | Befund | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-151 | LOW | `Evidence` hat keine Kennung, und `contentId` ist dafür nicht bestimmt. Ob jeder Nachweis ein eigener Inhalt ist oder alle zum selben Gegenstand einer sind, bleibt offen; davon hängt ab, wen ein nicht verwendeter Nachweis ausschließt. | `LH-FA-18` | `spec/specification.md` · „content: ContentKind, contentId: Text“ | Regel erfasst Vorgang nicht eindeutig |
| F-152 | LOW | PAM soll Referenzen vergleichen, um inhaltsgleiche Stände von `SECRETS` zu erkennen. `SecretAssignment` hält aber nur die jetzige Referenz, und ein Beitrag enthält nie eine. Gegen frühere Stände ist der Ausschluss nicht umsetzbar. | `LH-FA-18` | `spec/specification.md` · „vergleicht PAM die Referenzen selbst“ | Regel nicht umsetzbar |
| F-153 | LOW | Bei der ersten Freigabe und bei einer Nachfolge gibt es an der Bindung keinen geltenden Stand. Was PAM dann anzeigt, steht nicht da; gemeint ist wohl der ganze Inhalt. | `LH-FA-03` | `spec/specification.md` · „PAM zeigt der entscheidenden Person vorher jeden Unterschied“ | Regel erfasst Vorgang nicht eindeutig |
| F-154 | LOW | Die Regel spricht von Personen, `by` hält einen `PrincipalRef`. Offen ist, ob zwei Principals derselben Person, eine Vertretung oder eine technische Identität, die für eine Person einreicht, als diese Person zählen. | `LH-FA-03`, `LH-QA-02` | `spec/specification.md` · „ownVersion: Boolean, by: PrincipalRef“ | Regel erfasst Vorgang nicht eindeutig |
| F-155 | LOW | Wer einen Wechsel der BLF-Zugangsdaten bestätigt, erklärt, ihn nicht selbst vorgenommen zu haben. Für die erste Freigabe einer Bindung fehlt diese Erklärung, obwohl PAM die zuordnende Person auch dort nicht kennt. | `LH-FA-03` | `spec/specification.md` · „Wer einen Wechsel bestätigt, erklärt deshalb“ | Vier-Augen-Prinzip umgehbar |
| F-156 | INFO | Neue Zugangsdaten und ein neu freigegebenes Artefakt gleicher Version führen schon vor der Bestätigung Entzüge aus. Der Text nimmt das hin, damit Entzüge nicht stehen; der Leitsatz der Regel nennt diese Ausnahme nicht. | `LH-FA-10` | `spec/specification.md` · „Entzüge nach einem Wechsel der Zugangsdaten“ | Ausnahme nicht an der Regel genannt |

## Durchgespielte Szenarien

| Szenario | Ergebnis |
|---|---|
| Mehrere Entwürfe verschiedener Personen, dann einer übernommen | geschlossen; jeder Autor eines nie geprüften Stands ist ausgeschlossen |
| Alle Berechtigten haben verschiedene Entwürfe | Ausgang durch eigene Vorlage mit abweichendem Inhalt |
| Alle Berechtigten haben denselben Inhalt vorgelegt | kein Ausgang, wenn der Inhalt feststeht (F-145) |
| Rückkehr zu einer alten Fassung, eine Bindung | geschlossen für ihren Autor |
| Rückkehr zu einer alten Fassung, mehrere Bindungen | offen (F-147) |
| Eigene Vorlage, mehrere Bindungen mit verschiedenem geltenden Stand | offen (F-148) |
| Adapterfreigabe in Mandant 1 geprüft, Bestätigung in Mandant 2 | geschlossen; die Prüfung gilt je Bindung |
| Nachfolge | geschlossen; an der neuen Bindung ist nichts geprüft, Ausgang durch eigene Vorlage |
| Neuaufbau und Abbruch einer Ablösung | geschlossen; es gilt die gewöhnliche Freigabe oder Bestätigung |
| Nachweis an einer laufenden Bindung ergänzt | offen (F-146) |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/specification.md` · `FOUR_EYES_VIOLATION` in §4 | geprüft, ohne Befund; der Code gehört zu `open-iam:SPEC-681` |
| `spec/specification.md` · Trennung der Prüfungen je Mandant | geprüft, ohne Befund |
| `spec/specification.md` · eigene Abgrenzung für Restore, `RESET_VALUE` und `RECREATE` | nur auf Eindeutigkeit geprüft, ohne Befund |
| `spec/architecture.md`, `docs/plan/adr/` · Verweise auf die Regel | geprüft, keine vorhanden |

## Summary

Gezählt sind die neuen Findings F-145 bis F-156.

| Kategorie | Anzahl |
|---|---|
| HIGH | 2 |
| MEDIUM | 4 |
| LOW | 5 |
| INFO | 1 |

F-138, F-143 und F-144 sind behoben, F-142 teilweise.

**Finding-Klassen dieses Laufs:** Zustand ohne Ausgang · Vier-Augen-Prinzip umgehbar (viermal MEDIUM oder höher,
einmal LOW) · Regel erfasst Vorgang nicht eindeutig · Regel nicht umsetzbar · Ausnahme nicht an der Regel genannt

## Verdikt

**Merge-blockierend:** ja, für `spec/specification.md` wegen F-145 bis F-150. F-145 ist eine Folge der letzten
Korrektur; F-146 liegt außerhalb der Regel selbst, in den Bedingungen für Nachweise.

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
