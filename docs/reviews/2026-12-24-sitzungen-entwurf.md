# Review-Report: Entwurf zu vermittelten Sitzungen — 2026-12-24

**Review-Art:** Plan und Spezifikation — Entwurf zu `LH-FA-08` in Spezifikation, Architektur und
[ADR-0001](../plan/adr/0001-modulschnitt.md), gegen Lastenheft, Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `sitzungen-entwurf`, Basis `98b0f63`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `3a1a830debe433ea14f4dd5b121b7dc36c355fc686b52a776bdba73c0686c573` |
| `spec/architecture.md` | `43225f087184de906e094bc97e7be919952b1cd59e03d098b019438fab565fa5` |
| `spec/specification.md` | `4866e72c1b7833ab62041e2617fdd7a16745326ec2fcaebcc9cded0285a508e8` |

**Vertrag:** open-iam `061dc64fe`.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag samt der acht Entscheidungen des Users
- `spec/lastenheft.md` (`LH-FA-02`, `04`, `05`, `08`, `10`, `12`, `16`, `17`); `AGENTS.md`
- Aus der Spezifikation LH-FA-06.a, LH-FA-07.a, die Teile zum Weg `PAM` aus LH-FA-18.a und LH-FA-18.b, `SPEC-003`,
  `SPEC-006`, `SPEC-039`, `SPEC-044`, `SPEC-051`, `SPEC-063`
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Die Fragen des Auftrags

- **Erfüllt der Entwurf das Lastenheft, ohne es zu erweitern?** Eine Erweiterung habe ich nicht gefunden. Nicht erfüllt
  sind der Schutz vor stillschweigend fehlender Aufzeichnung (F-638), der Ausschluss anderer Wege in allen Fällen
  (F-640, F-641) und die Prüfung nach entzogener Freigabe (F-637). Die relative TTL aus `LH-FA-04` ist richtig gelöst.
- **Ausgänge:** Nicht für benutzte und beim Vermittler gelöschte Zulassungen (F-636) und nicht nach einem Ausfall der
  Aufzeichnung (F-639). Neustart, mehrere Prozesse, Restore und zurückgezogene Regel gehen auf.
- **Zweite oder unbemerkte Sitzung:** Eine zweite aus einer Zulassung nicht, `authorize` lässt höchstens eine zu.
  Unbemerkt bleiben kann eine sehr kurze (F-644) oder die einer anderen Installation (F-646).
- **Wettläufe:** Grant-Ende während `authorize` ist offen (F-637). Wird eine Zulassung während des Zurückziehens
  benutzt, beendet PAM die Sitzung danach; nur der Endzustand fehlt (F-636). Ausfall beim Beginn: F-638.
- **„Alleiniger Weg“:** Mit leeren `resourceKeys` trägt er innerhalb einer Klasse, denn eine Regel für alle
  überschneidet sich mit jeder anderen. Über Bindungen hinweg nicht (F-640). `unknownHolders` und weitere Verbraucher
  sind richtig berücksichtigt.
- **Vermittler als Verbraucher:** `SPEC-063` und `EXCLUSIVE` passen: Er braucht einen bekannten `principal`
  und zählt bei der Herausgabe als anderer. Die Bestätigung nach Schritt 6 passt nicht (F-647).
- **Übereinstimmung und Modulschnitt:** Stimmt bis auf F-649 und F-650. Eine neue Kante entsteht nicht.

## Umsetzung der Entscheidungen des Users

| Nr. | Entscheidung | Ergebnis |
|---|---|---|
| 1 | Kein Ticket, eigene Anmeldung | umgesetzt; wer sich anmeldet, erfährt PAM nicht (F-643) |
| 2 | Sitzungsregel mit zwei Personen | umgesetzt |
| 3 | Nur mit Beobachten und Beenden | umgesetzt beim Zulassen; Ausfall im Betrieb offen (F-645) |
| 4 | Ausfall der Aufzeichnung | umgesetzt bei `INTERRUPTED`; Lücken F-638, F-639 |
| 5 | Nicht zugelassene Sitzungen | umgesetzt; andere Installation F-646 |
| 6 | Vorzeitig beenden durch eine Person | umgesetzt |
| 7 | Aufzeichnungsreferenz | umgesetzt; früherer Empfänger F-642 |
| 8 | Alleiniger Weg | nur zum Teil (F-640, F-641, F-648) |

## Durchgespielte Abläufe

| Fall | Ergebnis |
|---|---|
| Zulassen, Beginn, Ende von selbst | geht auf |
| Zulassung wird nicht benutzt, Vermittler löscht sie | Bleibt offen: F-636 |
| Grant endet bei laufender Sitzung | Beendet, aber nie bestätigt: F-636 |
| Grant endet während `authorize` | Zulassung wird `OPEN`: F-637 |
| Absturz nach `authorize` | `UNRESOLVED`, gefunden, neu geprüft: geht auf |
| Rekorder fällt vor dem Beginn aus | `NONE`, keine Folge: F-638 |
| Rekorder fällt aus, alle Sitzungen beendet, Rekorder kehrt zurück | Sperre endet nicht: F-639 |
| Gateway und Server an verschiedenen Bindungen | Herausgabe trotz alleinigem Weg: F-640 |
| Regel zurückgezogen, Sitzung läuft, neue Herausgaberegel | Credential geht hinaus: F-641 |
| Grant bis 10 Uhr, Anforderung 9:55, TTL zwei Stunden | `notAfter` begrenzt, TTL ab `openUntil` gerechnet: geht auf |
| PAM fällt aus, harte Grenze verlangt | Vermittler beendet, `ABSOLUTE_EXPIRY`: geht auf |
| Restore, Sitzung inzwischen beendet | Bleibt beendet: geht auf |
| Nachfolge und Aktualisierung mit laufender Sitzung | Ende wird vorher angeordnet: geht auf |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-636 | MEDIUM | **Fehler: Das Ende ist für eine benutzte Zulassung nicht feststellbar.** Beendet ist der Zugang, wenn `observe` die Zulassung als `CLOSED` und die Sitzung als `ENDED` zeigt. `AdmissionView` kennt aber auch `USED`, und nichts sagt, dass eine benutzte je `CLOSED` wird. Fall 1: Die Sitzung läuft, der Grant endet, `terminate` gelingt; die Zulassung steht auf `USED`, und der Zugang bleibt auf Dauer Exposition. Fall 2: Der Vermittler löscht abgelaufene oder zurückgezogene Zulassungen. `observe` zeigt nichts mehr, PAM wartet auf `EXPIRED` oder `WITHDRAWN`, und die Zulassung bleibt offen. Sie belegt `maxParallel` und hindert die Nachfolge. | `LH-FA-08`, `LH-FA-10`; `SPEC-066`, `SPEC-068` | `spec/specification.md` · „Zeigt ein danach begonnenes `observe` die Zulassung als `CLOSED` und die Sitzung als `ENDED`“ (Z. 639); `spec/specification.md` · „sie ist `EXPIRED`, sobald `observe` das zeigt“ (Z. 617) | In `SPEC-068` festlegen: `OPEN` erlaubt noch einen Beginn; `USED` und `CLOSED` nicht mehr, belegt durch den Nachweis für `OBSERVE`. Nr. 3 dann: „… die Zulassung nicht mehr als `OPEN` und jede Sitzung daraus als `ENDED`“. Für Löschungen: „Fehlt eine Zulassung, die PAM als `OPEN` kannte, bei `complete = true`, gilt sie als `CLOSED`, denn der Vermittler lässt nur auf eine vorhandene hin zu.“ Bei einer fehlenden Sitzung bleibt es bei `MISSING`. Zeigt `observe` nach `withdraw` doch `USED`, ist die Zulassung `USED`, und PAM beendet die Sitzung | Kein Ausgang |
| F-637 | MEDIUM | **Fehler: Endet der Grant während `authorize`, bleibt die Zulassung offen.** Zurückziehen braucht die `admissionId`, und die kennt PAM erst mit der Antwort. Schritt 4 setzt nach `AUTHORIZED` ohne neue Prüfung `OPEN` und nennt den Ort der Anmeldung. Fall: Der Grant wird widerrufen, während der Aufruf läuft. PAM will alles Offene zurückziehen und findet noch keine Kennung. Danach kommt `AUTHORIZED`, die Zulassung wird `OPEN`, und der Empfänger beginnt eine Sitzung ohne gültigen Grant. Für „Ungeklärte Zulassung“ ist genau diese Prüfung vorgesehen, hier fehlt sie. Dasselbe gilt für einen Ausfall der Aufzeichnung und das Zurückziehen der Regel. | `LH-FA-12` (Negative), `LH-FA-08`, `LH-FA-04` | `spec/specification.md` · „`AUTHORIZED`: Die Zulassung ist `OPEN`. PAM nennt dem Empfänger, wo er sich beim Vermittler anmeldet“ (Z. 613) | „`AUTHORIZED`: PAM wiederholt die Prüfungen aus Schritt 2 an seinen eigenen Daten und hält `OPEN` in derselben unteilbaren Einheit fest. Schlägt eine fehl, hält es die `admissionId` mit `WITHDRAWING` fest, zieht die Zulassung zurück und nennt keinen Ort. Eine Antwort nach `deadline` ändert den Zustand nicht; es gilt ‚Ungeklärte Zulassung‘.“ | Wettlauf |
| F-638 | MEDIUM | **Fehler: Eine nicht aufgezeichnete Sitzung gilt nicht als Ausfall.** Ausgefallen ist die Aufzeichnung nur bei `INTERRUPTED` oder wenn ihr Stand zu lange unbestimmt ist. `SessionView` kennt aber auch `NONE`. Fall: Der Rekorder fällt aus, bevor die Sitzung beginnt; der Vermittler lässt sie trotzdem zu und meldet `NONE`. Der Stand ist bestimmt und nicht unterbrochen. PAM tut nichts, und die verlangte Aufzeichnung fehlt stillschweigend für die ganze Sitzung. | `LH-FA-08` (Boundary, „nicht stillschweigend entfallen“) | `spec/specification.md` · „wenn `observe` sie für eine Sitzung als `INTERRUPTED` meldet oder PAM ihren Stand“ (Z. 650) | „Verlangt die Zulassung eine Aufzeichnung, ist sie ausgefallen, wenn `observe` für die Sitzung `NONE` oder `INTERRUPTED` meldet oder …“. Dazu in `SPEC-068`: Bei `recordingRequired` lässt der Vermittler eine Sitzung nur mit laufender Aufzeichnung beginnen; der Nachweis für `SESSION_RECORDING` und das Testkit belegen das. An der Zulassung ein Feld `recordingRequired`, denn die Forderung kann allein aus dem Grant kommen | Stiller Wegfall |
| F-639 | MEDIUM | **Fehler: Nach einem Ausfall der Aufzeichnung gibt es keinen Rückweg.** Neue Zulassungen gibt es erst, wenn `observe` die Aufzeichnung wieder als wirksam zeigt. Ihren Stand liefert `observe` aber nur je Sitzung. Fall: Die Regel verlangt `TERMINATE`; PAM beendet alle Sitzungen und zieht alle offenen Zulassungen zurück. Danach gibt es keine Sitzung, an der sich eine wirksame Aufzeichnung zeigen könnte, und neue sind gesperrt. Die Bindung bleibt auf Dauer gesperrt. Offen ist auch, wo PAM den Ausfall festhält, sodass er einen Neustart übersteht. | `LH-FA-08`; `SPEC-067`, `SPEC-068` | `spec/specification.md` · „und `observe` die Aufzeichnung wieder als wirksam zeigen. Offene zieht PAM zurück“ (Z. 654); `spec/specification.md` · „admissions: List<AdmissionView>, sessions: List<SessionView>, complete: Boolean“ (Z. 3280) | `SessionObservation` um den Stand des Aufzeichnungsdienstes je Klasse ergänzen (`WORKING`, `INTERRUPTED`, `UNDETERMINED`), unabhängig von Sitzungen. Er löst den Ausfall auch ohne laufende Sitzung aus und beendet ihn. PAM hält den Ausfall je Bindung und Klasse dauerhaft fest | Dauerhafte Sperre |
| F-640 | MEDIUM | **Fehler: Das Zielkonto ist nirgends benannt.** Regel, Zulassung und `AdmissionCall` nennen eine Ressource, aber nicht, mit welchem Konto der Vermittler dort anmeldet. „Alleiniger Weg“ vergleicht jedoch Konten. Fall: Die Sitzungsregel erfasst den Server `db1` an der Bindung des Gateways. Das Konto `root` auf `db1` gehört zur Bindung des Servers; dort liegen Wechsel- und Herausgaberegel. PAM kann nicht erkennen, dass beide denselben Zugang betreffen, lässt beide Regeln zu und gibt das Credential heraus. Auch `mediatorConsumerId` ist ohne die Bindung der Wechselregel nicht auflösbar, und bei mehreren Konten je Server ist offen, mit welchen Rechten die Sitzung läuft. | Entscheidung 8 des Users; `LH-FA-08`, `LH-FA-02`, `LH-FA-05` | `spec/specification.md` · „Eine Herausgaberegel und eine Sitzungsregel mit `exclusivePath` erfassen nie dasselbe Konto“ (Z. 664); `spec/specification.md` · „`mediatorConsumerId` nennt den Vermittler unter den Verbrauchern der Wechselregel“ (Z. 3211) | Die Regel nennt je Ressource das Zielkonto samt Bindung, Klasse und Schlüssel; ist die Ressource selbst das Konto, entfällt das. Zulassung und `AdmissionCall` tragen es mit, der Grant muss es erfassen. Der Vergleich gilt über alle Bindungen des Mandanten. Bei leerem `resourceKeys` und `exclusivePath` ist nur der Fall zulässig, dass die Ressource das Konto ist, weil für später angelegte Ressourcen sonst die Zuordnung fehlt | Ziel unvollständig |
| F-641 | MEDIUM | **Fehler: Der alleinige Weg lässt sich nachträglich öffnen.** Unvereinbar sind nur eine Herausgaberegel und eine geltende Sitzungsregel mit `exclusivePath`. Fall 1: Allein der Grant verlangt den alleinigen Weg, die Sitzungsregel nicht. Dann ist eine Herausgaberegel für das Konto zulässig. Beim Zulassen kennt noch niemand den Wert, danach gibt PAM ihn einem anderen heraus. Fall 2: Eine Person zieht die Sitzungsregel zurück. Laufende Sitzungen gelten weiter, eine Herausgaberegel lässt sich jetzt freigeben, und das Credential geht hinaus. In beiden Fällen meldet PAM danach eine Exposition, die es selbst hergestellt hat. | Entscheidung 8 des Users; `LH-FA-08` (alternative Wege) | `spec/specification.md` · „Verlangen Grant oder Regel den alleinigen Weg, gilt „Alleiniger Weg““ (Z. 601); `spec/specification.md` · „kann keine Herausgaberegel erfassen (LH-FA-08.a, „Alleiniger Weg“)“ (Z. 96) | (1) „Verlangt der Grant den alleinigen Weg, lässt PAM nur unter einer Regel mit `exclusivePath` zu.“ (2) „Das gilt auch, solange unter einer zurückgezogenen Fassung noch eine Zulassung oder Sitzung offen ist.“ Zusätzlich prüft die Herausgabe in LH-FA-06.a, Schritt 4, dass keine solche offen ist (`CREDENTIAL_RELEASE_DENIED`) | Umgehung |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-642 | LOW | **Fehler.** „Begünstigt“ greift bei Sitzungen zu kurz. (a) Ist der Grant beendet und bestätigt entzogen, ist der frühere Empfänger nicht mehr begünstigt. Mit der Berechtigung darf er sich dann die Referenz der Aufzeichnung seiner eigenen Sitzung anzeigen lassen. (b) Bei Workloads zählen frühere Zuordnungen nur „an einer festgehaltenen Übergabe“, nicht an einer Zulassung mit laufender Sitzung. | Entscheidung 7 des Users; `LH-FA-16` | `spec/specification.md` · „Sie anzuzeigen verlangt eine eigene Berechtigung, und PAM auditiert jede Anzeige“ (Z. 705); `spec/specification.md` · „bei einer festgehaltenen Übergabe war, deren Wert noch gelten kann“ (Z. 1156) | (a): „Ausgeschlossen ist außer Begünstigten auch der Empfänger dieser Sitzung, bei einem Workload jede an der Zulassung festgehaltene Person.“ (b): „… Übergabe war, deren Wert noch gelten kann, oder bei einer Zulassung, die oder deren Sitzung noch offen ist“ | Reichweite |
| F-643 | LOW | **Ergänzung.** PAM erfährt nicht, wer sich tatsächlich angemeldet hat. `SessionView` nennt weder Identität noch Quelle. Eine Sitzung mit falschem Empfänger fiele nicht auf, und bei einer nicht zugelassenen Sitzung zeigt PAM der entscheidenden Person nicht, wen sie beendet. | `LH-FA-08` (an Subjekt gebunden) | `spec/specification.md` · „sessionId: Text, operationId: UUID?, class: Text, resourceKey: Text?, startedAt: Instant?, state: ACTIVE“ (Z. 3284) | `SessionView` und `AccessSession` um `principal: PrincipalRef?` und den Kontonamen im Ziel ergänzen. Weicht der Principal vom Empfänger der Zulassung ab, gilt „Nicht zugelassene Sitzung“ | Bindung nicht prüfbar |
| F-644 | LOW | **Ergänzung.** Eine kurze Sitzung kann unbemerkt bleiben. Beginnt und endet sie zwischen zwei Beobachtungen, zeigt `observe` die Zulassung als `USED`, die Sitzung aber nur, wenn der Vermittler beendete noch führt. Es entsteht kein Eintrag, denn `MISSING` gilt nur für eine „bisher laufende“. | `LH-FA-08` (Beginn und Ende), `LH-FA-16` | `spec/specification.md` · „Zeigt ein vollständiges `observe` eine bisher laufende Sitzung nicht mehr“ (Z. 645) | In `SPEC-068`: „`observe` nennt zu einer `USED` Zulassung immer die Sitzung, auch eine beendete, bis PAM sie einmal gelesen haben kann, mindestens `maxRevocationTime`.“ Fehlt sie trotzdem, führt PAM sie als `MISSING` unter der `operationId`; `sessionId` darf dann leer sein | Unbemerkte Sitzung |
| F-645 | LOW | **Ergänzung.** Kann PAM gar nicht beobachten, regelt der Entwurf nur die Aufzeichnung. Ohne verlangte Aufzeichnung hat ein dauerhaft scheiterndes oder unvollständiges `observe` keine Folge: keine Meldung, und PAM lässt weiter zu, obwohl es weder Beginn noch Ende sieht. | Entscheidung 3 des Users; `LH-FA-08` | `spec/specification.md` · „PAM lässt nur Sitzungen zu, die es beobachten und beenden kann“ (Z. 572) | „Liegt das letzte vollständige `observe` länger als `maxObservationGap` zurück, lässt PAM an der Bindung nichts zu, führt laufende Sitzungen als unbekannte Exposition und eskaliert.“ | Ausfall ohne Folge |
| F-646 | LOW | **Ergänzung.** Sitzungen einer anderen Installation liefert der Adapter nicht. Läuft eine Testinstallation am selben Gateway und lässt dort jemanden auf dieselbe Ressource, sieht PAM das nicht. Für PAM ist das eine nicht zugelassene Sitzung, bei `exclusivePath` sogar ein zweiter Weg. | Entscheidung 5 des Users; `LH-FA-08` | `spec/specification.md` · „Zulassungen und Sitzungen einer anderen Installation, die der Adapter als solche erkennt, liefert er nicht“ (Z. 3305) | Der Adapter liefert sie gekennzeichnet (`foreignInstallation`). PAM meldet sie und eskaliert, beendet sie aber nie von selbst, auch nicht bei `unknownSessions = TERMINATE` | Unbemerkte Sitzung |
| F-647 | LOW | **Fehler.** Der Vermittler kann als Verbraucher oft nicht bestätigen. LH-FA-07.a, Schritt 6, verlangt, dass er die neue Generation nachweislich verwendet hat. Ein Vermittler verwendet sie erst mit der nächsten Sitzung. Fall: Drei Wochen lang fordert niemand eine an. Jeder Wechsel bleibt ein eskalierter Teilzustand; bei `KEEP_PREVIOUS` gilt auch der alte Wert weiter. | `LH-FA-07` | `spec/specification.md` · „Bestätigt ist er, wenn er sie nach der Meldung nachweislich verwendet“ (Z. 344); `spec/specification.md` · „Bei einem verwalteten Credential ist er dafür Verbraucher der Wechselregel“ (Z. 568) | In LH-FA-08.a: „Der Vermittler bestätigt eine neue Generation, sobald er sie abgerufen und mit einer Anmeldung ohne Empfänger geprüft hat; holt er das Credential für jede Sitzung neu und hält keines vor, genügt der Abruf. Für ihn ist `KEEP_PREVIOUS` unzulässig.“ Schritt 6 verweist darauf | Bestätigung unmöglich |
| F-648 | LOW | **Ergänzung.** Für ein nicht verwaltetes Credential ist der alleinige Weg nicht prüfbar. Die dritte Bedingung spricht von der geltenden Generation; die gibt es dort nicht, und wer das hinterlegte Passwort kennt, weiß PAM nicht. | `LH-FA-08`; `SPEC-051` | `spec/specification.md` · „Niemand außer dem Vermittler kann die geltende Generation kennen“ (Z. 666) | „Der alleinige Weg verlangt ein verwaltetes Credential oder eines, das der Vermittler je Sitzung selbst erzeugt und danach ungültig macht; der Nachweis für `EXCLUSIVE_SESSION_PATH` belegt Letzteres.“ | Fall offen |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-649 | INFO | **Fehler.** Kleinigkeiten: In `SPEC-006` fehlt vor „für `FIND`“ ein Komma, der Satz liest sich, als gehörten `FIND` und `REVOKE` zum Wechsel. Bei `LIMIT` ist offen, ob eine Sitzung weiterlaufen darf, wenn die Aufzeichnung innerhalb der Restzeit zurückkehrt. | `SPEC-006`, `SPEC-065` | `spec/specification.md` · „eines Credential-Wechsels für `FIND` und `REVOKE` einer Lease“ (Z. 2425); `spec/specification.md` · „nie über `notAfter` hinaus; das verlangt in der Regel eine Begründung“ (Z. 656) | Wortlaut |
| F-650 | INFO | **Ergänzung.** Die Architektur zeigt den Vermittler nur im Ablauf. In §3 und §6 kommt er nicht vor, obwohl er das Credential beim Credential-Dienst selbst abholt und damit eine eigene Vertrauensgrenze hat. Auch der Rückweg der Prüfung nach `authorize` (F-637) gehört in den Ablauf. | `ARC-013`, `ARC-014` | `spec/architecture.md` · „Vermittler das Credential des Zielkontos selbst beim Credential-Dienst“ (Z. 442) | Externe Komponente |

## Fragen an den User

Keine. F-640 und F-641 folgen aus Entscheidung 8, F-638 aus dem Lastenheft.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Kein Sollzustand | Kein Weg eröffnet eine Sitzung neu |
| Getrennte Fähigkeiten | Drei Schnittstellen; ein Adapter ohne Sitzungen bietet nichts an |
| Ungeklärte Zulassung | Kein zweites `authorize`, Ausgang über Frist oder `PROCESS_ENDED` |
| Gleichzeitige Anforderungen | `maxParallel` in unteilbarer Einheit geprüft |
| Freigabesperre | Zulassen gesperrt, Beenden läuft |
| Sitzungsinhalte und Geheimnisse | Weder im Audit noch beim Empfänger noch über PAM |
| Hard Rules in `spec/` | Kein Verweis auf ADR, Slice oder Welle in den geänderten Stellen |

## Nicht geprüft

- Notfallzugriff (`LH-FA-09`); der Entwurf regelt ihn nicht.
- Konkrete Vermittler; ein Build; Stände von open-iam nach `061dc64fe`.
- Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 6 |
| LOW | 7 |
| INFO | 2 |

## Verdikt

Noch nicht bereit für den Commit. Die Grundstruktur trägt: Festhalten vor dem Zulassen, Bindung an die Identität, Ende
nur durch Beobachtung. F-636 bis F-641 sind vorher zu beheben; F-640 braucht dabei neue Felder, die übrigen wenige
Sätze. Die LOW-Findings sollten in derselben Runde mitgehen, F-649 und F-650 sind freigestellt.
