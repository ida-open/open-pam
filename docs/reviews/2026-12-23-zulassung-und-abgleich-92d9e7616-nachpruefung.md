# Review-Report: Zulassung und Abgleich mit open-iam 92d9e7616, Nachprüfung — 2026-12-23

**Review-Art:** Plan — Prüfung der Korrekturen zu F-257 bis F-277; geprüft ist der Unterschied zur Vorfassung und was
er berührt.

**Gegenstand** (uncommittet, Basis `7e07ffb`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `6d076f1da2723535c87f83b285d621af1d52509b8abc2efd54982573712abcae` |
| `spec/architecture.md` | `3370d3843351ae3a7f052a315a6a6c249c6cd05970cefe6eab554010b6ea66d1` |
| `docs/plan/adr/0001-modulschnitt.md` | `f397b1321e61a902b72d0e51b2c096b621a7e0fd06614c2ba5d78eb7c4e90306` |

Verglichen wurde mit der Vorfassung aus dem Report `2026-12-23-zulassung-und-abgleich-92d9e7616`; ihre drei Prüfsummen
stimmen mit den dort genannten überein.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`
- Externer Vertrag open-iam `92d9e7616`: `open-iam:SPEC-674` Nr. 3, `open-iam:SPEC-675` Nr. 5 bis 7,
  `open-iam:SPEC-677` Nr. 1, 2 und 7, `open-iam:SPEC-678` Nr. 1
- Auskunft von open-iam zu mehreren Aufträgen einer Übernahme, laut Auftrag ein nicht entschiedener Vorschlag
- Feste Entscheidungen des Auftraggebers wie im ersten Report.
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Beleg am jetzigen Text |
|---|---|---|
| F-257 | behoben | „Unbekannte Antwort“ meint nur noch die Sperre der Bindung oder Adapterinstanz und verweist sonst auf „Zulassung des Adapters“ |
| F-258 | teilweise | Die Herkunft wird vor dem Erzeugen und ohne Initialisierung bestimmt, `create` ist die Funktion von PAM. Schema und Bezug zur Erzeugungsfunktion fehlen: F-282 |
| F-259 | behoben | `PAM_ADAPTER_UNUSABLE` steht in Schritt 9, LH-FA-18.b, `SPEC-001` und §4; Ende und Exposition sind geregelt. Folge: F-283 |
| F-260 | teilweise | Ein fehlender Eintrag hebt nichts auf; der Neustart ist benannt. Die Datenstruktur trägt die Regel nicht: F-280 |
| F-261 | teilweise | Die Nachfolge ist Regelweg, der Rest steht in §6. Ihr Schritt 1 verlangt aber, was ein gesperrter Adapter nicht leisten kann: F-278 |
| F-262 | behoben | `retireBinding` gilt für jede Bindung, `RETIRED` in PAM erst nach dem Erfolg in der BLF |
| F-263 | behoben | Diagramm, `ARC-012` und ADR behandeln jede Bindung als in der BLF vorgelegt; die Überschneidung prüft die BLF |
| F-264 | behoben | Berechtigungen nur für Aufrufe von PAM selbst; `SPEC-039` trägt Person, Stände und unbekannte Antwort. Folgen: F-284, F-285 |
| F-265 | wartet auf Entscheidung | Auftraggeber |
| F-266 | behoben | `ADOPTED_INCOMPLETE` gibt dem Fall ein Ende. Folgen: F-279, F-281 |
| F-267 | behoben | Eine Überschrift `SPEC-030` |
| F-268 | behoben | Neutrale Aufträge und Übernahmen senden im Ausfall nichts; ein wartender Entzug ist Exposition |
| F-269 | behoben | Die Regel nennt Konto und Version und nimmt die bestätigte Abwesenheit aus |
| F-270 | behoben | Alle Abweisungen von `confirmAbsence` sind genannt und werden vor jeder Feststellung geprüft |
| F-271 | behoben | Exposition, erneute Löschfreigabe und die Ausnahme nach einem Verwerfen stehen da. Folge: F-284 |
| F-272 | behoben | `BLOCKED` wird übernommen, ein nicht lesbarer Stand hält alles an; nach einem Restore wird bei teilweiser Geltung die ganze Bindung neu aufgebaut |
| F-273 | behoben | PAM antwortet nach 3 Sekunden, die BLF wartet 5 |
| F-274 | behoben | `ARC-008` liest die Beschreibung, erzeugt wird erst nach der Zulassung; `AdapterInstanceLookup` kommt beim Erzeugen |
| F-275 | wartet auf Entscheidung | Auftraggeber |
| F-276 | behoben | Beim regelmäßigen Fragen setzt erst die zweite unbeantwortete Frage die Freigabesperre; Freigaben scheitern schon nach der ersten |
| F-277 | bekannte Folge | Bleibt laut Auftrag stehen |

## Findings — HIGH

Keine.

## Findings — MEDIUM

### F-278 — MEDIUM

- **Befund:** Der Regelweg bei dauerhaft gesperrtem Adapter scheitert an seinem ersten Schritt. Die Nachfolge verlangt
  beendete Vorgänge des Wegs `PAM`, und „die übrigen Voraussetzungen gelten unverändert“. Der gesperrte Adapter wird
  aber nicht aufgerufen und kann keinen Vorgang beenden.
- **Fehlerfall:** Ein Adapter wird wegen Schadcodes gesperrt, während eine Sitzung läuft oder ein Passwortwechsel offen
  ist. Die Nachfolge ist unzulässig, „sonst bleibt nur der Neuaufbau“. Der verlangt den verifizierten Entzug über
  denselben Adapter. Die BLF-Aufträge warten in `RETRYABLE` und lassen sich nicht verwerfen. Der Bereich bleibt belegt,
  obwohl die BLF die Nachfolge zuließe.
- **Quelle:** `LH-FA-10`, `LH-FA-18`; `open-iam:SPEC-675` Nr. 7 b): Die Gründe für `BINDING_IN_USE` nennen keine
  Vorgänge der Fachdomäne.
- **Pfad:** `spec/specification.md` · „Offene Credential- und Sitzungsvorgänge der alten Bindung sind beendet“ (Z. 790);
  „die übrigen Voraussetzungen gelten“ (Z. 806)
- **Vorschlag:** Für einen gesperrten Adapter ausnehmen: Offene Vorgänge des Wegs `PAM` hindern die Nachfolge nicht.
  Beide Personen bestätigen sie im Antrag; PAM ordnet sie der neuen Bindung als Exposition zu und klärt sie über den
  neuen Adapter. Dazu nennen, dass `PTC-CT-08` auch den alten Adapter betrifft: Liegt der Nachweis nicht vor der Sperre
  vor, wird er nur an einem getrennten Testziel ohne echte Zugangsdaten erbracht.
- **Verifizierbar:** nein · **Klasse:** Ausweg nicht begehbar

### F-279 — MEDIUM

- **Befund:** Weist der `OrderStore` von PAM einen späteren Auftrag einer Übernahme ab, hat der Antrag kein Ende.
  `ADOPTED` verlangt den Nachweis, `FAILED` einen verworfenen Auftrag oder eine überholte Sollversion, `STALE`, dass PAM
  gar keinen Auftrag angenommen hat. Nichts davon trifft zu.
- **Fehlerfall:** Freigegeben ist nur das Entfernen von X; M ist schon Mitglied und verlangt, steht also nicht in den
  Unterschieden. Der Entzug wartet, weil das Ziel belegt ist. Inzwischen entfernt jemand M von Hand. Der Vorab-Abgleich
  verlangt jetzt auch ein Hinzufügen, die BLF will dafür einen Auftrag anlegen, und PAM weist ihn zu Recht ab. Der
  Entzug von X wird verifiziert, der Nachweis kann ausbleiben. Der Antrag bleibt dann in `EXECUTING`, ist nicht
  zurückziehbar, sperrt jeden weiteren Antrag, und ein Auftrag zum Verwerfen fehlt.
- **Quelle:** `open-iam:SPEC-677` Nr. 1 f): „Verlangt der Unterschied eine Operation einer Art, für die in dieser
  `desiredVersion` kein offener Auftrag besteht, legt die Bibliothek ihn an“. Was die BLF nach der Abweisung mit der
  Übernahmeabsicht tut, steht dort nicht. Auch der Vorschlag von open-iam („entsteht keiner“) lässt es offen.
- **Pfad:** `spec/specification.md` · „nur, wenn jede Operation in den freigegebenen Unterschieden liegt“ (Z. 491);
  „`FAILED`, wenn einer verworfen oder die Sollversion überholt ist“ (Z. 1395)
- **Vorschlag:** Weist PAM einen Auftrag zu einem Antrag ab, zu dem es schon einen angenommen hat, nimmt es keinen
  weiteren an, `ReleaseCheck` antwortet `WITHDRAWN`, und der Antrag ist ohne Nachweis `FAILED`, sobald kein Aufruf mehr
  offen ist. Wie die BLF ihre Übernahmeabsicht in diesem Fall beendet, in §6 aufnehmen und open-iam mitgeben.
- **Verifizierbar:** nein · **Klasse:** Zustand ohne Ende

### F-280 — MEDIUM

- **Befund:** Der Schutz gegen verschwundene Einträge hat keinen Träger. Er beruht darauf, dass jeder Mandant „die
  Kennung mit der Freigabesperre“ festhält; `Hold` trägt nur `code` und `since`. Eine Rücknahme hat in `AdapterApproval`
  gar keine Kennung. Außerdem sagt der Text „`outageLimit` greift nicht“, antwortet der BLF aber `UNAVAILABLE`, und
  gerade darauf wendet sie die Frist an.
- **Fehlerfall 1:** Ein Eintrag wird gelöscht, danach startet PAM neu. Das Programm findet in `holds` nur
  `PAM_ADAPTER_BLOCKED` ohne `blockId` und kann den fehlenden Eintrag nicht zuordnen. Bei gültiger Freigabe antwortet es
  `ADMITTED`: Eine Person allein hat die Sperre aufgehoben.
- **Fehlerfall 2:** Prozess A liest die Sperre, Prozess B noch nicht; seine letzte Antwort war `ADMITTED`. Der Eintrag
  verschwindet. B erkennt das an der Freigabesperre und antwortet `UNAVAILABLE`. Die BLF in B lässt Lesen und Entzug bis
  zu 24 Stunden mit dem gesperrten Adapter weiterlaufen.
- **Quelle:** `LH-FA-18`; `open-iam:SPEC-677` Nr. 2 a) 6.
- **Pfad:** `spec/specification.md` · „Hold { code: ErrorCode, since: Instant }“ (Z. 1096); „jeder Mandant hält die
  Kennung mit der Freigabesperre fest“ (Z. 1207)
- **Vorschlag:** `Hold` um `sourceRef: Text?` ergänzen, mit der `blockId` oder einer neuen Kennung der Freigabe.
  Antwortet die Quelle, fehlt ihr aber ein bekannter, nicht aufgehobener Eintrag, lautet die Antwort `DENIED`, bei einer
  Sperre mit deren `lockId`. `UNAVAILABLE` bleibt für eine nicht lesbare Quelle.
- **Verifizierbar:** nein · **Klasse:** Regel ohne Datenfeld

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-281 | LOW | Zwei Stellen kennen `ADOPTED_INCOMPLETE` nicht. Die Grenze sagt für jede nur teilweise ausgeführte Übernahme, die Ressource bleibe fremd; mit Nachweis gilt sie laut Schritt 5 als verwaltet. Nach einem Restore wird ein Antrag mit Nachweis immer `ADOPTED`, auch wenn einer seiner Aufträge verworfen ist; der Grant könnte dann als bereit gelten. | `SPEC-037` | `spec/specification.md` · „Endet eine Übernahme nach einem Teil ihrer Änderungen“ (Z. 541); „Allein wenn der Eigentumsnachweis im wiederhergestellten Stand“ (Z. 1400) | In der Grenze „ohne Eigentumsnachweis“ ergänzen; nach dem Restore bei einem verworfenen oder nicht verifizierten Auftrag `ADOPTED_INCOMPLETE` | Zwei Regeln widersprechen sich |
| F-282 | LOW | Rest von F-258. Die Beschreibung „nennt auch die Einstiegsklassen“, `PamAdapterProfile` hat dafür kein Feld. Die Funktion zum Erzeugen kommt vom Consumer; nichts prüft, dass sie eine der genannten Klassen erzeugt. Fall: Sie erzeugt eine Klasse aus einem zweiten Artefakt, die geprüfte Datei passt, und ungeprüfter Code läuft unbemerkt. | `SPEC-004` | `spec/specification.md` · „Sie nennt auch die Einstiegsklassen“ (Z. 857) | Feld `entryClasses: List<Text>` ergänzen. Nach dem Erzeugen prüft PAM zusätzlich Klasse und Herkunft des Objekts; bei einer Abweichung kein Aufruf | Angabe ohne Feld |
| F-283 | LOW | `PAM_ADAPTER_UNUSABLE` und `PAM_ADMISSION_UNAVAILABLE` entstehen je Prozess, die Freigabesperre gilt je Bindung und endet „selbsttätig“. Fall: Prozess A kann den Adapter nicht erzeugen, B schon. B beendet die Sperre, die A setzt; sie wechselt minütlich, und jedes Mal wird neu geprüft und auditiert. | `open-iam:SPEC-678` Nr. 1 („je Instanz“) | `spec/specification.md` · „eine Abweichung endet erst mit einem Neustart“ (Z. 697) | Festlegen, dass nur der meldende Prozess seinen Befund beendet oder dessen Ausscheiden, und die Sperre endet, wenn keiner mehr besteht | Zuständigkeit offen |
| F-284 | LOW | Jedes Wiedererscheinen gilt als Widerlegung. Legt PAM die Ressource nach der Bestätigung für einen neuen Bedarf selbst wieder an, setzt es beide zutreffenden Feststellungen auf `REFUTED` und führt den genehmigten Zugang als Exposition. | `open-iam:SPEC-675` Nr. 6: „Der Vermerk entfällt auch mit einer eigenen Anlage in `APPLIED`“ | `spec/specification.md` · „Taucht die Ressource später wieder auf, ist“ (Z. 401); „`REFUTED` setzt PAM an beiden“ (Z. 1355) | „ohne eigene Anlage seit der Bestätigung“ ergänzen und an die Meldung der BLF binden | Bedingung zu weit |
| F-285 | LOW | `AbsenceStatement.accessId` ist Pflicht und `Text`, an den beiden anderen Stellen ist `accessId` `UUID?`. Zeigt `binding` keine Zugangskennung, lässt sich die Feststellung nicht speichern. | `open-iam:SPEC-675` Nr. 5: „accessId: UUID?“ | `spec/specification.md` · „bindingVersion: Long, accessId: Text“ (Z. 1345) | `UUID?`; ohne Kennung nimmt PAM keine Feststellung an und nennt das als Hindernis | Typ weicht ab |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-286 | INFO | „Höchstens einen offenen je Art“ ist an 92d9e7616 schon Vertrag, aber in Nr. 1, nicht in Nr. 7 b): „Je Art ist höchstens ein Auftrag offen.“ Nr. 1 f) lässt die BLF in derselben Sollversion auch einen weiteren Auftrag anlegen, wenn keiner dieser Art offen ist. Für §6 bleibt damit vor allem offen, ob das für die Übernahme gilt und wann sie endet. | `open-iam:SPEC-677` Nr. 1 | `spec/specification.md` · „höchstens einen offenen je Art“ (Z. 490) | Verweis ungenau |
| F-287 | INFO | „Die Bindung bleibt dann bestehen“ folgt auf den verworfenen Rest, der die Stilllegung gerade nicht hindert, meint aber den nicht verworfenen. Der Satz stand schon in der Vorfassung. Klarer: „Bei `BINDING_IN_USE` bleibt die Bindung bestehen“. | — | `spec/specification.md` · „Die Bindung bleibt dann bestehen“ (Z. 825) | Bezug unklar |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Vorschlag von open-iam zur Übernahme | Zwei Aufträge, Entzug zuerst, zweiter Entzug nach Ende des ersten, neutraler Auftrag ohne Operation und Ende nach einem Verwerfen passen zu Schritt 5 und `SPEC-037`; Ausnahme F-279 |
| Wortlaut an 92d9e7616 zur Übernahme | Vereinbar: `open-iam:SPEC-677` Nr. 1 verlangt dieselbe Reihenfolge. Nach einem verworfenen Entzug dürfte die BLF erweitern; `ReleaseCheck` verhindert das |
| Vorschlag als geltender Vertrag dargestellt? | Nein. Schritt 5 formuliert Regeln von PAM, §6 führt den Abschluss als offen |
| Entscheidung 0200 von open-iam | Kommt nicht vor |
| Architektur | Diagramm, `ARC-008`, `ARC-012` und Fehlertabelle stimmen mit der Spezifikation überein; keine Zeit- oder ADR-Bezüge |
| Modulschnitt (ADR) | Status Proposed. Das verbliebene Argument gegen Alternative C trägt: Änderungen an Ports treffen sonst das Modul mit den fachlichen Entscheidungen. Das weggefallene Argument stimmte nicht mehr |

## Nicht geprüft

- Unveränderte Teile der Spezifikation, soweit keine Korrektur sie berührt.
- Die Umsetzung in der BLF; laut §6 steht sie aus. Es gibt keinen Code, an dem sich ein Fall ausführen ließe.
- Der Vorschlag von open-iam an der Quelle: Er liegt nur als Auskunft vor. Neuere Stände als `92d9e7616` sind nicht
  abgeglichen.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 3 |
| LOW | 5 |
| INFO | 2 |

Von 21 früheren Findings sind 15 behoben, 3 teilweise (F-258, F-260, F-261), 2 warten auf den Auftraggeber (F-265,
F-275), 1 bleibt als bekannte Folge stehen (F-277).

## Verdikt

**Noch nicht freigeben.** F-278, F-279 und F-280 vorher beheben. Für F-279 gehört die Frage nach dem Ende der
Übernahmeabsicht zusätzlich an open-iam, solange der Vorschlag dort noch offen ist. Architektur und Modulschnitt sind
ohne Befund.
