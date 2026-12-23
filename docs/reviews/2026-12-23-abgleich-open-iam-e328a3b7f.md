# Review-Report: Abgleich mit open-iam e328a3b7f — 2026-12-23

**Review-Art:** Plan — Prüfung der nachgezogenen Dokumente gegen Lastenheft, Hard Rules und externen Vertrag.

**Gegenstand** (uncommittet, Basis `1568888`):

| Datei | SHA-256 |
|---|---|
| `spec/specification.md` | `38fadda2776e3c0115ff08458ca449e3e4d6fdbf211261a5657704d9c384434d` |
| `spec/architecture.md` | `1727c4ee86a665e87a136e25d550ff316fea4c6ed44887d8b2718474021e1f63` |
| `docs/plan/adr/0001-modulschnitt.md` | `85fa7e21b85d4446eaa95b0c17a54aaaafdc1925c2c950e57b4807aea362bb80` |

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Deshalb: Kennung, nicht Adresse, und
> eine Baseline-Stelle als Tag + Pfad in Inline-Code statt als Link. Ein `pfad`-Feld auf den geprüften Gegenstand
> zitiert den Stand des Laufs.

**Eingangs-Kontext:**

- `spec/lastenheft.md`, SHA-256 `ba5bd1bbe66ef18381566444005803db03141261d2019ec74691a54b9ab6b734`: `LH-FA-10`,
  `LH-FA-12`, `LH-FA-13`, `LH-FA-14`, `LH-FA-17`, `LH-FA-18`, `LH-QA-06`, `LH-QA-08`
- Externer Vertrag open-iam `e328a3b7f`: `open-iam:SPEC-357`, `open-iam:SPEC-428`, `open-iam:SPEC-443`,
  `open-iam:SPEC-446`, `open-iam:SPEC-674` bis `open-iam:SPEC-682`; Vergleichsstand `1ef8d8a37`
- `AGENTS.md` (Hard Rules), `harness/conventions.md`
- Bewusste Festlegungen laut Auftrag sind kein Finding: keine Änderung der Teile einer laufenden Bindung, offene Punkte
  in §6, der Freigabeantrag an sich.
- Die Vorschläge stehen auf Wunsch des Auftraggebers dabei. Das Feld `verifizierbar` ist überall „nein“: Kein Gate
  prüft den Inhalt.

---

## Durchgespielte Abläufe

| Ablauf | Ergebnis |
|---|---|
| Neue Fassung neben laufender Bindung: Vorlage, Ablehnung | trägt; die geltende Fassung läuft weiter, eine stehen gebliebene Vorlage kann nur PAM freigeben |
| Dasselbe: Freigabe, was beide Personen sehen | Lücke bei `unguardedClasses`: F-182 |
| Dasselbe: Sperre dazwischen und unbekannte Antwort | Sackgasse: F-178; falsche Erkennung nach einem Restore: F-177 |
| Geänderte Konfiguration | trägt im Betrieb; Aufbewahrung zu kurz: F-179; nach einem Restore zu früh: F-181 |
| Versionswechsel mit neuer Konfiguration | trägt; erneute Vorlage darf den Prüfwert ändern, `PTC-CT-08` ist genannt |
| Nachfolge | trägt; Ausnahme nach einem Restore: F-176 |
| Letzter Bedarf mit nachträglicher Löschfreigabe | trägt; ein neuer Bedarf beendet die Freigabe oder lässt sie abweisen |
| Start mit `InitializationHoldCheck` | trägt; auch ein verspätet wirkender Aufruf erweitert nichts, weil die Freigabe die Bestätigung löscht |
| Adapterprüfung und Sperren beim Start | mit dem Arbeitsbereich für externe Module nicht ausführbar: F-184 |
| Restore, „Warten“, `noHiddenObjects` | Entzug kann zu Unrecht als erfüllt gelten: F-176, F-180 |

Einen Zugang, den nie zwei Personen genehmigt haben, erzeugt keiner dieser Abläufe.

## Neue Findings — HIGH

### F-176 — HIGH

- **Befund:** `noHiddenObjects` ist nur Pflicht, „wenn seit der letzten Freigabe ein Restore angegeben wurde“; sonst ist
  es `false`. Das Kennzeichen der BLF endet aber nicht mit irgendeiner Freigabe nach dem Restore. Es endet allein mit
  der Freigabe einer inhaltlich unveränderten Fassung, gleich was der Antrag dazu sagt. Die Freigabe, die das Warten
  beendet, kann deshalb eine sein, bei der PAM den beiden Personen die Bestätigung nicht zeigt.
- **Szenario:** Ein Restore stellt Konfiguration D1 wieder her; D2 war später in Betrieb, und D1 → D2 ist belegt. Zwei
  Personen geben D3 frei, belegt gegen D1. `configDigest` wechselt, also ist `noHiddenObjects = false`. D2 → D3 ist
  nicht belegt, die Bindung wartet weiter. Ein Mitglied, das D2 unter anderer Schreibweise angelegt hat, zeigt D3 nicht;
  sein Entzug wartet. Später ändert ein Antrag der Art `APPROVAL` nur `required`. Wegen des Kennzeichens führt die BLF
  eine vorgelegte Fassung. Seit der letzten Freigabe gab es keinen Restore, also zeigt PAM nichts und setzt `false`. Die
  Freigabe beendet das Warten, das nächste Lesen zeigt das Mitglied nicht, und der Entzug ist `VERIFIED`. Der Zugang
  besteht im Ziel weiter und gilt als entzogen.
- **Weitere Wege zum selben Fehler:** Die erste Freigabe einer Nachfolgerin beendet das übernommene Kennzeichen nicht,
  die zweite schon. Hat sich `maxEnvironmentAge` seit der letzten Freigabe geändert, weicht `confirmationMaxAge` ab;
  auch dann wirkt erst der zweite Antrag, den „Restore“ Nr. 4 mit Bestätigung verlangt und `SPEC-034` ohne sie vorsieht.
- **Quelle:** `LH-FA-10`, `LH-FA-17`; `open-iam:SPEC-675` Nr. 3 b) („Das Kennzeichen endet allein mit …“) und Nr. 7 c)
- **Pfad:** `spec/specification.md` · „vorgelegter Fassung, wenn seit der letzten Freigabe ein Restore angegeben wurde“
- **Vorschlag:** Die Pflicht nicht an die letzte Freigabe binden, sondern an das Kennzeichen: PAM hält je Bindung fest,
  dass seit dem letzten Restore noch keine Freigabe es beendet hat, und verlangt die Bestätigung bei jedem Antrag, der
  es beenden kann. Bei einer Nachfolge geht der Vermerk mit über.
- **Klasse:** Bedingung prüft den falschen Zeitpunkt

## Neue Findings — MEDIUM

### F-177 — MEDIUM

- **Befund:** Bei einer vorher `ACTIVE` Bindung gilt ein Aufruf als gewirkt, wenn „die geltende Fassung den Inhalt des
  Antrags trägt“. Nach einem Restore kann eine Vorlage denselben Inhalt haben wie die geltende Fassung. Dann ist das
  Merkmal schon vor dem Aufruf erfüllt. Zugleich steht die vorgelegte Fassung noch da, was „keiner hat gewirkt“ heißt.
  Welche Regel vorgeht, steht nicht da.
- **Szenario:** Zwei Personen bestätigen nach einem Restore `noHiddenObjects` mit unverändertem Inhalt. Der Aufruf
  scheitert ohne Antwort und hat nicht gewirkt; die Prüfung vor der Wiederholung scheitert, weil eine Sperre der
  Adapterinstanz hinzukam. PAM liest `binding`, findet den Inhalt in der geltenden Fassung und führt den Antrag als
  `APPROVED`. In der BLF wartet die Bindung weiter, und der nächste Antrag verlangt die Bestätigung nicht mehr (F-176).
- **Quelle:** `LH-FA-12`; `open-iam:SPEC-675` Nr. 3 b) und Nr. 5 a)
- **Pfad:** `spec/specification.md` · „die geltende Fassung den Inhalt des Antrags trägt. Steht die vorgelegte Fassung“
- **Vorschlag:** Zuerst prüfen, ob die vorgelegte Fassung mit `blfVersion` noch steht. Den Inhaltsvergleich nur
  verwenden, wenn er sich vor dem Aufruf unterschied.
- **Klasse:** Erkennungsmerkmal nicht eindeutig

### F-178 — MEDIUM

- **Befund:** Verlässt die geltende Fassung `ACTIVE`, entfällt die vorgelegte. Nach einer unbekannten Antwort steht dann
  weder die vorgelegte Fassung da, noch trägt die geltende den Inhalt des Antrags. Nach dem Wortlaut lässt sich „beides
  nicht feststellen“; der Antrag bleibt in `EXECUTING`, das weder zurückziehbar noch ersetzbar ist.
- **Szenario:** Ein Antrag der Art `CONFIGURATION` endet mit unbekannter Antwort und hat nicht gewirkt. Eine Person
  sperrt den Adapter, PAM ruft `blockBinding`, die vorgelegte Fassung entfällt. Die Sperre wird später behoben. Der
  Rückweg verlangt einen neuen Antrag; der alte lässt ihn nicht zu. Die Bindung bleibt gesperrt, und ihre Entzüge laufen
  nicht mehr. Der offene Punkt in §6 geht dagegen davon aus, dass Entzüge weiterlaufen.
- **Abgrenzung:** Dieser Fall ist am neuen Stand entscheidbar. Trägt die geltende Fassung den Inhalt nicht, hat keine
  Freigabe gewirkt, und ein verspäteter Aufruf ist `OBJECT_VERSION_CONFLICT`. Er gehört nicht zu dem, was auf open-iam
  wartet.
- **Quelle:** `LH-FA-10`; `open-iam:SPEC-675` Nr. 5 a) („Verlässt die geltende Fassung `ACTIVE`, entfällt …“)
- **Pfad:** `spec/specification.md` · „Lässt sich beides nicht feststellen, bleibt der Ausgang ungeklärt“
- **Vorschlag:** Festlegen: War die Bindung vorher `ACTIVE`, wich der Inhalt ab und fehlt er jetzt in der geltenden
  Fassung, hat keiner gewirkt, sobald auch die vorgelegte fehlt. Den ungeklärten Rest in §6 entsprechend verkleinern.
- **Klasse:** Ablauf endet in einer Sackgasse

### F-179 — MEDIUM

- **Befund:** Die Aufbewahrung ist kürzer, als der Vertrag verlangt.
  - Nachweise hält der Betreiber „so lange vor wie die Fassung“. Einen Nachweis `PTC-CT-08` verlangt die BLF auch dann
    noch, wenn eine Sicherung einen Stand nennt, von dem aus der frühere über solche Nachweise erreichbar ist.
  - `SPEC-005` nennt weder die in der BLF noch vorgelegte Fassung noch die Stände eines Kennzeichens nach einem Restore.
- **Szenario:** Eine Sicherung nennt D1. Danach gelten D2 und dann D3; keine Sicherung enthält D2. PAM löscht D2, der
  Betreiber mit ihr die Nachweise D1 → D2 und D2 → D3. Nach dem Restore auf D1 erfährt die BLF weder von D2 noch von D3,
  die Bindung wartet nicht. Was D1 im Ziel nicht findet, gilt als fehlend, und sein Entzug wird `VERIFIED`.
- **Zweites Szenario:** Ein Antrag ist `STALE`, seine Fassung nicht mehr die neueste und deshalb gelöscht. Der verspätet
  wirkende Aufruf gibt sie noch frei. Jeder Zugriff endet mit `CONNECTOR_CONFIGURATION_INVALID`, auch jeder Entzug.
- **Quelle:** `LH-FA-17`; `open-iam:SPEC-675` Nr. 3 b) („solange die geltende oder vorgelegte Fassung …“)
- **Pfad:** `spec/specification.md` · „der Betreiber übergibt sie der BLF mit der Komposition und hält sie so lange vor“
  und „**Aufbewahrung:** Eine Fassung bleibt erhalten“
- **Vorschlag:** Die Fristen aus Nr. 3 b) übernehmen: vorgelegte Fassung und Kennzeichen ergänzen, für `PTC-CT-08` die
  Kette ab jedem gesicherten Stand nennen.
- **Klasse:** Pflicht des externen Vertrags fehlt

### F-180 — MEDIUM

- **Befund:** „Restore“ Nr. 1 lässt nach einem Nachtrag einen neuen Start zu und sagt nur, dass er „keinen neuen
  Restore“ angibt. Die BLF ergänzt festgehaltene Stände aber nur bei einer Initialisierung mit derselben `restoreId`.
  Ohne Angabe fügen später gelieferte Nachweise keinen Stand hinzu.
- **Szenario:** Beim ersten Start nach dem Restore fehlt ein Adapter und mit ihm der Nachweis D1 → D2. Er wird
  nachgetragen. Der Betreiber liest den Satz so, dass er beim zweiten Start gar keinen Restore angibt. D2 wird nicht
  festgehalten, die Bindung mit D1 wartet nicht, und ein Entzug, dessen Inhalt D1 nicht zeigt, gilt als erfüllt.
- **Quelle:** `LH-FA-17`; `open-iam:SPEC-675` Nr. 3 b); `open-iam:SPEC-428`
- **Pfad:** `spec/specification.md` · „Start. Dieser gibt keinen neuen Restore an; der laufende Abgleich“
- **Vorschlag:** Vorgeben, dass jeder Start bis zur Freigabe der Restore-Sperre dieselbe `restoreId` angibt, und dass
  alle vorhandenen Nachweise `PTC-CT-08` beim ersten Start vorliegen.
- **Klasse:** Pflicht des externen Vertrags fehlt

### F-181 — MEDIUM

- **Befund:** Bevor nach einem Restore ein weiterer Stand freigegeben wird, muss die Fachdomäne einen vollständigen
  Bestandslauf abwarten und klären, was er meldet, oder den Nachweis für jeden festgehaltenen Stand erbringen. Die BLF
  prüft das ausdrücklich nicht. PAM nennt diese Pflicht nirgends.
- **Szenario:** Zwei Personen bestätigen nach dem Restore, dass es keine verborgenen Objekte gibt. Unmittelbar danach
  geben sie D3 frei, belegt gegen D1. Ein Konto, das nach der Sicherung unter D2 entstand, hätte der Bestandslauf mit D1
  gemeldet; D3 findet es nicht. Kein Lauf meldet das Konto mehr, sein Zugang bleibt unbemerkt.
- **Quelle:** `LH-FA-14`, `LH-FA-17`; `open-iam:SPEC-675` Nr. 3 b), letzter Absatz
- **Pfad:** `spec/specification.md` · „**Geänderte Konfiguration:** Jede Bindung nutzt die Fassung“
- **Vorschlag:** Als Bedingung der Übernahme, der Aktualisierung mit neuer Fassung und der Nachfolge aufnehmen.
- **Klasse:** Pflicht des externen Vertrags fehlt

### F-182 — MEDIUM

- **Befund:** Die BLF bestimmt `unguardedClasses` je Vorlage neu. PAM kennt die Liste erst nach dem Stellen. Person A
  sieht die Unterschiede aber vorher und trägt damit eine Angabe, die ihr nicht vorlag. Bei `CONFIGURATION` sagt die
  Tabelle in `SPEC-034` außerdem, die Art übernehme nur Fassung, Umgebung und Nachweise; tatsächlich gilt nach der
  Freigabe auch die neue Liste.
- **Szenario:** Eine Klasse war nur für Entzüge nutzbar. Ihr Nachweis kommt hinzu, und A stellt einen Antrag für eine
  neue Zeitgrenze. Die Vorlage nennt die Klasse nicht mehr. Mit der Freigabe darf die BLF dort wieder anlegen und
  erweitern. A hat das nie gesehen, und nach der Tabelle ist es nicht Teil der Übernahme.
- **Quelle:** `LH-FA-13`; „Freigabeantrag“ Nr. 1 und 2; `open-iam:SPEC-675` Nr. 5 a)
- **Pfad:** `spec/specification.md` · „`unguardedClasses` deren Liste“ und „| `CONFIGURATION` | Fassung der“
- **Vorschlag:** Weicht die Liste nach der Vorlage vom letzten freigegebenen Stand ab, bestätigt A den ergänzten Inhalt,
  bevor der Antrag freigebbar ist. Die Tabelle um `unguardedClasses` ergänzen.
- **Klasse:** Entscheidung ohne vollständigen Stand

### F-183 — MEDIUM

- **Befund:** Die Architektur legt neu fest, dass der Kern Datensätze allein über den Arbeitsbereich für externe Module
  hält. Dessen Tabellen sind mandantengebunden; eine Tabelle ohne Mandant ist ein Programmfehler, und eine Transaktion
  gilt für genau einen Mandanten. Die Spezifikation führt Daten ohne Mandant (`AdapterApproval`, `AdapterBlock`,
  `PamTargetSystem`) und prüft Überschneidungen über alle Bindungen der Installation.
- **Szenario:** Zwei Mandanten geben an derselben Zielinstanz je eine Bindung ohne BLF-Anteil für denselben Bereich
  frei. PAM kann die Bindung des anderen Mandanten nicht lesen und beide Freigaben nicht nacheinander ausführen. Der
  verlangte Befund `BINDING_OVERLAP` bleibt aus, und die BLF kennt diese Bindungen nicht.
- **Quelle:** `LH-FA-13` (Negative); `open-iam:SPEC-446` Nr. 2, Nr. 3 a) und Nr. 7
- **Pfad:** `spec/architecture.md` · „Eigene Datensätze hält der Kern allein über den Arbeitsbereich“;
  `spec/specification.md` · „auf Überschneidung mit allen anderen PAM-Bindungen der“
- **Vorschlag:** Klären, woher Daten der Installation kommen: als Angabe der Komposition oder über eine Erweiterung in
  open-iam. Bis dahin als offenen Punkt in §6 führen, mit der Folge für Bindungen ohne BLF-Anteil.
- **Klasse:** Regel nicht umsetzbar

### F-184 — MEDIUM

- **Befund:** Der Arbeitsbereich weist Aufrufe von PAM ab, solange die Initialisierung nicht `READY` ist. PAM muss
  Adapterfreigaben und Adaptersperren aber vorher kennen: Es prüft jeden Adapter, „bevor es seinen Connector an die
  BLF-Komposition weitergibt“, und das geschieht vor `initialize`. Nur für den Restore steht da, dass der Betreiber den
  Stand übergibt.
- **Szenario:** Eine Person sperrt einen Adapter wegen Verdachts gegen seinen Code. Nach einem Neustart kann PAM die
  Sperre vor der Komposition nicht lesen. Entweder bindet es den verdächtigen Adapter ein, oder es bindet keinen ein,
  und alle Entzüge stehen.
- **Quelle:** `LH-FA-18` (Prüfung der Komposition); `open-iam:SPEC-446` Nr. 7 a); `open-iam:SPEC-678` Nr. 1
- **Pfad:** `spec/specification.md` · „PAM prüft jeden Adapter, bevor es seinen Connector an die BLF-Komposition“
- **Vorschlag:** Festlegen, wer beim normalen Start Freigaben und Sperren übergibt, oder die Prüfung so teilen, dass der
  gespeicherte Teil nach `READY` und vor dem ersten Aufruf eines Adapters greift.
- **Klasse:** Regel nicht umsetzbar

## Neue Findings — LOW

| ID | Kategorie | Befund | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-185 | LOW | Für das Fehlen nach einem Wechsel der Konfiguration verweist der Text auf Nr. 6 und Nr. 7 c). Nr. 6 regelt den Zugang, Nr. 7 c) die Ablösung. Den Wechsel der Konfiguration regelt Nr. 5 b). | `open-iam:SPEC-675` Nr. 5 b) | `spec/specification.md` · „wenn die BLF es nach `open-iam:SPEC-675` Nr. 6 und 7 c) als belegt“ | Nr. 5 b) ergänzen | Zitat unvollständig |
| F-186 | LOW | Eine Genehmigung soll die `restoreId` bei der Erteilung festhalten und beim Verbrauch nicht mehr gelten, wenn sie abweicht. `ApprovalRequest` hat kein solches Feld. Dass offene Anträge nach einem Restore hinfällig sind, steht da, aber nicht, woran PAM sie vor Abschluss des Abgleichs erkennt. | `open-iam:SPEC-446` Nr. 7 e) | `spec/specification.md` · „Freigabeantrag des wiederhergestellten Stands ist hinfällig“ | Feld aufnehmen und vor jeder Freigabe vergleichen; dabei klären, ob es auch für Genehmigungen von Grants gilt | Regel ohne Feld |
| F-187 | LOW | „Restore“ Nr. 4 spricht von „früheren Ständen“. Gemeint sind auch Stände, die erst nach der Sicherung galten; gerade sie sind der gefährliche Fall. Wer nur ältere prüft, bestätigt `noHiddenObjects` zu Unrecht. | `open-iam:SPEC-675` Nr. 3 b) | `spec/specification.md` · „Kennt die BLF nach dem Restore frühere Stände von Adapter“ | „andere Stände, auch solche nach der Sicherung“ | Missverständliche Aussage |
| F-188 | LOW | Der Satz zu `RELEASED` widerspricht sich beim ersten Lesen: Sie gilt, solange jede Freigabe gültig ist, „auf der sie beruht“, „auch wenn sie auf keiner mehr beruht“. | `open-iam:SPEC-674` Nr. 3 b) | `spec/specification.md` · „auch wenn sie auf keiner mehr beruht; sonst“ | Den Fall ohne Freigabe als eigenen Satz nennen, etwa den Sollzustand nach dem letzten Entzug | Missverständliche Aussage |

## Neue Findings — INFO

### F-189 — INFO

- **Befund:** Nach der Freigabe einer anderen Konfiguration gilt das Fehlen einer eigenen Ressource als mehrdeutig, bis
  ein Lesen sie einmal gezeigt hat. Wurde sie im Ziel schon von Hand gelöscht, endet ihr Entzug nicht als `VERIFIED`,
  sondern bleibt trotz `RESUME` in `QUARANTINED`. PAM führt das richtig als verbleibende Exposition; ein Weg heraus
  steht nirgends. Das Verhalten kommt aus `open-iam:SPEC-675` Nr. 5 b) und gehört gegebenenfalls als Frage an open-iam.
- **Pfad:** `spec/specification.md` · „**Wiederaufnahme von Entzügen:** Steht ein einschränkender Auftrag“
- **Klasse:** Grenze nicht benannt

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/specification.md` · übrige `open-iam:`-Zitate, auch in unveränderten Zeilen | geprüft, ohne Befund: Nummer, Buchstabe und Aussage stimmen am neuen Stand |
| `spec/specification.md` · Teile statt Container, `confirmationMaxAge` | geprüft, ohne Befund |
| `spec/specification.md` · Löschfreigabe gegen `open-iam:SPEC-675` Nr. 2 c) | geprüft, ohne Befund |
| `spec/specification.md` · Anhalten bei der Initialisierung gegen `open-iam:SPEC-677` Nr. 6 f) | geprüft, ohne Befund |
| `spec/specification.md` · Fehler-Codes in §4 gegen `open-iam:SPEC-681` | geprüft, ohne Befund |
| `spec/architecture.md` · Sequenz „Zielbindung freigeben“, Vertragsmodul, Importtabelle | geprüft, ohne Befund außer F-183 |
| `docs/plan/adr/` · Modulschnitt gegen `open-iam:SPEC-674` Nr. 1 a) | geprüft, ohne Befund; die Kanten der Tabelle erfüllen die Regel |
| `open-iam:SPEC-443` | unverändert zwischen beiden Ständen |
| Hard Rules: keine ADR- oder Slice-Verweise in `spec/`, Indikativ, keine Suppression | geprüft, ohne Befund |

**Sensor:** `make gates` grün; `d-check` ohne Befund.

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 1 |
| MEDIUM | 8 |
| LOW | 4 |
| INFO | 1 |

**Finding-Klassen dieses Laufs:** Pflicht des externen Vertrags fehlt (dreimal: F-179, F-180, F-181) · Regel nicht
umsetzbar (F-183, F-184; nach F-162 und F-171 erneut) · Missverständliche Aussage (F-187, F-188) · übrige je einmal

**Steering-Loop:** Die drei fehlenden Pflichten betreffen alle `open-iam:SPEC-675` Nr. 3 b). Der Abgleich hat dort die
Wirkung der BLF übernommen, nicht die Pflichten der Fachdomäne.

## Verdikt

**Merge-blockierend:** ja. F-176 blockiert, weil ein Entzug nach einem Restore zu Unrecht als erfüllt gelten kann.
F-177 bis F-182 betreffen `spec/specification.md` und sind dort zu klären. F-183 und F-184 betreffen auch
`spec/architecture.md`; dafür genügt vorerst ein offener Punkt in §6, wenn die Folge dabeisteht.
Die ADR zum Modulschnitt blockiert für sich nichts.

**Übergabe:** Findings an den Autor der Entwürfe. Die DoD prüft dieser Report nicht.
