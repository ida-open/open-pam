# Review-Report: Entwurf zu Zugriffsvorgaben und Genehmigung — 2026-12-24

**Review-Art:** Plan und Spezifikation — Entwurf zu LH-FA-02 und LH-FA-03 in Spezifikation, Architektur und
[ADR-0001](../plan/adr/0001-modulschnitt.md), gegen Lastenheft, Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `grant-entwurf`, Basis `3c9eec0`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `cc62cd43d53c4c4bb5830ae4e8c82cca091475bb2740b0752fc37dec9e21b9b6` |
| `docs/plan/adr/README.md` | `ebb2583addcc9afeef5bf9345bd5f5110f8c27433ca7f49cc8ff11a6d4d77b24` |
| `spec/architecture.md` | `5d6db40c4fac815fd5dbc8143c1d7dfbc55c32fa875655458caa94d9513ff19c` |
| `spec/specification.md` | `cef7f81920ff1aa025e3000b099fdb555889da3092f6c6a2d62ef99de75829c2` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-24

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag mit den neun Entscheidungen des Users, `git diff HEAD`, `AGENTS.md`
- `spec/lastenheft.md`, LH-FA-01 bis 05, 10 bis 13, 15 bis 17, LH-QA-01 und 02
- Aus der Spezifikation die neuen Abschnitte LH-FA-02.a und 03.a, `SPEC-087` bis `SPEC-096` und die Stellen in
  LH-FA-06.a, 08.a, 09.a, 18.a und 18.b, die auf Grants aufbauen
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Entscheidungen des Users

| Nr. | Umsetzung |
|---|---|
| 1 | Umgesetzt. Das Zurückziehen durch eine Person kann aber lockern: F-703. Lücken beim Freigeben: F-718 |
| 2 | Umgesetzt |
| 3 | Umgesetzt; `excludeHolders` ist ungenau: F-713, Vertretung: F-717 |
| 4 | Umgesetzt; Folge für die andere Person: F-722 |
| 5 | Ende umgesetzt, Höchstdauer umgehbar: F-708 |
| 6 | Umgesetzt, „zutreffend“ fehlt: F-704 |
| 7 | Umgesetzt, trifft aber zu viel: F-706, F-707, F-710; offen für Genehmigende: F-711 |
| 8 | Umgesetzt, außer beim Beginn: F-719 |
| 9 | Umgesetzt; die Verlängerung bleibt übrig: F-709 |

## Lastenheft

| Anforderung | Ergebnis |
|---|---|
| LH-FA-02 | Umfang, Konflikt, Kundencode, erneute Anmeldung und fehlende Durchsetzung gehen auf. Offen: Zweck (F-712), Neubewertung bei neuer Abbildung (F-707), Konto im Grant (F-720), Anmeldung (F-716) |
| LH-FA-03 | Alle vier Kriterien gehen auf. Offen: Änderungen an Genehmigungsregeln (F-703), delegierte Genehmiger (F-717) |
| LH-FA-01, LH-QA-01, LH-QA-02 | Geht auf |
| LH-FA-04 | Verspätung verschiebt das Ende nicht: geht auf. Offen: F-708, F-709 |
| LH-FA-05 | Zu weite Rolle und Selbsterweiterung werden abgewiesen: geht auf |
| LH-FA-10, LH-FA-12 | Kein Widerspruch; Entzug und seine Zustände sind noch nicht verfeinert |
| LH-FA-11 | Teilzustand nie bereit: geht auf. Sitzung und dynamisches Credential zusammen: F-705 |
| LH-FA-15 | Folgt; der Entwurf nimmt nichts vorweg |
| LH-FA-16 | Kein Grant ohne Audit: geht auf |
| LH-FA-17 | Grants und Anträge gehen auf, verlorene Vorgaben nicht: F-715 |

## Durchgespielte Fälle

| Fall | Ergebnis |
|---|---|
| Eigenen Antrag selbst, als Vertretung oder über den eigenen Workload genehmigen | Abgewiesen: geht auf |
| Antrag für andere stellen und selbst genehmigen | Abgewiesen: geht auf |
| A und B genehmigen nacheinander gegenseitig, `excludeHolders` | Der Zweite ist Inhaber: geht auf |
| Dasselbe gleichzeitig | Beide zählen: F-713 |
| Strenge Vorgabe durch zusätzliche Ressource verdrängen | Je nach Lesart möglich: F-704 |
| Vorgabe ändert sich zwischen zwei Genehmigungen | `STALE`: geht auf |
| Widerruf gleichzeitig mit einer Herausgabe | LH-FA-06.a, Schritt 4 prüft in derselben Einheit: geht auf |
| Zwei Prozesse, letzte Genehmigung und Rückzug | Nur einer findet den Antrag offen: geht auf |
| Absturz nach dem Entstehen | Beginn und Ende stehen fest: geht auf |
| Restore vor einem Widerruf | Grant ohne Nachweis endet: geht auf |
| Nachfolge der Bindung | Alle Grants enden: F-710 |

## Findings — HIGH

Keine.

## Findings — MEDIUM

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-703 | MEDIUM | **Fehler: Eine Person allein kann den Schutz lockern.** Zurückziehen gilt als bloße Einschränkung. Bei mehreren zutreffenden Vorgaben gilt aber das Strengste; fällt die strenge weg, gilt nur noch die laxere. Fall: Vorgabe A erlaubt eine Klasse mit einer Genehmigung. Vorgabe B verlangt für die Produktionsdatenbank zwei Genehmigungen, Aufzeichnung und `excludeHolders`. P ist Empfänger beider, zieht B allein zurück und braucht danach nur noch eine Genehmigung und keine Aufzeichnung. | `LH-FA-03` (Änderungen an Genehmigungsregeln); `LH-FA-05` | `spec/specification.md` · „auch eine begünstigte, denn es schränkt nur ein. PAM zeigt ihr“ (Z. 52); `spec/specification.md` · „zusammen gilt;“ (Z. 47) | Eine Person genügt nur, wenn danach keine andere geltende Vorgabe dieselben Empfänger, Ressourcen und Operationen ganz oder teilweise trifft. Sonst gilt das Zurückziehen als Lockerung und verlangt zwei Personen wie beim Freigeben. Das schränkt Entscheidung 1 ein, deshalb Frage 1. Mindestens zeigt PAM, was danach noch gilt | Zurückziehen |
| F-704 | MEDIUM | **Fehler: Welche Vorgaben zutreffen, ist nicht bestimmt; die laxe Lesart ist umgehbar.** Geprüft wird, ob eine Vorgabe Empfänger, Ressourcen, Operationen und Fenster deckt. Ob eine Vorgabe auch zutrifft, wenn sie nur einen Teil des Antrags erfasst, steht nirgends. Fall: B regelt streng nur die Produktionsdatenbank, A lax die ganze Klasse. P beantragt Produktions- und Testdatenbank zusammen, oder ein Fenster länger als `maxDuration` von B. B deckt den Antrag nicht, also bliebe nur A. | Entscheidung 6 des Users; `LH-FA-02` | `spec/specification.md` · „Treffen mehrere geltende auf einen Antrag zu, gelten alle zugleich“ (Z. 55); `spec/specification.md` · „Mindestens eine geltende Vorgabe deckt Empfänger, Ressourcen, Operationen und Fenster“ (Z. 100) | „Eine Vorgabe trifft zu, wenn sie den Empfänger und mindestens eine der Ressourcen mit mindestens einer der Operationen nennt. Fenster, Weg des Zugangs und Bedingungen entscheiden nicht darüber; sie muss der Antrag einhalten. Mindestens eine zutreffende deckt den ganzen Antrag.“ | Umgehung |
| F-705 | MEDIUM | **Fehler: Ein Grant kennt nur einen Weg des Zugangs, seine Abbildung aber beliebige.** `access` ist im Antrag und im Grant genau ein Wert, `parts` darf `RELEASE`, `SESSION` und `PROVISIONED` mischen, und nichts verbindet beide. Fall 1: Die Vorgabe erlaubt nur `SESSION`. Die Abbildung enthält auch einen Teil `RELEASE`. LH-FA-06.a prüft nur, ob der Grant das Konto erfasst, und gibt das Passwort heraus. Fall 2: Ein Grant braucht Sitzung und dynamisches Credential, wie es das Lastenheft vorsieht; `access` kann das nicht ausdrücken. Fall 3: Je Ressource und Operation gibt es nur eine Abbildung. Soll ein Team die Sitzung und ein anderes die Herausgabe erhalten, enthält sie beides, und jeder Grant braucht und gibt beides. | `LH-FA-11` (mehrere Zielbindungen), `LH-FA-05`; `SPEC-088`, `SPEC-090` | `spec/specification.md` · „Sie nennt je Ressource und Operation die Teile, die der Grant braucht“ (Z. 61); `spec/specification.md` · „Je Ressource und Operation gilt höchstens eine Abbildung“ (Z. 3929) | `access` in Antrag und Grant wird eine nicht leere Menge, begrenzt durch die Vorgaben. `GrantMapping` erhält ebenfalls `access`; höchstens eine Abbildung gilt je Ressource, Operation und dieser Menge. Jeder Teil `RELEASE` oder `SESSION` muss darin stehen; `PROVISIONED` darf als Voraussetzung immer dabei sein, wer genehmigt sieht es | Art des Zugangs |
| F-706 | MEDIUM | **Fehler: Ein vorübergehendes Hindernis beendet laufende Grants.** Bei einer Neubewertung bleibt ein Grant nur, wenn er auch jetzt so entstehen dürfte. Bei einer Freigabesperre entsteht aber kein neuer, ebenso ohne frische Lesung der Zielumgebung, bei unvollständigen Betriebsgrenzen oder bei Ausfall des Audits. Fall: Die Bindung trägt wegen eines Wartungsfensters eine Sperre. Ändert sich nun irgendeine Vorgabe oder Mitgliedschaft, enden alle Grants an ihr. LH-FA-18.a, Schritt 6 lässt solche Hindernisse bei derselben Prüfung ausdrücklich außer Betracht. | `LH-FA-18`, `LH-FA-02`; Entscheidung 8 des Users | `spec/specification.md` · „seinen vorhandenen Genehmigungen auch jetzt so entstehen dürfte“ (Z. 76); `spec/specification.md` · „Freigabesperren bleiben dabei außer Betracht“ (Z. 1374) | „Dabei zählen nur Vorgaben, Mitgliedschaft, Empfänger, Genehmigungen, Abbildung und die Prüfung nach LH-FA-18.a, Schritt 6. Freigabesperren, fehlende Lesungen, Betriebsgrenzen und ein Ausfall des Audits beenden keinen Grant; was nicht feststellbar ist, holt PAM nach.“ | Neubewertung |
| F-707 | MEDIUM | **Fehler: Eine neue Fassung der Abbildung ist widersprüchlich geregelt.** Sie soll nur auf neue Grants wirken und löst keine Neubewertung aus. Das Lastenheft verlangt eine bei jeder geänderten Zielabbildung. Außerdem hält der Text die Zusage nicht: Wird ein Grant später aus anderem Grund neu bewertet, ist seine Fassung `SUPERSEDED`; so dürfte er nicht mehr entstehen, und er endet. Fall: Fassung 2 ersetzt 1, alles läuft weiter; Tage später wechselt ein Gruppenmitglied, und nur dessen Grants enden wegen der alten Fassung. | `LH-FA-02` (Änderungen von Zielabbildungen lösen eine Neubewertung aus) | `spec/specification.md` · „Eine neue wirkt nur auf neue Grants“ (Z. 67); `spec/specification.md` · „`SUPERSEDED` ist eine Fassung, die für bestehende Grants weiter gilt“ (Z. 3933) | Auch eine neue Fassung löst die Neubewertung aus. Dabei gilt eine `SUPERSEDED` Fassung als zulässig, solange ihre Prüfungen (Bedingungen durchsetzbar, Rolle nicht zu weit) noch bestehen. Wer die neue freigibt, entscheidet ausdrücklich, ob die alte `SUPERSEDED` oder `RETIRED` wird, und sieht die betroffenen Grants | Abbildung |
| F-708 | MEDIUM | **Fehler: Die gemeinsame Höchstdauer lässt sich durch Weglassen umgehen.** Eine Kette entsteht nur, wenn der Antrag den alten Grant in `extends` nennt. Fall: P hat einen Grant bis 12 Uhr, `maxTotalDuration` ist erreicht. P stellt einen gewöhnlichen Antrag ab 12 Uhr oder überlappend. `chainStart` beginnt neu, der Zugang läuft ohne Unterbrechung weiter. Verlangt die Vorgabe keine Genehmigung, bemerkt es niemand, und der Zugang ist praktisch unbefristet. | Entscheidung 5 des Users; `LH-FA-04` | `spec/specification.md` · „Alle so verbundenen Grants dauern zusammen höchstens“ (Z. 140); `spec/specification.md` · „`chainStart` ist der Beginn des ersten Grants einer Verlängerungskette“ (Z. 3977) | PAM erkennt die Kette selbst: Beginnt ein Grant desselben Empfängers für mindestens eine gleiche Ressource und Operation vor oder mit dem Ende eines anderen, übernimmt er dessen frühesten `chainStart`, auch ohne `extends`. Ob zusätzlich eine Pause nötig ist, ist Frage 3. Festzulegen ist auch, dass eine Verlängerung denselben Empfänger und keinen größeren Umfang hat | Verlängerung |
| F-709 | MEDIUM | **Fehler: Nach einem Widerruf kommt der Zugang durch die Verlängerung zurück.** Eine genehmigte Verlängerung ist ein eigener Grant in `SCHEDULED`. Endet der alte durch Widerruf oder Neubewertung, bleibt sie bestehen. Fall: P hat bis heute Abend Zugang und eine genehmigte Verlängerung bis morgen. Bei einem Verdacht widerruft der Genehmiger den laufenden Grant. Am Abend stellt PAM den Zugang wieder bereit. | `LH-FA-10`, `LH-FA-04` (Verlängerungen reaktivieren nichts) | `spec/specification.md` · „Der Widerruf wirkt sofort und wird nicht zurückgenommen“ (Z. 145); `spec/specification.md` · „Ein beendeter lebt nie wieder auf“ (Z. 140) | Der Widerruf beendet auch jede noch nicht begonnene Verlängerung des Grants, und ein offener Antrag darauf wird `STALE`. Weitere Grants des Empfängers an denselben Ressourcen zeigt PAM der widerrufenden Person | Widerruf |
| F-710 | MEDIUM | **Fehler: Eine Nachfolge beendet alle Grants, die sie erhalten soll.** Vorgaben, Abbildungen und Grants nennen Ressourcen und Teile mit `bindingId`. Beim Übergang ordnet PAM die Grants der neuen Bindung zu, danach folgt die Neubewertung. Vorgaben und Abbildungen nennen weiter die alte Bindung. Fall: Adapterwechsel per Nachfolge; keine Vorgabe deckt die Ressourcen der neuen Bindung, also dürfte kein Grant so entstehen, und alle enden sofort. Zudem ändert sich ein Grant nach `SPEC-090` nur in `state` und Ende, die Zuordnung wäre also nicht zulässig. | `LH-FA-18`; LH-FA-18.b, „Nachfolge“ | `spec/specification.md` · „PAM ordnet ihre Grants, Abweichungen und Expositionen“ (Z. 2174); `spec/specification.md` · „Nach dem Entstehen ändern sich nur `state`“ (Z. 3973) | Im Übergang übersetzt PAM in derselben Transaktion auch Vorgaben und Abbildungen nach der Zuordnung der Klassen und Schlüssel, als neue Fassungen, die beide Personen mit der Nachfolge sehen und freigeben; offene Anträge werden `STALE`. `SPEC-090` nennt diese Übersetzung als einzige Ausnahme | Nachfolge |
| F-711 | MEDIUM | **Fehler: Was aus einer Genehmigung wird, wenn sich die genehmigende Person ändert, ist offen.** Ein Grant bleibt mit „seinen vorhandenen Genehmigungen“ nur, wenn er jetzt so entstehen dürfte. Ob sie nach dem Stand von damals oder von heute zulässig sein müssen, steht nicht da. Fall: Q hat fünfzig Grants genehmigt und verlässt die Gruppe der Genehmigenden. Nach der einen Lesart enden alle fünfzig sofort, nach der anderen keiner. Dasselbe gilt, wenn Q später selbst einen Grant am Ziel erhält (`excludeHolders`) oder dem begünstigten Workload zugeordnet wird. | Entscheidung 7 des Users; `LH-FA-02` | `spec/specification.md` · „sobald sich eine Vorgabe oder die Mitgliedschaft ändert, seine Abbildung“ (Z. 74) | Festlegen. Mein Vorschlag: Eine Genehmigung wird an den heute geltenden Vorgaben gemessen, die Eigenschaften der Person aber am Zeitpunkt ihrer Entscheidung; `RequestDecision` hält dafür fest, für welche Vorgabe und über welche Gruppe sie zählte. Neu gelesen wird dann nur die Mitgliedschaft des Empfängers. Frage 2 | Genehmigende |
| F-712 | MEDIUM | **Fehler: Die Vorgabe kennt keinen Zweck.** Schritt 2 prüft, ob der Zweck der Vorgabe genügt; `AccessPolicy` hat dafür kein Feld. Das Lastenheft nennt den Zweck als Teil der Vorgabe. Fall: Eine Vorgabe soll nur Zugriffe zur Störungsbehebung erlauben. PAM nimmt jeden Text an; verlangt sie keine Genehmigung, sieht ihn vorher niemand. | `LH-FA-02` (Subjekt, Ressource, zulässige Operationen, Zweck, Zeitfenster) | `spec/specification.md` · „Zweck und Anmeldung der beantragenden Person genügen der Vorgabe“ (Z. 102); `spec/specification.md` · „operations: Set<Text>, access: Set<RELEASE“ (Z. 3892) | `purposes: Set<Text>` in `SPEC-087`, nicht leer; der Antrag nennt einen davon und dazu eine freie Begründung. Bei mehreren Vorgaben muss jede ihn zulassen | Zweck |

## Findings — LOW

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-713 | LOW | **Fehler.** `excludeHolders` schließt aus, wer „einen anderen Grant an der Ressource hat“. Ob ein beantragter oder ein beendeter mit nicht bestätigtem Entzug zählt und ob es über einen Workload gilt, steht nicht da. Fall: A und B beantragen dieselbe Ressource und genehmigen sich gleichzeitig; keiner hat schon einen Grant, beide Genehmigungen zählen. | Entscheidung 3 des Users | `spec/specification.md` · „außer die Vorgabe schließt das mit `excludeHolders` aus“ (Z. 118) | „Als solche Person gilt, wer dort nach ‚Fehlen im Ziel feststellen‘ (LH-FA-18.a) begünstigt ist.“ Das umfasst beantragte Grants, unbestätigten Entzug und Workloads; der gleichzeitige Fall ist damit auch erledigt | Gegenseitige Genehmigung |
| F-714 | LOW | **Fehler.** Das Genehmigen eines Antrags steht jetzt in der Gruppe, die PAM ablehnt, sobald die Zuordnung irgendeines an der Ressource begünstigten Workloads nicht lesbar ist. Wer selbst einen anderen Grant dort hat, darf aber genehmigen. Fall: Ein Deployment-Workload hat einen Grant am Server, seine Zuordnung ist nicht lesbar. Niemand kann mehr einen Antrag einer Person für diesen Server genehmigen, obwohl die Zuordnung dafür ohne Bedeutung ist. | `LH-FA-03`; Entscheidung 3 | `spec/specification.md` · „oder Wechselregel, das Genehmigen“ (Z. 1572) | Beim Genehmigen eines Antrags zählt nur die Zuordnung des Empfängers; die anderer Workloads nur mit `excludeHolders` | Zuordnung |
| F-715 | LOW | **Fehler.** Nach einem Restore belegen Nachweise je Vorgabe deren Fassung. Eine nach der Sicherung neu entstandene, strengere Vorgabe fehlt dagegen ganz. Fall: B kam nach der Sicherung hinzu. A ist belegt und wieder nutzbar; Anträge laufen nur nach A. Außerdem nennt LH-FA-18.a, „Restore“ Nr. 2 Vorgaben, Abbildungen und Anträge nicht unter dem, was Personen abgleichen. | `LH-FA-17` | `spec/specification.md` · „wenn äußere Nachweise ihre Fassung belegen oder zwei Personen“ (Z. 85); `spec/specification.md` · „Credential-Generationen, offene Verdachtsmeldungen zu Credentials, Sitzungen, Notfallregeln“ (Z. 1892) | Der Nachweis muss auch belegen, dass für Empfänger und Ressourcen keine weitere Vorgabe fehlt; sonst geben zwei Personen neu frei, und PAM zeigt ihnen, dass strengere fehlen können. Vorgaben, Abbildungen und Anträge in Nr. 2 aufnehmen | Restore |
| F-716 | LOW | **Fehler.** LH-FA-06.a und LH-FA-08.a prüfen die Anmeldung, „die der Grant verlangt“. `AccessGrant` hat dafür kein Feld, und die Vorgabe beschreibt `authentication` nur für die beantragende Person. Was „die strengste Anmeldung“ aus zwei Listen zulässiger Verfahren ist, ist auch nicht bestimmbar. Fall: A lässt Passwort oder MFA zu, höchstens acht Stunden alt, B nur MFA, höchstens 24 Stunden alt. | `LH-FA-02` (Authentisierungsstärke und Aktualität); `SPEC-090` | `spec/specification.md` · „Bedingung, die strengste Anmeldung und die Genehmigungen jeder einzelnen“ (Z. 56); `spec/specification.md` · „Die Anmeldung erfüllt die Stärke, die der Grant verlangt, und ist nicht älter“ (Z. 217) | „Die Anmeldung muss jede Liste erfüllen.“ Der Grant hält die Listen fest, je Vorgabe eine; sie gelten beim Antrag für die beantragende Person und bei Herausgabe und Sitzung für den Empfänger, bei einem Workload tritt sein Nachweis an ihre Stelle | Anmeldung |
| F-717 | LOW | **Fehler.** Ausgeschlossen ist jede Person, die eine Beteiligte vertritt. PAM kennt Vertretungen aber nur, wenn der Kontext der jeweiligen Handlung sie nennt. Fall: Q vertritt P, meldet sich aber als Q an und genehmigt den Antrag von P; PAM kann das nicht erkennen, der Text sagt das Gegenteil zu. Unklar ist auch, was „jede Regel für beide“ für das Recht zu genehmigen heißt: Muss Q selbst genehmigen dürfen, ist eine Vertretung nutzlos. | `LH-FA-03` (delegierte Genehmiger) | `spec/specification.md` · „ihnen vertritt oder von ihr vertreten wird“ (Z. 117); `spec/specification.md` · „prüft PAM jede Regel für beide“ (Z. 121) | Auf Vertretungen begrenzen, die ein Kontext des Antrags oder einer Entscheidung nennt, und die Grenze aussprechen: Die Anwendung muss eine Vertretung nennen. Ausschlüsse gelten für beide; genehmigen dürfen muss die vertretene Person | Vertretung |
| F-718 | LOW | **Fehler.** Drei Lücken beim Freigeben. (a) Eine Abbildung hat keine Empfänger; für sie bleibt nur „an keiner Ressource begünstigt“. Wer die Ressource nach einer Vorgabe beantragen darf, kann also allein als zweite Person eine zu weite Abbildung freigeben. (b) Ob die Person über einen Workload in einer Gruppe Empfänger ist, kann PAM nicht feststellen: `members` prüft nur ein genanntes Subjekt, und die Zuordnung ist nur je Workload lesbar. (c) Was gilt, wenn die Mitgliedschaft der freigebenden Person nicht lesbar ist, fehlt. | Entscheidung 1 des Users; `SPEC-091` | `spec/specification.md` · „Die freigebende gehört nicht zu den Empfängern, auch nicht über eine Gruppe“ (Z. 43); `spec/specification.md` · „PamGroupMembership { members(“ (Z. 3984) | (a) Für eine Abbildung zählen die Empfänger jeder geltenden Vorgabe, die ihre Ressourcen trifft. (b) `workloads(groupId)` im Vertrag ergänzen oder Gruppen auf Personen beschränken und Workloads einzeln nennen; das Zweite ist einfacher. (c) Dann lehnt PAM das Freigeben ab (`GROUP_MEMBERSHIP_UNREADABLE`) | Freigebende Person |
| F-719 | LOW | **Fehler.** Beim Beginn des Fensters liest PAM die Mitgliedschaft neu. Ist sie dann nicht lesbar, sagt der Text zweierlei: Es entsteht kein neuer Grant, bestehende laufen weiter. Ein Grant in `SCHEDULED` besteht schon, gibt aber noch keinen Zugang. Fall: Genehmigt am Montag, Beginn Dienstag, die Quelle ist gestört. Der eine stellt bereit, der andere nicht. | Entscheidung 8 des Users; `LH-FA-04` | `spec/specification.md` · „Beginn des Grants und danach mindestens einmal je“ (Z. 71); `spec/specification.md` · „state: SCHEDULED“ (Z. 3966) | „Ein Grant in `SCHEDULED` wird erst `ACTIVE`, wenn alle Prüfungen bestehen. Lässt sich eine nicht feststellen, wartet er und PAM wiederholt sie; sein Ende bleibt, danach ist er `ENDED` mit `EXPIRED`.“ | Beginn |
| F-720 | LOW | **Fehler.** Eine Abbildung darf eine ganze Klasse erfassen, ihre Teile nennen aber feste Werte. Fall: Abbildung für alle Datenbankkonten der Klasse mit `RELEASE`. `account` ist Pflicht, wenn keine Rolle genannt ist, also erhielte ein Grant für Konto X das eine genannte Konto Y. Zugleich nennt der Grant sein Konto oder die Kontenauswahl nur mittelbar über die Fassung der Abbildung; das Lastenheft führt sie als Inhalt des Grants. | `LH-FA-02` (gegebenenfalls Konto oder autorisierte Kontenauswahl) | `spec/specification.md` · „`RELEASE` nennt genau eines von `account` und `role`“ (Z. 3932); `spec/specification.md` · „resource: ResourceSelector, operations: Set<Text>“ (Z. 3919) | `RELEASE` ohne `account` und `role` meint die Ressource selbst, wie `accountName` bei Sitzungen. Bei `CLASS` ist `account` nicht zulässig. Der Antrag zeigt die sich ergebenden Konten und Rollen, und der Grant hält sie fest | Konto |
| F-721 | LOW | **Fehler.** Der Notfall-Grant passt an vier Stellen nicht. `conditions` ist in `SPEC-077` freier Text, im Grant eine feste Liste. `PROVISIONED` verweist auf eine Abbildung, die auch `RELEASE` oder `SESSION` enthalten darf; dann gäbe der Weg mehr, als die Regel zeigt. Ein Grant zu `RELEASE_DYNAMIC` hat keine Stelle für die Rolle. Und eine Neubewertung, etwa nach erneuter Freigabe der Bindung, würde ihn beenden, wenn die Notfallregel inzwischen zurückgezogen ist; LH-FA-09.a schließt das aus. | `LH-FA-09`; `SPEC-077`, `SPEC-090` | `spec/specification.md` · „conditions: Set<Text>, maxDuration“ (Z. 3769); `spec/specification.md` · „Ein Notfall-Grant beruht auf seiner Notfallregel (LH-FA-09.a)“ (Z. 80) | `Set<GrantCondition>` auch in `SPEC-077`; nur Abbildungen allein aus `PROVISIONED`-Teilen zulassen; Konto oder Rolle nach dem vorigen Finding im Grant festhalten; bei der Neubewertung zählt für ihn nur die Abbildung und die Prüfung nach Schritt 6, nicht der Stand der Notfallregel | Notfall-Grant |
| F-722 | LOW | **Fehler.** Ein Antrag für andere macht diese sofort zu Begünstigten, denn dafür genügt ein beantragter Grant. Fall: X stellt einen Antrag für V, die einzige zweite Person, die eine Wechselregel freigeben oder das Fehlen eines Zugangs feststellen kann. V wird abgewiesen und weiß nicht warum. V kann den Antrag zurückziehen, erfährt aber nur davon, wenn sie nachsieht; X kann ihn wiederholen. | Entscheidung 4 des Users; LH-FA-18.a, „Fehlen im Ziel feststellen“ | `spec/specification.md` · „Den Empfänger zeigt PAM als solchen an, und er kann den Antrag jederzeit zurückziehen“ (Z. 97); `spec/specification.md` · „einen gültigen oder beantragten Grant an der Ressource oder an dem Zugang“ (Z. 1543) | PAM meldet dem Empfänger jeden Antrag, den eine andere Person für ihn stellt, und nennt ihn bei `FOUR_EYES_VIOLATION` als Grund. Hat der Empfänger einen Antrag zurückgezogen, stellt dieselbe Person keinen gleichen für ihn, bis er zustimmt. Der Ausschluss selbst bleibt | Antrag für andere |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-723 | INFO | **Ergänzung.** `GrantEndReason` nennt keinen Grund für `END_MISSING` (LH-FA-18.a) und die Rückgabe (LH-FA-06.a). Vorschlag: `ACCESS_MISSING` und `RETURNED` ergänzen oder sagen, welcher vorhandene Wert gilt. | `SPEC-090`; `LH-FA-16` | `spec/specification.md` · „GrantEndReason = EXPIRED“ (Z. 3970) | Endgrund |
| F-724 | INFO | **Ergänzung.** Die Bedingung heißt `MFA`, die Fähigkeit dazu `MFA_ENFORCEMENT`; die übrigen vier tragen denselben Namen wie ihre Fähigkeit. Vorschlag: die Zuordnung in `SPEC-087` nennen und festhalten, dass die Bedingung die Durchsetzung am Ziel meint, nicht die Anmeldung bei der Anwendung. | `SPEC-087`; LH-FA-18.a, Schritt 7 | `spec/specification.md` · „GrantCondition = MFA“ (Z. 3899) | Bedingung |
| F-725 | INFO | **Ergänzung.** Für einen Workload als Empfänger ist nicht gesagt, wer für ihn einen Antrag zurückzieht oder den Grant beendet. Und ob eine Person als Empfänger noch besteht, kann PAM über keinen Vertrag erfahren. Vorschlag: Jede ihm zugeordnete Person darf beides; die Anwendung meldet das Ende einer Person. | Entscheidungen 4 und 9; `LH-FA-01` | `spec/specification.md` · „zurückgezogen wird, sein Empfänger nicht mehr besteht“ (Z. 75); `spec/specification.md` · „sein Empfänger, wer ihn genehmigt hat“ (Z. 144) | Empfänger |

## Fragen an den User

1. **Zurückziehen, das lockert (F-703).** Eine Person allein darf eine Vorgabe zurückziehen. Trifft danach noch eine
   laxere zu, wird der Zugang dadurch leichter. Sollen in diesem Fall zwei Personen nötig sein? Mein Vorschlag: ja.
2. **Genehmigende Person verliert ihre Berechtigung (F-711).** Enden die Grants, die sie früher genehmigt hat? Mein
   Vorschlag: nein, solange sie bei der Entscheidung berechtigt war. PAM zeigt die Grants, und wer berechtigt ist, kann
   sie widerrufen.
3. **Pause nach der Höchstdauer (F-708).** Darf nach Ablauf der gemeinsamen Höchstdauer sofort ein neuer Grant folgen,
   wenn ihn jemand genehmigt? Mein Vorschlag: nur nach einer Unterbrechung, deren Dauer die Vorgabe nennt.
4. **Gegenseitig freigegebene Vorgaben.** A gibt eine Vorgabe für B frei, B eine für A an derselben Ressource. Der Text
   erlaubt das. Verlangen beide keine Genehmigung, haben zwei Personen einander dauerhaft Zugang verschafft. Soll
   ausgeschlossen sein, wer schon Empfänger einer anderen Vorgabe für dieselbe Ressource ist? Mein Vorschlag: ja, wenn
   eine der beiden Vorgaben keine Genehmigung verlangt.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Codes `SPEC-092` bis `SPEC-096` | Stimmen mit dem Text überein, keiner fehlt |
| Architektur | Ablauf, Ausfälle und Schnittstelle passen zum Text; keine ADR-, Slice- oder Wellenverweise |
| ADR und Index | Bezug, Nr. 5 und Bindung stimmen überein; Status `Proposed` |
| Zustände | Antrag, Grant, Vorgabe und Abbildung haben einen Ausgang. Eine nie freigegebene Vorlage bleibt `PROPOSED` und wirkt nicht |

## Nicht geprüft

- LH-FA-04, 05, 10, 11 und 15 haben noch kein eigenes Verfahren; geprüft ist nur, dass der Entwurf ihnen nicht
  widerspricht.
- Stände von open-iam nach `061dc64fe`; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl neu |
|---|---|
| HIGH | 0 |
| MEDIUM | 10 |
| LOW | 10 |
| INFO | 3 |

## Verdikt

Noch nicht bereit für den Commit. Der Aufbau trägt, aber F-703 bis F-712 sind vorher zu beheben. Am wichtigsten sind
F-703, F-704 und F-708, weil sie Umgehungen öffnen, sowie F-705, weil das Lastenheft den Fall ausdrücklich nennt. F-703,
F-708 und F-711 brauchen zuerst die Antworten auf die Fragen 1 bis 3. Die LOW-Findings sollten in derselben Runde
mitgehen.
