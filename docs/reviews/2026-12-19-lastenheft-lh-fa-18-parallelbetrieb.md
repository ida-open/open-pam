# Review-Report: lastenheft-lh-fa-18-parallelbetrieb — 2026-12-19

**Review-Art:** Plan — Prüfung einer Lastenheft-Änderung gegen den übrigen Lastenheft-Bestand, Glossar und Hard Rules.

**Gegenstand:** uncommitteter Diff `spec/lastenheft.md` auf `main` @ `19739fa` (LH-FA-18 Beschreibung + drei
Akzeptanzkriterien, LH-QA-08 Messmethode).

**Skill:** `.harness/skills/reviewer.md` @ `19739fa` ·
**Modell:** claude-opus-5-5 · **Datum:** 2026-12-19

> **Zitier-Form** *(dieser Block bleibt stehen — er ist Norm, kein
> Ausfüll-Hinweis; die `<Platzhalter>` darin sind Formbeispiele)*. Dieser
> Report friert ein; was er zitiert, bewegt sich
> weiter. Deshalb: **Kennung, nicht Adresse** — `slice-<Kennung>` statt seines
> Lifecycle-Pfads, `make <target>` statt eines Links auf die Sensor-Datei, eine
> Baseline-Stelle als **Tag + Pfad in Inline-Code** statt als Link
> (`v<X.Y.Z>` · `regelwerk/<datei>.md` §<Abschnitt>). Der vendored Baum trägt
> genau einen Tag; der Sprung löscht den alten, und ein Link darauf färbt beim
> nächsten Bump ein Artefakt rot, das niemand mehr anfassen darf. Ein `pfad`-Feld
> auf den **geprüften Gegenstand** ist davon nicht betroffen — es zitiert den
> Stand des Laufs und darf ihn festhalten.

**Eingangs-Kontext:**

- Absicht laut Auftrag: gleichzeitiger Betrieb mehrerer unterschiedlicher Adapter und mehrerer Instanzen desselben
  Adapters; Nutzer-Entscheidung: keine parallelen Versionen desselben Adapters in einer Komposition.
- berührte `LH-*`: LH-FA-18, LH-QA-08; gegengelesen LH-FA-11, LH-FA-13, LH-FA-19, LH-QA-02, LH-RB-01, LH-RB-03, Glossar
- ADRs: keine vorhanden (`docs/plan/adr/` leer)
- `spec/specification.md`, `spec/architecture.md` (kein Adapter-/Instanzbezug)
- `AGENTS.md` (Hard Rules)

---

## Findings

| ID | Kategorie | Befund | Quelle | Pfad | Verifizierbar | Klasse |
|---|---|---|---|---|---|---|
| F-1 | MEDIUM | Die Ein-Versions-Regel lässt offen, ob ein Adapterwechsel auf eine neue Version je Instanz oder nur kompositionsweit für alle Instanzen zugleich erfolgt und ob alte und neue Version während der Übernahme offener Vorgänge kurzzeitig nebeneinander eingebunden sein dürfen. Failure-Szenario: Eine Umsetzung, die eine Instanz schrittweise umstellt oder die alte Version zum Abarbeiten offener Rotationen weiterlaufen lässt, erfüllt die Boundary-Kriterien zum Adapterwechsel und verletzt gleichzeitig „Versionsparallelität“; beide Lesarten sind gleich gut vertretbar. | LH-FA-18 | `spec/lastenheft.md` · „Von einem Adapter ist in einer Komposition genau eine Version gleichzeitig eingebunden“ / „Ein Adapterwechsel übernimmt offene Vorgänge“ | nein — Lastenheft-Inhalt, kein Gate | Regel kollidiert mit Übergangsszenario ohne Abgrenzung |
| F-2 | MEDIUM | „Ausfall … einer Instanz beeinträchtigt die Bindungen anderer Instanzen nicht“ wird ohne Einschränkung auf zielseitige Ausfälle zugesagt, obwohl Adaptercode „keine Sandbox“ ist und laut LH-RB-01 im selben Prozess läuft. Failure-Szenario: Eine Adapterinstanz erschöpft Threads oder Speicher der JVM; die Bindungen aller anderen Instanzen fallen mit aus, und das abnahmebindende Kriterium „Instanzisolation“ ist für diese Ausfallart nicht erfüllbar. | LH-FA-18, LH-RB-01 | `spec/lastenheft.md` · „Ausfall, Sperre oder Drift einer Instanz beeinträchtigt die Bindungen anderer Instanzen nicht“ | nein | Isolationszusage über Vertrauensgrenze hinaus |
| F-3 | MEDIUM | Die neue Zusage „Jede Zielbindung ist eindeutig genau einer Adapterinstanz zugeordnet“ hat kein Negativ-Kriterium (mehrdeutige oder fehlende Zuordnung). Failure-Szenario: Eine Umsetzung, die bei zwei passenden Instanzen die erste wählt, besteht „Parallelbetrieb“ und „Instanzisolation“, leitet aber still über eine nicht vorgesehene Instanz. | LH-FA-18 | `spec/lastenheft.md` · „Jede Zielbindung ist eindeutig genau einer Adapterinstanz“ | nein | neuer Vertrag ohne Negativkriterium |
| F-4 | MEDIUM | Die Beschreibung nennt Instanzen „für verschiedene Zielinstanzen und Mandanten“, ohne festzulegen, ob eine Adapterinstanz mehrere Mandanten bedienen darf; kein Kriterium prüft die Mandantenachse. Failure-Szenario: Eine Instanz mit einer technischen Identität für Mandant A und B besteht alle drei neuen Kriterien, steht aber in Spannung zu „technische Identitäten sind dediziert“ in LH-QA-02. | LH-FA-18, LH-QA-02 | `spec/lastenheft.md` · „für verschiedene Zielinstanzen und Mandanten gleichzeitig“ | nein | Zusage ohne zugehöriges Akzeptanzkriterium |
| F-5 | MEDIUM | Was „derselbe Adapter“ und „Version“ im Sinn der Ein-Versions-Regel identifiziert (Artefakt-Koordinate, deklarierte Adapter-ID, Herkunft), ist nicht festgelegt. Failure-Szenario: Ein umbenanntes oder unter anderer Koordinate veröffentlichtes Artefakt desselben Adapters in anderer Version passiert die Kompositionsprüfung, das Kriterium „Versionsparallelität“ ist ohne Identitätsbegriff nicht eindeutig prüfbar. | LH-FA-18 | `spec/lastenheft.md` · „Zwei Versionen desselben Adapters sollen in einer Komposition“ | nein | Prüfkriterium ohne definierten Identitätsbegriff |
| F-6 | LOW | „Adapterinstanz“, „Zielinstanz“ und „Komposition“ werden neu bzw. tragend verwendet, stehen aber nicht im Glossar; „Zielinstanz“ tritt neben die bestehenden Begriffe „Ziel“, „Zielsystem (PamTargetSystem)“ und „Zielkonfiguration“, ohne Abgrenzung. | Lastenheft §6 Glossar | `spec/lastenheft.md` · „für verschiedene Zielinstanzen und Mandanten“ | nein | neuer Fachbegriff ohne Glossareintrag |
| F-7 | LOW | Das Gegeben von „Parallelbetrieb“ ist in der Anzahl mehrdeutig: Es bleibt offen, ob „ein Credential-Adapter“ eine der „zwei Instanzen desselben Credential-Adapters“ ist (drei Instanzen) oder zusätzlich (vier). | LH-FA-18 | `spec/lastenheft.md` · „Ein Credential-Adapter und ein Sitzungsadapter sowie zwei Instanzen“ | nein | mehrdeutige Testvorbedingung |
| F-8 | LOW | Die Beschreibung nennt „Ausfall, Sperre oder Drift“, das Kriterium „Instanzisolation“ nur „fällt aus oder wird gesperrt“; zudem lautet das Dann pauschal „Bindungen … werden gesperrt“, während LH-FA-13 bei Drift nur neue Freigaben sperrt und Bestehendes nach Entzugsvorgabe bewertet. | LH-FA-18, LH-FA-13 | `spec/lastenheft.md` · „nur die Bindungen der betroffenen Instanz werden gesperrt“ | nein | Kriterium deckt Beschreibung nur teilweise |
| F-9 | LOW | Die Messmethode von LH-QA-08 prüft nun einen Parallel-Lauf, die zugehörige Anforderung derselben QA nennt Parallelbetrieb nicht; Messmethode und Anforderung laufen auseinander. | LH-QA-08 | `spec/lastenheft.md` · „ein Lauf mit mindestens zwei unterschiedlichen Adaptern“ | nein | Messmethode ohne korrespondierende Anforderung |
| F-10 | INFO | Der Zeilenumbruch endet mitten im Absatz nach 78 Zeichen, während der Absatz sonst bis ca. 120 Zeichen umbricht; keine deklarierte Formatierungskonvention, daher kein LOW. | Maintainability | `spec/lastenheft.md` · „Testkit (Technology Compatibility Kit, TCK) erlaubt externen Adapterprojekten,“ | nein | Umbruch nach Teilersetzung nicht nachgezogen |
| F-11 | INFO | Version (0.1.0) und Historie bleiben unverändert; das entspricht der bisherigen Praxis im Draft (Commit `251e52d`), bei einem abnahmebindenden Dokument liegt die Entscheidung beim Planner/Implementer. | Maintainability | `spec/lastenheft.md` · „Initialer fachlicher Entwurf“ | nein | Historie bei Lastenheft-Änderung nicht fortgeschrieben |
| F-12 | INFO | Der Reviewer-Skill ist noch das unausgefüllte Template (Platzhalter, keine repo-spezifischen HIGH-Regeln); dieser Lauf klassifiziert nach der generischen Liste. Zuständig: Harness-Pflege (Steering-Loop). | `.harness/skills/reviewer.md` §Klassifikation | `.harness/skills/reviewer.md` · „repo-spezifisch #1“ | nein | Reviewer-Skill ohne Repo-Schärfung |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/lastenheft.md` LH-FA-11, LH-FA-19, LH-RB-03 | geprüft, ohne Befund (kein Widerspruch zur Änderung; Dann-Formulierung „nicht als betriebsbereit ausgewiesen“ entspricht LH-FA-19) |
| `spec/lastenheft.md` Gegeben/Wenn/Dann-Form der drei neuen Kriterien | geprüft, Form eingehalten (Inhaltsbefunde F-3, F-7, F-8) |
| `spec/specification.md`, `spec/architecture.md` | geprüft, ohne Befund (kein Adapter-/Instanzmodell, das driften könnte) |
| `AGENTS.md` Hard Rules 3.2–3.7 | geprüft, ohne Befund (kein Suppression-Marker, keine ADR, kein Move) |

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 5 |
| LOW | 4 |
| INFO | 3 |

**Finding-Klassen dieses Laufs:** Regel kollidiert mit Übergangsszenario ohne Abgrenzung · Isolationszusage über
Vertrauensgrenze hinaus · neuer Vertrag ohne Negativkriterium · Zusage ohne zugehöriges Akzeptanzkriterium ·
Prüfkriterium ohne definierten Identitätsbegriff · neuer Fachbegriff ohne Glossareintrag · mehrdeutige
Testvorbedingung · Kriterium deckt Beschreibung nur teilweise · Messmethode ohne korrespondierende Anforderung ·
Umbruch nach Teilersetzung nicht nachgezogen · Historie bei Lastenheft-Änderung nicht fortgeschrieben ·
Reviewer-Skill ohne Repo-Schärfung

## Verdikt

**Merge-blockierend:** ja — fünf MEDIUM-Findings betreffen Prüfbarkeit und Erfüllbarkeit eines abnahmebindenden
Dokuments. Die Nutzer-Entscheidung „keine parallelen Versionen“ selbst wird nicht in Frage gestellt; F-1 und F-5
betreffen nur ihre Abgrenzung und Prüfbarkeit.

**Übergabe:** Findings gehen an den Implementer. Der Report ersetzt keine Verifikation.
