# Review-Report: abgleich-open-iam, Korrekturprüfung — 2026-12-23

**Review-Art:** Plan und Design — Prüfung der Korrekturen zu F-98 bis F-117 gegen Lastenheft und externen Vertrag.

**Gegenstand** (uncommittet, Basis `8d38813`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `b1aea6407f678abf5e7c1b20f43641795792cd984cb0832f6288e3549d43e5c1` |
| `spec/architecture.md` | `0587db325aadc392ae115f5e396cda5545807710738062913cdc33abb0f835c5` |
| `docs/plan/adr/0001-modulschnitt.md` (unverändert) | `a979ca3bf9bfb13831cba7613edc54ded76549758206f46b422db2830becc9e3` |

Die Vorfassungen tragen die SHA-256 aus dem Report `2026-12-23-abgleich-open-iam-1ef8d8a37`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`
- `open-iam:SPEC-674` bis `open-iam:SPEC-682`, `open-iam:SPEC-357` und `open-iam:SPEC-428` am Stand `1ef8d8a37`
- Entscheidung des Auftraggebers: Eine Klasse wird nur vorgelegt, wenn ihr Entzug nachweislich nichts öffnet. Die
  Einschränkung selbst ist kein Finding.
- Neue Findings nur, soweit sie durch diese Diffs entstanden sind. Das Feld `verifizierbar` ist überall „nein“: Kein
  Gate prüft den Inhalt.

---

## Status von F-98 bis F-117

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-98 | behoben | „Letzter Bedarf“: Grundbedarf ohne Zugang, sonst Löschen oder Deaktivieren; entzogen erst nach Nachlesen |
| F-99 | behoben | PAM hält keinen Entzug mehr zurück; die Sollversion beruht nie allein deshalb auf einer beendeten Freigabe |
| F-100 | teilweise | Der Fall „kein Wert verlangt“ ist geschützt, leere Listen sind ausgeschlossen; offen bleiben Begrenzungslisten, siehe F-120 |
| F-101 | behoben | Die Klasse trägt `absenceGrants = false`; die Bedingung aus `open-iam:SPEC-675` Nr. 1 greift nicht mehr |
| F-102 | behoben | Entzüge vorgelegter Klassen sind einschränkend; den Wert eines Begrenzungsfelds hält der Grundbedarf |
| F-103 | behoben | „Wiederaufnahme von Entzügen“ gilt für jeden Grund und nennt die Identität |
| F-104 | behoben | `submittedBy` gilt für jede Freigabe und jede Bestätigung |
| F-105 | teilweise | Der Prüfwert steht an der Bindung und verlangt eine Bestätigung; dieselbe Person kann beides tun, siehe F-119 |
| F-106 | behoben | „Austausch der Komposition“ nennt die Stelle je Weg; Folge im Randfall: F-122 |
| F-107 | behoben | `observation`, `observedAt` und `affectedGrants`; das verbleibende Fenster steht als Grenze |
| F-108 | behoben | Abschnitt „Restore“; der nicht angegebene Restore steht als Grenze. Umfang des Abgleichs: F-118 |
| F-109 | behoben | `coordinationRef` ist wieder Pflicht ab der ersten Vorlage |
| F-110 | behoben | `RESET_VALUE` ist unzulässig, solange Zusätzliches vorhanden ist |
| F-111 | behoben | An einer fehlenden oder deaktivierten Ressource fehlt der Zugang jedes Grants |
| F-112 | gegenstandslos | `RemovalClearance` ist entfallen |
| F-113 | behoben | PAM liest nie seltener als `confirmationMaxAge`; der Zeitpunkt der Änderung in der BLF ist genannt |
| F-114 | behoben | Die Bestätigung prüft die `accessId` nach `SPEC-005` |
| F-115 | behoben | Diagramm und §6 führen über die Anwendung |
| F-116 | behoben | Der Ausgang mit `DRIFT_DETECTED` ist genannt; der Bestandslauf folgt jeder Entscheidung |
| F-117 | behoben | Die fehlende Zuordnung ist `BINDING_VIOLATION` und endet selbsttätig, wenn derselbe Zugang zurückkehrt |

**Neue Zitate:** `open-iam:SPEC-428` (`RestoreNotice`), `open-iam:SPEC-677` Nr. 7 a) und `open-iam:SPEC-680` stimmen in
Nummer und Aussage. `BINDING_VIOLATION` ist ein Code der BLF (`open-iam:SPEC-681`) und wird gleich verwendet.

## Neue Findings — MEDIUM

### F-118 — MEDIUM

- **Befund:** Der Abgleich nach einem Restore umfasst Grants, Übergaben, Credential-Generationen und Sitzungen. Der
  ebenso zurückgesetzte Stand der Adapterfreigaben, Adaptersperren, Instanzsperren und Bindungssperren fehlt.
- **Szenario:** Nach der Sicherung sperrt eine Person einen Adapter wegen Verdachts gegen seinen Code. Der Restore setzt
  Adaptersperre und `BLOCKED` zurück. PAM ruft den Adapter beim Start auf, und die BLF führt Entzüge über ihn aus. Nach
  dem Abgleich der Grants laufen auch Erweiterungen, ohne dass jemandem die verlorene Sperre vorlag.
- **Quelle:** `LH-FA-17` („widerrufene Freigaben“, „unsichere schreibende Wiederaufnahme bleibt gesperrt“)
- **Pfad:** `spec/specification.md` · „PAM legt berechtigten Personen Grants, Übergaben“
- **Klasse:** Abgleich unvollständig

### F-119 — MEDIUM

- **Befund:** `contributors` nennt nicht, wer die Adapterfreigabe erteilt hat. `ADAPTER_ARTIFACT_CHANGED` darf deshalb
  dieselbe Person bestätigen, die das neue Artefakt freigegeben hat. Für die Nachweise genügt ihre Erklärung, dass sie
  auch für das neue Artefakt gelten.
- **Szenario:** Ein Adapter wird mit gleicher Version neu gebaut. A erteilt die Adapterfreigabe für den neuen Prüfwert
  und bestätigt danach die Sperre an jeder Bindung. Geänderter Code arbeitet produktiv, ohne dass eine zweite Person
  beteiligt war.
- **Quelle:** `LH-FA-18`, `LH-QA-02`; Rest von F-105
- **Pfad:** `spec/specification.md` · „Nach einer Änderung des Artefakts umfasst sie“, „`contributors` nennt jede
  Person, die seit der letzten Freigabe“
- **Klasse:** Vier-Augen-Prinzip umgehbar

### F-120 — MEDIUM

- **Befund:** Die erste Zeile der Antworttabelle schützt ein Begrenzungsfeld nur, wenn kein Wert verlangt ist. Führt ein
  Begrenzungsfeld mit `UNION` verlangte Einträge, entfernt `RESTRICT` einen zusätzlichen. Bei `ALWAYS` erweitert das den
  Zugang; die BLF prüft die Richtung bei `RESTRICT` nur für Felder ohne `UNION` (`open-iam:SPEC-677` Nr. 7 d)).
- **Szenario:** Ein Feld nennt gesperrte Operationen, verlangt ist eine. Im Notfall trägt jemand im Ziel eine zweite
  ein. Mit `removeSurplus` entfernt die nächste Bestandsaufnahme sie ohne Entscheidung, und die gesperrte Operation ist
  wieder erlaubt.
- **Quelle:** `LH-FA-14` Boundary (überbreite Rechte), `LH-FA-05`; Rest von F-100
- **Pfad:** `spec/specification.md` · „Ein Begrenzungsfeld weicht ab, für das kein Wert verlangt ist“
- **Klasse:** Zugang ohne Entscheidung erweitert

### F-121 — MEDIUM

- **Befund:** Ein Begrenzungsfeld ist nur dadurch bestimmt, dass sein Fehlen erweitert. Das trifft auch auf eine Liste
  der Berechtigten zu, deren Leere „für alle“ heißt. Die Einordnung verlangt keinen Nachweis und umgeht so
  `REMOVAL_GRANTS_ACCESS`. Für solche Felder hält der Grundbedarf den letzten Wert, und PAM entfernt ihn nicht.
- **Szenario:** Ein Profil führt `allowedUsers` als Feld mit `ALWAYS`. Die Vorlage gelingt. Endet der letzte Grant,
  verlangt der Grundbedarf weiter den Wert mit der bisherigen Person; ihr Zugang wird nie entzogen und bleibt dauerhaft
  Exposition.
- **Quelle:** `LH-FA-10`, `LH-FA-04`
- **Pfad:** `spec/specification.md` · „Ausgenommen sind **Begrenzungsfelder**, etwa ein Ablauf“, „nennt der Grundbedarf
  den letzten Wert“
- **Klasse:** Ausnahme ohne Abgrenzung

### F-122 — MEDIUM

- **Befund:** Beim Neuaufbau mit einer anderen Version desselben Adapters folgt der Austausch erst nach der Stilllegung
  der alten Bindung. Ein Rest schließt die Stilllegung aus. Der Austausch betrifft aber alle Bindungen des Adapters.
  Für andere Bindungen nennt der Text nur die Aktualisierung, auch wenn sie dieselben geänderten Klassen verwenden.
- **Szenario:** Eine Ressource eines Mandanten trägt eine Schreibsperre, deren Ausgang nicht klärbar ist. Die Bindung
  ist dauerhaft `BINDING_IN_USE`. Nach dem Text darf die Komposition nie ausgetauscht werden; auch alle anderen
  Mandanten bleiben auf der alten Version, etwa ohne eine Sicherheitskorrektur.
- **Quelle:** `LH-FA-18`; `open-iam:SPEC-675` Nr. 7 e)
- **Pfad:** `spec/specification.md` · „Der Austausch folgt erst nach der Stilllegung der alten Bindung“
- **Klasse:** Zustand ohne Ausgang

## Neue Findings — LOW

| ID | Kategorie | Befund | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-123 | LOW | `ProvisioningAuthority` erfährt bei `ORDER_DECISION` weder `RESUME` oder `DISCARD` noch die Art des Auftrags. Die Beschränkung der technischen Identität ist dort nicht prüfbar; der Text nennt keine andere Stelle, die sie durchsetzt. | `open-iam:SPEC-674` Nr. 3 | `spec/specification.md` · „`ORDER_DECISION` nur für `RESUME` einschränkender Aufträge“ | Regel nicht durchsetzbar |
| F-124 | LOW | Für Klassen mit `presenceGrants = false` ist `onLastDemand` nicht festgelegt. Trägt eine `REMOVE` oder `DISABLE`, steht nach dem Entfall des Grundbedarfs eine Behandlung aus. Bei `REMOVE` erteilt PAM hier keine Löschvorgabe, und `retireBinding` bleibt `BINDING_IN_USE`. | `open-iam:SPEC-675` Nr. 7 | `spec/specification.md` · „PAM lässt die Grundbedarfe der alten Bindung entfallen“ | Vorgabe nicht genannt |

## Durchgespielte Regeln

| Regel | Ergebnis |
|---|---|
| Vorlage nur mit Nachweis zum Entzug | trägt; Befund F-121 zur Ausnahme |
| Letzter Bedarf, `presenceGrants = false` | trägt: Der Entzug läuft als einschränkender Auftrag, auch unter einer Freigabesperre; Befunde F-121, F-124 |
| Letzter Bedarf, `presenceGrants = true` | trägt mit `REMOVE` und mit `DISABLE`; ein späterer neuer Bedarf entfernt alte Inhalte vor dem Aktivieren |
| Wiederaufnahme von Entzügen | trägt; `RESUME` hebt weder Prüfungen noch Schreibsperren auf; Befund F-123 |
| Restore mit Angabe | trägt für Grants und Vorgänge; Befund F-118 |
| Prüfwert des Artefakts, `submittedBy` | trägt; Befund F-119 |
| Austausch bei Ablösung | trägt bei anderer Adapterkennung und bei der Nachfolge; Befund F-122 |
| Antworttabelle und Entscheidungen | trägt für fehlende und zusätzliche Mitglieder, Ressourcen und einzelne Werte; Befund F-120 |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/` · Reste von `RemovalClearance`, `REMOVAL_EXCEPT_LAST`, `LAST` und „Entzug, der Zugang öffnet“ | geprüft, keine |
| `spec/specification.md` · `SPEC-031` bis `SPEC-033` gegen Fließtext und Sperrtabelle | geprüft, deckungsgleich |
| `spec/specification.md` · Ende von `RESTORE_UNVERIFIED` bei erneuter Freigabe | geprüft; die Freigabe beendet es nicht |
| `spec/architecture.md` · geänderte Zeilen und Diagramme | geprüft, ohne Befund; nicht gerendert |

## Summary

Gezählt sind die neuen Findings F-118 bis F-124.

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 5 |
| LOW | 2 |
| INFO | 0 |

Von F-98 bis F-117 sind 17 behoben, 2 teilweise behoben (F-100, F-105) und eines gegenstandslos (F-112).

**Finding-Klassen dieses Laufs:** Abgleich unvollständig · Vier-Augen-Prinzip umgehbar (nach F-90, F-104, F-105 erneut)
· Zugang ohne Entscheidung erweitert · Ausnahme ohne Abgrenzung · Zustand ohne Ausgang (nach F-91, F-102, F-109 erneut)

## Verdikt

**Merge-blockierend:** ja, für `spec/specification.md` wegen F-118 bis F-122. Kein HIGH ist offen, und die neuen Regeln
tragen im Grundsatz. `spec/architecture.md` und die ADR haben kein offenes Finding.

**Übergabe:** Findings an den Autor der Entwürfe. Die Klasse „Vier-Augen-Prinzip umgehbar“ ist mehr als dreimal
aufgetreten und gehört in die Pflege des Skills. Die DoD prüft dieser Report nicht.
