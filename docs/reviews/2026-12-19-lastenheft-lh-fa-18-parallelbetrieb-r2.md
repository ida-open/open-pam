# Review-Report: lastenheft-lh-fa-18-parallelbetrieb (Runde 2) — 2026-12-19

**Review-Art:** Plan — Prüfung einer Lastenheft-Änderung gegen den übrigen Lastenheft-Bestand, Glossar und Hard Rules.

**Gegenstand:** uncommitteter Diff `spec/lastenheft.md` auf `main` @ `19739fa` (LH-FA-18 Beschreibung + vier
Akzeptanzkriterien Parallelbetrieb, Instanzisolation, Zuordnung, Versionsparallelität; LH-QA-08 Anforderung und
Messmethode; Glossar Zielinstanz, Adapterinstanz, Adapterkennung, Komposition). Folgelauf zu
`docs/reviews/2026-12-19-lastenheft-lh-fa-18-parallelbetrieb.md`.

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

- Vorlauf-Report (F-1..F-12) und die dort getroffenen Nutzer-Entscheidungen, hier nicht erneut verhandelt:
  F-1 eine Version je Adapter und Komposition, gemeinsamer Wechsel aller Instanzen; F-2 nur logische Isolation;
  F-4 eine Adapterinstanz = eine Zielinstanz, ein Mandant, eigene technische Zugangsdaten; F-11 bewusst offen.
- berührte `LH-*`: LH-FA-18, LH-QA-08, Glossar; gegengelesen LH-FA-01, LH-FA-11, LH-FA-13, LH-FA-19, LH-QA-02,
  LH-QA-10, LH-RB-01, LH-RB-03
- ADRs: keine vorhanden
- `AGENTS.md` (Hard Rules)

---

## Abgleich der Vorlauf-Findings

| Vorlauf | Stand im Diff | Rest-Finding |
|---|---|---|
| F-1 | erledigt — „ein Versionswechsel stellt alle Instanzen dieses Adapters gemeinsam um und folgt den Regeln des Adapterwechsels" | R-4 |
| F-2 | erledigt in der Beschreibung — „Diese Isolation ist logisch" | R-6 |
| F-3 | erledigt — Kriterium „Negative (Zuordnung)" | R-3 |
| F-4 | erledigt in der Beschreibung — „genau eine Zielinstanz für genau einen Mandanten" | R-5 |
| F-5 | erledigt — Adapterkennung, Kriterium nennt „abweichendem Artefaktnamen" | R-12 (INFO) |
| F-6 | teilweise — vier Glossareinträge; Abgrenzung zu Zielsystem/Ziel und Domänenumfang der Komposition offen | R-7, R-8 |
| F-7 | erledigt — „Vier Adapterinstanzen sind eingebunden" | — |
| F-8 | erledigt — „driftet" aufgenommen, Dann folgt LH-FA-13 | R-10 |
| F-9 | erledigt — Anforderung nennt den gleichzeitigen Betrieb | — |
| F-10 | erledigt — Absatz durchgehend bis ≤ 120 Zeichen umbrochen | — |

## Findings

| ID | Kategorie | Befund | Quelle | Pfad | Verifizierbar | Klasse |
|---|---|---|---|---|---|---|
| R-1 | MEDIUM | Nichts verbietet zwei Adapterinstanzen unterschiedlicher Adapter auf derselben Zielinstanz (etwa Credential- und Sitzungsadapter auf einem Cluster); „Instanzisolation" sagt dann auch bei Drift zu, dass die Zielbindungen der anderen Instanz „unberührt" bleiben. Failure-Szenario: Eine sicherheitsrelevante Änderung am Cluster wird über die Credential-Instanz als Drift erkannt; LH-FA-13 verlangt, betroffene neue Freigaben zu sperren, LH-FA-18 verlangt, die Bindungen der Sitzungsinstanz auf demselben Cluster unberührt zu lassen — beide Kriterien sind nicht zugleich erfüllbar. | LH-FA-18, LH-FA-13 | `spec/lastenheft.md` · „Zielbindungen anderer Instanzen bleiben unberührt" | nein — Lastenheft-Inhalt, kein Gate | Isolationszusage über gemeinsamen Zielzustand hinweg |
| R-2 | MEDIUM | „Fähigkeitsnachweise gelten je Instanz" legt eine andere Granularität fest als LH-FA-13 („Fähigkeiten werden je Zielbindung und Operation kontextbezogen beurteilt") und das Glossar („Capability … Fähigkeit einer Zielbindung"); eine Instanz trägt mehrere Zielbindungen. Failure-Szenario: Eine Umsetzung führt den Nachweis auf Instanzebene und lässt alle Zielbindungen der Instanz ihn erben — LH-FA-18 wörtlich erfüllt, die kontextbezogene Prüfung nach Ressourcenklasse und Verwaltungsumfang aus LH-FA-13 entfällt. | LH-FA-18, LH-FA-13, Glossar „Capability" | `spec/lastenheft.md` · „Konfiguration, technische Zugangsdaten und Fähigkeitsnachweise gelten je Instanz" | nein | widersprüchliche Granularität zwischen Anforderungen |
| R-3 | MEDIUM | Wann eine Adapterinstanz zu einer Zielbindung „passt", ist nicht festgelegt, und „genau einer Adapterinstanz zugeordnet" lässt offen, wie eine Zielbindung bedient wird, die Fähigkeiten zweier Adapter braucht (LH-FA-18 trennt Fähigkeitsprofile ausdrücklich). Failure-Szenario: Credential- und Sitzungsadapter sind für dieselbe Zielinstanz und denselben Mandanten eingebunden; eine Umsetzung, die nach Zielinstanz und Mandant abgleicht, weist jede Zielbindung dort als mehrdeutig ab, eine andere wählt nach Fähigkeit — beide bestehen „Negative (Zuordnung)". | LH-FA-18, LH-FA-13 | `spec/lastenheft.md` · „Für eine Zielbindung passen zwei Adapterinstanzen oder keine" | nein | Prüfkriterium ohne definierten Zuordnungsbegriff |
| R-4 | LOW | „Versionsparallelität" prüft nur den Zeitpunkt der Kompositionsprüfung; die Zusage, dass ein Versionswechsel alle Instanzen gemeinsam umstellt, hat kein Kriterium, sodass ein schrittweises Umstellen zur Laufzeit ohne erneute Kompositionsprüfung kein Kriterium verletzt. Zweites Auftreten dieser Klasse (Vorlauf F-8). | LH-FA-18 | `spec/lastenheft.md` · „ein Versionswechsel stellt alle Instanzen dieses Adapters gemeinsam um" | nein | Kriterium deckt Beschreibung nur teilweise |
| R-5 | LOW | Die Mandantenbindung der Adapterinstanz hat kein eigenes Negativ-Kriterium (Zielbindung von Mandant B gegen Instanz für Mandant A); abgedeckt nur, wenn „passen" den Mandanten einschließt (R-3) oder über die allgemeinen Mandantentests von LH-QA-02. | LH-FA-18, LH-QA-02 | `spec/lastenheft.md` · „genau eine Zielinstanz für genau einen Mandanten" | nein | neuer Vertrag ohne Negativkriterium |
| R-6 | LOW | Der Ausschluss der Ressourcenerschöpfung steht nur in der Beschreibung, nicht im Out-of-Scope von LH-FA-18; das Kriterium „Instanzisolation" nennt „fällt aus" ohne Einschränkung und liest sich für sich genommen weiter auch für einen durch Ressourcenerschöpfung verursachten Ausfall. | LH-FA-18 | `spec/lastenheft.md` · „Erschöpft Adaptercode gemeinsame Ressourcen der Komposition, ist das nicht abgedeckt" | nein | Ausschluss nicht am Kriterium bzw. im Out-of-Scope |
| R-7 | LOW | „Zielinstanz" ist als „Installation eines Zielsystems" definiert; das Verhältnis zu „Zielsysteme (PamTargetSystem)" aus LH-FA-01 (fachliches Konzept mit stabilen Referenzen, also eher eine Installation), zu „Ziel" in LH-FA-13 und zu „Zielkonfiguration" bleibt offen, und LH-FA-13 verwendet „Installationen" in anderem Sinn. | Lastenheft §6 Glossar, LH-FA-01, LH-FA-13 | `spec/lastenheft.md` · „Einzelne betriebene Installation eines Zielsystems" | nein | neuer Fachbegriff ohne Abgrenzung zu bestehenden |
| R-8 | LOW | Das Glossar fasst „Komposition" als Open PAM, BLF-Fähigkeiten und Adapterinstanzen; LH-FA-19 kennt „gemeinsame Kompositionen", die IAM/NET-Domänen koordinieren, und LH-FA-18 lässt die Komposition „prüfen" — Glossar enger als der Gebrauch, Reichweite der Ein-Versions-Regel in gemeinsamen Kompositionen damit offen. | Lastenheft §6 Glossar, LH-FA-19 | `spec/lastenheft.md` · „Zusammenstellung von Open PAM, BLF-Fähigkeiten und eingebundenen Adapterinstanzen" | nein | Glossardefinition enger als Verwendung |
| R-9 | INFO | „Versionsparallelität" nimmt die gesamte Komposition aus dem Betrieb, auch Adapter ohne Konflikt; das folgt dem Muster von LH-FA-19 (Negative), steht aber neben der Instanzisolation. Entscheidung liegt beim Planner. | LH-FA-18, LH-FA-19 | `spec/lastenheft.md` · „Dann: die Komposition wird nicht als betriebsbereit ausgewiesen" | nein | Fehlerreichweite kompositionsweit statt adapterbezogen |
| R-10 | LOW | „deren bestehende Zugriffe bewertet" benennt keinen beobachtbaren Ausgang; LH-FA-13 sagt „gemäß Entzugsvorgabe behandelt". | LH-FA-18, LH-FA-13 | `spec/lastenheft.md` · „deren bestehende Zugriffe bewertet" | nein | Dann ohne beobachtbares Ergebnis |
| R-11 | INFO | Vorlauf F-12 besteht fort: Reviewer-Skill unausgefüllt, Klassifikation nach generischer Liste. Zuständig: Harness-Pflege. | `.harness/skills/reviewer.md` §Klassifikation | `.harness/skills/reviewer.md` · „repo-spezifisch #1" | nein | Reviewer-Skill ohne Repo-Schärfung |
| R-12 | INFO | Die Adapterkennung ist an die Herkunft gebunden; wechselt die Herkunft (anderer Herausgeber, Fork), entsteht eine neue Kennung, und zwei Versionen desselben Codes laufen als verschiedene Adapter nebeneinander. Folgt aus der Definition; nur als Hinweis. | LH-FA-18 | `spec/lastenheft.md` · „versionsunabhängige, an seine Herkunft gebundene Adapterkennung" | nein | Identitätsbegriff mit bewusster Lücke |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/lastenheft.md` LH-FA-11, LH-QA-10, LH-RB-01, LH-RB-03 | geprüft, ohne Befund (logische Isolation passt zu In-Process nach LH-RB-01; kein Widerspruch) |
| `spec/lastenheft.md` LH-QA-02 | geprüft, ohne Befund (eigene technische Zugangsdaten je Instanz passen zu „dediziert"; Restpunkt R-5) |
| `spec/lastenheft.md` LH-QA-08 | geprüft, ohne Befund (Anforderung und Messmethode jetzt deckungsgleich; Mindestbesetzung der Messmethode ≤ Parallelbetrieb-Kriterium) |
| `spec/lastenheft.md` Gegeben/Wenn/Dann-Form der vier neuen Kriterien | geprüft, Form eingehalten (Inhaltsbefunde R-1, R-3, R-4, R-10) |
| `spec/lastenheft.md` Umbruch LH-FA-18 | geprüft, ohne Befund (≤ 120 Zeichen) |
| `AGENTS.md` Hard Rules 3.2–3.7 | geprüft, ohne Befund |

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 3 |
| LOW | 6 |
| INFO | 3 |

**Finding-Klassen dieses Laufs:** Isolationszusage über gemeinsamen Zielzustand hinweg · widersprüchliche Granularität
zwischen Anforderungen · Prüfkriterium ohne definierten Zuordnungsbegriff · Kriterium deckt Beschreibung nur teilweise
(2. Auftreten) · neuer Vertrag ohne Negativkriterium (2. Auftreten) · Ausschluss nicht am Kriterium bzw. im
Out-of-Scope · neuer Fachbegriff ohne Abgrenzung zu bestehenden · Glossardefinition enger als Verwendung ·
Fehlerreichweite kompositionsweit statt adapterbezogen · Dann ohne beobachtbares Ergebnis · Reviewer-Skill ohne
Repo-Schärfung (2. Auftreten) · Identitätsbegriff mit bewusster Lücke

## Verdikt

**Merge-blockierend:** ja — drei MEDIUM-Findings (R-1, R-2, R-3) betreffen Widerspruchsfreiheit zu LH-FA-13 und die
Prüfbarkeit eines abnahmebindenden Kriteriums. Die Vorlauf-Findings F-1..F-10 sind in der Sache aufgenommen; die
Nutzer-Entscheidungen zu F-1, F-2, F-4 werden nicht in Frage gestellt.

**Übergabe:** Findings gehen an den Implementer. Der Report ersetzt keine Verifikation.
