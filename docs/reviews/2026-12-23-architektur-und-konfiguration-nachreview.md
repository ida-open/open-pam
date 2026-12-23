# Review-Report: architektur-und-konfiguration, Nachreview — 2026-12-23

**Review-Art:** Design und Plan — Prüfung der Korrekturen zu F-72 bis F-88 (A) und der neuen Konfigurationsregel in der
Spezifikation (B) gegen Lastenheft, unveränderten Spezifikationstext, externen Vertrag und Hard Rules.

**Gegenstand** (uncommittet, Basis `8d38813`):

| Teil | Datei | SHA-256 |
|---|---|---|
| A | `docs/plan/adr/0001-modulschnitt.md` | `bfb434870df10c4ddbbfb7135c751f4131376cf0553c0bcc9b71a196f0c4e099` |
| A | `docs/plan/adr/README.md` | `13e3898c53ad2894790ab3fb535b52833e5104398ccb56f8c741cab059128f9b` |
| A | `spec/architecture.md` | `e631977021ce2caf52f4cc3deb46db35b0bb52175982e20599e9e6c1267124a8` |
| B | `spec/specification.md` | `4c76cc5b9331ca709a321b1c0dc3a96e32e51cb46f940acbd65573339bfcfceb` |

Die Vorfassungen tragen die SHA-256 aus dem Report `2026-12-23-architektur-modulschnitt`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`
- `open-iam:SPEC-674` bis `open-iam:SPEC-682` am Stand `2eb01bebb`
- `AGENTS.md`, `harness/conventions.md` und die Baseline-Module des Vorgänger-Reports
- Kein Finding sind die in §6 als offen geführten Punkte, darunter der Stand der Konfiguration in der BLF und das
  Vertragsmodul des Connectors. F-68 bis F-71 ruhen.

Das Feld `verifizierbar` ist bei jedem Finding „nein“: Kein Gate prüft den Inhalt dieser Dateien.

---

## A — Status von F-72 bis F-88

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-72 | behoben | `open-pam-api` darf Datentypen aus Adapterverträgen und BLF-Provisionierung verwenden |
| F-73 | behoben | Direkte Kanten von Kern, Anbindung und Adapter-API ergänzt; Rest für Adapter in F-94 |
| F-74 | teilweise | Die Sicht nennt den Pfad offen und verspricht nichts mehr; die ADR führt ihn nicht als offen |
| F-75 | behoben | `ARC-016` neu; die Zeile „Restore“ nennt `ARC-004` und `ARC-006` |
| F-76 | behoben | „Meldungen gegen die Abhängigkeitsrichtung“; die Sequenzen zeichnen Aufrufe |
| F-77 | behoben | `ARC-003`, `ARC-004` und `ARC-006` beginnen nichts Neues, Entzüge laufen weiter |
| F-78 | behoben | ADR Nr. 6 und Sicht §2 „Tests“ nennen `blf-testing` und den Ort des Parallellaufs |
| F-79 | behoben | `ARC-005` steht an der Grenze `ARC-014` |
| F-80 | teilweise | Kompositionskanten ergänzt; im Diagramm fehlen weiter Kanten der Tabelle, siehe unten |
| F-81 | behoben | `ARC-008` liest den Auftragszustand selbst |
| F-82 | behoben | `opt` statt `par`, mit Hinweis auf Abhängigkeiten und Schutzprioritäten |
| F-83 | behoben | Lesung der Zielumgebung in beiden Abläufen |
| F-84 | teilweise | Falsche Aussage entfernt; das neue Contra trifft auch die gewählte Option, siehe unten |
| F-85 | behoben | `ARC-008` liest den Deskriptor und reicht nur geprüfte Connectoren weiter |
| F-86 | behoben | Der Index nennt alle sieben Bezüge |
| F-87 | behoben | Nr. 1 der Entscheidung nennt die Sichtbarkeit im Artefakt |
| F-88 | behoben | Abschnitt „Grenze“ und Nr. 5 der Entscheidung |

**Rest zu F-74 (LOW):** Der noch fehlende Vertrag des Übergabepfads kann eine weitere Modulkante verlangen. Nach
`Accepted` wäre dafür eine neue ADR nötig; „Zu klären“ und die Trigger der ADR nennen den Punkt nicht.

**Rest zu F-80 (LOW):** Die Tabelle erlaubt dem Testkit `blf-api` und `blf-provisioning-api`, der Anbindung beide
PAM-APIs und `blf-api`, der Anwendungsschnittstelle und dem Kern Datentypen aus `blf-provisioning-api`. Das Diagramm
zeigt keine dieser Kanten und erklärt nur die ausgelassenen Pfeile auf `ARC-007`. Über welches Modul der Status anderer
Fachdomänen eintrifft, ist weiter nicht gesagt.

**Rest zu F-84 (LOW):** Als Nachteil von Option C steht, dass nur eine Importregel den Kern von Ports fernhält. In
Option E hat der Kern ebenfalls eine direkte Kante auf `blf-provisioning-api`, und die zweite Zeile der Fitness
Function ist genau diese Importregel.

**Kanten:** ADR-Tabelle und Tabelle in §2 sind deckungsgleich. Modulgraph und Komponentengraph sind zyklenfrei, auch
mit `ARC-016`. Die Abläufe passen zu den Kanten und den genannten internen Schnittstellen. Abweichend ist allein das
Diagramm (F-80, F-93).

## B — Konfigurationsregel: neue Findings

### F-89 — MEDIUM

- **Befund:** Die Übernahme verlangt eine Eignungsprüfung mit der neuen Fassung, und diese liest die Zielumgebung. Die
  unveränderte Tabelle der Freigabesperren unterscheidet nicht, mit welcher Fassung gelesen wurde: Ein Befund mit
  `INSTANCE` oder `UNKNOWN` sperrt alle Bindungen der Adapterinstanz. Meldet bei `UNKNOWN` keine andere Instanz `READ`,
  sperrt er alle Bindungen der Zielinstanz.
- **Szenario:** Jemand legt eine Fassung mit zu kurzer Zeitgrenze an und lässt sie prüfen. Die Umgebungsabfrage läuft in
  die Zeitgrenze. Alle Bindungen der einzigen Instanz an diesem Ziel werden gesperrt, offene Erweiterungen
  zurückgenommen und bestehende Zugriffe nach ihrer Entzugsvorgabe behandelt, obwohl die freigegebene Fassung
  einwandfrei arbeitet.
- **Quelle:** `LH-FA-18` (Instanzisolation); `LH-FA-18.a` Schritte 5 und 9
- **Pfad:** `spec/specification.md` · „ein Entwurf ohne Wirkung“, „`UNREADABLE` mit Ursache `INSTANCE`“
- **Klasse:** Entwurf wirkt auf den Betrieb

### F-90 — MEDIUM

- **Befund:** Freigabe und jede Bestätigung leeren `contributors` der Bindung. Wer Nachweise vorlegt, steht nur dort,
  nicht in `contributors` der Adapterinstanz. Die Bestätigung eines anderen Sperrgrunds prüft die Nachweise der neuen
  Fassung nicht, löscht aber den Eintrag. Die Übernahme vergleicht `submittedBy` nicht.
- **Szenario:** B ändert die Konfiguration, A legt die Nachweise für die neue Fassung vor. C bestätigt danach eine
  Sperre wegen geänderter Zielumgebung. A steht in keiner der beiden Mengen mehr und bestätigt die Übernahme auf Grund
  der eigenen Nachweise.
- **Quelle:** `LH-FA-03`, `LH-QA-02`; `SPEC-006`
- **Pfad:** `spec/specification.md` · „Freigabe und Bestätigung leeren die Menge der Bindung“, „Sie steht weder in
  `contributors` der Bindung“
- **Klasse:** Vier-Augen-Prinzip umgehbar

### F-91 — MEDIUM

- **Befund:** Ein Adapterwechsel auf eine neue Version kann `configurationKeys` ändern; PAM weist jede nicht genannte
  Einstellung ab. Die erneute Freigabe darf die Fassung nicht wechseln, denn `approvedConfigDigest` ändert allein die
  Übernahme. Ob die Übernahme bei einer `BLOCKED` Bindung und vor der erneuten Freigabe möglich ist, steht nirgends.
  Zugleich lässt `SPEC-006` bei der Freigabe Nachweise für die „dabei geprüfte Fassung“ zählen, die nach der Freigabe
  nicht mehr zählen, wenn sie nicht die freigegebene ist.
- **Szenario:** Version 2 eines Adapters liest eine Einstellung nicht mehr oder verlangt eine neue. Nach dem Austausch
  sind alle Bindungen ohne BLF-Anteil gesperrt. Die alte Fassung wird abgewiesen, die neue lässt sich mit der erneuten
  Freigabe nicht setzen. Weil Operationen des Wegs `PAM` nur bei `ACTIVE` beginnen, bleiben auch Widerruf und
  Sitzungsende liegen, bis der Betreiber zurückwechselt und erneut freigeben lässt.
- **Quelle:** `LH-FA-18`, `LH-FA-10`; `LH-FA-18.b` Schritt 4; `SPEC-001`, `SPEC-006`
- **Pfad:** `spec/specification.md` · „danach ändert ihn allein die Übernahme“, „PAM weist jede andere ab“
- **Klasse:** Zustand ohne Ausgang

### F-92 — MEDIUM

- **Befund:** Ein begonnener Vorgang des Wegs `PAM` endet mit der Fassung, unter der er begann. Nach der Übernahme zählt
  für diese Fassung aber kein Nachweis mehr, denn `configDigest` muss gleich `approvedConfigDigest` sein. Für Entzüge
  des Wegs `PAM` verlangt der unveränderte Text einen zählenden Nachweis der Operation.
- **Szenario:** Eine Rotation hat das neue Credential gesetzt, die Entwertung des alten steht noch aus. Eine Übernahme
  wird bestätigt. Die Entwertung ist an die alte Fassung gebunden, deren Nachweis nicht mehr zählt und auch nicht
  wieder zählen wird; das alte Credential bleibt gültig und wird nur noch als Exposition geführt.
- **Quelle:** `LH-FA-07`, `LH-FA-10`; `SPEC-006`; `LH-FA-18.a` „Wirkung einer Freigabesperre“
- **Pfad:** `spec/specification.md` · „endet mit der Fassung, unter der er begann“, „Für den Weg `PAM` gilt dieselbe
  Voraussetzung“
- **Klasse:** Sperre verhindert Einschränkung

### F-95 — LOW

- **Befund:** Die Folgen der Übernahme sind unvollständig nachgezogen. `approvedEnvironment` wird nicht gesetzt, auch
  wenn die Lesung mit der neuen Fassung andere Merkmale der Reichweite `INSTANCE` ergibt; dann folgt sofort
  `TARGET_ENVIRONMENT_CHANGED`. Ob die Übernahme andere Sperrgründe mitbestätigt, ist offen. Die Sperrtabelle und
  `SPEC-027` nennen als Anlass für `BINDING_REVALIDATION` weiter nur die erneute Freigabe.
- **Quelle:** `LH-FA-18.a` Schritte 6 und 9; `SPEC-027`
- **Pfad:** `spec/specification.md` · „PAM setzt `BINDING_REVALIDATION` und `approvedConfigDigest`“
- **Klasse:** Folgeänderung nicht nachgezogen

### F-96 — LOW

- **Befund:** `IDENTIFYING`-Einstellungen liegen nach der ersten Freigabe fest, die Schritte der Übernahme prüfen das
  aber nicht. Unklar bleibt der Fall, dass eine abweichende Fassung schon vor der ersten Freigabe angelegt war. Die
  Definition der Ablösung in `LH-FA-18.b` nennt diesen Anlass nicht; ob der Austausch der Komposition entfällt, ist
  deshalb nicht gesagt.
- **Quelle:** `SPEC-005`; `LH-FA-18.b`
- **Pfad:** `spec/specification.md` · „liegen fest, sobald eine Bindung der Adapterinstanz freigegeben ist“
- **Klasse:** Folgeänderung nicht nachgezogen

### F-97 — LOW

- **Befund:** Eine Fassung wird gehalten, „solange eine Bindung oder ein offener Vorgang sie nutzt“. Den Entwurf nutzt
  bis zur Übernahme niemand; nach dem Wortlaut wird gerade er nicht gehalten, obwohl `currentDigest` auf ihn zeigt.
- **Quelle:** `SPEC-005`
- **Pfad:** `spec/specification.md` · „ein offener Vorgang sie nutzt; `currentDigest` nennt die neueste“
- **Klasse:** Randfall im Schema

## A — neue Findings

### F-93 — LOW

- **Befund:** Der Pfeil „hängt ab von“ führt von `ARC-004` zu „Andere Fachdomänen“. §2 schließt eine Abhängigkeit von
  Open IAM und Open NET für jede Schicht aus, und §3 nennt `ARC-015` optional. Die Legende unterscheidet
  Modulabhängigkeit und Datenfluss zur Laufzeit nicht; dasselbe gilt für den Pfeil zu den Zugangsdaten.
- **Quelle:** `LH-QA-06`
- **Pfad:** `spec/architecture.md` · „Lifecycle --> Domains“
- **Klasse:** Regel und Tabelle nicht deckungsgleich

### F-94 — LOW

- **Befund:** ADR Nr. 4 und die Regel in §2 nennen für Adapter nur `open-pam-adapter-api` und `blf-provisioning-api`.
  Umgebungsabfrage und Connector verwenden unmittelbar `SecretRef`, `TenantId` und `TypedValue` aus `blf-api`. Für die
  eigenen Module ist diese Kante jetzt ausdrücklich genannt, für Adapter nicht.
- **Quelle:** `SPEC-002`, `SPEC-005`; `open-iam:SPEC-678` Nr. 1
- **Pfad:** `docs/plan/adr/0001-modulschnitt.md` · „Sie verwenden `open-pam-adapter-api` und `blf-provisioning-api`“
- **Klasse:** Regel und Tabelle nicht deckungsgleich

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/architecture.md` · ADR-Bezüge, zeitliche Schicht, Mermaid | geprüft, ohne Befund; nicht gerendert |
| `spec/architecture.md` · gegen die neue Konfigurationsregel | geprüft, kein Widerspruch |
| `docs/plan/adr/` · Form, Zitat `open-iam:SPEC-682`, Index | geprüft, ohne Befund |
| `spec/specification.md` · Entzüge der BLF unter der freigegebenen Fassung | geprüft, ohne Befund |
| `spec/specification.md` · Person, die die Konfiguration geändert hat | geprüft, bleibt dauerhaft ausgeschlossen |
| `spec/specification.md` · `ADAPTER_INSTANCE_CHANGED` in Tabelle und `SPEC-019` | geprüft, deckungsgleich |
| `spec/specification.md` · `AdapterInstanceLookup`, `InstanceView` | geprüft, ohne Befund |
| `spec/specification.md` · §6, sechs offene Festlegungen | geprüft, Zahl und Folgen stimmen |

## Summary

Gezählt sind die neuen Findings F-89 bis F-97. Die Reste zu F-74, F-80 und F-84 zählen nicht mit.

| Kategorie | A | B |
|---|---|---|
| HIGH | 0 | 0 |
| MEDIUM | 0 | 4 |
| LOW | 2 | 3 |
| INFO | 0 | 0 |

Von F-72 bis F-88 sind 14 behoben und 3 teilweise behoben (F-74, F-80, F-84).

**Finding-Klassen dieses Laufs:** Entwurf wirkt auf den Betrieb · Vier-Augen-Prinzip umgehbar · Zustand ohne Ausgang ·
Sperre verhindert Einschränkung (nach F-38, F-53, F-68 erneut) · Folgeänderung nicht nachgezogen · Randfall im Schema ·
Regel und Tabelle nicht deckungsgleich (nach F-73, F-80 erneut)

## Verdikt

**A — merge-blockierend:** nein. Kein MEDIUM ist offen. Die Reste zu F-74 und F-84 sowie F-94 stehen in der ADR und sind
nach `Accepted` nur durch eine neue ADR zu ändern.

**B — merge-blockierend:** ja, wegen F-89 bis F-92. Die Grundregel, dass eine Bindung nur ihre freigegebene Fassung
nutzt, trägt. Die Befunde entstehen dort, wo unveränderter Text noch von einer einzigen Fassung ausgeht.

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
