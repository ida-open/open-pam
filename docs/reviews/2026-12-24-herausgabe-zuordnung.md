# Review-Report: Zuordnung von Personen zu Workloads — 2026-12-24

**Review-Art:** Plan und Spezifikation — kurze Nachprüfung der Korrekturen zu F-626 bis F-628 in Spezifikation und
Architektur, gegen Lastenheft, Entscheidungen des Users, [ADR-0001](../plan/adr/0001-modulschnitt.md) und die Hard
Rules.

**Gegenstand** (Zweig `herausgabe-entwurf`, Basis `63ceb2d`, uncommittet; dazu der committete Absatz „Grenze“):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `52c5eda31555ebed9ad0c4756ce64b5f57904cdc1fda1b134d035349718dc8c7` (unverändert) |
| `spec/architecture.md` | `d689a5c2f6288d726e323afda8fa268cf767ab97296e23b0731481a51466e091` |
| `spec/specification.md` | `480ce06d8456486050c685008c1c48be57e842aa87c422c4e1670324e43ee90d` |

**Vertrag:** open-iam `061dc64fe`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Report `2026-12-24-herausgabe-schlusspruefung` und der Prüfauftrag samt der Entscheidung des Users zu F-627
- `spec/lastenheft.md`; `AGENTS.md`; aus der Spezifikation LH-FA-07.a, LH-FA-18.a, Schritt 1, LH-FA-18.b, `SPEC-044`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Status der früheren Findings

| ID | Status | Begründung |
|---|---|---|
| F-626 | behoben | „Grenze“ nennt beide Fälle und führt sie als eskalierte Exposition; die zu weite Zusage ist weg |
| F-627 | behoben | Abbruch und Zurückziehen stehen wie entschieden bei den abgelehnten Handlungen. Folge: F-632 |
| F-628 | behoben | `SPEC-063` unterscheidet „gibt es nicht“ und „nicht lesbar“; `ARC-001` nennt die Abfrage. Reste: F-629 bis F-631 |

## Die Fragen des Auftrags

- **Bleibt etwas hängen?**
  - Entzug: Durch die beiden neuen Ablehnungen keiner. Ohne Abbruch läuft der Wechsel weiter, ohne Zurückziehen gilt
    die Regel weiter; beides hilft dem Entzug.
  - Stilllegung mit Rest: Nein, sie zählt offene Vorgänge zum Rest.
  - Restore: Nein, der Vergleich braucht keine der beiden Handlungen.
  - Nachfolge: Sie kann vorübergehend warten (F-632).
- **Passt `SPEC-063` zu den Verbrauchern?** Der Vertrag ja: `ConsumerRule` nennt einen `principal`, und genau danach
  fragt er. Der Text schließt ihn dafür aber nicht an (F-629).
- **Braucht ADR Nr. 5 eine Ergänzung?** Ja, zwei Halbsätze vor der Annahme (F-631). Am Schnitt ändert sich nichts.

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| Quelle fällt aus, Wechsel nach Grant-Ende läuft | Abbruch abgelehnt, Wechsel wird fertig: geht auf |
| Workload gelöscht | `NOT_FOUND`, Zuordnung leer, festgehaltene zählen: geht auf |
| Workload ohne zugeordnete Person | Keine Herausgabe: geht auf |
| Kopie der Quelle ist veraltet | `UNREADABLE`: geht auf |
| Person betreibt einen Verbraucher, Quelle fällt aus | Nicht erkannt: F-629 |
| Vertrag fehlt, Workload nur über eine Rolle berechtigt | Keine Wechselregel freigebbar: F-630 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

Keine.

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-629 | LOW | **Fehler.** Für Verbraucher ist die neue Abfrage nicht angeschlossen. Wer eine Wechselregel freigibt oder zurückzieht, darf keinem Verbraucher zugeordnet sein; woher PAM das weiß, sagt der Text nicht. „Zuordnung nicht lesbar“ hilft nicht, denn der Absatz gilt nur für einen Workload, der begünstigt ist, und ein Verbraucher hat keinen Grant. Fall: Die Quelle ist nicht erreichbar, P betreibt den Verbraucher und gibt die Regel frei. PAM kann das nicht erkennen und muss es auch nicht ablehnen. | `LH-FA-03`, `LH-FA-07`; `SPEC-044` | `spec/specification.md` · „und keinem Verbraucher zugeordnet; sonst ist das“ (Z. 262); `spec/specification.md` · „Kann PAM die jetzige Zuordnung eines Workloads nicht lesen, der an der betroffenen Ressource, Regel oder Bindung begünstigt ist“ (Z. 1001) | In LH-FA-07.a, „Freigeben“, ergänzen: „Wer einem Verbraucher zugeordnet ist, liest PAM mit dessen `principal` über `SPEC-063`. Ist das nicht lesbar, nimmt es Freigeben und Zurückziehen nicht an; ist der Verbraucher unbekannt, weist es das Freigeben ab.“ Das Zurückziehen bleibt bei einem unbekannten zulässig, damit eine veraltete Regel enden kann | Anschluss fehlt |
| F-630 | LOW | **Ergänzung.** Die Folge eines fehlenden Vertrags ist zu knapp beschrieben. Er zählt als nicht lesbar, und zwar auf Dauer. Dann lehnt PAM an jeder Ressource, an der ein Workload begünstigt ist, auch das Freigeben einer Wechselregel oder Übernahme, `RESET_VALUE` und den Abbruch ab, selbst wenn dort nie etwas herausgegeben wird. Fall: Ein Workload ist über eine Rolle berechtigt, der Vertrag fehlt. Für dieses Konto lässt sich keine Wechselregel freigeben, und nach jedem Grant-Ende bleibt der Wert Exposition. | `LH-FA-07`, `LH-FA-10`, `LH-FA-19` | `spec/specification.md` · „Ohne eingebundenen Vertrag bleibt die Komposition betriebsbereit, gibt aber keinem Workload etwas heraus“ (Z. 3003) | „… bleibt die Komposition betriebsbereit. PAM gibt dann keinem Workload etwas heraus, und an Ressourcen mit begünstigten Workloads bleiben die abgelehnten Handlungen aus ‚Zuordnung nicht lesbar‘ auf Dauer unmöglich. PAM meldet das beim Start, wenn es Grants oder Verbraucher gibt, die es betrifft.“ In LH-FA-18.a, Schritt 1, den Vertrag als wahlfreie Einbindung nennen | Folge nicht genannt |
| F-631 | LOW | **Ergänzung.** ADR Nr. 5 zählt auf, was die Anwendung einbindet, und die Konsequenzen ordnen jede Schnittstelle einem Modul zu. `SPEC-063` fehlt in beiden. Eine neue Kante entsteht nicht: Die Anwendung setzt einen Vertrag aus `open-pam-api` um, wie bei Adapterquelle und Credential-Speicher. Die ADR ist noch `Proposed`; nach der Annahme ginge das nur mit einer neuen. | `LH-QA-06`; `ARC-001` | `docs/plan/adr/0001-modulschnitt.md` · „die Adapterquelle und, für den Wechsel von Credentials, den Credential-Speicher ein“ (Z. 88); `docs/plan/adr/0001-modulschnitt.md` · „gehört zu `open-pam-api`, der Vertrag für dynamische Credentials und deren Widerruf“ (Z. 139) | Nr. 5: „… die Adapterquelle, für den Wechsel von Credentials den Credential-Speicher und für Workloads die Abfrage ihrer Zuordnung ein“. Konsequenzen: „Die Abfrage der Personen, die einem Workload zugeordnet sind (`SPEC-063`), gehört zu `open-pam-api`; die Anwendung setzt sie um.“ | ADR unvollständig |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-632 | INFO | **Ergänzung.** Der abgelehnte Abbruch kann eine Ablösung aufhalten. Vor dem ersten `change` beendet nur er einen Vorgang, der nicht weiterkommt, denn „Aufgeben“ gilt erst danach. Fall: Der Credential-Speicher ist nicht erreichbar, der Vorgang steht in `PREPARING`, und die Zuordnung ist nicht lesbar. Die Nachfolge wartet auf die Klärung. Das löst sich, sobald eine der beiden Quellen wieder erreichbar ist; Stilllegung mit Rest und ein gesperrter Adapter sind nicht betroffen. Ein Halbsatz in „Grenze“ genügt: „ebenso eine Nachfolge, die auf den Abbruch eines Wechsels wartet“. | LH-FA-18.b | `spec/specification.md` · „Offene Credential- und Sitzungsvorgänge der alten Bindung sind beendet und geklärt“ (Z. 1587); `spec/specification.md` · „Hängt ein Entzug an einer Handlung der ersten Gruppe“ (Z. 1013) | Folge nicht genannt |
| F-633 | INFO | **Ergänzung.** Für die abgelehnten Handlungen gibt es keinen Code. Nur die Herausgabe hat `CREDENTIAL_RELEASE_DENIED`; `FOUR_EYES_VIOLATION` wäre falsch, weil niemand gegen eine Regel verstoßen hat. Ein eigener Code, etwa `WORKLOAD_ASSIGNMENT_UNREADABLE`, trennt den Ausfall vom Verstoß, auch im Audit. | `LH-FA-16`; Abschnitt 4 der Spezifikation | `spec/specification.md` · „**Sie kann Zugang ermöglichen:** PAM nimmt sie nicht an“ (Z. 1004) | Code fehlt |

## Fragen an den User

Keine.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Herausgabe an einen Workload | Alle drei Fälle ohne Zuordnung enden mit `CREDENTIAL_RELEASE_DENIED` |
| Mandantentrennung | Die Abfrage nennt den Mandanten, `NOT_FOUND` gilt nur für ihn |
| Ausnahme und Zeitüberschreitung | Zählen als `UNREADABLE`, nie als leer |
| Modulkanten | Keine neue |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen |

## Nicht geprüft

- Alles außerhalb der Änderungen, außer wo eine Änderung darauf wirkt.
- Stände von open-iam nach `061dc64fe`; ein Build.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 3 |
| INFO | 2 |

## Verdikt

Kein Fehler, der den Commit hindert. F-629 bis F-631 sind je ein bis drei Sätze und sollten mitgehen, F-631 spätestens
vor der Annahme der ADR. F-632 und F-633 sind freigestellt.
